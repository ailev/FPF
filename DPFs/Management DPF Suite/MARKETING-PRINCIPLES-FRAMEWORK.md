# Marketing Principles Framework

**DocID:** `MKT` within **FPF Library**.

Understand a customer's situation, develop an offer that can be delivered, and change commercial work in light of the result.

Original framework content © Anatoly Levenchuk, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Third-party material retains its own terms.

# Table of Contents

Search by the working question or required result. Use the MKT identifier to cite a pattern and its position to find it in this edition. Follow a dependency when its contribution is needed.

## Public units

| Unit | Reader use |
| :--- | :--- |
| [Marketing Principles Framework Readme](#marketing-principles-framework-readme) | Enter through an ordinary question or a connected practical use. |
| [Marketing Principles Framework Architectural Reference](#marketing-principles-framework-architectural-reference) | Understand the shared problem, method connections, whole conditions and limits. |
| [MKT.Reference:1](#mktreference1---problem-frame---useful-offers-in-actual-customer-situations) | Problem frame - Useful offers in actual customer situations |
| [MKT.Reference:2](#mktreference2---problem-and-forces---connect-usefulness-choice-and-provision) | Problem and forces - Connect usefulness, choice and provision |
| [MKT.Reference:3](#mktreference3---solution---enter-through-the-result-that-is-missing) | Solution - Enter through the result that is missing |
| [MKT.Reference:4](#mktreference4---composition-and-performance---preserve-the-conditions-of-the-whole) | Composition and performance - Preserve the conditions of the whole |
| [MKT.Reference:5](#mktreference5---recognition-and-assurance---know-what-the-evidence-establishes) | Recognition and assurance - Know what the evidence establishes |
| [MKT.Reference:6](#mktreference6---bias-annotation---recover-whose-result-and-whose-burden) | Bias-Annotation - Recover whose result and whose burden |
| [MKT.Reference:7](#mktreference7---conformance-and-common-failures---follow-the-intended-use) | Conformance and common failures - Follow the intended use |
| [MKT.Reference:8](#mktreference8---consequences---what-changes-in-practice) | Consequences - What changes in practice? |
| [MKT.Reference:9](#mktreference9---architectural-rationale---a-repertoire-with-connected-results) | Architectural Rationale - A repertoire with connected results |
| [MKT.Reference:10](#mktreference10---sota-echoing---preserve-distinct-answers-to-distinct-questions) | SoTA-Echoing - Preserve distinct answers to distinct questions |
| [MKT.Reference:11](#mktreference11---relations---obtain-the-contribution-the-receiving-decision-needs) | Relations - Obtain the contribution the receiving decision needs |
| [MKT.Reference:12](#mktreference12---edition-and-use) | Edition and use |
| [MKT.Reference:13](#mktreference13---direct-framework-returns) | Direct framework returns |
| [MKT.Reference:14](#mktreference14---refresh-the-affected-use) | Refresh the affected use |
| [MKT.Sources:1](#mktsources1---citation-and-reuse) | Citation and reuse |
| [MKT.Application - Cross-pattern applications](#cross-pattern-applications) | Construct services, B2B programmes and learning/community arrangements through consequential choices. |
| [Marketing Principles Framework Sources and Edition Notes](#marketing-principles-framework-sources-and-edition-notes) | Return to the relied-on contributions and revise an affected use. |

**Marketing pattern language**

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| 1 | [MKT.1 - Qualify a Market Problem and Differences between Customers](#mkt1---qualify-a-market-problem-and-differences-between-customers) | Stable | customer problem, roles, circumstances, segmentation; Which differences change the offer? | MKT.12; C.40.PC; ECO.3 where relevant |
| 2 | [MKT.2 - Construct and Test an Offer and Its Positioning](#mkt2---construct-and-test-an-offer-and-its-positioning) | Stable | offer, positioning, alternatives, useful contribution; What can we promise and how is it different? | MKT.1/6/9/11/12; engineering when needed |
| 3 | [MKT.3 - Reach a Suitable Audience and Obtain a Meaningful Response](#mkt3---reach-a-suitable-audience-and-obtain-a-meaningful-response) | Stable | audience, communication, invitation, response; Who can use this and what response matters? | MKT.1/2/4/12; HCD.6.1 when a learner cannot yet discern a needed distinction |
| 4 | [MKT.4 - Make Choice and Acquisition Meaningful and Feasible](#mkt4---make-choice-and-acquisition-meaningful-and-feasible) | Stable | choice, purchase, refusal, terms, transition; Can the customer understand and carry out the next action? | MKT.2/6/9/11 |
| 5 | [MKT.5 - Develop and Align a Customer Experience Concept](#mkt5---develop-and-align-a-customer-experience-concept) | Stable | experience concept, actual experience, design; How should the experience connect to real work? | MKT.2/6/8/11/12 |
| 6 | [MKT.6 - Jointly Shape a Useful Result and Help Achieve It](#mkt6---jointly-shape-a-useful-result-and-help-achieve-it) | Stable | customer success, useful result, goal formation, help; What result matters and what helps obtain it? | C.40.PC, C.40.DC, SYSE, OPS where needed; MKT.1/2/4/12 |
| 7 | [MKT.7 - Continue, Restore or End a Customer Relationship](#mkt7---continue-restore-or-end-a-customer-relationship) | Stable | renewal, restoration, ending, obligations; Should this relationship continue and on what terms? | MKT.6/10/11; OPS.6; MA.8; ECO.8 |
| 8 | [MKT.8 - Construct a Journey Map for a Specific Decision](#mkt8---construct-a-journey-map-for-a-specific-decision) | Stable | journey map, history, possible route, decision; Which connections in customer activity matter? | MKT.1/5/6/12; MKT.9/11 for change |
| 9 | [MKT.9 - Select an Offer or Help for a Particular Customer](#mkt9---select-an-offer-or-help-for-a-particular-customer) | Stable | suitable variant, personalised service, configuration; Is there a fitting offer or must one be constructed? | MKT.1/2/6; SYSE.8; C.32.MWA.PP; MKT.4/11 |
| 10 | [MKT.10 - Evaluate the Contribution and Cost of a Marketing Intervention](#mkt10---evaluate-the-contribution-and-cost-of-a-marketing-intervention) | Stable | intervention, effect, uncertainty, cost; What was paid during the campaign? What additional cost or effect is attributable to it? Should it be repeated? | MKT.5/6/12; C.28.CM; MMP.15; MA.8 |
| 11 | [MKT.11 - Align Promises, Partners and Execution](#mkt11---align-promises-partners-and-execution) | Stable | promise, distribution, intermediaries, provision, assignments, feedback; Who will actually make the offering obtainable and supply the promised work? | MKT.2/5/6; SYSE.8; ECO.3/5; OCE.6/11; OPS.6; C.32.MWA.PP |
| 12 | [MKT.12 - Investigate a Customer or Market Question for a Decision](#mkt12---investigate-a-customer-or-market-question-for-a-decision) | Stable | research, customer inquiry, JTBD, evidence, useful stop; What must we learn to make the decision or support the claim? | RMP.1; MKT.1/2/4 as receiving uses |
| 13 | [MKT.13 - Test Commercial Model Repeatability and Deployment Limits](#mkt13---test-commercial-model-repeatability-and-deployment-limits) | Stable | repeatability, search, deployment, capacity, cash; Can ordinary work sustain the proposed scale? | MKT.1/2/10/12; STR.8; MA.8; OCE.11 |
| 14 | [MKT.14 - Develop and Change a Programme for Selected Customer Organisations](#mkt14---develop-and-change-a-programme-for-selected-customer-organisations) | Stable | B2B, accounts, opportunities, programme, common preparation; Which whole customer programme can we support? | MKT.1/2/3/4/6/7/9/10/11/12/13 as needed; STR.8; MA.8 |

# Marketing Principles Framework Readme

## Practical entries

Bring your working question. If none of these examples fits, search the Table of Contents or enter a pattern directly. Each body explains its situation, construction, limits, worked cases and source returns. If you need assistance, ask for the work your decision requires. A service may compare supported offers or complete a purchase under terms the buyer has delegated. A customer whose choice is still open may instead need an explanation in the language of their work.

### MKT-ENTRY-QUESTION - Find out enough to make the next decision

- **Situation:** A team disagrees about why customers decline an offer, and another round of interviews has been proposed.
- **Question:** What do customers’ attempts reveal, which alternatives are worth comparing, and what answer could change our choice or what we can tell customers about the result?
- **First useful result or blocker:** An observed or reported difficulty and alternatives worth comparing, a focused inquiry into a decision or claim, or an existing answer that settles the question.
- **Start with:** [MKT.12](#mkt12---investigate-a-customer-or-market-question-for-a-decision); use MKT.1 when relevant customer differences remain unclear.
- **Stop or return:** Stop when the available answer suffices for the decision or claim. Return a missing permission, unavailable service or disputed objective to its owner.

### MKT-ENTRY-CHOICE - Make one customer's next choice workable

- **Situation:** A customer understands a suitable offer but cannot tell what accepting it requires.
- **Question:** Can this customer make an informed choice and carry out the agreed next action?
- **First useful result or blocker:** An understandable, feasible choice with its terms, preparation, help and next step, or the condition preventing it.
- **Start with:** [MKT.4](#mkt4---make-choice-and-acquisition-meaningful-and-feasible); use MKT.9 if suitability of the variant is still unsettled. For work spanning several people and encounters, follow [the account application](#mktapplication4---app-mkt-account---carry-a-customers-changing-question-from-first-contact-into-useful-work).
- **Stop or return:** A justified refusal or deferral can finish the choice. Return an unavailable contribution to MKT.11 before inviting reliance on it.

### MKT-ENTRY-MEDIA - Keep the promise intact when an intermediary changes it

- **Situation:** A placement combines or generates material, offers incomplete reporting, or cannot be stopped at the level the offer needs.
- **Question:** Can the permitted expressions and controls preserve this offer and its receiving work?
- **First useful result or blocker:** A supported placement and response arrangement, or the missing control, information or provision that prevents reliance on the proposed arrangement.
- **Start with:** [The intermediary application](#mktapplication2---app-mkt-media---keep-a-supportable-offer-through-a-changing-intermediary), using MKT.3 and MKT.11.
- **Stop or return:** Revise the affected family, route or promise when its conditions fail; preserve existing customer obligations.

### MKT-ENTRY-DISTRIBUTION - Make the offering obtainable through workable exchanges

- **Situation:** People can discover a suitable offering but cannot obtain it where, when or on the conditions they need; an intermediary is proposed or its contribution has changed.
- **Question:** How can customers obtain and use the offering and get help where and when they need it? Does the brief call for a route design, a comparison or a service ready to offer?
- **First useful result or blocker:** A design showing how a customer could acquire and use the offering and obtain help under stated conditions. For an offer ready to make, establish which contributions are in force. Identify any condition that prevents the requested conclusion.
- **Start with:** [MKT.11:4.2.1](#mkt11421---construct-a-distribution-arrangement-when-the-route-is-unsettled), using SYSE.8 and ECO.3/5; return its conditions to MKT.2/3/4 and use MKT.13 for ordinary repetition.
- **Stop or return:** One workable design can answer a design brief. Compare the relevant routes when a choice is required. Reuse a settled route while its conditions hold and address existing obligations when a contribution changes.

### MKT-ENTRY-PROGRAMME - Share preparation while keeping promises feasible

- **Situation:** Several organisations could use related services, but shared preparation competes with local exceptions and existing work.
- **Question:** For these related services, which programme can the team support for the intended result and period?
- **First useful result or blocker:** A programme that delivers the promised results, or the condition that prevents it. Derive which work can be shared, which must be supplied separately and what the customer needs from their combination.
- **Start with:** [MKT.14](#mkt14---develop-and-change-a-programme-for-selected-customer-organisations), using MKT.1/12, MKT.2/6, MKT.11 and MKT.13 where their results are missing; follow [the B2B application](#mktapplication3---app-mkt-organisations---turn-a-programme-comparison-into-actual-customer-work).
- **Stop or return:** Reassess the affected opportunity when a condition fails. Honour or renegotiate outstanding commitments. Recompare the programme when the changed opportunity alters common preparation or scarce support.

### MKT-ENTRY-LEARNING - Offer learning while preserving the learner's purpose

- **Situation:** A learning provider, an employer and a voluntary community can help the same person, but seek different results.
- **Question:** What can each party responsibly offer and expect from this arrangement?
- **First useful result or blocker:** Distinct learning, participation and commercial arrangements with usable connections, or a conflict requiring changed terms or separate activity.
- **Start with:** [The learning and community application](#mktapplication5---app-mkt-learning---connect-a-learning-offer-with-personal-development-and-voluntary-exchange), MKT.6/2/4, HCD.28/2 and the selected Community Management methods.
- **Stop or return:** A purchase does not establish learning. Revisit the affected promise when help, personal participation, community terms or whole provider capacity changes.

## How to use the language

Use a body when its practical problem is present. MKT.12 can end an inquiry without a new campaign; MKT.4 can support a single choice without a customer programme. Read the Architectural Reference when deciding how several contributions fit. The applications develop five connected uses and return to the separate suppliers of engineering, organisation, operations, learning and community work.

The patterns describe ways of working. A proposed arrangement may still need performers, tools, access, time or a receiving decision before the work can take place. A capable service may investigate demand with authorized sources, recommend a supported variant or transact within its delegated terms. Where responsibility for a choice matters, distinguish who set the terms, who selected the offer and who completed the transaction. For any permission, commitment or human contribution the work depends on, establish what its holder has already granted, agreed or supplied. Obtain what is still needed from the responsible party.

# Marketing Principles Framework Architectural Reference

## MKT.Reference:1 - Problem frame - Useful offers in actual customer situations

Marketing examines and changes the relations through which customers discover, choose, obtain and use offerings, and through which providers learn what to offer and how to sustain that provision. A useful contribution connects a customer's circumstances, a provider's capabilities, a meaningful choice and actual provision. Marketing knowledge concerns these relations and their conditions; marketing practice investigates them and constructs, performs and revises ways of working with them.

This language develops that account through customer and market inquiry, offers and positioning, communication and advertising arrangements, acquisition, experience, relationships, commercial distribution and repeatable customer work. A founder, service team, learning provider or business-to-business programme owner can enter with one bounded problem. The reader can investigate the domain, work with customers and obtain engineering, operating or economic contributions when needed. The language does not supply every specialised method of brand strategy, price research, media buying, logistics or public policy. It explains how their required contributions enter the customer work and when a result must return to its responsible practice.

Use the language when misunderstanding a customer's work, overextending evidence, disconnecting a promise from provision or confusing one kind of result with another could change the next decision. A known suitable offer with a workable ordinary purchase may need only its existing operating method. A personal learning problem, a community mandate, an engineering design or a liquidity decision keeps its own professional owner even when commercial work depends on it.

### MKT.Reference:1.1 - Form the objects from the work

Begin with the result the recipient wants to obtain or judge. An episode of actual use can reveal what matters to one customer. A question about an offer available to a whole class may instead start from the terms of provision and the situations those terms cover. Recover what the activity involves, what makes the result useful, what currently happens, what alternatives are available and which conditions matter. A requested product feature is one possible means. A difficulty completing that work can survive its delivery. MKT.12 investigates the consequential question; MKT.1 constructs the customer problem and the differences between situations that would change a decision. When a customer speaks for an organisation, follow the use that matters to this decision. The purchasing unit may choose an offer, operators may use it in several departments, and the departments may need a result they can obtain only together. Identify who must do which work. Expand the account to their joint activity if keeping each department’s reported result fixed can still change the usefulness of the whole. For a decision about a single authorised purchase, the applicable terms can already suffice.

Those who use an offering, choose it, pay for it, permit a purchase or access, maintain it or bear its consequences can be different participants. Their roles depend on the activity. A team member can use a service while an employer pays. A retailer can buy goods upstream and sell them downstream. When “the customer” could mean more than one participant, identify who holds the relevant role here and what authority, capability or time their work requires.

Form a customer group from differences relevant to the intended decision. For an offer decision, ask whether one proposal remains suitable across the included situations under the stated conditions; a relevant difference can require separate treatment. If a difference between members could change the decision, find out whether it occurs or whether the conditions of membership already settle it. A claim about how many potential customers satisfy the conditions also needs grounds for their number. A market account then relates such customer situations to available alternatives, providers, access conditions and exchanges over a stated place and period. A list of contacts, an advertising audience and the participants who can both choose and obtain the contribution may cover different populations.

Construct an offer by connecting the intended result to a contribution a provider can supply, the recipient's required work, consideration, conditions and continuation. MKT.2 obtains these parts and tests their uncertain connections. An opportunity exists for the present work when a particular situation could support a worthwhile continuation; interest alone does not qualify its conditions. A customer programme becomes useful when several such continuations share consequential preparation or resources. MKT.14 constructs that larger arrangement without erasing their separate decisions and obligations.

These distinctions allow the same statement to be tested at the right object. “They want it” may report expressed interest; “they can buy it” requires a possible choice and acquisition; “it is available” requires provision under the relevant conditions; “it helps” concerns use and benefit. Retain the differences that can change what to investigate, offer, promise or perform.

### MKT.Reference:1.2 - Connect the functions without prescribing departments or a funnel

Work backwards from useful use to the contributions it requires, and forwards from each proposed contribution to its receiving activity. A person may need to discover an unfamiliar alternative, compare it, obtain permission, acquire access, prepare for use and receive help. Another person may already know what to buy. The first situation can need several kinds of work; the second can need only a functioning ordinary purchase. Use the contributions that the customer’s situation requires.

Marketing contributes the investigation and construction that connects these activities: which situation to serve, what useful difference to offer, how intended recipients can encounter and judge it, and what arrangements make it obtainable and sustainable. In an advertising arrangement, a sponsor obtains a medium's contribution to presenting a message. The media work determines available contexts, expressions, placement controls and observations. MKT.3 and the intermediary application connect that contribution to the supported offer and the work receiving a response. Exposure supplies an occasion for attention; it does not supply the customer's decision.

Sales work helps a particular customer compare, decide and complete an acquisition on usable terms. MKT.4 distinguishes interpretation, suitability, authority, concern and transition because each can require a different response. In a major account, choosing criteria, negotiating a package and enabling implementation are consequential constructions. In an ordinary repeat purchase, those questions may already be settled. A commercial agreement can establish obligations while leaving the work, access or capability needed to fulfil them absent.

Distribution makes the offering obtainable where, when and on the conditions that the intended use requires. It can include selecting intermediaries, locating availability, allocating selling and support work, arranging transfer or access, and connecting orders, payment, information, returns and recovery. Physical delivery is one possible contribution. A digital service also needs an effective route to authorised access and support. MKT.11 connects these commercial requirements to a proposed or operating provider arrangement. MKT.2 and MKT.4 use the terms whose supply has been established for the offer.

Say what a channel carries or makes possible. The route by which somebody encounters a claim can differ from the route through which they buy and receive the contribution. One platform can provide both; one retailer can advertise, sell, hold stock and support use. Establish which functions the intermediary performs. The provider and a merchant intermediary have one exchange; the intermediary and its customer can have another. Each exchange needs its own offer, feasible performance and grounds for interpreting observations.

These functions need not become separate departments, firms or levels of a system. One agent can perform several functions. Several providers can also share a function. Decide that arrangement from the required results, authority, capability, timing and conflicts in the work. Marketing also depends on engineering, economics, operations, learning and community practice. Their contributions retain their own objects and conditions; commercial importance does not turn their Methods into sales techniques.

### MKT.Reference:1.3 - Ground knowledge and change ways of working

A useful account explains what is known, how it was obtained and what decision or claim it can support. A customer's account can reveal a purpose, interpretation or reported difficulty. Observation can establish that an activity or event occurred. A provider can answer for a capability or commitment within its authority. Calculation can expose consequences under stated assumptions. A causal conclusion needs evidence and assumptions that distinguish the intervention's contribution from competing explanations. Use MKT.12 for a customer or market question that calls for inquiry. An existing dated record may answer what was paid. Use MKT.10 to assess an attributed effect or additional cost, combining them when the question requires both.

A reusable method needs more than a successful instance. Explain the relation that made the result possible and the conditions on which it depended. For example, local availability helps an urgent replenishment need only if the right item is present, can be identified and can be obtained in time. More exposure cannot supply missing stock. An assisted trial can support meaningful choice only if the promised assistance and required customer participation are available. Its purchase count leaves later competence and benefit open. When a customer goes on to help someone else, start with that person’s purpose. An introduction might suffice, or the newcomer may need help judging suitability or using the product. [CB.5:4.3](COMMUNITY-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#cb543---choose-the-work-and-its-acceptance-conditions) helps arrange the contribution. A completed introduction can fulfil the first undertaking. An introduction can give a newcomer access to a service before they use it. Establish the change in access if that is the question. For a gain in the newcomer’s own ability, compare what they could do before and after under the relevant support. To credit the help with that gain, establish its contribution to the difference.

Develop alternatives from what the situation leaves unresolved. MKT.6 can help construct a useful result; MKT.2 compares proposed contributions and positioning; MKT.9 obtains or constructs a fitting variant; MKT.11 connects the contributions needed for a workable route and establishes joint provision for an operating service. Use existing adequate results directly. Where no supported arrangement exists, engineering constructs alternatives with the receiving use and provider conditions together. Economic reasoning compares exchanges and consequential terms; the relevant authority establishes permissions. For a comparison, judge the complete routes by the result and burden the recipient specified. Before offering a route to customers, establish the decisions and work that make it effective.

Practice returns evidence to the account. A failed acquisition may expose an inaccessible payment route rather than an unattractive offer. A successful sale followed by unused access can expose missing preparation, a changed purpose or an unsuitable contribution. Investigate the difference before generalising. It may require a local remedy, a changed method, a revised customer group or a narrower claim about where the method works. Repeated use and maintained counterexamples improve the reusable account; repeating the same procedure does not establish its generality.

The purpose of an intervention also remains open to judgement. Provider return, customer benefit, voluntary participation, learning and effects on others are distinct concerns. Evidence that a technique increases purchase cannot decide whether its burden, disclosure, permission or treatment of refusal is acceptable. The ethical distinctions in §6 constrain the alternatives throughout this work.

### MKT.Reference:1.4 - Return the whole account to different situations

Consider a few changes that require different continuations. A known consumable needed today makes verified availability and a workable purchase decisive. If the local seller loses stock, MKT.11's changed supply answer returns to MKT.2's promise and MKT.3's invitation; buying more attention cannot preserve “available today”. A complex service with several decision makers can instead require MKT.4's comparison and negotiation, followed by actual assignments and access. When permission is missing, another explanation of the already understood benefit supplies no substitute.

A platform that changes which parts of a message it can omit changes the advertising arrangement. The intermediary application returns to the family of possible meanings and actual controls before choosing a route. A learning offer raises another relation: the buyer's agreement, the learner's participation and acquired capability are different results. The learning application obtains HCD and community contributions where needed and allows an informed refusal or a separate personal route.

Success in a few supported cases can leave ordinary repetition unresolved. MKT.13 asks what acquisition, provision, benefit and economics depend on, including exceptional help. MKT.14 may make common preparation worthwhile, but a new organisation's access restriction or a competing specialist obligation can defeat the larger programme. Return that fact to the whole comparison and revise the affected promises.

## MKT.Reference:2 - Problem and forces - Connect usefulness, choice and provision

A company can attract attention without helping a customer act. It can deliver a requested feature without improving the result that matters to that customer. It can also construct a useful offer that its own organisation cannot sustain. Each local success leaves a different unresolved question. Treating them all as a conversion problem invites more persuasion where changed provision or an agreed refusal is needed.

Several forces shape the answer. Customers differ in their work, circumstances, authority and available help, while preparation is costly and some of it can be shared. A clear promise aids choice but can create reliance before provision is established. A timely decision needs a bounded inquiry, while a causal or population claim may require more evidence than that decision does. Current service, new exploration and learning often compete for the same people. A common programme must respect those simultaneous demands as well as its total cost.

The language keeps these differences usable. It supports an adequate small answer, construction when no suitable option exists, and a larger programme when several interdependent opportunities warrant it. Customer usefulness, learning, voluntary participation, provider solvency and commercial return require distinct questions and evidence.

## MKT.Reference:3 - Solution - Enter through the result that is missing

Start by naming the decision and what its recipient needs to act or to support a claim. Recover relevant facts and existing results before commissioning more work.

| Missing contribution | Construction and usable return | Receiving use and consequential return |
| --- | --- | --- |
| A qualified customer or market answer | MKT.12 helps select inquiry for the decision or claim; MKT.1 distinguishes the problem, roles and circumstances. | The recipient can use the answer within its scope, for example in MKT.2, MKT.4 or MKT.14. Uncertainty about a different population remains open. |
| An offer worth choosing | MKT.6 helps shape the useful result; MKT.2 constructs and tests an offer and its positioning. | MKT.3 can invite a meaningful response and MKT.4 can support choice. Missing provision returns to MKT.9/11 and its engineering owner. |
| A connection between intended experience and actual activity | MKT.5 develops an experience concept; MKT.8 constructs a map for a specific decision. | MKT.11 establishes who can provide the change in real work. MKT.12 helps investigate the explanation of an observed connection when it matters to what the recipient can do or conclude. |
| A fitting variant and supported continuation | MKT.9 compares options for a customer; MKT.11 aligns promises and contributions. | MKT.4 receives feasible terms and transition; MKT.6 supports useful use; MKT.7 handles continuation, restoration or ending. |
| Design or operate a route through an intermediary | MKT.11 constructs the commercial connections with SYSE.8 and ECO.3/5: distinct exchanges, available provision, selling authority, support and consequential information. | A design identifies the applicable terms and remaining arrangements. MKT.2/3/4 use the conditions actually in force for a customer-facing promise, encounter and acquisition route. MKT.13 distinguishes intermediary orders, final acquisition and use when judging repetition. |
| An answer about an intervention or a proposed expansion | For a dated payment, a record covering the period and parties may suffice. MKT.10 assesses an attributed effect or additional cost against a specified alternative. MKT.13 examines whether ordinary provision can repeat at the proposed scale. | A recipient can report the supported conclusion about a completed campaign. A deployment decision also needs evidence about the proposed scale, available capacity and dated financial conditions. |
| Work involving selected customer organisations | MKT.14 identifies results each party can accept on its own or only jointly, and constructs provision with the necessary common and local work. | Identify what each participant can receive and what remains to be secured. The programme owner can compare complete arrangements and identify what a change would reopen. |

These connections are conditional. MKT.6 need not invent a new goal when the customer's useful result is already clear. MKT.12 can obtain an existing answer instead of launching a study. A customer journey map is useful when relationships across activities matter to a decision; it is unnecessary paperwork for an already understood local action. A commercial programme is worthwhile when its common preparation and coordination change what the whole team can achieve.

When a contribution is absent, ask for the result the work needs. “Can an appropriately prepared worker and accessible room support this service at that time?” can return a feasible arrangement or the condition that prevents it. Keep a conditional offer conditional until its consequential contributions are supplied.

## MKT.Reference:4 - Composition and performance - Preserve the conditions of the whole

Some connections use an earlier result: qualification informs an offer, and evidence from a performed trial informs a later choice. Others are simultaneous. During a customer meeting, a facilitator may be eliciting a useful result, helping the person understand an offer and performing part of a larger programme. The same worker may also be responsible for an existing service. Those descriptions identify different contributions and constraints of the work occurring then. Account for the shared worker’s time against the whole programme.

For a proposed combination, name one intended result, the included opportunities, the period and the permitted conditions. Identify the preparation, capability, assignments, access, performance, support, coordination, updating and exception handling that the result would require, retaining any unresolved supply conditions. Count common work once across the cases that share it and local work for each case that needs it. Preserve different resource kinds and time windows. Compare complete ways of producing a comparable result, including a smaller or later programme where the original promise cannot be supported. If implementation is selected, obtain the effective arrangements needed before dependent work begins.

An offer gives customers particular choices. It can promise one delivery on a known order, service to whichever customer presents a single entitlement, or service to every customer who can independently call on it. Establish what customers can choose, which combinations of their choices are allowed, and what those allocating the work will know before they must commit. One shared session can serve several requests if it meets each undertaking. Separate sessions compete for the same person's time. Use a schedule for known orders or a rule that can meet the permitted calls in time. An unresolved commitment can change the terms of the offer before it is published.

Apply this whole-combination condition to the applications below. An apparently cheaper message can increase the number of unsupported responses. A common demonstration can save preparation while increasing coordination. An AI-generated explanation can reduce drafting time while leaving a subject judgement, an individual learning action or a timely human check unsupplied. Inspect those differences before replacing one constituent in a larger arrangement. [FPF C.32.MWA.PP](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c32mwapp---construct-and-compare-method-performance-and-provision-arrangements) develops the method and performance comparisons; engineering, organisation and operations supply the actual arrangements.

[MKT.13](#mkt13---test-commercial-model-repeatability-and-deployment-limits)’s four-trial calculation and [MKT.14](#mkt14---develop-and-change-a-programme-for-selected-customer-organisations)’s programme comparison concern different constructed situations. The latter serves four opportunities involving three organisations. A department can form part of an organisation. An opportunity relates participants to work they may undertake together. To establish the composition of the programme, identify the results the customers can accept separately or only together and the work the provider must arrange to supply them.

## MKT.Reference:5 - Recognition and assurance - Know what the evidence establishes

Recognising a situation selects a potentially useful method. Establishing its result requires the appropriate work and evidence. A stated difficulty may justify a clarifying conversation without establishing its prevalence. A feasible prototype can justify a bounded trial without establishing willingness to buy. A paid trial can demonstrate an acquisition without establishing sustained benefit or ordinary repeatability.

Give each consequential conclusion its object, source, conditions and limit. A customer's account, an observed action, a provider commitment, a calculation and a causal estimate answer different questions. MKT.12 helps determine what inquiry a decision or claim needs. MKT.10 uses causal modelling and identification for an effect claim. Dated payment records can establish how much was paid. For an additional cost, compare the campaign with a specified alternative over the same period. When an economic conclusion relies on an estimated effect, carry its uncertainty into the comparison. MKT.13 asks whether the ordinary arrangement can repeat and sustain the work at a named scale. None of these results supplies a missing permission or allocation.

For a learning offer, human performance under stated help conditions belongs to HCD; satisfaction and purchase are different observations. For community work, attendance can describe reach while leaving useful exchange and the burden of organising unresolved. The constructed applications show how to reason about these distinctions. They are neither observed success cases nor evidence of the effectiveness of the framework as a whole.

## MKT.Reference:6 - Bias-Annotation - Recover whose result and whose burden

The paying organisation, buyer, user, learner, referrer, organiser and provider can have different purposes and authority. Ask whose result is being described and whose account is absent. A manager can fund a programme without determining what a worker personally wants to learn; a community host can invite discussion without promising its participants as sales prospects.

People who declined, could not gain access, needed unusual help or left early may reveal conditions that successful participants conceal. Include their relevant circumstances when the receiving question requires them. Avoid extrapolating from the customers easiest to contact or serve. An average can hide both an unserved group and a scarce contribution that makes the average possible.

Establish what evidence can be accessed and shared for the intended use. Reuse a result only for the permitted purpose and adequate population. Obtain an appropriate anonymised example or customer-local continuation when sharing identifiable material is unavailable. Resolve any missing permission with its holder.

## MKT.Reference:7 - Conformance and common failures - Follow the intended use

Before relying on the account, trace the proposed or observed work from the customer’s situation to the decision. For a current order, a valid agreement or a record of the relevant act may already settle the question. For an offer to a class, identify the conditions under which the same conclusion holds throughout that class. A representative journey can reveal a missing condition. Give the reason it applies to the other cases that the conclusion covers. Use the following questions where they bear on that decision:

- Is the useful result distinguished from the requested product, communication response and provider revenue?
- Do the customer roles and differences change a real choice, rather than merely rename market segments?
- Does the offer retain the conditions of its engineering, learning or operating supply?
- Are the particular promise, recipient, permissions and next performer available?
- Does the evidence support the claim, population, conditions and time horizon being used?
- Can the whole programme fit its consequential resources and timing while keeping existing obligations?
- Can an affected person decline, defer, obtain help, correct a mistake or end the arrangement on understandable terms?

Several errors are invited by familiar marketing shorthand. A funnel can turn every pause into a sales failure even when the customer has already obtained useful help. A persona can substitute a stereotype for differences that actually change the offer. An experience concept can become a theme unrelated to work the provider supplies. Using one account score can make the team treat every opportunity as advanced after one contact. Correct the specific inference: recover the person's work, the actual difference, the supplied contribution or the independently changing opportunity. The direct bodies develop each correction and its ordinary stopping point.

## MKT.Reference:8 - Consequences - What changes in practice?

The team can make a smaller justified promise, obtain a missing contribution, stop an unnecessary inquiry, or decline an unsuitable programme before creating unsupported reliance. Customer knowledge can change actual provision. Shared preparation can be used where it remains adequate, with exceptions and continuing service included in the comparison. A negative or uncertain result can change the next decision or show which claim the evidence supports.

This work also costs time. Jointly shaping a result, qualifying evidence, obtaining commitments and supporting exceptions can be more expensive than producing campaign materials. Use existing qualified results and direct local methods where sufficient. Deeper construction is warranted when it changes the available offer, its assurance or the whole burden.

Using the descriptions can take time to learn the language, find and adapt a method, check an AI contribution or maintain an explanation. Compare that cost over a named range of uses if it matters to adoption. Count shared development once. For each use, include the labour, service charges or computing capacity it requires.

## MKT.Reference:9 - Architectural Rationale - A repertoire with connected results

A single chronological sales sequence would be easy to display but would conceal returning, parallel and noncommercial work. A list of independent tactics would preserve choice while leaving practitioners to invent the connections. This edition instead provides separately usable methods with explicit receiving results and shared applications. It allows a local answer without requiring every body, while developing the connections that make a larger answer possible.

Research and qualification remain distinct from offer construction because new evidence can change the problem without producing a solution. Offer positioning, experience design and execution remain distinct because a meaningful promise, a desired experience and available provision can fail separately. Customer success and continuation remain distinct from purchase because useful change and remaining obligations outlive the transaction. Intervention evaluation remains distinct from repeatability because a supported effect in one setting does not establish a sustainable commercial arrangement elsewhere.

MKT.14 explains how to construct a programme for selected customer organisations. Its contribution is to combine shared preparation, individual opportunities and whole provision under change. A conventional single-customer enquiry can use MKT.1/2/4 without it. An advertising platform or customer database may assist the programme but does not establish the programme's useful result, permissible commonality or receiving work.

Specialised contributions stay with their owners. Marketing can identify a missing service and consume a constructed variant without supplying systems engineering. It can frame the commercial question of an experiment without owning the organisation of search. It can offer education without defining how human capability develops, and it can take part in community activity without making that activity a stage of acquisition. These boundaries preserve usable differences when several methods address the same event.

## MKT.Reference:10 - SoTA-Echoing - Preserve distinct answers to distinct questions

The source discussions in each body's §11 state the adopted or adapted contribution and its limits. Together they support the following choices.

Two Jobs-to-be-Done approaches, inquiry into progress and switching and analysis of a job’s desired outcomes, can ask different questions, use different units and support different decisions. MKT.12 selects the line from the receiving question; MKT.1 qualifies its customer differences. Positioning then uses relevant alternatives, distinctive capabilities and value under the customer's circumstances. It is not a substitute for investigating whether the proposed contribution is useful.

Experience work contributes both the construction of an intended experience and attention to what actually occurs in use. MKT.5 retains that distinction; MKT.8 uses a journey map to expose relevant connections without manufacturing one compulsory route. Historical experience-economy and modular-service treatments are used for their specified constructions in MKT.5/9, with later experience and customer-success research informing the limits on what a provider can claim. Experience during use, engagement and useful change remain distinguishable.

Customer-success work makes the useful outcome and enabling participation consequential before and after purchase. MKT.6 adapts this contribution to joint goal formation and help; MKT.7 applies it to continuation and ending. A provider's success metric cannot settle the customer's own goal.

Commercial search and account-based work contribute different ways to investigate, organise and repeat customer work. MKT.13 preserves the difference between search and ordinary repeatable delivery. MKT.14 retains both individual programmes and justified common work, including their preparation and exception costs. Automation changes some work and introduces other work; it does not erase the difference between a contact signal and a qualified opportunity.

For causal questions, MKT.10 adopts the distinction between describing observations, identifying an effect under justified assumptions, estimating it and using the estimate for a stated conclusion or choice. A fitted model, a before/after difference and a complete economic comparison are separate contributions. Reopen the affected inference when the population, intervention, supply conditions or relied-on source changes.

The [American Marketing Association's 2017 definition](https://www.ama.org/the-definition-of-marketing-what-is-marketing/) supplies a broad field boundary including creation, communication, delivery and exchange. The methods for carrying them out come from the relevant practices. The channel treatment in [OpenStax, Principles of Marketing, §§17.1–17.4](https://openstax.org/books/principles-marketing/pages/17-1-the-use-and-value-of-marketing-channels) makes availability and intermediary contributions consequential alongside communication. Here those distinctions are used to compare complete distribution arrangements in MKT.11, while SYSE.8 and ECO.3/5 supply the developed provider and exchange constructions. A channel label or a general textbook comparison does not establish a best arrangement for a particular customer situation.

## MKT.Reference:11 - Relations - Obtain the contribution the receiving decision needs

This edition uses FPF’s September 2026 foundation and the [framework contributions listed in §13](#mktreference13---direct-framework-returns). The table identifies what marketing work uses and when to revisit that use.

| Supplier and result | Marketing use | Fact reopening that use |
| --- | --- | --- |
| C.40.PC: a worthwhile problem and proposed contribution; RMP: a bounded research question and justified inquiry | MKT.1/12 and MKT.6 recover the question and sufficient answer. | A different decision, population or intended contribution. |
| SYSE.2/8 and C.32.MWA.PP: system use, offering, provider construction and method/performance comparison | MKT.2/9/11 receive feasible variants, preparation and limits. | Changed use, capability, access, compatibility or timing. |
| OCE.6/11 and OPS.6: effective assignments, coordination with current work and executable case continuation | MKT.11 and programme work obtain actual provision and response to exceptions. | Lost provision, a new overlapping obligation or unsupported continuation. |
| STR.8, MA.8 and Economic Reasoning and Coordination: sustained contribution, dated economic alternatives and exchange between different plans | MKT.10/13/14 bound deployment and its consequences; MKT.6/7 preserve differing purposes and commitments. | Changed scale, cash timing, alternatives or exchange conditions. |
| C.28.CM and MMP.15: causal model and identification of an intervention effect | MKT.10 connects the evaluation claim to its evidence. | A defeated assumption, different unit or unqualified transfer. |
| HCD.28/2 and selected HCD.20–27 contributions: learning product, personal programme and justified joint learning | The learning application obtains the learning and support construction behind an offer. | Changed later work, entry preparation, permitted help, personal route or provider conditions. |
| Community Management: useful exchanges, participation, provision and its agreed terms | The learning application keeps voluntary exchange and its maintenance usable alongside commercial work. | Changed participant purpose, mandate, contribution or sponsor condition. |

For organising search alongside existing work, enter the [Engineering DPF Suite Reference (Engineering.Reference:22)](../Engineering%20DPF%20Suite/ENGINEERING-DPF-SUITE-REFERENCE.md#engineeringreference22---how-can-a-team-organise-search-while-keeping-current-service-workable). That whole application is shared across fields. MKT.13 supplies and receives the commercial result within it; organisation, strategy and operations retain the decisions about the search arrangement and its continuation.

## MKT.Reference:12 - Edition and use

This is the Marketing Principles Framework's first edition, comprising MKT.1–14 and the common account and applications in this publication. MKT is its public reference code. Numeric locators remain stable when titles or reading placement change. Cite the framework, pattern or section and the edition used.

MKT.12:4.2 in the earlier edition, [Choose the object, people and kind of answer](https://github.com/ailev/FPF/blob/1e57ccda08ebbb9d49b7b2190bc2740b72075a13/DPFs/Management%20DPF%20Suite/MARKETING-PRINCIPLES-FRAMEWORK.md#mkt1242---choose-the-object-people-and-kind-of-answer), corresponds to [Identify the activity, participants and evidence needed](#mkt1242---identify-the-activity-participants-and-evidence-needed) in this edition.

In MKT.10 the earlier [instruction for stating the decision](https://github.com/ailev/FPF/blob/1e57ccda08ebbb9d49b7b2190bc2740b72075a13/DPFs/Management%20DPF%20Suite/MARKETING-PRINCIPLES-FRAMEWORK.md#mkt1041---state-the-decision-and-the-result-that-would-change-it) corresponds to [MKT.10:4.1, State the decision or claim and the answer needed](#mkt1041---state-the-decision-or-claim-and-the-answer-needed). The earlier [instruction for returning the decision](https://github.com/ailev/FPF/blob/1e57ccda08ebbb9d49b7b2190bc2740b72075a13/DPFs/Management%20DPF%20Suite/MARKETING-PRINCIPLES-FRAMEWORK.md#mkt1046---return-the-decision-and-the-conditions-for-revisiting-it) corresponds to [MKT.10:4.6, Return the conclusion and its conditions for use](#mkt1046---return-the-conclusion-and-its-conditions-for-use).

The publication supports a prepared practitioner who can obtain the named domain contributions. A suitable task, explanation and supported practice can be developed with HCD for a different audience. If a required contribution is inaccessible, obtain another adequate source or defer the dependent action.

## MKT.Reference:13 - Direct framework returns

The named FPF bodies and linked DPF publications below supply the guidance used in this edition. Each receiving MKT body states which result it needs and preserves the supplier's conditions. A supplier's subsequent revision reopens a dependent use when its relied-on meaning or conditions change, rather than merely when its date changes.

| Publication and consumed state | Relied-on contribution and return |
| --- | --- |
| [FPF](https://github.com/ailev/FPF/blob/main/FPF-Spec.md), current named bodies | Method, performance, evidence and composition distinctions; C.28.CM for the causal question and B.1.5.EW/RS for simultaneous composition and replacement. C.40.PC supplies the worthwhile problem and proposed contribution used by MKT.1/2/6; C.40.DC supplies directions with supports for MKT.6. C.32.MWA.PP:4.5–4.9 constructs and compares whole work arrangements, simultaneous workload and commitments for MKT.9/11 and APP-MKT-SERVICE. APP-MKT-LEARNING uses A.3.1.DR:4 to recover documentary contributions, A.3.1.MR:4 to recover candidate ways from performance evidence, and A.3.1:4 to identify a ready candidate. |
| [Human Capability Development (HCD)](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md), 12 October 2026, twenty-nine-pattern edition | HCD.28 learning-product construction; HCD.2 personal programmes; selected HCD.20–27 joint learning; the linked performance, transfer and retention methods retain their own conditions. |
| [Community Management (CB)](COMMUNITY-MANAGEMENT-PRINCIPLES-FRAMEWORK.md), Participation and practice-support edition, 12 October 2026 | CB.2/3/5 supply useful exchange, workable entry and contribution return; CB.9 supplies provision and its terms, CB.13 the mandate for shared decisions, and CB.14 a shared repertoire. APP-MKT-LEARNING retains voluntary participation and its own useful result. |
| [Systems Engineering (SYSE)](../Engineering%20DPF%20Suite/SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md), 23 October 2026 | SYSE.2/8 construct the use, offering and provider arrangement consumed by MKT.2/9/11. The arrangement's engineering conditions remain with that supplier. |
| [Organization Change Engineering (OCE)](ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md), 12 October 2026, and [Operations Management (OPS)](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md), 19 October 2026 | OCE.6/11 and OPS.6 supply assignments, coexistence with service and actual continuation. Their wider search contributions are developed in the Suite Reference. |
| [Strategy (STR)](STRATEGY-PRINCIPLES-FRAMEWORK.md), working edition, 24 October 2026; [Management Accounting (MA)](MANAGEMENT-ACCOUNTING-PRINCIPLES-FRAMEWORK.md), MA 1.0 | Sustained contribution and economic alternatives with dated demands, resources and payments. |
| [Research Method Practice (RMP)](../RESEARCH-METHOD-PRACTICE-PRINCIPLES-FRAMEWORK.md), 24 October 2026 | RMP.1 supplies question qualification for MKT.12. RMP.10:0–4.3 supplies a larger reconstruction programme for APP-MKT-LEARNING only when decision-changing uncertainty still requires that larger inquiry: decision-relevant evidence, scoped candidate accounts, retained variants and limits. |
| [Economic Reasoning and Coordination (ECO)](../ECONOMIC-REASONING-AND-COORDINATION-PRINCIPLES-FRAMEWORK.md), 24 October 2026 | ECO.3/5 supply exchange between different plans and the comparison of terms; ECO.8 supports the relationship-continuation question. Each receiving Marketing use preserves the economic result's scope and evidence. |

MKT.10 also uses MMP.15 from [Mathematical Modeling (MMP)](https://github.com/ailev/FPF/blob/main/DPFs/Foundational%20Thinking%20DPF%20Suite/MATHEMATICAL-MODELING-PRACTICE-DPF.md), 24 October 2026, for identification of an intervention effect. The model, identification, estimation and economic-use questions retain their distinct conditions.

Each MKT body's source discussion gives the qualified external return, adopted or adapted contribution and important limit. Historical sources are used as historical anchors where named. For a stronger research or measurement use, return to the original material and establish that it supplies the needed method and evidence.

## MKT.Reference:14 - Refresh the affected use

Begin with the changed fact and the decision or claim it could affect. A new customer role, lost permission, unavailable provider, different population, failed causal assumption or changed cash date calls for a different return. Follow the dependency to the affected offer, explanation, preparation, assignment or programme. Preserve unchanged local results and tell receivers which condition has changed before their next reliant action.

If a common source claim fails, inspect the methods and applications that depend on it. If only one organisation changes its data conditions, revise that opportunity and the common-work comparison it affects. A practical result may remain usable while a stronger generalisation is withdrawn. Keep the scope of both explicit.

For source qualifications, citation and edition information, see the [Sources and Edition Notes](#marketing-principles-framework-sources-and-edition-notes).

## MKT.Reference:End

# Marketing pattern language


## MKT.1 - Qualify a Market Problem and Differences between Customers

> **Type:** Marketing Method pattern
> **Status:** Stable

### MKT.1:1 - Problem frame

Use this pattern when a team must decide whose difficulty to address, which customers can reasonably receive the same offer, or whether an apparent market opportunity warrants further work. Start with a concrete activity and the participants whose circumstances can change the offer. A list of organisations or a demographic description is useful only insofar as it helps locate those conditions.

The first useful result is a bounded market hypothesis: a worthwhile customer difficulty, the relevant roles and circumstances, consequential differences between cases, and a justified next commercial move or inquiry. It can support a small offer test without claiming the size or permanence of a market.

The intended reader knows the subject service or product and can obtain qualified accounts of customer work and feasible supply. If the difficulty is already understood for a known customer and a suitable offer exists, proceed directly to adapting the offer or arranging acquisition.

### MKT.1:2 - Problem

“The customer” can name a legal organisation, whoever does the work, a purchaser, a payer or an access authority. Treating them as one actor can produce an attractive offer that nobody can use or obtain. Grouping customers by an easy-to-find attribute can conceal the difference that determines usefulness; dividing every person into a unique group can make a reusable offer impossible.

Qualify the difficulty and group cases only around differences that change a useful decision. Keep the grounds and limits of that grouping available when selecting customers, constructing an offer or revising the market hypothesis.

### MKT.1:3 - Forces

| Tension | What the practitioner must preserve |
| --- | --- |
| A common offer can reduce preparation; customers differ. | The shared contribution and the local differences that it can tolerate. |
| Commercial focus requires selection; evidence may still be sparse. | A target hypothesis with an affordable next test, rather than an invented population estimate. |
| A user can want a change that a payer or permitting party cannot support. | Distinct results, burdens and decision powers. |
| Existing categories help reach people; they may explain little about usefulness. | Separate a way to find customers from a reason to treat their situations alike. |
| A supplier needs a viable contribution; a worthwhile problem may exceed its capabilities. | Retain the problem while qualifying, changing or declining this supplier's proposed part. |

### MKT.1:4 - Solution

#### MKT.1:4.1 - Recover the difficulty without selecting the answer in advance

Name the activity, the inadequate or unavailable result, the circumstances in which it matters and what presently happens instead. Use an actual account or an explicitly proposed case. “Need our platform” is a proposed answer. “A reporting operator must re-enter the same permitted data before the deadline” is a difficulty whose remedy remains open.

Ask what would make addressing it worthwhile and for whom. Consider the result, transition effort, continuing burden and effects on users and other affected parties outside the purchasing decision. Use [FPF C.40.PC](../../FPF-Spec.md#c40pc---construct-a-worthwhile-problem-and-proposed-contribution) when the worthwhile problem or proposed contribution remains unresolved. It can return a supported problem, an attributed value claim, a hypothesis or rejection. Marketing must preserve that strength instead of treating every lead as established demand.

The scope must be large enough to retain the result and small enough to investigate. Separate performing the underlying work from finding and acquiring a means to perform it. A purchasing obstacle can coexist with a well-served operational activity; an urgent operational need can coexist with no attainable purchase.

#### MKT.1:4.2 - Recover the roles and the alternatives available to each

Identify who does the work, chooses, pays, gives permission or maintains the offering, and who is materially affected. Record only distinctions that change the present question. The same participant may choose, pay and use the result. One organisation may contain several independent opportunities; its name is not a single goal or purchasing state.

For each consequential role, ask what useful result or protection matters, what effort or exposure it would accept, what it can decide, and what it would do without this proposal. Verify an attributed authority when the next action relies on it. A friendly contact may supply insight while having no ability to commit a budget or permit access.

Compare feasible alternatives, including continuing the present way, using internal assistance, another supplier, a smaller change or deferring the task. Across the terms that matter to this customer, what would the proposed contribution add? Even a second suitable supplier may matter if supply can fail.

Use [MKT.12](#mkt12---investigate-a-customer-or-market-question-for-a-decision) for the missing answer. Its result-investigation route can establish differences in desired execution outcomes; its choice-history route can explain a particular transition. Keep each result's activity coverage, uncertainty and population limits. When an unresolved omitted outcome could change the proposed grouping or contribution, obtain that answer or narrow the target hypothesis before relying on the comparison.

#### MKT.1:4.3 - Construct and challenge useful groupings

Derive the group boundary from what the customer and provider must be able to do. Compare actual cases where that can reveal a relevant difference. Ask whether the same contribution would address their difficulty under compatible conditions. Compare the activity, desired result, available alternative, access, preparation, buying arrangement and supply constraints. Keep a distinction only when it changes the offer, evidence needed, way to reach the people, acquisition route or capacity to supply.

Propose a group in terms that make inclusion and exclusion intelligible. For example, “teams using compatible files for a periodic report, with permission for a bounded export and an operator available to inspect it” gives a testable use boundary. “Mid-sized innovative organisations” may help locate candidates but does not supply those conditions.

Try a credible exception to the proposed group. Evidence about the admitted formats, rights and access may already establish that the offer fits every member of a bounded group. Such a group can have no exceptions within it. If a similar organisation needs continuous integration rather than a periodic file exchange, decide whether it needs a different variant, a separate target group or no current offer. Do not widen the original group's meaning to retain every attractive lead. Conversely, a different industry need not require another group when the conditions that affect the offer match.

Keep the observed cases, the hypothesis about a wider group and the estimate of its extent separate. A handful of cases can justify the next limited test while leaving the latter two uncertain. Larger population, pricing or investment decisions may require a different inquiry. A statistical cluster also needs an interpretable difference that a real offer or action can address.

#### MKT.1:4.4 - Select a target and a bounded next move

Compare plausible groups under the same intended investment and horizon. Ask how important and poorly served the result appears, how the relevant people can be reached, which alternative must be improved upon, whether the contribution can be supplied, and what learning or preparation it needs. Include the cost of discovering and serving the group as well as attracting it.

A material unknown is a reason for a bounded inquiry when the answer could change the choice or show how far the evidence supports the target hypothesis. Where criteria conflict, state the trade-off: a small reachable group may be preferable for a trial, while a larger group with unresolved delivery conditions remains a later hypothesis. Do not hide a necessary condition inside an average score.

Choose the next move supported by the comparison:

- construct or test an offer for a supported group and stated use;
- obtain a specified missing answer before selecting the group;
- change the proposed contribution or obtain a missing supplier;
- retain the lead as a hypothesis with a return condition; or
- stop because the relevant problem, attainable improvement or commercial contribution is not supported.

A worthwhile difficulty can remain outside the offer. If the customer already has an adequate solution and finer distinctions would change neither the proposed action nor its grounds, the market comparison can end there.

#### MKT.1:4.5 - Carry the hypothesis into an offer and keep its conditions live

Give [MKT.2](#mkt2---construct-and-test-an-offer-and-its-positioning) the relevant roles, activity, contribution, available alternatives, inclusion conditions and uncertainties. That method constructs the specific offer and positioning. Give [MKT.4](#mkt4---make-choice-and-acquisition-meaningful-and-feasible) the separate buying or transition difficulty rather than assuming that operational usefulness makes acquisition easy.

For example, the working result can say: “For teams with compatible periodic exports and an available reviewer, a bounded file-mapping trial could reduce duplicate entry. Access approval and the customer's purchasing window remain separate conditions. Continuous integration cases need another supply arrangement. The next move is to verify those conditions with two candidate teams before quoting the trial.”

Finding a missing access condition can change the offer. Ask what the offer team undertook. If its method includes establishing who can use the service, the inquiry can form part of constructing the offer. If the team receives an earlier independent access ruling, it uses that ruling in its design. The offer may be identical in both cases. Only the first arrangement assigns that inquiry to the offer team. If the encompassing programme reduces its support capacity, revisit the groups that require that support. If a customer changes its purchasing procedure, revise the affected acquisition route.

Reopen the affected hypothesis when the activity, relevant roles, feasible alternative, supply arrangement or evidence of an important difference changes. Preserve unrelated qualified cases. A group is a maintained decision aid whose utility depends on its conditions, not an identity imposed on its members.

### MKT.1:5 - Archetypal Grounding

#### MKT.1:5.1 - Three organisations, four opportunities

In a stipulated case, a file-transfer supplier considers Sever, Vector and Luch. Sever's reporting department and Vector use compatible periodic files; Sever's production department and Luch need continuous integration. The supplier has an existing file-transfer operation but no suitable continuous integration service.

The initial “three similar businesses” list cannot select an offer. The marketer recovers four activities and their roles. Reporting operators care about repeated entry and preserving an inspection step; purchasing staff care about expenditure and timing; access staff need an acceptable data arrangement. Sever's two departments cannot be assigned one condition merely because they share an organisation name.

The first target hypothesis groups the two compatible reporting opportunities for a bounded trial. Each retains separate access and purchasing conditions. The two continuous integration opportunities remain worthwhile problem hypotheses with missing supply. They are not counted as file-trial demand. MKT.2 receives enough to construct the reporting offer; MKT.4 receives Vector's later purchasing window as a distinct issue.

#### MKT.1:5.2 - A change that splits one use without erasing the rest

Suppose Vector can no longer export the required data. Its original inclusion condition fails. Ask whether a permitted local variant or another supplier can still supply the result. Retain Sever's supported reporting case; a changed rule at Vector does not establish that all periodic reporting customers are unsuitable.

In a consumer repair service, one person may choose, pay and use the result. The role account then becomes smaller. Two otherwise similar households can still need different offers because one can wait and the other must restore an essential activity today. The discriminating condition is useful even when demographic descriptions are identical.

### MKT.1:6 - Bias-Annotation

A successful reference customer can become an unjustified model for everyone. Establish which conditions enabled that customer’s result and whether they hold for the group now in question. Where a condition is uncertain, examine a case that could expose the difference. A sales database also contains the people the organisation happened to reach; it need not represent those who stayed with another solution or could not get access.

Descriptive categories can become stereotypes when inferred characteristics stand in for evidence about the individual case. Use a category to locate a question, and confirm the condition before relying on it for a consequential individual offer.

### MKT.1:7 - Conformance Checklist

- The difficulty and desired result are distinct from the proposed product or technology.
- Action-changing roles, available alternatives and authority conditions remain separate.
- The basis for membership preserves the distinctions the offer requires. Any claimed exception or claim of suitability throughout the group has grounds at that reach.
- Observed cases, a wider group hypothesis and a population estimate retain different evidence strength.
- Target choice includes reachability, supply and full relevant burden under a declared horizon.
- The result gives a practical basis for the next offer, inquiry, supplier request, deferral or decision to stop.

### MKT.1:8 - Common Anti-Patterns and How to Avoid Them

| Misuse | Repair |
| --- | --- |
| Treat every employee of a named organisation as sharing one need and buying state. | Recover the opportunities and consequential roles within it. |
| Use an easy database attribute as proof of a shared problem. | Check whether it predicts a difference that changes the offer or action in the actual cases. |
| Fragment every customer into a separate persona. | Retain common work and supply conditions where a reusable offer remains valid. |
| Call willingness to discuss a product established demand. | Preserve it as the particular response observed and test the missing use or acquisition condition. |

### MKT.1:9 - Consequences

The team can pursue a smaller justified opportunity while retaining other problems and unknowns. It can also discover that the proposed supplier is a poor fit even when a customer difficulty is real. Maintaining useful group boundaries costs inquiry and revision; creating distinctions that never change action adds expense without a marketing gain.

### MKT.1:10 - Architectural Rationale

Problem, roles, alternatives and grouping are joined because each constrains the target that an offer can reasonably address. A broad strategy can identify a promising direction, and an exchange method can construct one deal. Neither alone explains how repeated differences among customers should guide a market hypothesis and several offers.

Grouping is conditional reuse: it permits a common starting contribution while preserving consequential differences. Selecting a group does not yet organise a multi-organisation programme; MKT.14 supplies that larger choice of preparation, coordination and investment.

### MKT.1:11 - SoTA-Echoing

For finding distinctions that change an offer, **adapt** [Strategyn's public ODI account](https://strategyn.com/outcome-driven-innovation/): executor, activity and differing poorly served results can reveal groups that a product list or demographic label conceals. Its useful contribution is the question-relative grouping in §4.3. A less costly alternative is an existing descriptive segment that already locates the decisive conditions. Retain that simpler grouping when it works; additional inquiry is worthwhile when it could improve selection, supply, or the grounds for treating these cases alike. Do not adopt permanent segment stability, exhaustive need coverage or a supplier's success rates. Reopen when the proposed common offer fails in a consequential included case.

For qualifying the underlying opportunity, **adopt** C.40.PC's distinction between a supported problem, value claim and unconfirmed hypothesis, and **adapt** the comparison in [ECO.3](../ECONOMIC-REASONING-AND-COORDINATION-PRINCIPLES-FRAMEWORK.md#eco3---discover-an-exchange-between-different-plans) with each party's alternative. In §§4.1–4.4 this lets a practitioner use one contact’s account for the customer situation it describes. An inference about the organisation’s demand or the prevalence of the problem needs evidence at that scope.

### MKT.1:12 - Relations

[MKT.12](#mkt12---investigate-a-customer-or-market-question-for-a-decision) supplies question-specific evidence and receives unresolved differences. [MKT.2](#mkt2---construct-and-test-an-offer-and-its-positioning) constructs the offer for the qualified situation. [MKT.4](#mkt4---make-choice-and-acquisition-meaningful-and-feasible) develops feasible choice and acquisition. A failed offer or transition can reveal a missing group distinction and return here.

C.40.PC and Strategy supply worthwhile problems and possible contributions; their results retain their own conditions. MKT.13 asks whether the commercial arrangement can repeat at another volume. MKT.14 uses this market hypothesis when selecting named organisations and arranging common or individual work; membership alone does not supply that programme.

### MKT.1:End


## MKT.2 - Construct and Test an Offer and Its Positioning

> **Type:** Marketing Method pattern
> **Status:** Stable

### MKT.2:1 - Problem frame

Use this pattern when people cannot tell what a proposed product or service will do for them, why it is worth considering against their actual alternatives, or what obtaining its result requires. It also applies before an offer exists: a useful capability must be turned into an understandable, supportable proposal for a particular customer situation.

The result is a proposed offer with a clear recipient, contribution, conditions, consideration and grounds for comparison, together with what its test established and left open. Positioning is the context that helps the intended customer interpret that offer. A headline, pricing page or sales conversation can express the positioning. For a complete offer, the recipient must be able to recover the contribution, its terms and grounds for comparison.

The intended reader understands the product or service and can obtain customer evidence and a competent supply answer. Start from a qualified situation through [MKT.1](#mkt1---qualify-a-market-problem-and-differences-between-customers) or an equally sufficient existing account. When a suitable understood offer already exists, use it. When the customer problem is still unknown, investigate that question before polishing an assumed answer.

### MKT.2:2 - Problem

A list of capabilities does not tell a customer which useful change it enables under their conditions. A compelling claim can also imply capabilities, support or terms that the provider cannot supply. Teams then try to repair the resulting misunderstanding with more messages while the proposal remains inconsistent.

Construct the contribution, its context of comparison and its supply conditions together. Test what the intended people understand and can use. Let failed understanding, failed usefulness and failed feasibility lead to different repairs.

### MKT.2:3 - Forces

| Tension | Required response |
| --- | --- |
| A simple explanation helps recognition; qualifications can change the promise. | Make consequential limits visible with the claim they limit. |
| Different roles value different results. | Keep the results sought by the different roles distinct while constructing a compatible proposal. |
| Differentiation attracts attention; the alternative may already be adequate. | Compare actual options and identify a worthwhile difference, including convenience or access when those matter. |
| A customer can want a result outside the supplier's control. | Promise the supported contribution and identify the other work and conditions it needs. |
| Testing costs attention and preparation. | Test the uncertainty that changes the proposal, and reuse an already sufficient answer. |

### MKT.2:4 - Solution

#### MKT.2:4.1 - Establish the receiving result and what could contribute

Recover the customer's activity, important difficulty, existing alternative and the roles that can change the proposal. Ask what useful difference is sought, who receives it and how it could be recognised. If the purchaser wants a lower fee while users need less repeated work, retain both questions. Do not let one convenient indicator become the goal of every participant.

When the useful result is contested or not yet known, use [FPF C.40.PC](../../FPF-Spec.md#c40pc---construct-a-worthwhile-problem-and-proposed-contribution) to separate the problem, proposed contribution and acceptance expectation. The participants may agree on a limited result while keeping their broader goals distinct. They may also decline the wider proposal.

Connect a candidate capability to that result through a concrete use: who would use what, under which conditions, to change which part of the work? A new or changed product-service arrangement may need the linked use and system concept in [SYSE.2](../Engineering%20DPF%20Suite/SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse2---develop-linked-use-and-system-concepts), followed by the relevant engineering and supply work. Ask its owner for the needed result and constraint; do not replace a missing function with stronger promotional wording.

#### MKT.2:4.2 - Select a truthful context for comparison

Recover what the intended customer could do instead. Compare the contribution with those alternatives, identify the useful difference its capabilities support and the circumstances in which that difference matters. Then choose a familiar description or category that helps the intended people interpret it without implying an unavailable result.

For example, “automated reporting platform” may invite an expectation of continuous integration and unattended reports. “Assisted file-mapping trial for periodic reports” gives a different context. Choose between them from the actual proposal and its receivers, not from which phrase sounds larger. A category can help recognition while a qualifier makes the material boundary clear.

If the customer already has an adequate alternative, determine whether the proposal offers a worthwhile difference in result, effort, access, risk or terms. It need not be unique in the world. When the customer asks for a second interchangeable supply option, meeting the existing terms can itself complete the offer. To recommend switching or to claim a preference, establish which difference matters to this customer. Equal options can remain live. Competitor claims and the provider's own claims both need grounds where comparison relies on them.

For a suitability question, determine which conditions each participant’s work requires and whether the option meets them. For a preference or a recommendation among feasible choices, also establish which differences matter to those making the choice. Clarify a question with the participant or the source of the condition when its answer could change the result owed. Dependable support can be a prerequisite in one acquisition and a reason to switch in another.

Keep the comparison open when evidence changes. A new feasible alternative can defeat the proposed advantage without altering the product. A misunderstood category can require another explanation while the underlying contribution remains suitable.

#### MKT.2:4.3 - Construct the complete proposal

Present the offer so the customer can recover the following information:

| Content | Construction question |
| --- | --- |
| Recipient and situation | Who can use this contribution, for what activity and under which entry conditions? |
| Supplied result and scope | What will be provided, what useful result is sought, and where does the provider's contribution end? |
| Customer and partner contributions | What access, preparation, decisions, effort or other service is required? |
| Supply and support | Who can deliver and support it, when and at what attainable volume? |
| Price and other consideration | What is charged or exchanged, when, for what unit, with what consequential conditions? |
| Evidence and acceptance | What grounds support the claims, and what can the recipient inspect to establish that the proposed contribution was supplied? |
| Continuation and limits | What happens on a failed prerequisite, unsuitable result, changed condition, cancellation or end of the limited offer? |

Use the amount of detail the decision needs. An ordinary standard service may already carry this content in established terms. A new compound service may need explicit coordination among providers.

Distinguish the provider's deliverable, the customer's later result and the evidence for each. A prepared report is different from a timely management decision; a course place is different from an acquired ability. State the contribution and the conditions on which a further benefit depends. A guarantee is a specific stronger commitment whose means and terms require their own support.

Construct price and terms alongside the contribution. Identify the unit—such as a trial, period, case or available capacity—and the costs or obligations outside the headline figure. Use [ECO.3](../ECONOMIC-REASONING-AND-COORDINATION-PRINCIPLES-FRAMEWORK.md#eco3---discover-an-exchange-between-different-plans) to compare the parties' contributions and alternatives. Use [ECO.5](../ECONOMIC-REASONING-AND-COORDINATION-PRINCIPLES-FRAMEWORK.md#eco5---choose-exchange-terms-for-private-information-and-effort) when private information, later effort or risk makes a choice of terms consequential. Their economic construction does not establish a legal permission or enforceability claim.

Where an intermediary participates, identify whose offer this is. A provider's offer to a reseller and the reseller's offer to its customer can differ in unit, consideration, availability and support. Construct each required proposal and use MKT.11 to connect their actual contributions. Do not pass an upstream promise downstream unchanged when the receiving party, route or conditions change.

#### MKT.2:4.4 - Obtain a supply answer before relying on the promise

Establish what the responsible supplier can provide and under what conditions. Use its existing answer where it suffices. If the contribution or a condition is unclear, ask the supplier about the missing point. Relevant conditions include configuration, capability, staffing, time, access, dependencies and support. Separate a planned improvement from an available contribution. Include preparation and continuing support when comparing feasible versions.

For each important promise, follow the required contribution to a responsible provider or to an explicit gap. Resolve incompatible timings, shared scarce resources and conflicting claims made to different roles. A technically possible service can still be unavailable in the proposed window. Return an unsupported part for engineering, operational or organisational work, or reduce the proposal to a supported part.

The supply answer constrains both the offer and its positioning. If only batch processing is supported, “continuous” must disappear from the current promise. If an operator must inspect every output, the offer must leave that work visible.

#### MKT.2:4.5 - Test the uncertain connection

Choose a test from the uncertainty that could change the proposal. For understanding, present the actual description to an appropriate person and ask what they expect to receive, what they must do, what it costs and where it would not fit. Let them explain before supplying the intended answer. Compare their account with the proposed content; a repeated sentence can reflect recall without usable understanding.

For usefulness, place the proposal beside the person's actual alternative and ask them to work through a concrete situation. What would change? Which required contribution is missing? A suitable sample or limited trial can expose a mismatch that an opinion about attractiveness cannot. If willingness to acquire is the unresolved question, use an attainable next choice with honest terms through [MKT.4](#mkt4---make-choice-and-acquisition-meaningful-and-feasible). Do not report hypothetical enthusiasm as a completed purchase.

For supply, obtain the provider's relevant demonstration, observation or qualified answer. Customer understanding cannot establish supplier capacity. For a claimed benefit caused by the intervention, use the distinct causal question and evidence design; a successful presentation is not that evidence.

After the test, identify the failed connection. Misunderstanding may change wording or context; an unwanted result may change the target or contribution; an unavailable prerequisite may change supply or scope. Return to [MKT.12](#mkt12---investigate-a-customer-or-market-question-for-a-decision) only for a question whose answer is still needed. Keep adequate parts instead of repeating the whole inquiry.

#### MKT.2:4.6 - Use and revise one coherent offer

Return the proposal, grounds, test result and unresolved conditions at the strength supported. Keep its expressions consistent across a quotation, demonstration, acquisition interface and delivery instruction. Different roles can need different explanations, but they must not receive incompatible commitments.

Pass MKT.4 enough content to make the next choice feasible. Pass the delivery owner the result, scope and conditions actually agreed if an acquisition occurs. A material change in target, alternative, result, price, supplier capacity or conditions of data use reopens the dependent part. Editing the words without changing the affected operating arrangement leaves the inconsistency in place.

### MKT.2:5 - Archetypal Grounding

#### MKT.2:5.1 - Turn a broad automation claim into an inspectable trial

In this stipulated case, Sever's reporting department wants less repeated entry while keeping a human inspection step. Its feasible alternative is the existing spreadsheet procedure. Engineering confirms a bounded file-mapping operation for one compatible file family; continuous integration is unavailable. The purchaser can consider a fixed-fee trial, and the access owner must approve the particular sample.

“Eliminate reporting work with our automation platform” implies more than this contribution. The constructed proposal is an assisted trial over two working weeks: configure one permitted file mapping, provide the mapped output and exception explanation, and help the operator compare the resulting work with the current procedure. The offer names the sample, operator inspection, limited support, quoted fee, access prerequisite and end of the trial. It does not promise production integration or a specified time saving before evidence exists.

Less repeated entry could justify the trial. Check sample approval and time for operator inspection. Where unreliable support triggered the search, dependable assistance could itself be a reason to choose.

The team offers a file-mapping trial. In a stipulated test the purchaser describes the limited result correctly but expects the fee to cover future production use. The team revises the wording about the end of the trial and the separate continuation decision. Ask the purchaser what the fee now covers. Understanding, willingness to buy and achieved benefit each need evidence.

#### MKT.2:5.2 - Change a whole condition

Now the available operator cannot inspect outputs during the trial window. The same technical mapping no longer supports the proposed arrangement. Possible responses include another qualified operator, another window, an available service that provides the required inspection in that window or no trial now. Removing inspection from the description would conceal the missing contribution. MKT.4 must receive the revised feasible choice.

For a learning product, the analogous distinction is between supplying worked material and helping someone develop a capability needed for later work. A generated explanation can serve the former. An offer of the latter must include the needed practice, feedback and capability observation from HCD, with the learner's required work visible.

### MKT.2:6 - Bias-Annotation

Teams often prefer the capability they built most recently or the category with the largest apparent market. Challenge that preference with the customer's actual alternative and a use condition that could defeat the promise. A friendly participant who knows the team can also fill an explanation gap; distinguish their prior knowledge from what the presented offer supplies.

### MKT.2:7 - Conformance Checklist

- The intended recipients, useful contribution and consequential conditions can be recovered from the offer.
- The offer meets the customer’s stated requirements. Where a preference or change of supplier is claimed, the comparison explains the consequential difference or the remaining tie.
- Deliverable, later benefit, proposed promise, supplier ability and actual fulfilment remain distinct.
- Supply, preparation, support, consideration and customer effort are included at the scope of the promise.
- The selected test answers the live uncertainty and its result retains the proper strength.
- Different expressions and role-specific explanations carry compatible commitments and a usable next choice.

### MKT.2:8 - Common Anti-Patterns and How to Avoid Them

| Misuse | Repair |
| --- | --- |
| Fill in a positioning sentence before investigating its terms. | Construct the contribution and comparison; use the sentence only to express the supported result. |
| Repair missing supply with a more persuasive explanation. | Obtain the missing contribution or change the promised scope and its dependent messages. |
| Treat a participant's positive reaction as understanding, demand and successful use. | Ask the separate questions and retain what each observation establishes. |
| Compare a cheap introductory fee with a complete alternative. | Include the required continuation, customer work and other costs in the comparison. |

### MKT.2:9 - Consequences

The customer can assess a proposal whose meaning and conditions are inspectable, and the provider has a request that identifies the work needed to fulfil it. Construction can reveal that the offer should become smaller, be directed elsewhere or not be made. Coordination and testing cost effort; an existing suitable offer remains the cheaper choice when no material uncertainty changes its use.

### MKT.2:10 - Architectural Rationale

An offer joins the customer's situation, a useful contribution, a context for comparison and feasible terms of supply. Positioning belongs in that construction because it can change which capabilities and limits the customer infers. It cannot settle the truth of those capabilities or the customer's choice.

A messaging-only remedy is sufficient for a local expression problem. Product engineering is needed when the contribution does not exist. Identify which connection failed and use the appropriate result from the responsible practice.

### MKT.2:11 - SoTA-Echoing

For making a contribution intelligible, **adapt** [April Dunford, A Quickstart Guide to Positioning, 2021](https://aprildunford.substack.com/p/a-quickstart-guide-to-positioning). The selected line relates actual alternatives, differentiated capabilities, customer value, fitting customers and an intelligible market context. It improves §4.2 over a category-first fill-in statement whose assumptions remain untested. The extra investigation is worthwhile when context changes understanding; a sufficient established category remains cheaper. The guide's B2B cases are explanatory examples, not evidence of universal growth effects. The [2025 distinction between preference and exclusion](https://aprildunford.substack.com/p/value-vs-objection-handling) sharpens §4.2 without assigning a capability or profession a fixed role in every choice. Reopen the comparison when another alternative, audience or category changes the inferred promise.

For constructing the complete offer, **adopt** the developed C.40.PC, SYSE.2 and ECO.3/5 contributions used in §§4.1, 4.3 and 4.4. They supply the useful problem, compatible use and supply concept, and feasible exchange terms. A persuasive value statement alone leaves these dependencies unanswered. The trade-off is more construction effort for an offer that the customer and supplier can both interpret.

### MKT.2:12 - Relations

[MKT.1](#mkt1---qualify-a-market-problem-and-differences-between-customers) supplies a qualified situation and relevant differences; [MKT.12](#mkt12---investigate-a-customer-or-market-question-for-a-decision) supplies evidence and receives unresolved questions. [MKT.4](#mkt4---make-choice-and-acquisition-meaningful-and-feasible) turns the understood proposal into a feasible choice and acquisition.

MKT.5 expands the design of client experience, MKT.6 develops shared useful outcomes and help in obtaining them, and MKT.11 coordinates promises and delivery. Their changed results reopen dependent promises here. Engineering, Operations, HCD and economic coordination retain their respective contributions; a marketing offer does not establish their results.

### MKT.2:End


## MKT.3 - Reach a Suitable Audience and Obtain a Meaningful Response

> **Type:** Marketing Method pattern
> **Status:** Stable

### MKT.3:1 - Problem frame

Use this pattern when a useful offer or invitation is not reaching recipients for whom it could matter, when recipients infer a different proposal, or when attention produces no usable continuation. It covers selecting how to reach those recipients, constructing an appropriate message and invitation, making the response possible, and learning from a bounded attempt.

A commission to design an invitation can end with a truthful proposal, an attainable route to the intended audience and a way to act on replies. To report a response, establish what the recipients actually did and what it permits next. A meaningful response supplies something relevant to that continuation: a request, an answer about a condition, an informed choice or a refusal. A click can be useful evidence of an action without establishing any of these meanings.

The intended reader knows the proposed contribution and can arrange its receiving work. A qualified situation from [MKT.1](#mkt1---qualify-a-market-problem-and-differences-between-customers) and an understood offer from [MKT.2](#mkt2---construct-and-test-an-offer-and-its-positioning) are sufficient starting points. A known customer who has requested a quotation usually needs that quotation through the agreed means; a new audience study or communication campaign would add unnecessary work.

### MKT.3:2 - Problem

A large audience may contain few recipients able to use the offer. A suitable recipient may encounter the message at an unsuitable moment, misunderstand its category, lack a feasible response, or reply to a team that cannot continue. Treating all these failures as insufficient exposure leads to more messages without resolving the broken connection.

Construct the connection from the recipient's situation through the message and possible response to the work that receives it. Test the uncertainty that could change that construction. Keep exposure, understanding, response and later use distinct.

### MKT.3:3 - Forces

| Tension | What the construction must preserve |
| --- | --- |
| Reach can grow faster than relevance. | The circumstances that make the intended recipient a suitable match for the offer. |
| A short message must compete for attention. | The contribution and any condition that would change its meaning. |
| Different places support different forms of participation. | The recipient's expectations and the permitted form of contact. |
| A response can arrive before delivery capacity is available. | An attainable next step and an honest account of its timing. |
| A small attempt gives useful clues but incomplete evidence. | What was observed, what remains unknown and the decision that can use the result. |

### MKT.3:4 - Solution

#### MKT.3:4.1 - Choose whose response could change the next action

Start with the activity, difficulty and conditions that make the contribution useful. Identify who encounters that difficulty, who can authorize the next step, and who could introduce you to either. These can be different audiences with different invitations. An introduction from a trusted colleague does not establish that the recipient needs the offer.

State what response is useful now and why. A new service might need to learn whether a proposed input can be made available; an established offer might need an appointment with a qualified purchaser. Asking for a purchase before the parties understand a necessary condition can conceal the very information needed to construct the offer. If the useful result is still contested, use MKT.6 before making a definite promise.

Define the boundary of the attempt: which recipients, situation, period and volume can be served, what preparation is available, and what would warrant continuing or stopping. Base the boundary on the consequential uncertainty and capacity, not a standard number of messages. An existing answer can justify direct execution without a new probe.

#### MKT.3:4.2 - Find a fitting place of attention and an attainable route

Locate where the intended recipients already seek help, exchange relevant information or make the decision. Ask how the subject is encountered there: a requested email, professional meeting, search result, public explanation, referral or another appropriate contact. Recover evidence from customer accounts of how they encountered the subject, existing communication or a bounded inquiry; the team's preferred platform is only a candidate.

Compare candidate routes on the same receiving situation. Consider whether the intended recipients can be reached, whether the context makes the message intelligible and credible, what explanation the format permits, what contact is allowed, and what effort a response requires. Include preparation, distribution and the work of receiving replies. A route with fewer contacts can be preferable when it reaches the participants who can respond at a useful time.

Select one adequate route or a small set whose roles are clear. A public explanation may enable later recognition while a requested conversation resolves a specific condition. Do not force every recipient through both. If no available route reaches an appropriate recipient, return a concrete access question or reconsider the audience; broader distribution does not repair missing access by itself.

Distinguish the route of attention from the route of acquisition and provision. A useful advertisement may direct a customer to a retailer or service intermediary whose availability, terms or support differ from the provider's own offer. Obtain that arrangement's supported answer through MKT.11 and communicate the attainable next step. A media placement and a distribution agreement can involve the same organisation while requiring different contributions and observations.

#### MKT.3:4.3 - Construct a message whose inferred promise is supportable

Build the message around a recognizable situation and a supported contribution. Give the recipient enough context to understand why it may matter, why the claim deserves consideration and what to do next. Keep a consequential limitation with the claim it qualifies. A short invitation can link to details, but it must not depend on those details to reverse its main promise.

Check the actual expression in its intended format. A heading, illustration, category or omitted condition can imply more than the literal sentence. Compare what the recipient is likely to infer with the offer and supplier's actual ability. Replace an overstated implication or change the contribution through its responsible practice. Presenting an assisted trial as unattended automation changes the inferred offer even when the small print mentions assistance.

When an intermediary combines, omits or generates material, use [the intermediary application](#mktapplication2---app-mkt-media---keep-a-supportable-offer-through-a-changing-intermediary) to construct a supportable family of expressions with actual controls, observations and receiving work. Approval of separate elements or one preview does not qualify every permitted combination.

Adapt the explanation to the role without inventing different commitments. A purchaser may need scope and consideration, a user may need the required work, and an access authority may need the conditions of a trial. Each should be able to recover a compatible proposal. When an important distinction is unfamiliar, use a concrete comparison rather than more promotional adjectives.

#### MKT.3:4.4 - Make the invitation and its receiving work usable

Specify one proportionate next action and what follows it. Explain the information needed, an attainable way to provide it, the expected effort and timing, and who will respond. Provide an appropriate way to decline or defer. Do not request sensitive working material in a public reply when an agreed protected means is needed for the next stage.

Arrange the receiving contribution before distributing the invitation: whoever will receive and handle the replies, access to the necessary information, capacity, and a fallback when the proposed next step cannot occur. A message promising a consultation needs available consultations. If only a later place is available, state that timing and let the recipient decide whether it is still useful.

Test the response path in the form the recipient will encounter. An inaccessible form, missing appointment or unexplained account requirement can defeat an otherwise suitable message. [MKT.4](#mkt4---make-choice-and-acquisition-meaningful-and-feasible) develops the subsequent choice and acquisition; this method must at least make the offered transition possible.

#### MKT.3:4.5 - Observe the attempt without merging different answers

Before the attempt, decide which observations can answer the live question. Use each observation for the conclusion it can support. A single conversation can supply several of these observations.

| Observation | What it can support | What it does not establish by itself |
| --- | --- | --- |
| Delivery or display | The material reached an address or surface under the recorded conditions. | That the intended person noticed it. |
| Notice or attention | A specified person attended to some material. | That they understood the contribution and its limits. |
| Account of meaning | The recipient can describe the relevant proposal or distinguish its consequences. | That they prefer it, can acquire it or will benefit. |
| Reply, request or refusal | A particular response occurred, with its stated grounds when available. | The unstated reason for everyone else's silence. |
| Later action | The named appointment, acquisition or use occurred. | That the message caused it or the promised benefit followed. |

When the question concerns a change in how a person values the offer, compare their judgement on the feature or choice in question before and afterwards. Someone can buy as soon as a budget becomes available while holding the same opinion throughout. To attribute a change in judgement to the message, use the causal comparison in MKT.10.

Observe meaning by asking a fitting recipient to explain what would be supplied and what they would need to do, or by using another suitable direct task. Do not teach the missing explanation during the probe and then credit the original message with the repaired understanding. A friendly colleague familiar with the product can help with drafting but may not expose the intended audience's inference.

Retain the unit, denominator, period and selection conditions of any count. Distinguish ten replies from ten suitable recipients, and distinct recipients from repeated exposures. If two routes reach different populations at different times, their response rates do not isolate the effect of the route. Use [MKT.12](#mkt12---investigate-a-customer-or-market-question-for-a-decision) for a missing evidence question and MKT.10 when a causal contribution or cost comparison is needed. A bounded communication attempt does not automatically require either inquiry.

#### MKT.3:4.6 - Repair the connection indicated by the evidence

Locate the consequential mismatch. Evidence of delivery without meaningful attention can change the route or moment; an incorrect account of the promise can change its expression or positioning; a well-understood but unsuitable contribution can reopen the offer or audience; an attempted response blocked by access can change the response operation. Several failures can coexist. Investigate a consequential unknown rather than assigning every silence to the most convenient cause.

Continue, revise or stop at the scale the evidence supports. Retain working parts and change the failed connection. An informed refusal can settle the present invitation; repeated contact is not a remedy for an understood decision to decline. Return the selected route and expression, the feasible next action and, when the invitation has been made, the observed result and the limit on its interpretation to whoever will continue the work.

### MKT.3:5 - Archetypal Grounding

#### MKT.3:5.1 - An invitation to an assisted reporting trial

A provider can help an operations team map one approved file into a periodic report. A staff member at Sever has asked about reducing repeated entry. The provider wants to establish whether an approved sample and an operator's time can be available before offering a trial date. Its first draft says, “Automate your reporting; book a demo.” A purchaser reads that as a promise of unattended recurring reports.

The team changes the invitation to an assisted file-mapping trial for a periodic report. It states that the trial uses one approved sample, needs an operator for one agreed session and does not include continuous integration. The requested reply is whether those conditions can be met or which one needs discussion. A named person can receive the answer and offer an available session. A public upload is unnecessary; sample transfer will use the agreed means if the trial proceeds.

In a constructed probe, the provider uses requested email so contacts can clarify the conditions with colleagues before scheduling a session. It sends individually relevant invitations to eight contacts who have agreed to receive this information. Delivery is confirmed for six addresses. Four people send substantive replies: two say they can provide the required contributions, one needs access approval, and one declines because continuous integration is essential. Two intended recipients who discuss the message can explain the assisted scope. The remaining contacts' understanding and reasons for silence are unknown. Four substantive replies out of eight invitations describe this attempt; they do not establish market demand or a superior channel.

For the two offers of inputs and time, establish which opportunity each reply concerns and who can commit the customer’s work before promising a trial. Both replies could concern one trial. For two separately authorised trials, find appointments that the provider and the respective operators can keep. If each needs the same specialist for a separate session in the same hour, that hour supports only one. The provider can clarify the pending access condition and close the unsuitable invitation while retaining the offer’s qualification in later messages.

#### MKT.3:5.2 - Learning to recognize an altered promise

A team preparing messages repeatedly adds unsupported implications to a factual service description. An instructor uses [HCD.6.1](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd61---help-a-learner-discern-a-needed-distinction-in-practice): the learner compares the original with a promotional rewrite, decides what a recipient could reasonably expect from each and whether the change requires a correction. Enthusiasm can leave an undertaking intact. A new deadline, a guarantee of success or a promise of individual assistance can change what the provider owes. The examples make the consequential difference visible, such as assistance becoming a guarantee of independent success.

The instructor then changes a superficial cue and presents another pair, so success cannot depend solely on the word “guaranteed.” The learner must explain the consequence for this offer. Producing the exercise is different from demonstrating that the learner can make the distinction; success here does not establish general immunity to persuasion, retention or transfer to every kind of message. When no learning problem exists, a competent author can simply correct the expression.

### MKT.3:6 - Bias-Annotation

Teams can overvalue the channel they know, treat every reply as interest, or attribute silence to insufficient pressure. Start with a response that would change a real decision and include informed refusal among useful outcomes. Existing familiarity, prior contact and self-selection can all help an invitation work; preserve those conditions when interpreting the attempt.

### MKT.3:7 - Conformance Checklist

- The receiving situation and the useful response are specific enough to select an appropriate audience and route.
- The message's material implications agree with the supported offer and its conditions.
- A recipient can take, decline or defer the proposed step, and someone can receive the result.
- Delivery, attention, understanding, response and later action remain distinct.
- Observations retain their unit, period, selection and interpretive limits.
- Continuation addresses the supported mismatch or an explicit unknown.

### MKT.3:8 - Common Anti-Patterns and How to Avoid Them

| Misuse | Repair |
| --- | --- |
| Select a popular platform before identifying a receiving situation. | Compare where the intended recipients can encounter and use this invitation. |
| Hide a material qualification behind an attractive main claim. | Repair the inferred promise where the expectation is formed. |
| Count any click as demand or meaningful understanding. | Obtain the observation needed for the actual decision. |
| Increase distribution while replies remain unanswered. | Restore the receiving work or reduce the invitation to available capacity. |
| Treat nonresponse as an informed refusal or permission to keep contacting. | Preserve the unknown and the applicable conditions of further contact. |

### MKT.3:9 - Consequences

Attention can lead to a useful, serviceable continuation instead of an unexamined count. The work can reveal an unsuitable audience, offer or route early. Preparation and observing meaning take effort, and a small attempt leaves population and causal questions open. A direct requested communication remains appropriate when those uncertainties do not matter.

### MKT.3:10 - Architectural Rationale

Communication connects recipients in their working situations with a proposed contribution and a possible action. The connection fails in different places, so one exposure measure cannot govern all repairs. Keeping the receiving work inside the construction prevents an invitation from creating a promise that no one can honour.

The method can be used for one message or for repeated communication. Neither use requires a universal sequence of stages: a recipient can ask for details, introduce another responsible party, return later or decline. The continuation follows that response and the supported offer.

### MKT.3:11 - SoTA-Echoing

For intelligibility, **adapt** the alternatives-and-value construction in [Dunford's positioning guide, 2021](https://aprildunford.substack.com/p/a-quickstart-guide-to-positioning), with the [2025 distinction between preference and exclusion](https://aprildunford.substack.com/p/value-vs-objection-handling). It improves message construction when a familiar category implies an unavailable capability. It does not select a universally best channel or establish that an intelligible message causes acquisition; an existing suitable explanation is cheaper when the comparison is settled.

For the teachable distinction in §5.2, **adapt** the original-versus-promotional-rewrite contrast in [the source discussion](https://ailev.livejournal.com/1738906.html), using HCD.6.1's developed construction and action-changing second example. This gives a bounded learning task instead of promising a fixed number of repetitions or general resistance to influence. Reconsider the exercise when the mistake the learner makes or receiving use changes.

For the whole communication attempt, **synthesize** these contributions with MKT.12's decision-specific evidence and the actual response operation. A distribution-only account leaves meaning and continuation unanswered. The additional work is warranted when either can change the result.

### MKT.3:12 - Relations

MKT.1 supplies the receiving situation; MKT.2 supplies the supported offer; MKT.4 receives a possible choice or acquisition. MKT.6 can establish a useful result before a definite invitation. MKT.12 supplies missing evidence, while MKT.10 addresses causal contribution and cost. MKT.11 can change what the receiving team can promise, and MKT.14 can combine common preparation with different invitations to named organisations.

HCD.6.1 explains how to teach a learner to discern a distinction they need. Communication does not establish the learner's capability, the operational result or a customer's later benefit.

### MKT.3:End


## MKT.4 - Make Choice and Acquisition Meaningful and Feasible

> **Type:** Marketing Method pattern
> **Status:** Stable

### MKT.4:1 - Problem frame

Use this pattern when a customer is considering an offer but cannot yet compare it meaningfully, make an authorised choice, arrange the transition or complete acquisition under the stated conditions. Interest may be present while an operator, payer or access authority still needs a different answer.

The useful result is an understood and attainable next choice: acquire on known terms, try a bounded option, revise the proposal, defer with a meaningful return condition or decline. The result is useful when the participants responsible for the next step can act on it; a completed purchase is one possible outcome.

The intended reader can explain the offer and coordinate with the parties responsible for supply and exchange. Start with a sufficiently qualified offer through [MKT.2](#mkt2---construct-and-test-an-offer-and-its-positioning) or an existing equivalent. If a routine understood purchase can proceed, use its ordinary route. An already completed acquisition whose use is failing belongs with the service, capability or operating practice responsible for the missing result.

### MKT.4:2 - Problem

A sales process can label someone as interested, qualified or ready while the actual decision remains blocked. More persuasion does not provide a missing budget, authority, access approval or feasible transition. Conversely, an unsuitable offer can be treated as though it merely needs less friction.

Recover the live choices and what each requires. Help the customer understand and obtain a suitable option while keeping a meaningful refusal available. Change the proposal when the problem lies in what is offered.

### MKT.4:3 - Forces

| Tension | Practical consequence |
| --- | --- |
| A provider seeks acquisition; the customer has its own alternatives. | Judge whether the next choice is understood and suitable, not only whether it increases conversion. |
| Responsibility for use, payment and permission can lie with different participants. | Recover the required contributions and the authority each participant holds without assuming one contact speaks for all. |
| Reducing unnecessary effort helps action; some checks protect a real interest. | Remove a needless step only after identifying what it was meant to establish. |
| A limited trial can reduce uncertainty; it creates obligations and work. | Bound its purpose, cost, data, support and end before it begins. |
| An immediate decision can be valuable; readiness may depend on another event. | Supply a useful deferral or refusal instead of manufacturing urgency. |

### MKT.4:4 - Solution

#### MKT.4:4.1 - Recover the actual decision and its participants

Ask what is being decided now: whether to investigate, compare alternatives, obtain permission, try, contract, pay, start use or continue an existing arrangement. Recover the relevant participants, what each can decide and what information or contribution they need. A sequence recorded in a CRM is a proposed or reported account; check the actual case before acting on it.

Establish which decision is still open and what the buyer has already done. For a first purchase, the current terms and an available approval may settle what can happen next. To report that an order was placed, look for evidence of that transaction. “We are ready” can mean that a user likes the demonstration while purchasing has not seen the terms. Preserve the user's interest and find out what purchasing still needs to review and decide. Do not invent a stage for an unknown condition.

Define the attainable alternatives, including continuing the current way, another supplier, a narrower contribution and no action now. Investigate the reason for uncertainty when it can change the next move. [MKT.12](#mkt12---investigate-a-customer-or-market-question-for-a-decision) supplies a choice-history inquiry when the reported obstacle is not yet understood.

If a reseller, agent or platform participates, establish the actual counterpart for this acquisition and who can make the consequential commitment. Separate the intermediary's upstream decision from the final customer's choice. An intermediary able to change a placement or collect payment may lack authority to change delivery, activation or support. Obtain the competent party's answer through MKT.11 before presenting a negotiated condition as available.

#### MKT.4:4.2 - Locate the condition that changes the next choice

Distinguish the following difficulties before proposing a remedy:

| Observed difficulty | What to establish | Useful response |
| --- | --- | --- |
| The recipient cannot interpret the proposal. | What result, cost, required work or limit they currently infer. | Explain or repair the offer; return to MKT.2 if its content is inconsistent. |
| The understood offer is unattractive or unsuitable. | Which result, alternative or burden makes it so. | Change the contribution or terms, offer another appropriate option, or accept refusal. |
| Someone cannot make the required commitment. | The missing budget, authority, access or other contribution. | Obtain the competent participant's answer or retain a conditional hold. |
| Transition disrupts valued current work. | What must be preserved, moved, learned or recovered on failure. | Construct a feasible transition with its responsible suppliers. |
| The chosen acquisition cannot be completed. | The actual failure in quotation, contracting, payment, scheduling or access. | Repair that operation without repeating an already sufficient choice. |

These conditions can coexist. Resolve one without claiming that the others have disappeared. A missing permission may prevent a trial even after its value and price are understood.

#### MKT.4:4.3 - Make comparison and terms usable

Put the live options on a comparable basis: the useful contribution, prerequisites, total relevant consideration, customer effort, timing, support and important exposure. Explain what changes if an option is declined or deferred. Do not count an unsupported future function as part of today's available alternative.

Establish what the participants understand about the option in their own situation: what they expect to receive, what they must provide, what could fail and which choice they can make. An existing decision and its stated grounds may already show how they understood a condition. Invite them to explain it in their own words when a material interpretation is still uncertain or their response is part of the assignment. Correct a consequential misunderstanding before relying on the decision. A customer can understand the offer and still prefer an alternative.

Use [ECO.3](../ECONOMIC-REASONING-AND-COORDINATION-PRINCIPLES-FRAMEWORK.md#eco3---discover-an-exchange-between-different-plans) to construct who gives what to whom, when and under which conditions. Use [ECO.5](../ECONOMIC-REASONING-AND-COORDINATION-PRINCIPLES-FRAMEWORK.md#eco5---choose-exchange-terms-for-private-information-and-effort) for a consequential choice among terms such as a limited trial, staged consideration or supported warranty when information and later effort differ. Obtain a competent legal or other specialist result when the relied-on condition requires it. Marketing coordination does not create that authority.

Where people disagree about the intended result, return the disagreement to the offer rather than concealing it in acquisition language. A purchaser's lower price and an operator's required support can be reconciled by a smaller scope, supplied by another arrangement or remain incompatible. The customer need not accept the provider's preferred compromise.

##### MKT.4:4.3.1 - Choose how to work on the criteria

Recover the result each criterion protects, who judges it, its importance and the grounds for comparing the options. Keep three judgements separate: importance to the customer, this offering's fit and another option's fit. Being better than a competitor does not establish adequacy. Include keeping the current arrangement and another way of doing the work among the alternatives.

Enter through the customer's actual question. An experienced buyer may already have criteria and reasonably want to discuss them before describing needs. Examine how those criteria serve the work; do not insist on restarting a discovery script. A screening condition may exclude an offer from one small purchase or from all future consideration. If the exclusion is justified and no worthwhile attainable change is available, accept it. When a consequential exclusion rests on a mistaken comparison or a revisable preference, ask the responsible buyer whether its basis can be examined. A seller's interest supplies no permission to bypass a binding condition.

Choose the work from what is missing:

| Situation | Useful move and its result |
| --- | --- |
| A useful need has been established but is absent from the comparison. | Derive a criterion from that need: what would distinguish an adequate result, under which conditions, and how could the customer judge it? Use an applicable criterion already agreed. Seek the affected parties’ judgement where the need or its meaning remains open. To adopt a new criterion, follow the decision and consultation arrangements for that choice. |
| An important criterion is understood and an option meets it. | Make its warranted importance and that option's fit inspectable. Carry the same meaning and evidence into the later decision; repetition of a product claim is insufficient. |
| A potentially consequential difference receives little attention. | Find out whether it was never considered or deliberately set aside. Examine the relevant consequence and evidence. Restore its importance only if that changes a justified comparison; retain the customer's reason for setting it aside when that reason still holds. |
| An important criterion is not met by the present offering. | Establish whether a different comparison or provision can meet the receiving need. Use the alternatives below; retain another provider, deferral and refusal as possible answers. |

These are alternatives that can combine. They have no compulsory order. Start with a consequential question that is both answerable and worth answering. Promoting a seller's strongest attribute has no value when it does not matter in the customer's work.

For an important criterion the present offer does not meet, examine four different ways forward:

| Way forward | Construction | Limit that changes the answer |
| --- | --- | --- |
| **Change relative importance** | Establish another actual consequence and let the customer compare its importance with the original one. For example, an available adequate service may matter more than an extra feature whose benefit would arrive too late. | The original consequence remains in the comparison. A preferred advantage cannot cancel a protected minimum. |
| **Clarify or revise the criterion's meaning** | Recover the use behind the label. “Easy to use” might concern first setup, ordinary operation, correction or available support. Define the relevant distinction, make the evidence judgeable and return to its importance. | The new meaning needs the customer's grounds and agreement where it changes the comparison. Relabelling an unmet condition as a strength does not meet it. |
| **Compare an acceptable trade-off** | Show which combinations are attainable and what each gives up. Compare the same consequences for the affected parties; ask who can accept the sacrifice. | Compare the cost of satisfying both needs where possible. Incompatible protected conditions require changed provision or a stop. |
| **Change how the result is supplied** | Construct another configuration, supplier, sequence or support arrangement that could meet the need. For example, local stock with replenishment can change the relation between manufacturing lead time and availability. | Obtain the supplying practices' answer about the whole arrangement, including resources, responsibilities and operating conditions, before presenting it as available. |

Often two moves are needed: clarifying “availability” can expose a provision problem; comparing a different configuration can reveal a permissible trade-off. Ask which move changes the next decision and carry its result into that decision. Stop when the available comparison is sufficient. Unresolved supply remains an explicit condition.

[PSDA.5](../DECISION-DESIGN-PRINCIPLES-FRAMEWORK.md#psda5---generate-decision-alternatives) supplies alternative construction where needed; [PSDA.6](../DECISION-DESIGN-PRINCIPLES-FRAMEWORK.md#psda6---represent-values-and-trade-offs) and PSDA.8 develop a disputed criterion or consequential trade-off. Use their substantive result in this choice. The repertoire above selects the needed work; it does not qualify technical performance, create a measurement scale or confer authority to revise a requirement.

##### MKT.4:4.3.2 - Prepare and revise a negotiable proposal

Use negotiation when the parties have some common basis for exchange, different interests over limited contributions, and discretion to change relevant terms. A ready acceptable purchase can proceed. Without a shared worthwhile possibility, more concessions need not produce one. Without discretion, obtain the appropriate decision or state the fixed terms.

First prepare what can be offered. Recover the customer's priorities from the comparison, including the need behind a stated position. A request for earlier delivery may concern the date work must start, a funding condition or an assumed transition time; these lead to different proposals. Ask rather than choosing the convenient explanation. Obtain economic, operating and other competent answers for terms whose effects are uncertain.

Keep distinct the outcome sought, the changes the representative may authorize, and the boundary beyond which an exchange is not worth accepting compared with an attainable alternative. Recover that alternative with the responsible party; it must be something they can actually do. Authorization to discount is not proof that every authorized price is economically acceptable. The customer has its own comparison and authority, which a seller's estimate cannot settle.

Use known needs, available competing offers and the consequences of rejection to select a realistic opening and a working range of proposals. A hoped-for maximum may be implausible; the largest allowed concession need not be offered. Too ambitious an opening can make a useful proposal unworthy of further attention; an unnecessarily low one can consume room to meet a later consequential need. These are reasons to prepare, not a formula for discovering the other party's limit. Keep an uncertain expectation uncertain.

Construct complete packages across issues when their values differ. The customer may prefer specialist installation or supported learning to a price reduction, while the provider may be able to supply that contribution for less than the revenue forgone through the discount. A smaller initial scope can offer another acceptable combination. Establish each party's comparison separately. Compare participation and actual provision through ECO.3/5. For each package, include the reciprocal contribution, timing, conditions and full support demand. Check concessions together: two individually affordable promises can consume the same scarce hours. Tie a conditional service to the condition it requires, such as operation by prepared people; confirm that the customer can supply its part.

During the exchange, explain the proposal and inquire into the response. Show that a concern is understood without claiming agreement. Revise the part whose grounds have changed, then compare the whole revised package with the protected conditions and feasible alternatives. A new request outside discretion returns to the responsible owner; it is not a promise awaiting later approval. Pause, narrow, change counterparties or decline when no supported package is mutually acceptable.

Use the size and timing of revisions deliberately, but do not treat smaller successive concessions as proof of anyone's true boundary. Avoid trading away a condition merely to keep the conversation moving. Record and resolve consequential ambiguities while they can still change the decision: per unit versus per order, help available versus help included, a target date versus a committed date.

Return the understood proposed package to the parties who can accept and supply it. Their commitments, the resulting contract or order and later performance are distinct results. Pass the agreed terms and remaining conditions to §§4.4–4.5. A material impossibility should be raised when discovered; waiting for a supposedly correct negotiating stage only increases wasted work.

#### MKT.4:4.4 - Construct the transition or bounded trial

Identify what must change from the current situation to usable supply: data or material preparation, access, handover, scheduling, installation, human learning, customer work and support. Ask which of these must precede use, which can occur independently and which share a scarce resource. Assign an attainable next action and receiving result; do not merely list departments.

Preserve valued current work until the selected change supports replacing it. The needed arrangement can be a parallel limited use, a staged switch, a smaller scope or continuation of the existing service. Its suitability depends on the actual service and constraints; a generic “free trial” does not decide them.

For a trial, state the unresolved question, permitted work and data, responsible participants, resource limit, observation, end and next choice. The trial should be able to return an unfavourable or inconclusive answer. Agree any continuing obligations explicitly instead of treating participation as an indefinite commitment. If the required preparation or safe return cannot be supplied, revise the proposed trial or stop it.

Use the supplying practices the trial needs: engineering for a changed technical arrangement, Operations for executable work and capacity, OCE for organisational changes, HCD for needed human capability. For a missing result, send the relevant supplier a bounded request such as “establish whether this permitted sample can be processed and inspected in the trial window”. Consume the returned condition in the choice. A promised later answer does not satisfy the current prerequisite.

#### MKT.4:4.5 - Complete the selected action and pass on what was agreed

When a suitable option is understood and its necessary conditions hold, make the selected action possible through the ordinary acquisition route. Supply the correct quotation, authorisation contact, payment or scheduling step and confirmation of the actual result. Remove a duplicate request when the needed fact is already available and usable.

Pass the delivery recipient the contribution and terms actually selected: scope, conditions, customer and provider work, timing, support and unresolved matters. Confirm that the recipient can use that information. A booked call is not a contract; an order is not delivery; payment is not achieved usefulness. Preserve these distinctions where they change what follows.

If the customer declines, record only the useful reason and permitted future contact condition, if any. If a decision is deferred, state the event or missing result that could reopen it. A purchasing window may warrant a later return; an unsuitable contribution requires a changed offer. Repeated reminders do not supply either change.

#### MKT.4:4.6 - Reopen the affected choice when conditions change

Check a newly changed prerequisite before acting on a previously valid choice. A different price, unavailable support, revised access rule or altered customer goal can require renewed comparison or agreement. Preserve valid decisions and fulfilled obligations; a new promotional programme does not cancel an existing supply commitment.

Trace a difficulty back to the work that produced it. A promise may be clear in the offer and misleading in the invitation used by one channel. Repair the invitation there. If the offer itself invites an interpretation that the provider cannot supply, revisit it through MKT.2. A difference between customer situations may change the grouping in [MKT.1](#mkt1---qualify-a-market-problem-and-differences-between-customers). A local payment-system failure goes to its operating owner. Recurrence helps locate the defect when its source is still open.

### MKT.4:5 - Archetypal Grounding

#### MKT.4:5.1 - A user wants the trial; the organisation is not yet ready

In a stipulated Vector case, a reporting operator understands the bounded file-mapping offer from MKT.2. Purchasing can decide only at the next spending window, and the access owner has not approved a sample. Calling the organisation ready would hide two independent conditions.

The marketer explains the fixed trial scope and its end to purchasing, asks the access owner for the permitted-sample decision, and obtains the service owner's available window. The sample decision and purchasing preparation can proceed independently, but actual use requires both the agreed acquisition conditions and permitted data. The operator keeps the existing reporting procedure until the trial supplies an inspected alternative.

The first useful result is a conditional, scheduled choice with known recipients and return conditions. Once the conditions are met, the parties can place and accept the order. If the existing agreement makes the final favourable answer itself the event that activates the order, establish that event. Pass the agreed scope to the service owner when the order takes effect. If a prerequisite remains unmet and the order has yet to take effect, the marketer can offer a feasible later window or accept no trial now. A higher response rate to reminders would not settle the missing conditions.

#### MKT.4:5.2 - Change access after apparent agreement

Suppose the access owner permits a substitute sample. Establish which source properties the trial must cover. A qualified test over the complete admitted format can settle a compatibility question if Vector’s input satisfies that format. Where a feature that matters to Vector could be missing, the demonstration establishes only what it exercised. A separately commissioned test of Vector’s own file requires access to that file. Explain the available result and return the outstanding access decision to its owner.

In a routine consumer repair, the same person may choose, pay and bring the item. A clear quotation, attainable appointment and understood limits may be enough. Requiring separate stakeholder records, a new research study or a trial would make an already meaningful choice harder.

#### MKT.4:5.3 - A criterion changes the choice of work

A constructed warehouse case starts with two scanners compared by nominal scan speed. Dispatch staff explain that the consequential difficulty is correcting identifiers before the vehicle leaves. The supplier first asks how that work is performed and which sample would expose a wrong identifier. This develops a previously omitted criterion. It does not establish that any scanner prevents the error.

The buyer already values dependable support. The supplier makes the proposed response, its scope and available provider inspectable and asks whether the same meaning will be used by the purchasing group. This strengthens an existing justified criterion. A competing device is faster in a demonstration; whether that matters depends on the actual dispatch work, including correction and downtime. When the buyer has already tested speed and found both devices adequate, another pitch about speed contributes nothing.

A separate requirement now defeats the proposed arrangement: the warehouse needs replacement consumables within twelve hours, while the supplier's replenishment takes forty-eight. The customer explains that this is a protected continuity condition. Raising the importance of price or calling forty-eight hours “fast” does not resolve it. A proposed local stock becomes worth examining because the need concerns usable availability, rather than every delivery's travel time.

Operations returns a conditional stock-and-replenishment arrangement with the included demand, reorder trigger, responsibility and storage conditions. The customer must supply suitable storage and an assigned stock check. Check that stock and supply together can meet the twelve-hour limit for the promised demand. Compare this option with an alternative provider that can deliver within twelve hours and with retaining the current system. If the customer can and chooses to supply the stock work, the option can proceed to actual commitments. If storage is unavailable, the arrangement remains unavailable: retain the other alternatives. Clarification selected a different provision question; the resulting proposal did not create its own prerequisites.

#### MKT.4:5.4 - Two allowed concessions exceed the whole support capacity

In a constructed negotiation, a provider seeks €12,000 for a base implementation using twelve specialist hours. Its representative may offer the base down to €10,500, but the supplied economic comparison puts the acceptable lower boundary at €10,800 under the base conditions. The authorized minimum is therefore not the working lower boundary. The proposed customer use and available alternatives supply reasons to discuss the opening; they do not guarantee acceptance.

The customer asks for operator training and data migration. Each takes six additional hours from the same specialist. Twenty hours are allocated for the whole implementation in the required window. Each addition fits alone at eighteen hours; both need twenty-four. A list of permitted concessions would conceal that incompatibility.

The provider qualifies two complete packages: training with customer-supplied prepared data, or migration with an already qualified customer trainer. Price, economic acceptability, schedule and responsibilities are checked for each package; the base price boundary is not silently reused for changed work. The customer has no qualified trainer, but its data owner can supply the prepared data. The parties therefore compare the training package, priced at an accepted €11,400, with other suppliers and deferral. The customer authorizes that package and reserves operator time; the provider commits the eighteen hours. These are stipulated decisions, not an estimate of market willingness to pay.

If the data owner then cannot supply the data, retain the explained training need and reopen the package. Adding the six migration hours exceeds the allocated capacity. Obtain another qualified contribution, agree different timing or scope, or defer. Neither the customer's enthusiasm nor the seller's discount authority supplies those hours.

### MKT.4:6 - Bias-Annotation

A conversion target can encourage treating informed refusal as failure or hiding customer effort in a low initial price. Inspect whether the proposed improvement changes the customer's ability to choose and obtain a useful contribution, rather than only their likelihood of proceeding. Likewise, one enthusiastic contact can bias the account of organisational readiness; recover the other decisive conditions.

### MKT.4:7 - Conformance Checklist

- The current decision, relevant participants and attainable alternatives are known or explicitly limited.
- Misunderstanding, unsuitability, unavailable authority or resources, transition difficulty and operational failure receive distinct responses.
- The selected criterion work follows the customer's actual grounds; changed meaning or importance does not waive a protected condition.
- Negotiable packages distinguish aspiration, discretion and acceptability, and their contributions remain jointly available.
- Consequential terms, effort, timing and limits are understandable before the action that relies on them.
- A trial has a question, bounded arrangement, end and honest continuation or refusal.
- The next action is attainable. For a decision to decline or defer, the party entitled to make that decision can act on the answer. For an order that has taken effect, its terms reach the parties responsible for delivery.
- Changed conditions reopen the dependent choice without erasing unaffected work or existing obligations.

### MKT.4:8 - Common Anti-Patterns and How to Avoid Them

| Misuse | Repair |
| --- | --- |
| Interpret every delay as a need for more persuasion. | Identify the unanswered condition and its competent owner. |
| Make a trial easy to enter by hiding the work needed to use or end it. | Explain the preparation, support, end and next decision with the offer. |
| Optimise a checkout while the offer promises an unavailable service. | Repair or reduce the proposal before improving acquisition. |
| Require every customer to traverse every sales stage. | Use the live prerequisites and skip a question already answered sufficiently. |

### MKT.4:9 - Consequences

The provider can distinguish a useful acquisition from mere progression through a sales system. The customer can receive a clearer comparison and a feasible transition, including a legitimate decision not to proceed. Coordination may slow an apparent quick sale while avoiding an unsupported commitment; ordinary adequate purchases remain light.

### MKT.4:10 - Architectural Rationale

Buying is work in its own right. Its result and prerequisites differ from performing the activity for which a product is acquired. This method therefore connects understanding, choice, commitment, transition and operational completion while permitting different orders and sufficient early stops.

ECO.3/5 explain the exchange and its terms; the supplying practices establish their contributions. The marketing method keeps those results usable by whoever has the authority to choose. It does not take over contracting authority, technical delivery or the customer's subsequent use.

### MKT.4:11 - SoTA-Echoing

For understanding a stalled choice, **adapt** the [Christensen Institute's current JTBD account](https://www.christenseninstitute.org/theory/jobs-to-be-done/): recover circumstances and transition rather than infer the decision from product attributes alone. This changes §§4.1–4.4. A less costly alternative is repairing a known operational obstacle directly; retain it when the obstacle is already established. Narrative inquiry costs more and is justified when the explanation could change the offer or transition. The source's case stories are not causal estimates of this method's effect. Reopen the explanation when contrasting choices defeat it.

For making a choice attainable, **adopt** ECO.3/5's developed comparisons of separate plans, terms and actual alternatives. Compared with treating every delay as friction, this adds explicit attention to contributions and protections that a step serves. The gain is a usable conditional choice; the cost is coordinating answers from parties that may disagree or be unavailable. Legal validity of the proposed terms requires its own competent result.

The criterion repertoire in §4.3.1 adapts Rackham's historical *Major Account Sales Strategy*, Chapters 4–5. It preserves the outer choice of criterion work and the four ways to address a crucial unmet criterion; it changes the author's commercial selection pressure by requiring the customer's relevant grounds and attainable provision. Compared with an unstructured list of product strengths, it explains which work a comparison needs. That preparation is unnecessary when the criteria and available choice are already sufficient.

Chapter 7's range preparation and differently valued concessions inform §4.3.2. [Harvard's Program on Negotiation](https://www.pon.harvard.edu/daily/batna/manage-the-tension-between-claiming-and-creating-value-nb/) distinguishes the attainable alternative, reservation boundary and aspiration. The receiving method also separates authority and joint provision. This adds preparation and supplier coordination; use ordinary fixed terms when they suffice. A sequence of decreasing concessions may signal a boundary, but is not proof of that boundary or a universally effective tactic. Reopen a package when a relevant alternative, discretion, cost or supply condition changes.

### MKT.4:12 - Relations

[MKT.2](#mkt2---construct-and-test-an-offer-and-its-positioning) supplies the coherent proposal and receives misunderstanding or unsuitable scope. [MKT.12](#mkt12---investigate-a-customer-or-market-question-for-a-decision) investigates an unresolved choice question. [MKT.1](#mkt1---qualify-a-market-problem-and-differences-between-customers) receives a recurring difference that changes target selection.

MKT.6 addresses help in obtaining the useful result after or alongside acquisition; MKT.7 addresses continuation and ending relationships. MKT.11 coordinates promises and delivery, and MKT.14 can encompass several such choices within a programme of work with named organisations. One participant's progress does not advance every opportunity in that programme.

### MKT.4:End


## MKT.5 - Develop and Align a Customer Experience Concept

> **Type:** Marketing Method pattern
> **Status:** Stable

### MKT.5:1 - Problem frame

Use this pattern when the way customers encounter a product or service is inconsistent with the intended relationship or promise, or when several contributors need a shared concept for a new experience. Examples include an offer of independent use that requires repeated staff intervention, a reassuring message followed by an unexplained wait, or a useful service made exhausting by its arrangements.

The result is an explicit experience concept connected to feasible conditions of use, communication, environment, interfaces and people's work, together with a way to discover whether the intended response occurs. An experience concept describes the character of the experience sought in the customer's situation, such as calm independent completion with attainable help. The provider can arrange contributing conditions; the customer's felt response remains a separate result to investigate.

The intended reader can describe the customer's activity and obtain design and operating contributions. When a known defect has a local remedy and the connected arrangements still work, that remedy can suffice. For example, correct a wrong opening time. Specialist design remains with the responsible practice.

### MKT.5:2 - Problem

Teams often replace an experience concept with “make customers happy,” a drawing of contacts, or a list of interface improvements. None determines what kind of experience is useful in the person's wider activity or whether the conditions can produce a coherent encounter. A polished interface can coexist with contradictory terms, unavailable assistance or incentives that defeat the promise.

Develop a specific concept from the customer's context, connect it to the whole relevant arrangement, and resolve contradictions through the responsible contributors. Separate the intended conditions, their actual performance, the person's response and the usefulness of the result.

### MKT.5:3 - Forces

| Tension | Required distinction |
| --- | --- |
| The provider needs a coherent direction; customers differ. | A concept for a stated situation, with relevant variation, rather than a universal desired feeling. |
| Memorable experiences can attract attention; ordinary use may need little attention. | Appropriate intensity and effort rather than constant stimulation. |
| Several organisations shape an encounter. | Conditions this provider can change, conditions it can coordinate and conditions outside its influence. |
| A local improvement can move effort elsewhere. | The consequence for the customer's activity and the other contributors. |
| Positive feelings, useful outcomes and satisfaction can accompany each other. | Separate questions and observations for each claim. |

### MKT.5:4 - Solution

#### MKT.5:4.1 - Recover the customer's wider activity and relevant expectations

Start before the provider's first contact. Ask what the customer is trying to accomplish, which other activities compete for attention or resources, what preparation and other services are involved, and what happens after this contribution. Recover the conditions that could change the concept: urgency, access, prior experience, uncertainty, the need for independence or help, and the consequences of failure. Investigate these as practical differences, not demographic stereotypes.

Use qualified existing evidence where it is sufficient. [MKT.12](#mkt12---investigate-a-customer-or-market-question-for-a-decision) can help resolve a consequential unknown about activity, expectations or experience. Specify whose account, which occasion and what time of recall it concerns. A survey after a whole service can answer a different question from a report during one encounter; neither automatically reconstructs the other.

Choose the reach needed for this decision. Include the other people, providers and customer work that can defeat the proposed experience. Do not attempt to map a person's whole life when only a few connections matter. Retain differences between a first encounter and familiar repeated use when they change what explanation or help is needed.

#### MKT.5:4.2 - Construct and compare concrete experience concepts

Describe the intended character of the encounter in ordinary terms and explain its value in the receiving activity. “Calm independent completion, with a visible way to obtain help” selects a different arrangement from “guided exploration with frequent discussion.” Both are more useful for design than “excellent experience.” An ordinary reliable transaction can be the appropriate concept; exceptional intensity is not an improvement by itself.

For an unresolved choice, develop any materially different options needed for comparison. For each, describe a plausible encounter from the customer's position: what they would notice, understand, do, wait for, rely on and encounter if something went wrong. This short account exposes the conditions the concept requires. It also distinguishes a desired experience from a list of brand attributes or a provider's internal process.

Compare the alternatives against the customer's relevant expectations, useful result, effort and tolerable uncertainty, together with the provider's ability and constraints. Decide which differences warrant distinct arrangements. A single concept can allow both self-service and requested help; it cannot honestly promise independence if every case needs an operator to complete submission. If alternatives remain uncertain, choose a bounded comparison that can change the decision rather than declaring one idea universally preferable.

#### MKT.5:4.3 - Connect the concept to conditions throughout the encounter

Use the account of the proposed encounter in §4.2 to identify the conditions each contribution must supply.

| Contribution | Construction question |
| --- | --- |
| Product or service result | What must work for the person, and what remains their own work? |
| Physical and digital environment | What access, privacy, orientation and resources does this encounter require? |
| Message and promise | What expectations are created before and during use, including qualifications and timing? |
| Interface and information | What can the person perceive, understand, control and recover from at the needed moment? |
| Actions and support | Who helps, decides, responds or resolves an exception, under which conditions? |
| Organisation and partners | What assignment, capacity, incentives and partner contributions make those actions sustainable? |

For each consequential condition, distinguish an existing capability from a proposed change. Name who can supply or decide it and what result is needed. [SYSE.2](../Engineering%20DPF%20Suite/SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse2---develop-linked-use-and-system-concepts) develops compatible use and system concepts; [SYSE.8](../Engineering%20DPF%20Suite/SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse8---develop-an-integrated-offering-and-provider-concept-for-using-an-engineered-result) joins an offering with its actual or intended providers. Use these concepts to identify a candidate arrangement and the conditions or contributions still needed to make it feasible.

When a contribution is missing, give the responsible practice a concrete request. “Enable the customer to save an incomplete application and resume it with its previous answers” is a design request with a recognizable use. “Be more empathetic” does not establish the interface, staff ability or available time. Use Operations for the work to be performed, HCD when a person needs to develop a capability, and organisation change when assignments or enabling conditions must change. Marketing coordinates the experience question and consumes those results.

#### MKT.5:4.4 - Find contradictions and select a feasible repair

Follow the proposed encounter through the conditions the offer permits. Try a variation when a plausible change could make the customer expect something the service cannot supply. A common rule can also establish that the parts agree throughout the required range. Compare what each part leads the customer to expect with what the next part actually permits. Look for incompatible demands: a message invites speed while an irreversible choice needs consideration, the interface offers help outside support hours, or an operator is rewarded for ending a call before resolving the issue.

Trace a contradiction to the condition that produces it. Compare feasible repairs, including changing the promise, changing the product or operation, narrowing the circumstances served, or offering a different form of help. Include effects on other customers, staff work and already made commitments. Moving waiting time from a queue into repeated customer calls is not automatically an improvement.

Identify who can supply each required change. Use an agreement already in force or seek the agreement still needed. Update promises to cover what the providers can deliver under the agreed conditions. A concept can remain a useful proposal while a provider contribution is unresolved, but it must not be advertised as an available experience. If a limited arrangement can be supplied now, state its limits and preserve the wider concept as a separate possibility. MKT.11 governs coordination when several promises and contributors must be reconciled.

#### MKT.5:4.5 - Test the arrangement and investigate the response separately

Select a proportionate use of the arrangement that can expose its live uncertainty. A walkthrough can reveal a missing action or contradiction; a prototype can test understanding and interaction; actual service performance can reveal waiting, support and coordination failures. State which conditions are represented and which remain simulated. A script or prototype does not establish that an operating team can sustain the service.

When the commission includes assessment of a particular experience, establish whether the planned conditions occurred and what the customer experienced. For calm independent completion, relevant observations might include completion under the intended help conditions, points where help was sought, and the person’s account at the moments the question concerns. Completion alone leaves calmness open. A report of calmness leaves correct completion open.

Keep usefulness, effort, experience and later evaluation distinct where they matter. A demanding training session may be useful without being pleasant throughout. A pleasant contact may fail to solve the problem. If a causal claim about the intervention is needed, MKT.10 addresses that question; a satisfied participant after a trial is not sufficient evidence of causation or broad suitability.

#### MKT.5:4.6 - Revise the concept or its conditions from the result

Compare the intended encounter with the observed arrangement and response. If the conditions were not supplied, obtain or revise them before blaming the concept. If the arrangement worked but the intended response did not occur, investigate the context or assumption linking the conditions to that response. If the desired response occurred but the useful result failed, establish which condition failed and what the provider had promised. Correct the contribution when changing it can address that failure. An external cancellation may leave effective registration worth keeping.

For a commission to design the experience, return the concept, the provider’s feasible arrangements and a way to investigate the intended experience. For an assessment of an encounter that took place, return the observations and their bearing on that concept. Preserve the interval the customer is being asked about. A response during one contact may be compatible with very different experiences of the visit as a whole. Reopen the affected construction when the audience, channel, access or provision changes. MKT.8 can help locate that connection.

### MKT.5:5 - Archetypal Grounding

#### MKT.5:5.1 - Calm self-service with an unavoidable telephone call

Consider a constructed registration service used by working adults, often outside daytime support hours. Its message promises calm independent registration. The form can be saved, but final submission requires an operator's telephone call. Automated reminders say “Act now” even when no deadline is near. Operators are measured mainly by call duration and tend to close calls before resolving unusual cases.

The team first recovers the wider activity: registrants are arranging participation around work and need to know whether they have completed the required step. Two candidate concepts are considered: independent completion for ordinary cases with requested help, and scheduled guided registration. The first fits the ordinary situation if eligibility can be resolved without a mandatory call; the second remains useful for cases requiring assistance.

The selected arrangement lets an ordinary eligible person submit and receive a clear confirmation. Cases needing a decision show the unresolved matter and an attainable response time. Reminders name a real deadline when one exists; otherwise they explain the incomplete step without invented urgency. Help explains its available hours. Operations obtains responsibility and time for resolving exceptions, while the relevant manager changes the incentive that can discourage careful handling of exceptions. Engineering confirms which eligibility decisions the interface can support.

The team checks the connected encounter with an ordinary case and one requiring a decision. It separately observes the availability of confirmation, how the exception was handled, and the participants’ accounts of their uncertainty. A participant might still feel anxious because the programme affects an important career choice; correct registration does not place that response under the provider's control. MKT.12 can investigate a remaining consequential uncertainty without promising that the provider will eliminate all anxiety.

If support capacity falls, compare what the team can still deliver with the same-day calls customers are entitled to make. A fall from six replies to five can leave a promise covering at most four replies intact. If six separate replies can come due together, restore capacity, arrange an authorized alternative or change the offer for future customers. Deal with commitments already made on their agreed terms. If only a displayed opening time was wrong, correcting it can suffice.

#### MKT.5:5.2 - Useful effort need not feel effortless

A professional course aims for supported practice with candid feedback. Learners must do difficult exercises; promising an effortless transformation conflicts with the contribution. The experience concept can instead make the challenge understandable, the feedback usable and help attainable. HCD explains how to design the learning activity and obtain evidence of the learner’s capability. Marketing can improve the encounter and explain its demands without equating comfort, course completion and professional competence.

### MKT.5:6 - Bias-Annotation

Providers readily notice the contacts they own and the survey answers they can count. Start from the receiving activity to expose external conditions and the customer's own effort. Avoid assuming that the most intense, novel or immediately pleasant response is the most useful one. Ask whose experience the chosen evidence represents and what a different moment of observation could change.

### MKT.5:7 - Conformance Checklist

- The concept names an intelligible kind of experience for a concrete situation and practical purpose.
- Its conditions connect the relevant product, environment, messages, interfaces, people and organisation.
- Existing capabilities, proposed changes and conditions outside the provider's influence are distinguished.
- The touchpoints make compatible promises over the stated range. Where a conflict is claimed, the account identifies an allowed situation in which the promised action fails.
- Responsible contributors can supply the selected changes, or the remaining limits are explicit.
- The evidence for each claim covers the conditions, occasion and use it describes. Evidence about a felt response or personal evaluation concerns the person whose experience is claimed.

### MKT.5:8 - Common Anti-Patterns and How to Avoid Them

| Misuse | Repair |
| --- | --- |
| Use “delight the customer” as the complete concept. | Describe the intended encounter and why its character helps this activity. |
| Improve one interface while keeping a contradictory operation. | Trace and change the contributing conditions together. |
| Treat a drawing of contacts as an implemented service. | Obtain the product, people, capacity and coordination that the encounter requires. |
| Read a satisfaction score as direct observation of every contact. | Match the evidence to the person, occasion, timing and question. |
| Promise a feeling that depends on the person's wider circumstances. | Promise the supported contribution and investigate the response. |

### MKT.5:9 - Consequences

A shared concept can guide coherent changes across contributors and reveal when the honest promise must become narrower. It can also make ordinary reliable service a deliberate choice. The work costs more than a local cosmetic correction and cannot remove all variability in experience. Its value is the better connection between the intended encounter, feasible conditions and evidence of the result.

### MKT.5:10 - Architectural Rationale

Customer experience is wider than the provider's interface and is produced in a person's encounters within a broader situation. A provider therefore needs both constructive design of contributing conditions and inquiry into the response. Keeping these contributions distinct makes correction possible: a missing condition, a mistaken expectation and a different felt response do not call for the same remedy.

The concept joins contributions without taking over their professional methods. It can select a direction for engineering, operations and learning work, while their actual results determine what can be promised and supplied.

### MKT.5:11 - SoTA-Echoing

For constructing a whole experience concept, **adapt** the historical Customer Experience Management treatment in [Schmitt, Experience Marketing, §5.3, pp. 88–90](https://business.columbia.edu/sites/default/files-efs/pubfiles/5678/experience_marketing.pdf). Its move from wider customer context to a concept and its expression in products, environments, communications and organisational conditions supplies more construction than a contact list. The cross-contributor work is warranted when those conditions interact; a local sufficient repair is cheaper when they do not.

For the meaning and limits of that construction, **adopt** the distinctions in [Becker and Jaakkola, 2020, Premises 1, 2 and 4](https://pure.hanken.fi/ws/portalfiles/portal/42844202/2020_Becker_Jaakkola.pdf). They distinguish the customer's response from stimuli and evaluation, place experience beyond firm-owned contacts, and limit provider control to contributing conditions. This later synthesis corrects an overextended interpretation of experience management. Neither source proves that this concept will cause a particular response in a new setting. Reconsider the concept when observed response or changing conditions defeat its grounds.

For a feasible offering and providers, **adopt** the SYSE.2 and SYSE.8 constructions used in §4.3. They identify the offering and its providers, including any contributions still needed to make the encounter feasible. Developing a new arrangement takes design and coordination work.

### MKT.5:12 - Relations

MKT.2 supplies and receives the offer and its implications. MKT.6 develops the useful result and the customer's contributions; MKT.7 handles continuation or recovery. MKT.8 can represent relevant encounters for a decision, MKT.11 coordinates contributors and promises, and MKT.12 supplies evidence about context and response. MKT.10 addresses a causal or resource conclusion when needed.

SYSE supplies linked use, system and provider concepts. Operations addresses performance and exceptions, HCD helps develop a needed human capability, and organisation change addresses enabling arrangements. To establish delivery or the customer’s response, use evidence of what happened in the encounter.

### MKT.5:End


## MKT.6 - Jointly Shape a Useful Result and Help Achieve It

> **Type:** Marketing Method pattern
> **Status:** Stable

### MKT.6:1 - Problem frame

Use this pattern when the useful result of a proposed contribution is unclear or contested, or when an acquired product or service is not yet producing that result. The work can begin before an offer is made: the participants may need to establish what is worth pursuing and what each can contribute. It also applies when changed circumstances make a previously agreed result unsuitable.

The result is an agreed, bounded useful outcome or a clearly limited contribution, connected to feasible customer and provider work, help and a way to reconsider the arrangement. A product supplied, an account activated, attendance completed and a useful result achieved are different events. This method connects them where a supported connection exists.

The intended reader knows the subject contribution and can work with the parties whose goals, authority and contributions matter. Personal goals remain with the person concerned. Specialist counselling and the customer’s own work require their respective contributors. When a known customer requests a suitable ordinary contribution and its use is settled, supply that contribution; a programme of joint goal discovery would add unnecessary effort.

### MKT.6:2 - Problem

A provider can assume that purchase reveals the customer's goal and that product use proves success. Yet the purchaser may seek a lower fee, the user less repeated work, and the manager more dependable completion. The proposed service may contribute to one of these while increasing another person's burden. A customer may also seek a wider change that no single supplier can deliver.

Construct a meaningful receiving result with the participants whose result or commitment matters before turning it into a promise. Connect the agreed contribution to access, the customer's own work, capability, assistance and other providers. Use evidence of progress and changed goals to continue, revise, narrow or end the arrangement.

### MKT.6:3 - Forces

| Tension | What must remain explicit |
| --- | --- |
| Agreement helps coordination; participants can have different goals. | The limited common result and any remaining distinct interests. |
| A broad ambition gives direction; the supplier controls only part of its achievement. | The contribution that can be promised and the work or conditions it depends on. |
| Early specificity helps action; the goal can become clearer through use. | A usable present agreement and the condition for reopening it. |
| Guidance can help the customer; collaboration has a cost and requires willingness. | A proportionate form of participation or a narrower offer. |
| Product activity is visible; useful change may be delayed or occur elsewhere. | Evidence of the useful change at the relevant time, sufficient for the receiving decision. |

### MKT.6:4 - Solution

#### MKT.6:4.1 - Recover goals, roles and the activity in which a result would matter

Identify who will do the work, receive its effects, decide, pay and authorize access. Establish what matters to each participant, what currently happens, what difficulty matters and what would make a change worthwhile. Recover a concrete occasion or work situation so that an attractive abstract goal can be related to what happens in that situation. Reuse an adequate existing account; involve additional participants where their conditions could change the proposal.

Distinguish a broad ambition, a nearer useful result and the supplier's possible contribution. A career change can motivate learning; demonstrating a particular capability can be a nearer result; a course can supply instruction and practice. The course is neither the whole career change nor evidence that the capability has been obtained.

Do not force the answers into one indicator. Record a disagreement in ordinary terms and locate its practical consequence. A purchaser's fee limit and a user's need for help may constrain different parts of the same proposal. If the needed decision or knowledge is unavailable, determine whether a smaller contribution can be agreed; otherwise return the missing decision or evidence without treating the missing answer as assent.

#### MKT.6:4.2 - Construct worthwhile alternatives before selecting a promise

Use the recovered situation to describe a worthwhile problem and candidate contribution. [FPF C.40.PC](../../FPF-Spec.md#c40pc---construct-a-worthwhile-problem-and-proposed-contribution) supplies that construction when the connection is missing. Start from the present activity and ask which change could make the desired result more attainable. Include changes to the customer's work and other contributors, not only different packages of the provider's existing product.

Build materially different directions when the choice requires them. For each, explain what would change from the present situation, how that change contributes to the receiving result, who must do what, which supports it needs and what remains outside. [FPF C.40.DC](../../FPF-Spec.md#c40dc---construct-directions-with-support-configurations) develops a direction together with those supports and permits comparison on a common basis. Merely listing a basic, premium and enterprise price does not supply different ways of achieving the result.

Compare the directions against the important goals and constraints. Include leaving an adequate current arrangement in place. Identify the reason to prefer a direction, the conditions that could defeat it and any conflict it leaves unresolved. A feasible limited result can be valuable without reconciling every participant's ambition. A proposal that depends on an unavailable contribution must remain conditional, be narrowed, be returned to the responsible practice for construction, or be withdrawn.

#### MKT.6:4.3 - Agree what will count as useful and what is actually promised

State the receiving result so that the participants can recognize its achievement or a meaningful shortfall. Specify the subject, circumstances and useful difference; choose an observation appropriate to that difference. Recover a relevant starting condition when comparison with the present matters. The result may require a qualitative judgement, a direct work result or several observations rather than a single number.

For example, “the operator can prepare the agreed report from approved inputs without re-entering the same fields” identifies an activity and change. It does not guarantee that the report's underlying data are correct, that preparation time falls by a particular amount or that managers use it well. Add such claims only with the required contribution and evidence. A system login would establish much less than the proposed result.

Agree the provider contribution, customer and partner work, necessary access and support, timing, costs or consideration, and what happens when a required condition is absent. Establish which terms already bind the parties. For a new commitment use a decision or action that binds the party within its authority. Obtain a particular person’s participation when the agreement calls for it. Where use depends on a particular person understanding or choosing an action, find out what that person understands or can do. One representative’s assent may bind the organization without establishing each operator’s understanding. Resolve incompatible interpretations before making the promise. [MKT.2](#mkt2---construct-and-test-an-offer-and-its-positioning) can then express the supported offer, and [MKT.4](#mkt4---make-choice-and-acquisition-meaningful-and-feasible) can arrange its feasible acquisition.

If the customer does not want this form of collaboration, offer a suitable narrower contribution with clear limits or end the proposal. Consent to a purchase does not authorize an open-ended programme of goal intervention. An ordinary well-specified purchase may already contain enough agreement for use.

#### MKT.6:4.4 - Join access, capability, actual work and help

Construct the route from the acquired contribution to the receiving result. Establish fit across the promised range. Use representative work to expose gaps. Check what must be available, what the customer does, what the supplier does, what a partner provides, and where a decision or exception can stop progress. Give each consequential gap a concrete request and an appropriate receiving practice.

| Gap | Needed contribution |
| --- | --- |
| The required product or service does not exist. | Engineering develops a feasible contribution and the conditions of its supply. |
| A required enabling condition is unavailable: materials, system access, working time or a decision by the holder of the required authority. | Obtain the missing condition from its provider or the decision from the authorized holder. |
| A person cannot yet perform the required activity. | If the person must perform it, identify the support they can use and arrange practice where their capability needs to develop. When another performer may supply the result, use or arrange that service. Preserve any choice the customer must make. |
| A known action or service is not being carried out. | Operations arranges the actual work, performer and continuation. |
| Several assignments conflict, or necessary work has not been assigned. | The participants can agree on compatible contributions under their existing commitments and authority. Obtain a decision from the responsible holder when needed. Use organisation change where the way of arranging the work needs redesign. |
| The useful result or its grounds remain unknown. | The relevant participants resolve the choice, or MKT.12 qualifies the needed inquiry. |

Specify help around the actual point of difficulty. Identify how the customer can recognize the need, reach competent assistance and continue or stop while waiting. A help article can explain an action; it does not establish that the user can perform it, has permission or has time. Escalating every problem to training can hide missing design, access or capacity.

Set the effort at a level the parties can sustain. Preserve the customer's own necessary work and the supplier's obligations. Making the supplier silently perform all practice can produce a finished artifact while leaving the customer's intended capability unchanged. Conversely, assigning an unavailable supplier contribution to the customer by calling it “engagement” does not repair the service.

#### MKT.6:4.5 - Continue from evidence of progress and the current goal

Choose observation and contact points where a result could inform the next action or establish what progress the parties can report: first meaningful use, a known difficult step, a relevant work cycle or a reported exception. The timing follows the activity rather than a universal schedule of compulsory meetings. Observe whether the agreed contributions occurred, what changed in the receiving activity and how the participants now judge its usefulness.

Distinguish failure to supply a condition from inability to perform, a mistaken contribution and a changed goal. If access was never obtained, more reminders to use the product are unlikely to help. If access and competent use occurred but the result is unsuitable, reopen the contribution or goal. If the result is useful but maintaining it requires unsupported work, change the arrangement before scaling it.

Use [OPS.6](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops6---continue-cases-and-handle-exceptions) when a concrete case needs an executable continuation or a precise unmet condition. Use a progress record as evidence only for the claims supported by its observations and source. Use MKT.10 when the decision or a claim you need to support depends on the intervention’s contribution or costs. A useful observed outcome does not establish that the provider alone caused it.

#### MKT.6:4.6 - Reframe, narrow or close the contribution when conditions change

When the goal changes, return to the affected connection. Reconsider the contribution, support and promise, not automatically every earlier inquiry. Obtain agreement for changed work and limits. A newly important result can call for another provider or a different customer group; return those consequences to MKT.1/2/5/11 as appropriate.

Conclude with the useful result achieved and its evidence, a feasible next contribution, an explicitly limited result, or a justified pause or ending. Name remaining work and obligations so that a completed supplier deliverable does not imply that the wider goal has been fulfilled. MKT.7 handles the relationship decision. A good ending may be the correct result when the provider's contribution is complete or no longer appropriate.

### MKT.6:5 - Archetypal Grounding

#### MKT.6:5.1 - Three goals behind one reporting request

In a constructed case, a purchaser at Sever asks for a cheaper reporting tool, an operator wants to stop repeated entry, and a director wants dependable reporting before a meeting. The existing report is usable but preparation is laborious. The provider could sell access to a tool immediately, yet access alone would not settle which result the offer should achieve.

The participants compare three directions: retain the current tool and improve the agreed input procedure; run an assisted file-mapping trial; or commission continuous integration with the required access and support. The third promises a broader change but needs a contribution that is not available for the next cycle. The first costs less preparation but leaves repeated entry. The assisted trial can investigate whether one supported mapping removes that work for an agreed report.

They agree on a limited result for the next cycle: the operator prepares that report from approved inputs without re-entering the same mapped fields. The purchaser's spending limit remains a constraint. The director accepts that the trial does not yet promise dependable reporting for every subsequent meeting. The operator supplies one approved sample and participates in the mapping session; the provider supplies the supported mapping and assistance. Data validity and the authority to use the sample remain separate necessary conditions.

Before the trial, the operator can explain which inputs are permitted and what the session should produce. During use, the team observes the mapping, the operator's report preparation and the remaining manual work. Successful login is not their result. If the operator must select the current input, support that choice and establish what the operator can distinguish. If an authorized provider supplies the single approved input, the operator may prepare the report independently from it. The observed preparation supports that claim under those conditions.

Suppose the customer later changes the required report and no longer needs the original mapping. The team first establishes the new receiving result and whether the existing contribution can support it. More reminders to use the old mapping would not restore usefulness. If the changed request requires unavailable integration, the provider can offer another bounded contribution or help end the trial with its completed work and limits clear.

#### MKT.6:5.2 - A course inside a professional change

A person approaches a course provider with “I want a different profession.” The provider helps distinguish possible receiving results: explore the work before committing, acquire a particular capability, or obtain help with a job search. Instruction, the learner's own practice, employment opportunities and recruitment are different contributions. Their comparison may lead to a small exploratory activity before an expensive programme.

If they agree on developing a capability, the provider uses HCD to arrange access, practice and suitable help and to assess the learner’s performance. The learner supplies the agreed effort. Completion of the course does not establish employment or the whole life change. If the person seeks only a known lesson, the provider can supply it without requiring disclosure or reconstruction of broader personal goals.

### MKT.6:6 - Bias-Annotation

Providers can define success by the activity their product records or by the result they already sell. Customers can also state an ambitious goal before discovering its cost or required work. Compare the proposed contribution with actual alternatives and ask what would make it no longer useful. Preserve disagreement long enough to affect the proposal instead of relabelling it as insufficient commitment.

### MKT.6:7 - Conformance Checklist

- Relevant goals, roles and action-changing differences are recovered before a definite promise depends on them.
- The selected direction explains how a contribution can change the receiving activity and what supports it.
- The agreed result has appropriate recognition conditions and does not silently stand for the whole broad ambition.
- Provider, customer and partner work, access, capability and help are feasible or explicitly unresolved.
- Actual progress and usefulness are distinguished from purchase, activity counts and supplied artifacts.
- Changed goals can revise the contribution, promise and relationship without forcing continued use.

### MKT.6:8 - Common Anti-Patterns and How to Avoid Them

| Misuse | Repair |
| --- | --- |
| Translate every customer goal into the product's usage metric. | Recover the receiving activity and an observation of the useful difference. |
| Sell first and assume all parties want the same outcome. | Discover consequential differences and agree a limited supported contribution. |
| Assign every stalled use to customer motivation. | Check access, design, capability, actual supply and the current goal. |
| Present a list of suppliers as a complete support arrangement. | Obtain each necessary contribution and connect it to the relevant work. |
| Keep a completed or unsuitable programme active to preserve renewal. | Reconsider the useful next contribution and permit a good ending. |

### MKT.6:9 - Consequences

The parties can make a more accurate promise and direct help to the contribution that is missing. They may discover that a smaller offer, another provider or no purchase is appropriate. Joint construction takes willingness, time and relevant knowledge; it should be proportionate to the uncertainty. Agreement improves coordination but does not prove future achievement or eliminate conflicting interests.

### MKT.6:10 - Architectural Rationale

Useful results arise in the customer's activity through several contributions, including the customer's own work. A marketing relationship can help identify and connect those contributions, but it cannot make them exist through an outcome statement. Keeping goal formation before the promise allows the offer itself to change when its original premise was mistaken.

The same method supports later revision because useful goals and feasible supports can change independently of a product's availability. Acquisition, learning, operating work and relationship continuation therefore remain distinct contributions with explicit receiving uses.

### MKT.6:11 - SoTA-Echoing

For relating an offer to broader and nearer customer goals, **adapt** [Becker, Jaakkola and Halinen, 2020, §§6–7](https://pure.hanken.fi/ws/portalfiles/portal/42844094/2020_Becker_et_al..pdf). The selected contribution places customer activity, several providers and the person's own work inside the account of goal pursuit. It improves a provider-only sequence, while its particular empirical setting does not establish one universal hierarchy of goals or authorize intervention in another person's life.

For joint goal identification and operationalization, **adapt** the Goal framing treatment in [Customer success management, 2025](https://link.springer.com/article/10.1007/s11747-025-01121-5). The selected qualitative B2B account, weighted toward SaaS settings, supports asking how customer and provider identify and revise goals together. Its assumptions about willingness to collaborate limit the transfer; performance effects and universal applicability are not established by that account. A narrow agreed service is preferable when wider collaboration is unnecessary or unwanted.

For the missing construction before a promise, **adopt** the C.40.PC and C.40.DC contributions and join them with the actual capability and operating work. They make the problem, alternative direction and supports inspectable instead of treating “agree on success” as a complete instruction. Reopen the selected direction when the customer's goal, required work or available support changes.

### MKT.6:12 - Relations

MKT.1 receives changed differences between customer situations; MKT.2 expresses the agreed contribution; MKT.4 supports choice and acquisition; MKT.5 aligns the encounter. MKT.7 handles useful continuation or ending, MKT.11 coordinates promises and contributors, and MKT.12 supplies evidence for a live unknown. MKT.13 can investigate whether the resulting commercial work is repeatable.

C.40.PC and C.40.DC supply worthwhile problems and development directions with supports; Strategy can relate a selected direction to capabilities and initiatives when the work is strategic. HCD provides methods for developing human capability, Operations for performing the required work, and organisation change for establishing the necessary conditions.

### MKT.6:End


## MKT.7 - Continue, Restore or End a Customer Relationship

> **Type:** Marketing Method pattern
> **Status:** Stable

### MKT.7:1 - Problem frame

Use this pattern when the next useful contribution in a customer relationship is uncertain, an expected continuation does not occur, or a failure requires recovery. It covers continuing a suitable arrangement, changing it, pausing, restoring a damaged contribution and ending the relationship or a particular part of it.

The result is a justified, permissible next contribution or ending, agreed to the extent the parties' decisions require, with responsibilities, remaining obligations and evidence of what happened. A completed one-off contribution can end well; a continuing relationship can contain a long interval without a purchase.

The intended reader can recover the customer's current situation, commitments and relevant performance, and can obtain any needed decisions from those entitled to make them. For a routine renewal under unchanged conditions, you can use the existing arrangement. When the transaction is complete and all obligations are settled, the work can end. This method does not determine legal remedies or override the customer's choice about further participation.

### MKT.7:2 - Problem

Teams often treat every absence of purchase as departure and every departure as a failure to persuade. They can then send unsuitable offers, confuse a service remedy with a new sale, or seek renewal after the contribution has ceased to be useful. Conversely, closing a sales opportunity can hide unfinished support or other commitments.

Recover what the relationship is for now, distinguish the reason for the uncertain continuation and select the corresponding work. Consider the prospective consequences without using past acquisition effort as a reason to impose further activity. Preserve duties that remain after a new sale or service period ends.

### MKT.7:3 - Forces

| Tension | What must remain distinct |
| --- | --- |
| The provider values continuity; the customer's need can end or change. | Useful continuation and renewal pursued for its own sake. |
| A complaint can reveal a failure or a changed expectation. | Restoring a promised contribution and negotiating a different one. |
| Commercial history informs the decision; past expenditure cannot be undone. | Historical economics and the consequences of today's alternatives. |
| Several relations can involve the same parties. | Distinguish paid service, voluntary cooperation and community participation by the agreements or rules governing each. |
| A relationship can end while obligations remain. | Future optional work, unfinished commitments and evidence that the ending took effect. |

### MKT.7:4 - Solution

#### MKT.7:4.1 - Identify the actual relationship and the event needing a decision

Name the contribution, customer situation and period concerned. Identify who receives the result, who can decide whether to continue, who pays and who performs the work. Recover what is currently agreed, which contributions have occurred, what remains open, and which contact or next action is appropriate under the existing arrangement.

Describe the event without prematurely interpreting it: a service period is ending, a report was not delivered, the customer declined an invitation, an expected purchase did not occur, or the customer requested a pause. Then determine whether the event is unusual for this relationship. A quarterly need cannot be judged by a monthly repurchase expectation. A contact changing jobs can interrupt communication without changing the organisation's need.

Use [Account for Customer and Product Economics Over Time (MA.8)](MANAGEMENT-ACCOUNTING-PRINCIPLES-FRAMEWORK.md) when timing, cohorts or future economics affect the decision. Preserve who was eligible for renewal, the observation period and the meaning of nonpurchase. Do not infer an individual customer's reason from a population retention rate.

#### MKT.7:4.2 - Recover current usefulness and the action-changing cause

Establish what useful result the customer still seeks, whether the contribution is helping, what changed and what continuation the customer wants. Combine the customer's account with relevant performance and commitment evidence. Distinguish an observation from an interpretation: an unused feature may be unnecessary, difficult, inaccessible or no longer suited to the goal. Use [MKT.12](#mkt12---investigate-a-customer-or-market-question-for-a-decision) for a consequential unknown that existing information cannot settle.

Select the needed depth. An explicit request to end an optional service can settle that decision without a compulsory interview. A serious ambiguous service failure may need competent investigation before a remedy is promised. A known scheduling gap can need only a later agreed contact. Ask for information when an attainable answer could justify its cost by changing a legitimate next action or strengthening the grounds for it.

Separate the following working situations, allowing more than one where the evidence supports them:

| Situation | Work it calls for |
| --- | --- |
| The contribution remains suitable and continuation is wanted. | Confirm the next scope, conditions, timing and available supply. |
| The contribution is useful but a temporary condition blocks it. | Arrange a feasible pause or limited continuation and a meaningful return condition. |
| The customer's goal or situation has changed. | Reconsider the result and offer through MKT.6 or MKT.2. |
| A promised contribution failed. | Restore what can be restored and resolve the remaining consequences through the responsible operation and authority. |
| The work is complete, unsuitable or no longer wanted. | End the relevant part clearly and fulfil remaining obligations. |

If the cause is unknown, return that uncertainty rather than selecting a persuasive response by default. Several paths can proceed together: an old failure can require resolution even when the customer declines all future work.

#### MKT.7:4.3 - Construct the relevant continuation, recovery or ending

For continuation, connect the current useful result to the next feasible contribution. Confirm the needed customer work, provider capacity, support, access, terms and time. A familiar name for the service does not establish that its conditions are unchanged. Let a changed contribution reopen the offer and its dependent promises.

For a pause, identify what pauses and what continues: access, reserved capacity, communication, charges or support can have different arrangements. State the return condition, such as a resumed work cycle or a customer request, and who may initiate it. Avoid turning a pause into repeated unsolicited invitations. If an indefinite pause cannot be supplied, explain the feasible alternatives instead of silently retaining an unavailable arrangement.

For recovery, first identify the failed commitment and the affected result. Distinguish an immediately attainable correction, remaining harm or inconvenience, and any question that needs a competent decision. Arrange the restorative work and communicate its supported scope and timing. [OPS.6](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops6---continue-cases-and-handle-exceptions) can supply a concrete continuation with performer, conditions, evidence and fallback, or return the exact unmet condition. An apology or concession may matter but does not perform a missing service.

Do not make restoration conditional on buying more when the restoration is already owed under the applicable arrangement. A new useful proposal can be considered separately after its conditions are clear. If the original result cannot be restored, obtain the appropriate decision about an alternative or remedy instead of promising a fictional repair. Legal or specialist questions go to their competent source.

For ending, distinguish the part that ends from work that must still be completed. Arrange any required handover, return or export, final communication, access change, support and other outstanding contributions under the governing terms. Identify who performs each necessary action and what will establish completion. Check whether closing the record triggered any required action and whether it took effect, such as returning working material or stopping a charge.

#### MKT.7:4.4 - Compare prospective consequences and respect different relations

Compare only the alternatives that are appropriate and feasible. Consider the customer's useful result and burden, the provider's ability and incremental effort, future receipts or costs at their relevant times, and the remaining commitments under every alternative. Use MA.8 to keep the chosen horizon, dated flows, later obligations and uncertainty visible. A forecast of future activity is conditional, not an observed lifetime value.

Keep past acquisition expenditure in the historical account without making it a new avoidable cost. Conversely, do not remove a prior support obligation from the ending alternative merely because no future sale occurs. These distinctions can change whether continuation is feasible or worthwhile for the provider; they do not override a customer's decision to decline it.

When the same parties also cooperate in a community or another shared activity, use [ECO.8](../ECONOMIC-REASONING-AND-COORDINATION-PRINCIPLES-FRAMEWORK.md#eco8---join-direct-cooperation-with-a-wider-economic-order) to preserve the relations and their authority. A volunteer's willingness to help does not amend a paid service obligation, and purchasing a course does not oblige someone to participate in a community. Choose the actual agreement or rule that governs each contribution instead of using personal loyalty to blur the boundary.

#### MKT.7:4.5 - Agree and perform the next action

Present the relevant alternatives, material conditions and practical consequences in language the customer can use. Make the selected action and any refusal or deferral effective through the applicable means. Use an applicable decision already made by the entitled party. If a decision is still needed, obtain it from that party before proceeding. A user can report a difficulty while the authority to renew belongs to the purchasing organisation.

Arrange the selected work with those responsible for carrying it out, attainable timing and fallback. Tell the customer what will happen, what they need to do, what remains uncertain and how to obtain a relevant update. The amount of communication follows the actual work; a simple confirmed cancellation does not need a series of retention conversations.

After performance, establish what changed. Use the terms and the event they specify to establish an effective pause or ending. An actual handover, a restored result and a change in the customer’s circumstances each need evidence of what occurred. A request for advice about the next step can finish before that step is taken. Ask about the customer's resulting situation when it matters and is appropriate. Do not infer restored trust from a completed ticket or treat acceptance of a refund as a request to resume the service.

#### MKT.7:4.6 - Return the result and improve the affected arrangement

Return the relationship's current practical condition: what continues or ends, what was fulfilled, what remains to be done and what event could justify another decision. Keep unknown reasons unknown. A legitimate refusal or a completed useful result can close the present work without predicting whether the customer will return.

When evidence reveals a material mismatch, send its substance to the owning method. MKT.2 can narrow a misleading offer, MKT.5 can repair contradictory experience conditions, MKT.6 can reconsider the useful result, and MKT.11 can restore the contributor arrangement. Population-level economics or a causal claim about a retention intervention needs its own adequate comparison through MA.8 or MKT.10. One recovered relationship does not establish that a general programme works.

### MKT.7:5 - Archetypal Grounding

#### MKT.7:5.1 - A completed trial, a pause and a failed continuation

Consider a constructed assisted reporting trial at Vector. The agreed mapping and supported report preparation are complete. The customer will next need this report in a later work cycle and declines an immediate continuation. A monthly sales view marks the absence of a new purchase as loss; the actual relationship gives no monthly renewal expectation.

The provider asks the limited question that can change the next action: whether a later contact about the next reporting cycle would be useful. The customer agrees to one contact near that cycle. The parties clarify that no current session or paid reservation continues. Work already owed under the trial, including the agreed handover, still has to finish. The provider then completes the agreed handover, which settles the remaining trial work. The temporary absence of a new need and permission for one later invitation have their own grounds.

For an illustrative comparison over the next service period, suppose continuation would bring 300 monetary units of receipts and require payments of 190 for delivery and 40 for new support. Ending would require a payment of 20 for closure work. A payment of 15 for an old support commitment remains under both alternatives. With these amounts falling within the period and no other flows assumed, the forecast net cash flows are 55 for continuation and −35 for ending, a difference of 90. Earlier acquisition expenditure of 600 belongs in the historical account and is not added again to either future alternative. These assumptions help the provider assess a possible offer; they do not create current need or authorize charging the customer during the pause.

When the customer later chooses a new period, a provider error makes the agreed mapping unavailable. A new sales offer does not repair that failure. The provider identifies the failed contribution, obtains an attainable restoration from Operations and communicates its timing. If restoration cannot support the customer's actual reporting deadline, the responsible people must consider a feasible alternative or remedy under the agreement. Once an irrevocable deadline is missed, timely delivery under the original promise has failed. The outstanding obligation may now be late delivery, correction or another remedy under the agreement.

Suppose the customer chooses to end after the incident. The provider completes the required handover and outstanding support, makes the ending effective and records what actually occurred. The customer can decline a new offer while still receiving the owed contribution. A closed sales record or an apology alone would not establish this result.

#### MKT.7:5.2 - A community member who also buys a service

A learning community member purchases a separate mentoring service. They later stop the paid service but want to continue voluntary discussions. The provider identifies the paid sessions and any remaining obligation separately from community participation. Neither continued membership nor friendly cooperation supplies consent to further charges. The community's own participation rules still apply to its activities. If the member also leaves the community, each relevant relation can end on its own terms.

### MKT.7:6 - Bias-Annotation

Past effort can make a team overvalue continuation; a visible complaint can make it offer an expedient concession without repairing the failure. Recover the useful result and actual commitment before selecting a response. Preserve the denominator and timing of retention claims, and avoid interpreting a quiet customer through the stories supplied by the most vocal ones.

### MKT.7:7 - Conformance Checklist

- The relationship, contribution, parties and period are specific enough to interpret the event.
- Current usefulness, wanted continuation, failed supply and changed goals remain distinguishable.
- The selected action has a feasible performer, conditions, timing and appropriate authority.
- Future consequences preserve dated costs and receipts, uncertainty and obligations under each alternative.
- Customer choice and separate paid or voluntary relations are respected in the actual arrangement.
- The conditions and evidence establish the commissioned recommendation, effective change of relationship or actual work on the customer’s behalf. Any outstanding obligation is identified.

### MKT.7:8 - Common Anti-Patterns and How to Avoid Them

| Misuse | Repair |
| --- | --- |
| Label any gap in purchasing as churn. | Recover the actual need, eligibility and expected timing. |
| Seek another sale as a condition for work already owed. | Carry out the owed restoration or agree an authorized remedy. A separate new order can proceed if the parties choose it and both obligations can be met. |
| Count past acquisition expense as a cost that renewal can now avoid. | Compare the prospective alternatives while retaining the historical account separately. |
| Remove all obligations when a sales record is closed. | Identify and complete the duties that survive the ending. |
| Use community belonging or friendship to pressure a paid continuation. | Keep the relations, permissions and contributions distinct. |

### MKT.7:9 - Consequences

Continuation can follow the customer’s current need, and recovery can restore a promised contribution. An ending can protect a useful completed result and clarify remaining work. The method may reduce immediate renewals and still improve the appropriateness of the relationship.

### MKT.7:10 - Architectural Rationale

A customer relationship contains contributions over time, changing circumstances and obligations that need not coincide with a sales period. Its continuation therefore requires an account of current purpose, actual work and permissible future contributions.

Restoration and renewal can be connected but answer different questions. The former addresses a failed commitment; the latter concerns a possible next contribution. Keeping them distinct allows the customer to end future work without making the provider's unfinished work disappear.

### MKT.7:11 - SoTA-Echoing

For a continuing useful result, **adapt** the joint goal identification and revision in [Customer success management, 2025, Goal framing](https://link.springer.com/article/10.1007/s11747-025-01121-5). It supports asking what the relationship should now contribute instead of treating use or renewal as the whole outcome. The qualitative B2B and predominantly SaaS basis, including willingness to collaborate, limits transfer. It does not establish a universal retention effect or a complete remedy method.

For temporal and economic judgement, **adopt** MA.8's distinction between observed customer or product histories, eligible continuation, conditional forecasts and prospective alternatives. It improves a single lifetime-value label when later support or closure work changes the decision. Its additional accounting is unnecessary for an ordinary settled ending whose economics do not affect the action.

For multiple relations between the same parties, **adopt** ECO.8's separation of direct cooperation, exchange and wider rules. For actual recovery, use OPS.6's executable continuation and evidence. Together these contributions supply boundaries and working moves that a persuasive renewal script omits. Reconsider the arrangement when the goal, governing commitment, operating ability or relevant time horizon changes.

### MKT.7:12 - Relations

MKT.2 can change the offer, MKT.4 can make the selected continuation or refusal effective, MKT.5 can repair the encounter, and MKT.6 can reshape the useful result. MKT.11 coordinates required contributors, MKT.12 investigates a consequential unknown, and MKT.10 evaluates a claimed intervention effect or resource difference. MKT.14 can distinguish the continuation of several opportunities inside one organisation.

MA.8 supplies the temporal economic account; ECO.8 preserves different forms of cooperation and exchange; the operating provider performs the restorative and closing work. Use evidence of performance to establish what the customer received.

### MKT.7:End


## MKT.8 - Construct a Journey Map for a Specific Decision

> **Type:** Marketing Method pattern
> **Status:** Stable

### MKT.8:1 - Problem frame

Use this pattern when understanding an activity across several contacts, participants or periods could change a marketing decision. A customer may understand an offer but fail to obtain access, encounter conflicting promises from two providers, or return to an earlier question after beginning use. The map helps locate the connection that matters and choose an attainable change or a precise inquiry.

A journey map is a selective representation of the relevant activity and encounters, including their order, conditions and possible continuations. Its result is useful when someone can act on the represented difference. It can describe an observed history, compare possible future experiences or support a proposed intervention; keep these uses distinguishable.

The intended reader knows the activity and can obtain evidence about the relevant activity and, when firsthand experience matters, accounts from the people involved. A known local defect with a sufficient direct remedy does not require a map. The method does not make the marketer responsible for a person's whole life, learning, employment or activity with other organisations.

### MKT.8:2 - Problem

A familiar stage diagram can hide the very difference that matters: the purchaser is not the user, contacts occur outside the provider's channels, several conditions coexist, or the customer returns and changes direction. A map can also mix what happened with what the team hopes will happen. An arrow then appears to explain a transition whose enabling work is absent.

Build the representation from a decision and qualified accounts of the relevant activity. Keep actors, observations, interpretations and proposed work recoverable. Use the map to decide whether to keep or change the arrangement, or to identify an unresolved question that matters to that decision.

### MKT.8:3 - Forces

| Tension | What the map must retain |
| --- | --- |
| A concise view is easier to use; omitted work can determine the result. | The connections that can change the decision and the consequential unknowns. |
| A shared account helps coordination; people's histories differ. | Differences that defeat a common intervention. |
| Sequence is visible; causation and feasible transition need more. | The conditions and actual work connecting events. |
| Providers can improve some conditions and only observe others. | Control, negotiated influence and conditions outside their reach. |
| A plan gives direction; customers can take another route. | Possible return, refusal, pause and alternative continuation. |

### MKT.8:4 - Solution

#### MKT.8:4.1 - Begin with the decision the map should change

Name the useful result at issue, whose activity receives it and which decision can change that activity. For example: should the provider change an invitation, obtain an access contribution, redesign the support handover or stop an unsuitable offer? Determine who will use the answer and what the evidence could change about their action or the grounds for taking it.

Choose a sufficient reach in time and participants. Start far enough before the apparent problem to include its prerequisites, and continue far enough afterward to see the receiving use. Include a third-party approval, a customer's preparation or a later support need when it can change the decision. Stop expanding when another contact would add nothing material to the choice or its grounds.

Select the intended use of the representation. A history asks what occurred. A possible route asks what could occur under stated conditions. A plan asks which actions someone will undertake. These accounts can be compared, but do not let the proposed route fill gaps in the historical evidence.

#### MKT.8:4.2 - Recover activity, encounters and consequential differences

Use sufficient existing accounts first. When evidence is missing, [MKT.12](#mkt12---investigate-a-customer-or-market-question-for-a-decision) supplies the decision-specific inquiry. Use relevant observations or records to establish what happened. If the available evidence leaves a participant’s experience in question, ask about a concrete occasion. Keep each report’s source, time and limits clear.

Recover the customer's own actions as well as encounters with the provider. Establish what the customer was trying to accomplish, what they used, who else contributed, what had to become available and what happened when a condition failed. An activity need not produce a contact visible to the firm. Advice from a colleague or an internal budget decision can matter more than another visit to a page.

Distinguish who performs the activity, chooses, pays, approves and receives the result. A purchaser's approval can occur while a user's access is still absent. For example, having the prerequisite skills, having access to instruction and wanting to buy can occur in different combinations. Do not assign a single stage to the whole customer when that would conceal the needed condition.

For a common route, establish what connects the contacts and what would keep the proposed intervention suitable across the customers it covers. A service rule may establish that everyone using the route must obtain authorisation before a handover. Where the actual routes are in doubt, compare histories that could reveal a consequential difference. Identify a route assembled from several histories as a synthesis. A claim that a particular customer followed it needs grounds about that customer.

#### MKT.8:4.3 - Choose a representation that exposes the live connection

Stop adding detail once the reader can make and explain the decision. A short story can recover a sequence; a table can compare actors, conditions and evidence; a diagram can show alternative continuations or overlapping work. A graphical template is useful only if it preserves the distinctions needed here.

Make the meaning of the representation explicit. Identify the actors or activities represented by rows or nodes, what an arrow means, and how a reader can distinguish observed, reported, inferred and proposed content. An arrow for time order does not assert a cause; an arrow for a planned handover does not establish that the receiving team can perform it.

At each relevant connection, retain the following content in whatever form serves the reader:

- the activity or encounter and the participant concerned;
- the useful result or condition sought there;
- what is observed, reported, inferred or proposed there, with the relevant sources and limits;
- the prerequisite, response or contribution needed for a continuation; and
- the party able to change that condition, or the fact that it lies outside the provider's control.

Add reported experience or evaluation when the decision concerns it. Keep these separate from an observer's account of performance. A long wait can be observed; whether it felt reassuring, frustrating or acceptable needs an appropriate account from the person. If recollection concerns the whole service, do not distribute that answer across individual contacts as though each had been measured.

#### MKT.8:4.4 - Check the proposed explanation at the consequential connections

Read the representation from the receiving activity, not only along the provider's preferred sequence. Look for an unexplained transition, missing participant, external contribution, simultaneous condition or return to an earlier question. Compare the picture with the underlying accounts and ask the relevant participants to correct consequential errors where possible.

Challenge the connection that would justify the intended intervention. If the map suggests that a customer stopped after a message, ask what establishes the reason and what else changed. Temporal proximity can direct an inquiry without identifying a causal effect. If an arrow implies a handover, recover what is transferred, who receives it, what they need and what happens if they cannot act.

Distinguish a missing observation from evidence that an event did not occur. A provider's record can omit contact with another firm or the customer's own work. Where that unknown can change the intervention, obtain the needed answer or qualify the decision. Filling the gap with a standard funnel stage would conceal it.

For a map of possible futures, trace the continuations relevant to the decision and the contributions they require. A variation that could change the intervention, such as a missing permission, reveals which branch the map must preserve. A rule covering the permitted variations can establish the answer directly. Retain a feasible current arrangement among the alternatives. A route that needs a new service returns a construction question to MKT.9 and its engineering suppliers.

#### MKT.8:4.5 - Select an intervention, inquiry or justified non-change

Identify the connection that matters, including any failure, and compare alternatives within the responsible parties’ reach. The responsible parties may revise the explanation, change an interface, obtain an approval, arrange help, alter supply, narrow the offer or leave an adequate arrangement in place. Include the customer's effort and the burden moved to other contributors.

If you select a change, identify the receiving method and result. [MKT.3](#mkt3---reach-a-suitable-audience-and-obtain-a-meaningful-response) can change communication and its response path; [MKT.4](#mkt4---make-choice-and-acquisition-meaningful-and-feasible) can make a choice or transition feasible; [MKT.5](#mkt5---develop-and-align-a-customer-experience-concept) can align the experience conditions; [MKT.6](#mkt6---jointly-shape-a-useful-result-and-help-achieve-it) can reshape the useful result and its support. MKT.11 coordinates the required contributions. Give the responsible contributors the problem and evidence needed to carry out the selected change.

If a consequential cause or condition remains unknown, return a focused question instead of an intervention presented as a known remedy. Use MKT.10 for a claim or decision that requires a causal or resource comparison. An adequate map can also support retaining the existing arrangement when the apparent defect disappears under a better account.

#### MKT.8:4.6 - Revise from actual use without rewriting the past

After a selected change, obtain evidence of the altered arrangement and the receiving result at appropriate times. Compare it with the intended continuation. Keep the earlier history and the new observation distinguishable; a revised plan does not change what the earlier customer encountered.

Update only the reach affected by new evidence, a different customer situation or changed provider ability. State what the map can now support and what remains outside. Retire a view that no longer serves a decision rather than maintaining every contact indefinitely.

### MKT.8:5 - Archetypal Grounding

#### MKT.8:5.1 - An apparently abandoned trial

In a constructed reporting-service case, a dashboard shows an invitation to Sever's purchaser marked as opened and no trial booking. The team considers sending another invitation. Its live decision is whether to change communication or resolve a different condition before inviting again.

The provider reconstructs the relevant interval from the purchaser, operator and available correspondence. The purchaser understood the assisted scope and forwarded it internally. The operator found a suitable sample but could not obtain the required permission in time. A colleague recommended waiting for the next reporting period. That advice occurred outside the provider's channels.

| Relevant part of the account | Kind and grounds | Consequence for the decision |
| --- | --- | --- |
| Invitation received and forwarded | Correspondence supports these actions. | Another copy of the same explanation may add little. |
| Operator prepared a candidate sample | The operator reports the preparation; the sample's suitability is separately checked. | The operator's preparation and the purchaser's contact with the provider were separate actions. |
| Permission remained unavailable before the session window | The responsible authority confirms the unresolved condition. | The provider cannot offer that trial as immediately feasible. |
| Colleague advised waiting | Purchaser's account of an external encounter. | The observed pause is not evidence that the offer was misunderstood. |
| Later approved sample and session | Proposed continuation, not part of the observed history. | Its feasibility depends on actual permission and available support. |

The provider clarifies the permission question and offers a later session if the necessary contributions become available. MKT.4 handles the practical transition; MKT.11 obtains a support answer. If the purchaser instead confirms that unattended integration is essential, the receiving problem changes to offer suitability through MKT.2; resolving the sample permission would no longer rescue this proposal.

The provider records whether the later trial occurs and what its result establishes. It does not label the earlier pause as a completed trial or treat this one account as a universal route for all customers.

#### MKT.8:5.2 - A learner's activity exceeds a supplier's course

A learner combines a course, workplace practice, advice from colleagues and a later change of project. A provider wants to decide whether to add a practice consultation. The relevant map includes the work opportunity and the learner's own attempts because they determine whether consultation can help. It does not turn the course sequence into the person's whole learning history. HCD supplies the learning intervention; if the actual obstacle is absence of suitable work, another lesson may be the wrong contribution.

### MKT.8:6 - Bias-Annotation

Provider records favour visible contacts and successful completions. Teams can also make a synthesized persona unusually cooperative. Seek the action-changing work outside those records and preserve refusals, returns and unresolved conditions. Use a different history to challenge a claimed common route where that difference could alter the intervention.

### MKT.8:7 - Conformance Checklist

- A named decision determines which participants, period and detail the map covers.
- Observed history, interpretation, possible continuation and planned work remain distinguishable.
- Different actors, customer work, relevant external encounters and unknowns are represented where they affect the decision.
- Arrows and grouping have explicit meanings that do not silently assert cause or control.
- A selected change has a responsible contributor and an attainable receiving result, or the missing question is returned.
- Later observations revise the applicable account without rewriting earlier events.

### MKT.8:8 - Common Anti-Patterns and How to Avoid Them

| Misuse | Repair |
| --- | --- |
| Fill a standard funnel before finding the problem. | Start from the decision and retain the activity that could change it. |
| Treat several people's accounts as one observed customer. | Mark the synthesis and preserve consequential differences. |
| Turn a missing record into proof that nothing happened. | Preserve the unknown and obtain a needed external account. |
| Infer a cause from the order of boxes. | Establish the needed causal basis through MKT.10 or return a narrower explanation. |
| Announce an improved journey after redrawing its map. | Obtain the actual changes and evidence of their receiving use. |

### MKT.8:9 - Consequences

A decision can use a more accurate account of the customer's activity and locate the right contributor. The map can also reveal that the provider cannot control the relevant condition. Recovery and maintenance cost effort; the representation is worthwhile only while it helps a live decision. Selectivity remains necessary, so its limits should be visible to later users.

### MKT.8:10 - Architectural Rationale

A journey representation connects accounts of activity to a particular use. History, possible route and plan answer different questions, while the customer remains able to choose and act outside the provider's arrangement. The method therefore joins representation with a receiving decision and actual specialist work rather than making one diagram govern every practice.

### MKT.8:11 - SoTA-Echoing

For the reach of the account, **adopt** the broader contextual view in [Becker and Jaakkola, 2020, Premise 2](https://pure.hanken.fi/ws/portalfiles/portal/42844202/2020_Becker_Jaakkola.pdf), together with the distributed activity discussed in [the journey source](https://ailev.livejournal.com/1740317.html). These contributions challenge provider-only contact sequences. They do not prohibit all advance planning or establish that a pictured sequence causes a result.

For turning a representation into useful work, **adapt** the connection between representing a journey and acting on what it shows in [Customer experience orientation, 2024](https://link.springer.com/article/10.1007/s11747-024-01031-y). The present method makes the receiving decision, evidence distinctions and actual intervention explicit. A simple sufficient account is cheaper when no wider connection changes the decision. Reopen the map when a changed participant, condition or goal defeats its intended use.

### MKT.8:12 - Relations

MKT.12 supplies qualified accounts; MKT.1 distinguishes customer situations; MKT.2 supplies the proposed offer. MKT.3 receives communication questions, MKT.4 choice questions, MKT.5 questions about experience conditions, and MKT.6 questions about the useful result and help. MKT.7 receives continuation questions, MKT.9 questions about the offer variant, and MKT.11 provision questions. MKT.10 handles causal contribution and cost, while MKT.14 can connect several opportunities within an organisation.

A map can locate the needed learning, engineering and operating contributions. Obtain and check their results through the responsible practices.

### MKT.8:End


## MKT.9 - Select an Offer or Help for a Particular Customer

> **Type:** Marketing Method pattern
> **Status:** Stable

### MKT.9:1 - Problem frame

Use this pattern when a known offer or form of help must be matched to a particular customer's circumstances, or when that comparison reveals that no suitable variant exists. Examples include choosing supported access rather than an unsupported self-service option, adapting a service to a changed schedule, or finding that the requested combination needs new engineering and staff preparation.

The result is a suitable feasible proposal with recoverable grounds, material conditions and a possible next action, or a precise request to construct a missing contribution. Personalization changes the proposal or help in response to relevant differences. Addressing a person by name does not tailor the proposal to a consequential difference.

The intended reader understands the service or can obtain a competent account of it and its availability. A direct request for a known suitable variant can be fulfilled without constructing a detailed customer profile. Collect further information or develop a new variant only when the customer’s use calls for it.

### MKT.9:2 - Problem

A team can personalize the expression while leaving the offered service unsuitable. It can also select a plausible option from stale or irrelevant data, or promise a combination whose required work conflicts. Automated ranking makes a selection repeatable but can repeat the same unsupported assumption at greater scale.

Connect a particular customer's useful result and consequential conditions to actual variants and their supply. Gather only the information that can alter that comparison. Preserve a way to correct the grounds, decline the proposal or return an absent contribution to its proper constructor.

### MKT.9:3 - Forces

| Tension | What the practitioner must preserve |
| --- | --- |
| More information can improve a choice; collection has cost and limits. | The attributes and permissions needed for this decision. |
| Standard variants are economical; customers differ. | The differences that a shared variant can tolerate and those requiring another contribution. |
| A combination can be attractive; its work can be incompatible. | Capability, timing, access and combined resource demand. |
| Automated selection can be fast; its grounds can be wrong or stale. | A qualified selection rule, its limits and a correction path. |
| A provider can suggest a useful option; the customer chooses. | The reason, material conditions and effective refusal. |

### MKT.9:4 - Solution

#### MKT.9:4.1 - Name the decision and the differences that can change it

Identify the immediate decision, the useful result, its recipient and the work it will serve. Distinguish selecting an offer, selecting help for an acquired service and constructing a new service. The relevant information differs: a purchaser's spending limit may matter to the first decision, while access and present ability may determine the second.

Ask what difference would change the suitable action or the explanation the customer needs. Start with the required use, available time, access, necessary ability, support, material constraints and preferences that affect the result. For each attribute, identify the decision or ground that depends on it. Two customers may qualify for the same service through different permissions. If the order calls for explaining who authorized access or when it must be renewed, retain that difference. A broad market group can provide a useful starting hypothesis through [MKT.1](#mkt1---qualify-a-market-problem-and-differences-between-customers); it does not settle this customer’s conditions.

When the required result is unclear, use [MKT.6](#mkt6---jointly-shape-a-useful-result-and-help-achieve-it) to obtain an agreed contribution before choosing its variant. When sufficient conditions are already known, proceed without asking the customer to repeat them.

#### MKT.9:4.2 - Qualify the information used for this choice

Recover the source, subject and currentness of the information. Distinguish something the customer stated from an inferred preference, a recorded action or an assumption supplied by a model. Confirm an action-changing condition when the present decision cannot safely rely on its existing basis. A person's earlier attendance does not establish current availability; a click does not establish that they can perform the required work.

Use information under its applicable access and use conditions. Provide a way for the customer or the responsible source to correct information that affects the choice. An organisation's purchaser, user and access authority can supply different answers; do not merge their preferences or permissions into one profile.

If a needed condition is unknown, choose the least elaborate adequate continuation: ask a focused question, offer a clearly conditional option, use an available suitable default, or stop the dependent selection. A default is suitable only when its consequences remain acceptable under the unresolved difference. More data collection is warranted when its answer can change the proposal enough to justify the burden.

#### MKT.9:4.3 - Compare the actually available variants

Recover the existing variants as complete contributions: what each supplies, the useful result it can support, required customer work, access and ability, timing, support, terms and available supply. [MKT.2](#mkt2---construct-and-test-an-offer-and-its-positioning) supplies this offer content. Keep proposed variants separate from ones the provider can presently deliver.

Exclude variants that fail a necessary condition. For an order requesting one suitable option, a single qualified option can suffice. If the customer asks for a preference or for the available choices, compare the alternatives needed for that answer, including the burden of use. Extra guidance can be optional for an experienced user and necessary for someone who cannot proceed alone.

Compare combinations as well as individual options when the proposal joins several contributions. Check that the output of one is suitable for the next, that the same person or resource is not promised to incompatible work, and that the combined arrangement preserves support and failure handling. A set of individually available services is not necessarily available as one simultaneous package.

Return a supported selection with its grounds and conditions, or identify the unmet condition. If a ready variant suffices, offer it to the customer. Arrange its use when the customer has chosen or authorized it. If none does, decide whether an altered time or narrower contribution is useful before requesting new construction.

#### MKT.9:4.4 - Obtain a missing service configuration when selection is insufficient

To develop an offering with [SYSE.8](../Engineering%20DPF%20Suite/SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse8---develop-an-integrated-offering-and-provider-concept-for-using-an-engineered-result), start from the receiving activity, needed result, differences between customers, constraints and candidate provider contributions. Use a suitable design already available, construct a feasible arrangement yourself or commission one. Where several methods or allocations must be combined, use [FPF C.32.MWA.PP](../../FPF-Spec.md#c32mwapp---construct-and-compare-method-performance-and-provision-arrangements) to compare their actual relationships, simultaneous work and burdens.

For a reusable service, work out how its provider will deliver it. Use what is already available and establish what still has to be arranged.

1. Identify contributions that can be reused by their supplied results, required inputs and conditions. Do not divide the service solely by existing department names.
2. Construct a combination that can give the receiving result. Compare alternatives where the selection depends on their differences. Keep an adequate existing arrangement in view. Explain the order, connections between outputs, shared resources and recovery that make the combination work.
3. Obtain the needed subject methods, capable performers, assignments, access and support. Distinguish work that can be scheduled in advance from new requests, and work that can be interrupted from work that must finish before another action starts.
4. Return the supported options the customer needs, their conditions of use or the contribution still missing. Establish compatibility through the applicable interface rules, provision commitments or a trial that resolves a remaining uncertainty.

For recurring service construction, retain useful alternatives with the conditions that made them feasible, conditional or rejected. Retrieve relevant earlier configurations when developing another proposal, then recheck their fit and the reasons for the earlier decision. Use them to generate and refine options; a changed result or condition may require a configuration outside the stored set.

A service-module description states a reusable contribution's supplied result, required work and conditions. Developing that contribution may involve systems, people and several methods; calling it a module does not settle their composition. A list of options becomes usable only when the needed contributions and combinations can be supplied.

Marketing supplies the customer question and chooses among supported proposals. Engineering develops the arrangement. If someone needs to learn part of the work, HCD guides that development. The responsible organization establishes any missing assignments and conditions, and the operating provider performs the service. MKT.11 aligns their promises and returns any limit that changes the offer. Writing a personalized explanation can express the resulting service but cannot create it.

#### MKT.9:4.5 - Present a usable choice and arrange the selected help

Explain why the proposal fits the stated situation, what it requires and which consequential conditions remain open. Give the customer a proportionate way to correct the grounds, choose another suitable option or decline. If a preference was inferred, present it as revisable rather than as an established customer preference.

Make the next action feasible through [MKT.4](#mkt4---make-choice-and-acquisition-meaningful-and-feasible) and the operation that will receive it. A promise of assisted use needs available assistance; a modified timetable needs a real place in that timetable. When help is selected during use, give the recipient a way to obtain it and what can happen while waiting.

If software supports the selection, specify the operation it is meant to perform and the same result conditions. Decide when to withhold an unsupported offer. Check coverage of the promised uses, including consequential input errors, omissions and incompatible combinations. The software may rank suitable variants, explain them or execute an authorized action; these are different functions with different failure consequences. A generated description should refer only to supported contributions. Obtain a competent decision when the system cannot resolve a necessary condition within its assigned authority.

#### MKT.9:4.6 - Learn whether the match worked and revise the affected part

Obtain evidence that answers the question that justified the personalization. A relevant reply can establish understanding or a preference; completed access can establish a feasible transition; successful use and later benefit require their own evidence. Distinguish the quality of the selected variant from the accuracy of the information and the actual performance of the service.

When a match fails, repair the affected connection. Correct mistaken data, change the selection rule, obtain missing support, alter the variant or reopen the useful result. A supplier’s failure can leave the grouping intact. One customer within the stated group who lacks a supposedly universal need refutes that assumption. Use MKT.12 for a consequential unknown and MKT.10 for a claimed causal gain from personalization.

Return the selected contribution or unresolved need, the grounds and limits of the choice, and the actual next result. Reuse a sufficient shared variant; create another only when a consequential difference warrants the extra construction and maintenance.

### MKT.9:5 - Archetypal Grounding

#### MKT.9:5.1 - A personalized package that cannot be performed

In a constructed event-service case, a customer requests ordinary room preparation and then adds a short-notice move to another room. The needed result is a usable room at the agreed time. The provider has descriptions of both services, and a recommendation system proposes the combined package from the customer's request.

The receiving team checks the actual conditions. Only one available worker can perform the required equipment check, and that check cannot be interrupted safely under the supplied operating rule. Of those available, only that worker can prepare the replacement room in time. The two tasks require their presence in different rooms at the same time. A customer profile or more persuasive confirmation would not remove the conflict.

The team compares three candidate directions: retain the original room and complete the check; move later after the current work is finished; or obtain another appropriately prepared worker and the required access. The third remains conditional until that contribution is confirmed. The customer prefers a later move if it preserves a ready room; MKT.4 establishes the changed agreement and Operations schedules the supported work.

If repeated requests justify a reusable combined service, SYSE.8 and C.32.MWA.PP develop it with the customer-facing result, permitted combinations, relevant worker capabilities, timing and interruption conditions. HCD and the responsible managers obtain any new capability and assignment. The recommendation system then receives the available variants and their constraints. A test with the sole competent worker already occupied should exclude the impossible immediate combination or return a request for another provider.

The team retains the rejected immediate combination with its timing and capability grounds. On a later request it retrieves that reasoning, rechecks inputs and access, and generates options under the new conditions. If a qualified partner can now supply an already prepared room, the team also compares that new option rather than searching only among the earlier three.

When a second prepared worker later becomes available with the required access, the immediate alternative may become feasible. The new selection follows that changed contribution rather than changing the customer's presumed personality. The case establishes a possible arrangement under stated conditions, not that all service modules can be combined freely.

#### MKT.9:5.2 - A sufficient ready option

A customer asks to collect a standard item at an available time and confirms the only condition that affects access. The provider offers that ready option and arranges collection. Further profiling would not improve this choice. If access later changes, the provider reopens that condition and offers an attainable alternative.

### MKT.9:6 - Bias-Annotation

Visible attributes are easy to collect and can be mistaken for useful selection grounds. The option with the largest expected sale can also displace a smaller suitable contribution. Ask which customer result each difference changes and whether the proposed variant can be supplied. Keep an inferred preference correctable instead of allowing repeated recommendations to turn it into an unquestioned fact.

### MKT.9:7 - Conformance Checklist

- Does the account preserve customer differences that change the decision or the explanation the customer needs for it?
- Information retains its subject, source, currentness, use conditions and material uncertainty.
- Does the selection meet the customer’s conditions? Where preference or a complete menu was requested, does the comparison support that further result?
- Combined work preserves compatibility, performers able to do the work, access, support and timing.
- For a missing service, has the recipient received the disposition their commission requires, such as a reasoned refusal or a request to construct a qualified alternative?
- The customer can correct the grounds, choose or decline, and obtain the selected next action.
- Feedback distinguishes mistaken matching, failed supply and changed usefulness.

### MKT.9:8 - Common Anti-Patterns and How to Avoid Them

| Misuse | Repair |
| --- | --- |
| Change the greeting while keeping an unsuitable service. | Match the actual contribution and its conditions to the receiving result. |
| Infer ability or permission from a click. | Obtain the particular condition needed for the selected action. |
| Offer every listed service at the same time. | Compare combined work and shared resources before making the promise. |
| Treat a generated option as an available service. | Obtain the contributions it needs from its providers or state the missing construction. |
| Collect an exhaustive profile for a settled ordinary request. | Use the sufficient existing conditions and proceed. |

### MKT.9:9 - Consequences

Customers can receive proposals and help better suited to their circumstances, while the provider can reuse adequate service variants. The work exposes when individualization requires real engineering or preparation. Data qualification, variant maintenance and exceptions have costs; unnecessary personalization can make an ordinary service slower or harder to understand.

### MKT.9:10 - Architectural Rationale

Selecting a fitting contribution and constructing a missing one are different problems. Connecting them explicitly prevents a choice mechanism from hiding absent supply and prevents every small customer difference from starting a new design project. The same distinction applies whether a person or software assists the selection.

### MKT.9:11 - SoTA-Echoing

For reusable individualized services, **adapt** the historical modular-service construction in [Pine and Gilmore, Welcome to the Experience Economy, Mass Customize Your Offerings](https://strategichorizons.com/wp-content/uploads/HealthForumJournal0110WelcometotheExperienceEconomy.pdf). Its nonclinical support-service example connects reusable contributions, rules of combination and prepared workers, including interruption conditions. This is more useful here than personalization of wording alone; its broader transformation and effectiveness claims are not needed for this construction.

For feasible combinations, **adopt** SYSE.8's construction of an offering and the provider arrangement needed to deliver it, and C.32.MWA.PP's comparison of methods, work and simultaneous burdens. They develop the conditions that a catalogue leaves unspecified. Use a ready suitable variant when available; reopen construction when a new result, incompatibility, scarce capability or changed interruption condition defeats the old arrangement.

For subsequent configuration work, **adapt** [Hunke, Satzger and Tuunanen (2024)](https://publikationen.bibliothek.kit.edu/1000174859/154981710): preserve and retrieve design reasoning while testing its relevance to new alternatives. Their qualitative evaluation concerns analytics-based services. Participants described how the card categories could restrict the ideas they considered. Reuse here informs construction without restricting it to stored choices.

### MKT.9:12 - Relations

MKT.1 supplies relevant customer differences, MKT.2 the offer, MKT.6 the useful result and needed help, and MKT.8 the relevant activity connection. MKT.4 makes the choice and transition feasible; MKT.11 aligns contributors and promises; MKT.12 supplies missing evidence. MKT.10 evaluates a claimed intervention effect and MKT.14 can decide which preparation is shared across organisations.

SYSE.8 and C.32.MWA.PP construct the missing offering and work arrangement. HCD can guide human preparation, organisation change can establish needed assignments, and the operating provider supplies the service. A selection result retains the limits of those contributions.

### MKT.9:End


## MKT.10 - Evaluate the Contribution and Cost of a Marketing Intervention

> **Type:** Marketing Method pattern
> **Status:** Stable

### MKT.10:1 - Problem frame

Use this pattern when a decision or a claim about marketing work depends on what that work contributes or consumes. Examples include choosing between invitations, deciding whether a supported trial improves customer results, or reconsidering a channel whose attributed revenue looks attractive but whose incremental contribution is unknown.

State what the evidence establishes for the intervention, subjects, quantity and period in question. If the question concerns an effect or additional cost, name the alternative used for comparison. The answer may support a report or decision, justify a smaller trial, or identify the missing evidence that prevents a conclusion.

The intended reader can state the decision or claim at issue and obtain the observations, causal analysis or financial account it needs. A simple count may be sufficient to describe completed work. Use the causal parts only when the decision or claim depends on what the intervention changes; an ordinary record of what happened does not require an experiment. Use a qualified specialist result when identification or estimation requires one.

### MKT.10:2 - Problem

A dashboard can show impressions, replies, purchases, satisfaction and expenditure without explaining whether an intervention helped. People who receive more support may have harder problems; customers already more likely to achieve the outcome may select themselves into a trial; demand may rise during the campaign for another reason. Assigning revenue to the most recent contact describes a rule of attribution, not the result under an alternative contact policy.

Begin with the decision or claim at issue. For a causal claim, state which intervention and alternative you are comparing. Define observations that retain their meaning and obtain an adequate comparison when a causal conclusion is needed. For a decision about the intervention, compare the economic and operational consequences that matter, including the cost of a mistaken choice. For a report, state what the evidence supports.

### MKT.10:3 - Forces

| Tension | What the evaluation must preserve |
| --- | --- |
| Immediate responses are easier to observe than useful results. | The distinction between exposure, response, acquisition, performance and benefit. |
| Customers and staff choose whom to contact or help. | Selection and other explanations of observed differences. |
| A decision is needed before all long-term effects are visible. | A bounded horizon, material delayed consequences and stated uncertainty. |
| More detailed data can improve a comparison while increasing burden. | Enough evidence for the choice and permission to use it. |
| A positive effect can consume scarce support or arrive after bills are due. | Complete incremental work, dated flows and feasible delivery. |

### MKT.10:4 - Solution

#### MKT.10:4.1 - State the decision or claim and the answer needed

For a choice, name the available alternatives. Examples include an invitation unchanged or with added help, a switch to another channel, lower volume or ending the intervention. For a claim about effect, state the intervention and the alternative against which its effect is claimed. For additional expense or work, identify the alternative that sets the baseline. In each case, name the result or quantity at issue and who will use the answer. An increase in replies can answer a question about response volume while remaining insufficient for an expansion justified by better customer performance.

Specify whose activity, outcome or expenditure is at issue, what counts and which period the answer covers. For a practical choice, include consequences that could rule out an action. Include different participants when their outcomes differ: the purchaser can save effort while the user acquires extra work. [MKT.6](#mkt6---jointly-shape-a-useful-result-and-help-achieve-it) supplies the agreed result; [MKT.5](#mkt5---develop-and-align-a-customer-experience-concept) supplies the intended experience conditions. Neither supplies an observed effect by itself.

Determine the kind of answer required. “How many trials were completed?” is descriptive. “Which customers are likely to request help?” is predictive. “How many additional useful completions would this invitation produce compared with the current invitation?” is causal. These questions can use related data but require different grounds. A descriptive answer may be enough to stop an infeasible service even when its causal benefit remains unresolved.

For a claim about effect, specify the magnitude or precision the claim requires before interpreting a favourable fluctuation. For a practical choice, judge a difference against the value of the result, the intervention’s burden and the consequences of a mistaken decision. Use a local threshold only when it is justified.

#### MKT.10:4.2 - Make each observation interpretable

Define the observation unit, eligible population, period, source and counting rule. For a response rate, say who had an opportunity to respond and what response counts. Distinguish unique people, organisations, opportunities and events. Several purchases by one organisation need not be several independent observations; a missing report is not necessarily a failed result.

Match the measure to the claimed outcome. A recorded form submission can establish that a request was submitted. It cannot by itself establish informed choice, successful work or a favourable experience. Obtain additional observations when the decision or a claim you need to support warrants the effort. Where a customer reports an experience, preserve the question, timing, scale and respondent; an ordinal rating does not automatically support arithmetic differences, monetary conversion or comparison with another questionnaire.

Check how the data are produced. A new reminder may change who answers a survey, a new interface may change what gets logged, and better records may increase the apparent number of problems. Account for these changes before interpreting a trend. Retain consequential uncertainty about missing observations and selective follow-up.

Agree how much observation is needed and how to obtain it without defeating the intervention or its receiving service. Use existing adequate records; seek a limited observation when its value for the decision or the claim under examination justifies the burden. [MKT.12](#mkt12---investigate-a-customer-or-market-question-for-a-decision) supplies a focused inquiry where the unresolved issue is what the customer's work or answer means.

#### MKT.10:4.3 - Construct the causal contrast and its credible comparison

When contribution means a causal effect, define the intervention and comparison as ways of acting, including intensity, timing, support and consequential variants. Specify the target population, outcome and horizon. An offer of help and actual use of that help are different interventions. An invitation sent to one team may also affect another team through shared staff or shared information.

Use [FPF C.28.CM, Construct and Challenge a Causal Model](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c28cm---construct-and-challenge-a-causal-model) to explain why the contrast could change the outcome and what else could produce the observations. Recover common causes, selection, intermediate results and feedback that change the inference. A journey diagram or chronological sequence is not a causal model merely because arrows connect its events.

Then obtain an identification answer through [Identify an Intervention Effect from Available Data (MMP.15)](https://github.com/ailev/FPF/blob/main/DPFs/Foundational%20Thinking%20DPF%20Suite/MATHEMATICAL-MODELING-PRACTICE-DPF.md#mmp15---identify-an-intervention-effect-from-available-data) when this requires specialist analysis. The request names the contrast and available data, including how participants entered them. The supplier returns which effect the data can identify, under which assumptions, or a useful bound or reason it remains unidentified. More accurate fitting cannot repair an effect the data do not identify.

Select a feasible comparison suited to the question. Random allocation can make groups comparable for the effect of the assigned intervention if allocation, follow-up and interference conditions are adequate. If participants choose whether to take up the offer, estimating the effect of uptake requires a basis that addresses their selection. Observational comparisons require defensible assumptions about relevant differences, usable variation and measurement. A before-and-after comparison requires a reason that other changes do not explain the result. Asking for “a control group” without these conditions supplies no causal answer.

Design any needed comparison with its operators. Preserve existing commitments and arrange follow-up and exception handling. If the effect cannot be identified exactly, establish what the available grounds still decide. On the same binary outcome for the target group, a supported baseline success rate of at least 98% limits the possible gain to two percentage points. That bound can settle a decision requiring a gain of four points. If material possibilities remain, return the descriptive result, the open causal question and any authorised action under uncertainty.

#### MKT.10:4.4 - Estimate the supported effect and challenge its use

Give the identified question and qualified observations to an adequate estimation method. Retain the estimated magnitude, uncertainty and consequential assumptions. Statistical precision addresses variability under the method; it does not remove selection, measurement error, missing follow-up or a wrong causal model.

Check the conclusions that matter for the decision. Could plausible missing outcomes reverse it? Does a result disappear when an unsupported comparison is removed? Does an average conceal a group for whom the intervention is impractical or harmful? A subgroup claim needs adequate grounds; dividing the same small dataset repeatedly does not create them.

Keep discovery and confirmation distinct when many messages, channels or outcomes were examined. A selected favourable result may justify a new bounded comparison rather than immediate expansion. If a decision permits repeated inspection, agree how the resulting uncertainty will be handled with the analyst instead of repeatedly stopping at the first attractive number.

Before applying the result elsewhere, compare the new population, baseline service, intervention and support conditions. A trial with spare specialist capacity may not describe a larger programme that queues every customer. Establish whether the earlier estimate applies under those conditions, or obtain a new comparison. A precise result for the wrong use remains an inadequate answer.

#### MKT.10:4.5 - Compare the whole contribution with its burden

Use [Account for Customer and Product Economics Over Time (MA.8)](MANAGEMENT-ACCOUNTING-PRINCIPLES-FRAMEWORK.md) when the question needs a dated account of work, costs, receipts or payments. If the question is how much was paid to the agency in November, total the corresponding payments in that period. An adequate existing record can answer it. If the question is how much additional expense the campaign caused, compare its costs with those under the relevant alternative for the same period. For a future choice, distinguish sunk costs from payments and obligations the choice can change. Include acquisition, preparation, delivery, adaptation, support and recovery where they affect the answer.

A customer's purchase value is not automatically incremental profit. For an incremental profit claim, ask what revenue and expense would differ under the alternatives, which contributions would have happened anyway, and whether later work has been included. Avoid counting the same additional outcome under several channels or counting both its estimated monetary benefit and the same benefit inside a customer-value total.

An uncertain causal effect and an uncertain margin produce an uncertain economic conclusion. Use credible ranges when a point estimate would conceal material uncertainty. For a choice that depends on the size of the effect, show where the preferred action changes. The largest expected contribution can still be infeasible because of cash timing, scarce staff or obligations to current customers. [MKT.11](#mkt11---align-promises-partners-and-execution) supplies actual delivery conditions; its missing capacity is not repaired by a favourable average return.

Use nonmonetary consequences in their own terms where no adequate conversion exists. A client's ability to complete important work, burden and experience can affect the decision without a fabricated price. When a choice requires a trade-off, state whose objectives it serves and what the decision maker accepts.

#### MKT.10:4.6 - Return the conclusion and its conditions for use

Return the answer the evidence supports and its limits, whether it concerns an observation, a dated amount or an effect. For a practical choice, identify the alternatives, the relevant burden and the decision they support. State any remaining uncertainty and how it limits the claim or affects the choice to continue, change, run a smaller comparison, defer expansion or stop.

MKT.3 can change the invitation; MKT.5 or MKT.6 can change the proposed contribution; MKT.11 can change the supply arrangement; MKT.13 can bound deployment of the commercial model. When an action is needed, identify it and who can take it.

Reopen the answer when the intervention, population, measurement, service capacity, economic conditions or a material causal assumption changes. Keep the original result with its scope; a later disappointing outcome does not justify rewriting what the earlier comparison observed.

### MKT.10:5 - Archetypal Grounding

#### MKT.10:5.1 - A promising invitation with an uncertain useful effect

A provider wants to add guided onboarding to an invitation. The decision concerns another comparable group of 1,000 eligible customers. The useful outcome is verified completion of a specified task within 14 days, not clicking the invitation. Existing commitments remain available under both alternatives, and the provider has checked that the additional help can be delivered without reducing that service.

In a constructed trial, 2,000 eligible customers are randomly assigned equally to the new and current invitations. Assume complete follow-up, no material spillover and the same stated outcome rule. There are 120 useful completions among 1,000 assigned the new invitation and 100 among 1,000 assigned the current invitation. The estimated effect of the assigned invitation is 12% minus 10%, or 2 percentage points. Comparing only people who used the help would answer another question and would lose the original allocation's simple comparability.

For this illustration, an approximate 95% confidence interval uses the difference plus or minus 1.96 times its standard error. With independent binary outcomes, that standard error is the square root of (0.12 × 0.88 / 1,000 + 0.10 × 0.90 / 1,000). The interval is approximately −0.7 to 4.7 percentage points. The positive point estimate is compatible with both a small loss and a worthwhile gain. It does not establish that the intervention improves outcomes. The interval also depends on the stated trial and estimation conditions; it says nothing about an omitted delayed outcome.

Suppose a qualified prospective account values each additional useful completion at 40 monetary units of contribution after its associated delivery expense, and another campaign for 1,000 customers would require 500 units of additional fixed preparation and help capacity. Assume these flows occur within the decision's funded period. Breaking even calls for 500 ÷ 40 = 12.5 extra completions per thousand in expectation, a gain of 1.25 percentage points. The interval straddles that threshold. The point estimate gives 20 additional completions, a contribution of 800 and a net increment of 300. Under the same conditions the interval translates to roughly −800 to 1,400 net. Check what loss the owner can bear before an irreversible expansion.

Another comparison is useful here if it can inform the decision before it is due and its prospective value warrants the work and the next group’s participation. If even a supported upper bound on the gain cannot cover the prospective burden, the owner can stop. Customers entitled to help under an existing promise can receive it independently of this marketing experiment.

The next proposed group includes organisations with restrictive data access and would exhaust specialist capacity. It is no longer the same deployment condition. MKT.11 establishes a feasible service variant before its benefit is tested; the earlier gain of two percentage points need not carry over to this group or service.

#### MKT.10:5.2 - More support accompanies more failures

An observational report shows that customers receiving many support calls fail more often. Staff explain that they contact customers after detecting serious difficulties. The report may identify a high-burden group, but it does not establish that calls cause failure. The causal model retains initial difficulty and the timing of support; the analyst considers whether available observations permit an adequate contrast. If they do not, retain the supported description and state what prevents a causal conclusion.

### MKT.10:6 - Bias-Annotation

Attribution systems, selective follow-up and incentives to show campaign success favour visible positive results. Customers who are easy to observe can differ from those who leave silently. The person commissioning an evaluation may prefer a precise answer even when the real uncertainty concerns identification. Preserve alternative explanations, missing outcomes and the possibility that no additional intervention is warranted.

### MKT.10:7 - Conformance Checklist

- The answer serves the stated decision or claim and identifies its subject, quantity or outcome, and period. An effect or incremental claim specifies the alternative used for comparison.
- Observation rules distinguish the events and participants that affect interpretation.
- A causal claim has an explicit intervention contrast and an adequate identification basis; description or prediction is not silently promoted to effect.
- Estimation uncertainty and consequential causal or measurement limitations remain visible.
- A dated total covers the relevant entries once. An incremental economic comparison accounts for what differs between the alternatives in the period. A proposed action also accounts for the capacity it requires.
- The recipient can report or use the supported conclusion and recognise a change that would require revisiting it.

### MKT.10:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | Correction |
| --- | --- |
| Crediting the last contact with every subsequent purchase. | Distinguish the attribution rule from the comparison needed to attribute an effect to that contact. |
| Calling a survey score the customer's achieved result. | Observe the claimed outcome or narrow the conclusion to the reported experience. |
| Fitting more variables until the answer looks persuasive. | Obtain the causal model and identification grounds before interpreting estimates. |
| Declaring success from a positive point estimate alone. | Report the magnitude and uncertainty the claim requires. For a choice, also consider what a mistaken action would cost. |
| Expanding a supported pilot into an unsupported service queue. | Re-establish the intervention and capacity conditions for the proposed population. |

### MKT.10:9 - Consequences

The evaluation becomes useful for the decision or claim under examination and limits claims that the data cannot support. It can reveal that a small descriptive answer is sufficient or that an expensive causal analysis would add too little for the decision or claim to justify its cost. Establishing a causal effect or applying its estimate to a new population, for example, may require additional observations, specialist work or a trial; unresolved uncertainty can legitimately limit expansion.

### MKT.10:10 - Architectural Rationale

Marketing chooses the intervention question and uses its answer. Causal modeling supplies the explanatory structure, mathematical modeling supplies identification and estimation, and management accounting supplies the economic comparison. Use each contribution for the question it answers. A dashboard count, a fitted model and a revenue attribution rule each need further grounds before they can support an effect claim.

### MKT.10:11 - SoTA-Echoing

For observational marketing models, **adopt** the distinction in [Google Meridian's causal-inference guidance](https://developers.google.com/meridian/docs/causal-inference/about-mmm-causal-inference-methodology) between model fit and causal grounds: alternative well-fitting models can imply different returns, and consequential assumptions need domain justification. This supports bounded interpretation rather than selection by predictive accuracy alone.

For the construction of an answer, **adopt** C.28.CM and MMP.15's developed separation of causal contrast, assumptions, identification and estimation, and use the resulting estimate within its supported scope. MA.8 supplies a dated economic account and, when the question concerns a difference, a comparison of alternatives. If an economic conclusion depends on the effect, carry the estimate and its uncertainty into the account. This adds work when an action or a claim depends on an effect; an adequate ordinary description remains sufficient for a descriptive question.

### MKT.10:12 - Relations

MKT.3/5/6/7/9/11/14 supply interventions and receiving decisions. MKT.8 can locate an observed difficulty but does not identify its cause. MKT.12 can qualify the customer's situation and the meaning of an outcome. MKT.13 uses an effect estimate only within its actual deployment conditions.

C.28.CM supplies the causal model, MMP.15 the identification answer and appropriate mathematical modeling the estimate. MA.8 supplies customer and product economics over time. A missing specialist result returns as a bounded unresolved contribution, not as an invented precise number.

### MKT.10:End


## MKT.11 - Align Promises, Partners and Execution

> **Type:** Marketing Method pattern
> **Status:** Stable

### MKT.11:1 - Problem frame

Use this pattern when a customer promise depends on several contributors, or when customer evidence reveals a mismatch between a promise and actual delivery. Examples include a consultation advertised without available specialists, a trial that needs another organisation's access decision, a service improvement that staff understand but lack the time or authority to perform, or an offering whose intermediary cannot support the promised acquisition, availability or help.

A design brief can end with one arrangement that could deliver the requested result, including access, support and recovery on its stated terms. A request to choose among routes also needs a comparison on the customer’s and providers’ terms. For an offer ready to make, establish the effective contributions that support it, its limits and what happens when a contribution fails.

The intended reader can recover the offer and obtain the supply decisions it needs. For a routine offer whose supply is already established, you can use the existing arrangement. This method does not replace specialist engineering, operations, organisational design or the authority to commit another party.

### MKT.11:2 - Problem

Separate teams can each perform a local task while the customer receives an incompatible whole. Marketing describes a result, a partner provides only part of it, and support inherits a problem it was never equipped to solve. Naming a responsible contributor or sending feedback does not establish the missing contribution.

Trace the intended use to the work and conditions that make it attainable. In a design, show how the contributions could be brought together and identify any condition still awaiting a decision. To put the offer into service, obtain the relevant provider decisions, resolve conflicts in the whole arrangement and align the offer with what the customer can rely on. When evidence calls for a change in operation, connect it to the responsible decision and work.

### MKT.11:3 - Forces

| Tension | What the arrangement must preserve |
| --- | --- |
| A simple customer promise can require many contributions. | The dependencies that determine whether the whole result is attainable. |
| Teams have local goals and authority. | Effective decisions and commitments without treating a meeting as consent by every provider. |
| A provider can be capable but unavailable at the needed time. | Capability, access, assignment and capacity as separate conditions. |
| New experience insight can justify change while current service must continue. | The complete burden of both and a feasible way to recover. |
| Flexibility helps exceptions; unrestricted promises can defeat the service. | Bounded discretion, available support and a known return when limits are reached. |

### MKT.11:4 - Solution

#### MKT.11:4.1 - Recover the whole promise and the conditions it implies

Start with the use that the proposed offer must serve or the terms on which a customer already relies. Identify the result, recipient, time and conditions. Include access, support, customer work and later obligations where they change the result. [MKT.2](#mkt2---construct-and-test-an-offer-and-its-positioning) supplies the offer; [MKT.5](#mkt5---develop-and-align-a-customer-experience-concept) can reveal conflicting experience conditions; [MKT.6](#mkt6---jointly-shape-a-useful-result-and-help-achieve-it) supplies the agreed useful contribution.

Trace the proposed or agreed promise from intended use through the work that would make the result available. For a design, determine who could confer each right, who could do the work, and what each subsequent participant would receive in time. Give grounds for feasibility where the brief asks for a workable route. An unresolved supply condition can remain explicit in a conditional proposal. A completed order can show how one actual arrangement worked.

Keep a proposed new offer distinguishable from an existing commitment. A proposal can be narrowed before agreement; an existing obligation requires its applicable change or remedy decision. If the whole service arrangement is missing, obtain its construction through MKT.9 and SYSE.8 before treating a list of willing contributors as sufficient.

#### MKT.11:4.2 - Obtain a real supply answer for each consequential contribution

Establish what the provider can supply and the inputs, capability, access, timing, volume, terms and support required. Use an adequate existing supply answer or obtain one from the provider. Identify who has authority to make the commitment. Separate a possible contribution, a decision to arrange it, an effective arrangement and work already performed.

For a small known service, this can be a short confirmation of the changed condition. For a new or disputed arrangement, recover the needed relations explicitly. [OCE.6](ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce6---establish-holder-assignments-and-enabling-relations-for-organization-change) helps establish assignments and the conditions for performing them. For a design, establish whether suitable capability, time, permission, access and authority could be brought together for the proposed work. Before relying on a performer for customer service, confirm those conditions and the assignment with the responsible sources.

Use a competent operating answer for the supported service volume and response conditions. An apparently free calendar does not establish that a team can handle variable arrivals, exceptions or a required service level. If the provider cannot yet answer, keep the dependent promise conditional or choose a smaller contribution whose supply is known.

Do not assume the customer's work merely because it appears in the offer. In the design, establish what the customer would have to supply and whether that is attainable. For a live offer, secure the needed participation, preparation and decisions on the applicable terms. A payer's approval may not provide a user's time or an access authority's permission.

##### MKT.11:4.2.1 - Construct a distribution arrangement when the route is unsettled

Start from where, when and under what conditions the intended recipient must be able to obtain the contribution. Recover the needed assortment or configuration, means of identifying a suitable option, acquisition, availability, support and recovery. Include customer travel, waiting, preparation and later work where they change usefulness. A route that reaches the intended recipients can still leave the required purchase or use unavailable.

Construct a route that could satisfy the receiving situation, or use a suitable existing one. If the brief asks for a comparison or a choice remains open, develop the relevant alternatives for those same conditions. The provider might sell directly and obtain a delivery contribution; a merchant might acquire an offering upstream and make its own downstream offer; an intermediary might arrange a transaction without acquiring the offering; or several parties might combine these contributions. These descriptions name possible relations. Establish which hold for the selected arrangement. A marketplace name or the fact that a party collects payment does not by itself identify the seller, the authority to promise support, or the provider of access.

Give [SYSE.8](../Engineering%20DPF%20Suite/SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse8---develop-an-integrated-offering-and-provider-concept-for-using-an-engineered-result) the needed use, proposed offering, transfer or access conditions and candidate providers. Use the resulting design to connect availability, acquisition, use and recovery. Where alternatives are being compared, trace those connections for each. For material goods, custody, ownership and exposure to unsold or damaged stock can be consequential different relations. For services, access rights, reserved capacity, activation and continuing support can play the decisive part.

For each exchange, establish who offers what to whom, who can accept or vary it, the relevant consideration and timing, and the obligations that continue afterwards. Use [ECO.3](../ECONOMIC-REASONING-AND-COORDINATION-PRINCIPLES-FRAMEWORK.md#eco3---discover-an-exchange-between-different-plans) to connect the parties' different plans. The final user's useful result can make an arrangement worth developing while leaving the intermediary's work or exposure unsupported. Compare terms through [ECO.5](../ECONOMIC-REASONING-AND-COORDINATION-PRINCIPLES-FRAMEWORK.md#eco5---choose-exchange-terms-for-private-information-and-effort) when a participant can alter a consequential action or has relevant private information. For example, payment for accepted upstream deliveries can reward stock accumulation without securing availability at the point of use. Investigate the actual alternatives and information before selecting different terms.

Identify the contributions that connect the exchanges. Who makes the item or capacity available, receives and confirms an order, supplies it, communicates a changed condition, resolves an unsuitable result and receives useful evidence from use? Establish what each participant can observe and is permitted to share. Distinguish an upstream order, a downstream acquisition, an activation, a return and a useful customer outcome. Settle the necessary meaning and receiving use of each observation before joining counts.

Check the complete route against the customer’s usable result and the burden on the agents that will provide it. For a design, establish that the needed work, rights and resources can be arranged under the stated conditions. For a comparison, apply the same requirements to the routes in question. A nearby intermediary can shorten the customer’s trip while adding preparation, stock and support costs. Use MKT.13 when ordinary repetition and economics remain in question. To rely on the route as an operating service, obtain its effective commitments through §4.2 and join them through §4.3. A settled satisfactory route needs only the affected condition checked.

Suppose a museum board asks for a design for its evening audio tour. Tickets must come from the box office, which closes before the tour begins. The museum's rules let its duty manager give the evening attendant authority to issue audio players and replace failed ones. For the permitted group size, the attendant has time to verify tickets, issue and exchange devices, and a secure counter with enough charged players and spares can be provided until the tour ends. Visitors could buy a ticket before closing, present it at that counter and return there for a working replacement during the tour. This answers the brief for one workable route. If the board asks to compare it with a partner kiosk, establish the kiosk's ticket access, issue and replacement rights, staffing, stock and opening hours as well. Compare what each route costs the providers and what the visitor would have to do.

To sell the tour on those terms the museum needs authority to promise it and effective arrangements for the staff, stock and support the evening service requires. An authorized undertaking to grant issue and exchange rights before the evening shift can support the sale. The attendant needs those rights when issuing or replacing a player. A ticket already sold on those terms entitles its holder to the agreed service. If the counter becomes unavailable, arrange a supported continuation, an agreed change or the remedy due under those terms.

#### MKT.11:4.3 - Join the contributions and resolve the whole conflict

Check the connections from the receiving result through the work that produces it. For every consequential handover, establish what the receiving party obtains, what makes it usable, who notices an absent or unsuitable result and what continuation follows. Include responsibility for helping the customer when the failure spans teams.

Compare the combined demand at the times and resources that can constrain the promise. Count preparation, customer-specific work, coordination, help, exception handling and recovery as well as the visible delivery. Keep unlike resources separate. Two teams' total hours do not establish availability of the one specialist needed at a particular moment. When several customers retain choices, determine who can allocate shared work, when the choices become known, and which combinations the provider has promised to serve. Make the early allocations leave a timely response to every promised combination still possible on the available information. One shared session may discharge several commitments if its result is usable by each recipient. Orders for separate sessions require the separate work. A forecast of likely calls also needs grounds for their joint demand.

When contributions conflict, seek a workable change in scope, time, provider, capability or access. Compare alternatives if the assignment calls for a choice. If the promise cannot be supported, give the grounds and address commitments already made under their applicable terms. Use [FPF C.32.MWA.PP](../../FPF-Spec.md#c32mwapp---construct-and-compare-method-performance-and-provision-arrangements) when the choice concerns incompatible combinations of methods, work or allocation. Use the returned comparison where it is sufficient instead of repeating it as another marketing exercise.

Return the design or warranted comparison to its recipient if that completes the brief. When implementing the route or offering it to customers, obtain the decisions that make it effective. Align the offer, invitation, customer-facing interface and staff explanation with its actual scope. A contradictory old invitation can continue to create expectations after the internal plan changes; revise the affected expression and address already made commitments through their applicable terms.

#### MKT.11:4.4 - Connect customer insight to a bounded change in work

When a customer account, journey inquiry or observed failure reveals a mismatch, state what the evidence establishes and the result the customer needs. Distinguish a reported experience, a failed operation and a proposed cause. If the cause remains uncertain, direct the question to a source that can distinguish the possibilities. When a change is warranted, give its grounds and limits to those who can decide and carry it out.

Choose the level of change that the result needs. A known exception can be handled within current authority; a repeated missing contribution may require a changed assignment, resource allocation, staff capability, product feature or provider agreement. Obtain that contribution through its responsible practice. A general instruction to care more does not supply any of them.

Where staff need discretion, establish what they may decide, within which scope and resource conditions, and where they return a case outside that scope. Obtain the knowledge and capability needed to exercise that discretion. Where a recurring cross-team decision is needed, arrange a usable means for those with authority to receive the evidence and decide the case. A new standing committee is unnecessary when an existing decision and communication route can do the work.

Allocate time and support for the change and establish which operation can use it and under what conditions. [OCE.11](ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce11---coordinate-organization-change-work-with-continuing-service) coordinates preparation, learning, trial, recovery and hand-back with continuing service. If the total burden is not feasible, reduce or reschedule the change, obtain support or return the decision. Do not finance the new promise with unacknowledged work by staff who must still serve current customers.

After the change, recover what was implemented, what occurred in use and whether the relevant customer result changed. Use that distinction to retain, revise or reverse the arrangement. Repeated useful changes can alter the organisation's ordinary methods, assignments and support; the responsible practices must establish those changes. The insight record alone does not institutionalize them.

#### MKT.11:4.5 - Arrange the actual continuation and failure response

Before a dependent customer action begins, confirm the necessary contributions for that case and interval. Use [OPS.6](OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops6---continue-cases-and-handle-exceptions) to obtain the executable continuation with a performer, effective conditions, expected result, stop or fallback, and a return to continuing operation. A sufficient existing result can be reused while its conditions hold.

Make the failure and available response identifiable to the customer or contributor who encounters it. Identify what the customer can do, who receives an unresolved case, what temporary alternative is available and what cannot honestly be promised. A customer should not have to discover which of two providers owns an internal disagreement before obtaining the agreed response.

Observe performance where a difference changes action. A provider's delayed input, a lost permission or an exhausted support interval can invalidate a dependent continuation. Pause or revise that branch; restore its required conditions or return the supply limit to those responsible for the promise. Preserve independent useful work where its conditions remain valid. MKT.7 handles restoration or ending when the relationship decision is affected.

#### MKT.11:4.6 - Return the supported promise and maintain its dependencies

For a design, return the connected route, its feasibility grounds and any decisions still needed for use. For a comparison, also return what distinguishes the routes under the requested criteria. For an operating promise, return what the parties are committed and able to supply, how the customer can obtain help and how the work continues. Communicate changes to those responsible for the offer and the work. Keep a condition visible for as long as another contribution relies on it. When a team's task finishes, identify which obligations remain under the applicable terms, who must fulfil them and which receiving contributions depend on them. Include obligations retained by the supplying team as well as those of receiving teams.

Review the arrangement when the provider, the customer’s intended use, access, delivery, acceptance criteria, support capability or relevant demand changes. If the customer asks for a different result, recover the terms for the orders in question. Can the customer already choose this option? If a change of terms is needed, who can agree to it, what have they agreed to and when does it take effect? Keep track of what each party still owes on the orders already placed.

**What can we still promise?** Work back from what will now count as acceptable. Who will do the work, and what will let the customer tell whether the result is acceptable? When will they need each contribution? Reuse each confirmation that still covers the work and the occasion. When a change affects several contributors, check that they can meet the revised terms together (§§4.2–4.5). Obtain a fresh answer for any contribution the previous confirmation no longer covers. A provider can be ready to supply a change while the customer is still considering it. The parties can also have agreed to a change that the provider cannot yet deliver.

A recurring mismatch can reopen the service construction or the commercial model through MKT.9/13. Return to MKT.14 when a change in the opportunities, joint work or commitments with selected customer organisations calls for a sustained programme or for revising one. State which contributions the provider can support and which parts of the customer’s outcome depend on others.

### MKT.11:5 - Archetypal Grounding

#### MKT.11:5.1 - An evening registration promise with daytime support

In a constructed registration service, a page promises that every submitted application will receive a same-day decision. Ordinary cases can be completed automatically, but exceptions require a qualified operator. The operator works during the day, while many customers apply in the evening. An automated receipt message is being interpreted as confirmation of acceptance.

Recover what each participant needs to decide. The promise requires a decision on every submitted application on the same day. A receipt can tell customers what is pending while that promised decision is still due. Engineering identifies which cases can be decided automatically. Operations establishes the staffed hours for exceptions, and the responsible manager obtains the necessary decision authority, assignment and access.

The team compares adding evening decision capacity, reducing the need for manual decisions through a product change and proposing decisions on the next working day for exceptions. Offer next-day decisions only if daytime capacity covers the exceptions carried over alongside new work by their respective deadlines. For applications already submitted under the original promise, arrange the same-day decision, obtain an effective change or address any missed commitment under its terms. The page and receipt can then show what the applicant can rely on and which work remains.

Customer accounts later show that the exception timing still prevents some useful participation. That evidence goes to those with authority to change the product, allocation or offer. They select a bounded trial of an additional supported decision window. OCE.11 accounts for training, supervision and current daytime commitments, rather than counting only the new customer-facing hours. The trial separately records the supplied window, actual decisions and customers' accounts of whether the timing helped.

If the qualified substitute becomes unavailable, the trial's dependent promise must be withdrawn or rescheduled before new customers rely on it. Already submitted cases receive the applicable continuation or remedy. Publishing a reassuring message without restoring a qualified performer would leave the missing contribution intact.

#### MKT.11:5.2 - Permission governed by the customer's organisation

A reporting trial needs a sample supplied under the customer's access rules. The provider can supply a session and mapping assistance, but it cannot grant the customer organisation's permission. It obtains a precise return from the relevant authority, keeps the trial conditional while permission is pending and arranges a later session if the condition becomes effective. The customer's payment or the salesperson's commitment cannot substitute for that separate contribution.

Now suppose permission has been granted for that sample. The original agreement covers a demonstration. The customer proposes a new test for accepting the work. A designated employee would generate the report from that sample with only the usual manual for guidance. Under the agreed terms, changing the test takes both parties’ approval. Until they agree, the demonstration is still due.

Suppose the permission covers both activities during the booked session. The provider can rely on it for that session. Does the employee have an account, the manual and time to try? If a separate session is needed, check whether the permission covers it before promising that date. The access decision remains with the customer’s organisation.

If the new test takes effect, check how the employee worked and compare the report with the agreed result (MKT.6:4.3–4.4). A correct report after a colleague supplied the next step would settle the question about the report’s contents. It would leave open whether the employee could produce it with just the manual.

#### MKT.11:5.3 - A local seller makes the urgent offer possible

In a constructed replenishment case, a workshop needs a compatible printer cartridge before the afternoon dispatch. The manufacturer's direct service can supply it tomorrow. A local retailer can supply it today from held stock and can identify compatibility from the printer model. The customer's problem is an interrupted activity with a deadline; finding the manufacturer's lowest unit price does not settle that problem.

The team compares direct delivery tomorrow, a supported urgent delivery service and local stock with collection. The urgent carrier cannot meet this destination's deadline. The retailer confirms the required item, reservation until noon, compatibility assistance and a workable collection. The resulting offer is conditional on those contributions; “available today” is not an unrestricted manufacturer promise across all locations.

The manufacturer and retailer also need a workable upstream exchange. In this example they agree replenishment timing, payment, the retailer's exposure to unsold stock and the handling of faulty or misidentified goods. The retailer's downstream terms identify the seller and the support the buyer can obtain. The provider construction connects an unsuitable purchase to the party who can resolve it; forwarding every case to the manufacturer would leave the retailer's compatibility contribution without a usable continuation.

During the trial, the manufacturer supplies twenty units to the retailer. The retailer records eight downstream acquisitions and two subsequent returns. Those observations concern different events. They do not establish twenty end-customer purchases, six successful uses, or an effect caused by advertising. The team investigates the two returns because their reason can change compatibility help, the offering or stock selection. MKT.13 uses the relevant stock, acquisition, support and cash timing evidence for repetition.

If the reserved stock becomes unavailable, the retailer returns that fact immediately to the current offer and attention route. The team removes the unsupported same-day invitation, handles any existing commitment through its applicable continuation and offers tomorrow's direct supply only where it still helps. The chosen distribution arrangement was part of the value of the offer; changing it changes the customer choice.

#### MKT.11:5.4 - Payment through a reseller does not activate a service

In a constructed software-service arrangement, a reseller explains and sells a supported subscription while the service provider controls activation. The customer's administrator must authorise the relevant account. A paid order therefore cannot support the message “ready to use” while that authorisation is absent.

The parties connect the reseller's accurate offer and acquisition work to the provider's activation result, the administrator's permission and named first-use support. They compare a conditional order with a later activation window and a supported preparation service. The customer chooses the conditional order; its confirmation states what remains to be obtained and what happens if it cannot be supplied.

Repeated failed activations return evidence to MKT.2/4/11: change the prerequisites, preparation or arrangement that is failing. More paid orders would increase unresolved obligations. If activation is supplied but people still cannot perform their work, investigate the different use or capability question through MKT.6 and its competent suppliers.

### MKT.11:6 - Bias-Annotation

People can interpret willingness as capacity and the presence of an owner as evidence that the work is enabled. Marketing may also favour the broadest promise while Operations favours the easiest local service. Compare each position with the customer's receiving result and the full burden of the arrangement. Preserve a qualified refusal from a provider instead of translating it into a communication problem.

### MKT.11:7 - Conformance Checklist

- Do the terms, recipients and material implications of the promise follow from the intended use? For a claim about an actual use, what establishes the work and its outcome?
- For a design, can the required contributions be obtained on the proposed terms? For a promise ready to make, are they effective where the customer will rely on them?
- Capability, assignment, access, authority, timing and actual performance are distinguished where they affect the work.
- Handover and simultaneous-demand conflicts are resolved or returned as explicit limits.
- Has the person charged with designing, authorising or operating the arrangement supplied the result of that commission? For a claim about what changed in use, trace the change to the affected customer activity.
- Where intermediaries participate, their exchanges and contributions support the final acquisition and use; observations retain the events and parties they concern.
- Does the design give the customer a workable response to failure? For accepted orders, are the response and remaining obligations supported by those who owe them?
- Dependent expressions and future starts change when the supported promise changes.

### MKT.11:8 - Common Anti-Patterns and How to Avoid Them

| Misuse | Repair |
| --- | --- |
| Name an owner and assume they can deliver. | Obtain the specific assignment, capability, access and resources the work requires. |
| Add several locally feasible promises without checking their combination. | Compare their shared demand and receiving conditions. |
| Send customer feedback with no one able to act on it. | Connect the evidence to the responsible decision and enabling contribution. |
| Count only visible delivery in a new-service trial. | Include preparation, learning, support, recovery and continuing work. |
| Keep a public promise after its provider contribution fails. | Restore supply or revise the promise and handle affected commitments. |

### MKT.11:9 - Consequences

Customers can receive a more coherent contribution, and missing supply becomes a concrete repair or a smaller honest promise. Cross-team work and maintained dependencies cost effort; existing adequate arrangements should be reused. The method can expose that no feasible combination supports the proposed offer, which is a useful result before additional commitments are made.

### MKT.11:10 - Architectural Rationale

An offer can depend on several separately governed contributions. Marketing connects their results to the promise, while their responsible practices establish the capability, authority and performance. This division makes a missing contribution actionable and prevents an attractive description from being treated as implementation.

Customer evidence becomes practically useful when it informs a decision to retain or change the work. The connection may require a local remedy or changes to ordinary resources and assignments.

### MKT.11:11 - SoTA-Echoing

For carrying experience knowledge into work, **adapt** the organisational-learning question in [Customer experience orientation, 2024](https://link.springer.com/article/10.1007/s11747-024-01031-y). Its nine-case managerial account connects insight with discretion, resources and organisational support; outcome effects remain propositions requiring further testing. Section 4.4 uses that account to select the scale of change the particular customer issue warrants.

For the conditions that enable contributors to do the work, **adopt** OCE.6's establishment of effective assignments and its separate checks of effective access and the performer's required capability. OCE.11 coordinates change with continuing service, and OPS.6 supplies an executable continuation. These developed constructions resolve the gap left by naming responsible departments or circulating feedback. C.32.MWA.PP supplies a needed comparison of incompatible work arrangements. A current sufficient result is cheaper to reuse; reopen only dependencies defeated by a changed promise, provider, customer condition or burden.

For distribution, the working question is how to construct an arrangement that makes the promised contribution obtainable in the customer's situation. **Adapt** the intermediary-contribution distinctions in [OpenStax, Principles of Marketing, §17.1](https://openstax.org/books/principles-marketing/pages/17-1-the-use-and-value-of-marketing-channels). A serious alternative is to choose among channels by buyer requirements, coverage, product conditions and profitability, as in [§17.3](https://openstax.org/books/principles-marketing/pages/17-3-factors-influencing-channel-choice), then select, support, motivate and evaluate the partners as in [§17.4](https://openstax.org/books/principles-marketing/pages/17-4-managing-the-distribution-channel). This approach can settle the decision when an existing route already specifies and supplies the required availability, exchanges, information and support. Reuse that route and check the changed condition; reconstructing it would add work without improving the answer.

When those relations remain unsettled, select the end-use, exchange and provider construction in §4.2.1. **Adopt** SYSE.8's offering/provider alternatives and ECO.3/5's constructions of exchange between different plans and terms for consequential information or effort. Use §§4.2–4.3 to join the contributions in the design and establish the commitments on which an operating promise depends. The additional result is a supported connection from the customer's required use to each party's offering, acceptance, provision, information and continuation. Channel-choice factors guide the alternatives, but do not supply an unanswered stock commitment, activation condition or agreement about support. A comparison using those factors can remain sufficient by consuming an already obtained answer to these questions.

Compare the ways of obtaining that answer for the same receiving use, demand, deadline and available contributors. The fuller construction adds inquiry, engineering and economic judgement, negotiation, coordination and testing of the receiving connections. Include the customer's preparation and waiting, each provider's transition and continuing work, exception handling and recovery. Compare the likely gain from resolving an open connection with that added effort. Use the existing route where it already supports the promise, or repair the missing part.

Trace what must happen after a customer accepts. In §§5.3–5.4 the urgent offer requires reserved stock and separate terms with supplier and customer. A subscription requires authorised activation and first-use support even after payment. OpenStax teaches channel selection. Market effectiveness needs evidence from the market. Establish what the providers can and will supply before promising it. Reopen the comparison if a contribution fails, information no longer reaches its user, the terms reward a different action or the combined burden defeats the timing or volume.

### MKT.11:12 - Relations

MKT.2/3/5/6/9 supply promises and receiving uses and consume the resulting supply limits. MKT.4 makes the supported transition feasible; MKT.7 handles relationship recovery or ending; MKT.8 locates consequential connections; MKT.12 supplies qualified customer evidence. MKT.10 evaluates a claimed intervention effect, MKT.13 tests repeatability, and MKT.14 coordinates common and individual work with selected organisations.

SYSE constructs the offering and provider arrangement; C.32.MWA.PP compares how methods are related and whether their performance creates conflicts; OCE establishes assignments and workable change; HCD guides the development of human capability when needed, and the operating provider performs the service. Their results retain their own conditions when used in a marketing promise.

### MKT.11:End


## MKT.12 - Investigate a Customer or Market Question for a Decision

> **Type:** Marketing Method pattern
> **Status:** Stable

### MKT.12:1 - Problem frame

Use this pattern when a decision about a product, offer or customer depends on understanding how work is done, how a choice is made, how an offering is used or what someone experienced. Customers might praise a service but stop using it, or a team might still be looking for a difficulty worth addressing. Start with the question the recipient needs answered. If the question or the alternatives needed for a choice have yet to take shape, examine a customer episode through §4.2–§4.3.

Give the recipient an answer with its limits or identify the question that remains open for their decision. That can come from existing information, ordinary information gathering, or a deliberately designed inquiry. A new survey is not the default result.

The intended reader understands the product or service and can arrange a competent conversation, observation and basic analysis. A specialised sampling, measurement or causal claim needs the corresponding expertise. This pattern supplies the marketing question and the connections between inquiry and action; it does not confer interviewing skill or access to private material.

Use an existing sufficient answer directly. Repair an already established service error through the responsible operating practice. If the decision concerns the effect caused by an intervention, qualify that causal question separately; a customer's account of an experience can inform it without answering it.

### MKT.12:2 - Problem

An organisation can collect abundant feedback without learning what its next decision requires. A buyer's stated preference may concern acquisition rather than use. A score after delivery may omit a difficulty that appears later. A striking interview may reveal a possible explanation while leaving its prevalence unknown. Combining these observations into one customer metric loses the question each can answer.

Construct the inquiry from the receiving decision and the available customer material. When the decision is still poorly understood, examining an actual attempt can first reveal the relevant difficulty and alternatives. When those are established, work backward to the answer needed, then forward from obtainable observations to a warranted answer. Distinguish who performed the work, who or what supplied each observation, and what you infer from it. Attribute a personal account to the person who gave it.

### MKT.12:3 - Forces

| Tension | Consequence for the inquiry |
| --- | --- |
| A decision needs an answer soon; the full situation may be extensive. | Seek an answer that can distinguish the live actions or settle what the recipient can claim, and state what it leaves unresolved. |
| People can describe their situations; memory, incentives and question wording affect their reports. | Keep an attributed report separate from an observed event and an inferred explanation. |
| Common measures permit comparison; unlike meanings make the comparison misleading. | Establish a comparable activity, role, period and interpretation before aggregating. |
| Broad coverage costs attention and access. | Include a contrasting or missing case when it can change the conclusion, rather than collecting everything available. |
| The investigator may supply evidence for someone else’s decision or claim. | Identify the recipient and what they need to decide or substantiate. |

### MKT.12:4 - Solution

#### MKT.12:4.1 - Define the receiving question and try the existing answer

Identify who needs an answer, for what use and by when. If the question itself is unclear, or the recipient needs to choose among alternatives that have yet to emerge, examine an accessible episode through §§4.2–4.3 or the matching observation route. Recover the intended result, the operations and conditions, and a relevant contrast. This can reveal a difficulty or an option. Limit this exploratory work to the material available, its likely contribution and the burden of participation. Use what it establishes to refine the question.

For a choice among alternatives, identify which are still feasible and what would distinguish them. For a claim, identify what the recipient needs to establish. A team might have to choose between an easier acquisition route and a change to the service. It might instead need to establish whether the service reduced reporting time, even if it will continue the service either way. Use the available evidence first. Revise the question or stop collecting when no attainable answer could change the action or what the recipient can justifiably say.

Inspect available service records, previous inquiries, current customer accounts and relevant external sources. Check their subject, period and conditions before reuse. An old answer about individual buyers may not answer a current question about organisations with a separate access authority. Conversely, age alone does not defeat an answer whose conditions still hold.

Use sufficient information. When a missing fact can be obtained by a known suitable operation, obtain that fact and check its meaning. For a surviving non-routine knowledge question, take the question and existing grounds to [RMP.1](../RESEARCH-METHOD-PRACTICE-PRINCIPLES-FRAMEWORK.md#rmp1--decide-whether-a-question-needs-research-and-when-to-stop). Its qualification can return an existing answer, adjacent work, a missing-input hold or a research brief. Calling an activity customer research does not determine which result is appropriate.

#### MKT.12:4.2 - Identify the activity, participants and evidence needed

For the episode or continuing activity, identify who does the work, chooses the solution, pays, permits access and bears the effects. Establish each role and the source that can answer your question about it. A purchasing unit can choose a supplier. The company can pay, and an ordering service can place the order under a delegated rule. The order log can show which rule ran. An employee who found the process frustrating can describe that experience.

A customer can feel a bond with other users of a brand without meeting them. A profession or another group can also matter to the customer independently of the brand. A customer who associates the brand with that group may use it to express a sense of belonging. To investigate what the brand means to someone, ask which group they have in mind, when the connection mattered and what the brand expressed on that occasion. To study attachment, ask how the brand relates to their sense of self and how readily thoughts and feelings about it come to mind. [Carlson, Suter and Brown](https://www.sciencedirect.com/science/article/pii/S0148296307001774) · [Escalas and Bettman](https://people.duke.edu/~jrb12/bio/Jim/escalasbettman.pdf) · [Park and colleagues](https://journals.sagepub.com/doi/10.1509/jmkg.74.6.1)

Choose the inquiry that can answer the recipient's question.

| Question the recipient needs answered | Material and inquiry | Permitted first result |
| --- | --- | --- |
| Which results of an understood activity are poorly served? | Observe the work or inspect its records and establish the intended results. Where participants can explain a difficulty, ask about their experience. Compare the importance of each intended result and how well it is achieved where comparable measurement is possible. | Candidate improvements and differences between customers; use §4.3. |
| What does a product or brand mean to a customer in relation to a group? | Ask the person to describe the group and an occasion when the product mattered in that relationship. | An account of the meaning the person attributes to the product. |
| Why did the customer switch, decline or keep the existing alternative? | Reconstruct the decision, the alternatives available and the terms or preferences governing it. | A supported explanation or a specific uncertainty. An applicable procurement rule and the authorised record can establish why the organisation chose an option while leaving personal preference open. Use §4.4. |
| What happens at a contact, during continued use or around a new possibility? | Select observation, conversation and measures over the appropriate interval, with a named recipient. | A bounded account of experience or a new possibility; use §4.5. |
| How widespread is an established difference? | Define the population, unit, period and criterion. Use a complete register, a sufficient bound or a sampling design suited to the claim. | The number, threshold answer or estimate the grounds support, including uncertainty where relevant. |
| Did our intervention produce the change? | Distinguish the intervention, outcome, comparison and competing explanations; obtain the causal design needed for that claim. | A bounded causal conclusion, or a descriptive result when attribution remains unsupported. |

Use an account of brand meaning to identify what to investigate in a purchase. For a claim about why a particular purchase occurred, reconstruct who made the choice, which alternatives were available and what mattered under the conditions of that order (§4.4). To decide whether organizing a user group would strengthen attachment, compare what happens with a credible estimate of what would happen without that intervention (MKT.10). A one-time survey can find stronger attachment among active members even when people who already feel attached are more likely to participate. [Yu and Lin](https://journals.sagepub.com/doi/10.1177/21582440261425574)

A technician calls a tool brand “ours” and explains that the workshop used it when training apprentices. For the current order the technician bought another brand. Of the two available, only that supplier offered the required warranty. Comparing the offers helps explain the purchase of the second.

An investigation of a purchase may reveal that the customer was trying to accomplish a different activity. A comparison of outcomes can identify an experience worth exploring in a conversation. Follow the new question with evidence suited to the conclusion the recipient needs.

#### MKT.12:4.3 - Investigate results of performing the work

Identify who performs the activity and describe it independently of a preferred product. Follow a concrete attempt through its trigger, intended result, actions, difficulties and outcome. Where a practitioner can describe the attempt, ask them to walk through it. Observe the work or inspect its permitted traces to establish what occurred and check the account. Separate a requested feature from the result it is meant to improve.

Use the attempt to sketch what must be accomplished for the activity to succeed. Start with its central work, then recover the preparation and completion it depends on. Ask what each part achieves and whether it is merely a feature of the present solution. "Open spreadsheet A" may serve "establish which source values are valid"; another way of performing the activity can obtain that result. A small map or list helps retain these relations. Keep the boundary tied to the decision instead of expanding into the performer’s other activities.

Challenge the account where a material difference could change the answer. An interrupted attempt, a rule governing handover or an obligation absent from the first episode may expose an omitted part of the work. Establish what was omitted, repeated or repaired and why it matters to the outcome. If a proposed addition belongs to another activity, show its connection to the original decision or agree to change the inquiry.

Turn a vague desire into a result that can be interpreted consistently. “Make reporting easy” might conceal time spent locating missing entries, risk of sending an incomplete report, or effort correcting discrepancies. State the direction of improvement, the thing affected and the relevant circumstances. Ask participants to explain the wording in their own situation; split an item when people are rating different things. A product-independent statement helps compare solutions, but it may still omit an important concern.

Check coverage before ranking the surfaced results. For each relevant part of the activity, determine whether the inquiry has a usable account of success, an unresolved question or a reason it cannot affect this decision. Ask whether a plausible missing outcome could change the target group, proposed contribution, next inquiry or what the evidence supports about the activity. Compare what available observations can settle with the work of getting them. If the observation is unavailable, identify the choice or claim that the evidence leaves unresolved, or narrow the conclusion to what it supports. Stop at this scope when further inquiry could change neither the next move nor the conclusion the recipient needs. Existing sufficient material can supply this comparison without a new mapping exercise.

Once meanings and coverage support the intended comparison, compare importance and present attainment for the participants and activity under consideration. Keep the two questions distinct. A result can be important and already adequately attained, or poorly attained but irrelevant to the current decision. Inspect combinations within and across cases before using an aggregate. A priority score is a decision aid under its assumptions; it does not prove demand, causal benefit or a stable segment.

Return candidate target results, the activity and contrasting attempts they cover, the relevant differences between executors and their evidence. Identify any unresolved omission that can change the receiving decision or limit the warranted comparison and the smaller answer needed to settle it. [MKT.1](#mkt1---qualify-a-market-problem-and-differences-between-customers) uses this to qualify customer groups; [MKT.2](#mkt2---construct-and-test-an-offer-and-its-positioning) uses it to construct an offer. If the activity or meaning of a measure changes, revisit that part of the comparison before carrying forward its ranking.

#### MKT.12:4.4 - Reconstruct a choice and the transition it involved

Choose a real episode and reconstruct the earlier situation, what prompted reconsideration, the alternatives considered, the decision and what followed. Use permitted records for the steps they can establish. In an interview, ask when the respondent first considered a change, which alternatives were available then and what made a transition attractive or difficult. Preserve uncertainty about dates or reasons.

Use concrete episodes and permitted documents to probe the account. “We chose it because it was modern” may lead to a more useful account of an upcoming deadline, a trusted colleague's advice, a procurement restriction or fear of losing a valued way of working. Functional, emotional and social considerations can coexist. Keep each attributed to the participant and supported at the strength available; do not diagnose motives that the inquiry cannot establish.

Include a contrasting case when it can defeat the explanation: someone who stayed, delayed, chose another supplier or did not complete a transition. Compare the circumstances that differ, not only the words people use. A possible explanation of several episodes can guide an offer or acquisition change. Estimating how often it applies needs additional grounds.

[MKT.4](#mkt4---make-choice-and-acquisition-meaningful-and-feasible) uses what the inquiry establishes about the transition difficulty. If the episode shows that the customer seeks a different result altogether, return to the problem and offer rather than treating every objection as a barrier to remove.

#### MKT.12:4.5 - Match the observation window to the experience question

For a specific transaction, collect information close enough to recover the relevant event and return the supported finding to the commissioned recipient within its permitted use. For a continuing relationship, observe use and changes over a period that can reveal the issue; a pleasant purchase does not settle later usefulness. For a new possibility, use a bounded exploration whose observations can change the proposed contribution. These are different choices of cadence and recipient, not obligatory successive phases.

Select the combination of observation, conversation and measures from what each can expose. A log may show that an action stopped without showing why. A conversation may explain a perceived difficulty without measuring its frequency. A rating records a response under particular wording and conditions. State what each contributes before joining them.

Schedule inquiry around the decision and the participant's burden. Combine requests when their meanings remain clear; stop repetitive questioning when it no longer changes the answer. If the assignment or an existing duty calls for urgent operational notice, alert the authorized recipient in time and disclose what that action requires.

#### MKT.12:4.6 - Obtain and interpret enough evidence

Choose evidence for the difference the decision depends on. A purposive set including relevant non-users can reveal a difficulty. To estimate a rate from a sample, define the population, selection process and measurement and explain the resulting uncertainty. A complete register can give the rate directly. For a group of known size with some binary outcomes missing, count all unknowns first as failures, then as successes. If even these extremes stay on the same side of the decision threshold, they settle that comparison for this group. Extending a sample result to the market still requires grounds for that inference.

Arrange permitted access, understandable participation and competent inquiry. Where a consequential ambiguity remains, try the question on a small scale before wider collection. Keep the question wording, relevant context and source of observations recoverable in the ordinary working material. Retain only information needed for the stated use under the applicable conditions. Obtain specialist advice where access, rights or a statistical claim depends on it.

During analysis, separate observed events, participant reports and your inferences. Compare cases and examine contrary observations. Ask whether a difference could come from the way information was obtained: selective response, changed wording, interviewer prompting, a different period or an incentive to give a favourable answer. A plausible explanation is useful as a hypothesis when it guides the next discriminating move; it need not be inflated into a general law.

#### MKT.12:4.7 - Return an answer that changes the work

Give the recipient the answer and its limits. Identify the activity, participants and conditions it covers, the sources for the conclusion, and what choice or claim the evidence supports. Name the next action or smaller question when one is needed. Make the grounds for a consequential inference available for examination. A concise note can suffice.

The answer can support proceeding, changing the offer, repairing supply, retaining an existing choice or stopping. It can also establish what the recipient may report about the service. If the intended use lacks a recipient or required authority, resolve that gap before committing to further measurement. Reopen only the affected question when customer work, roles, circumstances, measurement meaning or the decision changes.

### MKT.12:5 - Archetypal Grounding

#### MKT.12:5.1 - Positive onboarding scores, little subsequent use

Consider a stipulated supplier of a file-transfer service. The team wants to choose between simplifying its purchase form and changing the service. A support record already shows that one customer cannot obtain an access approval. Under the service agreement the support team can take that case to the party responsible for approval. The research comparison can use the permitted account of the failure without identifying the customer.

For the remaining question, the investigator follows permitted reporting attempts with an operator and reconstructs two contrasting buying episodes. Operators in both cases want less repeated entry. One purchaser can approve a short trial; the other needs a purchasing window and is reluctant to replace a familiar review process. The first observation concerns execution, the second set concerns acquisition and transition. They do not support one undifferentiated “easy to use” score.

The investigator also checks the work preceding entry against a month-end attempt with corrected source values. "Copy the spreadsheet" had hidden a preparation task: establish which values remain valid. The operator and the correction record confirm that a later revision can make an apparently complete report wrong. The additional desired result is reducing the chance of using a superseded value. It could change the service choice, so the inquiry adds that question rather than ranking duplicate-entry effort alone. The delivery owner must now establish whether the proposed operation can recognise a revised source or requires a separate customer check.

The returned answer is bounded: retain reduced entry and valid source selection as offer hypotheses, provide a separate acquisition route for the purchasing window, and investigate whether the familiar review can be retained. It does not estimate the market proportions of these cases. MKT.1 can now keep the source-validation and purchasing conditions visible, MKT.2 can construct a trial around those unresolved contributions, and MKT.4 can make its next decision feasible.

#### MKT.12:5.2 - Change the decision and the needed inquiry

Suppose management will continue the service and needs to know whether it can tell the customer that the trial reduced total reporting time. The earlier accounts do not identify that causal effect: workload or another process change may have altered the result. Define the comparison and competing explanations before choosing an evaluation design. The earlier observations help frame that comparison. Until the cause is established, the team can report what was observed within the cases studied.

In a learning service the employer may decide to enrol people and individual employees may use what they learn in a later job. To judge an employee’s readiness, establish which choices the job leaves to that person and what assistance will be available. Comparable earlier work can already answer that question. Credit learning or an effect of the course only when evidence connects the relevant change in capability to the period or intervention in question.

#### MKT.12:5.3 - Find the missing question before comparing offers

Suppose the same service team has only praise after onboarding and little subsequent use; it cannot yet formulate useful alternatives. With permission, it follows an operator's reporting attempt. Entry itself is quick, but the operator spends most of the attempt checking which source values have been superseded. A contrasting attempt uses already confirmed values and finishes without that repeated checking. These episodes reveal a candidate difficulty: obtaining valid inputs, rather than entering them faster.

The team can now compare supplying source validation with retaining the existing validation arrangement, and ask which version information each requires. The observations justify that local question; they do not establish its market prevalence or the causal effect of a new service. If the relevant source history cannot be obtained, retain the discovered difficulty and leave the affected offer comparison unresolved. The specification or a demonstrated use of an existing validation service may already show which version information it requires; use that answer without another interview.

### MKT.12:6 - Bias-Annotation

Easy-to-reach customers, recent complaints and vivid successful transitions can dominate the account. Look for a missing case that could reverse the decision or narrow the conclusion. A supplier can also prefer the question its existing dashboard can answer. Begin with the decision before deciding which available measure to use.

An investigator, including a service working with authorized material, can select a contrast, compare accounts and draw an inference. Keep the claims connected to the sources and inspect meaning, disagreement and omitted cases. A buyer’s account can support what that buyer experienced. If you need to credit the investigation, establish who selected the contrast, drew the inference or independently checked it.

### MKT.12:7 - Conformance Checklist

- The reader can identify the receiving decision or claim, any live alternatives, and what evidence could settle the question.
- Existing sufficiency, ordinary information gathering and non-routine inquiry remain distinct possible outcomes.
- The activity, participants, period and sources support the stated conclusion. For an outcome comparison, check which parts of the activity may have been missed and whether the answer is sufficient for its intended use or a material question remains open.
- Result investigation, choice history, experience observation and causal evaluation are not silently substituted for each other.
- Contrary evidence, relevant missing cases, participant burden and conditions of data use can change the inference or next action.
- A named recipient receives the answer, its limits and an actionable continuation or stop.

### MKT.12:8 - Common Anti-Patterns and How to Avoid Them

| Misuse | Repair |
| --- | --- |
| Ask what features people want, then call the list their underlying work. | Recover the actual attempt and expected result before deciding which feature could contribute. |
| Accept the first answer to “why?” as a complete account. | Reconstruct the choice and its circumstances. Use an applicable decision rule, the decision record or a contrasting episode according to what still needs explanation. |
| Add more post-transaction ratings to explain long-term non-use. | Choose an observation window that includes use and the relevant outside conditions. |
| Turn a few interviews into a market percentage or intervention effect. | Keep the explanatory hypothesis; obtain the distinct design required for the stronger conclusion. |

### MKT.12:9 - Consequences

The team can obtain a useful answer without automatically commissioning a study. When inquiry is needed, its effort goes toward a distinction that changes the decision or the conclusion the recipient can support. This can also reveal that no answer is presently obtainable within the access, competence or time available. Preserve that limit in the decision rather than reporting certainty because a questionnaire was completed.

### MKT.12:10 - Architectural Rationale

The decision-to-evidence-to-action connection belongs together because an otherwise competent data-collection operation can answer the wrong question. Different inquiry routes remain available because their units and warranted conclusions differ. They can be composed through explicit new questions without a universal sequence or a single meaning of “job”.

A full research method, specialist measurement or causal design remains with its supplier. The local contribution is selecting and interpreting those results for a marketing decision, including the sufficient-answer stop and the return to a changed offer or service.

### MKT.12:11 - SoTA-Echoing

For choosing an inquiry, the selected line is question-specific construction with explicit limits. **Adapt** [Strategyn's public ODI account, steps 1–5](https://strategyn.com/outcome-driven-innovation/) for comparing results of an identified activity, and the [Christensen Institute's current JTBD account](https://www.christenseninstitute.org/theory/jobs-to-be-done/) for reconstructing choice in circumstances. They are useful rival entries for different questions, not interchangeable definitions. This changes §§4.2–4.4. The linked [needs explanation](https://strategyn.com/outcome-driven-innovation/understanding-customer-needs/) and [job-map construction](https://strategyn.com/jobs-to-be-done/customer-centered-innovation-map/) inform the coverage challenge in §4.3; stop when further evidence could no longer change the choice or the warranted conclusion at the intended scope. Supplier success claims, permanent outcome stability and population-wide causation are not adopted. Reopen the choice when the activity or explanation no longer fits the observed cases.

For cadence and receiving action, **adapt** [Meyer and Schwager, 2007, pp. 6–11](https://zimmer.csufresno.edu/~sasanr/Teaching-Material/MIS/SIS/understanding-customer-experience.pdf): transaction, relationship and exploratory questions call for different arrangements. This historical construction remains useful in §4.5 because a uniform survey misses their different time spans. Keep the later [Becker and Jaakkola, 2020, premises 1, 2 and 4](https://pure.hanken.fi/ws/portalfiles/portal/42844202/2020_Becker_Jaakkola.pdf) distinction between provider conditions and a customer's response. The added design effort is worthwhile when distinguishing those conditions from the customer’s response could improve the decision or establish what the recipient may claim. Use ordinary information when it suffices. These sources do not establish the effectiveness of this combined method.

### MKT.12:12 - Relations

[MKT.1](#mkt1---qualify-a-market-problem-and-differences-between-customers) consumes role, circumstance and group differences. [MKT.2](#mkt2---construct-and-test-an-offer-and-its-positioning) consumes grounds for a proposed contribution and comparison. [MKT.4](#mkt4---make-choice-and-acquisition-meaningful-and-feasible) consumes the actual acquisition difficulty. Their failed assumptions can each reopen a bounded inquiry here.

RMP.1 qualifies whether a non-routine research question remains. MKT.10 owns the marketing question about an intervention's contribution; MKT.13 owns the commercial repeatability decision. An experience observation can inform both while retaining its original evidence limits.

### MKT.12:End


## MKT.13 - Test Commercial Model Repeatability and Deployment Limits

> **Type:** Marketing Method pattern
> **Status:** Stable

### MKT.13:1 - Problem frame

Use this pattern when deciding which part of a commercial way of working can be repeated or expanded, and which part still needs discovery, repair or a bounded trial. Typical situations include a successful founder-led sale, a pilot dependent on unusual help, a new channel with uncertain purchasing behaviour, or a proposed expansion whose receipts arrive after the next acquisition payments.

The result is a bounded deployment decision: what can be offered, to whom, through which means and at what volume under supported delivery and economic conditions. If a significant premise remains unresolved, identify what could settle it and whether to investigate, change the model or stop.

The intended reader can describe the customer contribution and coordinate customer inquiry, delivery and economic analysis. An established arrangement continuing within unchanged supported limits need not repeat discovery. A small viable business need not seek rapid growth; repeatability is useful whenever recurring promises depend on ordinary provision, including deliberately limited volume.

### MKT.13:2 - Problem

A prototype, enthusiastic interview or exceptional sale may establish something useful while leaving most of the commercial arrangement untested. The founder may supply reputation, custom work or access that ordinary staff cannot reproduce. Increasing promotion can then multiply unresolved delivery problems rather than a viable service.

Treat the model as connected claims about obtaining customers, supplying a useful result and sustaining that supply. Examine the consequential uncertain claim under conditions relevant to the intended deployment. Use the resulting evidence to retain, change or bound the arrangement, preserving ordinary work and existing commitments during the search.

### MKT.13:3 - Forces

| Tension | What the decision must preserve |
| --- | --- |
| Early work needs personal initiative and adaptation. | The difference between useful discovery and the conditions of ordinary repeated provision. |
| Evidence is uneven across customers, channels and model components. | The scope of each supported claim instead of one overall label of validation. |
| A larger deployment can reveal problems but also multiply obligations. | A useful bounded increment with a way to stop or recover. |
| Search and current service need different decisions and support. | A workable organisation of both, including their shared scarce contributors. |
| Future margin can be positive while present cash is insufficient. | Timing, capacity, continuing obligations and funds available when payments fall due. |

### MKT.13:4 - Solution

#### MKT.13:4.1 - Recover the whole commercial proposition and the intended deployment

Explain the proposed customer contribution, alternatives available to the customer, audience, way of reaching and acquiring customers, customer work, provision, support and exchange. [MKT.1](#mkt1---qualify-a-market-problem-and-differences-between-customers) and [MKT.2](#mkt2---construct-and-test-an-offer-and-its-positioning) supply the qualified problem and offer. Include partners, specialised work and later obligations when they are needed for the result.

State the deployment decision: repeat the present service next month, employ another team, enter another segment, use a new channel, or increase volume. Define the proposed period and service conditions. Without these, a model can be called repeatable while every repetition changes the essential offer or consumes exceptional help.

Distinguish the claims and their present support. A working artifact may support technical feasibility; a customer conversation may clarify a problem; an actual choice may support willingness to obtain a specified contribution on particular terms. None alone establishes the full combination of acquisition, delivery, benefit and sustained economics. Keep uncertainties connected to their consequence rather than treating every box in a business-model diagram as equally urgent.

Use [Relate Capabilities, Dependencies, Business Models and Initiatives (STR.8)](STRATEGY-PRINCIPLES-FRAMEWORK.md#str8---relate-capabilities-dependencies-business-models-and-initiatives) to explain how the contribution would be obtained and sustained. Its result exposes a missing method, capability, access, arrangement or funding condition at the right subject. A market problem need not be repaired with a product feature, nor an access gap with another interview.

For a distribution arrangement, recover the exchanges and observations separately. A merchant's order can support an upstream purchasing claim while leaving downstream acquisition and use unknown. Include stock or reserved capacity, replenishment, returns, partner support and their cash timing where they determine repetition. Use the distribution arrangement established through MKT.11 to explain these dependencies. A growing upstream count can coexist with unsold stock or unresolved access, so choose the evidence needed for this deployment instead of treating all channel activity as final demand.

#### MKT.13:4.2 - Select the uncertainty that can change the next commitment

Ask which unsupported claim could defeat the proposed deployment and what alternative explanation fits the evidence. Customers may like the demonstration but lack a usable purchase route. The channel may reach interested users but no payer. A price may cover visible execution while omitting preparation and support. A pilot may work only because the founder silently completes customers' work.

Choose the next inquiry or trial by its ability to distinguish the consequential possibilities at reasonable cost. State what would make the proposed commitment acceptable, smaller, different or unavailable. A fixed number of interviews, a minimum conversion percentage or a prototype milestone is useful only when justified for this decision.

If the issue is the meaning of the customer's situation, use [MKT.12](#mkt12---investigate-a-customer-or-market-question-for-a-decision). If it is a concrete choice and transition, use MKT.4 with real conditions. If a decision or claim needs an estimate of an intervention’s effect, use [MKT.10](#mkt10---evaluate-the-contribution-and-cost-of-a-marketing-intervention). If the missing contribution is the service itself, request the relevant engineering result through MKT.9 and MKT.11. Keep these different questions distinct even when one trial informs several of them.

For the same answer, prefer the inquiry with less total burden. A sample output, terms of a limited service or a manual trial may answer a purchasing or use question more directly than a finished product. Conversely, a simulation that conceals the crucial operational difficulty may be inadequate. Judge the artifact by the evidence it can supply for the question.

#### MKT.13:4.3 - Make search possible alongside ordinary work

For a trial, secure the performers, time, inputs, access, technical support and permissions its work requires. Explain what current service must continue and how failures or premature commitments will be handled. Use [Coordinate Change Work with Continuing Service (OCE.11)](ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce11---coordinate-organization-change-work-with-continuing-service) to reconcile the whole burden, including learning, supervision, temporary duplication, exception handling and the eventual handover.

Compare feasible ways to answer the selected question, such as a bounded effort within the current team, a separately supported team or a qualified external contributor. If the trial tests delivery, compare how each arrangement would provide the same useful customer result. Consider the effects on continuing work, access to scarce specialists and freedom to revise assumptions. Identify who will use the answer. A separate team can help when search and ordinary work make conflicting demands.

Give those conducting the inquiry a way to report contrary evidence to whoever can revise or stop the proposal. A team measured only by immediate sales may conceal evidence that the offer is unsuitable. A search team rewarded only for prototypes may leave acquisition and ordinary delivery unexplored. Judge the inquiry by the question it must answer, its costs and commitments, and who is accountable for the resulting decision.

Name the receiving work before the trial finishes. The operating team needs more than a favourable presentation: it needs a usable offer, performance conditions, remaining exceptions, training or access, and the support obligations it would inherit. The search can produce a useful negative answer or a smaller complete service; neither should be converted into a promise of the original scale.

#### MKT.13:4.4 - Establish what happened and what can be repeated

For a claim about an actual attempt, trace it far enough to establish the result commissioned, from selection and terms through use or support where these matter. For a proposed repeatable service, identify what makes each required contribution available under the ordinary terms and variations. A binding restriction can already exclude the proposal, and an existing qualification can establish fitness under the conditions it covers. An expressly ordered new trial calls for that performance.

Record material assistance and deviations. Identify whether the founder supplied a personal introduction, unusual discount, manual repair, omitted invoice or unplanned night work. These can be legitimate ways to learn; their cost and availability must enter the proposed repeatable arrangement if it still depends on them. Remove the dependency before claiming ordinary provision without it.

Examine differences that could change provision. For uncertain routes, compare attempts under the affected teams, customers or channels. Preserve their refusals, assistance and eligibility. A rule common to those routes can establish the relevant conclusion across them. Show how its premises hold wherever the offer is intended to apply.

Return the observed result and its limit. Distinguish “this attempt succeeded”, “the ordinary team repeated this bounded service under these conditions”, and “the proposed larger deployment is supported”. A few successful attempts can justify a limited next commitment under uncertainty. A population rate or a larger deployment needs evidence appropriate to that claim.

#### MKT.13:4.5 - Test whether the proposed repetition can be sustained

Join the customer result to acquisition, complete provision, continued use where relevant, and the means of funding the next period. Use [Account for Customer and Product Economics Over Time (MA.8)](MANAGEMENT-ACCOUNTING-PRINCIPLES-FRAMEWORK.md) for the population, dated flows, future obligations and prospective alternatives. Account for the help that each arrangement would actually use. In describing the pilot, include the founder’s time on the stated basis. For a replacement arrangement, price the replacement and any genuine overlap during transition.

If continuation depends on a growing base, use STR.8's period account: define who is active, reconcile entries and exits, explain the source and delay of the next contributions, and locate the receipts that could fund them. Repeated visits are not new customers; referrals are not acquisitions until the relevant condition is met. A lifetime contribution forecast and a count of invitations do not finance next month's work.

Check shared capacity at the proposed volume. Preparation may be reusable while qualification, adaptation, support or exception handling still grows with each customer. Several individually feasible promises can jointly exceed a specialist's available hours. Compare retaining the current volume, narrowing the service, pacing entry, adding supported capacity or obtaining a contribution externally. A sufficient total of hours does not resolve an impossible simultaneous assignment.

Separate an economically attractive model from a currently feasible commitment. Unavailable funds, ineffective access or an unprepared receiving team can limit deployment even when expected contribution is positive. Return the missing condition and allow independent useful work to continue under its existing limits.

#### MKT.13:4.6 - Decide what to deploy and what to learn next

Return one coherent decision: continue the bounded arrangement, expand a supported part, revise a consequential claim, perform another discriminating attempt, pause the dependent commitment or stop. Identify the customer and offer scope, channel, volume, support, economic conditions and receiving team that qualify the decision.

Keep any unresolved part separate from the supported offer. A file-based supported trial can be offered while continuous integration remains an engineering question, provided the offer makes the difference clear. A new segment reopens the affected assumptions; it does not erase evidence about the old one.

Arrange observation and response at the limits that matter. New exceptions, acquisition costs, delayed payment, support queues or changed customer work can invalidate the next repetition. Return to the responsible method with that change. Stable adequate provision can continue without performing the whole discovery sequence again.

### MKT.13:5 - Archetypal Grounding

#### MKT.13:5.1 - Three founder sales do not yet define the ordinary service

In this constructed case, a founder sells analysis trials to three acquaintances. All pay and receive useful reports. Each trial also consumes substantial undocumented night work by the founder to repair the input data. A proposal to advertise broadly treats the three sales as proof of a repeatable model.

The team reconstructs the result and discovers two consequential claims: suitable customers can choose the offer without the founder's personal relationship, and ordinary staff can deliver it from stated inputs within the available burden. It narrows the trial to a supported batch-file analysis with explicit input conditions. Continuous integration remains outside this offer because no adequate service contribution has been obtained.

Six independently reached organisations are considered. Two can supply the permitted input and choose the limited trial; two need continuous integration; two cannot yet meet the input conditions. This is useful qualification, not a general conversion-rate estimate. MKT.2 keeps the offer narrow, MKT.4 makes its terms and transition usable, and MKT.11 obtains the analyst's allocation and support arrangement.

The ordinary analyst completed both eligible trials with the agreed support and no founder repair. Execution and customer support take four hours per trial against a six-hour planning allowance; separate qualification and preparation work is also recorded. These two completed trials do not establish that every new data source, operator or volume will behave likewise.

For the next month, the analyst's supported envelope is 48 hours. Current commitments consume 14 hours, shared preparation and qualification for the proposed trials require six, and four hours remain protected for unexpected current-service support. Each trial retains the six-hour planning allowance for execution and ordinary trial support; the two observed four-hour executions do not replace that allowance.

| Demand on the same analyst in the next month | Four trials | Five trials |
| --- | --- | --- |
| Current commitments | 14 hours | 14 hours |
| Shared preparation and qualification | 6 hours | 6 hours |
| Protected current-service support | 4 hours | 4 hours |
| Trial execution and ordinary trial support | 4 × 6 = 24 hours | 5 × 6 = 30 hours |
| Total against the 48-hour envelope | 48 hours | 54 hours |

Four trials fit this local burden comparison; a fifth exceeds the envelope by six hours. In this constructed case, the other contributors, calendar compatibility and cash conditions have separately adequate supply answers. Their unlike resources are not added to the analyst's hours. The responsible decision maker therefore permits at most four compatible trials with explicit review of exceptions. Four is a planning limit. A guaranteed date also needs provision for overruns. Two trials leave performance at larger scale open.

If shared trial preparation increases by three hours in total, four trials would require 51 hours. Three would require 45 while preserving the protected four hours. The team must reduce or reschedule the new work, or obtain additional supported capacity, before promising the fourth trial. Broad promotion waits because it could create unsupported integration expectations and exceed the receiving team's capacity.

When a new customer needs a different input repair, the team does not restore hidden founder work. It either obtains that service contribution and its cost, changes the offer, or declines the incompatible trial. The original batch-file result remains valid within its conditions.

#### MKT.13:5.2 - Positive future contribution arrives too late

For an independent constructed expansion, acquiring and beginning service for each of 100 customers requires 12 monetary units now. A qualified forecast gives 15 units per customer of receipts net of later provision and support payments, collected after 60 days. The first group has separate funding. A proposed second group would begin after 30 days using only the first group's receipts, with no other available cash after existing obligations.

The prospective three-unit contribution per customer does not fund the second group at day 30. The team compares a later start, a feasible change in payment terms and separately obtained funding. Each alternative must preserve the offer, customer feasibility and current obligations. Until one is supported, deployment stays within the first group's funded limit. Another enthusiastic interview cannot settle this timing gap.

#### MKT.13:5.3 - A ready artifact changes what remains to be learned

An AI-assisted team can produce an impressive prototype immediately. That artifact may be useful for explaining an offer, but its existence does not establish customer need, purchasing feasibility, the team's ability to operate the service or its economics. The team returns to the consequential untested claim and chooses an appropriate inquiry or trial. It keeps the artifact where useful and changes the means of learning when the artifact no longer discriminates the relevant possibilities.

### MKT.13:6 - Bias-Annotation

Founder reputation, selective pilot recruitment and hidden exceptional effort favour early success. Growth incentives can treat a viable small arrangement as failure, while fear of uncertainty can prevent a justified limited deployment. Preserve the purpose of the proposed deployment, disconfirming attempts and the distinction between evidence of a result and willingness to take a bounded risk.

### MKT.13:7 - Conformance Checklist

- The proposed repetition names the customer contribution, audience, acquisition means, provision, period and volume.
- Any further inquiry is worth its cost for the commitment or the grounds on which it depends.
- Search has adequate support and preserves continuing work and existing promises.
- Observed attempts retain material assistance, refusals, exceptions and the scope of the conclusions they support.
- The sustaining account includes complete burden, shared capacity, dated flows and remaining obligations.
- The decision states what may proceed, any material question still open and which change requires reconsideration.

### MKT.13:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | Correction |
| --- | --- |
| Treating a finished prototype as validation of the whole business. | Recover the customer, acquisition, provision and sustaining claims that remain untested. |
| Counting founder heroics as ordinary delivery. | Make the exceptional contribution explicit and obtain a repeatable provision condition. |
| Launching more promotion to solve a missing service. | Construct or bound the service before multiplying its promises. |
| Separating a search team without support or a receiver. | Compare organisational alternatives against the inquiry it needs to conduct, current work and handover. |
| Financing next month with receipts due later. | Place flows at their dates and obtain a feasible timing or funding arrangement. |

### MKT.13:9 - Consequences

Deployment can advance in useful supported portions while unresolved assumptions remain visible. The method can prevent spending on acquisition that multiplies an unworkable promise and can protect a viable limited business from an unjustified growth requirement. It also requires honest accounting of assistance, unsuccessful attempts and the work of transferring a result to ordinary provision.

### MKT.13:10 - Architectural Rationale

Repeatability concerns a connected commercial arrangement. Customer inquiry, offer construction, service engineering, organisation and financial accounting retain their distinct results. MKT.13 joins them for a deployment decision and detects when a change invalidates that decision. It does not replace their specialist constructions or impose a universal sequence on every organisation.

### MKT.13:11 - SoTA-Echoing

For search before expansion, **adapt** the historical [Blank and Dorf Customer Development Manifesto](https://growthorientedsustainableentrepreneurship.wordpress.com/wp-content/uploads/2016/07/en-customer-development-manifesto.pdf): a consequential business-model assumption needs discriminating evidence, and ordinary repeated acquisition and provision differ from an exceptional sale. The present method bounds deployment without adopting a universal growth requirement or fixed trial quota.

For changed learning conditions, **adapt** [Blank's 2026 account of AI-generated initial products](https://steveblank.com/2026/09/25/ai-killed-the-mvp-long-live-the-iup/): easy artifact production weakens the inference from an artifact to prior learning or competence. Retain the substantive question and choose a means that can answer it. A prototype can help test current use even when its construction supplies little evidence of prior learning.

STR.8, MA.8 and OCE.11 supply developed sustaining, economic and organisational comparisons. Use them where the corresponding condition can change deployment; an adequate existing professional answer can be reused within its scope.

### MKT.13:12 - Relations

MKT.1/2/3/4/6/7/9/11 supply the commercial proposition and its actual continuation. MKT.12 resolves a focused customer or market uncertainty; MKT.10 supplies a bounded intervention evaluation. MKT.14 may organise repeated work with named customer organisations while using this method to qualify a proposed expansion.

Strategy selects the wider direction and commitment; service and method engineering construct missing provision; organisation and operations obtain and perform the work; management accounting qualifies the temporal economics. A new customer promise requires their contributions where the model depends on them.

### MKT.13:End


## MKT.14 - Develop and Change a Programme for Selected Customer Organisations

> **Type:** Marketing Method pattern
> **Status:** Stable

### MKT.14:1 - Problem frame

Use this pattern when commercial work with named customer organisations requires a continuing programme: choosing where to invest attention, joining several opportunities, deciding which preparation can be shared, and maintaining feasible separate promises. Examples include a broad programme with one important organisation, a limited programme for one customer result, or repeated work with a justified group of organisations.

The wider family is often called account-based marketing. This pattern governs the construction and revision of the programme: its selected organisations, useful results, individual and shared work, resource commitment and continuation. The result is an executable programme, or a bounded programme proposal with a precise missing contribution. Its contacts and communications serve that whole.

The intended reader can obtain qualified customer knowledge, engage the relevant commercial and delivery participants, and compare the complete work. An ordinary direct request for a ready suitable offer can be fulfilled without a separate programme. This method does not itself construct a specialised service, confer authority to represent a customer, or develop an entire CRM or advertising system.

### MKT.14:2 - Problem

A list of attractive organisations and personalised messages can consume considerable effort without a coherent customer contribution or receiving team. Conversely, several similar opportunities can repeat expensive preparation unnecessarily. Calling them one segment does not establish that the common material, promised result or service conditions fit them all.

Construct the programme from the results customers will accept and the work needed to produce them. Select the opportunities to be served and determine which contributions can be shared and which results must be obtained together. Compare the whole burden, arrange delivery and revise the programme when its grounds change.

### MKT.14:3 - Forces

| Tension | What the programme must preserve |
| --- | --- |
| A large customer can contain several independent opportunities. | Distinct purposes, buying groups, permissions, promises and results. |
| Reusable preparation can reduce effort while hiding consequential differences. | A justified common basis and explicit local adaptations and exceptions. |
| More contacts can improve access while consuming scarce delivery capacity. | The useful outcome and complete burden of responding and supplying it. |
| Individual teams own parts of the work. | A feasible whole with effective contributors and separate customer commitments. |
| A programme needs continuity while customers and conditions change. | A reason to retain, change, separate or finish each part. |

### MKT.14:4 - Solution

#### MKT.14:4.1 - Select organisations and recover the actual opportunities

Begin with the commercial purpose and the useful customer contribution that could justify a programme. Use [MKT.1](#mkt1---qualify-a-market-problem-and-differences-between-customers) and [MKT.12](#mkt12---investigate-a-customer-or-market-question-for-a-decision) to qualify the problem, relevant differences and uncertainty. Select named organisations because the contribution and feasible relationship warrant attention, not simply because they are large or visible.

Identify which results the participants may accept independently and which require a joint decision or a result they can use only together. Recover the working group, affected users, purchaser or sponsor and conditions of delivery for each opportunity. Two departments of one organisation may commission separate results. Two organisations may commission one result jointly. Establish who can act for each, whose work is needed and what their agreement covers.

Keep the organisation, its representatives, the commercial opportunity and its record distinct. A customer record can help preserve knowledge. Check who is authorized to represent the customer and which opportunities have their own commitments. Use only enough structure to maintain the differences that change action: a small programme may need a short opportunity table and connected explanation.

State why each opportunity is included, which condition would exclude it and what further evidence, if any, could change or justify that choice. Consider the option of serving an ordinary request directly or leaving a weak opportunity outside the programme. Selection commits scarce attention; it is not merely a descriptive classification.

#### MKT.14:4.2 - Choose the breadth and degree of shared work

Choose the extent of the programme from the results its participants mean to obtain. Which operations must be coordinated for one result? For which separate results could the same preparation be used? These relations can cross company boundaries or lie entirely within one company. Compare the actual work, permissions and conditions that would make sharing useful. If the customer commissioned just one result and the existing arrangement supplies it, that decision can finish the inquiry.

| Way of working | When it can be useful | What must be constructed |
| --- | --- | --- |
| Broad individual programme | Several related opportunities require a continuing joint change and coordinated investment. | Their common purpose, dependencies, separate results and sequence of supported commitments. |
| Limited individual programme | One organisation or department needs a particular result under distinctive conditions. | The sufficient inquiry, contribution, participants and continuation for that result. |
| Shared work for a qualified group | Participants can use a common contribution on the agreed terms. | The shared basis, any local adaptation, what the parties must obtain jointly or separately, and a way to handle exceptions. |
| Repeatable work with a wider named population | Reliable organisation and opportunity information can support prepared choices and receiving work at the intended volume. | The information, action variants, selection conditions, performers and maintenance needed for repeated execution. |

These are alternatives to compare, not mandatory stages. Wider repeatable work may include several groups and individual exceptions; it need not be fully automated. Broad individual work can finish with a small remaining problem that needs only a limited programme. A shared group can dissolve when its common basis no longer holds.

Test the proposed commonality against the result each organisation needs. Similar sector or company size may help locate candidates but is insufficient when one needs batch-file analysis and another needs unavailable continuous integration. Ask which preparation transfers, what must change locally, and whether those changes still make sharing worthwhile. Preserve evidence from each consequential difference; information about one client does not automatically apply to the others.

#### MKT.14:4.3 - Construct the reusable contribution and its permitted adaptations

Recover what can be prepared once: a supported explanation, demonstration, method of diagnosing fit, a reusable service contribution, or preparation of the participating teams. Specify the result, conditions and audience that make it transferable. Remove identifying customer information unless its use is permitted and appropriate for the receiving purpose.

Then name what remains local. Customer work, input samples, permitted uses, benefit, price, timing, responsible participants and stopping conditions may differ even when the demonstration is shared. Build an adaptation that preserves these differences instead of hiding them in a nominally personalised greeting. Where the result itself must be produced and accepted jointly, identify the operations and decision rights that join it. Reusing a demonstration across independent deliveries creates a different programme.

Use [MKT.2](#mkt2---construct-and-test-an-offer-and-its-positioning) and [MKT.6](#mkt6---jointly-shape-a-useful-result-and-help-achieve-it) to obtain the supported offer and useful result. [MKT.9](#mkt9---select-an-offer-or-help-for-a-particular-customer) selects a suitable variant or obtains the missing service construction. Shared preparation cannot supply an absent technical or organisational contribution.

Establish who will apply the shared contribution. Use or obtain the means to recognise eligible cases, adapt the contribution where needed, answer questions and refer exceptions to a recipient able to resolve them. Supply any missing access or updates, and learning or rehearsal for staff who need them. A reusable file on a shared drive does not establish that the resulting arrangement works.

#### MKT.14:4.4 - Join each opportunity to its next meaningful action

For every live opportunity, identify the next useful result and who can act on it. One customer may need to understand whether the offer fits; another may already have chosen it and need an input permission. A common sign of interest can therefore lead to different actions. Keep simultaneously true conditions visible instead of placing the entire organisation at one funnel stage.

Use MKT.3 for a suitable contact and meaningful response, MKT.4 for choice and acquisition, MKT.6 for obtaining the useful result, and MKT.7 for continuation, restoration or ending. The programme relates these contributions across opportunities; it does not replace them with a count of meetings.

Obtain effective contributors through [MKT.11](#mkt11---align-promises-partners-and-execution). Agree how a response reaches the party or service that can take the next action, what information it needs, and what happens if the promised work is unavailable. Reconcile calendars, specialist access and overlapping contacts from different teams. A marketing interaction should not create a promise the receiving sales or service team cannot support.

When software selects or performs actions, specify the needed information, selection conditions, permitted action and receiving result. Check behaviour when information is missing, stale or contradictory and when an exception exceeds the prepared variants. The programme can use automation only to the extent that those conditions and the work needed to receive and act on its output are supported.

#### MKT.14:4.5 - Compare the complete programme and obtain its resources

Compare alternatives against the same useful results and period. Include research, qualification, common preparation, adaptation, team learning, contacts, coordination, provision, support, exceptions, updates and closure where required. Reuse may lower one component while increasing another. Compare a shared programme with the complete individual alternative, not with an individual alternative that omits its receiving work.

Check the contributors' available capacity and the timing of simultaneous work. Use OCE.11 to preserve continuing service while preparing or changing the programme. A total within the available hours does not establish compatible calendars, capability, access or cash. Use [STR.8](STRATEGY-PRINCIPLES-FRAMEWORK.md#str8---relate-capabilities-dependencies-business-models-and-initiatives) for the sustaining contribution and [MA.8](MANAGEMENT-ACCOUNTING-PRINCIPLES-FRAMEWORK.md) for dated economic flows, shared resources and obligations.

Select a complete, supported programme by the recipient’s criterion. A smaller programme can be preferable when it preserves the agreed result and avoids unnecessary work. If the recipient seeks better coverage or greater value, compare the qualified programmes on that basis. When an option would change the agreed result, obtain the decision of those entitled to change it.

Use existing commitments within their scope and obtain any further resource or contributor decision from the party entitled to make it. A calculated proposal remains a proposal until those conditions hold. Return precisely which part can start and which part depends on an unresolved contribution.

#### MKT.14:4.6 - Use the programme and learn at the receiving decisions

Keep enough current information to act: the opportunity, supported useful result, present conditions, performed work, response, next action and its recipient. Preserve the reason for a stop or delay. Do not translate silence into refusal or a first purchase into achieved benefit without the relevant observation.

Provide different receiving answers where their decisions differ. The party continuing a sale needs the specific customer's situation and next feasible action. The programme owner needs grounds to change inclusion, common preparation or resource commitment. The service provider needs the actual promise, inputs, timing and capacity conditions. One report may support several of these, but one engagement score cannot answer them all.

Compare the observed result and whole burden with the proposed programme. Use [MKT.10](#mkt10---evaluate-the-contribution-and-cost-of-a-marketing-intervention) when a decision or a claim about the programme depends on its causal contribution; descriptive progress is sufficient for some operational adjustments. Use [MKT.13](#mkt13---test-commercial-model-repeatability-and-deployment-limits) before expanding a model whose ordinary repeatability or sustaining conditions remain uncertain.

#### MKT.14:4.7 - Revise, separate or finish the affected work

Reconsider the affected connection when a customer's goal, participants, data permission, available service, economics or provider capacity changes. Keep sound common preparation where its conditions remain valid; separate an exception when preserving it inside the group would distort the offer or burden the other work.

Admit a new organisation only after checking its contribution, permitted use, necessary adaptation and complete additional burden. When repeated exceptions remove the advantage of sharing, compare an individual continuation or a newly justified group.

End completed or no-longer-useful opportunities after settling their remaining commitments or arranging how the parties still obliged will fulfil them. A broad relationship can continue while one opportunity ends; an individual success does not automatically advance another opportunity in the same organisation. Preserve reusable learning.

### MKT.14:5 - Archetypal Grounding

#### MKT.14:5.1 - Four opportunities in three organisations

In this constructed case, a provider considers Sever, Vector and Luch. Inquiry with the relevant participants and sample work reveals four opportunities. Sever's first department and Vector can use a supported batch-file analysis trial. Sever's second department and Luch require continuous integration that the provider cannot yet supply. The desired two-week programme result is two supported limited trials and two reasoned decisions about the missing integration contribution.

The first two opportunities share compatible permitted input formats and a limited batch result. A rejected sample must be replaced before scheduling. Their permissions and commitments remain separate. For the other two, the programme owner must decide how to proceed about integration. Sever needs it within the two weeks. Engineering establishes that no permitted integration can be ready by then, so the owner declines that opportunity for this period. Luch can start later. Its technical owner has qualified an existing connector for the permitted inputs and supplied a feasible date for configuration. The programme owner recommends that route to Luch and states the remaining local authorisation. Both decisions and their reasons reach the respective recipients within the two weeks. Agreement to buy or deployment of the connector would be further work.

The provider can reuse an anonymised demonstration, the explanation of its observation conditions, and preparation of the two customer-facing teams. Each customer retains its own sample, permission, agreed result, price, responsible participants and stopping condition. MKT.9 supplies the supported trial variant; MKT.11 joins it to the receiving analysts and support.

The team compares complete alternatives for the same result. Forty additional person-hours are available over the two-week window after continuing service has been accounted for. The following numbers are illustrative planning inputs, not an empirical claim about account-based marketing.

| Required work for the same programme result | Individual preparation | Shared preparation |
| --- | --- | --- |
| Scenario, material, trial explanation and preparation of the client-facing teams | 2 × 8 = 16 hours | 10 hours |
| Qualification of three organisations and preparation of the two integration decisions | 9 hours | 9 hours |
| Adaptation, performance and support of two trials | 2 × 6 = 12 hours | 12 hours |
| Coordination, handover and updates through the window | 7 hours | 9 hours |
| Total | 44 hours | 40 hours |

Sharing saves six hours of preparation while adding two hours of coordination, a net saving of four. The individual alternative needs four more hours or a revised window. The shared alternative reaches the available ceiling without reserve. It can be chosen only after the relevant people confirm compatible timing, adequate capability, effective permissions and actual allocation. Use MA.8 to compare returns. Follow each trial into the customer’s work to establish benefit.

Suppose an additional mandatory exception would require eight hours. The shared alternative now needs 48 hours. The team reduces scope by agreement, reschedules or obtains another qualified contribution before making the affected promise. Automatically generating cheaper emails does not remove the eight hours needed to handle the exception.

Other changes reopen different parts. If Vector still wants the limited trial but requires different customer-local preparation, obtain the feasible preparation conditions and rebuild the complete programme comparison. If Vector instead refuses the service method or its required data use, reopen the opportunity and offer before deciding whether a trial remains possible. If Luch later obtains the missing integration contribution, it can return for selection and capacity qualification; availability alone does not put it into the current two trials. If one trial succeeds, the other opportunities retain their own evidence and continuation.

#### MKT.14:5.2 - Repeatable actions with different receiving work

A wider programme maintains reliable information about named organisations and prepares three actions: clarify suitability, arrange an already chosen trial, or return a delivery exception. A new interest signal is a reason to inspect the opportunity, not proof of need or purchase intent. Staff use the current customer's work and conditions to choose the action. Where the relevant information is absent, they obtain it or stop the dependent action. Expansion requires capacity for all three continuations and for keeping the information current, not only capacity to send more messages.

#### MKT.14:5.3 - An educational community and an employer are different participants

A member of a voluntary evening study group asks for a worked example of reviewing a drawing. Her employer is also considering a paid trial for its design team. The organizer can send her the agreed example in response to her request. Would her request also book the employer's trial? The employer has placed no order and has given purchasing authority to its programme director. The director can consider a proposal for the design team. The organizer and the employer can book the trial once they agree on its work, resources and terms. The learner can use the example at her next group meeting whichever option the director chooses.

### MKT.14:6 - Bias-Annotation

Prestigious names, easy contacts and visible engagement can displace less conspicuous but more suitable opportunities. Pressure to standardise can conceal exceptions; pressure to personalise can repeat work that has a sound common basis. Compare attainable customer results and complete burden, preserving local refusals and constraints even when they make the apparent programme smaller.

### MKT.14:7 - Conformance Checklist

- Named organisations and separately actionable opportunities have qualified inclusion grounds and useful results.
- Can the programme owner justify the work each result requires, any shared contribution and the connections that make a joint result usable by its recipients?
- Shared preparation has stated application conditions, local adaptations, permitted information use and prepared performers.
- Every promised continuation has an effective receiver and adequate delivery conditions.
- Alternatives preserve the same required results and include complete burden, timing, economics and current obligations where consequential.
- Observed progress supports the receiving decisions without treating contact as purchase or purchase as benefit.
- Changes, exceptions and endings revise the affected opportunity and preserve other valid results.

### MKT.14:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | Correction |
| --- | --- |
| Treating one organisation as one buyer with one state. | Separate opportunities, participants and simultaneous conditions that change action. |
| Calling a sector list a justified programme. | Establish the common useful contribution and conditions of use. |
| Sharing a message while repeating or omitting all preparation. | Construct the reusable work, local adaptations and prepared receiving teams. |
| Comparing communication costs while omitting service and exceptions. | Compare complete alternatives for the same result and period. |
| Expanding automation before responses can be handled. | Obtain the information, action variants and capacity for the actual continuations. |

### MKT.14:9 - Consequences

The programme can reuse work without erasing separate customer purposes or promises. Its owner can choose, revise and finish opportunities on substantive grounds and see when apparent economies disappear under exceptions or support demand. More explicit preparation and coordination may be required, and a justified result may be a smaller programme or direct individual service.

### MKT.14:10 - Architectural Rationale

The programme has a distinct whole: selected organisations, related opportunities, shared and individual work, resources and continuing decisions. Offer construction, personal selection and contributor alignment each supply necessary results but do not themselves choose that whole. Keeping their outputs explicit preserves specialised competence while making the programme constructible and revisable.

### MKT.14:11 - SoTA-Echoing

For a bounded result within one organisation, **adapt** [Burgess's Scenario ABM](https://inflexiongroup.com/resources/what-is-scenario-abm/): relate the chosen outcome, preparation and available team effort. For shared work, **adapt** [Segment ABM](https://inflexiongroup.com/resources/how-is-segment-abm-used-today/): justify the group's common basis while retaining separate continuations. For broader repeated work, **adapt** [Programmatic ABM](https://inflexiongroup.com/resources/how-is-programmatic-abm-used-today/): prepare relevant organisation information, differentiated actions and their receiving work. These distinctions help choose a way of working; the reported engagement results alone do not establish causal benefit.

STR.8, MA.8 and OCE.11 contribute the conditions for sustaining the programme, its costs and funding over time, and the demands of change alongside continuing service. Use their results to establish what the programme can support and identify any outstanding condition for funding or execution.

### MKT.14:12 - Relations

MKT.1/12 supply qualified customer differences and inquiry; MKT.2/6 supply the useful contribution and offer; MKT.3/9 supply suitable contact and help; MKT.11 supplies effective contributors. MKT.4/6/7 preserve acquisition, use, continuation and ending as different results. MKT.10/13 qualify effect and deployment where those questions govern the programme.

Strategy and management accounting supply the wider sustaining and economic decisions. Service and method engineering construct missing provision; organisation and operations obtain and perform it. HCD and Community Management retain learning and voluntary cooperation when the same people also participate in a commercial programme.

### MKT.14:End

# Cross-pattern applications

These are constructed working cases. They show how the methods work together and how a change in conditions affects the choice. The figures and outcomes are assumed for the examples. Reuse the methods after recovering the conditions of the actual case.



## MKT.Application:1 - APP-MKT-SERVICE - Construct a service when a suitable variant is missing



### MKT.Application:1.1 - Recover the customer's result and the provider's constraint

A training provider has agreed to support a practical exercise in a booked room. The customer now requests an immediate move to another room. MKT.6 clarifies the intended benefit: participants need a quieter setting for their exercise. MKT.1 distinguishes the affected participants and their authority: the learner needs workable conditions, the organiser can agree the schedule, and the venue controls room access.

MKT.9 compares available variants against that result. The only worker prepared to move and check the equipment is performing a check that cannot safely be interrupted. The requested move and continuing the check are separately possible, but cannot both rely on that worker at the same time. A catalogue entry saying “room change available” does not resolve this conflict.



### MKT.Application:1.2 - Obtain a construction and compare whole alternatives

The provider uses SYSE.8 to commission a service design that preserves the needed learning activity and equipment conditions. Its request names the required room conditions, equipment readiness, timing, access and ongoing obligation. The designer uses C.32.MWA.PP to compare the proposed arrangements, including their demands alongside the ongoing equipment check and other commitments. The returned alternatives must identify the contributions that make each combination workable.

| Alternative | What must be supplied | Consequence for the offer |
| --- | --- | --- |
| Continue in the original room with an adequate local adjustment | Evidence that the adjustment permits the intended exercise; agreed use of that room. | Preserve the original schedule only if the learning activity remains viable. |
| Move after the equipment check | Room access, the worker's later availability, time to move and check, and a workable later learning sequence. | Obtain agreement to the changed schedule; retain consequences for participants who cannot stay. |
| Use another prepared worker or an already prepared partner room | Capability, access, equipment readiness and compatible assignments, including any coordination and cost. | Offer immediate continuation only after those conditions are supplied. |

Use HCD for a missing human capability or a changed learning arrangement, OCE for assignments and access, and Operations for admission and service continuation. An available worker without the relevant preparation is not an equivalent replacement. A suitably prepared partner room may be a new solution even if earlier configurations did not include it. Reuse prior reasoning to find relevant options and recheck it under the new conditions.



### MKT.Application:1.3 - Turn the returned arrangement into a truthful choice

Assume the later move is supplied, while immediate continuation remains unavailable. MKT.11 reconciles the changed service with existing commitments and names who will inform participants and perform the move. MKT.2 revises the relevant offer conditions. MKT.4 lets the customer compare the supported later move with an agreed deferral or cancellation. Offer an adjustment in the original room only if its learning conditions have also been established. The choice includes the changed time, assistance and venue access conditions.

MKT.8 is useful only if the schedule change has unclear consequences across participant activities. Its map can expose, for example, a learner's fixed departure and the point at which feedback would arrive. That result may require another HCD arrangement. When the local choice and its consequences are already understood, omit the map.

After the service, MKT.6 asks whether the intended useful result was obtained under the actual conditions. MKT.7 handles an unfinished obligation or necessary restoration. If the organisation later claims that the revised arrangement causes better outcomes, MKT.10 frames that additional question; that claim needs evidence comparing outcomes under the relevant alternatives.

The practical change is an offer grounded in the whole service. The combination is revisited if the room becomes inaccessible, preparation fails or the worker receives another incompatible obligation. Unaffected customer knowledge and learning content remain usable.



## MKT.Application:2 - APP-MKT-MEDIA - Keep a supportable offer through a changing intermediary

Use this application when a platform, publisher or other intermediary changes who encounters an offer, how it is expressed, what the provider can control or what the returned observations mean. A fixed invitation may become a family of assembled advertisements; a new placement may lack the observation or correction the original plan required. The useful result is a supported arrangement for the encounter and its receiving work, with a way to revise or stop the affected part.

The reader knows the offer and can obtain competent media, information-use and service contributions. Platform operations and applicable permissions must be available from those who operate the platform and those entitled to grant permission. When an agreed channel is adequate for an ordinary offer or a requested quotation, MKT.3 can supply the contact directly.



### MKT.Application:2.1 - Start from the offer and the work that can receive a response

Take MKT.2's supported contribution and MKT.3's intended audience, occasion and useful next response. MKT.11 supplies the receiving work and its limits. Distinguish a request for information, a suitable trial application and a purchase; the recipient must be able to recognize which result arrived and take the appropriate next action. Set the attempt's period and attainable volume from that work.

Consider a constructed assisted batch-reporting trial. The provider can map one approved sample with an operator's participation; it cannot supply unattended integration. A useful first response establishes whether the sample and operator can be available. In a fixed professional newsletter, the stipulated participation terms permit the placement, the publisher supplies the agreed expression and a named person receives replies. The invitation keeps assistance and the limited sample visible and asks for a suitability conversation. It does not request working files in a public form.

The initial arrangement is sufficient if those conditions hold. A different channel must preserve the supported contribution and receiving work, even when it changes the message's form or makes distribution cheaper.



### MKT.Application:2.2 - Obtain the intermediary's actual contribution

Use evidence for the particular media arrangement, obtaining specialist judgement where needed, to establish who selects the audience or context, combines or generates material, controls its placement, receives payment, reports events and can change or stop the exposure. Obtain the supported formats, information uses, available restrictions and important limits for this account and region. Compare only routes capable of serving the intended occasion. A fixed paid placement, an auction and organic visibility can require different work and supply different observations.

The professional return must connect a proposed setting with what it permits. A selectable objective is not a guarantee of the customer's later result. A preview does not establish that every future rendering can be examined. If a needed fact is unavailable, retain its effect on the proposal instead of assuming control.

For a programmatic purchase, [IAB Tech Lab's seller and supply-chain explanation](https://iabtechlab.com/sellers-json/) explains how to identify the sellers and intermediaries in a particular bid request. Use the applicable result if already verified, or match the request’s SupplyChain nodes to the corresponding sellers.json entries. For a claim that a seller is authorized to sell this inventory, inspect the applicable ads.txt or app-ads.txt declaration. If the purchase requires every intermediary to be known, a chain marked incomplete or a confidential entry that withholds identity leaves that requirement open on these records alone. A disclosed seller can still be checked individually. Evidence about sellers leaves audience attention and benefit to be established separately. A closed platform may supply a different account of its intermediary work.



When the same intermediary also lists, sells, fulfils or activates the offering, recover those contributions separately through MKT.11:4.2.1. The reporting trial's professional newsletter supplies exposure; it does not become the trial seller or provide the operator's time. A marketplace could supply additional contributions, but its advertising controls would not establish their terms or availability. Connect the actual seller, offer and provision to the response before changing the placement.

### MKT.Application:2.3 - Construct the permitted family of meanings

When material can be combined, judge the combinations the arrangement permits, not just each acceptable element or one favourable preview. Identify what can appear together, what can be omitted and what can be generated beyond the supplied elements. Group combinations by a difference that could change the inferred offer: assistance, scope, price, timing, expected result or required customer work. Apply MKT.3:4.3's meaning comparison to each consequential group.

In the reporting case, a heading promising a ready report, an image of automatic synchronisation and an optional sentence explaining specialist assistance can each seem reasonable in their original setting. A rendering that omits the sentence can imply unattended work. Correct information on a later page does not undo the expectation already created by that rendering.

Locate the condition where it can affect the initial interpretation. Revise an ambiguous element; separate incompatible material where the platform permits it; or use a format that keeps the necessary claim and condition together. Establish that the selected format enforces the constraint. A qualification covering this format may suffice. Obtain a demonstration when the remaining question or the commission calls for it. Recheck the retained family's meaning after that change. Where ambiguity can change the proposal, obtain an intended recipient's interpretation without supplying the expected answer first.

If generation or omission prevents a sufficient bound on the promise, choose a more controllable format or another route, narrow the supported claim where truthful, or decline that arrangement. Monitoring after exposure can reveal a failure, but cannot establish beforehand that uncontrolled expressions preserve the offer. The required assurance depends on the promise and consequences; this is not a demand to prove every possible human interpretation.

[Yandex's combinatorial-ad instructions](https://m.yandex.ru/support/direct/ru/unified-performance-campaign/create-comb-ad) illustrate the technical supplier: elements are assembled into advertisements, with preview and element-based reporting operations. The instructions do not establish arbitrary controls over combinations or complete observation of future meanings. Confirm the controls needed by this offer in the selected format. In the constructed case, assume the operator cannot guarantee retention of the assistance condition in the proposed combination format. The team retains a supplied fixed placement whose agreed expression preserves that condition.



### MKT.Application:2.4 - Connect observable events to the receiving decision

For each event used to choose or optimise placement, establish what produces it, its unit, available denominator, period and information conditions. A submitted form can register a request while leaving suitability, informed choice and useful use unknown. Give the recipient the question and the evidence or means needed to establish each result the decision requires. Use permitted information needed for that purpose; a stronger optimisation signal does not itself authorise another use of customer records.

A platform may offer a proxy for the desired result, a delayed signal or no suitable observation. Compare a qualified proxy with a separate receiving observation, a simpler arrangement or a narrower question. MKT.10 helps assess a claimed effect or compare costs when either question arises. MKT.12 can help resolve a missing customer or market fact. Neither produces an unavailable platform segment.

For example, [Google's Ads and AI Overviews explanation](https://support.google.com/google-ads/answer/16297775?hl=en) currently provides no placement-only targeting, opt-out or segmented reporting for ads within AI Overviews. A plan to buy only that placement and compare its isolated conversion rate therefore cannot be performed on this basis. Compare a supported broader campaign, another route or a different question. Organic visibility does not supply the missing paid-placement observation. Recheck the supplier's current conditions before use; this example asserts neither availability in every market nor better commercial results.



### MKT.Application:2.5 - Make exposure compatible with actual provision

Connect the displayed invitation, response operation and its recipient before relying on distribution. Try the path as the recipient encounters it. Confirm needed access, usable information, response time and capacity, including an exception. Obtain a supported means to reduce or stop new exposure when that continuation fails. Where a selective stop is unavailable, compare the broader stop and its lost useful contacts with another arrangement. Existing enquiries and commitments retain their applicable response or remedy.

Suppose the reporting provider has ten specialist-hours after existing obligations: two for common preparation, three for each of two trials including learning help, and two for exception support. Compatible customer windows and separate media and sales allocations are stipulated. Before commitments are made, the available specialist time falls to seven hours. One trial with the same preparation and reserve fits; two do not. MKT.11 obtains a later interval, another qualified provider or a supported one-trial offer. The media operator adjusts exposure or the invitation to that returned capacity. It is not enough to change an internal calendar while advertisements still invite reliance on two immediately available trials.

If two trials were already agreed, reducing new invitations does not discharge them. Obtain the applicable revised arrangement or remedy with the affected parties and include its work. A customer withdrawing external-data permission instead changes the dependent sample operation: obtain a permitted adequate input or a supported local arrangement, or defer that trial. Keep the established customer question and unrelated permitted work.



### MKT.Application:2.6 - Compare filtering and mistaken blocking from the affected purposes

A receiving organisation can filter commercial messages to protect attention and information conditions. In the reporting case, suppose a purchaser has requested the supported trial quotation, but the filter blocks it. Delivery failure establishes neither a refusal by the purchaser nor permission for the sender to circumvent the filter.

Use D.1–D.3 to recover the purchaser's need, the protection sought by the recipient organisation, the sender's contribution, other recipients' burdens and who can change the arrangement. Through D.4 compare retaining the block, disabling protection broadly, a narrowly authorised route for this requested quotation, or another agreed means. Ask the responsible operator what each option permits and requires.

Assume an existing authenticated portal can deliver the requested quotation without exposing unrelated messages, and both parties can use it within the needed period. Under the stipulated concerns for obtaining this requested answer and protecting other attention, that route preserves both purposes better than broad disabling or losing the answer. The recipient supplies the permission and the operator the access; the sender's commercial benefit supplies neither. Keep any added effort visible.

Now suppose the purchaser cannot access the portal and the authorised operator is unavailable before the deadline. The preferred route is no longer supplied. Check the other means permitted by the current agreement. If every such means misses the deadline, return the negative feasibility decision. Where an alternative might still work, identify the missing fact. A later deadline requires agreement and answers a revised order. Do not keep crediting the unavailable portal with its former result. If the value conflict or authority remains unresolved, return that question through D.4. D.5 is relevant to a separately claimed filtering or bias assurance. One blocked requested message neither establishes an overall filter error rate nor justifies abandoning protection.



### MKT.Application:2.7 - Revise the failed connection and preserve the useful remainder

Return a changed platform rendering rule to the permitted family and expression; a changed event definition to interpretation; an unsupported promise to offer and provision; and missing response access to its operator. If the cause is unknown and matters, investigate that question instead of assigning every silence to the message.

Follow dependencies in both directions. A narrower service can require changed material, feed, destination page and staff explanation. A platform that drops a previously retained qualifier can require another format before further exposure. Retain adequate customer evidence, supported offers and already obtained use results; repeat only the work whose conditions changed.

Recover the receiving result and the intermediary’s powers and limits. Use them to prepare permitted expressions, interpret observations for the decisions they can support and supply the response. If a connection fails, return to its missing condition or revise that connection. An adequate arrangement can continue when a new channel becomes available.



## MKT.Application:3 - APP-MKT-ORGANISATIONS - Turn a programme comparison into actual customer work



### MKT.Application:3.1 - Keep the programme's unit and result stable

Use MKT.14's case of Sever, Vector and Luch. There are three organisations and four opportunities: two can use a limited batch-file trial; two need continuous integration that is presently unavailable. The intended result for the two-week period is two supported trials plus two reasoned decisions about the missing integration. Comparing four meetings with that result would change the question.

MKT.12 asks what the programme owner must establish to decide about each opportunity. MKT.1 recovers users, decision holders, permissions and workflow. In the two integration cases, the same missing present capability has different consequences. Sever’s second department needs it during this period and receives a reasoned refusal. Luch can use a later qualified configuration and receives that recommendation and learns which local approval is still needed. The nine hours for qualification in MKT.14 include preparing these decisions from the engineering grounds. A question sent to engineering would leave those decisions outstanding.

MKT.6 helps the trial participants state the useful result and what they must contribute to obtain it. MKT.2 then constructs an offer and positioning against the customer’s alternatives. The common demonstration can explain a shared contribution. State explicitly that continuous integration is unavailable when explaining that demonstration.



### MKT.Application:3.2 - Compare the complete programme before promising its parts

MKT.14 compares separately prepared programmes with justified common preparation. Its worked account includes research and qualification, materials and preparation of the people doing the work, adaptation, trial execution, support, coordination and updates. The two alternatives require 44 and 40 person-hours for the same stated result. Forty hours are available in addition to existing service obligations. The common arrangement fits that total with no reserve; calendars, capability and cash remain separate conditions.

The programme owner uses that result with MKT.11 to secure the contributions and the work that will receive them. Sales receives the next action for each opportunity. Trial providers receive the accepted input, support and timing conditions. The programme owner receives the comparison, resource commitments and facts that reopen it.

MKT.3 can now invite an appropriate response. For a qualified batch trial, that may be confirmation of an agreed sample and time. For Luch, it may be the local decision about the later connector. Explain to Sever’s second department why integration cannot be offered this period. Keep the first department’s trial open. Sending the same purchase invitation to both would conceal the reason their actions differ.



### MKT.Application:3.3 - Perform the supported continuations and revise the whole when needed

MKT.4 makes each trial choice understandable and executable. It retains local consent, price, preparation, access and the receiving performer. MKT.9 selects the applicable variant. During delivery, MKT.6 checks the useful result and required help, while MKT.7 handles continued work or ending. The shared demonstration is prepared once; confidential samples and individual commitments remain separate.

Suppose Vector still wants the limited trial but requires different customer-local preparation. The team obtains feasible preparation conditions and rebuilds the complete programme comparison. If Vector instead refuses the service method or its required data use, reopen the opportunity and offer before deciding whether a trial remains possible. In a separate variation of the original 40-hour programme, a compulsory exception adds eight hours, so the programme needs 48. The owner must obtain support, agree a reduced result or agree a change in timing before making the additional promise. If automation reduces preparation, recalculate the whole programme, including its setup, checking and coordination costs. If continuous integration becomes available for Luch, qualify and compare the revised programme before adding a third trial.

MKT.13 asks whether the ordinary team can repeat this work at the proposed later scale. Observe who prepares the work, handles exceptions and supplies support. STR.8 and MA.8 retain the actual business contribution and dated financial alternatives. A planned positive contribution does not pay an earlier supplier bill.

MKT.10 is needed if a decision or a claim you need to support depends on the incremental effect of the common programme. Two completed trials alone describe what happened; they do not identify what the alternative would have produced. Retain the outcome, unit, comparison conditions and uncertainty appropriate to that question. A bounded programme can finish usefully without making that stronger claim.

This application connects qualification, offer, execution and revision around MKT.14's full construction. Its ordinary alternative is a ready, independent enquiry: respond through the direct methods without creating a shared programme whose coordination adds no useful result.



## MKT.Application:4 - APP-MKT-ACCOUNT - Carry a customer's changing question from first contact into useful work

Use this application when work with one organisation spans several people, meetings and decisions, and a locally successful conversation leaves the next contribution unclear. The result sought is a supported customer choice and useful receiving work, including a justified refusal or ending. Use MKT.4 directly for a settled ordinary purchase; a single adequate contact needs no account programme.

The [Reference explanation of understanding, agreement and ensuing work (Engineering.Reference:21)](../Engineering%20DPF%20Suite/ENGINEERING-DPF-SUITE-REFERENCE.md#engineeringreference21---they-understand-or-agree-why-does-the-needed-work-still-not-follow) develops the shared distinction between explanation, judgement, contribution and performance. This application adds how to prepare and revise the commercial work across encounters, carry its case through other people, and connect criterion work and negotiation to implementation. Constituent methods remain independently usable.

A working reminder is:

> Find the present question and the sources that can answer it → prepare a useful next contribution → develop and carry the grounds for choice → compare or change the offering → settle supported terms → help the result become useful → retain what holds and reopen what changed.

The phrases recall the connections below. They are not compulsory buying stages. One conversation can clarify criteria while exposing an implementation concern; the operator and purchaser can be answering different questions. Return to a question only when its answer is missing or has changed.



### MKT.Application:4.1 - Prepare an encounter that can change the work

Start from the customer's situation and the result still missing. Use a recent episode, current comparison or failed attempt to establish the question. Keep a reported problem, a possible explanation and a warranted reason for action distinct. Reuse sufficient knowledge before asking the customer for it again.

Set a concrete attainable objective for the encounter: obtain an introduction to the problem owner, clarify a consequential criterion, obtain permission for a sample, or agree who will prepare a proposed trial. “Build the relationship” does not say what the other party can use or what changed. The proposed objective must allow a useful correction, refusal or different next action.

Prepare from the question backward. Recover facts available elsewhere; identify the relationship, consequence or alternative that needs the participant's knowledge; prepare questions and suitable material for that relationship. For a consequence, trace the proposed connection before asserting a benefit: which extra work follows from this difficulty, for whom, under what conditions? Ask what would defeat the explanation as well as what supports it. MKT.12 supplies needed inquiry and MKT.1 the qualified customer situation; a domain expert supplies a missing technical or operating account.

After the encounter, compare what the encounter produced with the objective. An introduction received, a criterion clarified and a demonstration requested are different results. Preserve the new fact and its limits, identify who will use it, and prepare the next contribution from that changed state. A cordial meeting can leave the objective unmet; an unwelcome correction can settle it usefully. What happens between meetings also matters: a colleague can reject the case, a provider can withdraw support, or the customer can propose a better trial after reflection.



### MKT.Application:4.2 - Obtain access and let the case travel

Consider a constructed warehouse that loses dispatch time while correcting identifiers. A technically interested engineer offers a scanner demonstration. That contact provides access and technical knowledge; it does not establish the dispatch problem or authority to change the work.

The supplier asks for an introduction to dispatch staff and their supervisor. Before that meeting it learns enough about the identifier flow to ask useful questions. Dispatch describes a recent missed departure; the supervisor identifies which correction work mattered. The supplier checks the connection before counting benefits. Recorded downtime is not automatically saved cash, and the same loss described by two people is not two losses.

The next contribution is a case the supervisor can discuss with the data owner and purchaser. It explains the receiving result, alternatives, expected burden, grounds and unresolved question. If colleagues must rely on the supervisor’s explanation and its adequacy is uncertain, ask how the supervisor would make the case and answer their questions. Repair a missing explanation through EXD.4. If instructional preparation is needed, EXD.5 develops a generated explanation and correction; rehearsal is not a required sales ritual or evidence that colleagues will agree.

An internal sponsor's willingness is distinct from ability to explain and authority to decide. Identify whose judgement, resources or permission the next step needs. When no one can settle the linked questions alone, propose a joint discussion or decision group to the customer's responsible owner. State the decisions and contributions it would connect; that owner determines its remit and participation. A committee can remove otherwise indefinite waiting, but an existing sufficient decision route is cheaper.

Avoid making continuity depend on one person where a consequential change is plausible. With the customer's agreement, connect the other relevant participants and leave them a usable account. Do not contact everyone indiscriminately. If the sponsor leaves, recover who now owns the work and whether the case and authority still apply. The departure neither erases established technical facts nor transfers the old authority to the most receptive replacement. MKT.14 keeps separate opportunities within the organisation distinct.



### MKT.Application:4.3 - Turn grounds for action into a usable comparison

Once the warehouse accepts a reason to examine change, more emphasis on the old difficulty does not determine which option to choose. Compare retaining the current arrangement, improving identifier preparation, obtaining a reporting or correction service, and a supported scanner arrangement. MKT.2 makes what each alternative supplies and excludes clear; MKT.4 connects them to choice.

An experienced data owner may begin with interface and data-use criteria. Enter through how they judge adequacy, then relate that judgement to dispatch work. Another participant may still need to establish why any change is worthwhile. Carry the relevant answer to each, rather than assigning one stage to the whole organisation.

Use MKT.4:4.3.1 to choose criterion work. Derive an omitted condition from a qualified need; make an important fulfilled condition and its evidence usable; investigate an overlooked consideration; or address an important unmet condition through changed importance, meaning, an acceptable sacrifice or different provision. These choices have different inputs and results. The warehouse examples in MKT.4:5.3 explain why a continuity minimum selects provision work rather than a more persuasive price comparison.

When a property such as reliability is hard for the customer to judge, define what it means in this work, refine it into inspectable distinctions and return to its justified importance. Obtain relevant evidence about the mechanism and conditions. General criticism of a competitor's technology supplies no comparative conclusion. A technically supported causal explanation can be useful even when brand labels are not. Send the qualified explanation with the case when it passes to another decision group.

Compare vulnerability through importance, the customer's view of this offer and its view of alternatives. A competitor's improved model can erase an advantage without changing the customer's need. A faster device can outperform another and still fail the receiving workflow. Reopen the affected comparison when new evidence changes fit; retain unaffected criteria and facts. If a different arrangement is proposed, request the engineering and operating contributions it requires before inviting reliance.



### MKT.Application:4.4 - Investigate a concern and prepare an attainable agreement

A preferred option can still expose someone to an unacceptable consequence. The size of the decision for that person, its visibility, unfamiliar technology, replacing an established supplier or the reputation of an alternative can justify earlier inquiry. They establish neither a hidden motive nor a universal probability of hesitation.

Look for a consequential discrepancy to discuss: an apparently settled question returns, a previously available decision maker stops meeting, or a needed fact no longer reaches the group. Ask what changed and listen to the answer. The first concern can be the complete problem, a tentative way of raising it, or a symptom of another difficulty. Clarify with the person; do not impose the most commercially convenient interpretation.

In the warehouse, the purchaser asks for a discount after expressing preference for the scanners. The supplier asks which part of the proposed cost or exposure is unacceptable. The purchaser explains that an unsuccessful start would interrupt dispatch and leave operators without help. A cheaper unsupported launch does not answer that concern. The participants compare a supported bounded trial, a smaller start, another provider and deferral.

A grounded recommendation can reduce unnecessary search when it names the reasons, limits and serious alternatives and leaves the customer the decision. Use PSDA.14 for that contribution. A decision-changing unknown remains a reason to inquire. A trial is useful only if its question, inputs, available help and end can support the later choice.

If scope, price, timing or support can usefully change, use MKT.4:4.3.2 to prepare and revise the proposal. Carry the criteria into that preparation: which contribution matters to this customer, which reciprocal contribution is available, and which package each party can accept and perform? The training-and-data packages in MKT.4:5.4 show how this changes a conversation about discount into a feasible exchange. ECO.3/5 supply the exchange comparison; the required specialist and operating answers remain with their providers.

Raise a genuine impossibility when discovered. A data restriction or unavailable service cannot wait for a later supposed negotiation stage. Conversely, a known suitable purchase with accepted fixed terms needs no invented bargaining phase. Before treating a package as agreed, resolve important ambiguities, obtain the relevant decisions and return its conditions to those who will deliver and use it.



### MKT.Application:4.5 - Make implementation a receiving part of the agreement

Preparation for useful use often begins before the order. Include the operators' knowledge, actual inputs, permitted data, preparation time, learning, support and a workable response to failure in the proposed arrangement. Customer participation supplies contributions and correction; it is not a device for making the customer feel responsible for a deficient product.

In the warehouse, the trial must show that approved identifiers pass through the selected dispatch work with an available response to errors. It needs both a technically suitable configuration and performers able to do the work with the permitted help. MKT.6 constructs this receiving result. MKT.11 obtains the provider's answer about support. OCE.6 addresses a missing assignment, access or authority; OCE.11 reconciles setup, practice and recovery with continuing dispatch when their demands conflict.

Establish how the shared resource is allocated before making the promise. If an expert is needed for both the trial and an existing obligation at the same time, two separate statements of feasibility do not establish the joint arrangement. Change timing, scope or provision, or defer. The [purchase case in Engineering.Reference §21.6](../Engineering%20DPF%20Suite/ENGINEERING-DPF-SUITE-REFERENCE.md#engineeringreference216---purchase-case-agreement-survives-the-loss-of-support) develops this conflict and the selective return when support is lost.

A wrong identifier can come from source data, an unavailable correction rule, missing access, a configuration defect or the way someone performs the operation. For a restoration order, an authorised correction that works across the remaining possible causes may restore use. When diagnosis is commissioned or different causes require different remedies, establish which cause applies. If the person needs to learn part of the operation, use HCD.3 to locate it and HCD.9 to practise it with feedback. Correct an error and retry when needed. Timely assistance can keep dispatch working. To establish independent performance, observe the person performing the operation under the intended conditions of help.

Observe what the dispatch operation receives. A valid scan, an installed device, a confident operator and an on-time useful dispatch answer different questions. MKT.6 returns an inadequate contribution to its owner and preserves sufficient results. Early enthusiasm may justify keeping a conversation open; it does not establish a reliable reference case. Use another customer's account or contact within the permission already granted. Obtain any permission required for a new use and keep the reported benefit within its observed conditions.



### MKT.Application:4.6 - Choose continuation and reopen only the affected work

MKT.7 compares supported continuation, restoration, pause and ending against present usefulness and outstanding commitments. A new sale requires a newly worthwhile contribution. Owed support remains owed even if the customer declines expansion.

Suppose the agreed scanner installation works, yet improved identifier preparation elsewhere removes the reason to expand it. Reconsider the benefit and alternatives; more persuasion or training would repeat a settled question. The warehouse can end optional expansion while existing commitments are fulfilled.

Other changes select different returns. A departing sponsor changes access and authority; a newly competitive device changes the comparison; unavailable storage changes the proposed consumables arrangement; lost support changes the start or restoration; failure to perform with adequate inputs changes the capability question. Preserve the other warranted answers. Several preparations can continue together when their inputs and shared resources permit.

This application adapts the historical construction in Neil Rackham's *Major Account Sales Strategy* (1989), especially Chapters 2–9: preparation and revision between encounters, the internal passage of a case, criterion strategies, concerns, negotiation and implementation. Rackham's commercial objective includes winning and expanding accounts. Here the receiving result also permits declining an unsuitable purchase and ending optional work; selectively intensifying dissatisfaction or redefining criteria to favour the seller is not adopted as sufficient justification. The cases explain a construction under stated conditions, not its empirical superiority. The related MKT.4 source comparison qualifies the criterion and negotiation contributions; the Reference and supplying methods develop the other connected operations.



## MKT.Application:5 - APP-MKT-LEARNING - Connect a learning offer with personal development and voluntary exchange



### MKT.Application:5.1 - Recover the different purposes before building one arrangement

An analyst encounters a discussion of modelling practice in an independent professional community. She tries one comparison on her own work, asks a question, pauses consideration of a paid course, obtains a useful explanation and later considers a programme. Her employer wants more dependable analysis; she wants to make better modelling choices without surrendering every evening. The provider needs a sustainable offer. Community participants want useful exchange and a maintained practice. These purposes can cooperate, but none stands in for the others.

MKT.12 investigates the provider’s decision: which difficulty can a proposed programme help this audience address, and under what conditions? MKT.1 distinguishes the payer, learner, intended user of later work and holder of study time. MKT.6 helps formulate a useful result without turning the employer's chosen sales or productivity measure into the learner's personal goal. For this case, the proposed human contribution is to choose and justify an appropriate model on a later task under stated available help.

An early explanation can meet her need without a purchase. A pause may also reflect lack of time or further search. Can she now tell which course lets her practise choosing a model? Use MKT.8 only when tracing the connections changes a decision. Include her own work and outside discussion even if the provider recorded neither.



### MKT.Application:5.2 - Obtain the learning product and the personal programme

The provider can use HCD.28 or commission a learning designer to use it. Supply the later-work family, intended human contribution, candidate audience, subject material and service limits. The designer distinguishes a missing subject method from missing teaching or help and develops a route with meaningful entry differences, learning tasks, explanation, practice, feedback, later observation and provider conditions. Retain an adequate demonstration or supervised contribution when it supplies the learning action.

Choose the next contribution from what is missing. Use [FPF A.3.1.DR:4](../../FPF-Spec.md#a31dr4---solution) when a proposed way in documentary guidance needs its source meaning or status recovered. When observations or evidence about performances leave a reusable operation or criterion unclear, [FPF A.3.1.MR:4](../../FPF-Spec.md#a31mr4---solution) recovers provisional source-traceable candidate accounts or returns the limits of what the material supports. Apply [FPF A.3.1:4](../../FPF-Spec.md#a314---solution) directly when a candidate way is ready for the Method identity test. If no available way supplies the required contribution, obtain the missing construction from the relevant subject practice or Method Engineering.

Use [RMP.10:4](../RESEARCH-METHOD-PRACTICE-PRINCIPLES-FRAMEWORK.md#rmp104---solution) only when decision-changing uncertainty still needs a larger reconstruction programme; retain the returned accounts, variants, evidence limits and provisional status. If the required subject contribution is unavailable, narrow or defer that part of the learning promise while the gap remains.

Assume the subject basis is available. The product offers a supported individual route and a route containing selected shared episodes. HCD.2 compares those variants for this analyst using her actual preparation, later work, available time and protected contributions. A population description does not determine that personal choice. HCD.20 compares individual and group arrangements; HCD.21 establishes compatible participants only if interaction is useful. HCD.22 supplies a shared task whose individual contributions matter.

Choose the interaction from the missing learning operation. HCD.23 can arrange explanation and comparison of model choices; HCD.24 can develop evaluation and revision; HCD.25 can connect project comparison to the person's own use. HCD.26 helps regulate shared learning when actual work diverges from intention, while HCD.27 connects personal preparation and recovery with shared timing. The offer need not include every group method. The supported individual route remains a serious alternative when it better supplies the required work.

MKT.2 consumes the returned learning and service construction to form its promise and positioning. MKT.4 makes the choice meaningful: entry actions, later work, required participation, help, schedule, price, limitations and a possible refusal must be understandable. A paid place supplies neither personal preparation nor the employer's release of work time. If that release is missing, offer a supported later or differently scheduled route where adequate, or defer.



### MKT.Application:5.3 - Keep community participation workable alongside the offer

Community Management owns the useful exchanges and their conditions. CB.2 arranges the first exchange; CB.3 makes entry and changes of participation workable; CB.5 obtains and returns useful contributions. Someone who later shares a modelling example can contribute as a practitioner without being assigned recruitment work. CB.14 maintains a reusable repertoire when participants want that shared result.

CB.9 supplies the provision and agreed terms for community work. Suppose a sponsor offers to fund the discussion space in exchange for identifiable sales leads. That condition changes participant expectations and permitted information use. Resource holders and those authorised to make the community decision use CB.9/13 to agree any changed terms with affected participants. A possible result is separate voluntary discussion and an explicitly chosen commercial contact route; another is different sponsorship terms or declining the funding. A marketing programme cannot accept the obligation on participants' behalf.

MKT.14 applies only if the provider constructs a commercial programme for selected employers or other customer organisations. It can share justified preparation while preserving their separate opportunities and promises. It does not make the whole community one account, determine learners' personal programmes or claim every helpful exchange as commercial progress.



### MKT.Application:5.4 - Let a condition of the whole change the constituent action

Consider one worked provision conflict. In a particular week, a prepared facilitator has ten hours for the learning route, accepted community support and any new meeting after unrelated commitments. The promised learning route requires two hours of preparation and six hours of feedback during the period in which learners can revise. Accepted community support requires the remaining two hours. Preparing, holding and following up a proposed employer-sales meeting needs another two hours from the same person. The combined twelve hours exceed the ten supplied; all figures are constructed assumptions, not standard workload rates.

MKT.11 returns this conflict to the responsible owners before promising the meeting. OCE and Operations establish which work can be rescheduled or receive another capable person. HCD.28 checks the learning consequence of delayed or reduced feedback. CB.9 obtains agreement for any change to accepted community support. The programme can add a qualified contributor, move a meeting that can still achieve its purpose, reduce a promise by agreement or decline the added work.

Suppose the employer agrees to a later meeting and its preparation and follow-up, and the responsible owner supplies the required two hours from the facilitator's following week. The current week's ten hours remain allocated to the accepted learning and community work. The later meeting remains conditional on its own access and support being available.

The conflict can also be temporal. Two available hours after learners' revision deadline cannot supply feedback needed before it. During a shared explanation, withholding the answer long enough for the analyst to make a model choice may be part of learning, while offering the answer immediately may be good customer support in another situation. Recover the intended contribution before substituting the action. An AI answer can help with work; when the human must acquire the judgement, the arrangement must still obtain that person's choice, explanation, any needed correction and later performance under the declared help conditions.



### MKT.Application:5.5 - Judge and maintain the distinct results

MKT.6 asks whether the agreed result and help materialised. MKT.10 investigates the intervention’s effect when it matters to a decision or claim. MKT.7 handles commercial continuation, restoration or ending. Publication, purchase and satisfaction leave the learning question open. Attributing a gain in capability to the course requires separate evidence.

**What did the analyst learn to choose?** She can recognise a course that offers practice in model choice while still needing help to select a model. To judge transfer and retention (HCD), follow her choice and justification on later work with the help allowed. Who first noticed the decisive distinction? To learn whether she can find it herself, keep the relevant information available when withdrawing the tutor’s cue.

**What can her colleagues learn?** Ask which differences a model must resolve for the intended use ([B.5.MR §4.1](https://fpf.tools/B.5.MR:4.1)). A tutor rejects a model because it leaves each instrument’s error unknown. The analyst asks whether the readings agree closely enough. On one scale with constant additive errors, subtract readings taken at the same pressure. The pressure cancels. Compare the absolute difference with the allowed discrepancy. A model that gives this difference suffices to check agreement wherever the errors stay fixed. Both instruments could still be equally wrong. With the analyst’s permission the group can keep the illustration to teach the distinction between agreement and accuracy (CB.14). She can invite a colleague to question a criterion and find where they need help. Community members judge the value and burden of participating.

She may share a discovery without buying, study alone, seek further practice or stop. An employer programme must still respect her learning purpose and community terms. Keep the three arrangements distinct. If preparation, support, terms or intended work change, reopen only the affected choices.

## MKT.Application:End


# Marketing Principles Framework Sources and Edition Notes

## MKT.Sources:1 - Citation and reuse

Cite: Anatoly Levenchuk, *Marketing Principles Framework*, First edition, with the pattern or section used and the accessed publication version. The constructed cases can be adapted after recovering their assumptions. Original framework content uses the CC BY 4.0 terms linked at the opening; retain attribution and identify adaptations. Third-party material retains its own terms.

The [Architectural Reference](#marketing-principles-framework-architectural-reference) explains the connected language.

## MKT.Sources:End
