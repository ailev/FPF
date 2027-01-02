# Corporate Finance Principles Framework

**DocID:** `FIN` within **FPF Library**.

**Edition:** [FIN 1.0](#finsources1---edition-record)\
**Author:** Anatoly Levenchuk, with AI-assisted development and review

The financial relations of corporate activity and methods for valuing investments, constructing financing, preserving liquidity, managing exposure and changing financial arrangements.

# Table of Contents

**Reader entry**

| § | Publication unit | Use |
| --- | --- | --- |
| — | [Corporate Finance Readme](#corporate-finance-readme) | Follow connected financial decisions and a direct value calculation. |
| — | [Corporate Finance Principles Framework Architectural Reference](#corporate-finance-principles-framework-architectural-reference) | Understand the financial subject, its knowledge and constructions, and how the methods connect. |
| FIN.Reference:1 | [Problem frame](#finreference1---problem-frame) |  |
| FIN.Reference:2 | [Problem](#finreference2---problem) |  |
| FIN.Reference:3 | [Forces](#finreference3---forces) |  |
| FIN.Reference:4 | [Solution](#finreference4---solution) |  |
| FIN.Reference:5 | [Archetypal Grounding](#finreference5---archetypal-grounding) |  |
| FIN.Reference:6 | [Bias-Annotation](#finreference6---bias-annotation) |  |
| FIN.Reference:7 | [Conformance Checklist](#finreference7---conformance-checklist) |  |
| FIN.Reference:8 | [Common Anti-Patterns and How to Avoid Them](#finreference8---common-anti-patterns-and-how-to-avoid-them) |  |
| FIN.Reference:9 | [Consequences](#finreference9---consequences) |  |
| FIN.Reference:10 | [Architectural Rationale](#finreference10---architectural-rationale) |  |
| FIN.Reference:11 | [SoTA-Echoing](#finreference11---sota-echoing) |  |
| FIN.Reference:12 | [Relations](#finreference12---relations) |  |
| FIN.Sources:1 | [Edition record](#finsources1---edition-record) |  |
| FIN.Sources:2 | [Source guidance](#finsources2---source-guidance) |  |
| — | [Sources and Edition Notes](#corporate-finance-principles-framework-sources-and-edition-notes) | Find supplying editions, source guidance and citation information. |

**Part A - Cash and decision accounts**

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| 1 | [FIN.1 - Frame the Corporate Finance Decision, Corporation, Jurisdiction, and Time](#fin1---frame-the-corporate-finance-decision-corporation-jurisdiction-and-time) | Stable | financial question; corporation; jurisdiction; horizon | FDM and C.11.DUA when needed |
| 2 | [FIN.2 - Assess Liquidity and Funding Needs by Date](#fin2---assess-liquidity-and-funding-needs-by-date) | Stable | cash gap; liquidity; cash forecast; drawable facility | FIN.4; FDM when needed |
| 3 | [FIN.3 - Manage Working Capital and Cash Conversion](#fin3---manage-working-capital-and-cash-conversion) | Stable | working capital; inventory; customer advance; cash conversion | FIN.2; MA and OPS when needed |
| 4 | [FIN.4 - Prepare Accounts and Forecasts for the Finance Decision](#fin4---prepare-accounts-and-forecasts-for-the-finance-decision) | Stable | profit to cash; finance projection; pro forma; forecast | MA and FDM when needed |

**Part B - Investment and value**

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| 5 | [FIN.5 - Estimate Cost of Capital and Financing Constraints](#fin5---estimate-cost-of-capital-and-financing-constraints) | Stable | discount rate; WACC; equity return; financing constraints | FIN.4; FIN.10 when needed |
| 6 | [FIN.6 - Value Capital Projects](#fin6---value-capital-projects) | Stable | capital project; NPV; opportunity cost; payback | FIN.4–FIN.5; FIN.7 for continuing value; FIN.8 when needed |
| 7 | [FIN.7 - Value Assets and the Corporation](#fin7---value-assets-and-the-corporation) | Stable | enterprise value; equity value; DCF; comparables | FIN.4–FIN.5; FIN.8 when needed |
| 8 | [FIN.8 - Value Financial and Real Options](#fin8---value-financial-and-real-options) | Stable | real option; defer; expand; abandon; binomial | FIN.5; FDM when needed |
| 9 | [FIN.9 - Compare Capital Investments and Allocations](#fin9---compare-capital-investments-and-allocations) | Stable | capital rationing, shared funds, joint cash flows, acquisition, divestment, synergy, price | FIN.2, FIN.6–FIN.8, FIN.10–FIN.12, FIN.19 and FIN.21 as needed |

**Part C - Financing, distributions and recovery**

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| 10 | [FIN.10 - Design Financing Instruments and Terms](#fin10---design-financing-instruments-and-terms) | Stable | financing construction; participant terms; loan; issue fee; maturity | FIN.2; FDM and ECO when needed |
| 11 | [FIN.11 - Select Capital Structure](#fin11---select-capital-structure) | Stable | debt equity mix; debt capacity; capital structure | FIN.5; FIN.10–FIN.12 when needed |
| 12 | [FIN.12 - Preserve Covenant Headroom and Financing Flexibility](#fin12---preserve-covenant-headroom-and-financing-flexibility) | Stable | covenant; headroom; waiver; refinancing | FIN.2; FIN.10 when needed |
| 13 | [FIN.21 - Decide How Much Capital to Retain or Return](#fin21---decide-how-much-capital-to-retain-or-return) | Stable | dividend; buyback; retain capital; payout | FIN.2; FIN.7, FIN.9 and FIN.11–FIN.12 when needed |
| 14 | [FIN.22 - Compare Financial Restructuring and Recovery Routes](#fin22---compare-financial-restructuring-and-recovery-routes) | Stable | financial distress; restructuring; recovery; interim finance | FIN.2; FIN.7 and FIN.10–FIN.12 when needed |
| 15 | [FIN.23 - Construct Financing Arrangements Across Group Entities](#fin23---construct-financing-arrangements-across-group-entities) | Stable | group financing; intercompany loan; parent borrowing; cash pool; guarantee | FIN.2, FIN.10, FIN.11; FDM.2 and ECO when needed |

**Part D - Exposure and treasury action**

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| 16 | [FIN.13 - Identify and Measure Financial Exposures](#fin13---identify-and-measure-financial-exposures) | Stable | currency; rates; credit; counterparty; financial exposure | FIN.4; FDM when needed |
| 17 | [FIN.14 - Decide Whether and How to Hedge or Transfer Financial Risk](#fin14---decide-whether-and-how-to-hedge-or-transfer-financial-risk) | Stable | hedge; forward; swap; partial receipt; residual risk | FIN.13; FIN.2 and FIN.8 when needed |
| 18 | [FIN.15 - Execute Treasury and Liquidity Decisions](#fin15---execute-treasury-and-liquidity-decisions) | Stable | treasury execution; payment; short-term investment; settlement | Selected financial decision; FDM when needed |

**Part E - Advice, renewal and continuing practice**

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| 19 | [FIN.16 - Prepare a Finance Recommendation and Return It for a Decision](#fin16---prepare-a-finance-recommendation-and-return-it-for-a-decision) | Stable | recommendation; conditional advice; evidence demand | Selected FIN results; C.11.DUA when needed |
| 20 | [FIN.17 - Refresh Financial Models and Data](#fin17---refresh-financial-models-and-data) | Stable | model refresh; changed data; revised forecast | The affected FIN result |
| 21 | [FIN.18 - Choose Whether and How to Change Corporate-Finance Methods](#fin18---choose-whether-and-how-to-change-corporate-finance-methods) | Stable | method choice; forecast comparison; trial; model improvement | The direct financial method; C.11.DUA when needed |
| 22 | [FIN.19 - Reconcile Simultaneous Corporate-Finance Work Across Claims and Horizons](#fin19---reconcile-simultaneous-corporate-finance-work-across-claims-and-horizons) | Stable | concurrent finance work; shared cash; multiple horizons | C.32.MWA; direct FIN methods when needed |
| 23 | [FIN.20 - Deliberately Continue and Change Corporate-Finance Culture](#fin20---deliberately-continue-and-change-corporate-finance-culture) | Stable | finance culture; forecast use; practice retention | C.36; MA.9 and C.11.DUA when needed |

## Links from earlier editions

### “FIN.1:4.1 - Turn the request into an answerable choice”

[FIN.1:4.1 - Identify the financial finding or choice](#fin141---identify-the-financial-finding-or-choice).

### “FIN.13:4.1 - ‘Start with the consequence that can change a decision’?”

[FIN.13:4.1 - Which consequence are you measuring, and against what baseline?](#fin1341---which-consequence-are-you-measuring-and-against-what-baseline).

# Corporate Finance Readme

## Practical entries

Start with the result you need. The entries below follow a cash shortage through funding and payment, a purchase price through the buyer's decision, competing proposals through a common fund and a changed receipt through a treasury response. Reuse adequate accounts. The short project example at the end shows where a direct calculation can finish.

The numerical cases are constructed examples. Use the Table of Contents for a known PatternID or another financial question. When entrusting work to a colleague or service, describe the financial matter and specify the calculation, judgement, decision or action you need. An authorized service may calculate a draw or carry out a payment. A valuation engagement may require the appointed valuer’s own judgement. Use the terms and actual capabilities to decide which work can be supplied by someone else.

### FIN-E1 - A profitable order leaves a day-7 cash gap

- **Situation:** An operating account establishes that an order is feasible and brings 1,200 on day 28 against incremental payments of 440 on day 0 and 100 on day 7. The whole-business baseline, after all other flows, has cash of 500 at each relevant date.
- **Question:** Which available arrangement funds the order while preserving the required cash?
- **First useful result or blocker:** Compare what the payer can use at each cutoff with the payments and reserve due then. Here that reveals a day-7 gap of 40 before any positive reserve. A response is usable only if its money arrives in time and its later payments remain fundable.
- **Start with:** [FIN.2](#fin2---assess-liquidity-and-funding-needs-by-date) for the dated cash account, then [FIN.3](#fin3---manage-working-capital-and-cash-conversion) for the customer-advance alternative or [FIN.10](#fin10---design-financing-instruments-and-terms) for financing terms. Use [FIN.15](#fin15---execute-treasury-and-liquidity-decisions) for the selected permitted action.
- **Stop or return:** Complete the comparison with a supported choice of an arrangement whose receipts are available in time and whose repayments are fundable, or explain which missing condition affects the choice. An upper bound on available funds below the amount due can settle infeasibility for the stated terms. If other arrangements are within the commission, assess what they can provide. Return when collection, reserve, fees, draw access or repayment changes.

The order requires 26–29 rig-hours. The supplied operating plan has 20 usable hours plus an available ten-hour block costing 240. Materials cost 200 and supplier service costs 100. Materials and the block require 440 on day 0; the supplier's 100 is due on day 7. Those adequate operating and accounting results give the 540 of incremental payments and a favorable contribution of 660. Finance can use them directly.

After paying 440, cash is 60. The day-7 payment of 100 creates the gap of 40. A committed facility can supply up to 80 before that payment; it withholds a fee of 3 and requires principal plus interest of 2 on day 28, after the invoice receipt has cleared under the conditions compared here. A gross draw of 43 supplies net cash 40. Alternatively, the customer has agreed to pay 96 on day 6 against 100 of the invoice, leaving 1,100 on day 28.

| Available arrangement | Cash after day-7 payment | Cash after day-28 flows | Incremental gain over the 500 baseline |
| --- | ---: | ---: | ---: |
| Draw 43, then repay 45 | 0 | 1,155 | 655 |
| Receive the agreed advance of 96 | 56 | 1,156 | 656 |

With both counterparties paying on the dates in the table, the advance provides one more unit of gain and a larger buffer. A commitment to pay 96 establishes the claim. If a delay is among the conditions the funding plan must cover, establish a way to have cash ready by the day-7 cutoff. The borrower may have to fund in advance while either outcome is still possible. A draw triggered by late notice works only if it can still settle in time. Without the customer's agreement, the proposed advance is not available to pay the day-7 obligation. If a positive reserve is required, the zero-cash facility row must change. If collection moves to day 40 but the loan remains due on day 28, its 45 repayment becomes a new gap. A positive total contribution does not establish an extension.

[FIN.16](#fin16---prepare-a-finance-recommendation-and-return-it-for-a-decision) supports the advance on the stated terms. Qualify it if agreement or timely receipt is uncertain. Check draw access for the loan or any fallback that relies on it. Treasury then uses [FIN.15](#fin15---execute-treasury-and-liquidity-decisions) under the existing authority to perform the selected action and reconcile what settled. Under the loan alternative, if collection slips to day 40, [FIN.17](#fin17---refresh-financial-models-and-data) updates the liquidity projection and returns the unfunded day-28 repayment to [FIN.10](#fin10---design-financing-instruments-and-terms). The operating contribution can remain 660 on unchanged operating grounds, but the earlier net gain of 655 must be recalculated with a feasible repayment arrangement and its cost.

### FIN-TRANSACTION - Compare an acquisition price with value and available funding

- **Situation:** An operating business is valued at 100, and the buyer is considering paying 100 for its equity.
- **Question:** What value would the buyer obtain at the proposed price, and can the purchase be funded on that basis?
- **First useful result or blocker:** A transaction comparison that includes the acquired claims and buyer's incremental effects, with any funding condition needed before the buyer can act.
- **Start with:** [FIN.7](#fin7---value-assets-and-the-corporation) if the value of the acquired interest is unresolved; [FIN.9](#fin9---compare-capital-investments-and-allocations) if that value is already supplied.
- **Stop or return:** A supported conditional recommendation can finish the advice. Return to the affected value or funding calculation when price, included claims, benefits or payment conditions change.

In FIN.7's constructed case, operating enterprise value is 100. Debt with market value 30 remains in the acquired company, and included excess cash of 10 is freely transferable after closing. With no other claim adjustment, standalone equity value is 100 − 30 + 10 = 80. That is the interest value FIN.9 uses to compare with the equity price.

The buyer-specific benefits have present value 30, while integration and other incremental costs have present value 15, on the same date, currency and after-tax basis. At price 100, buyer value is 80 + 30 − 15 − 100 = −5. At price 90, it is +5.
The +5 is a conditional financial result. [FIN.2](#fin2---assess-liquidity-and-funding-needs-by-date) uses the purchase payments and their dates in the buyer's cash account. The acquired cash of 10 becomes available after closing and cannot fund a payment due before then. If the buyer needs external funds, [FIN.10](#fin10---design-financing-instruments-and-terms) compares obtainable terms by net proceeds, availability and later payments. A material change to debt and equity mix calls for [FIN.11](#fin11---select-capital-structure); a relied-on borrowing restriction calls for [FIN.12](#fin12---preserve-covenant-headroom-and-financing-flexibility). These results can change whether the purchase is available and what financing effects enter the valuation. Count any such effect once on a matching basis.

[FIN.16](#fin16---prepare-a-finance-recommendation-and-return-it-for-a-decision) combines the value comparison with those funding results for the buyer's decision. It can return a price-conditioned recommendation or the funding condition preventing action. If the estimate of buyer benefits relies on another deal, [check what produced the earlier result and whether those conditions hold here](https://fpf.tools/FIN.9:4.4). If the expected benefits change, [FIN.17](#fin17---refresh-financial-models-and-data) returns their consequences to FIN.9. If the debt or cash included in the deal differs from what the valuation assumed, return to FIN.7 before retaining the +5 conclusion. Using the recommendation for action still depends on the assumed consents and ability to realize benefits. When the buyer needs to compare the acquisition with a capital project and a paid expansion right, use the [connected capital-use example in FIN.9](#fin951---a-project-an-acquisition-and-an-expansion-choice). It compares values at one date and funding when payments fall due.

### FIN-PORTFOLIO - Can we fund both proposals?

Compare [what we can fund together](https://fpf.tools/FIN.9:4.2). Start with what would be paid and received under the combination. Check what each payer can commit and pay at each date, including the first payment and the obligations left after it. If an advance would leave a shortfall, find how much the payer could advance on the proposed terms and check that the supplier can still do the work. If each team may commit without asking again, [test the choices they can make together](https://fpf.tools/FIN.9:4.3). A common fund that lets management pick either proposal may be too small to leave that decision with both teams.

### FIN-E3 - A currency hedge meets a partial customer payment

- **Situation:** A customer owes 100 foreign units on day 30. A physical forward requires delivery of 100 foreign units for 90 home units that day, but the customer pays only 60.
- **Question:** What does the hedge protect, and what must treasury now fund?
- **First useful result or blocker:** Compare what must be delivered with what has arrived by settlement. Price any shortfall and check that treasury can fund the purchase in time. Here, at spot 0.95 home per foreign unit, buying the missing 40 costs 38 home units. If funded and settled, current net home cash is 52 and the unpaid customer claim of 40 foreign units remains.
- **Start with:** [FIN.14](#fin14---decide-whether-and-how-to-hedge-or-transfer-financial-risk) for the combined receipt and hedge; [FIN.13](#fin13---identify-and-measure-financial-exposures) if the underlying exposure or remaining claim is unclear.
- **Stop or return:** Settle through [FIN.15](#fin15---execute-treasury-and-liquidity-decisions) only with the required funding and authority. Reassess the remaining claim and future protection after the customer payment and forward settlement.

With the full customer receipt, the forward exchanges the 100 foreign units for 90 home units. FIN.14's partial-receipt case keeps the customer's outstanding claim separate from the forward's unchanged delivery obligation. The receipt supplies 60, so treasury must obtain the other 40. Buying them at 0.95 requires 38 home units; purchase and forward settlement together give 90 − 38 = 52 of net home cash.

That net amount does not supply the money needed before the currency purchase. [FIN.2](#fin2---assess-liquidity-and-funding-needs-by-date) checks usable funds at that time. In FIN.15's continuation, only 20 home units are usable, leaving a funding need of 18. Treasury needs a funded purchase or must return the execution problem through the provider's supported recovery and the relevant decision authority. Entering a purchase instruction does not establish delivery.

After the purchase and forward settlement, use FIN.15 to reconcile the amounts and dates. The unpaid customer claim of 40 remains unless a separate event changes it. [FIN.17](#fin17---refresh-financial-models-and-data) carries the partial payment into the cash and exposure accounts; FIN.13 and FIN.14 use the remaining claim, its expected collection and existing protection to decide whether future protection needs changing.

FIN.15's [funded continuation](#fin1552---complete-the-partial-receipt-hedge-with-actual-interim-finance) makes the remaining steps explicit. With the stated zero reserve, no other flows, 20 opening cash and an attainable draw of 18 before purchase, the currency purchase leaves home cash zero. The forward then supplies 90; repayment of 18.50 leaves 71.50. The net increase of 51.50 is the original contribution 52 less finance cost 0.50, and the customer still owes 40.

Before entering a new hedge, FIN.14's [comparison of fixed and optional protection](#fin1451---compare-a-fixed-amount-a-smaller-amount-and-optional-protection) shows how another collection amount can change the preferred design. That comparison does not cancel the already contracted forward in this entry. When the exposure changes, check the rights and available modification terms of the existing contract.

### FIN-FUNDING - Develop financing that is not yet an offer

- **Situation:** A worthwhile activity needs money before it generates receipts, and the currently offered finance does not fit its amount, dates or risk.
- **Question:** Can a different combination of contributions and financial terms make the activity worth financing for the required participants?
- **First useful result:** A connected financing proposal with each participant's contribution, financial consequence and unresolved commitment; or a reason to change the activity or stop.
- **Start with:** [FIN.10:4.1.1](#fin10411---recover-the-participants-from-what-the-financing-must-accomplish). Find the payment or risk still uncovered. Who could cover it, on what dates and for what benefit compared with their other options? Look for terms that could work for all the necessary parties. In §5.4 the gap after the largest bank loan is exactly the most the customer can advance. The customer sets a minimum discount for advancing that amount. The cash the manufacturer insists on keeping after repayment limits the discount it can give. Together those two limits give a range of prices to negotiate. Section 5.5 separates the equity for a trial from two prospects for deployment. An investor might only consider funding it later or might commit now to fund it on stated terms.
- **Stop or return:** A sufficiently explained negotiating proposal can finish the analysis. Return when a participant's alternative, available amount, risk condition or closing time changes. Count funds as available only when their amount, timing and access conditions support that use.

### FIN-GROUP - Build the financial connections between companies

- **Situation:** One subsidiary has surplus money and another needs capital, or a new funding arrangement would move claims between the parent, subsidiaries and external providers.
- **Question:** Which arrangement supplies the needed funds while preserving the participants' own obligations and an acceptable distribution of benefit and risk?
- **First useful result:** A financing design with entity cash paths, internal and external terms, loss consequences and a feasible transition.
- **Start with:** [FIN.23](#fin23---construct-financing-arrangements-across-group-entities). Trace each entity’s payments and available funds by date. Compare where borrowing or support could sit, who would bear a loss and what transfers the terms permit. Its internal-loan case constructs the transaction and then revises it when the lender's own cash horizon changes.
- **Stop or return:** Use an adequate existing transfer directly. Return when ownership, service capacity, restrictions or support changes; use FIN.19 for any resulting change to the organization of finance work.

### FIN-E2 - Value a project before arranging its funding

- **Situation:** A project pays 1,000 now and returns 600 at the end of each of two years. These are complete incremental after-tax operating cash flows, with no terminal value.
- **Question:** Does the project add financial value at a matching annual required return of 10%?
- **First useful result or blocker:** Discount the incremental cash flows to one date at the matching rate and sum the signed amounts. Here FIN.6 gives NPV 41.32 on these grounds. This completes the stated value calculation; it does not provide the initial 1,000.
- **Start with:** FIN.6. Use FIN.5 if the required return is unresolved and FIN.2 if the next question is payment capacity.
- **Stop or return:** Return when cash, timing, risk basis or a competing capital use changes the answer.

# Corporate Finance Principles Framework Architectural Reference

## FIN.Reference:1 - Problem frame

Use this language when a corporate-finance analyst, treasurer, CFO or manager must answer a financial question about the corporation's investments, funding, liquidity, exposures, distributions or recovery. It assumes ordinary familiarity with financial statements, amounts, percentages and dates. Additional mathematical, market or institutional knowledge is stated with the methods that need it. It explains the financial relations of the activity, how their units and warranted claims are constructed, and methods for obtaining, choosing and revising financial arrangements.

The governed field is corporate finance. Investor portfolio selection, prudential banking, a complete legal or accounting manual and the broader economics of exchange are outside this edition. A formal valuation, tax conclusion, regulated action or legal process is subject to the professional requirements that apply to the engagement.

### FIN.Reference:1.1 - The activity and the financial relations that make it possible

An organization acquires resources and rights, performs work and supplies results. Those activities have different cash dates and uncertain consequences. Equipment may be paid for before it can produce; customers may receive service before paying; a development programme may consume money without yet having a saleable result. Corporate finance investigates and changes how the organization obtains command over resources through time, shares the resulting gains and losses, and sustains the payments and choices on which its activity depends.

The subject therefore includes both the economic activity and its financing relations. A loan changes who supplies money and what the borrower must later pay; equity changes participation in the residual results and may change control; a guarantee changes who bears a specified failure; a customer advance connects finance with a promised delivery. The resources, work and customer benefit still have to be obtained. Finance can enable their provision, change its scale or timing, and expose an unattractive plan. Issuing a claim alone does not produce the promised business result.

Investment, financing and retention belong together for this reason. Investment commits resources to future consequences. Financing determines whose resources can be used now and which later claims or constraints follow. Retention keeps money inside the organization for specified uses or flexibility; distribution changes the money and claims left with its owners. Each changes the others' possibilities. A valuable investment can remain unfunded, an affordable loan can finance a poor investment, and a distribution can consume the protection that made both appear feasible. FIN.6, FIN.10 and FIN.21 retain their different questions while returning these dependencies to one another.

The organization and the interest being evaluated must be identified. A shareholder's residual value, a creditor's expected recovery, a subsidiary's ability to pay and a customer's continuity of supply can move differently. FIN.1 helps identify whose objective and constraints govern the choice. Maximizing an identified financial value can guide a decision under that criterion. Respect the rights of other parties and account for material consequences that the chosen value does not adequately measure. A business need not grow continuously to have a corporate-finance problem: maintenance, contraction, transfer of ownership and orderly exit also require capital and payment choices.

### FIN.Reference:1.2 - How financial objects and units arise

Begin with who can do what, who must provide what, and what events change those relations. An agreement or applicable rule can create an obligation, an ownership interest or an option. Its description records or helps constitute that relation under the relevant institutions. A copied loan record does not create another loan. A forecast receipt describes an expectation; a contractual receivable identifies a claim; a settlement changes positions. [FDM.1 through FDM.4][FDM] develop these distinctions when they are unresolved. FIN uses them to construct a financial alternative rather than treating every number in a workbook as interchangeable money.

The important units follow from the question and the mechanism:

| Financial unit | How it is obtained | What its abstraction leaves open |
| --- | --- | --- |
| Usable cash and a funding need | Identify the payer, currency and payment time; apply the restrictions on that money and the dated receipts and payments; compare the balance with the required reserve in FIN.2. | An annual net inflow or group balance may hide the paying entity's shortfall. |
| A capital project and its incremental cash | Delimit the changed activity and a feasible continuation, including shared effects, displacement, investment and endings in FIN.6. | A departmental budget boundary need not contain the project's full economic effects. |
| A financial claim | Recover the holder, obligor, amount or payoff rule, priority, conditions and relevant rights; project their events through FDM and FIN.10. | Face amount, promised payment, expected receipt and value answer different questions. |
| Operating, equity or other claim value | Select the interest, date, currency, continuation and risk basis; value its consequences through FIN.5 through FIN.8. | A value estimate supplies neither a purchase price acceptable to both parties nor money at closing. |
| Financing capacity | Derive service and access under a stated operating path, claim structure, dates and adverse conditions in FIN.11 and FIN.12. | Capacity changes when collateral, information, terms, business exposure or provider willingness changes. |
| A financial exposure | Select whose outcome and horizon matter, then trace how a specified cause changes that outcome in FIN.13. | Equal sensitivities can still conceal different settlement dates, counterparties or severe outcomes. |
| A group financial account | Select entities for the receiving question, retain their claims and connect cash through warranted transfer and support relations in FDM.2 and FIN.23. | A common owner or a consolidated total supplies no missing intercompany financing. |

These units can require construction. A project can be a combination of production, delivery and support changes; debt capacity can emerge after a customer commitment changes repayment risk; a group funding route can be created by an intercompany agreement. To check which companies and transactions to include, try changing a claim or a payment date while keeping the reported total fixed. If this changes the answer, its grounds or what anyone can do, show the affected amounts separately. Adding a company to a comparison can change whose claims count. Moving cash between companies requires an actual transfer route. Consolidating them in one model can be useful for group value while concealing whether the payer can settle on time. Choose the entity boundaries from the rights and uses the question concerns, and the model detail from the differences that could change the answer at those boundaries.

Financial amounts also need their measurement conventions. A stock belongs to a date; a flow belongs to an interval or event. A percentage needs its denominator and period. A currency translation, a conversion transaction, an inflation adjustment and discounting have different purposes. For example, translating a foreign receivable into reporting currency does not acquire the currency needed for tomorrow's payment. FIN.4 preserves these meanings when it connects accounts; FIN.5 preserves them when it compares value through time and risk.

### FIN.Reference:1.3 - What financial knowledge can warrant

Different grounds support different conclusions. The cash roll-forward is an accounting identity on a defined boundary: opening cash plus inflows minus outflows equals closing cash. It can reveal an omitted event or inconsistent account, but balanced arithmetic cannot show that a customer will pay. Contractual and institutional knowledge establishes which obligations, permissions and claims apply. Observations of production, customers and markets support estimates whose applicability can change. FIN.4 and FIN.17 keep those sources connected without turning a planning target into a fact.

Valuation adds conditional theoretical reasoning. An opportunity cost compares the forgone attainable use. Discounting relates dated consequences on a specified pricing basis. Replication can determine a contingent claim's price when the required trades and assumptions are available; a nontraded business opportunity instead needs qualified operating expectations and risk treatment. A debt's promised yield, an investor's required expected return and management's acceptance threshold are not the same quantity. FIN.5 and FIN.8 explain the different constructions and their limits. More elaborate mathematics cannot supply missing market access, probabilities or rights.

A design conclusion has another burden: it proposes an arrangement whose conditions must fit together. The corporation may prefer delayed repayment while the provider needs early liquidity. An owner may accept loss exposure in exchange for future participation; a customer may advance money for a price or delivery advantage. The designer must establish a plausible intersection of these interests, cash capacities, information and rights, and identify whose commitments the proposed arrangement needs. Before relying on the financing as available, establish that those commitments are in force. FIN.10 explains this construction. A good model of one party does not establish the other party's acceptance.

Practice can change the knowledge as well as its inputs. Repeated late collections may undermine the assumed customer behaviour; a provider's refusal may expose an overlooked condition; a guarantee call may reveal a shared cause of losses; users may suppress bad forecasts when forecasts are used as performance promises. FIN.17 updates the affected result, FIN.18 compares the method that produced it, and FIN.20 addresses how the practice is learned and used. One adverse outcome the forecast allows cannot by itself refute it. A verified payment outside a limit claimed to hold in every case can refute that limit if the stated conditions held. One successful closing does not establish that a financing design generalizes. The useful test follows the claim: calculation, institutional applicability, prediction, executable arrangement or improvement in decisions.

### FIN.Reference:1.4 - Analysis and construction inform one another

Financial analysis follows an arrangement toward its consequences. Construction works from a needed consequence toward arrangements that might obtain it, then follows each proposal forward again. A date-specific funding need can lead to a changed delivery schedule, a customer advance, staged investment, new equity or debt with different service terms. Their consequences include fees, risk, ownership, foregone uses and the ability to continue after an adverse event. The same knowledge that explains why an offered loan fails helps design a better proposal; it does not guarantee that such a proposal is obtainable.

FIN.3 can change the commercial and operating cash cycle. FIN.8 can compare acquiring, creating or preserving a later choice. FIN.10 can construct financing terms with prospective providers. FIN.11 can change the financing policy and its transition. FIN.23 can change the location and connections of claims across entities. FIN.22 can reconstruct a continuation when the present claims no longer fit viable activity. The results can also require further work from those designing the product, operating system or ownership arrangement. An existing result or financing arrangement can already answer the question.

The disciplined connection is between explanations and reusable practice. Knowledge of cash, claims, valuation and uncertainty constrains what each method may infer. The method makes that knowledge usable in a particular choice or intervention. Its application exposes failed assumptions and missing relations, which can revise the explanation or the way of working. Changing a forecast model, an instrument or a treasury arrangement can preserve this corporate-finance subject while changing its methods. Replacing the subject with investor portfolio selection or prudential banking would require those fields' own questions and knowledge.

This combination makes it possible to reason about financial value, dated ability to pay and the distribution of consequences together. A single binding term or sufficiently strong financial bound can settle a particular decision. When several contributions are needed, show how their dates, rights and consequences fit together. It also makes finance useful within wider management: operating and strategic work supplies attainable activities; finance returns their funding requirements, financial trade-offs and possible financing constructions. A returned financial constraint can require a different activity. Using accounting, economic or legal knowledge for that exchange does not make those entire disciplines parts of FIN.

## FIN.Reference:2 - Problem

A corporation can be profitable and unable to pay, buy a valuable business at a destructive price, hedge a currency while retaining collection risk, or improve one financial model while creating incompatible commitments elsewhere. The difficulty is often the connection between valid local calculations and the choice they are meant to support.

A usable financial answer connects those consequences to the arrangement that produces them. Practitioners construct accounts and values, develop financial terms, compare capital uses, design protection and group financing, and prepare recommendations. Treasury uses its methods to execute permitted actions and reconcile their effects. When an attractive action is unavailable, the work can return to the financial or operating construction that determines availability.

## FIN.Reference:3 - Forces

Financial work balances value, payment continuity, risk, flexibility, control, evidence and limited attention. For a routine decision, keep the analysis proportionate and apply the institutional conditions that govern it. Which differences could affect the result, its grounds or someone’s ability to act? Restore them before using a simpler account (§1.2). Include any detail the engagement requires. Uncertainty can justify a range or a conditional recommendation.

## FIN.Reference:4 - Solution

Enter through the missing useful result. Cash and account methods are FIN.1 through FIN.4; value and allocation are FIN.5 through FIN.9; financing terms, policy and constraints are FIN.10 through FIN.12; group financing is FIN.23; retention and recovery are FIN.21 and FIN.22; exposure and execution are FIN.13 through FIN.15; advice and continuing practice are FIN.16 through FIN.20. The Parts group these contributions for reading. A pattern can be used in several combinations.

When combining results, preserve their material common conditions: corporation and claimant perspective, financial positions, baseline, currency and units, valuation and payment dates, tax and risk treatment, and access to the same money or capacity. Do not count one receipt, benefit or available facility twice. A valid set of local calculations may still fail this joint condition.

The acquisition and divestment profile is a bounded use of FIN.9. FIN.7 supplies the interest's standalone value; FIN.9 adds price, combination or separation effects and the remaining business; FIN.10–FIN.12 supply financing conditions where needed. This is a financial transaction comparison, not the whole acquisition process.

An adequate supplied result can be used directly. FIN.16 connects completed results to a receiving decision when a direct result is not already enough.

Also ask what larger work a present operation performs when that connection is unclear. In FIN.2's example, solving for a loan's gross draw performs part of sizing the financing, and that sizing performs part of constructing the dated payment plan. The payer, fee, reserve and availability conditions connect these operations. [FPF B.1.5.EW][EW] helps recover such a connection and identify a constituent operation to learn, obtain or correct. The bank's later transfer and another person's use of the completed forecast have their own relations to this analytical work. Use an already understood connection directly.

### FIN.Reference:4.1 - Let the financial relation select the return

Use the rows that match the results you need. Each row shows how another method uses a result and what can change its adequacy.

| Current difficulty | Contribution and use | A change that returns the work |
| --- | --- | --- |
| A proposed activity has unexplained monetary consequences | MA supplies the needed resource and operating account; FIN.4 translates its events into the financial view, and FIN.6 compares the incremental activity. | A change in scope, capacity or customer terms changes the cash construction, even if the spreadsheet still balances. |
| Value appears attractive but money is unavailable | FIN.2 specifies the dated need. FIN.10 constructs or compares funding. FIN.3 and FIN.8 can change the cash cycle or staging. FIN.9 then compares the resulting whole alternatives. | The new agreement changes delivery, ownership, future service or access. Recheck value and feasibility on the new terms. |
| Several uses depend on the same funds | [FIN.9 §4.2](https://fpf.tools/FIN.9:4.2) combines the cash flows. FIN.2 checks what each payer can cover. Use FIN.9 §4.3 to test whether all promised choices can stay open. | An earlier commitment can preclude a later one. Use [FIN.19](https://fpf.tools/FIN.19:4.4) to compare remedies, including a change to who can reserve funds. |
| Debt appears cheaper than equity | FIN.11 compares supported financing policies, with FIN.5 re-estimating their risk and valuation effects. | Additional debt changes service, incentives, restrictions or investment; the old rates and operating forecast may no longer fit. |
| Several companies need a different way to fund their activity | FIN.23 constructs where claims sit and how money and support connect the entities; FIN.10 supplies missing terms and FIN.11 the policy comparison. | Restricted upstream cash, a minority interest or correlated shortfalls changes the proposed structure, even with unchanged group leverage. |
| A price hedge leaves a cash or credit problem | FIN.13 identifies the relevant outcome; FIN.14 evaluates the underlying activity and protection together; FIN.2 carries their interim funding. | A partial receipt, collateral call or unavailable offset reopens the affected terms and payment path. |
| The present obligations cannot be sustained | FIN.22 compares viable operating continuations, interim finance and claimant recoveries; FIN.10 and FIN.23 can supply proposed new financing relations. | A necessary claimant rejects the terms or interim money cannot arrive; a favorable total recovery remains a conditional result. |
| A sound calculation fails to change the work | FIN.16 makes the recommendation usable; FIN.19 resolves interacting commitments; FIN.20 addresses persistent use and transmission. | A missing authority, information path or learned practice calls for its own remedy rather than another valuation. |

The boundaries of knowledge matter to each return. A known payment date may permit a direct calculation. A disputed forecast needs a qualified estimate or conditional range. A missing agreement needs construction and negotiation. An unavailable performer or legal permission needs that particular support. Use FIN.18 to address a shortcoming or pursue an attainable gain worth the change. A new input alone can leave the method sound.

## FIN.Reference:5 - Archetypal Grounding

FIN-E1 supplies the whole first-use case. The operating plan and incremental account are already adequate. FIN.2 exposes the gap hidden by the positive contribution; FIN.3 compares an agreed advance with the available loan; the treasurer uses FIN.15 to perform the selected permitted action. For the loan alternative, if collection moves to day 40, repayment on day 28 becomes unfunded. FIN.17 helps the analyst reconsider the financing recommendation while retaining unaffected operating grounds.

The language also reaches a different result when the financial question changes. FIN.6 calculates positive project NPV without claiming funding. FIN.9's acquisition has equity value 80, additional benefits 30 and costs 15: a price of 100 gives buyer value −5, while 90 gives +5. FIN.22 compares the same expected recovery at different dates.

A new venture presents a different construction. It may have no dependable receipts from which to service a conventional loan. FIN.10:5.5 shows how staged equity can finance a useful first result while retaining uncertainty about later funding. FIN.8 values only the later choices the resulting terms preserve. Optimistic sales estimates cannot replace the missing first commitment.

For a group, the same total money can support different claims and different losses. FIN.23:5 constructs an internal loan together with external funding, compares both participants with their outside alternatives, and then changes the design when the lending subsidiary needs its own money earlier. FIN.23:5.1 changes the creditor's claim location while retaining the assets. These cases change the object and the operative financial relation; they cannot be reduced to choosing the cheapest rate in the order example.

## FIN.Reference:6 - Bias-Annotation

The corporation is the usual receiving perspective, but its owners, creditors, employees, customers and providers can bear different consequences. Name those interests and applicable constraints when they change the question. Public-company market evidence may not transfer to a private firm; consolidated accounts may not establish local access to cash; one jurisdiction's financing rule may not apply elsewhere.

The numerical cases use stipulated terms. For a corporate decision, use current facts about the corporation and the terms that apply to it.

## FIN.Reference:7 - Conformance Checklist

What result is sought? Which corporation and whose claims matter? Check that each method supplies its promised result on stated grounds. For combined results check the joint conditions in FIN.Reference:4, including payment dates and shared resources. For a proposed action, check the institutional facts and identify any gaps. Distinguish recommendation, decision and execution where relevant.

Reconstruct the decisive step with the sources available to the next practitioner and the preparation assumed in §1 and the method. Vary a premise. Explain what changes in the answer, grounds or available choices, or why they hold.

Use each pattern's checklist to examine its narrower claim. A completed direct use does not require evidence for every other pattern.

## FIN.Reference:8 - Common Anti-Patterns and How to Avoid Them

Even with a profit, check usable cash at each payment date (FIN.2). Before comparing value with the price, adjust for the claims and assets included in the purchase (FIN.7 and FIN.9). Trace what each party still owes if a receipt falls short while a hedge remains in force (FIN.14). For a new template, work out which financing choices its intended user could still justify from the figures, terms and other information available before commitment. For a claim about a change in practice, trace what the participants used and did (FIN.20).

Start with an adequate existing question and account, and obtain only the missing contribution.

## FIN.Reference:9 - Consequences

The financial result can change a decision by establishing a dated shortage, value threshold, price, financing condition, residual exposure or settlement. The language also permits a supported continuation or a bounded unresolved condition.

The cost is explicit attention to assumptions, dates and effects that a familiar summary can omit. Include that detail where it affects the answer, its grounds or what the parties can do, and where the engagement requires it.

## FIN.Reference:10 - Architectural Rationale

A financial comparison may need a cash-conversion calculation, discounted project cash flows or a reconciliation of instrument proceeds. The financial methods supply these results. They can use the resource accounts, financial positions and operating plans provided by Management Accounting, Financial Domain Modeling and Operations Management.

Separate patterns distinguish value, allocation, funding and execution because the same case can obtain one result and fail another. FIN.10 owns construction of financing terms; FIN.23 owns the arrangement of financing relations across entities. FIN.19 remains the method for organizing interacting financial work. A different borrower or guarantee can change claims without changing the treasury team, while a new approval procedure can change work without changing any debt. In acquisition and divestment comparisons, FIN.9 combines supplied valuations with the price, transaction effects and financing conditions. Distributions and distress retain their own questions about claims and feasible capital routes.

## FIN.Reference:11 - SoTA-Echoing

The current professional line used here combines corporate investment and valuation, treasury practice, explicit financial positions and decision-specific accounts. The [CFA 2026 readings][CFA-CAPITAL] contribute finance methods and their comparison limits; [AFP's treasury specification][AFP] contributes the breadth of cash, provider, funding and control responsibilities. These sources show which responsibilities the profession recognises. To judge the effectiveness of a particular implementation, examine evidence about its performance.

[OpenStax's 2026 second edition][OS-STRUCTURE] provides accessible capital-structure and cost-of-capital explanations. The [IVSC overview][IVSC] identifies valuation concerns without supplying the full requirements of a particular engagement. The [World Bank's 2022 workout toolkit][WB-WORKOUT] is a substantive recovery-method source; current local law and the agreements in force determine available routes.

The language adopts these financial contributions and connects them through the dates, claims, feasible choices and intended use of each result. Reconsider the affected method when professional knowledge or institutional conditions change, or when a case reveals a consequential omission.

Financing design also requires a provider's and other participants' perspective. Damodaran's historical [financing-details chapter][DAM-FINANCING] connects cash matching with information and incentives. [World Bank PPP guidance][WB-BANKABILITY] provides a developed financing case in which risk allocation changes debt capacity and equity needs; its public-project setting does not establish a universal corporate-financing prescription. FIN.10 combines these questions with ECO's construction of exchange and its own financial examples.

Steve Baseby’s article for the Association of Corporate Treasurers (ACT, see FIN.Sources §2) distinguishes where a group borrows and who supports the debt. [OECD's 2022 Chapter X][OECD-FIN] distinguishes the transactions and participant consequences of internal finance. FIN.23 uses those distinctions without treating a funding structure as universally cheapest or that chapter as current law in every jurisdiction. One participant in [ACT’s 2025 cash-management discussion][ACT-CASH-2025] reported that subsidiaries attached less importance to accurate forecasts after pooling began. For another group, start with a member’s payments or funding needs (FIN.23 §4.1). Who, if anyone, prepares a local cash forecast now? Trace where it goes and what anyone does with it. Under the proposed pool, who would prepare and use a forecast and who would bear the cost of an error? Trace an error to the payment it could affect. What check would reveal it in time to act, and who would have reason and authority to make it? For a question about the participants’ intentions, use their plans or ask them where needed. Compare those expectations with evidence of their actual checks.

## FIN.Reference:12 - Relations

| Supplying language or method | Contribution used here | When to obtain it |
| --- | --- | --- |
| [Management Accounting, MA 1.0][MA] | Resource and cost accounts, capacity and assignment meanings, reporting–cash reconciliation, purpose-qualified forecasts and account use. | A required accounting result is missing or its meaning is disputed; primarily FIN.3–FIN.4, with reuse elsewhere. |
| [Financial Domain Modeling, FDM 1.0][FDM] | Parties, financial positions, conditional instruments, descriptions and actual event effects. | A financial object's meaning or effect is unresolved; particularly FIN.1–FIN.2, FIN.8, FIN.10, FIN.13–FIN.16 and FIN.23. |
| [Operations Management (OPS)][OPS] | Feasible operating plans, capacity and service consequences; coordination under existing authority. | A financial alternative's operating feasibility or allocation of work and resources is unresolved. |
| [Organization Change Engineering (OCE)][OCE] | Changes to organizational responsibilities and decision rights. | FIN.19 exposes a needed change to that arrangement. |
| [FPF B.1.5.EW][EW] | Recovery of how constituent actions perform encompassing work. | A calculation or another local operation is known, but its place or needed conditions in the financial work remain unclear; FIN.2 gives an example. |
| [FPF C.11][CHOICE] and [FPF C.11.DUA][DUA] | Choice among available alternatives; appraisal of advice and evidence demands by receiving use. | The local choice or the value of advice or demanded inquiry needs that general method. |
| [FPF C.32.MWA][MWA] and [FPF C.36][CULT] | Several interacting structures of practice; cultural continuation and deliberate change. | FIN.19 or FIN.20 needs the corresponding reusable method. |

[Economic Reasoning and Coordination (ECO)][ECO] remains an external supplier. ECO.3 explains creation of an exchange from separate plans; ECO.4 connects dependent commitments; ECO.5 constructs terms around information, participation and subsequent choices. FIN.10:4.1.1 through FIN.10:4.1.3 apply those contributions to net finance, service, financial claims and closing. FIN.23 uses that financial construction across entities. Obtain the general economic operation when it is missing; the FIN account supplies the financial consequences and conditions that those general operations need here.

Reopen a dependency when its supplying result or the receiving use changes materially; unchanged adequate results remain usable.

For source qualifications, citation and edition information, see the [Sources and Edition Notes](#corporate-finance-principles-framework-sources-and-edition-notes).

## FIN.Reference:End

# Part A - Cash and decision accounts

## FIN.1 - Frame the Corporate Finance Decision, Corporation, Jurisdiction, and Time

**Type:** Method

**Status:** Stable

### FIN.1:0 - Use this when

A request such as “can we afford this?” or “is this good for the group?” admits several financial answers. Identify the finding the recipient needs or the choice they face, the paying or benefiting corporation, the horizon and the constraints before choosing a calculation. If these are already sufficient, enter the needed financial method directly.

### FIN.1:1 - Problem frame

Corporate finance includes value, financing, liquidity, risk and distributions. This pattern governs the financial question being answered within that field: whose choice and consequences are being assessed, at what date, for what use. It does not determine a corporation's legal identity or replace its authority arrangements.

### FIN.1:2 - Problem

An analyst may value an enterprise when the question concerns the price of an equity interest, use group cash for a subsidiary payment, or present an attractive recommendation as if someone had authorized it. Correct arithmetic then answers the wrong question.

### FIN.1:3 - Forces

Keep the first question usable and small while retaining party, time and institutional differences that can change the answer. Respect several affected interests without hiding their conflicts in an unspecified “company benefit”.

### FIN.1:4 - Solution

If the action, alternatives, parties and comparison basis are already adequate, use the needed Method directly. The work below resolves ambiguities that could change that use.



#### FIN.1:4.1 - Identify the financial finding or choice


Start with the requested finding or the action someone could take, refuse, change or postpone. If the request is vague, follow the proposed transaction with the recipient from the first commitment to the last payment. If there is no proposal yet, start with what the recipient wants to do or establish. Trace which payments, claims or opportunities it depends on and when. Identify what they must establish along the way and what would rule out the proposal or change the terms they seek. One binding constraint can rule out a proposal on its present terms. Where several limits apply, check that one and the same alternative meets them together. For instance, “Can we afford the acquisition?” may concern value relative to price, payment at closing, subsequent debt service or a better use the purchase would displace. If the buyer can change the terms, check what changes in each answer the buyer needs.

Identify the alternatives the decision maker can actually choose. Include continuing without the proposal when that course is permitted and workable. A baseline for measuring consequences can describe what would happen without an action even where existing obligations rule out choosing that course. An alternative should describe enough action to have consequences: “build” needs a scope and timing; “wait” needs a way to retain access; “do nothing” may still require maintenance, contractual payments or eventual closure. Do not make the proposed action look attractive by comparing it with a fictitious frozen business. FIN.6 constructs incremental project cash against the feasible baseline; FIN.8 develops decisions that can change after information arrives; FIN.9 compares whole combinations.

Distinguish a decision variable from a forecast assumption. A price the buyer can negotiate, a quantity management can choose and an exchange rate management cannot set play different roles. If the financial answer depends on an action, keep that action in the corresponding alternative. For example, a cost saving requiring integration expenditure is not already present in the acquisition's unchanged operating forecast.

State what counts as a better financial result for this question. Increased total operating value, a better equity purchase, timely payment and a smaller exposure are different gains. A profit target or return ratio can be a useful constraint or diagnostic without representing the whole objective. A project can raise reported earnings while consuming cash and destroying value; a distribution can improve a shareholder's immediate receipt while reducing creditor protection. Establish the criterion and binding constraints for that decision. Where material effects on employees, customers or others are not adequately represented in the financial account, preserve them for the responsible decision instead of assigning them an unexplained zero or silently inventing monetary weights.



#### FIN.1:4.2 - Identify whose consequences and which interest are at issue


Follow the proposed action to the entities that pay, receive, own, owe or bear its consequences. The group, parent, subsidiary, seller and ultimate owner need not have the same answer. For a project carried out by a subsidiary, separate its operating effects from transfers to the parent. In a purchase of shares, identify the interest obtained, the obligations remaining in the company and the amount paid to the seller. FIN.7 supplies the value of that interest; FIN.9 supplies the buyer's comparison including price and transaction effects.

Use the [FDM.1 through FDM.2][FDM] procedures when a position or grouping is unclear. FDM.1 recovers the right or duty from the terms and relates it to the records. FDM.2 distinguishes the criterion for belonging to a group from the relation permitting or requiring support. Their result can establish, for example, that a guarantee gives a creditor a conditional claim while providing the debtor no cash before tomorrow's payment. Reuse a sufficient result; finance framing need not reconstruct the legal account.

Choose the boundary that fits the receiving question, and retain a second boundary when it could change the conclusion or its scope. A transfer between two wholly included entities may cancel in a group cash total, yet tax, restrictions, minority interests, fees or timing can prevent cancellation for the decision at hand. Eliminating a group entry does not establish that the cash can move. Conversely, charging the group for an internal payment while also counting the recipient's full external cost can count the same resource twice.

When several claimant perspectives matter, show how they differ. An action that transfers value from existing lenders to shareholders is not thereby an increase in the underlying business's value. A negotiation can legitimately concern the division of value, but the analyst must identify it as that question. This is especially consequential for leverage, distributions and restructuring; FIN.11, FIN.21 and FIN.22 supply the selected financial work.



#### FIN.1:4.3 - Set a comparison basis that the next Method can use


Fix the baseline, valuation date and information date. A baseline can measure a difference even if it cannot be chosen. Compare attainable continuations when choosing. The valuation date is the date to which values are brought. The information date says which facts and estimates were available. A later successful outcome does not make an earlier risky decision risk-free, and an updated forecast must not silently replace the earlier basis when explaining that decision.

Choose a horizon long enough to capture consequences that can change the choice. Separate the action deadline, operating life, financing maturities and comparison endpoint. An eighteen-month project may create a six-month covenant problem. A five-year forecast may leave a valuable continuing business, assets needing disposal or commitments beyond year five. FIN.6 supplies finite-ending cash; FIN.7 supplies a supported continuing value; FIN.9 makes unequal-lived alternatives comparable. Truncating the table does not end the activity.

Choose the currency and price basis for the receiving use. Identify whether a future amount is in then-current prices or in constant purchasing power. Match the FIN.5 required return to that basis, and retain relevant exchange-rate effects when receipts and payments use different currencies. Translating every amount at today's spot rate may describe current exposure; it does not establish the future conversion cash of an unhedged project. FIN.13–FIN.14 supply the exposure and hedge comparison when needed.

Identify the tax perspective and the institutional conditions that could change the action. Relevant questions include who bears or can use a tax effect, when it occurs, whether cash is restricted, and which consents or covenants bind the contemplated action. Use adequate supplied legal, contractual and tax interpretations. If an institutional condition is unresolved, state the question, such as whether the acquiring entity can use a particular deduction in the forecast period. A generic jurisdiction label cannot supply that answer.



#### FIN.1:4.4 - Connect the work in the order required by the decision


Select Methods by the result missing from the current comparison. FIN.4 supplies the account or projection; FIN.5 supplies a matched required return; FIN.6 supplies incremental project cash and value; FIN.7 supplies an asset or interest value; FIN.8 supplies a contingent strategy; FIN.9 compares their uses together. Adequate supplied results can enter at any of these points with their conditions intact.

Use FIN.2 for dated liquidity and FIN.10–FIN.12 to develop and assess financing possibilities for the corporation. Funding and valuation can interact: a proposed debt policy affects the return calculation, while a value estimate can affect financing weights. Make the provisional policy explicit, calculate its consequences and return to the policy decision if they make it infeasible or unattractive. Do not let a spreadsheet balancing amount silently select a loan or let a preferred valuation silently select the rate producing it.

Several conclusions can properly coexist: “positive operating NPV,” “not fundable at closing on these terms,” and “fundable if payment is deferred at this additional cost.” FIN.9 can compare the revised whole alternative once the terms are obtainable. FIN.16 combines the warranted contributions for the receiver. The recommendation must say which conditions belong to which alternative; a mixture of the best features from mutually incompatible alternatives is no feasible recommendation.



When the missing result is an arrangement rather than another estimate, keep that construction in the question. FIN.10 develops contributions and terms with potential financiers and other parties; FIN.23 develops their location and connections across a group. Return their changed service, ownership, risk and commercial conditions to the original choice. The absence of a suitable current offer is evidence about today's available set, not yet a conclusion that no worthwhile financing proposal can be constructed.

#### FIN.1:4.5 - Decide how much unresolved detail matters now


Inspect the uncertainty that could change the next action or warranted claim. If a payment cutoff is decisive, establish the cutoff and usable money before building a detailed terminal valuation. If all plausible values exceed a proposed price but a particular financing condition blocks closing, valuation precision may have little immediate value. If the price is close to the range, a focused inquiry into a sensitive operating assumption may be worthwhile.

[FPF C.11.DUA][DUA] supplies the fuller comparison between further inquiry and a feasible continuation: what attainable answer could improve the decision, when it would arrive, and what it costs or displaces. Its method also distinguishes a sensible investigation from a currently binding evidence requirement. Use that contribution where inquiry itself needs a decision.

Stop framing when the next financial Method has a usable question, adequate inputs or explicit dependent uncertainties, and a receiving use. Return a conditional result where that is the best warranted answer. An analyst's recommendation, an authorized decision and actual execution remain distinct even when routine delegated authority makes them occur close together. Reopen the frame when the alternative, entity, claimant, horizon or purpose changes.

### FIN.1:5 - Archetypal Grounding

A subsidiary owes 70 tomorrow and has 40 usable cash. Its parent has 100. The question “does the group have enough cash?” can be answered yes on aggregate, yet the subsidiary is short 30. Use FIN.2 to establish whether the subsidiary can receive a permitted transfer in time, subject to any restrictions. If a valid transfer of 30 is available before the cutoff, the payment path becomes fundable; an ownership chart alone does not establish it. The result concerns tomorrow's subsidiary payment, not the group's enterprise value.

The same distinction matters in a proposed acquisition. In the connected FIN.9 case, buying the equity for 90 and paying integration cost 15 requires 105 before the target's included cash of 10 becomes transferable. FIN.7's equity value of 80 already includes that cash. Adding buyer benefits of present value 30 and subtracting integration cost 15 gives a maximum equity price of 95 under those conditions. A price of 90 leaves buyer value 5, but the initial funding question still concerns 105. Deducting the target cash from the closing payment would confuse a valuation inclusion with earlier access to money.

If the receiver instead asks which use of its 110 capital is preferable, the positive acquisition result is only one input. FIN.9 compares it with the project and expansion choices on the same buyer, date and feasible baseline. If the acquisition is the only alternative within scope because of an established constraint, retain that constraint; otherwise do not turn “is this acceptable?” into “is this the best available use?” without doing the additional comparison.

### FIN.1:6 - Bias-Annotation

A shareholder-value question can omit effects on creditors, employees or counterparties. Name material constraints and affected interests, and use the criterion that governs this corporation’s decision.

### FIN.1:7 - Conformance Checklist

Who needs the result and for what purpose? Which entities would act and whose interests are being assessed? Trace the finding or proposed action through the relevant claims, dates, currency, baseline and binding conditions. If another reading fits, check whether it changes the finding or what the parties can do. Settle that difference or give the conditional answers. A benchmark can serve to measure a difference even if nobody can choose it. For a choice, which alternatives are attainable and by what criterion will the recipient compare them? Is any unresolved institutional question specific enough to obtain a useful answer? Does the conclusion distinguish advice, decision and performance?

### FIN.1:8 - Common Anti-Patterns and How to Avoid Them

Starting with the most familiar model invites a precise answer to a different question; start with the finding sought or the action still open (§4.1). Calling all entities “the business” can make unavailable money appear spendable; recover the paying entity.

### FIN.1:9 - Consequences

The practitioner selects the calculation needed for the finding or choice and can explain a bounded limit when a fact is missing. Some initially combined questions become separate, connected analyses.

### FIN.1:10 - Architectural Rationale

Financial Methods can agree internally while answering different questions. Liquidity concerns available money at a date; valuation concerns a specified stream or interest; allocation concerns the alternatives that can be chosen together. Framing makes their results composable by preserving the party, baseline and conditions each one used. The work is useful before calculation because an incorrect subject or counterfactual can survive every arithmetic check.

Several horizons and perspectives are sometimes necessary, but multiplying them without a receiving use adds reconstruction work. Retain a distinction when it changes the available action, the measured consequence or the warranted claim. Detailed recovery of an obligation stays in FDM, operating feasibility stays with its practice, and a contested objective stays with the responsible decision. Finance makes their consequences explicit instead of silently deciding those matters inside a model.

The short route remains valuable when a recurring decision has stable grounds. Reuse that frame until a relevant change occurs; a new spreadsheet or reporting period alone need not recreate it. Conversely, a different claimant, financing policy or payment date can reopen the frame even when the model's cells and title have not changed.

### FIN.1:11 - SoTA-Echoing

[FDM][FDM] supplies the recovery of positions and actual support between entities; [FPF C.11.DUA][DUA] develops the relation between the receiving question, attainable inquiry and useful continuation. Damodaran's historical [corporate-finance introduction][DAM-INTRO] connects investment, financing and distribution while making the value objective and claimant conflicts explicit. FIN.1 uses those distinctions to frame the decision at hand; it does not impose one objective on every corporate action or adopt a general legal duty from that teaching account. A changed entity, alternative or use reopens the frame.

### FIN.1:12 - Relations

FIN.2–FIN.23 supply the selected financial answers. [FPF C.11][CHOICE] helps choose among available alternatives when that comparison is the current question. [FPF C.11.DUA][DUA] helps appraise advice or an evidence demand. Existing authority and specialist legal or tax results remain external inputs.

### FIN.1:End

## FIN.2 - Assess Liquidity and Funding Needs by Date

**Type:** Method

**Status:** Stable

### FIN.2:0 - Use this when

Use this method to establish whether the named payer can meet an obligation by its due time, how much funding it needs, or whether a proposed arrangement covers the payments in the commission. Use an adequate dated account or bound directly. If a response is wanted, identify which dated condition it must change.

### FIN.2:1 - Problem frame

The treasurer or analyst is preparing a liquidity account for a named paying entity, currency and horizon. This method recovers usable balances and timed flows. Choosing a capital structure, obtaining a lender’s consent and executing payment are separate tasks.

### FIN.2:2 - Problem

A corporation can have valuable assets and positive projected earnings while missing tomorrow's payment. Totals hide timing; consolidation can hide restrictions between entities; a facility's headline limit can hide a condition that prevents drawing it.

### FIN.2:3 - Forces

Protect payment continuity without keeping unnecessary idle cash. Retain decision-changing detail without forecasting every immaterial transaction. Separate a contractual amount, an expected receipt and an available balance, while using a common timeline to see their combined effect.

### FIN.2:4 - Solution

1. Fix the payer, currency, deadline and any required reserve. From what counts as payment, work back to when instructions, authorization and usable funds can still secure payment. Check whether reaching a cutoff exactly suffices and choose earlier times where it does not (FDM.2 §4.4). Allow for other payments and the required reserve. A supported lower bound on the money then usable for this payment covers it if that bound reaches the amount due. If even an upper bound falls short, the difference is a lower bound on the shortfall against that requirement (§5). To determine the exact shortfall or compare arrangements, recover the material balances and flows at the times where they affect the answer. Use the following timeline where those details matter.
2. Reconcile opening bank and cash balances to the usable amount: remove restricted, pledged, trapped or unsettled amounts as their terms require. Identify an intercompany transfer by its source, permitted route, cost and earliest usable time; common ownership alone supplies none of these.
3. Place material operating payments, collections, taxes, debt service, investments and distributions in the scenarios where they occur. Where a customer order, its invoice and settlement describe the same incoming amount, trace it to a single receipt at the time it becomes usable. Two possible settlement dates for the same amount are alternatives. Two distinct receipts can both enter the account if they can arrive together under the conditions assumed. A right to payment establishes what is due. Evidence of collection or of expected settlement supports its use in the corresponding account.
4. For each facility, establish the remaining commitment, borrower, currency, expiry, draw conditions, notice period, cutoff, collateral and fees. Count a draw as available only on the scenario whose conditions support it. A revocable indicative line contributes a possible funding alternative, not current cash.
5. Calculate each closing balance as opening usable cash plus usable inflows minus payments. For a required reserve, funding need at a date is the positive amount by which the pre-funding balance falls below that reserve. For a draw, work out how much arrives after fees (§4.3) and what must be paid back, including interest. To find an amount that works on every date, use FIN.4 §4.5. If coverage is promised under several conditions, which must the treasurer cover with the same early draw (§4.4)?
6. When a response is requested, recalculate the affected dates under its actual terms. For a series of payments, carry the balances forward through later requirements, fees and repayments. A draw that cures today’s gap can create a maturity gap. Return the amounts, dates and conditions that settle the question. Use FIN.3 for working-capital alternatives, FIN.10 for financing terms or FIN.15 for a selected permitted treasury action.

An uncovered payment can settle a coverage question. For a remedy use §4.5. State the conditions on any proposed funding. If the right to money or the contract's event behavior is unclear, obtain that specific account through [FDM.1 through FDM.3][FDM]. If profit and cash disagree materially, use FIN.4 and the applicable [MA.4][MA] reconciliation.

If you can perform a calculation but cannot explain how it answers this liquidity question, use [FPF B.1.5.EW][EW] to recover the connection. Identify the financial operation being performed through it, the conditions that make it fit the payment plan, and any constituent know-how or contribution still needed. Section 5.1 shows that relation.



#### FIN.2:4.1 - Build the account around the payer and the payment


A liquidity forecast answers whether a particular payer can make particular payments when they become due. Start with the bank and settlement accounts that payer can use. An amount in the accounting cash balance can be pending clearance, pledged, reserved by contract or held by a different company. Record the condition and earliest usable date before treating it as a source. Conversely, an undrawn facility is a possible financing action, not opening cash. Adding its limit to the bank balance and then also adding a draw counts the same support twice.

Use the currency in which the obligation must be settled. If another currency supplies the money, include the conversion transaction, obtainable rate or rate scenario, settlement date and any margin or transfer requirement. A common reporting currency helps compare positions but does not perform that conversion. For a group, first establish the separate payers' accounts and the actual transfers that connect them. A consolidated surplus can coexist with a subsidiary's inability to pay. FDM.1–FDM.2 supply the positions, entity boundary and available support; FIN.2 turns those results into dated funding consequences.

The starting cash is an observed or reconciled usable balance at a stated instant. Construct receipts from invoices, customer terms, expected performance and asset realizations; construct payments from the operating plan, supplier terms, payroll, tax, investment and existing finance. FIN.4 and MA.4 supply the connection to the forecast and accounting views. A sale is not yet a receipt, a purchase is not necessarily paid on delivery, and depreciation is not a payment. When a forecast already starts from operating cash after tax or interest, do not subtract those same payments again.

Separate obligations, expected performance and selectable actions. The due date of a receivable tells us when payment is owed. To forecast collection, establish when the payer is likely to pay and the money will be usable. A proposed loan becomes cash only after its conditions, notice and settlement are satisfied. FDM.3 develops this event logic when the arrangement is unclear. A supplied schedule with these distinctions already resolved can be used directly.



#### FIN.2:4.2 - Choose dates that reveal the decision


Near a threatened payment, use event times or intervals short enough to expose the lowest balance. Within each period, could a payment fall due before the receipts needed to cover it? Include intraday order when a bank cutoff, settlement or same-day receipt changes whether the payment can occur. A longer forecast can combine events once their order no longer matters to the decision (§§5, 5.3).

Carry the horizon through the proposed remedy's repayments and the operating cycle it finances. Check whether a draw that remedies the first shortfall creates a larger one at maturity. If the decision concerns continuing availability, also inspect the next seasonal low, renewal date and material collateral reset. Stop once the relevant obligation and its material financing consequences are covered, and identify any later dependence.

For a finite schedule, check the opening balance against the reserve required at the start. Include every change in the reserve as an event, even when no money moves. Carry the closing balance into the next period. At each event add the receipts and financing proceeds now available and subtract the payments, financing charges and repayments due. Compare the result with the reserve required then. For fixed flows and required reserves, the largest positive gap below the reserve is the least extra opening cash that would cover the sequence, taking zero if there is no gap. An extra unit at the start raises every later balance and its margin above the reserve by one. At the largest gap any smaller addition would fail. If the amount raised changes the flows or the required reserves, recompute both for the proposed amount (§4.3).

Keep a shortfall against a chosen reserve distinct from inability to make the payment. A negative balance in the projection identifies an unmet need unless the plan provides the funds. To combine periods for a coverage judgement, preserve the lowest margin above the required reserve as well as the closing balance. A close alone can conceal an earlier deficit (§5).



#### FIN.2:4.3 - Derive availability and the gross funding need together


A credit limit is only one constraint on drawing. The available amount may also depend on eligible receivables or inventory, collateral valuations, prior drawings, other uses of the facility and conditions in FIN.12. Apply every limit to the same proposed borrowing. For simultaneous upper limits on the same total, use the smallest (§5.2). Subtract existing drawings and reserved uses from the permitted total to calculate signed headroom. A negative result means there is no room for a further draw. The agreement determines whether the excess of counted use over the effective limit requires repayment, more collateral or another response, and when (§5.3). Check the formula against the agreement that governs the draw.

Project availability in the same adverse state as the cash shortfall. Trace whatever reduces usable cash through the terms of each source of funding. Could it also reduce the amount available or delay access (§5.2)? Reassess prior headroom before relying on it. A breach may also affect renewal or draw permission before it changes a contractual maturity.

Size a financing action from its net usable proceeds. For a positive cash need, add any fixed fee withheld from the draw. If the lender also withholds a fraction of the gross draw, divide that sum by one minus the fraction, provided the fraction is less than one. This solves for the principal when these are the only deductions (§5.1). A restricted deposit or compensating balance can absorb further proceeds. Count any later release at its own date. FIN.10 compares the obtainable instruments and their full costs. Return the selected terms here and recompute the account including interest and repayment. If a charge or repayment creates a new gap, check which terms can change and recompute on those terms (FIN.4 §4.5). Return any shortfall the available terms cannot cover. Establish separately that the lender will supply the funds on those terms.



#### FIN.2:4.4 - Set protection from a plausible failure and a timely response


Fix the minimum balance, the dates on which cash must be available and the exposures the reserve must cover. For each use of the reserve, work back from settlement to when the treasurer can still act. Check whether action at the cutoff counts. For a credit line, allow time to instruct the lender and receive the funds. If news of a late receipt might come too late to act, test the same early funding decision with and without the receipt. Apply this test to all the circumstances the treasurer could still face on the information available then. Allow a different response once the relevant information and authority arrive, with time for the funds to reach the account. Find how far below the minimum the balance could fall across the covered dates and states. A bound can suffice to size the reserve. For a protection guarantee, establish that one feasible strategy with the reserve covers them all. A probability or confidence claim also requires grounds for the probabilities.

Avoid treating all uncertainties as independent when they arise from the same cause. Follow a loss of a receipt through any changes in collateral eligibility or the financier’s willingness to extend credit. Equally, adding every imaginable worst outcome can immobilize money without improving the present decision. Select material states from the operating and financing exposures, explain the protection sought, and show the remaining exposure when a full guarantee is unattainable. A sufficiently supported probability model can estimate shortfall likelihood and magnitude; an average balance still does not prove payment capacity.

Compare the cost of holding or arranging protection with the consequences it prevents. Cash holdings may earn a return but have opportunity cost; a committed facility may charge for unused capacity and impose conditions on drawing. Selling assets quickly may realize less than their ordinary value. These costs belong to the choice of protection, while the dated account establishes whether it works. FIN.5–FIN.6 supply the value comparison when material.



#### FIN.2:4.5 - Change the attainable plan and keep the return visible


If the commission is to remedy a shortfall, construct an obtainable change in a dated receipt, payment or financing action. For earlier collection, check the applicable terms. An existing agreement may give the corporation a right to call for earlier payment at a stated cost or free of charge. For newly negotiated terms, establish the customer’s agreement and any discount or fee. In either case the funding plan needs grounds for when usable cash will arrive. Extending a supplier term changes an obligation only when the arrangement permits it. Reducing inventory may undermine delivery and hence later receipts. FIN.3 compares these operating terms; FIN.10 constructs or compares finance; FIN.12 identifies restrictions and remedies. When another entity's cash could help but no adequate transfer or support exists, FIN.23 constructs that financial relation and tests both entities' needs. Carry the resulting receipts, payments and availability conditions back to the same account before relying on the repair.

Allow for the time needed to execute each remedy. Can the funding source settle before the payment falls due? Can you meet the lender’s conditions by the draw cutoff? Have you obtained each required consent? If authorized sources cannot cover an obligation at its due date, report the shortfall at the precision the decision requires. An upper bound on obtainable money below the payment due establishes insufficiency. FIN.22 becomes relevant when the commission includes finding a recovery route beyond ordinary adjustments.

Roll the forecast forward using actual receipts and payments. Explain material deviations as timing, amount, scope or failed action, then revise the remaining account and response. Do not erase the original reason for a borrowing need by relabeling an overdue receipt as collected. For a genuine temporary surplus, preserve access before the next required use: compare maturity, settlement, credit risk and redemption conditions of any proposed placement. The gross bank balance is not automatically available for investment or payout.

### FIN.2:5 - Archetypal Grounding

**Can we decide from a bound alone?** A payment of 100 is due. Even with every feasible source of timely funding, at most 80 is available after other obligations and the reserve. The shortfall against that requirement is at least 20. The bound does not show that the payer can obtain 80. Nor would expected Friday collections cover Monday payroll unless the payer could obtain usable funds in time (§4.2).

**Which event forces us to find funding?** The operating account says that this order is worthwhile. Can the company make each payment when it falls due? Follow usable cash through the payment dates, starting with what the rest of the business leaves available. The constructed order brings 1,200 on day 28 and requires payments of 440 on day 0 and 100 on day 7. The otherwise unchanged whole-business baseline has cash of 500 at each relevant date after all other flows. The operating account already establishes a favorable incremental contribution of 660 and feasible capacity.

| Event | Cash without financing |
| --- | ---: |
| Opening, day 0 | 500 |
| After paying 440, day 0 | 60 |
| After paying 100, day 7 | −40 |
| After receiving 1,200, day 28 | 1,160 |

A committed facility can provide up to 80 before the day-7 payment. Its fee of 3 is withheld on drawing, and interest of 2 is paid with principal on day 28. A gross draw of 43 supplies the missing 40, leaving day-7 cash at zero. With the invoice proceeds available before repayment, paying 45 on day 28 leaves cash of 1,155. If repayment comes before collection that same day, the borrower needs 45 available by the earlier cutoff even though the closing balance is unchanged. With a required reserve of 10, draw 53 for day 7. Assume the same stated fee and interest for these illustrative amounts.

If collection moves to day 40 while repayment stays on day 28, the first financing path leaves a gap of 45 on day 28. To cover that gap, the corporation needs an agreed extension or replacement funding available by day 28. Neither the unused limit nor the order's positive contribution establishes that extension. The same order of events matters even before the collection date changes. With no required reserve, an extra 40 of unrestricted opening cash at no cost would just cover the lowest balance without financing (§4.2). The fee and repayment change that calculation for the draw (§4.3).

#### FIN.2:5.1 - The calculation within the liquidity work

While preparing this case's payment plan, an analyst solves d − 3 = 40, where d is the gross draw and 3 is the withheld fee. Solving that equation determines the gross amount that supplies the missing usable cash. Through this sizing, the analyst performs part of constructing the dated liquidity account. The connection depends on the facility being available to this payer before the day-7 payment, the stated fee treatment, and the plan's reserve and repayment conditions.

Raise the required reserve from zero to 10: the same funding operation now requires d − 3 = 50, giving 53. Correctly repeating the old equation would no longer perform the needed sizing. Conversely, someone who can subtract amounts but cannot translate a withheld fee into net proceeds lacks a constituent operation needed for this plan. They can obtain an explanation and practise that operation, or obtain a qualified calculation whose conditions they can use. More repetitions of an unexplained spreadsheet formula do not supply the missing connection.

In preparing this liquidity plan, the analyst performed the sizing calculation as part of that work. Its time counts once in the preparation cost. The plan relies on the lender being able to transfer the funds. A dated promise to pay can support that planning premise. The bank’s record of the completed transfer, identifying this payment, can establish that it occurred. Delivery of the account gives the decision maker access to the figures. To establish that they informed the financing choice, examine what the decision maker relied on.



#### FIN.2:5.2 - A delayed receipt also reduces available finance


In a separate constructed weekly account, one corporation has usable opening cash 20, a chosen minimum reserve 10, and no existing drawings. All amounts are in one currency, taxes and ordinary costs are already in the stated payments, and interest on a new line draw is paid with principal at the end of week 3, after that week’s operating flows. The supplied payment schedule has no earlier low point within each week.

| Week | Customer receipts | Operating payments | Cash without a new draw |
| --- | ---: | ---: | ---: |
| 1 | 30 | 50 | 0 |
| 2 | 80 | 30 | 50 |
| 3 | 20 | 30 | 40 |

A drawable line of 50 is additionally limited to 80% of eligible receivables. For this case, eligibility is tested on drawing; no later borrowing-base test or mandatory paydown occurs before the stated week-3 maturity. Eligible receivables are 40 at the week-1 draw date, so the maximum total draw is 32. There are no fees. Drawing 10 just before week-1 payments preserves the reserve; the weekly operating flows leave 10, 60 and 50 before repayment. At the end of week 3, repayment with stipulated interest of 1 leaves cash of 39. The remedy covers the full stated horizon.

Now a customer's dispute moves 25 of week-1 receipts to week 3 and makes 15 of the 40 receivables ineligible at the draw date. Unfinanced cash is −25, 25 and 40. The amount needed to preserve the reserve in week 1 is 35, but the line permits only 0.80 × 25 = 20. Drawing 20 leaves cash −5; neither the commitment of 50 nor the eventual receipt removes the week-1 failure.

Suppose the supplier agrees to move 15 of week-1 payment to week 2 without charge. With that change and the draw of 20, balances become 10, 45 and 60. After week-3 repayment of 20 and stipulated interest 2, cash is 38. Thus the operating concession and the available finance jointly restore the selected reserve. They are separate attainable actions, and the deferred 15 is paid rather than lost from the model. Without the supplier's agreement this combined route remains conditional. If payments precede the assumed draw within week 1, refine the account before claiming it works.



#### FIN.2:5.3 - A later borrowing-base test changes the repayment date


Vary the delayed-receipt case above by adding a later contractual test. At the test in week 2, eligible receivables are only 10 while the drawn principal is still 20. The permitted amount is 0.80 × 10 = 8, leaving an overadvance of 12. The stipulated agreement requires repayment of that excess, or acceptance of additional eligible security, by a stated deadline. Merely recording zero room for another draw leaves this obligation unpaid.

First suppose the test and cure deadline fall after the week-2 receipt of 80 and before its operating payment of 45. Opening cash for that week is 10. Repaying 12 leaves 10 + 80 − 12 − 45 = 33 after the operating payment, with principal 8 outstanding. Week 3 adds net operating cash of 15, giving 48; repayment of 8 plus the stipulated interest 2 leaves 38. For this variant, the contract keeps the total interest payment at 2 despite the earlier partial repayment. There are no other charges. The final balance matches the preceding case, but the repayment consumes liquidity earlier.

Alternatively, the company can supply previously unpledged eligible receivables of 15 if they are available and the agreement admits them. Their completed acceptance raises the base to 25 and permitted debt back to 20. This cures the overadvance without a cash repayment: week-2 cash remains 45, and the original week-3 repayment of 22 leaves 38. These claims are security, not another cash receipt. Check any effect of pledging them on other financing; the illustration assumes no competing pledge or cost.

Now move the test and cash cure deadline before the receipt of 80, with eligible receivables still 10. With only 10 on hand, repayment of 12 is unavailable; keeping the reserve of 10 would require 12 of new usable cash before that deadline. The later receipt cannot satisfy the earlier requirement. The company must obtain timely funding, complete an eligible collateral cure, obtain an effective amendment or return the unresolved failure. A request still awaiting acceptance does not change the account. Use FIN.12 to establish the cure rule under the agreement and FIN.10 the terms of any replacement funding.

### FIN.2:6 - Bias-Annotation

The forecast follows the selected corporation's ability to pay. A group total can conceal a subsidiary's shortage, and a base-case collection date can understate customer risk. Choose adverse cases because their consequences matter, without representing unspecified probabilities as measured likelihoods.

### FIN.2:7 - Conformance Checklist

For the stated payer, date, currency and reserve, does the evidence settle the requested funding question? After other obligations and any required reserve, is the lower bound enough to pay, is even the upper bound too low, or is the answer still open (§4)? To rely on a dated funding plan, trace the material flows, access conditions and gross-to-net proceeds through later repayments. Check that the payer can use the funds the plan relies on in time, including any held elsewhere. Where the plan calls for different draws or repayments, can those responsible tell which to make by the time they must give instructions (§4.4)?

### FIN.2:8 - Common Anti-Patterns and How to Avoid Them

Using profit as payment capacity hides noncash items and timing; recover the cash account. Using the portal limit as draw evidence ignores the contract; inspect the remaining conditions. Adding the same customer receipt to both baseline and incremental forecast double-counts money; reconcile the two before calculating need.

### FIN.2:9 - Consequences

The result can establish coverage, a bound on the shortfall or the amounts and dates a funding response must cover. Use the precision the conclusion requires. A series of payments can depend on an early draw and its later repayment.

### FIN.2:10 - Architectural Rationale

A dated cash account shows when a constraint binds. An aggregate ratio for a reporting period may hide a shortfall on the payment date. A certified lower bound on this payer's available funds at the cutoff, after other obligations and the reserve, can establish coverage. An upper bound below the amount due can establish a shortfall.

### FIN.2:11 - SoTA-Echoing

The public [CFA working-capital introduction][CFA-WC] frames the cash-conversion and liquidity problem. [OpenStax's cash-management discussion][OS-CASH] distinguishes transactional needs, precaution and accessible placements. FIN.2 develops the dated cash account for the payer, conditional availability and response timing rather than inferring payment capacity from a balance-sheet ratio. FDM.1–FDM.3 identify the parties’ positions, terms of support and events specified by the terms. Use FDM.4 to establish which events took effect. When one event affects both the cash need and access to funds, assess them together under that event (§§4.3–4.4). The borrowing-base case in §5.2 shows how collection and draw limits can move together. A changed payment, restriction or financing condition reopens the account.

### FIN.2:12 - Relations

FIN.1 supplies a missing decision boundary; FIN.4 supplies a missing cash projection. FIN.3 and FIN.10 compare responses, FIN.12 examines covenant access, and treasury can use FIN.15 to carry out the permitted action. [FDM][FDM] resolves financial positions when needed; it does not replace the liquidity calculation.

### FIN.2:End

## FIN.3 - Manage Working Capital and Cash Conversion

**Type:** Method

**Status:** Stable

### FIN.3:0 - Use this when

A profitable order or a growing business consumes cash before customers pay, or inventory and payment terms tie up more money than the operation needs. Compare the existing arrangement with a change in stock, customer credit, collections or supplier terms. Include the operating and commercial effects of the change. If the question is whether the existing arrangement suffices, a supported answer can settle it without redesign.

### FIN.3:1 - Problem frame

The working object is an arrangement governing inventory and trade-related receipts and payments. The finance practitioner compares changes to that arrangement with the same business baseline, using operating quantities and feasible service consequences supplied by the relevant teams.

### FIN.3:2 - Problem

A shorter cash-conversion cycle can release money while reducing sales, interrupting supply or moving cost to a weaker counterparty. A favorable margin can coexist with an unfinanceable timing gap.

### FIN.3:3 - Forces

Balance liquidity, contribution, reliability and commercial relationships. Distinguish a one-time cash release from a recurring profit improvement. Improve collection or inventory without assuming every customer, supplier or stage has the same behavior.

### FIN.3:4 - Solution

1. Identify the mechanism: order quantity and safety stock, customer credit and collection, supplier payment, or a combination. If the question concerns the present terms alone, test the service or payment in question against available capacity or dated cash, as applicable (§4.1 and FIN.2). Stop when the evidence settles that question. For a change, establish what can vary, whose consent is needed and when the change takes effect.
2. Recover the relevant volumes, prices, variable resource consumption, holding and shortage consequences, expected credit losses and timed payments. Use an adequate [MA][MA] account and [OPS][OPS] feasibility result directly.
3. Build the no-change and changed dated cash accounts. Include discounts, financing, collection effort, supplier-price changes, lost contribution, taxes where applicable and the transitional stock or receivable change. Separate recurring operating effects from cash released by reducing a balance.
4. Use cash-conversion measures to explain the mechanism where the business and denominators fit. Use each ratio only with a positive corresponding flow. If a balance remains after that flow stops, follow the outstanding items and their expected settlement or use directly. For a period of N days, inventory days approximate average relevant inventory divided by that period's cost of goods sold, times N; receivable days use average trade receivables divided by credit sales, times N; payable days use average trade payables divided by credit purchases, times N. Cost of goods sold is a purchases proxy only when its adequacy is established. On consistent period and scope grounds, cash-conversion days equal inventory days plus receivable days minus payable days. Investigate cohort, seasonal or overdue-account differences that an average conceals.
5. Compare feasible alternatives over the same period. Trace the service to be maintained to promises and to the work that depends on it. Check the capacity each alternative would need against what operations could supply. If the service itself is open to choice, compare what customers could still do and how they might respond (§4.3). The organization may be authorized to offer a discount before the customer decides. For that decision, estimate take-up and compare purchases and payments with and without the offer for the same eligible population (§4.2). Relying on a particular early payment requires the agreement and grounds for collection in time. A supplier extension also needs the terms that make it available.
6. Select a policy or return conditional advice with the operational consequence, cash effect and revisit condition. Use FIN.2 to verify reserves across dates and FIN.15 to perform an authorized action.

For a discount offered in exchange for earlier cash, compare its cash cost with the available funding alternative over the same interval. Annualizing a short-period discount can help comparison, but retain its day count, compounding assumption and the amount needed; a large annualized percentage alone does not settle the order decision.



#### FIN.3:4.1 - Recover the operating cycle before trying to shorten it


Working capital arises because buying, producing, delivering, invoicing and collecting occur at different times. Model the arrangement that creates those times: quantity and price of purchases, stock held before use or sale, credit granted to customers and credit received from suppliers. FIN.4 connects that operating plan to balances and cash. FIN.3 compares changes to the arrangement and their financial consequences.

Follow a delayed order or a lot still in stock through the purchase, delivery, invoice and settlement records that apply. Compare the dates and quantities with the plan and terms. At the first unexplained difference, check what the next step still needed. Trace the delay in the records of the team or service doing the work. Ask participants where their account could help. Slow collections may result from a generous credit term, disputed quality, late invoicing or a customer unable to pay. High inventory may be a seasonal build, a supply-protection choice, a production bottleneck or unsalable stock. Those causes call for different actions. Renegotiating payment terms cannot repair an invalid invoice, and writing off obsolete stock does not release the cash spent to acquire it. Inspect sufficiently detailed product, customer and supplier groups before applying an average policy to unlike cases.

Establish the service each alternative could sustain. Available operating arrangements, a sufficiently reliable supplier commitment or a bound on timely capacity may settle that question. When a needed replenishment plan has yet to be designed, tell operations which orders would have to be filled by when, which terms are binding and which changes to service it can explore. A bound that excludes the required service for every permitted stock policy can justify refusing those terms. A proposed new arrangement needs its own grounds before it can be relied on.



#### FIN.3:4.2 - Make customer credit a commercial choice


A customer-credit policy includes who can buy on credit, how much exposure can accumulate, the payment term, any early-payment discount, collection action and the response to overdue balances. Establish the terms being offered and the likely customer response. A longer term can increase sales while requiring earlier production cash and increasing expected nonpayment. A tighter term can reduce exposure while losing a profitable customer. Compare the entire change against the business that would occur without it.

**Would offering a discount bring in more cash by the date we need it?** Start with the customers eligible for the offer, including those who would pay early anyway. On each set of terms forecast who will buy, how much and when payments will clear. Deduct the discount wherever customers are expected to take it. Someone who would already have paid by the cutoff can reduce cash available then by taking the discount. A new sale can require more production cash before the first collection.

Use agreed amounts and dates where they settle the comparison. Otherwise seek evidence of what would change. Compare payment and ordering behavior under different terms offered to comparable groups. People who take a discount can differ from those who decline it even before the offer. Use [MKT.10 §4.3](https://fpf.tools/MKT.10:4.3) to test the comparison when that difference matters. If only a range of responses is supported, find which ones cover the payment and which improve value. If they lead to different decisions, identify what the firm would need to learn or secure before it could rely on the change.

Check which orders and unpaid invoices the change reaches and from what date. Keep unaffected collections in both cash accounts even when they cancel in the difference (§5.3). Construct additional receipts from the changed sales volumes, prices, discounts, collection dates and expected losses. Construct the additional cash costs of delivering those sales, credit administration, collection and any capacity step. Use MA.5 for the operating response and FIN.6 for an incremental present-value comparison when dates or recurring effects matter. Revenue growth alone cannot answer whether the credit policy creates value. Do not subtract expected bad debt again if the forecast receipts already allow for noncollection.

Keep the credit limit distinct from the term. The term controls when a particular invoice falls due; the limit constrains the exposure allowed to accumulate. A customer may stay within a limit while paying late, or exceed it through several otherwise current invoices. Consider concentrations and related customers when a common failure can affect several accounts. FDM supplies the relevant parties and claims rather than a name-matching shortcut.

Monitor unpaid invoices by age, with a stated reference date and whether age is measured from invoice or due date. Reconcile the total unpaid amount across these age groups to the receivables account and inspect disputes, credit notes and receipts not yet applied. Compare cohorts or stable customer groups when sales mix changes. An aggregate fall in days receivable can be caused by a surge of recent sales; it does not show that old overdue invoices were collected. Return the changed collection forecast to FIN.2.

Factoring or discounting receivables can bring forward cash without changing the customer's payment. Distinguish the advance, retained reserve, fees, servicing and any recourse if the customer fails. A transfer of the receivable and a loan secured by it have different claim consequences. Use FDM to establish the arrangement’s terms where needed, and FIN.10 to determine net proceeds and remaining exposure. Do not count both the financier's advance and the same full customer receipt as unencumbered cash.



#### FIN.3:4.3 - Compare inventory policies at the service they provide


For a proposed reduction in stock, distinguish a one-time run-down from a lower steady operating requirement. Selling down existing units without replacing them can release cash during transition, but the lower inventory cannot be released again each year. A recurring improvement may instead reduce spoilage, storage or replenishment costs. Conversely, smaller batches may raise ordering and transport costs or require more supplier responsiveness.

Recover purchase cost, expected realizable proceeds and the payments actually avoided. A fall of 20 in book inventory is not necessarily a receipt of 20: a write-down is noncash, clearance may realize less, and supplier balances may change at a different date. Compare the cash account under both policies through transition and subsequent replenishment. Preserve the continuing stock needed to support the stated sales.

Include lost contribution and recovery costs when stockouts or quality failures are plausible. A service level can be an operating constraint, not a price to be guessed by finance. If operations supplies several feasible service/cost combinations, compare their incremental value and liquidity with explicit uncertainty. Keep resource usage, capacity supplied and expenditure distinct: releasing storage space saves cash only through a payment that is avoided or reduced. An attainable alternative use can contribute its own future cash consequences. MA.1–MA.2 and the applicable operating plan supply the resource and payment conditions.



#### FIN.3:4.4 - Price supplier terms on the amounts and dates they change


An agreed longer payment term provides financing until the revised due date. Simply paying late may instead create penalties, stop supply or require cash in advance later. Include those consequences and the supplier's willingness or contractual right to offer the term. A reduction in purchase price tied to earlier payment is a separate alternative with its own cash need.

For an early payment discount of fraction d (0 ≤ d < 1) on an invoice of F > 0, the early payment is F(1 − d). Forgoing it retains that amount for the extra days and costs Fd at the later date. Divide the extra cost Fd by the amount retained to obtain the financing rate d/(1 − d) for the extra period. It exceeds d when d is positive. For a comparison using an effective annual convention and a year of Y days, the mechanically annualized rate is (1/(1 − d))^(Y/Δdays) − 1, where Δdays is the difference between the two payment dates. State the convention. That number imagines repeated equivalent periods; it is not the currency cost of this one invoice or proof that borrowing is obtainable.

Compare the funding schedule available for early payment with the later invoice payment. Include the loan's net proceeds, interest, fees and conditions, then test the dates in FIN.2. If finance is rationed, consuming scarce capacity to earn a discount can displace a better use. The high implied annual rate of a forgone discount is a useful signal, but a short period, small amount or uncertain supply can make currency amounts and operational consequences more decision-relevant.



#### FIN.3:4.5 - Use cycle measures to investigate, then calculate the changed cash


Each component expresses an average balance in days of the corresponding flow (§4). To interpret it as time spent in a stage, check that the balance and throughput cover the same work on a comparable basis and that the period represents its passage through that stage. Otherwise retain the ratio and trace elapsed times from the records (§§4.1–4.2). Match each numerator to the flow that generates it, use the same period and a representative average balance, and inspect seasonality or rapid growth. Credit sales support receivable days; credit purchases support payable days; cost of sales can only proxy purchases when that approximation is adequate. Do not apply a sales denominator to inventory at cost and then add the result without qualification.

Start with the change in the balance implied by the change in days at a fixed daily flow (§4). A fall in inventory or receivables suggests cash released. A fall in payables suggests cash used. Check the amounts and timing against actual purchases, collections, payments and other movements in those balances. If daily flows change too, estimate each balance on its own flow. A shorter cycle can still tie up more cash as sales grow. A fall in a balance alone establishes neither recurring profit nor cash available by a particular date.

Compare policies on both value and funding. A valuable policy can have an unaffordable initial cash requirement; an affordable release of cash can destroy more operating value than it frees. Form combinations when terms interact: a customer advance may pay for a supplier discount, while the supplier's faster delivery may reduce inventory. Count the shared receipt or saving once, retain each party's required agreement, and recalculate the complete cash account. Return a specific policy, affected customers or goods, implementation timing and the conditions that would reopen the choice.

### FIN.3:5 - Archetypal Grounding

Continue FIN.2's order, with a day-7 gap of 40 and no required positive reserve. The customer has agreed to pay 96 on day 6 against 100 of the gross invoice, leaving 1,100 on day 28. For the comparison assume the payments and draw occur on the quoted dates, with all other terms unchanged.

| Feasible response | Day-7 cash | Day-28 cash | Incremental gain over the 500 baseline |
| --- | ---: | ---: | ---: |
| Draw 43, fee 3, interest 2 | 0 | 1,155 | 655 |
| Receive the agreed advance with discount 4 | 56 | 1,156 | 656 |

On these grounds the advance adds one more unit of gain and leaves a buffer. If the customer has merely been asked, the proposed advance remains conditional and is not available for the day-7 payment. If the day-7 promise also covers late collection, finance can act before the outcome is known or arrange a response after notice if it can still settle in time. Include the cost of the chosen protection.

The supplied operating case requires 26–29 rig-hours for 100 units. Twenty hours are usable and a ten-hour block costs 240. Materials cost 200 and supplier service costs 100. Materials and the block require 440 on day 0; the supplier's 100 is due on day 7. These give the incremental payments of 540. Cutting the ten-hour block to improve a cash ratio removes needed capacity, so it is not the same feasible order alternative.

For a separate 365-day illustration, average inventory 100 with cost of goods sold 500 gives 73 inventory days; average trade receivables 120 with credit sales 730 gives 60 receivable days; average trade payables 50 with credit purchases 365 gives 50 payable days. The cash-conversion cycle is 73 + 60 − 50 = 83 days on these comparable definitions. Shortening that summary still needs the operating and financial comparison above.



#### FIN.3:5.1 - A stock reduction releases cash once


In a separate constructed two-year trial, operations supplies a feasible lower-stock policy. It avoids a scheduled purchase of 20 now while preserving the current sales receipts, reducing stock by 20. Thereafter it maintains that lower stock, saves storage and handling cash of 3 per year, and loses expected contribution of 4 per year through additional stockouts. These figures are net of all affected operating payments and taxes; the storage saving excludes any financing or capital charge. At the end of year 2 the trial restores the same stock as the baseline by an extra purchase of 20. There are no other differences, and a qualified 10% annual valuation rate applies.

The incremental cash is +20 now, −1 at year 1 and −21 at year 2, including restoration. Its value is 20 − 1/1.10 − 21/1.10² = 1.74. The result combines temporary funding relief with a recurring operating loss. Treating the released 20 as an annual saving would misstate the policy. If expected lost contribution is instead 6 per year, the flows become +20, −3 and −23, with value −1.74. The initially lower cash requirement remains, but the economic preference reverses. Operations must still support the changed service assumption, and FIN.2 must cover the restoration payment.



#### FIN.3:5.2 - A profitable credit sale can still be unfundable


A separate constructed customer cohort can be obtained only by granting 60 days' credit. Without that offer, there is no sale to this cohort. Production is feasible within existing capacity; incremental material, labor and delivery payments total 80 now, with no other incremental cost or tax. Invoices total 100 at day 60, but a supported performance estimate gives expected receipts of 96 then. A qualified 1% effective return per 30 days applies to these expected receipts; the credit-loss allowance is already in 96.

The value increment is 96/1.01² − 80 = 14.11. The positive result supports the credit policy on those grounds, but the company has only 50 of cash available above its reserve. It must still obtain 30 by the production date. If the only available offer supplies 30 net now and requires 31 at day 60, that payment belongs in the funded account and its financing consequence must be priced consistently. If no obtainable finance or changed operating term supplies the 30, this sales opportunity is not presently executable.

Now expected receipts fall to 80 because the cohort's payment behavior changes, with production cost and valuation basis otherwise unchanged. The increment becomes 80/1.01² − 80 = −1.58. A lower observed receivable balance caused by write-offs would not rescue this policy; the lost receipts change its economics.



#### FIN.3:5.3 - Existing invoices and new sales move on different terms


Consider a separate 60-day transition. Opening unpaid invoices are 60: 40 falls due on day 15 and is expected to produce 38 then; the other 20 is already overdue, with expected collection of 10 on day 45. The proposed policy does not change these invoices or their expected losses. Without the policy, new sales of 100 occur on day 0 and again on day 30, each payable 30 days later. Expected collection is 95% of each invoice, giving 95 on days 30 and 60.

For new sales only, customers accept an offer of a 2% discount for payment 15 days after invoicing. The supported operating scenario raises each new sales cohort from 100 to 120; the expected paying share remains 95%, with the other 5% producing no receipts within or after this comparison. The expected receipt is 120 × 0.98 × 0.95 = 111.72 on day 15 for the first cohort and the same amount on day 45 for the second. Feasible delivery requires cash equal to 70% of the undiscounted invoice amount on the invoice date: 70 per cohort before the change and 84 after it. There are no other costs, taxes or remaining operating differences. Opening usable cash is 80 and the stipulated minimum balance is zero.

Construct both accounts, including the unchanged opening invoices:

| Day | No-change net cash flow | Changed net cash flow | Changed minus no-change |
| --- | ---: | ---: | ---: |
| 0 | −70 | −84 | −14 |
| 15 | 38 | 149.72 | 111.72 |
| 30 | 25 | −84 | −109 |
| 45 | 10 | 121.72 | 111.72 |
| 60 | 95 | 0 | −95 |

On day 30 the first new cohort is expected to pay 95 under the old terms. The second requires 70 that day. If 48 is actually available at the start of the day, the company needs another 22 by the payment cutoff. With 12 of the 95 usable by then, the gap is 10. With the whole receipt delayed, it is 22. If the bank credits all 95 in one transaction, check whether that credit will clear in time or arrange another source for the 22. Recalculate from the actual opening balance if earlier receipts differ from forecast.

Under the proposed terms the first new collection is forecast for day 15 and the second delivery requires 84 on day 30. Collections on opening invoices cancel in the difference because their terms and expected performance are unchanged. Both cash forecasts still include them.

The expected balances at the ends of the five days are 10, 48, 73, 83 and 178 under the old terms. The corresponding projections under the new terms are −4, 145.72, 61.72, 183.44 and 183.44 before any new finance. Earlier collection reduces later receivable funding, but the larger first delivery needs at least 4 of obtainable net finance immediately. Future expected receipts cannot make that payment now. Before relying on the changed policy, use FIN.2 to add the obtainable financing terms and test the relevant adverse collection cases.

Final expected cash improves by 5.44, not just by the margin on the new sales. For each cohort, the additional 20 of sales contributes 20 × 0.98 × 0.95 − 14 = 4.62; granting the discount on the existing 100-sales base sacrifices 100 × 0.02 × 0.95 = 1.90 of expected receipts. Twice their difference is 5.44. Expected noncollection is already in these receipts and is not another expense to subtract from cash.

At a qualified 1% effective rate per 30 days for the specified expected incremental flows, their present value is 6.18, using the corresponding half-period factor for days 15 and 45. If the offer produces no additional sales, the volume and cost remain 100 and 70 per cohort, while discounted expected collection becomes 93.10. The value difference is then −2.83 on the same basis. The commercial response changes the preference; holding quantities equal merely to make the alternatives look comparable would lose the question.

The old overdue 20 remains identifiable in the aging until actual settlement or the applicable write-off treatment changes it. Growing recent sales can improve an aggregate days-receivable measure without collecting any of that overdue balance.



#### FIN.3:5.4 - An early-payment discount consumes real funding capacity


An invoice for 100 is payable on day 30, or 98 on day 10 under an agreed 2% discount. The company can draw exactly 98 net on day 10 under a separate available loan, with no fees and 1% interest for the 20-day period. It repays 98.98 on day 30. Relative to paying 100 then, using the loan to take the discount saves 1.02 at the same date. There are no other tax, supply or transaction differences in this illustration.

Forgoing the discount costs 2/98 = 2.0408% for 20 days. Using a 365-day effective annual convention gives approximately 44.59%; using simple annualization gives approximately 37.24%. Neither figure changes the 1.02 saving from financing this invoice or supplies the loan. A fee greater than 1.02 at day 30 would reverse this comparison. A day-10 credit limit of only 90 would leave the early payment short unless another source supplied 8. The decision therefore needs both the price comparison and FIN.2's dated feasibility result.

### FIN.3:6 - Bias-Annotation

A customer- or supplier-average view can hide a concentration, credit-quality change or unequal burden. Recheck the benefit of lower inventory when customer use, service promises or replenishment terms change.

### FIN.3:7 - Conformance Checklist

Does the evidence settle the question about current service or payment capacity? If comparing policies, check the following. Are the no-change and changed accounts compared on compatible definitions and the same horizon, with differences in sales, stock, service and resource quantities traced to the respective feasible plans? For a new credit offer, how much would customers have paid by the cutoff without it? Are discounts, losses, transitional cash and operating consequences included once? Is each changed payment arrangement agreed or identified as conditional? After the balance reaches its new level, which savings or losses recur? Show the cash released during the transition separately, including any later cost of restoring the balance.

### FIN.3:8 - Common Anti-Patterns and How to Avoid Them

Extending every supplier term can destroy supply continuity; compare affected suppliers and available agreements. Reducing all stock proportionally can remove protection at a constraint; use the operating consequence. If receivables fall, trace collections and write-offs separately. Including a collection as a new sale repeats revenue already recognized on the original sale.

### FIN.3:9 - Consequences

A working-capital decision becomes a joint cash and operating comparison. It can favor a slightly cheaper arrangement with a larger buffer, or retain more inventory when reliability is worth its cost.

### FIN.3:10 - Architectural Rationale

The financial gain comes from a changed arrangement and its consequences, not from a ratio target by itself. Keeping the operating account external lets finance compare feasible changes without rebuilding capacity analysis.

### FIN.3:11 - SoTA-Echoing

The public [CFA working-capital reading][CFA-WC] frames operating terms and cash conversion. OpenStax 2e develops [supplier discounts][OS-TRADE], [customer-credit choices and receivable monitoring][OS-RECEIVABLES], and [inventory service and cost trade-offs][OS-INVENTORY]. [ACCA’s Melvin Co example](https://www.accaglobal.com/gb/en/student/exam-support-resources/fundamentals-exams-study-resources/f9/technical-articles/alternative-receivables-collection-techniques.html) compares the cost of discounts on expected take-up with the contribution from extra sales, administration costs and financing effects. It stipulates the response.

When the response itself is in question, §4.2 uses the comparison in MKT.10 to examine the change in purchases and collections. Even a reliable estimate of the average saving on financing can leave a particular payment uncovered. Sections 4.3–4.5 and FIN.2 connect each feasible operating plan to the money needed during the transition and after it. Reopen the comparison if customer behavior, supply reliability, resource commitments or available finance change.

### FIN.3:12 - Relations

FIN.2 tests the resulting cash timeline; FIN.4 prepares a missing projection, FIN.10 supplies financing alternatives, and FIN.16 returns material policy advice. [MA][MA] and [OPS][OPS] answer only the unresolved accounting or operating questions.

### FIN.3:End

## FIN.4 - Prepare Accounts and Forecasts for the Finance Decision

**Type:** Method

**Status:** Stable

### FIN.4:0 - Use this when

Available accounts do not yet show the cash, earnings or claims needed for a financial choice, or two reports appear to contradict one another. Prepare the required view and reconcile material differences. Do not rebuild a supplied account that already answers the question.

### FIN.4:1 - Problem frame

The analyst prepares a decision-specific financial projection from reporting, operating and financial-position inputs. The projection is a description of expected or conditional consequences. Its purpose, date and assumptions determine its use.

### FIN.4:2 - Problem

Reported profit, contribution, cash movement and a forward-looking valuation are different quantities. Mixing them can turn depreciation into a payment, allocated cost into an avoidable expense, or a negotiated target into an expected receipt.

### FIN.4:3 - Forces

Connect financial views without pretending that their quantities are interchangeable. Obtain enough detail to explain the decision while avoiding a second accounting system. Retain uncertainty where different operating assumptions change the result.

### FIN.4:4 - Solution

A supplied account that answers the question can be used directly. Build or repair only the views and connections needed for the receiving decision. A direct cash forecast need not pass through complete financial statements.



#### FIN.4:4.1 - Choose the view and establish its starting basis


Name the quantity needed: a cash receipt or payment, operating profit, a projected financial position, cash available to capital providers, or another specified measure. Fix its entity, period, currency, price basis and intended use through FIN.1 where necessary. An annual income forecast and a daily funding account can concern the same activity while requiring different time resolution.

Recover adequate opening balances, commitments and source accounts. Establish the relevant recognition and measurement policies when they affect the bridge. An opening receivable can produce future cash without producing new sales; a customer advance can fund operations before revenue is recognized. Removing either because it is absent from next period's sales forecast would omit its effect on cash.

Keep observations, estimates, commitments and proposed management actions distinguishable. A signed rent increase is a different forecast input from an expected sales increase; an unapproved capacity addition is a different resource premise from installed capacity. A history can support estimation after correcting a source error or a consequential one-time event, but normalization must not erase a recurring cost merely because it makes the forecast unattractive. Preserve the source amount and explain the adjustment needed by this view.



#### FIN.4:4.2 - Obtain the operating construction and translate its drivers


[MA.5][MA] develops the demand–work–resource–money forecast, including capacity blocks, payment timing and action-changing uncertainty. [MA.4][MA] reconciles operating, reporting and cash accounts. [MA.6][MA] distinguishes forecasts, targets, requests and authorized allocations. Use their adequate contributions; use MA.1–MA.3 or MA.7–MA.8 only for unresolved resource, attribution or cohort work. [FDM][FDM] supplies disputed positions and conditional instruments. The responsible operating practice establishes feasibility.

Translate that operating account into the financial view. Quantity, mix, acceptance and price produce sales; collection terms and customer behavior produce receipts. Resource use, supply commitments and purchasing terms produce expenses, purchases and payments, which need not coincide. Investment and disposal change capacity, cash and carrying amounts through different events. Recover those events before using a historical percentage.

A ratio can be a useful forecast approximation when its driver and range remain applicable. Explain why a receivable balance scales with sales, for example, and whether the assumption concerns credit sales, collection delay or losses. A stable average collection period can fail after a change in customer mix or contractual terms. A fixed lease does not fall proportionally with volume; a capacity block can produce a step increase. A total-cost percentage that fitted the old range may conceal both.

For a monthly or seasonal account, connect each sale or purchase cohort to the period in which it is expected to settle. A broad ratio may suffice for a distant valuation year but conceal a payment gap next month. Use enough detail for the decision, and aggregate afterward where aggregation preserves that answer. A finer time interval needs timing estimates that support it.



#### FIN.4:4.3 - Roll flows into positions and close the accounts


When financial positions are needed, start each relevant balance from its actual opening amount and apply the events that change it. In a simple account without other adjustments:

- Closing receivables = opening receivables + credit sales − collections.
- Closing inventory = opening inventory + purchases or production cost − cost consumed or sold.
- Closing payables = opening payables + purchases on credit − settlements.
- Closing net equipment = opening net equipment + capital additions − depreciation − carrying amount disposed.

Include write-offs, remeasurement, acquisitions and other movements when applicable. Purchases and cost of goods sold need not be equal while inventory changes. A disposal's carrying amount leaves the balance sheet; its cash proceeds and taxable gain or loss require their own treatment. Depreciation reduces the carrying amount of the equipment. Check where the charge goes. It can reduce profit now or form part of the cost of another asset, such as goods still in stock. The cash spent to buy the equipment belongs at its payment date.

Roll debt through the financing scenario's borrowing and principal repayment, retained earnings through profit and distributions, and cash through receipts and payments. Reconcile assets, liabilities and equity. A difference can reveal a missing event, a scope mismatch or inconsistent timing. It does not identify its own cause. Trace the material imbalance to the responsible account instead of inserting an unexplained asset or receipt.

Agreement of the statements is an internal consistency result. A balanced forecast can still assume unattainable sales, too little maintenance or collections that customers cannot make. Reconcile the calculation and challenge the important economic assumptions as different tasks. A management reclassification does not amend a statutory account; use MA.4's return to the responsible accounting process where the source requires correction.



#### FIN.4:4.4 - Move between earnings and cash without counting an effect twice


Start the bridge from a defined profit measure. For an operating cash view, remove financing effects when they are already being treated separately, reverse noncash gains and expenses once, and reconcile operating balances with settlement. If you add back a receivable write-off charged to profit, exclude that fall in receivables when inferring collections. Deduct capital cash expenditure where the receiving measure includes investment. Tax expense, tax payable and cash tax can differ; use the applicable schedule when timing or loss utilization matters.

**Does the inventory movement include depreciation?** Trace the amount in both opening and closing inventory using [MA.4 §4.2](https://fpf.tools/MA.4:4.2). Suppose the period’s depreciation D either enters expense directly or goes into inventory until sale. Let E be the depreciation included in this period’s expenses, including amounts released from earlier stock. With no other movements of that cost, the change in depreciation carried in inventory is D − E. It is negative if expenses include more depreciation than was charged on the equipment this period.

To reconcile profit to operating cash, take closing inventory less opening inventory. **Exclude** D − E from that change, subtract the remaining change and add back E. Equivalently, adding E and D − E gives D, so add back D if you subtract the **full** change in inventory. Use one calculation. Check cash tax separately. For other movements, reconstruct the affected balances before using either shortcut.

If starting from a direct schedule of customer receipts, supplier payments and other cash movements, do not also subtract the receivable or payable change as though those flows were still accrual quantities. The indirect bridge and the direct schedule are two routes to a matching cash result, not two sets of deductions to combine. FIN.6 gives the project-specific after-tax bridge and incremental comparison; preparing the company's account alone does not establish a project's opportunity costs.

Define operating working capital by the balances used in the receiving calculation. Do not include debt in a working-capital adjustment and then subtract its repayment again. Cash needed to operate is not automatically excess cash available to an acquirer. FIN.7 explains how the valued operating activity and the enterprise-to-equity bridge treat those amounts.

Match nominal and real amounts and separate currency translation from actual conversion. A receivable may change its reported carrying amount because of an exchange-rate movement without being collected. Its future cash and any hedging payment belong to the relevant dated scenarios; FIN.13–FIN.14 develop that exposure and action. Obtain the required accounting or tax interpretation where the policy itself is unresolved.



#### FIN.4:4.5 - Expose funding needs and recalculate the financing scenario


Project the cash balance before inventing a funding response. A negative modeled balance identifies an unmet need under those assumptions; it is not a permissible operating cash holding or evidence that a bank has agreed to lend. A desired minimum cash reserve can create an additional need even while the closing balance remains positive.

Use FIN.2 to locate the amount and date of the need, including other receipts, payments, restrictions and available facilities. FIN.10 develops financing terms with potential participants when new finance is considered; FIN.23 supplies a missing group arrangement. Distinguish a proposal from obtainable and committed funding. Feed a selected feasible financing scenario back into the account: borrowing changes cash and debt, fees and interest change cash and possibly profit and tax, repayments change later money needs. Recalculate until the assumed financing and projected account agree, or return the unresolved condition.

Where interest depends on an average or closing debt balance, a model may require iteration or an explicit algebraic solution. Start with a trial draw or call the unknown draw d. Work out the balance on which the agreement charges interest, using the stated draw and repayment dates. Enter the interest payment and the proceeds once each in the cash forecast. For a single draw, work out how much each extra unit borrowed adds to or takes from the cash left above the reserve at each deadline. Include proceeds, interest, fees and repayments up to that deadline. Where the change per unit is constant and nonzero, find the draw that would just meet the reserve. From a trial draw, divide the size of the shortfall or cushion by the size of the change per unit. Adjust the trial draw by that much towards the reserve. If borrowing more helps, keep amounts at or above that draw. If it hurts, keep amounts at or below it. If borrowing makes no difference at that deadline, keep the range only if the reserve is met. Combine the limits across dates within each range of terms. Check which boundaries count and which amounts the lender offers. For a more complex charge, solve on its own terms or revise the trial amount and check again. Put the proposed draw back into the contract’s interest calculation and the dated cash account. Can the borrower actually draw that amount and still meet the reserve and covenants? A small change between successive estimates can leave a shortfall. If financing changes the operating plan, update the relevant driver too. Preserve the unfunded alternative so the receiver can see what the proposed financing changes.



#### FIN.4:4.6 - Preserve uncertainty and return a usable forecast


Build a scenario from connected assumptions. Lower volume can change price, capacity use and payment behavior together. Independently selecting a favorable margin, growth rate and collection period may describe no attainable state. A sensitivity can isolate one cause for understanding, but it should be labeled as that conditional calculation.

Distinguish a planning case from a probability-weighted expectation. Nonlinear costs can make a calculation at average volume different from average cash across states. Who can commit the firm at each stage? Check what the decision maker could still arrange given what they could learn by then. If several approvals must combine to bind the firm, trace each approval to what its holder can learn and do in time. Use the same decision wherever they have the same information. Check the resulting commitments together through payment (FIN.2 §4.4). Calculate the consequences in each state first, then weight those results for an expectation (§5). Use supported probabilities when an expected-value use requires them, or retain the scenarios without invented weights.

Locate the assumptions that could change the conclusion or the conditions under which it holds, then return the conditional forecast and the next useful response. A shortage may call for financing, different collection terms, less investment or a different operating plan; editing the number to a target is not a response. Keep management's target and authorized resource allocation separate through MA.6. FIN.17 refreshes the relied-on projection when facts change, and FIN.18 helps select a forecasting method when that is the missing work.

Supply enough of the source basis, bridge and uncertainty for the recipient to use the result correctly. A liquidity user needs dates and available money; a valuation user needs a matching cash definition and sustained operating assumptions; a covenant user needs the measure the covenant specifies. A single unlabeled “cash flow” should not circulate as all three.

### FIN.4:5 - Archetypal Grounding

A one-period constructed operating account reports revenue 200, cash operating expense 120 and depreciation of 20 charged in full to this period. Operating profit is 60. Customers pay 150, suppliers are paid 120, and capital expenditure is 30. With no tax, debt flow or other working-capital change in this example, operating cash flow for the period is 30 and net cash flow after capital expenditure is zero. The bridge is profit 60 + depreciation 20 − increase in receivables 50 − capital expenditure 30 = 0. The 50 receivable remains a claim; it is not cash already received. If customers pay the remaining 50 next period, place that receipt there once. To assess a further payment, use FIN.2 with the opening usable balance and the dates of receipts and payments.

**What if some of the depreciation goes into stock?** Change just its allocation. Opening inventory contains no depreciation and closing inventory now carries 6 of the 20. The depreciation expense is 14 and profit rises to 66. Receipts and payments are unchanged. Excluding the 6 from the inventory increase and adding back 14 gives 66 + 14 − 50 − 30 = 0. Using the full inventory increase gives 66 + 20 − 6 − 50 − 30 = 0. Subtracting 6 while adding back only 14 would show a payment that nobody made.

Return to the full expense of 20. For a forecast, suppose opening cash is 40, receivables 30 and net equipment 100, with no liabilities or other assets. Sales are 100 units at 2; cash expense comprises variable expense 0.6 per unit and fixed expense 60. The forecast collects three quarters of new sales in this period and none of the opening receivables; it retains the capital expenditure and depreciation above. Closing cash is 40, receivables are 30 + 200 − 150 = 80, and equipment is 100 + 30 − 20 = 110. Net assets of 230 equal opening equity 170 plus forecast profit 60, with no owner flow.

If expected volume falls to 90 units, revenue becomes 180, cash expense 114 and receipts 135 under the same terms. Profit is 46. Cash closes at 40 + 135 − 114 − 30 = 31; receivables close at 75 and equipment at 110. The 216 of net assets equals 170 + 46. This forecast changes the variable expense, retains the fixed commitment and exposes a cash fall of 9. Now collect only half of the new sales. Receipts become 90, receivables 30 + 180 − 90 = 120, and profit remains 46. The cash projection is 40 + 90 − 114 − 30 = −14: the balanced roll-forward exposes an unfunded amount, not an obtained loan. FIN.2 locates the dated need; FIN.10 supplies obtainable financing terms if required, after which their interest, tax and cash effects return to this account. Funding 14 at period end does not necessarily cover earlier payments. Balancing the accounts also does not establish that customers will pay as forecast.

To fund that same shortfall, now stipulate an obtainable loan drawn at the start of the period, with sufficient available limit, no fees and principal remaining outstanding after period end. Interest is 10% of the drawn principal, expensed and paid at period end. Retain no tax and all other forecast amounts. The dated cash plan establishes that this draw also covers every earlier payment; the period-end equation alone cannot establish that condition.

If the draw is d, closing cash is −14 + d − 0.10d. Setting it to zero gives d = 14/0.90 = 15.56 and interest 1.56, rounded. Drawing only 14 would leave 1.40 unfunded. Operating profit stays 46, but profit after interest is 44.44. Closing equity is 170 + 44.44 = 214.44. Receivables 120, equipment 110 and zero cash give assets 230, matched by debt 15.56 plus equity 214.44. The direct cash account and the profit-to-cash bridge give the same zero closing balance. Keep the 15.56 principal repayment at its later due date in the next cash plan.

**When can the firm adjust capacity to demand?** In MA.5's capacity setting, both 80 and 100 units fit the existing resource arrangement costing 120, while 120 units require an additional block costing 80. To construct an expectation from that setting, suppose only the 80- and 120-unit states are possible and equally probable, and the firm can still secure the extra block in time after learning the workload. Buying it only in the high state gives expected resource-supply cost (120 + 200)/2 = 160. Costing the average volume of 100 would give 120. If the firm must commit before learning the volume and must fill either demand in full with this arrangement, it needs the block in advance. It then pays 200 in either state. If it may turn work away, compare the cost and consequences of that choice too. The forecasts differ in what the firm can decide after learning the volume (§4.6).

### FIN.4:6 - Bias-Annotation

Financial inputs can carry incentive-driven optimism, recognition choices and averages that hide cohorts. A reconciled historical account does not establish the future operating assumptions. Preserve the distinction between an observed amount and a forecast.

### FIN.4:7 - Conformance Checklist

Is each result labelled by view, purpose, entity and period? Which operating assumptions does it use? Where reconciliation matters, reproduce each material adjustment from those assumptions and the stated figures and events. Are noncash items, working-capital movements and financing flows included only in the views where they belong? If the forecast assumes different choices as events unfold, can the firm tell which commitment to make in time to act (§4.6)?

### FIN.4:8 - Common Anti-Patterns and How to Avoid Them

Copying profit into a cash forecast hides collection and payment timing; construct the bridge. Removing all allocated costs as irrelevant can also remove an incremental commitment; recover the resource consequence. Adjusting the forecast to a target removes its predictive use; retain the two purposes.

### FIN.4:9 - Consequences

Finance obtains a coherent input for liquidity or valuation and can explain why it differs from a report. Reconciliation takes effort, but the method limits that effort to differences that affect reliance or the decision.

### FIN.4:10 - Architectural Rationale

An operating forecast, an accounting representation and a funding account describe connected consequences through different quantities. Keeping the events behind those quantities visible makes the transformation explainable: a sale creates revenue and perhaps a receivable; collection settles the receivable and supplies cash. The roll-forward retains both meanings instead of choosing whichever number favors the proposed action.

MA supplies the demand and resource construction and the reconciliation of reporting views. FIN.4 adds the receiving financial purpose, the connected position and cash account, and the feedback from financing choices. FIN.6 supplies a project's incremental comparison when one is needed. A coherent company forecast does not identify which consequences belong to one investment rather than its feasible alternative. FIN.7 supplies the assumptions for a continuing value when the valuation needs one.

More detail is useful when it can reveal a timing gap, nonlinear cost, changed claim or material source discrepancy. It is burdensome when it merely reproduces an already adequate ledger. Choose resolution from the receiving consequence and preserve the route back to the operating assumption when the forecast needs adaptation.

### FIN.4:11 - SoTA-Echoing

The [MA 1.0 language][MA] develops operating forecasts and the reconciliation of operating, reporting and cash accounts, while separating forecast from target and allocation. [OpenStax 2e's financial-forecast construction][OS-FORECAST] connects income and position projections. FIN.4 uses the supplied operating work and develops the required finance account, with an unresolved funding need returned as such. Changed source meanings, collection assumptions or receiving use reopen the projection.

[Paragraphs 48–49 of IAS 16](https://www.ifrs.org/content/dam/ifrs/publications/pdf-standards/english/2022/issued/part-a/ias-16-property-plant-and-equipment.pdf?bypass=onStep#page=14) illustrate why the depreciation charge and the period’s expense can differ. In §§4.3–4.4 the movement of that cost through inventory determines the adjustment needed to match the direct cash account. Obtain the reporting rules applicable to the business before assigning the charge.

### FIN.4:12 - Relations

FIN.2 uses dated cash; FIN.5–FIN.9 use matching valuation inputs; FIN.10–FIN.12 use debt-service and covenant projections. FIN.17 updates the relied-on projection. [MA][MA] and [FDM][FDM] provide specific missing accounts without becoming mandatory first steps.

### FIN.4:End

# Part B - Investment and value

## FIN.5 - Estimate Cost of Capital and Financing Constraints

**Type:** Method

**Status:** Stable

### FIN.5:0 - Use this when

A valuation needs a discount rate, or an attractive financing rate is being used as if it were the required return on the whole investment. Match the return estimate to the cash flows and claims being valued. A sufficient supplied rate with the right grounds can be used directly. Use the construction below when those grounds are missing or the project's risk or financing differs.

### FIN.5:1 - Problem frame

The analyst estimates the return capital providers require for the claim being valued and identifies relevant financing constraints. Management separately chooses the minimum return it will accept for a project. An obtainable borrowing offer states financing terms; an authorized financing decision permits a specified action.

The calculation needs an understanding of investment returns and present value, and evidence about the market and business being valued. Beta, market premium and financing weights are explained below. Market observations can come from an exchange, a central bank, a data provider or a qualified valuation supplier. Recover their date and definitions, and explain their relevance to the valued claim.

### FIN.5:2 - Problem

Discounting below the required rate inflates the present value of future receipts. For a future cost it increases the present burden (§4.5). Using a corporate average for a materially different project hides risk. Nominal, real, pre-tax and after-tax quantities can be combined into a number with no coherent meaning. Even correct arithmetic gives a fragile answer when the inputs' construction is unknown.

### FIN.5:3 - Forces

Use a tractable estimate while respecting uncertainty in market evidence, risk and future financing. Compare rates on the same basis while allowing for differences between projects and claims. More peers or a longer history can add observations while making the business comparison less relevant.

### FIN.5:4 - Solution

1. **Match the claim and the cash flows.** Identify operating cash available to all capital providers, cash available to common equity, or another specified claim. Fix currency, valuation date, timing, inflation and tax basis. FIN.4 supplies the projection; FIN.6 excludes financing payments from the operating cash flows discounted at WACC. Recover the debt policy from the financing terms and supported plan: which amounts are fixed or repaid, and when borrowing is reset to market value. Establish how the resulting interest deductions are used and priced before selecting a beta-transfer model below.

2. **Choose a return model for that use.** One route for equity is CAPM: required equity return = risk-free return + equity beta × market equity premium. Beta measures how the equity return varies with the chosen market's return; it is not the probability of project failure. This model prices exposure to market risk for a diversified investor. Use the fuller construction below when estimating its inputs. A private company may use comparable listed businesses, but concentrated ownership, market access and the valuation's purpose can require another supported return model or valuation adjustment. Establish that basis before adding a “private-company premium”; [CFA's private-company discussion][CFA-PRIVATE] identifies these differing circumstances. If a needed adjustment is unsupported, return a conditional estimate and name the missing evidence.

3. **Estimate a current debt return for comparable borrowing.** Start from current traded debt or obtainable terms with matching currency, maturity, security and priority. Separate the benchmark rate from the credit spread; explain which issuer and financing conditions make that spread relevant. The coupon on an old loan need not be today's borrowing cost. A yield based on promised payments can approximate the required expected return when expected default losses are immaterial; otherwise estimate expected receipts and losses consistently with the valuation model. FIN.10 supplies net proceeds, fees and actual payment terms for an issue comparison. A one-off issue fee belongs in that financing comparison or its explicit valuation effect, rather than silently becoming a perpetual debt spread.

4. **Combine matching returns and financing weights.** For the matched debt-and-common-equity model, WACC = E/(D+E) × required equity return + D/(D+E) × debt return × (1−usable marginal tax rate). E and D are market values of the claims, or a justified prospective market-value mix supplied by FIN.11. For traded equity, price times the relevant share count supplies a starting value. For untraded claims, use FIN.7's valuation for the identified interest or an adequate supplied value; carry a material valuation range into the weights. Other claims require their own weights and treatment. Book amounts are usable proxies only with a reason they approximate the needed values. The tax adjustment requires applicable deductibility, timely usability and the financing/tax-shield model used in the risk transfer.

5. **Value financing under the selected policy.** Use the peer's and project's own policy assumptions in the construction below. A fixed debt amount, a repayment schedule and a repeatedly restored market-value share can require different valuations. For a schedule outside the supported constant-WACC case, use adjusted present value: discount operating cash flows at the unlevered required return, then add the present value of usable financing benefits and subtract financing costs, including relevant distress effects. Calculate the tax savings on the actual debt and deduction schedule; price their risk explicitly. Do not also include those same benefits in an after-tax WACC. The [APV explanation and worked valuation][DAM-APV] develop the separate-effects approach. Which quantity does the policy fix? For a target share of debt in the combined market value of debt and common equity, use that mix to estimate returns where the model supports it. Multiply the resulting positive combined value by the share to recover the debt value the policy requires at that date. For a fixed repayment schedule, value the debt claim and divide by the positive combined value to find its share. Where the amount borrowed affects the valuation, [find a consistent issue size](https://fpf.tools/FIN.11:4.4). Use the issue terms to convert the proposed borrowing into net proceeds (FIN.10 §4.3). FIN.12 supplies the access constraints.

6. **Return a usable estimate and its sensitivity.** Give the rate or range, the claim and cash-flow basis it supports, the relied-on inputs and dates, and the assumptions whose change would alter the decision. Propagate plausible changes into FIN.6–FIN.8's valuation. If the signs differ, establish who can choose the policy and which criterion the recipient uses. If the recipient controls the financing policy, an available policy meeting the investment criterion can support a decision to proceed. A loss in one admitted state rules out a guarantee under that policy. If the commission is to find any policy that protects value in every admitted state, another available policy may satisfy it. If the choice turns on an unresolved fact, compare investigating it with acting now or deferring. Keep the estimated investor return, management's chosen project-acceptance minimum and the quoted borrowing offer distinct.



#### FIN.5:4.1 - Understand what the required return represents


Capital committed here cannot simultaneously be used in an available alternative of comparable risk. The required return represents that opportunity cost in the selected valuation model. It is not an extra payment appearing in the operating cash account, a promise that the project will earn that amount, or management's wish for a larger margin of safety. NPV tests whether the projected cash more than compensates for that opportunity cost.

In CAPM, the additional compensation concerns the claim's co-movement with the market opportunity set for a diversified investor. A firm-specific failure can still reduce expected receipts even where that particular risk earns no separate market premium. Model the failure's consequences in expected cash; do not treat “diversifiable” as “cannot lose money.” Conversely, a large spread of possible outcomes does not by itself identify the beta or required premium.

Identify how risk is represented before changing either cash or the rate. Expected cash flows include losses from default or business setbacks, weighted by the supported probabilities of those outcomes. A market-risk premium prices the claim’s exposure to movements in the market. Double counting occurs when the same compensation for risk has already been deducted in a certainty-equivalent cash amount and is charged again through a risk-adjusted rate. A deliberately conservative management scenario is neither automatically an expectation nor a certainty equivalent.

A low borrowing offer does not make operating risk disappear. Lenders and equity holders have different claims on the same business, and a guarantee can shift who bears a loss without eliminating its cost. A subsidy or concession can have value, but identify the resulting financing benefit and its conditions separately. Do not replace the entire project's required return with the subsidized loan's coupon.

The applicable investor and valuation purpose matter. A traded diversified-investor valuation and a particular undiversified owner's reservation value need not use the same risk preferences or model. Identify that change through FIN.1 and obtain the appropriate supported approach. Adding several unexplained premiums for size, private ownership, country and “project uncertainty” can charge overlapping effects without establishing any of them.



#### FIN.5:4.2 - Build the risk-free return and market premium


Obtain a default-free benchmark in the cash-flow currency at the valuation date. Its maturity or term structure should match the cash-flow horizon: a short bill repeatedly rolled over does not fix a long-term return. Where maturity differences matter, use the relevant zero-coupon curve and dated discount factors. A government yield containing material default risk needs an explicit adjustment or another supported benchmark. Real cash flows need a real return basis. [The risk-free-rate explanation][DAM-RF] develops these matching choices.

Choose an equity premium for the same market and benchmark convention. A historical estimate compares equity total returns with the specified risk-free returns over a stated period; the period and averaging convention affect it. An implied estimate solves for the return consistent with the current market price and forecast distributions, then subtracts the matched risk-free return. It depends on the forecast and pricing model. Compare defensible estimates when the choice matters; a historical average is not an observed future premium. [The estimation discussion][DAM-INPUTS] explains the trade-offs.



#### FIN.5:4.3 - Match business exposure to the project


A corporate average is usable for a project only insofar as the valued activity and financing assumptions are comparable. Look for what could change demand and prices in each business. For example, trace customers’ orders back to what they use the product for and to their alternatives. Trace those changes through the project’s sales and costs and those of the business used for comparison. Use orders and purchasing terms to separate payments that can adjust from those already fixed. Check which changes could affect many orders through one customer or supplier and how contracts or regulation alter the response. A familiar industry label alone does not establish the same exposure.

For a corporation with several activities, use the relevant business contribution rather than the average exposure of unrelated divisions. The bottom-up construction below lets an analyst valuing a project without traded equity use evidence from comparable activities. A new project serving different customers or operating with a materially different cost structure may need its own comparison. Explain the difference before deciding that finer estimation is worthwhile; numerical precision cannot rescue an economically poor peer.

Distinguish the uncertainty of the estimate from the underlying investment risk. An imprecisely estimated beta is a reason to inspect the sample, compare an alternative estimate or carry a range. Raising the central rate merely because the analyst is unsure does not identify the price of bearing that risk. A larger peer set can reduce some estimation noise while introducing less comparable activities, and common source errors do not vanish through averaging.

Account for changes in business mix, contract protection and operating conditions over the valued horizon. A past regression can describe exposure that the proposed operation no longer has. In a cross-border activity, currency matching does not by itself settle the risk of customer demand, enforceability, restrictions or transfer of proceeds. Model the relevant operating and payment consequences and obtain an evidenced risk treatment; place of incorporation alone does not determine a universal surcharge.

Retain the economic reason for the chosen estimate. When operating scale, contractual protection or customer mix changes, identify which risks the business still bears and which assumptions in the estimate need to change (§5).



#### FIN.5:4.4 - Recover business risk before transferring a beta


For a listed comparable business, obtain aligned stock and market total returns, including distributions, for the same periods. Subtract each period's risk-free return to obtain excess returns. If x is market excess return and y is the claim's excess return, estimate beta as Σ[(x−mean x)×(y−mean y)] / Σ[(x−mean x)²]. This regression slope is defined only when the observed market excess returns vary. A constant market series gives a zero denominator and leaves this estimate unavailable. The same calculation can estimate a traded debt claim's beta when suitable return data exist. Alternatively, obtain an estimate with those definitions. Examine the window, market benchmark, infrequent trading and business changes before using it.

Choose peers for their operating exposure and establish the financing policy underlying each estimate. Use financial statements, repayment terms and supported refinancing assumptions to distinguish a fixed amount from a market-value target and its reset dates. Then select the project's forward policy from FIN.10–FIN.11. A matching current D/E ratio alone does not establish a matching policy.

Let a express the financing model’s adjustment. Use the factor for a policy only when its financing and tax conditions hold. For these two policies assume a positive constant expected debt return kD at which the interest deductions can also be valued.

| Financing and tax-shield model | Factor a |
| --- | --- |
| Permanent fixed debt amount; constant usable tax rate t; tax savings have debt risk. | 1−t |
| Debt reset each year to a constant share of market value; constant usable t and debt return kD; the next year's tax savings have debt risk, while later debt resets follow business value. | 1−t×kD/(1+kD) |

**How much of the deduction stream is tied to the debt amount D set now?** Suppose the next reset is in n years. The model assumes an expected usable tax saving of `t × kD × D` at each year end through that reset. Discount each saving at kD. The present value of these savings per unit of D is the sum of `t × kD/(1+kD)ʲ` for years j from 1 to n. Each term is t times the fall in the discount factor from year j−1 to year j, so the sum is `t × (1−(1+kD)⁻ⁿ)`. Multiply by D for the value on the whole amount. Subtract the per-unit value from one to get a. Permanent fixed debt takes the limit as n grows. Because kD is positive, the discount factor tends to zero and the recurring tax savings have value t×D. At zero interest with no deductible charge there is no such saving. Annual resetting uses just the first term. Later debt amounts depend on business value.

Both models require usable deductions and treatment of additional financing frictions. With risky debt, establish who shares a loss and how the parties treat a cancellation for tax purposes before pricing the deductions at the expected debt return. Another treatment can change the tax-shield discount rate. [The policy derivation, especially equation 11 and footnote 9][ALS-POLICY] explains those conditions. A finite fixed loan does not satisfy the permanent-debt premise. Use its dated financing effects in step 5. If the debt policy or the risk of its tax savings lacks support, obtain that basis or keep the valuation conditional.

For each peer and the target, check that the market value of equity E is positive before using D/E. If it is zero, return to the claim being valued and use a model that does not require this ratio. Why weight debt by `a`? Under the chosen policy, the tax savings tied to today’s debt amount are worth `(1−a)D`. Count their market exposure separately. The models above assign those savings the debt beta. Deduct their value times that beta from the exposure of all the claims together. This leaves equity’s exposure plus that of `aD` of debt. Use this transfer when the remaining assets, including the effect of later resets, carry the business beta. When each period’s return combines claim returns with the same weights, its beta is the weighted average of their betas. For the same observations, the slope above has a common denominator and its numerator adds with those weights. Equating the two accounts of the remaining exposure gives `(E + aD) × βU = E × βE + aD × βD`. For positive `E + aD`, divide by that value to remove each peer’s financing effect as βU = [βE + βD×a×D/E] / [1 + a×D/E]. Apply the target's own factor and debt estimate as βE = βU + (βU−βD)×a×D/E. Here βU is unlevered business beta, βE equity beta and βD debt beta. Set βD to zero only when negligible debt market risk is a justified approximation.

Combine relevant business estimates only after removing their financing effects. Material excess cash or a different business mix needs separation; revenue weights need not equal business-value weights. Use a supported debt-beta estimate or a range when debt risk matters. [The fuller bottom-up-beta treatment][DAM-BETA] develops peer selection and combination; the policy choice above qualifies its tax-adjusted transfer. Compare the resulting valuations when more than one financing policy remains plausible. If policies give different recommendations, recover who chooses the policy and what must hold across policies (§4, step 6). A single representative rate can hide both a viable choice and a failure of a guarantee.



#### FIN.5:4.5 - Use discount factors and financing effects on compatible grounds


A single annual rate is a useful compression only when the valued cash and financing model support it. For deterministic annual forward discount rates r1 through rt, the discount factor to time t is 1/[(1+r1)×...×(1+rt)]. A time-t spot rate zt instead gives 1/(1+zt)^t. Do not treat a quoted spot rate as a one-year forward rate and compound both adjustments. For risky cash, use a pricing model or factors that account for the risk as well as the term structure.

When risk changes over time, identify which remaining claim is exposed to which conditions before selecting its pricing model. A fixed contractual payment, an uncertain operating receipt and an exercisable option can have different risks even when they occur on the same date. Value materially different components on their matched grounds and combine their present values. FIN.8 supplies the changing contingent payoff of an option.

For a certainty-equivalent approach, value each dated claim. Divide its present value by today’s positive price of one certain unit payable on the same date in the same currency. Buying that many units has the same cost. Discount each resulting certain amount using its matching risk-free factor (§5).

Can you recover the amounts by date from the value of the whole stream? If two components can vary freely, adding to one present value and subtracting the same amount from the other leaves the total unchanged. The two certain amounts change. Obtain grounds for the allocation or keep the contingent payments explicit. For an expected-cash approach, use the required expected-return model that prices those cash flows. Apply the risk adjustment once in the chosen representation.

Do not apply an increasing “risk rate” indiscriminately to unavoidable future costs. A higher positive discount rate reduces the present magnitude of a negative payment and can make an adverse obligation appear cheaper. Establish the payment's own risk and timing. Similarly, a bond yield computed from promised payments includes a different relationship between price, default losses and receipts from a required return computed on expected payments. When losses matter, obtain the expected payment/recovery account and its matching pricing basis rather than transferring the promised yield unchanged.

APV is especially useful when the financing schedule must remain visible. It separates operating value from the usable deductions, subsidies, issue costs and other financing effects that change value. Value each effect once with its own timing and risk. Adding a distress estimate already included through lost customers or recovery flows would count that consequence twice. Omitting such effects merely because a tax-shield calculation is precise would overstate the benefit of borrowing.

Calculate how a defensible range of rates affects the decision. When the value difference varies continuously and strictly in one direction, one break-even rate can separate the choices. Otherwise [examine the full profile](https://fpf.tools/FIN.6:4.4) over the supported rates. Split the comparison where terms change. Within each part find where the two values coincide, including isolated ties and whole intervals of equality. Compare the choices between ties and at each included boundary (§5). If you can only establish the ranking for part of the range, say which rates remain unresolved. More displayed decimals cannot settle uncertain debt policy or business comparability. Return the rate's grounds and the condition that would change the choice. FIN.11 helps the corporation compare financing mixes, and FIN.12 tests what financing it can obtain.

### FIN.5:5 - Archetypal Grounding

**Combining supplied inputs.** All numbers here are constructed. Suppose the supplying analysis has already qualified equity return 9% (3% + beta 1.2×premium 5%), debt return 6%, market equity 60, debt 40 and a usable 25% debt-tax adjustment for the receiving valuation. Their WACC is 0.6×9% + 0.4×6%×0.75 = 7.2%. Holding the returns and weights fixed, removing only that tax adjustment gives 7.8%. To construct the inputs, compare business exposures and recover each party’s financing policy (§§4.3–4.4). Here is one such calculation.

**Constructing a project rate.** To apply §4.4, assume proportional loss-sharing and tax-exempt debt cancellation throughout these comparisons, with deductions priced at the expected debt return. Take a peer with equity beta 1.15, debt beta 0.6, a positive expected debt return and market D/E of 0.5. Stipulate that it maintains a permanent fixed debt amount and that its constant 25% usable tax savings have debt risk. Its factor is therefore 0.75, giving βU = (1.15 + 0.6×0.75×0.5)/(1 + 0.75×0.5) = 1. Assume comparable operating exposure and no material excess cash.

The project instead resets debt each year to 40% of the remaining project's market value, with final repayment at year 2. Assume no additional financing costs in either project policy. Use the annual model's stated tax and loss-treatment assumptions, a flat 3% risk-free curve, market premium 5%, debt beta 0.6 and matched debt return kD = 3% + 0.6×5% = 6%. The factor becomes 1−0.25×0.06/1.06 = 0.985849. With D/E = 40/60, equity beta is 1 + (1−0.6)×0.985849×40/60 = 1.262893, equity return is 9.314465%, and WACC is 7.388679%.

Apply FIN.6 to an investment of 1,000 and expected after-tax operating cash flows of 556 at each of the next two year-ends, before financing payments. NPV at the constructed annual-policy rate is −1,000 + 556/1.07388679 + 556/1.07388679² = −0.13, rounded. Both receipts are positive, so NPV falls as the rate rises. The unique break-even rate above −100% is about 7.379143%. Using the earlier supplied 7.2% would give +2.48, but that earlier input does not establish the annual-policy rate for this business. Using the 6% debt return gives +19.37 and prices the wrong claim. The isolated 7.8% sensitivity gives −5.78.

**What could we recover from the present value?** Suppose the annual model supports the two separate present values in this calculation. For year `t` the certain unit costs `1/1.03ᵗ` today. By §4.5 the equivalent payment is `556 × (1.03/1.07388679)ᵗ`, about 533.28 at year 1 and 511.48 at year 2. Discounting those amounts at 3% recovers the same total before rounding. Knowing only that total would leave the division between dates open.

**Changing the financing policy.** The annual-policy valuation implies initial debt of 0.4×999.868382 = 399.947353. Now hold that same amount until final repayment in year 2, instead of resetting it in year 1. Assume the expected tax savings are 0.25×0.06×399.947353 = 5.999210 each year, priced at the debt return under the stipulated tax/loss treatment. The unlevered required return is 3% + 1×5% = 8%. APV is 556/1.08 + 556/1.08² + 5.999210/1.06 + 5.999210/1.06² = 1,002.49. NPV is +2.49. This is a finite schedule calculation; the permanent-debt factor was used only to recover the stipulated peer's business risk. If the debt policy is assigned externally and remains unknown, the NPV depends on which policy applies. A corporation entitled to select and support either policy can compare them as financing alternatives. A requirement for nonnegative NPV under both policies is already violated by the annual-reset case.

**Changing business risk.** Would a larger plant, a long-term offtake agreement or a different customer group change the operating exposure used in §4.3? Return to annual debt resetting and use a supported unlevered beta of 1.4 for a more cyclical business. Hold the illustrative debt risk, financing share and other model assumptions fixed. Equity beta becomes 1.925786, equity return 12.628931%, WACC 9.377358%, and NPV −26.92. This adaptation requires the project's operating-risk estimate. An actual leverage change would also reopen the debt estimate. The valuation does not establish funding access or authorize investment.

### FIN.5:6 - Bias-Annotation

Quoted market data may be stale, incomparable or unavailable for a private corporation. A model can conceal judgment in its beta, premium or target leverage. A narrow peer set can be noisy; a broad set can describe the wrong business. Expose action-changing uncertainty instead of reporting extra decimal places.

### FIN.5:7 - Conformance Checklist

Do the claim, currency, inflation, tax and timing bases match? Trace risk inputs and financing weights to the dated evidence, estimates and policy assumptions used to obtain them. Does a peer comparison separate operating from financing risk using its own debt policy? Does the target calculation use the target's policy and tax-shield risk? Is the tax benefit usable under the assumed conditions? Do plausible changes alter the valuation or next action? For each rate used, identify the claim it prices, the acceptance criterion management chose or the payment terms the lender offered, as applicable.

### FIN.5:8 - Common Anti-Patterns and How to Avoid Them

Using book weights merely because they are easy to find can misstate the relevant financing mix; recover suitable values or qualify the estimate. Adding a risk premium after already making the same risk adjustment to cash flows double-counts it; identify where each effect enters. Copying a peer's equity beta into a differently financed project transfers the peer's financing risk as well as its business exposure.

### FIN.5:9 - Consequences

The valuation has an interpretable rate and sensitivity range. A rate range can support a robust choice or identify the uncertainty on which the choice turns. The analyst can request the particular missing input instead of substituting an unsupported corporate average; to establish access to financing, identify the source of the funds and check the conditions for using them. If the corporation relies on a counterparty, an existing commitment may already cover the need.

### FIN.5:10 - Architectural Rationale

The required return expresses the opportunity cost of committing capital to the valued risk. Equity holders receive what remains after senior claims, so the same business can have different equity risk under different financing. Separating business exposure from financing explains both the peer adjustment and why a low debt return cannot price the whole operation.

The debt policy also determines future deductions. A fixed borrowing amount and an amount reset with business value expose those tax savings to different risks. That is why policy selection precedes beta transfer. WACC is a convenient operating discount rate when its model fits; APV keeps dated financing effects explicit when the fixed-rate representation does not. The choice depends on the financial arrangement and tax basis, not on which calculation gives the preferred NPV.

### FIN.5:11 - SoTA-Echoing

[OpenStax 2e's WACC treatment][OS-WACC] develops the weighted calculation and estimation uncertainty. CFA Institute's public [2026 cost-of-capital discussion][CFA-COST] emphasizes model, financing and tax choices; its [private-company discussion][CFA-PRIVATE] qualifies transfer to another valuation setting.

Damodaran's historical explanations develop [benchmark matching][DAM-RF], [return inputs][DAM-INPUTS], [business-risk transfer][DAM-BETA] and [separate financing effects][DAM-APV]. Arnold, Lahmann and Schwetzler's [2017/2018 analysis][ALS-POLICY] makes the financing-policy condition operational. FIN.5 uses those model distinctions with current application data and the applicable tax basis. Historical quotations and numerical proxies cannot by themselves establish either for the present valuation.

### FIN.5:12 - Relations

FIN.4 supplies cash flows; FIN.6–FIN.8 use matching rates. FIN.10 supplies actual financing terms, FIN.11 compares financing mixes, and FIN.12 tests access constraints. FIN.17 refreshes changed inputs; FIN.18 handles a material change in rate-estimation method.

### FIN.5:End

## FIN.6 - Value Capital Projects

**Type:** Method

**Status:** Stable

### FIN.6:0 - Use this when

The corporation can invest in a project and needs to know what it adds relative to the relevant alternative. Construct incremental project cash and value it on matching grounds. If sufficient cash flows and discount factors are already supplied, start with the NPV calculation. Competition for scarce capital among several projects uses the result in FIN.9.

### FIN.6:1 - Problem frame

The analyst values a specified project alternative against a feasible baseline. Familiarity with financial statements, compounding and present value is assumed; the construction below supplies the project-specific cash-flow choices. FIN.4 provides missing projections and reconciliations.

The result is a financial assessment of incremental consequences. Operating feasibility, available funding and authorization require their own grounds.

### FIN.6:2 - Problem

Accounting return, payback and gross revenue can favor a project whose incremental value is negative. A project account can omit value lost elsewhere in the corporation, treat a past expense as a future payment, or assume that working capital and assets turn back into cash merely because the forecast ends.

### FIN.6:3 - Forces

Capture consequential cash effects without building an unnecessarily detailed model. Compare value over time while exposing uncertainty, strategic dependencies and limited funding.

### FIN.6:4 - Solution

1. **Choose the comparison.** Specify the project and a feasible baseline: continue, replace, defer, stop or another feasible course. Compare both over dates that include their material consequences. Obtain adequate operating quantities, capacity and service consequences; a technically impossible plan has no actionable investment value.
2. **Construct the difference in cash.** For each alternative, project the receipts, operating payments, taxes, investment and ending consequences at their expected dates. Use the construction below when an account supplies earnings rather than cash. Subtract baseline cash from project-alternative cash at each date. Include effects elsewhere in the corporation, such as business displaced by the project. If the question is whether to commit a resource, compare with its best feasible alternative use (§4.2).
3. **Match the claim and financing basis.** For an operating valuation, use after-tax cash before financing flows with FIN.5's matched valuation basis. Do not subtract new borrowing's interest and principal from cash discounted at WACC. A finite debt schedule may instead require FIN.5's separately valued financing effects. For an equity valuation, include new borrowing and subtract debt service and other prior-claim payments, with the actual financing-related tax change, then use the corresponding equity return.
4. **Value the dated difference.** NPV is the sum of incremental cash multiplied by factors bringing it to the valuation date. With a constant annual rate r, a flow CF at year t has present value CF/(1+r)^t; include the initial outlay at t = 0. Use date-specific factors when irregular timing matters. When components need different risk bases, value them on their matched grounds before combining value differences. Separate disposal and runoff from continued operation; obtain a supported continuing value from FIN.7 when activity remains beyond the forecast.
5. **Find what can change the answer.** Solve for a decision-changing input or examine an adverse case. A sensitivity changes one assumption; a scenario combines mutually consistent changes. Rebuild affected taxes, working capital, ending effects and, when risk or financing changes, the discount basis. Use probabilities only when they support the intended expected-value claim. Apply the requested criterion. For a guarantee, an attainable adverse outcome can settle rejection. A conservative interval crossing the threshold may only leave the sign open. For an expectation, use the justified distribution and valuation basis. For a choice among policies, compare the policies the decision maker can actually implement.
6. **Use supplementary measures for their own questions.** IRR solves for a rate that makes NPV zero; payback locates recovery of the initial outlay. IRR can misrank mutually exclusive projects of different scale or timing. With unusual cash-flow signs, there may be more than one IRR or none. Ordinary payback omits time value and flows after recovery; discounted payback still omits later value. Accounting measures answer an earnings question.
7. **Return the value and its conditions.** Include the baseline, cash and return basis, and the threshold or uncertainty that changes the recommendation. Obtain valuable exercisable flexibility through FIN.8 and interactions or capital rationing through FIN.9 when material. FIN.2 separately tests whether the payments can be funded.



#### FIN.6:4.1 - Construct the project cash account


Start with the decision the corporation can still change. A past irrecoverable study cost cancels from the comparison. Its future tax effect also cancels if both alternatives obtain it; retain a refund, deduction or other future consequence that differs. For an allocated overhead, compare the underlying payments and alternative uses with and without the project. Count only the consequences that differ. For cannibalized business, subtract the contribution lost after avoided costs, not automatically its gross revenue. For a resource with another feasible use, include the cash forgone under that use. A with/without projection already containing that loss needs no second opportunity-cost charge.

A compact bridge is available when the account's only noncash charge is depreciation and the relevant taxable income is taxed at a fully usable rate τ in the same period:

FCF_t = (R_t − C_t − Dep_t) × (1−τ) + Dep_t − Capex_t − (NWC_t − NWC_(t−1)).

Apply it to each alternative and subtract their resulting flows. R and C are period revenue and operating cost before depreciation, Dep is the tax depreciation used in this simplified account, and Capex is the dated capital payment. NWC is operating receivables plus inventory less operating payables, excluding cash, debt and tax balances. With C measured before depreciation, exclude depreciation from both inventory balances in this calculation ([FIN.4 §4.4](https://fpf.tools/FIN.4:4.4)). For the NWC adjustment, compare the changes over time within the alternatives or use the equivalent calculation in §4.3. If other operating balances matter, include their cash effects explicitly.

Depreciation reduces the tax base but is added back because it is not another payment for the asset. If tax depreciation, deductible costs, losses or payment dates differ from the shortcut's assumptions, replace the formula's tax charge with the actual unlevered cash-tax schedule. Obtain the applicable tax treatment and use deductions only when the corporation can realize them. Capital and working-capital payments occur when needed, including before operations begin. A direct receipt/payment forecast that already includes collections and supplier settlements needs no additional working-capital subtraction.

At a finite ending, estimate realizable asset-sale proceeds, their taxes, recoverable working capital, and closure payments. Include only recovery supported by the runoff: an uncollectible receivable is not a terminal receipt. If the activity continues, its continuing value needs the investment and working capital that sustain it. Do not also liquidate those same continuing assets in a separate terminal inflow.



#### FIN.6:4.2 - Make the baseline and project boundary economic


The relevant comparison is what would happen with the action versus the attainable continuation without it. “Without” need not mean unchanged sales forever. Competitor entry, asset wear, contractual commitments and maintenance can change the baseline even if the corporation takes no new initiative. A product launch should bear the loss of existing contribution caused by the launch. A loss that also occurs under the baseline cancels.

Use operating evidence to establish those effects. A new machine may reduce scrap, require retraining and cause a shutdown before it produces savings. Include each consequence at the time it changes money. To forecast a saving from a proposed productivity improvement, identify which resource commitment, purchase or opportunity would change. To claim a realized saving, establish which change occurred. If staff time is freed but payroll and other feasible uses do not change, an allocated labor saving is not yet an incremental receipt. The operating account can still show a useful capacity gain; FIN.9 considers the value of its attainable uses.

For a scarce resource, compare its feasible alternative use. Selling the asset, renting it to an available tenant and putting it to another use have different cash consequences. For a choice among these uses, compare the after-tax proceeds net of the cost of each arrangement. Include the value left at the end. Use the best feasible continuation forgone on the decision maker’s criterion. If asked for the difference between two specified projects, include only the uses that differ. Two projects that occupy the same space for the same time on identical terms forgo the same rent. It cancels between them even when renting out the space beats both. If a with/without account already includes the alternative's lost cash, do not subtract another imputed rental or sale amount. A resource with no attainable alternative can have a low immediate opportunity cost even when its historical purchase price was high.

Starting with the proposed work, follow each change in orders, commitments and use of shared resources into the other activities it affects. Include what changes their cash or the options being compared. Stop extending the comparison where the remaining effects cancel or cannot matter to the result. Infrastructure needed by several products may require a combined investment comparison; charging its whole cost to the first proposal and ignoring the later uses can misstate the choice. Conversely, calling all hoped-for later projects part of the first one can credit benefits without their investment or feasible access. FIN.9 compares the whole combination, and FIN.8 tests the contingent later opportunity and its acquisition route.

Keep the timing of the decision visible. A study already paid for can be irrelevant to the next commitment while remaining relevant to whether the corporation's whole development program is worthwhile. Ignore the sunk payment in the forward choice, but do not erase it from learning about that earlier policy. A cancellation fee, recoverable deposit or future tax consequence can still differ now even though the associated contract or expenditure began earlier.



#### FIN.6:4.3 - Treat working capital, replacement and endings as dated consequences


Working capital often has to be provided before the sales it supports. Establish the required inventory, credit sales and supplier terms, then forecast balances and their cash movements through FIN.4. Calculate the change over time for each alternative and subtract the baseline change (§4.1). If the extra balance over the baseline is already known on the same basis at both dates, its closing amount less its opening amount gives the same difference. Subtract the increase to obtain the cash effect. A continuing increase in sales can require continuing investment in receivables and inventory, so a cash margin alone does not represent all money distributable.

At startup, distinguish amounts already tied up under the baseline from extra amounts caused by the project. At shutdown, model the actual collection and settlement process. Recovering inventory, receivables and deposits can take several periods and incur losses or tax. Settling payables and closure obligations can require cash after sales stop. A terminal line equal to the opening working-capital investment is justified only when that amount is recoverable under the case conditions.

A replacement decision includes the old asset's attainable continuation and the new asset's installation, service and disposal consequences. The old purchase cost is sunk, but sale proceeds, a changed tax payment, avoided maintenance or remaining service can matter now. An accounting write-off alone is not a cash payment; include any cash that the write-off changes through tax or contract terms. FIN.9 compares unequal service lives and available replacements when those choices are live.

When operations continue beyond the explicit forecast, value the continuing activity through FIN.7. That activity must retain the capital and working capital needed for its cash production. A liquidation recovery and a going-concern terminal value are alternative treatments of the same resources unless the valued activity explicitly excludes the assets being sold. Make the boundary clear before adding either amount.



#### FIN.6:4.4 - Interpret NPV and competing measures


NPV expresses the change in value at the comparison date after compensating capital at the matched opportunity cost. A positive NPV supports taking the project over its stated baseline on that financial basis. It does not prove that the project is the best of all mutually exclusive choices, that the cash can be raised, or that unmodeled obligations are satisfied. Those questions can require FIN.9, FIN.2 or the responsible practice.

Values can be added when the components' cash, interactions, claims and pricing grounds have been made compatible. The same is not true of IRRs: a percentage discards the scale of the value increment. A small high-percentage project can contribute less total value than a larger lower-percentage one, while limited capital can make a combination preferable to either ranking. Use the actual alternative cash and constraints.

For the conventional pattern of one initial outlay followed by nonnegative receipts, an economically relevant IRR can summarize the break-even constant rate. With later cleanup payments, additional investment or financing-like flows, the NPV profile need not decline monotonically with the rate. Several roots, or no useful root, may exist. Compute NPV at the warranted pricing basis. To rank two alternatives by NPV at one given rate, the difference between their NPVs suffices. If the rate dependence matters, compare values over the relevant range (FIN.5 §4.5). To locate every tie across a range of common constant rates r above −100%, divide the range wherever the terms change. Within each part with fixed annual flows over a finite term, subtract the second cash flow from the first at each date and put x = 1/(1+r). Each year t contributes its difference times x^t. If all differences vanish, the values tie throughout that part. Otherwise find all real roots of the resulting polynomial in the relevant x range, obtaining a checked calculation if needed. Convert back using r = 1/x − 1. To rank the alternatives, check the sign of the difference on each interval left after removing the ties. At each boundary in the range, apply the terms in effect there. A search for sign changes alone will miss a tie such as −100 + 220x − 121x² = −(10 − 11x)² at r = 10%. Selecting a favourable root cannot justify a recommendation.

Ordinary payback accumulates undiscounted net cash flows until the initial outlay is recovered. Discounted payback uses discounted flows but still stops counting later consequences. These measures can communicate capital exposure or a management recovery requirement. Neither establishes full value, and a project can recover quickly before incurring a major closure cost. If an actual constraint concerns payments by a date, use the dated liquidity and financing account rather than assuming a payback cutoff supplies it.

A modified return measure needs explicit financing and reinvestment assumptions. It may be useful for communication, but it does not create those opportunities or supersede the underlying value comparison. Computing NPV does not require the corporation to reinvest each intermediate receipt at the discount rate. Reinvestment opportunities become explicit alternatives when they are part of the decision; a chosen terminal-wealth calculation must state its own assumptions.



#### FIN.6:4.5 - Adapt the evaluation when uncertain facts or later choices matter


First identify what could change the cash or chosen alternative: price, volume, capacity, the feasible baseline, construction delay, investment cost, tax use or financing policy. A break-even calculation asks how far a specified input can move before the comparison changes. To find a tie, express the value difference in terms of that input, including its effect on both alternatives. If the difference changes at a constant nonzero rate per unit, divide the negative of the current difference by that rate to find the change needed (§5). Check the resulting input against the range and terms used. Where terms change, compare the values on either side and at the boundary. A reversal can occur without a tie. This calculation does not state the probability of the change. For an input related to other drivers, recompute their consequences in a coherent scenario rather than holding a physically incompatible combination fixed.

Distinguish a probability-weighted expected value from the NPV of a central planning case. FIN.4 explains why nonlinear capacity costs and timing can make them differ. A scenario can be useful without probability weights, but its existence alone cannot support an expected-return conclusion. For independent, identically distributed draws from a model with finite variance, the standard error of the sample mean falls as `1/√n`. This leaves the model assumptions to justify.

Ask which decisions remain available after information arrives. A fixed plan that continues investing after failure is different from a stage-gated plan that can stop. FIN.8 constructs the latter using only information available at each decision. Do not credit its avoided losses to a fixed project forecast and then add the option's full value again. The project result should identify whether it already contains the adaptive policy.

Determine which uncertainty could be resolved before commitment. Meet the applicable evidence requirements. For any further inquiry, use C.11.DUA to weigh what the answer could add to the assessment or decision against cost, delay and work displaced. If timely information is unavailable, apply the recipient’s criterion to the outcomes still possible. A bound may support a decision now, and a possible loss can settle whether a promised guarantee holds. Where the preferred action still depends on the outcome, give the conditional comparison or assess an attainable way to wait, change the project or protect the decision.

Explain the result against its baseline. Identify the cash effects behind the gain or loss, any threshold that could reverse the recommendation and any limit on acting on it. When the baseline changes, recompute the cash differences against it. For a commitment of a scarce resource, check its best attainable use forgone (§4.2). Change the discount basis only where its own grounds have changed. Section 5 shows how the project ranking can reverse even with unchanged project sales.

### FIN.6:5 - Archetypal Grounding

**With qualified supplied flows.** A constructed project pays 1,000 now and receives 600 at the end of each of the next two years. These are complete incremental after-tax operating cash flows; no terminal value remains. At a matching annual rate of 10%, NPV = −1,000 + 600/1.10 + 600/1.10² = 41.32. Equal annual receipts of 576.19 would give zero NPV. At a required return of 15%, the same 600 receipts give −24.57. Thus the result supports the project on the stated 10% basis, and the relevant return assumption can reverse it. The 41.32 is a value estimate; it does not supply the initial 1,000.

**Construct the flows from the alternatives.** A separate constructed two-year project requires equipment costing 900 and operating working capital of 100 now. The baseline continues the existing business and rents the available room for 40 per year. The project uses that room, generates annual revenue 1,100 and incurs operating costs 400. It also reduces the existing business's annual contribution after avoided costs by 60. There are no other operating changes. A study costing 30 was paid already and has no differing future tax effect; allocated headquarters expense of 50 per year would be incurred under either alternative.

Assume nominal amounts, a matched supplied annual return of 10%, and no debt. All operating receipts, payments and taxes occur at each year end; the initial working capital stays at 100 until its complete cash recovery at year 2. Under the stipulated tax rules, all the relevant income and deductions use 25% in the same year, tax depreciation is 450 each year, and no other noncash charge exists. At year 2, equipment with zero tax basis sells for 100, taxable in full, and closure costs 20 are deductible and paid.

| Incremental cash construction | Now | End of year 1 | End of year 2 |
| --- | ---: | ---: | ---: |
| Operating margin before depreciation: 1,100 − 400 − 60 − 40 | 0 | 600 | 600 |
| Cash tax on that margin after depreciation: (600 − 450) × 25% | 0 | −37.50 | −37.50 |
| Equipment payment | −900 | 0 | 0 |
| Working-capital investment and recovery | −100 | 0 | +100 |
| Equipment sale after tax: 100 − 25 | 0 | 0 | +75 |
| Closure payment after tax: −20 + 5 | 0 | 0 | −15 |
| Incremental free cash flow | −1,000 | +562.50 | +722.50 |

The annual operating cash can also be recovered as taxable operating income 150 × 75% + depreciation 450 = 562.50. The 900 equipment payment is counted once; the 30 study and unchanged 50 allocation cancel. At 10%, NPV = −1,000 + 562.50/1.10 + 722.50/1.10² = **108.47**.

**Change the baseline.** A credible alternative tenant offers 150 per year instead of 40. Holding the other case grounds fixed, the extra forgone rent is 110 before tax, or 82.50 after tax each year. The revised flows are −1,000, +480, +640 and NPV is **−34.71**. The rent that makes the project indifferent to this baseline is 40 + 108.471074/[0.75 × (1/1.10 + 1/1.10²)] = **123.33 per year**. If both tenants stand ready to sign on otherwise identical terms, the owner can earn 150 and should prefer that lease to the project on value. If the owner must decide before learning which rent will be available, the project fails a requirement for nonnegative NPV under every admitted rent. For NPV at the rent actually obtainable, establish the available terms or report what remains conditional. Obtain any confirmation still required. For a decision alone, seek firmer terms if they could make a worthwhile difference in time. The tax and timing assumptions are part of that threshold.

### FIN.6:6 - Bias-Annotation

Sponsor forecasts may overstate demand or understate implementation loss. An apparently conservative sensitivity can still omit a correlated adverse scenario. Keep operating evidence and the selected baseline visible.

### FIN.6:7 - Conformance Checklist

Does the evidence establish the dated cash difference the decision requires? A qualified complete schedule of incremental flows can suffice. Recover the separate alternatives when needed to establish a disputed difference or when they are part of the commission. Are opportunity cost, working capital, tax and terminal effects handled once? Do the cash and discount bases match? Is any claimed flexibility feasible, and is funding distinguished from positive NPV?

### FIN.6:8 - Common Anti-Patterns and How to Avoid Them

Charging an unchanged allocated overhead as incremental cost can reject a useful project; recover the resource effect. Ignoring cannibalized contribution can overvalue it; include the lost alternative cash. Choosing by highest IRR alone can discard more valuable feasible capital uses; compare their NPV and constraints.

### FIN.6:9 - Consequences

The result shows whether the project adds financial value on stated grounds and what changes the answer. The analyst can complete this valuation while funding for the initial investment or the project's operating feasibility remains unresolved. Building the two alternatives takes more work than discounting a supplied series; stop rebuilding when the supplied incremental series is sufficient.

### FIN.6:10 - Architectural Rationale

The difference between alternatives identifies what the present choice changes. The earnings-to-cash bridge locates payment and tax effects; discounting then compares their value across dates. Keeping these operations separate makes a wrong baseline or an omitted cash effect visible even when the calculated NPV has many decimal places.

A project account is a causal comparison as well as a set of quantities. If the baseline would lose the same customer or incur the same payment, attributing that whole effect to the proposal misstates its contribution. If the proposal changes another product or resource use, restricting the account to the sponsor's cost center loses a real consequence. The economic boundary follows the decision's effects, while FIN.1 preserves the corporation and claimant perspective.

Discounting expresses the value trade-off over time; it does not provide money on the payment date. A precise positive NPV can coexist with an insolvent implementation schedule. Nor does a fixed-project NPV settle whether waiting or making a smaller initial commitment is better. FIN.2, FIN.8 and FIN.9 can supply the comparisons that the decision still needs. Additional measures are useful when their own question is explicit, rather than as unexplained votes to be averaged with NPV.

### FIN.6:11 - SoTA-Echoing

The public [CFA 2026 capital-investment overview][CFA-CAPITAL] keeps after-tax cash, effects on the rest of the firm, double counting and real options central to appraisal. [Damodaran's Chapter 5][DAM-PROJECT], particularly its earnings-to-cash explanation and Illustrations 5.4–5.5, is an older developed treatment of input construction and timing. FIN.6 uses that explanatory work alongside the current professional framing; the historical examples do not supply current tax or market facts.

[Damodaran’s treatment of opportunity cost](https://pages.stern.nyu.edu/~adamodar/pdfiles/acf3E/book/ch6.pdf#page=15) uses the best alternative forgone. Section 4.2 distinguishes that choice from measuring a difference between two specified uses. A sponsor’s accounting return can omit both a displaced use and a cash outlay at closure. A complete schedule of incremental cash flows can already include the displacement and ending obligations. When it does, use it directly. Reopen the comparison if the baseline, the flexibility the company can exercise or the required return changes.

### FIN.6:12 - Relations

FIN.4 provides missing projections and accounting bridges; FIN.6 constructs the incremental project comparison, and FIN.5 supplies its matched return or financing-effects basis. FIN.7 supplies a needed continuing value. FIN.8 values flexibility; FIN.9 compares interacting uses. [MA][MA] and [OPS][OPS] supply missing resource and feasibility results. FIN.16 returns the financial recommendation.

### FIN.6:End

## FIN.7 - Value Assets and the Corporation

**Type:** Method

**Status:** Stable

### FIN.7:0 - Use this when

A decision needs the value of an asset, operating enterprise or ownership interest at a stated date. Identify the interest and the purpose of the valuation. A qualified supplied valuation may already answer the question. If a new valuation is commissioned, establish who is to develop it and which inputs may be reused. Where an independent judgement by a specified valuer is required, obtain that valuer’s judgement. If you hold that appointment, perform the work reserved to you under the terms of the engagement.

### FIN.7:1 - Problem frame

An income valuation requires familiarity with present value and required returns; market and asset approaches require comparable or asset-value evidence and the relevant adjustments. Choose an approach suited to the purpose and any applicable requirements. Obtain additional expertise where needed. An existing valuation can supply the result or the inputs that the engagement permits you to use.


The object is a value estimate for an identified interest under a stated premise and purpose. Operating enterprise value, equity value, transaction price and book amount can concern related objects while answering different questions.

### FIN.7:2 - Problem

An enterprise value can be quoted as the amount payable to shareholders without treating debt and other claims. A multiple from an unlike company or a perpetual-growth assumption can drive an apparently precise result with little support.

### FIN.7:3 - Forces

Use available market and operating evidence while retaining differences in rights, risk, control, liquidity and growth. Reconcile methods without mechanically averaging incompatible estimates.

### FIN.7:4 - Solution

1. Identify the asset or interest, ownership rights, valuation purpose and date. State the premise, such as continued operation or disposal, and the relevant information and scope limits. Use the terms of the engagement and the applicable standards when a formal valuation conclusion is required.
2. Select the income, market or asset approach that fits the subject and evidence. An income approach values expected cash; a market approach uses sufficiently comparable prices or multiples; an asset approach values the relevant assets and liabilities. Explain why a method contributes to this question.
3. For an operating income valuation, forecast cash available to capital providers and discount it on matching grounds. A common FCFF construction is after-tax operating profit plus noncash depreciation, minus capital investment and the increase in operating working capital. In a simple debt-and-common-equity case, FCFE is net income after interest and tax, plus noncash depreciation, minus capital investment and the increase in operating working capital, plus new borrowing minus principal repaid. Match the depreciation adjustment to the inventory movement and adjust any other noncash items ([FIN.4 §4.4](https://fpf.tools/FIN.4:4.4)). Account for other prior claims according to their terms. Discount equity cash flow at the required equity return.
4. Construct continuing cash before applying a terminal formula. If growth requires new operating capital, estimate its return as in §4.3 or use a qualified supplied estimate. For FCFF, suppose the firm can sustain its after-tax operating profit without growth, net investment is zero and no other cash adjustments remain (§4.2). Then that profit is the continuing cash flow to capital providers. For cash to equity, start with net income after interest and tax and include the financing flows in step 3. For positive after-tax operating profit, nonnegative growth generated by new investment, maintained existing productivity and a stable positive new-capital return with a one-period lag, the reinvestment fraction is growth divided by that return. Thus FCFF = after-tax operating profit × (1 − reinvestment fraction). Reinvestment is net capital expenditure plus the increase in operating working capital; it is withheld from that year's profit to sustain the next year's growth. The explicit forecast must reach these operating conditions. At the end of year n, constant-growth terminal value = next year's sustainable cash / (terminal required return − growth). Growth must be below that required return and supportable for the long-run activity, currency and inflation basis. Discount the terminal value from year n using the intervening required returns; the terminal return need not be the earlier-period rate.
5. Reconcile operating enterprise value to the specified equity interest by adding nonoperating assets that belong to the valued interest and are outside the operating forecast and subtracting the debt and other prior claims treated in the transaction or valuation. Match market values, ownership shares and claim treatment; avoid counting cash or a liability twice. If the shares carry different rights, follow the distributions to the particular holder (§4.4).
6. For comparables, choose evidence for economically similar rights and activities, then align valuation dates, historical or forecast periods, currency and accounting definitions. Construct each multiple from a claim value and a measure belonging to those claims: for example, operating enterprise value divided by earnings before interest, tax, depreciation and amortization (EBITDA), or equity value divided by earnings attributable to that equity. Treat lease and other claim adjustments consistently on both sides. Normalize a nonrecurring item only with grounds; a low multiple can reflect worse growth, margins, investment needs or risk. Apply a supported multiple or range to the corresponding target measure. If it values the interest the recipient asked about, use that result. Convert only when the recipient needs a different claim or group of claims. If the evidence cannot support an adjustment, retain the conditional range or reject that comparable. For an asset approach, value the recoverable assets under the stated continued-use or disposal premise and subtract the relevant liabilities, tax, transaction and closure costs. Bring differently dated recoveries to the valuation date. Do not add a capitalized going-concern value to assets already producing it.
7. Reconcile differences between approaches by their assumptions and evidential strength. Return a supported value or range, its use, and the condition that would require a new estimate.



#### FIN.7:4.1 - Choose the valued interest and the approach


Ask what the value is for before choosing a technique. A shareholder's sale, a buyer's acquisition, a lender's recovery and management's continued-operation decision can concern the same assets under different rights and premises. Use FIN.1 to recover that frame. A formal engagement may prescribe the basis of value, the work to be performed and the report to be delivered. To claim compliance for that engagement, check the work and report against its applicable requirements, obtaining competent interpretation where needed.

For an operating business, an income approach makes the connection between future activity, investment and value explicit. It is especially useful when current earnings do not describe the expected future operation. Its strength depends on the forecast's grounds, not on the number of projected years. A market approach uses the prices of sufficiently comparable claims and can challenge a forecast, but it imports the comparables' pricing and economic conditions. An asset approach can be appropriate when separable asset realizations drive the value; adding carrying amounts does not estimate those realizations.

Select the approaches that supply useful evidence for the stated premise. A company with negative current profit can still have supported future operating cash or recoverable assets. A young business does not become valueless because a price/earnings multiple is unusable, and it does not acquire a supported large value merely because a distant forecast turns positive. When evidence cannot support a consequential premise, show conditional values and identify the premise that the available evidence leaves unresolved.



#### FIN.7:4.2 - Build the explicit forecast and reach a supportable continuation


Use FIN.4's operating and financial accounts to project revenue, resource costs, operating tax, capital expenditure and operating working capital. For the operating enterprise, construct cash before distributions and financing payments. For equity, include the actual financing flows and prior-claim treatment. FIN.5 supplies the matching return or separate financing-effects approach. A stable debt policy can make an FCFF/WACC calculation convenient; a changing schedule may be clearer through APV or an explicit equity account.

Capacity to distribute cash is different from a declared dividend. A company can retain available cash, raise financing or face restrictions on transfer. Identify the ownership and access assumptions when valuing the interest, then keep the acquisition funding question in FIN.2 and FIN.9. Do not treat an FCFE estimate as a promise that a particular shareholder receives every modeled amount at that date.

Choose the explicit horizon from the transition that must be explained. A temporary peak margin, startup loss, construction period or unusual working-capital release cannot be extended mechanically into perpetuity. Project how utilization, margins, tax use and investment requirements reach the continuing condition.

At the transition, recover the first continuing year's cash from its operating assumptions. The final forecast year's cash may include one-time disposals, deferred maintenance or a release of working capital. Remove those effects only by supplying the continuing operation and investment that replace them. The new-capital construction below links growth to the resources required to sustain it. A zero-growth activity may still need maintenance and replacement; zero net investment is not a claim that no gross capital spending occurs.

The condition that growth is below the required return makes the constant-growth sum finite; it does not prove an economic growth premise. Match growth to currency and inflation, the activity's mature market and the ability to repeat investment. Persistent excess operating returns require an explanation of why competition does not remove them. If these conditions cannot be supported, extend the explicit transition, compare alternative continuing premises or use a finite runoff. Do not conceal the uncertainty by selecting a terminal multiple that implies the same unsupported growth.



#### FIN.7:4.3 - Constructing the return on new operating capital


Start with the operating plan for an identifiable addition of capital and compare it with the operation without that addition. Use the revenue and resource forecast supplied through FIN.4 and MA.5. Deduct attributable operating expenses, including depreciation, and the corresponding operating tax before financing effects to obtain the additional after-tax operating profit. Match it to the preceding addition of net operating capital: net capital expenditure plus added operating working capital. Exclude financing balances and excess cash; treat leases or capitalized development consistently in both capital and profit. Separate profit changes in existing assets from profit attributable to the new investment.

For the one-period steady case with a positive addition of net capital, expected new-capital return = the next period's sustainable incremental after-tax operating profit / the preceding net operating investment that produces it. State when the investment becomes productive and how maintenance preserves the capital and profit afterward. This operating-profit ratio differs from FIN.5's investor-required return and FIN.6's return on dated cash flows. An adequate supplied estimate with these definitions and conditions can be used directly.

**What does growth cost?** Suppose existing assets keep earning the same profit and only new investment produces growth. Let P be the first continuing year’s positive after-tax operating profit, g the sustained annual growth rate of that profit and R the positive return on each new investment. To add gP of profit a year later, invest gP/R in the first continuing year. This leaves P(1 − g/R) for capital providers. If the investment exceeds profit, show how the firm could fund the difference.

Suppose the firm can also maintain P without growth or net reinvestment. Compare the two continuations at the same positive required return r, with 0 < g < r. Growth raises value if P(1 − g/R)/(r − g) exceeds P/r. Multiplying by both positive denominators and canceling P gives r − rg/R > r − g, or R > r. At R = r the values agree. Below that return, growth reduces value. If the two plans change operating risk or maintenance needs, value each on its own terms.

Support the estimate with the plan's demand, utilization, prices, resource costs and investment requirements. A historical trend or peer investment can inform those assumptions after aligning capital, profit, tax and timing definitions and explaining why its economics apply to future additions. A high average return on old assets does not establish the return on new ones; competition can reduce prices or utilization. Continuing growth also requires opportunities to repeat the investment on the assumed terms. For multiyear construction or ramp-up, changing existing productivity, or investment that cannot scale as assumed, forecast the dated transition explicitly. When future conditions remain unresolved, carry a conditional value range instead of selecting an unsupported return.



#### FIN.7:4.4 - Convert operating value into the actual claim


An operating valuation covers the assets whose cash was modeled. Add a nonoperating asset only when it is excluded from those cash flows and belongs to the valued interest. Excess cash can qualify, but a reserve required to sustain operations cannot be removed without changing the forecast. Recover restrictions, ownership and realizability. A receivable already included in working-capital cash does not create an additional asset value to add afterward.

Subtract prior claims on the same date and basis. In a simple business this includes market debt; other cases may require preferred interests, noncontrolling interests, contractual obligations or other claims whose effects have not already been deducted. Their treatment depends on what the operating cash and ownership perimeter include. For example, cash flows from an entire controlled subsidiary cannot support an equity value attributable wholly to the parent when outside owners retain part of the claim.

Match the valuation treatment of leases, pensions and similar obligations with the cash forecast and comparable definitions. Do not subtract an obligation as debt while retaining a full duplicate charge for its settlement in the valued cash. Do not omit it merely because its label differs from a bank loan. FDM supplies an unresolved position; the valuation basis determines its financial treatment.

Translate aggregate equity value into the specific ownership rights being considered. Shares with different distributions, control or transfer conditions are not necessarily interchangeable fractions of one total. A minority or liquidity adjustment requires an economic and evidential basis and consistent prior treatment; applying a standard percentage can duplicate effects already in cash, comparables or the required return. FIN.9 then adds the buyer's attainable combination effects and compares the actual price.

**Who receives what at a sale or distribution?** If identical shares participate equally, the holder receives the corresponding fraction. If one class has a preference, a cap or a choice to convert, establish when it applies and what remains for the other classes. For each supported outcome, allocate the proceeds in the agreed order before averaging or discounting ([FIN.22 §4.4](https://fpf.tools/FIN.22:4.4)). A priority can absorb all of a low payout but leave a share of a high one. Allocating the average payout can miss that residual.

For a conversion choice, compare the proceeds with and without conversion using what the holder can know when choosing ([FIN.8 §4.2](https://fpf.tools/FIN.8:4.2)). Recalculate the other holders’ shares too. If they can also choose, whose election is binding first? Compare the permitted combinations on the same proceeds and give each holder only the information they can get by their deadline. Where a holder can still change the distribution, give conditional amounts unless the terms or evidence settle that choice. Value the resulting payments to each class with timing and risk appropriate to those payments. If the evidence supports only particular scenarios, give the conditional amounts and identify what would be needed to price the interest.



#### FIN.7:4.5 - Construct and challenge a comparable valuation


Choose the economic comparison before choosing the multiple. Inspect business mix, geography of activity, growth, margins, reinvestment needs and risk, then the claim rights and transaction conditions. Sharing an industry can locate candidates but cannot establish equal economics. A past control transaction may include buyer-specific benefits or financing terms absent from a quoted minority share price.

Align numerator and denominator. Enterprise value must cover the operations represented by the operating measure; equity price must match the earnings or assets attributable to that equity. Use the same period convention: a trailing measure and a next-year forecast are different denominators. Align currency, accounting and lease treatment where they affect comparability. Keep changes that cannot be supported visible in a range or exclude the comparison.

Normalize a distortion through its economic cause. A demonstrated one-time gain can be removed; recurring “exceptional” costs may be part of running the business. For a cyclical business, peak earnings can make a price/earnings multiple appear low just before earnings fall. Use a supported representative earnings basis or another suitable measure, retaining the uncertainty about the cycle. Near-zero or negative earnings can make that multiple unstable or uninterpretable; choose an approach that still represents the value-producing activity.

Explain why the selected multiple or range applies to the target. Higher growth can justify a higher multiple only with its investment and risk consequences. EBITDA omits capital expenditure, working-capital needs and tax, so businesses with similar EBITDA but different reinvestment can have different values. A sales multiple omits differences in sustainable margins. A regression or peer average summarizes the supplied sample; it does not eliminate omitted economic differences.

Apply the justified range to the correspondingly defined target measure to estimate the interest covered by that multiple. If the recipient needs a different interest, account for the claims that separate the two. If the commission calls for an income valuation as well, compare the implied growth, investment and risk using consistent definitions. A terminal multiple in a DCF is a market-based continuing assumption, so that valuation is not fully independent corroboration of a market comparison using the same peers.



#### FIN.7:4.6 - Use an asset premise and reconcile the answer


For an asset approach, identify what can be realized separately and under what conditions. Continued use, an orderly disposal and a forced sale can yield different recoveries and require different times. Estimate realizable proceeds, tax, sale and closure costs, and relevant claims at their actual dates. Book value records a reporting treatment; replacement cost can describe the cost of obtaining capacity, but neither automatically states the cash a seller receives.

Some value belongs to relationships, organization or joint use and may not survive sale of the assets separately. Conversely, an underused property can have an attainable separate use not reflected in the operating forecast. Choose the premise and account for the operating consequences before adding a separate realization. In distress, FIN.22 compares the actual recovery routes and claimant treatment; a negative residual in a simplified asset-minus-claims account does not by itself determine each claimant's legally realizable loss or obligation.

Reconcile disagreement by locating its cause. Bring the methods to the same date, rights and premise; then inspect forecast margins, growth, reinvestment, required returns, comparable adjustments and claim deductions. If two estimates share an input, their agreement supplies less independent corroboration than it first appears. Explain why one approach is more informative for this subject or retain the conditional range. Averaging incompatible premises gives an apparently precise amount with no coherent use.

Return the interest, value or range, significant assumptions and condition that would reopen it. Distinguish an estimated value from a negotiated price and from available funding. For each material change in debt, collection, operating return or exercise rights, trace its effect through cash, discount rates and the allocation to claimants. Show which parts of the estimate can still support the comparison in FIN.9.

### FIN.7:5 - Archetypal Grounding

A buyer is pricing the equity. First value the operations from the cash available to all capital providers, then identify the claims and freely available assets that come with the shares. Suppose two years of FCFF are 10 each, the matching WACC is 10%, and continuing year-3 FCFF is sustainably 10 with zero growth. Terminal value at year 2 is 100. Operating enterprise value is 10/1.1 + (10+100)/1.1² = 100. If debt with a market value of 30 remains outstanding in the acquired company and the company includes excess cash of 10 that is freely transferable after closing, with no other claim adjustment, standalone equity value is 80. FIN.9 compares that interest's value with the price. A price of 100 for the equity is not made reasonable by calling the operating business worth 100.

Now suppose a separately supported continuing forecast reaches year-3 after-tax operating profit 12. With a qualified supplied new-capital return of 15%, growth of 3% and stable existing productivity, reinvestment is 3%/15% = 20% of profit, or 2.4 in year 3; FCFF is 9.6. At terminal WACC 10%, year-2 continuing value is 9.6/(0.10−0.03) = 137.14. Retaining explicit-year FCFF of 10 and 10 and the 10% intervening return gives enterprise value 130.70 and equity value 110.70 with the same claims.

Suppose instead that 15% describes old assets and the new-capital return must be constructed. The operating plan adds equipment 3.2 and operating working capital 0.8 at a year end, before a full year of production. Added annual revenue 2.4 less cash operating cost 1.6 and depreciation 0.4 gives operating profit 0.4. With matching tax depreciation and a same-year usable operating tax of 25%, incremental after-tax profit is 0.4 × 0.75 = 0.3. The return on the preceding 4 of new operating capital is therefore 0.3/4 = 7.5%. In this constructed case, ongoing maintenance expenditure offsets depreciation, preserves that capacity and profit, and leaves working capital stable. The plan supports repeating the addition and scaling it proportionally over the relevant range; existing-asset productivity stays constant.

At that 7.5% return, growing year-3 profit 12 by 3% requires 0.36 extra profit in year 4, hence 0.36/0.075 = 4.8 net investment in year 3. Reinvestment absorbs 40%; year-3 FCFF is 7.2, year-2 continuing value 102.86, enterprise value 102.36 and equity value 82.36. If the new capacity's annual cash cost rises from 1.6 to 1.8, its after-tax profit becomes 0.15 and return 3.75%; holding the other conditions, reinvestment for the same growth absorbs 80%, leaving FCFF 2.4. Rebuild the existing-profit forecast too if the cost change affects old capacity. Neither the old 15% average nor the required 10% return can replace this operating calculation. Each continuing premise requires the explicit forecast to support the transition; growth alone does not select the more favorable value.

**Did growth add value?** Keep year-3 profit at 12 and the required return at 10%. Suppose replacement spending equal to depreciation would sustain that profit indefinitely without further net investment. At year 2 this continuation is worth 12/0.10 = 120. At a 7.5% return on new capital, 3% annual profit growth lowers the value to 102.86. At a 15% return, the same growth raises it to 137.14. The initial estimate of 100 used a different continuing cash flow and cannot isolate the effect of growth.

A separate market comparison uses two economically comparable businesses on matched dates and definitions. One has equity value 180, debt 40 and excess cash 20: operating enterprise value 200 divided by EBITDA 20 gives 10 times. The other has equity 148, debt 70 and excess cash 20: enterprise value 198 divided by EBITDA 22 gives 9 times. Suppose the target's reported EBITDA 13 includes a demonstrated one-time gain of 1 and the comparable figures exclude such gains. Its matching measure is 12. If the evidence supports using 9–10 times without further adjustment, operating value is 108–120 and equity value 88–100 after debt 30 and excess cash 10. That concludes a valuation commissioned on the stated comparable basis. To choose between this and an income valuation, compare their implied growth, investment and risk and explain any disagreement affecting the chosen estimate.

Under a different, liquidation premise, suppose present values of realizable equipment, receivables and cash are 70, 25 and 10. Prior-claim settlements are 30 and additional tax and closure costs 5, all on the same date basis. The residual is 70. That calculation supplies a liquidation equity estimate, not an extra asset to add to the going-concern equity value.

### FIN.7:6 - Bias-Annotation

Market comparables can privilege listed companies and recent transactions while omitting private-company conditions. A terminal value can dominate the estimate. State whose interest is valued and what can be transferred.

### FIN.7:7 - Conformance Checklist

Which interest, date, purpose and valuation premise are being assessed? For an income approach, do cash flows, rates and terminal assumptions agree? Where the estimate moves from operating value to a particular ownership interest, does the bridge account for the associated claims and rights? For a market approach, do comparable definitions and relevant differences support the conclusion? For an asset approach, which recoveries can the holder realise together, when and at what cost (§4.6)? A formal standards claim needs the applicable requirements.

### FIN.7:8 - Common Anti-Patterns and How to Avoid Them

Averaging an equity multiple with an enterprise multiple does not reconcile them; align claims first. Treating all cash as excess can remove operating reserves; recover its use. Adding a terminal growth rate without funding reinvestment creates unsupported value; make growth and cash generation compatible.

### FIN.7:9 - Consequences

Anyone considering the transaction or allocation can use the value for the specified interest and see which assumptions could change it. Different purposes may yield different estimates.

### FIN.7:10 - Architectural Rationale

The method starts from the valued interest because no technique can repair a mistaken object. Discounting an operating stream and valuing a shareholder's claim are connected through rights, financing and nonoperating assets, not through a change in label. Keeping the bridge explicit allows the result to enter an acquisition or capital-allocation decision without treating enterprise value as the price paid to owners.

Growth changes both later profit and the investment withheld now. The return on new operating capital connects those two effects. Its numerator comes from the operating plan, whereas the investor-required return prices the resulting risk. Confusing the two can manufacture value or hide value-destroying expansion. The same relation explains why a terminal assumption must describe an attainable operation rather than only satisfy an algebraic inequality.

The approaches make different evidence useful. Income valuation exposes forward assumptions; market comparison exposes how similar claims are priced; asset realization exposes an attainable alternative use or recovery. Their differences can reveal a mistaken premise or a material uncertainty. Reconciliation preserves that information and gives the recipient a warranted use, even when the available evidence cannot support one precise amount.

### FIN.7:11 - SoTA-Echoing

The public [CFA free-cash-flow][CFA-FCF] and [multiples][CFA-MULTIPLES] readings distinguish claims and comparison bases. Damodaran's historical [growth][DAM-GROWTH] and [terminal-value][DAM-TERMINAL] explanations connect sustainable growth to the investment that supports it. FIN.7 makes those constructions usable with explicit conditions. The [IVSC public overview][IVSC] identifies engagement concerns without supplying full standards requirements. Changing the operating premise, claim or evidence reopens the estimate; a source's historical numbers supply no current market inputs.

The [December 2025 IPEV Valuation Guidelines, §3.10](https://www.privateequityvaluation.com/Portals/0/Documents/Guidelines/2025%20IPEV%20Valuation%20Guidelines.pdf) compare scenario and option pricing methods for different classes of equity. A sale about to close may support a direct allocation of its proceeds. When future choices or payout thresholds matter, §4.4 follows their effect on each class. Use scenarios where the events and resulting payments can be supported. For options over a range of possible values, seek a calibrated option valuation if its assumptions and evidence fit the engagement. A contractual preference alone cannot establish what that holder will recover.

### FIN.7:12 - Relations

FIN.5 supplies required investor returns. FIN.4 and its MA.5 supplier provide operating projections and accounts; FIN.7 constructs the new-capital operating-profit return needed for continuing value. FIN.8 assesses embedded flexibility; FIN.9 uses standalone and transaction values. FIN.22 uses a valuation adapted to the actual recovery route and claimant treatment.

### FIN.7:End

## FIN.8 - Value Financial and Real Options

**Type:** Method

**Status:** Stable

### FIN.8:0 - Use this when

Use this method to value a right or an operational choice the corporation already has or could secure. What could the holder still decide later? For a proposed purchase or investment, establish which choices or information it would add to what the holder could otherwise obtain, at what cost and in time for which decision (§§4.1, 4.5). Uncertainty alone does not establish an exercisable option.

### FIN.8:1 - Problem frame

The valuation requires familiarity with present value and payoffs that depend on later events or choices. Using the replication model also requires understanding the model’s trading and borrowing assumptions in section 4.3.


The object is a contingent choice available to a named party within an exercise window and constraints. Financial options derive their rights from an instrument; real flexibility also requires capacity, access and the ability to act. This method assesses their value or a useful bound.

### FIN.8:2 - Problem

A fixed cash-flow forecast can omit valuable flexibility. Conversely, applying an option formula to a project with no feasible exercise path creates value that the corporation cannot obtain.

### FIN.8:3 - Forces

Represent contingent decisions without claiming that every business risk is tradable or that risk-neutral weights are observed probabilities. Balance modeling detail with the choice it can change.

### FIN.8:4 - Solution

Use an adequate supplied option value with its rights, timing and valuation grounds intact. When constructing or adapting it, begin with the decisions available to the holder. The exercise rule, the value of the strategy and the price worth paying to obtain it are connected but different results.



#### FIN.8:4.1 - Establish the choice and what makes it available


Name the holder, underlying asset or activity, exercise actions, window and expiry. Recover the actual financial right through [FDM][FDM] when disputed. For operational flexibility, identify who or what can carry out each action, the capacity, access and time it needs, and any action or consent required from a counterparty. Include the time to qualify for each action. Determine which obligations the holder retains after exercise.

Describe what the action changes in cash and future choices. Waiting postpones commitment and can preserve a later investment decision. Expansion adds scale and contraction reduces it. Switching changes an operating mode or input. Abandonment ends an existing activity and brings the cash flows and obligations associated with exit into the comparison. Several of these may coexist, but they can exclude or enable one another. Check which resources and rights remain available to reverse or repeat an action.

Distinguish holding a choice from buying or creating it. An existing right can have value even if no new acquisition payment is required. A reservation fee, pilot, license, extra design cost or capacity commitment may create a new choice; retain its full incremental cost and the alternatives for obtaining access. Count costs of keeping the right alive, as well as later exercise costs. A nonrefundable fee belongs in today's acquisition decision even when the optimal later action is not to exercise.



#### FIN.8:4.2 - Identify information and build the contingent action


Place observations and decisions in the order in which observations become available and decisions can be made. At each decision use only information then obtainable; future outcomes must remain uncertain where they are not yet revealed. If a test produces an imperfect signal, condition the valuation on that signal and retain the remaining uncertainty. A scenario model that chooses the best action separately in every final state can falsely grant perfect foresight to an earlier decision.

Use operating forecasts and FIN.6's incremental cash construction to specify the consequence of each available action. FIN.7 can supply an asset value at the decision date; keep its uncertainty and claim definition. The value of an expansion must exclude the exercise outlay if that outlay is subtracted separately. A payoff belongs to the holder and to one date and currency, with its tax and remaining liabilities treated consistently.

Select a valuation basis before averaging those consequences. Where probabilities and risk treatment support a conditional expected value, compare the available actions using that basis. Where a supported price or value range suffices, use it. Where ranges overlap, compare the actions under the same assumptions about the market and the business. Could their values ever occur together in the order that would reverse the choice? A common change may cancel from the difference. If the ranking still turns on an unresolved condition, state which action it favours and whether the holder will know it in time.

Which opportunities to exercise the right are available? A right exercisable at any time strictly before expiry may have no final opportunity. In that case compare feasible exercise plans, keeping any limiting value separate from what a plan can attain. For a finite sequence of decisions, work backward. At the last decision, compare the values of the actions still feasible with the information available there. Require one feasible instruction for all situations that the holder cannot yet distinguish. Before dropping any continuation, check that replacing it with the one preferred here would preserve the earlier commitments and could not reduce value by the criterion used at the outset. With fixed probabilities and an expectation of discounted payments, express the gain at the original date and weight it by the probability of reaching this decision. Where a limit or the treatment of risk links different outcomes, keep the alternatives needed to compare complete policies. At the preceding observation, value the resulting conditional choices using the supported pricing or probability/risk model. Include cash paid or received between those points. At the earlier decision, compare that continuation with immediate exercise, another mode, abandonment or lapse as applicable. Repeat to the present. Work forward with the resulting rule. Can the same earlier commitments support every continuation it can call for? If different actions depend on conflicting preparations, fix one feasible preparation at a time. Rebuild the choices and the information available after each, include its cost and compare the complete policies (§5).



#### FIN.8:4.3 - Value a replicable financial claim


For traded contingent claims, an appropriate no-arbitrage model can infer value from a position reproducing the claim's payments. In a one-period binomial model without an intermediate underlying payout, let S be the current underlying value, u and d its growth factors and R the risk-free growth factor for borrowing and lending. Assume positive `S` and `R`, `d < R < u` and frictionless trading in the required positions, including short sales where needed. Weight the up payoff by `(R−d)/(u−d)` and the down payoff by the remaining weight. Divide the sum by R.

**Derive the [replicating position](https://people.duke.edu/~wbm5/documents/mfeformulasheet.pdf#page=4).** Let the required payments in the up and down states be `U` and `D`. For `h` units of the underlying and a deposit `b` today (negative for borrowing), match the payments in each state: `huS + bR = U` and `hdS + bR = D`. Subtract the equations. A fixed loan or deposit cancels, so the underlying holding must be `h = (U−D)/(S(u−d))`. The residual `U−huS = D−hdS` is the same in both states. Invest that amount divided by `R` today, borrowing for a negative balance. Substitute `h` into the total cost `hS + (D−hdS)/R` to obtain the weights above (§5). A different price for the same payments would allow buying the cheaper position and selling the dearer under the model's trading assumptions. The weights price the payments. Forecast frequencies answer another question.

At an allowed early-exercise date, compare immediate exercise with the value of retaining the claim; at a date without that right, do not insert the exercise branch. For multiple periods apply the same local valuation backward under the model's trading assumptions. Intermediate distributions, exercise restrictions, transaction frictions, borrowing limits, counterparty risk or path-dependent settlement can change both the payoff and replication. Obtain a model that treats those features when they matter instead of importing the simple price unchanged.

Match estimated inputs to the modeled quantity and period. Volatility of an underlying value, volatility of accounting profit and beta are different measures. An uncertainty estimate for the whole project including flexibility cannot automatically serve as the uncertainty of a fixed underlying activity to which that flexibility is then added. Finer time steps can improve a numerical approximation, but they cannot correct the choice of the underlying asset or its volatility, or supply trades the holder cannot make.



#### FIN.8:4.4 - Value a nontraded strategy on stated grounds


A factory expansion or operating switch usually cannot be bought and sold in the same way as a traded underlying. A market proxy may hedge some exposure while leaving residual risk. Set out what the available trades pay by date and scenario. Try to match the strategy’s payments with a combination of those trades (§4.3), making each trade on information available then. Check the same plan across scenarios. A difference left by one plan can still be covered by another. Establish which payments can be reproduced and explain how you value any remainder. A calculated risk-neutral weight from an untraded scenario pair alone does not establish a unique no-arbitrage price.

With supported real-world probabilities, value the contingent strategy using a justified treatment of its risk and the relevant decision perspective. FIN.5 explains matching cash and risk representations. The underlying project's constant WACC is not automatically appropriate: exercising only in favorable conditions changes the payoff's exposure, and successive decisions can change it again. Expected cash, certainty equivalents and market pricing weights are different representations and must not be mixed halfway through the tree.

If the basis supports only state-dependent exercise choices or conditional values, return that useful result. Show what remains to establish today's amount worth paying. Supported bounds can sometimes settle the purchase decision: if even an upper bound on incremental flexibility is below its unavoidable cost, that cost cannot be justified on this basis. A claimed bound itself needs grounds; an optimistic scenario is not automatically an upper bound.

Compare the strategy with the best available fixed commitment and with declining where that is possible. Deduct the costs of obtaining and preserving the choice once. The value gained from flexibility is the difference between otherwise comparable strategies, not the entire favorable-state project value. A positive gross option value can coexist with an unattractive purchase price. Include actual exercise funding through FIN.2 and obtainable terms through FIN.10–FIN.12; the right can be valuable while the holder cannot presently finance its use.



#### FIN.8:4.5 - Test whether the first investment earns its claimed later opportunity


When a sponsor justifies an initially unattractive investment by later expansion, reconstruct the connection. What would the first investment supply: a legal right, a scarce site, installed infrastructure, a distribution relationship, operating capability or useful information? What later cash or available action would be absent or worse without it? The first project's negative standalone NPV is not proof that it buys an option, and the attractiveness of a future market is not proof that this corporation can capture its gains.

Compare attainable routes to the later opportunity. The corporation might license access, buy a smaller pilot, partner, enter later without the initial project or obtain information from another source. Value the full routes on compatible grounds, including what they cannot provide. If the same later choice is available without the first investment, its whole value cannot be credited as the first investment's incremental benefit. If the first investment improves the later choice, identify and value that improvement rather than assigning the whole market to it.

Establish why the later gain could remain attainable when the firm acts. Competition may reduce margins, raise the price of a scarce input, shorten the exercise window or remove the first mover's advantage. Contracts, capabilities, access, cost position or timing can matter. Universal exclusivity is not required for operational flexibility to be valuable; equally, calling an opportunity “strategic” cannot establish an advantage or its duration. Model the actual holder's access and achievable payoff after the relevant competitive response.

Keep learning separate from acquiring access. What would the holder learn without securing the right to act? Which right could the holder obtain without learning the outcome? When one expenditure provides both, compare the attainable ways of obtaining each benefit (§5). Identify what the holder expects to observe before expiry and include the cost of obtaining that information.

Construct the combined initial and contingent investment through the backward procedure, including the future investment needed to earn the later cash. An additive decomposition into standalone NPV plus incremental option value is useful only when the standalone account excludes the same adaptive policy. If the favorable later projects, avoided losses or expansion benefits are already in that cash forecast, adding their value again double counts them.



#### FIN.8:4.6 - Compare waiting with acting now


Waiting can preserve the ability to avoid an unfavorable commitment and can postpone the payment itself. It can also lose interim operating cash, customer access, a favorable price or a limited exercise window. Include both sides. A longer legal expiry need not mean a longer economic opportunity if competitors can enter or necessary capacity disappears.

Which choices are open? Compare immediate investment, waiting under a specified information and access process, and declining where permitted. At a later decision, compare immediate exercise with continued waiting only where continued waiting remains feasible. A positive immediate exercise value need not make immediate exercise best; conversely, more uncertainty does not universally make waiting more valuable once costs, competition, obligations and risk-bearing conditions change.

For each observation available in time, compare the value of exercising with that of the best feasible alternative, including continued waiting if available. Vary the observation over its supported range. Locate where the preferred action changes or a tie is possible, including where the terms change. There may be several such boundaries or none. A single exercise threshold, when justified, can differ from zero NPV for immediate investment because exercising can surrender a valuable remaining choice. Repeat the comparison if exercise cost, foregone cash, the arrival of information or risk grounds change. Do not transfer the numerical threshold from a financial call to an operating project whose holder cannot trade or wait on the same terms.



#### FIN.8:4.7 - Distinguish non-entry, abandonment and switching


Declining a new investment can have zero future incremental cash in a case with no remaining obligation. Abandoning an existing activity instead creates an exit account. FIN.6 supplies the remaining cash under continuation and the dated disposal, working-capital runoff and closure effects; FIN.7 can supply realizable asset values. Include tax, cancellation, cleanup, employee and customer obligations according to the applicable terms. The original sunk investment does not need to be recovered before exit can be preferable.

At an exit decision date, let C be the supported value of feasible continuation and A the value of feasible abandonment, both for the same claim and remaining consequences. Choose the higher available value under the stated financial criterion. Relative to mandatory continuation, the gross value of having this exit choice at that node is max(A−C, 0). Even a negative A gives a positive gain when C is lower (§5). Use the dated net proceeds or cost of exit for that branch.

Past losses do not determine that comparison. Nor does stopping production automatically cancel finance or contract obligations. Retain obligations that survive exit in the relevant claim account, and use FIN.22 where the question is a wider restructuring or claimant recovery route. A contractual sale price may give an exit amount more support than a speculative salvage forecast; absent such terms, exit proceeds and timing can vary with the same adverse conditions that reduce operating value.

Switching keeps an activity available in another mode. Define the current mode, feasible destination, transition cost and delay, operating consequences and ability to switch back. Compare remaining value in the current mode with value after the transition, including lost output and future choices. A reversible switch is not a sequence of free choices of the cheapest input each instant: repeated changeover costs and minimum operating periods can make remaining in the current mode preferable even after spot prices cross.

Obtain the feasible modes and constraints from the operating practice. Use FIN.6 to construct the cash flows and §4.2 to compare conditional actions. When expansion, switching or abandonment compete for capacity or remove one another, value the combined policy once.

**How much would separate valuations count twice?** At one decision with the same information, suppose the holder can continue at value `C` or take either of two mutually exclusive actions worth `X` and `Y`. Acquiring both rights leaves each action’s terms unchanged. Before acquisition costs, the separate gains are `x = max(0, X−C)` and `y = max(0, Y−C)`. The holder can take only one gain. The joint gain is `max(x,y)`, so adding the separate gains overstates it by `min(x,y)`. With a common linear valuation of the dated gains, value that overlap on the same basis to recover the overstatement today (§5). If the package changes the terms, information or later choices, build its actual continuations afresh.



#### FIN.8:4.8 - Return a strategy that can be used and revised


Return the initial choice, the observations that trigger later actions, the supported value or bound, and the conditions on which those actions remain available. A recommendation to reserve capacity now is incomplete if the holder cannot recognize when to exercise or cannot obtain the necessary funds. Monitoring through FIN.17 should follow the changes that could alter the rule, rather than treat the initial option value as permanent.

Also inspect whose option the contract creates. The holder's flexibility can be the counterparty's exposure. Include that exercise behavior in the corresponding cash account and use FIN.13–FIN.14 where the corporation needs to assess or change the exposure.

The practical conclusion can be to pay for flexibility, commit now, choose a cheaper access route, keep an already owned right, or decline. It can also be a conditional exercise rule while today's valuation remains unresolved. A valid option calculation supplies neither performance of the exercise nor authority to abandon an obligation.

### FIN.8:5 - Archetypal Grounding

What present price follows if the trader can reproduce the option’s two possible payments using the underlying and borrowing? Apply §4.3. A constructed European call has exercise price 100. Its tradable underlying is worth 100 now and can be worth 120 or 80 in one period, with no interim payout. Risk-free growth is 1.05; the stated idealized model permits replication without transaction frictions. Payoffs are 20 and zero. The two option payments differ by 20; one unit of the underlying differs by 120 − 80 = 40 between states. Buy 20/40 = 0.5 units. This pays 60 or 40, which is 40 too much in either state. Borrow 40/1.05 = 38.10 now and repay 40 at expiry. The replicating position pays 20 or zero and costs 50 − 38.10 = 11.90 today. The same price can be written using the risk-neutral up weight (1.05−0.8)/(1.2−0.8) = 0.625: option value is 0.625×20/1.05 = 11.90. No frequency of up states was needed. If those trades or terms are unavailable, this particular replication no longer establishes a price.

For a different, nontraded expansion, suppose the decision date has two stated scenarios: an expansion costing 60 then produces value 90 in the favorable case and 40 in the adverse case. Exercising would net 30 in the favorable case and −20 in the adverse case. If the corporation can observe the state before choosing at that date, it can exercise in the favourable state and decline for zero in the adverse state. If the state becomes known later, the decision has to use the information available before exercise. A price today additionally needs the cost of preserving the choice and justified timing and risk grounds; the two scenario numbers alone do not establish it.

To complete a present decision, now stipulate a one-year waiting period, a nonrefundable fee of 8 paid today, and information that reveals which of those two values applies before exercise. The values and costs are after tax. Suppose the favorable probability is 0.5 and the qualified valuation basis assigns no risk premium to either strategy's incremental payoffs before that decision: the uncertainty has no priced systematic component, and no additional nonmarket risk charge is required for this use. The applicable one-year risk-free return is 5%. These are case assumptions; an ordinary nontraded project must establish its own risk basis.

| Available strategy | Net value today under these assumptions |
| --- | ---: |
| Decline the investment | 0 |
| Commit now to pay 60 at the decision date in either state | (0.5×30 + 0.5×(−20))/1.05 = 4.76 |
| Pay 8 now and exercise only in the favorable state | 0.5×30/1.05 − 8 = 6.29 |

Before the fee, waiting avoids the adverse-state loss, worth 0.5 × 20/1.05 ≈ 9.52 today. A fee of 12 therefore makes waiting worth only 2.29: committing is preferable at the stated probability, even though the net waiting strategy remains positive. With fee 8 and favorable probability p, waiting beats declining when p > 0.28 and beats committing when p < 0.58; at a boundary the relevant strategies tie. The changed probability must retain the same unpriced-risk assumption for these thresholds to apply. Outside that basis, keep the exercise comparison and obtain supported pricing grounds. Check that the 60 will be available in time wherever the plan requires payment. Committing now requires cover in both states. Under the waiting rule above, only the favourable state calls for that payment.

Now replace perfect revelation with two equally likely signals, whose conditional favorable probabilities are 0.65 and 0.35. The overall favorable probability stays 0.5. Retain the stipulated absence of an additional priced-risk adjustment for this signal-conditioned strategy and its residual uncertainty. At exercise, conditional net values are 0.65×30 + 0.35×(−20) = 12.5 and 0.35×30 + 0.65×(−20) = −2.5. Exercise only after the first signal; its favorable indication does not guarantee the favorable final outcome. Today's value is 0.5×12.5/1.05 − 8 = −2.05, below the fixed commitment's 4.76 and declining at zero. Substituting the unchanged unconditional probability into the earlier perfect-information formula would incorrectly retain 6.29. The information available before action has changed the strategy, even though the final-state frequencies have not.

If the fee of 8 buys a pilot, does the pilot reveal demand in time or also qualify the business to enter? Under §4.5 compare a licence that secures entry while leaving demand uncertain. If customers can cancel, increased initial sales can leave the business with larger losses when customers exercise that right. Rebuild the payoffs before comparing routes (§4.8).

**Combining switching and abandonment.** In another constructed case, an existing operation must continue unless a package bought for 5 today secures both a switching capability and an exit arrangement. At year 1 an equally likely high or low state becomes known. Continuing produces net cash 12 or −12 at year 2. Switching costs 3 at year 1 and changes year-2 cash to 18 or −4. Exit instead produces net cash 5 or −5 at year 1 and irreversibly removes the operating and switching asset. These are complete after-tax cash consequences, including the relevant obligations. Funds and implementation are available at the required dates; every strategy has a qualified zero-premium valuation basis of 5% per year.

At year 1 compare the available actions at that same date:

| Observed state | Continue | Switch | Exit | Best available action |
| --- | ---: | ---: | ---: | --- |
| High | 12/1.05 = 11.43 | 18/1.05 − 3 = 14.14 | 5 | Switch |
| Low | −12/1.05 = −11.43 | −4/1.05 − 3 = −6.81 | −5 | Exit |

Mandatory continuation has value zero today because the equally weighted year-2 cash is zero. The combined policy, before its purchase cost, is worth 0.5 × [(18/1.05 − 3) − 5]/1.05 = 4.35 today. Paying 5 makes its incremental NPV −0.65, so the package is not worth buying on these grounds. At the low node, exit still costs 5; it is preferred because the remaining loss is smaller than under either operating action.

To see why separate option values cannot be added, first value each permission alone against the same mandatory continuation, excluding the purchase fee. With switching alone, switch in both states: today's value is 0.5 × [(18/1.05 − 3) + (−4/1.05 − 3)]/1.05 = 3.49. With exit alone, continue in the high state and exit in the low: 0.5 × (12/1.05 − 5)/1.05 = 3.06. Their sum 6.55 would falsely justify paying 5. In the low state both separate calculations credit an improvement over the same continuation loss, although exit destroys the asset that could switch. The feasible joint policy takes the best available action once at each observation. In §4.7 the overlap is zero in the high state. In the low state the smaller gain is the switch’s `8/1.05 − 3` at year 1. The double count today is `0.5 × (8/1.05 − 3)/1.05`, about 2.20.

**Which choices actually remain?** Paying 5 today to exit a different operation can avoid a continuation loss worth 12 today. The exit gain is 7, provided all surviving obligations are included. Can the business instead qualify another supplier before the switching window closes? With a dual-fuel plant or a flexible line, check the cost of changing back. A suspension may preserve the means to restart that selling the equipment would remove. Return to §4.1 before putting a value on those choices.

### FIN.8:6 - Bias-Annotation

Model convenience can conceal nonmarket risk, illiquidity or a loss of operational freedom. Scenario selection can overstate how much information will be available before exercise.

### FIN.8:7 - Conformance Checklist

Can the named party actually take each exercise action at the modeled time? With one set of earlier commitments, can the holder choose among the actions using only what will be known by then (§4.2)? Are preservation and exercise costs included? Are pricing weights distinguished from factual probabilities? Does the comparison count flexibility once and identify the grounds for any reported price?

### FIN.8:8 - Common Anti-Patterns and How to Avoid Them

Calling a forecast range an option omits an action; identify the exercisable choice. Using traded-option assumptions for an unreplicable project without explanation overstates precision; return conditional scenarios or a supported bound. Assuming exercise finance will exist can turn a valuable right into an unusable plan; state the funding condition.

### FIN.8:9 - Consequences

The result can justify paying to preserve flexibility, selecting a fixed commitment or declining the opportunity. A conditional exercise strategy remains useful when today's price is unresolved. Its later execution still depends on the modeled information, right, capacity and funding.

### FIN.8:10 - Architectural Rationale

Flexibility changes which cash flows the holder chooses under information available later. Its value therefore depends on both uncertainty and the ability to change action. A wider forecast distribution without an available response adds uncertainty; a response chosen with information that arrives too late is an unattainable strategy. Backward valuation keeps the action and information order intact.

An initial investment can create access, information, operating capacity or several of these. Only its improvement over attainable alternatives belongs to its incremental value. This connects option analysis with FIN.6's baseline and FIN.9's whole-route comparison. It explains why a superficially unprofitable first stage can sometimes be worthwhile, while a generic promise of future opportunity cannot justify it.

Abandonment and switching expose the same principle from the other direction: the valuable action may preserve less activity or accept a smaller remaining loss. The relevant comparison is between future consequences still affected by the decision. Keeping sunk cost, exit obligations and preserved choices distinct prevents both throwing more money after a past loss and pretending that stopping is free.

Replication supplies a market price under a supported trading model. Nontraded strategy analysis must establish its additional risk grounds or retain a conditional result. Replication uses pricing weights. An analysis based on real-world probabilities also needs a model for the risk of the contingent cash flows.

### FIN.8:11 - SoTA-Echoing

The public [CFA contingent-claims reading][CFA-OPTIONS] supplies market no-arbitrage framing. Damodaran's historical [real-option explanation][DAM-REAL-OPTIONS], especially printed pp. 25–32, develops exit consequences, alternative access to later investment and the persistence of an initial advantage. FIN.8 retains those useful questions while treating exclusivity as one possible source of access or advantage, not a universal prerequisite for valuable flexibility. It does not import a unique market price for an unreplicable project or add an option premium to cash already generated by the adaptive strategy. Replication is used where supported; other strategies retain their justified risk treatment or conditional comparison. Losing timely information, the exercise path or the valuation basis changes the result.

### FIN.8:12 - Relations

FIN.6 and FIN.7 use option assessments when material; FIN.9 compares the resulting alternatives. FIN.10 supplies embedded financing terms, and FIN.14 may use option protection. [FDM][FDM] establishes the right when unresolved.

### FIN.8:End

## FIN.9 - Compare Capital Investments and Allocations

**Type:** Method

**Status:** Stable

### FIN.9:0 - Use this when

Several uses of capital compete, interact or displace one another, or the corporation is considering an acquisition or divestment. Do you need to check one combination, compare named alternatives or choose across all permitted allocations? Who can draw on the same funds? Which commitments must each remain free to make? Could several of them exercise those rights together? Use FIN.6 directly if the value of one project settles the question.

### FIN.9:1 - Problem frame

Decide how a particular corporation should use its capital. For an acquisition or divestment, identify the interest that changes hands, the consideration and what combining or separating the businesses changes. Legal closing and operational execution require their own professional methods.

### FIN.9:2 - Problem

Choosing the largest standalone NPV can exclude a better combination. Adding an attractive business to the corporation can destroy buyer value at the offered price. Divestment proceeds can look beneficial while the remaining business loses shared services or customers.

### FIN.9:3 - Forces

The highest value may depend on putting scarce capital at risk in a single business. Compare how much each alternative adds, what it depends on and where the risk falls. Establish which commitments are indivisible and which the corporation can make under its rules. If you use a weighted score, explain the judgements behind the weights.

### FIN.9:4 - Solution

1. Start with the capital decision the recipient has to make. For one admissible portfolio, establish that its required results, dated capital and capacity needs, funding terms, existing commitments and authority can hold together. Check any required value threshold. Distinguish selecting a programme from funding choices already left to others (§4.3). A demonstrated conflict can exclude a named combination. For a comparison, identify the alternatives the question covers, including continuation or deferral where available. Develop a missing alternative under §4.1 when it could change the answer, or limit the ranking to those examined.
2. When financial value bears on the admission or comparison, obtain the valuations needed from FIN.6–FIN.8. Use FIN.2 for the relevant cash requirements. Align valuation date, claimant, currency, baseline, tax and risk treatment. Value each component on its own risk grounds and bring it to the common date. Identify shared costs, mutually exclusive projects and dependencies. Count each use of the same resource against its limit. Use the whole combination’s cash or a sufficient bound if that settles the requested decision. To measure interaction, compare the package’s incremental flows with the sum of the projects’ increments against the same baseline. To claim a gain over separate execution, compare with the cash flows of a feasible separate plan (§4.2).
3. For a comparison by value, compare feasible combinations as wholes. To identify an optimum, establish that the attainable choice is at least as good as every permitted alternative. For a few indivisible projects, listing the empty choice, the single projects and their combinations can settle this. An upper bound can exclude unexamined alternatives from improving the value. If all maximizing combinations are due, retain or account for every possible tie. For larger sets, use an appropriate constrained model. For indivisible projects, a binary variable can record each selection. Allow at most one of a mutually exclusive pair and require the prerequisite whenever the dependent project is selected. Resource and funding limits apply at the dates they bind, including shared requirements. Follow each payer’s available balance in event order, counting calls on a shared facility together. Keep enough for the responses still owed (§§4.2–4.3). Inspect the meaning and completeness of the model before relying on its optimum. Test the effect of a common shock to demand, input prices or funding on the whole combination. Check divisibility and the other conditions in §4.2 before ranking by profitability index.
4. For an acquisition, identify the interest and included claims. Compare its standalone value, incremental buyer-specific benefits, integration and other incremental costs, and total consideration. Include the conditions required to obtain benefits and the effect on the buyer's remaining business. If using an earlier deal, test what caused the result and whether it can recur here (§4.4). Reconcile debt, cash and other claims through FIN.7 before comparing equity value with an equity price. For a share issue, value what the original holders keep on the proposed terms (§4.4).
5. For a divestment, value the remaining business allowing for the obligations the seller keeps. Add net disposal proceeds and compare the total with the no-sale alternative. Count taxes, transaction costs, lost contribution, retained liabilities and changes to shared operations once each. Do not count both sale proceeds and continued ownership of what is sold.
6. Use FIN.10–FIN.12 for material financing conditions and FIN.21 for the retain-or-return alternative. Separate a favorable financial comparison from the availability of funds and transaction consents.
7. Return the requested finding or comparison and its limits. If a recommendation is due, state it, any robust alternatives, the constraints and what could reverse it. [FPF C.11][CHOICE] guides the choice among the feasible combinations whose financial consequences you have established here.



#### FIN.9:4.1 - Construct the alternatives that actually compete


Start with the corporation's choice and the work or service it must accomplish. Include continuation without new investment, and retention or return of capital through FIN.21 where relevant. A mandatory service need can make “spend nothing” infeasible while still leaving several ways to meet it. A financially attractive project can be excluded by a capacity limit or a missing permission. Preserve the distinction between a required constraint and a sponsor's preference.

Identify whole alternatives and the grounds for excluding others. One package can qualify if it meets all the conditions. A bound can exclude a whole class of alternatives from improving on it. Which choices can stand alone, which complement one another and which are mutually exclusive? Which rely on earlier work or give access to a later choice? Determine separately when the uses compete for capacity and how their costs and receipts change in combination. Even projects with additive cash flows can compete for funds.

Recover the baseline used in each appraisal. Trace each benefit to the activity that produces it. Which proposals would obtain the same reduction in spending or draw on the same demand? How much business would the corporation gain or lose as a whole? Trace each prerequisite to the alternative that pays for it. If an appraisal assumes another project has provided it, include that other project, find another way of obtaining the prerequisite or rule out the unsupported plan. Rebuild the cash account through FIN.6 or adjust the contributions explicitly (§5).

Even when the decision holder specifies the alternatives, the analyst still needs to find shared costs and effects. If asked to develop alternatives, find what ties up the scarce resource. Try a substitute, a later start or a shared facility. Rebuild the service and funding plan for each viable route. Explain which combinations warrant comparison and which interactions the appraisals missed.

A resource shortage can be a genuine external limit or a chosen internal budget. If the budget can be changed, compare the obtainable financing or additional resource with the gain it enables and the costs it creates. Keep the present limit until a change is authorized and available. Use FIN.10–FIN.12 to establish obtainable financing that could change the available set.



#### FIN.9:4.2 - Compare value under interactions and dated constraints


Bring values to one date, currency, claimant and compatible tax and risk grounds. Different components may have different required returns. Value them on those grounds before combining present values. Using one rate for unlike risks can change the ranking. If selecting the combination changes financing terms or risk treatment, recalculate those affected values through FIN.5.

**What changes if we combine the work?** At each date take the difference between the complete cash flows of feasible plans. For a required service, compare ways of delivering it. For engineered assets, [recover the service under each plan](https://fpf.tools/EAM.10:4.2). From the work, sales and terms of each plan, construct receipts and payments through [FIN.6](https://fpf.tools/FIN.6:4). Include changes in other business, working capital, tax and later obligations. An extra payment reduces net cash flow. Eliminating a setup charge reduces cost and increases net cash flow on its payment date, all else equal. Deferring payment alone changes its timing. Saving an hour may free capacity even if wages stay the same. If the change makes another use possible or displaces it, include the resulting change in cash once.

**How far does the group depart from the sum of individual changes?** Use the same baseline for the group and the jobs. At each date take `ΔF(X) = net cash flow with X − baseline net cash flow`. The baseline may describe what would happen without the work even when we could not choose to forgo it. Establish each increment on those terms. A price for one operation can support a cost comparison even where that operation could never earn the revenue of the complete service.

Adding the individual increments to the baseline gives the forecast if those changes simply add. Subtract that forecast from the net cash flow of the group at that date. The baseline cancels, leaving `ΔF(group) − Σ ΔF(job)`. The same subtraction works for costs on one basis, with a negative interaction when the group costs less than the additive forecast. For a complete group, make this comparison once. Summing the adjustments for every pair can count the same effect more than once.

The result equals joint minus separate cash flow exactly when the separate plan produces that additive forecast. Check the dates and amounts. Separate visits might change the timing of payments or require extra service. If the separate plan differs from the forecast, subtract that plan’s flows from the joint flows directly. Where separate work is impossible, we can still measure interaction on supported increments. Where only the package can be valued, compare complete alternatives. The package price alone may exceed the budget. A single capacity limit can also rule out the plan. If all other conditions are met, the last such check can establish feasibility.

**Can we pay?** A difference in cash flows tells us what changes. To test payment, reconstruct the whole account of each payer. Restore unchanged payments and existing claims. Include later investment, even when the first payments fit. Start from usable money, include the financing receipts and payments the plan entails and follow the order in which receipts clear, amounts fall due and reserves change ([FIN.2 §§4.1–4.3](https://fpf.tools/FIN.2:4.1)). Retain the lowest margin over the required reserve as well as the closing balance. Even a surplus at the end of the day can hide a missed morning payment.

Trace each call on the same facility or collateral to the borrower and the moment it ties up capacity. Apply individual and aggregate limits to the same outstanding uses. Include notice, release and transfer times. Check both parties’ balances after any transfer. Count a reservation against availability until it lapses or is used. When the borrower draws against it, replace the corresponding part of the reservation with the draw. Follow a draw through fees and repayment. If the amount borrowed changes the flows or the terms, recalculate both and return any change in value to the comparison. Check operating capacity with those who will supply it. Which calls must they be able to meet together?

**How much could we pay in advance?** Suppose a fixed price is due on completion. The same payer could move any part of it to an earlier date, with no other change to the cash flows or required reserves. First check the whole account with the full payment at completion. If that leaves a cash shortfall, paying earlier cannot repair it.

For a feasible account, find the smallest margin over the required reserve from the proposed advance through the last event before final payment. Include the margin at the instant the advance would leave. For this balance test the most we can bring forward is the smaller of this margin and the price. Each unit advanced reduces every intervening balance by one. At final payment we owe one less, so the balances from then on are unchanged. Any larger advance would exceed the price or breach a reserve. To leave others free to call on these funds, use the smallest such margin across all their permitted calls under the same feasible funding policy (§4.3).

Would the supplier accept that amount and still be able to prepare the work? Check the supplier’s own payment dates where they matter. If terms change the price, borrowing, other calls or the work, rebuild both sides of the plan. An affordable advance can still change which investment is preferable.

For a small set, enumeration is often enough. Consider the empty choice when feasible, singles and combinations. Remove only those excluded on established grounds. Compare the whole values of those remaining. A useful dominance conclusion requires one alternative to be no worse on every relevant consequence and constraint and better on at least one, under the stated conditions. Where a capital limit is a hard feasibility condition and NPV is the sole objective, the higher NPV ranks first among feasible complete alternatives. Where unused capital has another valuable use, include its consequences in the whole comparison. If preserving capital is an additional objective, compare that trade-off explicitly.

For a larger problem, consider constrained optimization. Let a binary selection variable represent an indivisible project. For mutually exclusive proposals allow at most one. Allow a dependent project only with its prerequisite. Apply each resource constraint at the dates and for the amounts that would be required. Interaction terms or scenario-dependent choices need their own representation. Before accepting an optimum check the objective, constraints and coverage of the alternatives. A solver cannot recover an omitted proposal.

For divisible independent investments with one initial capital limit, linear scalable values and no other constraints, fund available increments in descending order of NPV per unit of capital while they beat leaving it free. Moving a unit from a lower to an available higher return improves value by the difference. Ties at the cutoff permit sharing. For a single outlay followed by receipts the ratio of their PV to the outlay is one plus this NPV ratio. State which ratio you report as the profitability index. Indivisibility, minimum scale, interactions or later funding constraints can defeat the ranking.



Which funding limits are fixed for this decision and which could we change? If useful combinations are excluded by the current funding set, use FIN.10 to develop missing terms or FIN.23 to change group financing when that could improve the choice. Add each proposed arrangement's cost, claims and conditions to its own combination. Distinguish a conditional proposal from available funding. Recheck the investment’s value on the proposed terms. Funding it may still leave a better use for the money.

#### FIN.9:4.3 - Align service lives and preserve later choices


Ask what is being chosen. You can compare two complete opportunities by their NPVs at one date even if the cash flows end at different times. If both alternatives must supply the same continuing service, what happens when the shorter-lived asset reaches the end of its service life? Include the cost of replacement, outsourcing or another way of continuing. If service would lapse, trace what users could still do and include the effects of the interruption. Find out whether they would accept it. Check separately whether the terms in force permit the gap and who could agree to a change. Exclude plans that cannot sustain the work in question or honour the commitments that still apply.

Construct the service horizon, operating effects, available replacements, residual values and timing through FIN.6. Repeating the shorter investment on unchanged terms is a substantive premise about future availability and cost. Rebuild the continuation after a change in technology, prices, capacity, the work users rely on or the service promised. Do not assume perpetual identical replacement solely to make a standard calculation convenient.

**When can we rank by equivalent annual amounts?** To express a present value as a level year-end amount, divide it by the present value of one unit paid at each year-end over the stated term. This annuity factor is the sum of the discount factors for those year-ends. For a ranking by present value, check what converts each annual amount back into the value of the full service plan.

Suppose a common constant rate is justified and each alternative covers the required period in whole repetitions of an unchanged cycle. Include replacement and ending effects. At the start of each cycle the stream of equal annual amounts has the same present value as that cycle’s cash flows. Repeating the annual amounts therefore reproduces the value of the complete plan. Multiply each annual amount by the **same positive annuity factor** for the full period. This preserves the order, whether maximizing net benefits or minimizing costs.

With different rates the full-period factors can differ and the order can reverse (§5). An incomplete last cycle or a change in replacement terms can also invalidate the shortcut. In those cases value the feasible continuations over the required period at one date, allowing for the risks of each flow (§4.2). If an annual comparison helps, divide those complete present values by one common positive factor for reporting. Keep the dated cash flows for the funding test.

**Which choices can we still fund?** Identify when each use binds, when the money must move and who can still decline. Distinguish a right we hold from one we have promised someone else. Identify what each holder may commit without further agreement, including repeat calls. [FIN.19 §4.4](https://fpf.tools/FIN.19:4.4) establishes how to make an allocation effective before commitments bind.

For a small set, try the permitted ways to reserve or distribute the funds. For each proposed plan, follow every situation that can still arise under the earlier instructions in that plan, including any failures the promise must cover. Preserve any separate duty to prescribe a response even off that path. At each decision, group the situations by what the party giving the instruction can distinguish in time. Try each instruction available throughout that group. Keep it the same even after different earlier choices if this decision maker still cannot tell the situations apart. Where several participants must act, even for one payer, try their instructions and approvals together. Base each on what that participant can learn in time. Include any preparation and transfers that must precede the next observation. For a promise, keep **every** combination of calls and refusals the terms leave to others, including combinations we would never choose ourselves.

Work forward with each proposed set of instructions. Follow each payer's balance and common limits through every permitted sequence (§4.2). After each commitment, what remains available, to whom, and until when? Try the next call against that position, carrying forward obligations already incurred. A plan guarantees payment if it honours each permitted sequence under the conditions promised. A single failure rules out that plan. To exclude every plan, cover the permitted preparations and responses or establish a limit none can meet. Finding a different way to prepare for each eventual call can require knowing the call too soon. If funds must be placed with separate payers before the calls are known and cannot be redirected in time, find what each payer could lack at each payment date. For each permitted sequence, compare cumulative payments due by each cutoff with the other funds that payer can use by then. Its advance allocation must cover the largest resulting shortfall on that plan. The separate allocations can be needed together even for mutually exclusive calls (§5.1, “Who can still commit?”).

For a choice the corporation retains, use [FIN.8 §4.2](https://fpf.tools/FIN.8:4.2) to work back through the feasible continuations. Compare exercising, waiting and letting the right lapse where allowed. Value each complete policy with the applicable risk and information assumptions and the cost of keeping it available. Adding separate option values can count two exercises when we can fund only one. If no policy covers a promise, locate the first conflict in commitments or funding. Try timely notice, a transfer, additional finance or a change in the rights. Obtain agreement where needed. Requiring a new approval can withdraw a choice we promised.

Dependence between outcomes also matters. A sum of compatible expected cash values does not itself require statistically independent outcomes, but common shocks can cause simultaneous funding needs, operating failures or changes in financing cost. Stress the shared drivers across the combination. Could the investment itself change what customers order, what the firm learns or whether further funds will be offered? Rebuild the affected cash paths and any probabilities you use for each proposal (§11). A decision on acceptable risk needs its own evidence about the possible losses and their likelihood. Return how the recommended combination behaves under those conditions and which feasible response remains.



#### FIN.9:4.4 - Build the buyer's acquisition comparison


Is the buyer paying for assets, shares or another interest? Identify what the buyer would obtain. Recover the included debt, cash, ownership rights and remaining obligations through FIN.7 and FDM where needed. A quoted enterprise price, an equity price and the cash required at closing can differ. Reconcile them before evaluating the premium.

Start from adequate standalone values of the affected businesses under their attainable no-deal continuations. Compare the price of the interest with its standalone value. A bargain purchase can benefit the buyer even if operating the businesses together adds nothing. Then construct what the combination changes. To value a cost saving, establish what changes in resource use, commitments or prices, which payments change and what expenditure or delay is needed to achieve the saving. Additional sales need their contribution after operating cost, investment, working capital and tax. Check that the proposed financing terms are obtainable and that the taxpayer can realize any tax benefit included in the calculation. FIN.4 supplies the accounts, FIN.6 the incremental cash and FIN.5 the corresponding financing valuation.

Forecast the two businesses together with and without the deal when the effects are too interdependent to allocate reliably between businesses. Compare combined value with the sum of the standalone values on matching grounds. That difference can include both gains and losses. Integration disruption, customer departure, lost supplier terms and capacity constraints belong in the same account as hoped-for savings. Do not treat each claimed synergy as certain while assigning all execution uncertainty to a separate generic discount.

**What can we learn from an earlier deal?** If your estimate relies on a result observed elsewhere, identify the change in operations that might explain it. Use the earlier orders, commitments and prices to reconstruct what each business could have earned or spent without the deal over the same period. Check which changes each could have made on its own. Look for evidence that distinguishes the effect of combining them from changes in demand, prices or management that were possible anyway. If several explanations still fit, bound the contribution that can be attributed to the combination or leave it open.

Which conditions let the participants make that change and keep the benefit? Check them here against the proposed operations, costs, customer commitments and rights to withdraw. Compare the customers covered and how long those commitments last. What can each party still do if the other declines? Rebuild the incremental flows for the business that would remain, including the cost and time of securing any missing agreement. If the evidence supports only a range, check whether the same choice holds throughout and identify any switching point. Leave unsupported gains out of the case for paying the price. When the parties’ own terms and operating evidence already establish the effect, no precedent is needed.

Distinguish improved standalone management from benefits requiring the specific combination. If the target could make a supported improvement without this buyer, the change may already belong to its no-deal value or to the price demanded. If only the combined resources make an improvement attainable, explain that dependence. A percentage “control premium” and a percentage “synergy premium” can charge for the same underlying change twice.

For a cash equity purchase on the simple common basis, buyer incremental value is the target interest's standalone value plus attainable incremental buyer benefits, less integration and other incremental costs, less the equity price. Equivalently, the maximum price at zero buyer gain is standalone interest value plus net buyer benefits. Use that conditional ceiling to evaluate proposed prices. Paying the ceiling leaves no gain for the buyer. Compare the surplus with other available capital uses.

Where consideration includes shares, earn-outs or contingent payments, value the claim transferred and its consequences for the buyer's existing owners. Even if no cash leaves at closing, the recipients of new shares participate in the combined business. An earn-out can shift outcome risk while creating a later payment and incentives that alter behavior. Value the claims and options on the proposed ownership and financing terms.

For an exchange using identical ordinary shares, suppose value divides in proportion to the shares held. Obtain the combined value available to those shares on one date. Include the acquired equity and the net effect of combining the businesses once each, allowing for changed financing ([acquisition valuation](https://pages.stern.nyu.edu/~adamodar/pdfiles/AcqValn.pdf#page=7)). Multiply the combined equity value by the fraction of shares the buyer’s original holders will own after the issue. Compare that amount with the value of their earlier holding. Using the old share price for the new shares would assume away the change in value under examination.

**How many shares could the buyer issue without reducing the old holders’ value?** Let `n > 0` be the number of shares outstanding before the issue, all held by the original owners, and `V > 0` the value of that holding without the deal. If combined equity `W` stays fixed across proposed issues of `q` identical new shares, require `nW/(n+q) ≥ V`. Multiplying by the positive total share count gives `q ≤ n(W−V)/V`. A positive issue requires `W > V`. For whole shares round the upper bound down. If the seller would take shares alone for at least `S > 0` on this same basis, require `qW/(n+q) ≥ S` too. For `W > S` this gives `q ≥ nS/(W−S)`. Round that lower limit up for whole shares. At `W ≤ S` no finite issue can meet it. Are any permitted issues left between the limits? Check what the parties will actually accept (§5). If the terms change `W`, use the combined value for each proposed issue. If control or preferential rights affect how value is divided, use FIN.7 to value the remaining interest under those rights.

Reconcile funding separately at each date. The target's included cash may be accessible only after closing or remain restricted. Debt may stay in place, require repayment or need refinancing. Acquisition fees, collateral and integration expenditure can precede any synergy. A source of financing with a fee or changed risk must enter the valuation once on matching grounds. A positive buyer value does not establish access to the funds or the ability and authority to realize the operational changes.



#### FIN.9:4.5 - Build the seller's divestment comparison


Compare the whole no-sale continuation with the sale proceeds and the remaining business under the proposed separation. Derive the net proceeds from the consideration, transaction costs and tax. Check when the seller can use the money, including any escrow or contingent payment. Account separately for any interest the seller retains. A headline price payable over time is not the same as cash available now.

Rebuild the remaining operation. Which shared services, customers, purchasing terms, intellectual property or capacity remain, change or disappear? Which costs are avoided, and which become stranded? Removing an allocated headquarters expense from the sold unit's account does not eliminate the corporation's remaining payment. If separation allows the seller to release resources, include the transition cost and timing.

Retain obligations left with the seller, including supported guarantees, tax, closure or service commitments. A transition-services agreement can create temporary revenue and cost as well as continued dependencies. Avoid counting the sold business's future cash as still owned after also including its sale proceeds. FIN.7 supplies any retained-interest value. FIN.6 supplies separation cash and FIN.22 supplies a wider recovery-route comparison when distress governs the choice.

Ask what happens to the proceeds. Repaying debt, retaining funds for investment and distributing them have different financing and claimant consequences. Include those effects only in alternatives that include the corresponding action. FIN.21 supplies the retain-or-return comparison. The sale itself does not create the investment gains of an unspecified future project.

A divestment can raise cash while reducing total value, or reduce reported profit while improving value through an attainable better use. Use FIN.1 to establish the seller’s objective. If liquidity binds, compare what each feasible alternative preserves or sacrifices in value while meeting the cash need.



#### FIN.9:4.6 - Return the allocation with its grounds and reconsideration conditions


For a requested recommendation, explain the choice under the agreed basis and constraints. A named portfolio that violates its capital limit can be rejected without ranking the other portfolios. A result about optimal value can stand while the full list of portfolios attaining it remains open. A close result can depend on a price, capacity block, replacement assumption, shared customer effect or funding date. Use the relevant sensitivity or coherent scenario to identify that dependence. Before combining scores, check that their underlying valuations use the same claimant, date and assumptions about what is feasible.

Retain a robust alternative or a conditional recommendation where the evidence warrants it. If the gain turns on an attainable missing fact, use C.11.DUA to compare obtaining it with acting, deferring or choosing a smaller commitment. If the uncertainty cannot be resolved in time, make the available choice and its consequences explicit rather than assume the most favorable branch.

The financial recommendation is an input to the corporation's decision. Existing authority may already cover routine action. Other transactions need the applicable consents and arrangements for execution. FIN.16 combines the warranted financial answer with those conditions, and FIN.17 refreshes the affected value or constraint when the relied-on facts change. Reconsider both feasibility and value when terms, operating conditions or access to funds change, or when evidence from a previous deal no longer applies. Bring back any choice excluded on a premise that no longer holds.

### FIN.9:5 - Archetypal Grounding

With a capital limit of 100, indivisible projects A, B and C cost 100, 60 and 40 and have NPVs 25, 18 and 12 on compatible grounds. Assuming no interaction, B+C costs 100 and yields 30, exceeding A's 25. Ranking standalone NPV would select A and miss five of value. Suppose instead that doing B and C together loses 8.8 of incremental after-tax cash at the end of year 1 because they compete for the same customers. At a matching 10% return for that lost cash, the interaction is −8 today. Combined NPV becomes 18 + 12 − 8 = 22, so A at 25 is preferable.

Three other findings about B and C would have different consequences (§4.1). If both require exclusive use of one site at the same time, exclude the combination. If each claims the full saving from retiring one process, count that saving once. If B relies on a facility paid for by C, include the cost of providing it in B alone or exclude that route if B cannot obtain it.

Take the original prices in [EAM.10 §5.1](https://fpf.tools/EAM.10:5.1) and change the payment terms and available funds. Compare just the two ways to carry out P and Q. Both can deliver the required service. One visit needs €3.8 million in advance. Separate visits need €2 million now and €2 million next month. The separate terms are also the terms for the individual jobs. Assume no other cash differences. In millions of euros, the joint plan changes cash by −1.8 now and +2 next month relative to separate work. The payer can use 3 now and a further 1 that clears before the second payment. With no other financing or calls on these funds, only the two-visit plan can be paid for. The 0.2 reduction in total payments cannot meet the initial gap of 0.8. If a bridge loan is offered, check its net proceeds, cost and repayment before preferring either plan.

Could we offer a smaller advance for the single visit (§4.2)? If the whole 3.8 fell due after the receipt next month, 4 would be available. With no other flows, the least margin before that payment is 3. We can offer up to 3 now. Paying 3 leaves 0.8 to pay from the later receipt of 1. If the contractor needs 3.2 now to mobilize and has no other funds, there is no split that works for both. If 3 is enough and the terms are agreed, check that the crew and any temporary service needed will still be available for that visit.

A separate replacement choice must provide the same service for four years. Assume equal operating effects, a qualified 10% return, no resale proceeds and feasible funding. A short-lived asset costs 70 now and lasts two years. Another costs 110 now and lasts four. If the short-lived asset can be replaced at year 2 on the same terms, its complete present cost is 70 + 70/1.1² = 127.85. The four-year asset at 110 is preferable despite its larger initial payment. At the common rate, the two annual costs are about `70/1.73554 = 40.33` and `110/3.16987 = 34.70`. The same annual cost applies in the second two-year cycle because the replacement is identical. Multiplying the unrounded annual costs by the four-year factor recovers 127.85 and 110. If service is needed for only two years, retaining the no-resale premise makes the 70 asset preferable. If replacement is unavailable or its future terms differ, rebuild that continuation instead of repeating 70 automatically. FIN.6 supplies the dated alternatives so the corporation can compare their costs over the required service life.

**Different rates can reverse the ranking.** In a separate choice, either of two fully funded contracts can meet the same two-year service requirement. The one-year contract can be repeated once on unchanged terms. Its expected net benefit is 110 at each year-end. The two-year contract offers 116 at each year-end. Assume their risks justify constant rates of 10% and 20% respectively. Their annual equivalents at those rates are 110 and 116. Yet `110/1.10 + 110/1.10² = 190.91` exceeds `116/1.20 + 116/1.20² = 177.22`. To maximize present value, take the repeatable one-year contract (§4.3).

In a constructed acquisition at one valuation date and currency, standalone operating enterprise value is 100. Debt with a market value of 30 remains outstanding in the acquired company, and included excess cash of 10 is freely transferable after closing. With no other claim adjustment, standalone equity value is 80. Buyer-specific incremental benefits have present value 30; integration and other incremental costs have present value 15, on compatible after-tax grounds.

| Equity price | Buyer value after price |
| --- | ---: |
| 100 | 80 + 30 − 15 − 100 = −5 |
| 90 | 80 + 30 − 15 − 90 = +5 |

Positive combination benefits therefore do not justify the price of 100. A price of 90 changes the financial answer on unchanged grounds. A new financing effect must enter the appropriate valuation once. It cannot be both capitalized in the rate and subtracted again as the same cost. The included 10 is not available to pay the seller before closing. The buyer still needs funding, consent and the ability to realize the benefits.

**Does a saving from a previous acquisition apply here?** Keep the price at 90 and standalone equity at 80. Suppose 10 of the proposed 30 depends on pooling deliveries. In the earlier acquisition, customers accepted one delivery in place of two. Dispatch records show the same loads on fewer trips. Even at the new rates, separate trips would have cost more than the combined freight bills. A general rate cut alone cannot explain that difference. Under the contracts then in force only the combined business could pool the loads.

For the proposed deal, the schedules, vehicle capacity and freight quotes support a saving with an after-tax present value of 10 if customers accept pooled delivery. The delivery contracts allow this offer only under common ownership. With customer agreement the buyer gains 5. If customers insist on separate trips and keep buying on the original terms, the other benefits of 20 remain. With integration costs still 15, buyer value falls to `80 + 20 − 15 − 90 = −5`. At the same premium of 10 over standalone value, the buyer needs a further saving worth 5 to break even. If the customers can leave, recheck how much business would remain with and without the deal before using either figure (§4.4).

In another acquisition the buyer pays for the target entirely with newly issued shares. Suppose the buyer's standalone equity value is 200, represented by 100 identical shares, and the target's equity value is 80. On matching date, claim and tax grounds, the combination adds 20 after all incremental costs. The buyer gives the seller 50 new shares with the same rights as the existing shares in exchange for all the target equity. Of the 150 shares now outstanding, the seller owns one third and the buyer's existing owners retain two thirds. Combined equity is 200 + 80 + 20 = 300. The transferred interest is worth 100 and the retained interest 200. The old owners gain zero over their no-deal value, even though the combination creates 20.

If supported net combination gain instead rises to 50 with every other term unchanged, combined equity becomes 330. The seller's third is now worth 110 and the old owners' two thirds 220, giving them a gain of 20. Pricing the 50 new shares at the old share value of 200/100 = 2 would charge only 100 and incorrectly report buyer gain 80 + 50 − 100 = 30. The consideration shares participate in the same combined value being assessed. Their issue transfers an ownership claim. Cash fees, integration payments and any debt settlement still enter the separate dated funding account. With fixed combined equity of 300 the issue limit in §4.4 is `100 × (300−200)/200 = 50` shares. At 330 it rises to 65. Each limit protects the old owners’ starting value on its assumptions. The seller still has to agree.

For a divestment, suppose the whole business is worth 150 before sale. Net sale proceeds are 45 and the remaining business, after all lost synergies and retained obligations, is worth 100. The comparable total is 145, five below retaining the business. A headline offer of 50 would not establish a gain without the net-proceeds and residual-business calculation.



#### FIN.9:5.1 - A project, an acquisition and an expansion choice


A corporation has 110 of usable capital today and must choose among a project P, acquisition A and an expansion that can be reserved as right O or committed to now as K. O and K are alternative strategies for the same expansion. The question is incremental value to this buyer, in one currency at date 0, against continuing the existing activities without these additions. All amounts below use consistent after-tax claims and include their relevant costs. The project, acquired business and expansion use different operating resources; absent a stated constraint their cash effects are additive. This is FIN.1's financial frame.

P has one tenth of the flows of the second project in FIN.6 §5. The outlay is 100. After allowing for annual rent of 4 forgone and the 25% tax, the two net receipts are 56.25 and 72.25. At the matching 10% return (FIN.5), NPV is 10.85.

A carries the standalone equity value of 80 from the zero-growth case in FIN.7 §5, including 10 in cash accessible only after closing. Buyer benefits of 16.5 and 18.15 in years 1 and 2 are worth 30 at the supported 10%. Both the price of 90 and integration cost of 15 fall due before closing. NPV is 80 + 30 − 105 = 5.

O and K have the expansion payoffs of FIN.8 §5 with the state revealed before exercise and a favourable probability of 0.5. With no priced risk before exercise here, the applicable return is 5%. With O, the company pays 8 now for the right to decide in a year whether to invest 60. It observes the state, exercises for a net 30 in the favourable case and declines to avoid losing 20 in the adverse case. O has NPV 6.29. K costs nothing today but commits 60 in either state, giving NPV 4.76. A deposit releases 60 just before exercise and cannot fund today’s closing. Its release belongs to the baseline for all choices. Both valuations already charge for the 60 when spent.

| Combination | Payment required before today's closing | Incremental NPV | Current capital constraint |
| --- | ---: | ---: | --- |
| Neither investment nor reservation | 0 | 0 | Feasible |
| P | 100 | 10.85 | Feasible |
| A | 105 | 5.00 | Feasible |
| O | 8 | 6.29 | Feasible |
| K | 0 | 4.76 | Feasible |
| P + O | 108 | 17.13 | Feasible |
| P + K | 100 | 15.61 | Feasible |
| A + O | 113 | 11.29 | Exceeds 110 |
| A + K | 105 | 9.76 | Feasible |

Add the unrounded values before rounding each total. P and O together give about `10.8471 + 6.2857 = 17.1328`. Every combination containing both P and A exceeds 110. O and K cannot be selected together. The reservation fee is due before the acquired cash is released, so that cash cannot rescue A+O at the required time. With the stated independent effects and later exercise funding, P+O leads. The case assumes that the payer can meet P’s intervening payments. In a new comparison, verify that condition in the cash plan.

Now suppose obtainable rent for P's resource rises from 4 to 15 per year, leaving the acquisition and both expansion strategies unchanged. P's flows become −100,+48,+64 and NPV −3.47. P+O remains affordable but falls to 2.81. P+K falls to 1.29. A+K at 9.76 now leads, exceeding O alone at 6.29. The changed recommendation follows the baseline through the cash construction into the whole comparison. If the deposit's release is delayed, funding for O or the binding K payment must be recovered through FIN.2 and any changed financing effect valued before relying on either recommendation.

**Who can still commit?** In the separate case in [FIN.19 §5.3](https://fpf.tools/FIN.19:5.3) a company assigns an allocator for exceptional capital commitments. After the cost of that arrangement it has 19.50 above its reserve for day 7. The allocator can approve one of two departments’ proposals, A at 12 or B at 15. Reserving 12 leaves 7.50, too little for B. To let both heads commit independently would require covering 27 if both accept. The new approval rule changes their freedom to commit. It works there because the delegation can change before either commitment.

Now suppose two subsidiaries pay their own bills. At most one order can arise. An order for the first subsidiary requires it to pay 12. An order for the second requires it to pay 15. Treasury has 19.50 and can put any part of it with either payer at no cost by instructions given before a cutoff. The money will arrive in time to pay. Neither subsidiary has other usable funds. After the cutoff, no further transfer or redirection is possible before payment. If Treasury learns which order is due before the transfer cutoff, it can send the amount due to the right payer. At most 15 is needed. If it learns only afterwards, to guarantee payment Treasury must instruct transfers of at least 12 to the first payer and 15 to the second before the cutoff. Sending less to either leaves a permitted order unpaid. No simultaneous orders are needed to make 19.50 insufficient. Earlier notice or a common payer able and authorized to pay either bill in time would change that conclusion (§4.3).

### FIN.9:6 - Bias-Annotation

Estimates of synergies and strategic benefits can reflect the sponsor's most optimistic assumptions. A corporation-level total can hide the burden on particular operations or claimants. Preserve those constraints and the uncertainty that matters to the recommendation.

### FIN.9:7 - Conformance Checklist

Does the allocation fit the limits at each commitment and payment? Which choices must remain with others, and can we fund what they may still commit using the information available in time? For an interaction, can we trace the increments to one baseline? For a saving over separate work, can we deliver the same result separately on the terms used? Count each shared use and effect once. For a ranking or an optimum, on what common basis have we compared the alternatives? What warrants each exclusion? If we ranked by annual amounts, what common positive factor recovers the complete present values? If an estimate relies on another deal, what supports attributing the gain to a change in operations there and expecting it here? For a transaction, recover the claims, price, effects, consents and closing conditions that can change the answer.

### FIN.9:8 - Common Anti-Patterns and How to Avoid Them

Ranking by standalone return can miss dependencies. Compare combinations. Separate approvals can commit the same funds twice. Follow reservations and subsequent payments together. To test a premium, calculate buyer value after consideration. Compare net sale proceeds and the remaining business with retention before calling the disposal a gain.

### FIN.9:9 - Consequences

A conditional allocation or transaction recommendation can show why a combination or price changes the result and which choices remain open. A useful financial answer may still require operating, financing or authority action before implementation.

### FIN.9:10 - Architectural Rationale

To compare allocations, determine which investments can be undertaken together within each alternative and what each feasible combination is worth. Shared resources, common baselines and future choices can make a sum of correct standalone figures describe no feasible action. Rebuilding the combined cash flows can reveal an interaction. Tracing the commitments to each payer can identify a binding limit.

The horizon follows the required consequence. A four-year service may require a replacement after two years. A complete two-year opportunity can be valued on its own terms. Compare the continuations that can deliver the required service.

Preserving two valuable options does not supply the capacity to exercise both. The right to choose one investment can survive a shortage that defeats a promise to fund either party on demand. The difference turns on who controls each exercise and when the payer can learn of it.

A transaction changes more than the cash paid or received. Buying changes claims and can change operations. The price determines how much of the combined gain remains with the buyer. Selling can leave costs and obligations with the remaining business. Comparing those whole alternatives prevents standalone target value or headline proceeds from being mistaken for an incremental gain to the corporation. Whether the transaction closes and the operating changes can be delivered depends on the participants, authorizations and resources involved.

### FIN.9:11 - SoTA-Echoing

The public CFA Institute readings on [capital allocation][CFA-CAPITAL] and [corporate restructuring][CFA-RESTRUCT] frame the investment, real option and transaction questions. Damodaran’s historical [capital rationing and unequal lives discussion][DAM-ALLOCATION] explains why an investment ranking can change under a budget or a replacement obligation. Rank by NPV per unit of initial capital under the divisibility conditions in §4.2. For a few indivisible projects, comparison of feasible combinations also exposes unused funds. Damodaran’s annual comparison relies on replication. [David Fehr (pp. 2–4)](https://www.aabri.com/manuscripts/162550.pdf#page=2) shows that different discount rates can reverse the ranking even with repetition. Use the shortcut in §4.3 when unchanged cycles cover the whole service period exactly and the same constant discount rate is justified for all alternatives. Otherwise compare the complete continuations on their own risk grounds.

[NorthWestern’s 2023 credit agreement](https://www.sec.gov/Archives/edgar/data/1993004/000199300423000012/exhibit102groupnwepsccredi.htm), §§2.1–2.3, illustrates borrower and aggregate limits and notice periods. For a reallocation under §2.3, raising one borrower’s sublimit requires the other’s written consent and an equal reduction in the other’s sublimit, among other conditions. Reconstruct those conditions from the agreement governing each proposal. A cash forecast alone cannot establish them.

[Salo, Andelmin and Oliveira](https://arxiv.org/pdf/1910.09196#page=12) extend contingent portfolio programming to decisions that can change the probabilities of later events. Their model connects the information available for each decision to the remaining resources. For a large investment choice, that can justify building a model of joint strategies. Allow for the effort of establishing the dependencies, probabilities and objective it will use. To test a specific promise we can often follow the permitted calls or establish a resource bound directly (§4.3). Optimizing our decisions cannot settle a guarantee if we also optimize choices that must remain with others.

Damodaran’s [acquisition motives][DAM-ACQUISITION] and [valuation sequence](https://pages.stern.nyu.edu/~adamodar/pdfiles/AcqValn.pdf#page=7) distinguish mispricing, better management and gains requiring the combination. In *Empirical Evidence on Synergy* he explains why a rise in combined market value at the announcement can have several causes. Use §4.4 to test the operating explanation for an earlier result and its applicability here before carrying it into the price comparison. The issue limit in §4.4 follows from the fraction of combined equity that the buyer’s original owners retain. Neither a past premium nor the gain to both parties determines what this buyer should pay. For a sale, test which benefits and obligations survive separation (§4.5).

### FIN.9:12 - Relations

FIN.6–FIN.8 supply values. [EAM.10](https://fpf.tools/EAM.10:4.2) supplies the work and service behind an asset combination. Bring changes to that work back to the asset comparison. Use FIN.2 for payments by date, FIN.10–FIN.12 for financing and FIN.23 for transfers between entities. FIN.19 uses the feasible combinations to settle competing commitments. FIN.21 compares retention with payout. FIN.16 prepares the advice. [FPF C.11][CHOICE] supports choice among the alternatives.

### FIN.9:End

# Part C - Financing, distributions and recovery

## FIN.10 - Design Financing Instruments and Terms

**Type:** Method

**Status:** Stable

### FIN.10:0 - Use this when

The corporation needs funds, a backstop or refinancing and must construct or compare the terms that could provide them. Use this method when available offers do not fit and a jointly acceptable arrangement still has to be developed, as well as when comparing existing offers. Use an adequate committed arrangement directly when the task is only its permitted execution.

### FIN.10:1 - Problem frame

Calculating an effective financing rate requires familiarity with compounding and discounting timed payments. Comparing adequate supplied proceeds and payment amounts can be sufficient without solving for that rate.


The object is a proposed financing arrangement: the contributions, claims and conditions through which identified parties could make funds available. Instrument design includes amount, maturity, repayment, priority, collateral, currency, options and control terms. Its result can be a proposal worth negotiating, an obtainable financing choice or a supported decision to change the underlying plan. A proposal becomes agreed finance only through the required acts of the participants; disputed legal interpretation requires its own qualified result.

### FIN.10:2 - Problem

The lowest headline rate can produce the highest effective cost, insufficient net proceeds or a maturity the corporation cannot meet. Sometimes no offered instrument supplies the required service, even though a different combination of commitments, risk and participation could do so. A borrower-only design can remain unacceptable to those expected to provide the money. An indicative term sheet can also be mistaken for committed funding.

### FIN.10:3 - Forces

Balance cost, access, timing, flexibility, control and repayment risk for the corporation and the other participants affected by the terms. A condition protecting one party can remove another party's willingness or ability to participate. Retain detail that can change the choice while keeping comparable alternatives visible.

### FIN.10:4 - Solution

1. Recover the net amount and dates needed, currencies and expected repayment capacity. Include the effect of fees withheld at issue. Use FIN.2 where the funding requirement is unresolved.
2. Recover potential participants' contributions, alternatives and limits. Construct terms through FIN.10:4.1.1 through FIN.10:4.1.3 when no adequate offer exists. Specify who supplies funds, who owes what, repayment and draw conditions, ranking, security, restrictions, conversion or exercise rights and required consents. Use [FDM][FDM] for an unresolved position or conditional event.
3. Project proceeds and every material payment under each alternative: interest or distribution terms, principal, issue and commitment fees, collateral or margin cash, tax consequences where supported, and contingent payments. Use the stated rate conventions, day counts, resets and settlement dates.
4. Compare the same funding requirement over the same horizon. Where meaningful, solve for the rate equating net proceeds with the discounted payments; retain any option or contingent risk that a single effective rate cannot represent.
5. Test refinancing and adverse states, collateral and covenant constraints, currency mismatch and control effects. Compare a long maturity with a rollover plan only if the latter includes its actual access uncertainty.
6. Which legal, tax, accounting or provider fact or judgement could change the offer or its use? Apply an adequate answer for these parties, terms and dates. Where the answer is open, carry the alternatives through the affected cash flows and limits. Seek a missing result if it is worth obtaining in time for this decision ([FPF A.15.9 §4.1](https://fpf.tools/A.15.9:4.1)). Obtain any required contribution. Recalculate on the terms the reply supports or keep the comparison conditional. Distinguish proposed, offered, accepted, committed and currently drawable terms by what has actually occurred.
7. Return the preferred terms or conditional alternatives, total cash consequences and any conditions that remain unresolved. FIN.11 handles the larger financing mix and FIN.15 can guide the parties in executing an authorized transaction.



#### FIN.10:4.1 - Start with the financing service that is actually needed


Translate the proposed operating or investment action into net usable amounts, dates and currencies. Include the time until the first draw, any staged expenditure and the cash from which the financing will later be serviced. FIN.2 supplies that dated need and FIN.4 the operating account behind it. Compare each requirement with the proceeds actually usable by the payment cutoff, allowing for settlement time and deductions (§5). When the issuer can choose only certain amounts, check the permitted sizes and the way deductions are rounded before relying on a calculated amount.

Clarify whether the comparison concerns new money, refinancing an existing obligation, a backstop or a continuing source of capital. Refinancing must include release of existing security, accrued interest, break costs and the overlap between old repayment and new settlement. A backstop must remain drawable in the state it is supposed to protect. Continuing funding requires a view of renewal and later investment, not just this period's interest bill.

Form alternatives from sources the corporation could actually use. They can include retained cash, a loan or revolving facility, a debt security, new equity, a lease or a sale of an asset. These sources do not all preserve the same operating rights or ownership. A lease and purchase comparison needs FIN.6's whole operating alternatives; a divestment needs FIN.9's remaining-business effects. Retained cash is available only after its other uses and restrictions, and has an opportunity cost even though no external coupon is paid.

Distinguish an indicative possibility, a quoted offer subject to conditions, an executed commitment and settled funds. Compare conditional offers when that is the question, but keep their unmet conditions in the recommendation. Useful next work may be obtaining a term, release or commitment that changes the feasible set. It need not be a more precise ranking of offers that cannot fund the action.



##### FIN.10:4.1.1 - Recover the participants from what the financing must accomplish

When no adequate offer is available, start with the unmet service rather than a preferred security label. Identify who could supply money, absorb a particular loss, change a payment date, provide a verifiable commitment or obtain a benefit from the funded activity. Potential participants can include owners, lenders, customers, suppliers, an asset owner or a partner. A customer may value assured supply; a supplier may value an order; an investor may value participation in future upside. These interests can support different terms without giving the parties one common objective.

For each consequential participant, identify what it can contribute, its available alternative, cash dates, risk capacity and decision constraints. If there are no terms yet, find a payment or exposure that the available financing might leave uncovered (§4.1). Propose how much of it this participant could cover, when and on what conditions. From the receipts, rights or other benefits the activity could provide, propose what that participant might receive in return and when. Compare what it would gain and give up on the proposed terms with its alternative. Use the comparison to suggest what might make participation worthwhile. Check the participant’s mandate, available funds and stated terms for obstacles. Where contact is authorized and useful, ask what would prevent participation. Distinguish what the participant says from what you infer about a possible refusal. A provider may lack information, dislike the proposed risk, have no mandate for that instrument, or need its own money sooner. Those are different obstacles. Obtain any evidence required. For further inquiry, ask what could change the proposal, the assessment of its feasibility or the grounds you need to give. Use [ECO.3][ECO] when the missing work is discovering and combining separate plans; FIN.10 then converts that result into a financing service and financial claims.

Build each side's dated comparison. For a lender, distinguish promised service from plausible receipts, credit loss and recovery, funding and administration costs, and the opportunity being forgone. For equity, compare the acquired economic and control rights with the price and further funding commitments; a share of a forecast is insufficient without identifying the claim. For a customer or supplier, include commercial value, working-capital use and the exposure transferred by prepayment or deferral. Use FIN.5 through FIN.8 for a valuation that matters; a supported bound can be sufficient before a precise price exists.

Keep conjectured willingness distinguishable from a stated negotiating constraint, a conditional offer and a commitment. A provider's balance sheet or membership in the group does not establish that it will fund this arrangement. If the available participants cannot support a necessary contribution, change the scale, staging, activity or participant set, or return that financing is not presently obtainable.

##### FIN.10:4.1.2 - Construct terms that reconcile the financial constraints

Work back from the date and state in which the current proposal fails. Change the financial term or underlying commitment that governs that failure, then calculate the new consequences for every affected party. If principal is due before cash can be generated, possible constructions include later amortization, a smaller initial draw, equity participation, staged expenditure or a payment commitment from a customer. If loss exposure prevents a loan, compare genuine collateral, a limited guarantee, first-loss capital or a different revenue arrangement. The party taking the risk must have capacity and a reason to accept it; moving the loss does not make it disappear.

Combine terms where one instrument cannot supply the whole service. An owner contribution can absorb initial loss while a lender funds a bounded amount; a customer advance can reduce the draw needed; a lease can give access to an asset while leaving a different ownership and ending arrangement. Specify both initial money and later flows. A discount, guarantee fee or conversion right has a cost and buys a particular benefit. Include both in the comparison. Compare an adequate standard instrument before inventing a more complex combination.

Find terms satisfying the connected comparisons. Choose a payment date and one source. Start with the amount still needed by that date before counting any of the sources you are comparing. Hold the other terms fixed. Subtract the most the other sources could supply together in time. Any positive remainder is a lower bound on what you need from the chosen source. Compare this with what that participant would consider. Follow any proposed contribution to the later payments. At each cutoff work out how much the corporation can pay while maintaining the required protection (FIN.2 §4.2). For a term left to negotiate, work out which values would still leave each party enough to meet its commitments and make participation worthwhile. Keep the values that work for all of them together. If terms are linked, vary them together and check the resulting obligations in each relevant state. Verify one complete package against every participant’s conditions (§5.4). If the bounds do not intersect, change the activity or the allocation of risk, obtain a different provider, retain a conditional result, or stop. An expected-value gain can coexist with an unacceptable shortfall. Retain the relevant states as well as the average.

Information and subsequent action can change those bounds. A lender may need evidence of a customer commitment; an investor may require an interpretable milestone before another contribution; an advance payer may need protection against diversion of its money. Work back from the financial consequence and when the parties could still avert it. Specify what is observed. Who would see the event, who would check or report it, who could change it and when could the financier still respond? Compare what each party could obtain by forgoing the check or withholding the news on the proposed terms. If a party would lose its reason to report, try a different source, payment or allocation of control. Include the cost and time in the same proposal. Use ECO.5 when participation, private information or incentives require construction. A covenant should address the action or exposure that makes financing difficult, with its actual information, response and cost. A metric that can be improved while destroying repayment capacity fails that purpose. An unobservable or unenforceable trigger cannot carry the claimed protection.

Bring the new terms back to the business. A restrictive delivery commitment can change capacity needs, a customer discount changes proceeds, and a pledge can consume security needed elsewhere. FIN.3, FIN.4, FIN.9, FIN.11 and FIN.12 supply the affected comparisons. The result is one coherent financial alternative, including the consequences that made its funding possible.

##### FIN.10:4.1.3 - Obtain an actionable proposal and a possible closing

For advice within a negotiating mandate, return terms that fit the participants’ stated limits, the grounds for the comparison and the choices they still hold. Identify whose willingness you still have to test. When negotiation is commissioned, take the proposal through the authorized process. Use the actual replies to revise amounts, payment dates, security, ownership or other conditions. Check the changed package for all parties together. A rejection can identify a binding constraint or a different source of value.

Trace the conditions for the first money and commitment. If each payment strictly requires an earlier payment in a closed cycle, no payment in that cycle can come first. Simultaneous release cannot supply the required earlier evidence (§5.4). Find a release both parties will accept, change the sequence or finance the first move separately. [ECO.4][ECO] explains this dependency problem. The financial continuation specifies who commits, whose money is available, what releases it, the settlement order, and what happens if one contribution fails. Escrow, a committed bridge or simultaneous conditional releases are candidates only when the parties and service providers can implement them. Include their costs and any refund, priority or cancellation consequences.

Separate the funding needed for the first useful result from funding assumed for later stages. A demonstration may improve the next financing prospect without committing anyone to provide that later capital. Show which stages the money secured so far will cover. For each later stage, distinguish a funding decision still to be made from the events that would release money already committed. Check when the parties could still stop or change the scale and what they would owe if they did. The parties can use FIN.15 to carry out the authorized financing. Identify who must negotiate and settle the transaction. A well-founded proposal can finish the analytical task without being reported as money already obtained.

#### FIN.10:4.2 - Translate the instrument into changing claims and cash


Recover the actual borrower or issuer, financier, claim, security, ranking, guarantees, covenants and relevant options. FDM.3 derives events from terms and tracks the changing principal or other state; use that supplier rather than infer behavior from an instrument's label. FDM.1–FDM.2 resolve which entity owes the money and whether another entity's support is available. The financial comparison consumes those qualified events and adds cost, risk and fit to the need.

For debt, separate committed limit, amount drawn, outstanding principal and each payment due. A revolving facility permits repayment and redrawing only under its actual rules. A term loan may amortize principal, repay a bullet at maturity, or capitalize interest. Capitalized interest avoids an immediate payment but increases a later claim. Unused-line fees, upfront charges, minimum interest and mandatory repayments can make the cost depend on utilization and duration.

Construct each interest amount from the instrument’s rate convention, reference rate, spread, reset dates, day count and outstanding balance. Include caps, floors or delayed resets if they change the comparison. Convert nominal rates using their stated compounding intervals before comparing effective annual rates. Split accrual at every change in the applicable principal or rate. Where principal declines and rates are positive, using the opening principal throughout overstates interest for the time after repayment. Using the closing principal throughout understates it for the time before repayment (§5.1).

Collateral and guarantees affect more than the quoted spread. A pledge may prevent another valuable use of the asset or reduce future borrowing capacity. A guarantee can move loss to another entity and may require payment or consent. Count its actual charge, exposure and effect on access; the collateral's full market value is not automatically an immediate cash cost. FIN.12 establishes the resulting restrictions, and FIN.11 considers the whole financing position.

For equity, recover the interests issued, economic participation, voting or control rights, preference, conversion, redemption and any further funding obligations. A small stated percentage can carry rights that change its financial consequence. An investor's required return is an opportunity cost and valuation input, not a promised coupon unless the actual instrument creates such a payment. Common equity with no mandatory redemption has different service risk from debt; a preference or redeemable instrument needs its own terms.

For identical rights, add the net contribution and any resulting change in business value, counting each effect once. Apply the old holders' remaining fraction to that whole equity value. For a target value they must retain, use the share count limit in [FIN.9 §4.4](https://fpf.tools/FIN.9:4.4) under its fixed-value conditions (§5.3). For unequal rights, first work out who receives what in each relevant outcome under the proposed terms.



#### FIN.10:4.3 - Put prices on a comparable basis without losing timing


Begin with net cash the corporation can use after issuance costs, withheld fees and any temporarily restricted proceeds. Then lay out the complete payments, recoverable deposits and other financial consequences. For a conventional loan with one initial net receipt and later payments, the effective financing rate is the rate that makes the present value of those payments equal to that receipt. Use their actual dates and a stated annualization convention. For fixed positive repayments at later dates the present value falls continuously as the effective annual rate rises above −100%. Compare it with the positive net receipt, starting with a rate of zero. If the payments are worth more, try higher rates. If less, try lower ones. Double the growth factor (one plus the rate) or halve it, respectively, until the values match or straddle the receipt. The present value tends to zero in the first direction and grows without bound in the second. Accept an exact match or bisect the bracket and keep the half containing the match until the remaining range suffices. This rate reveals the effect of fees or amortization hidden by the coupon. A separate question is whether it meets a specified limit. Compare the payments’ present value at the limit with the net receipt when the limit lies above −100%. An excess puts the effective rate above the limit, a shortfall below. For equality check whether the limit itself is allowed. To find an attainable offer, use the payment terms on the actual quotes.

For state-dependent payments a single yield can hide the change of exposure. Repeated changes of sign in the cash flows can give several yields even at regular intervals. Retain the cash schedule and compare supported present values, scenarios or contingent claims under FIN.5–FIN.8 as applicable. A promised yield can differ from the financier's expected return when repayment is uncertain. Neither that yield nor the borrower's average corporate WACC is automatically the right discount rate for every financing consequence.

Tax effects require the applicable entity, deductible amounts, use limits and payment dates. If a deduction cannot be used now, do not mechanically reduce today's cost by the headline tax rate. FIN.5 supplies the qualified treatment of tax shields and risk. Keep their value either in the selected valuation or as an explicit separate effect, with no second credit for the same saving. A comparison before tax can be sufficient when tax consequences match or are immaterial to the question.

Compare identical financing service where possible. Two loans raising the same money now but repaying at different times provide different duration and liquidity support. The smaller nominal total payment can simply reflect earlier return of principal. Even for equal proceeds, compare what each repayment schedule lets the borrower do with any interim surplus and include the return on that use if it affects the ranking (§5.1). If amounts differ, identify the use or cost of excess funds rather than choose the smallest rate without regard to need. If currency differs, incorporate actual conversion and any selected hedge; the lower foreign-currency coupon alone cannot rank the offers.



#### FIN.10:4.4 - Match service obligations to the business under relevant states


Use the operating cash available after essential payments and investment to test service, preserving the required reserve. Locate the earliest shortfall under each permitted repayment schedule. Earlier principal repayments consume cash sooner. Deferral can concentrate the need for refinancing or disposal at maturity. Establish the source of each payment or retain it as a condition (§§5.1–5.2).

Consider which business exposures make financing harder to service. Floating interest can rise when operating cash is weak; fixed interest can cost more initially but reduce that exposure. Debt in a foreign currency may match genuine cash receipts in that currency, but a product sold there does not establish such a match if its price or settlement is in another currency. FIN.13 supplies the exposure analysis; FIN.14 handles a separate hedging choice where required. Asset and liability sensitivities can inform the design; approximate matching is not a guarantee against default.

An option to prepay, extend, convert or redraw has value only on its terms and in the states where it can be exercised. Identify who holds it. A lender's call right can shorten the borrower's dependable horizon, while a borrower's extension subject to lender consent is not unconditional protection. A convertible's lower coupon is paid for partly with an ownership claim; compare the joint instrument rather than treating the coupon reduction as free. Use a qualified valuation for material contingent terms or return the unresolved price as a range.



#### FIN.10:4.5 - Select an obtainable arrangement and return its consequences


Compare the resulting proposals and feasible offers on financial value, dated coverage, restrictions, exposure and effects on the chosen owners. Keep their different commitment states visible; a promising unagreed package cannot displace a necessary payment with already available money. Explain a trade-off when a cheaper expected arrangement is less dependable or sacrifices an important right. Do not hide it in an unexplained weighted score. The chosen objective and constraints come from FIN.1; the corporation-wide debt/equity policy comes from FIN.11.

Return the selected or conditional terms to FIN.2, FIN.4 and FIN.12. Recalculate cash, interest, tax, debt balances and covenant headroom. If the new financing creates another shortfall, change its amount, timing, instrument or the underlying action; do not retain both an old cash forecast and a new loan recommendation that no longer agree. The result can be a smaller feasible financing package, a negotiation position or an explicit absence of an obtainable offer.

A useful recommendation names the instrument and provider or provider class, net usable proceeds, draw and service dates, economic and ownership effects, and the conditions still needed before commitment or use. Once an authorized decision supplies the necessary instructions, FIN.15 can guide its execution. Identify which proposed terms the parties still need to accept or formalize. An existing agreement can supply the commitment when its terms cover the transaction.

### FIN.10:5 - Archetypal Grounding

Two constructed one-year offers finance a net need of 100. A charges 8% interest on face value and withholds an issue fee of 2% of face value. B charges 9% and no fee. Assume no other cost, tax difference or contingent term and that A permits the necessary larger face amount. Under A the borrower must issue debt with face value 100/0.98, approximately 102.04, and repay (100/0.98)×1.08, approximately 110.20. The calculation assumes a continuously selectable face amount. For an actual issue in fixed increments, apply the fee and its rounding terms to the permitted amount and check that its net proceeds cover 100. Its effective cost is 1.08/0.98−1 = 10.20%. Under B the borrower receives 100 and repays 109, so B is cheaper for this need despite its higher headline rate. If A is capped at face value 100, its net proceeds of 98 do not meet the need at all. Suppose the 100 must be available on Monday. Even if B signs on Monday, settlement on Friday of that week would leave the Monday payment unfunded. Under §4.1 check the amount and the settlement time separately.



#### FIN.10:5.1 - The same rate can provide different payment capacity


A separate corporation must pay 100 for an investment now and retain its existing cash reserve of 10. Two loan offers each deliver 100 net now, with no fees, tax differences or other restrictions. Both charge 10% annually on outstanding principal. Loan A repays 50 of principal at each year end. Apply §4.2. Year 1 interest is 10 on 100. The first repayment leaves 50 outstanding for year 2, so interest is then 5. Payments are 60 and 55. Loan B pays interest 10 in year 1 and principal plus interest 110 in year 2. The investment and the rest of the business together provide cash of 28 and 115 at those year ends after every nonfinancing requirement. No additional source is available and no earlier shortfall occurs.

Loan A would leave 10 + 28 − 60 = −22 in year 1. Its nominal interest total of 15 does not make it usable. Loan B leaves 28 after year 1 and 33 after year 2, so it preserves the reserve at both dates. At a 10% comparison rate, each payment schedule has present value 100: 60/1.10 + 55/1.10² equals 10/1.10 + 110/1.10². The difference is the timing of principal use, not a lower effective rate. The same comparison in §4.4 applies to a five-year facility with large annual repayments and a shorter loan with all principal due at maturity. Check whether the earlier instalments exhaust the reserve before the shorter loan falls due.

If operating receipts move so that available cash becomes 60 in year 1 and 83 in year 2, preserving the total 143, Loan A leaves 10 and then 38. Both schedules now fit. Comparing their remaining cash requires the use and return of any interim surplus; comparing the final balances alone ignores that Loan B leaves more cash available after year 1. A decision to prefer one must therefore state that use or the relevant flexibility, not merely count interest.



#### FIN.10:5.2 - The holder of a financing right changes the dependable horizon


In a separate constructed case, the company has cash 10, a required reserve of 5 and an investment payment of 100 now. Each offered loan supplies 100 net before that payment. The investment produces net cash 112 in month 12, usable before that month’s payments. There is no interim receipt or other cash difference. Interest of 3 is payable at month 6. If the principal remains outstanding, another 3 is payable at month 12. Compare three versions. Assume no fees or other grounds for acceleration.

- The principal is due at month 6, but the borrower can extend it to month 12 by giving notice by the end of month 5. Timely notice is sufficient under the agreement; lender consent is not required.
- The same extension requires the lender's affirmative consent by the end of month 5. The borrower's request alone does not extend the loan.
- The stated maturity is month 12, but the lender may require repayment at month 6 by giving notice by the end of month 5.

After the initial draw and investment, cash remains 10. With the first version and a valid extension notice, the month-6 interest leaves 7. At month 12, cash becomes 7 + 112 − 100 − 3 = 16. The borrower's exercisable right supplies the required horizon on the stated conditions.

For the second version without obtained consent, or the third after the lender's call, month 6 requires principal and interest of 103. Preserving the reserve needs 103 + 5 − 10 = 98 of replacement net proceeds by that date. The positive month-12 investment return cannot pay this earlier maturity. Before committing, the company needs an arrangement that covers that branch, a different initial instrument or a changed investment plan. It cannot choose the lender's future action as though that were its own extension option.

Suppose a separate replacement commitment is obtained by month 5 and supplies 98 net before the month-6 repayment, with conditions already satisfied and repayment of 103 at month 12. The month-6 account is 10 + 98 − 103 = 5; the final account is 5 + 112 − 103 = 14. This arrangement makes the early-repayment branch feasible on the given premises. If its proceeds instead settle after the old loan falls due, the arrangement does not repair the maturity gap.

These timelines establish dated availability and the resulting payments. Pricing the contingent rights is a further question requiring the qualified valuation grounds in FIN.8; the difference between final cash balances is not itself a price for an extension or call. FDM.3 derives the consequences of giving notice, obtaining consent or exercising a right under the terms. FDM.4 establishes what took effect. Use FIN.2 to test the order of payments and when each receipt becomes usable. If the 112 arrives after repayment in month 12, how will the company cover the intervening shortfall while keeping its reserve?



#### FIN.10:5.3 - Equity finance prices a transferred interest


In another constructed offer, the existing equity is worth 200 immediately before financing. A new investor supplies 100 net, with no fees or special rights, and the cash is added to the business without any other value change. Equal ordinary interests imply post-money equity value 300. Issuing one third of that equity to the investor leaves the old owners with two thirds worth 200. If the investor instead requires 40% on these same valuation grounds, the old owners retain 60% of 300, or 180: a transfer of 20 relative to their starting interest. Apply §4.2 with 100 equal shares outstanding. Under the fixed value of 300, `100 × (300−200)/200 = 50` is the largest number of equal new shares the company can issue while preserving the original owners’ 200.

This is a valuation comparison of the offer, not a claim that an investor must accept one third. A changed business value, funding urgency, preference or control right changes the comparison. If the cash funds an investment with its own gain, first include that attainable gain consistently; do not credit it wholly to old owners and also use it to justify the new investor's percentage.

#### FIN.10:5.4 - Construct a package that no participant offered alone

A manufacturer can complete an order for a cash payment of 100 on day 0 and deliver on day 90. It has no money available for that payment. The customer would otherwise buy equivalent delivery for 150 on day 90. The manufacturer also proposes 150, but cannot obtain an unsecured loan of 100. All quantities below are constructed negotiating inputs; there are no taxes, other payments or additional reserve requirements in this bounded case.

Discussions establish three constraints. With the specified customer contract and security, the bank is willing to fund at most 60 on day 0 for repayment of 64 on day 90, subject to its stated closing conditions. The customer can advance at most 40 and requires a total price reduction of at least 3 to compensate for the advance's funding use and assessed exposure. The manufacturer requires at least 40 remaining cash after paying the production and financing costs. Those constraints came from the parties' own comparisons; they are not inferred from a universal interest rate.

The bank limit requires at least 40 from another source. The customer's limit makes an advance of 40 the candidate contribution. Let the price reduction be d. The customer then pays 40 now and 110 − d on delivery. After repaying the bank's 64, the manufacturer retains 46 − d. Its requirement gives d ≤ 6, while customer participation requires d ≥ 3. The common interval is 3 through 6. A proposal with d = 4 provides the initial 100, leaves a delivery payment of 106 and manufacturer cash of 42, and gives the customer a price reduction of 4 against its required 3. This finds mutually compatible candidate terms; it does not establish that the parties have accepted them.

The package also needs a closing. Suppose the customer will release its 40 only when the bank's 60 is committed, and the bank requires the customer contract and advance. Can the customer lodge 40 in escrow and the bank accept that deposit as evidence of the advance? If so, have the bank commit 60 against simultaneous release. Specify the documents required to release the 100 to production and how to return the funds if closing fails. They must obtain the agreements of the escrow provider, lender and customer. If that service adds cost, include it and recompute the interval. If it cannot settle before production must begin, the constructed amounts still do not fund the order. If both parties require the other’s completed payment before their own, §4.1.3 rules out even a simultaneous transfer. The escrow proposal works only if the parties accept the changed release conditions.

The contract changes the original account: the manufacturer receives total 146, not 150, and owes financing service 64. The customer advance is counted once, against the reduced delivery payment. The bank's 60 is a financing receipt and later principal obligation; it is not sales. FIN.4 preserves these meanings and FIN.2 tests the dates.

Now suppose the customer can pay only 80 on day 90, leaving the rest late. The manufacturer has 16 after bank repayment, below its required 40. If the entire receipt is late, the loan itself is unfunded at maturity. The contractual customer amount, the bank's due date and the loss allocation do not change merely because the forecast did. Return to collection protection, a supported extension or bridge, different terms or a changed production commitment. The proposal's original amounts fitted the stated requirements; its continuing feasibility depends on the credit and timing conditions.

#### FIN.10:5.5 - Finance a learning stage without inventing later capital

A development venture needs 20 for an independent technical trial and, if the result warrants continuation, 80 for deployment. It has no dependable cash from which to promise near-term debt service. A prospective investor can accept first-stage loss for an agreed equity interest, but requires an interpretable trial result before considering the larger exposure. The useful design question is which stage and claim can attract capital now, together with what remains possible later.

Construct the terms for the first 20 equity contribution: the interest it buys, the permitted use, the trial result needed for continuation and the consequences of stopping. Then compare two later-capital terms. In one, the investor may consider a further investment after the trial but makes no later funding commitment. In the other, an enforceable commitment supplies 80 when the stated, observable conditions are met, with the later price or share-allocation rule already specified. The second transfers more future funding exposure to the investor and may require different ownership or control terms. The venture must compare that cost with the useful continuation it obtains. Neither party can assume that the other will accept the more protective version at the first version's price.

A successful technical trial does not establish demand or profitable deployment. Use evidence about customers and the costs of deployment to reassess the case for proceeding. Check the investor’s rights and duties separately, including any events that would trigger payment under agreed terms. With the first term, FIN.8 can value the venture's opportunity to seek further finance, but FIN.2 cannot count the 80 as committed money. With the second, verify the commitment's availability in the state where the trial passes and bring its resulting ownership and service conditions into FIN.7 and FIN.9. If no later financing is attainable, the first stage may still be worthwhile for its own reusable result or may be rejected. The full development plan remains conditional rather than silently financed by optimistic future receipts.

### FIN.10:6 - Bias-Annotation

Provider quotations can omit conditions or vary in availability. A rate comparison can understate collateral, control, refinancing and concentrated-provider risks.

### FIN.10:7 - Conformance Checklist

Does each alternative supply the required net cash at the required time? For newly constructed terms, are the participants' contributions, alternatives, risks and reasons for accepting them explicit, and can the closing conditions be satisfied together? Are fees, repayment, rights and contingent terms recoverable? Are comparable dates and conventions used? Is each commitment and consent claim supported, and is the residual funding need visible?

### FIN.10:8 - Common Anti-Patterns and How to Avoid Them

Comparing coupons alone ignores issue economics; compare net proceeds and payments. Assuming a revolving facility will renew hides refinancing risk; show the expiry and available alternatives. Translating foreign debt at one spot rate can conceal future payment exposure; use FIN.13.

### FIN.10:9 - Consequences

You can develop a financing proposal absent from the offered set, select suitable existing terms, or explain why the remaining conditions cannot fund the requirement. Compare the proposal’s gain with the effort of developing it and any negotiation and verification still needed. The returned commitment state and residual exposure determine what the corporation may rely on next.

### FIN.10:10 - Architectural Rationale

Financing exchanges present command over resources for claims, participation and conditions affecting the future. Matching the borrower's cash path is necessary for service, but a provider also needs a worthwhile, bearable and implementable contribution. Combining those perspectives explains why changing timing, risk, information or rights can create a financing possibility that a rate comparison alone leaves unavailable. A single cost measure remains useful when the omitted distinctions cannot change the choice.

### FIN.10:11 - SoTA-Echoing

The [AFP task domains][AFP] locate professional financing responsibilities. Damodaran's historical [financing-details treatment][DAM-FINANCING] explains how financing design relates to business cash and the transition from a desired mix. FIN.10 develops the obtainable offer, net proceeds, complete service and ownership consequences, using FDM.3 for contractual behavior and FIN.5 for qualified pricing. It retains asset–liability matching as an exposure question without adopting a claim that approximate matching eliminates default. For the same net proceeds, compare what the corporation can still do before repayment and what existing holders keep after an issue (§§4.2–4.4). The amortization and equity cases illustrate those two comparisons. The construction in FIN.10:4.1.1 through FIN.10:4.1.3 also uses ECO.3 through ECO.5 for participant plans, connected commitments and incentives. World Bank's [bankability discussion][WB-BANKABILITY] makes risk allocation, service and equity needs interact in project finance. FIN.10 uses that financial relationship with explicitly constructed corporate cases; it does not import public-project guarantees or a universal debt share. Current terms, tax and legal conditions require their own sources.

### FIN.10:12 - Relations

FIN.2 supplies funding need; FIN.5 distinguishes required return from financing cost; FIN.11 compares the mix and FIN.12 its restrictions. FIN.23 constructs financial relations across entities. FIN.3 and FIN.8 develop cash-cycle and staging alternatives. ECO.3 through ECO.5 supply the general exchange, commitment and incentive constructions when needed; FDM supplies the resulting claims and events. FIN.13 and FIN.14 assess financial exposure and protection. FIN.15 describes how to carry out the permitted financing action.

### FIN.10:End

## FIN.11 - Select Capital Structure

**Type:** Method

**Status:** Stable

### FIN.11:0 - Use this when

The corporation must choose or reconsider its mix of debt, equity and other financing, where choosing one instrument would leave the mix unresolved. Compare the mix under the cash, tax, control, access and distress conditions that apply to the choice. An analytical target is a proposal unless the relevant authority has decided it.

### FIN.11:1 - Problem frame

The object is a financing mix for the corporation or a specified financing need. Its usefulness depends on the operating assets, obligations and adverse states it must support.

### FIN.11:2 - Problem

Debt can lower a simple weighted financing cost while making the corporation unable to survive a cash downturn or obtain future funds. An all-equity alternative can preserve payment flexibility while imposing issuance cost or an unacceptable change in control.

### FIN.11:3 - Forces

Balance financing cost, tax benefits, control, distress exposure and flexibility. Distinguish expected profitability from debt-service capacity, and a long-term target from the next feasible transaction.

### FIN.11:4 - Solution

1. State the financing need, existing claims, operating cash generation and required liquidity. Separate the current mix, proposed transaction and longer-term analytical target.
2. Use §§4.1–4.2 to bound the debt service the business can support. Compare attainable combinations of debt, equity and other financing for the need identified above using available terms. Use FIN.10 to develop missing terms. Include continuation where available.
3. Project each mix's cash service and residual claims over the relevant horizon and adverse states. Specify which states must be covered and what risk limit, if any, applies. Examine maturities, refinancing concentrations, currency mismatches and contingent obligations.
4. Assess the usable tax benefits and the costs or constraints of distress, issuance, information, control and future access. Use facts that apply to the institutions involved. Check the grounds for transferring tax or insolvency assumptions between jurisdictions.
5. Estimate value or required-return implications with matching FIN.5 grounds where they can change the decision. Avoid holding equity and debt costs fixed while making a material leverage change unless that approximation is justified.
6. Compare the alternatives against the corporation's objectives and constraints. A mix with attractive expected value can be excluded by a required liquidity or access condition. Use FIN.12 for covenant and flexibility consequences.
7. Return a structure proposal, bounded target range or supported continuation, with the implementation conditions. State what authority and action a change would require. Existing authority may already cover continuation of the current mix.



#### FIN.11:4.1 - Decide a financing policy for a business, not a ratio in isolation


Capital structure concerns how the corporation funds and allocates the risks of its operations over time. Describe the present claims and the change being considered: new investment, recapitalization, refinancing, debt reduction or payout. The same observed debt ratio can arise from borrowing, a fall in equity value or disposal of operating assets. Those events have different consequences, so a ratio alone cannot specify the action.

Recover contractual debt service and material debt-like obligations from their terms. Keep the accounting classification, covenant definition and economic financing exposure distinguishable. A lease or contingent guarantee may matter to service capacity without being included in every published debt ratio. FDM resolves the positions; FIN.10 supplies instrument terms. Use the definition appropriate to each receiving calculation when calculating service, reported debt or covenant debt.

Separate three questions. How much service can the business support? Which financing policies provide worthwhile value and flexibility? Which of those policies can the corporation obtain and implement? A high estimated value under a policy does not answer the service or access question. Conversely, surviving one adverse scenario establishes a bounded capacity result, not an optimal financing mix.

A policy must say what happens after the initial issue. Will principal amortize, stay at a stated amount, be refinanced at maturity or be adjusted toward a market-value ratio? At what dates and under what conditions can that happen? FIN.5 explains why these policies imply different risk and tax-shield treatment. Market-value weights used in a valuation cannot serve as instructions to issue a fixed amount without that conversion.



#### FIN.11:4.2 - Construct service capacity from operations and constraints


Begin with an operating forecast independent of the proposed debt receipts. Recover cash after operating payments, applicable tax, essential maintenance and the investment required by the selected operating plan. Then apply each instrument's interest, principal, fees and other required payments at their dates. FIN.2 tests the cash account with the required reserves and the support available on the payment dates. EBITDA or interest coverage can aid analysis, but neither pays principal, tax or working-capital investment.

**How much debt fits this schedule?** First find how much service the borrower could pay. At each service date, compare the payment with cash then usable above the reserve after prior commitments. Carry forward the full cash balance after payment, including the reserve. Recheck the margin every time cash or the reserve changes, in the order the changes occur. If the company also plans a distribution, use that same cash path in FIN.21 §4.4. The money paid to one claimant is no longer available for the other.

Consider replacing equity with an equal amount of debt at issue. Suppose reserves and every cash flow apart from debt service stay the same, including net proceeds at issue and cash taxes. Assume each service payment scales with principal. Use the equity-funded plan to find the balance above reserve at each date. Let B be that margin and s the cumulative service per unit of new principal through that date. With principal D the margin is B − sD. For s positive this gives a ceiling of B/s. At dates with no service yet, B must itself be nonnegative. For a finite set of dates and required states with a feasible equity plan, the smallest of these ceilings is the most this service test permits, provided some service falls due. Check actual terms and other constraints through [FIN.12 §4.3](https://fpf.tools/FIN.12:4.3). If a larger issue changes the rate, the tax saving or the operating plan, recalculate the complete cash path at the new terms.

Stress the causes that can damage service together: revenue, margins, collections, required investment, rates, currency and refinancing access. Distinguish a temporary timing mismatch from an operating activity that cannot support its obligations even after a credible adjustment. The former may need bridging or changed terms; the latter may need a different mix, smaller investment or FIN.22 restructuring. Never make service capacity look adequate by repeatedly assuming an uncommitted refinancing just before each maturity.

If the risk limit concerns the chance of missing **any** payment over a period, check what the evidence on individual dates already settles. Under the same policy a missed payment on any one date counts as a failure for the period. For finitely many dates the largest of their failure probabilities is therefore a lower bound. Their sum is an upper bound since a path with several misses can be counted several times. Use supported bounds in the same directions if exact figures are missing. If the decision remains open, examine whole paths of receipts, outlays and financing conditions over that period. Test the same policy on each path to find the probability of a first failure during the period. For a finite set of mutually exclusive and exhaustive paths, sum the probabilities of those on which at least one payment fails. Two missed dates on the same path count once. Compare with the permitted risk. Check separately which payments the firm must be able to cover even in a rare event and whether it can. A few stress cases can disprove a coverage promise without providing probabilities.

Use FIN.12 for legal and contractual borrowing or distribution constraints. A covenant ceiling can be tighter than cash service capacity, and a cash shortfall can occur well within the covenant ceiling. Estimate available debt under both kinds of conditions and identify the binding one in each relevant state. Additional equity can remove a cash shortfall while still leaving a restriction on what the corporation may do.

Do not describe a limit obtained from one forecast as a permanent debt capacity. Report the operating conditions, time span, maturity profile and buffer that support it. If a small change in collections or margin makes a large difference, compare a range of policies with the cost of retaining more protection. Holding unused borrowing capacity can preserve a valuable future action, but its availability must survive the state in which that action matters.



#### FIN.11:4.3 - Explain what creates or destroys value when the mix changes


Borrowing transfers part of the operating return and loss exposure to lenders and usually creates dated service requirements. Equity holders retain a more sensitive residual claim. A lower quoted debt rate therefore does not mean replacing equity with debt continuously reduces the total economic cost. When risk or required returns can change the comparison, use estimates that apply to each financing policy. FIN.5 can supply estimates that are missing.

Identify what causes a difference in value. Deductible interest can reduce tax if the corporation can use the deduction. Issuance and restructuring consume resources. Financial pressure can change prices, customer confidence, supplier terms or investment choices. Restrictions may protect creditors yet prevent a valuable future action. Financing can also change incentives or discipline; credit such an effect only with a supported operating consequence, not an automatic claim that more debt improves management.

Keep economic loss distinct from redistribution. A shortfall in a lender's recovery can transfer value between claimants; it is not, by itself, an extra loss of operating resources on top of that same shortfall. Disposal at a depressed price, lost customers and process costs can reduce total available value. Count each effect once and retain whose interest is being assessed. A recapitalization attractive to current owners may have contractual or consent implications for existing creditors.

Two valuation arrangements are useful when their conditions fit. A weighted-cost approach values matching operating cash under each supported financing policy, with the changed costs of debt and equity and appropriate market-value weights. A separate-effects approach begins with an operating value without the selected financing effects, then adds or subtracts their qualified present values. FIN.5 supplies both constructions and their policy limits. Do not add a tax shield separately to a value already discounted with the same tax advantage embedded in its rate.

For the same positive future cash flows, a lower applicable constant WACC gives a higher present value. If operating cash changes with the policy, calculate the changed cash as well. Where risk treatment, tax utilization or future access is unresolved, use a conditional comparison or a range; a finely optimized ratio can be less informative than the exposure that overturns it. Peer ratios and historical financing habits can suggest alternatives, but do not prove that the peers share this company's cash variability, assets, tax position or opportunities.



For several entities, a group debt ratio leaves a further design question: which entity borrows, receives the operating cash, supplies equity or guarantees, and services each claim? Use FIN.23 when those connections are unresolved. Compare its structures even when they have the same total debt and operating assets. Restricted upstream cash or changed creditor recourse can alter financing capacity and value without changing that ratio. Carry the resulting entity service and risk back into the policy comparison here.

#### FIN.11:4.4 - Convert an attractive policy into a feasible transition


Construct the transactions that move from current claims to the proposed position. New equity used to repay debt, asset-sale proceeds used to repay debt, borrowing for investment and borrowing for a distribution alter different assets and interests. Include issuance and break costs, sale consequences, approvals and the time each transaction takes. FIN.9 supplies a divestment or investment comparison; FIN.21 supplies payout and ownership effects.

Compare immediate and staged transitions when both are possible. Immediate change can remove a near-term service threat but incur a large cost or unfavorable issue price. A gradual change can preserve flexibility yet leave the company exposed until it occurs. Retaining future operating cash can reduce debt only if that cash is expected, accessible and not already assigned to essential uses. State what triggers the next step and what happens if cash or access fails.

A debt-to-value target creates a consistency question when value itself changes with the financing choice. Try a permitted debt amount. Use the target’s definitions to identify which remaining claims enter debt and which enter total value. Value both after the transaction on those terms. With a positive total, multiply it by the target debt share and compare the result with that debt value. A zero total leaves the share undefined.

**How much new debt would achieve the target?** For a given combined value after the transaction, subtract the value of the old debt still outstanding after the transaction from the target debt value. While both those values stay fixed, a negative difference calls for reducing the debt we keep. Simply issuing more debt at a positive value would widen the gap. With both values fixed, a zero difference needs no new debt for this target. For a positive difference and a fixed positive market value per unit of new principal, divide by that value to find the principal to issue. Use the actual issue price and charges to find the net proceeds for the funding plan.

If the combined value, the value of retained debt or the market value per unit of new principal varies with the size of the issue, try a permitted size. Using the target’s definitions, subtract the target share of the resulting combined value from the value of all debt after that issue. Within a range of positive combined values where this difference changes by a constant amount per unit of new principal, use the same reasoning as in FIN.4 §4.5. If the change per unit is zero, the whole range meets the target when the difference is zero and none of it does otherwise. For a nonzero change per unit, how far must we move from the trial size to cancel the difference? Divide the difference by the signed change per unit and subtract the quotient from the trial size. Keep a solution only where the terms used apply. Check permitted sizes and which terms apply at the boundaries (FIN.12 §4.3). For other pricing rules, revalue each proposal on its own terms or solve for equality directly. In every case check both values again on the resulting terms. If no supported match emerges, report the gap. Do not combine an old equity market value with new debt and declare the target attained if the transaction changes equity value. Actual execution amounts and institutional ratio tests still use their own definitions.

Return a preferred policy or set of acceptable policies with its planned transition, funding conditions and the trade-offs that justify it. A range can be appropriate when several policies have similar supported value and different resilience. Explain why a proposed increase or reduction is worthwhile and what new evidence would change that answer.

### FIN.11:5 - Archetypal Grounding

A constructed corporation needs 100 for the same assets. Mix A provides debt 80 and equity 20 with annual debt service 35; mix B provides debt 40 and equity 60 with service 15. Assume these are obtainable terms without other cash cost. Cash available before debt service is 60 in the base state and 25 in the adverse state, and the corporation requires at least 5 remaining cash. A leaves 25 in the base state but −10 in the adverse state. B leaves 45 and 10. B satisfies the stated cash requirement in both states; A does not. For the financing choice, also consider the price of the additional equity, its control effects and other feasible terms. At this payment date the adverse state limits service to 25 − 5 = 20. Debt of 40 and debt of 80 have different service per unit. These offers alone give no terms for borrowing 50.



#### FIN.11:5.1 - More interest tax savings need not mean a better policy


In a separate constructed comparison, an unlevered operating value of 200 is supplied on grounds that exclude the financing effects below. The alternatives are no debt, principal 40 for two years with annual interest 6%, or principal 80 for two years with annual interest 10%. The stated terms are obtainable. Both debts repay principal at the end of year 2; their service capacity is tested separately. The only tax effect is a reduction in tax paid at each year end equal to 25% of that year's interest. This assumes full deductibility and enough taxable income at the stipulated 25% rate. A qualified 5% rate applies to these stipulated tax-saving cash flows; it is not inferred from either loan's coupon.

The 40 loan pays interest 2.4 each year and saves tax 0.6 each year, so the saving's present value is 0.6/1.05 + 0.6/1.05² = 1.12. The 80 loan pays interest 8 and saves tax 2 each year, worth 3.72 on the same stated basis. Nonoverlapping estimates put financing-induced operating and distress losses at present values 0.2 and 5 respectively; issue costs paid now are 0.2 and 0.5.

| Policy | Operating value before these financing effects | PV of tax saving | PV of additional losses | Issue cost | Resulting value |
| --- | ---: | ---: | ---: | ---: | ---: |
| No debt | 200 | 0 | 0 | 0 | 200.00 |
| Debt 40 | 200 | 1.12 | 0.20 | 0.20 | 200.72 |
| Debt 80 | 200 | 3.72 | 5.00 | 0.50 | 198.22 |

The smaller debt has the highest value among these alternatives on the supplied grounds. The corporation can implement it only if it also meets the dated service and consent conditions. If the larger policy's additional loss falls below about 2.50, with all other grounds retained, its value exceeds the smaller policy's value. That threshold identifies the consequential disputed estimate.

This comparison is of total value before allocation to claims. Deriving old owners' wealth after an issue, repayment or payout requires the actual proceeds and ownership treatment. Subtracting all new principal as an additional resource loss here would misrepresent the borrowing; ignoring its claim when subsequently deriving equity value would be the opposite error.



#### FIN.11:5.2 - Turn a capital target into a recapitalization


Consider a separate corporation with debt worth 60 and ordinary equity worth 140. A qualified valuation of a proposed financing policy gives 220 for the claims remaining after its recapitalization and distribution. That value includes retained cash and the net policy effects, using FIN.5's pricing grounds and FIN.7's value and claim boundary; it is not inferred from the desired debt ratio. All debt is priced at par before and after, there are no other claims or fees, and the contractual and distribution conditions permit the transaction.

The chosen one-time target is debt at 40% of post-transaction debt-plus-equity value. Hence target debt is 0.40 × 220 = 88 and remaining equity is 132. Keep the existing debt 60 and obtain 28 of additional net borrowing for a cash distribution of 28 to the existing owners. Their retained equity 132 plus received cash 28 is worth 160, compared with their earlier 140. The supplied net policy gain is 20; the distribution itself transfers cash out of the corporation rather than creating another gain of 28.

Holding the old equity value fixed would give D/(D + 140) = 0.40 and D = 93.33, implying combined claims of 233.33 instead of the supported 220. That calculation mixes the old equity with the new financing. A different proposed debt amount needs a valuation consistent with its own policy; it cannot inherit the preferred answer by retaining an old denominator.

The company has cash 10 and must preserve a reserve of 10 through closing. The available loan must deliver its 28 before the distribution: cash then moves from 10 to 38 and back to 10. If loan settlement follows the proposed distribution date, paying 28 would leave −18 and the transaction is not presently funded. Move the distribution, obtain an earlier arrangement or revise the plan. Return future service and all affected restrictions to FIN.2 and FIN.12 as well.

This calculates one recapitalization on its stated value and terms. Maintaining a 40% ratio as later market values change would be a repeated rebalancing policy with new transactions, cash requirements and pricing grounds; it is not an automatic consequence of this closing calculation.

### FIN.11:6 - Bias-Annotation

A shareholder perspective can understate harm shifted to creditors or the operating business. Historical cash stability can fail during a regime change. Explicit adverse states avoid treating average service coverage as a guarantee.

### FIN.11:7 - Conformance Checklist

Which need does each mix fund? If a financing condition changes the operating plan, have the resulting cash flows and value been included? Are debt service, tax use, adverse cash and refinancing conditions included? Which date and state limit the debt, or which paths contribute to the estimated risk of missing a payment? Are changing required returns and control effects examined where material? What is the status of the conclusion: a target, a proposal, support for continuing the current mix or an authorized change?

### FIN.11:8 - Common Anti-Patterns and How to Avoid Them

Selecting the lowest WACC from fixed rates can ignore the cost of increased leverage; recalculate the relevant risk. Treating an unused debt limit as spare cash ignores draw conditions; use FIN.2. Calling a target ratio a financing action confuses analysis with execution; state the next authorized move.

### FIN.11:9 - Consequences

The comparison connects the proposed financing mix to the corporation's ability to make the stated payments, retain the required cash balance and obtain future financing. It can support a range or incremental transition when a precise ratio would overstate the evidence.

### FIN.11:10 - Architectural Rationale

Capital structure concerns the joint effects of claims on the corporation. Instrument-by-instrument selection alone can miss concentrated maturities and distress exposure, while a universal ratio discards the conditions that determine their importance.

### FIN.11:11 - SoTA-Echoing

[OpenStax §17.1][OS-STRUCTURE] distinguishes the sources of capital. Damodaran’s historical [Chapter 8][DAM-MIX] compares debt service with a distribution of operating income under a limit on payment risk. It also examines changes in the cost of capital and the separate effects of debt on value. [Chapter 9][DAM-FINANCING] considers whether, how and when to move toward a different mix.

Section 4.2 follows cash through each due date because collection may come after the payment falls due. This lets the company compare a risk limit with the protection an actual commitment needs. Use FIN.5 to reassess risk and required returns under each policy. Check whether the conditions behind a peer’s debt ratio apply before using it as a target. When financing changes operations, include those changes in value even if the weighted cost of capital falls. In §5.1 the tax savings have their own dates and the operating losses enter separately. Reopen the policy if cash, tax use, risk or access changes.

### FIN.11:12 - Relations

FIN.5 supplies matching return estimates, FIN.10 financing terms and FIN.12 access constraints. FIN.23 constructs the location and connections of finance across entities. FIN.21 connects retention and payout to funding; FIN.22 handles a broader recovery problem when ordinary financing alternatives no longer suffice.

### FIN.11:End

## FIN.12 - Preserve Covenant Headroom and Financing Flexibility

**Type:** Method

**Status:** Stable

### FIN.12:0 - Use this when

A financial plan approaches a covenant, borrowing limit or refinancing date, or a change may remove access to funds. Recover the actual test and available response before relying on headroom. A sufficient current covenant calculation can be used without rebuilding the contract analysis.

### FIN.12:1 - Problem frame

The object is the corporation's compliance and usable financing capacity under specified terms and dates. A covenant ratio, a cash balance, a rating and a facility commitment are different grounds for access; this method connects the ones that matter to the proposed action.

### FIN.12:2 - Problem

A forecast may pass an internally defined ratio while failing the agreement's definition, or show nominal headroom that disappears after a distribution. A possible waiver can be treated as if it had already amended the terms.

### FIN.12:3 - Forces

Preserve access and flexibility while avoiding unnecessary idle capacity or expensive amendments. Act early enough for a remedy to be available and account for any consent still needed.

### FIN.12:4 - Solution

1. Recover the applicable agreement, borrower, tested quantities, accounting definitions, exclusions, currency conversion, test dates and reporting or certification requirements. Obtain qualified interpretation for an ambiguity that affects reliance.
2. Calculate current and projected tests using those definitions. State headroom in an interpretable form: distance to a ratio threshold, amount of additional debt permitted, or deterioration in the denominator before breach. Inspect both numerator and denominator behavior. For the amount the borrower can rely on, test all limits on the same terms and distinguish a draw fixed now from a choice the borrower can still make after receiving information (§4.3).
3. Connect the tests to the cash plan, proposed borrowing, acquisitions, distributions and collateral use. Test the adverse states and timing that can remove access before the nominal maturity. Where ratings or collateral valuations affect terms or access, examine those effects separately; passing the covenant does not by itself preserve that access.
4. Recover the consequences under the applicable terms, notice requirements and available cure rights or consent procedures. Do not assume that a breach universally accelerates debt or that every agreement permits an equity cure.
5. Compare obtainable actions: modify the operating or funding plan, repay or refinance, preserve collateral, request waiver or amendment, or invoke an available cure. Include cost, delay, restrictions and the risk of non-consent.
6. Return the action or conditional advice with the time still available to act. If a step must finish strictly before a cutoff, work back through its duration and allow for reaching the lender in time. Starting exactly at the resulting limit would be too late. A waiver under discussion is an alternative dependent on consent. If ordinary responses cannot restore a viable financing path, use FIN.22.



#### FIN.12:4.1 - Read the condition as an operative rule


A covenant is a condition of a financing agreement, with a defined subject, calculation, test time and consequence. Recover the applicable signed terms, amendments and relevant consents. Identify who must satisfy it and which entities, assets or obligations enter the calculation. FDM.3 supplies the event logic, while FDM.1–FDM.2 supply positions and group boundaries. A public description of a typical covenant cannot establish the corporation's obligation.

Translate the rule into the quantities needed for its test. Contractual debt may include or exclude leases, guarantees, subordinated amounts or cash netting. Contractual earnings may use a trailing period, permitted adjustments, caps or a prescribed acquisition treatment. Recover those definitions and reconcile them to the accounts; do not substitute a familiar ratio label. If a term is disputed, retain the alternatives the evidence leaves open. Apply a qualified interpretation that settles the question within its scope. Obtain a determination from the designated holder where the terms or the assignment require that decision.

Distinguish a condition tested periodically from one triggered by a proposed action, and a condition that becomes active only after a stated utilization or other event. Establish separately whether the borrower passed the last scheduled test, has permission to act today and can stay within the conditions in future (§5.1). Record the relevant test dates, information cutoffs, certification, notice and remedy dates because they determine when an action remains possible.

The calculation and its consequence are separate. Breach can affect draw permission, pricing, security, repayment or enforcement under the actual terms and applicable rules. A cross-default or cross-acceleration provision can transmit an event into another arrangement, but only if its conditions hold. Do not assume every breach immediately accelerates every liability, or that informal negotiations suspend an obligation.



#### FIN.12:4.2 - Turn a ratio into the headroom needed for this action


Compute the current or projected test from consistent amounts and dates. For a simple maximum debt/earnings ratio L with a positive earnings denominator E and debt D, debt headroom is L × E − D. With E unchanged, a nonnegative result gives the maximum additional debt under that test alone. A negative result gives the shortfall in debt capacity (§5). The ratio gap L − D/E is dimensionless; it is not spendable money. If E is zero, negative or subject to special contractual treatment, return to the rule rather than apply an invalid shortcut.

Does the action change both sides of the test? With the same limit and a positive denominator after the change, the change in headroom is `L × ΔE − ΔD`. Apply contractual eligibility, earnings periods and cash netting before computing either change. If debt and earnings both fall, headroom shrinks when the loss of permitted debt exceeds the debt reduction (§5.2).

For a minimum coverage test, preserve both sides of the definition. An earnings-to-interest ratio can deteriorate because rates rise even if principal stays fixed. Test every service payment in FIN.2, including principal excluded from the ratio. The covenant calculation answers compliance on its own terms. Passing several ratios does not turn an unfunded payment into a funded one.

Project headroom across the affected horizon and relevant states. Explain the drivers of changes: earnings, draws, repayments, currency translation, acquisitions, distributions, collateral values or newly active conditions. For each test date establish when a remedy could still count under the terms. Carry any strict cutoff back through notice, agreement and execution as in step 6. For protection against a breach, recalculate the test for the adverse changes in reported amounts or operations that the plan must cover before help could arrive. Compare the loss of headroom with the margin available. The desired margin is a policy choice based on consequences and response time, not a second legal threshold invented by the analyst.



#### FIN.12:4.3 - Keep several limits and their common causes together


Compare commitment room, borrowing-base room, covenant room, collateral or guarantee availability and dated service capacity. Express each condition for the same financing plan. Include any effect of the draw on rates, denominators, due dates and later obligations. What security, approvals and other terms must be settled together? Keep those choices with the amount while testing the plan. An amount may pass each test with a different pledge when no single pledge passes them all.

For a choice fixed now, keep the plans that pass every applicable test on every required date in every situation still possible. One failed test rules out that plan. Where applicability or the result is unresolved, retain the conditional answer (§§4.1, 4.5). Only then read off the amounts available under those plans. If only the amount varies and every test simply caps a nonnegative draw at a fixed nonnegative amount, the smallest cap is the maximum draw they permit (§5.1).

For a later choice, first fix one feasible preparation. At each point when the borrower must act to keep an option open or instruct the lender, compare the amounts and terms allowed in each case that still fits what the borrower will know. Keep only choices that work in all those cases. For inclusive intervals of draw amounts on otherwise identical terms, a common draw must be at least every lower limit and at most every upper limit. For finitely many cases compare the largest minimum need with the smallest permitted maximum (§5.1). The interval between them is available only if the former does not exceed the latter. Where choices across groups are independent, one such choice per group gives a rule for the draw. Otherwise check which choices can be promised together. At several dates carry the earlier commitments forward and require one feasible continuation on the information available at each decision. Compare complete rules across preparations. Where terms change in steps, solve within each range and check which terms apply at its endpoints. A largest permitted amount may fail to exist if the upper boundary is excluded.

Trace a change in a claim through collection, collateral eligibility and future service capacity together. Establish grounds for any difference between those effects. When several facilities rely on the same security, apply the actual priority and sharing terms before combining the limits (§5.1).

Treat flexibility as the available actions after these restrictions, not as a favorable current ratio. A company may have numerical headroom but lack authority to pledge the needed asset or time to satisfy a draw condition. The useful result says which actions remain available, their extent and deadline, and which adverse event removes them. FIN.10 uses that result to compare instruments; FIN.11 uses it to compare financing policies.



#### FIN.12:4.4 - Compare remedies before the last usable date


Construct remedies from the rule and the cause of the problem. Possible moves include debt repayment, genuinely new equity, a permitted cure, changed timing or size of an action, an agreed amendment or waiver, a refinancing or an operating improvement that changes the relevant measure. Determine who can perform or consent to each move, its lead time, cost and effects on other conditions.

Return each remedy to the accounts, cash plan and other claim terms. For a repayment check the reserve remaining afterwards. For new equity check settlement and the rights transferred (§5.2). Establish exactly which calculation a contractual cure changes, which cash it makes usable and whether the corporation can still pay at maturity.

A forecast improvement affects the test only if the improvement occurs in time and qualifies under the agreement’s definition. A margin increase after the measurement period cannot change its earnings. Establish whether any existing waiver covers the breach, period, entities and consequences in question. A request for a new waiver still awaits a decision under the applicable terms. If a consequential question of interpretation remains, use a qualified specialist’s interpretation that covers it.

Compare the supported remedy with its alternative, including postponing or shrinking the proposed action. Prefer a response that repairs the cause at acceptable cost without creating a more serious cash or operating problem. If several creditors or continuing unviability make the local remedy inadequate, FIN.22 supplies the wider route comparison. FIN.12 can return an urgent unresolved consent or timing condition.



#### FIN.12:4.5 - Return a usable limit and the event that changes it


Give the decision maker the defined test, relevant headroom, proposed action's effect, binding dates and available remedies. Show conditional results where a measurement or interpretation remains unresolved. Identify any further observation or commitment needed to rely on the result. This can fit beside the existing forecast.

After a new draw, payment, amendment or operating observation, update the affected conditions and remaining actions. Reuse the unchanged parts. Keep forecast compliance, certified or otherwise established compliance, permission for a new action and actual funding distinguishable throughout.

### FIN.12:5 - Archetypal Grounding

A constructed facility tests debt/EBITDA at quarter end with a maximum of 3.0, using the agreement's supplied definitions. Tested debt is 240 and EBITDA 100: the ratio is 2.4 and permitted additional debt at unchanged EBITDA is 60. If EBITDA falls to 80, the same debt reaches 3.0 and that headroom disappears. A proposed debt-funded payment of 20 produces 260/80 = 3.25. This plan cannot rely on the original headroom under that scenario. A repayment of 20, different permitted financing or an actual amendment can change the result; a hoped-for waiver cannot.



#### FIN.12:5.1 - A cash remedy must also fit its borrowing permission


Take the adverse account in FIN.2: week-1 receipts are delayed, the borrowing base permits 20, and an agreed supplier deferral of 15 allows a draw of 20 to preserve cash reserve 10. Add a stipulated condition tested before each draw: debt that would be outstanding after that draw divided by the agreement's qualified earnings measure must not exceed 3. Existing included debt is 70, with no additional service within that account's horizon, and the qualifying earnings measure is 30. The draw of 20 gives 90/30 = 3. It is allowed under this test, but leaves no debt headroom under that unchanged measure.

If the qualifying earnings measure instead becomes 25 before the draw, this test permits total debt only 75 and hence an additional draw of 5. That limit is tighter than the borrowing base of 20. After the supplier deferral, week-1 cash before drawing is −10; drawing 5 leaves −5, or 15 below the selected reserve. The earlier liquidity remedy is no longer sufficient. Under §4.3 the draw cannot exceed the smaller cap. At earnings of 30 the two caps coincide at 20. At 25 the debt test binds at 5. If the borrower has to choose one draw before learning which earnings figure applies, that single draw must pass the test at 25 as well.

New equity of 15 settled before week-1 payments, with the draw of 5 and the same supplier deferral, would restore cash to 10 under the supplied terms. An unaccepted equity proposal would not. Recompute later balances, interest and repayment in FIN.2 before relying on the whole route. Alternatively an obtainable covenant amendment could permit the larger draw, but its fee and every remaining condition would need to return to that account.

**Would later notice suffice (§4.3)?** On the original cash needs, learning that earnings are 25 leaves a gap of 15. Now suppose the 15 of new equity is assured before payment exactly when earnings are 25. At 30 no equity arrives. The same facility remains available in both cases, the extra equity leaves the draw limits unchanged and the borrower must keep the reserve of 10. At 25 it needs at least 5 and may draw at most 5. At 30 it needs at least 20 and may draw at most 20. No single advance instruction for a fixed amount works. If the borrower can distinguish the cases in time and is free to request and receive the corresponding draw before payment, the week-1 requirement can be met in both. Check subsequent service separately.

The example's earnings definition and draw test are stipulated contract terms. If the rule is instead tested at quarter end or grants a particular cure, model those events explicitly; do not import this draw prohibition by analogy.

In FIN.2 §5.2 the dispute already excluded 15 of the original 40, leaving 25 eligible and a draw limit of 20. Does the delay affect the eligibility of any of the remaining 25? Recheck that amount under the lender’s terms. Customer failure could remove both a collection and some draw capacity. Keeping the full borrowing base needs separate grounds. The same asset pledged twice would still have to support both lenders under their priorities (§4.3).



#### FIN.12:5.2 - A debt-reducing disposal can tighten the covenant


In a separate constructed disposal, included debt is 70, qualifying annual earnings are 30 and usable cash is 10. The agreement caps debt/earnings at 3, with no cash netting. It permits the disposal only if the test passes immediately after closing: all net sale proceeds must repay debt, the disposed operation's earnings are removed at once, and a sale gain cannot enter qualifying earnings. The current ratio is 70/30 = 2.33, with headroom 20.

An attainable offer provides net sale proceeds of 20 and removes qualifying earnings of 15. Debt therefore falls to 50 and earnings to 15. The new ratio is 50/15 = 3.33 and headroom is 3 × 15 − 50 = −5. Applying the sale proceeds to debt has worsened access; retaining the old denominator of 30 would hide the breach. By §4.2 the change in headroom is `3 × (−15) − (−20) = −25`. A debt-funded acquisition can change both inputs in the opposite direction. Count only earnings allowed for the specified period. Where the terms allow cash netting, a payout can raise tested debt even without new borrowing.

On these definitions, the disposal requires total debt repayment of 70 − 3 × 15 = 25. The buyer's 20 is short by 5. Paying that difference from existing cash makes the ratio pass but leaves cash 5, below the corporation's required reserve of 10. The cash sweep and extra repayment must therefore be considered together. Under §4.4 check whether the missing reserve would leave wages unpaid or whether a contractual equity cure would merely change the ratio calculation.

If an investor settles equity of 5 before closing, the company can use the sale proceeds of 20 and that 5 to repay 25. Debt becomes 45, earnings 15 and cash remains 10; the ratio is exactly 3. Account for the investor's rights and future operating/service consequences in the financing and cash comparison. A new included loan of 5 followed by repayment of 5 of old debt leaves total debt 50 and does not repair this test.

A net sale price of at least 25 could instead cover the required repayment without consuming the reserve, if such an offer is obtainable and all other terms remain the same. Until a sufficient remedy or amendment is effective, the original 20 offer is not a permitted disposal under the stipulated rule. Whether the disposal creates value is FIN.9's additional question; a repaired covenant calculation does not answer it.

### FIN.12:6 - Bias-Annotation

A single ratio can conceal minimum liquidity, collateral or reporting conditions. Management's EBITDA forecast may be optimistic, and contract definitions can differ from management reporting.

### FIN.12:7 - Conformance Checklist

Are definitions and dates taken from the applicable terms? Trace the present margin and the margin after the action to the amounts that count under each test at its own date (§§4.1–4.3). Are all restrictions and remedy conditions that can change the action included? Does the plan distinguish requested consent from obtained consent?

### FIN.12:8 - Common Anti-Patterns and How to Avoid Them

Using an analyst's EBITDA instead of the tested definition answers a different question; reconcile the definitions. Reporting “20% headroom” without its denominator obscures the stress; state the ratio or permitted amount. A requested waiver still depends on consent. Even an effective waiver only changes the conditions it covers. Check separately whether the funds are available in time (§4.4).

### FIN.12:9 - Consequences

The result identifies the move and time needed to preserve financing access or makes the unresolved consent problem explicit. It can justify reducing an otherwise attractive investment or payout.

### FIN.12:10 - Architectural Rationale

Headroom depends on the test in the agreement and the proposed change. The event and timing conditions determine which amounts fit that test and when. Other financing or consent conditions may also limit the action.

### FIN.12:11 - SoTA-Echoing

The [workout toolkit][WB-WORKOUT] places obligations, creditor agreement and continued financing within a broader response to distress. FDM.3 develops the contractual conditions and events used here. FIN.12's financial contribution is action-specific headroom, coupled limits and the complete consequence of a remedy. It retains the current covenant calculation as a short route while showing how reduced earnings can defeat a previously funded plan. A ratio label or customary waiver practice does not establish the applicable rule. A changed definition, event, measurement, agreement or available remedy requires re-evaluation.

### FIN.12:12 - Relations

FIN.2 supplies liquidity and FIN.10–FIN.11 financing alternatives. FIN.9 and FIN.21 use access constraints before recommending investment or payout. FIN.22 compares broader recovery routes. FIN.17 updates an affected relied-on calculation.

### FIN.12:End

## FIN.21 - Decide How Much Capital to Retain or Return

**Type:** Method

**Status:** Stable

### FIN.21:0 - Use this when

The corporation has apparent surplus capital and must decide whether to retain it, pay a dividend or repurchase ownership interests. Establish what is distributable and useful to retain before selecting an amount and form. A routine payment under a sufficient existing decision can go directly to FIN.15.

### FIN.21:1 - Problem frame

The object is a retention or distribution choice for a named corporation and ownership interests. Cash availability, legal distributability, financial value and payment authority are different conditions of that choice.

### FIN.21:2 - Problem

All bank cash can be labelled surplus despite forthcoming payments and investment needs. A buyback can improve per-share accounting measures while transferring value away from remaining owners at an excessive price.

### FIN.21:3 - Forces

Balance current owner returns, valuable investment, liquidity, financing flexibility and ownership effects. Distinguish a sustainable recurring commitment from a one-time return.

### FIN.21:4 - Solution

1. Recover usable cash, existing payment and funding commitments, reserves and restrictions through adequate FIN.2 and FIN.12 results. Obtain the applicable distributability, solvency, tax and authority facts where they affect the action.
2. Compare retention for the investment, liquidity or financing needs identified with return to owners. Use FIN.9 for competing capital uses and FIN.11 for financing consequences. A vague future opportunity is not the same as a selected project, but preserving access can still have supported value.
3. Set the amount and timing that the corporation can support under the relevant adverse states. Separate a recurring dividend policy from a special distribution; include the consequences of establishing or changing expectations where they matter.
4. Compare the forms. The corporation pays a dividend to eligible holders according to the rights attached to their interests. A repurchase exchanges company cash for specified interests at a price, changing ownership quantities and potentially their distribution. Include the tax, transaction, liquidity, control and legal conditions that apply to each form.
5. Compare the repurchase price with the value of the interests on matching grounds. For an owner who sells only part of a holding, combine the proceeds and the new value of the shares kept. Higher earnings per share alone cannot establish a gain.
6. Return the decision or recommendation to retain or distribute capital, with its amount, form, timing and constraints. Identify any authorization still needed. The responsible parties can use FIN.15 to carry out an authorized payout.



#### FIN.21:4.1 - Separate capital, profit and cash before naming a surplus


Retained profit is the part of earnings kept in the corporation instead of distributed to owners. It can finance receivables, inventory or equipment, so it need not remain in a bank account. Conversely, cash from a new loan or asset sale can increase the bank balance without being recurring profit. Identify the corporation that can make the distribution, the interests entitled to receive it and the source of the cash.

Use FIN.2 for the dated available cash and FIN.12 for restrictions. Recover the applicable distributability and solvency conditions, authority and taxes from their responsible sources. Accounting reserves, contractual payout capacity and usable bank cash answer different questions; to combine limits, express each as a bound on the same proposed payment or regular amount at the chosen payment dates. Tests at different dates can each impose such a bound (§4.4). For one plan, if every test allows every nonnegative amount below its limit, take the smallest limit as a joint upper bound. Check whether all the tests allow that amount itself before proposing it. For restrictions that change with the payout, work out which amounts meet them together (FIN.12 §4.3).

A holding company cannot distribute a subsidiary's cash merely because consolidated accounts show it. Establish the subsidiary-to-parent transfer, its conditions and the parent's own payments before relying on the money. Likewise, cash pledged or reserved for creditors does not become available to owners because management calls it excess. FDM.1–FDM.2 help identify the parties, positions and transfer relations when these are unclear.



#### FIN.21:4.2 - Build the amount that can leave the business


Start with the selected operating and investment plan. FIN.4 supplies matching forecast flows and balances; FIN.9 supplies the comparison of competing capital uses. Include the cash required to maintain that plan, not only visibly discretionary new projects. Maintenance, working-capital growth and principal repayment can consume most of positive accounting earnings.

For an ordinary nonfinancial business, a qualified profit-to-cash bridge can begin with net income after interest and tax, add the relevant noncash charges, subtract capital expenditure and the increase in operating noncash working capital, and add net borrowing. The resulting flow to equity is useful only with matching definitions and all material adjustments. Match the adjustment for depreciation to the inventory balances ([FIN.4 §4.4](https://fpf.tools/FIN.4:4.4)). FIN.7 establishes which payments belong to each claim. A supplied complete cash account is equally usable; do not force the indirect route when it adds no information.

Net borrowing must be obtainable under the selected financing policy. A formula that assumes replacement of every maturing loan does not establish that lenders will refinance it. Nor does a positive flow to equity establish the legal ability or wisdom to distribute it. Combine the flow with starting usable cash, desired protection and every affected date in FIN.2. Keep any proceeds restricted to investment out of an unrestricted payout pool.

Determine whether the apparent surplus is temporary, recurring or a liquidation of resources needed later. A seasonal receivable collection can be needed for the next inventory build. A divestment can produce a one-time release while reducing subsequent earnings. A cut in maintenance can create cash now by borrowing from future operating capacity. Those are different reasons for a high current balance and support different payout policies.



#### FIN.21:4.3 - Compare retention with the owner's attainable alternatives


Give retained money a proposed use and timing. Compare worthwhile investment, repair of an exposed financing position, protection against a relevant cash shock and return to owners. FIN.9 compares capital uses; FIN.11 evaluates financing changes; FIN.8 can value a specific contingent opportunity or access when its grounds are established. An unspecified possibility of future growth is not itself a measured gain from holding every available unit of cash.

Retention has value when it enables an otherwise unavailable worthwhile action or avoids a supported financing or distress cost. It also has cost if money earns less than its opportunity cost, permits poor investments or is held where the intended owners cannot use it. These reasons call for an explanation of the amount retained.

Assess the prospective opportunities rather than mechanically extrapolate a historical accounting return. A company that invested well in the past can now face weak opportunities, while a new project can differ from the existing business. Use qualified prospective comparisons on consistent grounds. If the amount worth retaining is uncertain, state a conditional range and the evidence or action that would release the remainder.

The payout and financing decisions interact. Returning cash while borrowing elsewhere can be justified by a chosen capital policy, but the borrowing, tax, issue cost, restrictions and service must be included. Borrowing to distribute does not create operating value by itself. It can change tax effects, risk and the allocation of interests. Use FIN.11 to assess those value and risk changes and FIN.12 to establish the restrictions on the proposed payout.



#### FIN.21:4.4 - Choose a recurring commitment and a one-time action separately


A policy based on a proportion of earnings makes distributions move with that earnings measure. A stable cash dividend instead seeks continuity despite fluctuations, normally using retained cash in weaker periods and rebuilding it in stronger ones. Neither form removes the cash and restriction tests. Specify the measure, decision dates, intended persistence and circumstances for reconsideration; do not treat an earnings ratio as a standing instruction to spend unavailable cash.

To find a regular payout the cash plan can support, project usable cash after debt service but without distributions. Use the financing plan being assessed, including any conditions on payouts (FIN.11 §4.2, FIN.12). If other flows stay fixed, `n` equal payouts of `d` reduce that balance by `n × d`. At each required date from the first payout onward, divide the projected balance above reserve **without payouts** by the number due by then. Check intervening lows too. Cash retained in a strong year may fund a distribution in a weaker one. For a finite set of dates and states take the lowest bound for the same payout. For a wider range of states the tightest common limit may only be approached. Find an amount every state permits on these cash grounds and show why any higher amount would fail in some state. Check the limiting amount itself against all the terms (§4.1). Protection extends only to the dates and states covered by the calculation. Before the first payout check the reserve directly. A shortfall even without payouts calls for a changed plan. Recalculate if distributions affect funding or other flows. A strong year can fund a special return without supporting a recurring one.

Compare the proposed payment and explanation with the information investors have received about the business and its payout policy. From prior announcements, payment history and investors’ stated plans, ask who might count on another payment. Distinguish groups whose information or reliance differs. Even for a first or one-time payment, compare what each group knows about its source with possible reasons for paying it. Investors who can see the payment but not the sale that funded it might mistake a one-time receipt for higher recurring earnings. Check that reading against their own accounts where available. Consider how either effect could change their willingness to keep their investment. Where the evidence runs out, compare the proposals under the different responses still plausible. These effects need evidence about the company and audience; an announcement does not mechanically create or destroy a fixed amount of value. Explain the financial cause and the proposed policy so the decision maker can use the resulting advice under FIN.16.



#### FIN.21:4.5 - Compare the actual forms and their ownership consequences


A proportional cash dividend transfers cash to holders entitled under the interests' rules while ordinarily leaving the number of those interests unchanged. A repurchase transfers cash to participating sellers and removes or changes ownership interests under the terms of the repurchase. Remaining holders' percentage can increase even while the value of each retained interest falls. Recover the eligible holders, timing, price or pricing rule and quantity; the authorized parties can use FIN.15 for payment and settlement once the decision is sufficient.

For identical ordinary shares in a simplified company with equity value V and N shares before a repurchase, spending P per share for q shares, with 0 < q < N, leaves value V − Pq across N − q shares if nothing else changes. Comparing (V − Pq)/(N − q) with V/N isolates the transfer from a purchase above or below the initial value per share. For a holder selling some shares, add their proceeds to the revised value of their remaining shares. If a holder of a fraction h of the shares sells exactly hq shares in the repurchase, where that sale is possible, they keep h(N − q) shares. Their proceeds hPq plus their remaining interest h(V − Pq) preserve their starting value hV under these assumptions (§5). Taxes, financing, fees, changed information, control or operating effects require corresponding adjustments to the comparison; a market quotation is neither automatically mistaken nor proof of intrinsic value.

Earnings per share has a different numerator. Repurchase reduces the share count, but earnings may also fall through foregone investment income, financing interest or operating changes. An increase in EPS can coexist with overpayment. Evaluate owner wealth and the actual claim rather than substitute the accounting ratio for the value comparison. A stock dividend or split that merely subdivides identical interests provides no cash and creates no value through the subdivision alone.

Choose the repurchase arrangement from the intended scale and participation: purchases over time, an offer to holders or a specifically negotiated purchase can differ in execution uncertainty, pricing, equal-treatment conditions and control effects. Establish the institutional requirements that apply. An authorization can expire without a purchase. Use completed transactions to establish how many shares were repurchased and at what price. The quantity and cost attainable may differ from the announced maximum.

Compare owner outcomes after applicable tax and transaction consequences when they matter. Owners can differ in residence, tax basis, eligibility and preference for cash. Do not assume one universal dividend-versus-gain tax ranking. Recover the actual affected interests, and retain a disagreement or conditional recommendation when the corporation's choice benefits owners differently.



#### FIN.21:4.6 - Return the amount, form and conditions as one decision


The result explains what remains in the business, what can be returned, why, when and to whom. It identifies any cash, restriction, valuation or authority condition still unresolved. Return the proposed action to FIN.2, FIN.11 and FIN.12 to confirm that the post-payout position matches the recommendation. If this feedback removes financing capacity or a required reserve, reduce, defer or change the proposal and compare again.

Reuse a sufficient established policy for an ordinary payment; this Method is for choosing or changing the policy or action. A useful answer may be no distribution now, a bounded special return, a sustainable recurring amount under stated conditions, or a choice of repurchase price that preserves remaining-owner value.

### FIN.21:5 - Archetypal Grounding

Usable cash is 100, unavoidable forthcoming payments are 70 and minimum reserve is 20. Only 10 remains before any further investment or distribution. If a selected feasible investment needs 6, at most 4 remains on these cash grounds. Paying 20 based on the original bank balance would exceed the 4 available for distribution after the selected investment.

In a separate simplified comparison, a company worth 200 has ten identical shares and no other claims. Repurchasing two shares at 25 costs 50 and leaves value 150 across eight shares: 18.75 each. Under the stated unchanged value grounds, the initial value per share was 20, so the value of each share retained falls by 1.25. With the same 50 paid as a proportional dividend, a holder receives 5 for each original share and keeps that share, now worth 15, totaling 20 per share before any tax or transaction effects. All ten shares remain outstanding after the dividend. These calculations isolate the effect of the repurchase price. For another payout, use its terms, rights, taxes and transaction costs.

Compared with their initial value of 40, the two shares sold yield their holders 10 more. The eight retained shares together lose 10 of value. An owner with five shares worth 100 who sells one receives 25 and retains four worth 75 in total. Selling the same fraction as the company repurchases preserves the owner’s initial value here. A holder of four shares who sells one receives 25 and retains three worth 56.25 in total, a gain of 1.25 over the initial 80. Across all holders, 50 received plus 150 retained still equals 200. A repurchase below initial value per share reverses the transfer between the sold and retained interests under the same assumptions.



#### FIN.21:5.1 - Positive earnings do not establish a recurring payout


A separate two-year plan starts with usable cash 25 and requires reserve 15. All figures refer to one corporation and currency; the supplied event schedule has no earlier cash minimum within a year. Net income includes all interest and tax, the noncash charge is depreciation, working capital excludes cash and financing debt, and there are no omitted adjustments or other flows.

| Component | Year 1 | Year 2 |
| --- | ---: | ---: |
| Net income | 30 | 18 |
| Add depreciation | 10 | 10 |
| Capital expenditure | −18 | −20 |
| Increase in operating noncash working capital | −8 | −12 |
| Obtainable new borrowing | 4 | 0 |
| Principal repaid | −6 | −8 |
| Cash flow to equity before payout | 12 | −12 |

A proposed dividend of 10 in each year leaves cash 27 after year 1 and 5 after year 2. The second payment breaches the reserve by 10 despite positive earnings in both years. On these cash grounds a special 10 in year 1 followed by no year-2 payout leaves 27 and 15. With no payouts in either year the two closing balances are 37 and 25. A level dividend must fit both `37 − 15 = 22` and `(25 − 15)/2 = 5` (§4.4). Paying 5 each year leaves 32 and 15. The special dividend and the two payments of 5 return the same total 10 at different dates and with different policy implications. Their relative desirability needs the owners' timing preferences, qualified value comparison and applicable permissions; the table establishes only the stated cash limits.

Removing the year-1 loan proceeds of 4 alone would cut the two-year cash available above reserve from 10 to 6. If the loan is unavailable, update interest, repayments and any other affected flows before relying on that limit. If a binding distributability rule allows only 3 at the first payment date, even the cash-feasible special 10 cannot be paid then. A later expected permission cannot retrospectively authorize that payment.

In the repurchase example, compare a full year with all ten shares outstanding against a year with the repurchase completed before the year begins. Stipulate annual earnings of 20 in either case, including no lost income on the distributed cash. Earnings per share (EPS) increase from 20/10 = 2 to 20/8 = 2.5, yet value per remaining share falls from 20 to 18.75. The accounting improvement therefore does not overturn the demonstrated loss from paying 25 for an interest initially worth 20.

### FIN.21:6 - Bias-Annotation

A controlling owner's preference may differ from other owners' cash, tax or control interests. Market price and estimated value can differ for a reason; a repurchase conclusion inherits that valuation uncertainty.

### FIN.21:7 - Conformance Checklist

Is the amount supported by dated cash and applicable restrictions? Are retained uses and adverse states considered? Which interests, price, timing and ownership effects does the comparison use? Does the advice distinguish a recurring policy from one payment and an approved action from a proposal?

### FIN.21:8 - Common Anti-Patterns and How to Avoid Them

Distributing the entire cash balance ignores commitments; calculate the available amount. Treating EPS accretion as value creation ignores the purchase price; compare interests and value. Assuming unused borrowing capacity makes a payout harmless omits future access and service risk; use FIN.11–FIN.12.

### FIN.21:9 - Consequences

The result can justify a smaller payout, retention or a different form. It gives owners and decision makers a financial explanation while retaining the institutional conditions of execution.

### FIN.21:10 - Architectural Rationale

Retention and distribution are competing capital uses with distinct ownership consequences. They deserve an explicit choice instead of becoming an unexplained residual of the investment budget.

### FIN.21:11 - SoTA-Echoing

The public [CFA payout discussion][CFA-PAYOUT] distinguishes payout policies, forms and owner effects. Damodaran's historical [cash-return treatment][DAM-PAYOUT] connects cash after reinvestment and debt service with the retention decision. FIN.21 develops a dated amount and ownership comparison using the liquidity, investment and financing results the choice needs. It rejects automatic distribution of profit, free cash flow or unused borrowing capacity and does not infer market-value creation from EPS. The two-year case preserves a viable choice between timing patterns while exposing an unsupported recurring amount. Changed investment, access, restrictions or owner-value grounds reopen the recommendation.

### FIN.21:12 - Relations

FIN.2 supplies liquidity, FIN.7 the needed interest value, FIN.9 investment alternatives and FIN.11–FIN.12 financing conditions. FIN.16 guides the return of advice. Use FIN.15 to carry out an authorized distribution.

### FIN.21:End

## FIN.22 - Compare Financial Restructuring and Recovery Routes

**Type:** Method

**Status:** Stable

### FIN.22:0 - Use this when

Ordinary financing or repayment is no longer adequate, and the corporation must compare an extension, amended claims, new funding, asset sale, broader restructuring or exit. Compare viable routes and determine what the affected claimants would recover under each. A narrow covenant remedy that already suffices remains in FIN.12.

### FIN.22:1 - Problem frame

Discounting recoveries to a common date requires familiarity with present value and risk-adjusted required returns. A qualified supplied recovery valuation can be used directly on its stated grounds.


The finance practitioner compares routes through financial distress for the debtor's stated receiving question. The object is each route's financed operating and claim-treatment consequences over time. Negotiation, formal proceedings and legal priority require the applicable institutional methods and authority.

### FIN.22:2 - Problem

A larger nominal recovery can be worse when it arrives much later or depends on unfunded continuation. Aggregate enterprise value can hide who receives it, new financing claims, continuing losses and consent requirements.

### FIN.22:3 - Forces

Preserve viable value while respecting time, cash urgency, claimant differences and consent. Use uncertain recovery estimates without treating a debtor's preferred plan as an agreement.

### FIN.22:4 - Solution

1. State the debtor's question, current cash runway and obligations, affected claimants and the latest dates at which choices remain available. Obtain the applicable legal and contractual facts for any route whose availability depends on them.
2. Form credible alternatives: consensual amendment or extension, operational and financial restructuring, new capital, asset or business sale, and available formal or exit routes. Identify the operating changes required to make a continuation viable.
3. Project each route's timed operating and realization cash, process and disposal costs, taxes, collateral effects and interim finance. Establish who can provide interim money and under what consent, security and repayment conditions.
4. Apply the proposed treatment for a conditional route or the terms already in force for an existing arrangement. Calculate what each materially affected class or claimant receives, when, in which form and with what risk. A distribution to one claimant is not the same as value available to all.
5. Compare recoveries on a common valuation date and matching currency, timing and risk grounds. Use ranges or scenarios for uncertain realization and timing. Keep contractual claim amount, expected payment and present value distinct. If proposing new terms, work back from the recoveries the participants require (§4.5).
6. Examine whether the required consents, implementation capacity and interim funding make the route feasible. A financially preferable offer may still be rejected; report whose agreement is needed without asserting that financial superiority grants authority.
7. Return the route comparison, conditional proposal or reason no supported route remains. Identify any immediate funded action or specialist question that can change survival or feasibility. Keep any applicable notice or filing obligation with its institutional source.



#### FIN.22:4.1 - Establish what must be kept alive, and until when


Begin with the debtor's immediate payments and the time available to make a different route possible. FIN.2 supplies the dated cash need; FIN.12 supplies binding conditions, affected actions and remedy deadlines. Identify essential operations, the parties capable of performing them, assets and relationships that would be lost if funding stopped. A valuation of future recoveries is unusable as a survival plan if the debtor cannot reach the date at which they arise.

Keep an immediate stabilization action distinct from the eventual restructuring. A short agreed extension or interim facility may buy time to investigate and negotiate; it does not establish that the business is viable. Include its price, security, consents and fallback if the wider plan fails. An assumption of continued supply or creditor forbearance needs grounds that cover the proposed period. Obtain applicable legal advice about duties, procedure and authority when those determine the available action.

Diagnose the financial mechanism of distress. A viable operation with a concentrated maturity can need a financing change. An operation with persistent cash losses may need operational change, sale or closure as well. A profitable forecast can still be unfinanceable because working capital and maintenance consume the receipts. Use FIN.4 and the actual operating plan to distinguish these cases. Extending principal without repairing a continuing cash deficit simply moves the failure.



#### FIN.22:4.2 - Build whole routes with attainable operating changes


Construct the alternatives appropriate to the debtor and its creditors: an agreed extension, reduced or converted claims, new money, operating restructuring, asset or business sale, and an available formal or exit route. The alternatives may combine these moves. State the payments, asset use, financing and claim treatment that make each route different.

For continuation, obtain a credible operating plan with the changes needed to restore supportable cash. Include transition spending, customer and supplier response, maintenance and later investment. Forecast what happens if the changes arrive late or achieve less than intended. Test those consequences and establish who can carry out any operating change the plan relies on.

For a sale, distinguish asset disposal from sale of an operating business. Establish which assets and contracts transfer, which liabilities remain, the sale process, achievable timing and net proceeds. An orderly sale and an immediate forced realization can have different values and costs. FIN.7 supplies the matching valuation premise; FIN.9 supplies retained-business and divestment consequences. Do not add a business value and the assets already supporting that value.

For exit, include the cash costs and remaining obligations of stopping, disposal, employee or supplier settlement where applicable, taxes and the procedure itself. The relevant alternative is the exit available under these conditions, with its costs and recoverable proceeds. A continued loss-making route needs comparison with what can be recovered and preserved by another route.



#### FIN.22:4.3 - Establish the route's funding before allocating its rewards


Draw a dated cash account from the present through the point where the route becomes self-supporting, refinanced, sold or closed. Identify the peak need, not only the final surplus. Obtainable interim finance must cover that need before its due dates, including negotiation and implementation costs. If no available arrangement does, retain the proposed route as conditional or remove it from the actionable set.

New money creates a claim or ownership interest. Recover its net proceeds, interest, fees, security, ranking, draw conditions and treatment if the plan fails. Existing creditors may have to consent to the use of collateral or a changed priority. The finance practitioner's model cannot grant that priority. FDM supplies actual claims and event rules; the institutional source supplies which proposed treatment is legally or contractually attainable.

The advance funds interim work. What can old claimants recover at the end? From gross proceeds allow for costs still due, then allocate claims including new money in their actual order (§4.4). A junior loan can leave a senior recovery intact. If the reported value already deducts the new claim, check that treatment against its rank. Recover gross proceeds where needed and count each payment once.

Debt capacity after restructuring must fit the repaired operation and its uncertainty. Turning unpaid principal into a larger later promise can increase the face claim without increasing expected payment. A debt-for-equity conversion may reduce mandatory service but transfers a residual interest whose value and control differ from cash. FIN.10 and FIN.11 supply the financing construction; FIN.23 supplies a missing group arrangement, including the effects of internal claims and guarantees. FIN.22 connects those proposals to claimant recovery and the available distress routes. Changing the connection between entities must preserve the affected claims and consents during transition.



#### FIN.22:4.4 - Allocate value under each route's actual claim treatment


Identify the relevant debtor or asset pool, secured and unsecured claims, guarantees, setoff or other material rights, and the applicable or proposed priority. Several entities or collateral pools cannot be combined into one distributable pot merely because they share owners. FDM.1–FDM.2 establish those boundaries. Use the responsible institutional interpretation when the effect of a right is disputed.

Work from the available net proceeds and apply the stated treatment in order. A senior capped claim receives no more than its allowed claim or the proceeds available to it; the remainder goes to the next permitted claim or class. Claimants sharing a class receive the allocation required by the arrangement, which may be proportional to their allowed claims. Equity receives only the residual under the stipulated treatment. These are calculation moves after the rights are established, not a universal legal priority schedule.

Allocate within each material scenario before calculating expected recoveries. Priority and caps are nonlinear. Allocating an expected total as though it were a certain pool can misstate junior recovery, omit an equity residual in a high outcome or hide a senior loss in a low outcome. Keep the scenario probabilities, recovery dates and uncertainty grounds explicit. Use the same circumstances for the proceeds and all claims drawing on them. If only separate ranges or forecasts are available, try changing which claims come due when proceeds are low, keeping those separate figures fixed. A different recovery shows which connection you still need. Report any bounds that hold across the possible combinations.

When a plan offers cash, new debt and equity, value each instrument offered on matching grounds. Face amount is not the value of a delayed or risky promise. Use FIN.5 and FIN.7 for the claim-specific valuation, including its contingent rights and residual exposure. Use FIN.7's bridge from enterprise value to the actual equity interest. Treating the full enterprise value as equity recovery while also crediting the debt claims would count their value twice. Preserve the difference between the allowed old claim, promised new treatment, expected payment and present value.



#### FIN.22:4.5 - Compare total preservation and each participant's position


First compare route-level net value on consistent boundaries, dates and risk grounds. Identify whose recoveries it includes. Count an advance and its repayment from both sides if both parties are included. Each transfer then cancels at the group level on a common valuation basis. For the debtor alone the repayment uses money otherwise available to its claimants. Retain costs paid outside the group. Then compare each material claimant's recovery against the relevant feasible alternative. A route that preserves more total value can still make a senior creditor worse off by delaying a payment while benefiting junior creditors or owners. When recoveries divide a fixed pool on one additive valuation basis, meeting all the participants’ minimum values requires at least their sum to be available to them. A shortfall rules out every such division (§5.1). A sufficient total still leaves the allocation to check. That distribution matters to consent and negotiation; aggregate superiority cannot substitute for it.

Use a common valuation date and currency while allowing different justified discount or risk treatment for different claims. A shared date does not require one convenient rate for every recovery. Distinguish expected loss in the projected payment from the price of bearing its remaining risk, using FIN.5 to avoid double counting. If claims have different support, do not discount them all at the distressed corporation's historical WACC.

Test the assumptions that can reverse the preference: sale proceeds, operating improvement, time to agreement, interim-finance price, process cost and priority. Identify the threshold or condition whose resolution would change the route. A modest apparent gain that disappears with a short delay or ordinary cost overrun supports a conditional recommendation and timely contingency, not an assertion that restructuring is certainly better.

Find the shortfall against the participant’s alternative. Which change in terms can cover it after priorities and caps? An interest uplift, priority change or equity participation can compensate a participant only to the extent that the resulting payments or rights have value and the treatment can be agreed or imposed under the applicable procedure. Recalculate every affected recovery after the change. Do not promise the same remaining value to two creditor groups.

For a voluntary exchange, value what each party could recover without the deal. Try matching that value. Check whether the timing and risk of those payments fit each party’s stated terms. Ask the parties where authorized and needed. Use any stated negotiating limits. Where willingness is unknown, say which terms you are testing. Suppose one claim ranks ahead of the rest in a single pool and only its cap can change. Hold the proceeds, ranking and valuation terms fixed. For each possible pool size the senior payment is the smaller of that size and the proposed cap. For a finite set of scenarios, mark those sizes on the range of allowed caps. Between marks the same scenarios pay the full cap. Apply §4.4 there and at each mark to find which caps give the senior creditor the payment or value being tested. Raising the cap helps only in states with money left above the previous cap and reduces what is left for others there. Distribute the remainder in each state under the proposed terms. Mark where a junior claim starts receiving money or reaches its own cap. Value each creditor’s payments across states (§4.4) and find the caps on the senior claim that meet each creditor’s test. Check whether equality at each limit suffices. Use every interval cut out by the marks, including any ranges below the first and above the last. With fixed valuation weights and payments linear on that interval, solve each fixed value limit using the change in value per unit of cap. A constant value passes or fails that limit throughout the interval. Check the marks themselves and keep only allowed caps passing all the tests (§5.1). A cap works on these grounds only if it meets all the limits together. If none does, changing that cap alone cannot give everyone the recoveries under consideration. Try another distribution of risk or a different route. Rebuild the comparison if the terms also change operations, funding or the price of risk.



#### FIN.22:4.6 - Return an implementable proposal or a precise unresolved condition


State the proposed operating and claim changes, the financing needed to reach them, the affected participants and the consents or procedure on which they depend. Identify any immediate action the route needs and the date after which another route or specialist response is needed. Use FIN.16 to return the advice and FIN.15 for sufficient authorized financial actions.

Separate financial preference, feasibility, agreement and actual performance. A modeled route may be worth proposing without being agreed. A signed arrangement may still require operational execution. Continue monitoring cash and the few milestones that determine survival or recovery; return when those conditions change. Do not keep an earlier preferred route alive in the recommendation after its finance, agreement date or operating premise has failed.

### FIN.22:5 - Archetypal Grounding

A constructed debtor CFO asks whether to propose an extension giving a lender a better financial recovery. That lender is owed 100; no other claimant shares the net recoveries in this illustration. Exit yields 65 now. Restructuring yields an expected 80 after one year. Both figures are net of the applicable operating, tax, restructuring or exit costs and interim-finance repayment. All amounts share a currency and valuation date; a matching lender valuation rate of 10% is supplied.

| Route | Expected net lender payment | Present value |
| --- | ---: | ---: |
| Exit | 65 now | 65.00 |
| Extension | 80 in one year | 72.73 |
| Slower extension variant | 80 in three years | 60.11 |

The one-year extension supports a conditional proposal on these financial grounds. Moving the same 80 to year three reverses that preference. Neither comparison establishes actual lender consent or interim funding. If continuation needs money that no available arrangement supplies, exclude that route from the actionable set or state the specific funding condition.

With several creditors, repeat the payment treatment for their actual claims and priorities. Do not distribute these single-lender amounts pro rata by assumption; a different security interest or consent rule can change both recoveries and feasible routes.



#### FIN.22:5.1 - A larger total recovery can still leave a creditor worse off


Consider a separate constructed debtor with two old claims against one pool: a senior claim of 60, a junior claim of 40 and residual equity. The applicable exit treatment is stipulated: net sale proceeds of 70 are available now after every cost and other claim. Senior receives 60, junior 10 and equity zero.

A proposed turnaround followed by sale needs 10 immediately for the necessary transition work. A new lender offers 10 net, repayable as 11 in one year ahead of both old claims under a priority that all required parties would have to accept. The dated operating plan is otherwise funded throughout the year. At year end, realizable proceeds after ordinary operating payments and tax but before final process costs and the interim claim are 120 or 80, each with supported probability one half. Final process cost is 8 in either state. These proceeds include the benefits of the initial transition spending; that spending is funded by the 10 advance and is not deducted a second time at sale.

After process cost and interim repayment, the pool for old claims is 101 in the high state and 61 in the low state. Applying the original priority gives:

| Outcome | Net pool for old claims | Senior payment | Junior payment | Equity payment |
| --- | ---: | ---: | ---: | ---: |
| High | 101 | 60 | 40 | 1 |
| Low | 61 | 60 | 1 | 0 |
| Probability-weighted payment | 81 | 60 | 20.50 | 0.50 |

For this illustration only, all expected recovery streams have a qualified 5% one-year valuation rate, including a stipulated zero premium for their remaining risk. Their total present value is 81/1.05 = 77.14, exceeding the immediate exit's 70. But the senior creditor's present value is 60/1.05 = 57.14, below its exit recovery 60. Junior receives value 19.52 and equity 0.48. The higher total does not establish senior consent.

Allocating the average pool 81 as if certain would give senior 60, junior 21 and equity zero. That loses the actual high-state residual and overstates junior expected payment by 0.50. The order of calculation therefore changes a participant's result.

Matching 60 today requires 63 in a year on average. With at most 61 available in the low state and equal weights, the high state must supply at least `2 × 63 − 61 = 65`. Try a senior claim of 65 with priority unchanged. It receives 65 in the high state and all 61 in the low state, with expected payment 63 and present value 60. Junior receives 36 or zero, with expected payment 18 and value 17.14; equity receives zero. The senior now matches its financial exit value on these grounds, and junior remains above 10. This describes a possible allocation for negotiation, not a right to compel agreement. Different claim-specific risk prices or participation interests can change that judgement.

How far could the senior claim rise on those same terms? At any cap of 65 or more, junior receives nothing in the low state. To match 10 today, junior needs 10.50 on average in a year, hence at least 21 in the high state. That leaves at most 101 − 21 = 80 for senior. From 65 through 80 both creditors at least match exit value. The owners receive zero, as on exit. This gives negotiators a range to discuss. Throughout that range the junior creditor gets nothing in the low state. Would that creditor accept this risk, and on what terms? Check the parties’ other terms as well.

If the only obtainable interim offer instead requires repayment 20 for the same advance of 10, the pool for old claims falls to 92 or 52. Its expected present value becomes 72/1.05 = 68.57, below the exit's 70. On these common valuation terms no division of that pool can preserve both creditors’ exit values. The operating improvement has not changed, but the higher repayment reverses the preference for the old claimants taken together. If the question includes the interim lender, include the lender’s initial advance and final receipt on the applicable valuation basis. A payment between the included parties redistributes value; the same payment is an outflow in the old claimants’ account. If no one supplies the initial 10 at all, the continuation route fails earlier, regardless of its modeled year-end value.



#### FIN.22:5.2 - Recover value from a continuing business and new instruments


In a separate constructed proposal, the old creditor's allowed claim is 100. The feasible liquidation alternative pays it 60 now, net of all relevant costs and other claims. A continuation plan requires 20 immediately for implementation. A new lender offers 20 net on specified terms, with a claim paying 22 in one year and valued at 20 on the common comparison date. The proposed treatment ranks this claim ahead of the replacement note described below. The dated plan covers the other operating and financing needs; acceptance of the proposed claim treatment remains required.

FIN.7 supplies a supportable operating value of 120 for the subsequent cash flows of the implemented plan, before payments to financing claims. The upfront 20 is paid from the advance and is outside those subsequent flows; no surplus advance remains as cash to add to the value. The new-money debt is deducted once when deriving the interests available under the plan. There are no other prior claims, excess assets or omitted implementation costs.

The proposal extinguishes the old claim of 100 in exchange for a new note promising 40 in two years and 50% of the ordinary equity. On compatible FIN.5 and FIN.7 valuation grounds, the note is worth 32, reflecting its timing, priority and risk. The note's face amount is not its present value. All ordinary shares have identical proportionate economic rights, and there is no separate control adjustment in this case.

Deduct the values of the two debt claims to obtain common equity: 120 − 20 − 32 = 68. The old creditor receives the note worth 32 plus half the equity, worth 34, for a recovery value of 66. The other half is worth 34 to the remaining owners. The new lender's 20, the creditor's 66 and those owners' 34 sum to 120. The old face claim of 100 has been replaced; it is not another deduction alongside the new instruments.

Compared with liquidation at 60, the creditor gains value 6 on the stated grounds. The 66 is a valuation of its promised note and ownership, not cash available to meet an immediate payment. Trading or financing against those interests would need its own attainable terms. Neither the continuing business value of 120 nor the exchanged face amount of 100 is the creditor's receipt.

With the same supported debt values, the creditor's recovery is 32 + 0.50 × (V − 20 − 32), where V is the continuing operating value. It matches 60 at V = 108. This identifies the conditional valuation threshold; if a revised operating outlook also changes debt risk or terms, revalue those claims before using it. A favorable value comparison supports a proposal; obtaining the required agreements and completing the funded plan remain separate actions.

### FIN.22:6 - Bias-Annotation

Debtors, secured creditors, unsecured creditors and owners can value timing and outcomes differently. Recovery estimates can be strategically optimistic or pessimistic. A selected discount rate does not remove uncertainty about realizable proceeds.

### FIN.22:7 - Conformance Checklist

For each route, trace the recovery of the claimant or group in question to the dated net proceeds and their allocation in each scenario (§4.4). Are operating viability, process costs and interim-finance repayment included? For a proposed concession, which terms meet all the financial limits together? Which limits come from the parties and which did we assume from the alternatives? Are claim treatment and required consents grounded in the actual route? Is the feasible set distinct from financially attractive but unsupported proposals?

### FIN.22:8 - Common Anti-Patterns and How to Avoid Them

Comparing face amounts can reverse a preference once timing and risk enter the valuation. Apply the actual priority and caps to the net proceeds in each scenario before averaging recoveries. A claimant can lose even when the group gains. Include the cost, repayment and rank of interim funding in each route.

### FIN.22:9 - Consequences

The corporation receives a financial comparison, a restructuring proposal or the reason a route cannot be relied on. The comparison can support negotiation. The treatment of claims follows the applicable agreement or authorized procedure. What each claimant recovers depends on its rights, the proceeds realized, costs and timing.

### FIN.22:10 - Architectural Rationale

Distress changes both the feasible choices and the treatment of claims. The method connects operating value, interim cash and claimant recoveries so that a higher aggregate number cannot hide an unfinanceable plan.

### FIN.22:11 - SoTA-Echoing

The [World Bank's 2022 workout toolkit][WB-WORKOUT], §§2.6–2.9 on financial models, the plan, ranking and interim financing, supplies the distinction between a viable proposal and an agreed, financed route. FIN.22 develops route cash and scenario-specific recovery allocation before common-date comparison. A creditor paid first can lose from delay even when the total rises. Solving back from the alternatives available to each creditor gives limits on a concession. This takes more work than valuing a given offer and matters when the offer itself remains to be designed. For a single lender comparing fixed offers, the direct comparison may suffice. The toolkit does not establish current jurisdictional priority or consent rules; changed rights, process timing, operating viability or interim-finance terms require a new comparison.

### FIN.22:12 - Relations

FIN.2 establishes cash urgency, FIN.7 supports route-specific values, FIN.10–FIN.12 supply financing and covenant facts, and FIN.16 returns conditional advice. Use [FDM][FDM] to identify the parties, positions and conditional events in the financial model. If rights are disputed, compare routes conditionally. Before relying on enforceability, establish the applicable treatment on adequate legal grounds. Obtain a decision from the competent authority where the operative process requires it. The responsible parties use the applicable restructuring and legal methods to negotiate or conduct a proceeding.

### FIN.22:End

## FIN.23 - Construct Financing Arrangements Across Group Entities

**Type:** Method

**Status:** Stable

### FIN.23:0 - Use this when

A funding choice involves more than one group entity. One member may need funds while another can lend, guarantee payment or offer security. Can the existing or proposed arrangement put the money where it is needed, with the right claims and support? What, if anything, needs to change? Typical situations include funding a new subsidiary, integrating an acquired business's financing, using temporary surplus elsewhere in the group, or keeping one activity's financing exposure within a chosen boundary. The result is a financial arrangement with its terms, participant consequences and transition conditions.

Use FIN.2 directly when an adequate transfer arrangement already supplies the required money. Use FDM.2 for an unresolved account of the present entities or support, and FIN.19 when the difficulty is how the participants coordinate financial work. A consolidated reporting exercise alone does not require a new funding structure.

### FIN.23:1 - Problem frame

The object is the financial arrangement among specified existing or proposed entities and external providers: where capital enters, which entity owns each financial claim, which entity owes service, and which routes or conditional obligations connect them. Its financial result can be a proposal before incorporation, consent or execution. Legal entity formation, tax treatment and legally effective protection require their own applicable professional results.

An ownership chart supplies only some of these relations. A parent can own a subsidiary without receiving its cash before the parent's debt falls due. An operating subsidiary can owe an external lender while another subsidiary guarantees the same debt. A treasury centre can execute payments without owning the money or being its obligor. Preserve those distinctions in the design.

### FIN.23:2 - Problem

Group totals can show ample cash and acceptable leverage while particular entities cannot pay. A cheaper funding source may create an unavailable transfer, shift loss to a minority owner or expose several activities to one failure. Choosing each loan separately can pledge the same support twice. Changing the organizational chart does not resolve these financial relations.

### FIN.23:3 - Forces

Pooling can reduce external borrowing while consuming a member's liquidity and exposing it to other members' losses. Local funding can preserve access and autonomy while duplicating costs. Guarantees can improve access while concentrating contingent obligations. Tax, creditor rights, minority interests, currency and settlement conditions can constrain a financially attractive design. The arrangement must remain workable through transition as well as in its intended final state.

### FIN.23:4 - Solution

Construct the entities' financial paths, propose different ways of connecting them, and compare the resulting service, risks and participant consequences. Start at the unresolved relation; an adequate part of the present arrangement can remain in place.

#### FIN.23:4.1 - Derive the needs and contributions before choosing a centre

Identify the activity to be funded and the entities whose receipts, assets, payments or usable surplus matter to the decision. Use FDM.2 if identity, grouping or support is disputed. To design funding for several participants, establish each affected payer’s dated needs, resources and reserve through FIN.2, then follow transfers and external flows into the group account. To decide whether one proposed arrangement can cover a given payment, an applicable bound may already settle that question.

Separate a temporary mismatch, recurrent seasonal use and capital needed without a supported repayment date. For a proposed internal loan, identify what will enable the borrower to repay and the lender's next need for its money. A continually renewed deficit may need a term commitment or equity rather than a promise of overnight repayment. Determine who can absorb the corresponding loss and whose consent matters. Include minority owners and existing creditors when their claims or protection change.

Recover the constraints on the proposed financial moves: existing debt, security, distributions, guarantees, transfer timing and currency conversion. Obtain a specific institutional answer when it changes the construction, such as whether this subsidiary may lend this amount on these terms while maintaining its obligations. Apply the answer to the entities, amount and terms it covers. A generic statement that group transfers are permitted cannot establish every proposed route.

#### FIN.23:4.2 - Form materially different financing arrangements

Work back from the required money and risk-bearing capacity. Compare arrangements that change where external claims and internal commitments sit:

- An operating entity raises funds directly, with its own service and security. Group coordination can remain common even when the debt is local.
- A parent or a financing entity raises funds and provides internal loans or equity. Specify how it obtains the cash needed to service its external claim; ownership alone supplies no timely receipt.
- A member lends an available surplus to another member, directly or through a treasury entity. Set amount, period, pricing, availability and repayment from the parties’ funding and liquidity needs.
- A group member guarantees a specified obligation or provides another bounded support commitment while the borrower raises the money. Identify the support beneficiary, trigger, limit and performance time.
- An arrangement pools temporary cash or offsets eligible payment needs. Identify whose accounts and claims change and which service the bank or treasury provider supplies.

These can be combined. Use FIN.10 to develop any missing financial terms. State which commitments are already in force and whose agreement a proposal still needs. An entity created for funding or a particular project can be a proposal when its real contribution justifies its formation and continuing cost. Moving assets, contracts or employees to it introduces additional transactions and operating consequences. Merely forming it does not establish separate loss exposure or access to capital.

For each proposal, trace what each party supplies, what claim or right arises, how any service reaches the party entitled to it and what happens on failure. A borrower that passes money on to an operating entity still needs a route for service back to its lender. Identify equity separately from a repayable internal loan. A diagram may help, but each arrow must mean a specified payment, claim, ownership or support relation. An arrow labelled “group support” is incomplete if the arrangement depends on its timing or extent.

#### FIN.23:4.3 - Design the internal terms and the allocation of benefit and loss

Apply FIN.10 to the actual participants. For the internal lender, compare lending with retaining the cash or placing it externally on attainable terms. For the borrower, compare the internal loan with feasible external funding or a changed operating plan. Include required liquidity, expected loss and costs, not just interest. The internal price allocates benefit between members; an internal interest payment does not by itself increase the whole group's external resources. Tax and other real effects can prevent cancellation and need their own supported treatment.

An internal loan needs a supportable amount, service dates, currency, rank, terms for early repayment or recall, and consequences if repayment fails. If the lender needs withdrawal on demand while the borrower can repay only after a long investment, identify the party and committed capacity carrying that mismatch. Compare a smaller loan, a longer commitment, external backup or equity participation. A transfer described as a loan but lacking a credible repayment route reopens the form and amount, as well as any required accounting or tax classification.

A guarantee needs a separate account of the guarantor. Calculate when it could have to pay while meeting its own obligations; follow any reimbursement claim and avoid counting its recovery twice. A guarantee payable after default may help the lender but fail to provide the borrower's earlier payroll cash. Correlated deterioration can make both borrower and guarantor weak at the same time. An assessed fee or an owner instruction supplies no missing capacity. Compare a limited amount, different trigger, funded reserve or direct capital contribution when those alter the failing condition.

What does the explicit guarantee add for the borrower? Seek terms for the same member with and without that undertaking. A lender may already expect support because the borrower belongs to the group. If that expectation already lowers the rate, only the further reduction is an interest saving from the guarantee. Compare fees and other changes on the same amount and dates. If only the guarantee makes the amount available, compare what the borrower could do with the funding otherwise obtainable. Keep expected help distinct from a right to call for payment.

For cash pooling, distinguish a service that transfers balances and creates internal positions from a bank service that calculates interest across accounts without transferring their balances. Determine the draw, set-off, guarantee, membership and exit terms that apply. Derive the requests members may make alone and together, and identify who can direct the money and by when. Work back from each permitted combination of withdrawals. Where must cash already be when the request becomes known? For requests treasury cannot yet tell apart, find a placement that can serve whichever becomes due after notice. An adequate total can leave the money in the wrong account. Use FIN.9 §4.3 to test the funding sequence. Section 5.1 of that method shows how the transfer cutoff changes the amount needed.

Compare the member’s need at each date with the amounts others can still leave in the pool then. Follow the proposed repayments to a source of cash. If a gap remains, identify who could commit funds for that amount and period. Check what is already secured and show what still needs agreement. If arranging the funding is your task, obtain the commitments within your authority. On entry or exit, establish when transfers start or stop, when members must settle outstanding balances and which limits or guarantees survive. Check the departing entity’s separate funding and repeat the draw test for the remaining members without any support they lose. Who would now gain from detecting a local shortage early? Who bears the cost of a forecast error? Who spends the time checking? If help from the pool could remove the reason to check, revisit the information treasury can count on before setting transfer limits (FIN.Reference §11, FIN.19 and FIN.20).

When related-party pricing or tax treatment matters, obtain the applicable treatment for the specified transactions and functions. A financially acceptable division of savings is not by itself an arm's-length or tax conclusion. Equally, a tax-acceptable price does not establish service capacity or a worthwhile financial arrangement.

#### FIN.23:4.4 - Follow ordinary cash and failure through the whole arrangement

When the decision depends on both entity and group consequences, connect the two views. For each affected entity, carry the cash, claims and contingent support that can affect its position at the required dates. A bound on cash available to the payer can settle a specific payment question before full reconciliation. When you need to reconstruct an internal transfer, match both sides (FDM.5 §4.3). For consolidated reporting, apply the relevant elimination rules (FDM.2 §4.4). For the group’s usable cash, count the outflow when the sender loses access and the inflow when the recipient gains it. They cancel in the total only to the extent both enter it on the same basis. Who can use the funds in the meantime? Include any separate credit, external service, costs, taxes and other economic consequences where they arise. The two views answer different questions and must reconcile. An internal debt eliminated in consolidation still has to be serviced or validly changed between the entities.

Test where a loss or delay stops and where it propagates. Follow restrictions on upstream cash, access to pledged assets, guarantees, cross-default or acceleration terms and loss of common bank capacity only as their actual agreements provide. A lender to the parent may depend on value reaching it after subsidiary creditors have been satisfied; direct lending or a guarantee can create a different claim. While rank or enforceability is unsettled, you can calculate recoveries under the competing assumptions. To rely on one as legally applicable, establish which claims and priorities are enforceable. The label “ring-fenced” is insufficient when another commitment reconnects the exposures.

Stress causes shared by several members as well as a local failure: the same customer, currency movement, collateral decline or bank withdrawal can damage more than one route. A backstop should be available in the state where it is needed. Do not both lend a subsidiary's entire surplus and count that same money as available to meet its guarantee. Compare the group gain with effects on each materially affected participant. A design can lower group cost yet require changed terms or consent because it worsens one entity's position.

#### FIN.23:4.5 - Construct the transition and the usable continuation

Determine the order of the changes needed for transition, including commitments and consents, any entity or account establishment, security releases, new funding, internal transfers and repayment of old claims. Include fees, temporary double funding, trapped balances and the service needed during transition. Use FIN.10:4.1.3 when conditions must close together. A sound final structure can remain unreachable if the old lender must be paid before new money can become available.

Return the proposed arrangement, its reason, participant consequences, a transition plan and any outstanding funding or other conditions. Identify any next action already authorized and any conditions still open. The parties can use FIN.15 for the selected transactions and FIN.19 when their allocation or execution arrangements need to change. A new loan does not automatically require a new department, and centralized payment work does not automatically require centralized borrowing.

Reopen the affected relation when activity, ownership, a member's cash horizon, restrictions or provider access changes. FIN.17 updates the accounts and FIN.11 reconsiders a materially changed financing policy. Retain unaffected contracts and valid forecasts. Stop design when an adequate existing arrangement or one supported proposal answers the receiving decision; additional structural complexity requires a financial gain that justifies its cost.

### FIN.23:5 - Archetypal Grounding

Consider two wholly owned subsidiaries, A and B. A has cash 90, must pay 40 for operations now and retain 20, leaving 30 potentially available. B has cash 10, must pay 70 for an investment now and retain 10, so it needs 70 of finance. B's supported day-90 operating receipt is 100. There are no other cash flows, taxes or fees in this case. Assume the applicable rules permit the internal loan and the necessary consents have been obtained. Its worthwhile amount and price depend on the two subsidiaries’ alternatives.

The available external comparison is a B loan of 70 requiring 77 on day 90, while A can place its 30 externally and obtain 30.60 on that date. The proposal is to lend A's 30 to B and borrow only 40 externally on terms requiring 44. Let internal interest be i. A requires at least the 0.60 available from its placement on the stipulated comparable risk and liquidity grounds. B's total service is 30 + i + 44 = 74 + i, against 77 externally, so its upper bound is i = 3. The range 0.60 through 3 permits a financial division of the gain. Selecting i = 1.50 gives A more than its comparison and leaves B better off. If risk or liquidity is not comparable, re-estimate that bound before choosing the price; the interval supplies no tax-pricing conclusion.

At initial funding, A pays operations 40 and lends 30, retaining 20. B receives 30 internally and 40 externally, pays 70 and retains 10. On day 90, B has 110, repays 31.50 internally and 44 externally, and retains 34.50; A has 51.50. Under the separate external arrangements, B retains 33 and A 50.60. The combined gain is 2.40: external interest avoided is 3, less the 0.60 placement return forgone. Internal interest 1.50 divides the result without becoming another external cost.

This construction obtains proposed transactions and a mutually acceptable financial range from the two entities' needs and alternatives. It still requires the actual loan terms, lender availability and execution. If the external 40 can be drawn only after A's money arrives, place that transfer and the bank's conditions before B commits to the investment. A promised day-end total cannot support an earlier irrevocable payment.

Change one premise: A must be able to make an additional payment of 25 on day 30 while preserving reserve 20. Its internal lending capacity without another source is now 90 − 40 − 25 − 20 = 5. Making the 30 loan callable does not repair the combination: B has already invested and cannot return 25 then. Compare lending at most 5 with more external funding at B, obtaining a committed backup of 25 for A with its later service, or changing the investment timing. Reprice and recalculate the selected alternative. The group still has the same opening cash and ownership, but the appropriate financial connections have changed.

#### FIN.23:5.1 - Change the location of a claim, not merely a reported ratio

In a separate simplified recovery case, parent P owns all of subsidiary S. S has assets realizing 80 and existing external claims of 60; P has no other asset and owes 30 externally. The stipulated ranking pays S's creditors before distributing the residual to P, with no taxes or process costs. S's creditors receive 60, P receives 20, and P's creditor recovers only 20 of its 30. Group assets of 80 and debt of 90 do not tell that creditor's answer.

For comparison, suppose the new 30 had instead been borrowed directly by S and ranked equally with the existing 60 against that same 80. The stipulated pro-rata recovery would be 30/90 × 80 = 26.67 for the new lender and 53.33 for the existing creditors. Location and rank have changed the distribution. The existing creditors' worse recovery is a reason to inspect their restrictions and required consent, not an available free benefit to P. A guarantee or security package would require its own claim and recovery construction.

#### FIN.23:5.2 - Distinguish seasonal pooling from permanent capital

Several trading entities have offsetting collection and purchasing cycles. A pool with specified transfer and draw terms can use temporary surpluses against temporary needs, retaining the member limits, external backup and local reserves. Compare its external financing and operating cost with separate arrangements through the dates on which members need their money back.

Now one member begins a development programme that remains in deficit beyond every other member's surplus period. Repeated overnight entries do not create a repayment source. Isolate that enduring amount from the seasonal pool and compare a term loan backed by an appropriate capital provider, equity, staged development or a smaller programme. The seasonal service can continue for the remaining fluctuation. This change in the financial mechanism selects a different construction while preserving the useful part of the pool.

### FIN.23:6 - Bias-Annotation

A group perspective can conceal a member's loss, minority participation or local inability to pay. A central treasury perspective can understate the information and work needed locally. Familiar tax locations or bank products can bias the design before its financial purpose is understood. Treat provider claims as claims about that provider's service, and establish the conditions that affect use.

### FIN.23:7 - Conformance Checklist

Does the evidence settle the recipient’s question about the proposed arrangement? An established shortfall at a required date can settle its rejection. For a design that promises funding across the group, trace the payers’ positions, internal claims and support, total external consequences and each affected party’s alternatives. Show how those responsible can meet every permitted combination of requests with the information, authority and funds available when they must act (§4.3). Check failure of an upstream receipt and the transition itself. Where performance depends on what participants actually know or can do, check the evidence from their work. Are proposal, consent, commitment and settlement supported at the strength claimed?

A worked calculation establishes consequences under its premises. Reliance on a real arrangement additionally needs its current institutional, counterparty and execution facts; it does not require proof that every forecast will occur.

### FIN.23:8 - Common Anti-Patterns and How to Avoid Them

Treating consolidated cash as every entity's money omits the transfer; use the entity paths. Lending all surplus and counting it again as guarantee capacity promises one resource twice; test the joint state. For a proposed internal loan, test amount, price and form together against what the borrower can repay and what the lender can still use when needed. Calling temporary sweeps permanent finance conceals withdrawal risk; separate the horizons. Moving all borrowing to a parent without a service route creates a new cash problem; follow receipts to that obligor.

### FIN.23:9 - Consequences

A proposal specifies who would fund whom, in what amounts, on what terms and how the parties could move to that arrangement. The comparison can also support keeping local financing. It exposes where group benefit comes from, who receives that benefit or bears a loss, and any conditions that still prevent use. Its cost is the work of resolving the consequential entity, contractual and operational details. A simple internal loan can be sufficient; a group-wide redesign is not the default result.

### FIN.23:10 - Architectural Rationale

Claims and payment capacity attach to participants, while ownership, reporting and operating groupings can cross those participants differently. Constructing the financial connections therefore requires more than aggregating balances or selecting a total debt ratio. The same treasury service can administer several financing structures. FIN.23 retains FIN.10's instrument construction and FIN.11's policy evaluation to determine how terms and policy fit across the entities involved.

### FIN.23:11 - SoTA-Echoing

Steve Baseby (ACT, see FIN.Sources §2) compares borrowing by a parent with borrowing by its subsidiaries. He explains how debt location and guarantees affect creditors’ access to assets. To judge borrowing costs and the ease of moving funds, check the terms available to the group in question. The [OECD 2022 guidance, Chapter X][OECD-FIN] supplies a comparison of parties, transactions and effects for internal finance, cash pools and guarantees; its tax purpose and jurisdictional application remain distinct from the financial design here. Paragraphs 10.159–10.160 distinguish the effect of an explicit guarantee from support already expected. FIN.23 uses each party’s alternative to bound the terms of a transfer and its dated cash needs to bound the amount. Readers can trace both bounds in §5. The figures are constructed here.

[ACT's discussion with Andy Chaplin of Barclays][ACT-TRANSFORM] connects entities, flows, local work and the scale of change. FIN.23 retains the need to compare the whole arrangement while distinguishing its financing relations from FIN.19's organization of work. Current contracts, law, market access and the participants' own financial needs can change the preferred construction.

### FIN.23:12 - Relations

FDM.2 and FDM.3 supply parties, support and conditional claims when unresolved. FIN.2 supplies entity payment paths; FIN.10 constructs financing terms; FIN.11 evaluates policy; FIN.12 identifies contractual constraints; FIN.13 and FIN.14 assess exposure and protection. FIN.21 addresses a distribution and FIN.22 a broader recovery. For authorized execution and a current account of the transactions, use FIN.15 and FIN.17 as needed. FIN.19 and FIN.20 address work organization and continued practice. ECO.3 through ECO.5 remain external suppliers for exchange, dependent commitments and incentives. Appropriate legal, tax, accounting and entity-formation results remain external where the proposed arrangement needs them.

### FIN.23:End

# Part D - Exposure and treasury action

## FIN.13 - Identify and Measure Financial Exposures

**Type:** Method

**Status:** Stable

### FIN.13:0 - Use this when

A change in rates, exchange prices, commodity prices, payment behavior or funding access could affect the corporation. Trace the exposure to actual claims and operations, then measure the consequence in question. A reported notional amount alone does not identify the risk.

Use a sufficient existing exposure account when its outcome, entity, dates and conditions fit the question. Rebuild the affected part when those grounds change. For a familiar exposure with adequate inputs, the six steps in §4 can suffice for a new calculation. The following subsections explain how to construct or adapt it.

### FIN.13:1 - Problem frame

The object is the sensitivity of specified corporate value, cash or claims to financial changes over a chosen horizon. Transaction, operating, valuation, counterparty and liquidity effects may coexist, but their measurements answer different questions.

### FIN.13:2 - Problem

Netting different entities or payment dates can hide a funding requirement. A large notional can have a small sensitivity, while an option or collateral requirement can create a large nonlinear or liquidity consequence.

### FIN.13:3 - Forces

Make material risks visible without measuring everything in one generic score. Use simple sensitivities where adequate and more detailed scenarios where timing, correlation or nonlinearity can change the answer.

### FIN.13:4 - Solution

1. Name the exposed corporation, position or activity, relevant horizon and outcome of concern: cash needed, earnings variation, value loss or inability to perform. Use [FDM][FDM] for unresolved positions and FIN.4 for the required projection.
2. Trace rate resets, currency receipts and payments, commodity-linked operating cash, customer and counterparty payments, collateral and funding commitments. Distinguish a contractual amount from expected collection and from settled cash.
3. Group or offset exposures only where the question and the applicable terms allow it. Economic offset does not establish legal netting or intraday payment capacity; retain entity, currency and date differences that affect use.
4. Apply suitable measures. For a fixed foreign-currency net receipt, multiply the amount by the change in home units per foreign unit. For the inverse quote, divide at each date and compare. For rate-sensitive cash, use the actual reset, notional and accrual conventions. For nonlinear instruments, revalue material scenarios rather than extrapolate one small-change sensitivity.
5. Examine concentrations and combined adverse conditions. Include common causes of collection delays, market moves, collateral calls and loss of funding. If a statistical loss measure is used, state its outcome, horizon, probability model and limitations; a percentile or expected loss need not equal the maximum possible loss.
6. Report the exposures and scenarios relevant to the question, the protection in place and what remains uncertain. Use FIN.14 to compare protection, FIN.2 to assess resulting cash needs, or FIN.15 for an execution exception.



#### FIN.13:4.1 - Which consequence are you measuring, and against what baseline?


**Which consequence of a financial change do you need to measure?** Start there even when no decision is due. An exposure is a relation between a financial change and a consequence for the corporation. For a decision, start with a consequence that could affect the choice or its grounds. Identify the outcome of concern, such as the need for funds before a payment, the change in an operating margin or the value of a claim. The same contracts can enter several of these calculations.

Set the paying or owning entity, the horizon and the outcome before aggregating. For a cash question, retain currency, account access and actual payment order. For an earnings question, obtain the applicable recognition and translation treatment. A movement in reported earnings need not be a payment. For a value question, FIN.5 and FIN.7 supply compatible pricing and claim boundaries. Check separately what can change the amount or date the issuer must pay.

Specify the baseline. A loss against a budget measures a shortfall. A loss against another course of action requires the outcome attainable on that course (FIN.1). A fall from today’s value uses a third baseline. Name the comparison the question requires before interpreting the size of a loss (§5.1).

Use an adequate supplied exposure account directly when its position, outcome, horizon and assumptions fit. Reconstruct it when a changed term, operating premise or receiving question defeats that fit. The method does not require a statistical model for every known payment or a complete risk inventory before answering one material funding question.



#### FIN.13:4.2 - Build the exposure from positions and operating causes


Begin with the positions and operating plan that generate the outcome. [FDM.1 through FDM.3][FDM] recover who holds each claim or obligation, which entity can use a resource, and how actual terms turn events into changed amounts or duties. FIN.4 supplies the projected flows and balances. Retain the part of those accounts needed to explain the present consequence.

For a foreign receipt, recover the currency of the obligation, its amount or the rule that sets it, due date, plausible collection dates and evidence for expected collection. Establish transaction exposure from the invoicing terms, operating exposure from the response of prices, costs and quantities, and reporting exposure from translation rules. Establish remittability separately (§5.1).

For interest, follow outstanding principal, reset dates, reference definitions, spread changes, floors, caps and accrual conventions. A shock after a coupon has already been fixed can affect later coupons without changing that first payment. For commodity-linked activity, follow physical quantities, the price reference, local basis or quality adjustment, contractual pass-through and the date on which the price becomes fixed. Include the operating response where price changes alter demand, sourcing or output. A price sensitivity holding quantity constant answers a narrower question than a forecast allowing those responses.

Trace how performance and nonperformance affect timing, recovery and the protection available in the same circumstances. Take a case where the corporation depends on prompt payment. Trace the same shock through the counterparty’s sources of funds or obtain an assessment that does so. If its ability to pay then remains uncertain, include the possible shortfall. Check how collateral values affect drawable finance. For each offset relying on several parties, establish their joint performance in the circumstances where the plan counts on it. To guarantee the payment, cover every required case, including any shortfall that needs another source.

A compact working account can therefore identify, for each material contribution, its party and position, amount-setting factors, performance conditions, relevant dates, outcome affected and existing protection. That is enough when it permits reconstruction of the calculation. When an input is disputed, return to the actual source account or specialist contribution rather than hide the uncertainty in a general risk allowance.



#### FIN.13:4.3 - Measure a change on stated grounds


Let Q be the amount to be received in foreign currency and S the number of home currency units per foreign currency unit. The home amount is Q × S. Holding Q fixed, the change is Q × (S1 − S0). Reverse the direction for a net payment. Write the quotation convention next to the calculation: using foreign units per home unit would require division and changes the numerical sensitivity. Distinguish a valuation translation rate from the executable buying or selling price, spread and charges needed for an actual conversion.

When the foreign currency amount also changes, the difference in home currency is Q1 × S1 − Q0 × S0. One exact explanation of that difference is Q0 × (S1 − S0) + S0 × (Q1 − Q0) + (Q1 − Q0) × (S1 − S0). The last term is the interaction (§5.1). Omitting it can matter for a large combined move. Establish the grounds for the scenario and its probability separately. For receipts from sales, use the foreign price and the number of units sold to find Q, allowing for the actual terms of collection. Both price and quantity can change.

For a simple floating payment with principal N, annual rate r and applicable year fraction a, interest is N × r × a. Apply a rate change only to the outstanding principal and periods whose rate can reset (§5.3). If the reference is averaged or compounded, if principal amortizes, or if a floor binds, use that payment rule rather than multiply all debt by one annual shock. Net interest sensitivity can be calculated with similarly exposed deposits, but the cash uses and access constraints of those deposits still matter.

For market value, a sensitivity such as duration or an option's delta describes a local response under its stated model and units. Use the applicable valuation guidance in FIN.5, FIN.7 and FIN.8 when a new value is needed. A first-order estimate is useful for screening small changes; it can fail near an exercise threshold, over a large move or when several factors change together. Revalue the position under those scenarios. The market value of a guarantee is also different from the amount the guarantor may have to pay in a specified event.

Make the direction and units legible before presenting a total. A one-percentage-point rate rise is 0.01 in the interest formula. A sensitivity quoted per basis point uses 0.0001. A home-currency value change and an amount of foreign currency to deliver cannot be added until the receiving measure and conversion basis make that addition meaningful.



#### FIN.13:4.4 - Choose the source of an uncertain response


A payment rule can determine how a known amount changes with a rate. An operating account can calculate the cash consequence of specified prices, quantities and collection dates. When the missing input is how customers, competitors or suppliers will respond, first decide what could support that estimate. FIN.4 and MA.5 propagate an operating response through the account; their arithmetic does not establish the response itself.

A company estimate uses observations from its own business. Match the measured outcome, currency and horizon to the question (§5.2). Define the factor change, quotation and units, observation frequency and any delay between the factor and the cash response. Recover the business mix, prices, volumes and protection in force during those observations. A model fitted to net cash after an existing hedge cannot be treated as an unhedged response and then have that same hedge deducted again.

For a linear estimate, read the coefficient as the change in the modeled outcome per unit of factor change, holding the other modeled contributions fixed. A fitted association alone does not establish the effect of deliberately changing prices, suppliers or protection. Identify other changes that could account for the association and the operating mechanism that makes its use plausible. Did this factor ever move separately from the others? If two changes always matched in the units used, adding to one coefficient and subtracting the same amount from the other preserves every fitted cash figure. It changes the forecast when the factors part company. The two fits still agree for a joint move of the earlier kind. Even a long record with little separate variation may tell us little about the individual exposure. Select the simplest estimation that can answer the receiving question, obtaining the needed statistical contribution when its support is beyond the available preparation.

Assess errors as well as the fitted coefficient. Examine the differences between observed and predicted outcomes across time, factor values and relevant business changes; a high fit statistic alone can hide a systematic miss. Serial dependence, a changed regime or a few influential observations can make ordinary uncertainty estimates misleading. Compare later observations not used for fitting where the available history permits it, with information restricted to what would have been available at the prediction date. Retain both uncertainty about the response and unexplained outcome variation when the assessment calls for a range of future cash flows. An imprecise estimated effect is not evidence of zero exposure.

A sector or comparable-business estimate can supply information that the corporation's own history lacks. Establish the match before transfer: outcome, horizon, factor definition, products, geography, pricing behavior, funding and existing protection. Build current business contributions in compatible units; value weights do not automatically aggregate cash sensitivities. A larger sector sample can still give a poor estimate for a particular corporation. Reconcile competing company and sector estimates through the differences that could change the estimate, its justification or the action rather than average them solely because both are available.

When neither estimate supports the intended reliance, retain conditional operating scenarios with explicit response assumptions. Vary the uncertain input to show how the estimate changes and locate any threshold that matters to the finding or decision (§5.2). Avoid labeling the scenario range a confidence interval or attaching unsupported probabilities. Name the missing response, the terms and period for which it matters. Further estimation may add little if the alternatives all support every required conclusion and the grounds for any action. If they call for different actions, FIN.14 compares the attainable responses on those unresolved grounds. Known contractual contributions remain usable while that narrower uncertainty is investigated.



#### FIN.13:4.5 - Distinguish an economic offset from a usable payment


Combine contributions on the same outcome and scenario before deciding how much remains exposed. For any proposed cash offset, identify who receives the money and who must pay. Can the payer obtain the required currency and amount before the actual cutoff? Apply transfer restrictions, taxes and settlement lags. Use FDM.2 for the entity boundary and FIN.2 for the dates (§5).

Keep gross legs when a supplier, bank or settlement system still requires them. Contractual net settlement can change the required payment, but only for the covered parties, currencies, dates and obligations under an effective arrangement. Include a cash receipt from protection only from the time the payer can use it.

Examine protection already in place before recommending more. Map each hedge to the exposure it is intended to change, including quantity and date. Where several analyses use the same cash, require a feasible allocation of each receipt among all its proposed uses. To calculate the unprotected position, apply the offsets that are available for this outcome, entity and date.

Keep counterparty exposure separate from the market sensitivity being hedged. The cost of replacing a favorable unsettled trade, the principal at risk after an irrevocable payment, and the cash needed when a promised receipt is late answer different questions. Their durations and possible losses need not equal the derivative's notional or current value. FIN.15 examines the actual settlement route; its conditions can therefore change this exposure account.



#### FIN.13:4.6 - Build combined scenarios and use probabilities only for the claim they support


Select scenarios from the ways the corporation's outcome can change. Begin with individual drivers where they clarify the mechanism, then combine changes that can interact: rates and debt resets, exchange rates and collection, commodity prices and quantities, collateral values and drawable finance. Recalculate the account under each combination. Do not sum separately calculated “worst losses” as if their assumptions necessarily coexist, or rely on historical diversification after the scenario removes its operating cause.

A scenario is a conditional account, not a forecast merely because it has precise numbers. Separate an illustrative stress, a plausible planning case and a probability-weighted estimate. For a historical replay, apply the selected past changes to today's positions and terms; yesterday's portfolio loss is not today's exposure. For a hypothetical stress, explain the changed drivers and why the combination matters to the question. To find a failure threshold, work backward from the unacceptable cash, value or permission result and solve for changes that would reach it; then examine their plausibility and available responses.

If the use requires a loss distribution, name its baseline, horizon, units and model. Generate losses by applying each modeled factor state to the same positions, including the nonlinear and performance conditions that matter, and attach supported probabilities. A historical sample uses an explicit observation window; a parameter model or simulation needs its distribution, dependence and calibration grounds. For sampling error in an estimated mean see FIN.6 §4.5. More draws cannot supply missing events or validate dependence assumptions.

For a finite loss distribution, weight each loss by its probability and add the results to obtain expected loss. Sort the losses from smallest to largest. For `0 < p < 1` take the first loss at which cumulative probability reaches or exceeds `p`. To [average the worst fraction](https://sites.math.washington.edu/~rtr/papers/rtr206-RiskTutorial_INFORMS2007.pdf#page=12) `1−p`, include every larger loss with its probability. Call the probability strictly above that boundary `s`. At least `p` lies at or below the boundary, so `s ≤ 1−p`. Less than `p` lies strictly below it, so the mass at the boundary suffices to supply the missing `1−p−s`. Use exactly that much at the boundary. Divide the resulting weighted sum by `1−p` (§5.4). These summaries need not equal a maximum loss. An earlier cash need depends on the payment schedule, and a decision rule also needs an applicable tolerance. Where probabilities are poorly supported, retain conditional scenarios and thresholds instead of assigning invented confidence. A richer statistical model is useful only when its additional grounds improve the estimate or support a better decision.

Check whether the measure could miss a consequential failure outside its selected dimensions. Test performance, account access and settlement even under low market volatility. A market-value model generally needs a separate dated-cash return before it can support a funding conclusion. FIN.2 supplies that return without requiring the exposure model to become the corporation's entire cash forecast.



#### FIN.13:4.7 - Return an exposure that someone can act on


State the material driver, the position it changes, the consequence and the conditions on which the calculation depends. Show gross obligations and credible offsets where the distinction matters to the result. Compare the relevant adverse cases with the baseline. What remains uncertain? If an action is under consideration, could these differences change it or its grounds? An unexplained aggregate risk number leaves the next practitioner unable to tell whether to change a commercial term, obtain credit protection, arrange cash or buy a price hedge.

FIN.14 uses the specified outcome and residual exposure to compare protection. FIN.2 uses the dated flows and support conditions to assess funding. FIN.3 can reconsider payment terms, while FIN.10 can reconsider financing whose reset or maturity creates the exposure. If the present issue is an actual failed or uncertain settlement, FIN.15's supported effect account comes first; rerunning an old market sensitivity will not establish what was paid.

Reopen the affected calculation when amounts, operating behavior, counterparties, contract terms or the assessment horizon change. An unchanged calculation remains usable where those grounds still fit. Monitoring under FIN.17 covers required observations and follows the inputs and conditions that could change the finding, its grounds or the action, such as a missed collection, a reset or a collateral threshold.

### FIN.13:5 - Archetypal Grounding

A constructed corporation expects 100 foreign units from a customer and owes 60 foreign units to a supplier on the same day. If both pay in full, the net economic receipt is 40. A home-per-foreign exchange rate moving from 0.90 to 0.80 changes its home value from 36 to 32, a loss of 4. If the customer instead pays only 30 before the supplier's cutoff, that receipt leaves 30 of the payment uncovered. Usable opening foreign cash or another timely source may already cover it. If no such funds are available, the corporation must obtain 30 more before the cutoff. The original net receipt of 40 did not establish payment capacity. If the remaining customer claim of 70 persists under the agreement, retain it separately from the cash available at the cutoff.

Apply §4.5 again if an exporter is to collect the 100 and a different group company owes the 60 on imports. Can the importer get the money in time? A forward contract requiring delivery of the same foreign currency also competes for that receipt. A gain on a derivative paid after the supplier’s cutoff leaves the early need intact.



#### FIN.13:5.1 - From a fixed invoice sensitivity to operating exposure


**Which loss?** An export receipt of 85 against a budget of 90 falls short by 5. Under §4.1 we still need an attainable alternative to judge the choice to export. Likewise, a lower market value for the exporter’s fixed-rate debt leaves its next fixed coupon and principal payable as agreed.

In a separate constructed export plan, all sales and costs settle at the end of the period. The business sells 100 units at 2 foreign units each and incurs 1 home unit of cash cost per unit. There are no other flows or tax effects. At 0.90 home per foreign unit, the net operating cash contribution is 100 × 2 × 0.90 − 100 = 80.

If quantity and the foreign price remain fixed while the exchange rate falls to 0.80, the contribution becomes 60. The transaction-price sensitivity is a loss of 20. That result follows from the foreign receipt of 200; it does not establish that demand and pricing will remain unchanged.

Suppose the operating scenario instead supports a foreign price of 1.90, sales of 110 units and the same home cost per unit. At 0.80, receipts are 110 × 1.90 × 0.80 = 167.20, costs are 110 and the contribution is 57.20. The loss relative to the first plan is 22.80. FIN.4 carries the supplied operating changes into the account; FIN.13 identifies why the invoice-only sensitivity missed their combined effect. If collection is delayed, this end-period contribution must also be returned to FIN.2 on the changed dates.

In §4.3 the receipt goes from 200 to 209 foreign units. The exchange-rate change contributes `200 × (−0.10) = −20`, the change in the receipt at the old rate contributes `9 × 0.90 = 8.10` and their interaction contributes `9 × (−0.10) = −0.90`. Subtract the extra 10 of costs to recover `−22.80`. Invoicing exports in home currency would still leave the demand response to investigate. A foreign-currency invoice can expose the seller even without a foreign subsidiary (§4.2).



#### FIN.13:5.2 - A changed business can invalidate an apparently useful estimate


In a constructed next-quarter cash decision, a corporation has an established empirical model from its former export business. Its data describe quarterly home-currency operating cash, and the estimate was useful while the same products, collection terms and protection remained in place. It has now acquired an import operation. Applying the old company coefficient to the enlarged business would omit the new purchase exposure. A proposed sector substitute measures annual changes in market value; its outcome and horizon do not supply the needed quarterly cash response. The same mismatch would arise with annual share-price returns. A coefficient fitted to quarterly cash after hedging would also include the old protection (§4.4).

The current operating account instead identifies foreign receipts of 200 and payments of 50 for the retained business, and foreign purchases of 100 for the acquired operation. These quantities are fixed in the case and all settle next quarter. At a home-per-foreign rate rising from 1.00 to 1.10, the retained business's cash change is +15 and the acquired operation's is −10, giving +5 before any further demand or collection response. The agreed baseline for total quarterly operating cash is 40 and already includes those flows at 1.00; no other fixed flow changes.

The remaining uncertainty is the acquired operation's net cash response when it changes selling prices and customers change their purchases. The fixed foreign purchases above are already included; the additional response must not count their cost again. The available commercial evidence supports examining no further cash reduction and a reduction of 8 after the price, volume and collection effects, but supplies no probability or reliable fitted coefficient for that new market situation. These conditional accounts give 45 and 37. A requirement for at least 39 of operating cash is met in the first and missed by 2 in the second.

By §4.4 a reduction of `45 − 39 = 6` uses the entire margin. The useful evidence would show whether the reduction could exceed 6. Use the current contractual account and carry that unresolved sales response into the comparison of attainable protection or funding. Request evidence about the affected product's next-quarter volumes, margins and collection on the proposed price terms if the evidence is required or could improve the finding or choice enough to justify obtaining it. A supported matching estimate can later replace the conditional input; neither the historical company fit nor the mismatched sector estimate presently settles it.



#### FIN.13:5.3 - A rate shock acts at resets, not on every reported balance


A constructed borrower has debt principal 100 and a deposit of 40 throughout two quarters. Each quarter has an accrual fraction of 0.25. Debt pays the reference plus 2 percentage points; the deposit pays that same reference minus 1 percentage point. Both first-quarter rates are already fixed using a reference of 4%. The second-quarter reference is uncertain. There are no floors, principal changes or other charges in this case.

At a second-quarter reference of 4%, debt interest is 1.50 in each quarter and deposit interest is 0.30 in each quarter, for net six-month interest cost 2.40. At a second-quarter reference of 6%, the first quarter stays unchanged, while second-quarter debt interest is 2 and deposit interest is 0.50. Net cost becomes 2.70, an increase of 0.30. From §4.3, the increase is `(100−40) × 0.02 × 0.25 = 0.30`. The first quarter contributes nothing to the change.

If the deposit instead keeps its existing rate through the second quarter, the debt's extra 0.50 has no deposit offset then. Net cost becomes 2.90. Treating the deposit and loan notionals as one permanently floating balance would miss the reset difference. If the deposit is restricted, even the original economic offset does not establish that its cash can service the debt.



#### FIN.13:5.4 - A percentile leaves both a tail and a funding question


For a constructed one-period loss distribution, loss is 0 with probability 90%, 10 with probability 8% and 40 with probability 2%. Define the 95th-percentile loss as the smallest amount with cumulative probability at least 95%. It is 10: cumulative probability is 90% at 0 and 98% at 10. Expected loss is 0.90 × 0 + 0.08 × 10 + 0.02 × 40 = 1.60.

The largest loss within these three modeled cases is 40, and the 95th percentile does not remove its 2% probability. By §4.6, `s = 0.02`. Taking `0.05−0.02 = 0.03` at 10 and averaging the worst 5% of this distribution gives (0.03 × 10 + 0.02 × 40) / 0.05 = 22. Because the distribution has discrete probabilities, that tail average includes part of the probability mass at 10; averaging only losses strictly greater than 10 would instead give 40 and answer a different question.

These are three summaries of the same stipulated model. Its probabilities require evidence before relying on them for a business decision, and unmodeled outcomes can exceed 40. If a case also requires cash collateral before its final gain or loss is realized, neither the expected loss 1.60 nor the percentile 10 supplies the intervening funds. Return the payment sequence for the scenario to FIN.2. A customer delay combined with an adverse exchange move and a collateral call could require cash while also cutting access to a credit line. Check whether a counterparty that owes the business a gain could still deliver in that same situation (§4.2).

### FIN.13:6 - Bias-Annotation

Historical correlations may fail when liquidity is most scarce. An aggregate group view can omit local access constraints. A favorable expected receipt can conceal a concentrated counterparty obligation.

### FIN.13:7 - Conformance Checklist

Is the measured outcome, entity, horizon and unit clear? Can the sensitivity be traced to actual terms or operations? Are offsets usable for the claimed purpose? Do material timing, credit and nonlinear scenarios survive the aggregation?

### FIN.13:8 - Common Anti-Patterns and How to Avoid Them

Treating a notional as value at risk conflates amount and sensitivity; calculate the consequence. Netting across dates can conceal a cash gap; retain the payment timeline. Calling a quantile a worst-case bound overstates its claim; keep the modeled tail limitation.

### FIN.13:9 - Consequences

The corporation can decide which exposure needs protection, funding or acceptance. The account may show that a liquidity or credit action matters more than reducing a headline market-risk number.

### FIN.13:10 - Architectural Rationale

Exposure begins with what changes for the corporation. Separating sensitivity, collection and settlement makes measures useful for action.

### FIN.13:11 - SoTA-Echoing

The [AFP treasury specification][AFP] includes market, credit, counterparty and liquidity risk within treasury practice. The [CFA contingent-claims reading][CFA-OPTIONS] explains the limits of local option sensitivities. FIN.13 uses those distinctions to assess sensitivity and to trace the cash payments, timing and collection conditions that matter to the corporation.

The public [CFA market-risk reading, 2026][CFA-MARKET-RISK] distinguishes sensitivity, scenario and distribution measures and their limits. FIN.13 adapts that distinction to corporate cash, operating and claim consequences rather than treating a portfolio loss measure as a complete corporate risk account. Its operating and reset cases show why factor, quantity and date rules matter; its discrete-tail case qualifies the reported statistic. The public introduction and summary are the source scope used here, not the restricted full reading.

Damodaran's historical [risk-profiling treatment][DAM-RISK] develops company-history and sector estimates and exposes their sensitivity to changing business composition. FIN.13 uses that choice with an outcome and horizon match; it does not infer an absence of risk from an insignificant estimate or assume that a sector average always transfers. The [NIST model-validation discussion][NIST-MODEL] and its connected error diagnostics support examining residual structure and uncertainty. Those statistical checks do not establish the corporation's future operating response.

### FIN.13:12 - Relations

FIN.2 assesses cash consequences, FIN.14 compares protection and FIN.15 guides execution and the investigation of unsettled transactions. FIN.4 and [FDM][FDM] supply missing projections and position meanings. FIN.17 updates exposures whose grounds have changed.

### FIN.13:End

## FIN.14 - Decide Whether and How to Hedge or Transfer Financial Risk

**Type:** Method

**Status:** Stable

### FIN.14:0 - Use this when

A financial exposure matters enough to consider changing, offsetting or transferring it. Compare the protection obtained with cost, residual risk and cash demands.

An existing arrangement can continue to serve while it protects the intended exposure on acceptable terms. A question about whether a payment settled belongs first in FIN.15. Use §4 to compare protection when the amount, contract terms or choice is unsettled.

### FIN.14:1 - Problem frame

The object is a protection arrangement for a specified exposure. It can change the underlying activity, use a natural offset, or introduce a derivative, insurance or other applicable transfer. Designing it does not establish that a contract is executed or that the underlying customer will pay.

### FIN.14:2 - Problem

A hedge can reduce price uncertainty while adding volume, basis, margin, credit or funding risk. Matching only the headline notional can leave the corporation with an obligation it cannot settle.

### FIN.14:3 - Forces

Reduce consequential downside while retaining useful flexibility and affordable cash requirements. Compare risk reduction with its price and the conditions under which protection works.

### FIN.14:4 - Solution

1. Start from the outcome and exposure in FIN.13. State which change the protection should limit, over what period and for which entity; distinguish cash protection from accounting presentation.
2. Form feasible alternatives: change currency or pricing terms, alter timing or activity, use a reliable natural offset, purchase optional protection, or enter a forward, swap or other appropriate arrangement. Include acceptance of the exposure where allowed.
3. Match amount, underlying reference, currency, reset and settlement dates, exercise conditions and remaining flexibility. Use FIN.8 for a needed option value and [FDM][FDM] for disputed contractual behavior.
4. Project the combined underlying and protection cash in the material scenarios. Include partial or late underlying performance, basis changes, margin or collateral, counterparty failure and termination where these affect the choice. A price hedge is not a guarantee of underlying volume or credit.
5. Compare costs, residual exposures and peak funding needs. Obtain actual legal enforceability and accounting treatment when the proposed use relies on them; a cash-protection comparison can be complete without claiming a reporting qualification.
6. Return the selected design or conditional recommendation, expected protection, exposure left open and what would require resizing, closing or replacing it. For an authorized transaction, FIN.15 explains how to execute it and verify settlement.



#### FIN.14:4.1 - Decide what protection is for


Start with the consequence supplied by FIN.13. A corporation may want to preserve a minimum cash contribution, prevent a funding failure, reduce uncertainty in a committed purchase price or limit a loss in the value of an interest. State the protected entity, quantity or activity, horizon and tolerated shortfall. A target for reported earnings needs the corresponding accounting interpretation; a target for payment capacity needs the dated cash account.

Explain why changing that exposure is worth its cost. Protecting the capacity to fund valuable operations, avoiding a costly distress response or maintaining a required margin can justify a hedge. Reducing a measured variance alone does not establish additional corporate value. If the corporation can bear the downside on the selected objective, acceptance may be a feasible alternative. If losses would prevent payment, a favorable expected value does not remove that constraint. FIN.1 supplies the objective and actual alternatives; FIN.2 tests payment capacity.

Keep the underlying commercial decision visible. Changing the invoice currency can move exchange risk to a customer but also change the price or demand. Matching a foreign loan to receipts can leave a useful currency offset and an unsuitable repayment horizon. Changing suppliers or physical stocks changes operations as well as financial exposure. Obtain those consequences from the commercial or operating plan when comparing the cost of a natural hedge.

A sufficient supplied exposure and an existing authorized protection arrangement can support direct execution or continued use. Reopen the design when the protected outcome, amount, timing, terms or feasible alternatives change. A missed settlement under an otherwise appropriate contract first needs FIN.15's account of the actual problem; buying another hedge does not by itself resolve that obligation.



#### FIN.14:4.2 - Construct alternatives from what each arrangement makes happen


For each feasible form, recover the conditional cash and obligations it introduces.

| Form | Financial construction | Condition that can change the choice |
| --- | --- | --- |
| Change the activity or commercial terms | Recalculate receipts, costs and dates for the attainable operating alternative, including the party that takes the displaced risk. | Lost contribution, implementation cost, customer response or inability to change an existing commitment can outweigh the risk reduction. |
| Use an existing natural offset | Combine offsetting receipts and payments on compatible factors and dates; retain their separate performance and access conditions. | Equal currency totals can leave a gap if one payment arrives later or belongs to another entity. |
| Fix an exchange or rate through a forward or swap | Derive both parties' payments from the actual reference, notional schedule, dates, fixed terms and settlement rule. | A delivery duty, changing exposure amount, basis difference, collateral or termination payment can make a price fix costly to maintain. |
| Create a money-market hedge | Borrow or invest in the relevant currencies now so that a known future receipt repays a debt or a future payment is covered by a maturing investment. | Borrowing and investing rates, credit capacity, taxes, access and the actual collection date determine the result; the construction introduces real financing and counterparty claims. |
| Use futures or another margined offset | Match the financial sensitivity and contract amount, then carry each margin movement and the eventual closing or delivery into the cash plan. | Standard quantities and dates can leave a residual; changes in the relation between the exposure price and contract price leave basis risk. |
| Buy an option | Obtain a defined right or contingent cash payoff, pay its premium when due and preserve the exercise, expiry and settlement conditions. | Protection can expire before the exposure resolves; premiums, imperfect matching or a physically delivered exercise can still require money or assets. |
| Insure or obtain a guarantee for a specified loss | Derive the covered event, eligible amount, deductible, limit and claim-payment conditions from the actual agreement. | Exclusions, waiting periods, disputes and provider default can leave a loss or a cash shortage even when the event is covered. |

For a known foreign receipt Q at time T, a simple money-market construction borrows Q / (1 + rF × a) foreign units now, converts that amount at an obtainable spot selling price and invests the home proceeds until T. Here rF is the actual foreign borrowing rate and a is the matching accrual fraction under the stipulated simple-interest terms, with a positive repayment factor. The receipt repays Q at T. For a known foreign payment, divide it by the positive amount one foreign unit invested now would return by the payment cutoff on the terms available. Use the investment return here, which can differ from the borrowing rate. Buy that many foreign units at an available rate and invest them on those terms. Fund the purchase from available home cash or actual home borrowing. Use the real compounding and payment rules when they differ. Check whether the firm can obtain the funds, trade and settle on those dates. Compare with a forward contract for the same amount and date if the firm can obtain one on usable terms.

For an option, FIN.8 supplies valuation when the premium or conditional strategy must be assessed. When the available price and payoff terms suffice for the comparison, you can use them directly. Do not price protection by discounting a speculative expected payoff at an arbitrary corporate WACC. Similarly, a market forward rate is an executable term only if an actual provider offers it under usable conditions; it is not automatically a forecast of the future spot price.

Obtain the important terms before treating a form as feasible. A contract called a collar can contain a purchased option and a written option that creates a duty in another state. A zero initial premium can be financed by giving up favorable outcomes or accepting that duty. The combined terms, including barriers, limits or cancellation rights where present, determine protection. [FDM.3][FDM] supplies the derivation of duties and state changes from those terms; FIN.14 compares their financial consequences.



#### FIN.14:4.3 - Choose quantity and dates from the residual exposure


Use gross exposure, reliable offsets and the intended protected portion to establish the proposed amount. The denominator of a hedge ratio must be clear: forecast sales, contracted invoices, expected collections and a price sensitivity are different quantities. A “100% hedge” of a forecast is not necessarily a full match to the quantity delivered.

Let S be the spot rate at settlement and F the agreed forward rate, both in home units per foreign unit. From a foreign receipt Q, sell h forward at F and convert the balance Q − h at S, buying any deficit. With one spot rate for buying and selling, the terminal home cash before charges and financing is h × F + (Q − h) × S = Q × S + h × (F − S), provided all transactions can settle. With fixed Q and h = Q, the expression becomes Q × F. Holding Q and h fixed, the sensitivity to S is Q − h. For physical delivery, the company may have to fund a currency purchase before receiving the proceeds of the forward. Check that earlier payment separately.

If amount or date is uncertain, what protection can you commit to now? For a cash floor, find the quantities that meet it and can settle in each required scenario. In the simple forward calculation, each extra unit sold changes cash by F − S. For F > S, divide any shortfall at zero forward sales by F − S to find the minimum sale. For F < S, divide any initial surplus above the floor by S − F to find the most you can sell. For F = S the quantity leaves cash unchanged. If there is a shortfall already and F ≤ S, selling more cannot cure it. With different buying and selling rates or size-dependent costs, recalculate on the applicable terms.

For a fixed hedge, keep only quantities that work in every required case still possible at commitment. A minimum sale in one case above the maximum in another rules out every fixed sale on those terms. If the bounds meet, check the common quantity against the remaining cases and settlement needs (§5.1). If later adjustment is feasible, test one initial commitment with responses based on what will be known at each adjustment. Include the terms and funding of each change. For other objectives compare the attainable residual exposures under §4.1. A firm delivery duty for the reasonably supported minimum and optional protection for additional volume can have different consequences from fixing the full forecast. Test the lower-volume and delayed cases. Treat a rolling hedge as a sequence of future transactions with future prices, access and costs; successive short contracts do not establish today's long-term fixed price.

Choose the reference and maturity from the actual exposure. For borrowing, match reset and accrual periods as well as nominal maturity. For a commodity, identify location, grade, delivery period and any difference between the purchased commodity and the traded reference. For an option, determine when the relevant uncertainty is resolved and whether exercise remains possible then. An offset that works at expiry may have large intervening value and cash changes.

Where an imperfect proxy is proposed, estimate how its payoff changes with the exposure on the relevant horizon and inspect unlike conditions. A regression or covariance estimate can support a quantity aimed at reducing historical variance under its assumptions. It does not establish the quantity that preserves a future cash floor, or that the relationship will persist during the material stress. Use the objective to choose the comparison and return the resulting residual exposure to FIN.13.



#### FIN.14:4.4 - Compare whole outcomes, including the path to settlement


Start with the existing arrangement. Compare the alternatives under the same external conditions. If protection changes the invoice currency, price, quantity or timing, derive the activity's cash under those terms before adding a separate financial instrument. For a forward that leaves the trade unchanged, the original operating flows can be reused. Retain premium, bid–ask spread, fees, taxes when relevant, collateral, financing, settlement and termination effects. A favorable derivative payment is one component of the protected outcome. Evaluating it alone would reward a hedge when the business loses and condemn it when the business gains.

Compare amounts on compatible dates. A premium paid now and a receipt in six months need both their actual cash dates and, for a value comparison, an appropriate common-date basis. FIN.5 supplies that pricing question. A quoted terminal gain is not a net gain if its premium or funding cost is omitted. A collateral transfer can restrict usable cash without being a permanent economic loss; its return or application must also be modeled under the actual terms.

Run the combined cash account through adverse paths, not just final states. A hedge that eventually offsets a price change can require margin before the related business cash arrives. If collateral is returned late or has a haircut, the temporary financing need can exceed the reported hedge loss. Use the margin terms of the contract when sizing the funding need. The labels “OTC” and “exchange traded” do not specify those terms.

Distinguish the failures that protection covers from those it leaves open. A currency forward generally does not make a customer pay. A price option does not automatically assure production volume. Credit insurance may reimburse a covered default after a delay rather than provide money on the original invoice date. A provider's inability to perform can remove the expected offset precisely when it is needed. Compare provider concentration with the corporation's deposits, borrowing access and other claims where they share the same failure.

Use actual settlement arrangements when determining gross cash demands. A cash-settled payoff can differ from a physical exchange of principals, even when their final economic values match under ideal conditions. Contractual netting or a supported payment-versus-payment service can change particular risks; neither arises from writing a net amount in the model. With FIN.15, treasury can establish which route is usable and verify its effect after execution. Return any material route limitation to the protection comparison before commitment.



#### FIN.14:4.5 - Select a design and retain the condition for changing it


Eliminate alternatives that cannot meet the required outcome under the accepted decision conditions or cannot be funded on obtainable terms. Compare the remaining protection, residual exposures, flexibility, implementation demands and price. A single largest expected receipt or lowest premium is insufficient if it trades away the outcome the hedge was meant to preserve. Conversely, maximal protection can cost more than the decision warrants.

State which exposure the corporation would retain and why. If protection calls for a change in the activity or its terms, specify who would change what and when. For a financial instrument, give treasury the quantity, reference, dates, payment and exercise terms, and any premium or collateral needs. Identify what would require reconsideration. An adequate existing dealing mandate can authorize ordinary implementation within its bounds. A proposed departure in amount, risk or rights returns through FIN.16 or the applicable decision authority.

Explain what happens if the exposure changes after commitment. Recover the current contract and its close, resize, novation or exercise possibilities before treating the original amount as adjustable. Terminating a hedge crystallizes its current obligations or value under the terms; entering an opposite trade can leave two contracts and two counterparties rather than extinguish the first. Compare continuing, modifying or closing on the remaining exposure and current costs. FIN.17 supplies changed facts, FIN.13 supplies the resulting exposure and FIN.15 verifies any actual contractual or settlement effect.

At that later decision date, compare the cash and rights still available under each attainable action. A current negative contract value is an existing economic burden; determine when and how each alternative pays or carries it. Keep that settlement amount separate from a new amendment charge. Earlier nonrefundable fees common to the alternatives are already incurred, while new dealing, funding and termination costs belong in the comparison. If an exit amount already settles the quoted contract value, adding that same value again would double count it.

Build a dated account for collateral released, applied or retained by the change. A promised release after an amendment payment cannot fund the payment without an available bridge. Record the old duty that is extinguished and the duty that remains, then recalculate residual exposure and cash. This permits a smaller hedge to be the preferred available revision even though a new hedge chosen before the original commitment would have had different terms.

Keep economic protection and reporting qualification distinct. If the decision relies on a particular hedge-accounting treatment, obtain the applicable designation, documentation, measurement and ongoing conditions from the responsible accounting specialist. The combined financial comparison can be useful without asserting that treatment. Actual enforceability, tax and authority similarly remain supplied conditions where they change the use.

### FIN.14:5 - Archetypal Grounding

The corporation expects a customer to pay 100 foreign units on day 30. A physical forward obliges it to deliver 100 foreign units and receive 90 home units that day. Assume the customer pays only 60, the unpaid claim of 40 remains, and the forward still requires delivery of 100. At spot 0.95 home per foreign unit, buying the missing 40 costs 38 home units.

If the corporation obtains that money and buys the currency in time, it delivers 100 and receives 90: current net home cash from the purchase and forward is 90−38 = 52, with the customer claim of 40 foreign units still outstanding. If it cannot fund or purchase the missing currency, there is an execution problem. The forward did not eliminate credit or volume risk.

For a separate rate example, debt pays a floating reference plus 2%, and a swap on the same notional and dates receives exactly that floating reference and pays fixed 4%. The matched net rate is 6% before other costs. A different reference, reset or floor breaks that simple cancellation and must be modeled.



#### FIN.14:5.1 - Compare a fixed amount, a smaller amount and optional protection


Before committing to a hedge, consider a constructed comparison for a customer expected to pay 100 foreign units at T. The action-changing scenarios collect either 100 or 60 at T and have a spot rate of either 0.80 or 1.00 home per foreign unit. In the 60-collection cases, the claim on the remaining 40 persists; its later recovery and value are outside these current-cash figures and must be considered separately in the whole financial choice.

The four alternatives are to leave the receipt unhedged, sell 100 or 60 forward at 0.90 with physical delivery, or buy a cash-settled put on 100 at strike 0.90 for 2 home units now. The put pays 100 × max(0.90 − S, 0) at T. The illustrative offers have no other fees or collateral, all counterparties perform, necessary physical purchases are obtainable, and time value is stipulated zero for this comparison. Actual funding capacity is tested separately.

| Collection and spot at T | Unhedged cash | Forward 100 | Forward 60 | Put 100, after premium 2 |
| --- | ---: | ---: | ---: | ---: |
| 100 at 0.80 | 80 | 90 | 86 | 88 |
| 100 at 1.00 | 100 | 90 | 94 | 98 |
| 60 at 0.80 | 48 | 58 | 54 | 56 |
| 60 at 1.00 | 60 | 50 | 54 | 58 |

Each forward result follows Q × S + h × (0.90 − S). For example, with collection 60 and spot 1.00, the forward for 100 requires buying 40 for 40, then delivering 100 for 90, leaving net current home cash 50. The smaller forward uses the 60 received and pays 54. The put expires without payoff, so selling the 60 at spot and subtracting its earlier premium gives total cash contribution 58.

Suppose the stated objective is a net cash contribution of at least 55 across these four cases, after the protection premium. Only the put meets that objective among the four alternatives. Its premium of 2 must be payable now. Under the larger forward, buying missing currency at spot may require interim funding. If only 1 is available for the premium and no further money is obtainable, the put is not feasible. On those terms the corporation needs a different attainable arrangement or a change in the exposure to meet the objective. It may instead reconsider the objective.

Would another fixed forward quantity at 0.90 do? With collection 60 at spot 0.80, the requirement is 48 + 0.10 × h ≥ 55, so h must be at least 70. At spot 1.00 the same collection requires 60 − 0.10 × h ≥ 55, so h can be at most 50. Those two cases alone rule out every fixed quantity at that price. For a floor of 54 the bounds meet at 60. That forward also meets the lower floor in both full-collection cases.

With zero collection and spot 1.00, the put pays nothing and the total contribution is −2. The four-case selection therefore does not protect against complete nonpayment. A guarantee or collection response has a different covered event and must be assessed on its actual terms. A cash-settled option also does not automatically reduce its notional when collection falls: the proposed 100 remains a separate position. If it is no longer appropriate, reconsider it with the outstanding claim and available modification terms.

This comparison occurs before commitment. In the existing partial-receipt case above, the corporation already owes delivery under its forward; it cannot retrospectively choose the better column.



#### FIN.14:5.2 - Reduce an existing forward after the expected receipt changes


In a separate constructed case, a forward already requires delivery of 100 foreign units for 90 home units on day 30. It was based on forecast orders. At the new decision date, day 15, the revised orders support a receipt of only 60 foreign units on day 30; the other 40 were uncontracted forecast sales, so no customer claim for them exists. This differs from partial payment of an existing invoice. Assume the stated 60 is collected in both compared scenarios.

A new forward for the same settlement date is quoted at 1.00 home per foreign unit. With zero discounting for this contract-value comparison, the old sale at 0.90 has value 100 × (0.90 − 1.00) = −10. The bank offers an amendment that, once agreed and paid on day 15, extinguishes 40 of the delivery duty for a payment of 4 plus a new charge of 0.40. The remaining duty is to deliver 60 for 54 on day 30, with current value −6. The payment 4 settles the removed portion's existing value; 0.40 is the additional amendment cost.

The corporation has usable home cash 5 and a separate collateral claim of 10 already posted before day 15. Under the stipulated arrangements, continuing leaves all 10 blocked until completed settlement on day 30. The amendment returns 4 on day 16 and retains 6 until completed settlement on day 30. No further collateral calls occur in these compared paths. An unrelated committed home receipt of 50 arrives on day 20. The cash reserve is 2 throughout. All parties perform the stated payments and collateral releases; there are no taxes or other flows. An initial dealing fee of 0.20 was paid before day 15 and is already reflected in the opening cash.

**Continue the original forward.** Home cash becomes 55 on day 20. On day 30, buy the missing 40 foreign units before delivering 100. At a spot rate of 0.80 this costs 32; at 1.20 it costs 48. Even the larger purchase leaves usable cash 7 before the forward receipt. Receipt of 90 and return of collateral 10 then leave 123 or 107. Continuing requires no new day-15 payment, but retains the price exposure on the excess delivery quantity.

**Accept the amendment.** Paying 4.40 immediately from cash 5 would leave 0.60 and breach the reserve. An obtainable bridge advances 1.40 net on day 15 and requires repayment of 1.50, including its charge, on day 20. The cash path is 5 + 1.40 − 4.40 = 2 on day 15; 6 after the collateral return on day 16; and 6 + 50 − 1.50 = 54.50 on day 20. On day 30, deliver the collected 60 for 54 and receive the remaining collateral 6. Ending home cash is 114.50 in either spot scenario.

| Action from day 15 | Ending cash at spot 0.80 | Ending cash at spot 1.20 |
| --- | ---: | ---: |
| Continue the delivery duty of 100 | 123 | 107 |
| Amend it to 60 with the stated bridge | 114.50 | 114.50 |

If the objective is at least 110 of ending cash in both scenarios while maintaining reserve 2, the funded amendment meets it and continuing does not. If the bridge is unavailable, the amendment on these payment terms is infeasible. If the released collateral 4 is usable before the amendment payment, the bridge is unnecessary and ending cash is 114.60. That changed timing saves the bridge charge; returning already owned collateral is not a new hedge profit.

The later choice retains the old loss and its remaining contractual effect. It does not recreate an initial choice of a forward for 60 at today's rate without paying for the old position. In the amendment scenario, use a delivery duty of 60 in FIN.13 and include the amendment payment, collateral dates and bridge repayment in FIN.2’s cash plan. The current position still requires delivery of 100 until the amendment takes effect. Under FIN.15, the authorized parties can execute the funded actions and verify the change.



#### FIN.14:5.3 - An eventual offset can require cash first


Consider a separate cash-settled forward sale of 100 foreign units at 0.90, paired with a receipt of 100 at day 30. Assume zero discounting and an enforceable term requiring cash collateral equal to an adverse marked value. On day 15, the remaining forward price is 1.00, so the seller's forward value is −10 and collateral 10 must be posted by day 16. Usable cash then is 6 and the required reserve is 2. Only 4 is free for this purpose, leaving a funding need of 6.

Suppose the spot rate is 0.80 on day 30, the customer pays in full, and the forward counterparty pays the resulting gain of 10 and returns all collateral 10 at that time. The operating receipt converts to 80. The hedge's dated cash is −10 on day 16 and +20 on day 30, for net 10 before funding costs; combined net cash from receipt and hedge is 90. Counting the collateral return as an additional profit would overstate that result by 10.

The eventual protection is therefore effective under these stated performance conditions, but it was not executable without the missing interim 6. FIN.2 helps assess an attainable funding response and its repayment. FIN.15 covers execution by the authorized parties. A different margin rule, return date or failed counterparty changes both the funding and protection comparison.



#### FIN.14:5.4 - Basis and contractual floors leave different residuals


A manufacturer plans to buy 100 commodity units. The physical price is a traded reference plus a local basis. Initially those amounts are 50 and 5 per unit, and the initial futures price is also 50. A perfectly performing futures offset gains the increase in that reference on 100 units, with margin funding assumed available. At purchase, the reference is 60 but local basis is 9: physical cost is 6,900 and the hedge gain is 1,000, leaving net cost 5,900. The initial implied cost was 5,500. The residual 400 comes from the local basis, which the selected contract does not fix. Changing physical quantity also requires recomputing the offset amount.

For the rate example above, change the debt to pay max(reference, 0) + 2%, while the swap still receives the unfloored reference and pays fixed 4%. At a reference of 3%, total debt and swap cost is 5% + 1% = 6%. At a reference of −1%, debt costs 2% and the swap costs 5%, giving 7%. The debt floor defeats the claimed constant 6% even though notional and dates still match. A change in the loan's credit spread can leave another residual; matching the base reference does not fix that spread.

### FIN.14:6 - Bias-Annotation

A low premium or zero initial payment can conceal later collateral and termination costs. A reported hedge ratio can hide uncertainty in the exposure volume. The chosen protection may transfer risk to a counterparty with correlated weakness.

### FIN.14:7 - Conformance Checklist

Trace cash from the underlying activity and the protection together at each relevant date under normal and material adverse conditions. Show how one initial commitment covers all required cases, allowing later changes only on information and terms available at each adjustment (§4.3). Do notional, reference and dates match the claimed offset? Are margin, funding and counterparty effects included where material? Is any accounting or enforceability conclusion supported by its applicable facts?

### FIN.14:8 - Common Anti-Patterns and How to Avoid Them

Declaring the exposure “fully hedged” from matching notional hides partial collection; model the event. For a contract with no initial premium, check contingent payments and collateral. Removing an unpaid customer claim after settling the derivative confuses two positions; retain their separate effects.

### FIN.14:9 - Consequences

The result specifies what the corporation is protected against and what it must still fund or bear. The comparison can support choosing more expensive optional protection when volume uncertainty makes a fixed delivery obligation unsuitable.

### FIN.14:10 - Architectural Rationale

Comparing the combined activity and instrument reveals the protection's effect under the assumed conditions. Separating design, execution and remaining claims prevents a desired risk reduction from being reported as an accomplished financial effect.

### FIN.14:11 - SoTA-Echoing

[FDM][FDM] supplies the conditional instrument and event distinctions; [CFA's option treatment][CFA-OPTIONS] supplies optional-payoff reasoning. FIN.14 uses both to calculate the combined cash flows of the activity and instrument. Changed underlying performance or settlement terms reopen the design.

[ACCA's developed foreign-exchange example][ACCA-FX] connects trade direction, dates, financing, contract quantity and premium to a cash comparison. Its historical examination assumptions do not choose a corporate policy. FIN.14 adds an explicit protection objective, uncertain collection, funding paths and remaining obligations; it does not generalize the source's assumed option exercise or linear basis convergence.

The public [CFA forward-commitment treatment, 2026][CFA-FORWARDS] distinguishes an agreed forward price from the contract's changing value. FIN.14 carries that distinction into the later choice of keeping or amending a hedge, together with actual charges, collateral access and financing. Its public valuation assumptions do not establish an obtainable exit or amendment.

### FIN.14:12 - Relations

FIN.13 supplies exposure, FIN.8 option value, FIN.2 funding consequences and FIN.15 execution. FIN.16 returns a material hedge recommendation. A legal or accounting qualification remains with its applicable specialist method.

### FIN.14:End

## FIN.15 - Execute Treasury and Liquidity Decisions

**Type:** Method

**Status:** Stable

### FIN.15:0 - Use this when

A permitted cash payment, borrowing, short-term investment, distribution or hedge action must now be carried out. Choose an available route and verify what it achieves. If an execution condition materially changes the financial choice, return it to the responsible decision maker.

An established mandate and adequate transaction details can support routine execution without a new financial recommendation. Use the fuller Solution for an unfamiliar route, changed funding or access condition, uncertain effect or recovery. You can use an established outcome directly, including a confirmed rejection or cancellation.

### FIN.15:1 - Problem frame

The object is a treasury action and the resulting financial position at its effective time. An authorized decision, submitted instruction, provider confirmation and completed settlement are different facts. Existing delegated limits can permit routine action without a new approval.

### FIN.15:2 - Problem

A payment can be submitted but miss the cutoff; a borrowing can be booked without usable proceeds; a liquid-looking investment can mature after the money is needed. A changed beneficiary or false instruction can divert the intended action.

### FIN.15:3 - Forces

Complete the action in time while preserving authorization, account and settlement controls. Compare provider access, service, fees and concentration without repeating a finished financing or investment decision.

### FIN.15:4 - Solution

1. Recover the selected action, permitted performer, account and limits, required amount and date, and material conditions. Use the current authorized arrangement directly when adequate.
2. Confirm funds, drawable capacity or deliverable assets and the actual provider's timing. Where provider choice matters, compare access, service reliability and cutoff times, fees and concentration across available providers. For short-term investment, use the cash plan to find how much can stay invested until each proposed release. When must the proceeds be usable for the next payment? If withdrawal requires notice, would the treasurer know enough in time to give it? Compare preservation of principal, liquidity, credit concentration, custody, fees and return within the permitted mandate.
3. Apply the controls relevant to the transaction: validated counterparty and beneficiary, trusted change verification, separation of initiation and approval where required, secure access and applicable account or signatory limits. A provider message alone does not amend those controls.
4. Execute through the permitted route with the actual price, amount, currency, settlement date and reference terms. If terms leave the authorized bounds or remove the financial rationale, return the changed choice before committing.
5. Inspect provider confirmations and the resulting balances, positions or settlement evidence. Reconcile amount, fees, date and counterparty; prevent duplication when an instruction is pending or its outcome is uncertain.
6. Resolve a failed or partial execution through the provider's supported recovery and the relevant decision authority. State what changed, what remains owed and the next funded action. Use [FDM.4][FDM] where the effect of a posting or settlement is disputed.



#### FIN.15:4.1 - Prepare the chosen action for execution


Recover the financial result the action is meant to achieve and the latitude already granted for execution. “Pay the invoice” may require a specified creditor to receive a specified currency and amount by a deadline; debiting the payer by that amount may leave a short payment after charges. “Draw the facility” may require usable net proceeds in a particular account before another payment. “Place surplus cash” requires principal and any needed return to become usable on the intended date. Carry that receiving result into the instruction.

Use sufficient existing authority directly. Determine the actor, account, counterparty or beneficiary, amount and price limits, deadline and any conditions that can change the action. Obtain a missing legal or institutional interpretation when necessary, but do not reopen a settled financing, investment or payout choice merely because it is about to be performed. Conversely, a different collateral promise, beneficiary, settlement date or instrument can be a different financial commitment even if its headline amount is unchanged.

Identify when each step can bind the corporation. Accepting a quote may create contractual duties before either party sends money. An instruction may still be cancellable for a time; a later cancellation request may have no effect unless the provider confirms it under the applicable arrangement. [FDM.3 through FDM.4][FDM] supply those terms and effect distinctions. Knowledge of the current binding point lets treasury return a changed decision while that choice is still available.

Translate the selected result into the provider's actual conventions. Match currency direction, amount, value date, account, beneficiary details, fees and references to the intended obligation. For an exchange quoted as home units per foreign unit, selling foreign currency produces the foreign amount times the executable selling rate; buying it costs the amount times the executable buying rate. The two prices need not be equal. Clarify whether a fee is additional, withheld from proceeds or charged to the recipient before asserting a net amount.

Preserve a recoverable connection between the authorized action, the trade or instruction actually made, and its later effect on the obligation. Use the established records when their identity, terms and evidence supply that connection.



#### FIN.15:4.2 - Construct the route and its funding before committing


Work backward from the required effect time. Establish the provider's instruction deadline, funding deadline, settlement calendar and time zone, and the time needed for internal authorization or a preliminary conversion. Use the receiving account's availability where that is what the next payment needs. Same-day labels can hide the order of several cutoffs. A receipt expected late in the day cannot fund an earlier release unless actual credit or another supported arrangement bridges it.

For each step, identify what must already be usable: cash in the paying account, drawable facility capacity, eligible collateral, deliverable securities or foreign currency. FIN.2 supplies the dated resource account, and FIN.12 supplies disputed permission or headroom. Treasury verifies that those conditions are still met for the actual instruction. An approved facility can remain unavailable because its draw notice is late or a condition has not been fulfilled.

Include related instructions and unsettled commitments. Money reserved for a pending payment is not free for a placement merely because the bank has not yet debited it. Reconcile holds already reflected in the bank's available balance to avoid subtracting the same amount twice. A forecast should distinguish settled effects, commitments still expected to settle and amounts whose outcome is unknown. An unresolved status warrants a conservative funding treatment appropriate to the potential outflow, without inventing an accounting discharge or a confirmed failure.

Compare available execution routes on the result they can deliver: net price and fees, timing, service and failure handling, supported settlement, concentration and operational readiness. A nominally better exchange price can be worse after a charge or an unusable value date. A new provider can require accounts, limits or documentation that cannot be established before the deadline. Keep the resulting choice within the existing mandate; return a material departure to the financial decision owner.

A funding route is incomplete until its later effects are included. A bridge draw may permit the purchase but leave a repayment, interest payment or security obligation. Return them to FIN.2 and the relevant financing account. Treasury should be able to explain both why the immediate action is funded and what obligation remains after performing it.



#### FIN.15:4.3 - Derive a placement from genuinely available surplus


For a placement locking principal until T, project usable cash without the placement up to the release, including other commitments. How much can you lock without borrowing or selling the placement? With fixed flows, deduct the required reserve and allow for charges and interim interest at each date. While the money is locked, each unit placed takes one unit out of every available balance. Before subtracting principal, compare the projected surpluses while funds would be locked, including the instant they leave. Take the smallest surplus if it exists. Otherwise find the greatest amount that the surplus never falls below. That bound caps the principal even if no one instant sets it. Check the order on the day of release. A payment after the principal becomes usable can draw on it. A payment just before release still limits what can be locked. This gives the maximum for a divisible placement if charges and interim interest are independent of principal and no other limit binds. A deficit calls for a revised cash plan. If cash flows depend on principal, deduct the proposed amount at placement, apply charges and interest when they affect usable cash and trace the balance through release. For each date, express the reserve and access limits in terms of the principal. Intersect the allowed amounts across dates, checking each price range and its endpoints separately. Take the greatest amount left if there is one. If the upper limit is excluded, it may be possible to approach it without ever attaining a maximum.

Assess the uncertainty that matters for access. If an essential outflow can come earlier or a receipt later, take the same initial placement through the cases it must cover (FIN.2 §4.4). For a withdrawal on notice, when would the treasurer learn enough to give notice? Try one earlier instruction across the cases still open then. Include the return forgone and any withdrawal charge. A ladder of maturity dates can meet different cash needs where actual instruments permit it. Retaining immediately usable cash can be preferable to committing all of a modeled surplus. A higher yield does not repair a maturity or access mismatch.

Then compare actual permitted instruments and providers. Distinguish contractual repayment from a market sale, a demand withdrawal from a notice period, and expected value from principal guaranteed under an applicable arrangement. A security described as liquid may need to be sold at a changed price; a fund's access can depend on dealing deadlines and redemption conditions. A deposit remains a claim on its provider. Obtain any relied-on guarantee or protection conditions rather than infer them from an instrument label.

Compare net return on the same principal, dates and risk grounds, including custody, transaction charges, withdrawal penalties and funding consequences. Evaluate concentration with other balances and claims on that provider. An otherwise attractive new deposit may put both the corporation's operating payment access and most of its cash at the same point of failure. The remedy can be a different feasible provider or retained liquidity, subject to actual access and mandate.

For a routine placement, identify the amount you can invest, the instrument and counterparty, and when and on what terms you can withdraw the money or recover it at maturity. Check that the placement can be made on acceptable terms. Reopen the financial choice when a new term would change the intended preservation, liquidity or risk of the cash.



#### FIN.15:4.4 - Protect the connection between intent and instruction


Validate beneficiary and account details through the trusted process appropriate to the action, especially after a change. A request arriving through the same compromised correspondence as the original instruction does not independently verify a new account. Recover the authorized source, use the established independent contact or authenticated provider route where required, and retain the result with the transaction. Urgency can explain the deadline; it does not establish identity or expand authority.

Apply separation of duties, access restrictions and approval limits that govern this transaction. Where an independent check is required, the actor who initiates the payment or changes its settlement details must be unable to satisfy that check by confirming their own action. Use the existing arrangement suited to the corporation's size and exposure. If a required actor or route is unavailable, use the authorized alternative or return the execution constraint.

Check the economic terms as well as the account fields. A correct beneficiary with the wrong currency, quantity, date or option exercise instruction can still change the financial result. An option can expire unused while its model assumes exercise. A deposit can renew automatically while the cash plan assumes return of principal. Identify the actual notices and choices the contract requires and arrange their performance within the applicable authority.

Keep trade confirmation distinct from settlement verification. Confirming terms can establish agreement about what should occur and expose a booking discrepancy early. It does not alone establish delivery. Conversely, an adequate confirmed financial effect should not be reopened solely because another local report updates later; FDM.4 supplies the interpretation of a disputed effect.



#### FIN.15:4.5 - Choose and observe the settlement mechanism


Determine whether the action settles gross, under a valid netting arrangement, or through a linked exchange. For foreign exchange, payment-versus-payment makes final transfer of one currency conditional on final transfer of the other under the service's rules. It can remove the principal-loss exposure from paying away one leg without receiving the other. It does not promise that the trade will settle on time or supply the cash needed for prefunding.

If such protection is unavailable for the actual currencies, product, participants or deadline, retain the amount and duration of the remaining settlement exposure in the decision. A claim on a provider before settlement and an irrevocable payment awaiting receipt are different positions. Reducing the interval or using an effective net settlement can change that exposure; stating only the economic difference between two currencies cannot.

Netting also needs its actual scope. Two trades that offset economically may still settle with different counterparties or on different dates. An agreed net amount must be reconciled to the included trades and currencies. Retain excluded, disputed or late trades separately. Do not assume that adding an opposite transaction cancels the earlier trade or its payment instructions.

After submission, observe the stages needed to establish the promised result. Match accepted terms with confirmations, expected cash movements with bank or settlement evidence, and those movements with the affected obligation. Verify amount, currency, party, date and charges at the relevant scope. A payer debit may support “cash left this account”; it supports “the creditor received the required amount” only with sufficient evidence under the applicable payment rule.

Reconcile discrepancies while their consequence can still be limited. A different effective date may explain a timing difference. A fee or partial allocation may explain an amount difference. An unexplained transaction requires investigation even when recorded in a statement. Retain the supported cash movement and any unresolved cause. When the discrepancy is established, correct the account or instruction if that is your responsibility. Otherwise give the commissioned recipient the finding and its consequence, and follow any applicable notice or recovery procedure.



#### FIN.15:4.6 - Recover an exception without creating another obligation by accident


When the result is uncertain, seek the status of the existing instruction through the provider's supported trace or inquiry. Work back from each settlement deadline through the time a remedy would take. Check which cutoffs allow action exactly at the limit and how long you can still wait for news. If a reply may come too late or never arrive, test each response against everything the earlier instruction could already have done or could still do on the evidence then available. For an exact amount due with no excess allowed, test any proposed addition under the conditions of [ADM.10 §4.4](https://fpf.tools/ADM.10:4.4). Keep open the responses that can safely proceed within the mandate (§5.3). Keep the original transaction identity available. A timeout at the client interface does not prove that the provider failed to receive or execute it. A cancellation request can also be pending. Retrying or substituting a route while the original can still complete may duplicate the payment or trade.

For a known partial result, derive the remaining position under the agreement. Separate principal paid, fees, collateral and amounts applied elsewhere. FDM.4's payment and collateral cases show why the same debit can support different remaining obligations. [What can still arrive and how much may we add](https://fpf.tools/ADM.10:4.4)? Include effects missing from the last report. Fund and authorize the remaining action. Consider amending an existing instruction if the provider can give the amendment effect in time.

If the deadline is threatened, return the concrete consequence and attainable responses to the relevant authority: a supported reroute, additional finance, an agreed new date or another permitted recovery. Continue to account for the existing obligation until its actual treatment changes. Do not describe an intended waiver, expected refund or proposed financing as accomplished. An execution failure can therefore leave both an operational recovery and a reopened financial choice.

Close the action at the result actually established. State what settled or otherwise became effective, when and for whom, the resulting usable balances or claims, and any unresolved or remaining obligation. Update FIN.2, FIN.4, FIN.13 and FIN.17 where the actual result changes their grounds. A supported partial result can be useful immediately; it need not wait for every later business consequence, but it must not be reported as completion of the whole intended payment.

### FIN.15:5 - Archetypal Grounding

A constructed treasury plan has usable cash 160, a payment of 100 on day 7 and a required reserve of 20 throughout a 30-day horizon, with no other flows. At most 40 can be placed in an investment locked until day 30 on these grounds. Investing 60 would leave zero after day-7 payment and breach the reserve. A quoted higher yield does not correct that timing failure. The treasurer also needs acceptable provider and instrument terms before placing the 40.

Does a submitted purchase order cover the shortfall in FIN.14’s partial-receipt hedge? Follow funding, delivery, settlement and the unpaid claim in §5.2.



#### FIN.15:5.1 - Choose a placement after establishing the surplus


Continue the 160/100/20 plan above. Three alternatives are attainable within the existing mandate, including its provider and concentration limits. Each comparison allocates the same 40 on day 0. There are no upfront charges or taxes; the quoted charges below are withheld from the placement proceeds when returned. All parties perform the stated terms. These are constructed cash offers for this comparison.

A fixed placement returns principal 40 plus interest 0.40 on day 30, less a charge of 0.10. It permits no early withdrawal or sale. A notice placement accrues simple interest of 0.20 for 30 days, proportionally for fewer days, and charges 0.05 on full withdrawal. A notice received before the provider's deadline makes the money usable before payments on the next operating day; all named notice and return days in this case are operating days. Keeping the 40 in the current payment account earns no interest and incurs no additional charge.

| Alternative for the 40 | Access used in the original plan | Net cash gain through day 30 | Total home cash after day 30 |
| --- | --- | ---: | ---: |
| Fixed placement | Return on day 30 | 0.40 − 0.10 = 0.30 | 60.30 |
| Notice placement | Notice on day 29 before the deadline; return on day 30 | 0.20 − 0.05 = 0.15 | 60.15 |
| Retain payment-account cash | Immediately usable throughout | 0 | 60 |

For either placement, the unplaced balance is 120 initially and 20 after the day-7 payment. Under the original forecast, both therefore preserve the reserve until principal returns, and the fixed placement gives the highest net cash gain among these alternatives. Its additional return depends on being able to wait until day 30. The stated provider limits and assumed performance are part of this comparison; a changed credit assessment or access condition returns the choice.

Now suppose a further payment of 30 previously due on day 31 is brought forward to day 20, and that change is known before placement. Locking all 40 until day 30 would leave only 20 for that payment: cash would fall to −10, which is 30 below the required reserve. The revised cash plan permits at most 10 to remain locked over day 20. Placing a smaller amount would require the actual terms available for that amount.

For the same 40 under the notice alternative, give notice on day 19 before the deadline and withdraw on day 20 before paying. Net proceeds are 40 + 0.20 × 20 / 30 − 0.05 = 40.0833, rounded to four decimals. After the payment, total usable cash is 20 + 40.0833 − 30 = 30.0833. Retaining the 40 in the payment account would leave 30. The timely notice placement earns a positive net return while preserving the reserve; the fixed placement of 40 is infeasible on these revised grounds.

The instruction deadline is consequential. If notice can only be given after the day-19 cutoff and proceeds arrive on day 21, that withdrawal cannot fund the day-20 payment. Retain sufficient usable cash, change the placement amount or obtain a separately feasible funding response. If the fixed placement was already made before the forecast changed, comparing alternatives does not release it: FIN.2 must establish a funded response under its actual terms. Use FIN.15 to carry out and verify the authorized placement, notice or withdrawal.



#### FIN.15:5.2 - Complete the partial-receipt hedge with actual interim finance


Continue the earlier physical-forward case. The customer has paid 60 foreign units and still owes 40. Buying the missing 40 at 0.95 costs 38 home units before the forward's receipt of 90. Assume opening usable home cash is 20, the required reserve in this isolated case is zero, and an existing authorized facility can supply 18 net before the purchase. It requires repayment of 18.50 after the forward settles that day. There are no other fees or flows.

| Established event | Home cash after the event | Foreign cash after the event | Remaining relevant duty or claim |
| --- | ---: | ---: | --- |
| Customer receipt already available; before draw | 20 | 60 | Forward delivery 100; customer still owes 40 |
| Facility funds 18 | 38 | 60 | Facility repayment 18.50; forward delivery 100, customer still owes 40 |
| Spot purchase pays 38 and delivers 40 | 0 | 100 | Facility repayment 18.50; forward delivery 100, customer still owes 40 |
| Physical forward exchanges 100 for 90 | 90 | 0 | Facility repayment 18.50; customer still owes 40 |
| Facility repayment settles | 71.50 | 0 | Customer still owes 40 |

The net increase in home cash is 71.50 − 20 = 51.50. It equals the earlier transaction contribution of 52 less the finance cost 0.50. The closing balance is not 52, because opening cash and the financing movements also pass through the account. The customer claim is unaffected by settling the separate forward and facility.

If the draw only becomes usable after the purchase deadline, this route fails even though its end-of-day arithmetic balances. If the spot purchase is merely submitted, do not enter its 40 foreign units as delivered. An agreed alternative settlement arrangement could change the required route and funding, but an analyst's netting of the numbers does not create it.



#### FIN.15:5.3 - Repair a partial payment on the actual remaining amount


A separate constructed corporation has usable cash 130, a reserve requirement of 20 and a creditor obligation of 100. The permitted arrangement allows payment in parts. Treasury sends two provider transfers of 60 and 40, each with an additional fee of 1 only if executed. Adequate evidence establishes that the first transfer delivered 60 and its fee was debited, while the second was rejected and cannot later execute. The creditor applies all 60 to the obligation; no further charges or interest accrue.

Cash is 130 − 60 − 1 = 69 and principal still owed is 40. Completing the remaining transfer of 40 with its fee of 1 leaves cash 28 and discharges the obligation on these terms. A fresh transfer of 100 with its fee would require 101, short by 32 even before allowing for the reserve. If executed, it would overpay the creditor by 60. Subtracting the entire debit of 61 from principal would also misstate the debt. The fee went to the provider.

Now change only the evidence: the second transfer's status is unknown. Cash of 69 in the observed account does not prove rejection; the 40 plus its possible fee may still leave. Seek a trace or effective cancellation. If nothing more arrives, another 40 would complete the payment. If the pending transfer delivers 40 as well, that same addition would overpay by 40. To pay exactly, rule out that second effect before sending an independent replacement for 40. Pending exposure to an additional 41 matters to the cash plan, while the legal payment effect remains unresolved until its premises are known. If the bank's available balance already holds that 41, do not deduct it again when assessing available funds.

If waiting for confirmation could rule out a remedy, treasury assesses the remaining uncertainty, its consequences and the remedies still available. It acts within its mandate or takes that assessment to whoever can authorize recovery in time (§4.6).



#### FIN.15:5.4 - Settlement protection and timely delivery remain separate


A constructed exchange requires paying 90 home units to receive 100 foreign units needed for a supplier. Under an available payment-versus-payment service, final transfers occur together only when both legs satisfy the service's conditions. Treasury has 110 home units; the service blocks 90 for prefunding, leaving 20 available for other use. Those blocked funds cannot finance another instruction while the hold remains.

If the counterparty fails to fund in time, the conditional exchange has not supplied the 100 foreign units. The service prevents the stipulated one-sided final transfer, but the supplier still needs payment and the availability of the held 90 follows the actual release terms. FIN.2 and the responsible decision owner must consider any attainable interim currency or changed deadline.

Under a different gross route, paying 90 irrevocably before final receipt leaves that principal exposed during the interval. A trade confirmation agreeing to exchange does not end the exposure. This route therefore has a materially different risk and can require a different approval or financial comparison even if the exchange price is identical.

### FIN.15:6 - Bias-Annotation

Operational convenience can concentrate balances or authority with one provider or person. A familiar instrument label can conceal changed liquidity terms. The intended action can differ from the effect of a processed instruction.

### FIN.15:7 - Conformance Checklist

Was the action within actual authority and limits? Were funds or assets available by the required cutoff? Were relevant beneficiary and account controls applied? Does observed settlement support the claimed resulting position, and is any pending or partial state explicit?

### FIN.15:8 - Common Anti-Patterns and How to Avoid Them

Retrying an uncertain payment can pay twice; seek a trace from the provider and check what can still be done in time without duplicating an earlier effect (§4.6). Selecting a term investment solely by yield ignores the cash return date; use the timeline. Treating a confirmation as the same fact as final settlement can conceal an exception; verify the effect required by the decision.

### FIN.15:9 - Consequences

Treasury can state the completed action and resulting position or identify a specific remaining obligation and recovery need.

### FIN.15:10 - Architectural Rationale

The method ends in the financial effect needed by the corporation. Keeping instructions, confirmations and settlement distinct makes recovery possible without changing the intended decision by assumption.

### FIN.15:11 - SoTA-Echoing

The [AFP treasury task specification][AFP] supplies execution, provider, cash and control responsibilities. [FDM.4][FDM] supplies the distinction between instructions and actual financial effects. FIN.15 uses both to verify the settlement the corporation needs. Submission establishes that an instruction was sent. Before committing, reconsider terms that defeat the financial purpose or exceed the mandate. Use existing authority for a revised choice within its scope and refer any other decision to the authorized party.

The [FX Global Code, December 2024][FX-CODE], Principles 35 and 42–55, develops settlement-risk reduction, confirmation, authenticated settlement details, funding and reconciliation for wholesale FX. FIN.15 connects those concerns to the corporation's actual receiving result and FDM.4's effect interpretation. Use the applicable legal conditions, actual provider access and settlement evidence for the corporation's execution. Recheck the affected execution when service or contract conditions change.

### FIN.15:12 - Relations

FIN.2 supplies cash constraints; FIN.10 supplies financing terms; FIN.14 supplies hedge design and FIN.21 the distribution choice. FIN.16 handles a changed decision request; FIN.17 refreshes affected forecasts after actual events.

### FIN.15:End

# Part E - Advice, renewal and continuing practice

## FIN.16 - Prepare a Finance Recommendation and Return It for a Decision

**Type:** Method

**Status:** Stable

### FIN.16:0 - Use this when

Financial work must become advice that the recipient can use to choose or act. Combine the results that matter to that question and state the recommended move, reasons and conditions. A complete direct calculation need not become a formal report when its receiver can use it as it stands.

### FIN.16:1 - Problem frame

The object is a financial recommendation for a specified receiving decision. A memo, conversation or dashboard can carry it. The recommendation describes an action and its grounds; it is distinct from the receiver's decision, an authorization and the later financial effect.

### FIN.16:2 - Problem

A report can contain accurate calculations without saying what choice they support. A conditional financial preference can be read as unconditional permission, or a request for evidence can cost more than its answer would add to the decision or the grounds for relying on it.

### FIN.16:3 - Forces

Make advice concise without hiding decisive assumptions, disagreement or constraints. Obtain more information when its attainable value warrants the work and delay, while allowing a supported conditional recommendation now.

### FIN.16:4 - Solution

When the financial results are adequate, the six steps in §4.1 can suffice. Sections 4.2–4.8 explain how to combine results, handle changed conditions and adapt the recommendation.



#### FIN.16:4.1 - Short working route


1. Recover the recipient’s question, the work the advice is to support and the choices still open to the people or bodies entitled to make them. Use FIN.1 or [FPF C.11.DUA][DUA] if the intended use of advice is unclear.
2. Select the material completed financial results and reconcile their shared conditions. Include the recommended action, expected consequence, relevant alternative and any constraint that could change the preference.
3. Distinguish established facts, model assumptions and unresolved conditions. Retain disagreement when a different value or perspective changes the choice. Do not present an average of incompatible conclusions as consensus.
4. Identify any checks or evidence required. For additional inquiry, specify the answer that could change the recipient’s action or justify reliance on the advice. Check which choices will still be open when the answer arrives. Compare the whole burden, delay and displaced work with the obtainable gain; a supported conditional recommendation may be enough.
5. Identify the deciding party when a decision or authorization is requested. A routine action under existing authority can proceed through its ordinary method; the advice does not create a new approval requirement.
6. Return the recommendation in the smallest usable form. Name the next action and the trigger for reconsideration. If the grounds do not support a recommendation, state what prevents one, what answer could resolve it and what remains usable.



#### FIN.16:4.2 - Build the recommendation around an available decision


Establish what decision or other work the advice must inform and when the recipient needs the answer. “Assess the investment” can mean choosing whether to bid, setting a maximum price, arranging finance for an agreed purchase or deciding whether to abandon it. Those questions can share a valuation while requiring different advice. Recover the available alternatives from the commission, the applicable terms and the circumstances. Consult the receiver when their choice, information or assent is needed. Include continuing the feasible baseline and any smaller, later or conditional action that could meet the need. An already binding payment remains an obligation in every alternative unless an attainable amendment changes it.

Recover whose financial consequence governs the recommendation. A gain to an acquiring corporation, a gain to its existing shareholders and a gain to the combined business can differ. So can the interests of a subsidiary and its parent when money cannot move freely between them. State the relevant perspective and retain another claimant's consequence when it changes consent, feasibility or the selected criterion. FIN.1 supplies the fuller framing when that question is unresolved. If a recommendation depends on an unresolved preference, state the alternatives it supports and who can settle the choice. Give that conditional advice to the commissioned recipient. Obtain a decision when doing so is part of the undertaking.

The decision deadline determines useful detail. Before a nonrefundable deposit, the receiver needs the conditions that could make the commitment unacceptable. After the deposit has been paid, the advice compares the remaining continuations and their consequences. An investigation that finishes after the commitment can still improve later work, but it cannot be presented as information available for this decision. Work back from the cutoff for performance, allowing time for the advice to reach the authorised participants and for them to decide. Include the time for the instruction to reach the performer and for the work itself. For a joint decision, what must each decision maker receive beforehand? Identify what can be decided now and which later choice will use the next result.



#### FIN.16:4.3 - Assemble one compatible financial comparison


Bring together the results needed for the alternatives, with their common subject, valuation date, currency, horizon and operating assumptions. Read what each figure measures before combining it. Project NPV, enterprise value, available cash, borrowing capacity and a covenant ratio answer different questions. An attractive value result can coexist with a payment gap or a transaction restriction. Keep the preference and its feasibility together so that the receiver does not have to discover the missing condition after agreeing to act.

Follow the connection between the calculations. If the recommended financing changes interest, tax, ownership or the cash available for a later commitment, return those terms to the appropriate financial account. If a protection arrangement requires collateral before the protected receipt, include that earlier use of cash. An amount described as surplus at group level must still be available to the entity making the payment. FIN.2, FIN.10–FIN.12 and FIN.13–FIN.15 supply these constructions.

Check for repeated contributions. A valuation that already contains an operating synergy must not receive the same synergy as an additional recommendation benefit. A financing cost already included in a qualified cash comparison is not subtracted again because a separate loan report also shows it. Conversely, a valuation excluding financing effects must not silently absorb a new financing charge. Reconcile how each calculation treats the benefit or cost at issue and retain the unresolved difference if the accounts cannot yet be made compatible.

Use a table when it makes unlike alternatives easier to compare, but choose its columns from the decision. Amount and date of the first cash need, value on a common basis, remaining exposure and an actual permission condition can be more useful than twenty general ratios. You can use an existing calculation that answers the present question. Reconstruct it only when a mismatch, changed condition or unsupported reliance makes the construction necessary.



#### FIN.16:4.4 - Explain what makes the preferred action preferable


Compare attainable continuations on the receiving criterion after the material constraints have been applied. Under a value objective, a higher NPV may lead among feasible alternatives. When timely payment is the immediate problem, an unavailable high-value alternative cannot solve it. A mandatory payment, protected reserve or binding restriction constrains the comparison while it remains in force. If changing that constraint is itself an available option, compare the actual change, its cost and its timing.

Where consequences are not reducible to one agreed measure, show the trade-off. One financing arrangement may cost less but introduce refinancing exposure; another may preserve control at the cost of lower payment flexibility. Explain the circumstances under which each would be preferred. Do not manufacture weights or probabilities to turn a disputed value judgement into an apparently technical answer. FIN.11, FIN.14 or the direct choice method supplies a needed policy comparison.

Make the reason discriminating. “The investment is profitable” does not explain why it should displace another profitable use of the same funds. For this comparison, show what each use adds after any further cost of funding and show whether the reserve survives. Give the margin that the receiver can challenge (§5.1). An alternative rejected for unavailable finance should be described that way; it has not necessarily been shown economically unattractive.

Explain the scope of the preference. An action can be best among the attainable alternatives examined. State an omitted alternative when its unresolved availability could reverse the recommendation. If the result is a useful threshold rather than a single answer, return it directly: the maximum price, latest receipt date or largest charge that preserves the preference can be the result the receiver needs to decide.



#### FIN.16:4.5 - Make uncertainty change a usable instruction


Locate the uncertain input in the financial operation before assigning it a general risk label. A later collection date changes payment access; a lower recurring margin changes value; uncertain contract volume can change both an exposure and the performance required by its hedge. Use the owning Method to obtain the resulting conditional outcomes. Distinguish an established term, a forecast of what will happen and a decision that remains to be made.

Then ask where the choice changes. A sensitivity can identify the extra financing cost that exhausts A's advantage over B. A dated scenario can show when collection misses a repayment. Several uncertain inputs may move together, so individual break-even values do not establish safety under their joint change. Use FIN.13's scenario construction or the relevant valuation account when that interaction matters.

State the continuation for the adverse branch. “Proceed subject to funding” is incomplete if the corporation will already be committed when funding is tested. Identify what funding or fallback must be secured before the corporation commits, when the money must be usable and what to do if it is late (§5). A recommendation to reserve an option while obtaining information must include its fee, expiry and actual rights. An unattainable exit is not a fallback.

Keep the qualification close to the action. The main recommendation should expose a condition that changes whether the receiver may rely on it. Supporting derivation can follow. If an uncertainty only affects a less important estimate and cannot change the current action or warranted claim at the required precision, do not let it obscure the supported answer.



#### FIN.16:4.6 - Decide whether further information earns its cost


State what decision the missing answer could improve or what reliance it could justify. “Obtain more market research” gives no stopping point. “Establish whether attainable annual contribution is above the amount needed to cover this purchase price before the offer expires” connects the inquiry to a financial threshold. The relevant source may be a customer confirmation, a supplier quotation, a contract interpretation or a bounded model comparison; another broad report may not answer it.

Compare the attainable inquiry with acting on the current basis, taking a smaller reversible action, preserving an option, deferring or stopping. Include the effort of obtaining and interpreting the answer, interruption of other work and the cost of delay. Information useful after the deadline earns no benefit for the earlier decision. Information can also justify a stronger claim or satisfy a real evidence requirement even when the physical action remains the same. Keep that use explicit.

To value information alone, keep the available actions the same. For this calculation take finite sets of states, reports and actions with supported probabilities and comparable values. With and without the inquiry, group cases the chooser cannot tell apart in time. Treat each group as one report, allowing for a missing answer and any other information available then. Each report needs at least one response available in all its cases. Include stopping if allowed. A group with no response rules out the plan that produces it. Check whether the receiver can combine responses freely across groups. If a promise links them, compare complete rules meeting it (C.11 §4.2.2). If only one plan admits a feasible rule, report that difference. To compare expected values, you need a feasible rule both with and without the inquiry. With free combination, find the best decision the receiver could make after each report of positive probability. For each action still available, average its consequences over the states possible given that report, using their conditional probabilities. Check any required protection even in admitted cases of probability zero. Weight each of these best values by the report’s probability. Compare the totals with and without the inquiry. The difference is the gain before costs. With free combination under the same conditions, perfect information bounds the gain from an imperfect signal about the same state. With linked obligations, check whether the informed decision maker can reproduce any response rule available with the noisier report, including any randomization it supplies. Allow for a test that misclassifies the state, arrives late or misses a relevant distinction. Account separately for options the inquiry opens or forecloses. Where numerical grounds are weak, identify a plausible answer that would change the choice or reliance on it and compare the burden qualitatively.

When the inquiry itself requires an early commitment, first compare the best remaining choices with and without the answer after that same commitment. Then compare that whole plan, including the cost of the inquiry, with the best plan still open now. If the inquiry serves only this choice and only removes alternatives, compare the loss from giving them up with the gain perfect information could bring on the remaining set. When the bound in §4.6 applies and that gain is smaller, even a free test cannot recover the loss (§11). A useful test of a proposed purchase may require exclusivity that rules out a better purchase. Conversely the inquiry might also obtain a binding offer. Compare the rights, payments and dates it changes through FIN.8 and FIN.9. [C.11.DUA §4.2.3](../../FPF-Spec.md#c11dua423---which-uncertainty-should-we-investigate-first) explains how an earlier commitment changes the comparison.

C.11.DUA develops this inquiry appraisal. Its use can end with a supported conditional recommendation now. A missing answer that prevents reliance on an important claim must remain visible, but it does not automatically require the receiver to commission a study. Where no adequate available continuation meets the governing constraints, return the precise impasse and the feasible way to reopen it.



#### FIN.16:4.7 - Write for the receiver's next action


Lead with the recommended move or the unresolved decision. Follow with the reason, the material alternative and the condition that changes the answer. Give amounts and dates at the precision needed for action. Explain unfamiliar financial terms through their consequence: “repayment falls before collection” is often more useful to an operating manager than an unexplained liquidity ratio. Preserve technical definitions where a specialist needs them to inspect the account.

Keep observations, forecasts and choices distinguishable. “The customer confirmed a payment instruction” and “the money is usable in our account” can support different actions. Attribute a judgement where its source or competence changes reliance. When two specialists disagree, identify whether the disagreement concerns facts, operating assumptions, valuation models or objectives. Resolve compatible account differences through the direct Methods; keep a real unresolved disagreement in the advice instead of averaging the outputs.

Use supporting material so the receiver can inspect the decisive bridge without reading every working paper. A short verbal recommendation can suffice for a familiar bounded use. A major irreversible commitment may need the underlying calculation, alternatives and conditions accessible to several participants. The medium follows that use. A dashboard indicator earns its place when the receiver can recover how it affects the action or the grounds for it.

Before returning the advice, use only the facts, terms and explanations the receiver will have in time. Trace the proposed action to its grounds, including any funding, authority and timing it needs. For each choice left open, could the receiver act on the advice by the required time? Keep the advice fixed and vary together the conditions the receiver will still be unsure of then. Can the same wording still justify proceeding when funding would arrive too late or consent is missing? Correct that reading while preserving choices left to the receiver. If what this recipient actually understood matters, check the available communication or work.



#### FIN.16:4.8 - Carry the advice to its proper stopping point


Return the recommendation to the recipient who needs it for a decision or ongoing work. A confidential opinion may finish with its delivery. If the work entrusted to you includes implementation, carry out your part and give other authorized performers the inputs they need in time. Give any required notice to its designated recipient at the time the duty specifies. Advice, authorization, instruction and observed financial effect have different completion conditions. The adviser should not report a successful transaction merely because the recommendation was accepted.

A rejected recommendation can still contain useful analysis. Recover which assumption, objective or constraint drove the different choice before treating it as a calculation failure. Conversely, acceptance is not evidence that the recommendation was financially sound. Later outcomes can inform FIN.17 or FIN.18, with the information available at the original decision kept distinct from hindsight.

For continuing reliance, give the few return conditions that can invalidate the answer: a receipt misses its usable date, an offer expires, the price crosses the threshold or a needed consent is denied. Identify how the receiving work will obtain the changed fact when that responsibility matters. A completed one-time question need not create a permanent reporting cycle. Finish when the receiver has the warranted recommendation or bounded missing decision and a usable continuation.

### FIN.16:5 - Archetypal Grounding

For the order in FIN.2 and FIN.3, the analyst can recommend the agreed customer advance of 96 against 100 of the invoice. If it settles on day 6 and the operating plan holds, the business has 56 left on day 7 and gains 656. Drawing 43 and using the invoice proceeds to repay 45 yields a zero day-7 balance and a gain of 655. To guarantee payment even if the advance is late, secure funding in advance or confirm that an authorized fallback after notice can still deliver the money by the day-7 cutoff. Include the cost of that protection when choosing between the arrangements. If the invoice proceeds come after repayment falls due, establish an available source for that earlier payment. This recommendation supplies the decision maker with a preference and its conditions. The existing arrangement determines who may choose or act.



#### FIN.16:5.1 - A higher-value purchase needs finance before commitment


Consider a separate constructed case in one currency. Opening usable cash is 75. An existing operating payment of 20 falls on day 4, and cash must remain at least 20 throughout. Two mutually exclusive purchases are available on day 5. A costs 50 and returns 62 on day 30; B costs 30 and returns 38 on day 30. These receipts and all operating effects are stipulated, and the comparison uses zero discounting, no tax and no other flows. A and B therefore add 12 and 8 before financing.

After the operating payment, cash is 55 and only 35 can be spent while preserving the reserve. A needs net finance of 15 before its payment; B needs none. An obtainable loan supplies 15 before day 5 and requires 18 on day 30 after the purchase receipt. Its financing cost of 3 is additional to the supplied purchase account. Under A, cash becomes 70 before payment, 20 afterward, then 82 on receipt and 64 after repayment. Under B it becomes 25 after purchase and 63 on receipt. Keeping the baseline would leave 55.

The useful recommendation is: choose A if this net advance is secured and usable before the day-5 purchase, because its financed gain is 9 against B's 8 and its dated cash remains at least 20. If the advance is unavailable in time, B remains a feasible alternative. The preference has a margin of 1. A financing charge of 4 makes the gains equal, and a charge above 4 removes A's advantage under the stated value criterion. If the lender deducts a charge before disbursement, recalculate the usable advance and the dated cash before relying on the same gross loan amount.

Now suppose A's day-30 receipt becomes uncertain and could be only 52. Its financed gain in that branch is −1 and ending cash is 54, while B's stipulated gain remains 8. Those two A scenarios do not supply probabilities. The analyst returns the choice-changing receipt question or a conditional comparison; the original preference on the financing condition alone is no longer supported. A statement that A still has the larger headline receipt would hide the changed net consequence.



#### FIN.16:5.2 - An attainable answer can be worth less than perfect information


In another constructed decision, two feasible investments have already been valued on a common date. The receiver uses expected value, with the risk treatment embedded in the stipulated value basis. A contributes 20 in a favorable state and −10 otherwise. B contributes 8 in either state. The supported probabilities for this illustration are one half each, so A has expected contribution 5 and B has 8. Choose B on present information.

Perfect knowledge before commitment would permit A in the favorable state and B otherwise. Expected contribution would be 14, a gain of 6 over the present choice. An available signal is less informative: favorable and unfavorable signals occur equally often, and the favorable-state probabilities conditional on them are 0.75 and 0.25. These premises are mutually consistent with the prior one half. After a favorable signal, A's expected contribution is 12.50 and exceeds B's 8; after an unfavorable signal, A's −2.50 does not. The signal therefore supports expected contribution 10.25 before its cost, improving the current choice by 2.25.

A signal costing 1 plus a separately valued delay cost of 0.50 leaves an expected improvement of 0.75. A cost of 3 alone exceeds the attainable gain. If the signal arrives after the commitment deadline, it supplies no improvement to this choice. For a real offer, compare the reliability, timing and cost of the signal available, and the choices the receiver could still make after each answer. When these quantities cannot be estimated, §4.6 gives a qualitative comparison.

Suppose instead that obtaining the signal requires giving up B first. Investing nothing returns zero and remains possible throughout. After giving up B, choose A on the favorable signal and invest nothing on the other. The expected contribution before costs is now 0.50 × 12.50 = 6.25. This is below B’s 8 even if the signal is free. If B has already expired for another reason, the best choice without the signal gives 5. The same signal then adds 1.25 before costs. It pays at a total cost of 1 but loses 0.25 at the earlier total cost of 1.50.



#### FIN.16:5.3 - Return a financial trade-off without choosing the receiver's priority


In a separate constructed case, take these qualified funding terms as the supplied result of FIN.10's offer comparison. Opening usable cash is 20, a committed payment of 40 falls on day 5, a receipt of 40 is supported for day 20, and reserve 10 must remain throughout. Two executable loan offers expire on day 4. Each supplies net 30 before the day-5 payment and is repaid on day 30; there are no other flows, taxes or charges in this comparison. The restricted loan requires 31 at repayment and prohibits an owner payout before then. The flexible loan requires 32 and permits a payout of 5 on day 22 under its terms. The case stipulates that the payout could satisfy the other applicable conditions; FIN.21 informs the payout choice, and the existing authority governs its authorization and execution.

Without a payout, both paths reach 50 before the day-5 payment, 10 afterward and 50 on day 20. Repayment leaves 19 under the restricted loan and 18 under the flexible loan. The flexible loan also supports the possible day-22 payout: cash becomes 45 and then 13 after repayment, preserving reserve 10. The restricted loan cannot supply that earlier payout path under its stated terms. These are qualified cash and contractual differences; they do not supply a monetary value for retaining the choice to pay earlier.

The receiver has not yet said whether lower funding cost or preserving that earlier payout choice matters more. The adviser can say, “Both loans fund the committed payment and preserve the reserve. Choose the restricted loan if saving 1 governs and postponing any payout until repayment is acceptable. Choose the flexible loan if keeping open the option to pay on day 22 matters more to you than saving 1. Settle that priority before the offers expire on day 4.” The financial comparison leaves the priority open. A further market study would not answer this particular missing management choice.

Suppose the authorized receiver first declares cost the priority and accepts postponement. The recommendation is the restricted loan. Before commitment, the receiver decides that the company must keep the option to make the day-22 payout. Recommend the flexible loan. It costs 1 more whether or not the company exercises the option. Cash after repayment is 13 if it pays 5 on day 22 and 18 if it makes no payout. The original cost and cash calculations still apply. The choice and advice change.

If the restricted loan has been accepted, a new priority does not remove its condition. Advice must then compare an obtainable amendment, replacement finance or a later payout under the actual terms and costs. The former flexible offer may have expired. Return that changed feasible set through FIN.10, FIN.12 and FIN.16 instead of presenting the earlier unaccepted offer as an available solution.

### FIN.16:6 - Bias-Annotation

The receiver may prefer a simple affirmative answer, and the adviser may suppress a condition to make the recommendation persuasive. Material disagreement and the interests excluded from the chosen question need to remain visible.

### FIN.16:7 - Conformance Checklist

Trace the recommendation, its reason and the relevant alternative to what the receiver has in time. Check what the advice permits if a decisive condition fails (§4.7). Do the financial results share compatible grounds? What can the requested evidence improve, given the choices that remain and any commitment needed to obtain it? Could it justify relying on a result even if the decision stays the same? Are advice, decision and execution kept distinct?

### FIN.16:8 - Common Anti-Patterns and How to Avoid Them

Ending with “more analysis is needed” without a question that could improve the action or warranted reliance leaves no next useful move; name the required answer. Reporting only NPV hides funding conditions; state the material ones. Treating a recommendation as authorized action claims an effect it does not supply.

### FIN.16:9 - Consequences

The receiver can act on a supported result or seek the specific information, preference or decision that could change the advice or justify relying on it. The work can finish as conditional advice even when another party's consent remains unresolved.

### FIN.16:10 - Architectural Rationale

Advice becomes useful through its relation to a receiving choice. Its form and length follow that use.

### FIN.16:11 - SoTA-Echoing

[FPF C.11.DUA][DUA] supplies the appraisal of advice and demanded evidence by their receiving value. FIN.16 applies it to connected financial results, including the funding or exclusivity a proposed investigation can require. Suppose the inquiry serves only this choice and gives up an alternative without opening another. Check that the receiver with perfect information could still carry out any response plan the test would allow (§4.6). If so and the loss exceeds what perfect information could add to the remaining choice, even a free and accurate test cannot justify it. Reconsider the recommendation when its recipient or the decision changes.

[AFP's business-partnering explanation][AFP-PARTNER] connects financial analysis to business context and the receiver's decision. FIN.16 uses that professional line while making compatibility, dated feasibility and conditional action explicit. The separation of advice, available continuation and worthwhile inquiry follows C.11.DUA. A new financial premise or receiving decision reopens the affected recommendation.

### FIN.16:12 - Relations

The selected FIN methods supply the substantive financial results. [FPF C.11][CHOICE] compares available alternatives when necessary. FIN.15 guides authorized treasury execution. FIN.17 helps update a recommendation when the assumptions or facts it relies on change.

### FIN.16:End

## FIN.17 - Refresh Financial Models and Data

**Type:** Method

**Status:** Stable

### FIN.17:0 - Use this when

A new receipt date, price, contract, accounting input or operating fact may change a financial model or conclusion currently being used. Update the affected result and its conditions. If the change cannot affect that use, a supported no-update conclusion is sufficient.

### FIN.17:1 - Problem frame

The object is a financial model, projection or conclusion together with the grounds on which someone relies on it. A source-data change is distinct from a change in the described contract or actual position.

### FIN.17:2 - Problem

Updating an input file can leave the receiving recommendation stale. Rebuilding every model after any change wastes effort, while treating every assumption change as a new method choice creates unnecessary work.

### FIN.17:3 - Forces

Keep live reliance current without redoing unaffected calculations. Preserve enough connection between grounds and conclusions to identify which change matters, without maintaining an exhaustive registry of every model cell.

### FIN.17:4 - Solution

When the relevant financial grounds are adequate, the six steps in §4.1 can suffice. Sections 4.2–4.8 explain how to trace a change, update the affected account and adapt future observation.



#### FIN.17:4.1 - Short working route


1. Identify the changed fact or source. Which financial uses count for this question? If a source changed and some of its uses are unknown, trace it into the accounts and work back from the decisions in scope, including options ruled out (§4.3, [FPF A.10.1 §§4.3–4.4](https://fpf.tools/A.10.1:4.3)). Say which uses you could not check. For each use, recover the previous result and the assumptions that supported it. Where the allocation remains open, what did the earlier limit keep anyone from proposing (§4.3)?
2. Trace the consequence through affected cash dates, amounts, values, ratios, constraints and advice. Distinguish a corrected description, a new expectation, an amendment, a change in what is due under existing terms and actual performance.
3. Revise the affected model or projection with the new grounds and recompute the dependent result. Retain unchanged accounts and current supported comparisons. When the changed assumption requires a different method, return that specific choice to FIN.18.
4. Which changes, alone or together, could reverse the recommendation or alter funding, value, covenant access or the hedge amount? Check those dependencies. Correct any inconsistency introduced by the update. Compare with what each recipient still uses.
5. Return the updated model, projection or financial conclusion with its conditions for use. If the needed fact is missing, state the specific reliance limit and what remains usable.
6. Identify any continuing use or required observation. Arrange for the relevant changes to be noticed in time. A one-time calculation does not by itself require continuous monitoring.



#### FIN.17:4.2 - Identify the change before replacing the number


Recover the source, effective time and meaning of the new information. Correcting a copying error in an invoice schedule changes the recorded amount. A customer's expected payment date changes a forecast. An extension that takes effect changes the contractual due date. A rate fixing or exercise of a right under existing terms can change the amount due before anyone pays or amends the agreement. A settled, usable bank receipt changes cash and may discharge a claim under its actual terms. These changes can refer to the same invoice while requiring different model operations. Use FDM.3 to derive the contractual consequence and FDM.4 to establish what took effect.

Compare the new information with the ground previously used. Check the entity, claim, currency, units, period and whether the value is gross, net, cumulative or a movement. A cumulative collection of 60 does not add another 60 to a model that already included the first 40. A percentage stated per year cannot replace a monthly input without the appropriate conversion. A revised reporting classification may leave cash unchanged while altering a ratio whose definition uses that classification.

Establish whether the source is adequate for the current use. A sales team's revised expectation can be enough to run a liquidity scenario but cannot establish that a lender has changed its repayment date. A bank feed may establish a posting while leaving value date or availability unresolved. Obtain the specific missing interpretation where the action, the finding or its grounds depend on it. Preserve usable parts of the account instead of waiting for every description to become equally certain.

Keep an earlier forecast available when it will be used to understand error or assess a method. The current operating view should use the supported new grounds, while the earlier decision remains interpretable on what was known then. This need can be met by an existing dated forecast or retained output; it does not require duplicating every workbook after every edit.



#### FIN.17:4.3 - Trace the change to the receiving financial use


Start with the result currently being relied on: today's payment instruction, next week's cash plan, a purchase recommendation, a headroom assessment or a reported value. Follow the financial relation that carries the change. A collection delay first affects cash timing. If it requires borrowing, financing changes later repayments and perhaps tax or value. If the receipt also supports a borrowing base, its eligibility can change the obtainable draw. The consequences are coupled even if separate worksheets calculate them.

Which alternatives were set aside because of this claim? Revisit the ones whose grounds have changed (FIN.9 §4.6). If the corporation can still choose how to allocate funds, what did the limit keep anyone from proposing? Trace what tied up funds or capacity. Which projects could now go together, and when could the corporation fund them (FIN.9 §§4.1–4.2)? Follow the changed claim through the calculations that use it. Check where their results were copied into instructions or advice and which versions recipients still use. Continue from each affected result to the next use until the change no longer matters. The same claim can appear in a receivable schedule, cash forecast and collateral calculation. Those descriptions must agree about the claim while retaining their different uses. A contract amendment may also change accrued charges or security; a simple move of the cash date can leave these dependent meanings stale. Use FIN.2 and FIN.10–FIN.12 for the affected financing calculations and FDM for the position and terms.

Retain distinctions across horizons. A monthly collection total can remain unchanged when a receipt moves from the first to the last week of the month, yet an intervening payroll becomes unfunded. A long-term value can change little while the next-day settlement path fails. Conversely, a change to a distant terminal margin may alter a purchase price limit without changing the cash available for this week's payments. Materiality follows the receiving action and tolerance, not one universal percentage of revenue.

Stop tracing when a supported boundary shows that the changed ground cannot affect a further result at the required precision or use. An unchanged supplier account can be reused directly. Explain a no-update conclusion through that boundary: the renamed debtor is the same party with the same claim and timing, or the corrected historical display figure is outside the model's inputs and relied-on result. The mere absence of a visible formula link does not establish independence when someone manually copied the earlier result into advice.



#### FIN.17:4.4 - Roll actual events into the remaining forecast


Choose the observation cutoff and reconcile opening position plus actual movements to the position at that cutoff. Then forecast what remains. For cash, a receipt already in the opening bank balance must not also remain as a future inflow. For a receivable, actual settlement reduces the remaining claim only to the extent established by the terms and event. A partial payment leaves the unpaid balance and its expected dates visible. FIN.4 supplies account roll-forward; FDM.4 resolves an uncertain financial effect.

Keep the contractual date, expected date and actual date where their difference changes the result. A late forecast collection does not remove overdue status or alter a creditor's right. A payment instruction sent before cutoff can remain unsettled. Show the supported status and the usable cash consequence rather than forcing every item into either “paid” or “unpaid” when the evidence cannot support that simplification.

Replace forecasts with actuals on an explicit common basis. A monthly forecast may combine several invoices, whereas the actual source lists transactions. Reconcile the included population and any fees, withholding, returns or currency conversion before treating their difference as error. Correct a mapping defect in the description without rewriting the underlying event. Extend the remaining forecast far enough to contain the obligations created by a proposed remedy; a bridge loan is not resolved merely because its draw removes a gap inside the original horizon.

If evidence of an important event is late, use the best-supported present position with a named reliance limit. An unknown payment status may require FIN.15's recovery before another instruction is sent. A scenario can show the consequences of receipt and nonreceipt, but it does not establish which occurred. The current recommendation must retain that distinction.



#### FIN.17:4.5 - Recompute a coherent account and explain the difference


Apply the changed inputs through the owning calculation. Recalculate the dependent account, then reconcile the outputs to its financial identities: opening cash plus dated inflows less dated outflows; opening debt plus draw, accrual or amendment less repayment; or the applicable asset, claim and ownership bridge. Distinguish an inconsistent model from a model that correctly reports a shortage, negative value or breached constraint. Changing an input to make a warning disappear can destroy the information the update was meant to reveal.

Explain the movement from the earlier answer in terms the receiver can use. Separate the effect of events that have occurred, a revised forecast and a changed valuation or policy premise when those differences matter. A rate-only recomputation can isolate one change under otherwise fixed assumptions. It cannot establish that the rate change caused an observed market outcome. If the effect of changing one input depends on another, reversing those steps can change the amount attributed to each. Recalculate the intervening accounts in the stated order, including any resulting funding changes. Where the intermediate assumptions cannot hold together, show the joint effect. If you need to explain the cause or the response depends on it, test competing explanations against operating evidence and the terms in force (MA.7 §§4.2–4.3).

Reconnect shared assumptions. A new sales expectation can change variable expense, inventory provision, customer collections and tax, while a fixed capacity payment may remain unchanged. Scaling every line by revenue imports a method change without examining its grounds. If the current construction cannot express the new business relation, return the particular choice to FIN.18 or the supplying operating method. A different coefficient within a still adequate relationship can remain a routine refresh.

Compare the updated result with the same decision criterion used before, unless the authorized decision itself changed. New forecast cash does not silently revise the reserve. A reduced value does not automatically change an agreed transaction price. The refresh exposes the discrepancy and sends it to the work that can act on it.



#### FIN.17:4.6 - Test the changed path at the point where it could fail


Choose checks from the financial consequence of the update. If collection moves after repayment, inspect the cash available just before repayment and the actual replacement finance. If the value crosses the purchase threshold, check the changed cash, risk basis and relevant alternative. If an agreement changes a draw limit, recompute that limit from its actual definitions before using the facility. A balanced spreadsheet alone establishes none of those external conditions.

For an implemented model, check that the changed source reaches the intended outputs. A stale imported value, a formula overwritten by a constant or a calculation mode that leaves results unchanged can defeat an otherwise correct financial method. Compare the result with an independent small calculation or an expected limiting case where that can expose the defect. A suitable reviewer may be needed for a consequential complex model; the scale of checking should follow the reliance and uncertainty.

Reuse earlier checks where the inputs, conditions tested and grounds for the result still hold. Follow the changed calculation into the forecasts, instructions and advice that use it. Check those uses and leave unrelated valuations alone. For coupled changes, checking each altered cell alone is insufficient: their combination can create a funding gap or violate an assumption even though each isolated change appears acceptable.

If a check fails, distinguish an implementation error, an inadequate method and an adverse financial conclusion. Repair the implementation through the model's normal controls. Return an inadequate method to FIN.18. Carry an adverse but correctly computed result to FIN.16 or the relevant financial decision. These returns prevent “fixing the model” from becoming an instruction to restore the earlier preferred answer.



#### FIN.17:4.7 - Replace stale reliance as well as the model


Give the receiver the changed result, its effective basis and the consequence for the earlier instruction or recommendation. Identify the previous result that is no longer adequate where coexistence could cause action on obsolete grounds. An updated workbook stored elsewhere does not repair a payment request or investment memo still using the old amount. For an assessment, return the discrepancy and identify which dependent use it affects. Update the account, inform its holder or carry out a recovery when that work is entrusted to you or a standing duty requires it.

When a transaction is already committed, the refresh must start from that commitment. The updated result can support a proposed amendment, a plan to fund the remaining duty or a different future action. Replacing a forecast leaves the contract in force on its existing terms. Separate the instruction that can still be withdrawn from the financial effect that has already occurred. FIN.15 supplies execution and recovery; FIN.14 handles a changed protection arrangement.

A short update can identify what is now expected, which obligation still stands and what the recipient must secure by when to keep using the advice (§5). Include the affected calculation when the receiver needs to inspect it. Identify an unaffected operating contribution or valuation component when doing so prevents an unnecessary restart.

Finish when the current financial result and its actual receiving use agree, or the exact unresolved dependence is returned. A model refresh can be complete while the resulting financing choice remains open. Those outcomes should remain distinct so that a successful recalculation is not reported as restored payment capacity.



#### FIN.17:4.8 - Choose an observation rhythm that can still change action


For continuing reliance, connect observation to the time needed to respond. A weekly forecast cannot protect a same-day settlement if the decisive information arrives and the payment becomes binding between updates. For funding, resizing or stopping, trace back when the decision maker must learn of an adverse change. Include any strict cutoff. Which source could still give that warning, even if the next commitment binds early? Use event-triggered reconsideration for a material missed receipt, changed offer or new commitment when waiting for the next calendar cycle would be too late.

The source's delay limits what monitoring can achieve. A daily report built from last month's customer expectations does not create daily knowledge. If news could come too late to act, try a more timely source. Alternatively, follow the payments and possible shortfalls until a response could take effect (FIN.2). Check what funds or time you could keep in reserve through that interval and when you could use them. Limit reliance to what the information and protection can support. The financial value and burden of obtaining more timely information belong in the receiving comparison.

Avoid turning every numerical movement into a full refresh. A materiality rule can retain an adequate current result when a change is within a supported tolerance and does not cross an action boundary. Test the threshold near the boundary and under combined changes; two individually small movements can exhaust a narrow margin together. A new entity, business model or contractual structure can invalidate the rule itself. Compare with the basis still in use. A change you left out of yesterday’s advice still counts today. For each affected recipient, carry forward the net revision since the last result they adopted, retaining any intervening breach or obligation even if the total has since returned to its earlier level.

End monitoring when no further observation is needed or required, or when another process takes over the remaining work. Check for remaining uses even after settlement. Preserve the historical result needed for explanation or method evaluation. A completed one-time appraisal does not become an ongoing surveillance obligation solely because it used a model.

### FIN.17:5 - Archetypal Grounding

FIN.2's order was expected to collect 1,200 on day 28. Its draw of 43 supplied net cash 40 and was due with interest, totaling 45, on day 28. A new supported expectation moves collection to day 40; it does not amend the loan. The updated cash projection shows a day-28 gap of 45. The operating contribution before financing remains 660 if all other operating grounds are unchanged. The analyst must reconsider the financing recommendation because repayment on day 28 is now unfunded; the previous net gain of 655 cannot be retained without accounting for a feasible repayment arrangement and its cost. FIN.10 supplies that comparison. For a recipient still relying on that plan, a short update could read, “We now expect collection on day 40. We still owe 45 on day 28. To keep that repayment plan, secure 45 usable by the repayment cutoff.” By contrast, correcting a customer display name while retaining the same debtor, claim, dates and use may support no financial-model update.



#### FIN.17:5.1 - Partial collection changes the remaining account


In a separate constructed case, opening cash is 20, a receipt of 100 is expected on day 8, payroll of 70 is due on day 12 and a committed supplier payment of 20 is due on day 14. Cash must remain at least 10. No other flows occur through day 20. The original projection reaches 120, then 50 and 30, so both payments are funded.

At the end of day 8, actual collection is 60. The remaining claim of 40 is now expected on day 18; the customer obligation itself has not been amended. The updated account starts from actual cash 80. It reaches 10 after payroll and −10 after the supplier payment. It needs an additional 20 before day 14 to preserve the reserve. Keeping the original forecast receipt of 100 as a further future inflow would count cash already collected again.

An obtainable bridge can supply net 20 before the supplier payment and require 21 on day 20 after collection. With that arrangement, cash is 30 before the supplier payment, 10 afterward, 50 after collection and 29 after repayment. The original operating receipt and payments still give a closing cash amount of 30 before the new financing cost; the bridge reduces it by 1. If an offer of “20” instead deducts an upfront fee of 1 and supplies only 19, it fails the first-date reserve by 1. The actual net advance must govern the update.

Move the expected remaining collection again, to day 25. The same bridge no longer has a funded day-20 repayment: cash would be 10 before repayment and −11 afterward, a gap of 21 including the reserve. The refresh identifies a day-20 funding need. FIN.10 can help compare a later maturity or another funding path if the decision requires a remedy. Reliance on replacement finance needs evidence that it is obtainable.

Even small revisions can require a return. Suppose a payer expects to have 5 above reserve at the payment date. Two successive downward revisions of 3 each to the amount collectible by that date leave 2 and then a shortfall of 1. A rule that revisits funding only for single changes over 4 misses that shortfall. If treasury still relies on the first forecast, tell it that expected receipts have fallen by 6 and that the resulting funding need is 1. A later recovery of receipts cannot undo a payment already missed.



#### FIN.17:5.2 - A changed value premise reaches the purchase advice


Another constructed appraisal compares an immediate outlay of 100 with two annual cash receipts of 60. On a supplied matching annual rate of 10%, value is about 104.13 and NPV is +4.13. The recommendation is therefore sensitive to changes in the expected receipts and the rate.

Suppose a newly supported risk basis raises the matching rate to 12%, while an operating change reduces each receipt to 55. Rate-only recomputation on the original flows gives value about 101.40 and NPV +1.40. Applying the changed cash at 12% gives value about 92.95 and NPV −7.05. That sequential bridge explains a rate contribution of about −2.73 followed by a cash contribution of about −8.45. Changing the cash first gives 95.45 at 10%, so the cash contribution is about −8.68 and the rate contribution about −2.50. Both orders give 92.95. These intermediate valuations explain the arithmetic. Whether a change in the operation also raised the required return needs separate evidence.

FIN.5 supplies the changed return basis and FIN.4 and FIN.6 supply the altered flows. FIN.17 carries them together to the relied-on value, while FIN.16 revises the purchase advice. If the purchase is still optional, the prior positive-NPV recommendation is no longer supported at price 100. If it is already binding, the remaining decision concerns its attainable continuation; recalculating NPV cannot by itself release the buyer from the commitment.

### FIN.17:6 - Bias-Annotation

A convenient new datum can be adopted before its meaning or reliability is understood. Conversely, a model owner can protect an earlier recommendation by treating a consequential change as cosmetic.

### FIN.17:7 - Conformance Checklist

Which change does the new information establish? Have the parties amended the agreement? Did the amount due change under existing terms? Has anyone paid? Did only the forecast or description change? Does the return identify the affected uses and distinguish the reported consequence from any correction actually made? For each revision or notice entrusted to this performer, what establishes its completion or what obligation remains open? Are unaffected results still usable? Which observations are still required or needed for continued use?

### FIN.17:8 - Common Anti-Patterns and How to Avoid Them

Changing an input without recomputing the dependent financial results and reconsidering the advice that uses them can leave the recommendation based on obsolete assumptions; carry the change through to that receiving use. Rebuilding unrelated models increases work without repairing the current answer. Treating a revised forecast as lender consent changes the wrong object; recover actual agreement.

### FIN.17:9 - Consequences

The practitioner returns a current financial result or an explicit reliance limit. This can reopen a financing decision while preserving the supported operating account.

### FIN.17:10 - Architectural Rationale

Trace the changed input through the existing financial method to the comparison or instruction that uses its result. A change to the method itself calls for FIN.18.

### FIN.17:11 - SoTA-Echoing

[MA][MA] supplies purpose-qualified forecasts and account differences; [FDM][FDM] distinguishes descriptions from financial positions and events. FIN.17 adopts these distinctions to update relied-on finance conclusions. Compared with blanket refresh or input-only replacement, it traces a revision to each financial finding, instruction or recommendation still in use and checks whether the recipient can still rely on it. A changed method basis invokes FIN.18.

[ICAEW's Financial Modelling Code, 2024][ICAEW-MODEL] develops readable model flows, separation of actual and forecast data, and checks directed at possible errors. FIN.17 uses those contributions for updating a relied-on financial result and its consumers. For models implemented outside spreadsheets, retain the applicable principles and choose checks that fit that implementation. Actual financial terms and effects remain supplied through FDM and the direct FIN Methods; MA.4–MA.6 supply account and forecast meanings. MA.7 explains the choice of intermediate comparisons and the limits of assigning differences to their causes. A changed model assumption, contractual condition or receiving use can reopen the refresh.

### FIN.17:12 - Relations

FIN.17 refreshes the models, projections and conclusions used by the other FIN methods. FIN.18 handles a needed method choice, while FIN.16 returns changed advice. The appropriate MA or FDM method supplies a newly unresolved source account.

### FIN.17:End

## FIN.18 - Choose Whether and How to Change Corporate-Finance Methods

**Type:** Method

**Status:** Stable

### FIN.18:0 - Use this when

The present valuation, forecasting, exposure or treasury method may no longer fit the financial work, or a different method may improve the result enough to justify changing practice. Compare the method variants on that question. A changed input value within an adequate method belongs in FIN.17.

### FIN.18:1 - Problem frame

The object is the choice or improvement of a corporate-finance method for a stated use. A new spreadsheet, model implementation or training session can support that method, but adopting the tool does not establish better decisions.

### FIN.18:2 - Problem

A more sophisticated method can improve an average error while missing the cash shortages that matter. A familiar method can persist after its assumptions no longer fit the business. A broad research programme can displace a useful bounded repair.

### FIN.18:3 - Forces

Improve decision quality while accounting for data, skills, explanation, operating cost and delay. Use relevant current knowledge without equating novelty, complexity or source prestige with demonstrated improvement.

### FIN.18:4 - Solution

With adequate financial grounds, the six steps in §4.1 can suffice. Sections 4.2–4.8 explain how to construct and adapt the comparison.



#### FIN.18:4.1 - Short working route


1. State the financial result sought and the current limitation or attainable gain. What decision or outcome could change?
2. Compare variants that differ in how they produce the financial result, including continued use or a smaller repair. Recover the relevant current professional or research contribution and its conditions; a task syllabus establishes repertoire, not method effectiveness.
3. Choose a comparison appropriate to the claim. For forecasting, use information available at the forecast date and periods withheld from method selection when estimating predictive performance. Include errors that change cash or action even if the average error is small. Test what action the forecasts permit and how earlier responses affected the observations. For valuation or exposure, compare assumptions, limiting cases and decision reversals on the relevant objects. For payment procedures, include recovery when the result of the first instruction is still unknown (§4.6).
4. Include implementation, data, explanation, review, runtime and participant burdens. Derive what each procedure permits from its inputs and rules (§4.6). Provide for any required trial (§4.7). For a remaining question about performance, check existing evidence and weigh the further gain a trial could deliver against its full cost and delay using [FPF C.11.DUA][DUA] as needed.
5. Return the comparison or recommendation within its supported conditions. If choosing the method is part of your remit, select it for those uses, propose a bounded trial or continue the existing method. Preserve unresolved claims.
6. When implementation is entrusted to you, make the adopted change usable in the finance procedure and explain when to reopen it. FIN.17 updates the affected models; FIN.20 addresses transmission and continued use when those become the problem.



#### FIN.18:4.2 - Identify what a method change could improve


Begin with the financial result to improve and what the proposed change could contribute. A forecast repeatedly missing a payment gap, a valuation using a financing policy unlike the actual one and an execution process that cannot distinguish a failed payment from an unknown outcome are different difficulties. Recover the expected financial use and the condition under which it fails or could improve. FIN.17 can correct changed inputs within an adequate construction; FIN.18 becomes useful when the construction, selection rule or operating procedure itself needs comparison.

Distinguish a method's limit from missing or incorrect inputs, faulty implementation and failure to use an adequate result. A collection model receiving obsolete customer data may improve most through a timely source. A sound forecast overwritten with a negotiated target needs attention to its use through MA.6, MA.9 and FIN.20. A model that describes monthly totals when the action depends on next-day balances may need a different temporal construction. These diagnoses lead to different repairs even when the visible symptom is the same unexpected cash shortage.

A supported limitation need not wait for repeated losses. A new acquisition can invalidate a model's population or make an instrument assumption visibly inapplicable. A prospective new method can also offer a useful gain while the current method remains adequate. State the evidence and scope of that possibility without describing an unobserved failure as actual. The comparison should retain continuing the supported practice as a serious alternative.

Define success in the financial work. Fewer late funding requests, a more defensible price threshold, an exposure estimate that fits the current business or faster recovery of an uncertain transfer can be useful gains. A smaller numerical error, a faster workbook or more sophisticated software is valuable only through the contribution it makes and the cost it requires. Several gains can matter without being combined into one invented score.



#### FIN.18:4.3 - Form alternatives that differ in the way they answer the problem


If you have no proposed replacement, follow the present method to the point where it fails, takes avoidable work or limits a further gain (§4.2). Try changing what it uses or does there. If the method still works, trace an additional benefit back to what would have to reach the user earlier or in a different form. For a missed payment warning, work back from the bank’s cutoff to the first usable sign of a shortage. Describe what changes in each candidate, including the data, financial relationship, estimation rule, horizon, decision rule or execution procedure. Retain a smaller repair and the current method when they remain feasible. For a near-term cash question, alternatives might combine confirmed due payments with customer-specific collection expectations, extrapolate historical aggregate receipts, or use a statistical estimate supplemented by separately identified large events. Their different information demands and failure modes matter more than their software labels.

Read relevant developed professional or research treatments for how the proposed operation works, when it is appropriate and what its examples leave unresolved. A catalogue of treasury tasks shows that forecasting matters; it does not establish how well a particular forecast serves a payment decision. A successful vendor demonstration on selected data establishes neither transfer to the corporation nor the operational availability of its inputs.

Use the supplying Methods. FIN.4 and MA.5 construct accounts and operating forecasts; FIN.5–FIN.8 explain valuation grounds; FIN.13–FIN.14 distinguish measured exposure from protection choice; FIN.15 guides authorized execution and recovery. A missing input or provider can prevent the method from being used. Distinguish an estimator comparison from a change to the whole working arrangement. For the estimator comparison, hold the available information constant. When a candidate deliberately adds a data source or collection operation, compare that obtainable arrangement with its added work and cost; private information available only to the evaluator cannot support the operational claim.

Keep combinations available when the problem warrants them. A simple routine for ordinary receipts plus explicit treatment of a few large uncertain payments can outperform replacing the entire process. Qualify which cases use each part and how their outputs combine without counting the same receipt twice. A useful local variant need not become the corporate default for unrelated businesses.



#### FIN.18:4.4 - Compare forecasts on the information and horizon actually available


Define the forecasted quantity, observation cutoff and action horizon before measuring performance. Tomorrow's usable bank cash, next month's receipts and annual operating profit have different data and loss consequences. Use comparable entity and currency boundaries and the same forecast horizon. Reproduce the information available to each candidate at the forecast date; hold that basis constant when the claim concerns the estimator alone. Include data publication and processing delays; a value dated before the forecast origin can still have become available afterward.

Separate construction and selection from the periods used to estimate future predictive performance. Repeatedly choosing variants because they perform best on the same supposed test period uses that period for selection. Reserve a later or otherwise suitable comparison that remains outside that tuning, when the intended claim needs it. For time-dependent data, reproduce the passage of information: fit using the earlier observations, forecast the required horizon, then compare with what subsequently occurred. Repeat at suitable forecast origins rather than randomly giving a model later outcomes as training information for an earlier forecast.

Compare with a credible simple reference. A last-observation, seasonal or existing operational forecast may be useful depending on the quantity. The reference should express a plausible available continuation; a deliberately weak baseline inflates the apparent gain. Retain the old method's manual adjustments and their costs if they form part of how it would be used.

Examine more than one summary where the financial use needs it. Average absolute error can express typical magnitude in the same units. Signed errors reveal a tendency to overstate or understate, although offsets can hide large individual misses. Percentage errors become unstable around zero, which is common for net cash. Evaluate the times, entities and operating conditions that matter to the decision. A pooled improvement dominated by large entities can coexist with failure in the paying subsidiary.

For interval or probabilistic forecasts, compare the stated probabilities with subsequent observations over adequate comparable cases, and examine the size and location of the intervals or tails. A very wide interval may include almost everything while giving little useful funding guidance. A small test sample can expose a defect but rarely establishes stable tail probabilities. Keep the resulting claim narrower when the evidence cannot support reliability across rare shortages or changed business conditions.

When comparing central prediction intervals at the same nominal coverage, the Winkler score charges the width plus a penalty for missing the observation. For nominal coverage 1 − α, with 0 < α < 1 and equal tail probabilities, add 2/α times the distance to the nearer endpoint if the outcome lies outside. Compare average scores on the same observations and scale. Lower is better on this criterion. Check misses below the interval separately when those threaten payment. The score gives equal penalties for equal misses on either side, while treasury can face very different costs (§4.5).



#### FIN.18:4.5 - Evaluate the action implied by the prediction


Run the proposed forecast through the actual funding or protection rule, including lead time, capacity and cost. A lower error is not enough if both forecasts trigger action after the bank's deadline. A signal that correctly predicts a shortage still needs an obtainable amount of finance and a repayment path. Conversely, a conservative signal can avoid a shortage while creating frequent unnecessary draws, collateral calls or idle cash.

Separate a missed adverse event from a false signal, and identify their consequences. The cost of missing payroll can differ greatly from the cost of reserving an unused facility. Those costs and governing constraints determine the useful trade-off; a general accuracy percentage cannot supply it. Where consequences cannot responsibly be reduced to money, keep the relevant failure criterion alongside financial costs.

For a comparison of forecasts under one decision rule, give each forecast the same starting position and attainable responses. When comparing complete procedures, include any response that one procedure makes available, what enables it and its cost. Follow the chosen interventions into later cash. Historical cash may already include emergency borrowing triggered by the old forecast. Recover the cash before that intervention to compare the forecasts, or identify the conclusion the available records support.

What would have happened without the old response? For an emergency draw, remove its proceeds, charges and repayments at their dates if the other flows would have stayed the same. If it kept a supplier operating, later receipts may depend on it. If the old forecast prompted a discount for early payment, deleting the discounted receipts cannot tell you when those customers would otherwise have paid. Use FIN.3 §4.2 and MKT.10 §4.3 for a supported comparison. If the evidence only bounds the missing cash path, test whether the choice holds across those bounds. If the choice changes within those bounds, can both cash paths actually occur under the terms and evidence? A wide bound can admit combinations no customer or supplier could produce. Narrow it where possible and report what remains open.

Test whether a simpler change to the decision rule closes the problem. A different trigger, a prepared response to a named large receipt or a more appropriate reserve can sometimes improve action without a new estimator. A change to the required reserve or decision authority needs the decision specified by the applicable rules. Compare the cost of that alternative rather than treating every missed shortage as evidence for a more complex model.



#### FIN.18:4.6 - Use a comparison that fits valuation, exposure or execution


For valuation methods, there may be no directly observable “true value” against which to score prediction error. A transaction price includes the actual parties, bargaining, rights and market conditions. It cannot by itself certify every valuation premise. Compare whether the method answers the receiving question with compatible cash, risk and financing assumptions. Use the limiting cases, claim bridges and changed-condition comparisons in FIN.5–FIN.8 to expose an assumption that reverses the action.

A method can be unsuitable before arithmetic begins. A perpetuity model cannot describe a finite asset merely by making the growth estimate more precise. A constant-leverage return construction and a fixed-debt construction can give different results because their policies differ. If software selects the financing policy, trace the choice to the rule it applies. Who authorised that rule for this decision and who can revise it? Return an unresolved policy to the financing decision or maintain conditional values (FIN.11 §4). Choosing whichever calculation makes the acquisition attractive supplies no financial ground for the method.

For exposure, match the modeled outcome and horizon to the decision, and examine stability under changed quantities, timing and business mix. FIN.13 supplies the distinction between contractual calculation and an estimated operating response. A sector coefficient on annual market value does not become a next-week cash coefficient through improved statistical fit. For protection, FIN.14 compares actual residual exposure, collateral and rights; a new valuation engine cannot cure a contract whose quantity is wrong.

For execution procedures, compare the ability to obtain the required effect and recover exceptions under actual provider and mandate conditions. A faster instruction path may add duplicate-payment or settlement risk. Check the required effect in ordinary use and the exceptions that can change the decision, including an unavailable provider or an unknown result. A prototype can establish that a procedure can be performed in its test setting, while live performance and authority remain separate questions.

For a missing acknowledgment, follow each instruction through what may already have happened and what could still take effect. Who can still issue or change an instruction? What could that decision maker establish before acting? Test the same response against every outcome they still cannot distinguish. If the provider can determine the final shortfall and has authority and funds to settle just that amount in time, a single conditional instruction may work. If no common response works, establish which outcomes need different responses and what timely evidence or change in service could enable them (FIN.15 §4.6, FDM.4 §4.4). Include the possibility that no further reply arrives. Keep unresolved obligations and the money they may still need in the comparison.

For a claim about what the procedure allows, start with what each performer will have in time, including training and help. For one usable procedure, show how each authorised participant or service can select its next instruction using only information available to it in time. Check that those instructions together meet the promise through every outcome covered (§4.6, FIN.9 §4.3). To rely on any instruction the procedure permits, check them all. A single permitted sequence ending in failure defeats that broader assurance. To rule out every way to meet the promise, show where each would fail. An independent reconstruction can check this argument. For actual performance, examine existing work and outcomes first. Where a question remains, select a comparison that can answer it, such as historical replay, a shadow calculation or a trial (§4.7). An algebraic identity alone cannot establish a live operational benefit.



#### FIN.18:4.7 - Include the work needed to obtain and sustain the gain


Estimate the data collection, preparation, specialist judgement, explanation, review and ongoing operation required by each alternative. Who can supply the information when needed? What other finance work would they have to set aside? A method that saves the analyst an hour while imposing several hours of collection work on every subsidiary has moved part of its cost. A provider's availability, retention of required data and ability to recover when the service fails can alter the usable method.

Separate initial transition from recurring burden. Training and parallel running may be worthwhile for a repeated use but excessive for a one-time small decision. Compare over the horizon on which the gain can actually be obtained. A supposed long-term saving needs enough continued use to recover the change cost. Include the cost of preserving a necessary fallback and explaining the new result to its receivers. When the gain sought is time for other work, compare each person’s duties under both schedules, including setup. Match the released intervals and qualifications to the work that needs cover (MA.10 §4.2.1). Total effort can rise while the person needed at a deadline becomes available (§5.3). To claim a payroll saving, use the applicable pay terms to establish which payments decrease and when, allowing for any cost of cover (MA.2 §4.3).

Provide for any trial required on its own terms. For an additional trial, identify what the reasoning and existing evidence in §§4.4–4.6 leave open. Compare what its results could change in the choice or its grounds with the cost and delay. For a required or worthwhile trial, specify the cases, information available at the time, support and how the result would be used. A shadow run can compare forecasts without automatically changing live payment instructions. An authorized live trial must retain the constraints that protect the actual financial work; testing a new method is not permission to bypass them.

A useful trial can end in adopting a narrower use, retaining the incumbent, repairing a missing input or stopping the candidate. Avoid a design that can only produce another request for research. Use C.11.DUA when the expected value and burden of further inquiry itself need comparison. A weak result should qualify the proposed claim rather than create an obligation to keep testing indefinitely.



#### FIN.18:4.8 - Make the selected method an obtainable way of working


In the assessment, state which operation the evidence supports, its suitable uses and the conditions that would make it unsuitable. Give the inputs, preparation, judgement and tool support the performer needs. If the adopted change is yours to implement, update the working procedure and use FIN.17 for the financial results affected. A new model in an unused folder is not an implemented finance method.

Carry the choice into its receiving advice. Explain why an output may differ from the earlier method and which differences are expected consequences of the new construction. Retain comparable earlier results where they help establish whether the change works. Avoid switching methods halfway through a decision comparison without recomputing the alternatives on an adequate common basis.

Specify a fallback proportionate to the ongoing use. It may be the adequate incumbent, a restricted manual calculation or a temporary reliance limit while a missing input is restored. Check the skills, information and time available. For each payment remedy, work back from the required receipt through the provider’s cutoff and the time to prepare, approve and submit. Allow for any earlier deadline to obtain a trace, stop an instruction or get an authorized decision. By when must the team put the unresolved risk and available responses before those authorized to act? If they must decide together, can each still take part and can the decision still reach the provider in time? Compare procedures on whether they preserve that choice (§4.6). FIN.20 becomes relevant when participants need help learning, recognizing or retaining the chosen operation; FIN.19 handles an arrangement that makes its inputs or decisions unavailable.

Reopen on a supported new failure, a changed business or provider condition, or a materially better attainable alternative. Continued success can justify retaining the method without repeatedly proving it best against every newly advertised tool. The conclusion belongs to the declared use and evidence, so a useful local improvement can coexist with an unresolved claim of broader superiority.

### FIN.18:5 - Archetypal Grounding

In a constructed comparison, a cash forecast triggers action when predicted closing cash is below a reserve of 5. Four withheld periods have actual closing cash 20, 2, −8 and 15. Method A predicts 18, 12, 4 and 16; method B predicts 16, 3, −3 and 13 using only information available at each forecast date. A flags the third shortage but misses the second; B flags both. These four cases show which shortages each method flagged. A conclusion about performance beyond them needs evidence that applies to that use. If B requires a costly new daily data collection, compare avoided funding failures and unnecessary actions with that burden using adequate available grounds. Use a bounded trial when its attainable answer justifies its cost and delay.



#### FIN.18:5.1 - Continue the forecast comparison through the actual funding rule


The four periods above are independent constructed decision windows. Their actual closing cash is measured before any funding action taken in response to the forecast. A's absolute errors are 2, 10, 12 and 1, for an average of 6.25. B's are 4, 1, 5 and 2, averaging 3. B has the smaller average here, but its predictions of 3 and −3 are still above the shortage outcomes of 2 and −8. Borrowing only the predicted amount needed to reach reserve 5 would leave cash at 4 and 0 in those two windows. Correctly flagging a shortage has not established an adequate funding amount.

Suppose instead that the actual available response in each independent window is a net draw of 15 before the payment cutoff, used whenever predicted cash is below 5. The full cost of a draw over that window and its repayment is stipulated as 1, paid at repayment after the measured closing time. The forecast arrives in time, repayment is separately feasible, and no other effect differs between methods. A draws in the third window, bringing its actual cash there to 7, but misses the second window's shortage of 3. B draws in both, bringing cash to 17 and 7.

For this comparison only, assign an additional financial loss of 9 to a missed shortage; all relevant costs are included without overlap. A's response cost is 1 + 9 = 10, while B's is 2. If B's extra data and operating burden costs 5 over these four uses, its total is 7 and the gain over A is 3. If that burden is 9, B's total is 11 and the apparent gain disappears. The assumed loss, available line and repeated-use horizon are part of the decision, not universal forecasting weights.

Now add a different operating condition: a necessary source for B becomes available only after the draw cutoff. Its statistical accuracy no longer establishes this funding result. A timely simpler procedure may be preferable, or B may remain useful for another horizon. Four selected windows still cannot establish general performance; for an optional trial, compare what its answer could add to the adoption decision or its grounds with what it would cost. Carry out any trial still required.



#### FIN.18:5.2 - A policy difference calls for qualification before a new default


Consider the policy question already developed in FIN.5. A corporation comparing an annual market-value debt-share policy with a finite fixed-debt schedule has two different financial strategies. The matched annual-policy case gives NPV about −0.13, while the stipulated finite-debt alternative gives about +2.49. Selecting the latter calculation because it is positive, then keeping the annual policy in the actual financing plan, combines incompatible grounds.

Retain the method matched to the financing policy under consideration and carry both conditional strategies to the financing choice if that choice remains open. Implementing both formulas lets the software support the comparison. Choosing the policy requires a further decision or rule. Who supplied it and who can change it? Once the financing strategy and risk/tax grounds are supported, FIN.17 recomputes the relevant appraisal and FIN.16 returns the changed advice. A specialist valuation method is needed only when the actual case exceeds those supported constructions.



#### FIN.18:5.3 - Choose a payment procedure and keep an executable fallback


In a constructed treasury case, four weekly batches each contain twenty payments of 5. Each payment must reach its creditor by 16:00. A qualified cash plan supplies usable opening cash of 130 for each batch and reserve 20 throughout; the intervening funding is already provided. The incumbent procedure enters instructions individually in the bank portal. The proposed procedure imports one prepared payment file. The same provider, approved beneficiaries, account limits and distinct initiator and approver govern both. In this case the provider must receive valid instructions before 12:00 to assure delivery by 16:00. It supports inquiry by instruction identity and can confirm cancellation of unexecuted instructions. These are supplied conditions, not assumed properties of every payment service.

Apply FIN.15's controls to both procedures. Individual entry requires checking each entered instruction against its authorized source. File import requires checking the source version, every beneficiary and amount, the item count and total, then obtaining the separate approval. Both retain instruction identities and reconcile actual receipt and charges. Stipulate 80 preparer minutes plus 20 approver minutes per ordinary manual batch, versus 25 plus 15 for file import, including routine reconciliation and keeping the manual fallback usable. Their elapsed times from source availability to the provider’s receipt of valid instructions are separately stipulated as 100 and 40 minutes; reconciliation of the later settlement follows. With the approved source available at 09:00, both fit before the cutoff.

The provider charges 2 for each executed manual batch and 1 for an imported batch, with no setup or additional recovery fee. These charges come on top of the 100 delivered to creditors, leaving cash of 28 or 29. Import requires 120 person-minutes of initial preparation, training and rehearsal. Across four ordinary uses, manual entry takes 400 person-minutes and costs 8 in fees. Import takes 120 + 4 × 40 = 280 person-minutes and costs 4 in fees. It releases 55 preparer minutes and 5 approver minutes per use before the one-time effort is counted. Those 120 net person-minutes answer the question about total labor. Treasury also wants to cover already assigned work. Match its times and qualifications to the time each person will actually have free, including setup duties. If that match is established and controls, deadlines and reserve hold, import serves both purposes. If a change in pay is claimed, compare each person’s paid duties and any cover under the two schedules (MA.10 §4.2.1). Payroll can remain the same.

Make that selection obtainable before the first payment day. The existing authority permits both procedures. Reserve the 120 minutes with the actual preparer, approver and support person; configure the permitted access and import format; and rehearse an ordinary file, a wrong beneficiary or total, and a lost response without submitting live payments. A discrepancy must stop release. The performer must be able to retrieve the original identities, inquire through the supported provider route and distinguish accepted, executed, cancelled and unresolved items. Retain the portal access and trained participants needed for the fallback. If these conditions are not met, continue the adequate manual procedure.

Now exercise the unknown-outcome branch. The imported instructions receive no usable response at 09:40. The operator preserves their identities, continues to reserve cash for their possible execution and inquires; the silence does not establish failure. Suppose that by 10:00 the provider confirms all twenty unexecuted instructions cancelled and unable to execute later. The unchanged payment source can then be entered manually, separately approved and delivered to the provider by 11:40, leaving cash 28 after settlement and charges. In this case a cancelled import incurs no fee. This is a feasible fallback because both the original instructions' status and the remaining time are known. For a partial result, retain settled amounts and establish the status of each remaining instruction. Replace only a supported unpaid amount whose original instruction can no longer execute. If status is still unknown at 10:20, the full 100-minute manual route can no longer be promised before cutoff. Sending the original total again while it might still settle risks paying twice.

When must the team involve the decision maker? Suppose only the treasurer may request an expedited trace. The provider must receive that request by 10:05. Allow 15 minutes to reach the treasurer, decide and get the request through. The team must raise the missing response and its consequences by 09:50 to keep that option open, even as routine inquiry continues. A timely request still leaves the result open. Test when the answer arrives, which instructions it resolves and whether the team can complete the remaining work in time. If neither a reply nor a response valid without one is assured in time, the procedure cannot guarantee timely payment on the evidence given.

The times, charges and provider responses are premises of this comparison. To judge live reliability or the time spent on exceptions, use available experience or a trial that can settle that uncertainty. With only one use remaining, import takes 160 person-minutes against 100 for manual entry and saves 1 in fees. If the commission requires lower total labor, retain manual entry on those grounds. If a particular employee must be free during the payment window, identify who can do the earlier preparation and whose time is released at the cutoff. Import can meet that requirement even on a single use. Reopen the choice when the workload, mandate, provider support or usable fallback changes.

### FIN.18:6 - Bias-Annotation

A method developer can select favorable cases, leak future information or optimize a convenient metric. Evidence from one corporation or market condition may not support another use.

### FIN.18:7 - Conformance Checklist

Is the difficulty clear, and what financial result or action could improve? Do the alternatives differ in how they address it? Are they compared on relevant cases and information? Does the evaluation include consequential errors and total burden? Is the claimed improvement no broader than the evidence, with a usable continuation or trial outcome?

### FIN.18:8 - Common Anti-Patterns and How to Avoid Them

Choosing by training fit rewards knowledge of the answer; preserve the information boundary. Equating a new tool with a changed financial method hides what actually improves. Before seeking another study, identify what its findings could add to the decision or its grounds and whether that gain justifies the work.

### FIN.18:9 - Consequences

The finance practice gains a qualified method choice, useful repair or bounded trial proposal. It can reject an attractive but costly innovation while retaining a supported simple method.

### FIN.18:10 - Architectural Rationale

Method development is governed by the financial problem and the result it must improve. Keeping it separate from data refresh makes the method’s assumptions available for comparison without turning routine updates into research.

### FIN.18:11 - SoTA-Echoing

[MA's forecasting contributions][MA] make purpose and consequential differences central; [FPF C.11.DUA][DUA] relates demanded inquiry to its receiving value. FIN.18 applies these ideas to current finance methods and relevant professional sources. It rejects novelty or fit alone as a selection rule; a new failure or materially better attainable method reopens the choice.

The online third edition of [Hyndman and Athanasopoulos, Forecasting: Principles and Practice, §5.8][FPP-ACCURACY] distinguishes genuine forecast errors from fitted residuals and explains several error measures. Section 5.9 gives the interval score. [§5.10][FPP-CV] develops evaluation at successive forecast origins and the relevant horizon. FIN.18 uses those information boundaries to compare forecasts and follows each forecast through the response treasury could actually make in time, its funding effect and its cost (§4.5). When the old response changed the observed cash, the comparison also requires evidence about what would have happened without that response (§4.5). The direct FIN Methods supply the distinct valuation, exposure and execution comparisons, while C.11.DUA supplies the decision about additional inquiry.

### FIN.18:12 - Relations

FIN.17 applies the selected method to relied-on models, FIN.19 reconciles cross-practice effects and FIN.20 addresses continuing use. The direct FIN method and its current domain sources supply the substantive calculation being improved.

### FIN.18:End

## FIN.19 - Reconcile Simultaneous Corporate-Finance Work Across Claims and Horizons

**Type:** Method

**Status:** Stable

### FIN.19:0 - Use this when

Investment, treasury, financing and distribution work each appears reasonable, but their combined commitments conflict or their models describe different situations. Reconcile the actual work and constraints. If a common cash account and allocation within existing authority resolve the conflict, finish there. Compare changes to the organization of the work when that arrangement still prevents the required result. A single disputed cash figure can go directly to FIN.2 or FIN.4.

### FIN.19:1 - Problem frame

The object is the organization of simultaneous corporate-finance practice around actual claims, decisions and horizons. Work overlap, ownership of money, model use, provider dependence and authority are different relations. Trace the relations that explain why the commitments conflict or why the accounts appear to disagree.

### FIN.19:2 - Problem

Two teams can allocate the same available cash while each model passes its local test. Centralizing every decision can remove that conflict at the cost of delay, while merely drawing more views leaves the competing commitments intact.

### FIN.19:3 - Forces

Preserve useful local expertise and speed while making joint constraints effective. Repair a real conflict without moving an unseen burden to operations, counterparties or another time horizon.

### FIN.19:4 - Solution

When the financial grounds are adequate, the seven steps in §4.1 can suffice. Sections 4.2–4.8 explain how to link financial commitments, compare changes to the work and follow their effects.



#### FIN.19:4.1 - Short working route


1. Identify the financial decision, the parties, the relevant positions or commitments and the dates that matter. A claim, decision record or dated cash position may settle the question. For a later payment, include material intervening receipts, claims and limits on use. To establish which action occurred, use evidence that identifies it. For a proposed arrangement, state the conditions under which the money will be available.
2. Recover the relations needed to explain the conflict. Distinguish which work overlaps, which entity owns or owes the money, which model describes it for which use, which decisions constrain another, and which provider or capability makes action possible.
3. Reconcile the material dates, baselines and claim meanings. Check which claims the accounts describe and how people use the figures. Two copies may serve the same purpose. When one account is to replace another, vary something the proposed substitute omits while keeping its figures fixed (§4.3). For a monthly total used in place of a daily forecast, try moving a receipt past a payment within the same month where the terms allow. If this could leave a bill unfunded, recover the dates (§4.3).
4. Resolve the financial question at its source. If two accounts describe different rights, quantities or dates, recovering those terms can reconcile them. When the parties really draw on a common dated limit, use FIN.2 and FIN.9 to establish who can allocate or reserve the funds and when. A feasible allocation can settle known payments. If participants retain independent rights to commit funds, establish how the allocation can meet the permitted combinations by the time each commitment binds. For a commission to relieve a remaining conflict, construct and compare changes to the commitments, their timing, the financing or the allocation of decision rights. Follow the cost and consequences for each party.
5. Compare the conflict and burden under each alternative. Use FIN.9 for capital combinations, FIN.2 for payment timing, FIN.12 for access and FIN.16 for the resulting advice as needed. Examine moved delay, risk, reporting effort, authority burden and loss of useful local information.
6. Select or propose the needed change under the actual authority. Counting assigned work, rescheduling it or allocating resources within that authority can use [Operations Management (OPS)][OPS]. A change to organizational responsibilities or decision rights calls for [Organization Change Engineering (OCE)][OCE]. State what each participant now needs to know or do and the result that would show the conflict is resolved. Stop adding views when they cannot change the requested finding, decision or its grounds.
7. Reopen when a new entity, horizon, commitment, provider or observed occurrence changes the conflict. Use FIN.20 only when transmission or continued use of the arrangement becomes the question.



#### FIN.19:4.2 - Recover the conflict from work that can actually occur


Start with the disputed commitment, payment or allocation and the result it threatens. For an event that has occurred, identify the parties and their decisions from the transaction and authority records. Follow an occurrence directly if those records leave a difference that matters. A treasury procedure may call for a common forecast even though the investment team committed before receiving it. A forecast received too late can be excluded as a ground for that decision. If several forecasts were available, use evidence of which forecast the team relied on before attributing its choice to one.

For a funding decision before payment, a complete dated account can suffice. Check that the payments fit together. Under the available authority, can all the payers obtain and use the funds in time after allowing for the other commitments drawing on those funds (§§4.3–4.4 and 5.2)? To establish later that the debts were discharged, use the applicable settlement records.

Recover the participants by what they contribute to this result. The operating unit may know the likely receipt date, central finance may compare capital uses, treasury may obtain funding and the party authorized to release a payment may be different again. Contributions can overlap in time, and the same participant can make several of them. Their relationship is not necessarily a hierarchy or a compulsory sequence of departments.

Name the financial constraint before the organizational remedy. If the problem is only that two models use different bank opening balances, a reconciled position may be enough. If both use the same balance but each can irrevocably allocate it without seeing the other, the decision arrangement itself matters. These cases require different changes even though both may appear as “poor coordination.”



#### FIN.19:4.3 - Reconcile claims, views and horizons without erasing their uses


Identify which legal entity owns the balance, owes the payment or has the right to draw. Consolidation can cancel an internal claim for reporting while the entities still need actual settlement or financing. A group net cash figure does not establish the paying entity's access. Recover transfer restrictions, timing, currency conversion and the terms of internal support when they affect feasibility. FDM supplies the actual position and party relations; FIN.2 and FIN.12 supply paying capacity and action-specific access.

Next reconcile descriptions of the same subject. Two workbooks can represent one loan, with one showing principal and another accrued interest. Determine whether their values conflict or answer different questions. Agree the meaning, source time and transformation needed for the joint use. A common definition does not require every local model to carry identical detail. A daily settlement view and a monthly planning view can both remain useful if the transfer preserves the dates needed by each receiver.

Make the loss from aggregation concrete. Monthly net inflow can conceal a payment before a receipt, and a multicurrency total can conceal the need to obtain one currency. A project budget can show the eventual net cost while treasury must fund the gross consideration before acquired cash becomes available. Expand the account only where the lost distinction matters to the finding, commitment or action. More detailed reporting of an unrelated balance adds work without resolving the conflict.

Retain uncertainty consistently. A local forecast range and a central single planning case should not be treated as two observations of actual cash. State which conditional case the shared commitment uses, what protection it relies on and how a different realization will be handled. FIN.13 supplies exposure or scenario construction when needed. Agreement among reports can still rest on the same unsupported premise.



#### FIN.19:4.4 - Make the shared constraint govern commitments before they bind


Construct the common dated account with existing obligations, protected amounts and the proposed additional uses. Include commitments that have not yet appeared as cash payments: an accepted purchase, declared distribution or binding derivative can already constrain future money. Keep a proposal distinct from an actual obligation so that the account does not either omit binding work or reserve funds indefinitely for every idea.

Find when each proposed use binds the corporation or becomes costly to reverse. Establish how the money needed by the commitments can be available at their payment dates. If teams may independently commit the same unallocated money, arrange timely reservation or a decision by someone who can resolve competing requests before commitments bind. Alternatively, authorized envelopes whose combined limits fit the dated resources let each team work from its own balance. Check which commitments each party can still make. A requirement to obtain approval before spending can withdraw a choice already promised. Establish any needed change in rights before relying on that restriction (FIN.9 §4.3). Once commitments bind, a shortfall calls for an obtainable remedy.

Use existing allocation authority first. Two proposals drawing on the same remaining 20 need one feasible combination, not two separate affordability approvals. FIN.9 compares the capital uses and interactions; FIN.2 tests dated payments; FIN.21 assesses retention or payout where relevant. The authorized allocator can choose, defer, resize or seek obtainable finance within the actual rules. If that resolves the conflict, return the financial decision and keep the organization of routine work.

An operational way to make the limit effective can be simple. Before making an exceptional commitment, its performer obtains the current shared amount and ensures that the accepted use reduces what is available for the other proposals. The update and confirmation must occur before another participant relies on the old amount. An existing reliable procedure may already do this. A central spreadsheet that everybody can read but nobody uses at commitment time does not.

Release a reservation to the extent that the proposal can no longer bind and no obligation remains. On acceptance replace the corresponding reservation with the obligation. Do this once, including for partial acceptance. If a party could have accepted in time and notice may arrive later, the deadline alone does not establish how much is free. What can the next party commit while either outcome is possible? Check that one commitment now will leave a funded response in each case, using only the information available at each later choice. If the answer depends on acceptance, obtain timely evidence, secure cover or defer the new commitment where permitted. Reconcile actual effects through FIN.15 and FIN.17.



#### FIN.19:4.5 - Compare genuinely different arrangements when allocation alone is insufficient


If no participant can settle the cross-unit choice in time, identify the missing decision or supplying contribution. It may be a limited allocation right, a timely source, an available performer, a common provider or an agreement between entities. Avoid assigning every failure to the absence of central control. A central approver with no current information or time to act can become a new constraint.

Compare arrangements that change those relations in different ways. One may centralize the exceptional allocation while retaining local forecasts and routine payments. Another may grant bounded envelopes whose combined limits fit the common constraint. A third may centralize execution to obtain service efficiency while leaving the underlying commercial decision local. Additional committed finance can change the constraint without changing decision rights, but it also creates cost, service and permission requirements. These alternatives are meaningful only with actual obtainable conditions.

For each arrangement, explain who obtains the necessary information, who can commit which funds, when someone else must contribute or consent and what the participants can still do if information, consent or funds fail to arrive in time. Include the result expected from an external provider. Use OCE for a needed change to positions, assignments or enabling authority; FIN.19 supplies the financial problem and the arrangement comparison that the organizational work must address.

A common system can support an arrangement without determining it. Installing a treasury platform does not decide which subsidiary must release a balance or who may change an investment commitment. Conversely, a supported arrangement can sometimes work with the existing tools. Compare the information and action the system would make possible, the necessary operating work and the fallback if the provider or connection fails.

Keep the public rules and conditions that constrain the choice. Finance can propose a different delegation or internal support arrangement; the appropriate authority must make it effective. The proposed holder of a decision right can exercise it only after the authorized change takes effect.



Distinguish this work arrangement from the financial relations it administers. If the needed change is which entity borrows or lends, how cash reaches the payer, or which entity guarantees a loss, obtain the financial construction through FIN.23. Use that result here to determine any corresponding information, decision and execution work. A new allocation right alone cannot create an intercompany loan; an adequate loan need not require redesigning the finance organization.

#### FIN.19:4.6 - Compare the burden that each remedy moves


Trace a local gain to its other consequences. Centralization may reduce duplicated bank negotiations while increasing waiting time for local exceptions. Decentralization may preserve customer knowledge while requiring a dependable way to enforce a group funding limit. Faster execution can increase the burden on reconciliation or create concentrated dependence on one provider.

Count recurring work as well as initial transition. Follow the contribution each party must make, from preparation to use, including how the parties would handle delay or disagreement. Place the extra work in each participant’s schedule and identify which decisions have to wait. Where the central forecast omits local detail needed to choose or justify a choice, check whether the recipient can obtain and use that detail in time. Allow for permission, preparation and transfer. If it cannot be shared, see what the local participant can establish or decide there. Would the unit still investigate and pass on a likely shortfall if another unit were to cover it? Rework the timing and cost on the evidence the new arrangement would actually elicit (FIN.23 §4.3, FIN.20 §4.4). A proposal that saves central effort by requiring every small unit to submit an elaborate daily model may be disproportionate to the financial use.

Examine timing under normal and consequential adverse conditions. A shared decision that takes one day can be adequate for a monthly capital allocation yet unusable for an expiring same-day funding offer. A local envelope can preserve speed but needs a response when several adverse events exhaust it together. Include provider failure, a missing authorized performer and a new commitment where they can reverse the arrangement choice.

Use an appropriate comparison for the financial consequence and preserve other material burdens. Funding cost and delayed project value can be quantified when their grounds support it. Loss of useful local knowledge, excessive interruption or an unsupported authority claim should not be concealed by an arbitrary monetary estimate. OPS can develop a work and resource plan within existing authority; OCE can develop the organizational change needed to make a different arrangement effective.



#### FIN.19:4.7 - Turn the selected arrangement into a bounded working change


Return the selected or proposed arrangement in terms its participants can use. State which conflict it resolves, the financial limit and dates, what each participant now does differently and where the next allocation or exception goes. Preserve routine actions that remain adequately supported. An arrangement may require one changed interface rather than a new complete organization model.

For an authorized change, obtain its actual enabling conditions. The party assigned to coordinate a treasury exception needs the information, time, relevant authority and provider access required for that contribution. OCE.6 distinguishes those conditions and can return the specific missing one. Check that those conditions are in place before relying on the assignment. Where the change only schedules existing work or resources, use the appropriate operating coordination instead.

To show that the arrangement can honour every commitment it permits, check the combinations and sequences the parties can require. Use a sufficient bound when available. To locate a failure, follow a permitted sequence to the first commitment whose funding is in doubt. Work out which amounts each party could still commit on the information available then (§4.4). Check whether a changed receipt can reach the allocator in time and whether a local emergency still has a funded response. Use participants’ knowledge where a local fact or practice is missing. A prospective walkthrough can expose a missing connection. To establish what actually happened, use evidence of that occurrence.

Keep outstanding obligations through the transition. A new approval route does not cancel commitments made under the old one. Reconcile the opening shared account and any temporary parallel reporting so that neither duplicated reservations nor omitted obligations arise. Preserve a usable fallback where failure of the new arrangement would leave payment or decision work unsupported.



#### FIN.19:4.8 - Return to financial use and stop adding structure


Finish when the reconciliation supplies the financial result the recipient commissioned. A binding limit can establish which existing commitments conflict. For a proposed arrangement, show how the stated parties, rights, resources and dates would resolve that conflict and who can adopt it. To report a decision or its effect on payments or work, establish which decision took effect and what governed the actual result. FIN.16 can express the resulting advice and FIN.17 can refresh the affected accounts.

Reopen on an occurrence that contradicts the arrangement, a new entity or provider, a changed horizon or a new way in which commitments interact. A familiar diagram can remain useful while one of its underlying assumptions has failed. Recover the specific relation before redesigning the whole practice.

Use FIN.20 when participants repeatedly bypass an adequate shared account, stop transmitting local information or lose the knowledge needed to operate the arrangement. That cultural question differs from a one-time late report or a resource shortage. The distinction lets the corporation repair the actual problem while preserving functioning local work.

### FIN.19:5 - Archetypal Grounding

In a constructed prospective case, the corporation has 100 usable cash next week. Operating payments need 60 and the agreed reserve is 20, leaving 20 for additional commitments. An investment team proposes an immediate project outlay of 30, while treasury plans a distribution of 20. The investment team's local view subtracts operating payments but omits the reserve, showing 40 available. Treasury includes the reserve and sees 20 for distribution. Each proposal appears affordable in its team's view; together they require 50 where only 20 is available.

The alternatives differ in practice. Central approval of every payment would enforce one cash decision but add delay to routine payments. A shared dated commitment account can retain routine delegated execution while making the investment and distribution compete for the same 20. A third alternative funds an additional 30 through an obtainable financing arrangement, with its cost and later payment obligation included.

For this case, the corporation can retain routine payment authority and bring the two exceptional capital uses to one allocation comparison. FIN.9 then compares reducing, deferring or funding them on their financial merits. The joint account resolves the incompatible available-cash assumptions; it does not by itself decide which capital use is best. If the existing allocation authority can choose among the feasible combinations, no organizational redesign is needed. A remaining inability to make that shared choice can instead require changing the decision arrangement. If those proposals occur in different legal entities, actual transfer conditions must also be recovered.



#### FIN.19:5.1 - Follow the financing remedy through its later obligation


Continue the prospective 100/60/20 case above. Suppose both the 30 project and the 20 distribution would be paid on day 7. An obtainable loan can provide net 30 before those payments and requires 31.50 on day 30. On day 30, a separately supported receipt of 40 arrives first, followed by another committed payment of 15 and then loan repayment; no other flows occur, and reserve 20 is required throughout.

On day 7, cash would be 100 + 30 − 60 − 30 − 20 = 20. That resolves the first-date gap. On day 30, however, cash becomes 20 + 40 − 15 − 31.50 = 13.50, below the reserve by 6.50. The financing remedy has moved the conflict to repayment. It is not a jointly feasible continuation under the stated reserve.

For comparison, the same stipulated financing terms at the smaller scale can supply net 10 for the project alone and require 10.50 on day 30. Cash is 20 after day-7 payments and 34.50 after the later receipt, payment and repayment. Distribution alone leaves 20 on day 7 and 45 on day 30 without this loan. FIN.9 and FIN.21 still need the actual value, policy and claimant grounds to choose between those uses; feasibility alone does not establish the preferred allocation.

Deferring the full distribution to day 31 while keeping the loan of 30 gives cash 40 after day-7 operating and project payments, then 33.50 after day-30 repayment. Paying 20 on day 31 again leaves 13.50. A later date alone has not repaired the full plan. At most 13.50 could be paid then while retaining reserve 20 under these flows, before applying the separate payout and permission conditions.

Return to both the project payment and distribution on day 7. Change when the loan becomes available. After the 60 operating payment, the project requires a cash payment of 30 at 09:00. The loan arrives at 15:00 and the distribution is paid at 17:00. Available cash falls from 40 to 10 at 09:00, below reserve, although day-end cash would be 20. Earlier funds or a different permitted payment sequence are needed. If the project order binds at 09:00 but payment falls due at 16:00, an assured draw at 15:00 leaves 70 before the two outflows and 20 afterwards. This settles the day-7 timing question. The day-30 shortfall of 6.50 still prevents relying on the whole plan. Decide whether to commit using the funding the corporation can rely on at the time it makes the promise.



#### FIN.19:5.2 - A shared group total can still conceal an entity gap


In another prospective case, subsidiary S holds 100 usable cash and owes operating payments of 60 with a required reserve of 20. Parent P holds no cash and must pay 20 on day 7. The group aggregate seems to leave enough money. Under the supplied actual transfer arrangement, S can provide 20 to P only on day 8.

The parent therefore still needs 20 on day 7. Consolidating the two accounts cannot make the transfer earlier. An obtainable day-7 bridge, an agreed payment change or a different timely transfer arrangement could repair the gap, with their costs and later consequences returned to the account. If none is available, the current combined plan remains infeasible.

Putting the two balances together still leaves the transfer date open. Compare P’s payment date with the earliest date P could use the money under S’s transfer arrangement. On these terms, even if both parties have that information, P can use this transfer from S only on day 8. The useful first return is the specific parent funding need and the transfer condition. An organization change is warranted only if the existing arrangement cannot obtain or decide the needed response reliably.



#### FIN.19:5.3 - Make a limited allocation right effective before capital commitments


Take a separate constructed case within one legal entity. Opening usable cash is 100; operating payments of 60 and reserve 20 leave 20 before any arrangement-change costs. Two department heads have separate capital-commitment delegations, but nobody currently has the right to settle their competing uses of the common remainder. The governing body can change those delegations on day 6, but cannot make the individual allocation when offers expire at 10:00 on day 7. No additional finance is obtainable in time. This is the wider arrangement-change branch; where an existing allocator can settle the choice, use the simpler exit above.

FIN.9 supplies two qualified indivisible proposals on the same horizon: A costs 12 on day 7 and returns 19 on day 30; B costs 15 and returns 21. Their incremental gains are 7 and 6. For this example there are no taxes, discounting or other project flows, and deferral remains possible without creating an obligation. Both together require 27, already exceeding the available 20. The decision criterion is the largest incremental gain within the cash constraint, including the cost of the chosen work arrangement.

Compare two obtainable arrangements. One requires a central allocator's approval for exceptional capital commitments and every routine payment release. The other requires that approval only for the exceptional capital commitments, retaining existing routine-payment delegations. Treasury retains bank execution in both. The supplied additional cash charges, covering implementation and operation over this cycle, are 2 and 0.50, paid before the day-7 capital commitments. Each requires 30 person-minutes for the initial change; subsequent preparation, decisions and confirmations require 60 minutes for all-payment approval or 15 for the limited arrangement. Total participant burdens are therefore 90 and 45 person-minutes. The participants' pay is unchanged.

With A, all-payment approval leaves cash 100 − 60 − 2 − 12 = 26 after the outflows and 45 after the return. Limited approval leaves 27.50 and 46.50. Its net incremental gain is 7 − 0.50 = 6.50, against 5 under all-payment approval. Choosing B under limited approval would leave 45.50 on day 30 and gain 5.50. Both can meet the dates with the supplied resources; the limited one obtains the common allocation with lower cash cost and participant burden. Of these two, prefer limited approval with A. The 19.50 available after its charge still cannot fund both proposals.

Use [OCE.6][OCE] to obtain the missing assignment and authority before anyone relies on that selection. Under the case's qualified delegation rule, the governing body's adopted amendment takes effect when the named holder accepts and the affected department heads receive it. Those conditions are confirmed on day 6. The finance manager accepts the temporary allocation contribution through day 30; current capability evidence supports choosing and confirming a feasible joint allocation from these appraisals. The amendment makes each exceptional capital commitment conditional on the manager's prior shared allocation, with a shared ceiling of 20 and the lower current cash limit binding. The source owner separately supplies access to the existing dated commitment account. OCE's useful return distinguishes that effective assignment, delegation and access from the time still required to perform the work. Bank-signing authority remains with the existing treasury performers.

Use [OPS.13][OPS] to support the promised allocation before the offers expire. The parties reserve the initial 30 minutes on day 6. On day 7, treasury supplies the reconciled cash and obligations by 09:30; a preparer uses ten minutes to update the comparison, and the manager uses five minutes to decide and confirm it to both heads by 09:45. The resource owners and the recipients of a displaced internal report agree to move that report to a later feasible slot. Its obligation is retained. This supplies the needed work window under existing authority; assigning the manager alone would not supply it.

Walk through the proposed commitments. The opening account includes all binding obligations, including the 60 operating payments. After the 0.50 arrangement charge, only 19.50 can support additional commitments while preserving the reserve. Before A becomes binding, the confirmed allocation of 12 reduces the amount available to B to 7.50. B's head therefore cannot commit its 15 under the amended delegation. When A is accepted, replace its reservation with the actual obligation, rather than counting both. The routine operating payments proceed through their existing route. Use FIN.15 to execute the funded payments and FIN.17 to return their actual effects and the later receipt to the shared account.

Suppose the offer for A can be accepted up to 10:00 but treasury learns only at 10:10 whether acceptance occurred. With the same cash and no other changes, treasury can count on 7.50 for further payments on day 7 in either case. At 10:05 another team wants to commit 8 for payment that day. Expiry of A’s offer alone cannot justify committing 8. On confirmation that A lapsed without acceptance, the 12 becomes available again. If A was accepted in time, treasury must still provide for it.

If the amendment, source access or work window is not effective before commitment, return that exact missing condition. Assume both heads agree to defer their optional proposals in that event under their existing authority. Operating payments remain feasible; cash is 39.50 if the arrangement charge has already been incurred, or 40 if it has not. Keep prior binding obligations during the transition. In the original choice, suppose the corrected opening balance of 92 becomes known after the delegation takes effect but before A binds. Now 92 − 60 − 0.50 − 20 leaves only 11.50 for capital. The formal ceiling of 20 cannot authorize reliance on absent cash. Stop A's commitment and return the missing 0.50 of timely net funding or a changed capital choice. Its day-30 receipt cannot fund the earlier outlay. If the correction arrives after acceptance, carry A as an obligation and seek funding or an effective amendment in time. This prospective walkthrough explains the connected change; a claim that the arrangement has operated needs evidence of actual performance.

### FIN.19:6 - Bias-Annotation

A central finance view can erase operational knowledge and local restrictions. A collection of descriptions can be mistaken for the practice itself. A tidy organizational chart is not evidence that its work interfaces are effective.

### FIN.19:7 - Conformance Checklist

Can the record, arrangement or bound resolve the named decision for the relevant parties at the dates or decision times that matter? Where the conclusion concerns actual work or payment, what establishes that occurrence? Are claims, models, authority and providers distinguished where their differences matter? For a requested design or comparison, would the proposed changes resolve the conflict for the named parties, and where would the burdens move? For an assessment of existing commitments, do the present terms and facts support the answer? When another decision is required, who can take it?

### FIN.19:8 - Common Anti-Patterns and How to Avoid Them

Forcing every view into one hierarchy hides cross-cutting relations; trace the relevant work, claims or descriptions across that hierarchy. Calling two spreadsheets two financial positions confuses description with subject; reconcile their meaning. Before deferring operating payments to cover a cash gap, check which dates you may change, what work depends on each payment and what the delay would cost. Compare the two schedules for payment coverage and the effect on that work (§§4.4, 4.6).

### FIN.19:9 - Consequences

The practitioner obtains reconciled grounds for the financial choice or, when needed, a proposal to change the work arrangement. Coordination changes when the participants carry out the selected arrangement. That arrangement can preserve direct local work while making a shared constraint operative.

### FIN.19:10 - Architectural Rationale

A conflict across claims and horizons cannot always be repaired inside one financial model. Comparing the organization of the work exposes alternatives that a larger consolidated spreadsheet alone would hide.

### FIN.19:11 - SoTA-Echoing

[FPF C.32.MWA][MWA] supplies synthesis from several actual relations, the practice–description distinction and comparison of moved burdens. FIN.19 applies that contribution to concurrent corporate-finance commitments. Reconsider the arrangement when a changed dependency, authority or horizon affects how the participants can reconcile the accounts or meet their commitments.

[ACT’s discussion with Andy Chaplin of Barclays][ACT-TRANSFORM] connects legal entities, accounts, payment flows, systems and local work to the purpose of a proposed change. It supplies practitioner comparison, not a universal centralization rule or causal proof of savings. FIN.19 combines that domain question with C.32.MWA's method for reconstructing relations and comparing the burdens moved by a change. OPS.13 supports commitments matched to resources and response time; OCE.6 helps establish who can make the allocation effective. With those contributions, FIN.19 determines which uses can still draw on the shared balance while decisions are pending.

### FIN.19:12 - Relations

FIN.2, FIN.9, FIN.12 and FIN.16 answer the specific financial conflicts. [FDM][FDM] resolves parties and positions. [FPF C.32.MWA][MWA] supplies the architecture method; [FPF B.1.5.EW][EW] answers the narrower question of how an action performs encompassing work, illustrated in FIN.2. [OPS][OPS] supplies operating coordination; [OCE][OCE] supplies changes to organizational responsibilities and authority. FIN.20 addresses subsequent transmission and retention when needed.

### FIN.19:End

## FIN.20 - Deliberately Continue and Change Corporate-Finance Culture

**Type:** Method

**Status:** Stable

### FIN.20:0 - Use this when

A useful finance method is not being used, a harmful routine persists, or a valued practice risks being lost. Examine how participants learn, recognize, select and retain the practice in use before deciding whether to continue or change it. A numerical model correction belongs in FIN.17.

### FIN.20:1 - Problem frame

The object is the continuation or change of finance practices across a named population and period. A template, training event or policy can influence practice, but producing it does not establish that the participants use the method or obtain its intended result.

### FIN.20:2 - Problem

Publishing a forecast template can be reported as a forecasting improvement while meetings still negotiate targets and conceal expected cash. Conversely, a working local practice can be displaced by a broad vocabulary or tool programme that adds little practical value.

### FIN.20:3 - Forces

Preserve useful knowledge while improving consequential habits. Distinguish deliberate intervention from distributed uptake, incentives and loss. Obtain enough evidence for the current continuation decision without imposing a study on every small practice.

### FIN.20:4 - Solution

When the financial grounds are adequate, the seven steps in §4.1 can suffice. Sections 4.2–4.8 explain how to identify the practice, choose an intervention and assess its continued use.



#### FIN.20:4.1 - Short working route


1. Name the population, practice variants and useful financial result. Ground a description of practice in observations of its use. Identify a proposed arrangement as prospective.
2. Recover how variants are generated, taught or copied, recognized as legitimate, selected or discouraged, and retained or lost. A repository can retain the document. To establish that a team used the method, look for its operation in the work. Which decisions did the participants make, which were supplied to them and what reached the next participant in time?
3. Examine incentives, meeting routines, provider tools and familiar language that mediate use. Distinguish a forecast of expected outcomes, a target and a resource-allocation decision when these meanings affect behavior. People can use a sound distinction in ordinary terms without a company-wide terminology programme.
4. Compare continuing the supported practice, a bounded change and a materially different intervention. Include keeping different local variants or stopping the practice when the population's conditions make those alternatives relevant. State the relation each would change and the expected financial-use consequence. For example, changing how a forecast is discussed differs from distributing a new spreadsheet.
5. Trace the choices the instructions and remaining help support (§§4.3, 4.6). For actual use, start with evidence from the work. Carry out any required observation or trial. Weigh what a further inquiry could settle against its full cost and the work it would displace. Preserve supported current conclusions when a stronger causal explanation remains unresolved.
6. If an intervention is selected and authorized, the assigned performers carry it out. Keep the proposal, performed action, changed practice and financial effect distinct; claim each only on its own evidence.
7. Return a supported continuation, bounded change or stop, with what would reopen it. Preserve useful materials and practices without equating their availability with uptake.



#### FIN.20:4.2 - Identify the practice that should persist or change


Describe how the participants use financial information. “We have a forecasting culture” is too broad to explain a problem. A more useful account is that customer managers report their best-supported collection dates, finance preserves those expectations when they differ from targets, and treasury uses them before funding cutoffs. The practice includes those connected actions and uses, not only the spreadsheet in which dates are stored.

Name the population and period relevant to the continuation. One treasury team, a set of subsidiaries and a changing group of newly appointed managers can have different conditions. An adequate practice in a small stable team may depend on informal knowledge that is unavailable after expansion. Conversely, local variants can remain useful when they preserve the needed financial distinctions and common interfaces. Uniform wording is not required merely because the work belongs to one corporation.

Use observations at the right level. A meeting record can show that a collection expectation was changed to a target date. Match the original estimate and its grounds to what was reported, what reached treasury in time and what treasury used. Preserve the earlier estimate when a later response changes the expected date (MA.9 §4.4, FIN.17 §4.2). A later payment and funding record can show the financial consequence under its actual conditions. Do not collapse those into one assertion that “the culture caused the cash loss.” Establish the narrower facts and the explanation needed for the contemplated action.

Separate a one-time mistake, a method defect and a recurring way of using the method. FIN.17 can correct a wrong date; FIN.18 can compare a forecast that does not fit the business. FIN.20 is needed when the way a practice is learned, rewarded, discouraged, retained or adapted repeatedly affects its financial use. A successful direct correction can be the whole answer when those wider relations are not at issue.



#### FIN.20:4.3 - Recover how the variants are learned and selected


When the decision depends on how participants acquire the operation, trace the practice they encounter. They may copy a colleague's working file, imitate what succeeds in a meeting, follow a provider's default or learn from a worked case. For a claim about transmission, follow the particular choice back to the earliest attempt you can establish. What could that participant already do or find out with the sources available then? Which example, instruction or demonstration supplied what they then adopted or changed? Compare instructions, earlier drafts and records of use before attributing the choice to a colleague. Two similar worksheets can also come from a common provider. Ask the participants when their account is needed to resolve the difference between the written policy and the practice being copied.

Identify what makes one variant acceptable or attractive. A forecast that reveals an unwelcome funding need may be praised for early warning, ignored because it creates work, or changed because its author is judged against the target. A local variant can spread because it is quicker even if it omits a condition important to the receiver. A cumbersome but legitimate control can also motivate workarounds. If the inquiry or remedy depends on which pressure is at work, do the competing explanations differ on what anyone would do or report? Look for that difference. Even if the reports agree, check the earlier estimates, who could change them and what happened before treasury received them (§4.4). Where they all leave the same obstacle and the same change would help on each account, compare that change now. Leave any unestablished reason for the old practice open.

Ask what preserves the practice when its original advocate is absent. It may survive through repeated joint work, a current example with its reasons, an experienced colleague or an effective receiving demand. A repository preserves a representation. To retain the practice, its participants must be able to obtain, understand and use the needed operation in the relevant situation. Knowledge concentrated in one person can therefore be at risk even when all files are available.

Start with the decisions the next participant will face ([C.36.MC §§4.4–4.6](../../FPF-Spec.md#c36mc---qualify-and-develop-a-method-culture)). If an analyst will continue to identify disputed invoices, check what treasury does with that information. If the analyst is leaving, find out how they identified the disputes, which sources they could consult and how they passed exceptions on in time. Preserve or replace those contributions. Someone may be able to use the result without being able to produce it or teach a successor.

Keep useful adaptation visible. A subsidiary with a few large invoices may use customer-specific evidence, while a retail unit estimates many small receipts statistically. Their methods can differ while both distinguish expectation from target and return timely cash consequences. Examine whether a variant preserves the financial contribution before requiring it to match the central form. Return a genuine method-performance question to FIN.18.



#### FIN.20:4.4 - Examine the use of numbers and the incentives around it


Use MA.6 to separate expected outcomes, desired outcomes, resource requests and actual authorization. Then follow how those meanings enter the meeting or decision. A forecast of a later receipt should be available to treasury even if management still expects the commercial team to pursue the original target. Hold the target fixed and vary the supported collection date. If this changes the funding need, a forecast forced to equal the target cannot convey that difference. Check whether treasury can still recover it from another source in time.

MA.9 supplies the examination of a measure together with its actual use and rival explanations. A repeated optimistic date may reflect reward pressure, delayed customer information, an unsuitable forecasting rule or a misunderstanding of the required date. Changing the reward discussion would not repair a missing data source. Replacing the forecast algorithm would not repair a rule that suppresses every adverse output. Different explanations earn different interventions. Before changing incentives, ask what happened on earlier occasions when someone reported a delay. A colleague may have supplied the adverse date only to see it removed before treasury received the forecast. Find where it disappeared.

Use the evidence needed to explain how the reported number reaches a financial decision. A meeting record and a subsequent instruction may already establish the consequence. To understand what participants think the number means, how they respond to bad news or why they stop supplying a source, obtain evidence of that part of the work, including their account where relevant. Showing the funding decision that uses the source can give a local unit a reason to supply it. Courtesy in a meeting and a bias in a reported result each leave the participant’s intent open.

Preserve legitimate control and accountability. Keeping an honest forecast does not cancel a spending limit or remove the need to explain poor performance. Separate the expectation from the decision about effort, resources and results, then show how the expectation informs the management decision. Any change to compensation, authority or mandatory reporting must be made through the responsible practice; a finance recommendation alone does not make it effective.



#### FIN.20:4.5 - Compare continuing, repairing and changing the arrangement


Keep continuation as a real alternative when the current practice supports its use and no changed condition defeats it. A new platform, vocabulary or training package can be attractive without providing enough improvement to repay its adoption burden. The useful result may be to preserve the existing practice and its accessible examples.

Where a change is needed, target the relation responsible for the difficulty. If people copy an obsolete calculation, a current worked example and an effective return from the old location can repair transmission. If a meeting replaces estimates with ambitions, change how the numbers are discussed and used. If a needed operator cannot obtain source data, repair that access or supplying work. If local authority prevents a timely financing response, FIN.19 and OCE may be needed before teaching another process.

Compare a bounded change with a materially different intervention. A brief joint review of a consequential forecast can differ from replacing the platform, centralizing all forecasting or changing performance incentives. Explain which behavior or information connection each would change, and what would remain unresolved. A proposal should retain its conditions: a meeting change depends on the manager using the distinction, while a platform change depends on suitable inputs and continued operation.

Include the work demanded from everyone affected. Preparation, training, duplicate entry, explanation, supervision and transition can displace actual financial work. A simpler local variant can be preferable if it preserves the receiving result. A practice may also be retired when its financial use has ended, with any necessary historical account preserved. The goal is the useful financial contribution, not indefinite continuation of a form.



#### FIN.20:4.6 - Make the operation learnable in the situations that matter


Where a participant needs to learn, provide a way to understand and practise the operation their work requires. Keep relying on colleagues and services for the contributions they can already supply. For a change in collections, the customer manager may establish the revised date and tell treasury. Treasury can then account for the remaining claim after a partial receipt and identify the finance needed before the unchanged repayment date. If one participant must handle the whole sequence, give them a case in which they must make and connect those judgements. For shared work, can treasury learn the revised collection date in time to cover the repayment? If the date could still be unknown, what financing, if any, would cover the repayment across the dates still possible? Keep any duty to report the change. Give each learner practice in the choices left to them. Recalling the words “update the forecast” leaves their ability to do that open.

Leave the required choice open. Look for a change in the facts that could alter the calculation, the funding choice or its grounds. Allow related facts to change together. If the result should stand throughout the cases covered, leave the participant to work out why and where that reasoning would stop applying. Work out the consequences yourself, then give the participant the evidence they would normally receive without revealing your answer. A highlight or the order of the data can supply the very distinction to be tested. Keep the help that will remain available in the actual work. A person who can repeat that a facility is 20 should also recognize that an upfront fee can leave less than 20 usable. A person who can compare two ending cash totals should notice an earlier payment that makes one path infeasible. FIN.16–FIN.19 provide such examples and the fuller explanations. Appropriate domain expertise can supply ordinary arithmetic; the new connection being taught must remain available.

Give feedback on the consequential action. If a learner treats a revised forecast as lender consent, recover the distinction and retry with a different date or contract condition. Keep the first response and the help supplied distinct when deciding whether independent use is supported. A learner may notice a changed receipt date after a helper gathers the statements, or may apply a formula after the helper points out the change. To assess development, establish what the learner previously did and which distinction, choice or calculation the learner now makes under the stated assistance. A claim that coaching produced the change needs grounds for that attribution.

Place the needed explanation where participants can use it in time. A short reminder can serve an experienced operator. For an unfamiliar exception, show how to recognise what has changed and which financial relation to reconsider. A worked case can help the operator follow that step. Keep the explanation and any case current when terms, systems or methods change. A lengthy manual that nobody can locate before a payment deadline may supply less useful support than one clear local instruction with the necessary financial conditions.

Make transfer proportionate. Not every participant needs to master every FIN Method. Start with the financial action each participant will have to take or support. Work back to what they must recognize, obtain or supply themselves and what others can reliably provide in time (§§4.3 and 5.2). Teach the connection each participant needs at the handoff and preserve access to the expertise needed when its conditions fail.



#### FIN.20:4.7 - Obtain evidence that can change the continuation


First trace what each participant can derive in time from the instructions, sources and help that will remain (§§4.3, 4.6). For claims about actual practice, use the evidence already available and choose any further observation for the question still open. Attendance establishes presence at training, a worked response can establish what was recovered under its conditions, and subsequent unassisted work can establish use in the observed cases. Continued use during an ordinary reporting cycle is stronger evidence of retention than use only while the original trainer prompts every step. None of these alone establishes an improvement in financial outcomes.

Observe both the intended gain and a plausible displaced burden. More timely receipt estimates may help treasury while demanding excessive daily data collection from small units. A new exception meeting may prevent duplicate commitments but slow every routine payment. Define enough of the population, period and work conditions to interpret the observations. Select measures that reflect the operation, such as whether a supported adverse date reaches the cash account before the financing cutoff.

Make any observations and run any trials required (§4.1). For an additional trial, weigh what the group could change in its practice or establish about its use against the full cost. The trial may compare a small group using the changed meeting with its own prior work or with a suitable comparison group. Differences in customer mix, staffing, demand or concurrent process changes can qualify the interpretation. A trial does not need to prove a universal causal law if the decision is whether the supported local arrangement can continue.

A stronger causal claim needs a design and evidence adequate for that claim. To estimate the loss avoided, compare losses under the action taken with those you have grounds to expect under the earlier practice in the same circumstances. To estimate the net financial benefit, allow for the cost of acting on each side (§5). An improvement after training can also reflect faster customer payments or an unusually easy period. Keep those alternatives when they could change the intervention choice or its claimed benefit. If the current evidence only supports that people preserved the expected dates and used them in finance decisions, return that result without manufacturing an avoided-loss estimate.

C.11.DUA and C.36 support choosing whether more inquiry is worth its cost for the current use. Adequate existing observations can justify continuing the practice. A new study can earn its cost when its findings could improve the next action or the grounds for relying on it.



#### FIN.20:4.8 - Preserve the practice through changed people and conditions


After the initial change, examine whether the operation remains possible under ordinary workload. The participant who supplied the original interpretation may leave, the provider may change a field or a new business may have a different collection pattern. Preserve the needed explanation and source return so that the operation can be reconstructed without relying on the departing participant to recall it.

Retain the financial reasons behind important exceptions. A local adjustment can be sound while its copied form becomes misleading elsewhere. A short account of the condition that justified it helps later users decide whether to reuse or change it. FIN.17 refreshes a changed model or source; FIN.18 compares a method whose assumptions no longer fit. FIN.20 keeps the learning and retention of those changes connected to the financial work that uses them.

Recognize local improvements through their receiving use. If a subsidiary discovers a simpler way to distinguish committed and prospective cash, compare it on that distinction and its consequences. Preserve suitable diversity rather than forcing every unit to adopt it immediately. When the variant transfers, retain the preparation, data and authority conditions that made it work.

Reopen on loss of a needed capability, repeated bypass, a changed incentive or an observation that the practice no longer supports the financial result. A lack of recorded activity after the work itself ends is not a failure of retention. Continue, adapt or stop at the scope the evidence supports, and leave wider population or causal claims open when they have not been established.

### FIN.20:5 - Archetypal Grounding

In a constructed case, six weekly meetings replace expected collection dates in a spreadsheet with the dates needed to meet the target. The treasurer receives the target as a forecast. The resulting bias at a payment date depends on which receipts moved across it and in which direction. The next section gives the cash consequences when the spreadsheet shows collection earlier than the customer evidence supports. One proposed repair retains the familiar spreadsheet and changes the meeting. Participants discuss the best-supported collection expectation separately from the target and then decide what funding or collection action to take. A second proposal replaces the planning platform. If changing the meeting takes less work than replacing the platform and sustains the correction, it can save transition effort. Compare later source estimates, meeting decisions and treasury’s use to find out which part persisted. To establish financial benefit, compare the consequences of the funding or collection action with what would have happened under the earlier practice, including the cost of acting.



#### FIN.20:5.1 - Separate the expectation, the action plan and the spending right


Extend the constructed meeting case above. One unit has a target to collect 100 by day 10. Before the meeting, customer evidence supports an expectation of 60 by that date and 40 by day 25. Treasury must pay 80 on day 12, has opening cash 20 and must retain reserve 10. The manager also has an existing spending authorization of 80 for that payment. These quantities serve different uses.

If the forecast is overwritten with the target of 100 on day 10, the cash account shows 120 before payment and 40 afterward. Using the supported expectation instead gives 80 before payment and zero afterward, exposing a need for net finance of 10 to preserve the reserve. The target can remain 100 and the spending authorization can remain 80 while this gap is addressed. Editing the forecast to 100 has supplied no additional money.

The proposed meeting change preserves three statements: the collection expectation remains 60/40 on its supported dates; the commercial team identifies attainable action that might accelerate the remaining 40; and treasury compares a funded response for the day-12 payment. Keep the forecast used at the meeting. Update the expectation when there is evidence for earlier collection. Establish separately whether a new date has taken effect under the agreement and when money becomes usable. Carry the actual effects into the position and remaining forecast through FIN.17. The action plan and expectation change on their own grounds.

Suppose a new platform would reproduce the same manager-imposed date because the meeting still requires target and forecast to agree. It would leave the identified use problem intact. The bounded meeting intervention therefore addresses a different relation from the software replacement. If investigation instead shows that the old date came from a delayed data feed and the manager preserved all information available, the source process is the needed repair; the proposed cultural explanation must change.



#### FIN.20:5.2 - Follow a bounded change without turning uptake into a benefit claim


Assume, within this constructed case, that the authorized manager introduces the distinction in the next meeting and participants use it in six later weekly forecasts. In those observed weeks, adverse expected dates remain visible, treasury receives them before its funding cutoff and the relevant cash decisions refer to them. The observation supports use of the changed routine in those six cases. Persistence through turnover, transfer to another unit and the amount of any avoided loss each need evidence for that claim.

The group can compare that result with the effort required. Suppose the revised meeting takes ten extra minutes per week for four participants: forty participant-minutes each week, four participant-hours across the six weeks. If the added discussion merely repeats a distinction that participants now preserve independently, remove the unnecessary part while retaining the financial result. If an unresolved large receipt still needs joint interpretation, keep the useful discussion. The total attendance burden matters even when the meeting extends by only ten minutes.

For the next cycle, one experienced participant will be absent. Follow the instructions without that person’s contributions. Work back from when treasury needs usable funds. Allow for any strict bank cutoff and for the time needed to arrange funding. Who can obtain the evidence, revise the expected dates and alert treasury while it can still act? If the others have the necessary skills, time and support, this gives a way to continue. To judge their actual readiness, use evidence from their work with that support. A rehearsal can address a remaining doubt under comparable conditions (§4.7). If coaching is still needed, provide it or improve the instruction and reassess before relying on unassisted use.

For instance, suppose the absent colleague marked invoices whose proceeds were expected to become usable too late for the payment on day 12. A successor who receives the marked list finds the need for 10 in §5.1. That may suffice if a reliable service will keep supplying the marks. If the successor must choose which receipts to count, use the ordinary customer evidence without those marks. Compare each expected collection with the payment cutoff. Suppose 70 instead of 60 is expected by day 10 and the rest after the day-12 payment. With opening cash of 20, the forecast now leaves 10 after the payment of 80 on day 12 without borrowing. A list that shows only the unchanged total of 100 cannot distinguish the two funding needs. For a claim about actual transfer, follow what the successor identified, what reached treasury before the funding cutoff and what treasury decided. If the successor must teach the next shift, leave that shift’s choice open too.

Now consider a new subsidiary whose cash consists of thousands of small retail receipts rather than a few invoices. The collection-estimation method may need FIN.18's comparison, while the distinction among expectation, target and authorization remains useful. Teaching the old customer-by-customer spreadsheet unchanged would transfer its form without establishing its fit. FIN.20 therefore preserves the supported distinction and directs the new method question to its proper owner.

Finally, lower funding cost in the six weeks would not by itself prove that the meeting change caused it. Market rates, actual customer payments and other financing actions may also have changed. A claim about the routine's use can remain supported while that stronger financial-effect claim remains unresolved.

### FIN.20:6 - Bias-Annotation

Managers may hear agreement while staff continue a different routine. Observed adoption can reflect coercion or temporary attention rather than a retained method. A practice useful to central finance can impose an unrecognized burden on other participants.

### FIN.20:7 - Conformance Checklist

Are population, period and actual or prospective basis explicit? Are transmission, selection, retention and financial effect distinguished? Does the proposed action change the relation responsible for the difficulty? Show how recipients with the stated preparation can still make the required choices with the help that will remain (§§4.3, 4.6). Is continued use supported separately from publication or training attendance?

### FIN.20:8 - Common Anti-Patterns and How to Avoid Them

Counting downloaded templates as improved finance confuses access with use; inspect the decision practice. Requiring everyone to adopt new terminology can displace the useful distinction; use familiar language when sufficient. Attributing a cash improvement to training without examining other changes overstates causality.

### FIN.20:9 - Consequences

The corporation can continue a useful practice or make a bounded intervention with a meaningful return condition. It avoids replacing functioning local knowledge merely because a newer tool or vocabulary is available.

### FIN.20:10 - Architectural Rationale

Finance practice persists through people, incentives and repeated use as well as documents. Keeping deliberate actions and distributed continuation distinct makes both improvement and preservation assessable.

### FIN.20:11 - SoTA-Echoing

[FPF C.36][CULT] supplies the distinctions among cultural variation, transmission, selection, retention and deliberate intervention. C.36.MC §§4.4–4.6 help trace which decisions the recipient can make or pass on under changed conditions of help. MA.6 and [MA.9][MA] develop the separation of financial meanings and the examination of an account's behavioral use; MA.9's budgeting sources provide a historical anchor for separating forecast, target and allocation.

[Bogsnes's 2023 Beyond Budgeting paper][BB-2023] retains distinct forecasts, targets and resource decisions and emphasizes coherence with management practice. It supplies a developed practitioner position; its reported survey associations are not adopted as causal proof or a universal mandate to replace budgeting. FIN.20 traces whose estimates reach the parties or services authorised to commit funds, how working routines preserve or displace those estimates, and what the next participants could still do with the help available to them. Evidence of use in one group and period leaves transfer and financial gain to establish separately.

### FIN.20:12 - Relations

FIN.18 supplies a selected method change, FIN.17 its model update and FIN.19 a practice reconfiguration when needed. [FPF C.36][CULT] supplies the cultural method and [FPF C.11.DUA][DUA] the appraisal of a demanded inquiry. Existing authority governs any actual intervention.

### FIN.20:End

# Corporate Finance Principles Framework Sources and Edition Notes

Copyright © Anatoly Levenchuk. The original framework text and worked examples are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). The [licensing notice (Licensing FPF and its DPF publications)](https://github.com/ailev/FPF/blob/main/LICENSING.md) states scope and attribution terms. Referenced third-party works retain their own terms.



## FIN.Sources:1 - Edition record

**Framework and edition:** Corporate Finance Principles Framework, FIN 1.0.\
**Language:** English.\
**Edition date:** 27 September 2026.\
**Boundary:** The twenty-three FIN patterns, practical entries, Architectural Reference and reference material in this publication.

To cite this edition, name the framework, FIN 1.0, the edition date and the pattern or section, for example: “Anatoly Levenchuk, Corporate Finance Principles Framework, FIN 1.0 (27 September 2026), FIN.9 — Compare Capital Investments and Allocations.” Mark adaptations and retain the applicable attribution.

Use current market, operating and institutional facts for a real decision. FIN.17 refreshes relied-on financial results; FIN.18 reconsiders their method. Revisit a cited supplying edition when its contribution changes the receiving use. When using a copy, check the financial data and source access on which the present decision depends.

## FIN.Sources:2 - Source guidance

The pattern bodies state the adopted contribution and comparison. These locators let a reader examine the sources or obtain greater professional depth.

| Source | Contribution and reading scope |
| --- | --- |
| [AFP, Finance Business Partnering][AFP-PARTNER] | Professional guidance on understanding the business context, identifying the decisions finance work supports and communicating with its recipients. FIN.16 uses this professional framing; its offers, probabilities and worked comparisons are constructed examples. |
| [ICAEW, Financial Modelling Code, 2024][ICAEW-MODEL], model purpose, data distinctions and error-reduction sections | Principles for understandable calculations and proportionate testing. FIN.17 applies them to changed financial reliance; spreadsheet-specific conventions do not define every finance model. |
| [Hyndman and Athanasopoulos, Forecasting: Principles and Practice, third edition, §§5.8–5.9][FPP-ACCURACY] and [§5.10][FPP-CV] | The chapter explains point errors, interval scores and evaluation at successive forecast origins. FIN.18 retains the information and horizon boundaries and adds its own financial-action comparison. |
| [ACT with Barclays, How to navigate the transformation journey][ACT-TRANSFORM] | Practitioner discussion of treasury purpose, entities, flows, systems, local knowledge and the scale of change. Use the reported experience to identify participant and provider conditions. A choice among arrangements for a particular corporation requires a comparison under its own conditions. |
| [Bjarte Bogsnes, Beyond Budgeting at 25, March 2023][BB-2023] | A practitioner’s account of how forecasts, targets and resource decisions serve different purposes. FIN.20 uses that contribution alongside MA.6, MA.9 and C.36; survey associations and advocacy are not causal evidence for its constructed cases. |
| Aswath Damodaran, [Introduction to Corporate Finance][DAM-INTRO] | Historical explanation connecting investment, financing, distribution and the chosen objective. FIN.1 uses those dependencies while retaining the actual claimant and constraints of the receiving decision. |
| [CFA Institute, Working Capital and Liquidity, 2026][CFA-WC] | Public introduction and learning outcomes for liquidity and the cash-conversion mechanism. |
| OpenStax 2e, [19.2 trade credit][OS-TRADE], [19.3 cash][OS-CASH], [19.4 receivables][OS-RECEIVABLES] and [19.5 inventory][OS-INVENTORY] | Developed teaching on distinct working-capital choices, cash motives, discounts, customer terms, aging and inventory consequences. FIN.2–FIN.3 use their own dated accounts and comparisons; no universal accounting, bank-term or credit-card guarantee claim is adopted. |
| [CFA Institute, Capital Investments and Capital Allocation, 2026][CFA-CAPITAL] | Public treatment of incremental investment analysis and comparison limits. |
| Aswath Damodaran, [Applied Corporate Finance, third-edition Chapter 5][DAM-PROJECT] | Historical explanation of project boundaries, matched risk, earnings versus cash and total versus incremental flows, including Illustrations 5.4–5.5. Supports FIN.5–FIN.6's construction and interpretation; its reinvestment account of NPV and IRR is not adopted. Current tax treatment and operating forecasts require their own evidence. |
| [CFA Institute, Free Cash Flow Valuation, 2026][CFA-FCF] | Public FCFF/FCFE and matching discount-basis explanation, including continuing-value concerns. |
| [CFA Institute, Market-Based Valuation, 2026][CFA-MULTIPLES] | Public explanation of price and enterprise multiples, matching measures and fundamentals. |
| Aswath Damodaran, [fundamental growth][DAM-GROWTH] and [terminal value][DAM-TERMINAL] | Historical explanations linking growth, reinvestment and forward operating return, including existing versus new capital, adjusted estimates and competitive persistence. FIN.7 develops those conditions in its continuing-cash construction. |
| [CFA Institute, Valuation of Contingent Claims, 2026][CFA-OPTIONS] | Public introduction, outcomes and summary of replication assumptions, option valuation and sensitivities. |
| Aswath Damodaran, [Real Option Valuation][DAM-REAL-OPTIONS], opening/risk discussion and printed pp. 25–32 | Historical developed explanation of contingent action, abandonment, an initial investment's contribution to later opportunity, alternative access and persistence of gain. FIN.8 applies these distinctions without requiring universal exclusivity or automatically adding an option premium to an already adaptive value. |
| Aswath Damodaran, [Applied Corporate Finance, third-edition Chapter 6][DAM-ALLOCATION], [capital rationing around Illustration 6.1](https://pages.stern.nyu.edu/~adamodar/pdfiles/acf3E/book/ch6.pdf#page=5), [Projects with Different Lives](https://pages.stern.nyu.edu/~adamodar/pdfiles/acf3E/book/ch6.pdf#page=9), [Project Replication](https://pages.stern.nyu.edu/~adamodar/pdfiles/acf3E/book/ch6.pdf#page=10), [Equivalent Annuities](https://pages.stern.nyu.edu/~adamodar/pdfiles/acf3E/book/ch6.pdf#page=11) and [Project Comparison Generalized](https://pages.stern.nyu.edu/~adamodar/pdfiles/acf3E/book/ch6.pdf#page=13) | Historical explanation of whole alternatives, constrained combinations and service continuation. FIN.9 identifies the resource and replacement assumptions for each investment comparison. These sources supply no current financing terms. |
| David Fehr, [Equivalent annual annuity vs. replacement chain approach for mutually exclusive investment projects](https://www.aabri.com/manuscripts/162550.pdf#page=2), *Journal of Finance and Accountancy* 22, pp. 2–4 | Numerical counterexample to ranking by annual equivalents at different rates. FIN.9 §4.3 derives the common factor for exact repetitions and §5 gives a separate illustration. |
| Aswath Damodaran, [Acquisition Motives][DAM-ACQUISITION] and [The Valuation Process, p. 7](https://pages.stern.nyu.edu/~adamodar/pdfiles/AcqValn.pdf#page=7) | Historical explanations of standalone value, control and combination effects. The discussion of evidence on synergy considers competing explanations of announcement returns. FIN.9 §4.4 also checks whether the operating conditions apply to the proposed deal. |
| NorthWestern, [Credit Agreement, 2023](https://www.sec.gov/Archives/edgar/data/1993004/000199300423000012/exhibit102groupnwepsccredi.htm), §§2.1–2.3 | A filed example of aggregate exposure, borrower limits and notice. FIN.9 §4.2 uses these distinctions. Obtain the applicable terms for a new draw. |
| Ahti Salo, Juho Andelmin and Fabricio Oliveira, [Decision Programming for Multi-Stage Optimization under Uncertainty](https://arxiv.org/pdf/1910.09196#page=12), §4.2 | Construction of contingent portfolio choices when decisions affect later uncertainties. FIN.9 §4.3 also considers choices that holders must remain free to make. |
| [CFA Institute, Analysis of Dividends and Share Repurchases, 2026][CFA-PAYOUT] | Public payout-form and policy discussion, learning outcomes and summary. |
| Aswath Damodaran, Applied Corporate Finance, third-edition [Chapter 8][DAM-MIX], [Chapter 9][DAM-FINANCING] and [Chapter 11][DAM-PAYOUT] | Historical developed comparisons of financing policies, transitions and cash returned to owners. FIN.10–FIN.11 and FIN.21 retain the connected choices while requiring actual access, qualified risk/tax treatment and dated payment capacity. Historical market estimates and unconditional matching or payout shortcuts are not adopted. |
| [CFA Institute, Corporate Restructuring, 2026][CFA-RESTRUCT] | Public transaction and pro forma concerns, adapted here to the corporation's receiving question. |
| [CFA Institute, Measuring and Managing Market Risk, 2026][CFA-MARKET-RISK] | Public introduction, outcomes and summary on sensitivity, scenario and distribution measures and their limitations. |
| Aswath Damodaran, [Risk Management: Profiling and Hedging][DAM-RISK], printed pp. 1–11 | Historical exposure and empirical-estimation explanation, including company and sector grounds. FIN.13 retains outcome matching and changed-business limits; historical accounting rules and coefficient interpretations are not current application authority. |
| [NIST/SEMATECH, model validation][NIST-MODEL] and its connected drift and error-dependence discussions | Statistical diagnostic guidance for the fit and limitations of an estimated response. Engineering examples do not establish transfer to a corporation or a causal operating effect. |
| [ACCA, How to answer a foreign exchange risk management question][ACCA-FX] | Developed calculation based on a historical examination case. Currency direction, dates, financing and instrument cash consequences support comparison; the stated exercise and basis assumptions are not general policy rules. |
| [CFA Institute, Pricing and Valuation of Forward Commitments, 2026][CFA-FORWARDS] | Public introduction, outcomes and summary distinguishing price from current value and explaining replication assumptions. FIN.14's amendment offer, charges and funding remain stipulated case inputs. |
| [Global Foreign Exchange Committee, FX Global Code, December 2024][FX-CODE], Principles 35 and 42–55 | Wholesale-FX settlement risk and post-trade practice. This guidance does not replace applicable law or establish actual service access or transaction performance. |
| [Association for Financial Professionals, CTP Test Specifications][AFP] | Published treasury task domains. These establish professional coverage, not efficacy of a particular method. |
| Julie Dahlquist and Rainford Knight, OpenStax, Principles of Finance 2e, 24 June 2026: [17.1][OS-STRUCTURE], [17.3][OS-WACC] and [18.4][OS-FORECAST] | Capital mix, weighted capital cost, estimation assumptions and connections between forecast flows and balances. |
| [CFA Institute, Cost of Capital: Advanced Topics, 2026][CFA-COST] and [Private Company Valuation, 2026][CFA-PRIVATE] | Public introductions and outcomes on return-model choice, financing assumptions and private-company circumstances; restricted readings are not procedural suppliers here. |
| Sven Arnold, Alexander Lahmann and Bernhard Schwetzler, [Discontinuous financing based on market values and the value of tax shields, published 2017, volume 2018][ALS-POLICY] | Sections 2.2–4, equation 11 and footnote 9 supply the financing-policy and tax-shield-risk conditions used in FIN.5. Historical model derivation, not current market or jurisdictional evidence. |
| Aswath Damodaran, [risk-free rates][DAM-RF], [Chapter 4 estimation discussion][DAM-INPUTS], [bottom-up betas][DAM-BETA] and [adjusted present value][DAM-APV] | Historical public explanations of input matching, risk estimation, financing transfer and a separate-effects valuation. Use current evidence for an application; historical numerical assumptions are not current quotations. |
| [International Valuation Standards Council, standards overview][IVSC] | Public overview of scope, basis, approaches, data, models and reporting. Full engagement requirements must be obtained for an actual standards claim. |
| [World Bank, A Toolkit for Corporate Workouts, 2022][WB-WORKOUT], sections 2.3 and 2.6–2.9 | Viability and recovery, negotiation and consent, and interim finance. The toolkit does not establish current law for every jurisdiction. |
| [MA 1.0][MA] and [FDM 1.0][FDM] | The supplied accounting and financial-modeling methods and their qualified source contributions. MA's Bragg, Caspari and Bogsnes sources are historical anchors used for particular distinctions, not labels for the latest line in all finance. |
| [FPF][FPF], especially [FPF C.11][CHOICE], [FPF C.11.DUA][DUA], [FPF C.32.MWA][MWA] and [FPF C.36][CULT] | General methods reused for the specific relations explained in the Architectural Reference and FIN bodies. |
| [World Bank, PPP Reference Guide, Considerations for Government: Bankability][WB-BANKABILITY] | Public explanation of how service capacity, risk allocation and equity needs interact. FIN.10 uses that connection as a bounded professional comparison; its corporate cases and their numbers are constructed here. |
| Steve Baseby, *Group financing decisions are often governed by circumstance*, Association of Corporate Treasurers, *The Treasurer*, sections “Optimal borrowing models” and “Parent company guarantees”. The former web address no longer provides the article. | Parent and subsidiary borrowing, guarantees and structural subordination. FIN.23 uses these distinctions. The recovery amounts in §5.1 follow from the ranking and assets specified there. |
| [OECD, Transfer Pricing Guidelines 2022, Chapter X][OECD-FIN], especially paragraphs 10.17 through 10.21, 10.109 through 10.124 and 10.155 through 10.165 | Financial transactions, participant alternatives, cash pooling and guarantees. The chapter's transfer-pricing purpose and institutional applicability remain distinct from a finance design or current local-law conclusion. |
| [ACT, Roundtable encourages broad assessment of UK business, 15 July 2025][ACT-CASH-2025] | Practitioner observations about payment capacity, forecasting and an unintended pooling consequence. This reported experience is a reason to inspect those conditions, not causal evidence for a general claim. |
| [Economic Reasoning and Coordination (ECO)][ECO], ECO.3 through ECO.5 | Methods for creating exchange, connecting commitments and constructing terms around information and incentives. FIN.10 supplies their financial application and FIN.23 its group use. |

[ECO]: ../ECONOMIC-REASONING-AND-COORDINATION-PRINCIPLES-FRAMEWORK.md
[WB-BANKABILITY]: https://ppp.worldbank.org/considerations-government

[OECD-FIN]: https://www.oecd.org/content/dam/oecd/en/publications/reports/2022/01/oecd-transfer-pricing-guidelines-for-multinational-enterprises-and-tax-administrations-2022_57104b3a/0e655865-en.pdf
[ACT-CASH-2025]: https://www-live.treasurers.org/news-and-insights/partner-content/cash-management-hub/roundtable-encourages-broad-assessment-of-uk-business/

[AFP-PARTNER]: https://www.financialprofessionals.org/glossary/finance-business-partnering
[ICAEW-MODEL]: https://www.icaew.com/-/media/corporate/files/technical/technology/excel-community/financial-modelling-code.ashx
[FPP-ACCURACY]: https://otexts.com/fpp3/accuracy.html
[FPP-CV]: https://otexts.com/fpp3/tscv.html
[ACT-TRANSFORM]: https://www-live.treasurers.org/news-and-insights/partner-content/cash-management-hub/how-to-navigate-the-transformation-journey/
[BB-2023]: https://bbrt.org/wp-content/uploads/bb-white-paper.pdf
[MA]: MANAGEMENT-ACCOUNTING-PRINCIPLES-FRAMEWORK.md
[FDM]: ../FINANCIAL-DOMAIN-MODELING-PRINCIPLES-FRAMEWORK.md
[OPS]: OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md
[OCE]: ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md
[EW]: ../../FPF-Spec.md#b15ew---recover-how-constituent-actions-enact-encompassing-work
[CHOICE]: ../../FPF-Spec.md#c11---decision-theory-decsn-cal
[DUA]: ../../FPF-Spec.md#c11dua---make-advice-and-evidence-demands-worth-their-burden
[MWA]: ../../FPF-Spec.md#c32mwa---synthesize-an-architecture-account-of-methods-and-their-use
[CULT]: ../../FPF-Spec.md#c36---cultural-evolution-and-cultural-evolution-engineering
[FPF]: https://github.com/ailev/FPF
[CFA-WC]: https://www.cfainstitute.org/insights/professional-learning/refresher-readings/2026/working-capital-and-liquidity
[CFA-CAPITAL]: https://www.cfainstitute.org/insights/professional-learning/refresher-readings/2026/capital-investments-and-capital-allocation
[CFA-FCF]: https://www.cfainstitute.org/insights/professional-learning/refresher-readings/2026/free-cash-flow-valuation
[CFA-OPTIONS]: https://www.cfainstitute.org/insights/professional-learning/refresher-readings/2026/valuation-contingent-claims
[CFA-MARKET-RISK]: https://www.cfainstitute.org/insights/professional-learning/refresher-readings/2026/measuring-managing-market-risk
[DAM-RISK]: https://pages.stern.nyu.edu/~adamodar/pdfiles/valrisk/ch10.pdf
[NIST-MODEL]: https://www.itl.nist.gov/div898/handbook/pmd/section4/pmd44.htm
[ACCA-FX]: https://www.accaglobal.com/gb/en/student/exam-support-resources/professional-exams-study-resources/p4/technical-articles/foreign-exchange-risk-mgt.html
[FX-CODE]: https://www.globalfxc.org/uploads/fx_global.pdf
[CFA-FORWARDS]: https://www.cfainstitute.org/insights/professional-learning/refresher-readings/2026/pricing-and-valuation-of-forward-commitments
[CFA-PAYOUT]: https://www.cfainstitute.org/insights/professional-learning/refresher-readings/2026/analysis-of-dividends-and-share-repurchases
[CFA-RESTRUCT]: https://www.cfainstitute.org/insights/professional-learning/refresher-readings/2026/corporate-restructuring
[AFP]: https://ctpcert.financialprofessionals.org/overview/ctp-test-specifications
[OS-TRADE]: https://openstax.org/books/principles-finance-2e/pages/19-2-what-is-trade-credit
[OS-CASH]: https://openstax.org/books/principles-finance-2e/pages/19-3-cash-management
[OS-RECEIVABLES]: https://openstax.org/books/principles-finance-2e/pages/19-4-receivables-management
[OS-INVENTORY]: https://openstax.org/books/principles-finance-2e/pages/19-5-inventory-management
[DAM-MIX]: https://pages.stern.nyu.edu/~adamodar/pdfiles/acf3E/book/ch8.pdf
[DAM-FINANCING]: https://pages.stern.nyu.edu/~adamodar/pdfiles/acf3E/book/ch9.pdf
[DAM-PAYOUT]: https://pages.stern.nyu.edu/~adamodar/pdfiles/acf3E/book/ch11.pdf
[OS-STRUCTURE]: https://openstax.org/books/principles-finance-2e/pages/17-1-the-concept-of-capital-structure
[OS-WACC]: https://openstax.org/books/principles-finance-2e/pages/17-3-calculating-the-weighted-average-cost-of-capital
[CFA-COST]: https://www.cfainstitute.org/insights/professional-learning/refresher-readings/2026/cost-capital-advanced-topics
[CFA-PRIVATE]: https://www.cfainstitute.org/insights/professional-learning/refresher-readings/2026/private-company-valuation
[DAM-INTRO]: https://pages.stern.nyu.edu/~adamodar/New_Home_Page/background/cfin.htm
[DAM-RF]: https://pages.stern.nyu.edu/adamodar/New_Home_Page/valquestions/riskfreerates.htm
[DAM-INPUTS]: https://pages.stern.nyu.edu/adamodar/New_Home_Page/AppldCF/derivn/ch4deriv.html
[DAM-BETA]: https://pages.stern.nyu.edu/~adamodar/New_Home_Page/TenQs/TenQsBottomupBetas.htm
[DAM-APV]: https://pages.stern.nyu.edu/~adamodar/New_Home_Page/valquestions/apv.htm
[DAM-PROJECT]: https://pages.stern.nyu.edu/~adamodar/pdfiles/acf3E/book/ch5.pdf
[ALS-POLICY]: https://link.springer.com/article/10.1007/s40685-017-0053-z
[OS-FORECAST]: https://openstax.org/books/principles-finance-2e/pages/18-4-generating-the-complete-forecast
[CFA-MULTIPLES]: https://www.cfainstitute.org/insights/professional-learning/refresher-readings/2026/market-based-valuation-price-enterprise-value-multiples
[DAM-GROWTH]: https://pages.stern.nyu.edu/adamodar/New_Home_Page/valquestions/growth.htm
[DAM-TERMINAL]: https://pages.stern.nyu.edu/~adamodar/New_Home_Page/valquestions/termvalueexreturns.htm
[DAM-REAL-OPTIONS]: https://pages.stern.nyu.edu/~adamodar/pdfiles/DSV2/Ch5.pdf
[DAM-ALLOCATION]: https://pages.stern.nyu.edu/~adamodar/pdfiles/acf3E/book/ch6.pdf
[DAM-ACQUISITION]: https://pages.stern.nyu.edu/adamodar/New_Home_Page/invfables/acqmotives.htm
[IVSC]: https://ivsc.org/standards/
[WB-WORKOUT]: https://documents1.worldbank.org/curated/en/982181642007438817/pdf/A-Toolkit-for-Corporate-Workouts.pdf

The [Architectural Reference](#corporate-finance-principles-framework-architectural-reference) explains the connected language and the consequences of these sources for its use.

## FIN.Sources:End
