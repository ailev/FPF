# Economic Reasoning and Coordination Principles Framework

**DocID:** `ECO` within **FPF Library**.

> A pattern language for connecting different plans and knowledge with scarce means through calculation, exchange, commitments and economic arrangements.

- **Author:** Anatoly Levenchuk, with AI-assisted development and review
- **Version:** 24 October 2026
- **License:** © 2026 Anatoly Levenchuk. Original framework text: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Third-party material retains its own terms.

Start with the economic question your work needs answered. The Table of Contents locates individual Methods. The Readme shows how to use them together, and the Architectural Reference explains their contributions, prerequisites and limits. Use ECO and a Method number to cite a Method. The Parts group related Methods for reading.

This framework has its own publication in the [FPF Library DPF catalogue](https://github.com/ailev/FPF/tree/main/DPFs). Cite the author, title, version shown here and the relevant PatternID or Architectural Reference section.

# Table of Contents

## Public units

| Unit | Title | Use |
| --- | --- | --- |
| Readme | [Economic Reasoning and Coordination Principles Framework Readme](#economic-reasoning-and-coordination-principles-framework-readme) | Connect methods to form a service arrangement, coordinate a shared constraint or use an efficiency gain. |
| Architectural Reference | [Economic Reasoning and Coordination Principles Framework Architectural Reference](#economic-reasoning-and-coordination-principles-framework-architectural-reference) | Understand the connected methods, their rationale, sources and limits. |
| ECO.Reference:1 | [Problem frame - Make an economically workable contribution](#ecoreference1---problem-frame---make-an-economically-workable-contribution) |  |
| ECO.Reference:2 | [Problem and forces - Locally sound contributions can fail together](#ecoreference2---problem-and-forces---locally-sound-contributions-can-fail-together) |  |
| ECO.Reference:3 | [Solution - Connect calculation, exchange and economic arrangements](#ecoreference3---solution---connect-calculation-exchange-and-economic-arrangements) |  |
| ECO.Reference:3.1 | [Calculation rests on economic relationships](#ecoreference31---calculation-rests-on-economic-relationships) |  |
| ECO.Reference:3.2 | [What does each action contribute to the work as a whole?](#ecoreference32---what-does-each-action-contribute-to-the-work-as-a-whole) |  |
| ECO.Reference:4 | [Archetypal grounding - From a proposed service to a viable arrangement](#ecoreference4---archetypal-grounding---from-a-proposed-service-to-a-viable-arrangement) |  |
| ECO.Reference:5 | [Consequences and limits](#ecoreference5---consequences-and-limits) |  |
| ECO.Reference:6 | [Common failures and useful returns](#ecoreference6---common-failures-and-useful-returns) |  |
| ECO.Reference:7 | [Architectural Rationale](#ecoreference7---architectural-rationale) |  |
| ECO.Reference:8 | [Source use and currentness](#ecoreference8---source-use-and-currentness) |  |
| ECO.Reference:9 | [External contributions and entry](#ecoreference9---external-contributions-and-entry) |  |

## Part I - Calculation and discovery

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| 1 | [ECO.1 - Recover the Basis for an Economic Calculation](#eco1---recover-the-basis-for-an-economic-calculation) | Stable | prices; weights; exchange; opportunity cost. Which resources, terms and alternatives enter this comparison? | Existing MA/FIN accounts; ECO.3 if an exchange remains missing. |
| 2 | [ECO.2 - Reconsider Resource Use in Response to Price Signals](#eco2---reconsider-resource-use-in-response-to-price-signals) | Stable | price change; substitution; marginal use. What response do the available terms support? | ECO.1 for disputed prices; functional and operating feasibility. |
| 3 | [ECO.3 - Discover an Exchange between Different Plans](#eco3---discover-an-exchange-between-different-plans) | Stable | entrepreneurial discovery; different plans; exchange. Which proposed exchange can the parties carry out? | ECO.1 for calculation; ECO.4 for complementary commitments. |

## Part II - Commitments and adaptation

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| 1 | [ECO.4 - Form Resource Commitments for an Uncertain Venture](#eco4---form-resource-commitments-for-an-uncertain-venture) | Stable | resource mobilization; uncertainty; complementary commitments. What makes a first action or joint commitment attainable? | A proposed venture; ECO.3 when a new exchange must be found; OPS resources; FIN financing; EXD where understanding is missing. |
| 2 | [ECO.5 - Choose Exchange Terms for Private Information and Effort](#eco5---choose-exchange-terms-for-private-information-and-effort) | Stable | private information; effort; incentives; participation. Which terms make the contribution worthwhile and feasible? Can we pay for a check that rarely changes the result? | Proposed exchange; ECO.4 commitments or ECO.6 dependence where relevant. |
| 3 | [ECO.6 - Arrange Adaptation in a Dependent Trading Relationship](#eco6---arrange-adaptation-in-a-dependent-trading-relationship) | Stable | dependence; dedicated investment; adaptation; outside option. How will the parties handle a consequential change? | ECO.1 grounds; EAM/FIN consequences; OCE/CGOV for a selected organization change. |
| 4 | [ECO.11 - Set Contributions When Participants Can Leave Together](#eco11---set-contributions-when-participants-can-leave-together) | Stable | cost sharing, coalition, core, joint exit. Can we divide the bill so no group can pay less for the same result elsewhere? What will change after a first payment (§4.4)? | ECO.3 for alternative exchanges, ECO.6 for later options, MA.3 for assigned costs. |

## Part III - Shared and extended coordination

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| 1 | [ECO.7 - Coordinate Use and Renewal of a Shared Resource](#eco7---coordinate-use-and-renewal-of-a-shared-resource) | Stable | shared resource; renewal; access; collective rules. Can separate uses and contributions preserve the resource? | Physical and operating resource account; ECO.8 or ECO.9 when wider coordination or a change of rule is needed. |
| 2 | [ECO.8 - Join Direct Cooperation with a Wider Economic Order](#eco8---join-direct-cooperation-with-a-wider-economic-order) | Stable | direct cooperation; extended order; contribution to the whole. Which coordination mechanism fits each relation? What can each party still rely on (§4.2)? | The actual cooperation and exchange relations; ECO.7 for a shared constraint. |
| 3 | [ECO.9 - Decide Whether and How to Change Economic Rules through Their Working Practices](#eco9---decide-whether-and-how-to-change-economic-rules-through-their-working-practices) | Stable | institutional change; cultural evolution; capability. What does the rule provide? How would we notice a reason to change it? Should we keep it? | Current practice and a question about retaining or changing it; C.36 cultural continuation; IS.2 for barriers to use, HCD.3 for a possible capability gap. |

## Part IV - Efficiency and demand

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| 1 | [ECO.10 - Trace Efficiency Savings through Demand Responses (Rebound Effects)](#eco10---trace-efficiency-savings-through-demand-responses-rebound-effects) | Stable | Jevons; rebound; efficiency; demand; counterfactual. Does a unit saving change total resource use? Can we bound the share offset (§4.3)? | Unit-resource relation and counterfactual; ECO.2/.3 for changed prices and uses. |

# Economic Reasoning and Coordination Principles Framework Readme

## Practical entries

Use these Methods to examine how a plan can work economically. A price may be open to question, a technically feasible service may lack a customer commitment, or separate uses may exceed a shared supply. A lower resource cost per unit can also change demand. Start with the relation that matters to the result you need.

The following cases connect Methods to address larger questions. For a question one Method can answer, use the Table of Contents.

Start with what the recipient needs to establish, explain or decide. A buyer may need one payable amount, an undertaking it can offer several customers, or a way to price future orders. Use a reliable answer already available for the use it covers. If the job is to design the arrangement, begin with what its users must be able to decide. Work out which choices belong to them, which conditions you can set and which facts a specialist can supply. A quotation can establish the price at the stated quantity. The decision about which quantities to compare may still be yours. Give the result in the language of the receiving work, with the assumptions on which it depends.

### ECO-VENTURE - Turn a useful idea into a feasible service arrangement

- **Situation:** A proposed service needs a customer's order, a supplier's dedicated equipment and finance. Each party finds a different part uncertain.
- **Question:** Which combination of exchange terms, contributions and commitments can make the service attainable?
- **First useful result or blocker:** A finding about whether a first action or set of commitments is attainable, or a specific condition that remains open. If the assignment includes delivering the service, establish that the parties can supply it and carry out the required work.
- **Start with:** Use the existing contributions that fit. The following steps address questions that may remain.

1. Use [ECO.3](#eco3---discover-an-exchange-between-different-plans) if the exchange that could connect the parties’ plans still needs to be constructed. Establish a customer order from commitment to the terms. Check that the operating contribution needed to use an offered asset is available.
2. Use [ECO.1](#eco1---recover-the-basis-for-an-economic-calculation) for a disputed price or alternative-use assumption. Existing MA, FIN and OPS results can already answer the resource and financial questions.
3. Use [ECO.4](#eco4---form-resource-commitments-for-an-uncertain-venture) if the commitments depend on one another. Use EXD when a participant lacks an explanation needed to judge the proposal. A participant who understands and declines it may need different terms to participate, or the venture may need another counterparty.
4. Use [ECO.5](#eco5---choose-exchange-terms-for-private-information-and-effort) if private quality or later action makes the proposed terms unreliable. Use [ECO.6](#eco6---arrange-adaptation-in-a-dependent-trading-relationship) if dedicated investment makes adaptation or exit difficult. Where several customers share preparation, could some of them pay less by ordering together elsewhere? Use [ECO.11](#eco11---set-contributions-when-participants-can-leave-together) to find terms that cover the bill and keep departure from being cheaper even after customers gain access to the preparation.
5. If the undertaking requires implementation, carry the selected combination into the applicable agreements and operating work. Use [ECO.8](#eco8---join-direct-cooperation-with-a-wider-economic-order) when a rule for internal cooperation has been applied to an external supplier whose terms differ.

Suppose a supplier needs tooling that will lose most of its value if the customer cancels. Compare an adequate volume commitment, staged investment and a less dependent standard process where these are plausible. If the standard process gives the required result at an acceptable total cost, the firm can avoid dedicated tooling. If it cannot, assess who can decide on later adaptations, on what terms and with what contribution.

Now suppose a reusable interface and another qualified supplier become available. Reassess which risks and safeguards still matter and whether an acquisition proposal still serves a purpose. If the only remaining task is scheduling committed capacity, use the relevant OPS Method.

- **Stop or return:** A finding about the missing commitment can answer a diagnostic question. Use a sufficient existing agreement directly. For a claim that the service has been delivered, establish that the promised work reached its recipient under the agreed conditions.

### ECO-SHARED - Preserve access under a changed shared constraint

- **Situation:** Several local groups have workable allocations, but their combined use now threatens the resource or excludes other legitimate users.
- **Question:** Which shared constraint and coordination relation must their local arrangements retain?
- **First useful result or blocker:** A supported finding about the shared constraint, a feasible allocation with a way to adopt or adapt it, or an incompatibility the current arrangements leave unresolved.
- **Start with:** Use [ECO.7](#eco7---coordinate-use-and-renewal-of-a-shared-resource) to relate withdrawal, renewal and access. Use [ECO.8](#eco8---join-direct-cooperation-with-a-wider-economic-order) when local arrangements need a wider coordination relation. Use [ECO.9](#eco9---decide-whether-and-how-to-change-economic-rules-through-their-working-practices) if the question is whether to preserve, modify or replace a rule, taking account of the practices and capabilities each option requires.

For an allocation, start with the use or condition to be protected, where it matters and by when. Trace who can affect it. Determine which actions can be exercised together and what their combination permits at the point of use. For example, for water deliveries to several groups, separate the amount available over the whole period from what can reach the protected user in time. Compare the withdrawals that the rights holders can make in the same resource account, including successive draws from the same stock. A reservation for one group can limit what the others may take. A meter or balance may establish delivery. For actual use, also account for storage, losses and onward transfers. To design a new rule, find a decision within someone's authority that would protect the required use, then check what choices the rule still leaves to others.

The calculation can show that the water supply has recovered. Can each household now obtain water through the new digital procedure? Start from the households entitled to use the service, including those with no recorded attempt. Follow the steps from notice to receipt. Compare what each step requires with what people can get in time, and look for where any failed attempt stopped. If a required access code never arrived, that failure tells us nothing about the user’s ability to enter it. Check the conditions of use ([IS.2 §4.2](IMPLEMENTATION-FACILITATION-PRINCIPLES-FRAMEWORK.md#is242---distinguish-explanations-that-matter-to-the-finding-or-response)). To assess ability, check what people can do with the required access and usual help ([HCD.3 §4.2](Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd342---compare-explanations-that-could-change-the-finding-or-the-next-action)). To restore access, compare changes to the procedure, assistance and training. Publishing the rule proves neither access nor ability.

- **Stop or return:** Give the supported answer about the allocation or rule. If it remains limited by physical supply, access or capability, identify the missing contribution and obtain it when the task requires it and it is available.

### ECO-EFFICIENCY - Decide what a unit saving should change

- **Situation:** A process needs less energy or money per useful result, making several continuations possible.
- **Question:** How does a unit saving affect total use? If a choice is needed, should it reduce burden, expand valuable activity, retain capacity or help meet a cap?
- **First useful result or blocker:** Whether total use meets the cap, how it differs under the two arrangements, or what capacity the recipient can use. A break-even output is useful when the comparison turns on how much service will be delivered.
- **Start with:** Use [ECO.10](#eco10---trace-efficiency-savings-through-demand-responses-rebound-effects) to check a cap or, for a rebound question, separate the technical saving from changes in demand and calculate a threshold when it matters. Use [ECO.2](#eco2---reconsider-resource-use-in-response-to-price-signals) for a resource response to changed prices and [ECO.3](#eco3---discover-an-exchange-between-different-plans) when the released means could support another exchange. Use [ECO.7](#eco7---coordinate-use-and-renewal-of-a-shared-resource) or [ECO.9](#eco9---decide-whether-and-how-to-change-economic-rules-through-their-working-practices) when shared limits or their rules matter. To decide what else to undertake, follow a cheaper operation to a proposal that had been too costly. Compare using it to search, check a proposal, serve another customer or improve the method (STR.16 §4.2). What orders and work would each offer now bring? Count those demands once, even if they have already used the entire saving.

If the improved unit rate is half the former rate and holds throughout the proposed output range, twice the former output uses the same energy, provided setup and other uses within the boundary stay the same. Higher output is then possible on this energy account. Whether it can be produced and will be demanded depends on other constraints, value and the new costs of use. Compare attainable uses when the question calls for a choice.

For a resource cap, a reading or adequate bound on use over the regulated period can settle past compliance. Before the work, a supported upper bound on planned use can establish that the plan meets the cap. To explain a change in total use, compare what the recipients would use with and without the improvement. For useful expansion, assess the value of the extra output, the means to deliver it and the right to allocate those means. To claim a lower bill, identify the charge that changes and compare what each arrangement makes payable. A shift to a cheaper capacity band can lower a bill at the same consumption. Using fewer units under a fixed charge for the period can leave the bill untouched.

- **Stop or return:** Give the result the recipient needs. A justified cap decision or a confirmed available shift can finish its order. For a total-use comparison, state the assumptions that support the difference and which choice it can inform. Revisit the affected conclusion when its grounds change.

## Using the whole language

Start with the unresolved question and use applicable results already available. If a premise changes, reconsider the contribution that depends on it. The Architectural Reference explains the economic relations, sources and limits. Each Method includes instructions and examples.

Use Management Methods for financial, operating and organizational work, Explanation Design (EXD) for a needed explanation and Human Capability Engineering when a person needs to learn an operation. Core provides general development Methods. Use the [Foundational Thinking DPF Suite](https://github.com/ailev/FPF/blob/main/DPFs/Foundational%20Thinking%20DPF%20Suite/README.md) when mathematical, physical or computational modeling is needed.

# Economic Reasoning and Coordination Principles Framework Architectural Reference

## ECO.Reference:1 - Problem frame - Make an economically workable contribution

Economic reasoning asks how different plans, knowledge, purposes and rights can be connected with scarce means. A technically feasible construction can remain unavailable because its inputs cannot be obtained, its participants will not accept the terms or its effects undermine the arrangement on which it depends.

Use these Methods to examine economic calculation, exchange, resource commitments, adaptation, shared resources and the rules that coordinate their use. They also address what happens to feasible activity and total demand after an efficiency improvement.

Start with what the recipient needs to establish, decide or explain. A sufficient offer, agreement or observation can already answer the question. If you need to propose an exchange, start with what one party wants and look for a contribution another could supply on usable terms (ECO.3 §§4.1–2). To analyze a proposed action, trace it to the parties who can take or authorize it, the work they would have to do and the resources it would use. Follow each connection as far as a change could affect the answer. The buyer's organization, the people contributing to one delivery and the holders entitled to draw on the same resource can have different boundaries.

Choose how much detail to retain by trying a change which the proposed account would conceal. Keep the group total fixed and move a payment to another holder or a later date. Could the participant still make the promised purchase? Keep a supplier's capacity fixed and change what its other customers may call for. Could it still promise this delivery? Restore the distinction that changes the action or its required explanation. To guarantee delivery, find one arrangement the parties can carry out. At each decision, the party acting must have an authorised move that leaves a way to deliver in every case still possible on that party’s information. Work through later decisions on the same terms, including what happens if further information never comes (ECO.4 §4.3). A total, a bound or an applicable rule can already settle the question. Obtain a financial, technical, legal or statistical contribution when the economic conclusion depends on it.

## ECO.Reference:2 - Problem and forces - Locally sound contributions can fail together

A calculation can be correct while the quoted resource is unavailable. A working prototype can lack a customer order. An agreement between buyer and supplier can impose costs on other users of a shared resource. A change of flow can defeat a previously feasible allocation. A more efficient process can use more resources in total if output expands sufficiently.

To answer these questions, connect monetary comparisons with the formation of alternatives, access to resources and coordination under actual rules. Purposes help explain why participants act. Prices, commitments, rules and the work undertaken show how their different plans can fit together or fail.

Use formal models or qualitative reasoning as the question requires. A calculation establishes what follows from its assumptions. To apply it to actual people, organizations or markets, establish the relevant evidence and conditions. Use probabilities supported for that use, or show what follows in each case when the probabilities are open.

Further inquiry costs time and resources and may displace other work. Use C.11.DUA to compare investigating with using the available basis, giving a bounded answer, changing an action or stopping.

## ECO.Reference:3 - Solution - Connect calculation, exchange and economic arrangements

The eleven Methods are grouped by the economic contributions they provide. Start with the group that addresses the question at hand.

| Group | Contribution | Connection to further work |
| --- | --- | --- |
| Calculation and discovery: ECO.1–.3 | Establish what a comparison means, respond to relevant prices or construct a possible exchange. | Compare a newly feasible alternative. When terms change, establish whether the earlier result still holds or a different proposal is needed. |
| Commitments and adaptation: ECO.4–.6 and ECO.11 | Establish which commitments can be made together, assess incentives under private information, arrange adaptation under dependence or find contributions that cover a common bill when members can leave together. | Use the result to assess the venture or, where selected, to form an agreement, conduct operating work or change the organization. |
| Shared and extended coordination: ECO.7–.9 | Relate use to renewal, connect direct cooperation with wider coordination and assess or change the rule through the practices that carry it. | Check the physical limits, affected interests and capabilities the arrangement needs. |
| Efficiency and demand: ECO.10 | Follow a unit saving through changes in feasible use and demand. | Return conditional total effects to the purpose and existing comparison or portfolio methods. |

A proposal, calculation, agreement and delivered service each answer a different question. Use the evidence for the result being claimed. Which terms can the parties already rely on? Which part of the work still has to be performed (§4)?

### ECO.Reference:3.1 - Calculation rests on economic relationships

Mises’s calculation argument asks what makes unlike productive means comparable across exchanges. A solver can find an optimum for the objectives, prices and feasible operations it receives. To establish what that result means for the parties, use ECO.1 when a material input or its economic basis is open to question.

Use a monetary comparison for the participant’s stated purpose. Identify alternative uses of the resources and consequences of the options that the monetary account leaves out. The comparison need not measure everyone’s welfare. If a market price is missing, a physical comparison or a comparison against the purpose may still be possible. Use the relevant MA and FIN Methods for accounting and financial calculations.

For a choice, identify who faces which alternatives and by when. Follow each alternative to the holders whose rights, resources or actions can change its outcome. What will each be able to do, when, and what prior use must they forgo? A current total established for the required group and cutoff can answer a question about its cash. At that cutoff, include each amount once on the same basis. Adding the sums of disjoint groups that together cover the whole gives the same total, since each amount enters once. Remove overlaps before relying on the result. When the cutoff or coverage leaves the treatment of a transfer open, reconcile the entries, fees, currency conversion and any funds in transit that could change the requested total. For a holder's payment decision, establish what that holder can use by the deadline. Show separately the resources consumed, external payments and consequences for each holder whose position matters. A payment inside the group may cancel in its total while changing which payments the members can make (§4). If all that was requested was the amount a member owes, the effective agreement can settle it. [Financial incidence](https://fpf.tools/FIN.1:4.2) · [Displaced uses](https://fpf.tools/FIN.6:4.1)

**Who could act together instead?** A payment that cancels across the whole undertaking can still affect what some participants would pay by staying. For each group able to make another arrangement, ask which payments it would escape, what means it could keep and how much it would have to spend instead. When each would get an equivalent result and the members can redistribute all the payments freely in time, this comparison limits what we can charge them together. Test the actual charges before proposing new ones. [Find contributions that meet all those limits](#eco11---set-contributions-when-participants-can-leave-together). If the terms would change the work or access to it, return to the alternatives each group could then obtain.

Hayek explains why a participant can adjust to a price change while the cause of the price change is still open. Use ECO.2 to examine the local response. Use ECO.3 to develop a new exchange if the available alternatives do not meet the parties’ plans.

### ECO.Reference:3.2 - What does each action contribute to the work as a whole?

When choosing how to coordinate work, ask which actions make up the work, which use a result supplied by others and which depend on an agreement. The same action can contribute to several decisions. Identify what each decision depends on before assigning the work.

Work back from the result that would warrant a decision. Trace a contested claim to a source that could support it or a comparison that could settle it. For each such step, try carrying it out with the knowledge, powers and means available to its performer. Work forward from the contributions the participants can make. At what point does the decision still lack a necessary comparison, fact or authorized act?

Even if a calculation is correct on its own terms, ask whether its inputs describe the alternatives actually available. Establish any missing interpretation, obtain qualified help or change the comparison. If the meaning remains open, report which part of the conclusion depends on it. For recurring work, consider who could learn to supply the missing judgement.

Trace separately the flows of resources, contract dependencies, organizational assignments, constituent work and transmission of a practice. What does each party have to do under the terms in force? Who uses each contribution, and what does it enable them to establish, choose or do?

To distinguish supplying an earlier result from carrying out part of the work now, identify what each participant was commissioned to do and which part of that work they performed. To design a way of evaluating future offers, trace each judgement the evaluator will need back to an operation or available information that could supply it under the proposed terms. Different parties can perform those operations (§4).

For a choice involving several units of an organization, trace each unit’s authority and the effect of its commitments on the others’ resources. A common rule can establish who may act throughout its scope. To promise independent choices, check that the participants could exercise their rights together under every permitted combination of demands. If you transfer a decision, trace the observations it uses back to whoever obtains and reports them. With the new powers, would that party still have a reason to do both in time? Reconsider the terms or the assignment if that work would cease (ECO.5 §4.2). See [Library.Reference §1.4.11](https://fpf.tools/Library.Reference:1.4.11).

Allocate the work according to capability, access and authority. A practitioner or service may perform the whole analysis, or several participants may supply parts. A model can calculate an offer while acceptance belongs to a party with authority to commit resources. The arrangements must make the relevant capabilities, resources and results available where the work needs them.

## ECO.Reference:4 - Archetypal grounding - From a proposed service to a viable arrangement

Suppose a firm proposes a monitoring service. A customer has a use for it, a supplier can prepare equipment and a funder can supply finance. The supplier needs dedicated tooling, the customer may cancel early and the funder requires an order. The technical and financial accounts leave open how the parties can meet these conditions together.

A service developer checks the supplier’s delivery date while comparing routes and constructing the service. The customer’s required start tells the developer which dates could work. The supplier’s signed volume commitment can support planning before a single delivery. Manufacturing the equipment fulfils part of that commitment. It is separate from the developer’s reasoning about the offer. If the supplier also undertakes installation as part of delivering the service, trace what the installer must do. If the developer instead relies on an earlier inspection report, check which assumptions the findings support (§3.2).

Use [ECO.3](#eco3---discover-an-exchange-between-different-plans) to identify what each party can contribute and which plans the exchange would serve. Use [ECO.1](#eco1---recover-the-basis-for-an-economic-calculation) to examine prices and attainable alternatives, and [ECO.4](#eco4---form-resource-commitments-for-an-uncertain-venture) to identify what can be done first or which commitments can be made together. A small demonstration can answer a technical question. Whether the customer can pay requires financial grounds. Suppose the manager can add all the quoted amounts but cannot tell whether one of them is an internal allocation credit or an obtainable price. The sum is correct on those inputs. The manager must resolve their meaning before using it as a purchase budget ([ECO.1 §5.1](https://fpf.tools/ECO.1:5.1)).

Use [ECO.5](#eco5---choose-exchange-terms-for-private-information-and-effort) to assess whether the proposed terms make the required quality and effort worthwhile for those providing them. With [ECO.6](#eco6---arrange-adaptation-in-a-dependent-trading-relationship), compare protection for dedicated tooling and a less dependent standard process. Include an organizational alternative if it offers a credible response. Use the relevant MA, FIN, OPS and EAM results in the comparison.

The standard process may serve the customer at an acceptable cost with less dependence. If it misses the required quality, assess whether the parties can undertake the dedicated arrangement on the stated terms. A demonstration can finish an order for evidence about the equipment. To recommend an offer for the whole service, follow the same proposal through the customer's conditions, the supplier's investment and the funder's release of money. A signed order for one specification and a financing offer for another can both be genuine while leaving this service unfunded. Locate the unfulfilled condition. If asked to design a way forward, work back from that condition to what the next party needs and when. Which part could someone already supply, and would that let the next party act (ECO.4 §4.2)? Develop a proposal within your remit and check that the participants’ available contributions and effective terms can sustain it. Obtain their input where the proposal depends on information they hold or the design requires their participation. To put changed commitments into effect, obtain the decisions their terms require.

Reusable tooling and interchangeable suppliers change the parties’ dependence. Recheck the affected conclusion and use the earlier calculations where their costs, quantities and terms still hold. Reorganization requires its own grounds.

**Could the customer pay?** Suppose the customer is a cooperative. Adding the cash of its branches by region and then adding the regions works under §3.1 if the amounts cover all its cash once at the same cutoff. Adding a branch balance again to its region counts it twice. A transfer to the central office can leave group cash unchanged and the branch unable to pay its supplier. The purchasing policy requires an authorized signature at every branch and at the centre. That answers who must sign. Whether the centre’s reservation limits a branch purchase depends on which fund it binds and which right the branch holds. To promise both purchases, check that the common funds and purchasing powers cover them when due (§3.2).

## ECO.Reference:5 - Consequences and limits

Participants can assess and construct economic arrangements using knowledge and authority distributed among them. The comparison may also establish that none of the available arrangements resolves a particular incompatibility.

Use the eleven Methods for the economic relations described here. For a question about macroeconomic forecasts, monetary or credit theory, taxation, competition law, auction design or welfare analysis beyond that scope, obtain the relevant specialist contribution.

Identify whose purpose an arrangement serves and who bears its burdens. Use the relevant rights, resources and evidence to assess whether the promised outcome is attainable. A decision establishes what was decided, including a refusal or permission. Establish any commitment from its applicable terms and delivery from the work performed.

## ECO.Reference:6 - Common failures and useful returns

| Failure in work | Contribution to recover |
| --- | --- |
| A model’s optimum cannot be attained at the assumed prices. | Use ECO.1 to establish which prices and resources are available and what the calculation supports under those conditions. |
| Further explanation has produced no commitment. | Use ECO.4 to distinguish a need for understanding from disagreement or unavailable means. Use ECO.3 if a different proposal is needed. |
| An inexpensive offer leaves the supplier exposed after investing in dedicated assets. | Use ECO.6 to examine the exposure, attainable outside options and proposed arrangements for later adaptation. |
| Each member would pay more alone, yet several could pay less together elsewhere. | [ECO.11](#eco11---set-contributions-when-participants-can-leave-together) tests whether any division of the bill can remove that saving. Revisit what departing members could use after preparation. |
| Allocations fit separately but violate the common constraint when combined. | Use ECO.7 to establish the joint physical and access conditions. Use ECO.8 if a wider coordination relation matters. |
| A copied rule lacks the capability or practice that made it work elsewhere. | Use ECO.9 to establish which contribution is missing and how it could be maintained or transmitted if the rule is to be used. |
| Lower resource use per unit is reported as a total saving. | Use ECO.10 to compare total use against the relevant counterfactual, including changes in demand within the comparison’s scope. |

Use these returns when the failure occurs.

## ECO.Reference:7 - Architectural Rationale

These contributions can fail independently. Ranking existing alternatives leaves open whether a new exchange can be formed. A party may understand a venture and still decline it or lack the necessary means. Even with an assignment for every shared cost, the participants may have to change their contributions to match an outside offer open to some of them. Acceptable initial incentives can leave a costly later adaptation. Shared-resource arrangements and economic rules can also affect people outside the original transaction.

Use results from Corporate Finance, Management Accounting, Financial Domain Modeling, Operations Management, Organization Change Engineering and Corporate Governance when the economic question needs them. Economic reasoning can also inform development and strategy when exchange, resource use or coordination affects the proposed direction.

Use FPF for agency, composition of Methods, choice, uncertainty and cultural evolution. Use the relevant Foundational Thinking Methods for mathematical, physical or computational modeling. Here the contribution is the economic mechanism that connects those results to the parties’ plans and resources.

## ECO.Reference:8 - Source use and currentness

The Methods draw on historical accounts of economic mechanisms, disagreements among those accounts and later research on particular questions. Use a source for the mechanism it explains and within the conditions its evidence supports.

| Source line | Adopted contribution and limit |
| --- | --- |
| Mises and Hayek | Economic calculation, distributed knowledge and the coexistence of local and extended orders. These do not become blanket verdicts on every public service or a fixed hierarchy of methods. |
| Huerta de Soto | Discovery of opportunities among different plans and the temporal, heterogeneous character of productive means. Actual discovery and provision retain resource costs. |
| Williamson | Comparison of feasible ways to adapt under dependence; no automatic preference for integration. |
| Akerlof and Holmström | Private information, private action, participation and incentive consequences; model assumptions remain explicit. |
| Cooperative game theory | [ECO.11](#eco11---set-contributions-when-participants-can-leave-together) applies the core of a cost sharing game to joint departures where savings can be shared freely. Rights, payment dates and the response of other participants can change what a departing group can secure. |
| Ostrom and later polycentric-governance research | Shared-resource arrangements, interacting centres and change over time; no guarantee from the label “polycentric”. |
| Foss, Klein and Murtinu | Resource mobilization and differences in understanding novel ventures; conceptual accounts do not guarantee stakeholder agreement. |
| Rebound research, including recent AI work | Demand and wider-use responses to efficiency, with explicit causal and measurement limits. |

Each Method links the sources that inform its instructions. The rebound discussion includes the [FAccT 2025 analysis](https://facctconference.org/static/docs/facct2025-206archivalpdfs/facct2025-final37-acmpaginated.pdf). Hayek addresses different local and wider orders in [The Fatal Conceit, pp. 18–19](https://www.mrsmuellersworld.com/uploads/1/3/0/5/13054185/fatal_conceit_by_hayek.pdf). Use a contribution if it still answers the question under the relevant conditions. Compare later work when it changes a premise, explanation or limit on use.

Reconsider a Method when new evidence changes its explanation, a relevant institution or technology changes, an external method no longer supplies the same contribution, or use exposes a missing operation. Keep the parts of the reasoning whose grounds still hold.

## ECO.Reference:9 - External contributions and entry

Use [FPF B.1](../FPF-Spec.md#b1---holon-aggregation-and-part-whole-construction) when an economic conclusion about a whole depends on how results for its parts combine. B.1.5 explains the relation between constituent and encompassing methods. For a financial comparison where the parties' holdings or the boundary of a group matter, [FDM.2](FINANCIAL-DOMAIN-MODELING-PRINCIPLES-FRAMEWORK.md#fdm2---choose-party-and-group-boundaries-for-financial-modeling) helps construct the account. Use FDM.3 for the events and flows the contract provides for. To establish what happened and how it changed a position, use [FDM.4](FINANCIAL-DOMAIN-MODELING-PRINCIPLES-FRAMEWORK.md#fdm4---establish-what-a-financial-action-changed). C.11.DUA supports proportionate inquiry and C.36 explains the continuation of practices.

Use the Management Suite for the cited financial, accounting, operating, asset, organizational or corporate work. Explanation Design (EXD) addresses explanation. Human Capability Development (HCD), in the Human Capability Engineering Suite, addresses human learning. Use existing qualified contributions directly. Obtain or develop a missing result when the economic question depends on it.

Use the [Foundational Thinking DPF Suite](https://github.com/ailev/FPF/blob/main/DPFs/Foundational%20Thinking%20DPF%20Suite/README.md) to construct or interpret a mathematical, physical or computational model when that contribution is needed.

When a supplying Method changes, reconsider the economic conclusion that depends on the changed operation or condition. Use the still-applicable results directly. The Table of Contents and the connected examples in the Readme provide entry points. Stop when the requested result is supported. For the starting question of an economic calculation, see [the earlier ECO.1:4.1](https://github.com/ailev/FPF/blob/1e57ccda08ebbb9d49b7b2190bc2740b72075a13/DPFs/ECONOMIC-REASONING-AND-COORDINATION-PRINCIPLES-FRAMEWORK.md#eco141---recover-the-decision-and-the-consequential-numbers) and [the current ECO.1:4.1](#eco141---identify-the-economic-question-and-the-quantities-that-matter).

## ECO.Reference:End

# Part I - Calculation and discovery

## ECO.1 - Recover the Basis for an Economic Calculation

> **Type:** Method pattern
> **Status:** Stable

### ECO.1:1 - Problem frame

Use this Method when the economic meaning of a calculation is unclear. A price or weight may refer to a real offer, a past exchange, a displaced use or an assumption in a model. Start with a quantity that matters to the question. Establish what it represents, under what conditions, and what comparison follows. If a required input remains open, give the result conditionally.

Use a quotation or resource account directly when it covers the specification, time and access relevant to the question.

### ECO.1:2 - Problem

An optimizer can solve a model whose numbers have different economic meanings. An internal transfer price may implement an allocation policy, an old purchase price can record a past exchange, and a reported shadow price concerns the optimal value under a change to a stated constraint. Its meaning for the proposed change depends on the sensitivity conditions in ECO.1:4.2. Substituting one for another can make an unavailable alternative look attainable.

State the exchange conditions and rights under which a monetary consequence follows. Physical feasibility and the effects on different participants can require separate accounts. To compare satisfaction across people, identify grounds for that comparison.

### ECO.1:3 - Forces

Use enough detail to distinguish the alternatives open to the participants. A price can coordinate unlike resources while each party knows only part of the circumstances. A new arrangement may have no established market price. A conditional calculation or a comparison of physical outcomes can still inform the work.

### ECO.1:4 - Solution

*What must the calculation establish, and for whom? → What can the parties use or exchange, and when? → Which alternative would each give up? → How far does the quoted rate apply? → Who gains, who pays and which transfers could they make in time?*

#### ECO.1:4.1 - Identify the economic question and the quantities that matter

Identify what the calculation must establish, whose use or choice it concerns and when the resources matter. If you are choosing the account, start from an action the recipient could take and ask which differences between admissible alternatives could change it. For a question about a total, establish its coverage and date. For a payment decision, keep the total fixed and vary who controls the funds. Could the payer still use them in time? Retain the holdings and transfers that could change the answer ([ECO.Reference §4](https://fpf.tools/ECO.Reference:4)). For a group obligation, follow the rule that makes one member's funds available for another's use. Reuse an MA, FIN or FDM account when it preserves the distinctions that the question requires.

For each quantity that matters to the calculation, check whether it is given as a premise. Otherwise trace it to what set its value. When the same figure fits an allocation rule and an offer, establish which set the figure or keep both readings. For each quantity, establish whether it denotes an offer, a completed transaction, a budget allocation, an anticipated exchange, a forgone use or a model weight. Identify relevant quantity, quality, location, timing and access. Which supply and terms does the stated price cover (§5.1)?

#### ECO.1:4.2 - Connect the comparison to feasible exchange and use

For an offer, establish who can obtain which supply and under what terms. A nonmatching specification or missed delivery window can exclude the offer for this plan. Use an accepted commitment to establish what the parties have agreed and delivery evidence to establish what reached the recipient.

To find a displaced use, put the proposed job into the schedule. Check which other jobs would lose time and which could be moved or supplied another way. Compare with the best use otherwise available for the stated purpose. Historical acquisition cost and the current forgone result can differ. For a new arrangement, use a comparable offer when its differences can be accounted for. Otherwise give a conditional value or compare physical outcomes against the participants’ purposes. Identify whose payment changes, whose existing authority can be exercised and whether a new opportunity is available during the released interval. For an internal allocation, establish separately what the holder can commit under the applicable budget rule (§5.1).

Keep model weights with the objective and constraints that define them. A shadow price can show the marginal contribution of relaxing a specified constraint. For a solver’s multiplier, check the sign convention, units and what the solver guarantees for this model and direction. Does it give a rate for small changes in that direction or only a bound? If both sides of the constraint are multiplied by the same positive factor, the same physical relaxation now has that many times its former numerical size. Divide the corresponding multiplier by the factor to preserve its contribution. Where several multipliers are valid, a solver need not return that particular one. Even a valid upper bound on the gain leaves open whether any plan earns it. If the bound settles the question, you can stop without computing the exact gain. For example, if the upper bound on the extra return for the entire lot falls short of its price, buying the lot cannot pay for itself on those terms. If the comparison is still open, check what a feasible change in the plan would earn or recompute the optimum at the quantity offered (§5.3). To claim someone can buy the resource at that price, establish the available offer and their right to use it.

For a purchase, compare what is feasible with and without it at the quantities on offer. First allow for what we could gain by using the present resources differently. If you use a rate, [find how far the gain can continue at that rate](https://fpf.tools/C.11.CRC:4.2). Look for another limit that might cap the gain. Compare how much of the lot we could use with how much we would have to pay for. To maximize a monetary return, set aside any lot whose best possible return after payment falls short of what you can already obtain. For a lot still in contention, find its best feasible use or bound the return closely enough to decide. What would it add over the best plan without a purchase, before paying for the lot? If the price is fixed for that lot, subtract it once. Compare the resulting net gains, including the option to buy nothing. A quoted price can also change the plans available. Check the payment at the time it falls due. To find the highest price worth paying, compare the best use of the lot before payment with the best plan without it. Their difference is the break-even price only while both sets of plans and their other consequences stay fixed. Otherwise check which plans remain feasible at each price, including the means to pay (§5.3). [How much of the gain requires a purchase? (§5.3)](https://fpf.tools/ECO.1:5.3). [Compare a change in capacity (FPF C.11.CRC:5.3)](../FPF-Spec.md#c11crc53---operations-constraint-intervention).

#### ECO.1:4.3 - Return the comparison that the grounds support

Use the supported quantities and time conditions in any further accounting or financial calculation. Identify whose opportunities or burdens the monetary account omits (§5.2). With several criteria the evidence may leave alternatives incomparable.

When a change helps one participant and harms another, give the effects in their own accounts. Use an agreed group criterion or a comparison the participants' accepted preferences already settle. Where a transfer changes only the two balances, each unit received costs the payer one unit and both require at least their outside return, the transfer must cover the recipient's shortfall and fit within the payer's surplus. Intersect those terms with the amounts they can actually transfer in time. For each such transfer, both parties reach at least their required returns (§5.2). If a transfer is restricted or costly, apply those terms before recommending it. If the group has left that trade to its members, give them the distribution and the choice that remains. For an order to report the distribution, show the affected holders, amounts, dates or other consequences at the detail the recipient needs. [Comparing consequences for the decision](https://fpf.tools/PSDA.6:4.1)

If a missing price matters, identify what can already be established from a range, physical limits or the intended use. A matching offer or a new exchange under ECO.3 may resolve a remaining question. Seek it when the likely gain warrants the work. Stop when the evidence supports the requested finding, comparison or choice, including a conditional answer where appropriate.

### ECO.1:5 - Archetypal Grounding

#### ECO.1:5.1 - A cheap plan priced in internal credits

The depot manager asks what a quoted figure could buy. Suppose the repair depot can buy a compatible part for €90 delivered this week. Its spreadsheet prices an internal job at 40 machine credits plus €30 for material. Credits allocate booked machine time. They do not buy more machine time, and the machine has no slot this week. Treating a credit as one euro therefore leaves the apparent €70 plan unsupported. A new internal charge could change the job’s reported cost without changing what the manager can spend.

A nearby provider offers the machining this week for €65 if the depot supplies material it must replace for €30. If fit and warranty are equivalent, the two available routes cost €95 and €90. If no matching machining offer can be found, the internal job still lacks a machine slot. Recomputing its allocation does not supply one.

The 40 credits can still be used for their scheduling purpose. Use euro terms for the monetary comparison and capacity evidence for this week’s availability. Return to §4.2 if someone offers to exchange a credit for an hour on the machine.

#### ECO.1:5.2 - A choice without a market quotation

One feasible repair closes access in the morning, the other in the evening. Find out who loses a use in each interval and what alternatives they have. Where preferences conflict, take [that comparison](https://fpf.tools/ECO.1:4.3) to those entitled to choose.

**Could both sides gain from a transfer?** Suppose a group consists of X and Y, one alternative adds 12 to X’s cash and takes 5 from Y’s compared with the other, and these are the only changes at the same date in the same currency. Group cash rises by 7. A condition that each must at least break even rules out that distribution. To design a distribution, derive the transfer from both participants' conditions. Suppose a fee-free payment from X to Y is allowed, can reach Y on that date, and has no other consequences. After a payment of t, the changes are 12 − t for X and t − 5 for Y. Both break even or gain for any t from 5 through 12. Group cash still rises by 7. The two limits in §4.3 are what the recipient needs and what the payer can spare. A transfer above 5 and below 12 gives both a strict gain if those amounts are available.

#### ECO.1:5.3 - A useful marginal value inside a model

A workshop has ten usable machine-hours and demand for up to twelve identical one-hour jobs. Each completed job contributes €30 after the other relevant variable costs; the remaining inputs and commitments permit any of these jobs. The model's best contribution rises from €300 at ten hours to €330 at eleven and €360 at twelve. A thirteenth hour adds nothing under that demand limit.

Each of the next two usable hours adds €30 in this model. If the workshop can buy a matching hour for €20 and staff it, the extra job contributes €10 after the purchase. Recalculate that margin if demand, the job mix or the available inputs change.

What if the workshop had planned only nine jobs? Doing twelve instead adds €90 before paying for extra hours. It could gain €30 of that without buying anything, by using its tenth hour. After paying €40 for two hours, it gains €50 over its plan and €20 over the best use of the original ten. That comparison assumes it can get and use both hours. If the workshop plans to pay for the second from the first sale, [when will it have the money](https://fpf.tools/FIN.2:4.2), and who can commit it?

Suppose instead that the supplier sells only a block of three hours for €60. We can use two and must pay for three. Even the best plan adds just €60 before payment. Buying the block leaves us level with the best plan for ten hours. The additional €30 over the old nine-job plan is available without the purchase. Use §4.2 to recover the comparison that isolates the value of the offer.

Suppose the two hours for €40 are again on offer, but the supplier now requires payment before work begins. The workshop can spend only €30 then. It cannot borrow, get an advance or split this order. A price of €40 is below the €60 the extra work would bring, yet this plan is unavailable. If this two-hour order is the only offer, every lower whole-euro price is negotiable on the same terms and funding is the only additional limit, €30 is the most the workshop can offer. At €30 it would gain €30 over the best use of ten hours. The change in the payment deadline leaves the physical limit in [C.11.CRC §5.3](https://fpf.tools/C.11.CRC:5.3) intact.

### ECO.1:6 - Bias-Annotation

A convenient number can be mistaken for the exchange or constraint it represents. Conversely, a disputed input need not defeat the rest of the calculation. Preserve the supported arithmetic and correct the claim about what the number means.

### ECO.1:7 - Conformance Checklist

What does the recipient need to establish, and do the quantities, holders and dates in the calculation distinguish the alternatives that could change that answer? Where an aggregate supplies the answer, give the grounds for using it. For a resource claim, establish who can obtain what under the terms considered. Keep relevant forgone uses, obligations and unpriced consequences with the resulting comparison. Identify any unresolved exchange or physical constraint that limits it.

### ECO.1:8 - Common Anti-Patterns and How to Avoid Them

- **A computed price is treated as an offer.** Establish what the number means in the model. If supply is claimed, establish what someone can obtain on those terms.
- **An unpriced consequence is set to zero.** Keep it as a separate decision consideration or a stated constraint.
- **No complete price system, therefore no action.** Use the comparison that the available physical, contractual and purpose-based grounds already support.

### ECO.1:9 - Consequences

The comparison may give a supported ranking, a conditional one or a finding that an apparently cheap option is unavailable. Any of these can answer the question within its scope.

### ECO.1:10 - Architectural Rationale

An economic comparison uses both a calculation and a basis for interpreting its inputs. Keep the valid mathematical or accounting result when an exchange condition is missing. A common measure of social value requires grounds beyond an ordinary monetary calculation.

### ECO.1:11 - SoTA-Echoing

**What does a price let us compare?** We **adapt** [Mises, *Economic Calculation*, §2](https://mises.org/online-book/economic-calculation-socialist-commonwealth/2-nature-economic-calculation). Trace a monetary comparison of unlike resources to exchanges on which the participants can rely (§§4.1–4.2). Where those terms are missing, compare physical outcomes with the purposes they serve. The price does not settle how people value effects outside the exchange (§4.3).

**What can we afford to pay?** We **adopt** [ACCA’s *Relevant costs*](https://www.accaglobal.com/gb/en/student/exam-support-resources/fundamentals-exams-study-resources/f5/technical-articles/relevant-costs.html) for the change in cash flows, including returns foregone. For a change in capacity, **adapt** the bound in [C.11.CRC §4.2](https://fpf.tools/C.11.CRC:4.2). A rate per unit can settle a divisible change within its range. We compare whole lots against the best use of the old means and check who can pay in time (§§4.2, 5.3). Replanning takes more work but can reverse the conclusion drawn from comparing with the old schedule. Keep assumed model weights conditional on their meaning for the participant. Reconsider when access, exchange terms, alternatives or the intended use change.

### ECO.1:12 - Relations

Use MA.1 for a resource-and-cost account and FIN.6 for investment comparison with supported cash flows. Use ECO.1 to establish a disputed input or a condition of exchange. Use ECO.2 when prices change and ECO.3 when a new exchange is needed. C.11.DUA helps assess the value and cost of resolving a remaining uncertainty.

### ECO.1:End

## ECO.2 - Reconsider Resource Use in Response to Price Signals

> **Type:** Method pattern
> **Status:** Stable

### ECO.2:1 - Problem frame

Use this Method to establish what a changed price or offer means for the use, substitution or supply of a resource. Identify which exchange has changed and whether the terms apply to the work in question. When the task calls for a response, compare feasible adjustments with continuing the present plan. Report the grounds for a change or for keeping the plan.

Investigate why the market changed when that explanation is requested or would improve the response enough to justify the effort. Apply an adequate operating rule directly to a routine purchase it already covers.

### ECO.2:2 - Problem

Stale internal figures can hide a newly costly input. A new price for a different grade, quantity or delivery date can be irrelevant to the present work. Establish whether the price applies. A supported substitution can proceed while the wider cause is still unknown.

### ECO.2:3 - Forces

A price can convey information beyond one participant’s knowledge while omitting conditions important to its use. An inexpensive reversible adjustment and an irreversible investment need different grounds. Access and service obligations may exclude the cheapest purchase.

### ECO.2:4 - Solution

*Which exchange changed? → Which uses, purchases or sales could it affect? → What could still do the work? → At what volumes would switching pay? → What would we need to know before committing?*

#### ECO.2:4.1 - Establish the changed exchange

Compare unit, specification, quantity, time, location, payment and access. Identify what changed and whether existing obligations fix the terms for this work. A change in delivery or service can matter even when the quoted amount stays the same. Check the periods and quantities covered by the offer against those still open to choice (§5.2).

Choose the quantity over which the decision changes expenditure. For a purchase of one additional unit, establish the terms for that unit. For a change of supplier or order size, follow the terms across the units they cover. A volume discount may reprice the whole order, and a setup charge may be incurred once for several orders. Price each feasible purchase at its actual terms and include any storage or delivery it requires. The price paid for earlier units may differ from the price now attainable. Use ECO.1 when the meaning of an input remains in question.

#### ECO.2:4.2 - Construct feasible responses

When a response is needed, consider what changes the work permits. Trace the input to the operation that uses it. Try cutting the input or delaying it. What would the operation lose? Look for a way to supply that contribution with less of the input, at another time or with something else the operator or a supplier can provide. It may be possible to reduce use per result, substitute an input, change timing or output, increase supply or maintain the present use. For additional supply, trace a proposed delivery back to the capacity and inputs it would need and the work it could displace.

For each proposed response, establish the contributions it requires. A substitute may need another tool, skill, inspection or delivery arrangement. Check that it supplies the required function under the conditions of use (§5.1). When that engineering result is missing, use SYSE.9 to obtain and apply it. Use OPS.14 to compare operating alternatives and transition costs, MA.1 for a missing resource account and FIN.6 for an investment comparison if a longer commitment is involved.

Compare the attainable net effects over the relevant period, including transition and forgone uses. Retain differences in performance and affected interests alongside the monetary comparison.

For comparable outputs, subtract the new variable bill from the old one at the same output. Compare that saving with the extra fixed costs of switching over this period. Include changeover, add any new standing charges and subtract the charges that would cease. Keep a charge you are already committed to in both bills if it remains payable. Switching costs no more if the saving covers the net addition. With constant positive savings per unit and a positive net addition, divide that addition by the unit saving and retain feasible volumes at or above that threshold. For whole units, round the threshold up and check which order sizes are available. With unchanged or lower fixed costs and positive unit savings, all feasible volumes pass this cost test. A lower bound on volumes need not itself be attainable. If rates change, compare whole bills at the applicable tariffs, including any repricing of earlier units. The advantage need not persist at larger orders (§5.1).

#### ECO.2:4.3 - Match the response to what remains unknown

For a small reversible change, an applicable offer and a sufficient functional account may settle the question. For a long commitment, identify whether uncertainty about persistence, access or substitution could change the comparison or the grounds for relying on it. Seek further information when it is worth the cost, or give the conditional plan the evidence supports.

A price may rise because of supply loss, demand growth, altered quality, taxes or market power. For a causal question, compare offers and transactions on like terms. Follow the change back from the bill. Separate changes in the quantities, grades and charges it covers. For an unchanged specification, compare orders and available supply before and after the change. A fall in deliveries against unchanged orders gives a reason to investigate supply, though it need not identify the cause. Check those differences against records for the period. Leave the cause open where the evidence cannot distinguish the accounts. If the question concerns the response, applicable terms can already justify reducing use or substituting. When proposing or selecting an action, state which conditions support it and what change would call for reconsideration.

### ECO.2:5 - Archetypal Grounding

#### ECO.2:5.1 - A substitute becomes worthwhile

Suppose two packaging inserts meet the same performance requirements and differ only in the stated costs. The current insert uses two units at €3 each, so it costs €6. The other uses 1.5 units at €4 each, plus €0.50 handling, for €6.50 per package. In this case both protect the product throughout handling. Without that finding we would have to settle the functional question in §4.2.

A matching offer raises the first material to €4 per unit. The current insert now costs €8. The substitute saves €1.50 per package before the €150 changeover. For a confirmed order of 200 packages that gives €300 gross and €150 net saving. Under these terms a practitioner with the necessary authority can select the substitute while the market cause remains open.

If 50 packages remain before a contracted cheaper delivery, the €75 gross saving would leave the substitute €75 more expensive after changeover. At 100 packages the €150 gross saving covers the €150 changeover exactly. Under the stated assumptions the monetary costs then tie, so another consequence can matter. If functional qualification is missing, include its cost, timing and outcome in the comparison. For an offer restricted to certain order sizes, use only those sizes in the comparison.

Now change just the tariff. Suppose that from 200 packages the current material costs €3.50 per unit for the entire order. At 150 packages switching saves €75 after changeover. At 200 the current insert costs €7 per package, so switching would save only €100 before changeover and cost €50 more overall.

#### ECO.2:5.2 - A price has a different scope

Suppose the electricity contract fixes the unit price for today’s shift. A spike in tomorrow’s spot price leaves today’s contracted payment unchanged at the same quantity and terms. It can change the opportunity to sell stored energy or the terms of future production. Establish the relevant exchange before recommending a schedule change. Under §4.1 the same quotation can affect one choice while leaving the other untouched.

### ECO.2:6 - Bias-Annotation

A newly published price may not apply to the participant’s work. A preferred substitute may have a transition cost that its quoted price omits. Include the present arrangement where it is still feasible and identify the conditions that support each compared option.

### ECO.2:7 - Conformance Checklist

Which terms changed, and do they apply to the exchange in question? For a proposed response, does the comparison cover the quantity priced together, any shared changeover and the obligations the producer must still meet? Establish that the necessary complements are feasible. State what the evidence establishes about the price, the response or its cause, according to the question.

### ECO.2:8 - Common Anti-Patterns and How to Avoid Them

- **Every price movement triggers a market investigation.** If the question concerns an operating response, examine what the applicable terms already support. Investigate the cause when the task or remaining uncertainty requires it.
- **A cheap input is treated as a cheap result.** Carry substitution through performance, complementary work and transition.
- **Internal historic prices hide a changed external opportunity.** Recalculate the consequential next use rather than replacing every accounting number.

### ECO.2:9 - Consequences

Participants can adapt resource use to changes elsewhere using local knowledge and applicable terms. Those terms can also support retaining the current plan. To assess effects on different parties, examine their interests and consequences outside the price.

### ECO.2:10 - Architectural Rationale

A participant combines local knowledge about possible responses with exchange terms formed elsewhere. The work of forming and interpreting the terms can be distributed, as can production. Match the depth of inquiry to the result and the commitment it will support.

### ECO.2:11 - SoTA-Echoing

[Hayek, The Use of Knowledge in Society, §§V–VI](https://oll-resources.s3.us-east-2.amazonaws.com/oll3/store/titles/92/Hayek_0766_EBk_v6.0.pdf) explains how a participant can respond to a scarcity signal without knowing its complete cause. We adopt this use of distributed knowledge when the observed terms apply to the exchange in question.

A detailed market model can be worth the work when the question concerns future price formation or a commitment depends on it. For a bounded substitution, the applicable offer may already answer the question. Current prices may reflect power or leave effects unpriced. Reconsider the affected conclusion if the offer, the functional substitute or the commitment horizon changes.

### ECO.2:12 - Relations

Use ECO.1 for a disputed calculation basis and ECO.3 to explore a new exchange when current offers no longer meet the need. Use OPS.14 for operating comparisons, MA.1 for resource accounts, FIN.6 for investment and SYSE.9 when you need a specialist to establish whether a proposed change will work under the conditions of use. Use ECO.10 when the effect on total activity or resource use depends on the demand response.

### ECO.2:End

## ECO.3 - Discover an Exchange between Different Plans

> **Type:** Method pattern
> **Status:** Stable

### ECO.3:1 - Problem frame

Use this Method to find or assess an exchange that could connect different parties’ plans. If you know only of a missing contribution or an unused resource, look for work that could supply the contribution or use the resource (§4.1). Compare what each party could give and receive on the same terms. Establish what makes the exchange workable, conditional or infeasible.

Use a satisfactory existing exchange directly. Use the following steps when the combination or its terms still need to be found or assessed.

### ECO.3:2 - Problem

Participants may have complementary resources without recognizing how they could use them together. An attractive technical offer can fail because its timing, risk or required change does not fit the other party’s plan. A comparison of existing products may leave this possible arrangement outside the options considered.

### ECO.3:3 - Forces

Learning about another participant’s plan takes work and can expose private information. The parties can have different purposes and need no common scale of satisfaction to consider the exchange. Transport, timing, assurance, intermediary work and effects on others may defeat an apparent gain.

### ECO.3:4 - Solution

*Whose plan lacks what? → Which constraints must hold throughout? → Who could supply the missing part or carry the result between providers? → What would each party give up or gain on the same terms? → Which agreements and resources do we still need?*

#### ECO.3:4.1 - Recover the relevant parts of the separate plans

Start at the result one party wants to obtain. If all you know of is spare equipment or a return trip, find work that uses the same operation or route. Look for delays, extra journeys or purchases it might replace. From the next operation and the commitments already in force, work back to what the recipient must have by then. For a need still unclear, trace what the operation requires and what the performer or recipient could tell you. For a choice still open, find who can settle it. What would make another party's spare capacity or proposed service usable for that result? A new exchange might supply a missing service or improve on the timing, cost or exposure of an existing one. Identify which conditions the recipient must keep and which features of the route or terms could change. Look for an existing whole offer or for contributions that could meet the receiving conditions together. Identify what the terms would require each party to contribute and which commitments are already in force. Where one contribution passes to another party, check the handover, any change of responsibility and whether the recipient can use it in time. Use a missing contribution to direct the search for a participant. A complete existing offer can finish a search for one feasible exchange.

If the offer comes too late, which part of the work cannot wait? Trace the effect that must last from its deadline to the next available contribution. Search separately for a service that supplies and maintains just that condition. Price the handover and check that the later provider can accept the resulting state. If the missing contribution runs across several handovers, repeat the test at each. Does the resulting sequence cover the whole interval with the means available to the parties (§5.1)?

Establish understanding, agreement and available resources on their respective grounds when the question depends on them. A feasible offer may be ready for a party that has yet to decide whether to accept it. Someone who understands the offer may prefer the current plan. Silence or expressed interest alone leaves commitment open.

#### ECO.3:4.2 - Construct the combination and terms

For a new proposal, specify who would supply what, to whom, when, on what terms and in return for what. It may change the product, service, counterparties, sequence or ownership. Consider monetary payment, barter, reciprocal service or conditional access as relevant.

For each party, compare participation with its feasible alternative. Include search, agreement, delivery and ongoing provision, including an intermediary’s contribution. Use ECO.1 for a disputed quantity. Different valuations can support a trade even when the parties have different purposes.

Use the same proposed terms in every party’s comparison. Keep terms acceptable to all and check that the parties could supply the contributions together. [Who chooses what to do after agreement](https://fpf.tools/ECO.5:4.1)? Take a more rewarding action back into the comparison. Include actions that pay off equally well unless there are grounds to resolve the tie. Could any of them change what the other parties would get? Could a group secure the same result on better terms elsewhere? [Find what that would allow us to ask of them together](#eco11---set-contributions-when-participants-can-leave-together). If no division covers the bill, reconsider the exchange itself.

Trace the additional contributions required to realize the proposal. Use ECO.4 if supplier, customer, performer or funding commitments remain open. Identify consequences for affected nonparticipants, their rights and shared resources. Agreement between buyer and seller does not settle those further conditions.

#### ECO.3:4.3 - Choose the next move from the available grounds

Use current records, calculations and agreements for the claims they support. If a question remains, establish whether an attainable analysis or interaction could resolve it. A capacity calculation, discussion of terms, matching offer, sample, conditional order or limited use can each answer a different question. Use STR.7 to assess the value and cost of a proposed test. If a condition cannot be resolved, return the proposal or finding within the limits the evidence supports.

A refusal can answer whether this party accepted these terms. If the assignment is to find an exchange, consider what can still change in the terms, the division of the work or the parties (§5.2). To conclude that none of the permitted arrangements works, establish what excludes each of them. The obstacles can differ. Where the search ends with an option unexamined, give the supported proposal or the limit of the search. Use an adequate agreement directly. Fulfil it through the appropriate operating and contractual work when performance is required.

Return the finding or proposal the task requires. Where a later search may use a rejected proposal, keep its terms and the evidence about the refusal. Which obstacle, if any, does that establish? What change in the work, the parties or their powers could remove it or distinguish the explanations still open? What could someone looking for an exchange then notice in time to try those terms again? Use the relevant FPF or Strategy Methods for a wider search or a different framing of the problem.

### ECO.3:5 - Archetypal Grounding

#### ECO.3:5.1 - Unused capacity meets a different delivery need

Suppose a courier has spare capacity on a return trip leaving at 18:00. A bakery pays €70 for collection at 16:00. It declines the courier’s €35 offer because the goods must leave by 16:30. Pickup at 18:00 would miss the bakery’s deadline. Suppose the café needs the goods by 19:00 and they must stay chilled on the way. Collection cannot wait until 18:00, but the onward journey might. Look for someone who can collect by 16:30 and keep the goods cold until the courier takes over.

The nearby chilled store has staff and a cooled van. It offers to collect the goods at 16:00, reach the store by 16:15 and store them until courier collection at 18:00, for €15. Under the proposed terms, the store would maintain the agreed temperature until handover and the courier would then maintain it and deliver to the café by 19:00. Both this route and the €70 service meet the specified delivery and temperature requirements under the assumptions of the example. The store and courier accept their respective terms and have the necessary capacity. If the bakery uses the combined service, its outlay will be €15 + €35 = €50, a €20 saving before any extra arranging costs.

Collection and long-distance delivery can be bought separately here because the store can take custody of the goods and preserve them until the courier takes over. The bakery can decide whether to commit to that combination. Its acceptance would let the parties schedule the work. Establish actual pickup, temperature control, handover and delivery from the work performed. If responsibility at handover remains open, so does the proposal. If storage damages the goods, the route fails the quality requirement despite its lower price. To test the proposal under §§4.1–2, find who holds the goods throughout the wait and the instant responsibility passes. Extra arranging costs of €20 would use up the saving.

#### ECO.3:5.2 - A useful disclosure produces no trade

An engineer offers unused evening machine time. The other workshop needs an operator, and neither party can supply one. This identifies the missing complement and leaves the sale unsupported. If the parties want to continue, they can seek a qualified operator or consider another arrangement. By §4.3 the response rules out this offer on its own. It leaves an offer including a qualified operator open for consideration.

### ECO.3:6 - Bias-Annotation

Enthusiasm for mutual gain can hide unequal burdens, unavailable contributions and costs imposed on outsiders. Conversely, treating every known preference as a fixed product requirement can hide a different combination both parties could use. Identify each party’s real alternatives and which proposed terms can change.

### ECO.3:7 - Conformance Checklist

Which parts of the parties' plans does the exchange connect, and why can each party supply its promised contribution on terms it can accept? For a proposed combination, establish the conditions on which the contributions fit together, including any handovers or intermediary work it requires. What has been proposed, agreed or delivered? If the question was confined to one offer, return the supported answer about that offer.

### ECO.3:8 - Common Anti-Patterns and How to Avoid Them

- **A lower price is assumed to settle rejection.** Recover the part of the other plan that the offer does not serve.
- **Discovery is described as resource-free.** Include the real search, arrangement and provision work.
- **Mutual consent is treated as a complete assessment.** Retain affected rights, shared resources and nonparticipant consequences.

### ECO.3:9 - Consequences

Discovery can put a new alternative into a later calculation, agreement or operating plan. An unsuccessful proposal can establish a constraint or incompatibility that answers the original question or guides a later search.

### ECO.3:10 - Architectural Rationale

Economic discovery changes which alternatives can be considered by connecting separate plans through reciprocal contributions. If a workable solution is still required and local construction has not supplied one, a wider search may be warranted.

### ECO.3:11 - SoTA-Echoing

Huerta de Soto’s *The Austrian School: Market Order and Entrepreneurial Creativity*, chapter 2, provides the historical account of entrepreneurship and dispersed practical knowledge used here. We adapt its connection among different plans. Include the real work of discovering an exchange and making its contributions available.

[Foss, Klein and Murtinu (2025)](https://link.springer.com/article/10.1007/s11138-025-00690-6) extend the account of resource mobilization under uncertainty. We adopt the need to obtain complementary commitments. One way to get an affordable complete service is to ask for other quotations on the original specification. Another is to construct a different combination, as in §5.1, where a store supplies collection and storage for the later courier trip. The second route requires finding a participant, agreeing handovers and sustaining the arrangement. Compare the gains with that work. An adequate complete offer can still be preferable. To claim one route costs less in practice, establish the costs of both. Reconsider the comparison when a party’s purpose, alternative or required complement changes.

### ECO.3:12 - Relations

Use ECO.2 when changed terms create an exchange opportunity, ECO.1 for the comparison, and ECO.4 for unresolved commitments. ECO.5 addresses private information, ECO.6 dependence following dedicated investment and ECO.7 the use of shared resources. Use STR.7 to evaluate a bounded experiment. When another way to obtain the result is needed, use FPF C.39 to develop it and C.40 to extend the search from reusable material.

### ECO.3:End

# Part II - Commitments and adaptation

## ECO.4 - Form Resource Commitments for an Uncertain Venture

> **Type:** Method pattern
> **Status:** Stable

### ECO.4:1 - Problem frame

Use this Method when participation in a proposed venture depends on commitments that other customers, suppliers, performers or funders have yet to make. Identify the first contribution in question and the conditions under which its holder can commit it. Establish whether the commitments can be made together. Construct a feasible arrangement if one is required.

Identify who can make each commitment and whether the promised contribution can be supplied. A service may be authorized to reserve a resource or may have authority only to prepare a proposal. Use existing commitments for the work their terms cover.

### ECO.4:2 - Problem

A proposal can be technically feasible and still lack an order, operator or available funds. Interest in buying does not reserve capacity. A willing investor cannot supply an absent operator by committing money alone. More explanation will not reduce exposure for a party that understands and rejects the terms. Check whether conditions that seem attainable separately can take effect together.

### ECO.4:3 - Forces

A participant may have grounds to act even when a novel venture has no complete forecast. Conditions can limit exposure and can also keep every promise inactive. A demonstration is useful when the intended recipient can use its result to answer a relevant question.

### ECO.4:4 - Solution

*Whose contribution is missing? → What could release it? → Who could act first, or which acts could take effect together? → What would each party have at stake? → Which combinations could they honour?*

#### ECO.4:4.1 - Recover the missing contribution and the reason it is missing

Start at the delivery or commitment the recipient is asking about. Work back to what must already be available when each party acts. Distinguish the act of committing, the work to supply the contribution and the event on which the next party may rely. Follow each of these back to the contribution it needs in turn (§5.1). Identify who can supply an order, access, funds, capability or permission where needed. Use the applicable OPS or MA account for production and resources. Keep available means, offers, reservations and binding commitments distinct.

If a contribution is unavailable, establish what prevents it. A record may already identify the reason. Ask the party when its understanding, decision or account is needed. For an unclear proposal, use EXD to supply a relevant explanation. For disagreement, consider whether different terms or participants could help. For missing means or capability, establish what can be obtained or developed. A supported finding of the obstacle can answer a diagnostic question.

#### ECO.4:4.2 - Build conditions that can be satisfied together

For each material commitment, identify what is promised, by whom, to whom, when it can take effect and on what terms it can be released or withdrawn. Use the effective agreements where they supply these facts. Check the party’s ability to supply the contribution and its authority to commit it.

**Can the combination take effect?** For each promised contribution, distinguish what has to happen first from what can happen at the same time. Begin with the conditions in force. Find a contribution whose prerequisites hold and whose provider can act. Include an agreed set of simultaneous acts as one choice only if the parties have a way to put them into effect together. Identify what the choice makes available, what it uses up and when each change takes effect. Use the resulting conditions to look for the next choice.

If every remaining way to start requires something that only a later act in the same group can supply, none of those acts can be first. Check for a release from outside the group, a permitted simultaneous start or a change in the terms. A stalled sequence can also result from an earlier choice. Where an act can consume a resource, foreclose an alternative or let an opportunity lapse, return to that choice and try the other feasible starts. Include waiting for a timely contribution already assured. An unsuccessful sequence rules out that sequence. To rule out the proposal, account for every allowed way of starting and continuing.

**What change would allow a start?** Take one missing prerequisite. Who needs it, by when and for what purpose? If it supplies evidence for a decision, use the agreed terms to find which finding would release the contribution. Ask the decision maker about any material condition still unclear. Trace the condition in question to what must happen for it to hold. Where might that fail? What follows from the terms and available records? If an important uncertainty remains, consider a trial within the parties’ means. Could the same observation occur with and without the condition? If you cannot settle the question in time on the agreed terms, say what remains open. If the missing contribution is needed to perform the work, start with what the next party has agreed to use. Work back to the operations and quantities required to supply just that. Which of these could a party perform or reserve under the terms already in force? For a result short of what was agreed, ask whether the party would release the next contribution on that basis. Otherwise the smaller undertaking can leave the same difficulty intact.

Work through the proposed terms again, including the cost of the first step, who bears that exposure and what happens if the venture stops. A smaller step may satisfy a condition of the original order. A change in what the customer receives needs the customer's agreement.

For a proposed demonstration, ask what the recipient could conclude from each outcome. Which condition would that conclusion settle? Which decisions would still belong to the recipient or to someone else? Establish any funding, order or authority from the relevant terms and commitments (§§5.1–2).

#### ECO.4:4.3 - Commit only what the combination can support

Check combined obligations against available resources and timing. A provider can be overcommitted even when each obligation fits separately. Use OPS.13 when the feasibility account is missing, and FIN.10 when financial terms are needed.

Find out who controls the choice of service, quantity and date. One feasible schedule can suffice when the parties can fix it. If they retain choices, include all demands their choices could produce together. Before a participant can distinguish the demands, their action must allow a feasible continuation for each on what they can learn in time. Check this at every decision through delivery. When decisions are separate, try the parties’ instructions together. If two demands lead to the same information for a supplier at the time it commits, use the same commitment in both, even when the customer can distinguish them ([OCE.3 §4.1.1.1](https://fpf.tools/OCE.3:4.1.1.1)). For a stated service probability use the demand and service assumptions on which that promise depends.

Report the attainable combinations, the conditions that remain open or the reason the venture cannot proceed. If a decision is needed, the party authorized to make it can choose a combination, keep a conditional plan or stop. When asked for advice, give the recommendation and its grounds to the intended recipient. For a proposed next step, identify what releases it and who bears the remaining exposure. Reassess an affected conclusion when contributions, understanding, alternatives or dependencies change. Seek further evidence when its likely value to the requested result justifies the inquiry.

### ECO.4:5 - Archetypal Grounding

#### ECO.4:5.1 - Breaking a circular funding condition

Suppose a customer wants to see a working demonstration before ordering a pilot service. The specialist needs €6,000 to prepare it. A successful demonstration could meet the customer’s technical condition for ordering. The funder needs a signed order to release the money. Under the proposed terms no one can pay for the demonstration that would start this sequence (§4.2).

The entrepreneur can risk €1,000. The customer is concerned that conversion may separate a value from its unit or assign it to the wrong record. For that sum the specialist can convert a customer sample at an available test facility. The customer agrees that the technical condition for ordering the pilot is met if each value and its unit survive on the corresponding record in this sample. Price and delivery terms are stated separately. The entrepreneur can commission the limited demonstration from the available €1,000.

If the demonstration succeeds, establish what the customer decides and whether the funder’s order condition is met. If the customer cannot allocate a budget even after technical success, the demonstration cannot resolve that barrier. The diagnosis may suffice. To proceed, the venture would need another customer, a financing arrangement or a different scope. To assess fit with daily work, compare the service with the records, volumes, operations and deadlines that work requires. A missing operation can rule it out directly. Where actual performance still matters, look for comparable use and consider a trial covering the unresolved part.

In another case, each of two sponsors authorizes the release of €500 provided the other €500 is released at the same time. The administrator holds both sums and can release them together once both authorizations arrive, or return them after the deadline. Those resources and powers make simultaneous release possible. Neither sponsor needs to receive the other payment first. Return to §4.2 if either sponsor requires the other payment to have arrived earlier.

#### ECO.4:5.2 - Who may reserve the funds?

An AI service authorized only to prepare and deliver an investment proposal can complete that commission by delivering it. To reserve the funds, take the proposal to whoever can commit the money for this account. If two buyers may call on the same funds, ask whether the holder can choose their dates. One agreed sequence may allow receipts from the first job to finance the second. If each buyer can independently require the same early date, include the possibility that both do so before relying on those receipts (§4.3).

### ECO.4:6 - Bias-Annotation

A founder may interpret interest as agreement, and a technical specialist may treat a successful prototype as evidence the venture can proceed. A sceptical party may understand the offer and face a real constraint. Identify the reason for each outstanding contribution.

### ECO.4:7 - Conformance Checklist

What did the recipient ask the parties to undertake? For a first action, identify what enables it. To establish that several commitments can take effect, show how their conditions can be met together. To promise the resulting deliveries, also establish that resources, powers and timing cover what each party may still choose. If that result is still open, identify what the first action establishes and what remains to be secured. If the evidence rules it out, give the obstruction and the range of arrangements it excludes.

### ECO.4:8 - Common Anti-Patterns and How to Avoid Them

- **All parties are willing, so the venture is financed.** Trace the conditions and available first contribution.
- **Explain until the counterpart agrees.** Determine whether the difficulty is understanding, disagreement or unavailable means.
- **A pilot consumes scarce means without resolving a useful question.** Identify the finding or decision its result could support before committing the resources.

### ECO.4:9 - Consequences

A smaller attainable commitment can advance a venture. An inquiry can also establish that no available combination can supply the missing means. State which parties, resources and conditions support the conclusion.

### ECO.4:10 - Architectural Rationale

Mobilizing resources requires commitments that fit together across the parties’ plans. Financing terms, explanation and operating feasibility can each contribute. To use conditional commitments as grounds to proceed, establish how all their conditions can take effect.

### ECO.4:11 - SoTA-Echoing

[Foss, Klein and Murtinu (2025)](https://link.springer.com/article/10.1007/s11138-025-00690-6) examine how entrepreneurs mobilize resources under uncertainty. Their [2026 stakeholder-enrollment analysis](https://link.springer.com/article/10.1007/s11187-026-01192-w) distinguishes difficulties in developing a shared understanding of a novel venture. We adopt those questions and also examine understood disagreement and unavailable resources.

When the parties understand the proposal and only financing terms are open, a standard financing transaction may suffice. To claim it takes less effort, compare the actual financing work with a wider mobilization effort. The sources identify distinctions for that comparison. Reconsider a conclusion when a participant’s decision changes or the proposed demonstration would leave the relevant uncertainty open.

### ECO.4:12 - Relations

Use ECO.3 for a missing exchange, ECO.5 for private information and ECO.6 for dependence after commitment. EXD supports explanation and STR.7 helps assess and design a bounded test. Use OPS.13 for resource feasibility and FIN.10 for financing. Use HCD when a person needs to learn a contribution. A sufficient supplier can also provide the contribution directly.

### ECO.4:End

## ECO.5 - Choose Exchange Terms for Private Information and Effort

> **Type:** Method pattern
> **Status:** Stable

### ECO.5:1 - Problem frame

Use this Method when the terms of exchange depend on quality, circumstances or later action that one party knows or controls and another cannot cheaply verify. Identify each party’s available choices. Assess the existing terms or compare proposals to establish when the desired contribution and participation would be worthwhile.

Return the incentive or selection result the terms support, including a condition that prevents the intended agreement. If different terms are needed, propose them with their mechanism and limits. Use an adequate established purchase directly.

### ECO.5:2 - Problem

A price may attract low-quality sellers and exclude more reliable ones. A payment rule can reward a measurable proxy while the desired work is neglected. An unenforceable promise to take care may leave the provider’s returns unchanged. Terms that shift all risk to the provider can also exclude someone capable of the work.

### ECO.5:3 - Forces

Information has acquisition and verification costs. Incentives and risk sharing can conflict. A strong warranty or stake can make an offer credible while excluding a good provider without enough capital. Observable outcomes can depend on both effort and circumstances outside the performer's control.

### ECO.5:4 - Solution

*Who knows the fact or chooses the effort? → What can the other party observe and deliver? → Which terms would change the choice? → Who would still enter or withdraw? → Could the parties carry out the same offer together?*

#### ECO.5:4.1 - Locate the private fact or action

Identify the information or action that matters and who can know or control it. Existing quality, intended use or financial condition may be privately known before agreement. Later maintenance, care or effort may be privately chosen. The same exchange can involve both. Evaluate separately whether changed payment terms affect an action and whether a choice reveals an existing fact.

**Who gets to discover the terms worth offering?** In a principal–agent relationship the principal can delegate the search for the objective itself. Both parties can [act as agents](https://fpf.tools/A.13:4.1). Compare an alternative the agent could disclose with one the principal would otherwise never hear about. What terms could the principal revise after disclosure? Would the agent still investigate or report it? Conversely, how could concealing an opportunity benefit the agent? [Delegation with limited awareness](https://www.econtheory.org/ojs/index.php/te/article/viewArticle/20240245) makes the initial set of alternatives consequential. Trace how each proposed agreement changes [what the parties could find out](https://fpf.tools/C.48:4.5) before assessing incentives to perform.

Follow the desired work to whoever chooses the action and the proposed payment to whoever gains or loses from it. If they differ, trace how the recipient's decision changes the performer's terms, supervision or feasible actions (§5.1). The recipient's comparison can settle whether it would enter. For a prediction about the work, compare the alternatives open to the performer too. Include changes to other work that affect a shared measure, refusal, withdrawal and renegotiation where available.

#### ECO.5:4.2 - Construct terms from the choices they must change

Start with terms the parties could carry out. These might include payment after an interpretable test, a refund for a defined failure, a deposit at risk, or a choice of services. Establish how the specified event can be observed and who has the means and authority to deliver the consequence. Relate each available choice or event to its payment or service. Use an existing rule directly when its effects meet the need.

**For a private action, compare the participant’s returns under each relevant choice.** Include ways to improve the measure while neglecting the result. To design different incentives, change a term that alters these relative returns. Check participation against the outside alternative, including the participant’s exposure. A design that is to induce the intended action needs both participation and the relevant choice after entry.

For each alternative action subtract its return from the intended action's return. For a strict preference each difference must be positive. Include the difference against staying out when participation must also be strictly preferable. A tie leaves the outcome dependent on how the participant chooses.

In a risk-neutral model, let b be the payment received regardless of the test, w the extra payment for passing, p the probability of passing under an action and c its cost. Expected return is b + p × w − c. Compare returns for the intended action and its relevant alternatives. The difference in expected bonus equals w times the difference in passing probabilities. Increasing b by the same amount for every action raises the return to entering without changing their order in this model. If risk aversion, wealth or payment timing matters, compare the relevant distributions and financing needs or use a qualified specialist result.

**Work back to the permitted bonus.** Suppose the parties may vary the two payments without changing the feasible actions, costs or passing probabilities. For each alternative, subtract its passing probability from that of the intended action to obtain Δp. Subtract its cost from that of the intended action to obtain Δc. Strict preference requires Δp × w > Δc. A positive Δp gives a lower bound w > Δc / Δp. A negative one gives an upper bound w < Δc / Δp. With equal probabilities the intended action must cost less. Apply all the bounds to the same permitted w. If the best outside option yields a net return u, strict participation with that action also requires b > u + c − p × w. These tests suffice for those strict preferences when they cover all the choices. Check the actual payment increments and the other party’s limits before offering the pair (§5.1).

**Can we pay for finding a mistake before anyone sees a failure?** Work back from the decision a finding could still change. Who could see enough to question it and report the grounds in time? Compare doing that work with waiting for a complaint, guessing or passing on an unchecked answer, wherever those alternatives are open. What could the parties verify under each choice, including when nobody reports a problem?

For each occasion take one complete record of what the parties could verify for payment. Include combinations of observations and the absence of a report by the agreed time. Suppose there are finitely many possible records. Count each occasion just once. Keep the risk-neutral assumptions above. For a first comparison fix the actions and assume the only differences in expected return arise from payment and the cost of acting. If skipping the check costs less and gives every record the same probability as checking, any payment schedule on those records has the same expectation either way. Each amount gets the same weight. The cheaper action wins. If a check could prevent a recorded loss, first find out whether that changes the probabilities. A run of deliveries without a loss does not establish that they are equal.

**How large an incentive can the records support?** Suppose each payment must lie between the same lower and upper amounts and the payment can depend on the record alone. For each record subtract its probability under the alternative from its probability under the desired action. Multiply each difference by the payment for that record and add. This is the expected payment advantage of the desired action. To make it as large as possible, pay the upper amount on positive differences and the lower on negative ones. Either amount will do on ties. The differences sum to zero. Subtracting the lower payment throughout leaves the advantage unchanged. Add the positive probability differences. Multiply that sum by the gap between the highest and lowest payments. This is the largest advantage if the parties can choose the payments freely in that range and the probabilities and costs stay fixed. With additional payment restrictions this gives an upper bound.

When even the bound cannot exceed the extra cost, payment on these records alone cannot make the desired action strictly preferable. Look for other evidence, change who can act on the finding or [change how the work is divided](https://fpf.tools/C.32.MWA.PP:4.6.1). If several alternatives are open, the best payments against one may encourage another. Keep one payment per record and require the resulting advantage over each rival to exceed the corresponding extra cost. Apply those conditions to **the same schedule**. Check participation, affordability and enforcement separately (§4.3).

**Could the alternatives together defeat every schedule?** Compare the complete courses of action, including what the performer could decide to report after learning the answer. Take any finite selection of alternatives. Give them nonnegative weights adding up to one. Use the same weights to average their probabilities for each record and their costs. Can you reproduce the desired probabilities, record by record, at no higher average cost? If so, every schedule pays the same in expectation for that average as for the desired action. The desired action cannot beat every alternative strictly. If it did, its expected return would exceed their weighted average too. This argument needs no authority or ability to randomise between actions. It rules out a common schedule even if each alternative taken separately can be discouraged. If this comparison leaves the choice open, try the joint conditions above.

**For a private fact, examine the choices of each relevant type of participant.** Establish who knows what about their own product, needs or circumstances when choosing. A model can stipulate possible types without identifying the actual participant’s type. For each type find its best available later action under each offer, allowing for what it could know then. Use the resulting returns and exposure to compare the offers and nonparticipation.

To find which types a price can attract, start with each type’s best attainable return from refusal. Find where an offer matches or exceeds that return and every competing offer. For a type meant to decline, find where refusal matches or exceeds its best attainable return from accepting. To require a particular choice, exclude ties unless the choice rule settles them in its favour. Intersect the price conditions for the required choices. For each setting of the other terms under consideration, test whether a single permitted price meets all the bounds (§5.3). At a tie check all permitted choices before predicting who accepts.

To design offers that would lead different types of participants to choose differently, look for a feature they value differently or that costs them different amounts to supply. Try varying that feature and its price. If the difference affects an outcome the parties can verify, such as failure during use, also try making a payment or service depend on that outcome. Compare how far each type’s return moves relative to its alternative. Check each type’s available choices. When different types could choose the same offer, acceptance alone leaves their types unresolved. The exchange can still be worthwhile under a supported mixed or conditional account. When later actions can alter the result, compare the incentives for those actions as well (§5.3).

**Find terms that meet the participation and choice conditions together.** If designing terms, vary the price, contingent payment or service within actual observation and resource limits. Check the result for the other party as well. Indifference establishes a tie. To predict or attribute one of the tied choices, use additional grounds. When no feasible terms satisfy the requirements, report the limit. A further design may change the service, observation, risk allocation or participant. A cost common to the offers can leave their ranking unchanged yet make refusal preferable.

Use supported probabilities and valuations for claims about actual participants. For a conditional calculation, state the assumptions. Where the evidence supports only cases or ranges, report what holds across them and what could change the conclusion. Include verification, enforcement, tied-up capital and unpriced effects. A deposit can discourage an unwanted choice while excluding a capable participant unable to bear the exposure.

For an incentive linked to an observed result, establish what the observation reveals about the desired work. If the provider can improve the measure while neglecting the result, reassess the terms or observation. A signal that mainly adds uncontrollable risk can discourage participation. Staged payment can limit exposure to nondelivery while leaving quality unknown. If the work is to find and pass on a fact, compare doing both with finding it for private use, passing on an unchecked answer and doing neither, wherever those are possible. For each decision that could justify paying for the report, when could its recipient still act on it? Allow for the time to obtain and pass on the finding. How could the parties establish when the observer found out and when the recipient could use the result? If the report never arrived, what payment would still be due? What might it still have been worth paying for? Apply the payment test above to what can actually be established. When decision rights change, recalculate what each party would gain by obtaining the information even without payment. State which consequence the mechanism supports.

#### ECO.5:4.3 - Make the terms usable

Trace each consequence the comparison relies on from the event that triggers it to what the participant could actually obtain or lose. Who can agree to the terms, establish that the event occurred and deliver the payment or service when due? For a warranty, check the basis for accepting a claim and the issuer’s ability to pay. For a stake, check how long it remains at risk. Obtain a qualified legal or specialist mechanism-design result where the claim depends on enforceability or a particular guarantee. A comparison under stipulated terms can be reported with that condition open. See §5.2 for the effect of an unavailable payment.

Report what the terms imply for the relevant choices and what remains uncertain. If proposing a change, explain how the new terms would alter the comparison. Keep effective existing terms when they meet the need. Seek additional information when its likely value justifies the burden.

### ECO.5:5 - Archetypal Grounding

#### ECO.5:5.1 - Care under an outcome-based payment

Suppose a maintenance provider can choose low care, costing €4 with probability 0.5 of passing the test, or high care, costing €12 with probability 0.9. The provider is risk-neutral, has no other relevant costs and could earn €32 from its next best feasible alternative. The test is functionally valid and cannot be cheaply manipulated under these assumptions.

Let the contract pay a nonnegative base b and a nonnegative bonus w for passing. With §4.2, high care strictly beats low care when (0.9 − 0.5) × w > €12 − €4, so w > €20. It strictly beats the outside option when b + 0.9 × w − €12 > €32. At b = €27 and w = €20, either level of care yields €33 in expectation after costs. The provider prefers entry, but what chance of passing can the buyer count on? Low care gives 0.5 and high care gives 0.9. Without grounds to resolve the tie the buyer can rely only on the lower bound of 0.5 ([ECO.3 §4.2](https://fpf.tools/ECO.3:4.2)). With a €30 bonus, high care strictly beats staying out when b > €17. A €20 base then satisfies both strict preferences. To assess the whole exchange, also compare the result for the buyer with its feasible alternative.

With b = €20 and w = €30, expected payment less effort cost is €31 for low care and €35 for high care. The €12 gain in expected bonus exceeds the €8 extra cost. High care also beats the €32 outside return. Under a flat €35 payment the provider would net €31 for low care and €23 for high care, both below the outside return.

Suppose the risk-neutral buyer values a pass at €80 and a failure at zero. Assume no other costs and zero net benefit from declining both. Under the conditional contract, expected benefit is €72 and expected payment €47, leaving €25. A second provider offers the same 0.9 pass probability for a fixed €50, leaving €22. The buyer therefore proposes the conditional contract, which also gives the first provider more than its outside option. If a pass were worth only €40 and idle equipment carried no further loss, either contract would give the buyer negative expected net benefit, so the buyer would decline both.

The comparisons establish the modeled direction of the incentives under the given assumptions. An optimality or general behavioral claim needs further grounds. If the provider can pass the test while leaving the equipment unreliable, the terms reward the wrong result. If variable receipts exceed the provider’s tolerance for risk, reassess participation.

With a €15 cap on the bonus, the largest additional expected reward for high care is 0.4 × €15 = €6. That is less than the €8 additional cost. Raising the common base leaves this difference unchanged under the assumptions. If the buyer still needs the work, it can use the other provider if the complete offer remains acceptable or reconsider the observation, the task or the terms.

**Who chooses care (§4.1)?** Suppose the buyer pays the firm the same €30 bonus, but a subcontractor with the stated costs chooses care. If the subcontractor receives the same fee either way and there are no other consequences, high care costs it €8 more with no extra return. The firm's bonus cannot settle that choice. With the same test, the subcontractor would need more than €20 extra for a pass to prefer high care under this model. Check participation, the firm's retained return and the buyer's alternative again under the proposed subcontract.

#### ECO.5:5.2 - A warranty whose issuer cannot pay

For the same positive probability of a claim, a refund paid on each valid claim reduces the buyer’s expected loss compared with the same promise from a seller unable to pay. Could a deposit, a credible guarantor or a continuing relationship make the payment or service available? Before counting the refund, establish what the buyer could obtain on a valid claim (§4.3).

#### ECO.5:5.3 - Construct a quality offer and test who would accept

Suppose a buyer needs one refurbished component. Sellers know whether their own component has a 0.1 or 0.5 chance of failure during a fixed warranty period. The buyer cannot tell which applies. The model specifies the same verifiable failure, fixed probabilities unaffected by later care, a €40 supply cost, and risk-neutral buyer and sellers. The more reliable seller’s alternative yields €50 net and the less reliable seller’s yields €30. Supply, administration and cash are available with no other relevant costs. A refund paid for each failure costs the less reliable seller more in expectation. Can we use that difference to separate the types (§4.2)?

Set a price P and a failure refund R. A trusted administrator can hold R from the price (so R ≤ P) throughout the warranty and refund it if the verifiable failure occurs. The seller can finance the amount held. For a seller with failure probability q, expected net return is P − €40 − q × R. Compare that return with the outside option for that seller.

| Required choice | Comparison | Bound on price |
| --- | --- | --- |
| More reliable seller prefers this offer | P − €40 − 0.1 × R > €50 | P > €90 + 0.1 × R |
| Less reliable seller prefers its outside alternative | P − €40 − 0.5 × R < €30 | P < €70 + 0.5 × R |

For some price to satisfy both strict bounds, €90 + 0.1R must be below €70 + 0.5R, so R > €50. The administrator also needs R ≤ P < €70 + 0.5R, giving R < €140. With continuously variable prices these limits together suffice for some price to meet the two seller conditions with the funds held. For stepped prices check that one permitted price meets all three bounds. Check the buyer’s return separately. At R = €50 the two price bounds meet at €95, where both types are indifferent between accepting and their outside option. With a feasible €80 refund, strict separation requires €98 < P < €110. At P = €100 the more reliable seller nets €52 against €50 outside. The less reliable seller would net €20 against €30 outside and declines. Under these assumptions the choices separate the types.

The buyer values a working component at €150 and a failed one at zero. Given acceptance under the stated choice rule, the buyer’s expected value plus refund less price is 0.9 × €150 + 0.1 × €80 − €100 = €43. A verified alternative with the same 0.1 failure probability costs €120 and carries no refund, giving €15 expected net value. The resulting trade is preferable to those alternatives for both the buyer and the more reliable seller. To decide whether to try this offer before taking the verified alternative, check what the buyer can still obtain if nobody accepts, by when and at what cost. If refusal leaves the alternative intact at no extra cost, trying the offer cannot lower the buyer’s expected return. Otherwise compare both continuations, allowing for the chance of each (§4.2). The refund changes who bears the loss. In this model it leaves the selected component’s failure probability at 0.1.

Suppose a refund above €20 cannot be secured. With R = €20, strict acceptance by the reliable seller requires P > €92, while strict rejection by the other requires P < €80. No price meets both. A price that strictly attracts the reliable seller also attracts the other, so acceptance no longer supports the old quality inference. The buyer can use the verified alternative, obtain another credible arrangement or assess an offer for both qualities if their mix can be supported. With unknown shares among completed trades, use the two failure probabilities as bounds. For fixed terms compare the buyer’s return at both ends. Every mixture gives a weighted mean of those returns (§4.2). Leave the precise rate open unless the mix is known.

Reopen the comparison when a seller's outside option, ability to finance the retained amount, failure observation or competing offer changes. If only one kind can finance the arrangement, acceptance can reflect access to capital as well as quality. Reconsider the claimed inference before using it to procure the component.

### ECO.5:6 - Bias-Annotation

A precise-looking calculation may conceal disputed probabilities, power or a badly chosen proxy. Before attributing a poor outcome to dishonesty, examine which actions the terms made worthwhile and whether the observation tracks the intended result.

### ECO.5:7 - Conformance Checklist

Which private fact or later action matters, who can choose, and what do the terms imply for that participant's alternatives, including nonparticipation? Establish what the agreed observation and enforcement arrangements can support. For a proposed exchange, check the participation and action it requires of the other parties. A calculation about one choice can be returned on its own when that is what was requested. Identify any tie, infeasible term or open assumption that limits the conclusion.

### ECO.5:8 - Common Anti-Patterns and How to Avoid Them

- **Paying for a proxy is treated as paying for the result.** Trace how the performer can improve the proxy and whether that supplies the result.
- **A written promise is treated as a credible consequence.** Recover the means and conditions that make its consequence effective.
- **Only incentives are optimized.** Retain participation, risk bearing, verification and exclusion costs.

### ECO.5:9 - Consequences

Some exchanges become feasible while private facts remain undisclosed. Others may require simpler terms or another participant, or may remain infeasible. Complex terms can increase the work of interpretation and create opportunities to game the rule. Compare that burden with the contribution the terms make possible.

### ECO.5:10 - Architectural Rationale

Terms can change a participant’s feasible choices and their relative attractiveness. Acquiring information and changing the consequences of choices are different ways to improve an exchange. Assess their costs in the case at hand. Check the decision to participate and the subsequent choice of action separately.

### ECO.5:11 - SoTA-Echoing

[Akerlof (1970), §IV](https://www.sfu.ca/~allen/Ackerlof.pdf) identifies guarantees as one possible response to hidden quality. [Rothschild and Stiglitz (1976), §I.1, I.3 and I.6](https://economia.uc3m.es/docencia/MicroII/Rothschild-Stiglitz%201976.pdf) examine how participants select from offered contracts. A contract intended for one type is also available to another, so evaluate both types’ choices. We adapt that comparison to the private-fact case. An insurance-market equilibrium result would require its own applicability grounds in procurement.

[Holmström (1979), §2 and concluding remarks](https://gwern.net/doc/economics/1979-holmstrom.pdf) examines contract choice subject to participation and the participant’s choice of action, including information and risk sharing. For risk-neutral participants with finitely many choices, compare the return to taking the intended action with the returns to deviating and staying out. Keep terms satisfying both comparisons. With hidden quality repeat for each seller type. The paper’s risk-averse optimization problem has different assumptions. The payment bound in §4.2 follows here by comparing the probabilities of all payable records under two actions. It uses fixed probabilities and a common payment range. The conclusion about one payment schedule for several possible deviations needs the joint comparison there.

An ordinary contract with direct observation can suffice when observation is informative and affordable. When observation is costly or incomplete, compare what feasible terms would induce under the stated conditions. Establish legal enforceability or field performance on the grounds those further claims require. Reassess the affected conclusion when participation, available actions, signal quality or enforcement changes.

### ECO.5:12 - Relations

Use ECO.4 for complementary venture commitments and ECO.6 for dependence after investment. Use FPF E.13 if a proxy replaces the intended result and MMP for a needed mathematical model. Applicable law and corporate governance determine who can take a legal or corporate action when the work calls for it.

### ECO.5:End

## ECO.6 - Arrange Adaptation in a Dependent Trading Relationship

> **Type:** Method pattern
> **Status:** Stable

### ECO.6:1 - Problem frame

Use this Method when investment, location, integration or acquired knowledge makes a trading relationship costly to leave and later changes cannot all be settled in advance. Identify what loses value outside the relationship and which disturbance matters. Assess the current terms or compare ways of adapting while limiting each party’s exposure.

Return the supported finding about dependence or a comparison of arrangements. When a choice is required, it can include retaining the current arrangement. Use operating management for routine allocation within existing responsibilities.

### ECO.6:2 - Problem

Several suppliers may compete before a dedicated investment. After investment, switching can forfeit the tooling’s value or require additional time or specialized knowledge. Establish which alternatives remain available after commitment and what the parties can still adapt. Detailed specifications can be too costly to cover every disturbance.

Before diagnosing a need for organizational change, consider whether a technical change, a second source or different terms in the existing agreement can address the dependence.

### ECO.6:3 - Forces

Dedicated resources may improve performance while narrowing outside options. Safeguards may protect investment while limiting flexibility. Common ownership changes authority and incentives and has coordination costs. An arm’s-length agreement can become costly when it must handle a difficult adaptation.

### ECO.6:4 - Solution

*What loses value outside this relationship? → What has each party already recovered? → What could each do if the terms changed? → Who could tell, decide and act in time? → What protection could we put in place, and what would it cost to keep?*

#### ECO.6:4.1 - Find the dependence and the required adaptations

Identify who bears the investment or other contribution and what its alternative uses would be. Consider tooling, location, integration and relationship-specific learning where relevant. Compare the outside options before and after commitment. Use EAM or FIN when an exit or redeployment cost still needs to be established.

At exit subtract prior recoveries from the investment. Estimate what an available alternative use would still yield after conversion and disposal costs. Apply the agreed settlement terms to their stated basis. Subtract the net amount realised or assured and the collectible settlement from the unrecovered amount, counting each receipt once. A positive balance is still exposed. Distinguish an estimate from proceeds the holder can count on. For each feasible exit, keep the settlement with the proceeds and future uses possible under that same exit (§5.1). If several participants could leave together, [compare what their payments have secured with what they can now take elsewhere](#eco1144---return-to-the-decision-after-the-first-payment).

Identify the disturbances relevant to the promise, such as a volume change, new specification, delay or loss of a source. For a decision about one cancellation, the operative terms and outstanding amounts can settle the question. For an arrangement intended to handle a range of disturbances, start with a choice a participant would have to make. Hold the apparent loss or order volume fixed and change what has failed or which other use of the asset remains open. If the participant must do something different, retain that distinction and establish who can learn it before action is due. Determine which responses the present terms and resources allow.

#### ECO.6:4.2 - Compare feasible constructions

If the work or equipment may have to move, compare what the alternative arrangement would require with what can move and remain usable. Check a proposed use against the available specifications, rights and operating records first. Consider a trial only for a material question those sources leave open. Trace any loss of use to a fitting, procedure, right or other condition of service. Where a change is being considered, examine whether a standard interface, redeployable equipment, buffer or other source would reduce dependence. Use available fit and cost evidence. A reduction in dependence may justify a performance cost if the full comparison supports it.

Where different responses are needed, trace the adjustment to whoever can recognize the changed condition, authorize a response and carry it out. An existing authorization may cover the response. Where several parties supply these contributions, establish what reaches each in time for the next action and when the result will be available. For a guarantee that comes due while the cause is still unknown, find a response that works across the remaining cases or an agreed way to defer the choice while protecting the service. For a stated risk limit, assess the outcomes against that limit. An asset right, staged investment, price adjustment, joint decision or exit provision can make such a response possible. Compare who bears its cost and whether it remains workable when several customers rely on the same asset. If the question is simply whether all commitments fit, use the capacity comparison directly (§5.2). A continuing relationship can support cooperation when future opportunities matter to the parties.

Consider common ownership or organizational change when decision rights, incentives or adaptation costs make it a credible alternative. Include the costs of directing the work after the change. If the former decision maker used to notice when to adapt, check who would seek that information and pass it on under the new terms. Apply ECO.5 §4.2 to any change in the return from doing that work. If this alternative is chosen, use OCE and CGOV for the required organizational construction and corporate actions.

**Would anyone still see a reason to renegotiate?** Follow a change in demand from the first customer affected. Who would learn of it under each arrangement? If the new provider screens requests before passing them on, what would it gain by reporting an unmet need that calls for a change in its own contract? Compare a right to reopen the terms with a way for customers to raise the matter directly. Include the cost, delay and incentives to use each. If the parties must [devise a new service together](https://fpf.tools/C.32.CT:4.3), reconsider who could make a proposal and what each could still do if negotiations failed.

#### ECO.6:4.3 - Choose an arrangement for the required adaptations

Compare like intended service and disturbance conditions, including investment exposure, operating performance, delay, enforcement and exit. Use conditional comparisons when a future disturbance cannot be assigned a defensible probability. A finding about what one party would fail to recover at exit gives only part of this comparison. Include the cost of the safeguard even in the continuations in which nobody leaves.

Report what the arrangement protects, which adjustments are possible and what remains conditional. For a choice, assess which parties can supply the contributions and identify the conditions that would warrant reconsideration. A legal or technical gap can limit one conclusion while other results remain supported.

### ECO.6:5 - Archetypal Grounding

#### ECO.6:5.1 - Dedicated tooling or a more expensive standard process

Suppose a supplier must spend €20,000 on dedicated tooling with a resale value of €2,000. The customer can cancel after a month, but the supplier’s unit price assumes recovery over a year. Future volume is uncertain. Before customer payments, cancellation would expose the supplier to the difference between investment and resale proceeds.

The parties could accept a minimum-payment commitment or stage the investment. The standard process needs no dedicated tools but adds €3 per unit, or €6,000 on a possible first order of 2,000 units. The initial unrecovered exposure on the dedicated tools is €18,000 before customer payments. Compare the options for the same service and period and identify who bears each amount and how much has already been recovered. The €18,000 is exposed if the customer cancels before making any payment and resale yields €2,000. The €6,000 is a cost difference for a particular volume. To choose under §4.3 we still need to compare the two processes for the same volume and cancellation conditions.

Now suppose only the dedicated process achieves the required surface quality. Both parties can support the investment. They choose supplier-owned tooling and specify how much each customer payment recovers. Under the agreement the purchasing manager can cancel future volume by settling the unrecovered tooling cost less resale proceeds. The supplier is responsible for resale. A change of specification requires a separate agreement.

After the first month, customer payments have recovered €4,000. Demand falls. A buyer offers €2,000 for the tooling. The purchasing manager cancels the remaining volume and pays €20,000 − €4,000 − €2,000 = €14,000. The supplier sells the tooling and recovers the full €20,000. By §4.1 this settles the cancellation on the agreed terms. For a new order, establish which production time is now free, whether the supplier may offer it and what equipment the order requires. An order using the supplier's remaining tools can fit a free shift. An order requiring the tool just sold still needs access to one. The selected arrangement retained the required surface quality and permitted the change of volume. A different resale value, an unaffordable settlement or a different disturbance would reopen the affected conclusion. Enforceability in another setting requires grounds from that setting.

If a new interface instead makes the tooling readily reusable, the dependence may shrink enough for ordinary purchasing.

#### ECO.6:5.2 - Counting existing assignments

If a qualified team has promised more work than it can perform this month, compare its commitments with available capacity. A finding of overload can answer the question. Reassigning work within existing authority belongs to OPS. Use ECO.6 when dependence between trading parties or the terms for adapting their relationship are what make the problem consequential. Return to §4.2 if a change would leave another customer dependent on that same capacity.

### ECO.6:6 - Bias-Annotation

The buyer can overlook the supplier’s exposure, and the supplier may request guaranteed revenue for risks it can bear. Compare whose resources and options change under each arrangement. Include feasible ways to reduce dependence itself as well as terms that compensate for it.

### ECO.6:7 - Conformance Checklist

Which dependence and disturbance does the arrangement address? Establish who bears the exposure, who can authorize an adjustment and what the exit terms permit. A ruling on one cancellation can follow from its terms and the event. For an arrangement covering future disturbances, can the parties recognize and carry out a suitable response in time throughout the range promised? If choosing among arrangements, compare the credible technical, contractual or organizational alternatives for the same service and conditions.

### ECO.6:8 - Common Anti-Patterns and How to Avoid Them

- **Competitive bidding is assumed to last after dedicated investment.** Compare the outside options before and after commitment.
- **Market failure is compared with a costless organization.** Include the actual costs and limits of every feasible arrangement.
- **An overloaded team is treated as evidence for restructuring.** Establish the workload and capacity first. If a change is needed, assess what can be resolved under the existing allocation authority.

### ECO.6:9 - Consequences

The parties can protect productive investment while preserving an affordable way to adapt. The economically preferred arrangement can be a less specialized technology, a different contract, an existing relationship or an organizational change. Each retains different limitations.

### ECO.6:10 - Architectural Rationale

Assess dependence by what a party stands to lose on exit. A commitment can make the outside option worse or better. Assessing how they can adapt helps identify when technical design, contract terms or organization structure would address the economic problem.

### ECO.6:11 - SoTA-Echoing

[Williamson (2010), sections on adaptation and the discriminating alignment of transactions](https://web.pdx.edu/~nwallace/EHP/TCEProgression.pdf) compares market, hybrid and hierarchical arrangements under different conditions of dependence and adaptation. We adopt the comparison of feasible arrangements, including technical changes that make an asset useful in more than one relationship.

An ideal complete contract can clarify what a feasible agreement leaves open. Common ownership may be a credible alternative when its actual costs and adaptation benefits warrant it. Use the economic comparison in any required organizational, asset or financial work. Reconsider the affected conclusion when redeployability, disturbances, rights or adaptation costs change.

### ECO.6:12 - Relations

Use ECO.1 for a disputed calculation, ECO.4 for commitments and ECO.5 for incentive terms. Use EAM.6 to test whether an asset can deliver the required service and EAM.7 to find ways of providing it. To choose between continued use and replacement, use EAM.8 and EAM.9 to compare eligible policies over the relevant horizon, retaining differences in service, cost and reliance on the other party. FIN.6 and FIN.8 address the financial consequences. OPS covers current flow and resources. Use OCE for organizational arrangements and CGOV for required corporate authority or acts when these are part of the selected alternative.

### ECO.6:End

## ECO.11 - Set Contributions When Participants Can Leave Together

> **Type:** Method pattern
> **Status:** Stable

### ECO.11:1 - Problem frame

Use this when several parties could share the cost of a service, facility or development, but some of them could also arrange it together on their own. Can you cover the bill without giving any such group a cheaper way to get the same result by leaving? You may need to test one proposal, find a division that works or decide what would have to change.

If you only need to know who owes what under an existing rule, use the agreement and [assign the charges](https://fpf.tools/MA.3:4). If the difficulty is providing enough service for all the choices promised, [establish that capacity](https://fpf.tools/STR.16:4.4.1) before treating it as available.

### ECO.11:2 - Problem

Each member would pay more alone. Even splitting the entire undertaking among several providers could cost more in total. Yet two members could order together elsewhere and leave the others to bear the cost of running a smaller service. Lowering one member’s charge to keep that pair can give a different pair reason to leave.

### ECO.11:3 - Forces

Joint preparation can make both the service and a later departure cheaper. Members may be able to divide a saving but unable to transfer a qualification, a licence or the right to direct the next change. An offer to a few participants may expire before they can act together.

### ECO.11:4 - Solution

*What would each member keep by staying? → Who could leave together, when and with what? → Which payments would they escape? → What would the same result cost them instead? → Can members share the saving in time? → If so, what can we charge the group in total? → If not, who would gain or lose? → Can one division cover the bill? → Would it still work after the first payment? → Which terms would we have to change?*

#### ECO.11:4.1 - Find the alternatives open to a group

Start at a decision to join, renew or leave. Establish the work and payments still at stake. For each participant keep the result, date, support and future choices the comparison must preserve. Which participants can agree, obtain the means and act by that date? Include anyone who can act alone and, if possible, everyone changing supplier together. Try combinations across the existing units. A group able to act together is often called a *coalition*.

For each such group, look for its least costly way to secure those results outside the arrangement. Include the work of finding and agreeing terms, the changeover, any settlement and the cost of replacing lost support. Which preparations can they take with them? Could the supplier deliver to this group without the other orders? If the others can respond, establish which response the comparison assumes. A quote conditional on their cooperation may be useless without it. If you need just one cheaper exit, stop at the first one that works. If costs have no attainable minimum, use a tight lower bound for ruling out a cheaper exit. For an actual departure, find terms the group can obtain.

Compare the two courses from the same position. Set aside payments the group must make either way. Count a refund once. Include the future consequences of leaving when judging whether to leave now. Costs displaced onto outsiders can matter to the decision even if those leaving would escape them.

#### ECO.11:4.2 - Turn each alternative into a limit on contributions

Suppose the results are equivalent for each member and the relevant differences can be settled in money on the same basis. The group can redistribute payments and savings freely, including compensating a member who would otherwise lose and dividing any positive saving so every member gets a positive share. Establish that the money could reach that member in time.

Compare what the group would **avoid paying** by leaving with what it would **have to pay instead**. If the first amount is greater, the members can cover the second and divide the difference so that each gains. Conversely, adding up individual savings cancels the transfers within the group. If the first amount is no greater, no division of the outside cost can leave every member paying less. A tie still permits departure.

**Given a proposed division**, one attainable cheaper exit refutes it. To establish that no group can do better this way, cover all the exits in question. Even a rough lower bound on the outside cost can suffice if it is at least what the group would avoid. One expensive quote gives no such bound.

**Where sharing is restricted**, try the transfers actually available. Does one attainable alternative leave every member better off after those transfers? With all amounts in whole units, a strict monetary saving for each member takes at least as many units of total saving as there are members. That much suffices if the only restriction is whole units and the members can make any corresponding transfers in time. Give each member one unit of the saving, distribute the remainder and settle the differences with the actual payments. If leaving requires only one gain with nobody worse off, use that test instead. Keep differences in service or control with the people who value them. A group saving alone no longer settles the question (§5).

#### ECO.11:4.3 - Find one division that covers the bill

Take a finite set of participants and possible groups with known outside costs. The amount to recover is fixed. Each member pays a nonnegative, divisible share that they could avoid in full by leaving. Start with the free sharing of savings in §4.2. Keep the outside costs and opportunities fixed while varying the shares.

Give each member **one** unknown share. Require the shares to add up to the bill. For each group, require the sum of its members’ shares to be at most its outside cost. Include any further limits on the shares. [Use the same shares throughout](https://fpf.tools/MMP.10:4.3). The groups can overlap even if only one will leave. A division satisfying all these conditions works by §4.2. Any division meeting the requirement has to satisfy every one.

**Try the limits together.** Multiply group limits by nonnegative weights and add. If each member is counted at least once, nonnegative shares imply that the weighted sum of the outside costs must cover the bill. More generally, sum the weights of the groups containing each member. If the least such sum is positive, the weighted costs must cover the bill times that least sum. Any shortfall rules out a division (§5).

**For three members** with divisible shares and just these group limits and a cost for each single member and each pair, first check any limit on the whole group. Each member must pay at least what remains of the bill after allowing the other two their joint limit, and at least zero. Each can pay at most their own outside cost. These bounds and the total express all the group limits. Check that each interval is nonempty and the bill lies between the sums of the lower and upper ends. Start everyone at their lower end. Distribute the rest without exceeding anyone’s upper end. The combined room suffices by the second check. With more members a pair can still have a limit that no individual bound captures.

**For a finite list of linear limits on real shares**, suppose each limit allows equality. Write every required equality, including the total, as both a lower and an upper limit. Pick a share and rearrange each condition involving it as a lower or an upper bound on that share in terms of the others. Divide by its coefficient, reversing the inequality for a negative coefficient. Keep every condition that omits it. Replace the rest with the requirement that each lower bound fit under each upper bound. Repeat with the remaining shares.

A false numerical comparison rules out a division. Trace the bounds that produced it to the conflicting terms. Otherwise go back in reverse order. Insert the amounts already chosen and pick any value in the interval left for that share. Respect a one-sided bound if that is all that remains. If there is no bound left, any value works. Such a choice exists because every lower bound fits under every upper bound. This explains both why elimination works and how to recover a proposal. For many groups a linear programming solver may save work. Check the resulting charges against the original terms.

**What changes with whole units?** To rule out any cheaper group purchase, keep the outside cost as the limit. Suppose instead that we need to prevent an exit that makes **every** member strictly better off. Let all amounts be in whole units and let members make any transfers in those units in time. Keep the equivalent results and common basis of comparison in §4.2. By §4.2, all *k* members can gain exactly when the group can save at least *k* units. So their avoidable payments may exceed the least attainable outside cost by at most *k* − 1 units. Use that limit for this group. In either problem find shares in whole units by solving with that restriction or trying the permitted divisions. Rounding a real solution can break a limit (§5).

#### ECO.11:4.4 - Return to the decision after the first payment

Which amounts have become unavoidable? What can the group now obtain elsewhere using the results it helped pay for? Apply §4.2 again to the remaining choice.

**How much cheaper could leaving become?** Subtract the payments the group could avoid by leaving from the cost of obtaining the same result elsewhere. Recalculate this margin after the first payment. A negative margin means leaving is cheaper. To explain the change, start with the earlier margin. Add the fall in avoidable payments and subtract the fall in outside cost. Treat each increase as a negative fall. If the whole charge was avoidable, its amount is unchanged and only the first payment has become unavoidable, add just that payment before allowing for the change in outside cost. Use comparable amounts throughout (§5).

**Choose the first terms with the later choice in view.** Suppose the original shares will stand. Each member’s initial payment is fixed, counts towards their share and cannot be recovered. Require each member’s original share to be at least their initial payment. Suppose they can avoid the balance in full. To keep a later departure from being cheaper, limit each group’s original total to its later outside cost **plus** its members’ initial payments. Apply these limits alongside the original ones in §4.3. Where the same terms must work under several possible outcomes, keep the limits for all of them.

**How much would have to be committed early?** For a proposed division, subtract the group’s later outside cost from its original total charge. At least that much must already be unavoidable for that group. Try to cover those requirements together within what the members can pay and agree to commit. Include the cost of paying early if it matters. A schedule that takes away a promised choice is a different offer.

**What if we can revise the charges?** Who has the right to set them? What could the party setting the charges learn in time, including by asking others? Take finitely many possible outcomes and suppose we want a guarantee at both decisions in every outcome. Start with comparable amounts and the free sharing of savings in §4.2. Keep the bill, outside offers, rights and sources of information in each outcome fixed while varying the charges.

Choose nonnegative initial payments once, payable on joining and beyond recovery. Suppose a single decision maker can set the remaining charges. Treat everything available to them at that choice as one report. Include what silence would tell them. Use what access and the reporting rules establish. For this calculation the same reports must remain possible in each outcome as we vary the charges. Who would still find it worth checking or reporting the facts if a report changed their bill? If that changes, derive the reports afresh under each proposal, or seek a source independent of those charges. A reply need not reveal the underlying outcome (§4.1 and ECO.5). For each report, retain all outcomes that could produce it. To use the finite calculation in §4.3, group reports with the same possible outcomes when they also impose the same limits and permit the same choices. One feasible response then serves each report in the group if no other condition links those responses. Check that only finitely many different cases remain before using the finite procedure. For each possible report set one further nonnegative charge per member, avoidable in full on departure. Use those charges in every outcome that can give that report. In each outcome require the initial and further payments together to cover the bill exactly. Keep all agreed limits, including any charges already promised and the funding needed up front.

- For each group able to order separately at the start, limit its combined initial and further payments to the cost of that alternative.
- For each group able to leave later, limit its further payments to the cost of leaving then.

Solve all these conditions together as in §4.3. A solution tells you what to ask for now and how to respond to each report. Conversely, a guarantee on these terms must meet every limit. A division that works at the later decision may leave no acceptable way to collect the initial payments (§5). Only a conflict that excludes all the permitted schedules rules out agreement. If participants judge entry by expected costs, use their expectations and treatment of risk instead.

For whole units, decide again which exits we are trying to rule out (§4.3). If the test is a strict gain for every member and whole units are the only restriction on transfers, add *k* − 1 to the outside cost for a group of *k* at the decision in question. Apply the limit to what the group can still avoid paying then. For fixed shares, subtract the later limit from the original group charge to find how much must already be unavoidable, taking zero if the difference is negative. For revisable charges, impose the corresponding limit at each decision and solve for one schedule in whole units.

**Who else can decide?** If decisions are distributed, [link each participant’s choices](https://fpf.tools/C.32.LCA:4.4) wherever that participant cannot tell the outcomes apart in time. Test the resulting choices together. When someone must remain free to choose, cover [every combination the parties may choose together](https://fpf.tools/STR.16:4.4.1).

If a refund depends on who leaves together, calculate the amount the group escapes under that clause. It may no longer be the sum of separately avoidable charges. If different terms change who could leave, what they could use or how others would respond, rebuild the affected comparisons. A comparison against leaving immediately can miss a cheaper course that starts by joining and taking the preparation.

#### ECO.11:4.5 - Revise the proposal

If a particular division fails, which members could bear more without making another exit cheaper? Try a new division under all the limits. If the bill itself cannot be recovered, use the conflicting limits to locate what needs to change. Trace the bill to the preparation or service it pays for. Where several members need the same work, check whether doing it once for them would reduce the bill. Follow the use of the service beyond the group to find others who might benefit enough to contribute. Check what they could offer and on what terms. What rights and capabilities must participants keep even if that makes departure easier? Recalculate what the parties could do under the revised terms.

Return the proposal, the reason no permitted division works or the unresolved alternative that could change the answer. Establish separately who accepts, who can pay and what makes the terms effective. If some could leave, can those remaining still meet their commitments?

### ECO.11:5 - Archetypal Grounding

**Three workshops share a training programme.** In this illustration the same training by the same date costs 80 for one workshop, 100 for any pair and 160 for all three. Any group can order elsewhere and divide its bill freely. A pair and a single workshop would spend 180. Yet no division of 160 works. Apply §4.3 and add the three pair limits. They count each workshop twice, so twice the bill would have to fit within 300. Twice 160 is 320. Even charging every workshop less than 80 cannot close the gap.

If the supplier cuts the joint price to 150 without changing the other prices, contributions of 50 each meet all the limits for an immediate separate order. Under §4.3 each workshop must cover at least 150 − 100 = 50, so this is the only division. Each workshop could initially avoid all 50 by leaving. Now each pays 20 irrevocably towards preparation. The remaining charge of 30 each can be avoided in full by leaving. Suppose the least outside cost is still 80 for any one workshop and 100 for any pair. At 30 each, staying still costs less. If the workshops can reuse the preparation outside, suppose the cheapest attainable alternatives cost 45 for any one workshop and 50 for any pair. Assume that obtaining the same results elsewhere would cost all three together at least 150 initially and at least 90 after preparation, whether each pays 20 or 25 in advance.

With reuse, staying at 30 still beats buying alone at 45. Each pair could avoid 60 and buy for 50. Before preparation the pair could avoid 100 and would pay 100 elsewhere, a margin of zero (§4.4). The fall in avoidable payments adds 40 and the fall in outside cost takes away 50, leaving −10. Even redistributing the remaining 90 cannot work. The three pair limits now allow at most 75 in total. At 25 each for the remaining work, no group has a cheaper exit. This raises 75. Who else might pay the missing 15, and would those terms change anyone’s alternatives?

Could the workshops have arranged it without an outside contribution? To prevent a cheaper exit both initially and after reuse, with the original shares fixed at 50 each and all later payments avoidable, every pair would have to commit at least 50 between them before receiving the preparation. Adding again gives a lower limit of 75 on the total committed early. With 25 each up front and 25 each later, any pair could avoid 50 by leaving and would have to pay 50 elsewhere. A single workshop could avoid 25 and would pay 45. All three could avoid 150 at entry and 75 after paying the advance. Neither exceeds their corresponding outside cost. This requires that the workshops can and will commit that much, their rights and quotes persist and paying early has no extra cost. Neither this nor the previous calculation tells us whether a workshop would leave on a tie.

**Could both members of a pair pay less if they saved just one unit?** Change the outside price for two workshops to 59. Each can avoid paying 30. If payments and transfers must be in whole units, the two members need at least two units of saving for both to gain. Dividing 59 into 29 and 30 benefits only one workshop. A joint purchase would be cheaper. Yet the 60 they can avoid paying just meets the limit of 59 + 2 − 1 for preventing a strict gain for both (§§4.3–4). With divisible payments, 29.5 each works (§4.2).

**What could go wrong if we divided the later bill first?** Two workshops need to cover 10 and would each pay 1 up front. Separate offers of 4 for the first and 10 for the second expire before the next decision. At that point each could buy separately for 8. Suppose these are the only alternatives and payments are comparable throughout. Later charges of 7 and 1 beat both later offers. But the first workshop would have paid 8 in all for a result available from the start at 4. It can pay at most 3 after its first payment. Collecting 3 and 5 later meets both sets of limits. The same proposal must survive both comparisons (§4.4).

### ECO.11:6 - Bias-Annotation

People negotiating the joint order may know little about what smaller groups could arrange. Those arguing for separation may leave out the work others now perform for them. Ask who could supply that work on the terms used in each calculation.

### ECO.11:7 - Conformance Checklist

Which groups could obtain the promised results elsewhere, on what terms and at which decisions? What can their members actually redistribute? Does one attainable proposal cover the bill and all the required comparisons? For an impossibility claim, what excludes every permitted division? What could change after payment?

### ECO.11:8 - Common Anti-Patterns and How to Avoid Them

- **Every member saves, so the agreement will hold.** Try members who can leave together.
- **The charge is the saving.** Identify what would still be payable on departure.
- **Calling the division fair because no exit is cheaper.** Return to the parties’ grounds for sharing benefits and burdens.

### ECO.11:9 - Consequences

The parties may find several divisions, or a limit on what they can recover from participants. An arrangement that passes the cost comparison can still fail through a late payment, loss of control or refusal to participate.

### ECO.11:10 - Architectural Rationale

Accounting can assign the entire cost while leaving the price of departure open. Conversely, even with every alternative priced, choosing a single set of contributions requires comparing overlapping groups. A change in the rights to earlier work affects both the alternatives and the terms that could support the next undertaking.

### ECO.11:11 - SoTA-Echoing

[Caprara and Letchford, §1, equations (1)–(3)](https://www.lancaster.ac.uk/staff/letchfoa/articles/2010-cost-shares.pdf#page=2) give the cost sharing game with transferable utility. The *core* consists of the divisions that meet all coalition limits (1) and cover the bill exactly (2). With the coalition limits in place, (3) maximises the amount recoverable, as in the calculation of 75 for the remaining work in §5. Section 4.3 requires nonnegative charges and constructs a division by [Fourier–Motzkin elimination](https://simons.berkeley.edu/sites/default/files/docs/17492/erikaabrahamtfcsjointslides.pdf#page=41).

[Lehrer and Scarsini](https://arxiv.org/abs/1203.2832) study departures that change future opportunities. Section 4.4 compares the payments and alternatives at specified decisions. It leaves open whether a departing group would itself remain together. [Bimonte, Senatore and Tramontano, §1](https://link.springer.com/article/10.1007/s10479-024-06192-1) explain why the actions of those outside a group can change what it can secure. Revisit the assumed outside cost when those actions matter.

### ECO.11:12 - Relations

Use [MA.3](https://fpf.tools/MA.3:4.3) for the assignment of shared costs. ECO.3 develops other exchanges. ECO.5 covers private information and incentives to perform, ECO.6 the alternatives after dedicated investment and ECO.7 continued access to shared means. Return the required contributions and rights to [the portfolio decision](https://fpf.tools/STR.16:4.4.1).

### ECO.11:End

# Part III - Shared and extended coordination

## ECO.7 - Coordinate Use and Renewal of a Shared Resource

> **Type:** Method pattern
> **Status:** Stable

### ECO.7:1 - Problem frame

Use this Method when separate uses of a shared resource or insufficient upkeep put its useful condition at risk. Identify the condition and the actions that affect it. Assess the existing rules or, if a change is needed, develop a workable arrangement for use, renewal and adaptation from the rights, resources and contributions available. Involve the participants whose contribution the design requires. For a proposal, identify whose agreement would put it into effect. Obtain that agreement when adoption is part of the work.

For routine allocation of a machine under adequate rules, use the applicable OPS Method. Use ECO.7 when different claims, contributions or effects on the shared resource require examination.

### ECO.7:2 - Problem

A withdrawal that fits one user’s plan can deprive another user or leave too little for renewal. Cutting withdrawals may still leave upkeep unfunded. Include affected downstream and seasonal users and people whose rights or access are easily overlooked. Establish the physical limit, actual rights and provision for upkeep from their respective grounds.

### ECO.7:3 - Forces

Observing withdrawals, upkeep and exclusion can cost time and money. Participants may differ in knowledge, needs, alternatives and power. Check whether a local rule shifts a cost beyond its boundary and whether a common rule covers relevant local differences.

### ECO.7:4 - Solution

#### ECO.7:4.1 - Recover the resource and the actions that affect it

Start with the use or condition that someone must protect, its location and its deadline. Trace the resource to the users, places and periods where a withdrawal, replenishment, loss or change of quality could affect it. Hold total stock fixed and change where or when it is accessible. If the same total permits different deliveries, keep the local stocks, connections or access times needed to distinguish them. Identify who can change those conditions, including parties outside the original group. For a question about one protected outlet, an adequate reading there can already establish what it received.

Use a physical or operating account that fits the resource. Locate the scarce contribution before choosing what to count. An item that can be used again may depend on support consumed at each use ([§5.2](https://fpf.tools/ECO.7:5.2)). Use PHY, MMP or OPS when a missing fact or model matters. Establish rights to use the resource from the applicable rules or agreements.

Identify the current rights of access, exclusion and withdrawal. Compare them with what participants can do and what they have done. A proposed allocation takes effect through the applicable decision or agreement.

#### ECO.7:4.2 - Construct a workable combination of rules

Start with the rules that govern the question. They can concern entry, quantities, timing, upkeep, observation, dispute resolution or authority to change the arrangement. Use suitable existing rules. To design one, identify an allowed action or omission that could defeat the protected use, and find who could change that outcome in time. Check separately what will fund and sustain any provision the rule assumes. Work back from each required result to the decisions or contributions that would secure it. Check whether the proposed combination is attainable and retains the rights the parties must preserve.

Assess whether participants have the means and incentives to comply. Include the costs of observation and response, especially for smaller users. Before treating an event as a violation, check what the observation establishes. A missed reading may be a measurement problem. For an established violation, match the response to its effect and the applicable rule.

Trace effects beyond a local arrangement. Which resources or services do several groups depend on, even if they allocate separately? Identify the common constraint. Where an operating arrangement is needed, establish how it can handle that constraint while preserving legitimate local decisions.

#### ECO.7:4.3 - Test ordinary use and changed conditions

**How much independent use can the rule allow?** For a stock, at each place and date add usable arrivals to beginning stock, subtract losses and required deliveries, and retain the required reserve. The remainder bounds other withdrawals. Carry forward only what remains usable. For capacity that expires, fit all the work that can be required together into the available periods before its deadlines ([§5.2](https://fpf.tools/ECO.7:5.2)). Use outflows again only where and when they become available downstream. Find the combinations that satisfy all these conditions together. For rights that can be exercised independently, every combination they permit must fit. To allow more in some circumstances, who can see the earlier withdrawals and change the later allocation in time?

**Work back to what each participant may decide.** For a single shared stock at one place and time, take finitely many possible situations. In each, the balance above leaves an amount available for discretionary withdrawals. A negative amount already calls for a change. Suppose each participant can take anything from zero to an allowance determined by what that participant can tell at the time. Every combination up to those allowances can occur. With the other flows fixed, the rule protects the required uses exactly when the allowances in each situation sum to at most the amount available there. Drawing all of them together is permitted and leaves the least stock.

To find the largest allowance for one participant, hold the others’ rules fixed. In each situation deduct their allowances from the available amount. Among situations this participant cannot tell apart, take the least remainder. It is usable throughout that group if nonnegative. Any larger allowance can fail where that least remainder occurs. If even zero fails or an existing entitlement exceeds the remainder, revisit the combination with those entitled to change it. To vary several allowances, check their proposed values together. The same spare amount can enter several separate calculations ([§5.1](https://fpf.tools/ECO.7:5.1)).

If taking more can also change replenishment, losses or later rights, follow those effects on the same course of work. If a participant can observe an earlier decision, compare continuations under the information and authority then available. Where a sequence must cover distinct withdrawals, check each balance when due. A final surplus can come too late for an earlier obligation.

**How much reached the recipient?** A direct observation covering the required place and period may suffice. To derive delivery from an upstream reading, [trace the routes across the boundary](https://fpf.tools/A.1.STM:4.1). Deduct withdrawals and losses along those routes. Add intervening inflows, including returns or replenishment that reach the recipient in time. For storage on the route, subtract its net increase or account for the flows into and out of it. Use one balance so that each transfer contributes once.

Identify which withdrawals can all occur within the period, including sequential draws on the same stock. For delivery, establish the quantity or quality guaranteed at the receiving point, or a sufficient bound. For renewal, start with the resource’s condition and stock, allow for regeneration by the relevant date, and check the reserve or condition required then. Maintaining the required conditions for later use can impose a tighter limit than supplying everyone now ([§5.1](https://fpf.tools/ECO.7:5.1)).

**What is promised?** Separate the right to request a quantity from the right to take it and from a guarantee of delivery. A permitted combination that breaches the promised minimum or coverage refutes that guarantee for the proposed rule. To exclude every authorized rule, show what can defeat each one. Check which commitments have to be made before anyone can learn the request. If the possible requests have no acceptable first commitment in common, separate plans made with advance notice cannot secure the promise. If rights are independently exercisable, capping their joint use may require changing the agreement.

For a claim about actual use, identify the event that counts for the named participant and period. A record of receipt can establish delivery if it reliably identifies the event, recipient and amount. Does receipt count as use under these terms? A positive lower bound on use establishes some use. For total use, start with all inflows to the recipient. Subtract the net increase in storage, losses and onward transfers if these exhaust the other destinations. To attribute use to this delivery, trace it or bound what the other sources, including earlier stock, could have supplied. An access right supports a claim about permitted use. A complete record of requests can establish what the participants requested. Deriving physical use from it also requires a connection to what was delivered or taken. If entry, a missed upkeep payment or conflicting readings can change the service, establish who can detect the change and who can respond under the applicable rules. Check whether observations of earlier use or tests already establish the response under comparable conditions. Return the supported allocation, guarantee, observation or limit needed for this decision. Reconsider it when the inflow, delivery losses, access rights or available response change.

### ECO.7:5 - Archetypal Grounding

#### ECO.7:5.1 - Sharing water while retaining a downstream flow

Suppose 100 units enter a canal today. There are no other inflows, losses, changes in storage or returns. Upstream users consume what they withdraw, and downstream users must receive at least 40 units. If two groups can independently take 50 and 40, they can take both amounts and leave just 10 downstream. The guarantee then fails. If a gate under an enforceable sharing rule limits their combined take to 60, at least 40 reach the downstream users. That combined limit can settle the downstream guarantee. To decide either upstream group’s entitlement when the requests exceed 60, establish who may allocate the shortfall and on what terms. A group might still have the right to ask for 50 on a day when the sharing rule grants it less. If each group has the right to take its original amount independently, the proposed restriction requires a change of terms.

The parties know the day's controlled inflow before withdrawal and can adopt a new arrangement. With inflow of 100, allowances of up to 35 and 25 guarantee at least 40 downstream. Exactly 40 arrive if both groups draw their full allowances. If 5 units are instead lost before delivery, full draws leave only 35. To report today's delivery, the caretaker can use an agreed record that accurately covers today’s delivery at the outlet, read the outlet meter for that period or derive it from the inflow, actual withdrawals and losses. The caretaker can check gates and perform specified routine upkeep for €40 per week. Each group can pay €20. Larger repairs need a separate decision.

Return to the canal with no losses. The adopted agreement allows the caretaker to set allowances of 20 and 20 on an 80-unit day. Each group can draw its 20 even if the other draws in full. Each needs at least 20 for essential uses. The caretaker announces the allowance before withdrawal and checks what happens. When two credible readings differ between 80 and 100, the parties temporarily use the lower allowance and jointly check the meter. Guaranteeing all three uses still requires grounds that inflow reaches at least 80. Disagreement alone leaves the cause open.

With 80 units, withdrawals of 20 and 20 leave the required 40 downstream. Below 80 the stated essential uses cannot all be supplied. The caretaker must report that limit. If one group misses its €20 weekly payment and the other pays, the funded €40 reserve covers two weeks of the shortfall. If both groups miss their payments, it covers one week of upkeep. Once the reserve runs out, continuing service requires a replacement contribution or a feasible reduced plan. The case stipulates these means and commitments.

**Who can use the surplus?** Now change who learns the inflow. Keep the two possible inflows of 80 and 100 and the downstream requirement of 40. The first group must choose before it can distinguish them. The other group learns its allowance in time to draw, up to 20 on the low day and 25 on the high one. This leaves the first group at most 20 and 35 respectively. By [§4.3](https://fpf.tools/ECO.7:4.3) it can be allowed 20 without further information. Reliable notice before drawing could raise its allowance to 35 on the high day. Holding the first group at 20 would instead allow the other group up to 40 that day. Suppose instead that the two separately calculated maxima, 35 and 40, were both granted as independent rights on the 100-unit day. Taking both would leave only 25 downstream. This defeats the guarantee under that combined proposal. A joint limit protects the flow only if the parties can enforce it in time.

**What if the canal has storage?** In a separate trial 100 units enter. With no other losses or withdrawals, 10 enter storage and 5 leave it in time for delivery. The outlet receives 95. Subtracting the net increase of 5 already accounts for the release. A complete outlet reading can establish delivery, but by itself leaves the amount still in storage open. Several communities sharing one catchment may need to account for that stock even when they set their allowances separately.

**Can the caretaker promise either branch its full order?** Suppose the entire supply must enter one of two branches before the caretaker can learn which one will request it. Either branch can be served with advance notice. If the caretaker cannot redirect water afterwards, neither early release guarantees delivery. A new request deadline or a way of holding water upstream would change this choice.

**What about renewal?** In a fishery, taking the entire authorized catch this season might leave too little breeding stock for the next. Apply [§4.3](https://fpf.tools/ECO.7:4.3) to the stock needed for renewal and the growth possible by the next season. If the catch limit allows too much to be taken, who may revise it before the stock is lost?

#### ECO.7:5.2 - Information and the services needed to use it

Several teams can copy a software manual without exhausting the copies. They can, however, exhaust a shared service’s processing capacity or its maintainers’ time. Identify which contribution is scarce before applying a withdrawal or access rule. Apply [§4.1](https://fpf.tools/ECO.7:4.1) to the time needed for support. Put the promised response times side by side. Allow for other assignments and try scheduling the support still needed by each deadline, including simultaneous requests. A limit on copies alone leaves that question open.

### ECO.7:6 - Bias-Annotation

Identify dispersed or downstream users who bear consequences even if better-organized participants speak for themselves. Equal percentages can yield different results when rights or needs differ. Explain the physical consequences and the interests affected before drawing a conclusion about fairness.

### ECO.7:7 - Conformance Checklist

For a report on actual use or delivery, establish what the available evidence supports about the event the recipient asked about, for the named user and period. For a promised allocation, establish which rights can be exercised together and what can reach the protected user within the promise. For a continuing arrangement or a proposed change, establish how the required provision or adaptation can be sustained. When a change or trial is requested, identify who can put it into effect and what observable result would warrant adapting it.

### ECO.7:8 - Common Anti-Patterns and How to Avoid Them

- **Allocation is treated as physical feasibility.** Check the resource account and time window.
- **Upkeep is expected to happen by goodwill alone.** Recover its contribution and means, or reduce the promise.
- **A successful local rule is copied into a different setting.** Check whether the receiving resource, users, means of observation and wider effects support the proposed use.

### ECO.7:9 - Consequences

A shared-resource arrangement can protect required uses while allowing changes in supply. Several centres of decision may respond well to local conditions, but they also need ways to coordinate, maintain the resource and handle disputes. Assess the actual arrangement under its conditions.

### ECO.7:10 - Architectural Rationale

Relate physical conditions, rights, participant actions and decisions where they affect one another. A workable allocation needs both a physical basis and an arrangement under which it can take effect. A report on one of these questions can use a narrower account.

### ECO.7:11 - SoTA-Echoing

[Ostrom (2010), sections IV and VII](https://web.pdx.edu/~nwallace/EHP/OstromPolyGov.pdf) provides a basis for comparing shared-resource institutions and interacting decision centres. We adopt the comparison of feasible rules in their settings, including the effects of ownership arrangements where relevant.

[Baldwin and colleagues (2024)](https://onlinelibrary.wiley.com/doi/10.1111/psj.12518) identify limits in the evidence about polycentric arrangements and examine their context and changes over time. The canal case illustrates a local comparison and when to revisit it. Use a single operator’s established allocation if it meets the need. A claim that one arrangement performs better requires comparison under the relevant conditions.

### ECO.7:12 - Relations

Use ECO.8 for wider coordination and ECO.9 when the rules or their implementation need to change. Use OPS for operating allocation and upkeep, and PHY or MMP for a missing physical account or model. Identify applicable rights and authority. Use OCE if an organizational change is selected.

### ECO.7:End

## ECO.8 - Join Direct Cooperation with a Wider Economic Order

> **Type:** Method pattern
> **Status:** Stable

### ECO.8:1 - Problem frame

Use this Method to decide how participants in one undertaking can coordinate their contributions, or when a rule from one relationship is being applied to another. An expectation of voluntary help can fail in an external service agreement. Pricing every small contribution can disrupt direct cooperation. Identify the interaction and the conditions that make it work. Establish which parts need direct coordination, agreed terms, prices or a wider rule.

The result can be a supported finding about the relationship, an adjustment that addresses a mismatch or the condition still unresolved.

### ECO.8:2 - Problem

A group may expect an outside supplier to share its purpose, local knowledge or willingness to help. That expectation can lead it to promise work the supplier cannot or will not provide. Inside a team, pricing every small contribution may remove discretionary help or shared learning. Explicit terms may instead clarify an otherwise disputed obligation.

Personal knowledge, organizational assignment and exchange can all govern different parts of the same action. Identify the relation that matters to the work. The group’s size alone leaves that question open.

### ECO.8:3 - Forces

Direct coordination can use rich local knowledge but is costly to extend. General rules and exchange terms allow different purposes to coexist but can omit particular needs. Some shared resources require coordination beyond bilateral exchange; a central command requires authority and knowledge it may not possess.

### ECO.8:4 - Solution

*Whose contribution do we count on? What brings it about here? What will the next participant know, agree to and be able to do? What would the new terms change for the others?*

#### ECO.8:4.1 - Recover the interaction and its coordination conditions

Start with the result the coordination must support. Identify which participants make decisions that can change it and the rule that connects those decisions. Their use of separate contributions can be linked by a common limit. Where one party supplies another, vary the timing, specification or amount and ask who can decide what the other receives and on what terms. Trace the relationship up to a wider agreement or shared resource when it constrains that decision. Follow it inside an organization when those acting within it have different powers, information or commitments. A rule for the whole service can suffice when it already determines the answer. For the relations that matter, establish what sustains the required contribution, such as shared purpose, personal knowledge, an assignment, a continuing agreement, a price and specification, or a general access rule.

Personal knowledge can support cooperation. Authority to direct another participant’s work requires its own basis. A contract can connect two separately performed contributions, while a constituent operation forms part of the encompassing work. Distinguish the relations relevant to the supply chain, institution and composition of Methods.

#### ECO.8:4.2 - Find the unsupported transfer of a rule

Assess how the proposed rule would work in the receiving relationship. Which information, agreement, trust, authority or capacity to bear cost does it require? Check whether those conditions are present and whether using the rule would remove a needed contribution.

To arrange coordination, work backward from the required result to the decisions that must fit together. Identify what participants may decide for themselves, which decisions someone can direct and which changes require another party's agreement. Build on the discretion, terms or common rule that can secure that result. For shared constraints use ECO.7. Where an existing rule has been proposed for a new site or relation, preserve or adapt it according to which of these conditions still hold there.

Compare whose purposes and alternatives the repair serves and what it costs others. A current price helps strangers exchange without common goals, but cannot by itself settle every affected right or shared-resource effect.

**Could we give the next participant the same freedom to act?** Begin with a decision that someone can now make locally. What can the local decision maker tell in time? What can they commit and what do the others undertake to do in response? Try the rule with the information and authority each participant would have in the new arrangement. A quoted price can guide a buyer's choice between uses without revealing why the resource has become scarce. What would the buyer still need to learn or secure before relying on delivery?

For a promised result, find where the rule could fail. If different situations call for different contributions, could the participant who must choose tell them apart in time? Look for a contribution that would work across the situations still possible. If none would, change the signal, move the choice or secure another response in advance. Where someone keeps a [free choice](https://fpf.tools/STR.16:4.4.1), cover every combination of choices the parties can make under the agreement. A ceiling on withdrawals limits what each participant may take. A right to delivery on demand binds the supplier as well. Can the supplier meet all claims that could coincide ([§5.2](https://fpf.tools/ECO.8:5.2))? Where a contribution remains voluntary, who could cover a refusal? Check [what binds each contributor and from when](https://fpf.tools/ECO.4:4.2), including any conditions that must all take effect together.

If the repair itself needs a scarce contribution, establish who could provide it and what else they would have to give up. Follow [competing claims on one resource](https://fpf.tools/ECO.7:4.3) back to the decisions that create them. Would agreeing to the new terms remove the discretion or the reason to contribute that made the old rule work? Reconsider the affected decisions together.

#### ECO.8:4.3 - Carry the boundary into the work

Identify how each participant can act under the terms of this relationship. If one party acts in several capacities, how can the others tell in time which terms apply? Distinguish a request for help from an exercise of an existing right. From the terms and everything the recipient can know by the time of response, establish which requests could still be either kind. If the distinction matters to the work or to either party’s rights and remains open, indicate whether the caller is invoking the contract or asking for voluntary help, or agree how to clarify that distinction in time ([§5.1](https://fpf.tools/ECO.8:5.1)).

What did the parties actually commission? For each operation of the agreed method, identify what it contributes to the whole. Identify the work that must be performed as part of this undertaking. Which contributions does it only require as results? Check whether a result obtained independently or earlier still meets the terms and can be used in time. A fee or exchange of information alone leaves the composition of the methods and work open.

Return the supported account of the coordination, any proposed adjustment or the problem still open. Use OCE or CGOV when a selected change affects organizational arrangements or corporate authority.

### ECO.8:5 - Archetypal Grounding

#### ECO.8:5.1 - A community kitchen buys reliable maintenance

Suppose volunteers at a community kitchen rearrange tasks in conversation and help one another during a difficult shift. The kitchen also needs a refrigeration contractor able to respond outside its normal shift.

Volunteers’ expectations of mutual help do not secure a response from the contractor. Pricing every small favour among volunteers would change the kitchen’s internal cooperation. The kitchen keeps that cooperation and specifies the coverage and contact terms it needs from a paid service. Use ECO.4 to establish whether that service can be obtained and ECO.6 where later dependence on the contractor affects adaptation.

In [§4.3](https://fpf.tools/ECO.8:4.3), how could one person act under different terms? If a volunteer is also the contractor, the two relations still differ. The person needs to know when the kitchen requests voluntary help and when it invokes the paid commitment. A request to explain who covers a breakdown can be answered from the effective service terms. To design an arrangement for the next breakdown, start with the response the kitchen must secure. Establish who can recognize the incident, call on coverage and get someone to the equipment in time. Paid stand-by, help inside a shift or a combination can serve if the undertaking's authority, timing and resources support it. If the volunteers can decline a call, include those calls in choosing the coverage.

Checking these terms can be part of arranging maintenance, itself part of setting up the kitchen. Does the undertaking include the contractor’s inspection? Suppose an engineer inspected the unit for the building owner before the kitchen opened. If the kitchen needs only evidence of that unit’s condition, it can use the report when it covers the right period and duty and the owner permits its use. If the agreement requires the contractor to inspect the installed unit for the kitchen, arrange that inspection. Paying to consult the earlier report would not do it.

#### ECO.8:5.2 - Local water agreements share a wider constraint

Apply [§4.2](https://fpf.tools/ECO.8:4.2). Two canal groups each have a local limit of 60 m³ for the morning. They draw from the same 100 m³, and water supplied to one group is unavailable to the other that morning. Can the agreements be honoured together? If each group has been promised its full allowance on request, two requests for 60 would require 120 m³. If 60 is a ceiling and a joint dispatcher can allocate the shared water, 60 and 40 satisfy both local limits. To judge the agreements, establish what delivery each group can claim and who can decide the split when both request 60. This establishes a possible allocation under the second rule. Who will learn it in time to control the withdrawals? To say how much water each group received, check actual deliveries.

### ECO.8:6 - Bias-Annotation

Identify which cooperation or exchange the relation can support and who could be excluded or burdened. Personal solidarity and impersonal exchange each have conditions that may be absent in this case.

### ECO.8:7 - Conformance Checklist

Which use does the coordination have to support, and which decisions may participants make under each relevant relationship? For a rule used in another setting, establish whether its conditions hold there. For a proposed arrangement, trace how each contribution would reach the participant who needs it. Check what each participant can count on under the applicable rule and whether the contributions together make the intended use possible. Include any necessary handovers, terms for external services and decisions or shared limits that can change the result. When the order concerns a single relationship, return the conclusion that its terms support.

### ECO.8:8 - Common Anti-Patterns and How to Avoid Them

- **The economy is treated as one organization.** Establish where shared authority and information exist and how the remaining contributions are coordinated.
- **Every relationship becomes a spot transaction.** Preserve a continuing cooperative contribution when the result depends on it.

### ECO.8:9 - Consequences

A practitioner can connect a local undertaking to wider economic activity without erasing the conditions of either. Some disagreements become clearer because they concern which relation applies. Coordinating commitments across these arrangements also takes work.

### ECO.8:10 - Architectural Rationale

Different coordination mechanisms allow participants to use their own knowledge and pursue distinct purposes. Identify the boundary from what the participants can obtain and do through each relation. A separate question is which operations form parts of the same work.

### ECO.8:11 - SoTA-Echoing

[Hayek, The Fatal Conceit, chapter 1, pp. 18–19](https://www.mrsmuellersworld.com/uploads/1/3/0/5/13054185/fatal_conceit_by_hayek.pdf) discusses simultaneous participation in overlapping local and extended orders. We adopt that distinction for the coordination question. Claims about the biological or moral origin of those orders would require other grounds.

[Hayek, The Use of Knowledge in Society, §§V–VI](https://www.econlib.org/library/Essays/hykKnw.html) explains how local knowledge and a price signal can work together. Section 4.2 asks which decisions a price can guide and what would secure the promised response. For that assurance, trace the information and rights to those who could act in time.

Ostrom’s comparative work includes arrangements beyond market exchange and central command. Use ECO.7 when a shared constraint needs coordination. A common organizational plan can work where authority, knowledge and resources fit. Reconsider the affected answer when parties, rules, purposes or shared constraints change.

### ECO.8:12 - Relations

Use ECO.2 and ECO.3 for a response to changed prices or a new exchange, ECO.7 for shared-resource coordination and ECO.9 for the practice through which a rule works. FPF B.1.5 explains constituent and encompassing Methods, and C.36 supports cultural continuation. Use OCE or CGOV for a selected organizational or corporate change, and OPS for operating allocation.

### ECO.8:End

## ECO.9 - Decide Whether and How to Change Economic Rules through Their Working Practices

> **Type:** Method pattern
> **Status:** Stable

### ECO.9:1 - Problem frame

Use this Method to assess a rule for access, exchange, contributions or adaptation when you need to know what still calls for it, what might call for a change or how a proposal would affect the work. Identify which coordination the rule supplies in practice, whom it affects and what could change. If a new arrangement is needed, compare preserving, modifying or replacing that contribution under feasible transition conditions.

A finding about the current rule, a justified proposal or decision, a bounded trial, or an identified open condition can answer the task. When current evidence establishes urgent harm, identify what immediate protection is available under existing rights and authority.

### ECO.9:2 - Problem

An inherited rule may preserve locally useful knowledge that nobody has fully articulated. It can also perpetuate exclusion or a constraint that no longer serves its purpose. Changing the wording may leave the practice untouched. Removing the rule may also remove access, trust or a way to adapt that participants still need.

Judge the rule by its consequences and applicability to the present use. Its age or the fact that it was deliberately designed does not establish that result.

### ECO.9:3 - Forces

Recovering tacit know-how takes time, and delay can prolong harm. A trial may yield evidence while imposing real costs on participants. A local change can also affect other rules or be adopted under different conditions elsewhere.

### ECO.9:4 - Solution

*What does the present rule enable, for whom and with whose help? → Where would the same work fail under the new terms? → Who could gain or lose access? → What would we still owe if we stopped? → What could we learn from actual use? → Who can continue, change or withdraw the arrangement?*

#### ECO.9:4.1 - Recover the practice and the pressure for change

Start with the use of the rule that matters to the recipient. To establish who is entitled to apply, the effective rule and its scope may suffice. To explain what happened to an applicant, follow the application to the decision and its grounds. If change is needed, what difficulty or new opportunity calls for it? Trace the difficulty or opportunity to its source. Which parts of the present arrangement create it or affect what the parties can do about it? Whom does it affect? What access, supply, accountability or adaptation matters to them? A rule on the books, the practice its participants carry out and the means they use to supply the service can each change separately.

**What could call for change while the service still works?** Work back from a contribution someone could use. Could the present terms keep them from asking, making an offer or even learning of the opportunity? Would that loss show in the results for the requests that still arrive? Where the parties could change who decides, try transferring one decision while keeping today’s delivery the same. Who would benefit from finding out that the terms should change? Who could raise the question, on what evidence, and who could still act? Follow the costs of finding out and the gains from reporting the finding back to the parties who would have to do that work (ECO.5 §4.2). Transferring the decision might remove the means to notice a need. Revising the terms could also restore an opportunity to make an offer that the present rule discourages (ECO.3 §§4.1–4.3).

To assess a proposal, trace the earlier work under the proposed rule, using the means available to each participant at each step. If that route fails, locate the first step no longer supported. What supplied its missing condition before? Compare another way to supply it, a different route to the same result and changing the rule again. For a trial, check what would happen if it ended now. Separate the continuing work per new case from any temporary provision needed to finish cases already admitted. Could a second provider perform the same work with the means it actually has (§5.2)?

Recover the useful contributions and burdens of the existing rule. Use a representative observation or a sufficiently grounded reconstruction. Obtain participants’ accounts when the question depends on their experience or information they hold. An existing record can suffice for what took place under the rule.

#### ECO.9:4.2 - Construct alternatives with a viable continuation

When comparing changes, include the feasible option of retaining the rule, amending it or using another arrangement. For each relevant option, identify who can act, what must be learned or supplied, and how expectations, commitments, entry and exit would change. Account for those who bear the effects of the transition, including parties left out of the original proposal.

If a trial promises continuing service under uncertain demand, establish the work owed through completion. Include the number and timing of cases, ordinary operations, material exceptions and final settlement. Use qualified evidence about the procedure and the work, such as records and a knowledgeable performer’s account. For an assurance of completion, obtain a bound covering the agreed cases and exceptions. Compare obligations with available qualified capacity in each interval, including work due after enrolment closes. Use [OPS.13:4](https://github.com/ailev/FPF/blob/main/DPFs/Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops134---solution) for this comparison. If the bound exceeds capacity, check whether the work could actually exceed capacity. A sharper bound or a workable schedule may settle the question. Even when the total fits, check that qualified performers and resources will be available together when needed. Find one way of allocating them on the information available at each commitment that meets all the promises (§5.1). If the assurance still fails, obtain more provision, agree a narrower undertaking with those affected or state which promise cannot be made.

Trace the other rules and practices the new arrangement requires. If some users lack a needed capability, service or resource, identify the resulting exclusion. When the task is to preserve access, supply the contribution or revise the proposal. Changing the text alone does not provide it.

Use C.36 to distinguish creating a variant, transmitting it, selection among variants and retention in repeated use. A project decision can change a local arrangement within its authority. Wider adoption depends on what later users receive and do.

#### ECO.9:4.3 - Choose the next action at the scale its grounds support

Compare attainable gains, transition burdens and costs of waiting. An established urgent failure can warrant an available protective action within the holder’s authority. If a change requires another party’s agreement, that condition still applies. A reversible trial can test an open question. Greater or irreversible exposure may require stronger grounds before commitment. Use C.11.DUA to assess whether further inquiry is worth its cost.

For a proposed change or trial, trace what each affected party could gain or lose under the new rule. Use their aims and any commitments to identify a condition on the outcome that would warrant continuing, adjusting or withdrawing the change. Trace a failure to meet it back to an event the participants could record in time. Check whether that record could look the same while the condition still held. Use ordinary records when they supply it. After implementation, examine what the affected participants can now do and whether a previous contribution was lost. Return a supported finding or, if repair is needed, address the affected rule, provision or capability.

For an access claim, distinguish the right to apply, a usable opportunity and actual uptake. Compare what the same party could obtain in time under each rule, with the authority, help and competing demands each entails. A new usable option establishes access to that option before anyone takes it. Decide which differences in what that party can obtain or do matter for this comparison. To establish an expansion, show both that each earlier opportunity remains available or has an acceptable equivalent and that at least one opportunity is now available for which there was no such equivalent before. If holders could choose later, could they still make all those choices after the same preparation? For independent entitlements, compare the combinations the holders can exercise together (ECO.7 §4.3). Check what remains available to others, including those who did not join the trial (§5.1).

To describe uptake, identify the population, period and unit. If counting people, identify distinct participants across the records and count each once, including those who used the service repeatedly. Establish coverage. To compare periods, allow for changes in eligibility and membership where they affect the comparison.

For a causal claim, compare the same outcome with what would have happened under the earlier arrangement in comparable conditions. If the observed value exceeds an upper bound on that alternative, the increase is at least the difference. A value below a lower bound similarly establishes a decrease. When several comparisons remain possible, give the supported range. Include displacement or newly available participation where the claim depends on them. A documented denial can settle one complaint while the wider effect remains open. For another trial, check the work and provision again under §4.2.

### ECO.9:5 - Archetypal Grounding

#### ECO.9:5.1 - Replacing informal credit with advance payment

Suppose a cooperative shop lets trusted customers pay at their next visit and keeps a small account record. A proposed online system requires prepayment before collection. Under the example’s conditions this would reduce some collection work and exclude customers who can pay later but cannot prepay.

The useful service is short-term credit based on local knowledge. The cooperative compares universal prepayment with limited credit accounts. Its authorized manager can offer a two-week trial to ten consenting customers, including newcomers. A €20 limit per account fits the €200 available beyond other commitments. A trained worker has two hours per week. Suppose the agreed service requires at most ten checks of twelve minutes each per week. All other work together, including simultaneous exceptions, disputes and final settlement, takes at most one hour in either week. All accounts can close within the trial. Verify these limits against the procedure and the obligations even in the busiest week. The upper bound is three hours a week. It leaves open whether routine operation fits two. The manager is qualified and can reserve one contingency hour in each week, two hours in all. Suppose the checks can be scheduled within the worker’s time and all other tasks can wait for and fit the manager’s hour, even when exceptions arrive together. The worker checks the agreed payment date against expected receipts and unpaid purchases, applying the same conditions to newcomers and existing users.

The manager chooses the trial to retain later payment and learn how much time routine credit work takes under the trial conditions. Existing obligations and terms for other customers continue. To guarantee the trial on these bounds, the manager reserves one contingency hour in each week before offering it (§4.2). At weekly settlement, account records show overdue balances, and the worker can report time spent and any refused purchase. For an assurance about future weeks, use §4.2. A week within two hours leaves open what the busiest permitted week could require. Extend the arrangement only if the weekly work fits the continuing two-hour capacity, the combined overdue balance is at most €20 and customers retain the intended access. If week one consumes three hours, the manager uses one contingency hour, stops new enrolment and keeps the second week’s hour available for work including final settlement. The ten customers keep the promised service. Expansion waits for enough continuing capacity or a less demanding procedure. If the promised workload cannot be bounded, change the undertaking or secure adequate provision before offering it as assured.

If the old arrangement also favours friends and excludes newcomers in the same circumstances, retaining it unchanged would fail the access purpose. The revised arrangement needs a workable way to assess new entrants. If that work cannot be supplied, identify it as the missing condition.

Suppose a newcomer who could not obtain credit can now use a staffed, authorized route on time. That changes the available choice even before a purchase. Suppose all ten willing participants then complete the trial. This establishes ten completions. Several purchases by one of them still count as one participant. The same ten completions could coexist with improved or reduced access for others. Check who else could use the service and whether the work displaced any other requests before claiming a wider gain (§4.3).

#### ECO.9:5.2 - Copying a rule without its supporting capability

A neighbouring cash-only shop copies the credit software. To offer the same credit terms it also needs someone who can interpret exceptions and maintain the limits. It can continue its cash service while it secures that capability or chooses terms its staff can support. In §4.1 the step to recover is the worker’s judgement about the account and exceptions. Installing the software leaves that contribution open.

### ECO.9:6 - Bias-Annotation

A long-lived rule may no longer serve its users, and a new one may create fresh burdens. A successful local trial establishes what happened under its conditions. Include those who bear the transition when assessing its value and broader applicability.

### ECO.9:7 - Conformance Checklist

Which question about the rule has been answered? Establish an entitlement from the applicable terms and the facts on which it depends. A report on use needs evidence about which holders used the right and during which period. A claim that the rule changed an outcome needs a comparison with what would otherwise have happened. For a proposed change, can participants supply the learning, resources, authority and transition work it needs? If the proposal is a trial, do the stakes, remaining uncertainty and available capacity justify it? State the supported finding or how the parties can respond if a premise fails.

### ECO.9:8 - Common Anti-Patterns and How to Avoid Them

- **The old rule is irrational because its rationale is unknown.** Recover the consequential practice before discarding it.
- **The old rule survived, therefore it is justified.** Compare present benefits, harms and alternatives.
- **Publication of a rule is treated as capability.** Establish how participants can perform, learn or obtain the required methods.

### ECO.9:9 - Consequences

A change can preserve useful coordination while easing a burden or widening access. A desirable proposal may still lack a necessary capability. A sufficient current arrangement can be retained within its established conditions.

### ECO.9:10 - Architectural Rationale

Participants sustain coordination under a rule through what they do and what they expect others to do. A revised rule can enter into force while participants continue to follow the previous practice. To assess a proposed revision, identify how participants would receive it, act under it and continue the useful work.

### ECO.9:11 - SoTA-Echoing

Hayek’s *The Fatal Conceit* supplies a historical reason to examine what inherited coordination accomplishes. Whether to keep it depends on the present results, burdens and alternatives. [Baldwin and colleagues (2024)](https://onlinelibrary.wiley.com/doi/10.1111/psj.12518) examine the significance of context and long-term feedback in polycentric arrangements.

Use these questions with FPF’s account of cultural variation, transmission, selection and retention to compare arrangements in their setting. A claim of superior results needs appropriate comparative evidence. Reconsider a conclusion if practice, capabilities, wider effects or the grounds for retaining a rule change.

### ECO.9:12 - Relations

Use ECO.7 and ECO.8 when shared resources or the connection between orders motivates a rule question. Use C.36 for cultural continuation. Trace a difficulty in using the rule with IS.2. If support is needed, design it with the recipients (IS.3). Use HCD.3 to find out whether the work calls for developing a capability. Use OCE for a selected organizational change. Use C.11.DUA to assess the value and cost of further inquiry. Use OPS.13 to compare workload with provision when continuing obligations are promised in a trial or changed service.

### ECO.9:End

# Part IV - Efficiency and demand

## ECO.10 - Trace Efficiency Savings through Demand Responses (Rebound Effects)

> **Type:** Method pattern
> **Status:** Stable

### ECO.10:1 - Problem frame

Use this Method when a lower resource requirement per useful result raises a question about total use. Identify the useful result, resource, boundary, period and decision. A suitable observation or bound can settle compliance with a cap. For a claim about the effect of the improvement, construct the comparable alternative without it and trace the response it induced.

Return a conditional or supported comparison of total use, or the output threshold relevant to it. For a fixed-output question, an engineering comparison can suffice under the stated output assumption. To apply that result to actual use, establish whether output and other material conditions were fixed.

### ECO.10:2 - Problem

Lower unit consumption can make a service cheaper, encourage more use, release spending for other activity or make a new use feasible. A response can offset part or all of an initial saving. If it more than offsets a positive fixed-output saving, the result is backfire, also called Jevons’s paradox.

Demand might have grown without the improvement. To attribute a later rise in use to the efficiency change, distinguish the induced response from other causes. Judge the consequence against the actual purpose, such as growth, access or keeping use below a cap.

### ECO.10:3 - Forces

Physical efficiency, price, demand and total use can refer to different activities and time scales. A threshold may answer a practical question while future output remains uncertain. Assess the cost and likely value of a broader demand investigation before commissioning it.

### ECO.10:4 - Solution

*How much of the resource would we have used without the improvement? What would it take to provide that same service now? Who can change what they use? Which total matters to the decision?*

#### ECO.10:4.1 - State the comparison

Identify the useful result and the resource, activities and period the decision concerns. Choose the unit by asking what two services counted as equal must both deliver. If the same number can conceal a different mix of jobs, quality or human completion work that changes the conclusion, keep the relevant types separate. To calculate total resource use from unit rates, apply each rate to the volume of its own type under that arrangement. Include consumption on unsuccessful attempts once, in those rates or separately. Even with no useful output, count the resources spent. Count a shared setup or run once when it serves several orders. A unit selected for billing can differ from the one needed to compare resource use ([§5.2](https://fpf.tools/ECO.10:5.2)).

For a cap, compare use over the regulated boundary and period with the allowed amount. An adequate reading or bound can finish the job. For the effect of an improvement, also establish how much service would be provided, with what quality and mix, in the comparable period without it. Account for cost, energy and emissions in their respective units. When the decision uses another unit, establish the conversion for this supply, boundary and period. If the conversion is uncertain, can you settle the question throughout its supported range?

For **rebound**, how much would the improved operation use to deliver the volume, mix and quality of service we would have supplied without the improvement? Apply the improved rates at that load. If that volume, mix or quality is infeasible with the improved operation, justify any hypothetical comparison separately. This gives [the intermediate total](https://fpf.tools/C.16.IR:4.4) `H`. Compare resource use without improvement `A` and after the response `B`. The fixed-output saving is `A − H`. Even with the same demand we might now fill orders we would have had to turn down. Demand and other responses add `B − H`, which can be negative. Subtracting the second difference from the first cancels `H` and gives the net saving `A − B` ([§5.1](https://fpf.tools/ECO.10:5.1)). [Revisit the comparison](https://fpf.tools/Library.Reference:1.1.9) when the mix changes. Include any new fixed burden in `H` and, if it persists, in `B`. Include equipment, infrastructure and transition in the totals they affect (PHY, MMP, OPS, MA, FIN).

#### ECO.10:4.2 - Follow the responses that can change the answer

Establish how the improvement affects feasible action. Users may buy more, producers may increase output, released funds may support other work, or a new activity may become practical. Identify constraints such as price, capacity, time, access rules or a resource cap. Use a demand estimate that fits the mechanism claimed.

Distinguish resource use in the focal activity from consequential use elsewhere. Add effects within the declared boundary, count each once and state which remain uncertain. Consider new modeling, causal inquiry or measurement when it could materially improve the finding, choice or intended use at an acceptable cost.

**What would have changed under the same outside conditions?** Pair the totals `A` and `B` for each possible set of outside conditions. Let use respond to each arrangement. For an explanation of the response, keep the matching `H` with each pair. For a required saving, subtract `B` from `A` within each pair. A lower bound that meets the requirement settles it. If a bound falls short, find whether a pair that violates the requirement is really possible. Independent extremes can combine conditions that cannot occur together. With only stipulated scenarios, report the conditional result. For a [causal claim](https://fpf.tools/C.28:4.3), justify the pairing and the response.

**What increase could the saving absorb?** If at least `S` units of the resource must be saved, the change in use due to the response, `B − H`, can be at most `A − H − S`. If the limit is negative, the fixed-output saving `A − H` falls short of `S`. Here `H` includes any new fixed burden. To reach the target, total resource use `B` must be below `H` by at least the size of that shortfall. To turn the limit into an offer, find the output and mix attainable within `A − S` in each set of outside conditions. Try the same offer under each set of conditions. At each commitment use the same action wherever the party committing has the same information. Where different parties decide, try their rules together (ECO.4 §4.3). Check that they can continue after each possible report, including no news, without breaking the limit ([§5.1](https://fpf.tools/ECO.10:5.1)).

For one unchanged service with resource use e per unit and output q, total use is e × q. Compare the improved total with total use in the counterfactual. Let q0 be counterfactual output and e0 and e1 the old and new unit resource requirements. If `e1` is positive and constant across the output range and no other terms enter the account, divide the available amount `q0 × e0` by `e1`. Total use is no greater than before exactly for `q ≤ q0 × e0/e1`, with equality at the upper limit. This gives a break-even output under the assumptions. Demand at that output is a separate question. With varying rates, fixed costs or whole batches, compare full totals at attainable outputs. An exact break-even output may be unavailable.

#### ECO.10:4.3 - Return the consequence to the actual purpose

For a comparison of total use, state whether use with the response is below, equal to or above use without the improvement. When the fixed-output saving is positive and well defined, divide the response-induced change by that saving if the requested result needs the fraction offset. A fraction above one indicates backfire under this account. If H is known but the saving is zero or negative, report B − H directly ([§5.1](https://fpf.tools/ECO.10:5.1)). Without H, A and B give the total change B − A. Different values of H leave that change intact while altering the part attributed to the response. Give any supported bounds on that part. Identify the accounting boundary, since including new equipment or transition can change both the saving and the percentage.

**Could a supplier earn a fee for savings without reducing use?** Suppose the contract pays for each unit by which measured use falls below an agreed baseline. Keep the resource, boundary and period fixed. For the effect of the change, how much would we have used without it under the same outside conditions (§4.2)? For payment, subtract measured use from the agreed baseline and count only a positive difference. To estimate the saving achieved, subtract actual use from what we would have used without the change. How closely does the reading establish that actual use? When payment is due, how much more or less do we credit than we saved? Start with the agreed baseline minus use without the change. Add any use the measurement missed or subtract any overstatement. An accurate reading leaves only the difference between the two starting figures. Use can fall below the baseline and still exceed what we would have used. Check the service promised too. Which requests went unserved? If the fee can change which work the supplier takes, [compare the supplier’s returns](https://fpf.tools/ECO.5:4.2) and follow the resulting choices back into both service and resource use.

**How much do we need to know about the fixed-output comparison?** Suppose the decision turns on whether the response offsets at most a fraction `r` of a fixed-output saving that is positive in every comparison. We need

`B − H ≤ r(A − H)`, or equivalently `B ≤ rA + (1 − r)H`.

At `r = 1`, compare the end totals alone. To rule out backfire in this sense we still need grounds for a positive fixed-output saving. To establish simply that total use did not rise, we need only `B ≤ A`.

For a tighter limit, `r < 1`, each extra unit in `H` raises the allowed total by `1 − r`. With `A` and `B` fixed, a lower bound on `H` therefore gives a sufficient test. For `r > 1`, a larger `H` makes the test harder, so use an upper bound instead. If the test fails, can the response actually exceed the limit for any admissible `H`? If the end totals also vary, apply the inequality to each combination still possible. When some pass and others fail, find which difference we could establish in time, or return the conditional answers. [Section 5.1](https://fpf.tools/ECO.10:5.1) shows how an estimate can settle the comparison.

Check a combined cap on the corresponding total. Where separate limits apply to each place or period, establish compliance with each. A common upper bound can suffice if valid throughout and low enough for every limit. To reallocate capacity, trace who is entitled to use it. For useful growth, compare the value and cost of the additional output. For a proposed policy, assess feasibility and effects on the parties concerned. A rebound estimate can inform those choices.

To offer the saving to another activity, trace what becomes usable by its recipient. For a cash saving, apply the terms that determine payments to the use under each alternative. Which payments actually fall? For a new assignment, find when enough of the resource could become free. Allow for other orders, the equipment needed and the rights to allocate it. Could the receiving job use it by its deadline ([§5.1](https://fpf.tools/ECO.10:5.1))?

**What could we promise now?** To find the change in [how much capacity we could commit in advance](https://fpf.tools/MA.2:4.2), determine what each arrangement can cover throughout the possible changes in use. Different circumstances may constrain the two offers. A saving over what we **would** have spent can leave the set of attainable commitments unchanged. To show that [an order has become possible](https://fpf.tools/MA.10:4.2.1), include what we **could** have done by rearranging the old work. If the offer itself affects use, return to §4.2.

**Where could the saving go?** Trace a cheaper operation to work we could now repeat, improve or undertake for the first time. Consider developing a better way to do the work, even if nobody has placed another order. For [each proposed combination](https://fpf.tools/STR.16:4.2), return to §4.2. A new offer can change the orders themselves. If we have already counted the work they lead to in the total after the response, count only what else we would need. Total hours can stay the same because we have already put the time released to another use.

Return the supported total-use finding, its assumptions and any material unknown. If the task asks for a choice or operating limit, compare the feasible responses and state which conditions matter to that result.

### ECO.10:5 - Archetypal Grounding

#### ECO.10:5.1 - Half the energy per unit

Apply [§4.1](https://fpf.tools/ECO.10:4.1). Suppose production without the improvement would be 100 equivalent units at 2 kWh each, using 200 kWh. The improved process uses 1 kWh per unit, so at the same output it would use 100 kWh and save 100 kWh. The first total is `A`, the second `H`.

At an induced output of 150 units, total use would be 150 kWh, a saving of 50 kWh against the 200 kWh counterfactual. The added demand would offset 50% of the 100 kWh fixed-output saving. At 220 units, total use would be 220 kWh, a net saving of −20 kWh and a 120% offset. That is backfire. At 200 units the old and new totals are equal. If the plant must save at least 50 kWh, the response may add at most 100 − 50 = 50 kWh ([§4.2](https://fpf.tools/ECO.10:4.2)). With no other load that allows up to 150 units. To promise the saving we need grounds that demand will stay within that limit or that the plant can and will limit output accordingly while honouring its other commitments.

Now suppose that without the improvement output would already have risen to 180 units. The comparison totals for 220 improved units are then 360 kWh without the improvement, 180 kWh with it at fixed output and 220 kWh with the response. The extra 40 kWh offsets about 22.2% of the 180 kWh fixed-output saving. An observed rise from last year’s 100 units to 220 would not by itself identify either the counterfactual or backfire.

Return to the case with 100 units of output without the improvement. Include 150 kWh for new equipment and transition in the same period. These costs arise at any output with the improvement and are absent without it. If output with the improvement reaches 150 units, the three totals are 200, 250 and 300 kWh. Fixed-output saving is 200 − 250 = −50 kWh. The response adds 300 − 250 = 50 kWh and total use rises by 100 kWh. The process still saves operating energy per unit. On the broader account there is no positive fixed-output saving from which to calculate a fraction offset. See [§4.3](https://fpf.tools/ECO.10:4.3).

**Which changes can we compare?** Apply [§4.2](https://fpf.tools/ECO.10:4.2). Suppose outside temperature can be mild or cold and the improvement cannot change it. Allow users of each arrangement to change the volume and mix of services they take. In mild weather, use without and with the improvement is 200 and 170 kWh. In cold weather it is 300 and 270. The saving is 30 in either weather condition. Comparing 200 in mild weather with 270 in cold weather would give the wrong sign for the effect at the same temperature. To save at least 20 kWh the plant can use at most 180 kWh in mild weather and 280 in cold weather. It meets the saving in either. If a new job would add the same load in either weather and leave other uses unchanged, the saving requirement alone leaves room for at most another 10 kWh before the weather is known. Who could commit that amount?

**What did the saving release?** Back at 150 units and counting only operating energy, a fixed electricity payment could stay due despite a saving of 50 kWh against the expected use without the change. A plant-wide cap on emissions is met if a justified upper bound for emissions per kWh times 150 kWh fits the cap and this is the plant’s only source. A cap per shift needs the corresponding shift totals or bounds. To offer a machine shift to someone else, check the machine time actually freed, other orders, availability of the equipment needed and who can reassign the shift ([§4.3](https://fpf.tools/ECO.10:4.3)).

**How well must we know the intermediate total?** Hold the estimates of 200 kWh without the improvement and 150 with the response, but drop the assumption of a constant unit rate. Suppose the saving at the original volume is positive. Has the response used up at most half of it? By [§4.3](https://fpf.tools/ECO.10:4.3) we need `150 ≤ 100 + H/2`. A lower bound of 100 kWh on `H` suffices. If instead the evidence also allows 80 kWh at the original output, the response could have used 70 of a 120 kWh saving. That exceeds half. The net saving stays at 50 kWh either way.

#### ECO.10:5.2 - An AI task becomes cheaper

Suppose a firm lowers the cost per accepted analysis and considers additional analyses. Establish which output is comparable, including acceptance and any required human revision or quality. Compare costs and resource use per accepted result, feasible volumes and the value to the work that receives them. Take one accepted analysis back through all the drafts, retries and human corrections it took. Include the effort spent on attempts that produced no accepted result when calculating the cost of the full service. Token count alone need not represent an accepted analysis. Use [§4.1](https://fpf.tools/ECO.10:4.1) to choose the unit.

If unit cost falls, the same expenditure may buy more useful analyses. Spending the full budget, using more electricity and using more hardware are separate consequences. Establish each from the corresponding resource account.

### ECO.10:6 - Bias-Annotation

A dramatic paradox can replace a causal account. Engineering optimism can assume fixed demand without saying so; pessimism can assume unlimited expansion. Preserve both the technical gain and the conditions of its economic response.

### ECO.10:7 - Conformance Checklist

Which result is needed: compliance with a cap, the change attributable to an improvement, the share of technical saving offset, or a resource someone can now use? For a cap compare measured or bounded use with the limit. For attribution use a supported comparison without the change. For the share offset, check the fixed-output saving and the response on the same resource account. For reassignment, establish what the recipient can command in time. Keep any conclusion that holds throughout the remaining uncertainty.

### ECO.10:8 - Common Anti-Patterns and How to Avoid Them

- **A unit saving is reported as a total saving.** Carry it through the relevant volume and other induced uses.
- **Every subsequent increase is called rebound.** Compare with what would have happened without the change.
- **Backfire is assumed for every efficiency gain.** Find the attainable response and its constraints.
- **A carbon, energy or cost figure changes meaning mid-calculation.** Keep each total and its conversion grounds separate.

### ECO.10:9 - Consequences

A comparison can preserve the engineering gain while showing the demand response and total resource consequence. A break-even threshold may settle a question about a bounded trial or operating limit. Report broader effects conditionally when the evidence does not support a precise rate.

### ECO.10:10 - Architectural Rationale

Physical input per useful result supplies one term in the economic account. The improvement can change feasible uses and actual demand, while other causes can change demand independently. Distinguish those effects to interpret total use for the receiving purpose.

### ECO.10:11 - SoTA-Echoing

[Brockway and colleagues (2021)](https://eprints.whiterose.ac.uk/id/eprint/171952/) compare evidence and models for economy-wide energy rebound. Their estimates depend on the scope and assumptions of the studies. The [FAccT 2025 analysis of AI rebound](https://facctconference.org/static/docs/facct2025-206archivalpdfs/facct2025-final37-acmpaginated.pdf) identifies possible AI demand responses and limits on attributing changes to efficiency.

Use the mechanism and boundary analysis at the level of detail the question requires. A fixed-output engineering calculation can suffice for a fixed-output question. Use a broader economic model when additional responses matter to the resulting finding or decision and the assumptions fit. Reassess the affected result when performance, demand, access, prices or the resource boundary changes. The comparison with a limit on the share offset in §4.3 follows from using the same intermediate total in both differences. It needs grounds for that total or adequate bounds on it where it affects the decision.

### ECO.10:12 - Relations

Use ECO.2 for price responses, ECO.3 for newly attainable exchanges and ECO.7 or ECO.9 for a selected shared-resource or rule question. Use PHY or MMP for models, OPS for flow and capacity, and MA or FIN for financial and cost comparisons. Use FPF choice or portfolio Methods if the receiving task requires a choice among alternatives. ECO.10 supplies the demand-response contribution to that comparison.

### ECO.10:End
