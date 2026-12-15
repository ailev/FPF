# Engineering DPF Suite Architectural Reference

**DocID:** `Engineering` within **FPF Library**.

> Understand the Engineering Suite’s composition and boundaries, find a method for your working question, and see how methods from different fields contribute to one decision.

- **Author:** Anatoly Levenchuk, with AI-assisted development and review
- **Version:** 22 November 2026
- **Status:** Eternal alpha: a working reference, revised as the Suite and its applications develop.
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) for original framework content; third-party material retains its own terms.
- **Publication:** [FPF Library repository](https://github.com/ailev/FPF)
- **Suite scope:** [Constituent disciplines and their connections (Engineering DPF Suite — Constituent DPFs and their different contributions)](README.md#constituent-dpfs-and-their-different-contributions)

Use this Reference while working on a problem. Section 0 explains the Suite's composition, what the specialized disciplines cover and how they connect. The question index points to a pattern and the result it can help you obtain. The worked cases show how those connections affect use, including how to combine contributions when one field cannot answer the whole question. The Engineering Suite edition includes five direct DPFs: Systems Engineering, Maintenance Engineering and Management, Knowledge-Corpus Access Engineering, Semantic Integration Engineering and Control Architecture Design. Management describes the organizational specialization, including Organization Change Engineering; Human Capability Engineering has its own specialized Suite. Some other suppliers are independent DPFs or belong to Foundational Thinking. Following a useful result does not by itself decide a field's disciplinary membership.

The engineering repertoire can form part of the Library’s [canon for a shared human–AI culture of thinking and acting](../../FPF-LIBRARY-REFERENCE.md#libraryreference13---a-canon-for-shared-humanai-culture). People and AI agents use its methods to connect reasoning with functioning systems and to develop their joint practice. For each contribution, identify who or what can provide it, the authority and support it requires, and how the results will be combined. Engineering results and their use can in turn make further development possible. The [professional-contribution account](#engineeringreference08---connect-professional-contributions-to-the-required-result) explains how to connect broad role names with the required work and its provision.

If you are new to the Suite, the [README (Engineering DPF Suite)](README.md) explains what a DPF is, what is available, and how to begin with colleagues or an AI assistant. If you already know which question you need to answer, use the [question index](#engineeringreference1---find-a-starting-pattern). Read the relevant pattern's Problem frame and Solution. In the worked example, identify what makes the method applicable and check the conditions in the pattern against your own case. When you need to relate a local result to the design, provision or use of the product, use the [system-thinking long mantra](#engineeringreference05---the-system-thinking-long-mantra-across-engineering-contributions).

Section addresses use `Engineering.Reference:n` and nested numbers. They identify sections of this Reference, not patterns. The contents links follow the heading hierarchy; a complete section includes its child sections up to the next heading of the same or a higher level.

## Contents

- [Engineering.Reference:0 - Engineering, specialization and maintenance](#engineeringreference0---engineering-specialization-and-maintenance)
  - [Engineering.Reference:0.1 - Organizational construction and change](#engineeringreference01---organizational-construction-and-change)
  - [Engineering.Reference:0.2 - Maintenance engineering and management](#engineeringreference02---maintenance-engineering-and-management)
  - [Engineering.Reference:0.3 - Specialization and use across Suite boundaries](#engineeringreference03---specialization-and-use-across-suite-boundaries)
  - [Engineering.Reference:0.4 - Capability development and wider performing practices](#engineeringreference04---capability-development-and-wider-performing-practices)
  - [Engineering.Reference:0.5 - The system-thinking long mantra across engineering contributions](#engineeringreference05---the-system-thinking-long-mantra-across-engineering-contributions)
  - [Engineering.Reference:0.6 - The elegance mantra and reducing repeated firefighting](#engineeringreference06---the-elegance-mantra-and-reducing-repeated-firefighting)
  - [Engineering.Reference:0.7 - Control architecture design](#engineeringreference07---control-architecture-design)
  - [Engineering.Reference:0.8 - Connect professional contributions to the required result](#engineeringreference08---connect-professional-contributions-to-the-required-result)
    - [Engineering.Reference:0.8.1 - Two questions behind the professional map](#engineeringreference081---two-questions-behind-the-professional-map)
    - [Engineering.Reference:0.8.2 - From contributions to roles and positions](#engineeringreference082---from-contributions-to-roles-and-positions)
    - [Engineering.Reference:0.8.3 - A product manager changes a maintenance service](#engineeringreference083---a-product-manager-changes-a-maintenance-service)
    - [Engineering.Reference:0.8.4 - Whose capability must change?](#engineeringreference084---whose-capability-must-change)
    - [Engineering.Reference:0.8.5 - Obtain the professional repertoire needed by this work](#engineeringreference085---obtain-the-professional-repertoire-needed-by-this-work)
    - [Engineering.Reference:0.8.6 - Reconsider the arrangement when its grounds change](#engineeringreference086---reconsider-the-arrangement-when-its-grounds-change)
- [Engineering.Reference:1 - Find a starting pattern](#engineeringreference1---find-a-starting-pattern) — System or method? Architecture, alternatives, evidence, organizational change, development advice, music and dance. What useful result should I obtain first?
  - [Engineering.Reference:1.1 - Begin before anyone asks for help](#engineeringreference11---begin-before-anyone-asks-for-help) — Ordinary work, successful adaptations, an unformulated objection, early cues, useful questions and attainable continuations.
  - [Engineering.Reference:1.2 - Understand a problem and prepare a recommendation](#engineeringreference12---understand-a-problem-and-prepare-a-recommendation)
  - [Engineering.Reference:1.3 - Choose a strategic direction and bounded commitment](#engineeringreference13---choose-a-strategic-direction-and-bounded-commitment) — Changed premises, uncertainty, directions, option families, worthwhile experiments, capability, robustness, authority, signals, simultaneous work and strategic practice.
  - [Engineering.Reference:1.4 - Engineer a system or a platform](#engineeringreference14---engineer-a-system-or-a-platform)
  - [Engineering.Reference:1.5 - Resolve a software-platform difficulty](#engineeringreference15---resolve-a-software-platform-difficulty) — User-task measurement, reliability objectives, alerts, release exposure, recovery, repetitive work and the first missing input.
  - [Engineering.Reference:1.6 - Connect separately governed meanings and representations](#engineeringreference16---connect-separately-governed-meanings-and-representations) — Semantic integration, model reuse or construction, source editions, correspondence, identity, provenance, transformation, interface, validation, semantic change and modular commons.
  - [Engineering.Reference:1.7 - Improve a method or an organization](#engineeringreference17---improve-a-method-or-an-organization) — Criteria for using a method, repertoire, source recovery and reconciliation, description comparison, source-grounded pattern-language production and refresh, organizational change.
  - [Engineering.Reference:1.8 - Select and use checklists without losing the work question](#engineeringreference18---select-and-use-checklists-without-losing-the-work-question) — Consequential omissions, question meaning, truthful answers, shared results, changed premises and checker qualification.
  - [Engineering.Reference:1.9 - Obtain and use an aesthetic distinction](#engineeringreference19---obtain-and-use-an-aesthetic-distinction)
  - [Engineering.Reference:1.10 - Work with rhythmic relations in performance and learning](#engineeringreference110---work-with-rhythmic-relations-in-performance-and-learning) — Continuing movement and articulation; timing; syllables and scores; variants; cues and layers; practice, transfer and observation.
  - [Engineering.Reference:1.11 - Model and change the bodily contribution to movement](#engineeringreference111---model-and-change-the-bodily-contribution-to-movement) — Experience and observation, bodily distinctions, effort, coordination, changing support and concurrent action.
  - [Engineering.Reference:1.12 - Develop a practice or a person's capability](#engineeringreference112---develop-a-practice-or-a-persons-capability) — Music and dance development; human-capability demand, target, profile, programme, practice, support, assessment, transfer, retention, revision, continuing development, repertoire and culture.
  - [Engineering.Reference:1.13 - Evaluate instructional material for its intended use](#engineeringreference113---evaluate-instructional-material-for-its-intended-use) — Worksheets, explanations, learning routes, evaluation specifications, reader tasks, assistance and material repair.
  - [Engineering.Reference:1.14 - Make an explanation understandable and usable](#engineeringreference114---make-an-explanation-understandable-and-usable) — Explanatory questions and grounds, examples, text and diagrams, dialogue, learner explanations and worthwhile repair.
  - [Engineering.Reference:1.15 - Keep an operation working](#engineeringreference115---keep-an-operation-working) — Operating subjects, admission, cases, priority, queues, buffers, constraints, capacity, human conditions, service commitments, accounts, quality, simultaneous work and culture.
  - [Engineering.Reference:1.16 - Explain resource use, costs and operating accounts](#engineeringreference116---explain-resource-use-costs-and-operating-accounts) — Resource demand, capacity, shared costs, profit and cash, forecasts, targets, margin differences, customer economics and accounting incentives.
  - [Engineering.Reference:1.17 - Model financial positions and effects](#engineeringreference117---model-financial-positions-and-effects) — Parties and groups, rights and duties, contractual events, conditional flows, actual effects and financial-service use.
  - [Engineering.Reference:1.18 - Value investments, arrange finance and manage liquidity](#engineeringreference118---value-investments-arrange-finance-and-manage-liquidity) — Cash and working capital, cost of capital, investments, valuation, options, financing, covenants, payouts, restructuring, exposure, treasury action and financial advice.
  - [Engineering.Reference:1.19 - Coordinate economic plans, exchanges and shared resources](#engineeringreference119---coordinate-economic-plans-exchanges-and-shared-resources) — Calculation, price response, discovery, commitments, private information, dependence, shared resources, local and wider orders, institutional change and rebound.
  - [Engineering.Reference:1.20 - Model dependence, spread and protective action](#engineeringreference120---model-dependence-spread-and-protective-action) — Continuation and usefulness, exposure and uptake, reconstruction, interacting variants, selection, diversion, protective targets and response feedback.
  - [Engineering.Reference:1.21 - Continue and change a shared practice](#engineeringreference121---continue-and-change-a-shared-practice) — Acquisition, reconstruction, onward transmission, support, method development and a warranted no-change result.
  - [Engineering.Reference:1.22 - Build a useful cultural or community contribution](#engineeringreference122---build-a-useful-cultural-or-community-contribution) — Useful offer, first exchange, voluntary participation, organising, rules, provision, value, continuation, shared decisions, repertoire and collective voice.
  - [Engineering.Reference:1.23 - Make corporate decisions and sustain governing contributions](#engineeringreference123---make-corporate-decisions-and-sustain-governing-contributions) — Rights, powers, governing roles, committees, conflicts, information, control, assurance, corporate acts, minority protection, accountability and governance practice.
  - [Engineering.Reference:1.24 - Fulfil an administrative request and improve its handling](#engineeringreference124---fulfil-an-administrative-request-and-improve-its-handling) — Participants, permissions, effective dates, provision, exceptions, obligations, records, controls, provider contributions and administrative burden.
  - [Engineering.Reference:1.25 - Maintain equipment and manage maintenance](#engineeringreference125---maintain-equipment-and-manage-maintenance) — Maintenance policy, failure and condition, diagnosis, spares, outage, protection, work, restored functioning, hand-back, history, fleet, Methods, simultaneous work and culture.
  - [Engineering.Reference:1.26 - Choose how to use and change engineered assets](#engineeringreference126---choose-how-to-use-and-change-engineered-assets) — One asset, asset systems, portfolio, continued use, renewal, replacement, service, whole cost, risk, shared constraints, timing, realized outcomes and asset-management practice.
  - [Engineering.Reference:1.27 - Qualify a research question or choose a design](#engineeringreference127---qualify-a-research-question-or-choose-a-design) — Research boundary, supplied-source stop, criticism-bearing design, evidence-sufficient stop, exact design hold.
  - [Engineering.Reference:1.28 - Make research executable and inspect its course](#engineeringreference128---make-research-executable-and-inspect-its-course) — Operationalization, protocol, observation and source choices, research trace, inherited records, reconstruction, loss and access.
  - [Engineering.Reference:1.29 - Analyze a claim or examine its credibility](#engineeringreference129---analyze-a-claim-or-examine-its-credibility) — Supported claims, consequential criticism, adequate supplied analysis, credibility threats, relevant examinations and qualified answers.
  - [Engineering.Reference:1.30 - Retain or improve a research Method](#engineeringreference130---retain-or-improve-a-research-method) — Method, description or implementation difficulty; supported retention or correction; worthwhile evidence; effects on research results.
- [Engineering.Reference:2 - Why examine a handover that arrives on time?](#engineeringreference2---why-examine-a-handover-that-arrives-on-time) — An on-time handover takes repeated reconstruction. Receiving use, naming conventions, provisional diagnosis, an available subject answer, support and a justified stop.
- [Engineering.Reference:3 - Should SensorCo prepare a service trial or continue with devices?](#engineeringreference3---should-sensorco-prepare-a-service-trial-or-continue-with-devices) — Viable continuation, four preparation days, enough evidence, data permission, protected reserve, fallback and qualified shared capacity.
- [Engineering.Reference:4 - How should we obtain climate control for a greenhouse?](#engineeringreference4---how-should-we-obtain-climate-control-for-a-greenhouse) — Buy, commission or build greenhouse control? Make or buy, AI assistance, integration, operating support, supplier access, fallback, real procurement evidence.
- [Engineering.Reference:5 - What should a small engineering team develop, obtain, or delegate?](#engineeringreference5---what-should-a-small-engineering-team-develop-obtain-or-delegate) — Develop people, obtain expertise or change the arrangement? Recruitment, training, providers, human and AI work, platforms, assignments, organizational choice.
- [Engineering.Reference:6 - Connect contributions, concerns and consequences across a whole project](#engineeringreference6---connect-contributions-concerns-and-consequences-across-a-whole-project) — Professional roles and actual contributions, local and whole results, independent acceptance, shared laboratory, organization change, capability, authority, provision and affected people.
  - [Engineering.Reference:6.1 - Recover the needed contribution from the whole result](#engineeringreference61---recover-the-needed-contribution-from-the-whole-result)
  - [Engineering.Reference:6.2 - Resolve the conflict at the relation that failed](#engineeringreference62---resolve-the-conflict-at-the-relation-that-failed)
  - [Engineering.Reference:6.3 - Carry the reasoning into a project that changes the organization](#engineeringreference63---carry-the-reasoning-into-a-project-that-changes-the-organization)
  - [Engineering.Reference:6.4 - Establish and exercise the arrangement](#engineeringreference64---establish-and-exercise-the-arrangement)
  - [Engineering.Reference:6.5 - Reconsider the affected choice when conditions change](#engineeringreference65---reconsider-the-affected-choice-when-conditions-change)
- [Engineering.Reference:7 - How should we set a target and judge a miss after conditions change?](#engineeringreference7---how-should-we-set-a-target-and-judge-a-miss-after-conditions-change) — Meaningful aims, comparison, honest forecasts, usable resources, dated funding, changed work, joint results and effective assessment consequences.
  - [Engineering.Reference:7.1 - Construct the ambition from the receiving work](#engineeringreference71---construct-the-ambition-from-the-receiving-work)
  - [Engineering.Reference:7.2 - Join the ambition to provision and dated money](#engineeringreference72---join-the-ambition-to-provision-and-dated-money)
  - [Engineering.Reference:7.3 - Respond when the work changes and the new outlook is unwelcome](#engineeringreference73---respond-when-the-work-changes-and-the-new-outlook-is-unwelcome)
  - [Engineering.Reference:7.4 - Interpret the miss without losing accountability or the joint result](#engineeringreference74---interpret-the-miss-without-losing-accountability-or-the-joint-result)
- [Engineering.Reference:8 - How can simpler administration leave less time for engineering?](#engineeringreference8---how-can-simpler-administration-leave-less-time-for-engineering) — Shifted burden, professional remedies, complete provision, capacity, introduction work, financial consequences and revision.
  - [Engineering.Reference:8.1 - Recover the work hidden by the service request](#engineeringreference81---recover-the-work-hidden-by-the-service-request)
  - [Engineering.Reference:8.2 - Compare the support and engineering work together](#engineeringreference82---compare-the-support-and-engineering-work-together)
  - [Engineering.Reference:8.3 - Follow released capacity to money and its receiving use](#engineeringreference83---follow-released-capacity-to-money-and-its-receiving-use)
  - [Engineering.Reference:8.4 - Establish provision and revise the contribution that fails](#engineeringreference84---establish-provision-and-revise-the-contribution-that-fails)
- [Engineering.Reference:9 - How can two archive services share staff without losing their commitments?](#engineeringreference9---how-can-two-archive-services-share-staff-without-losing-their-commitments) — Ready work, queues and buffers, shared staff, usable hours, variable load, constraint diagnosis, coordinated decisions.
- [Engineering.Reference:10 - Can we recommend a repair before it is ready to begin?](#engineeringreference10---can-we-recommend-a-repair-before-it-is-ready-to-begin) — Sufficient advice, spare applicability, operating capacity, whole outage, selected intervention, functioning and return to use.
- [Engineering.Reference:11 - How do we recommend a development direction?](#engineeringreference11---how-do-we-recommend-a-development-direction) — Advising, opportunities, comparison, uncertainty, exploration, programme choice, personal aims alongside continuing work, human and organizational development.
  - [Engineering.Reference:11.1 - Pursue a personal development aim while shared work continues](#engineeringreference111---pursue-a-personal-development-aim-while-shared-work-continues)
  - [Engineering.Reference:11.2 - Recommend a programme before the learners are known](#engineeringreference112---recommend-a-programme-before-the-learners-are-known)
- [Engineering.Reference:12 - Should we scale a partner dance event after one successful showcase?](#engineeringreference12---should-we-scale-a-partner-dance-event-after-one-successful-showcase) — Rehearsal, unfamiliar partners, transfer, performance conditions, teaching method, support environment.
- [Engineering.Reference:13 - What does an engineer need to develop for future release work?](#engineeringreference13---what-does-an-engineer-need-to-develop-for-future-release-work) — Future work, representative observations, critical errors, capability, misleading training diagnoses, balanced development.
- [Engineering.Reference:14 - How can AP242 and QIF answer one configuration-bound inspection question?](#engineeringreference14---how-can-ap242-and-qif-answer-one-configuration-bound-inspection-question) — Semantic integration, source editions, correspondence, identity, provenance, transformation, interface, validation.
- [Engineering.Reference:15 - Can protective review work with the capacity we have?](#engineeringreference15---can-protective-review-work-with-the-capacity-we-have) — Expected errors, interception, usable review time, other commitments and a feasible combined response.
- [Engineering.Reference:16 - Learn to recover and change a way of working](#engineeringreference16---learn-to-recover-and-change-a-way-of-working) — Records, candidate explanations, a first attempt, self-checking, individual feedback, construction and changed conditions.
  - [Engineering.Reference:16.1 - Start with what happened](#engineeringreference161---start-with-what-happened)
  - [Engineering.Reference:16.2 - Build a rule for the receiving team](#engineeringreference162---build-a-rule-for-the-receiving-team)
  - [Engineering.Reference:16.3 - Change a condition that matters](#engineeringreference163---change-a-condition-that-matters)
  - [Engineering.Reference:16.4 - Try the reasoning on editorial work](#engineeringreference164---try-the-reasoning-on-editorial-work)
  - [Engineering.Reference:16.5 - Return to work you know](#engineeringreference165---return-to-work-you-know)
  - [Engineering.Reference:16.6 - Arrange useful feedback](#engineeringreference166---arrange-useful-feedback)
  - [Engineering.Reference:16.7 - Sources and further practice](#engineeringreference167---sources-and-further-practice)
- [Engineering.Reference:17 - How can we share a method without losing the means to develop it?](#engineeringreference17---how-can-we-share-a-method-without-losing-the-means-to-develop-it) — An AI-assisted practice, different receiving capabilities, limited specialist time, explanation, teacher feedback, continued development and changed selection conditions.
  - [Engineering.Reference:17.1 - Obtain an explanation and another teacher's contribution](#engineeringreference171---obtain-an-explanation-and-another-teachers-contribution)
  - [Engineering.Reference:17.2 - When the conditions change](#engineeringreference172---when-the-conditions-change)
- [Engineering.Reference:18 - How can aesthetic form contribute to the work we need?](#engineeringreference18---how-can-aesthetic-form-contribute-to-the-work-we-need)
  - [Engineering.Reference:18.1 - Obtain a distinction that explains recognizable character](#engineeringreference181---obtain-a-distinction-that-explains-recognizable-character) — Obtain an aesthetic distinction. Style, resemblance, controlled transformations, competing relations, perceptual availability and limits of separation.
  - [Engineering.Reference:18.2 - Construct an expressive variant for the intended use](#engineeringreference182---construct-an-expressive-variant-for-the-intended-use) — Construct form for its intended use. Industrial design, narrative stylistics, research stimuli, bodily and temporal expression, function, response and further use.
  - [Engineering.Reference:18.3 - Industrial design: a recognizable handle that still admits the hand](#engineeringreference183---industrial-design-a-recognizable-handle-that-still-admits-the-hand)
  - [Engineering.Reference:18.4 - Narrative style: transfer the relation and expose an impossible separation](#engineeringreference184---narrative-style-transfer-the-relation-and-expose-an-impossible-separation)
  - [Engineering.Reference:18.5 - Expressive material as a discriminating research presentation](#engineeringreference185---expressive-material-as-a-discriminating-research-presentation)
  - [Engineering.Reference:18.6 - Bodily and temporal distinctions in expressive action](#engineeringreference186---bodily-and-temporal-distinctions-in-expressive-action)
  - [Engineering.Reference:18.7 - When the needed expression requires new means](#engineeringreference187---when-the-needed-expression-requires-new-means)
  - [Engineering.Reference:18.8 - Keep scale, purpose and the supported conclusion explicit](#engineeringreference188---keep-scale-purpose-and-the-supported-conclusion-explicit)
- [Engineering.Reference:19 - Make an available contribution work in the whole task](#engineeringreference19---make-an-available-contribution-work-in-the-whole-task) — Choose and perform a complete way now; distinguish support benefit from selection; compare recurring repairs, prediction, reusable tools, informative experience and human capability development.
  - [Engineering.Reference:19.1 - A reminder for returning to the whole task](#engineeringreference191---a-reminder-for-returning-to-the-whole-task)
  - [Engineering.Reference:19.2 - Expand the question that matters now](#engineeringreference192---expand-the-question-that-matters-now)
  - [Engineering.Reference:19.3 - Choose and perform a way to complete the current task](#engineeringreference193---choose-and-perform-a-way-to-complete-the-current-task)
  - [Engineering.Reference:19.4 - A reminder for the current continuation](#engineeringreference194---a-reminder-for-the-current-continuation)
  - [Engineering.Reference:19.5 - Case A: an agent must obtain an actual engineering result](#engineeringreference195---case-a-an-agent-must-obtain-an-actual-engineering-result)
  - [Engineering.Reference:19.6 - Understand a collaborator before choosing the next contribution](#engineeringreference196---understand-a-collaborator-before-choosing-the-next-contribution)
    - [Engineering.Reference:19.6.1 - Construct alternatives from the contribution that is at risk](#engineeringreference1961---construct-alternatives-from-the-contribution-that-is-at-risk)
    - [Engineering.Reference:19.6.2 - Choose an observation by the work it can change](#engineeringreference1962---choose-an-observation-by-the-work-it-can-change)
    - [Engineering.Reference:19.6.3 - Revise the account and perform the changed continuation](#engineeringreference1963---revise-the-account-and-perform-the-changed-continuation)
    - [Engineering.Reference:19.6.4 - Adapt the observation to the participant and the claim](#engineeringreference1964---adapt-the-observation-to-the-participant-and-the-claim)
  - [Engineering.Reference:19.7 - Develop the arrangement across attempts](#engineeringreference197---develop-the-arrangement-across-attempts)
    - [Engineering.Reference:19.7.1 - A reminder for development across attempts](#engineeringreference1971---a-reminder-for-development-across-attempts)
    - [Engineering.Reference:19.7.2 - A1. Consume the returned premise while the model stays fixed](#engineeringreference1972---a1-consume-the-returned-premise-while-the-model-stays-fixed)
    - [Engineering.Reference:19.7.3 - A2. Let delayed consequences change the next choice](#engineeringreference1973---a2-let-delayed-consequences-change-the-next-choice)
    - [Engineering.Reference:19.7.4 - A3. Construct informative experience before changing the controller](#engineeringreference1974---a3-construct-informative-experience-before-changing-the-controller)
    - [Engineering.Reference:19.7.5 - Choose and construct useful experience](#engineeringreference1975---choose-and-construct-useful-experience) — Tasks from documents, new teaching interactions, combined procedures, actual use and changed conditions.
  - [Engineering.Reference:19.8 - Case B: a timely cue must enter a coordinated bodily action](#engineeringreference198---case-b-a-timely-cue-must-enter-a-coordinated-bodily-action)
  - [Engineering.Reference:19.9 - Case C: make a repeated calculation obtainable and adaptable](#engineeringreference199---case-c-make-a-repeated-calculation-obtainable-and-adaptable)
  - [Engineering.Reference:19.10 - Available continuations when an agent has a usable procedure](#engineeringreference1910---available-continuations-when-an-agent-has-a-usable-procedure) — Formal conditional-structure description: constituents, obtaining descriptive relations, constraints, case facts and separate availability judgements.
    - [Engineering.Reference:19.10.1 - Constituents and local loci](#engineeringreference19101---constituents-and-local-loci)
    - [Engineering.Reference:19.10.2 - Obtaining relations selected by G](#engineeringreference19102---obtaining-relations-selected-by-g)
    - [Engineering.Reference:19.10.3 - Constraints and potential continuations](#engineeringreference19103---constraints-and-potential-continuations)
    - [Engineering.Reference:19.10.4 - Case inputs and their scope](#engineeringreference19104---case-inputs-and-their-scope)
    - [Engineering.Reference:19.10.5 - Separate judgements and derived current sets](#engineeringreference19105---separate-judgements-and-derived-current-sets)
  - [Engineering.Reference:19.11 - A changed source changes the available continuation](#engineeringreference1911---a-changed-source-changes-the-available-continuation) — A separate demonstrative episteme compares initial and changed-edition availability while keeping the selected structure fixed.
  - [Engineering.Reference:19.12 - Which configured continuation has its conditions now?](#engineeringreference1912---which-configured-continuation-has-its-conditions-now)
    - [Engineering.Reference:19.12.1 - Descriptive relations selected by Gc](#engineeringreference19121---descriptive-relations-selected-by-gc)
  - [Engineering.Reference:19.13 - A lost input and a smaller budget change different continuations](#engineeringreference1913---a-lost-input-and-a-smaller-budget-change-different-continuations)
  - [Engineering.Reference:19.14 - Can development proceed while current work is blocked?](#engineeringreference1914---can-development-proceed-while-current-work-is-blocked)
    - [Engineering.Reference:19.14.1 - Descriptive relations selected by Gd](#engineeringreference19141---descriptive-relations-selected-by-gd)
  - [Engineering.Reference:19.15 - Available construction is different from a qualified result](#engineeringreference1915---available-construction-is-different-from-a-qualified-result)
- [Engineering.Reference:20 - Explore a situation through goals and dependencies](#engineeringreference20---explore-a-situation-through-goals-and-dependencies) — Use PSDA.20 for the whole inquiry; connect model questions and results to engineering, organizational coordination and actual work.
  - [Engineering.Reference:20.1 - Let the question determine what to model](#engineeringreference201---let-the-question-determine-what-to-model)
  - [Engineering.Reference:20.2 - Connect provision to the reasons on both sides](#engineeringreference202---connect-provision-to-the-reasons-on-both-sides)
  - [Engineering.Reference:20.3 - Show the part of the model needed for the current question](#engineeringreference203---show-the-part-of-the-model-needed-for-the-current-question)
  - [Engineering.Reference:20.4 - Turn a working question into an analysis, then recover its meaning](#engineeringreference204---turn-a-working-question-into-an-analysis-then-recover-its-meaning)
  - [Engineering.Reference:20.5 - Use surprising results to discover a different problem](#engineeringreference205---use-surprising-results-to-discover-a-different-problem)
  - [Engineering.Reference:20.6 - Stop with a usable answer and preserve the right return](#engineeringreference206---stop-with-a-usable-answer-and-preserve-the-right-return)
  - [Engineering.Reference:20.7 - Language, analysis and evidence have different limits](#engineeringreference207---language-analysis-and-evidence-have-different-limits)
- [Engineering.Reference:21 - They understand or agree; why does the needed work still not follow?](#engineeringreference21---they-understand-or-agree-why-does-the-needed-work-still-not-follow) — Examine the basis of a disputed directive. Work with advisers on an organizational decision, revise or decline an inadequate proposal and connect an agreed start to a useful first handover.
  - [Engineering.Reference:21.1 - Recover the question and develop the reasons](#engineeringreference211---recover-the-question-and-develop-the-reasons)
  - [Engineering.Reference:21.2 - Examine the proposed means and affected concerns](#engineeringreference212---examine-the-proposed-means-and-affected-concerns)
  - [Engineering.Reference:21.3 - Examine a disputed basis for requiring work](#engineeringreference213---examine-a-disputed-basis-for-requiring-work)
    - [Engineering.Reference:21.3.1 - Reporting: a claimed extension of authority](#engineeringreference2131---reporting-a-claimed-extension-of-authority)
    - [Engineering.Reference:21.3.2 - An asserted earlier undertaking](#engineeringreference2132---an-asserted-earlier-undertaking)
    - [Engineering.Reference:21.3.3 - An ordinary request outside the offer](#engineeringreference2133---an-ordinary-request-outside-the-offer)
  - [Engineering.Reference:21.4 - Find the contribution that is still missing](#engineeringreference214---find-the-contribution-that-is-still-missing)
  - [Engineering.Reference:21.5 - Connect the returned result to its use](#engineeringreference215---connect-the-returned-result-to-its-use)
  - [Engineering.Reference:21.6 - Purchase case: agreement survives the loss of support](#engineeringreference216---purchase-case-agreement-survives-the-loss-of-support)
    - [Engineering.Reference:21.6.1 - Revise the proposed data use before arranging the trial](#engineeringreference2161---revise-the-proposed-data-use-before-arranging-the-trial)
    - [Engineering.Reference:21.6.2 - Carry the chosen conditions into the trial and launch](#engineeringreference2162---carry-the-chosen-conditions-into-the-trial-and-launch)
  - [Engineering.Reference:21.7 - Internal-change case: distinguish choosing the action from performing it](#engineeringreference217---internal-change-case-distinguish-choosing-the-action-from-performing-it)
    - [Engineering.Reference:21.7.1 - Prepare the decision with the people whose judgement matters](#engineeringreference2171---prepare-the-decision-with-the-people-whose-judgement-matters)
    - [Engineering.Reference:21.7.2 - Make the agreed start visible and obtain the first result](#engineeringreference2172---make-the-agreed-start-visible-and-obtain-the-first-result)
  - [Engineering.Reference:21.8 - A working mantra and the continuations it leaves open](#engineeringreference218---a-working-mantra-and-the-continuations-it-leaves-open)
- [Engineering.Reference:22 - How can a team organise search while keeping current service workable?](#engineeringreference22---how-can-a-team-organise-search-while-keeping-current-service-workable) — Complete arrangements, shared scarce support, commercial and technical answers, trial conditions and receiving work.
  - [Engineering.Reference:22.1 - The result sought and the work that must continue](#engineeringreference221---the-result-sought-and-the-work-that-must-continue)
  - [Engineering.Reference:22.2 - Compare complete ways to obtain the same answer](#engineeringreference222---compare-complete-ways-to-obtain-the-same-answer)
  - [Engineering.Reference:22.3 - Make the selected arrangement effective and preserve the experiment's limits](#engineeringreference223---make-the-selected-arrangement-effective-and-preserve-the-experiments-limits)
  - [Engineering.Reference:22.4 - Return the result with the work required to use it](#engineeringreference224---return-the-result-with-the-work-required-to-use-it)
  - [Engineering.Reference:22.5 - Source use and ordinary stopping point](#engineeringreference225---source-use-and-ordinary-stopping-point)
- [Engineering.Reference:23 - Interpret a source and revise what follows](#engineeringreference23---interpret-a-source-and-revise-what-follows) — Hermeneutics and interpretation; local meaning, changed evidence or question, revised conclusions, source history and sufficient reading.
  - [Engineering.Reference:23.1 - Read the provision against its exception](#engineeringreference231---read-the-provision-against-its-exception)
  - [Engineering.Reference:23.2 - Carry the corrected reading into the design](#engineeringreference232---carry-the-corrected-reading-into-the-design)
  - [Engineering.Reference:23.3 - Change the question while keeping the source](#engineeringreference233---change-the-question-while-keeping-the-source)
  - [Engineering.Reference:23.4 - Follow changed wording into practice](#engineeringreference234---follow-changed-wording-into-practice)
  - [Engineering.Reference:23.5 - Select the contribution that can answer the receiving question](#engineeringreference235---select-the-contribution-that-can-answer-the-receiving-question)
  - [Engineering.Reference:23.6 - Return a usable answer and stop at its proper scope](#engineeringreference236---return-a-usable-answer-and-stop-at-its-proper-scope)
- [Engineering.Reference:24 - How can independently maintained corpora supply one usable working environment?](#engineeringreference24---how-can-independently-maintained-corpora-supply-one-usable-working-environment) — Compose independently maintained corpora. Release selection, shared definitions, local amendments, complete reading, adapters, independent change and consumer adoption.
  - [Engineering.Reference:24.1 - Start with the receiving operation](#engineeringreference241---start-with-the-receiving-operation)
  - [Engineering.Reference:24.2 - Preserve the source and distinguish its representations](#engineeringreference242---preserve-the-source-and-distinguish-its-representations)
  - [Engineering.Reference:24.3 - Derive a composition from actual use](#engineeringreference243---derive-a-composition-from-actual-use)
  - [Engineering.Reference:24.4 - Keep local changes explicit about what they do](#engineeringreference244---keep-local-changes-explicit-about-what-they-do)
  - [Engineering.Reference:24.5 - Decide what must be present now](#engineeringreference245---decide-what-must-be-present-now)
  - [Engineering.Reference:24.6 - Make both readers perform the promised operation](#engineeringreference246---make-both-readers-perform-the-promised-operation)
  - [Engineering.Reference:24.7 - Preserve meaning through a translation or adapter chain](#engineeringreference247---preserve-meaning-through-a-translation-or-adapter-chain)
  - [Engineering.Reference:24.8 - Separate distributed editing, accepted release and adoption](#engineeringreference248---separate-distributed-editing-accepted-release-and-adoption)
  - [Engineering.Reference:24.9 - Provide the selected environment and use its answer](#engineeringreference249---provide-the-selected-environment-and-use-its-answer)
  - [Engineering.Reference:24.10 - Keep an open read coherent while another generation is prepared](#engineeringreference2410---keep-an-open-read-coherent-while-another-generation-is-prepared)
  - [Engineering.Reference:24.11 - Reconsider the affected reliance and feed discovery back into composition](#engineeringreference2411---reconsider-the-affected-reliance-and-feed-discovery-back-into-composition)
  - [Engineering.Reference:24.12 - What to exercise before relying on this arrangement](#engineeringreference2412---what-to-exercise-before-relying-on-this-arrangement)
- [Engineering.Reference:25 - Combine results and handle a missing input](#engineeringreference25---combine-results-and-handle-a-missing-input) — Specialist requests, several views of the same work, evidence limits, changed circumstances, when to revisit a decision.
  - [Engineering.Reference:25.1 - Which parts of a method must work together?](#engineeringreference251---which-parts-of-a-method-must-work-together) — Check which actions must be possible together, which share resources and which rely on outside help. Decide what a test of one action can establish about the whole.
  - [Engineering.Reference:25.2 - When does learning a movement also require developing its teaching?](#engineeringreference252---when-does-learning-a-movement-also-require-developing-its-teaching) — Bodily contribution, practice, available help, learning to teach, related development projects and concurrent enactment.
  - [Engineering.Reference:25.3 - How can attention move while the whole action continues?](#engineeringreference253---how-can-attention-move-while-the-whole-action-continues) — Timely observation, concurrent methods, missed events, bodily coordination, teacher support and independent use.
  - [Engineering.Reference:25.4 - When the way of working is itself the problem](#engineeringreference254---when-the-way-of-working-is-itself-the-problem)
  - [Engineering.Reference:25.5 - When source material should change a pattern language](#engineeringreference255---when-source-material-should-change-a-pattern-language)
  - [Engineering.Reference:25.6 - When several management views describe the same work](#engineeringreference256---when-several-management-views-describe-the-same-work)
  - [Engineering.Reference:25.7 - When the case or a relied-on source changes](#engineeringreference257---when-the-case-or-a-relied-on-source-changes)
- [Engineering.Reference:26 - Construct a guard, a learning update and an audit policy](#engineeringreference26---construct-a-guard-a-learning-update-and-an-audit-policy) — Policy interpretation, executable checks, feedback and action updates, finite audit calculation and actual intervention.
  - [Engineering.Reference:26.1 - Derive the check that the executor needs](#engineeringreference261---derive-the-check-that-the-executor-needs)
  - [Engineering.Reference:26.2 - Put the check on the action path and revise it under authority](#engineeringreference262---put-the-check-on-the-action-path-and-revise-it-under-authority)
  - [Engineering.Reference:26.3 - Prepare experience that can change the intended choice](#engineeringreference263---prepare-experience-that-can-change-the-intended-choice)
  - [Engineering.Reference:26.4 - Compute the update and use the changed rule](#engineeringreference264---compute-the-update-and-use-the-changed-rule)
    - [Engineering.Reference:26.4.1 - Learn from interleaved actions and observations](#engineeringreference2641---learn-from-interleaved-actions-and-observations)
      - [Engineering.Reference:26.4.1.1 - Keep the generated choices and their available histories](#engineeringreference26411---keep-the-generated-choices-and-their-available-histories)
      - [Engineering.Reference:26.4.1.2 - Calculate an outcome update and consume it](#engineeringreference26412---calculate-an-outcome-update-and-consume-it)
      - [Engineering.Reference:26.4.1.3 - Obtain a separate reason to credit a call](#engineeringreference26413---obtain-a-separate-reason-to-credit-a-call)
      - [Engineering.Reference:26.4.1.4 - Supply preparation and preference inputs when those branches are selected](#engineeringreference26414---supply-preparation-and-preference-inputs-when-those-branches-are-selected)
      - [Engineering.Reference:26.4.1.5 - Change the learned objective deliberately](#engineeringreference26415---change-the-learned-objective-deliberately)
    - [Engineering.Reference:26.4.2 - Allocate training attempts and select the update](#engineeringreference2642---allocate-training-attempts-and-select-the-update)
      - [Engineering.Reference:26.4.2.1 - Obtain a measure that can support the proposed decision](#engineeringreference26421---obtain-a-measure-that-can-support-the-proposed-decision)
      - [Engineering.Reference:26.4.2.2 - Allocate attempts and reserve the work needed to finish them](#engineeringreference26422---allocate-attempts-and-reserve-the-work-needed-to-finish-them)
      - [Engineering.Reference:26.4.2.3 - Execute the selected continuations and prepare their learning records](#engineeringreference26423---execute-the-selected-continuations-and-prepare-their-learning-records)
      - [Engineering.Reference:26.4.2.4 - Select modulation and the backward operation separately](#engineeringreference26424---select-modulation-and-the-backward-operation-separately)
      - [Engineering.Reference:26.4.2.5 - Run the finite construction and use the changed policy](#engineeringreference26425---run-the-finite-construction-and-use-the-changed-policy)
      - [Engineering.Reference:26.4.2.6 - Compare another modulation and assess the complete arrangement](#engineeringreference26426---compare-another-modulation-and-assess-the-complete-arrangement)
    - [Engineering.Reference:26.4.3 - Learn a strategy together with its execution](#engineeringreference2643---learn-a-strategy-together-with-its-execution)
      - [Engineering.Reference:26.4.3.1 - Choose what the strategy score is meant to improve](#engineeringreference26431---choose-what-the-strategy-score-is-meant-to-improve)
      - [Engineering.Reference:26.4.3.2 - Construct the two learning comparisons](#engineeringreference26432---construct-the-two-learning-comparisons)
      - [Engineering.Reference:26.4.3.3 - Generate attempts, update and use the result](#engineeringreference26433---generate-attempts-update-and-use-the-result)
      - [Engineering.Reference:26.4.3.4 - Change the inference when success is not controllable](#engineeringreference26434---change-the-inference-when-success-is-not-controllable)
    - [Engineering.Reference:26.4.4 - Learn actions whose value persists across sessions](#engineeringreference2644---learn-actions-whose-value-persists-across-sessions)
      - [Engineering.Reference:26.4.4.1 - Obtain continuation credit at the session boundary](#engineeringreference26441---obtain-continuation-credit-at-the-session-boundary)
      - [Engineering.Reference:26.4.4.2 - Execute continuations, obtain a first update and retain its result](#engineeringreference26442---execute-continuations-obtain-a-first-update-and-retain-its-result)
      - [Engineering.Reference:26.4.4.3 - Recalculate recurrence and the reliability of help](#engineeringreference26443---recalculate-recurrence-and-the-reliability-of-help)
      - [Engineering.Reference:26.4.4.4 - Choose a different estimator or a different learned memory operation](#engineeringreference26444---choose-a-different-estimator-or-a-different-learned-memory-operation)
    - [Engineering.Reference:26.4.5 - Transfer a procedure through teacher-guided learning](#engineeringreference2645---transfer-a-procedure-through-teacher-guided-learning)
      - [Engineering.Reference:26.4.5.1 - Recover the procedure and the observations it needs](#engineeringreference26451---recover-the-procedure-and-the-observations-it-needs)
      - [Engineering.Reference:26.4.5.2 - Choose the teaching target and its probability domain](#engineeringreference26452---choose-the-teaching-target-and-its-probability-domain)
      - [Engineering.Reference:26.4.5.3 - Fit a first policy and use the fresh return](#engineeringreference26453---fit-a-first-policy-and-use-the-fresh-return)
      - [Engineering.Reference:26.4.5.4 - Compute guidance on histories reached by the student](#engineeringreference26454---compute-guidance-on-histories-reached-by-the-student)
      - [Engineering.Reference:26.4.5.5 - Repair the premise that failed](#engineeringreference26455---repair-the-premise-that-failed)
      - [Engineering.Reference:26.4.5.6 - Compare the transferred result and retained support](#engineeringreference26456---compare-the-transferred-result-and-retained-support)
    - [Engineering.Reference:26.4.6 - Select what to learn and reassess the support that remains](#engineeringreference2646---select-what-to-learn-and-reassess-the-support-that-remains)
      - [Engineering.Reference:26.4.6.1 - Compare an intervention that can answer the question](#engineeringreference26461---compare-an-intervention-that-can-answer-the-question)
      - [Engineering.Reference:26.4.6.2 - Turn selected guidance into a qualified learning target](#engineeringreference26462---turn-selected-guidance-into-a-qualified-learning-target)
      - [Engineering.Reference:26.4.6.3 - Run the changed performer with its joint remaining support](#engineeringreference26463---run-the-changed-performer-with-its-joint-remaining-support)
      - [Engineering.Reference:26.4.6.4 - Retain useful external resources and spend effort on the missing contribution](#engineeringreference26464---retain-useful-external-resources-and-spend-effort-on-the-missing-contribution)
      - [Engineering.Reference:26.4.6.5 - Decide whether the change is worth obtaining](#engineeringreference26465---decide-whether-the-change-is-worth-obtaining)
      - [Engineering.Reference:26.4.6.6 - Obtain the human development and provision results separately](#engineeringreference26466---obtain-the-human-development-and-provision-results-separately)
  - [Engineering.Reference:26.5 - Derive an audit policy from the real decision times](#engineeringreference265---derive-an-audit-policy-from-the-real-decision-times)
  - [Engineering.Reference:26.6 - Recalculate when auditing is fallible](#engineeringreference266---recalculate-when-auditing-is-fallible)
  - [Engineering.Reference:26.7 - Obtain the measurements and enact the audit](#engineeringreference267---obtain-the-measurements-and-enact-the-audit)
  - [Engineering.Reference:26.8 - Follow the changed condition to the affected method](#engineeringreference268---follow-the-changed-condition-to-the-affected-method)
- [Engineering.Reference:27 - Construct and reuse an exchange for a receiving decision](#engineeringreference27---construct-and-reuse-an-exchange-for-a-receiving-decision) — Agreed meaning, interpreted or generated routines, consumption, changed conditions and useful reuse.
  - [Engineering.Reference:27.1 - Work backward from the needed contribution](#engineeringreference271---work-backward-from-the-needed-contribution)
  - [Engineering.Reference:27.2 - Agree an interpretation, then obtain its implementation](#engineeringreference272---agree-an-interpretation-then-obtain-its-implementation)
  - [Engineering.Reference:27.3 - Consume a qualified return](#engineeringreference273---consume-a-qualified-return)
  - [Engineering.Reference:27.4 - Follow a changed meaning through the calculation](#engineeringreference274---follow-a-changed-meaning-through-the-calculation)
  - [Engineering.Reference:27.5 - Choose reuse and the next supplier by the whole work](#engineeringreference275---choose-reuse-and-the-next-supplier-by-the-whole-work)
- [Engineering.Reference:28 - Citation](#engineeringreference28---citation) — Cite this Reference or a particular pattern application.

## Engineering.Reference:0 - Engineering, specialization and maintenance

Engineering connects knowledge of what can function with ways to construct, change and sustain functioning systems. The [constituent account (Engineering DPF Suite — Constituent DPFs and their different contributions)](README.md#constituent-dpfs-and-their-different-contributions) identifies the fields described by this Suite. Their knowledge constrains realizable effects; realization, qualification and later use can expose a mistaken premise or require a different Method. This continuing connection makes the whole useful beyond any one project.

Organization Change Engineering is a constituent of Management, the organizational specialization of engineering. Maintenance Engineering and Management is a constituent of this Engineering Suite: its technical and management Methods connect failure and condition knowledge to sustained functioning. The general engineering subject is wider than the direct contents of this edition. The [Management Architectural Reference (Management.Reference:3.1)](../Management%20DPF%20Suite/MANAGEMENT-DPF-SUITE-REFERENCE.md#managementreference31---organizational-construction-and-maintenance-use) explains organizational construction and the use of maintenance Methods in management work. Besides organizational redesign, management can change a system by arranging current Work, authority and resources.

### Engineering.Reference:0.1 - Organizational construction and change

[Organization Change Engineering (OCE)](../Management%20DPF%20Suite/ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md) concerns deliberate changes to organizational relations and the capability to obtain a needed contribution. Organization Development is broader: its questions also concern forms and levels of change beyond this construction. Strategy, human learning, continuing operation and product engineering retain the results distinguished in OCE.Reference:1 and OCE.Reference:8.

Knowledge of specialization, information, decisions, incentives and participation constrains which organization can support the intended contribution. [OCE.3](../Management%20DPF%20Suite/ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce3---generate-and-compare-organization-concepts) constructs and compares interacting choices; [OCE.4](../Management%20DPF%20Suite/ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce4---design-an-organizations-contribution-architecture) develops contribution paths and specialization boundaries. Positions and assignments have their own conditions in OCE.5 and OCE.6. OCE.9 realizes a bounded organizational capability; OCE.13 and OCE.14 connect observed consequences to retaining or changing the relevant relations. These connections join organization knowledge to reusable construction and to evidence that can revise it.

In the engineering whole, the organizational construction constrains what a system can achieve. OCE.7 connects organization and product or service architectures without requiring them to have the same structure. OCE.11 connects a selected change to continuing service and the burden of the change. A new arrangement that depends on unavailable participants or unestablished authority cannot supply the claimed functioning merely because its technical components work.

In the management whole, those same organizational relations determine which contributions can be promised, authorized, supported and continued. Management therefore includes their deliberate construction and revision as well as the use of an adequate existing arrangement. A changed direction or service commitment can reopen the organization design; the consequences of that design can require a different commitment. This organizational subject makes OCE a constituent of the Management assembly. Engineering work uses its full constructions through that specialization.

[SEBoK's Enterprise Systems Engineering account](https://sebokwiki.org/wiki/Enterprise_Systems_Engineering) connects engineering principles to enterprise planning, design, improvement and operation, while distinguishing an enterprise from an organization. [Galbraith's organization-design practice](https://jaygalbraith.com/services/organization-design/) connects structures, processes, rewards and people practices to strategy and treats design as continuing work. These external accounts retain their own uses of enterprise. OCE supplies the Library's organizational distinctions and develops a bounded contribution within these related lines. The broader [AOM Organization Development and Change domain](https://www.aom.org/Divisions-and-Interest-Groups/Organization-Development-and-Change/) helps locate what remains outside.

A different organization model or realization Method can preserve this field when it still connects organizational knowledge, constructed relations, capability and observed consequences. Removing that connection would change the described subject. Changes in an assignment or operating condition instead reopen the affected result and its dependent uses; they need not invalidate the complete repertoire.

### Engineering.Reference:0.2 - Maintenance engineering and management

[Maintenance Engineering and Management (MNT)](MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md) connects knowledge of failure and condition to preserving or restoring required functioning. Its principal subject is Systems in use, especially physical and cyber-physical equipment under identifiable operating conditions. Technical maintenance and maintenance management supply different contributions within that field.

The connection is visible inside its Methods. [MNT.2](MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt2---select-and-reopen-the-maintenance-policy) constructs a policy from failure behaviour, task effects and the feasible response. If the aim is to prevent a specified loss of function, detection, interpretation, support, access and the intervention must fit the interval before that loss. A later warning can still change how the team prepares recovery. Judge its usefulness by the response it could enable. MNT.5 and MNT.7 supply the support and operating arrangement; MNT.8–MNT.11 distinguish protected intervention, performed work, functioning evidence and resumed-use permission. MNT.12 and MNT.13 connect configuration and failure history to changes in policy, support or programme. The work can finish with a sufficient policy recommendation, whether or not an intervention is later carried out.

In Engineering, maintainability and response conditions constrain system design and realization. An inaccessible component, an unsupported replacement or an unrepresentative functioning test can defeat the claimed sustained effect. Results from use can reopen the failure account, task choice or system architecture. In a management use, the same maintenance field connects service commitments to policy, resources, access windows and a continuing programme. Failure history can change those commitments; a support shortage can change which technical response is feasible. Both connections depend on the bounded maintenance knowledge and practice. A manager with the requisite capability can perform the maintenance Method, or obtain its result from another performer; the technical conditions apply in either arrangement.

The [GFMAM Maintenance Framework, second edition](https://www.gfmam.org/sites/default/files/2021-02/GFMAM%20Maintenance%20Framework%20-%202nd%20Edition%20Final.pdf) distinguishes maintenance engineering and maintenance management in §2. Its §§6.4–6.9 connect task strategy, resources, execution, performance, information and programme management. That connected subject supports keeping the full maintenance field together.

Maintenance and asset management retain different questions. A maintenance policy for one pump selects how to preserve or restore required functioning. An asset-management comparison selects continued use, renewal, replacement, repurposing or withdrawal by value, costs, risks and service effects. Either can concern one asset or many; fleet scale does not decide the boundary. [MNT.Reference:1](MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mntreference1---the-working-problem-and-practical-gain) explains that distinction. A replacement can require both contributions.

New equipment, evidence or task technology can change the policy while preserving maintenance as a field. Its continuity depends on the connection between required functioning, supported technical reasoning, feasible action and feedback from use. A value-oriented decision about whether to retain the asset belongs to the adjacent asset-management question; it is not a broader maintenance policy.

### Engineering.Reference:0.3 - Specialization and use across Suite boundaries

This Engineering Suite edition directly includes Systems Engineering, Maintenance Engineering and Management, Knowledge-Corpus Access Engineering, Semantic Integration Engineering and Control Architecture Design. OCE has its complete home in Management, where organizational relations, authority and capability participate in the construction of supportable commitments. Each DPF retains its full Methods, cases, sources and limits. Follow the cross-Suite reference when you need that contribution.

The alternative of using a field without including it as a direct constituent retains access to its full Methods. An engineering practitioner can perform OCE's organizational construction through Management; a manager can perform MNT's policy or programme Method through Engineering. Neither use requires commissioning another performer. OCE's direct place in Management follows its organizational target and the continuing relations explained above. MNT's policy, provision and programme serve the distinct maintenance subject: preserving or restoring required functioning through failure and condition knowledge. Their usefulness to management does not require including the whole maintenance field there.

Splitting either repertoire into engineering and management lists would obscure connections inside its Methods, such as OCE's interaction of allocation and participation or MNT's relation between a technical warning and obtainable support. The complete languages preserve these connections at their respective homes. Finance can likewise supply a constraint to an engineering choice, and Operations can supply qualified capacity to maintenance, without their whole fields entering this edition's direct roster. A project uses the contributions it needs.

Cross-Suite use requires keeping both sides of a changed dependency available. A revised organizational premise may affect realization and commitments; a revised maintenance premise may affect functioning and the service programme. Reconsider the affected connections when such a premise changes, while retaining independently adequate results. The question-led sections below show how the results are used.

### Engineering.Reference:0.4 - Capability development and wider performing practices

[Human Capability Engineering](../Human%20Capability%20Engineering%20DPF%20Suite/) is the specialized engineering discipline concerned with the deliberate formation, change, restoration and maintenance of a person's capabilities. Its first, incomplete Suite edition supplies the full HCD and SOM descriptions. The five direct DPFs of this Engineering edition connect to that specialized Suite; this publication arrangement leaves the human field's engineering contribution intact.

[Human Capability Development (HCD)](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md) describes deliberate change of a human holder's capability for intended later Work. Its knowledge of learning, practice, feedback and transfer constrains capability targets, programmes, learning products and development arrangements. Evidence of what the person can actually do can revise the target or arrangement and can change which human contribution a system design may rely on. This continuing connection of knowledge, construction and use supplies its engineering contribution. A course, a capability model and a person's realized capability remain different results; adequate existing capability, changed support or an external contribution can remove the need for development.

[Somatic Movement Modeling (SOM)](../Human%20Capability%20Engineering%20DPF%20Suite/SOMATIC-MOVEMENT-MODELING-PRINCIPLES-FRAMEWORK.md) specializes that human-capability contribution. Its subject is bodily modeling and learning within an already known movement practice. The teacher or practice supplies the technique and criteria; SOM connects bodily experience, regulated changes and observed action. Its contrasts, effort regulation, combined changes and adaptation to contact, support or load can change what the learner can enact. Feedback from that action can revise the learner's model and the teaching arrangement.

HCD therefore does not include all human learning, and SOM does not include all embodied practices. Their engineering contribution follows from what they construct and how that construction connects knowledge with evidence of capability. Neither the kind of capability holder nor a DPF’s title establishes this connection. An engineering project can use sufficient capability evidence without performing development, just as a development task can finish with a sufficient design before a person has acquired the capability. The fields continue when particular learning theories or techniques change, provided knowledge, deliberate construction and evidence of the intended capability remain connected.

The human holder whose capability is to change, the agent supplying instruction, and the undertaking that will use the result occupy different positions. Changing the teaching provider can leave the human subject unchanged; developing a robot instead requires the applicable robot Methods. Pedagogy, andragogy and coaching can supply human-development contributions. Managing a team can instead change its collective Work, authority or resources. Those professional names do not establish identical Methods or separate disciplines; use the actual subject, intended change and knowledge needed for it.

[Music-and-Dance Practice Engineering (MDPE)](../MUSIC-AND-DANCE-PRACTICE-ENGINEERING-PRINCIPLES-FRAMEWORK.md) explains a wider practice that includes creating and performing material, learning, recognition, transmission, memory and cultural continuation. Use [Configure and Coordinate a Music-or-Dance Performing Whole (MDPE.3)](../MUSIC-AND-DANCE-PRACTICE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mdpe3---configure-and-coordinate-a-music-or-dance-performing-whole) to determine which performers, material and cues the question concerns. For a historical account, recover the arrangement that performed the passage. For a design, choose an arrangement capable of the required performance. Seek the smallest performing arrangement when that is part of the design problem. Bodily support, musical timing and a partner’s response may have to be coordinated at the same time. A score or stage plan can specify a proposed arrangement. For a past performance, evidence of joint work can establish how the actual arrangement functioned, including a correction or recovery that was used. When constructing a configuration, identify the relations it needs and test an uncertain coordination condition if the intended use requires that result.

[Test a Support-Environment Change for a Music-or-Dance Practice (MDPE.22)](../MUSIC-AND-DANCE-PRACTICE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mdpe22---test-a-support-environment-change-for-a-music-or-dance-practice) examines the surrounding conditions that make a practice possible, such as access to a venue, a teaching service or recurring rehearsal time. Existing arrangements or observations can establish what was available, who used it and what happened in the practice. For a proposed change, establish what it would enable, who could supply the facilities, time and skills it would take, and at what cost. Compare that prospect with the present arrangement. When a change is commissioned, use the relevant engineering or management method to put it in place. Distinguish delivery and use of the support from the practice outcome. To attribute an outcome to the support, examine what links them and which other changes the evidence can distinguish. A failed trial can justify keeping, revising or stopping an arrangement. Cultural continuation also depends on performers and the practice they sustain.

[Embodied Rhythmics (RHY)](../EMBODIED-RHYTHMICS-PRINCIPLES-FRAMEWORK.md) has rhythmic relations as its subject: attacks and rests, continuous movement, accents, timing, grouping, a common reference and coordination. Its Methods support recognizing, representing, altering, performing, teaching and observing those relations. Some uses develop a person's capability, and some constrain a performing configuration; the full field is not limited to either contribution. Its overlap with bodily learning therefore does not make it a specialization of SOM.

MDPE and RHY retain complete independent descriptions in the Library. Engineering can use the constructions and constraints just described. The other results of MDPE and RHY retain their own conditions. A future change in the described fields or their continuing relations could change this composition; a new performance project or a different physical performer alone does not.

### Engineering.Reference:0.5 - The system-thinking long mantra across engineering contributions

A project can contain sound answers about a design, a production method, maintenance and information access yet still lack a workable whole. Each answer may rely on conditions that another answer removes. The **system-thinking long mantra** helps you choose work by tracing what the product has to do in use. Work back from that use to decide what the parts and their creators need to provide. Then check whether their combined contributions will let the product do the job.

When you know only the assignment, follow the result to those who use it. What does it enable? Whose situation would change without it? To choose a System for the **system of interest (SoI)** role, check both how the benefit depends on that System’s use or withdrawal and what the organizations have undertaken to create, change, sustain or retire. For a future product, describe the intended holder and its operating conditions. If the product has to function as part of a larger System, establish how its contribution combines with those of the other parts.

For example, in the instrument case in §6.1, the parties have agreed to fasten the modules directly to each other. Their interfaces do not fit. An adapter could solve the fit problem if the parties agree to change that condition. A question about the instrument’s external interface can have a shorter answer. If the laboratory reports temperature in degrees Celsius and the receiving program expects degrees Celsius, the team can settle the unit-conversion question before knowing the instrument’s eventual installation. That can complete a commission confined to conversion. To decide whether the project needs that work, return to the product use it would support.

Use the established conditions to reason inward about construction and back to obtaining Methods, capable creators and their cooperation. Ask how the contributions can work together wherever that could change the decision. Several projects can serve one product SoI of an extended enterprise organized through agreements to create, change, sustain in use or retire it. Agents acting for the participating organizations establish or accept the objectives and commitments.

When engineering an organization as a creator, derive the capability it needs from the products and uses it serves. What must it supply, under what load and by when? The difference from what it can do today guides the choice of functions, structure and means to change. Establish who can accept the agreed contribution and on what grounds. A new contract or external consultant does not by itself change that SoI. An independently supplied tool or component can be its maker's SoI and a means or part in the receiving undertaking; retain the use, decision and acceptance boundaries that justify the distinction. FPF A.1.STM:4.1–4.3.1 explains why those questions belong together and how partial answers can be revised. [SYSE.Reference:1.1](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#sysereference11---the-system-thinking-long-mantra-in-engineering) develops the connections inside Systems Engineering.

Choose the subjects of the engineering account from what the recipient must decide or explain. A claim about a product can depend on how its parts function together. A claim about changing its provision can instead turn on the organization of a Method, the Work performed by several parties, or which evidence justifies a decision. Give each its own boundary.

Which differences can you leave out of a model? Start with the decision or explanation it will support. Ask whether the parts as described could still be connected or operated in a different way. Would that change what the whole could do? Conversely, could two arrangements give the same observed result while calling for different changes to the parts? If the answer changes, include what makes the difference in your model. Then show how the parts of the proposed arrangement would deliver the result in use. The judgement might depend on a property of each part, on what one part supplies to another or on how several act together. The [example of fuel supply in an aircraft](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#sysereference2---one-system-can-appear-in-several-engineering-structures) illustrates when evidence about one part can support a conclusion about a larger System.

For example, before delegating recurring changes to several parties, identify which changes each may make and what the recipients of the joint result depend on. Find one arrangement they can use under the promised starting conditions. Now consider a different combination of choices the parties can make. Could each party keep its agreement while the recipient loses the result? If the local conditions also preserve the needed relations for every combination the parties may choose, they can decide locally within those limits. If a permitted combination breaks one of those relations, use the failed dependency to design a different arrangement. A change to the product or the way contributions are provided can preserve the parties’ independent choices. Where a joint decision, handover or restriction is needed, establish who can put it into effect. Test the proposed arrangement against the uses and choices it promises.

To explain an actual change, establish what brought it about and how that reached the recipient. An unauthorized action or a change in operating conditions can matter just as much as an approved decision. [SYSE.5:4.1.1](https://fpf.tools/SYSE.5:4.1.1) develops the design from the needed effect. [SYSE.Reference:10](https://fpf.tools/SYSE.Reference:10) connects the accounts needed for the decision.

Keep the grouping of decisions distinct from the composition of the System. For example, in control design a functional layer groups decisions by their contribution to control. Several layers may share a physical controller, and their models may retain different distinctions for the same plant. See [Choosing these distinctions in control design](CONTROL-ARCHITECTURE-DESIGN-PRINCIPLES-FRAMEWORK.md#cadreference2---the-objects-and-independently-useful-contributions) to decide which differences the models need to retain when the decisions interact.

Across this Suite, the maintenance answer constrains more than a later service schedule. Access, detection, replacement and qualified return to functioning can change the construction that should be chosen. Conversely, a changed construction or operating condition can invalidate a failure model or intervention policy. MNT supplies the maintenance reasoning; the engineer applies the resulting conditions when choosing the design.

Semantic integration similarly constrains what the system can do: compatible message formats do not establish that two participants use the same referent, unit or interpretation. SIE develops the meanings, mappings and validation needed by the receiving operation. A corrected interpretation can invalidate an earlier conclusion about what the whole system will deliver. Revising the agreed meaning of a message changes the interface specification. To establish a change in live operation, find which mapping the actual sender and recipient used. KCAE supplies access to the documentary knowledge needed for these decisions. Establish which source conditions matter to the engineering decision. If every edition that could govern permits the same action in the stated conditions, the action can be justified while the edition remains open. Recover the governing edition when it changes the decision or the commission calls for that particular source. A design argument also needs its evidence to apply to the case at hand. The operation that uses these results connects the contributions.

The creators' cooperation can require organizational or human-capability contributions from the specialized Suites described above. Those results bring their own conditions: an acquired ability does not itself grant authority, and an organizational assignment does not establish technical capability. A changed division of work can alter the feasible design; a changed design can require different cooperation. The project account has to accommodate both directions.

A difficulty can draw attention to any part of the work. The system-thinking mantra helps you see which project decisions depend on it. B.5.PI explains how a suitable mantra can reveal an unexamined question before a complaint. A.1.STM:4.0 connects that proactive use with following a noticed difficulty to the project result it affects. Once the systemic project question is current, recover or reuse the intended use and wider functioning before justifying the construction or provision choice. For each proposed design, check that the available means of creating and maintaining it can support the use for which you chose it. Compare the resulting alternatives. The actual order of departments, documents and Work follows its own conditions; the supplying Methods and subject knowledge make the proposed combination workable.

### Engineering.Reference:0.6 - The elegance mantra and reducing repeated firefighting

When engineering or operating work repeatedly needs urgent correction, or a local efficiency gain leaves the receiving work no better off, use **FPF C.42, Reduce Work While Preserving the Needed Result**, for the general method. Its **elegance mantra** connects the engineering questions below. Here *elegance* concerns reducing avoidable work while preserving the needed result and its necessary conditions. Reducing repeated firefighting means changing what recreates a difficulty, alongside any immediate response needed to protect current work.

> Keep the needed result in view; remove unneeded work, prevent avoidable rework, distinguish waiting from processing, change the cause worth changing, and carry the change into the next performance.

These questions connect through the result and the effort needed to obtain it. Their order helps explain the reasoning; work can begin at a consequential question whose answer is already needed. Supported partial answers remain useful. An unknown cause can leave one proposed change undecided while another adequately supported response remains available.

**Establish what is needed in use.** A faster way of producing an unneeded result consumes resources without supplying the missing contribution. [FPF A.1.STM:4.1–4.3.1](../../FPF-Spec.md#a1stm---connect-project-reasoning-system-thinking-long-mantra) connects intended use to what must function and how it can be obtained. Removing work requires checking what would be lost, including protection, maintenance or needed knowledge. An experiment that rules out a plausible design can supply such knowledge; its negative result is not by itself avoidable rework. If the need changes, reconsider the work justified by it, with those who can change the affected commitments.

**Prevent the rework.** Which difference between an approved design and what the producer makes could force a repeat of the work? [SYSE.13](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse13---establish-configuration-identity-variants-and-effectivity) establishes the configuration identity and applicability needed by the decision. [OPS.18:5.5](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops1855---an-unresolved-cause-need-not-delay-a-supported-correction) gives an example. A customer approved proof P2. The operator received P1 with the work card and printed the booklets from P1. Checking that a proof was attached let this error through. The quality rule calls for holding the affected order. To restart, the team retrieves the approved proof from the authorized source, compares its edition with the copy at the station and obtains first-article acceptance under the applicable rule. For later orders, checking the working copy against the approved edition before printing could save a reprint. Compare additional control with the remaining exposure and the work it would add. The full case distinguishes applying this protection from establishing which failure caused the mismatch and from observing recurrence over later orders.

The signed proof can settle which edition to print for this order. To retire the edition check at the press, the engineering decision concerns every order covered by that change. If a rush reprint can still reach the press with an obsolete proof, retain the check on that path. A replacement that supplies the approved edition on every covered path or blocks an unverified proof can preserve edition control. If timely delivery is also promised, follow a stopped order through proof recovery, first-article acceptance, printing and delivery to the customer. The approved proof must arrive with enough time and production capacity left to complete that work. Include that work and delay in the comparison, and obtain the decision of the party entitled to change the control.

**Separate waiting from processing.** Elapsed time includes both. Faster processing can leave the receiving result late when it still waits for a ready input, resource or decision. [OPS.8](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops8---coordinate-queues-and-buffers) and [OPS.9](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops9---diagnose-and-treat-the-current-operating-constraint) recover those mechanisms and compare changes against the accepted result. OPS.9:5.4 shows why the deadline for a first result and sustained output can favour different changes. Removing a required acceptance decision, or moving a queue outside the measured boundary, does not establish an improvement for the receiving work.

**Choose a change that acts on the loss.** Ending an unnecessary operation, preventing a configuration error, changing a handoff and improving processing are different possibilities. A technology change may address several causes at once; it need not wait for every other question to close. Compare the obtainable gain over the relevant period with construction, introduction, support and exception handling, including effort shifted to other participants. Keeping an adequate manual method can be the better choice, as the [handover case](#engineeringreference2---why-examine-a-handover-that-arrives-on-time) explains. [SYSE.39](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse39---decide-whether-and-how-to-reduce-the-total-burden-of-repetitive-platform-work) develops this comparison for repetitive software-platform work. For a recurring operating method, [OPS.16](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops16---decide-whether-and-how-to-change-an-operating-method) uses available observations to decide whether to change the operating method. It calls for a trial when its outcome could change a worthwhile decision. A change of responsibility or authority also requires the corresponding organizational decision.

**Return the change to work and work to the explanation.** [FPF A.3.1.MI](../../FPF-Spec.md#a31mi---introduce-a-method-into-practice-and-decide-what-to-keep-or-change) distinguishes the changed method, its introduction, actual performance and later use. Make the applicable instruction and support available, develop missing capability where needed, and examine what happens in the next performance. [OCE.10](../Management%20DPF%20Suite/ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce10---choose-a-response-to-participation-or-working-culture-difficulties-in-the-target-organization) helps when access, workload or participation conditions explain a difficulty. A recurrence can reopen the configuration account; a new queue can reopen the capacity diagnosis; changed receiving needs can reopen which work is worth retaining. Preserve answers whose grounds still hold. Publishing a revised instruction alone establishes none of these performance results.

This connected account concerns avoidable effort for a needed contribution. Development can instead create new knowledge, purposes and capabilities worth pursuing. The [system-thinking account](#engineeringreference05---the-system-thinking-long-mantra-across-engineering-contributions) connects changes to a product or its creator with the intended use that justifies them; the [method-development entry](#engineeringreference17---improve-a-method-or-an-organization) leads to work on the way of obtaining it. Reducing present effort is one possible contribution to that continuation.

### Engineering.Reference:0.7 - Control architecture design

[Control Architecture Design (CAD)](CONTROL-ARCHITECTURE-DESIGN-PRINCIPLES-FRAMEWORK.md) connects knowledge of dynamics, observations, uncertainty and actuation to a realizable control arrangement. Use it when a design must reconcile what the controller can know, which commands it can issue and when those commands can take effect. A changed sensor delay, actuator limit or execution rate can require a different design.

Systems Engineering supplies the wider system question. [SYSE.5](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse5---develop-an-engineered-systems-functional-organization-and-bearer-alternatives) develops functional and implementation alternatives; [SYSE.6](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse6---decide-and-reopen-the-engineering-architecture) makes the architecture decision. CAD contributes the control arrangements and feasibility conditions those alternatives can support. An information limit can change sensor provision; a tracking or input limit can change the admissible command; a missed timing condition can reopen processor provision or the decomposition. Check the resulting system design against its other operating conditions and any commitments the parties have made. Find out which earlier qualifications still apply. CAD is a direct Engineering constituent; using its results elsewhere does not add another membership or make it a Core dependency.

[CAD.5](CONTROL-ARCHITECTURE-DESIGN-PRINCIPLES-FRAMEWORK.md#cad5---choose-observations-and-internal-state-for-control) can be used independently to choose observations and retained state for a specified controller. It does not require a planner or multiple layers. [CAD.1–CAD.4](CONTROL-ARCHITECTURE-DESIGN-PRINCIPLES-FRAMEWORK.md#cadreference4---the-layered-planning-and-feedback-branch) develop a planning-and-feedback arrangement when separating those contributions is useful. A sufficient existing simple controller remains an alternative. The quantitative Methods principally cover sampled linear models with bounded uncertainty and specified feedback-law candidates, with a separate conditional continuous-time error-bound construction. They do not supply unrestricted controller synthesis, identification or physical qualification.

[CAD.Reference:3.2](CONTROL-ARCHITECTURE-DESIGN-PRINCIPLES-FRAMEWORK.md#cadreference32---a-complete-joint-design-and-a-changed-delay) works through a joint design and a changed delay. In that design the estimation error, tracking margin, input reserve and timing conditions must hold for the same closed loop. To reuse a result from another configuration, establish which of its premises still hold or bound the effect of the change on the requested behavior. A family of designs can use different arrangements. When promising one control policy across the family, establish that the information available at each choice is sufficient for that policy to act in time.

### Engineering.Reference:0.8 - Connect professional contributions to the required result

Use this account when a professional map or job title leaves unclear which work a result requires, how different specialties belong together, or what a new method or performer changes. The subject is how professional contributions are organized. Identify the object and result of each contribution, the knowledge and methods it requires, and how it combines with the others in practice. Product management, organizational development and human capability development expose different parts of that subject. A familiar, sufficiently specified contribution can go directly to its full subject method.

Begin with what must become obtainable: a functioning system, a useful and supportable offer, an organization's continuing performance, a person's acquired capability, or knowledge on which another decision can rely. Work back to the required contributions and forward through their receiving uses. [FPF C.32.MWA.PP](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c32mwapp---construct-and-compare-method-performance-and-provision-arrangements) supplies the full method for comparing methods, performance and provision. [OCE.3:4.1.1.1](https://github.com/ailev/FPF/blob/main/DPFs/Management%20DPF%20Suite/ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md) explains when dependencies among decisions and contributions require organizational coordination. The professional account below makes the subject contributions and their relations recognizable before that arrangement is chosen.

The useful result is an explained professional arrangement: what must be supplied and why, which knowledge and methods warrant it, how the contributions fit, who can perform them with what support, and what a changed condition would reopen. Recognizing a contribution is an entry to this work. Qualification of its method, performer, authority and joint provision supplies the grounds for relying on the arrangement.

The pump example distinguishes the contribution from the target; Relay exposes whether separate contributions can be provided together; the human-development profile distinguishes a worthwhile capability direction, participation in learning and acquired capability. Use each case to identify the relation that selects the professional work, then return to the arrangement you are constructing. Understanding why a particular pump, service or programme works supplies a case-specific result. The broader result is being able to select and connect contributions when the objects, purposes or available means differ.

#### Engineering.Reference:0.8.1 - Two questions behind the professional map

Anatoly Levenchuk's Russian *Guide to Systems Engineering for Engineer-Managers* uses **archroles** for broad professional contributions to creating and developing systems. Its map crosses two questions. **What are we helping to create, change or sustain?** The source distinguishes cyberphysical systems, organizations, clientele, human capability and an investor base. A component can belong to a product. A team can belong to the organization providing that product. The provider undertakes to supply the product through its work. In product design, follow the constituents and operating whole that matter to its use. In a change to provision, follow the participating organizations and the work they must do together. For a change in capability, identify its bearer and what that bearer needs to be able to do. **What contribution are we making to that target?** Developing its use concept, shaping its architecture, designing its functioning, realizing it and operating it have different immediate results.

The first question selects the subject knowledge. Designing a pump requires knowledge of the relevant physical behavior, materials and operating conditions. Designing the organization that maintains pumps requires knowledge of work dependencies, commitments, decisions and actual cooperation. Designing how a technician acquires diagnostic ability requires knowledge of diagnosis and of learning. Similar architectural reasoning can help all three while each still draws on its own professional knowledge.

The second question differentiates work on the same target. A functional account of a pump explains what it does and how its functions interact. A constructive design proposes what carries that behavior. A manufacturing method explains how to obtain the proposed embodiment. Each constrains the others, but an answer about one leaves a different question about the others. The engineering line of the source map makes these contributions visible:

| Professional contribution | Result needed from it | Knowledge and connection that make the result usable |
| --- | --- | --- |
| Visionary or concept work | A reasoned account of valuable use and a system that could support it. | The receiving activity, alternatives and constraints connect the proposed benefit to a feasible system concept. |
| Architecture | Decisions about structures and characteristics that constrain several subsequent choices. | Knowledge of the system's interactions, alternatives and consequences establishes which constraints must be shared and which choices can remain local. |
| Functional design, the source's applied methodologist | A synthesis of the functions, dynamics and behavior of the system being engineered, whether product or creator. | Subject knowledge explains the transformations, interactions and conditions that a proposed embodiment must support. |
| Constructive design | Components and relations capable of carrying the selected functioning. | Knowledge of possible bearers connects function, architecture, realization, operation and maintenance. |
| Realization engineering | A way to produce, integrate, deploy or change the system. | The selected construction, available means and acceptance conditions must permit a working result. |
| Operation | The required functioning under actual operating conditions, with observations of what happens. | The use commitment, support and operating limits determine what can be sustained and which observations return to design. |
| Internal-platform engineering | Working means and access for the other contributors. | Their actual work determines the platform's required contribution; the platform has its own use, architecture, realization and operation. |

**Developer is a composite label in the source map.** Its band groups functional design, constructive design, realization and operation. The surrounding source also uses development for broader work before operation and for narrower team design. Recover the intended scope in each use. The label helps describe a combination; its presence does not add another independent contribution alongside those it contains.

The source’s applied methodologist designs how the system functions. Adding automatic stopping at excessive pressure changes a pump's functional behavior: sensing, the stopping condition and the interruption of flow must fit together. Casting a casing instead of machining it, while retaining the required pump behavior, changes realization and its compatibility with the design. If the immediate engineering subject is the production line, the line's own transformations become the functional-design subject. The products and intended uses that the line must serve still ground the required capability and its acceptance. [SYSE.5](https://github.com/ailev/FPF/blob/main/DPFs/Engineering%20DPF%20Suite/SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse5---develop-an-engineered-systems-functional-organization-and-bearer-alternatives) develops this functioning-and-bearer construction. A researcher or practitioner developing another method keeps that method's actual subject; the local source term does not name every kind of methodology.

These contributions arise from different questions needed to obtain and sustain the target's functioning. Their unity comes from that shared result and their reciprocal constraints. A maintenance limitation can change the construction; an unavailable production method can change the architecture; an unaffordable operating arrangement can change the useful offer. [Engineering.Reference:0.5](https://github.com/ailev/FPF/blob/main/DPFs/Engineering%20DPF%20Suite/ENGINEERING-DPF-SUITE-REFERENCE.md#engineeringreference05---the-system-thinking-long-mantra-across-engineering-contributions) develops those returns. Paragraph order can help teach the questions, while actual work begins with the unresolved contribution and returns wherever its grounds change.

This map is useful within its engineering subject. Research can seek a warranted explanation without undertaking to construct a system. Cultural or artistic practice can have purposes and grounds that the engineering map does not exhaust. Even within engineering, an established supplier result can make fresh performance of one contribution unnecessary. Treat the map as a way to recover work, with a declared subject and useful variation, rather than an exhaustive register of professions.

#### Engineering.Reference:0.8.2 - From contributions to roles and positions

A **professional contribution** is work that draws on professional knowledge or methods to supply a result someone needs. A **discipline** connects knowledge about a field with reusable ways of investigating, acting and revising that knowledge. A **professional repertoire** is the set of methods and judgements a practitioner or practice is prepared to draw on. A **profession** is a sustained field of professional practice with a recognizable repertoire and expectations of competent work; its social recognition, criteria for entry and occupational arrangements depend on its setting. A **specialization** narrows a contribution by its subject, scale, method or working conditions.

A profession can draw on several disciplines. An instructional designer needs learning methods and sufficient knowledge of what is to be learned; a product manager uses research, economic, engineering and operating contributions. A discipline can serve several professions: statistical inference can inform product inquiry, teaching research and reliability work. Using a financial result to choose a product does not make the whole financial discipline a constituent of product management. For a stronger claim that several knowledge and practice contributions form one discipline, [FPF C.20:4.1–4.5](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c20---composition-of-udiscipline-discipline-cal) requires the actual field boundary, assembly, knowledge–practice connections and continuity conditions.

Knowledge makes professional methods selective. A theory of fluid flow constrains which pump design can work. Knowledge of learning constrains what a demonstration or exercise can establish about a person. Knowledge of financial claims and payment dates constrains what an attractive valuation can establish about funding. Practice can expose a false assumption, a missing relation or a useful new method. The professional field remains intelligible through that connection even as its tools and job titles change.

A role description expresses the contribution expected in a situation. A job or organizational position combines continuing responsibilities under the organization’s arrangements. An assignment connects a performer to specified work. These relations are many-to-many: one position can combine several contributions; one contribution can need several specialists; one specialist can serve several undertakings; one method can be used across several professions. [FPF E.10.ROLE](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#e10role---recover-what-role-means-in-this-claim) resolves a role statement when those meanings are being confused.

Allocation adds conditions that the repertoire alone cannot supply. The selected person, team, service or AI configuration needs the relevant capability, information, means, time and permission. A capable analyst may lack authority to commit expenditure. A manager with that authority may need the analyst's result. The two contributions must meet at an actual decision. One performer can carry both assignments when it has the capability, authority and time for both; two titles do not provide two independent time budgets.

[OCE.4](https://github.com/ailev/FPF/blob/main/DPFs/Management%20DPF%20Suite/ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce4---design-an-organizations-contribution-architecture) connects contribution paths, decisions, handovers and exceptions. OCE.5 determines whether and how continuing positions should carry that work; OCE.6 turns a selected design into an obtainable arrangement. C.32.MWA.PP:4.2 obtains the subject methods and usable joins; :4.5–4.8 compares whole alternatives and their joint burden. These methods allow an adequate existing arrangement, selective assistance, integrated performance, specialized performance and external provision to remain real alternatives.

Use the receiving result to decide which professional distinction matters now. A pump may need a changed behavior and a new production method. The organization may need a different maintenance commitment. Its technician may separately choose to learn the diagnosis. Those are connected results with different holders, operations and evidence. A common employer, project name or diagram does not merge their structures. Conversely, preserving their distinctions need not create separate departments.

The source's product-manager example combines visionary work with operational management of priorities and timing. [Management.Reference:3.2–3.3](https://github.com/ailev/FPF/blob/main/DPFs/Management%20DPF%20Suite/MANAGEMENT-DPF-SUITE-REFERENCE.md) develops organizational and product repertoires at their own subjects. [HCE.Reference:4.1–4.3](https://github.com/ailev/FPF/blob/main/DPFs/Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-ENGINEERING-DPF-SUITE-REFERENCE.md) explains the different professional contributions to a person's learning, a programme and its provider. These profiles use the same distinction between contribution and allocation while retaining the knowledge each practice requires.

#### Engineering.Reference:0.8.3 - A product manager changes a maintenance service

Consider the fictional company Relay. Its service reports equipment condition and recommends components for a customer to inspect. The customer now requests automatic spare-parts ordering. Relay's PM must prepare a justified offer that the company can provide alongside its existing commitments. The organization has identified who may approve expenditure and amend the agreement; the PM's title alone does not carry those decisions.

The required result is a supportable service choice. [CUST.1](https://github.com/ailev/FPF/blob/main/DPFs/Management%20DPF%20Suite/CUSTOMIZATION-AND-PRODUCTIZATION-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#cust1---manage-client-variation-and-develop-repeatable-offerings) compares retaining recommendations, a bounded customer-confirmed option, Relay's own automatic service, partner provision, a narrower offer or refusal. For each option, recover what Relay would owe under its terms. A recommendation needs grounds for the recommended inspection. Placing an order also needs a compatible part and an authorized way to submit it. A promise of delivery includes the supplier’s capacity and timing. A prototype ordering screen supplies only one contribution to that choice.

The professional map reveals how the answers must affect one another. Concept work identifies the useful change for the customer. [SYSE.2](https://github.com/ailev/FPF/blob/main/DPFs/Engineering%20DPF%20Suite/SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse2---develop-linked-use-and-system-concepts) connects that use to a changed system concept: placing an order introduces an external action and its consequences. Functional design must connect the diagnosis, choice of part, stock information, authorization and fulfilment. [SYSE.5](https://github.com/ailev/FPF/blob/main/DPFs/Engineering%20DPF%20Suite/SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse5---develop-an-engineered-systems-functional-organization-and-bearer-alternatives) constructs and compares those arrangements; [SYSE.6](https://github.com/ailev/FPF/blob/main/DPFs/Engineering%20DPF%20Suite/SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse6---decide-and-reopen-the-engineering-architecture) settles consequential constraints. Realization and operation then need compatible contributions, including the means of obtaining supplier data.

Management brings these engineering conditions back to the offer. A technically possible order can still exceed the service team's capacity or require a decision that no participant has authority to make. [Management.Reference:4.2](https://github.com/ailev/FPF/blob/main/DPFs/Management%20DPF%20Suite/MANAGEMENT-DPF-SUITE-REFERENCE.md#managementreference42---a-proposal-reaches-work-through-judgement-decisions-and-contributions) connects the proposal to judgement, effective decisions and available contributions. The PM can assemble and compare the proposal without personally performing every engineering operation or gaining every participant's authority.

For the initial choice, suppose the diagnostic evidence and compatibility check support the selected parts for a specified class of faults, the supplier accepts authorized orders against its sufficiently fresh stock feed, and Relay has provided the checking and support capacity for four orders per day alongside existing commitments. The customer retains approval of each purchase and accepts that condition for the proposed service. The PM therefore proposes submitting customer-confirmed orders for that fault class within the daily limit. The offer identifies when Relay’s placement service is complete and who is responsible for subsequent delivery. A guaranteed delivery date would also require provision by that supplier. The authorized parties can now decide on the offer. Unattended ordering for all reported faults would require diagnostic, purchasing and execution grounds that this arrangement has not established.

Assume for this case that a qualified AI configuration can analyze the supplied equipment information and prototype alternatives. The PM can use those results while a subject specialist examines diagnosis and part compatibility, and the authorized participants settle the service commitment. A more capable integrated configuration could carry more work if it meets the same conditions.

**Now the supplier withdraws live stock access before launch.** The agent can still give useful equipment recommendations, but the proposed ordering service has lost the stock condition on which Relay based its offer. Return the changed input to the dependent service choice. Keep analysis whose grounds still hold; reopen the ordering arrangement and the terms Relay can support. If an undertaking is already in force, establish how its terms govern the loss of access.

Manual confirmation requires a supplier that can confirm stock and enough operator time to obtain those confirmations. Suppose the customer needs four distinct confirmations per day, each occupies the sole qualified operator for 30 minutes, and that operator has one hour per day after existing commitments. The arrangement supports at most two such confirmations under those assumptions. Assigning the already-occupied PM an additional operator title supplies no missing hour. Relay can obtain additional capacity, find a suitable supplier, negotiate a different service, or retain its recommendation offer. With no additional provision and no accepted change to the request, it retains the supported recommendation service and returns the ordering proposal for revision. If an alternative is selected, qualify its changed execution where needed rather than transferring the old stock-dependent result.

Suppose a manager asks the PM to keep customer-confirmed ordering in the proposal. Establish whether Relay has already undertaken to place those orders or is deciding what it can still offer. A further request to guarantee delivery would require its own commitment and evidence about supplier fulfilment. Use [Engineering.Reference:21.3](https://github.com/ailev/FPF/blob/main/DPFs/Engineering%20DPF%20Suite/ENGINEERING-DPF-SUITE-REFERENCE.md#engineeringreference213---examine-a-disputed-basis-for-requiring-work) to recover the factual basis, any current duty, the grounds of the objection and who can make a revision effective. Lost access does not itself cancel an existing obligation; an obligation does not restore access. Carry the decision into the actual commitment and provision, including a decision to keep the supported existing service.

In this offering change, the professional map helps identify what followed from losing supplier access: ordering lost a necessary input, changing what Relay could propose, while the independent equipment analysis remained useful. Questions about product research, pricing, commercial risk or a wider lifecycle require their corresponding professional methods and knowledge; naming an entrepreneurial or PM contribution leaves those questions to be answered.

#### Engineering.Reference:0.8.4 - Whose capability must change?

The *Person Engineering* guide distinguishes the person deciding about their own development from someone helping another person develop. One participant can occupy both positions. Ask whose capability is to change and whether you are working on your own development or helping someone else develop. In helping, recover the recipient's intended contribution and their own decisions; in self-development, establish what you need to be able to do and obtain suitable help. The helper's successful performance and the recipient's acquired ability are different results.

Suppose Relay's analyst and an agent produce a suitable maintenance recommendation together. If the promised service includes that continuing support, the joint result may be sufficient. Now the customer asks for a particular technician to handle the relevant incidents on site when that assistance is unavailable. This request changes whose performance to assess and under what conditions. Check what Relay has agreed to provide. Before offering or accepting a change, establish what the technician can do with the support available on site. Earlier independent work under those conditions may already suffice. If the evidence is insufficient, obtain the missing grounds where they matter. If the technician lacks the capability, compare developing it with offering a different arrangement or declining the change. If development is agreed, arrange it and establish what the technician can now do on site. Retain tools the technician will have on site; independence from every aid is not an automatic learning objective.

[HCD.1](https://github.com/ailev/FPF/blob/main/DPFs/Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd1--derive-human-capability-demand-from-representative-later-work) derives that person's required contribution, and [HCD.2](https://github.com/ailev/FPF/blob/main/DPFs/Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd2---compose-and-compare-human-capability-development-programmes-for-later-work) compares feasible ways to obtain it. The subject method for diagnosis and the method for helping someone learn it supply different work. The source's teaching team can combine subject specialists, instructional designers, tutors and providers. Those designing learning need enough subject understanding to distinguish good performance and useful correction; they can work with subject specialists without personally performing every subject operation. These are contributions to secure, rather than a prescribed set of staff posts. [HCD.7](https://github.com/ailev/FPF/blob/main/DPFs/Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd7---arrange-providers-access-tools-and-ai-support-for-human-capability-development) obtains the needed help. [HCD.9](https://github.com/ailev/FPF/blob/main/DPFs/Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd9---perform-deliberate-practice-with-feedback) connects the person's attempt, feedback and response, with another attempt when the correction requires one.

An AI agent can also receive help, but the relevant change may be to instructions, retrieved knowledge, retained memory, tools or access. Model-parameter training is another mechanism with its own conditions. Locate the missing contribution, make the appropriate change and examine subsequent use; reading a text alone does not establish which lasting change, if any, occurred. [FPF C.36.RP](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c36rp---sustain-and-renew-shared-ways-of-working) connects shared ways of working with learning, help and provision; [C.36.MC](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c36mc---qualify-and-develop-a-method-culture) examines their continuing use. Changing a subject method, a teaching explanation, a human ability and an agent's configuration can affect one another without forming one compulsory learning sequence.

Return to the needed result after any such change. A new capability can make a different allocation possible; lost support can require a smaller promise or another provider; evidence from performance can call the professional account itself into question. Keep the contribution whose grounds remain adequate and obtain the next missing answer from its subject discipline.

#### Engineering.Reference:0.8.5 - Obtain the professional repertoire needed by this work

A professional map becomes useful when it helps you find a Method or someone who can supply an answer the work needs. Start with a choice still open or an operation waiting for an input. Which result could let the work proceed? What could you decide if the specialist confirmed your expectation, challenged it or could only narrow the possibilities? Follow the dependence back to a professional question you can answer or put to someone else. Stop where an available result settles it.

For example, consider which questions a pump-maintenance offer leaves to different practices. Evidence of costly interruptions for the customer can justify exploring another service. To predict what the pump will do, draw on physical and diagnostic knowledge. To judge whether the service can help, find out what the provider can observe, how it can intervene and what support it can supply in time. If a technician is also to learn diagnosis, use the diagnostic Method as the content of the practice that HCD helps design. One diagnostic finding can contribute to several decisions. Check what it establishes for each.

Look for a Method by the change or result you need. Check its subject, inputs, operations, assumptions and result. The [common Library instruction](https://github.com/ailev/FPF/blob/main/USING-FPF.md) explains that search and source return. If the receiver can use a qualified result already on hand, deliver it. When new work is due, find out what its performer lacks. For example, a trained technician waiting for the owner's release needs permission. A technician expected to diagnose a fault independently may need practice with a qualified diagnostician. If a capable practitioner with the agreed support cannot distinguish the causes by the available Methods under the service conditions, use C.39 to develop the missing operation. These cases call for different work even when all three start with an absent diagnosis.

At each point where one practitioner relies on another, identify the judgement the recipient will make. How could the recipient reach it from what the other practitioner can supply? For example, a design specialist can use customer interviews to identify situations of use. To size a component, the specialist may still need the loads in those situations and the limits on failure. A finance specialist estimating value over time needs to know when the operating consequences arise. An instructional designer needs to know how a learner can distinguish a sound diagnosis from a plausible guess. Where a further calculation or interpretation connects an available answer to its next use, establish which practitioner can provide it or what they need to do together.

These dependencies explain where specialization helps. Separating work can preserve deep expertise, independent challenge and reuse across several projects. Integration can reduce repeated translation, loss of context and waiting. The useful boundary follows the nature of the dependency: stable, interpretable results can permit relatively independent work; recurrent changes to shared assumptions can require closer cooperation or a different division of work. [SYSE.44](https://github.com/ailev/FPF/blob/main/DPFs/Engineering%20DPF%20Suite/SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse44---divide-and-recombine-work-across-agents) compares divided and integrated performance and the work of recombination. OCE.3 and OCE.4 develop the organizational decision and authority relations.

Compare complete ways of obtaining the same result. For example, a specialist can return a bounded diagnostic conclusion; a qualified integrated performer can carry inquiry through recommendation; or a provider can supply an accepted service result. The alternatives differ in preparation, information access, response time, exception handling, independence and continuing provision. An external result is adequate only if the recipient can use it under the needed conditions. A low-priced tool requiring scarce expert reconstruction can impose more total work than a more complete service.

The choice also depends on which capabilities must remain with which participant. When a particular person's contribution matters, [A.2.2:2.1](https://github.com/ailev/FPF/blob/main/FPF-Spec.md) keeps capability relative to its conditions and support; [A.13:4.3](https://github.com/ailev/FPF/blob/main/FPF-Spec.md) helps specify the agency characteristic relevant to a boundary of independence. Decide separately who may initiate, choose means, change shared state or accept a commitment. A wide capability and a wide mandate can coincide, but neither establishes the other.

A usable arrangement must fit together in actual work. Obtain access, qualified contributors, windows of availability and effective commitments; preserve work already promised. Count concurrent demands on the same performer together and check which operations it can carry out concurrently. Count preparation once when it serves more than one contribution. Establish who receives an exception and can change the affected decision. C.32.MWA.PP:4.7 and :4.9 supply this construction and its realization. A design can be accepted when the arrangement is obtainable under its stated conditions. If the commission concerns the service in operation, establish which contributions were actually available together and what their recipients could use. To explain an existing arrangement, trace the connections responsible for its performance. The whole professional field need not be decomposed for a settled local question.

#### Engineering.Reference:0.8.6 - Reconsider the arrangement when its grounds change

Follow the changed condition through the relations it affects. The professional names can remain unchanged while the right allocation changes; a durable change in the knowledge and practice of a field can also justify revising the professional map itself.

| What changes | Professional question to reopen | What remains usable while its grounds hold |
| --- | --- | --- |
| The promised result or its holder | Which contributions and criteria now establish that result? A joint answer and a named person's acquired capability need different work. | Subject knowledge or partial results still relevant to the new use. |
| The subject method | Which operations, inputs and judgements changed, and what do their receiving uses now need? | Unaffected methods, evidence and professional contributions. |
| The performer | Can this person, team, provider or AI configuration supply the contribution under the required conditions, including a consequential exception? | The method and target criteria when neither changed. |
| Provision or authority | Is access, time, support or a required decision still obtainable; which promise depended on it? | Competence and technical results whose premises remain valid. |
| The scale or interdependence of work | Which previously separate demands now compete, and which shared contribution has become worthwhile? | Local results that remain compatible with the new whole. |
| The professional division itself | Does a sustained new problem, knowledge–practice connection or effective method require a different specialization or field boundary? | Contributions whose useful meaning survives the revision. |

AI can change how much work one configuration can perform, the need for intermediate handovers and the cost of trying alternatives. It can also perform inquiry or coordination where the necessary information, means and mandate are available. Compare the resulting whole arrangement. Preserve a human's own performance where that is part of the required result or an applicable condition; elsewhere qualify the most suitable available means without presuming a permanent human–AI division.

[SYSE.46](https://github.com/ailev/FPF/blob/main/DPFs/Engineering%20DPF%20Suite/SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse46---test-an-agent-and-its-support-in-representative-work) examines the actual configuration in representative work. Its result needs the task, model, tools, information, support, access and conditions of reliance. Different personas can share the same source error. Longer uninterrupted execution can still fail at receiving use. Conversely, an older failure does not establish the limits of a changed configuration.

The June 2026 [MirrorCode paper](https://arxiv.org/html/2606.30182v1) supplies evidence of long-horizon reconstruction of specified software behavior using executable references and tests. In the reported gotree run, 2,000 of 2,001 tests passed. That task and its testing conditions support reconsidering some divisions of software work; they leave product usefulness, professional authority and a complete product-management result to their own evidence. The [current benchmark site](https://epoch.ai/MirrorCode) should be read with the study or configuration being compared. A claim that professions will disappear requires additional grounds about the broader work and its continuing organization.

The return can therefore retain the profession while changing its repertoire, retain the repertoire while changing performers, or alter the division among professions. Diagnose which relation changed. A new title is useful when it makes a recurring contribution clearer.

## Engineering.Reference:1 - Find a starting pattern

What are you still deciding? Find a row that could supply an answer and check what you already know. If several patterns are listed, read what each supplies. Sometimes one will answer your question. When one answer depends on another, identify the missing contribution before deciding where to start.

Read the question and the promised result together. Is the recipient deciding how to arrange future work, what happened in a given performance, or what a proposed arrangement could guarantee? For each kind of whole that bears on the decision, follow the relevant parts and their connections as far as needed. At any of those scales, retain the differences in the model that could change the answer. A row may supply only one premise. Use it for that premise and return to the original decision. Where the ranges themselves still need to be chosen, [C.39.SA](https://fpf.tools/C.39.SA) develops that choice.


### Engineering.Reference:1.1 - Begin before anyone asks for help

A team can keep delivering through recurring adjustments, or regard unusable outputs as ordinary, without requesting a review. [FPF B.5.PI - Initiate Inquiry from Work](../../FPF-Spec.md#b5pi---initiate-inquiry-from-work) starts with an ordinary handover, demonstration or explanation of a consequential choice. Follow one result into its intended use and recover what was needed to obtain it. A comparison can yield a question, a retained early cue or a reasoned continuation without change; no anomaly label or PatternID is needed beforehand.

Make a comparison possible, preserve what the familiar account misses, ask the question that arises in the situation, obtain the missing contribution and bring it back to the original work. If a participant cannot express the distinction, [FPF B.5.EA](../../FPF-Spec.md#b5ea---articulate-a-distinction-from-experience) helps without demanding a diagnosis. [FPF A.15.11](../../FPF-Spec.md#a1511---make-methods-noticeable-in-work) arranges the occasion and reachable advice when those are missing. It can also adapt known checks into a usable execution checklist; passing them does not settle concerns outside their scope.

Use an existing subject answer directly when it suffices. If the way of working itself needs development, [C.39.MF and C.39.RQ](#engineeringreference17---improve-a-method-or-an-organization) recover the method and the criteria for its use. [Research Method Practice](#engineeringreference127---qualify-a-research-question-or-choose-a-design) enters only if the unresolved question needs research; [human capability development](#engineeringreference112---develop-a-practice-or-a-persons-capability) enters when a person needs to learn a contribution. An observer can complete a request for a warning by delivering the agreed signal in time. When the purpose is to enable corrective action, establish who can respond and whether the signal reaches them while that response is still feasible. The [handover case](#engineeringreference2---why-examine-a-handover-that-arrives-on-time) shows the return to ordinary work.


### Engineering.Reference:1.2 - Understand a problem and prepare a recommendation

| Your question | Open | What you can obtain |
| --- | --- | --- |
| What inquiry, assessment or advice is needed, for whom and for what use? | [Bound the Decision-Support Engagement and Authority Boundary (PSDA.11)](../DECISION-DESIGN-PRINCIPLES-FRAMEWORK.md#psda11---bound-the-decision-support-engagement-and-authority-boundary) | A defined question, recipient and scope. Use existing terms or obtain agreement where needed. Identify who holds any decision or permission the work requires. |
| Are people describing different problems? Whose concern is missing? | [Recover Participants, Concerns, and Affected Systems for a Decision-Support Inquiry (PSDA.12)](../DECISION-DESIGN-PRINCIPLES-FRAMEWORK.md#psda12---recover-participants-concerns-and-affected-systems-for-a-decision-support-inquiry), [Generate Plural Problem Formulations (PSDA.1)](../DECISION-DESIGN-PRINCIPLES-FRAMEWORK.md#psda1---generate-plural-problem-formulations), [Set and Reopen the Problem Boundary (PSDA.2)](../DECISION-DESIGN-PRINCIPLES-FRAMEWORK.md#psda2---set-and-reopen-the-problem-boundary) | The parties taking part, the Systems that could be affected, whose concerns are represented, and the formulations and boundary justified for this decision. |
| What does a promising change require from other participants? | [Explore a Situation through Goals and Dependencies (PSDA.20)](../DECISION-DESIGN-PRINCIPLES-FRAMEWORK.md#psda20---explore-a-situation-through-goals-and-dependencies) | An interpreted answer, an explained new difficulty or a precise next question, with required provision and assumptions visible. |
| What can this model or method establish? Would another contribute something the inquiry needs? | [Construct Complementary Situation and Option Models (PSDA.3)](../DECISION-DESIGN-PRINCIPLES-FRAMEWORK.md#psda3---construct-complementary-situation-and-option-models), [Select Problem-Structuring Methods and Combine Them When Needed (PSDA.4)](../DECISION-DESIGN-PRINCIPLES-FRAMEWORK.md#psda4---select-problem-structuring-methods-and-combine-them-when-needed), [Facilitate Decision-Support Inquiry and Preserve Material Dissent (PSDA.13)](../DECISION-DESIGN-PRINCIPLES-FRAMEWORK.md#psda13---facilitate-decision-support-inquiry-and-preserve-material-dissent) | A supported account of a model’s contribution and limits or a method’s suitability. Compare or combine methods where useful. Preserve material disagreement where the inquiry depends on it. |
| What could we do besides the first proposed option? | [Generate Decision Alternatives (PSDA.5)](../DECISION-DESIGN-PRINCIPLES-FRAMEWORK.md#psda5---generate-decision-alternatives) | Alternatives that differ in how they would address the problem. |
| What matters in the choice, and what might change the comparison? | [Represent Values and Trade-Offs (PSDA.6)](../DECISION-DESIGN-PRINCIPLES-FRAMEWORK.md#psda6---represent-values-and-trade-offs), [Represent Decision-Relevant Uncertainty and Evidence Limits (PSDA.7)](../DECISION-DESIGN-PRINCIPLES-FRAMEWORK.md#psda7---represent-decision-relevant-uncertainty-and-evidence-limits), [Compare Consequences of Decision Alternatives (PSDA.8)](../DECISION-DESIGN-PRINCIPLES-FRAMEWORK.md#psda8---compare-consequences-of-decision-alternatives), [Test Robustness and Sensitivity of Decision Alternatives and Their Comparison (PSDA.9)](../DECISION-DESIGN-PRINCIPLES-FRAMEWORK.md#psda9---test-robustness-and-sensitivity-of-decision-alternatives-and-their-comparison) | Explicit values and trade-offs, useful uncertainty statements, compared consequences, and sensitivity to assumptions. |
| What can we responsibly recommend now? | [Prepare and Return a Decision-Support Recommendation (PSDA.14)](../DECISION-DESIGN-PRINCIPLES-FRAMEWORK.md#psda14---prepare-and-return-a-decision-support-recommendation) | A recommendation, retained alternatives, a worthwhile probe, a precise request for missing evidence, or a justified abstention. |
| Does earlier advice still hold? Is follow-up needed? | [Arrange Decision Follow-up or Reassess Advice After a Change (PSDA.15)](../DECISION-DESIGN-PRINCIPLES-FRAMEWORK.md#psda15---arrange-decision-follow-up-or-reassess-advice-after-a-change) | A finding about whether earlier advice, its grounds or its limits have changed. When follow-up is needed, identify what to observe, who can observe it and how the result will be used. |
| How do we find and advise on a development opportunity? | [FPF C.40.OI - Bound an Opportunity Inquiry](../../FPF-Spec.md#c40oi---bound-an-opportunity-inquiry), [Bound the Development-Direction Advising Engagement (PSDA.19)](../DECISION-DESIGN-PRINCIPLES-FRAMEWORK.md#psda19---bound-the-development-direction-advising-engagement), [FPF C.40.RQ - Requalify Changed Opportunities](../../FPF-Spec.md#c40rq---requalify-changed-opportunities) | A useful inquiry, qualified terms for development advice, or a requalified opportunity after its premises change. Enter at the missing result; Decision Design retains comparison and recommendation. |


### Engineering.Reference:1.3 - Choose a strategic direction and bounded commitment

Use Strategy when a worthwhile contribution or obtaining way remains unsettled, or when direction, options and commitments must be related under changing conditions. Bring an adequate direction, Method, comparison or specialist result; use Strategy only for the contribution your decision still needs.

| Your question | Open | What you can obtain |
| --- | --- | --- |
| What strategic decision are we making, for which system and horizon? | [Identify the Strategic Decision, System, and Scope (STR.1)](../Management%20DPF%20Suite/STRATEGY-PRINCIPLES-FRAMEWORK.md#str1---identify-the-strategic-decision-system-and-scope) | A bounded decision frame and the holder of the choice, or the missing subject, purpose or authority. A frame can finish the inquiry. |
| A relied-on premise changed. What must we reconsider? | [Assess How Material Changes Affect Strategic Assumptions and Choices (STR.2)](../Management%20DPF%20Suite/STRATEGY-PRINCIPLES-FRAMEWORK.md#str2---assess-how-material-changes-affect-strategic-assumptions-and-choices) | The affected assumption and a supported continue, qualify, reconsider or no-impact conclusion. |
| Which uncertainty or plausible future could change our choice? | [Frame Uncertainty and the Strategic Problem (STR.3)](../Management%20DPF%20Suite/STRATEGY-PRINCIPLES-FRAMEWORK.md#str3---frame-uncertainty-and-the-strategic-problem), [Construct Scenarios for Strategic Choices (STR.4)](../Management%20DPF%20Suite/STRATEGY-PRINCIPLES-FRAMEWORK.md#str4---construct-scenarios-for-strategic-choices) | Useful framings and discriminating futures, with their evidence limits. Reuse an adequate Decision Design uncertainty result. |
| We have a lead but no settled contribution. What could be worthwhile? | [Generate Strategic Directions (STR.5)](../Management%20DPF%20Suite/STRATEGY-PRINCIPLES-FRAMEWORK.md#str5---generate-strategic-directions) | A qualified or provisional problem/contribution account and its discriminating question, or a conditional direction filter when the contribution is sufficiently understood. Reuse an adequate direction. |
| The contribution is clear, but how could we obtain it and which options should remain open? | [Construct Strategic Option Families or Develop Reusable Material for Strategic Exploration (STR.6)](../Management%20DPF%20Suite/STRATEGY-PRINCIPLES-FRAMEWORK.md#str6---construct-strategic-option-families-or-develop-reusable-material-for-strategic-exploration) | Explained whole options with their support and any gaps that limit their use, including worthwhile continuation or withdrawal alternatives and the cost of preserving them. Reuse an adequate obtaining Method; an unexplained or unsupported way is not established capability. |
| We have a design, working procedure or intermediate result worth developing. What can we try before its contribution is settled? | [Construct Strategic Option Families or Develop Reusable Material for Strategic Exploration (STR.6)](../Management%20DPF%20Suite/STRATEGY-PRINCIPLES-FRAMEWORK.md#str6---construct-strategic-option-families-or-develop-reusable-material-for-strategic-exploration), section 4.4 | An examined variation, reusable material for the next attempt and a reason to continue or stop. |
| Can a way that worked for one problem help with a changed problem? | [Construct Strategic Option Families or Develop Reusable Material for Strategic Exploration (STR.6)](../Management%20DPF%20Suite/STRATEGY-PRINCIPLES-FRAMEWORK.md#str6---construct-strategic-option-families-or-develop-reusable-material-for-strategic-exploration), section 4.5 | A result checked against what the changed problem asks for and the conditions it allows, with the next adaptation, problem revision or stop. Earlier uses retain their stated conditions. |
| Could more evidence change the choice enough to justify an experiment? | [Decide Whether and How to Experiment While Preserving Strategic Options (STR.7)](../Management%20DPF%20Suite/STRATEGY-PRINCIPLES-FRAMEWORK.md#str7---decide-whether-and-how-to-experiment-while-preserving-strategic-options) | A justified bounded experiment or a sufficient answer without one, with strategic options preserved as needed. |
| Which capabilities, permissions and other contributions would make the option feasible? | [Relate Capabilities, Dependencies, Business Models, and Initiatives (STR.8)](../Management%20DPF%20Suite/STRATEGY-PRINCIPLES-FRAMEWORK.md#str8---relate-capabilities-dependencies-business-models-and-initiatives) | The required contributions and dependencies, including business-model and initiative implications. Missing permission stops dependent use; more experimental evidence does not supply it. |
| How robust are the options, and what can we responsibly recommend or commit to? | [Compare Strategic Options for Robustness and Option Value (STR.9)](../Management%20DPF%20Suite/STRATEGY-PRINCIPLES-FRAMEWORK.md#str9---compare-strategic-options-for-robustness-and-option-value), [Compare Strategic Commitments and Affected-System Consequences (STR.10)](../Management%20DPF%20Suite/STRATEGY-PRINCIPLES-FRAMEWORK.md#str10---compare-strategic-commitments-and-affected-system-consequences), [Select Strategy, Portfolio Commitments, and Assumptions (STR.11)](../Management%20DPF%20Suite/STRATEGY-PRINCIPLES-FRAMEWORK.md#str11---select-strategy-portfolio-commitments-and-assumptions) | A consequence-qualified comparison, retained alternatives or a recommendation. The authorized decision holder separately bounds any commitment. |
| Which signal should reopen the decision, or which Method for strategy work still fits? | [Observe Signals to Continue or Reconsider Strategic Direction and Commitments (STR.12)](../Management%20DPF%20Suite/STRATEGY-PRINCIPLES-FRAMEWORK.md#str12---observe-signals-to-continue-or-reconsider-strategic-direction-and-commitments), [Choose and Maintain Strategy Methods (STR.13)](../Management%20DPF%20Suite/STRATEGY-PRINCIPLES-FRAMEWORK.md#str13---choose-and-maintain-strategy-methods) | A timely follow-up decision or a supported choice among the strategy practitioner's search, comparison or revision Methods, reopened only where changed conditions matter. Use STR.6 for the subject's missing obtaining way. |
| Can simultaneous commitments coexist, and should our strategic practice change? | [Reconcile Simultaneous Strategic Work Across Horizons and Scales (STR.14)](../Management%20DPF%20Suite/STRATEGY-PRINCIPLES-FRAMEWORK.md#str14---reconcile-simultaneous-strategic-work-across-horizons-and-scales), [Deliberately Continue and Change Strategy Culture (STR.15)](../Management%20DPF%20Suite/STRATEGY-PRINCIPLES-FRAMEWORK.md#str15---deliberately-continue-and-change-strategy-culture) | A feasible reallocation or bounded conflict, or a qualified account and continuation/change decision about enacted strategic practice. Inquiry and intervention need their own worthwhile contribution. |

For a connected case, [SensorCo's service-trial decision](#engineeringreference3---should-sensorco-prepare-a-service-trial-or-continue-with-devices) relates evidence value, feasibility, permission and shared capacity without making a trial compulsory.

When a personal development aim must fit continuing shared work, [connect the aim, practice, observation and actual commitments](#engineeringreference111---pursue-a-personal-development-aim-while-shared-work-continues).


### Engineering.Reference:1.4 - Engineer a system or a platform

If the project question is still taking shape, use the [system-thinking long mantra](#engineeringreference05---the-system-thinking-long-mantra-across-engineering-contributions). Follow the contribution in hand to the intended use. Which part of that use could fail even if this contribution succeeded? The answer helps you choose a row. Once you have the result, check whether the contributions can work together in the same configuration.

When choosing between developing the team’s capabilities, obtaining expertise and changing how the work is arranged, use the [small-team comparison](#engineeringreference5---what-should-a-small-engineering-team-develop-obtain-or-delegate).

| Your question | Open | What you can obtain |
| --- | --- | --- |
| Which product use grounds the work, which system are we changing, and which other Systems could be affected? | [Choose and Reopen the Project System-of-Interest (SYSE.1)](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse1---choose-and-reopen-the-project-system-of-interest), [Recover the Systems and Conditions Needed for a Use Decision (SYSE.16)](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse16---recover-the-systems-and-conditions-needed-for-a-use-decision), [Find Systems That May Bear Engineering Consequences (SYSE.17)](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse17---find-systems-that-may-bear-engineering-consequences) | Identify the product through its use and the agreements of the extended enterprise. When changing a creator, work back to what it needs to supply for that use. Could every provider fulfil its promise and still leave the recipient unable to use the result? Work back from that use to what must arrive and when. Check whether the same arrangement can support the uses that must continue together. If an action protects one result at the expense of another, follow both consequences to the Systems affected. Distinguish a change from the state left by the change. For a complete list, establish that each listed System qualifies and every qualifying System in the stated domain is included. For a claim about each System, give grounds that cover each one. For a conclusion about several Systems together, state the outcome and the cases or period it concerns. Use evidence that establishes that outcome directly, or explain how the separate effects determine it and which ones can occur together. |
| Would the proposed contribution help the user, and could the system supply it? | [Develop Linked Use and System Concepts (SYSE.2)](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse2---develop-linked-use-and-system-concepts) | A situation of use, ways to support it and grounds for revising either prediction. Distinguish the request, the need revealed by the work and any agreement. Check whether the resources needed for one use remain available when others compete for them. When new uses and family options change one another, [SYSE.22](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse22---coevolve-engineering-problems-and-system-family-options) helps decide which options qualify and what is worth testing. For a finding about one member, identify which other designs share the relevant feature and when it would have the same consequence. Can the team tell which variant will work while it can still choose one? See the [inspection example](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syseapplication2---app-syse-02--navigation-walkthrough-develop-a-district-heating-inspection-system-family-while-the-damage-detection-problem-changes). |
| Participants give different accounts of the same work. What would change the design? | [Make Domain Behaviour Explicit Together with EventStorming (SYSE.54)](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse54---make-domain-behaviour-explicit-together-with-eventstorming) | Reconstruct one case together. Compare what each participant saw, when they could act and what the next participant received. Could each participant make the proposed decision with what they would know by the time they had to act? Check competing reports against evidence, different practices against the intended use and proposed commitments with those who can agree to them. Return the result to the decision it changes. |
| Who or what could provide the functions we need, and which choices must we coordinate? | [Develop an Engineered System's Functional Organization and Bearer Alternatives (SYSE.5)](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse5---develop-an-engineered-systems-functional-organization-and-bearer-alternatives), [Decide and Reopen the Engineering Architecture (SYSE.6)](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse6---decide-and-reopen-the-engineering-architecture) | Work back from the effect in use to the contributions and possible bearers. Compare how they could work together. Could each team meet its limits while the combined design fails? If so, what does the receiving operation lose? Keep one part and vary the others. If the loss persists with every combination, reconsider that part or the design. If it depends on the combination, compare changing the interface, setting limits each team can check and selecting parts together. Check the combinations and transitions the teams will be free to make. |
| What should we change now to make later changes easier? | [Choose What to Change So Later System Changes Become Easier (SYSE.23)](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse23---choose-what-to-change-so-later-system-changes-become-easier) | Follow an expected change through to use. What would still limit it if only the product changed, or only the means of making and supporting it? Compare changing both with the separate changes and with continuing as planned. Which variants could the project need together? Check what their builders can supply in time for those combinations, including support already promised during the transition. For alternatives, check when the builders will know which one to provide. If the investment depends on how often changes recur, when would the saving cover the extra work? Which trade-offs can the holder of the budget settle? |
| Where could the provider hand over the work, and what would the recipient still have to do? | [Develop the offer and the means to fulfil it (SYSE.8)](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse8---develop-an-integrated-offering-and-provider-concept-for-using-an-engineered-result), [Coordinate systems governed by different agents (SYSE.18)](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse18---decide-whether-and-how-to-integrate-systems-governed-by-different-agents) | Follow each proposed handover through to use. Find the decisions each party can still take independently and the terms they would need to agree. Could a supplier meet the proposed return date and still leave the recipient too little time to finish? See the [external production example](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syseapplication6---app-syse-06---worked-application-qualify-a-machining-path-with-an-external-operation). Check whether a fallback remains available when the need to switch becomes apparent. |
| How should we obtain the result: build, buy, reuse, use a provider, or combine them? | [Choose How the Project Will Obtain a Needed Engineering Result (SYSE.24)](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse24---choose-how-the-project-will-obtain-a-needed-engineering-result); [FPF C.38](../../FPF-Spec.md#c38---construct-comparable-ways-to-obtain-one-result) for the general comparison | Compare complete arrangements for the same result. Does the project need the eligible options or a recommendation to adopt one? If the choice is open, which fact or priority would settle it, and who can supply it? Identify what can be prepared now, what the team can commit to and what would justify relying on supply. |
| What could a specialist settle, and what would still need arranging? | [Use or Request Specialist Engineering Results (SYSE.9)](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse9---use-or-request-specialist-engineering-results) | Compare what a favourable answer, an adverse answer or a narrower finding would let you decide. For a narrower finding, can the team keep the work within the range it covers and still settle a useful question? Use existing results where they suffice, identify any separate work already commissioned and decide which new question is worth asking. |
| What must be built or changed so the chosen system can exist? | [Plan the Next System-Realization Action (Recursive Realization Network) (SYSE.3)](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse3---plan-the-next-system-realization-action-recursive-realization-network) | Find what the next operation needs. Check the means available on each branch and whether they can be used together. Use an adequate plan or identify what to investigate, obtain or change first. If several checks are possible, what work could each answer save or create, and could the team still finish in time? |
| What can a model, trial or test justify? | [Assess Research, Model, and Trial Results for an Engineering Decision (SYSE.10)](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse10---assess-research-model-and-trial-results-for-an-engineering-decision), [Decide Whether and How to Challenge an Engineering Claim (SYSE.4)](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse4---decide-whether-and-how-to-challenge-an-engineering-claim) | Could the system pass the check and still fail in use? Follow the possible failure to where it would become observable. Compare what the test establishes with the claim needed for this configuration. If the result covers a past trial, what makes it apply to future operation? Could the check itself change the behaviour under study? Which finding could change the decision or its grounds? What can the team still do when it learns the result? Keep separately agreed checks in view. |
| Which conclusions can we keep when engineering descriptions disagree or a source changes? | [Compare the descriptions in use (SYSE.7)](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse7---keep-engineering-descriptions-usable-together-for-decisions), [Reconsider decisions that relied on a changed claim (SYSE.19)](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse19---revalidate-engineering-decisions-when-a-relied-on-source-changes) | Identify the claim each decision depends on. Do the claims hold for one and the same configuration? Which other combinations will the teams be free to choose? What changed in the actual system, in the evidence about it or in the agreement? After a correction, which combinations of units does the evidence still support? Whose agreements or procedures call for action on republication? For examples of how to distinguish a revised description, a reported practice and an actual commitment, see [Interpret a source](#engineeringreference23---interpret-a-source-and-revise-what-follows). |
| How should we integrate these changes, or can the current configuration already support the intended use? | [Integrate a System for One Bounded Use (SYSE.11)](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse11---integrate-a-system-for-one-bounded-use) | Decide what to bring together first and how to locate a mismatch. If service must resume by a given time, when must the team know whether to proceed or start recovery? Can it still recover from that stage of the change? For the intended use, establish which results apply together to the installed or assembled system, over what range and for how long. Identify any integration work or evidence still needed. |
| Which subject, configuration or variant does this decision concern, and under what conditions does its description apply? | [Establish Configuration Identity, Variants, and Effectivity (SYSE.13)](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse13---establish-configuration-identity-variants-and-effectivity) | Trace the claim to the parts, connections, settings or history that could change the answer. Identify what carries over from a shared design, what to establish for each unit and when each description applies. Which units share equipment at the same time or draw on the same allowance over a period? |
| May this drawing go to manufacture, or this software package or System enter the named work or use? | [Make a Release Decision for Named Engineering Work or Use (SYSE.14)](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse14---make-a-release-decision-for-named-engineering-work-or-use) | Identify the configurations that could serve the recipient and any agreed limits on substitution. Will the release specify a group or let the recipient choose later? Check the combinations it would allow and how the recipient could keep within any limits. Decide what to release, restrict or withhold. State the evidence, authority and permissions for that use and what remains outstanding. Do you need to know what is installed, what work took place or how that work changed the configuration? |
| Is the platform helping practitioners do their work? | [Develop or Retain an Engineering Platform for Practitioner Work (SYSE.12)](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse12---develop-or-retain-an-engineering-platform-for-practitioner-work); SYSE.25–SYSE.29 in the [Systems Engineering contents (SYSE — Table of Contents)](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#table-of-contents) | Can practitioners repeat the work with the support they will have? Which teams can use the same result, and how much separate work will the provider have to do if they need help together? Would separate bookings still fit within any limit on total use? Assess readiness before use and actual participation from observations of the work. For a decision to retain or change the platform, include adoption, economics and competing demands where relevant. |
| What would let practitioners finish the work, and which changes can the provider support? | [Investigate the difficulty (SYSE.25)](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse25---decide-whether-and-how-to-improve-a-platform-from-practitioner-task-evidence) and [design a supported way to do the work (SYSE.26)](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse26---design-a-supported-platform-use-path) | Find where a needed result is lost or delayed. Ask whether restoring it would let the user finish and what the provider would have to do. What can users finish without individual help? Which decisions are theirs to make, and can they make them? Will the provider’s chosen setting work for every use the provider still considers possible? Check whether all contributions are usable together long enough and how to recover after interruption. Compare this with what the provider has promised. |
| What can change without disrupting a supported use, and who can move first? | [Evolve an interface (SYSE.27)](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse27---evolve-platform-interfaces-and-contribution-paths), [place a control (SYSE.28)](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse28---place-qualified-controls-in-a-supported-platform-use-path) and [plan migration or retirement (SYSE.29)](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse29---decide-whether-and-how-to-migrate-or-retire-a-supported-platform-path) | Check whether users of the existing interface could work with the new provider. Test the reverse combination when a return to the old provider matters. Could the participants select compatible settings with what each knows in time? Identify what could still change after a check and who can act in time. For parts already in process, check which operations a successor can still perform. Establish which uses can move together, what remains available to others and who will honour outstanding commitments. |
| Is the difficulty specific to software delivery or reliable service? | The [direct software-platform questions below](#engineeringreference15---resolve-a-software-platform-difficulty), or SYSE.30–SYSE.41 in the [SYSE — Part VII - Software Platform Engineering](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#part-vii---software-platform-engineering) | A result for the delivery, operation or reliability problem you selected. Use the general platform patterns for questions shared with laboratories, factories and other platforms. |
| Which methods should we keep available for recurring engineering work? | [Choose and Refresh the Engineering Methods Needed by a Project (SYSE.15)](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse15---choose-and-refresh-the-engineering-methods-needed-by-a-project) | What tells the team which method fits? Check what practitioners can know and do when the methods first call for different operations. Include the work of obtaining that information. Which configurations could still look the same then? If the team must cover all of them, what can it do now that lets it finish in every case? |
| Which engineering work can overlap, and what must be ready first? | [Reconcile Overlapping Engineering Work and Required Order (SYSE.20)](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse20---reconcile-overlapping-engineering-work-and-required-order) | Establish which work can overlap and which operation must wait for a result or condition. If asked whether the arrangement serves a specified use, assess it against that use. For each plan, how late can preparation start? What will each participant know by then and which choices can wait? If asked to choose, compare feasible plans under the agreed rule and establish who has authority to decide. |
| Did this practice continue, change or fall out of use in the work being examined? | [Decide Whether and How to Change Systems Engineering Culture (SYSE.21)](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse21---decide-whether-and-how-to-change-systems-engineering-culture) | Which teams had occasion to use the method? Did the assignment specify the result, the way to get it or particular operations? Who chose which operation? Which alternatives could the teams carry out and what did they do? Trace what persisted or changed. To explain how a practice spread, trace how it reached each team and what, if anything, the team passed on. For a decision about future use, compare what practitioners could still do under each arrangement. |

**What does the agent need to decide, and what could help?** Ask what the agent can establish with the information and means available before the choice. When testing independent choice of method, leave that choice open. When testing the execution of a chosen method, provide the instructions the agent would have in the work. Use [Agent work and support](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse-llm-path--choose-and-use-a-way-to-complete-the-task) for the individual methods and [Engineering.Reference §19](#engineeringreference19---make-an-available-contribution-work-in-the-whole-task) to compare ways of doing the task now and to investigate a recurring difficulty.


### Engineering.Reference:1.5 - Resolve a software-platform difficulty

When independently released components conflict or their joint use is uncertain, [SYSE.53](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse53---resolve-a-usable-composition-of-independently-released-components) helps trace what passes between them. Choose one combination or establish which choices participants can make independently. Identify what would prevent that use and who could remedy it. For settings chosen separately, try giving each participant instructions. Where would someone have to know which version the other side chose? [Check the instructions together](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse5345---obtain-a-witness-or-a-justified-search-return), including during a return to an earlier version. The [corpus application](#engineeringreference24---how-can-independently-maintained-corpora-supply-one-usable-working-environment) continues that result into local amendments, complete readers and adoption of updates.

These are independent entries for recurring software-platform difficulties. Open the one whose result is missing. The full set of methods is in [SYSE — Part VII - Software Platform Engineering](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#part-vii---software-platform-engineering). Questions shared with a laboratory or manufacturing platform return to the common platform Methods above.

| Your question | Open | First useful result and the condition for continuing |
| --- | --- | --- |
| Do we need to recover an earlier package or make future builds agree? | [SYSE.30 - Make Software Builds Repeatable and Traceable](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse30---make-software-builds-repeatable-and-traceable) | To supply the original, use a verified copy. To check a reconstruction, compare the rebuilt package with the original. For a revised procedure, compare fresh executions and identify the package to test. |
| What can users still do after these changes take effect together? | [SYSE.31 - Keep Software Feedback and Continuous Integration Fast and Trustworthy](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse31---keep-software-feedback-and-continuous-integration-fast-and-trustworthy) | Identify which choices the changes could remove. Check the current combination and establish which revision or package each result covers. |
| Can we use the earlier tests for the copy we received? | [SYSE.32 - Promote Verified Artifacts without Rebuilding](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse32---promote-verified-artifacts-without-rebuilding) | Compare the delivered bytes and the circumstances of use with those of the test. Check the origin of this copy against the consumer’s policy. If the evidence covers this use, say which results carry over. Identify which properties still need checking at the destination. Use SYSE.41 when the task includes installation. |
| Which parts of a working environment must we reproduce? | [SYSE.33 - Provide Reconstructible Software Development and Test Environments](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse33---provide-reconstructible-software-development-and-test-environments) | Identify outcomes the task needs to distinguish. Provide the data, access and observations that let the team tell them apart. Check the starting state for a fresh attempt or for resumption. |
| Can we return to the earlier application without losing later edits? | [SYSE.34 - Change Software and Persistent Data with a Recovery Boundary](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse34---change-software-and-persistent-data-with-a-recovery-boundary) | Trace an intended change through submission and storage to both readers. Check concurrent writes and work in progress. Locate the first loss and decide what to retain or recover before proceeding. |
| The dashboard is healthy, but can users complete the intended task? | [Measure User Tasks and Set Software-Service Reliability Objectives (SYSE.36)](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse36---measure-user-tasks-and-set-software-service-reliability-objectives) | Which intended users could complete the task under the relevant conditions, or what the measured results and bounds establish for the specified group and period. Check whether the agreed target was met and whether the response rule calls for action. One answer may be available before the other. For a measurement design, describe the task-level measure and how to observe it. An operative SLO additionally needs an agreed target, event/time basis and action policy. Reuse adequate measurement; a one-off check need not become an SLO. |
| Which reliability condition deserves an alert, and who can act? | [Alert on Actionable Software-Service Reliability Risk (SYSE.37)](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse37---alert-on-actionable-software-service-reliability-risk) | For a design, a rule derived from the loss the responder can still prevent and the deadline for doing so. For operational use, check whether detection, delivery and authorized action together meet that deadline. Use representative records or exercise the response. Report blind spots and any missing capability. A budget-risk rule uses the same service's measurement and objective. A critical task failure can warrant a direct alert. |
| May a deployed change reach more users? | [Control Software Release Exposure with User-Relevant Signals (SYSE.35)](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse35---control-software-release-exposure-with-user-relevant-signals) | An arrangement for bounded exposure, then a decision on stopping and grounds for or against wider use. A comparison can remain open while an observed harm calls for a stop. Establish the actual deployment, a meaningful comparison and permission. Check that the recovery action fits the retained state. |
| A supported task failed or has an uncertain outcome. What can we restore or still use? | [Diagnose and Restore a Failed Software-Platform Task (SYSE.38)](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse38---diagnose-and-restore-a-failed-software-platform-task) | A verified restored or limited task result, or a specialist request for an unresolved cause or effect. Identify what the user still needs and what the original operation can still change. Wait, recover or intervene under the applicable authority. Check what the user received and whether the agreed time was met. Its major-incident branch adds coordinated response when the impact requires it, using actual assignments and authority. |
| Should we change this repeated platform work, and what would reduce its total burden? | [Decide Whether and How to Reduce the Total Burden of Repetitive Platform Work (SYSE.39)](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse39---decide-whether-and-how-to-reduce-the-total-burden-of-repetitive-platform-work) | A justified choice to retain or change the recurring activity, or an unresolved comparison, with total user/provider burden considered over a stated horizon, including construction, maintenance and exceptions. After a trial, compare the work still affected by the choice. Include earlier costs when judging the investment. Check continued benefit in actual use. |
| Will the resources needed for recovery be available in time? | [SYSE.40 - Protect Software Platform Capacity and Isolate Failure](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse40---protect-software-platform-capacity-and-isolate-failure) | Compare the remaining useful time with waiting and execution through shared dependencies. Check when borrowed resources can return, what work is still running and which refusals the service permits. |
| Which targets can we use after an interrupted deployment? | [SYSE.41 - Deploy a Verified Software Artifact with the Target Configuration and Handle Partial Failure](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse41---deploy-a-verified-software-artifact-with-the-target-configuration-and-handle-partial-failure) | For each target, identify the running version and configuration, which tests reached it, their results and any pending command that could invalidate them. Where a correction is needed, check its authority and verify the result. |

Base the decision on observations of the task it concerns. Which outcome would justify stopping, and which outcomes would support wider use? The two decisions can need different evidence.

For example, a deployed address-form change has passed its bounded deployment test. The release holder permits limited use with a way to return to the old configuration. The parties agree that if the form hides even one non-empty address line, the duty engineer will stop its use. In [SYSE.35's constructed case (SYSE.35:5)](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse355---archetypal-grounding), nine application requests do not exercise the changed form, while ten platform deployment tasks succeed. The release holder still lacks evidence for widening use. Before widening use, the holder wants evidence of successful edits in three cases. The address may end on the first line, end with a line break immediately after it, or contain further text after that break.

Now suppose the form hides a non-empty line after the first break during one edit even though the service stores it correctly. The duty engineer stops use of the form under the delegated authority. Check which edits took effect and verify that the old form can handle the data now in storage before resuming the interrupted edits. The ten successful deployments still count towards the platform’s service objective. The observed failure settles the immediate decision to stop. The comparison for wider use is still open.


### Engineering.Reference:1.6 - Connect separately governed meanings and representations

Use the [Semantic Integration Engineering DPF](SEMANTIC-INTEGRATION-ENGINEERING-PRINCIPLES-FRAMEWORK.md#table-of-contents) when work depends on information whose meaning or authority is governed by different sources. Start with what each recipient must decide, establish or do. Which parts of that work depend on the sources referring to the same subject, and which require distinct contributions? Two uses may share a sufficient answer. They may also need different evidence, or an answer about what the sources establish together. This determines which connections to build and where an existing result already suffices.

| Your question | Open | What you can obtain |
| --- | --- | --- |
| Who will use the integrated answer, for what question, and what loss or uncertainty is tolerable? | [Bound the Receiving Use and Semantic Contract (SIE.1)](SEMANTIC-INTEGRATION-ENGINEERING-PRINCIPLES-FRAMEWORK.md#sie1---bound-the-receiving-use-and-semantic-contract) | An agreement on which claims each receiver needs, when the information must be current, who may act on it, what evidence is required and when to reopen the question. |
| What meanings does each source supply and which claims does it govern at the edition, profile, grain and interval used here? | [Recover and Qualify Source Semantics and Authority (SIE.2)](SEMANTIC-INTEGRATION-ENGINEERING-PRINCIPLES-FRAMEWORK.md#sie2---recover-and-qualify-source-semantics-and-authority) | A source semantic inventory with usable premises and the inputs or claims that remain missing. |
| Can an existing model express the distinctions this use needs, or must we extend or construct one? | [Construct or Reuse a Semantic Model for a Named Use (SIE.3)](SEMANTIC-INTEGRATION-ENGINEERING-PRINCIPLES-FRAMEWORK.md#sie3---construct-or-reuse-a-semantic-model-for-a-named-use) | Qualified reuse of an adequate model, a tested extension or new model for the missing distinctions, or the distinction that still needs investigation or support. Choose formalization for the use it must support. |
| Which concepts, data fields or claims in the sources can be matched for this use, and which differences must remain explicit? | [Judge Cross-Source Correspondences and Their Permitted Uses (SIE.4)](SEMANTIC-INTEGRATION-ENGINEERING-PRINCIPLES-FRAMEWORK.md#sie4---judge-cross-source-correspondences-and-their-permitted-uses) | Qualified, directional correspondences and explicit unsupported or incompatible rows. |
| Are two identifiers about the same thing at the grain and interval that can change the answer? | [Resolve Cross-Source Identity without Erasing Identifier Authority (SIE.5)](SEMANTIC-INTEGRATION-ENGINEERING-PRINCIPLES-FRAMEWORK.md#sie5---resolve-cross-source-identity-without-erasing-identifier-authority) | A qualified relation between the source referents, with their identifiers, applicable assignments or context, evidence and authority limits. |
| Can we use source claims together while keeping conflicts visible and each claim within the scope its source supports? | [Fuse Source-Qualified Claims without Erasing Conflict (SIE.6)](SEMANTIC-INTEGRATION-ENGINEERING-PRINCIPLES-FRAMEWORK.md#sie6---fuse-source-qualified-claims-without-erasing-conflict) | A source-qualified composition, explicit conflict or non-comparability, with derivation and scope retained. Investigate identity only when it can change that result. |
| What must an executable extraction or transformation do, reject and trace? | [Specify Semantic Extraction and Transformation Mappings (SIE.7)](SEMANTIC-INTEGRATION-ENGINEERING-PRINCIPLES-FRAMEWORK.md#sie7---specify-semantic-extraction-and-transformation-mappings) | Rules for selecting, converting and tracing values, including their units, multiplicity and treatment of a loss or error. Specify tests where the agreement calls for them or the mapping still needs empirical confirmation. |
| Should the result be virtual, materialized or hybrid? | [Choose Virtual, Materialized, or Hybrid Semantic Realization (SIE.8)](SEMANTIC-INTEGRATION-ENGINEERING-PRINCIPLES-FRAMEWORK.md#sie8---choose-virtual-materialized-or-hybrid-semantic-realization) | A supported exclusion, a viable realization with its conditions, or a decision about which feasible alternative to use. For that choice, compare the consequences and full resource burden that could change it. |
| How will the receiver interpret the supplied answer and its limitations? | [Connect a Receiving Use through a Semantic Interface (SIE.9)](SEMANTIC-INTEGRATION-ENGINEERING-PRINCIPLES-FRAMEWORK.md#sie9---connect-a-receiving-use-through-a-semantic-interface) | An interface with currentness, provenance, error branches, access assumptions and a return path that the receiving use can interpret. |
| Is the integrated result usable for this question, or what failure or uncertainty limits it? | [Validate a Semantic Integration Result for Its Receiving Use (SIE.10)](SEMANTIC-INTEGRATION-ENGINEERING-PRINCIPLES-FRAMEWORK.md#sie10---validate-a-semantic-integration-result-for-its-receiving-use) | A sufficient bounded failure or uncertainty return, or positive validation covering every load-bearing premise of the claimed whole or subset, including receiving interpretation. Reuse matching evidence. |
| A source, model, identifier, mapping or interface changed: which uses need attention? | [Trace Semantic Change and Revalidate Affected Uses (SIE.11)](SEMANTIC-INTEGRATION-ENGINEERING-PRINCIPLES-FRAMEWORK.md#sie11---trace-semantic-change-and-revalidate-affected-uses) | A compatible direct repair or the affected uses' revised results, with matching evidence retained and unknown reliance left unresolved. A wider no-impact claim needs coverage of the uses it includes. |
| How can independent users maintain shared semantic modules while retaining their authorities? | [Govern Modular Semantic Commons without Universal Authority (SIE.12)](SEMANTIC-INTEGRATION-ENGINEERING-PRINCIPLES-FRAMEWORK.md#sie12---govern-modular-semantic-commons-without-universal-authority) | A sufficient local interface agreement, or an arrangement for independently maintained modules, meanings, contribution and release rights, changes and affected uses. A release notice alone does not establish consumer migration. |
| We have qualified several contributions. How do we make them usable together for the required answer? | [Construct a Semantic Integration for a Named Receiving Use (SIE.13)](SEMANTIC-INTEGRATION-ENGINEERING-PRINCIPLES-FRAMEWORK.md#sie13---construct-a-semantic-integration-for-a-named-receiving-use) | Trace the answer back to the source meanings, relations and conditions it depends on. Reuse the contributions that fit together, obtain the missing connections and deliver what the recipient can use under those conditions. |

If one correspondence settles the commissioned question, deliver it with the conditions of its use. For an integrated answer, follow that correspondence through the other premises the answer depends on. To establish impossibility, show how the constraints exclude all the permitted ways of obtaining the result. Different constraints may exclude different ways. Return independently supported results and identify what remains open. The receiving practice decides what to do with the integration.

Use Data Engineering for pipeline construction and operation, the relevant master or domain authority for authoritative values and survivorship, Systems Engineering for configuration and release decisions, and the receiving practice for its operational decision. The [AP242/QIF case](#engineeringreference14---how-can-ap242-and-qif-answer-one-configuration-bound-inspection-question) shows those boundaries around one query.

For example, a changed supplier promise describes future availability while an application still interprets it as stock on hand. SIE.11 starts from that changed meaning and the application's reliance; a JSON schema that still passes does not settle the affected use. SIE.3 helps when the model cannot express the distinction. Use SIE.12 when independent users must maintain shared modules. If a single interface agreement answers the receiving user's question, complete that agreement and stop.


### Engineering.Reference:1.7 - Improve a method or an organization

Core's Method-development family keeps the way of working, its descriptions and its support as separate questions, and leaves the choice of representation open. The optional [source-grounded pattern-language construction (FPF E.4.CM:4.8)](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#e4cm48---produce-source-grounded-method-knowledge-in-pattern-language-form) helps when recurring users need connected pattern-language knowledge or when that knowledge must be produced from sources.

When a local improvement must serve a larger result, [Make an available contribution work in the whole task](#engineeringreference19---make-an-available-contribution-work-in-the-whole-task) connects the comparison, actual use and any needed development. [Sharing a method while retaining its development](#engineeringreference17---how-can-we-share-a-method-without-losing-the-means-to-develop-it) relates recipients' capabilities, shared specialist time and continued development.

[Connect contributions, concerns and consequences across a whole project](#engineeringreference6---connect-contributions-concerns-and-consequences-across-a-whole-project) follows professional contributions from a two-module engineering project into a change of the organization that supplies them. Use it when locally satisfactory work still leaves the whole unsupported, or capability, authority and shared provision need different repairs.

| Your question | Open | What you can obtain |
| --- | --- | --- |
| Which way of working should we examine, and what must it contribute? | [FPF C.39.MF - Choose and Reopen a Method Development Focus](../../FPF-Spec.md#c39mf---choose-and-reopen-a-method-development-focus), [FPF C.39.RQ - Derive Criteria for a Method in Use](../../FPF-Spec.md#c39rq---derive-criteria-for-a-method-in-use) | The method to investigate and the criteria for its use in this situation. |
| Which alternatives and source editions can support this method question? | [FPF C.39.RP - Organize a Repertoire for Method Development](../../FPF-Spec.md#c39rp---organize-a-repertoire-for-method-development) | A repertoire for the question, with identified Methods, provisional accounts, source contributions, supported lineages and evidence gaps kept distinct. For an explanation of how an identified Method or its relationship to another Method changed, use [Explain Method History with Discriminating Evidence (RMP.11)](../RESEARCH-METHOD-PRACTICE-PRINCIPLES-FRAMEWORK.md#rmp11---explain-method-history-with-discriminating-evidence). |
| Which method structure fits, especially when methods are used together? | [FPF C.32.MWA.PP - Construct and Compare Method Performance and Provision Arrangements](../../FPF-Spec.md#c32mwapp---construct-and-compare-method-performance-and-provision-arrangements); [FPF C.32.MWA](../../FPF-Spec.md#c32mwa---synthesize-an-architecture-account-of-methods-and-their-use) when several practice structures must be reconciled | Compared alternatives and consequential conflicts among methods, work, capability, support and representations. |
| Can observations or records from several performances reveal a reusable way of working? | [FPF A.3.1.MR - Candidate-Method Recovery from Work Evidence](../../FPF-Spec.md#a31mr---candidate-method-recovery-from-work-evidence); [Reconstruct a Candidate Method Account from Practice Evidence (RMP.10)](../RESEARCH-METHOD-PRACTICE-PRINCIPLES-FRAMEWORK.md#rmp10---reconstruct-a-candidate-method-account-from-practice-evidence) when a larger evidence programme is needed | A provisional account with source support, rivals, gaps and a distinguishing question, or an account of what happened. If a consequential uncertainty remains, RMP.10 first specifies the claims and evidence needed to resolve it. |
| What useful contributions can we recover from a handbook, research paper or documentary corpus? | [FPF A.3.1.DR - Recover Method Contributions from Documentary Sources](../../FPF-Spec.md#a31dr---recover-method-contributions-from-documentary-sources) | A source-traceable account of the contributions needed for the decision, with each source's meaning, role, recovery depth and limits preserved. |
| How should we help the intended users find, understand and perform the method? | [FPF A.3.2.DE - Describe a Method for Its Intended Use](../../FPF-Spec.md#a32de---describe-a-method-for-its-intended-use), [FPF C.37.MP - Maintain a Method Representation Profile](../../FPF-Spec.md#c37mp---maintain-a-method-representation-profile), [FPF A.15.8.MS - Configure Methodological Support for Work](../../FPF-Spec.md#a158ms---configure-methodological-support-for-work) | A method description, complementary representations and a workable support arrangement. |
| Did a revised method description improve the content, its presentation, or both? | [FPF C.37.CF - Compare Content and Form Changes](../../FPF-Spec.md#c37cf---compare-content-and-form-changes) | A comparison for the same reader and action: the differences the evidence supports, any loss, and which revision or repair to retain. A description gain leaves Method effectiveness as a separate question. |
| Does the method work in a representative trial? | [FPF A.3.1.WT - Design and Interpret a Method Work Trial](../../FPF-Spec.md#a31wt---design-and-interpret-a-method-work-trial) | Trial evidence about the result, failures and conditions of use. |
| Do the method and its descriptions agree? | [FPF A.3.1.CC - Check the Coherence of a Method Claim](../../FPF-Spec.md#a31cc---check-the-coherence-of-a-method-claim) | A coherence result identifying discrepancies that affect use. |
| Does it fit this situation, or transfer to the new one? | [FPF A.3.1.FT - Qualify Method Fit and Transfer](../../FPF-Spec.md#a31ft---qualify-method-fit-and-transfer) | A justified fit or transfer conclusion and any conditions still needing evidence. |
| Is the method worth using compared with current alternatives? | [FPF C.11.MV - Compare the Worth of a Method Option](../../FPF-Spec.md#c11mv---compare-the-worth-of-a-method-option) | A practical-value comparison, including the burden of use and change. |
| How should partly agreeing sources change our method descriptions or patterns? | [FPF F.0.2.MA - Synthesize and Allocate Method Contributions](../../FPF-Spec.md#f02ma---synthesize-and-allocate-method-contributions) | An allocation justified by the receiving work. Identify what the existing repertoire already supplies, what should be added or changed, what stays at its source, and what remains unresolved. Explain how the retained contributions can be used together where the result depends on their interaction. Keep the reason for that choice and a reference to the source passage needed to revisit it. |
| Would a pattern language help recurring users, and how should its contributions connect? | [FPF E.8.ML - Construct a Pattern Language for Connected Methods](../../FPF-Spec.md#e8ml---construct-a-pattern-language-for-connected-methods) | An arrangement of patterns that shows where to enter for the user's problem, what each pattern concerns and contributes, and the connections that affect use, such as dependencies, alternatives or conflicts. It explains when to stop and which question to revisit if a result is missing or changes. A direct method description may already meet the user's need. |
| Does the language preserve the action and conditions it promises from a source, and what needs repair after that source changes? | [FPF F.0.2.RC - Test Constructive Coverage and Refresh Dependent Explanations](../../FPF-Spec.md#f02rc---test-constructive-coverage-and-refresh-dependent-explanations) | A reconstruction result for the work promised. If the reader must design a method, establish which decisions the account leaves to them and how they can justify those decisions. Report supported coverage at the tested scope, a deliberate omission with a reference to the source passage for that use, or a missing or contradicted contribution and its repair. Refresh follows the claims that used the changed premise; widen the inquiry when that dependence cannot be bounded. |
| Which Method Engineering result do we need next when several questions remain connected? | [FPF C.39.MC - Continue Method Development from Changed Conditions](../../FPF-Spec.md#c39mc---continue-method-development-from-changed-conditions) | The answer or method contribution needed now, any condition that prevents the next action or leaves it undecided, and the earlier claims to revisit when a relevant fact changes. Stop when one answer is sufficient. |
| What organizational contribution or working relationship should change? | [Identify the Changed Organization and Intended Contribution (OCE.1)](../Management%20DPF%20Suite/ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce1---identify-the-changed-organization-and-intended-contribution), [Recover Current Organization Work and Arrangement (OCE.2)](../Management%20DPF%20Suite/ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce2---recover-current-organization-work-and-arrangement), [Generate and Compare Organization Concepts (OCE.3)](../Management%20DPF%20Suite/ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce3---generate-and-compare-organization-concepts) | A defined change and the relation or contribution it should improve. |
| How should contributions, positions and assignments fit together? | [Design an Organization's Contribution Architecture (OCE.4)](../Management%20DPF%20Suite/ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce4---design-an-organizations-contribution-architecture), [Define Organization Positions (OCE.5)](../Management%20DPF%20Suite/ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce5---define-organization-positions), [Establish Holder Assignments and Enabling Relations for Organization Change (OCE.6)](../Management%20DPF%20Suite/ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce6---establish-holder-assignments-and-enabling-relations-for-organization-change) | An organizational design with the relevant contribution, position, assignment and enabling relations distinguished. |
| How must product and organization architecture decisions fit together? | [Coordinate Product-or-Service and Organization Architecture Decisions (OCE.7)](../Management%20DPF%20Suite/ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce7---coordinate-product-or-service-and-organization-architecture-decisions) | Compatible decisions about the offering and the organization needed to realize it. |
| Should we develop people, recruit, use providers, or change human and AI work? | [Compare Human, AI, Robotic, and Provider Arrangements for the Same Organizational Work Result (OCE.8)](../Management%20DPF%20Suite/ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce8---compare-human-ai-robotic-and-provider-arrangements-for-the-same-organizational-work-result) | A comparison of whole organizational arrangements for obtaining the same needed result. |
| How can the change become workable and remain supported? | [Realize a Bounded Organization-Capability Increment (OCE.9)](../Management%20DPF%20Suite/ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce9---realize-a-bounded-organization-capability-increment), [Choose a Response to Participation or Working Culture Difficulties in the Target Organization (OCE.10)](../Management%20DPF%20Suite/ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce10---choose-a-response-to-participation-or-working-culture-difficulties-in-the-target-organization), [Obtain and Continue the Leadership Contribution Needed for Joint Work (LDR.1)](https://github.com/ailev/FPF/blob/main/DPFs/Management%20DPF%20Suite/LEADERSHIP-PRINCIPLES-FRAMEWORK.md#ldr1---obtain-and-continue-the-leadership-contribution-needed-for-joint-work) | Realization, participation and support results for the change being made. |
| What consequences were observed? When is a revision warranted? | [Observe and Compare Organization-Change Consequences (OCE.13)](../Management%20DPF%20Suite/ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce13---observe-and-compare-organization-change-consequences), [Decide Whether and How to Revise the Organization from Qualified Results (OCE.14)](../Management%20DPF%20Suite/ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce14---decide-whether-and-how-to-revise-the-organization-from-qualified-results) | OCE.13 gives the observed comparison, its grounds and limits. When the task calls for considering a revision, OCE.14 can return a comparison, a proposal or the decision made under the applicable authority. |

For a research Method and the knowledge claims that depend on it, use the [research-specific retention and improvement entry](#engineeringreference130---retain-or-improve-a-research-method).


### Engineering.Reference:1.8 - Select and use checklists without losing the work question

Use Core's C.41 checklist family when consequential questions are missed, entries lose their meaning, or local passes leave the shared result uncertain. Choose the contribution needed now; an adequate existing question set, form or answer can be reused.

| Your question | Open | What you can obtain |
| --- | --- | --- |
| Which questions would reveal a consequential omission? | [FPF C.41 - Select Checklist Questions for a Work Result](../../FPF-Spec.md#c41---select-checklist-questions-for-a-work-result) | A bounded question set with its subjects, grounds and useful coverage. Use one direct question when it suffices; return an unsupported criterion to domain inquiry. |
| Can we adapt or split the form without changing what an answer means? | [FPF C.41.TF - Construct a Checklist Template That Preserves Its Questions](../../FPF-Spec.md#c41tf---construct-a-checklist-template-that-preserves-its-questions) | For one handover, check the questions, answers and grounds in that record. To reuse the view, check how its field bindings preserve the answer meanings the receiving work needs, including a negative answer and an unchecked item if they lead to different actions. Retain an existing form that serves the use. |
| Why is the list skipped, prefilled or used without a needed participant? | [FPF C.41.OF - Fit a Checklist to Its Occasion of Use](../../FPF-Spec.md#c41of---fit-a-checklist-to-its-occasion-of-use) | A usable occasion with access to observations and a truthful response, or the specific missing capability or support to obtain. |
| What can we answer now, and what should change? | [FPF C.41.UA - Use a Checklist to Answer Questions and Act on the Results](../../FPF-Spec.md#c41ua---use-a-checklist-to-answer-questions-and-act-on-the-results) | Supported or unresolved answers and a separate next-action decision. A mismatch may prompt revision of the subject, description or use. Reuse prior answers while their grounds still apply. |
| Do the local answers support the result we need together? | [FPF C.41.SR - Reconcile Checklist Results Across Shared Work](../../FPF-Spec.md#c41sr---reconcile-checklist-results-across-shared-work) | A decision about the whole from the conditions the available answers jointly establish. Identify any missing observation or coordination. A conversation may settle the coordination question. |
| Could this criterion or checker miss the difference that matters? | [FPF C.41.QC - Qualify Checklist Criteria and Checking Means](../../FPF-Spec.md#c41qc---qualify-checklist-criteria-and-checking-means) | A bounded qualification, counterexample or unresolved basis for using the check. Reuse a qualification whose conditions still apply. |

The [recurring-omission application (FPF C.41:5.1)](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c4151---from-a-recurring-omission-to-a-useful-aid) connects question selection and use with [FPF A.3.1.WT's representative trial](../../FPF-Spec.md#a31wt---design-and-interpret-a-method-work-trial) and [FPF C.11.MV's worth comparison](../../FPF-Spec.md#c11mv---compare-the-worth-of-a-method-option). Compare the aid with a simpler sufficient arrangement, including effort moved elsewhere. For shared work, the [workshop application (FPF C.41.SR:5.1)](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c41sr51---shared-work-with-uncertain-criteria-and-changed-premises) connects local answers with [the shared operating account (OPS.4)](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops4---keep-current-operating-state-recoverable-across-participants); a resource conflict still needs a feasible coordination decision.


### Engineering.Reference:1.9 - Obtain and use an aesthetic distinction

A recognizable character, expressive effect or audience response can matter inside another practice. Use the first entry to obtain a style distinction and the second to construct an expressive variant. Either result can be useful on its own.

| Your question | Open | What you can obtain |
| --- | --- | --- |
| What relation makes these works recognizable, and which changes preserve it? | [Obtain a distinction that explains recognizable character](#engineeringreference181---obtain-a-distinction-that-explains-recognizable-character) | A qualified relation, discriminating transformations and their limits, or an explained failure to separate the proposed contributors |
| How can form contribute to the intended experience or activity? | [Construct an expressive variant for the intended use](#engineeringreference182---construct-an-expressive-variant-for-the-intended-use) | A constructible alternative with separate functional, recognition, response and further-use questions, returned to the decision that needs it |
| How does this work in industrial design or narrative stylistics? | [A handle under a functional constraint](#engineeringreference183---industrial-design-a-recognizable-handle-that-still-admits-the-hand); [a narrative transferred to new content](#engineeringreference184---narrative-style-transfer-the-relation-and-expose-an-impossible-separation) | Complete connected cases, including an unavailable manufacturing operation and a failed content/form separation |
| Can an expressive stimulus help distinguish research explanations? | [A discriminating research presentation](#engineeringreference185---expressive-material-as-a-discriminating-research-presentation) | Attainable variants with different predictions, the needed observation and a bounded return to the research claim |
| What happens when expression depends on bodily or temporal relations? | [Bodily and temporal distinctions](#engineeringreference186---bodily-and-temporal-distinctions-in-expressive-action) | A constructible action and separate performer/recipient answers, with a return to the missing movement, observation or capability contribution |

The account applies existing construction, contrast and receiving-use methods. A response to a form does not establish its productive method, general effectiveness or continuing availability.


### Engineering.Reference:1.10 - Work with rhythmic relations in performance and learning

| Your question | Open | What you can obtain |
| --- | --- | --- |
| What does “keep the rhythm” require here, and what happened in the passage? | [Locate the Rhythmic Difficulty in a Performed Activity (RHY.1)](../EMBODIED-RHYTHMICS-PRINCIPLES-FRAMEWORK.md#rhy1---locate-the-rhythmic-difficulty-in-a-performed-activity) | The particular timing or movement relation at issue, what the evidence shows about it and, where a correction is needed, the difference the correction must address. |
| Which changes and relations must this account preserve? | [Select the Changes and Relations Needed to Understand a Rhythm (RHY.2)](../EMBODIED-RHYTHMICS-PRINCIPLES-FRAMEWORK.md#rhy2---select-the-changes-and-relations-needed-to-understand-a-rhythm) | A task-appropriate structure, including continuous change or intervals where they matter. |
| How can an accent retain a continuing sound, motion or contact? | [Shape Rhythmic Articulation while Preserving Needed Continuity (RHY.3)](../EMBODIED-RHYTHMICS-PRINCIPLES-FRAMEWORK.md#rhy3---shape-rhythmic-articulation-while-preserving-needed-continuity) | A proposed realization preserving the required carrier and accent, an assessment of an observed realization or the specific technique or evidence still needed. |
| Which timing events matter to the participants, and how should they relate? | [Distinguish and Align Timing Events in Rhythmic Performance (RHY.4)](../EMBODIED-RHYTHMICS-PRINCIPLES-FRAMEWORK.md#rhy4---distinguish-and-align-timing-events-in-rhythmic-performance) | The intended coincidence or offset, and any supported finding about physical, recorded or perceived timing. A correction can follow when the established relation differs from the required one. |
| Should we use syllables, gesture, a score or another representation? | [Choose a Rhythmic Representation for the Intended Work (RHY.5)](../EMBODIED-RHYTHMICS-PRINCIPLES-FRAMEWORK.md#rhy5---choose-a-rhythmic-representation-for-the-intended-work) | What the available convention lets its user recover, and any missing information. Where a representation is needed, one that supports the intended rhythmic operation. |
| What does this translation preserve or lose? | [Translate a Rhythm without Erasing Needed Distinctions (RHY.6)](../EMBODIED-RHYTHMICS-PRINCIPLES-FRAMEWORK.md#rhy6---translate-a-rhythm-without-erasing-needed-distinctions) | An account of the duration, rest, grouping or reference that can be recovered from the translation. If translation is the task, a suitable rendering or a specific need for source information. |
| Which structural difference matters to the rhythmic question? | [Characterize and Compare Rhythmic Structures for a Stated Question (RHY.7)](../EMBODIED-RHYTHMICS-PRINCIPLES-FRAMEWORK.md#rhy7---characterize-and-compare-rhythmic-structures-for-a-stated-question) | A comparison, tie or unresolved difference under stated properties. Claims about ease of performance or audience response use evidence for those claims. |
| How can a rhythm vary while preserving its required relations? | [Specify and Transform Performable Rhythmic Variants (RHY.8)](../EMBODIED-RHYTHMICS-PRINCIPLES-FRAMEWORK.md#rhy8---specify-and-transform-performable-rhythmic-variants) | A specified transformation and its constraints, an existing variant that meets them, or a reason the proposed change is incompatible. Evidence of actual performance qualifies a claim about its execution. |
| Who or what supplies the rhythmic actions and cues, or could supply them? | [Arrange Rhythmic Actions and Timing Cues (RHY.9)](../EMBODIED-RHYTHMICS-PRINCIPLES-FRAMEWORK.md#rhy9---arrange-rhythmic-actions-and-timing-cues) | An account of an observed allocation, a proposed allocation and its required conditions, or a specific missing contribution. A claim about a cue reaching its recipient needs evidence of that connection. |
| How do participants establish a shared reference or recover it after a break? | [Establish a Shared Rhythmic Reference and Coordinate Phase, Tempo, and Correction (RHY.10)](../EMBODIED-RHYTHMICS-PRINCIPLES-FRAMEWORK.md#rhy10---establish-a-shared-rhythmic-reference-and-coordinate-phase-tempo-and-correction) | A proposed reference and means of adjustment, or an account of what the participants established, lost or regained in the passage. If a recorded performance stopped, the account can end there. |
| What relation must the simultaneous parts preserve, and what happens when they are combined? | [Coordinate Simultaneous Rhythmic Layers (RHY.11)](../EMBODIED-RHYTHMICS-PRINCIPLES-FRAMEWORK.md#rhy11---coordinate-simultaneous-rhythmic-layers) | The required relation between the parts, what evidence establishes about a joint performance or what the available means permit. Shared demands can establish a conflict before a trial. A different realization can be developed when the task calls for one. |
| What exercise could help a person learn the required rhythmic coordination, or what did their practice establish? | [Develop Rhythmic Capability through Representative Practice (RHY.12)](../EMBODIED-RHYTHMICS-PRINCIPLES-FRAMEWORK.md#rhy12---develop-rhythmic-capability-through-representative-practice) | An exercise that preserves the relation in the intended passage, or an assessment of the learner’s observed performance with the help received. If an exercise was designed but its effect has yet to be observed, the design is the result. |
| What does the evidence establish about performance after an interval, in a changed passage or with different support? | [Test Transfer, Retention, and Support Dependence of Rhythmic Capability (RHY.13)](../EMBODIED-RHYTHMICS-PRINCIPLES-FRAMEWORK.md#rhy13---test-transfer-retention-and-support-dependence-of-rhythmic-capability) | A scoped finding about transfer, retention or support dependence, or a specific limit due to the task input, prerequisite or observation. A further probe can address a remaining question. |
| What does this observation establish about performance or response? | [Observe and Compare Rhythmic Performance and Response (RHY.14)](../EMBODIED-RHYTHMICS-PRINCIPLES-FRAMEWORK.md#rhy14---observe-and-compare-rhythmic-performance-and-response) | A finding or comparison about the specified events, course, interaction or participant response. Its conditions distinguish, for example, the attacks actually observed from those matched to the score, or reported desire from observed movement. |

The [partnered-variation route (RHY — RHY-CARD-01 — Make a variation work with a partner)](../EMBODIED-RHYTHMICS-PRINCIPLES-FRAMEWORK.md#rhy-card-01--make-a-variation-work-with-a-partner) shows how several results support one performance. The [receiving-practice route (RHY — RHY-CARD-03 — Make a rhythmic practice available to its next users)](../EMBODIED-RHYTHMICS-PRINCIPLES-FRAMEWORK.md#rhy-card-03--make-a-rhythmic-practice-available-to-its-next-users) uses FPF C.36.RP and MDPE.17–.19 for availability, transmission and continuation; rhythmic performance alone does not establish that a practice will persist.


### Engineering.Reference:1.11 - Model and change the bodily contribution to movement

Use Somatic Movement Modeling with a familiar movement technique and appropriate physical limits, or with a teacher who supplies that support. It connects what the performer experiences, what they can regulate and what the movement achieves.

| Your question | Open | What you can obtain |
| --- | --- | --- |
| What bodily change might correct this failed part of the movement? | [Model the Bodily Contribution to a Movement (SOM.1)](../Human%20Capability%20Engineering%20DPF%20Suite/SOMATIC-MOVEMENT-MODELING-PRINCIPLES-FRAMEWORK.md#som1---model-the-bodily-contribution-to-a-movement) | A proposed relation and a small discriminating attempt, or a reason to change an external condition or obtain movement instruction instead. |
| Can the performer distinguish the intended change, and can they regulate it? | [SOM.2](../Human%20Capability%20Engineering%20DPF%20Suite/SOMATIC-MOVEMENT-MODELING-PRINCIPLES-FRAMEWORK.md#som2---make-a-bodily-change-distinguishable), then [SOM.3](../Human%20Capability%20Engineering%20DPF%20Suite/SOMATIC-MOVEMENT-MODELING-PRINCIPLES-FRAMEWORK.md#som3---regulate-bodily-effort-in-discernible-steps) only if regulation is missing | A bodily contrast the performer can notice again, followed where needed by a controllable increase, reduction or release. Noticing a difference alone does not establish control. |
| Why do available corrections interrupt one another during the whole action? | [Build and Recall a Coordinated Bodily Change (SOM.4)](../Human%20Capability%20Engineering%20DPF%20Suite/SOMATIC-MOVEMENT-MODELING-PRINCIPLES-FRAMEWORK.md#som4---build-and-recall-a-coordinated-bodily-change) | A combined change to practise and recall, or the contribution that breaks it. Retain a simpler effective task cue when detailed bodily assembly adds nothing useful. |
| Why does coordination fail between two positions that work separately? | [Adapt Bodily Coordination to Changing Support and Load (SOM.5)](../Human%20Capability%20Engineering%20DPF%20Suite/SOMATIC-MOVEMENT-MODELING-PRINCIPLES-FRAMEWORK.md#som5---adapt-bodily-coordination-to-changing-support-and-load) | A performable portion of the transition, a way to extend and join it in motion, or an identified missing response, cue or observation. Endpoint success does not establish the transition. |

For a correction that works in preparation but disrupts the action, the [COORDINATE example (SOM — COORDINATE — Make a correction work during the whole action)](../Human%20Capability%20Engineering%20DPF%20Suite/SOMATIC-MOVEMENT-MODELING-PRINCIPLES-FRAMEWORK.md#coordinate--make-a-correction-work-during-the-whole-action) connects modeling, the missing bodily contribution and the return to whole performance. The [writing example (SOM.Reference:3)](../Human%20Capability%20Engineering%20DPF%20Suite/SOMATIC-MOVEMENT-MODELING-PRINCIPLES-FRAMEWORK.md#somreference3---a-connected-worked-use) follows that route through changing forearm support. These examples show how several methods work together.

HCD supplies learning design, feedback, progression and assessment; RHY supplies rhythmic relations when they matter. SOM supplies the bodily modeling and regulation between those contributions and the receiving technique. A local improvement still has to work with the other actions required at the same time.


### Engineering.Reference:1.12 - Develop a practice or a person's capability

When constituent actions are possible but the whole action fails, examine [what the Method requires and which actions make up the ongoing work](#engineeringreference251---which-parts-of-a-method-must-work-together). If directing attention to one contribution loses another, follow [continuing the whole action while attention moves](#engineeringreference253---how-can-attention-move-while-the-whole-action-continues).

| Your question | Open | What you can obtain |
| --- | --- | --- |
| Which music or dance development work is worth doing next, or what grounds supported an earlier choice? | [Choose the Next Music or Dance Development Work (MDPE.7)](../MUSIC-AND-DANCE-PRACTICE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mdpe7---choose-the-next-music-or-dance-development-work) | Compare the available courses against the practice results, constraints and criteria relevant to this choice. The comparison can support retaining an adequate arrangement, choosing a change, selecting a worthwhile probe, rejecting the set or identifying a different question. Use it to explain a past decision, make a recommendation or decide within your authority. Carrying out the selected work needs its own performer and conditions. |
| What performance or support do we need to construct, or what do we need to know about coordination, observation, transmission or the practice environment? | [Music and Dance Practice Engineering - full pattern index (MDPE — Table of Contents)](../MUSIC-AND-DANCE-PRACTICE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#table-of-contents) | Select the method for the result you need, such as constructing a musical part, preparing joint action or interpreting a past performance. For example, compare an intended cue with the partners’ joint performance, or determine what a venue made available, who used it and what evidence links that use to a change in practice. An adequate existing result can answer the question. |
| What must this person be able to do in later work? | [Derive Human Capability Demand from Representative Later Work (HCD.1)](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd1--derive-human-capability-demand-from-representative-later-work) | An evidenced demand, a prospective hypothesis, an outside-HCD return, or the input that is missing. |
| Is the limit a capability, misconception or behaviour, or does something else need to change? | [Diagnose Whether a Capability, Misconception, or Behaviour Limits Work (HCD.3)](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd3--diagnose-whether-a-capability-misconception-or-behaviour-limits-work) | A qualified development target, a non-training return, or the observation needed to distinguish them. |
| Which capabilities should be developed or preserved across simultaneous work? | [Architect a Balanced Human Capability Profile Across Simultaneous Work (HCD.4)](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd4--architect-a-balanced-human-capability-profile-across-simultaneous-work) | A condition-qualified profile, trade-offs, a recommendation, or the missing input and the conclusion it prevents. |
| Which feasible development programmes fit this person's later work and resources? | [Compose and Compare Human Capability-Development Programmes for Later Work (HCD.2)](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd2---compose-and-compare-human-capability-development-programmes-for-later-work) | A programme comparison for a known person, or a learning-product design return when the future learner is not yet known. |
| Which development method fits the target action and starting evidence? | [Select Human Capability-Development Methods (HCD.5)](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd5---select-human-capability-development-methods) | A selected development Method with its fit, risk and evidence needs, or a bounded hold. |
| Which practice task is representative enough to expose the target action and critical errors? | [Design Representative Practice Tasks (HCD.6)](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd6---design-representative-practice-tasks) | A task design with target actions, whole-work conditions, feedback opportunities and safety limits. |
| The learner hears the instruction but cannot notice the difference needed for the action. What can we make accessible? | [Help a Learner Discern a Needed Distinction in Practice (HCD.6.1)](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd61---help-a-learner-discern-a-needed-distinction-in-practice) | A contrast, a learner response and a next practice action, with an account of the help supplied and what remains to be demonstrated in actual performance. |
| Which provider, access, tool, AI and environment contributions are available for the practice? | [Arrange Providers, Access, Tools, and AI Support for Human Capability Development (HCD.7)](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd7---arrange-providers-access-tools-and-ai-support-for-human-capability-development) | A support arrangement grounded in actual contributions, access and capacity. |
| Should a missing development contribution be obtained or built? | [Obtain or Build Missing Human Capability-Development Support with Bounded Recursion (HCD.8)](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd8---obtain-or-build-missing-human-capability-development-support-with-bounded-recursion) | An obtaining arrangement and operating test for the missing contribution. |
| What did the learner do in the attempt and with the feedback, and what did any retry show? | [Perform Deliberate Practice with Feedback (HCD.9)](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd9---perform-deliberate-practice-with-feedback) | The learner’s own contribution, the support available and what changed or was retained after feedback. Use a further attempt when the chosen practice requires one or a remaining learning need warrants it. |
| Should task, timing, retrieval, mixing or challenge conditions change next, and how? | [Choose Whether and How to Vary, Space, Interleave, or Progress Practice (HCD.10)](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd10---choose-whether-and-how-to-vary-space-interleave-or-progress-practice) | A bounded progression decision tied to practice history and intended later conditions. |
| What did this person contribute in representative work? | [Assess Human Performance in Representative Work (HCD.11)](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd11--assess-human-performance-in-representative-work) | What the person contributed under the observed conditions and what that performance establishes for the proposed later work. |
| Does the contribution transfer to unfamiliar work, or can this person learn from a new source? | [Test Transfer to Unfamiliar Work or Learning from a New Source (HCD.12)](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd12--test-transfer-to-unfamiliar-work-or-learning-from-a-new-source) | A transfer or new-source-learning conclusion, an adaptation need, or the evidence needed to decide. |
| What remains after a delay, and what depends on tools or support? | [Test Human Capability Retention and Dependence on Tools or Other Support (HCD.13)](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd13--test-human-capability-retention-and-dependence-on-tools-or-other-support) | Separate retention and support-dependence conclusions. |
| Which development component should change from the evidence? | [Revise the Human Capability-Development Arrangement from Evidence (HCD.14)](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd14--revise-the-human-capability-development-arrangement-from-evidence) | A bounded revision and the observation that will test it. |
| How should development continue when later work or evidence changes? | [Sustain Continuing Human Capability Development (HCD.15)](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd15--sustain-continuing-human-capability-development) | A holder-specific continuing-development arrangement with triggers and returns. |
| What does the evidence support for this HCD Method, and should its use change? | [Keep Human Capability-Development Method Claims Current (HCD.16)](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd16--keep-human-capability-development-method-claims-current) | A supported limited use, a narrowed claim, an unresolved comparison or a protection stop for the named HCD use. A justified change can adopt, revise, branch or retire a use; further inquiry is selected only for a worthwhile obtainable contribution. |
| Which HCD cultural relation should a bounded population continue or change? | [Deliberately Continue and Change Human Capability-Development Culture (HCD.17)](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd17--deliberately-continue-and-change-human-capability-development-culture) | A supported decision about continuing or changing the practice, with the limits of the available evidence; later observation when the selected inquiry or a claimed later result requires it. |
| Which individual or group arrangement fits the intended learning actions and actual resources? | [Compose and Compare Arrangements for Individual and Group Learning (HCD.20)](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd20---compose-and-compare-arrangements-for-individual-and-group-learning) | Comparable arrangements with complete participant and provider burdens, available help and personal learning actions retained. |
| Who can form a workable learning group, and how should membership change? | [Form and Change Learning Work Groups (HCD.21)](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd21---form-and-change-learning-work-groups) | A compatible grouping with contact, preparation, participation and recovery conditions. |
| What must each learner contribute to a shared task? | [Design Shared Learning Tasks with Necessary Individual Contributions (HCD.22)](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd22---design-shared-learning-tasks-with-necessary-individual-contributions) | A shared task linking personal actions, mutual dependencies, feedback and material transfers. |
| How can explaining and comparing solutions develop personal reasoning? | [Learn through Explanation and Comparison of Solutions (HCD.23)](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd23---learn-through-explanation-and-comparison-of-solutions) | An explanation and comparison task followed by a personal application, with supplied help visible. |
| How can peer review teach judgement and revision? | [Learn Evaluation and Revision through Peer Review (HCD.24)](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd24---learn-evaluation-and-revision-through-peer-review) | An arrangement in which reviewers apply criteria and authors judge feedback and revise, with qualified help for unresolved disagreement. |
| How can comparing projects develop transfer? | [Learn Transfer through Comparison of Projects (HCD.25)](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd25---learn-transfer-through-comparison-of-projects) | A supported relation across projects, a condition that breaks it, and a learner's application to a new case. |
| How should a group respond when its shared learning stalls? | [Regulate Shared Learning (HCD.26)](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd26---regulate-shared-learning) | A process change or prompt fitted to the difficulty, and a check of how participants use it and what changes. |
| How can personal learning routes fit shared meetings and material transfers? | [Coordinate Personal Learning Routes with a Shared Rhythm (HCD.27)](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd27---coordinate-personal-learning-routes-with-a-shared-rhythm) | Feasible connections between individual work, shared occasions, help and personal return windows. |
| How can we construct a whole learning product before its learners are known? | [Construct and Revise a Whole Learning Product for a Future Audience (HCD.28)](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd28---construct-and-revise-a-whole-learning-product-for-a-future-audience) | Whole-product alternatives for a future audience, with missing subject, teaching or supply contributions identified. |

Use HCD.16 to complete the appraisal with the conclusion supported by the available evidence. Undertake a further inquiry when its attainable contribution warrants the full burden for learners and providers. If a comparison is unavailable, leave the claim that requires it unresolved.

The [Human Capability Development DPF (HCD — Table of Contents)](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#table-of-contents) contains 29 patterns: HCD.1–HCD.17 and nested HCD.6.1 address personal development; HCD.18–HCD.19 address instructional-material evaluation; HCD.20–HCD.27 construct and support individual and shared learning arrangements; and HCD.28 connects these contributions into a whole learning product for a future audience.

A capability finding can inform a programme, employment or release decision. To report such a decision, identify the choice the authorized decision maker made.


### Engineering.Reference:1.13 - Evaluate instructional material for its intended use

| Your question | Open | What you can obtain |
| --- | --- | --- |
| How should we judge a worksheet, explanation or learning route for its intended readers? | [Select or Construct a Characterization and Evaluation Specification for Instructional Material (HCD.18)](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd18---select-or-construct-a-characterization-and-evaluation-specification-for-instructional-material) | A compatible evaluation specification, or a new one tying the audience's tasks and allowed help to criteria, evidence and the use or repair decision. Use HCD.19 directly when a compatible specification already exists. Stop construction with the usable specification or a precise unresolved criterion. |
| Does this material support the reader's task, and what needs repair? | [Evaluate Instructional Material through Representative Reader Work and Diagnose Its Repair (HCD.19)](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd19---evaluate-instructional-material-through-representative-reader-work-and-diagnose-its-repair) | A supported material contribution, a limiting defect with its affected reach, or a specific criterion or evidence gap. Start with a compatible specification; use HCD.18 only if it is absent or unsuitable. Keep prior knowledge and later help visible when interpreting the first response. Stop at the supported use or repair conclusion. |

These two methods judge instructional material. For a person's performance, transfer or retention, use HCD.11–HCD.13 above. An ordinary professional reference is evaluated for the work it promises to support; assess learning tasks as well when it promises instruction.


### Engineering.Reference:1.14 - Make an explanation understandable and usable

Use Explanation Design when a recipient needs to follow a connection, such as the cause of an outcome, a step in a derivation or the grounds for a recommendation. Start with the question and use a clear, warranted subject explanation directly when it suffices.

| Your question | Open | What you can obtain |
| --- | --- | --- |
| Which question should this explanation answer, and has the recipient changed it? | [Establish and Revise What a Recipient Needs Explained (EXD.1)](../EXPLANATION-DESIGN-PRINCIPLES-FRAMEWORK.md#exd1---establish-and-revise-what-a-recipient-needs-explained) | The needed connection, its conditions and intended use, with any subject input still missing. Use an already clear question directly. |
| What supports the connection we are trying to explain? | [Obtain and Carry the Subject Explanation (EXD.Reference:3)](../EXPLANATION-DESIGN-PRINCIPLES-FRAMEWORK.md#exdreference3---obtain-and-carry-the-subject-explanation) | A derivation, causal account or recommendation rationale with its grounds and conditions. If a premise is missing, identify what depends on it and give any supported conditional answer. |
| What would a worked example show about this relation or its limits? | [Build and Bound an Explanatory Example (EXD.2)](../EXPLANATION-DESIGN-PRINCIPLES-FRAMEWORK.md#exd2---build-and-bound-an-explanatory-example) | An instance that makes the relation visible or distinguishes plausible readings. Show which features correspond to the subject claim. Vary a condition when that reveals a consequential difference. If the example suggests a missing premise, establish its wider applicability from the subject grounds. |
| How should the text, formula and diagram work together? | [Coordinate the Expression of an Explanation (EXD.3)](../EXPLANATION-DESIGN-PRINCIPLES-FRAMEWORK.md#exd3---coordinate-the-expression-of-an-explanation) | One sufficient form or a coordinated combination through which the recipient can follow the selected relation. Obtain a missing premise or derivation before treating its absence as a presentation problem. |
| What does the recipient’s response establish, and does the explanation need to change? | [Co-Construct and Repair an Explanation in Dialogue (EXD.4)](../EXPLANATION-DESIGN-PRINCIPLES-FRAMEWORK.md#exd4---co-construct-and-repair-an-explanation-in-dialogue) | What the recipient recovered under the conditions of the exchange, a revised question, a disputed premise or choice, or a specific gap in the subject account. A response can settle the original question. Continue the exchange when a remaining need warrants it. |
| A learner can repeat the formula. What does their own explanation show, and what practice would help if they use the wrong relation? | [Guide a Recipient's Own Explanation (EXD.5)](../EXPLANATION-DESIGN-PRINCIPLES-FRAMEWORK.md#exd5---guide-a-recipients-own-explanation) | An assessment of what the learner explained in that episode, including which help was available, what was supplied or used, and what the learner contributed. For a learning task, give feedback on an identified difficulty and seek a further attempt when it can show whether the corrected relation is usable. Claims of independent use or retention need evidence under the corresponding conditions. |
| What can the recipient recover from this explanation, and is a repair worthwhile? | [Compare Explanations for the Recipient's Use and Decide Whether a Repair Is Worthwhile (EXD.6)](../EXPLANATION-DESIGN-PRINCIPLES-FRAMEWORK.md#exd6---compare-explanations-for-the-recipients-use-and-decide-whether-a-repair-is-worthwhile) | A reasoned assessment of recoverability for the recipient and conditions, or an observation of what the recipient recovered. For a repair decision, compare its expected or demonstrated gain with its cost. Retain the existing explanation when it suffices, identifying which changes concern content, expression or help. |

The [EXD — Use profiles](../EXPLANATION-DESIGN-PRINCIPLES-FRAMEWORK.md#use-profiles) adapt these methods to instruction, technical and advisory work, and human–AI interaction. For evaluation of instructional material as a whole, use the HCD.18 and HCD.19 entries above. A learner's later performance, transfer or retention calls for the corresponding HCD method and its conditions.


### Engineering.Reference:1.15 - Keep an operation working

Use the [Operations Management DPF (OPS — Table of Contents)](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#table-of-contents) when the current question concerns continuing work, admission, cases, priority, queues, constraints, capacity, service, operating evidence, quality, simultaneous work, method improvement, cultural continuation, meaningful aims or performance interpretation.

| Your question | Open | What you can obtain |
| --- | --- | --- |
| Which operation, commitments, subjects and flow units should orient the decision? | [Identify the Operating System, Commitments, and Flow Units (OPS.1)](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops1---identify-the-operating-system-commitments-and-flow-units) | A bounded operating-system and commitment account. |
| Which project, process, case, queueing, control or mixed views and coordination Methods answer the current questions? | [Select Work-Management Views and Coordination Methods (OPS.2)](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops2---select-work-management-views-and-coordination-methods) | A justified choice of views and coordination Methods for the current questions, including keeping the existing arrangement when it suffices. |
| Which subjects and relations sit behind cases, queues, resources and records? | [Distinguish Operating Subjects, Cases, Queues, Resources, and Records (OPS.3)](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops3---distinguish-operating-subjects-cases-queues-resources-and-records) | A typed operating-subject account that prevents record or queue labels from replacing the work. |
| Which qualified current claims let participants decide, resume and coordinate? | [Keep Current Operating State Recoverable Across Participants (OPS.4)](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops4---keep-current-operating-state-recoverable-across-participants) | A shared current-state account with source, time and uncertainty visible. |
| Which eligible demand may enter now under bounded start conditions? | [Admit Work and Limit Starts (OPS.5)](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops5---admit-work-and-limit-starts) | An admission, deferral or stop with explicit start limits. |
| What work may happen next in this admitted case? | [Continue Cases and Handle Exceptions (OPS.6)](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops6---continue-cases-and-handle-exceptions) | A justified continuation or exception disposition. |
| Do the consequences of delay warrant a change to priority or an existing commitment? | [Manage Aging, Urgency, and Service Commitments (OPS.7)](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops7---manage-aging-urgency-and-service-commitments) | A supported priority or commitment decision, including retaining the current arrangement, or the evidence or authority still needed. |
| What work is ready for service, and what loss, if any, needs protection? | [Coordinate Queues and Buffers (OPS.8)](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops8---coordinate-queues-and-buffers) | Rules for eligibility, ordering and release. Where a buffer is needed, its protective purpose and size or the information still missing. |
| Can new work start while an earlier job may return for correction? | [Choose Work-Release Rules When Earlier Work Can Return (OPS.8.1)](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops81---choose-work-release-rules-when-earlier-work-can-return) | A release rule that accounts for remaining work and possible returns, with an executable response when feedback arrives. |
| Can reserved capacity be used for other useful work and still return in time? | [Use Protective Capacity While Keeping It Available (OPS.8.2)](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops82---use-protective-capacity-while-keeping-it-available) | Auxiliary work that can finish or be interrupted with enough time to restore the reserve for every permitted call, or grounds for keeping the capacity available. If one proposed use cannot meet the time limit, retain any other uses the evidence still permits. |
| What currently limits completion? If treatment is needed, what does the evidence support? | [Diagnose and Treat the Current Operating Constraint (OPS.9)](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops9---diagnose-and-treat-the-current-operating-constraint) | The supported limiting relation or the explanations still open. If action is needed, return the supported treatment, hold or inquiry. Compare rivals when the distinction matters for the diagnosis or action. |
| What fits usable resource windows under variability? | [Qualify Operating Capacity Under Variability (OPS.10)](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops10---qualify-operating-capacity-under-variability) | The work the available capacity can support, a bound sufficient for the requested decision, a service forecast, or the uncertainty that still matters. |
| How would a change of service, arrivals or resource access affect completion and waiting? | [Construct and Compare Operating Capacity Models (OPS.10.1)](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops101---construct-and-compare-operating-capacity-models) | A calculation for particular jobs, average waiting or a service probability, with the assumptions needed to use its result. |
| How can these jobs meet their deadline with shared resources and calendar gaps? | [Construct and Revise a Feasible Deadline Schedule (OPS.10.2)](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops102---construct-and-revise-a-feasible-deadline-schedule) | A schedule that meets the deadline, grounds that exclude every permitted schedule, or the alternatives and missing information left open after the search. |
| Which dependency could defeat a local plan, and which decisions does it require from other participants? | [Coordinate Interacting Operating Structures (OPS.11)](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops11---coordinate-interacting-operating-structures) | The dependencies that matter and a supported arrangement, proposal or precise missing input. Identify any decisions still needed from their holders. |
| How do resource use, activity completion and order completion fit in one operating model? | [Construct and Reconcile Operating Models Across Scales (OPS.11.1)](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops111---construct-and-reconcile-operating-models-across-scales) | A model that retains shared resources, required joins and the conditions that can change the plan. |
| Should this operating arrangement change to protect affected people and sustain the service? | [Protect Human Conditions in Operating Decisions (OPS.12)](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops12---protect-human-conditions-in-operating-decisions) | Grounds to retain or change the arrangement, a proposal awaiting authority or evidence, or a condition that rules it out. |
| What service can authorized parties agree under actual resources and conditions? | [Align Commitments, Resources, and Service Outcomes (OPS.13)](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops13---align-commitments-resources-and-service-outcomes) | A grounded assessment or proposal. When a commitment is requested, the authorized parties decide on terms they can deliver. A shortfall that excludes every permitted way to deliver a requested service can settle feasibility on those terms. If alternatives are requested, assess the other permitted terms. |
| Which throughput, cash, payment and receipt differences change the choice? | [Relate Throughput, Cash, and Operating Consequences (OPS.14)](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops14---relate-throughput-cash-and-operating-consequences) | A comparison of operating and financial consequences without collapsing them. |
| What do the observations establish about the requested operating claim or decision? | [Build a Decision-Specific Operating Account (OPS.15)](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops15---build-a-decision-specific-operating-account) | An account identifying the subject, population, time basis and limits of the evidence for the conclusion. |
| How should events be counted and timed when cases overlap, return, cancel or remain unfinished? | [Derive Operating Quantities from Events (OPS.15.1)](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops151---derive-operating-quantities-from-events) | Waiting, occupancy and output quantities on compatible populations and observation windows. |
| What does the evidence support for an established operating Method or a candidate way of working? | [Decide Whether and How to Change an Operating Method (OPS.16)](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops16---decide-whether-and-how-to-change-an-operating-method) | A supported decision to continue, adopt, revise, branch or stop use of a Method, or an assessment of a candidate, with its scope and evidence limits. |
| Which operating moves fit this work family, and what change reopens their use? | [Compare and Refresh Operations Methods (OPS.17)](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops17---compare-and-refresh-operations-methods) | A compared and current operations-method repertoire for the stated use. |
| What does the evidence establish about quality or reliability for this service, process or result? | [Control Operating Quality and Reliability (OPS.18)](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops18---control-operating-quality-and-reliability) | A finding against the applicable quality or reliability criterion, identifying any binding commitment it tests. When a response is needed, identify the supported action or the decision still required. For a required protection, act within your authority or bring the finding to the participant authorized to act. Identify the conditions for continuing, stopping or restarting. |
| Which results can simultaneous work achieve together while keeping any commitments already made? | [Reconcile Simultaneous Operating Work Across Cases and Scales (OPS.19)](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops19---reconcile-simultaneous-operating-work-across-cases-and-scales) | A justified continuation, reconfiguration, finding of infeasibility or unresolved conflict. |
| Which operating practice continued, changed or disappeared in this population? If a choice is needed, what does the evidence support? | [Deliberately Continue and Change Operations Culture (OPS.20)](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops20---deliberately-continue-and-change-operations-culture) | An account of transmission and use, with its limits. For a requested decision, a supported continuation or change, or the uncertainty that prevents the choice. |
| What useful improvement should the operation pursue, and how should it be compared? | [Choose Operating Aims, Targets and Comparisons (OPS.21)](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops21---choose-operating-aims-targets-and-comparisons) | A meaningful aim and comparison, a first action, or a justified decision to monitor without a numerical target. |
| How should this result be judged in light of the aim, conditions and participants’ work? | [Interpret Operating Performance and Decide the Response (OPS.22)](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops22---interpret-operating-performance-and-decide-the-response) | A reasoned assessment with its uncertainty. Where a response is needed, a proposal for its holder or a decision under the applicable authority. |

The [archive case](#engineeringreference9---how-can-two-archive-services-share-staff-without-losing-their-commitments) combines only the OPS contributions needed for one allocation question.


### Engineering.Reference:1.16 - Explain resource use, costs and operating accounts

Management Accounting helps a controller, accountant or manager explain how work uses resources and how that use appears in money, forecasts and performance accounts. It also uses economic targets and limits to develop changes to the product, process and provision together with their responsible disciplines. Select the needed account, forecast, activity design or use of information from the engineering question; a small model of the relevant work can be sufficient.

| Working question | Start with | Result |
| --- | --- | --- |
| What resources will the proposed work consume, and what will they cost? | [Build the Resource-Consumption and Cost Model (MA.1)](../Management%20DPF%20Suite/MANAGEMENT-ACCOUNTING-PRINCIPLES-FRAMEWORK.md#ma1---build-the-resource-consumption-and-cost-model) | A resource-consumption and cost model with the detail needed for the operating decision. |
| Do released hours mean available capacity or lower payments? | [Explain the Cost and Use of Capacity (MA.2)](../Management%20DPF%20Suite/MANAGEMENT-ACCOUNTING-PRINCIPLES-FRAMEWORK.md#ma2---explain-the-cost-and-use-of-capacity) | An account distinguishing paid capacity, usable capacity, reserve and payment consequences. |
| What charge is due under our allocation rule, or what payment would the proposed change avoid? | [Assign Shared Costs for the Stated Use (MA.3)](../Management%20DPF%20Suite/MANAGEMENT-ACCOUNTING-PRINCIPLES-FRAMEWORK.md#ma3---assign-shared-costs-for-the-stated-use) | A charge under the applicable rule, or the change in the relevant payment under its terms. A full distribution accounts for the whole pool. |
| Why do operating results, reported profit and cash differ? | [Reconcile Operating, Reporting and Cash Accounts (MA.4)](../Management%20DPF%20Suite/MANAGEMENT-ACCOUNTING-PRINCIPLES-FRAMEWORK.md#ma4---reconcile-operating-reporting-and-cash-accounts) | A reconciliation that preserves the meaning of operating, reporting and cash accounts. |
| How should the operating forecast change with demand or supply? | [Construct and Update an Operating Forecast (MA.5)](../Management%20DPF%20Suite/MANAGEMENT-ACCOUNTING-PRINCIPLES-FRAMEWORK.md#ma5---construct-and-update-an-operating-forecast) | An updated forecast with its assumptions, scenarios and consequential supply thresholds. |
| Is this number a forecast, a target, a request or an authorization? | [Separate Forecasts, Targets and Resource Requests (MA.6)](../Management%20DPF%20Suite/MANAGEMENT-ACCOUNTING-PRINCIPLES-FRAMEWORK.md#ma6---separate-forecasts-targets-and-resource-requests) | The role of the figure in the decision at hand, supported by its source and any approval. The related forecast, request or target may use a different number. |
| What explains this cost or margin difference? | [Explain a Cost or Margin Difference (MA.7)](../Management%20DPF%20Suite/MANAGEMENT-ACCOUNTING-PRINCIPLES-FRAMEWORK.md#ma7---explain-a-cost-or-margin-difference) | An explanation using the contributions the comparison can establish. A single charge may settle the difference. Use volume, mix, usage or price separately when the evidence and the decision call for it. |
| How do customer or product economics change over time? | [Account for Customer and Product Economics Over Time (MA.8)](../Management%20DPF%20Suite/MANAGEMENT-ACCOUNTING-PRINCIPLES-FRAMEWORK.md#ma8---account-for-customer-and-product-economics-over-time) | An account of acquisition, retention, support and scale over the relevant horizon; finance supplies a needed valuation. |
| How should accounting information be used in decisions and coordination, and what behavior does that use encourage? | [Design and Examine the Use of Management Accounting Information (MA.9)](../Management%20DPF%20Suite/MANAGEMENT-ACCOUNTING-PRINCIPLES-FRAMEWORK.md#ma9---design-and-examine-the-use-of-management-accounting-information) | An explanation of an existing use, or a proposed arrangement connecting information to decisions, authority and timing. Evidence of actual use and its consequences can support a later evaluation. |
| Which changes to the offering, product, process and provision could achieve this economic target within the applicable limits? | [Develop an Activity Design from an Economic Requirement (MA.10)](../Management%20DPF%20Suite/MANAGEMENT-ACCOUNTING-PRINCIPLES-FRAMEWORK.md#ma10---develop-an-activity-design-from-an-economic-requirement) | A feasible design, a proposal that depends on stated conditions, or grounds for concluding that no permitted arrangement can meet the economic target and deliver the intended result under the applicable conditions. |

[Operations Management (OPS)](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md) uses these accounts for operating comparisons. A forecast can inform a resource decision while the authorization remains a separate result. The [repair cooperative case](#engineeringreference7---how-should-we-set-a-target-and-judge-a-miss-after-conditions-change) connects these accounts to the construction of a meaningful aim and later performance interpretation through OPS.21–22.


### Engineering.Reference:1.17 - Model financial positions and effects

Financial Domain Modeling helps a financial practitioner, business modeler or service designer establish whose financial position a model describes, what events can change it and how a service contributes to a participant's result. Its five methods connect parties, rights and obligations, contractual flows, actual effects and service use.

| Working question | Start with | Result |
| --- | --- | --- |
| What financial position does this record describe? | [Recover the Financial Position Behind a Record (FDM.1)](../FINANCIAL-DOMAIN-MODELING-PRINCIPLES-FRAMEWORK.md#fdm1---recover-the-financial-position-behind-a-record) | The relevant rights, duties and record claims for the stated party. |
| Which party, portfolio or reporting group does the model cover? | [Choose Party and Group Boundaries for Financial Modeling (FDM.2)](../FINANCIAL-DOMAIN-MODELING-PRINCIPLES-FRAMEWORK.md#fdm2---choose-party-and-group-boundaries-for-financial-modeling) | The boundary and the rule for including positions. For a payment question, identify which funds the payer can use by the due date. |
| Which contractual events and payments can follow? | [Derive Events and Conditional Flows from Financial Contract Terms (FDM.3)](../FINANCIAL-DOMAIN-MODELING-PRINCIPLES-FRAMEWORK.md#fdm3---derive-events-and-conditional-flows-from-financial-contract-terms) | A schedule of contractual events and conditional flows, distinguished from actual flows. |
| What effect, if any, did this approval, posting or payment have? | [Establish What a Financial Action Changed (FDM.4)](../FINANCIAL-DOMAIN-MODELING-PRINCIPLES-FRAMEWORK.md#fdm4---establish-what-a-financial-action-changed) | What changed, what stayed the same or which effect remains uncertain under the applicable rules. Include the outstanding obligation when the question calls for it. |
| What does this financial service supply, and what can the participant do with it? | [Trace a Financial Service to a Participant's Result (FDM.5)](../FINANCIAL-DOMAIN-MODELING-PRINCIPLES-FRAMEWORK.md#fdm5---trace-a-financial-service-to-a-participants-result) | The proposed contribution and its conditions, or evidence of what the service delivered. For a question about use, a decision or financial benefit, explain what is expected or what the evidence establishes. |

Use [Semantic Integration Engineering (SIE)](SEMANTIC-INTEGRATION-ENGINEERING-PRINCIPLES-FRAMEWORK.md) when separately governed meanings or identities need reconciliation. Financial Domain Modeling supplies the financial interpretation; the relevant decision practice uses it.


### Engineering.Reference:1.18 - Value investments, arrange finance and manage liquidity

[Corporate Finance (FIN)](../Management%20DPF%20Suite/CORPORATE-FINANCE-PRINCIPLES-FRAMEWORK.md) provides methods for valuing investments, arranging finance, preserving liquidity and managing financial exposure. It also explains the financial relations of the activity and constructs financing terms and connections between group entities. The resulting claims and payment paths return to the investment and operating choices they enable.

When the proposed payment depends on an engineering result or its acceptance, [SYSE.8:4.4](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse844---connect-the-offering-to-conditional-finance) develops the receiving connection. Compare the same promise, configuration, evidence and funding dates; then return a changed term or technical arrangement to both accounts. In the replenishment example, a readiness demonstration for a temporary operating method can support an advance. Distinguish a delay in payment from a delay in authorization or in the ability to start work. Follow each dependency to see when other funding could preserve the proposed design and start date. FIN.10 supplies the corporate-finance method for constructing financing arrangements and setting participants’ terms.

Choose the question you need to answer, then open the linked method and check its conditions of use.

**Part A - Cash and decision accounts**

| Working question | Start with | Result |
| --- | --- | --- |
| What financial choice are we making, for which corporation and time horizon? | [Frame the Corporate Finance Decision, Corporation, Jurisdiction, and Time (FIN.1)](../Management%20DPF%20Suite/CORPORATE-FINANCE-PRINCIPLES-FRAMEWORK.md#fin1---frame-the-corporate-finance-decision-corporation-jurisdiction-and-time) | A usable financial question, with the corporation, time horizon and constraints identified. |
| Will money be available when payments fall due? | [Assess Liquidity and Funding Needs by Date (FIN.2)](../Management%20DPF%20Suite/CORPORATE-FINANCE-PRINCIPLES-FRAMEWORK.md#fin2---assess-liquidity-and-funding-needs-by-date) | A dated cash forecast for the expected position. For a guarantee, determine whether one funding strategy can cover every permitted state using the information available before each allocation. |
| How can stock, collections or payment terms improve cash availability? | [Manage Working Capital and Cash Conversion (FIN.3)](../Management%20DPF%20Suite/CORPORATE-FINANCE-PRINCIPLES-FRAMEWORK.md#fin3---manage-working-capital-and-cash-conversion) | A comparison of working-capital changes with their operating and commercial consequences. |
| Which accounts and forecasts does this financial decision need? | [Prepare Accounts and Forecasts for the Finance Decision (FIN.4)](../Management%20DPF%20Suite/CORPORATE-FINANCE-PRINCIPLES-FRAMEWORK.md#fin4---prepare-accounts-and-forecasts-for-the-finance-decision) | The required financial view, with material differences between the supplied accounts reconciled. |

**Part B - Investment and value**

| Working question | Start with | Result |
| --- | --- | --- |
| What cost-of-capital estimate matches the cash flows being valued? | [Estimate Cost of Capital and Financing Constraints (FIN.5)](../Management%20DPF%20Suite/CORPORATE-FINANCE-PRINCIPLES-FRAMEWORK.md#fin5---estimate-cost-of-capital-and-financing-constraints) | A required-return estimate matched to the cash flows and claims in the valuation. |
| What does this capital project add compared with its alternative? | [Value Capital Projects (FIN.6)](../Management%20DPF%20Suite/CORPORATE-FINANCE-PRINCIPLES-FRAMEWORK.md#fin6---value-capital-projects) | Incremental project cash flows and their value on matching valuation grounds. |
| What is this asset, business or ownership interest worth? | [Value Assets and the Corporation (FIN.7)](../Management%20DPF%20Suite/CORPORATE-FINANCE-PRINCIPLES-FRAMEWORK.md#fin7---value-assets-and-the-corporation) | A valuation of the identified asset or claim at the stated date, with its assumptions and limits. |
| What is the value of being able to wait, expand or abandon? | [Value Financial and Real Options (FIN.8)](../Management%20DPF%20Suite/CORPORATE-FINANCE-PRINCIPLES-FRAMEWORK.md#fin8---value-financial-and-real-options) | The option value, or a bound that settles the requested choice, under the specified rights, exercise times, information and financing conditions. |
| Which allocation is admissible, how do the proposed investments compare, or what is optimal under the capital limit? | [Compare Capital Investments and Allocations (FIN.9)](../Management%20DPF%20Suite/CORPORATE-FINANCE-PRINCIPLES-FRAMEWORK.md#fin9---compare-capital-investments-and-allocations) | One allocation satisfying its conditions can settle an admission question. For a comparison, account for dated capital, interactions and whole values. A complete list of optimal portfolios also includes every feasible tie. |

**Part C - Financing, distributions and recovery**

| Working question | Start with | Result |
| --- | --- | --- |
| Which financing contributions and terms can meet the need and be acceptable to their participants? | [Design Financing Instruments and Terms (FIN.10)](../Management%20DPF%20Suite/CORPORATE-FINANCE-PRINCIPLES-FRAMEWORK.md#fin10---design-financing-instruments-and-terms) | A constructed or compared proposal with net proceeds, future service, rights, participant consequences and conditions for funding. |
| How should financing and support connect the group's entities? | [Construct Financing Arrangements Across Group Entities (FIN.23)](../Management%20DPF%20Suite/CORPORATE-FINANCE-PRINCIPLES-FRAMEWORK.md#fin23---construct-financing-arrangements-across-group-entities) | A financial arrangement with entity cash paths, internal and external claims, loss consequences and transition conditions. |
| What mix of debt and equity is feasible and useful? | [Select Capital Structure (FIN.11)](../Management%20DPF%20Suite/CORPORATE-FINANCE-PRINCIPLES-FRAMEWORK.md#fin11---select-capital-structure) | A proposed financing mix compared under cash, tax, control, access and distress conditions. |
| Could covenants or refinancing remove access to funds? | [Preserve Covenant Headroom and Financing Flexibility (FIN.12)](../Management%20DPF%20Suite/CORPORATE-FINANCE-PRINCIPLES-FRAMEWORK.md#fin12---preserve-covenant-headroom-and-financing-flexibility) | The applicable covenant or funding test, remaining headroom and available responses. |
| How much capital should we retain or return to owners? | [Decide How Much Capital to Retain or Return (FIN.21)](../Management%20DPF%20Suite/CORPORATE-FINANCE-PRINCIPLES-FRAMEWORK.md#fin21---decide-how-much-capital-to-retain-or-return) | A recommended amount to retain or return to owners. Compare what the corporation can achieve by keeping the money with what owners receive through the available forms of payout, subject to funding, obligations and authority. If the choice depends on an unresolved use or preference, give that condition. |
| What recovery routes remain when ordinary repayment is inadequate? | [Compare Financial Restructuring and Recovery Routes (FIN.22)](../Management%20DPF%20Suite/CORPORATE-FINANCE-PRINCIPLES-FRAMEWORK.md#fin22---compare-financial-restructuring-and-recovery-routes) | Recoveries by claimant for the alternatives considered. A decision can turn on a participant’s consent, the timing of interim funds or how the recipient weighs competing claims. These conditions can support a recommendation or rule out a proposed route. |

**Part D - Exposure and treasury action**

| Working question | Start with | Result |
| --- | --- | --- |
| How would changes in prices, rates, payments or funding access affect the corporation? | [Identify and Measure Financial Exposures (FIN.13)](../Management%20DPF%20Suite/CORPORATE-FINANCE-PRINCIPLES-FRAMEWORK.md#fin13---identify-and-measure-financial-exposures) | A financial exposure traced to the relevant claims and operations, with its decision-relevant consequences. |
| Should we hedge or transfer this financial exposure? | [Decide Whether and How to Hedge or Transfer Financial Risk (FIN.14)](../Management%20DPF%20Suite/CORPORATE-FINANCE-PRINCIPLES-FRAMEWORK.md#fin14---decide-whether-and-how-to-hedge-or-transfer-financial-risk) | A comparison of protection, cost, residual risk and cash demands. |
| How do we carry out and verify this permitted treasury action? | [Execute Treasury and Liquidity Decisions (FIN.15)](../Management%20DPF%20Suite/CORPORATE-FINANCE-PRINCIPLES-FRAMEWORK.md#fin15---execute-treasury-and-liquidity-decisions) | The verified financial effect of the selected action, or the execution problem still to resolve. |

**Part E - Advice, renewal and continuing practice**

| Working question | Start with | Result |
| --- | --- | --- |
| How do we turn financial analysis into usable advice? | [Prepare a Finance Recommendation and Return It for a Decision (FIN.16)](../Management%20DPF%20Suite/CORPORATE-FINANCE-PRINCIPLES-FRAMEWORK.md#fin16---prepare-a-finance-recommendation-and-return-it-for-a-decision) | Advice that supports the recipient’s choice. Give the recommendation the evidence warrants, including a conditional decision or a reason the proposed action is unavailable. |
| What must be updated after a financial premise changes? | [Refresh Financial Models and Data (FIN.17)](../Management%20DPF%20Suite/CORPORATE-FINANCE-PRINCIPLES-FRAMEWORK.md#fin17---refresh-financial-models-and-data) | The affected model, projection or conclusion updated for its use, or a supported decision to leave it unchanged. |
| Should we retain or change the method used for this financial question? | [Choose Whether and How to Change Corporate-Finance Methods (FIN.18)](../Management%20DPF%20Suite/CORPORATE-FINANCE-PRINCIPLES-FRAMEWORK.md#fin18---choose-whether-and-how-to-change-corporate-finance-methods) | A choice among method variants based on the financial result they can improve and the effort required. |
| How do we reconcile conflicting investment, financing and treasury commitments? | [Reconcile Simultaneous Corporate-Finance Work Across Claims and Horizons (FIN.19)](../Management%20DPF%20Suite/CORPORATE-FINANCE-PRINCIPLES-FRAMEWORK.md#fin19---reconcile-simultaneous-corporate-finance-work-across-claims-and-horizons) | An allocation that the authorized participants can honor by date. Where teams may independently claim the same funds, use agreed limits or a timely common decision. Redesign the arrangement if those means do not suffice. |
| How can useful financial practices continue or harmful routines change? | [Deliberately Continue and Change Corporate-Finance Culture (FIN.20)](../Management%20DPF%20Suite/CORPORATE-FINANCE-PRINCIPLES-FRAMEWORK.md#fin20---deliberately-continue-and-change-corporate-finance-culture) | A continuation or change decision informed by how the practice is learned, selected and retained. |

For questions about costs or operating accounts, use the [management-accounting questions](#engineeringreference116---explain-resource-use-costs-and-operating-accounts). For the parties, rights or contractual flows behind a financial result, use the [financial-modeling questions](#engineeringreference117---model-financial-positions-and-effects).


### Engineering.Reference:1.19 - Coordinate economic plans, exchanges and shared resources

Economic Reasoning and Coordination connects calculation, exchange construction, commitments and institutional change. It uses existing financial and operating results while adding the questions about how participants' plans, choices and constraints affect one another.

| Working question | Start with | Result |
| --- | --- | --- |
| What do the prices or weights in this calculation support? | [Recover the Basis for an Economic Calculation (ECO.1)](../ECONOMIC-REASONING-AND-COORDINATION-PRINCIPLES-FRAMEWORK.md#eco1---recover-the-basis-for-an-economic-calculation) | A grounded comparison or a conditional choice which preserves the missing exchange or resource condition. |
| Should this changed price alter our use of a resource? | [Reconsider Resource Use in Response to Price Signals (ECO.2)](../ECONOMIC-REASONING-AND-COORDINATION-PRINCIPLES-FRAMEWORK.md#eco2---reconsider-resource-use-in-response-to-price-signals) | A feasible adjustment or reason to keep the plan, with the relevant scope and transition costs. |
| Can different plans be joined into a useful exchange? | [Discover an Exchange between Different Plans (ECO.3)](../ECONOMIC-REASONING-AND-COORDINATION-PRINCIPLES-FRAMEWORK.md#eco3---discover-an-exchange-between-different-plans) | A proposed combination of contributions and terms, or the specific incompatibility. |
| How can a venture begin when commitments depend on one another? | [Form Resource Commitments for an Uncertain Venture (ECO.4)](../ECONOMIC-REASONING-AND-COORDINATION-PRINCIPLES-FRAMEWORK.md#eco4---form-resource-commitments-for-an-uncertain-venture) | An attainable first action or joint commitment with available resources and remaining exposure. |
| Which terms make hidden quality or effort matter to the participant? | [Choose Exchange Terms for Private Information and Effort (ECO.5)](../ECONOMIC-REASONING-AND-COORDINATION-PRINCIPLES-FRAMEWORK.md#eco5---choose-exchange-terms-for-private-information-and-effort) | An incentive and participation comparison with usable payment, observation or warranty conditions. |
| How will trading partners adapt after a dedicated investment? | [Arrange Adaptation in a Dependent Trading Relationship (ECO.6)](../ECONOMIC-REASONING-AND-COORDINATION-PRINCIPLES-FRAMEWORK.md#eco6---arrange-adaptation-in-a-dependent-trading-relationship) | A feasible technical, contractual or organizational arrangement for the named dependence and disturbance. |
| How can several users sustain a shared resource? | [Coordinate Use and Renewal of a Shared Resource (ECO.7)](../ECONOMIC-REASONING-AND-COORDINATION-PRINCIPLES-FRAMEWORK.md#eco7---coordinate-use-and-renewal-of-a-shared-resource) | Workable use, upkeep, observation and adaptation rules with their available contributions. |
| Why does a rule fail when moved between close cooperation and wider exchange? | [Join Direct Cooperation with a Wider Economic Order (ECO.8)](../ECONOMIC-REASONING-AND-COORDINATION-PRINCIPLES-FRAMEWORK.md#eco8---join-direct-cooperation-with-a-wider-economic-order) | A correction to the affected interaction, preserving the different conditions of coordination. |
| Should an inherited economic rule be retained or changed, and how? | [Decide Whether and How to Change Economic Rules through Their Working Practices (ECO.9)](../ECONOMIC-REASONING-AND-COORDINATION-PRINCIPLES-FRAMEWORK.md#eco9---decide-whether-and-how-to-change-economic-rules-through-their-working-practices) | A supported change, bounded trial, retained rule or limitation, including the practices and capabilities needed. |
| Will lower resource use per result reduce total use? | [Trace Efficiency Savings through Demand Responses (Rebound Effects) (ECO.10)](../ECONOMIC-REASONING-AND-COORDINATION-PRINCIPLES-FRAMEWORK.md#eco10---trace-efficiency-savings-through-demand-responses-rebound-effects) | A comparison with and without induced responses, or a useful threshold with its scope and limits. |

For a new service, the [connected venture example (ECO — ECO-VENTURE - Turn a useful idea into a feasible service arrangement)](../ECONOMIC-REASONING-AND-COORDINATION-PRINCIPLES-FRAMEWORK.md#eco-venture---turn-a-useful-idea-into-a-feasible-service-arrangement) joins discovering an exchange, recovering its economic grounds, forming commitments and arranging adaptation. If tooling becomes reusable and another supplier is available, the dependence changes; ordinary purchasing can then suffice. A supplier's separately performed work is linked by an agreement, while interpreting that agreement can be a constituent operation in the buyer's venture work.


### Engineering.Reference:1.20 - Model dependence, spread and protective action

Use Defense and Transmission Modeling when a practice or variant keeps spreading, changes the conditions of its own continuation, or provokes a response whose consequences are unclear. Begin with the affected work and participants. A biological analogy does not establish the mechanism of an engineering or cultural case.

| Working question | Open | Result |
| --- | --- | --- |
| Does continued use help the work, and what would be lost if the support disappeared? | [Distinguish Dependence, Cooperation and Parasitic Use (DTM.1)](../DEFENSE-AND-TRANSMISSION-MODELING-DPF.md#dtm1---distinguish-dependence-cooperation-and-parasitic-use) | A comparison of continuation, dependence and consequences for the named participants, with unresolved effects retained. |
| Why does a practice spread, stall or return after suppression? | [DTM.2](../DEFENSE-AND-TRANSMISSION-MODELING-DPF.md#dtm2---build-a-transmission-law-from-exposure-and-uptake), [DTM.3](../DEFENSE-AND-TRANSMISSION-MODELING-DPF.md#dtm3---couple-change-within-carriers-to-spread-between-them) and [DTM.4](../DEFENSE-AND-TRANSMISSION-MODELING-DPF.md#dtm4---find-conditions-for-variant-invasion-persistence-and-return) | A model relating exposure, uptake and reconstruction to conditions for continuation or return. For an observed return of a practice, use evidence about the participants and period to distinguish the plausible explanations. Participants may, for instance, have retained the practice throughout a temporary interruption. |
| Does a changing aggregate reflect selection, interaction or diversion of a shared mechanism? | [DTM.5](../DEFENSE-AND-TRANSMISSION-MODELING-DPF.md#dtm5---separate-selection-within-and-among-collectives), [DTM.6](../DEFENSE-AND-TRANSMISSION-MODELING-DPF.md#dtm6---model-competition-and-facilitation-between-variants) or [DTM.7](../DEFENSE-AND-TRANSMISSION-MODELING-DPF.md#dtm7---locate-diversion-of-a-shared-control-or-cooperation-mechanism) | The applicable decomposition or causal construction; a statistical contribution is kept separate from its explanation. |
| Which protective action changes the needed result, including harm or lost capability caused by the response? | [DTM.8](../DEFENSE-AND-TRANSMISSION-MODELING-DPF.md#dtm8---compare-protective-actions-against-continuing-or-spreading-activity-by-target-and-remaining-effects) and [DTM.9](../DEFENSE-AND-TRANSMISSION-MODELING-DPF.md#dtm9---model-damage-and-feedback-from-protective-responses-to-continuing-or-spreading-activity) | A comparison of action targets and response feedback, preserving residual activity, capacity, memory and effects on other participants. |

Use the [connected DTM entries (DTM — Defense and Transmission Modeling DPF Readme)](../DEFENSE-AND-TRANSMISSION-MODELING-DPF.md#defense-and-transmission-modeling-dpf-readme) when several of these results are needed together. The [review-capacity example](#engineeringreference15---can-protective-review-work-with-the-capacity-we-have) shows why a modeled protective effect still needs an operating contribution.


### Engineering.Reference:1.21 - Continue and change a shared practice

A working method may become easier to copy while the ability to explain, alter or teach it becomes harder to obtain. Or a capable group may reasonably decline a proposed change. Begin with the work and the contribution that could make a difference.

**Start from the contribution the next work needs.** Restoring access to a known method can finish that order. When the aim includes developing capability or keeping a method available elsewhere, compare the learning and support arrangements, trace their use under the promised conditions and decide what further work is worth sustaining.

[FPF C.36.RP](../../FPF-Spec.md#c36rp---sustain-and-renew-shared-ways-of-working) locates the unavailable contribution and compares learning, help, tools and changed arrangements. [HCD.13](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd13--test-human-capability-retention-and-dependence-on-tools-or-other-support) distinguishes human retention from support dependence when that question matters. [DTM.2](../DEFENSE-AND-TRANSMISSION-MODELING-DPF.md#dtm2---build-a-transmission-law-from-exposure-and-uptake) and [DTM.3](../DEFENSE-AND-TRANSMISSION-MODELING-DPF.md#dtm3---couple-change-within-carriers-to-spread-between-them) connect what another participant obtains with subsequent transmission; reconstruction can produce a useful variant.

Use [FPF A.3.1.MI](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a31mi---introduce-a-method-into-practice-and-decide-what-to-keep-or-change) to separate a changed method from a changed way of introducing it, and [ECO.7](../ECONOMIC-REASONING-AND-COORDINATION-PRINCIPLES-FRAMEWORK.md#eco7---coordinate-use-and-renewal-of-a-shared-resource) when different participants must sustain a constrained support contribution. Return changed results to the method, learning, support or selection decision they affect. A supported decision to keep the current practice is a complete result.

The [shared-method example](#engineeringreference17---how-can-we-share-a-method-without-losing-the-means-to-develop-it) follows these dependencies.



### Engineering.Reference:1.22 - Build a useful cultural or community contribution

Start with the change needed and whom it would serve. A discussion group, a useful resource, learning and a dependable service can call for different contributions. The [CB — Community Management Readme](../Management%20DPF%20Suite/COMMUNITY-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#community-management-readme) offers three practical entries; its [CB — Community Management Principles Framework Architectural Reference](../Management%20DPF%20Suite/COMMUNITY-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#community-management-principles-framework-architectural-reference) explains how to connect the methods. People may also develop and use a practice independently.

| Your question | Open | What you can obtain |
| --- | --- | --- |
| Would a community help, or would a resource, learning or a dependable service serve people better? | [Choose a Useful Cultural or Community Contribution (CB.1)](../Management%20DPF%20Suite/COMMUNITY-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#cb1---choose-a-useful-cultural-or-community-contribution) | An understandable proposal for who could benefit, what each participant would contribute and which first action could test it; an adequate existing route may be sufficient. |
| How can one request lead to useful help? | [Arrange the First Useful Exchanges (CB.2)](../Management%20DPF%20Suite/COMMUNITY-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#cb2---arrange-the-first-useful-exchanges) | The useful result owed in this exchange, or the specific help still missing. If continued participation is sought, establish a feasible way to obtain it. |
| How can someone join, change their involvement or leave? | [Make Entry and Changes of Participation Workable (CB.3)](../Management%20DPF%20Suite/COMMUNITY-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#cb3---make-entry-and-changes-of-participation-workable) | An understandable next action with access to a response or help, and a workable way to reduce or decline involvement. |
| Which space and shared activity fit the purpose? | [Design a Space and Shared Activity for Its Purpose (CB.4)](../Management%20DPF%20Suite/COMMUNITY-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#cb4---design-a-space-and-shared-activity-for-its-purpose) | A feasible activity whose result or unresolved question reaches its next use. |
| How can participants provide a contribution that someone can use? | [Obtain and Return Useful Contributions from Participants (CB.5)](../Management%20DPF%20Suite/COMMUNITY-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#cb5---obtain-and-return-useful-contributions-from-participants) | An agreed contribution, receiving use or limitation, and a return to the contributor. |
| How should we recognise a contribution? | [Recognise a Contribution and Choose a Meaningful Response (CB.6)](../Management%20DPF%20Suite/COMMUNITY-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#cb6---recognise-a-contribution-and-choose-a-meaningful-response) | A truthful response the contributor can accept, with any offered benefit obtainable. |
| How can organising work continue beyond one person, or attention be shared during an activity? | [Prepare and Sustain Distributed Organising (CB.7)](../Management%20DPF%20Suite/COMMUNITY-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#cb7---prepare-and-sustain-distributed-organising) | A willing, prepared person or temporary participant group with the time, support and mandate for its next contribution; a feasible successor or a reduced promise when continuity matters. |
| How should participation rules work when an incident or disagreement occurs? | [Make Participation Rules Usable and Resolve Incidents (CB.8)](../Management%20DPF%20Suite/COMMUNITY-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#cb8---make-participation-rules-usable-and-resolve-incidents) | An applicable expectation, an authorised next action and a reachable correction or review route. |
| Who can provide the work and resources, and on what terms? | [Provide for Community Work and Agree Its Terms (CB.9)](../Management%20DPF%20Suite/COMMUNITY-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#cb9---provide-for-community-work-and-agree-its-terms) | An offer deliverable for a stated period, with actual contributions and a response to lost support; reducing or ending the promise may be appropriate. |
| What value did participation or cultural work produce? | [Understand the Value of Participation and Cultural Work (CB.10)](../Management%20DPF%20Suite/COMMUNITY-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#cb10---understand-the-value-of-participation-and-cultural-work) | An account of what happened, what the evidence supports, what remains uncertain and what to continue or change. |
| Should the arrangement continue, change hands, split, pause or end? | [Continue, Change, Transfer or End a Community Arrangement (CB.11)](../Management%20DPF%20Suite/COMMUNITY-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#cb11---continue-change-transfer-or-end-a-community-arrangement) | An agreed continuation or ending with receiving work, provision and settlement of remaining commitments. |
| How can someone carry out a useful repeated action of participation? | [Support a Useful Repeated Action of Participation (CB.12)](../Management%20DPF%20Suite/COMMUNITY-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#cb12---support-a-useful-repeated-action-of-participation) | A feasible arrangement for one wanted action and a way to examine later opportunities, obstacles or a reason to discontinue it. |
| Who may make a shared decision, and how can it be challenged? | [Establish a Workable Mandate for Shared Decisions (CB.13)](../Management%20DPF%20Suite/COMMUNITY-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#cb13---establish-a-workable-mandate-for-shared-decisions) | An effective mandate with understood limits and a challenge route, or the unresolved authority or agreement question. |
| How can a recurring practice difficulty lead to reusable help? | [Develop and Maintain a Shared Repertoire of Practice (CB.14)](../Management%20DPF%20Suite/COMMUNITY-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#cb14---develop-and-maintain-a-shared-repertoire-of-practice) | A selected repertoire contribution, a willing and equipped provider and an intended receiving use. |
| How can participants from different practices contribute to one useful result? | [Connect Practices through a Useful Joint Contribution (CB.15)](../Management%20DPF%20Suite/COMMUNITY-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#cb15---connect-practices-through-a-useful-joint-contribution) | An agreed joint question, each side's contribution, permitted material and access, and a worthwhile return. |
| How can a shared position enter someone else's decision? | [Form and Carry a Collective Voice into a Decision (CB.16)](../Management%20DPF%20Suite/COMMUNITY-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#cb16---form-and-carry-a-collective-voice-into-a-decision) | The receiving decision, relevant positions and uncertainties, and who may present each position on whose behalf. |

The [common applications (CB — Applications)](../Management%20DPF%20Suite/COMMUNITY-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#applications) connect these methods for professional repairers, a voluntary garden, independent carriers of a practice and a customer community, with the specialist contributions each case needs.


### Engineering.Reference:1.23 - Make corporate decisions and sustain governing contributions

Use corporate governance to establish relevant rights and powers, arrange governing contributions and perform corporate acts. Financial attractiveness, a recommendation and corporate authority answer different questions. The [connected interested-party example (CGOV — CGOV-CONFLICTED-MATTER - Bring an interested-party transaction to a corporate decision)](../Management%20DPF%20Suite/CORPORATE-GOVERNANCE-PRINCIPLES-FRAMEWORK.md#cgov-conflicted-matter---bring-an-interested-party-transaction-to-a-corporate-decision) follows advice, disclosure and eligible participation into a decision; start with the available contributions that are sufficient.

| Your question | Open | What you can obtain |
| --- | --- | --- |
| Which corporation, proposed act and rules matter here? | [Frame the Corporate Matter and Its Governing Rules (CGOV.1)](../Management%20DPF%20Suite/CORPORATE-GOVERNANCE-PRINCIPLES-FRAMEWORK.md#cgov1---frame-the-corporate-matter-and-its-governing-rules) | A bounded corporate matter and the provisions that change its answer. |
| Does an ownership percentage establish votes or control? | [Distinguish Shareholding, Voting Power, and Control (CGOV.2)](../Management%20DPF%20Suite/CORPORATE-GOVERNANCE-PRINCIPLES-FRAMEWORK.md#cgov2---distinguish-shareholding-voting-power-and-control) | The relevant holding, economic right, voting entitlement or control relation, with the appropriate calculation. |
| Who can appoint, remove, approve or sign? | [Establish Authority for Corporate Appointments, Removals, and Decisions (CGOV.3)](../Management%20DPF%20Suite/CORPORATE-GOVERNANCE-PRINCIPLES-FRAMEWORK.md#cgov3---establish-authority-for-corporate-appointments-removals-and-decisions) | The applicable power and its conditions. A sufficient existing delegation can answer the question. |
| What contribution should the board and executives each provide? | [Design Board and Executive Contributions (CGOV.4)](../Management%20DPF%20Suite/CORPORATE-GOVERNANCE-PRINCIPLES-FRAMEWORK.md#cgov4---design-board-and-executive-contributions) | A design for the needed work and its result exchanges under the corporate powers. |
| Do we need a committee, and can its findings be used? | [Choose an Arrangement for Independent Corporate Oversight, with or without a Committee (CGOV.5)](../Management%20DPF%20Suite/CORPORATE-GOVERNANCE-PRINCIPLES-FRAMEWORK.md#cgov5---choose-an-arrangement-for-independent-corporate-oversight-with-or-without-a-committee) | Whether the applicable rules require a committee, whether the existing oversight meets the substantive need and what its findings support. If a different arrangement is required, specify its remit, participants, support and receiving use. |
| Does a director's or owner's interest affect this matter? | [Expose Conflicts and Related-Party Interests (CGOV.6)](../Management%20DPF%20Suite/CORPORATE-GOVERNANCE-PRINCIPLES-FRAMEWORK.md#cgov6---expose-conflicts-and-related-party-interests) | The relevant interest, conflict conditions and required safeguards. |
| What independent review or participation arrangement is needed? | [Arrange Independent Review and a Disinterested Corporate Decision (CGOV.7)](../Management%20DPF%20Suite/CORPORATE-GOVERNANCE-PRINCIPLES-FRAMEWORK.md#cgov7---arrange-independent-review-and-a-disinterested-corporate-decision) | The independent contribution required and who is eligible to decide. A commission to obtain that review also requires its findings. |
| What information is owed, to whom and when? | [Provide Corporate Information under Applicable Rights and Duties (CGOV.8)](../Management%20DPF%20Suite/CORPORATE-GOVERNANCE-PRINCIPLES-FRAMEWORK.md#cgov8---provide-corporate-information-under-applicable-rights-and-duties) | The content owed, the entitled recipient and the due time under the applicable rule. For performance of that duty, establish the event the rule requires, such as filing, making specified material accessible, or delivery to the entitled recipients. |
| Will the proposed control actually operate in the work? | [Establish and Operate Internal Control (CGOV.9)](../Management%20DPF%20Suite/CORPORATE-GOVERNANCE-PRINCIPLES-FRAMEWORK.md#cgov9---establish-and-operate-internal-control) | Whether the control can protect the specified work in time, what makes it available for use, or what past operation and outcomes establish. Use the conclusion the evidence supports. |
| What can this audit or assurance conclusion support? | [Obtain and Use a Scoped Audit or Assurance Conclusion for Corporate Governance (CGOV.10)](../Management%20DPF%20Suite/CORPORATE-GOVERNANCE-PRINCIPLES-FRAMEWORK.md#cgov10---obtain-and-use-a-scoped-audit-or-assurance-conclusion-for-corporate-governance) | What the engagement establishes for its subject, period and criteria, and what that finding warrants for the current decision under the applicable rule. |
| Has the corporate decision been made, or only described? | [Make and Record a Corporate Decision (CGOV.11)](../Management%20DPF%20Suite/CORPORATE-GOVERNANCE-PRINCIPLES-FRAMEWORK.md#cgov11---make-and-record-a-corporate-decision) | Whether the authorized act occurred under the applicable procedure, or what remains unknown. A record can document an earlier act or constitute the act where the rules provide for it. |
| How can a minority holder protect or exercise a right? | [Protect Corporate Minority Holders' Rights and Enable Contest or Exit (CGOV.12)](../Management%20DPF%20Suite/CORPORATE-GOVERNANCE-PRINCIPLES-FRAMEWORK.md#cgov12---protect-corporate-minority-holders-rights-and-enable-contest-or-exit) | Whether the holder has a protection or exit route under the applicable terms and time limits. To exercise the right for the holder, perform the authorized act and establish that it met the applicable conditions. |
| What response should follow a performance exception? | [Monitor Corporate Performance and Require an Account (CGOV.13)](../Management%20DPF%20Suite/CORPORATE-GOVERNANCE-PRINCIPLES-FRAMEWORK.md#cgov13---monitor-corporate-performance-and-require-an-account) | A response supported by the actual undertaking, the known discrepancy and the authority to act. Follow what happens when the commission also includes oversight of the correction. |
| Should a governing instrument or arrangement change, and how? | [Decide Whether and How to Change Corporate Governing Instruments and Arrangements (CGOV.14)](../Management%20DPF%20Suite/CORPORATE-GOVERNANCE-PRINCIPLES-FRAMEWORK.md#cgov14---decide-whether-and-how-to-change-corporate-governing-instruments-and-arrangements) | A recommendation to retain, repair or revise an arrangement, a developed amendment, or a change brought into effect by the required acts, according to the commission. |
| Should we reuse, adapt or replace a way of doing governance work? | [Decide Whether and How to Change Corporate-Governance Methods (CGOV.15)](../Management%20DPF%20Suite/CORPORATE-GOVERNANCE-PRINCIPLES-FRAMEWORK.md#cgov15---decide-whether-and-how-to-change-corporate-governance-methods) | A compared method choice, retained or changed within the available powers, directed at the working difficulty. |
| Why does a correct local action fail to constitute the larger work? | [Reconcile Constituent and Encompassing Corporate Governance Work (CGOV.16)](../Management%20DPF%20Suite/CORPORATE-GOVERNANCE-PRINCIPLES-FRAMEWORK.md#cgov16---reconcile-constituent-and-encompassing-corporate-governance-work) | How the larger work is performed through its constituent actions, and a correction to an action, its conditions or the explanation of that connection. |
| How can useful governance methods remain obtainable across succession? | [Deliberately Continue and Change Corporate-Governance Culture (CGOV.17)](../Management%20DPF%20Suite/CORPORATE-GOVERNANCE-PRINCIPLES-FRAMEWORK.md#cgov17---deliberately-continue-and-change-corporate-governance-culture) | The learning, access, assistance or practice change needed for receiving work, with actual use and retention distinguished. |

A financial recommendation can inform the authorized participants' judgement; its valuation does not confer the power to commit the corporation. Use CGOV.3 when that power is unresolved and CGOV.11 when the assignment includes making the act. An adequate existing delegation can permit ordinary action without another board decision. Keep the recommendation's material assumptions in the receiving decision.

Putting a corporate decision into effect may still require resources and support. Use [OPS.11](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops11---coordinate-interacting-operating-structures) for unresolved dependencies among operating contributions. Use [ADM.9](../Management%20DPF%20Suite/ORGANIZATION-ADMINISTRATION-PRINCIPLES-FRAMEWORK.md#adm9---provide-a-usable-administrative-result) when a required administrative condition, such as permitted access, is not yet usable. Allocating cases within existing responsibilities and powers remains an operating question. A change to organizational responsibilities or decision rights calls for the appropriate organizational change; neither additional participants nor a new case alone implies that change.


### Engineering.Reference:1.24 - Fulfil an administrative request and improve its handling

| Your question | Start with | First useful result |
| --- | --- | --- |
| What work should this request enable? | [Frame the Administrative Condition Needed for the Work (ADM.1)](../Management%20DPF%20Suite/ORGANIZATION-ADMINISTRATION-PRINCIPLES-FRAMEWORK.md#adm1---frame-the-administrative-condition-needed-for-the-work) | The administrative condition to provide, its recipient and its provider, distinguished from the work it enables. |
| Who participates, receives, owes or decides? | [Establish the Relevant Participants and Relations for an Administrative Action (ADM.2)](../Management%20DPF%20Suite/ORGANIZATION-ADMINISTRATION-PRINCIPLES-FRAMEWORK.md#adm2---establish-the-relevant-participants-and-relations-for-an-administrative-action) | The relevant participants and their relations, or the institutional fact still needed to identify them. |
| Did the condition hold at the requested time? What, if anything, changed? | [Determine What Changed in Administrative Relations and When It Takes Effect (ADM.3)](../Management%20DPF%20Suite/ORGANIZATION-ADMINISTRATION-PRINCIPLES-FRAMEWORK.md#adm3---determine-what-changed-in-administrative-relations-and-when-it-takes-effect) | The condition at the requested time or the rule or fact still missing. Use the governing rule to distinguish an effective change from a record or correction when that matters to the answer. |
| Do these participant accounts concern the same thing? | [Reconcile Participant-Relative Administrative Accounts (ADM.4)](../Management%20DPF%20Suite/ORGANIZATION-ADMINISTRATION-PRINCIPLES-FRAMEWORK.md#adm4---reconcile-participant-relative-administrative-accounts) | A correspondence that preserves each participant's meaning, or an identified disagreement about the object or claim. |
| What instruction should staff use across recurring requests of this kind? | [Design Reusable Instructions for Administrative Requests (ADM.5)](../Management%20DPF%20Suite/ORGANIZATION-ADMINISTRATION-PRINCIPLES-FRAMEWORK.md#adm5---design-reusable-instructions-for-administrative-requests) | A reusable instruction covering provision, correction, refusal and exceptions. For one request already covered by an instruction, apply the rule in force for that case. |
| How can this exceptional or blocked case continue? | [Resolve an Administrative Exception (ADM.6)](../Management%20DPF%20Suite/ORGANIZATION-ADMINISTRATION-PRINCIPLES-FRAMEWORK.md#adm6---resolve-an-administrative-exception) | A supported continuation or a reasoned refusal or other disposition, with any available correction or challenge route. For an unresolved case, identify the missing contribution and who can supply it, or the responsibility that remains unknown. |
| What must be established for this decision? | [Check the Claim Needed for This Administrative Decision (ADM.7)](../Management%20DPF%20Suite/ORGANIZATION-ADMINISTRATION-PRINCIPLES-FRAMEWORK.md#adm7---check-the-claim-needed-for-this-administrative-decision) | An answer supported by evidence, or the evidence or qualified check needed to answer that question. |
| Does this action have the required permission? | [Establish and Exercise the Required Permission for an Administrative Action (ADM.8)](../Management%20DPF%20Suite/ORGANIZATION-ADMINISTRATION-PRINCIPLES-FRAMEWORK.md#adm8---establish-and-exercise-the-required-permission-for-an-administrative-action) | The permission and conditions that apply, an established absence of permission, or the unresolved question about authority. |
| Has the recipient obtained the promised condition, or what provision is still due? | [Provide a Usable Administrative Result (ADM.9)](../Management%20DPF%20Suite/ORGANIZATION-ADMINISTRATION-PRINCIPLES-FRAMEWORK.md#adm9---provide-a-usable-administrative-result) | The usable condition, or what has been supplied and what is missing or uncertain. For further provision or recovery, identify the next warranted action and who can perform it, or the capability still missing. |
| Do the obligation, performance and records agree? | [Reconcile Administrative Obligations, Performance and Records (ADM.10)](../Management%20DPF%20Suite/ORGANIZATION-ADMINISTRATION-PRINCIPLES-FRAMEWORK.md#adm10---reconcile-administrative-obligations-performance-and-records) | What was owed, fulfilled and recorded, including any remaining discrepancy and the correction or inquiry it warrants. |
| Can the providers supply the required administrative result together? | [Join Providers Around the Administrative Result (ADM.11)](../Management%20DPF%20Suite/ORGANIZATION-ADMINISTRATION-PRINCIPLES-FRAMEWORK.md#adm11---join-providers-around-the-administrative-result) | Whether the providers can produce the required result together under their terms, including shared people, overlapping windows, priorities and the time each receiver can use its input. Direct evidence of the completed result can settle a question about that delivery. |
| Will these records support the uses that matter? | [Keep Administrative Records Fit for Their Uses (ADM.13)](../Management%20DPF%20Suite/ORGANIZATION-ADMINISTRATION-PRINCIPLES-FRAMEWORK.md#adm13---keep-administrative-records-fit-for-their-uses) | Records the intended reader can retrieve and interpret under the applicable access, correction and retention conditions, or the source, capability or authorized decision still missing. |
| What purpose does this control serve, and who may decide about it? | [Connect an Administrative Control to Its Purpose and Competent Decision (ADM.14)](../Management%20DPF%20Suite/ORGANIZATION-ADMINISTRATION-PRINCIPLES-FRAMEWORK.md#adm14---connect-an-administrative-control-to-its-purpose-and-competent-decision) | The protected interest and applicable rule, the claim the control checks and who may decide about it. Identify an applicable response or the connection that remains unsupported. |
| What did the arrangement achieve, and at whose burden? | [Judge Administrative Consequences (ADM.15)](../Management%20DPF%20Suite/ORGANIZATION-ADMINISTRATION-PRINCIPLES-FRAMEWORK.md#adm15---judge-administrative-consequences) | A supported account of the requested consequences and their limits, such as usable provision, elapsed time, exclusions or effort shifted to others. |
| What would retaining or changing the arrangement mean for open cases? | [Decide Whether and How to Change an Administrative Arrangement Without Losing Open Cases (ADM.16)](../Management%20DPF%20Suite/ORGANIZATION-ADMINISTRATION-PRINCIPLES-FRAMEWORK.md#adm16---decide-whether-and-how-to-change-an-administrative-arrangement-without-losing-open-cases) | An assessment of the applicable case terms, consequences or remaining uncertainty. For a requested choice, a decision to retain the arrangement or a change proposal for the responsible decision maker. For an authorized transition, identify the affected case conditions and distinguish what has been carried out from what remains. |

Start with ADM for the permission, organizational condition or provision that enables someone's work. [Operations Management (OPS)](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md) helps with queues, capacity and competing work. For example, an administrator can establish a person's access while the operation still needs to schedule the work that access permits.

When participant accounts cannot be reconciled because their meanings or object boundaries differ, [SIE.4 through SIE.6](SEMANTIC-INTEGRATION-ENGINEERING-PRINCIPLES-FRAMEWORK.md#sie4---judge-cross-source-correspondences-and-their-permitted-uses) supply the needed semantic work. ADM.4 and ADM.10 apply the resulting distinctions to administrative provision and obligations. A disputed assignment can require [Organization Change Engineering (OCE)](../Management%20DPF%20Suite/ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md).

Use [FPF C.38](../../FPF-Spec.md#c38---construct-comparable-ways-to-obtain-one-result) to compare complete ways to obtain an administrative result. ADM.2, ADM.3, ADM.11 and ADM.14 supply the relevant institutional conditions. When the project has to choose how to obtain the supporting platform or an engineering contribution to it, use [SYSE.24](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse24---choose-how-the-project-will-obtain-a-needed-engineering-result). Use SYSE.26 to design the user/provider interaction, SYSE.28 to place a control where it can check or enforce the relevant rule, and SYSE.29 for technical migration or retirement. Use ADM.16 to assess the implications for open cases, take a change proposal to the responsible decision maker or carry out an authorized transition. Use [FPF C.39.MF](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c39mf---choose-and-reopen-a-method-development-focus) and [FPF A.3.1.MV](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a31mv---construct-and-maintain-a-method-variant) when the reusable method or its variants need development.


### Engineering.Reference:1.25 - Maintain equipment and manage maintenance

An alarm, delayed repair or fleet result can lead to different questions. Open the Method for the result you need now, using evidence that is already adequate for it. The [practical maintenance entries (MNT — Practical entries)](MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#practical-entries) offer direct starts; the [full pattern index (MNT — Table of Contents)](MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#table-of-contents) remains available when none fits.

| Your question | Open | What you can obtain |
| --- | --- | --- |
| Which equipment and use does the maintenance decision cover, in one installation or across a class? | [Identify the Maintained System, Use, and Permission Boundary (MNT.1)](MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt1---identify-the-maintained-system-use-and-permission-boundary) | The equipment, use and conditions that can change the decision. An instance can be identified from its records. A policy for a class can specify which configurations it covers and how to recognize them. |
| Should we keep the current maintenance policy or choose another task? | [Select and Reopen the Maintenance Policy (MNT.2)](MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt2---select-and-reopen-the-maintenance-policy) | An applicable retain or change decision for the failure and use. Keeping a policy requires an adequate basis, not merely an unproved alternative. |
| What can this failure history tell us? | [Establish Degradation and Failure Evidence for Maintenance (MNT.3)](MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt3---establish-degradation-and-failure-evidence-for-maintenance) | A qualified failure account that distinguishes events, exposure, mechanism and cause and states which conclusions the evidence supports. |
| Does this alarm or trend show a changed condition under the actual load and speed? | [Monitor and Interpret System Condition for Maintenance (MNT.4)](MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt4---monitor-and-interpret-system-condition-for-maintenance) | A condition interpretation with its measurement and comparison limits. It need not predict remaining life or select a repair. |
| Are the spare, tools, competence and support suitable and available for the selected task? | [Prepare Maintenance Service Capability, Spares, Tools, and Authority (MNT.5)](MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt5---prepare-maintenance-service-capability-spares-tools-and-authority) | Task-specific readiness or the missing contribution. Missing spare applicability can prevent replacement without defeating a sufficient recommendation. |
| What maintenance response can we recommend now? | [Diagnose Condition and Choose a Maintenance Response (MNT.6)](MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt6---diagnose-condition-and-choose-a-maintenance-response) | A supported recommendation or selected intervention from the plausible responses. Finish sufficient advice; investigate or perform physical work only when that further result is needed. |
| Will the whole intervention fit the operating commitment? | [Coordinate Maintenance Intervention and Continuing Operation (MNT.7)](MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt7---coordinate-maintenance-intervention-and-continuing-operation) | A qualified comparison of the complete outage with the supplied capacity and service conditions, including testing, restoration, hand-back and contingency. |
| What makes it possible to begin this protected intervention? | [Isolate, Make Safe, and Authorize the Maintenance Intervention (MNT.8)](MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt8---isolate-make-safe-and-authorize-the-maintenance-intervention) | The actual isolation, protection and bounded permission for the selected act, or its unmet condition. Check what the work order does under the applicable procedure. An authorized issuer may grant the permission in that document. Establish the physical protection from qualified evidence for the present configuration and time, including any such evidence the order itself contains. |
| What intervention actually took place, and what state did it leave? | [Perform and Record the Maintenance Intervention (MNT.9)](MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt9---perform-and-record-the-maintenance-intervention) | Performed-work and actual-configuration evidence, including consequential deviations and interruptions; a plan is not that evidence. |
| Has the required functioning been restored? | [Verify Restored Functioning after Maintenance (MNT.10)](MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt10---verify-restored-functioning-after-maintenance) | A functioning result for the actual configuration, representative use and qualified acceptance basis; broader duty and resumed-use permission remain separate. |
| Who can resume which use of the returned equipment? | [Hand Back and Authorize Resumed Use after Maintenance, with Certification Where Required (MNT.11)](MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt11---hand-back-and-authorize-resumed-use-after-maintenance-with-certification-where-required) | A reconciled returned state, control transfer and applicable resumed-use decision. A successful test does not automatically supply the authority. |
| Which history applies to this installed component and configuration? | [Maintain Maintenance Information and Configuration Continuity (MNT.12)](MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt12---maintain-maintenance-information-and-configuration-continuity) | Maintenance-event and configuration continuity for the receiving question, including contradictions that change what can be inferred. |
| Do fleet results justify changing or retaining the programme? | [Coordinate the Maintenance Programme and Fleet Learning (MNT.13)](MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt13---coordinate-the-maintenance-programme-and-fleet-learning) | An exposure- and event-qualified comparison and supported programme decision. Raw counts alone establish neither a fair rate comparison nor a causal policy advantage. |
| Should we retain, revise or replace this maintenance Method or tool? | [Compare Maintenance Methods for Retention or Change (MNT.14)](MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt14---compare-maintenance-methods-for-retention-or-change) | A same-result comparison and supported retain, revise, replace, branch or stop decision. A new trial is conditional on an attainable, decision-changing answer worth its whole burden. |
| Why can two individually feasible jobs not be carried out together? | [Reconcile Simultaneous Maintenance, Operation, and Support Work (MNT.15)](MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt15---reconcile-simultaneous-maintenance-operation-and-support-work) | A whole-combination account of shared specialists, capacity, fallback and protection, with a feasible allocation or timing change, or the commitment the proposed arrangement cannot meet. |
| Is the revised maintenance practice actually being continued or changed? | [Deliberately Continue and Change Maintenance Culture (MNT.16)](MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt16---deliberately-continue-and-change-maintenance-culture) | An account distinguishing access, transmission, actual enactment and effects, with a supported continuation or change decision; a new manual is not proof of changed practice. |

A maintenance question can concern one pump or a fleet: it seeks a maintenance policy, intervention or programme result that preserves or restores required functioning. Choosing continued use, renewal, replacement, repurposing or withdrawal by value, costs, risks and service effects is a distinct asset-management question even for one pump. For that comparison, open [Engineering Asset Management (EAM — EAM-ASSET - Compare continued use and change for one asset)](../Management%20DPF%20Suite/ENGINEERING-ASSET-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#eam-asset---compare-continued-use-and-change-for-one-asset), starting with EAM.8 and the applicable asset and service basis. A verb such as “replace”, a long horizon or a large asset count does not settle which result is needed.

Stop when the requested result is adequate. Selected equipment work still needs its applicable procedures, competent means, protection and authority. The MNT cases are constructed teaching examples, not field validation, equipment instructions or permission.


### Engineering.Reference:1.26 - Choose how to use and change engineered assets

The [Engineering Asset Management DPF (EAM — Table of Contents)](../Management%20DPF%20Suite/ENGINEERING-ASSET-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#table-of-contents) helps compare value, service, costs and risks over the lives of engineered assets. The question can concern one pump, an interacting asset system or a portfolio. Its sixteen patterns support the questions below; enter with the result you need and the inputs already available.

Four practical entries show connected use:

- [EAM — EAM-ASSET - Compare continued use and change for one asset](../Management%20DPF%20Suite/ENGINEERING-ASSET-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#eam-asset---compare-continued-use-and-change-for-one-asset): use EAM.8 for the alternatives and EAM.1 when the question or boundary needs clarification. A supported recommendation can complete an advice request; EAM.12 supplies the separate asset-decision work.
- [EAM — EAM-COMBINATION - Choose asset work under shared constraints](../Management%20DPF%20Suite/ENGINEERING-ASSET-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#eam-combination---choose-asset-work-under-shared-constraints): use EAM.10 with EAM.9 for conflicts and EAM.11 for timing. Obtain a feasible programme recommendation or identify the condition requiring another option or decision.
- [EAM — EAM-CHANGE - Reconsider a decision after a changed condition](../Management%20DPF%20Suite/ENGINEERING-ASSET-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#eam-change---reconsider-a-decision-after-a-changed-condition): use EAM.13 and return to the affected information, demand, condition or capability assessment. Retain an adequate plan; investigate further when the attainable answer can usefully change it.
- [EAM — EAM-PRACTICE - Improve how asset decisions are made](../Management%20DPF%20Suite/ENGINEERING-ASSET-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#eam-practice---improve-how-asset-decisions-are-made): use EAM.14 for organizational provision, EAM.15 for reusable methods and EAM.16 for the practice its participants continue or change. Identify which contribution explains the recurring difficulty before selecting a change.

In the CityWater worked case, replacing pump D is preferable in the single-asset comparison, while the programme under a shared capital limit continues D and modifies C. The two recommendations answer different questions with different constraints. For a condition or maintained-functioning result used in such a comparison, return to the [maintenance methods](#engineeringreference125---maintain-equipment-and-manage-maintenance).

| Your question | Open | What you can obtain |
| --- | --- | --- |
| Which options should we compare for this asset or portfolio, for what service and period? | [Frame the Engineered Assets and Required Outcomes (EAM.1)](../Management%20DPF%20Suite/ENGINEERING-ASSET-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#eam1---frame-the-engineered-assets-and-required-outcomes) | The service, assets, horizon and choices relevant to the recipient, including a prescribed design when the question is whether that design will serve. |
| What required contribution must the assets support? | [Relate Assets to Strategy, Services, and Required Capability (EAM.2)](../Management%20DPF%20Suite/ENGINEERING-ASSET-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#eam2---relate-assets-to-strategy-services-and-required-capability) | Relate proposed asset work to an actual service outcome and its authority. |
| Which information applies to this asset and comparison? | [Establish the Asset Information and Configuration Basis (EAM.3)](../Management%20DPF%20Suite/ENGINEERING-ASSET-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#eam3---establish-the-asset-information-and-configuration-basis) | Resolve the answer-changing mismatch with a sufficient information basis. |
| What service will be needed under the conditions that matter? | [Assess Demand and Service Need for Asset Decisions (EAM.4)](../Management%20DPF%20Suite/ENGINEERING-ASSET-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#eam4---assess-demand-and-service-need-for-asset-decisions) | Separate demand evidence and forecasts from the mandated service. |
| What do observed condition and delivered performance support? | [Assess Asset Condition and Performance (EAM.5)](../Management%20DPF%20Suite/ENGINEERING-ASSET-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#eam5---assess-asset-condition-and-performance) | Return a qualified account for the asset decision. |
| Can the assets support service during normal use and disturbance? | [Assess Asset Capacity, Resilience, and Interdependence (EAM.6)](../Management%20DPF%20Suite/ENGINEERING-ASSET-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#eam6---assess-asset-capacity-resilience-and-interdependence) | Compare required service with qualified available capability and fallback. |
| Which acquisition or change can provide the needed contribution? | [Generate Ways to Supply an Asset-Dependent Service (EAM.7)](../Management%20DPF%20Suite/ENGINEERING-ASSET-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#eam7---generate-ways-to-supply-an-asset-dependent-service) | A way to supply the service with its qualifications and continuing costs, or a comparison of options when the decision requires it. |
| Which continued-use or change option is worth considering? | [Generate Maintenance, Renewal, and Retirement Alternatives (EAM.8)](../Management%20DPF%20Suite/ENGINEERING-ASSET-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#eam8---generate-maintenance-renewal-and-retirement-alternatives) | Compare policies for the same service decision and horizon. Preserve differences in the service each can deliver and the cost of doing so. |
| Which asset alternative is supported, and what unresolved conflict remains? | [Compare Asset Alternatives and Reconcile Decisions When They Conflict (EAM.9)](../Management%20DPF%20Suite/ENGINEERING-ASSET-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#eam9---compare-asset-alternatives-and-reconcile-decisions-when-they-conflict) | Compare eligible asset alternatives and identify any conflicting service, funding or work condition and the decision needed to resolve it. |
| Which eligible asset combination should receive the allocation? | [Compare Engineered-Asset Portfolio Combinations (EAM.10)](../Management%20DPF%20Suite/ENGINEERING-ASSET-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#eam10---compare-engineered-asset-portfolio-combinations) | A combination warranted for the requested decision. For a least-cost programme, establish that no eligible combination improves on it under the stated criterion. |
| Can the selected programme be completed while preserving service? | [Time Asset Interventions and Manage Dependencies (EAM.11)](../Management%20DPF%20Suite/ENGINEERING-ASSET-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#eam11---time-asset-interventions-and-manage-dependencies) | A feasible sequence, grounds that exclude every permitted sequence, or the particular timing condition on which feasibility still depends. |
| What supported answer is requested and who makes the asset decision? | [Integrate Specialist Results for an Asset Recommendation or Decision (EAM.12)](../Management%20DPF%20Suite/ENGINEERING-ASSET-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#eam12---integrate-specialist-results-for-an-asset-recommendation-or-decision) | Integrate applicable results and distinguish advice from actual authorization. |
| What has actually changed, and should the asset plan be retained or revised? | [Track Realized Outcomes and Reconsider Asset Plans (EAM.13)](../Management%20DPF%20Suite/ENGINEERING-ASSET-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#eam13---track-realized-outcomes-and-reconsider-asset-plans) | Reconsider the choices affected by a change in a premise the plan depends on, such as the service obligation, cost, qualification or operating window. For a report on actual service, compare the obtained result with the undertaking at its stated scope. |
| What in the organization of asset work prevents timely, supported decisions? | [Decide Whether and How to Change the Asset-Management System (EAM.14)](../Management%20DPF%20Suite/ENGINEERING-ASSET-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#eam14---decide-whether-and-how-to-change-the-asset-management-system) | Compare feasible changes to responsibilities, information flow or support with keeping the current arrangement. |
| Should this way of making asset decisions be retained or changed? | [Decide Whether and How to Change Engineering Asset-Management Methods (EAM.15)](../Management%20DPF%20Suite/ENGINEERING-ASSET-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#eam15---decide-whether-and-how-to-change-engineering-asset-management-methods) | Compare ways of answering the same asset question, including the effort of applying and maintaining them. |
| Which asset-management practices do participants use, and should they continue or change? | [Deliberately Continue and Change Engineering Asset-Management Culture (EAM.16)](../Management%20DPF%20Suite/ENGINEERING-ASSET-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#eam16---deliberately-continue-and-change-engineering-asset-management-culture) | Establish what the evidence supports and compare continuation, change, a qualified branch or stopping. |

Use the [qualified returns from related practice (EAM.Reference:7)](../Management%20DPF%20Suite/ENGINEERING-ASSET-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#eamreference7---qualified-returns-from-related-practice) to connect maintenance condition and intervention results, operating service and capacity, engineering alternatives and configuration, organizational ability, and method or cultural development. Preserve the asset and configuration, receiving use, period, assumptions and limits that make each result applicable. The source table gives the supplying and receiving patterns.

The worked cases state the assumed service results and conditions, engineering possibilities, finance assumptions and decision authority. In an actual project, obtain those inputs from the responsible practice and decision makers. A pattern's method helps produce or examine a result; the case's inputs remain assumptions of that case.


### Engineering.Reference:1.27 - Qualify a research question or choose a design

The [Research Method Practice DPF (RMP — Table of Contents)](../RESEARCH-METHOD-PRACTICE-PRINCIPLES-FRAMEWORK.md#table-of-contents) contains eleven research methods. This section helps determine whether a question needs research and which design could answer it. The following sections cover [operationalization and the actual trace](#engineeringreference128---make-research-executable-and-inspect-its-course), [claim analysis and relevant credibility work](#engineeringreference129---analyze-a-claim-or-examine-its-credibility), corpus synthesis and claim revision, and [retaining or improving a research Method](#engineeringreference130---retain-or-improve-a-research-method). Enter where the question and available evidence fit. If ordinary recovery leaves a consequential question about the way earlier work was done, use [Reconstruct a Candidate Method Account from Practice Evidence (RMP.10)](../RESEARCH-METHOD-PRACTICE-PRINCIPLES-FRAMEWORK.md#rmp10---reconstruct-a-candidate-method-account-from-practice-evidence) to relate candidate accounts to the evidence that could distinguish them. For an identified Method or relationship whose development needs explaining, use [Explain Method History with Discriminating Evidence (RMP.11)](../RESEARCH-METHOD-PRACTICE-PRINCIPLES-FRAMEWORK.md#rmp11---explain-method-history-with-discriminating-evidence) to compare dated records and competing explanations. A documented sequence may already answer a descriptive question.

| Your question | Open | What you can obtain |
| --- | --- | --- |
| Does the request need new research, already have a sufficient answer, or require a different kind of work? | [Decide Whether a Question Needs Research and When to Stop (RMP.1)](../RESEARCH-METHOD-PRACTICE-PRINCIPLES-FRAMEWORK.md#rmp1--decide-whether-a-question-needs-research-and-when-to-stop) | A question developed from available material when the relevant distinction is still unclear; a scoped research question; a sufficient source answer; a request to the practice able to answer; or the missing input that prevents a decision. |
| Is the existing evidence sufficient, is a new study worth doing, or does a missing result prevent choosing? | [Choose a Criticism-Bearing Research Design or Stop (RMP.2)](../RESEARCH-METHOD-PRACTICE-PRINCIPLES-FRAMEWORK.md#rmp2--choose-a-criticism-bearing-research-design-or-stop) | An adequate answer from existing evidence; a justified research design; a hold identifying the input that prevents selection; or a justified choice of no new study, with the unresolved claim, limits and conditions for reconsideration explicit. |
| How should a workplace comparison be designed, or what does a completed comparison establish about a proposed staffing change? | [Workplace experiment: an additional approver (RMP.Application:5)](../RESEARCH-METHOD-PRACTICE-PRINCIPLES-FRAMEWORK.md#rmpapplication5---app-rmp-05--should-a-second-approver-reduce-customer-waiting) | A plan with the required time, staff and analysis, a finding from a completed comparison, or grounds to stop without a new study. The example shows how a shared queue limits what the observed difference can establish and how the staffing decision owner can use the finding. |

If a needed field-specific result, permission or evidence is missing, name that gap and return it to its owner. A protocol or collected information alone does not establish the research result.


### Engineering.Reference:1.28 - Make research executable and inspect its course

| Your question | Open | What you can obtain |
| --- | --- | --- |
| How can we put the design into practice, or what could an existing protocol establish if carried out? | [Operationalize the Research Design without Replacing the Question (RMP.3)](../RESEARCH-METHOD-PRACTICE-PRINCIPLES-FRAMEWORK.md#rmp3---operationalize-the-research-design-without-replacing-the-question) | A usable protocol and the grounds for its consequential choices, or an assessment of which conclusions its operations could support, under what conditions and where they fall short. An adequate existing protocol can answer either question. Reconsider a defeated design premise in RMP.2 or a changed research question in RMP.1 when further work requires it. |
| What can we preserve or recover about this inquiry, and who can examine its basis? | [Preserve a Criticism-Ready Research Trace (RMP.4)](../RESEARCH-METHOD-PRACTICE-PRINCIPLES-FRAMEWORK.md#rmp4---preserve-a-criticism-ready-research-trace) | An account of what the records establish about conduct, what can be reconstructed and how loss or restricted access limits the examination. Use suitable existing records during or after the work. A qualified finding from an authorized inspection can answer another reader’s question within its scope. To say that reader can inspect the material, establish their own access. |

Operationalization specifies intended work; the trace accounts for actual work and retained material. They can develop together. A trace can identify a lost comparison without making that comparison available.


### Engineering.Reference:1.29 - Analyze a claim or examine its credibility

| Your question | Open | What you can obtain |
| --- | --- | --- |
| How should I interpret a source, and what bearing does its meaning have on an earlier conclusion or use? | [Interpret a source and revise what follows](#engineeringreference23---interpret-a-source-and-revise-what-follows) | A supported interpretation and its limits. Revise a dependent conclusion or action when the evidence and the receiving task call for it. |
| What does the material establish under the research method, and where does its support end? | [Analyze and Criticize the Research Claim under Its Method (RMP.5)](../RESEARCH-METHOD-PRACTICE-PRINCIPLES-FRAMEWORK.md#rmp5---analyze-and-criticize-the-research-claim-under-its-method) | An answer with the criticism already performed and the limits that matter. A stronger claim may fail while a narrower one holds. If the material supports neither, identify what is missing and which conclusion remains open. |
| What did an earlier credibility test establish, or which further examination would be worth obtaining? | [Choose a Credibility Test That Bears on the Research Claim, or Answer without New Testing (RMP.6)](../RESEARCH-METHOD-PRACTICE-PRINCIPLES-FRAMEWORK.md#rmp6---choose-a-credibility-test-that-bears-on-the-research-claim-or-answer-without-new-testing) | A conclusion about the claim and its use based on what the earlier test compared and found, or an appraisal of further testing. The appraisal can select a feasible test, support an answer without new testing or identify what prevents a justified choice. A proposed test has yet to supply evidence. |

For RMP.5, use an existing analysis directly when it answers the question for the material, method, assumptions and use at issue. If further analysis is needed, establish the origin, method and limits of the material on which it will rely. Return to RMP.1–RMP.4 for a missing question, design premise, operational choice or record when it is needed for that work.

For an earlier test, identify the claim, what was compared, the criterion used and the observed result. State what the result supports under those conditions. When choosing a further test, identify the uncertainty that matters to the claim or its use. Compare what a feasible examination could establish with the effort and cost of obtaining and interpreting it. Use the relevant domain criteria and establish any permission the work requires. An existing analysis or another adequate source can supply the starting facts.

For example, a model reproduces its reported output, but the available comparison does not justify a field maintenance interval. RMP.5 can return the supported computation with the field claim unresolved. In RMP.6, another identical rerun cannot answer that field-use question. An obtainable, worthwhile comparison with suitable field data can justify selecting validation under domain criteria. Otherwise, end the appraisal with the supported computation and the unresolved field-use claim. Test selection supplies no observed result, and the maintenance authority retains the interval decision.

When the needed result is what an evidence corpus jointly warrants, open [Synthesize a Research Evidence Corpus (RMP.7)](../RESEARCH-METHOD-PRACTICE-PRINCIPLES-FRAMEWORK.md#rmp7---synthesize-a-research-evidence-corpus). For deciding whether to retain or revise an identified claim or model contribution and returning the evidence its recipient needs, open [Use Research Results to Retain or Revise an Episteme's Claims and Return Bounded Evidence (RMP.8)](../RESEARCH-METHOD-PRACTICE-PRINCIPLES-FRAMEWORK.md#rmp8---use-research-results-to-retain-or-revise-an-epistemes-claims-and-return-bounded-evidence). They can use compatible supplied results. Stop after RMP.5 or RMP.6 when its answer already resolves the current question.


### Engineering.Reference:1.30 - Retain or improve a research Method

Actual research work, criticism, a changed tool or new receiving conditions can raise a Method question. First distinguish the reusable Method from its description, implementation, available capability and the particular analysis or claim. A disappointing finding or software release alone does not establish that the Method failed.

| Your question | Open | What you can obtain |
| --- | --- | --- |
| How was the Method applied in earlier work? For the intended use, is the Method or its implementation suitable, or does it need a change? | [Decide Whether and How to Improve Research Methods and Practice (RMP.9)](../RESEARCH-METHOD-PRACTICE-PRINCIPLES-FRAMEWORK.md#rmp9--decide-whether-and-how-to-improve-research-methods-and-practice) | A finding about the prior work and its scope, support for retaining the Method, a specified or verified correction, a justified change, or a limit on use. A consequential qualification question can warrant a further comparison when the evidence it could supply is attainable and worth the cost. |

Identify the research use, the Method and the part at issue. For a past calculation, use the available specification, inputs, observed output and any retained test of the correction to establish what they show. For a proposed use, assess the existing grounds for fit. If uncertainty remains, state its effect on the conclusion and consider the value and cost of a further comparison when that contribution is needed.

Suppose the accepted sample-variance Method divides the squared-deviation sum by n−1. For observations 2, 4, 6 and 8, the sum is 20. A saved output of 5 agrees with division by n, while the specified value is 20/3. Implementation records can establish which formula was used, and a saved check of the repaired version can establish that it returned 20/3 for this case. Those records can answer an inquiry about the error and its repair. When correcting dependent analyses, trace the uses of the wrong denominator across datasets and reanalyse the results whose content or basis it affects. Use adequate prior checks and test what remains unverified. A different receiving situation still needs grounds for the Method’s assumptions and fit.

Use [Core Method-development patterns (FPF.Reference:16.7)](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#fpfreference167---develop-and-use-methods-with-distinct-claims-and-results) only for the identity, trial, fit, worth, variant or introduction contribution this question needs. Preserve the research purpose and its appropriate criticism; a common score need not fit statistical, interpretive and historical inquiry.

Return changed operations to RMP.3, affected records to RMP.4, a changed analysis or open credibility choice to RMP.5 or RMP.6, and changed synthesis to RMP.7. Return any affected claim or model to [RMP.8](../RESEARCH-METHOD-PRACTICE-PRINCIPLES-FRAMEWORK.md#rmp8---use-research-results-to-retain-or-revise-an-epistemes-claims-and-return-bounded-evidence). A correction confined to an analysis or claim stays with RMP.5 or RMP.8. Revisit RMP.1 if a changed question or use makes the need for research uncertain. Use the §1.27 entry to RMP.10 when ordinary recovery still leaves a consequential question about a reusable way of doing the earlier work. For the history or differentiation of an identified Method, use the RMP.11 entry when that question remains open. A decision to change a Method, its introduction and its effects have separate grounds.


## Engineering.Reference:2 - Why examine a handover that arrives on time?

In this constructed case, the maintenance team delivers its schedule on time. During an ordinary handover, the preparer follows one equipment entry into the receiver's use. Twelve names have been manually translated because the incoming abbreviations differ from those used at the site. Nobody had regarded this successful compensation as a problem.

The receiving question is whether the schedule identifies the intended equipment without depending on one person's memory. A suggestion to improve deadline reminders leaves that question untouched. [FPF B.5.PI](../../FPF-Spec.md#b5pi---initiate-inquiry-from-work) retains the discrepancy between the proposed advice and the work; [FPF B.5.EA](../../FPF-Spec.md#b5ea---articulate-a-distinction-from-experience) helps if the preparer can point to the retyping but cannot yet name the missing relation. The team can investigate the retyping as it stands.

An authoritative equipment list is available in this case. Comparison resolves ten entries. Two abbreviations name different equipment in different buildings, so a context-free replacement would remove a distinction the schedule needs. The [semantic-integration methods](#engineeringreference16---connect-separately-governed-meanings-and-representations) can develop the correspondence if the available list and ordinary comparison are insufficient. For this handover, obtain the missing building context and give the receiver usable identities. The schedule can then proceed.

For repeated work, [C.39.MF and C.39.RQ](#engineeringreference17---improve-a-method-or-an-organization) can frame what a revised preparation method must preserve. [A.3.2.DE, C.37.MP and A.15.8.MS](#engineeringreference17---improve-a-method-or-an-organization) can make the correspondence and its use accessible; [FPF C.11.MV](../../FPF-Spec.md#c11mv---compare-the-worth-of-a-method-option) compares that change with continuing the successful manual method. These are conditional contributions, not compulsory next stages. Preparing and maintaining a shared mapping may be unjustified for one remaining handover.

If the receiver needs an explanation of the building distinction, obtain an explanation for that question. If staff understand it but cannot apply it to unfamiliar entries, [HCD](#engineeringreference112---develop-a-practice-or-a-persons-capability) can develop that human capability. Supplying an AI assistant with the equipment list instead changes its available information; it does not establish either human learning or parameter learning. To check what the handover actually involved, use [FPF B.1.5.EW](../../FPF-Spec.md#b15ew---recover-how-constituent-actions-enact-encompassing-work) to identify which actions made up that handover and which relied on earlier results.

Return to the receiving work: can the receiver identify the equipment, and which entries still depend on unavailable context? If the receiver instead demonstrates that both conventions were already understood and retyping changed only typography, withdraw the identity diagnosis. The remaining question is whether removing that effort is worthwhile. If the relevant records cannot be inspected now, identify the access needed and leave the proposed replacement unverified. Retain the dependency as an early cue for later work. A justified continuation without change is an acceptable result.


## Engineering.Reference:3 - Should SensorCo prepare a service trial or continue with devices?

SensorCo's device and service contracts remain viable for the next twelve months. Its strategy team is comparing device-only continuation with a new integrated service. Six interested customers and two trial discussions are not paid demand. [The complete constructed Strategy case (STR.Application:1)](../Management%20DPF%20Suite/STRATEGY-PRINCIPLES-FRAMEWORK.md#strapplication1---app-str-01---choose-sensorcos-response-to-commoditized-ai-inspection) supplies the assumptions and alternatives.

[PSDA.7](../DECISION-DESIGN-PRINCIPLES-FRAMEWORK.md#psda7---represent-decision-relevant-uncertainty-and-evidence-limits) helps state the decision-relevant uncertainty. [STR.7](../Management%20DPF%20Suite/STRATEGY-PRINCIPLES-FRAMEWORK.md#str7---decide-whether-and-how-to-experiment-while-preserving-strategic-options) asks whether more evidence can change the choice enough to justify obtaining it. If the costs already established, or bounds valid for every permitted service configuration, make each configuration inferior to continuing with devices, the team can recommend that course immediately. If values still possible of an unknown cost would change the recommendation, identify the information still needed. A customer-data experiment cannot supply permission to use those data.

Here four funded engineer-days before the Board’s next decision suffice to estimate costs from existing records and specify a minimal trial at the price ceiling two customers are willing to discuss. Preparation uses no new customer data. The Board protects current service and its incident reserve and is willing to postpone four days of diagnostic improvement for an answer that could change the service decision. The team therefore recommends the four days of preparation while keeping device-only continuation available. The Board authorizes those four days from an eight-day preparation/use envelope. [STR.11](../Management%20DPF%20Suite/STRATEGY-PRINCIPLES-FRAMEWORK.md#str11---select-strategy-portfolio-commitments-and-assumptions) keeps that authorization distinct from trial execution, all eighteen proposed development days and the still-open twelve-month direction.

A later shared-work comparison has eighty internal person-days. Service, reserve, trial work, platform work and learning would demand ninety. A reduced proposal totals seventy-eight, retaining the eight-day reserve. Two of its six platform days preserve a device-compatible fallback; they are already counted, not the two unallocated days. [STR.14](../Management%20DPF%20Suite/STRATEGY-PRINCIPLES-FRAMEWORK.md#str14---reconcile-simultaneous-strategic-work-across-horizons-and-scales) also checks when qualified people are needed: a monthly total can fit while Tuesday needs ten qualified analyst-hours and only eight are available.

[STR.8](../Management%20DPF%20Suite/STRATEGY-PRINCIPLES-FRAMEWORK.md#str8---relate-capabilities-dependencies-business-models-and-initiatives) identifies the contributions needed for the selected option. [OCE.9](../Management%20DPF%20Suite/ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce9---realize-a-bounded-organization-capability-increment) guides an organization-capability increment; [HCD — Table of Contents](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#table-of-contents) guides the needed human-capability development; the platform provider must supply tools and access. Each contribution has its own conditions and evidence. The seventy-eight-day arithmetic neither demonstrates those capabilities nor authorizes the larger proposal.

The useful return now is the bounded preparation decision and its unresolved conditions. Independent preparation can proceed within its authority; missing data permission stops the dependent use. Use [STR.12](../Management%20DPF%20Suite/STRATEGY-PRINCIPLES-FRAMEWORK.md#str12---observe-signals-to-continue-or-reconsider-strategic-direction-and-commitments) when an observed change calls for reconsideration.


## Engineering.Reference:4 - How should we obtain climate control for a greenhouse?

This example illustrates how to choose what to develop and when the company could commit to a date. An equipment company has agreed to supply a climate-control System. The greenhouse owner needs it to keep temperature and humidity within bounds for the crops and asks for commissioning by week twelve. The parties have yet to agree on the date. The company could buy a ready controller, commission a custom controller, develop one internally with AI assistance, or combine a ready controller with its own supervisory layer.

**Start with [SYSE.24](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse24---choose-how-the-project-will-obtain-a-needed-engineering-result).** Compare ways to obtain the same accepted climate-control result. What would each offer leave the project to do? Compare the skills, integration work, support, access and eventual replacement each arrangement would take, as well as its price.

A controller can issue a command while the available heating or ventilation cannot deliver the change the crops need. In this undertaking the parties have agreed to supply the integrated climate-control System. That is the intended holder of the SoI role. Identify its boundary and how it works with the greenhouse, crops and equipment in the relevant operating conditions. Use [SYSE.1](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse1---choose-and-reopen-the-project-system-of-interest) and [SYSE.16](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse16---recover-the-systems-and-conditions-needed-for-a-use-decision) where needed. Obtain the performance and safety thresholds that apply to this greenhouse from the appropriate specialists.

| What could reverse the choice? | Evidence to obtain |
| --- | --- |
| Control performance or fallback fails in the intended configuration. | The applicable control performance and electrical safety criteria and grounds for assessing this configuration. An existing result or a known violation may settle the decision. Use a permitted test where a consequential condition remains open or a new test is due. |
| The attractive price hides a continuing access or support problem. | The actual offer, funding limit, access and update terms, data arrangements, support duties, remedies and exit costs over the intended period. |
| The receiving team may lack the means to finish its part. | Which operations can it perform with the help it will retain? Identify the agents, responsibilities, authority and capability evidence. Include any training or other preparation the team needs. |
| The arrangement cannot be kept operating. | The maintenance, recovery, reliability and operating results required for the intended service, including capacity where it matters. |

The [GH-2 worked application (SYSE.Application:4)](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syseapplication4---app-syse-04--worked-application-obtain-climate-control-for-a-new-greenhouse-configuration) follows this comparison. Only the ready controller and the hybrid have estimates that fit the schedule for the full configuration. With the same local controller, the engineers test operation with the supervisory interface inactive and with test commands through it. Both modes meet the fallback and export criteria in the replay. The hybrid meets the timing criterion too.

Management expects faster future changes with the hybrid if the vendor continues to support the interface. In this example both options fit the budget. The premium for the hybrid is EUR 12,000 and fourteen internal engineering days. That leaves EUR 3,000 and one engineering day within management's preference limits. Two extra days of integration work confined to the hybrid would reverse the preference if both options still qualified. If a failure ruled out only the ready controller, management would have to compare funding the hybrid at full cost with revising the plan. Here both options qualify for development and management selects the hybrid. Before promising a commissioning date, verify the support terms and the team's ability to complete integration and supply the commissioning evidence in time.

When you face this choice, check what the extra spending would buy, which alternatives are still available and who can authorize the expense. If the team can estimate the benefit of faster changes but has no basis for deciding how much extra to pay, put that trade-off to the decision maker. For procurement, establish which offers, configuration and evidence apply. A choice of approach for further development can be reported while procurement or a deployment date is still open. [FPF A.15.9](../../FPF-Spec.md#a159---use-or-request-a-bounded-result-from-another-practice) helps request a missing specialist result when it could change the choice.

To decide whether to proceed, work back from the installation the recipient could use. Identify a change the team could make now with [SYSE.3](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse3---plan-the-next-system-realization-action-recursive-realization-network). If a proposed performer first needs a new capability, find who could provide it and what would let the team rely on it in time. Compare developing the capability with using another supplier or revisiting the design. A feasible way forward on each branch still has to work alongside the others. For the selected arrangement, check that access, capacity and evidence will be available together.

Establish configuration identity with [SYSE.13](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse13---establish-configuration-identity-variants-and-effectivity). For evidence and a release decision, use [SYSE.10](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse10---assess-research-model-and-trial-results-for-an-engineering-decision), [SYSE.4](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse4---decide-whether-and-how-to-challenge-an-engineering-claim) and [SYSE.14](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse14---make-a-release-decision-for-named-engineering-work-or-use) as those questions arise. If the integration or commissioning method is itself inadequate, use [FPF C.39.MF](../../FPF-Spec.md#c39mf---choose-and-reopen-a-method-development-focus) to investigate it. Once the arrangement and operating conditions are established, OPS.5-OPS.7 in the complete Operations Management DPF address admission, exceptional-case continuation and local priority or commitment revision.

Pause only the decision that depends on a missing input. Keep the conclusions whose grounds still hold.


## Engineering.Reference:5 - What should a small engineering team develop, obtain, or delegate?

When you decide which operations to keep and which to entrust to others, work back from what you want to be able to do afterwards. Which decisions will you face again? What will you need to know or be able to change then? Include the means of doing so in the alternatives you compare.

For example, a startup wants better engineering results and a stronger ability to compete. It is considering staff development, recruitment, providers, a method or platform change, and a different allocation of work among people, AI and robots.

**Start with the decision the startup actually faces.** For a competitive decision, establish what would let the startup compete under the alternatives that matter. If it seeks to win or retain customers, identify their available alternatives and the difference that could change their choice. At a given market price the question might instead be whether the startup can continue serving them at the required margin. [STR.5](../Management%20DPF%20Suite/STRATEGY-PRINCIPLES-FRAMEWORK.md#str5---generate-strategic-directions) helps construct that direction. Trace the required engineering result, the capability the team may need for later work and how they affect the chosen basis for competition. For a decision on how to obtain an already specified contribution, [OCE.8](../Management%20DPF%20Suite/ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce8---compare-human-ai-robotic-and-provider-arrangements-for-the-same-organizational-work-result) compares complete arrangements on the agreed use, horizon, acceptance and protected conditions. If both delivery and the team's ability to do the next job are promised, compare ways that can supply both, with the help available on that next job.

When the current arrangement matters to the decision, use adequate records or observations of its work to establish who contributes, what those participants can do, how their contributions meet and where burdens occur. For a proposed arrangement, establish what assignments and means it would require. Check whether these have taken effect when the question is about actual provision. [FPF C.38](../../FPF-Spec.md#c38---construct-comparable-ways-to-obtain-one-result) gives the general same-result comparison; OCE.8 supplies the organizational method.

| Possibility | What the comparison needs |
| --- | --- |
| Develop current members | Which agents need to perform which later tasks, what they can already do with the help they will have, how to establish transfer to that work, and the time and opportunity cost of development. |
| Recruit or assign another performer | Capability and support for the actual work, any qualification required for a first assignment, eligibility, authority, resources and integration needs. |
| Obtain provider expertise | The provider's contribution and duties, acceptance evidence, data and knowledge custody, continued access, recovery and exit; the work left with the startup. |
| Change a method, interface or platform | Evidence of the limitation and the candidate's consequences, including burdens shifted to others; a representative trial when existing grounds are insufficient and its obtainable result warrants the effort. |
| Combine human, AI and robotic contributions | Check capability, authority, interfaces, oversight, recovery and the applicable security and safety limits together. Prior qualification or a representative test may establish a design can meet its conditions before the first use. Check what occurred in operation when a claim concerns actual delivery. |

[FPF C.39.MF](../../FPF-Spec.md#c39mf---choose-and-reopen-a-method-development-focus) and [FPF C.39.RQ](../../FPF-Spec.md#c39rq---derive-criteria-for-a-method-in-use) clarify the method and the contribution the project needs. [FPF C.32.MWA.PP](../../FPF-Spec.md#c32mwapp---construct-and-compare-method-performance-and-provision-arrangements) compares method architectures. [SYSE.15](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse15---choose-and-refresh-the-engineering-methods-needed-by-a-project) helps identify operations to repeat and how to choose among them. [SYSE.24](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse24---choose-how-the-project-will-obtain-a-needed-engineering-result) compares ways to divide the work and obtain the result. [SYSE.12](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse12---develop-or-retain-an-engineering-platform-for-practitioner-work) investigates a platform limitation, and [SYSE.20](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse20---reconcile-overlapping-engineering-work-and-required-order) helps reconcile overlapping work.

For capability claims, [FPF A.2.2](../../FPF-Spec.md#a22---system-capability-conditions-measures-and-fit) identifies whose capability is asserted and under what conditions. [FPF E.23.CDI](../../FPF-Spec.md#e23cdi---developing-capability-for-a-named-work-family) addresses development for a particular family of work. [FPF A.15.8](../../FPF-Spec.md#a158---work-performance-configuration-and-recovery-testing) helps when the performing configuration or recovery changes the answer; [FPF A.13](../../FPF-Spec.md#a13---the-agential-role--agency-spectrum) and [FPF A.15.1](../../FPF-Spec.md#a151---uwork-dated-performed-work-occurrence) distinguish the performer and actual work. Human demand, diagnosis and profile questions in this Reference can use the separate complete HCD publication.

Obtain specialist judgements due under the applicable agreements and rules. For any further question in strategy, finance, law, safety, maintenance or another field, ask which answer could change this comparison. State the particular question in the request. Check how the answer bears on the decision. A supported arrangement can settle how to supply an engineering result. For example, a provider could make an engineering change faster while every delivery still waits for the same test facility. If customers choose by delivery date, establish when the product could reach them. For a target margin at a given price, compare the full cost per unit at the expected volume, including the work that remains with the team. Before recommending a change, identify what could still reverse its expected effect on delivery or margin.

Before dependent work begins, establish its required capability, assignment, permission and authority, and the evidence for protected conditions. Once the operating arrangement exists, OPS.5–OPS.7 can address its narrower admission, case-continuation and priority questions.


## Engineering.Reference:6 - Connect contributions, concerns and consequences across a whole project

Use this answer when capable specialists produce locally satisfactory results, yet the project cannot obtain a usable whole, or when the organization must change how it obtains those contributions. **Start with the result someone needs to use. Recover the work and relations that make it obtainable, then compare the arrangements and their consequences.** Identifying the missing contribution and who can supply it can give the project a useful first result. For a question confined to one contribution, the specialist’s own answer may suffice. Choosing how to provide the whole calls for checking the contributions together.


### Engineering.Reference:6.1 - Recover the needed contribution from the whole result

In this constructed case, a receiving laboratory uses temperature readings to judge whether a process stays in an agreed range. It needs the specified accuracy under the intended operating conditions. The maker has undertaken to supply the complete instrument and demonstrate that its sensor and readout modules work together under those conditions. Two teams design the modules. A shared test laboratory provides a rig and specialist, and the stipulated acceptance rule requires judgement independent of the design work. Both modules pass their local tests, but their fastening interfaces have incompatible dimensions. The two passing tests establish particular properties of the separate modules. The parties agreed to join the modules directly, without an adapter. The interface dimensions rule out that fit even before an integrated test. That settles a question about its admission. Obtaining a working instrument requires a further design decision.

For this offering project, recover the agreements organizing the instrument provider and contributing organizations' joint work. Here the sensor supplies a signal that the readout converts to a displayed temperature. An accurate display of the supplied value can carry forward a sensor error. The user relies on the two working together. The agreed supply covers the integrated instrument, so that System is the intended holder of the SoI role here. The agreed accuracy in use determines what the integrated test has to establish for the chosen configuration. [SYSE.1](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse1---choose-and-reopen-the-project-system-of-interest) helps recover that project-relative subject when it is unclear. The test laboratory provides a service to this project. Its continuing service has its own recipients and commitments.

Ask the engineers to recover the common interface conditions and which design choices were fixed or left open. The present dimensions already rule out a direct fit. The open question is which common mounting pattern the two teams could use while preserving the instrument’s performance. Check whether an existing mechanical assessment covers that design and its intended use. If it does, use it. If the assessment covers only the earlier dimensions, find out which results still apply to the proposed joint. Ask for a comparison of the alternatives where a change could affect their fit or the instrument's performance. [SYSE.9](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse9---use-or-request-specialist-engineering-results) helps the engineer identify which result could change the choice and which further work the applicable agreement calls for. Qualified mechanical practice supplies the fastening and test Methods. [SYSE.6](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse6---decide-and-reopen-the-engineering-architecture) helps relate the choice to the whole instrument. Compare the consequences, identify who can decide the shared constraint and leave unaffected module details with their contributors. Suppose the qualified engineering comparison supports a common mounting pattern. The project authorizes the engineer responsible for integration to select the interface and the integrated test. The engineer adopts the common mounting pattern and chooses the test. Both teams update to the identified configuration C7. The project still needs the laboratory, the rig and an acceptance judgement independent of the design work.

Consider what you could now conclude if the supplier provided only a drawing showing that the modules fit. The drawing could settle the question of dimensions for C7. The instrument maker also needs grounds for the accuracy of the integrated instrument. Which results would bear on that use? The maker has agreed to demonstrate operation under the intended conditions. The acceptance rule calls for an independent judgement. Check who has undertaken to arrange that judgement and who is entitled to give it. Even if an earlier calculation predicts the readings, the demonstration and independent judgement remain to be arranged here.

The general engineering task is to find the connection from a specialist result to the decision about the whole. Use it to decide which professional work to obtain. “Mechanical engineer” can help locate expertise. Here the needed contribution is a supported judgement about a proposed interface for a specified configuration. The calculation, physical test and interpretation each need a suitable Method and a capable performer.

The following table traces the contributions needed for the decision on C7.

| Contribution in this case | What another participant needs from it |
| --- | --- |
| Module design and integration | A compatible configuration and the identified conditions under which the modules must work together. |
| Laboratory service | A feasible test arrangement with the required rig, specialist, inputs and usable interval; subsequently, the performed test and its returned evidence. |
| Evidence integration | An accessible package identifying the tested configuration, relevant results, limits and unresolved claims. |
| Independent acceptance judgement | A supported acceptance or reasoned return under the stipulated criteria and authority. A return identifies the claim or condition that prevents acceptance. |

Follow the relations within the work as well as its timing. While a specialist interprets a trace, that interpretation can contribute to judging an interface claim within preparation of the whole acceptance package. For C7, compare the displayed readings with reference temperatures under the agreed conditions. A fastening check can establish fit while leaving the accuracy of those readings open. Meanwhile, booking the laboratory enables the test without itself performing the test or the acceptance judgement. A test description, the ability to use it, actual test Work and the resulting report supply different parts of this account.


### Engineering.Reference:6.2 - Resolve the conflict at the relation that failed

A single agent may design and integrate if both contributions fit its capabilities, assignment and available time. Under this case's independent-acceptance rule, that designer cannot also supply the required independent judgement. A senior technician proposed as a replacement test performer must fit the test and its admission conditions; seniority alone supplies no substitution basis. [FPF E.10.ROLE](../../FPF-Spec.md#e10role---recover-what-role-means-in-this-claim) and [FPF A.2.7](../../FPF-Spec.md#a27---systemrolekindrelationstructure---relations-among-system-role-kinds) help unpack “combined role”: which assignments may share a holder, which require different holders, and how the Methods or work combine. Use these relations instead of treating role labels as parts of the role holder or the project.

Now suppose the laboratory returns a report for C6, the configuration before the interface repair. What did the laboratory actually test? The modules could not be fastened together as agreed in C6. A result for one module can carry over if the mounting change leaves the tested property intact. That result cannot establish that the laboratory tested the C7 assembly. Obtain the agreed C7 test result or an authorized change to the test plan. Give the independent assessor the evidence that supports the accuracy claim for C7 under the intended conditions of use.

Participants can also disagree for different reasons. The department head wants an earlier date, a designer objects that the proposed interface falls outside the agreed tolerance, and the laboratory manager reports that the needed interval is already committed. Recover the grounds of each statement. The tolerance needs an engineering answer; allocation of laboratory time needs the provider's decision and a feasible service plan; a proposed change of date needs agreement by the parties whose commitment changes. Ask each receiver what the proposed repair lets them do and what it leaves impossible.

Professional concerns can point to relevant characteristics. Ask what matters to the participant in this case. A low quoted test price can coexist with higher total cost after preparation, transport, support and displaced work. Specify which cost and period the comparison uses. Keep a protected technical condition distinct from a preference that the authorized parties can trade. The [Leadership DPF (LDR)](https://github.com/ailev/FPF/blob/main/DPFs/Management%20DPF%20Suite/LEADERSHIP-PRINCIPLES-FRAMEWORK.md) develops the needed explanation, challenge and negotiation through LDR.1, LDR.2 and B.5.SD. Its results identify changed contributions; actual assignments and support still have to be obtained through their owners.


### Engineering.Reference:6.3 - Carry the reasoning into a project that changes the organization

A product project can expose a need to engineer one of its creators. To decide whether to open that work, identify what the creator needs to supply for the product and what its present organization makes difficult. Test the proposed change by following its effect back to the product work.

For example, suppose the instrument maker repeatedly relies on the same manager to reconstruct missing inputs, find a laboratory interval and obtain an acceptance return. Management now wants the engineering organization to obtain that complete contribution with less exceptional intervention. Management undertakes a second project. Its changed system is the engineering organization; its result is a workable arrangement for obtaining contributions across the module teams, laboratory and acceptance work. The product SoI remains the instrument. Judge each proposed arrangement by whether it would let the maker obtain applicable test evidence and an independent judgement on the instrument with less intervention.

What did the parties undertake to deliver? For a design of the new arrangement, the maker can review how the assigned contributions would fit together. Here management wants the teams to obtain the joint result with less intervention. Establish how the teams handle the work with the support available to them. Compare the burden on the manager with what it was before (§6.4). Use that evidence in deciding whether to accept the change. Each instrument decision still uses evidence for the relevant configuration. The integrator's ability to interpret a trace is a further question for human capability development.

Compare organization changes by the contributions they make obtainable for the instrument and its use, together with the provider's other protected obligations. A tidier chart or cheaper local operation can leave the receiving work unsupported. [Management.Reference:3.5](../Management%20DPF%20Suite/MANAGEMENT-DPF-SUITE-REFERENCE.md#managementreference35---keep-the-created-system-in-management-decisions) connects this comparison to actual allocation, access and follow-up. The team can finish the project to change the organization under its own terms while individual instruments still await testing.

Recover the organization's intended contribution through [OCE.1](../Management%20DPF%20Suite/ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce1---identify-the-changed-organization-and-intended-contribution), then use [OCE.2](../Management%20DPF%20Suite/ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce2---recover-current-organization-work-and-arrangement) to examine how representative work actually reaches its receiver, including informal help. A report may be complete while the next participant is still waiting: they may lack its location, version identity or notice that it is ready. Faster testing would leave that delivery difficulty unresolved. Recover the request, promise, production, recognizable return, acceptance and correction path together.

The general questions transfer: what whole must work, what result is needed, which relations make it obtainable, and which consequence would defeat the arrangement? Their domain answers change. A fastening calculation addresses the instrument. Contribution design, position establishment and effective appointments address the organization. Similar titles such as “architect” in the two projects do not establish corresponding Methods. [FPF C.32.MWA](../../FPF-Spec.md#c32mwa---synthesize-an-architecture-account-of-methods-and-their-use) helps compare ways to organize Method, Work, capability and provider relations, including the burden an arrangement moves to other work. Use the OCE Methods for the organization decisions.

Apply [OCE.7](../Management%20DPF%20Suite/ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce7---coordinate-product-or-service-and-organization-architecture-decisions) when the instrument and organization choices constrain each other. Merging the groups would disrupt a specialist-service commitment. Separating the physical test requires a redesign beyond the next two releases. Smaller changes remain possible. One candidate keeps the current product and test boundaries and reserves an integration specialist and a laboratory interval. Another keeps the physical test but changes the evidence interface and assigns preparation to each module team. Trace who could assemble an acceptable joint result on time in each arrangement and the work this would displace.

For example, suppose the certification rules allow only the current evidence interface for the next two releases and the integration specialist can prepare the joint return within the protected service commitment. The engineering and organization owners can retain the current interface and authorize preparation for the integration service. If the release depends on the shared test, find a time when both modules will be ready and the laboratory can provide the rig and the specialist together. Allow time afterwards for the independent judgement and the remaining release work. Once the participants can support the whole schedule, those authorized to commit can offer a date. If the specialist and the laboratory can each offer time but their available periods never overlap, the joint test has no slot under those offers. If the laboratory is unavailable, look for an alternative the acceptance rule allows or negotiate a change to any promise already made. Reconsider the interface when the certification window changes.


### Engineering.Reference:6.4 - Establish and exercise the arrangement

Use [OCE.4](../Management%20DPF%20Suite/ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce4---design-an-organizations-contribution-architecture) to design the contribution path for the selected arrangement. Specify who supplies the identified package, who uses it, what makes it usable, how an unsupported claim returns for correction, and which timing and support conditions must hold. Keep separate specialist, evidence and acceptance decisions where the work requires them. If a continuing position must remain identifiable through vacancy or holder replacement, [OCE.5](../Management%20DPF%20Suite/ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce5---define-organization-positions) supplies its institutional basis and expected contribution. A direct assignment can suffice when no such position identity matters.

Then use [OCE.6](../Management%20DPF%20Suite/ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce6---establish-holder-assignments-and-enabling-relations-for-organization-change) to establish the actual appointment and the separately needed authority, access and provision. The evidence integrator’s appointment remains effective in this case. Until access is granted, the integrator cannot use the repository to prepare the package. Naming someone responsible does not allocate the laboratory, supply specialist capability or change the acceptance rule.

Suppose the integrator can assemble the package but cannot interpret a newly required trace. Compare a missing skill with a misleading description, unsuitable test, missing access or incompatible workload through [HCD.3](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd3--diagnose-whether-a-capability-misconception-or-behaviour-limits-work). Use compatible existing observations; obtain a distinguishing observation only when needed. For a supported learning need, give a qualified learning provider the trace-interpretation task, required grounds and later conditions of use. Obtain practice and feedback against those criteria, with the time, tools and later opportunity required. A capable specialist can instead supply the interpretation when that arrangement meets the receiving conditions. A checklist or reminder permitted in the work can remain part of supported performance. The change organizer also needs the expertise to distinguish these causes; obtain qualified engineering or learning help when that judgement is beyond their capability.

Use [OCE.11](../Management%20DPF%20Suite/ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce11---coordinate-organization-change-work-with-continuing-service) to fit the complete change into continuing work. Package preparation, practice, specialist feedback, test setup, ordinary service and recovery can compete for the same people and interval. A learning proposal without released time leaves the contribution unavailable. [OPS.13](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops13---align-commitments-resources-and-service-outcomes) connects the service promise to that complete work and resource basis, including acceptance. Apply the existing terms until an authorized revision takes effect.

Use [OCE.9](../Management%20DPF%20Suite/ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce9---realize-a-bounded-organization-capability-increment) to judge whether the design supplies a complete contribution under its required conditions. Use suitable work already observed, or arrange a bounded trial when one is due or would decide a remaining question. For example, follow a request from the module teams. Check which interval the provider confirmed and when it performed the test. Trace the evidence for the tested configuration to the package the integrator returned. Establish whether the independent reviewer received it in time and accepted it or gave reasons for correction. If reliable recovery from an unusable return is part of the service, establish how the correction reaches its receiver in time. If the report exists but is inaccessible, restore access. If the report is missing, establish whether the test took place and recover or obtain the result still due. Check whether the evidence now supports the complete contribution.

Agree what reduced dependence on the initiating manager means for the work. Compare the frequency, time or burden of exceptional interventions on the agreed basis, accounting for workload and the help participants may use. Bounds can already settle a threshold. One unaided completion can coexist with greater managerial effort across the period. If independent operation is promised, establish capability under the help permitted for that use. A claim that the change caused the reduction needs a comparison with what would otherwise have happened. The operating owner accepts the continuing service and support consequences. Existing instrument and laboratory commitments remain due on their own terms.


### Engineering.Reference:6.5 - Reconsider the affected choice when conditions change

Withdraw the laboratory interval. The prior service plan no longer supplies the intended test in that period. Return the consequence to the provider and service owner while an alternative interval, provider, test arrangement or agreed date remains possible. Carry any changed engineering conditions back to the engineer: a different test can change what its evidence supports. Preserve unaffected module work and compatible evidence.

Withdraw acceptance authority instead. Obtain the required authority decision or another eligible, capable and authorized contributor under the independence rule. Extra laboratory hours leave that gap open. If authority remains but later work requires recognizing an unfamiliar trace problem without a prompt, return the changed demand and observations to HCD.3. Where an ordinary reminder is allowed and sufficient, preserve that supported arrangement; require self-initiated recognition only when the work needs it.

A repair can expose another conflict. Return to the lost-interval case, with the other required contributions still available. Suppose an alternative provider offers a night test with the required rig and specialist. The proposed interval fits the test work, while a preliminary site account indicates possible disturbance to a nearby resident. That person performs no project work and cannot attend the meeting. Their possible loss belongs in the choice. [SYSE.17](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse17---find-systems-that-may-bear-engineering-consequences) helps trace the exposure, state what is known and uncertain, and return the consequence to the decision that can alter it. The preliminary account is no measurement of the proposed test.

Compare an available daytime interval or quieter arrangement, using [SYSE.2](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse2---develop-linked-use-and-system-concepts) if the new consequence changes the linked use or system concept. Obtain a bounded acoustic or other specialist result when it can change the decision and warrants its full burden. Permission and any needed representation of the resident require their own basis. A technically successful test would settle neither the disturbance question nor the relevant permission. Feed the resulting constraint or uncertainty into the laboratory and organization choice, retaining the valid engineering work.

A request to diagnose the difficulty or route a question can finish when the relevant decision, available contribution and any missing condition are clear. For an order to create a working arrangement, show that it can supply the agreed service and establish its acceptance under the terms. If those grounds are still missing, return the useful part and the work still owed. Ordinary coordination can suffice when it already supplies the required contribution.


## Engineering.Reference:7 - How should we set a target and judge a miss after conditions change?

A team can miss an improvement target, deliver everything due this month under revised agreements and still owe work in a later month. To judge its response, recover the choices available when the difficulty became known. Which alternatives could the team carry out on its own? Which needed resources, time or consent from others? Use the evidence available at that point to assess whether it was worth pursuing a different arrangement.

For example, a repair cooperative wants customers' equipment back in useful service, with accepted quality, agreed dates and enough means to keep operating. The manager proposes a completion target. Finance needs a forecast. The manager who assigns technicians has to decide whether to reserve extra hours. Later the cooperative will assess delivery and how the team responded to a shortfall. This example follows those decisions through the same work.

Use [OPS.21](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops21---choose-operating-aims-targets-and-comparisons) to construct the aim and comparison when they are missing, [MA.5 through MA.6](../Management%20DPF%20Suite/MANAGEMENT-ACCOUNTING-PRINCIPLES-FRAMEWORK.md#ma5---construct-and-update-an-operating-forecast) to obtain and preserve the conditional outlook, [OPS.13](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops13---align-commitments-resources-and-service-outcomes) to establish actual service commitments, and [OPS.22](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops22---interpret-operating-performance-and-decide-the-response) to interpret the later result. Start with an adequate supplied contribution wherever one exists. **Choose the result worth pursuing and its comparison. Forecast what current conditions support. Find a feasible arrangement and establish what each party undertakes. Compare actual delivery with the aim and with the promises in force. Use that finding to settle the question or choose what to do next.**


### Engineering.Reference:7.1 - Construct the ambition from the receiving work

All quantities, evidence and authorities in this example are stipulated. Twelve identified customers have equipment that could usefully return to service this month through the cooperative's standard repair. Five have booked. Seven have qualified offers; an adequate nonoverlapping demand account supports three further acceptances under current conditions. The demand forecast is eight repair orders in all. Delivery capacity, order timing and acceptance of the repaired equipment enter the later forecast of completed work. The five bookings and the forecast of three further orders both refer to these twelve customers. The forecast does not identify which three will order.

OPS.21 begins before choosing an indicator. Useful restored equipment is the result. Counting closed tickets alone could reward incomplete repairs or avoiding difficult cases. The team therefore compares accepted repairs in this named customer population by month end, retaining quality evidence, unfinished cases and any later returns that could defeat the claim. Continuing service for existing recipients remains protected.

Eight, ten, twelve and fourteen now have different grounds. Eight is the expected number of orders. It leaves an expected gap of four relative to the twelve identified opportunities. How many repairs the cooperative can complete and customers will accept depends on the service arrangement. The base provision calculated below can support up to ten completed repairs under its stated conditions. Ten accepted repairs would serve two more needs than eight accepted repairs. The order forecast alone does not say how many repairs would otherwise be accepted. Twelve would address every identified suitable need if the customers choose repair and the cooperative obtains the means. Fourteen has no additional identified useful demand or way to serve it in this case. The team provisionally chooses twelve as an ambition, conditional on those needs remaining useful, customer choice and a worthwhile resource arrangement; its first action is to clarify the seven offers. This is a reasoned choice of ambition, not a claim that twelve is already likely or promised. A customer whose need disappears should not be sold an unwanted repair to protect the count.

The cooperative does not use a peer league table here: another team's mix, starting position and shared support have not been shown comparable. It can retain other observations without making each a new improvement target. A different operation could reasonably choose a range, a qualified milestone or observation without a numerical quota; OPS.21 explains those alternatives.


### Engineering.Reference:7.2 - Join the ambition to provision and dated money

The base team has 36 usable hours after separately protected continuing service. The stated work includes six setup hours plus three hours per standard repair, including completion and acceptance work. One obtainable staffed block adds eight usable hours for 180 monetary units. Using the operating capacity account, [MA.1](../Management%20DPF%20Suite/MANAGEMENT-ACCOUNTING-PRINCIPLES-FRAMEWORK.md#ma1---build-the-resource-consumption-and-cost-model) and [MA.2](../Management%20DPF%20Suite/MANAGEMENT-ACCOUNTING-PRINCIPLES-FRAMEWORK.md#ma2---explain-the-cost-and-use-of-capacity) give:

| Work under the initial standard-repair assumptions | Hours needed | Provision that could support it |
| --- | ---: | --- |
| Eight repairs | 6 + 8 × 3 = 30 | The base 36 hours |
| Ten repairs | 6 + 10 × 3 = 36 | The base 36 hours, subject to calendar fit |
| Twelve repairs | 6 + 12 × 3 = 42 | One available block would give 44 hours |
| Fourteen repairs in a separate surge scenario | 6 + 14 × 3 = 48 | Two blocks would give 52 hours, if that demand and provision became relevant |

The resource holder and customer-facing coordinator examine the actual windows and shared assignments through OPS.13 and [OPS.19](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops19---reconcile-simultaneous-operating-work-across-cases-and-scales). Assume they establish the necessary calendar fit and qualification for the one-block arrangement. A forecast or suitable skill alone would not assign the technician. They keep the two-block surge request separate; the ambition does not justify buying it automatically.

The complete monthly cash boundary contains opening available cash of 850, base provision payments of 400, another existing obligation of 200 and materials of 20 per repair. A completed accepted repair brings a total customer receipt of 100. All stated outflows precede the day-25 receipts; no other material flows occur in this constructed boundary.

At eight repairs, payments are 400 + 200 + 160 = 760. Cash falls to 90 and then rises to 890 after receipts of 800. At twelve with one block, payments are 400 + 200 + 240 + 180 = 1,020. Ending cash of 1,030 would conceal an earlier shortage of 170. [FIN.2](../Management%20DPF%20Suite/CORPORATE-FINANCE-PRINCIPLES-FRAMEWORK.md#fin2---assess-liquidity-and-funding-needs-by-date) returns that dated funding condition before the dependent commitment.

The ten-repair alternative needs no extra block: payments are 800, the earlier cash minimum is 50 and closing cash is 1,050. Thus twelve would serve two more customers but leave 20 less in closing cash, because the extra receipts of 200 do not fully cover materials of 40 and the block of 180. The cooperative decides that the two additional restored pieces of equipment are worth that difference, subject to covering the earlier funding shortage and preserving continuing service. A cooperative unable or unwilling to bear the difference could choose ten and retain the two unmet needs for another response.

Suppose the resource holder authorizes the staffed block subject to securing an advance of 300. All twelve customers accept offers specifying dates this month and an advance totaling 300 within the contract price of 1,200. They pay the advance before the outflows and the cooperative obtains the staffed block. After the proposed outflows, cash would stand at 130, with 900 still to arrive on day 25 and ending cash of 1,030. The customers pay the same total price on different dates. Under MA.5 the cooperative can now forecast twelve completed repairs on the stated delivery and provision assumptions. Its earlier forecast was for eight orders. OPS.13 uses the accepted terms to establish what is now due to each customer and whose agreement a later date requires.


### Engineering.Reference:7.3 - Respond when the work changes and the new outlook is unwelcome

Before materials are bought, inspection shows that three of the twelve repairs need five hours each rather than three. The same count now requires 6 + 9 × 3 + 3 × 5 = 48 hours. Only 44 are available before the promised dates, and another block cannot arrive in that window.

Which dates could the cooperative still meet, and which customers could use a later slot? Deferring one three-hour repair leaves 45 hours of work. Deferring one five-hour repair would leave 43, so eleven repairs could fit the labour bound if their actual windows permit it. Suppose the coordinator asks about later slots. All three customers with complex repairs need their agreed dates and decline a delay. Two customers with standard repairs can use a later qualified window. The coordinator offers them those slots, verifies the schedule of the other ten and obtains both customers’ agreement. The ten now due this month need 6 + 7 × 3 + 3 × 5 = 42 hours. The two deferred cases retain their agreed work, payment and service conditions. The forecast changes with the arrangement. The ambition against which this month will be assessed remains twelve.

The financial account changes with the same arrangement. The extra block is retained and paid. Materials for the two deferred repairs, costing 40, are bought later. The agreed advance of 300 applies to the ten repairs still due this month, whose remaining receipts are 700 on day 25. Current outflows are 400 + 200 + 200 + 180 = 980; cash is 170 after them and 870 after the remaining receipts. The later account carries materials of 40 and receipts of 200 for the two deferred repairs, together with whatever provision that later work actually needs. It is not a completed gain in the current month. If materials had already been purchased or an advance had to be refunded, those different conditions would require a different dated account.

Now introduce a management conflict. The local review treats any downward forecast revision as poor performance, and the manager initially asks to keep reporting twelve. [MA.6](../Management%20DPF%20Suite/MANAGEMENT-ACCOUNTING-PRINCIPLES-FRAMEWORK.md#ma6---separate-forecasts-targets-and-resource-requests) keeps the target, forecast, resource request and authorization distinct; [MA.9](../Management%20DPF%20Suite/MANAGEMENT-ACCOUNTING-PRINCIPLES-FRAMEWORK.md#ma9---design-and-examine-the-use-of-management-accounting-information) exposes what the consequence rule encourages. Those distinctions need an effective response.

In this cooperative the manager may change the local review and recognition rule, while a separate committee retains decisions about pay. Using [OCE.10](../Management%20DPF%20Suite/ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce10---choose-a-response-to-participation-or-working-culture-difficulties-in-the-target-organization), the manager changes the operative local instruction: retain the ambition and honest current outlook together; judge reporting on its grounds and timeliness; examine the response and actual result before assigning recognition. At the next review the manager accepts the supported forecast of ten, keeps twelve as the original ambition and uses the already agreed later bookings when checking provision for those repairs. Staff can now use the adverse forecast at the review where the old rule would have penalized reporting it. The committee retains its pay rule. If the manager lacked that power, the proposed rule change would have to reach its holder; an adviser or meeting facilitator could not supply the authority.


### Engineering.Reference:7.4 - Interpret the miss without losing accountability or the joint result

At month end ten repairs have been accepted, with the required quality, by the dates in the revised agreements. The ambition was twelve accepted repairs by month end, so it was missed. Two customers still have repairs due in the later window. Inspection had added six hours to the work originally forecast. The records of warning, agreement and subsequent delivery give the manager grounds under OPS.22 to credit the team for securing service for ten customers and arranging later dates with two. The option of completing eleven depended on one of the three customers with a complex repair accepting a delay. All three needed their original dates and declined a delay. Fulfilling those later commitments will settle what the cooperative owes those customers.

A second team completed ten standard repairs against an ambition of eight. Its 125% and the first team's approximately 83% cannot decide which team performed better. If the question is whether these percentages justify ranking the teams, their unequal targets and work mixes already answer it. A comparison of the teams’ responses calls for the opportunities, decisions and shared support available to each. The first team's 42 hours and the standard team's 36 hours under the same setup premise show why the counts are not equivalent resource demands. They do not by themselves measure customer value, personal effort or a fair reward. An easy target does not prove deliberate manipulation either; its grounds need examination.

The manager can close the requested assessment. The cooperative missed its original ambition, fulfilled the ten agreements due this month and secured dates for the other two. The percentage figures leave the proposed ranking of the teams unsupported. The cooperative still owes the two repairs. If earlier diagnosis could improve future service, the technical lead can examine its value and cost. The committee can use the evidence of the operating response for a reward decision under its own rules. [HCD.11](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd11--assess-human-performance-in-representative-work) would require a different basis for a person's capability-development conclusion.

Apply the interpretation in both directions. If later evidence instead shows that the favorable count was obtained by taking another team's protected technician time without agreement, OPS.22 weakens that assessment and OPS.19 returns the displaced commitments for recovery. If all twelve needs remained useful but a feasible, worthwhile corrective action was knowingly left undone, context would not excuse that omission. If recipient needs changed, OPS.21 could revise the next aim while keeping the earlier result interpretable.

The methods can be used together or individually. A well-formed target can enter directly at the forecast or provision question; an assessment can begin with adequate existing observations. A budget, spending ceiling or external reporting date can remain wherever its function is needed. The test is whether the actual aims, accounts, decisions and consequences let participants improve the receiving work, including when the information is unwelcome.


## Engineering.Reference:8 - How can simpler administration leave less time for engineering?

Use this answer when a support service reports a saving while the people it serves struggle to complete their work. Start with one affected job and follow it from the needed business result through the support it requires. Compare complete feasible arrangements, including the work of introducing and maintaining them. A satisfactory existing arrangement can be retained.


### Engineering.Reference:8.1 - Recover the work hidden by the service request

In this constructed case, a company has committed to twenty field-service jobs in a month. Engineers complain about travel administration. The travel desk proposes self-service booking because it would reduce its handling time. The operations manager owns the twenty-job commitment, the travel-service owner governs its handling, and the budget holder authorizes additional spending. Their decisions must fit together.

Ask what each participant must obtain. The customer needs an accepted technical service. The engineer needs a workable journey and the means to perform that service. The travel desk must provide the authorized travel arrangement and the records required for its use. Closing a travel request establishes only what its completion evidence supports. [ADM.1](../Management%20DPF%20Suite/ORGANIZATION-ADMINISTRATION-PRINCIPLES-FRAMEWORK.md#adm1---frame-the-administrative-condition-needed-for-the-work) helps recover these boundaries when they are unclear.

Follow an actual or representative request through the work left to each participant, including failed attempts and informal help. Here the desk's estimate omits the engineer's search, repeated entry and correction time. [ADM.15](../Management%20DPF%20Suite/ORGANIZATION-ADMINISTRATION-PRINCIPLES-FRAMEWORK.md#adm15---judge-administrative-consequences) makes that displaced burden part of the comparison. Whoever pays for the portal may have different concerns from the engineer who uses it. Identify both concerns and who may decide the trade-off.

Suppose accounting also rejects the proposed booking arrangement because it does not establish which expense has already been reimbursed. Recover the protected claim, applicable rule and competent decision through [ADM.14](../Management%20DPF%20Suite/ORGANIZATION-ADMINISTRATION-PRINCIPLES-FRAMEWORK.md#adm14---connect-an-administrative-control-to-its-purpose-and-competent-decision). A requester who cannot design an adequate expense check needs a professional contribution. Give the accounting specialist the failed claim, intended travel use and candidate arrangement; ask for an admissible way to establish the claim, its evidence and treatment of an unknown prior payment. Obtain an actual assignment and return time for that design work. Merely forwarding the rejected form leaves the design unavailable.

A rule owner can settle interpretation or authorize a change within their authority. A qualified specialist can design the check; the platform provider can implement it. The same provider can supply several of these contributions when it has the capability and authority for each. The requesting engineer's need for speed does not supply the missing permission, and the specialist's valid objection does not by itself supply a workable alternative.


### Engineering.Reference:8.2 - Compare the support and engineering work together

Use [SYSE.24](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse24---choose-how-the-project-will-obtain-a-needed-engineering-result) to compare retaining current handling, self-service and a provider-supported arrangement. Include what remains with the company. In this example, the specialist has supplied a suitable checking procedure for each candidate. Its implementation and actual use still need to be established.

The following quantities are stipulated planning inputs, not measured service performance. Each accepted field job requires four engineer-hours for its technical work and travel, excluding the administrative effort shown below. The operation has 96 usable engineer-hours and twelve internal travel-desk hours for these jobs this month, after other commitments and required reserves. Those hours are suitably placed in the calendar for the described work. All three proposals assume the same technical work, permissions and rules for expenses.

| Arrangement for twenty jobs | Internal desk hours | Engineer administrative hours | Total engineer demand, including 80 technical/travel hours |
| --- | ---: | ---: | ---: |
| Current handling: 0.5 desk hour and 0.5 engineer hour per job | 10 | 10 | 90 |
| Self-service: 0.2 desk hour and 1 engineer hour per job | 4 | 20 | 100 |
| Supported service: 0.25 desk hour and 0.1 engineer hour per job | 5 | 2 | 82 |

Self-service frees six desk-hours but adds ten engineer-hours. It exceeds the engineer window by four hours and cannot support the twenty promised jobs on these assumptions. Desk and engineer hours are not interchangeable. A lower price or a favorable desk indicator cannot repair that shortfall. Return to a feasible arrangement, obtain qualified additional capacity under its real terms, or seek an authorized revision of the commitment.

The supported service needs a further six engineer-hours and two desk-hours to introduce it, including preparation, a representative trial and correction under the supplied plan. Its first-month demands are therefore 88 and seven hours. It fits the stated windows, with two fewer engineer-hours than current handling in that month. Later months could release eight engineer-hours on unchanged twenty-job demand. Include the provider's promised booking capacity, support and recovery in the arrangement; the internal table alone cannot establish those contributions.

[MA.1 and MA.2](../Management%20DPF%20Suite/MANAGEMENT-ACCOUNTING-PRINCIPLES-FRAMEWORK.md#ma1---build-the-resource-consumption-and-cost-model) construct the resource and supply account when it is missing. [OPS.10.2](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops102---construct-and-revise-a-feasible-deadline-schedule) is needed when particular deadlines, calendar gaps or shared people make the aggregate hours insufficient to settle feasibility. The example stipulates that the hours fit the calendar.


### Engineering.Reference:8.3 - Follow released capacity to money and its receiving use

Suppose salaries and existing travel payments stay unchanged. The supported service adds a setup payment of 300 and a fee of six per job, all payable before this month's work. [OPS.14](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops14---relate-throughput-cash-and-operating-consequences) compares the payments and receipts that change: 300 + 20 × 6 = **an additional payment of 420 this month if the offer is accepted**, with no additional receipt yet established. The released hours remain a capacity benefit; unchanged salary payments provide no cash saving.

The decision maker can judge whether the reduced burden and further usable capacity warrant that price. [FIN.2](../Management%20DPF%20Suite/CORPORATE-FINANCE-PRINCIPLES-FRAMEWORK.md#fin2---assess-liquidity-and-funding-needs-by-date) checks the dated whole cash position separately. If only 350 is available after other obligations and required reserves, the proposed payment has a gap of seventy. Obtain a permitted funding contribution or agreed payment terms before relying on the service. An account showing more funds in another company needs the party and transfer conditions explained by [FDM.2](../FINANCIAL-DOMAIN-MODELING-PRINCIPLES-FRAMEWORK.md#fdm2---choose-party-and-group-boundaries-for-financial-modeling); group ownership alone does not make those funds usable here.

Current handling still supplies the twenty jobs on the stated basis. Retaining it is a complete immediate decision if the additional benefit does not justify 420, or the required funding cannot be obtained. A conditional recommendation for the supported service names the unresolved benefit, funding or provider contribution.

Now change the receiving use. For the following month, assume two further jobs are offered. Each may be accepted separately, all other service conditions hold, and the provider can support twenty-two. Current handling would demand 22 × 4.5 = **99 engineer-hours**, exceeding 96. It can, however, support **twenty-one jobs with 94.5 engineer-hours and 10.5 desk-hours**, under the stipulated calendar. After introduction, the supported arrangement can serve all twenty-two with **90.2 engineer-hours and 5.5 desk-hours**. The choice therefore includes accepting one extra job under current handling.

If each additional accepted job brings 300 and requires sixty in additional materials, with all other payments and receipts unchanged, current handling of twenty-one adds **300 − 60 = 240** after collection against retaining twenty. Supported handling of twenty-two adds **600 − 120 − 22 × 6 = 348** on that same recurring basis. Its difference against current handling of twenty-one is therefore **108**, for one more accepted job while using 4.3 fewer engineer-hours and five fewer desk-hours. The provider fee applies to all twenty-two jobs; count it once. The offer, acceptance, material use and collection date remain premises of these results.

Before adoption, compare the whole proposed horizon. Only twenty jobs are available in month one, when introduction takes place. For month two, materials for additional jobs and the provider fee are payable before work; receipts for those jobs arrive in month three. All flows below are differences from retaining current handling of twenty jobs in both service months.

| Plan for months one and two | Extra payments in month one | Extra payments in month two | Extra receipts in month three | Net difference after collection |
| --- | ---: | ---: | ---: | ---: |
| Current handling: twenty, then twenty | 0 | 0 | 0 | 0 |
| Current handling: twenty, then twenty-one | 0 | 60 | 300 | +240 |
| Introduce supported handling: twenty, then twenty-two | 420 | 252 | 600 | −72 |

The supported plan pays **672 extra before collecting 600**, including setup once in the first month's 420. Against the feasible twenty-one-job plan, it pays **612 more before collecting 300 more**, giving **−312 after collection**. Recurring 108 describes the later monthly difference under continued twenty-two-job demand; it does not repay introduction within this horizon. The decision maker must judge whether the extra service and released capacity warrant this price, or retain current handling and accept only one extra job. Further demand needs its own basis.

Check funding for each plan by date. Current handling of twenty-one jobs requires authority and cash for sixty before month two's work. The supported plan requires 420 before month one and 252 before month two, after allowing for earlier payments. The 350 available for month one already falls short of 420. It can support a decision to decline the present proposal. To commit after changing the terms, establish that the payer has enough authorized funds at each cutoff. A confirmed lower bound can cover the later 252 even if the exact balance is unknown. Include any new financing charge or changed payment term in the comparison.

Once setup has been paid, a later continuation decision considers the future differences still avoidable; preserve the historical payment in the account of the original adoption.


### Engineering.Reference:8.4 - Establish provision and revise the contribution that fails

If the supported arrangement is selected, use its real permissions, funding and provider agreement to implement the handling instruction. [ADM.5 and ADM.11](../Management%20DPF%20Suite/ORGANIZATION-ADMINISTRATION-PRINCIPLES-FRAMEWORK.md#adm5---design-reusable-instructions-for-administrative-requests) connect request, qualified checking, decision, provider action, recipient use and recovery. If introducing it changes organizational responsibility or authority, [OCE.4 through OCE.6](../Management%20DPF%20Suite/ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce4---design-an-organizations-contribution-architecture) supply that design and establishment. Existing adequate assignments can be used directly.

Try a complete supported journey and its receiving field job, as well as the consequential failed-check or unknown-payment case. Determine whether the engineer receives usable provision and whether the promised work can proceed with the stated help. Reconcile a payment's actual effect before a potentially duplicate action through [FDM.4](../FINANCIAL-DOMAIN-MODELING-PRINCIPLES-FRAMEWORK.md#fdm4---establish-what-a-financial-action-changed) or ADM.10. Keep earlier journeys and unsettled claims under their applicable terms through [ADM.16](../Management%20DPF%20Suite/ORGANIZATION-ADMINISTRATION-PRINCIPLES-FRAMEWORK.md#adm16---decide-whether-and-how-to-change-an-administrative-arrangement-without-losing-open-cases).

Compare observed work, failures and payments with the premises used. How much of the introduction work falls in the twenty-two-job month? The planned jobs leave 96 − 90.2 = 5.8 engineer-hours free. More than 5.8 hours of introduction in that month exceeds the available capacity. All six hours would bring the total to **96.2**. Return the timing, qualified support or commitment decision; keep the valid expense procedure. If the provider can support only twenty bookings, resolve that provider limit before promising twenty-two, even though internal hours fit. If receipts move, revise funding and the comparison horizon. A successful journey with failed technical service instead returns to the relevant engineering question.

The same inquiry can help a software team whose new deployment tools move infrastructure work onto developers. Recover the developers' actual support burden and compare retaining the tools, improving a shared platform or obtaining a service, including the work required to support the platform itself. The technical evidence changes: configuration, release, recovery and service reliability must be established by the applicable engineering methods. The [CNCF Platforms White Paper](https://tag-app-delivery.cncf.io/whitepapers/platforms/) develops that software-specific provider/user relationship.

Finish when the responsible participants can choose and perform the next supported action, or when the precise contribution preventing it is identified. Return a changed rule to its competent owner, changed workload to the resource arrangement, and changed payments to the financial account. This lets a repair improve the whole work without concealing the new difficulty it creates.


## Engineering.Reference:9 - How can two archive services share staff without losing their commitments?

In this constructed case, a public archive must decide how to allocate work for the next two weeks. Central copy-search assignments and local reference requests use the same archivists. The pilot's central-priority rule permits interruptions of local work. One proposal retains central coordination but replaces automatic interruption with confirmed search intervals.

**Use [Coordinate Interacting Operating Structures (OPS.11)](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops11---coordinate-interacting-operating-structures) for the proposed allocation.** Copy delivery also needs a branch specialist's check; allocating search time does not allocate that checking time. The director must decide the arrangement, the participants must confirm their assignments, and both services must receive the resulting allocation. Use [OCE.14](../Management%20DPF%20Suite/ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce14---decide-whether-and-how-to-revise-the-organization-from-qualified-results) for the organizational revision itself.

A qualified specialist has supplied the professional procedure for checking a copy's suitability and whether it may be supplied. The archive promises a suitable copy or a substantive response identifying the missing input or permission. The service owner counts a request as late when its promised deadline passes before the required result is delivered; unfinished requests past that deadline count too. After correction, both four-week windows include every eligible request.

| Service | Four weeks before the pilot | Four-week pilot, corrected population |
| --- | --- | --- |
| Copy requests late under the supplied counting rule | 20 of 80: 25% | 28 of 100: 28% |
| Local reference requests late under the same service's counting rule | 3 of 40: 7.5% | 8 of 40: 20% |

Both proportions worsened; the observations do not establish why. The first pilot export showed 8 late copy requests out of 80; it omitted twenty other eligible requests, all late and unfinished at the window's end. Recover their current state before planning: some may have since finished. Any remaining obligations retain their original dates and required results. [OCE.13](../Management%20DPF%20Suite/ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce13---observe-and-compare-organization-change-consequences) supports the consequence comparison; OPS.8 needs the present waiting population.

For the limited-interval proposal, use OPS.8 to define a search-ready queue. A request enters it when a capable archivist has the inputs, access and permission needed for its next search. The proposed release rule sends an eligible search into a confirmed interval and orders eligible work by the authorized priority rule. Requests awaiting an input remain visible with the missing contribution and their original waiting time. A search can be ready before its copy-checking result exists; the release rule calls for checking the copy before supplying it. Compare this rule with central dispatch that interrupts local work, including what each leaves waiting in both services. A protective buffer amount would require evidence about replenishment and the loss it should prevent; the case supplies no such amount.

Three archivists each have two free search hours a week for the next fortnight. OPS.10 gives a useful first bound: the proposed allocations offer at most twelve search hours in total, subject to confirmation. Search load above twelve hours cannot fit those allocations. Load at or below twelve still needs a timetable that respects readiness and individual windows, plus the checking and completion work. Ask the service owner for the remaining work by request, the usable intervals and the burden of interruptions, recovery and transition. No deadline probability follows from these totals or the lateness percentages. Even with the capacity limit established, the archive still owes the promised professional answer.

Seven interruptions were recorded. If the proposed change is justified as a remedy for delay, OPS.9 asks whether interruption and recovery are the limiting mechanism, rather than, for example, a heavier request mix using the available service windows. Request representative histories connecting readiness, interruptions and restarts, work performed, checking and delivery, together with the resource calendars and the time and skills each request takes. The histories should show whether otherwise ready requests lose usable intervals to interruption and restart, or whether their required work exceeds those windows even without such losses. Return a supported mechanism, a combination of mechanisms, or the next discriminating observation. The aggregate rates alone leave that diagnosis open.

The operating return is therefore a proposed release rule, a conditional twelve-hour search ceiling, and a request for the workload, timetable and checking allocation needed to compare the two arrangements. Existing local commitments and the unfinished copy obligations stay in that comparison. The pilot permission ends on Friday; a further two-week arrangement requires the director's decision and confirmed assignments. Base the proposal's justification on the corrected lateness figures: the recorded share of late cases increased in each service. The cause remains unresolved.

Once the applicable policy and resource basis are adequate, OPS.5–OPS.7 can answer the narrower admission, case-continuation and priority questions. After authorized use, compare all responses due from both services with the results, deadlines and delivery events they promised. Include a timely substantive response when it meets the terms and a late request still awaiting its response.


## Engineering.Reference:10 - Can we recommend a repair before it is ready to begin?

Yes, when the evidence supports the recommendation even though a condition for performing it is still missing. In the [constructed PS17 application (MNT — Cross-Pattern Applications)](MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#cross-pattern-applications), the requested result is a bearing-replacement recommendation. [Diagnose Condition and Choose a Maintenance Response (MNT.6)](MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt6---diagnose-condition-and-choose-a-maintenance-response) compares the supported responses. [Prepare Maintenance Service Capability, Spares, Tools, and Authority (MNT.5)](MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt5---prepare-maintenance-service-capability-spares-tools-and-authority) identifies the missing specialist return on the spare's applicability. The planner can give the recommendation now. Before replacement can begin, the specialist needs to confirm that the spare qualifies for this use.

If intervention is then selected and the applicability return arrives, [Coordinate Maintenance Intervention and Continuing Operation (MNT.7)](MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt7---coordinate-maintenance-intervention-and-continuing-operation) uses the operating-capacity result supplied in the case. [Qualify Capacity under Variability (OPS.10)](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops10---qualify-operating-capacity-under-variability) explains how such an operating contribution is obtained when it is needed. The case's four-hour reduced-capacity allowance is distinct from the two-day lower-duty bridge that meets full present demand. The constructed whole-outage plan uses 225 of 240 minutes, including testing and hand-back. Changed demand or delay can defeat that fit.

The selected work proceeds only under the applicable protection and permission described in [Isolate, Make Safe, and Authorize the Maintenance Intervention (MNT.8)](MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt8---isolate-make-safe-and-authorize-the-maintenance-intervention). The maintenance team uses [Perform and Record the Maintenance Intervention (MNT.9)](MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt9---perform-and-record-the-maintenance-intervention) to record what it did and the resulting configuration. With [Verify Restored Functioning after Maintenance (MNT.10)](MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt10---verify-restored-functioning-after-maintenance) the verifier checks whether the train can perform the agreed duty. Use [Hand Back and Authorize Resumed Use after Maintenance, with Certification Where Required (MNT.11)](MAINTENANCE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mnt11---hand-back-and-authorize-resumed-use-after-maintenance-with-certification-where-required) to establish who has control and which uses the operator has authorized. If the request ends with the recommendation, the planner can stop there. The likelihood of recurrence over the longer term remains open.

A further example shows how to reuse that evidence in another project. In [SYSE.Application §1](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syseapplication1---app-syse-01--navigation-walkthrough-release-a-vibration-control-change-for-a-district-heating-pump-station) the operator is considering a change to the whole station. The maintenance test concerns the pump train in configuration C42 at its immediate duty. To use that result, identify the train in the proposed station configuration PS17-C42 and check whether its state and duty still match. To advise on heat delivery, follow the effect of the proposed control change through the network to the users. Reopen only the conclusions that depend on what has changed.


## Engineering.Reference:11 - How do we recommend a development direction?

An engineer asks what to develop next; a company asks which capability to build; a programme author asks what participants should learn within a limited time. Each needs advice about development, but the facts and methods that make an option feasible differ.

For advice to a developing person or organization, use [PSDA.19](../DECISION-DESIGN-PRINCIPLES-FRAMEWORK.md#psda19---bound-the-development-direction-advising-engagement) when the advising relationship needs qualification. Establish what the recipient needs from the advice and which questions the adviser is competent to answer. Respect the applicable terms for participation, access and use of information, and obtain any required consent. A factual assessment or a supported recommendation can answer the request. If a choice or commitment is required, establish who holds it. Use suitable existing terms directly. For advice to a programme author, use [PSDA.11](../DECISION-DESIGN-PRINCIPLES-FRAMEWORK.md#psda11---bound-the-decision-support-engagement-and-authority-boundary) and the programme-design case below where the engagement needs clarification. Use Decision Design’s problem-structuring methods if disagreement or an inadequate formulation prevents useful advice.

If useful opportunities have not yet been formed, enter [Core's opportunity-construction Methods (FPF C.40.OCN)](../../FPF-Spec.md#c40ocn---construct-a-bounded-opportunity). [FPF C.40.OI](../../FPF-Spec.md#c40oi---bound-an-opportunity-inquiry) bounds the inquiry; the later construction patterns help characterize the subject, search neighboring possibilities, identify a worthwhile contribution, construct directions with their supports and test joint reachability. Start at the first missing result and stop when it is useful. This branch can be used independently of an advising engagement.

If the available evidence answers the request, return the finding. If a question remains, use the relevant specialist facts in the table to answer it.

| Developing subject | Examples of needed contributions |
| --- | --- |
| A person | Evidence about representative later work, present limits, feasible development Methods, support, assessment and transfer. This Reference uses HCD's demand, diagnosis, profile and programme-design contributions; other human-development results come from the separate HCD publication under their own Methods. |
| An organization | The intended contribution, strategy and operating conditions, and a comparison of organizational arrangements. OCE.8 is useful once the result to obtain is sufficiently established. |
| An AI or mixed performing arrangement | Evaluation of the relevant configuration and task, access and integration conditions, oversight, safety and evidence about actual performance. Obtain these from the appropriate technical practice. |

Use the Decision Design Methods that fit the remaining question. [PSDA.6](../DECISION-DESIGN-PRINCIPLES-FRAMEWORK.md#psda6---represent-values-and-trade-offs) addresses values and protected conditions. [PSDA.7](../DECISION-DESIGN-PRINCIPLES-FRAMEWORK.md#psda7---represent-decision-relevant-uncertainty-and-evidence-limits) addresses consequential uncertainty. [PSDA.8](../DECISION-DESIGN-PRINCIPLES-FRAMEWORK.md#psda8---compare-consequences-of-decision-alternatives) supports comparison of consequences. [PSDA.9](../DECISION-DESIGN-PRINCIPLES-FRAMEWORK.md#psda9---test-robustness-and-sensitivity-of-decision-alternatives-and-their-comparison) supports testing which conclusions hold when assumptions change. If a recommendation is requested, use [PSDA.14](../DECISION-DESIGN-PRINCIPLES-FRAMEWORK.md#psda14---prepare-and-return-a-decision-support-recommendation) to prepare the recommendation the evidence supports. Use [PSDA.15](../DECISION-DESIGN-PRINCIPLES-FRAMEWORK.md#psda15---arrange-decision-follow-up-or-reassess-advice-after-a-change) to establish what earlier advice relied on, assess whether it holds under the conditions in question or arrange follow-up when needed.

When a premise of a constructed opportunity changes, use [FPF C.40.RQ](../../FPF-Spec.md#c40rq---requalify-changed-opportunities) to identify and requalify the affected uses. PSDA.15 remains the return for affected advice. Keep the still-supported inputs and independent conclusions.

For a four-month development programme, for example, establish the later work participants should perform, their starting abilities, available practice and support, and the opportunity cost. Compare plausible programmes and other interventions on that basis. A named budget or a list of interesting topics is not enough to justify the learning design; the programme needs its own practice, assessment and transfer methods.

Return the requested finding or recommendation to its intended recipient. If their decision is required, identify what they can decide. A recipient preparing a proposal for another authority can use the advice within that role. Missing evidence about one option can limit that option while a supported alternative remains usable. If a further observation could improve the answer enough to justify its cost, explain what it would establish and whether it is proposed or has already been obtained.


### Engineering.Reference:11.1 - Pursue a personal development aim while shared work continues

A person may want to develop while a team needs reliable work now. Connect the desired contribution to its receiving use, the work and support that can obtain it, and an observation that can still change the next action. If the contribution is unsettled, [STR.5](../Management%20DPF%20Suite/STRATEGY-PRINCIPLES-FRAMEWORK.md#str5---generate-strategic-directions) helps relate personal interests, attainable capability and sustaining resources to a real receiving situation. A course or role title is a lead to examine.

Keep the person's continuing aim, the team's promised result and the observation of each distinct. The aim can remain useful while a practice task, milestone or way of observing it changes. [STR.11](../Management%20DPF%20Suite/STRATEGY-PRINCIPLES-FRAMEWORK.md#str11---select-strategy-portfolio-commitments-and-assumptions) bounds the actual choice and commitment; [STR.14](../Management%20DPF%20Suite/STRATEGY-PRINCIPLES-FRAMEWORK.md#str14---reconcile-simultaneous-strategic-work-across-horizons-and-scales) compares arrangements when practice, support and ongoing work compete for the same people or time. When correcting one allocation is sufficient, the holder of the relevant authority can resolve that question without revising the overall strategy.

[GOALS.6](../Management%20DPF%20Suite/GOAL-CONSTRUCTION-AND-REGULATION-PRINCIPLES-FRAMEWORK.md#goals6---make-a-professional-goal-workable-for-the-person-pursuing-it) develops the person’s relation to the goal, feasible pursuit and reconsideration. [GOALS.3](../Management%20DPF%20Suite/GOAL-CONSTRUCTION-AND-REGULATION-PRINCIPLES-FRAMEWORK.md#goals3---make-a-goal-set-feasible-across-commitments-and-shared-capacity) reconciles this pursuit with other commitments and shared support. The relevant human capability method supplies the learning operations and evidence when acquiring a capability is part of the goal.

In this constructed case, Lena wants to learn to diagnose difficult software incidents. Her team needs the next responder to receive enough current evidence to continue an investigation without repeating completed work, while maintaining its customer-response commitments. Counting closed tickets establishes neither result.

The proposed first increment uses a selected family of routine incidents. Lena is to choose the next discriminating check and explain its grounds; a qualified colleague is to give feedback; the receiving responder is to continue from the returned account. This prepares one operation relevant to Lena's larger aim. Unfamiliar difficult incidents need their own learning and evidence.

The participants compare continued ordinary handling, supported practice and obtaining the diagnosis directly from the qualified colleague. Direct help can preserve service without supplying the personal learning result. The proposed allocation substitutes practice and colleague time for scheduled internal documentation work. Compare the value of that learning and support with the work it displaces. It uses working hours; Lena retains the choice about her discretionary time.

Under the case's assumptions, Lena, the colleague and the receiving responder accept the arrangement, and the manager makes the allocation effective. The allowed feedback is part of the intended performance conditions. Their agreement and allocated time make the attempt possible; actual attempts must establish what Lena can do with that support.

At the first selected handover, the next responder examines whether the returned evidence supports the next action. Lena receives feedback on her reasoning. The regular discussion occurs before the next work allocation so that it can change practice or support. [OPS.13](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops13---align-commitments-resources-and-service-outcomes), section 4.5, chooses observation timing from the time needed to detect, convey, decide and remedy before the last useful response. A threatened customer response or lost provider availability is signalled before the dependent work, without waiting for the regular discussion. Existing incident handling remains in force.

Now suppose Lena's closed-ticket count rises while the next responder must repeat the investigation. Inspect the returned accounts with that responder. In the stipulated episode, closing at transfer counted a ticket as finished although the promised service required an actionable investigation return. Restore that completion meaning and correct the affected work and comparison. [OCE.13](../Management%20DPF%20Suite/ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce13---observe-and-compare-organization-change-consequences) asks whose result or transferred burden the local score omitted. This episode supports that bounded correction; it does not establish the overall causal effect of the learning arrangement.

A corrected description can leave the conflict intact. If Lena's assigned closure target leaves no time for the promised diagnostic return, the manager and receiving service owner must change the allocation or reconcile the commitments. If evaluation still rewards closure at transfer, its responsible holder must reconcile that criterion with the receiving result. [OCE.14](../Management%20DPF%20Suite/ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce14---decide-whether-and-how-to-revise-the-organization-from-qualified-results) helps compare the needed relation changes and make an authorized revision effective. Include the cost of reducing another contribution in that comparison. Coaching Lena to work faster or adding a dashboard would leave these incompatible demands in place.

Different observations require different work:

- **The qualified colleague becomes unavailable.** Obtain an available qualified substitute, change the practice scope and allocation, or defer supported practice while maintaining service. To continue supported practice, arrange feedback from an available provider. More frequent reporting cannot replace that feedback.
- **Feedback is available, but Lena cannot yet distinguish the relevant causes.** Use [HCD.9](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd9---perform-deliberate-practice-with-feedback): retain her first explanation and the help she used, give feedback about the missing distinction, obtain her correction, and try a changed comparable incident. Judge the observed action under its actual assistance conditions. A colleague's replacement answer can preserve service while leaving Lena's correction unobserved.
- **Later observations establish that these routine incidents no longer need the proposed diagnostic contribution.** Return the changed receiving use to STR.5 and [STR.12](../Management%20DPF%20Suite/STRATEGY-PRINCIPLES-FRAMEWORK.md#str12---observe-signals-to-continue-or-reconsider-strategic-direction-and-commitments). Reconsider the development aim and funded practice on that basis, including Lena's other intended uses. The manager decides the work allocation; Lena chooses which personal interests to retain.

An objective describes what is wanted; a forecast says what is expected under stated conditions; a commitment binds its participants. OPS.13 keeps the existing customer obligation in force until its holders revise it. STR.12 distinguishes a warning, a reason to reconsider and an already authorized response. A goal's horizon, a conversation's rhythm, an observation window and the moment at which action must change can therefore differ.

Continue the arrangement while its purpose and conditions remain supported. Reopen the contribution that the observation challenges: the account of the work, a performed action, learning or support, evaluation, an obligation, or the direction itself. Check that the revision fits the joint work and its continuing commitments. A local correction can finish this question without reconstructing every goal.



### Engineering.Reference:11.2 - Recommend a programme before the learners are known

Start with [PSDA.11](../DECISION-DESIGN-PRINCIPLES-FRAMEWORK.md#psda11---bound-the-decision-support-engagement-and-authority-boundary): the present recipient is the programme author, and the decision concerns a learning product for a future audience. Use [HCD.28](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd28---construct-and-revise-a-whole-learning-product-for-a-future-audience) when whole-product variants need construction or revision. It connects subject content, practice, material and support under the audience and resource conditions.

In this planning example, two modules aim to help future engineers and managers first analyse an unfamiliar work problem, then also deliver and verify a bounded engineering or organizational change. The design allows 34 weeks and 340 participant hours, including assessment, feedback and retries. Teaching capacity is a separate 240 hours for twelve participants; producing the materials requires its own resources.

Three compositions remain under consideration. A emphasizes general methods, B emphasizes domain practice, and C combines both. C has detailed topics and cases; A and B are still outlines. Use the developed C and ask a qualified learning-product designer, with the necessary domain specialists, for the smallest comparable fragments of A and B. The request should identify:

- the shared outcomes and assumptions about entry performance;
- which methods participants must be able to select and use independently, which details they may retrieve, what controlled AI help is allowed, and which results need a specialist;
- representative practice, feedback, assessment, retention and transfer conditions; and
- participant time, teaching support and other resources, including what any added work would replace.

Use [PSDA.6](../DECISION-DESIGN-PRINCIPLES-FRAMEWORK.md#psda6---represent-values-and-trade-offs) through [PSDA.14](../DECISION-DESIGN-PRINCIPLES-FRAMEWORK.md#psda14---prepare-and-return-a-decision-support-recommendation) for the comparison and advice questions that remain. C's detail makes it a useful starting design; its advantage over A or B still needs a comparison on those common grounds.

If participant time falls to six hours a week, the new allowance is 204 hours. Determine the participant work each design actually requires to achieve both outcomes, including assessment, feedback and retries. Check when the work must occur. Required sessions and individual work must fit in each of the 34 six-hour weeks as well as the total allowance. If the design can deliver both intended outcomes on that schedule, the new time restriction alone need not disqualify it. A design requiring 340 hours needs a net reduction of at least 136 hours, with an account of how participants will still learn to do the work. An outline with unknown demands on participant time leaves its feasibility open. Keep teaching time and production resources in their own accounts.

The author can receive advice about further design now. Because future learners are not yet identified, HCD.2 returns a learning-product design request. HCD.28 guides that design work for the audience. Once a particular participant's later Work, starting performance or profile, support conditions, feasible programme candidates, and finite resources are known, HCD.2 can compare those candidates for that person; an authorized chooser still makes the programme choice. Decision Design remains available for the author's present A/B/C comparison and advice. Launch, actual learning, retention and transfer need their respective decisions and evidence.


## Engineering.Reference:12 - Should we scale a partner dance event after one successful showcase?

A salsa team has an exciting rehearsed showcase and is considering a larger festival slot. The intended use is social dance among unfamiliar partners.

**Use [MDPE.7](../MUSIC-AND-DANCE-PRACTICE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mdpe7---choose-the-next-music-or-dance-development-work) to choose the team's next development work.** State the decision, who is entitled to make it, useful alternatives, criteria, constraints and evidence. The showcase gives evidence about rehearsed performance. For the larger slot, establish whether the team can sustain social dance with unfamiliar partners at the proposed size. Earlier work under comparable conditions may already answer that question. Identify the remaining uncertainty before commissioning a trial.

The [social dance and live music worked application (MDPE.Application:1)](../MUSIC-AND-DANCE-PRACTICE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mdpeapplication1---a-constructed-social-dance-and-live-music-development-decision) combines characterization, practice architecture, support testing, observation and choice. Its team selects an unfamiliar-partner trial and defers the larger slot. The one-month duration belongs to that example's circumstances.

If this team chooses a probe, arrange the permitted observation with the intended participants, partners and support conditions. Record failures as well as successes, then use the observations in the transfer and scale decision.

| A further question | Method or result to use |
| --- | --- |
| Should the teaching or coordination method change? | [FPF C.39.MF](../../FPF-Spec.md#c39mf---choose-and-reopen-a-method-development-focus) identifies the method; [FPF A.3.1.WT](../../FPF-Spec.md#a31wt---design-and-interpret-a-method-work-trial) and [FPF A.3.1.FT](../../FPF-Spec.md#a31ft---qualify-method-fit-and-transfer) support a representative trial and fit or transfer conclusion. |
| Is the floor, sound setup or other support system limiting the event? | Use Systems Engineering for the support-system decision and its configuration and use conditions. |
| Can another group reproduce the practice, or can it continue over time? | Use MDPE.17–.19 for receiving and continuation. For a rhythmic capability claim, [Test Transfer, Retention, and Support Dependence of Rhythmic Capability (RHY.13)](../EMBODIED-RHYTHMICS-PRINCIPLES-FRAMEWORK.md#rhy13---test-transfer-retention-and-support-dependence-of-rhythmic-capability) selects the support, transfer or retention question the claim requires; delayed reproduction is required only when that is the claim to establish. |
| Does one person's capability need development? | Identify the person and later work, obtain a supported target, compare development alternatives and specify the transfer test. This Reference uses HCD's demand, diagnosis and profile contributions; the separate complete HCD publication supplies further Methods under their own entry conditions. |
| Is the cause specifically in physical rhythm, perceived rhythm or bodily coordination? | [Locate the Rhythmic Difficulty in a Performed Activity (RHY.1)](../EMBODIED-RHYTHMICS-PRINCIPLES-FRAMEWORK.md#rhy1---locate-the-rhythmic-difficulty-in-a-performed-activity) localizes the difficulty; RHY.4 distinguishes timing events and RHY.14 supplies the observation the choice needs. |
| Can the organization commit to the event? | Assess the relevant operating, safety and financial conditions and the authority to commit. A conclusive incompatibility can settle the assessment. If commitment itself is requested, obtain the authorized decision. OPS.5–OPS.7 answer narrower operating questions; wider event planning needs its own method. |

The team can make its next choice through MDPE.7. Add another contribution when the case raises its question.


## Engineering.Reference:13 - What does an engineer need to develop for future release work?

An engineer will take part in release work in the next quarter. The work may require challenging AI output, tracing configuration impacts, recognizing critical errors and coordinating specialists across unfamiliar physical and software variants. What should the engineer develop?

**Start with the future work, then establish what the evidence can tell you about its demands, access and the engineer’s current ability.** The case uses demand, diagnosis and profile Methods from the [Human Capability Development DPF (HCD — Table of Contents)](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#table-of-contents). It does not yet provide enough evidence to select a development target.

HCD.1 relates the anticipated demand to the work conditions and the decision being considered. Representative cases can test it before the future release work occurs. HCD.3 helps distinguish a changeable capability, misconception or behaviour from a demand outside the intended capability envelope, an unsuitable method, a tool or support failure, an assignment or authority problem, an organizational limit, or a missing specialist contribution. Check also whether the person can access the needed support and apply an existing ability under these conditions. Use an existing assignment, access rule or observation when it settles the next choice. If different plausible causes still call for different actions, choose a safe observation that distinguishes them. Medical diagnosis and intervention require the relevant qualified practice.

HCD.4 compares current and target capabilities across simultaneous work. Preserve evidence for each claim, critical-error limits, support conditions, uncertainty, interfaces, trade-offs and the engineer's participation. A profile choice also needs the actual alternatives, beliefs about consequences, comparison and choice rules, and the authority to make the choice. When an inquiry alternative is live, assess its feasibility, cost and possible contribution to that choice. Keep any inquiry reason or limitation needed by the choice or its recipient in the same result.

| The conclusion you want to support | Evidence it needs |
| --- | --- |
| “This release work occurred.” | Evidence of that release operation on the relevant configuration within the stated period. To attribute it to a particular performer or Method, establish that additional fact. |
| “That occurrence produced this result or consequence.” | The result or a supported result claim connected to the occurrence. |
| A conclusion that depends on a work record | A record connected to the occurrence and result. Other conclusions may use adequate direct observations. |
| Current demand, a constraint on performance, or a current capability profile | For demand, establish what work will be required and when. An assignment or access rule can already establish a need or an obstacle. For the engineer’s capability, use evidence of their own performance under relevant conditions, including permitted assistance, unfamiliar work where needed, and available results from specialists. Seek another observation when it can settle a remaining question. |

Select a target when there are adequate grounds for it across the causes still possible. Seek further evidence when the unresolved difference could change the target or an explanation the recipient requires. Select a profile when the evidence and authority suffice for that choice. Programme design and claims about training effectiveness or achieved capability need their own methods and evidence.


## Engineering.Reference:14 - How can AP242 and QIF answer one configuration-bound inspection question?

In this constructed case a quality engineer asks which QIF inspection plan and result concern feature `F` in released product-definition revision and configuration `R` at effectivity `E`. An existing answer can finish this lookup if its grounds cover that feature and configuration. Suppose the engineer also needs a repeatable way to obtain the answer when the applicable plan or inspection record changes. The following construction shows how to choose the meanings and relations that must survive that change. The two source models can remain separate.

**Establish what the engineer must be able to use.** [SIE.1](SEMANTIC-INTEGRATION-ENGINEERING-PRINCIPLES-FRAMEWORK.md#sie1---bound-the-receiving-use-and-semantic-contract) helps establish the required answer, revision, configuration, effectivity, freshness and source authority. Agree how the engineer can act if an observation is missing, stale or tied to a different feature. Use an existing agreement where it already answers those questions. Select the rows and trace the query must return from those conditions. The responsible engineering and quality participants determine the released configuration, plan applicability and inspection acceptance within their authority.

Build only the semantic premises and returns the query consumes:

| Contribution | Result needed for the query |
| --- | --- |
| [Recover and Qualify Source Semantics and Authority (SIE.2)](SEMANTIC-INTEGRATION-ENGINEERING-PRINCIPLES-FRAMEWORK.md#sie2---recover-and-qualify-source-semantics-and-authority) | Inventory AP242:2025 edition 4, the applicable ISO 23952:2020 QIF carrier/profile, source-local feature, characteristic, plan, result, configuration and effectivity meanings, identifiers, owners, access and unresolved extensions. |
| [Judge Cross-Source Correspondences and Their Permitted Uses (SIE.4)](SEMANTIC-INTEGRATION-ENGINEERING-PRINCIPLES-FRAMEWORK.md#sie4---judge-cross-source-correspondences-and-their-permitted-uses) | Record directional correspondences for product feature, inspection characteristic, plan applicability, configuration and result relations. Separate the plan’s assignment of a characteristic to a feature from two records denoting the same feature. A complete governing plan can establish absence of an assignment. With an incomplete plan the assignment may remain open. |
| [Resolve Cross-Source Identity without Erasing Identifier Authority (SIE.5)](SEMANTIC-INTEGRATION-ENGINEERING-PRINCIPLES-FRAMEWORK.md#sie5---resolve-cross-source-identity-without-erasing-identifier-authority) | Use the issuers’ assignments or governing rules to determine which descriptions designate the same feature at the required revision, configuration and effectivity. Preserve both identifiers. A characteristic can concern a feature, and a result can report its inspection. |
| [Fuse Source-Qualified Claims without Erasing Conflict (SIE.6)](SEMANTIC-INTEGRATION-ENGINEERING-PRINCIPLES-FRAMEWORK.md#sie6---fuse-source-qualified-claims-without-erasing-conflict) | Compose AP242 definition/effectivity claims and QIF plan/result claims with source, interval, authority and conflict branches preserved. |
| [Specify Semantic Extraction and Transformation Mappings (SIE.7)](SEMANTIC-INTEGRATION-ENGINEERING-PRINCIPLES-FRAMEWORK.md#sie7---specify-semantic-extraction-and-transformation-mappings) | Specify executable rules that select the named released configuration, use only accepted endpoint relations, preserve identifiers, reject unsupported joins and trace every output row to its premises. |
| [Choose Virtual, Materialized, or Hybrid Semantic Realization (SIE.8)](SEMANTIC-INTEGRATION-ENGINEERING-PRINCIPLES-FRAMEWORK.md#sie8---choose-virtual-materialized-or-hybrid-semantic-realization) and [Connect a Receiving Use through a Semantic Interface (SIE.9)](SEMANTIC-INTEGRATION-ENGINEERING-PRINCIPLES-FRAMEWORK.md#sie9---connect-a-receiving-use-through-a-semantic-interface) | Choose a virtual, materialized or hybrid realization from freshness, access, latency, provenance and recovery needs. Return matched, unmatched, incompatible, stale and source-error branches with their interpretations and provenance. |
| [Validate a Semantic Integration Result for Its Receiving Use (SIE.10)](SEMANTIC-INTEGRATION-ENGINEERING-PRINCIPLES-FRAMEWORK.md#sie10---validate-a-semantic-integration-result-for-its-receiving-use) | For this lookup, check the source evidence and every relation on which the returned answer depends. For the repeatable query, establish how it selects the applicable plan and observations after each permitted change and how the engineer can recognize a result whose grounds have expired. Test a disputed mapping or response where the test can decide whether it meets those conditions. |

Return the supported plan and inspection results for `R`, `F` and `E` with the sources that establish the connection. A complete report needs coverage of the required plan and observations. If an unresolved local AP242 extension affects one feature class, identify the affected rows and send that question to its owner. A known blocking observation can already decide a narrower question for the release authority. For the repeatable query, also supply the selection and mapping rules and the conditions under which the engineer can continue to use them. For example, suppose a local plan keeps its identifier but reassigns an inspection characteristic from `F` to a different feature as of `E`. Select the version effective for `R` at `E` and check the feature assignment for that characteristic. An earlier observation made under the old assignment still concerns `F` under its original assignment. Matching the plan identifier alone cannot make that observation a result for the new assignment. Return any other applicable observations for `F` and report an absent, unresolved or conflicting assignment in time for the engineer to act. The engineer can then use the procedure on the next revision within its stated conditions.

Pass the supported semantic conclusions to the engineering and quality functions that need them for their decisions. The responsible participants decide on configuration, plan approval and inspection acceptance within their respective authority and under the applicable criteria. For an actual installation, establish the applicable sources, configuration, implementation and records to the extent the receiving question requires. Perform any agreed test on its terms. For claims still open, obtain the evidence the decision needs. To report a particular query or inspection as performed, establish that event.


## Engineering.Reference:15 - Can protective review work with the capacity we have?

A service uses an automated method whose outputs can contain errors. In this constructed case, its operators are considering fewer automated runs and a review of the remaining results. The question is whether the combined action can reduce erroneous deliveries without consuming capacity needed for other work. All rates and times below are stipulated for the example, not measured performance.

[DTM.1](../DEFENSE-AND-TRANSMISSION-MODELING-DPF.md#dtm1---distinguish-dependence-cooperation-and-parasitic-use) separates dependence on automation from its useful and harmful consequences. Reducing its use must preserve the required service; an error count alone cannot establish that. [DTM.8](../DEFENSE-AND-TRANSMISSION-MODELING-DPF.md#dtm8---compare-protective-actions-against-continuing-or-spreading-activity-by-target-and-remaining-effects) then separates reducing established activity from intercepting its consequences.

After halving the original 200 runs, 100 remain per week. With a 0.25 error probability, they generate 25 expected errors. Assume that each detected error is kept out of delivery; any needed replacement result must be supplied separately. Reviewing all 100 results with 80% detection would leave 5 expected erroneous deliveries. This conclusion requires that capacity and detection performance be available together.

Suppose each review requires two minutes and the reviewers have only 100 usable minutes after their other commitments. [Qualify Operating Capacity Under Variability (OPS.10)](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops10---qualify-operating-capacity-under-variability) exposes a necessary capacity bound: at most 50 reviews fit, even before variability, rework or additional constraints. Even if all 50 reviews can be completed, uniform selection and the same conditional detection rate would remove 50 × 0.25 × 0.8 = 10 expected errors, leaving 15. With at most 50 uniformly selected reviews, at least 15 erroneous deliveries remain in expectation. To judge a targeted review, establish what the reviewers know before selection and the error and detection rates in the cases they can select. For example, if a known group of 50 accounts for all 25 expected errors and detection there is 80%, reviewing that group leaves five expected errors within the same capacity.

The next move depends on what can change. [Reconcile Simultaneous Operating Work Across Cases and Scales (OPS.19)](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops19---reconcile-simultaneous-operating-work-across-cases-and-scales) compares obtaining more usable capacity, changing admission or retaining another arrangement while preserving other commitments. Those responsible for the service specify the required output and decide what consequences are acceptable. If reviews create delay, consume learning opportunities or change subsequent behavior, [DTM.9](../DEFENSE-AND-TRANSMISSION-MODELING-DPF.md#dtm9---model-damage-and-feedback-from-protective-responses-to-continuing-or-spreading-activity) adds those effects when they can change the choice.

Reading an output, detecting a fault and protecting the service can be constituent contributions to the same review work. Operating coordination also considers other work that competes for those minutes. For the review Method, establish which operations its construction requires. To account for yesterday’s review, identify which performances constituted that Work. Other jobs can draw on the same reviewers’ time. A plan to add reviews establishes neither the needed capability nor the later effect; evidence about the error and detection mechanisms can require returning to the subject model.


## Engineering.Reference:16 - Learn to recover and change a way of working

Use this practice when you know your own work and want to learn how to explain, compare and change its method. You will work from short records, propose a way for another team to work, and revise it when a condition changes. You need to be able to read the records and do simple arithmetic; a calculator is welcome. The exercises use constructed workshop and editorial records. This section supplies the facts you need.

For each attempt, read the situation and task and save your answer with the help you actually used. Compare it with the discussion. Explain why it stands, or correct what changes your conclusion. The discussion supplies reasons for self-checking. Individual feedback requires a qualified helper and agreed time; the section [Arrange useful feedback](#engineeringreference166---arrange-useful-feedback) explains what that contribution involves. You can make and compare your first attempt on your own.

If a transition remains difficult, work through its explanation and correction before adding another difficulty. You may stop with a useful partial answer and a specific question, and continue in another sitting. If you have already seen a solution, use it as a worked example; for evidence of your own choice, use work in which you selected the method before receiving the answer. A suitable earlier attempt can suffice. Keep any help visible when interpreting the result of an attempt.


### Engineering.Reference:16.1 - Start with what happened

You want another team to work as reliably as an experienced workshop employee who prepares kits. The employee has not yet explained the method. You have two records:

- In the first episode, three identical parts were in a common storage area. The employee moved two to a tray, marked it for order A, then confirmed A's kit. When order B requested two parts, the employee pointed to the one part outside the tray and did not confirm B.
- In the second episode, four parts were available. The employee prepared and confirmed two kits of two parts in succession, marking each tray with its order.

The records show the handling of parts and the confirmations. They omit any other conversations and private notes; other handovers of parts and cancellations were not observed. The workshop's rule forbids promising the same part to two orders.

**Try it before reading the discussion.** Explain a possible way of working to a colleague. Distinguish what the records directly support from your explanation of it. What other account could explain the same actions? Identify an unknown that could change how another team should work. Decide which claim needs a further answer and what useful, limited result you can already provide. Use the supplied records rather than filling their gaps with assumptions about warehouses.

**Discuss your answer.** Moving parts, marking trays, confirming A and declining B are recorded. The records do not show when the employee treats a part as promised. One possible account is that placing a part in a marked tray creates that commitment. Another is that the employee first keeps a private tally of commitments and the tray displays an earlier decision. Both fit the visible actions. Saying that the employee always reserves stock in a computer system would add an unobserved tool, action and repeated practice.

Keep an alternative when it fits the material and changes a later decision. Here the difference matters: the new team can see trays, but cannot see an unknown private commitment. A useful question is, "At what point does a part become unavailable to another order, including before its tray is ready?" The employee's answer would be an account to compare with the observations where the receiving decision needs that distinction.

You can finish this recovery with two candidate accounts, each stating a possible repeatable way of working and the limits of its support. You can design a future rule while the choice between these explanations of the earlier work remains unresolved. Claiming to have established that employee's actual repeatable method may need more evidence. A question that could distinguish the accounts does not by itself justify an investigation: compare the benefit and full cost of obtaining the answer with using the limited result already available.

**Correct your answer.** If you treated one account as established, find the sentence that adds an unobserved fact and restate it as a possible explanation. If you listed events without a repeatable rule, add a possible repeatable rule and show which events support it. If you stopped all further work pending an interview, distinguish explaining the old practice from proposing a future one. Explain what your colleague can use now and which claim remains unresolved.


### Engineering.Reference:16.2 - Build a rule for the receiving team

Two new dispatchers now look independently at the common stock. With three parts available, each sees enough for an order of two. The team needs assignments backed by available parts, without promising any part twice. For this exercise both requests are pending before either reservation, and A has priority over B. The process owner permits comparison of possible arrangements; introduction into actual work would need its own decision.

A stock clerk can keep a quantity record. Whether that clerk can cover every channel through which parts are promised and handle the required workload remains to be established. No capability of an automatic stock system is given.

**Try it before reading the discussion.** Propose an executable rule. What must a dispatcher obtain before confirming an order, and who produces that result by which action? Show what happens to B. Compare a meaningful alternative, or explain why another alternative would not change this choice. State the support and authority your proposal depends on. Distinguish what you recovered from the earlier records from what you designed for the new conditions.

**Discuss your answer.** A dispatcher needs a confirmation that the kit is committed to that dispatcher's order. Checking the total again does not create this result: two correct checks that 2 ≤ 3 can still lead to promises of four parts. Something must change before the next competing promise. One possible rule is to check the free quantity and reserve the requested quantity for the order in one operation that another reservation cannot interrupt. Serialization prevents two orders from receiving the same parts. It still allows B to reserve first. To give effect to A's priority when both requests are pending, the dispatcher must also apply an admission or ordering rule before either reservation becomes final.

Suppose the authorized clerk sees both pending requests and selects A first under that rule. A reserves two of the three free parts, leaving one. The returned confirmation names A. B asks for two, so B waits. If those entitled to change the order agree to take one, reconsider the revised request against the stock and priority then in force. Reservation must change a record or physical arrangement that everyone promising those parts uses. Without that effective change, the proposal only names a desired result.

One clerk processing requests in succession can supply the required operation if all promises pass through that clerk, the clerk can see and honour the required priority in time, and the resulting wait is acceptable. An automatic operation with the same property is another possibility, if it can be obtained and supported. Allocating separate stocks to the dispatchers can also prevent competing promises, but two independent allocations cannot each contain two parts when only three exist. Later changes in demand can require an authorized reallocation. Compare these alternatives by the same required result, including their waiting time, workload, access and maintenance.

This is a design for new work. The observations inform the proposed rule. Whether the employee used it remains open. Its application depends on the stated capabilities, authority and coverage.

**Correct your answer.** If you proposed checking more carefully, keep the valid arithmetic and add the action that changes what can be promised next. If you proposed a tool, identify the operation that prevents another promise from intervening, or name that missing capability. A different arrangement can be suitable if it preserves the required result and its support is available. Rewrite your instruction so that a colleague can follow both requests and explain why B waits. If B could have taken the first reservation under your rule while A was pending, repair the priority decision.


### Engineering.Reference:16.3 - Change a condition that matters

Keep your instruction from the previous attempt. First predict what it does under each changed condition; then read the corresponding discussion.

**Cancellation task.** A is cancelled after two parts have been reserved but before they are issued. The cancellation message arrives twice. In a separate episode, cancellation arrives after the parts have been issued. What changes in your rule? What stays valid, and what must happen beyond changing the order record?

**Discuss cancellation.** Cancelling an active, unissued reservation must release its quantity once and change the order's state. After the first cancellation, three parts are free; after the duplicate, three are still free. Releasing the quantity again would invent stock. If the parts have already been issued, cancelling the order record cannot return them: an actual return and a record of it are needed before those parts become free again.

The count explains the distinction. With no receipts or losses, free parts plus reserved parts plus issued parts equal the original three. Reservation moves a quantity from free to reserved; issue moves it to issued; cancellation before issue moves it back to free. A duplicate cancellation has no active reservation left to release. Help with addition can be useful while leaving you the task of deciding which state permits the action.

**Another channel task.** Another employee starts promising parts directly to customers without using the common record. A different manager assigns that employee's work. Which condition of your proposal has failed? Which earlier results remain usable? Propose a change and state whose decision and contribution it needs.

**Discuss the other channel.** Coverage of all promises has failed. Recalculating the sum or asking the first clerk to work faster cannot restore it. You can propose that the new channel also uses the common reservation operation, or allocate genuinely independent stocks with rules for reallocation. Those who control the affected work must decide and provide for the arrangement. Until then, a promise of coverage for all channels is unsupported. The earlier calculation for a covered channel remains valid under its conditions.

**Correct your revision.** Name the changed condition, the action that relied on it and the result the next participant can obtain. If you rewrote everything, recover an independent result that can be retained. If you changed nothing, show how the proposal prevents the competing promise. If you only wrote "coordinate with the other manager", state the decision needed: compulsory use of the common record, authority to change the work, a separate stock, or a narrower promise of coverage.


### Engineering.Reference:16.4 - Try the reasoning on editorial work

Read this material and make an attempt before opening the discussion below. You can do this yourself; a helper is optional. If you have solved a similar problem before, use the exercise as practice without treating it as an unfamiliar task.

An editorial team publishes short analytical notes. You have three versions of one passage. The money unit is arbitrary.

| Version | Number of kits | Price per kit | Written total | Change |
| --- | --- | --- | --- | --- |
| V1, arithmetic checked | 3 | 10 | 30 | Original version |
| V2 | 3 | 10 | 30 | Only the font changed; all other words in the passage are unchanged |
| V3 before the editor's correction | 3 | 12 | 30 | The price changed; all other words in the passage are unchanged |

In the first recorded episode, the editor compares V2 with V1 and reuses the arithmetic check. In the second, the editor recalculates V3, corrects the total and retains a new check. No other conversations or actions are recorded.

The following editorial rule is given for this exercise: a check concerns specified claims, a question and conditions; a prior result may be reused while those remain applicable. Ordinary comparison and calculation tools are available. A new team must choose how to put that rule into practice.

**Try it before reading the discussion.** Explain a possible earlier method and propose a way for the new team to work. Retain alternatives where the records do not distinguish them. Follow your proposal through V2 and V3, explaining why the returned result is usable and where its grounds are insufficient. Then change the proposal: the team is now asked to establish the truth of the original observations, not just the arithmetic consistency of the passage. The sources of those observations are absent from the material.

**Discuss your answer.** An adequate check result remains available after it is used for one version and can also be used for another suitable version. Reserving that result for only one version would copy a warehouse operation into a different problem. The reasoning to reuse is about what the next action needs, which conditions support it and what a changed condition invalidates.

The recorded comparison supports an account in which the editor checks whether relevant content remains unchanged. It does not establish that this comparison was the only basis for the decision; an unrecorded authorization or earlier check might also have contributed. For the new team, you can propose comparing the claims, question and conditions before relying on an earlier result. That is a proposal for obtaining grounds for reuse, with its own support conditions.

For V2, the supplied unchanged claims and arithmetic question permit reuse of the sufficient earlier check. For V3, 3 multiplied by 12 is 36. Correct 30 to 36 and check the uses of the new value. The arithmetic result for V1 and the matching V2 remains valid. The new version does not make the former calculation false.

The question about the truth of the observations needs evidence about those observations. More arithmetic cannot supply it. You can return the arithmetic result and identify the missing evidence about the original observations. Limit the conclusion to what those grounds support. Both unconditional reuse for the new question and rejection of all prior results would lose this distinction.

**Correct your answer.** If you required a complete recheck, identify the claim or condition that makes each repeated operation necessary. If you allowed reuse just because a change was called cosmetic, show the comparison that establishes what actually changed. Preserve the supported arithmetic and identify the evidence needed for the new question. Explain your correction before trying another available version. The editorial rule was supplied here: using it does not establish that you discovered it independently.


### Engineering.Reference:16.5 - Return to work you know

Choose one difficulty in familiar work and use records you can legitimately access. To recover a repeatable method, distinguish the rule used from what happened on one occasion. A record of the applicable rule linked to its execution can establish it directly. Several occurrences can help distinguish otherwise plausible rules. Retain a hypothesis where the available evidence leaves the method open. You can make this learning attempt without changing the live work or obtaining confidential material.

State the result the next person needs. Separate recorded facts from possible explanations and your proposal. Compare a serious alternative, then follow your proposal through a concrete piece of the available material. Change one condition that could defeat it. State what result remains valid, what needs revision and which missing fact or contribution limits your answer. If the current way is already sufficient, explain why you would keep it.

Use a connected account, a calculation or a small table to make your reasoning inspectable. Explain an important choice to a colleague: why this action supplies the next result, what would make it fail, and how the proposed revision responds. Finish with a useful proposal or a specific limitation. Where the subject grounds are disputed, obtain the relevant professional judgement; these exercises cannot supply missing knowledge of your field.

After discussing or rereading your answer, compare its grounds with the task. Keep a supported answer, or explain and correct the difference yourself. The saved attempt lets you say which choices you made with the help available then and what you took from the discussion. Choose further practice for a remaining difficulty. An adequate first answer can complete the present task.


### Engineering.Reference:16.6 - Arrange useful feedback

For self-checking, compare your reasoning with the explained answers above. For individual feedback, a helper examines your attempt and responds to the transition you made: how you selected facts, explained the practice, compared alternatives or changed a proposal. Memorizing the stock rule or matching the author's phrasing is a different result.

For guided practice, agree what the helper will examine and when the feedback will be available before your next attempt. The helper needs to distinguish a possible account of past work from a new proposal, recognize unsupported subject assumptions and give a correction you can act on. Use earlier feedback if it shows that the helper can preserve valid reasoning, identify the unsupported step and give an actionable correction under the required conditions. If their suitability remains open, contrasting learner attempts can test the needed distinctions. Obtain qualified judgement if you cannot assess the feedback yourself. [HCD.7](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd7---arrange-providers-access-tools-and-ai-support-for-human-capability-development) guides obtaining the contribution; [HCD.8](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd8---obtain-or-build-missing-human-capability-development-support-with-bounded-recursion) addresses preparing one when it is missing.

If you provide that help, save the learner's reasoning before correcting it. The table gives examples of feedback for particular difficulties.

| Difficulty in an attempt | Useful contribution from the helper | The learner's own correction |
| --- | --- | --- |
| Wrong sum with the relevant stock state correctly identified | Locate the arithmetic error or offer a calculator while leaving the state question visible | Recalculate and explain whether the decision changes |
| An unobserved action is treated as established | Ask for its support in the record; explain the difference between a record and a candidate explanation using that claim | Qualify the claim and retain a meaningful alternative |
| A new proposal is attributed to the earlier employee | Ask which parts come from observation and which respond to new conditions | Explain the proposal's origin and limits |
| The answer names an outcome such as agreement without an action that produces it | Ask what the next performer must obtain and which action changes the relevant state | Construct that transition and follow it through the data |
| Warehouse reservation is copied into editorial checking | Show which subject conditions differ and ask what the next editorial action needs | Construct a way of qualifying reuse of a check |
| A coherent proposal lacks time, access or authority | Retain the proposal and identify the missing support | Narrow the promise, choose an available alternative or return the precise question to the party entitled to decide it |

Where several explanations of an error remain plausible, ask the learner to explain the reasoning before attributing a recurring difficulty. After a full demonstration, repeating that answer does not show independent recovery; choose other suitable material for that question. A correct answer reached with help remains a result obtained with that help.

An AI assistant can retrieve a source, show a calculation or suggest feedback from the permitted material. If you are learning to make a methodological choice, make and explain that choice yourself. Arrange competent examination of consequential subject assumptions and the proposed feedback. Preparing a request, checking the answer and correcting an assistant's error all take work.

If the helper becomes unavailable, you can retain self-study and a saved attempt on the supplied material. Individual feedback and assessment still need provision. If your present work only needs an expert's answer and you do not need to develop the ability yourself, obtaining that answer can be sufficient.

[HCD.9](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd9---perform-deliberate-practice-with-feedback) guides practice with feedback and correction; [HCD.10](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd10---choose-whether-and-how-to-vary-space-interleave-or-progress-practice) helps choose variations for the missing operation. The duplicate cancellation changes an action condition, the additional channel changes coverage, and the editorial case changes the subject. [HCD.12](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd12--test-transfer-to-unfamiliar-work-or-learning-from-a-new-source) distinguishes learning with a new source from applying an already demonstrated ability under changed conditions. Use the task attempted and the assistance received when judging what an attempt shows.


### Engineering.Reference:16.7 - Sources and further practice

Anatoly Levenchuk's *Guide to Methodology for Engineers and Managers* (R7, in Russian) explains how to make methods explicit, examine one's own work, and introduce methods through explanation and practice. If you have access to the guide, its explanations and project exercises offer further practice. You can complete these exercises with the material here. An equivalent exercise and workable help already available to you may be a better use of your time.

FPF A.3.1.MR explains recovery of candidate methods; C.39 supplies construction and change for a receiving use. [FPF A.3.2.DE](../../FPF-Spec.md#a32de---describe-a-method-for-its-intended-use) helps make an account usable for its intended action. When a proposal is to enter real work, [FPF A.3.1.MI](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a31mi---introduce-a-method-into-practice-and-decide-what-to-keep-or-change) addresses introduction and what to keep or change. The exercises supply practice with these contributions; successful use in your work needs its own grounds.


## Engineering.Reference:17 - How can we share a method without losing the means to develop it?

Six engineering teams use an analysis assistant. Existing review makes its routine outputs usable. A new assignment requires changing a model assumption and explaining the resulting construction; only two shared specialists can currently supply that contribution. Should the practice developer promote the assistant to more teams? The example stipulates the facts below.

**Recover what the next work needs.** [FPF C.36.RP](../../FPF-Spec.md#c36rp---sustain-and-renew-shared-ways-of-working) separates obtaining a checked answer from being able to alter its method. The specialists are a valid current supplier; the teams need not all become specialists. Determine who must recognize an unsuitable answer, who must reconstruct the changed model and which contributions can be obtained elsewhere. There is no evidence here that the teams previously had and then lost this ability. If a retention or tool-dependence claim would change the decision, use [HCD.13](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd13--test-human-capability-retention-and-dependence-on-tools-or-other-support) with its required comparison. A new demand alone does not establish decline.

**Follow uptake into the next contribution.** A demonstration, an attempted procedure, a checked result and an ability to help another team are different events. [DTM.2](../DEFENSE-AND-TRANSMISSION-MODELING-DPF.md#dtm2---build-a-transmission-law-from-exposure-and-uptake) recovers what the recipient obtains, including a changed construction; [DTM.3](../DEFENSE-AND-TRANSMISSION-MODELING-DPF.md#dtm3---couple-change-within-carriers-to-spread-between-them) connects that change to subsequent transmission. Use a quantitative model only if its result can change the choice. Counting demonstrations would miss both the receiving work and the demand on specialists.

**Protect the work that supplies the next method.** The two specialists can jointly provide nine hours of specialist work per week for this service, after their other commitments. Current work consumes seven of those hours. Expansion is estimated to need two additional hours of receiving support and two of method development: that would bring weekly demand to eleven hours, two more than are available. Revisit the comparison if either estimate changes.

[ECO.7](../ECONOMIC-REASONING-AND-COORDINATION-PRINCIPLES-FRAMEWORK.md#eco7---coordinate-use-and-renewal-of-a-shared-resource) distinguishes freely copying a description from consuming a constrained service. [OPS.19](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops19---reconcile-simultaneous-operating-work-across-cases-and-scales) helps compare the work competing for those hours while preserving commitments. The service owner can retain the current arrangement, obtain qualified help, change support or defer expansion.

Suppose no additional provider has been secured. One specialist can provide the remaining two hours for a reconstruction probe, including preparation and review; a receiving participant also has time to take part. The question is whether the existing explanation supports a consequential change of assumption or leaves a missing operation. Its answer will inform the choice between improving that explanation, developing a different learning arrangement and continuing to obtain specialist help. The owner judges that this bounded answer warrants the time of both participants and defers expansion. If the answer would not change that choice enough to justify the work, retaining the supported service without the probe would be sufficient.

**Keep an introduction attempt separate from its result.** [FPF A.3.1.MI](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a31mi---introduce-a-method-into-practice-and-decide-what-to-keep-or-change) keeps the target method, explanation, support and way of introducing the change distinct. Record what the participant can reconstruct and use, with the assistance provided. Use [HCD.16](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd16--keep-human-capability-development-method-claims-current) for any conclusion about the human-development method. The two hours are an allocation for the probe. Mastery and another team’s later ability to do the work each require evidence of performance under the conditions claimed.

If the probe yields a useful construction, retain the assumption, operations, explanation and conditions needed to vary it again. C.36.RP returns the next consequential variation to the appropriate development method.

Reading the model, interpreting its quantities and judging its use can be constituent methods enacted together in one review. Teaching another reviewer, maintaining the assistant and operating the shared service have their own work and support relations. To change the review method, identify its constituent methods. To change the service, find out which systems supply it and which users depend on it.


### Engineering.Reference:17.1 - Obtain an explanation and another teacher's contribution

A specialist can make today's answer usable by supplying a relation absent from the shared material. If later teams need that help, the practice developer must obtain it for their use: through continued specialist provision, a revised explanation with teaching support, or another workable arrangement. Developing teaching is worthwhile only when that contribution matters to the next work.

**Pass the grounds with the answer.** Keep the task, the participant’s response and reasoning, and the help supplied. When corrective help will follow, preserve any first response before giving it. Use an available subject explanation that establishes the decisive operation or relation, why it works and when it applies. If a consequential connection is missing, obtain it from the specialist or another qualified source where possible. Identify any preparation or contribution from another practice on which the answer depends. When the receiving work still needs that contribution, retain it in the explanation or arrange its supply. If a subject criterion remains open, state which conclusions depend on it. When the task needs that criterion settled, seek a determination from the relevant professional or research practice.

**Choose how to provide the explanation.** [HCD.19](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd19---evaluate-instructional-material-through-representative-reader-work-and-diagnose-its-repair) helps distinguish a defect in the material from missing preparation, unavailable help or disputed subject grounds. For an assessment of the material, use a compatible [evaluation specification](#engineeringreference113---evaluate-instructional-material-for-its-intended-use) that specifies the task, criterion and allowed help. A correct answer can reflect prior knowledge or a shortcut that happens to work on familiar cases. If revision is warranted and chosen, use the subject account to repair the explanation and the examples, tasks or teacher guidance that depend on it. Access to an adequate explanation or continuing expert help can also meet the need.

**Make the contrast distinguish the reasoning.** Consider the module-release and laboratory-window case in [HCD.8:5.1](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd8---obtain-or-build-missing-human-capability-development-support-with-bounded-recursion). The subject specialist establishes whether a test report covers the intended configuration; suppose the work also needs a single uninterrupted interval when the rig and performer are available together. The original lower bound of 27 hours excludes testing twelve changes in 24 hours. For the comparisons below, suppose a specific plan can complete the test in 27 hours under those conditions. The existing report is an input to the plan. Suppose familiar examples show a complete ten-change report that permits continuation and an incomplete twelve-change report that does not. Both “up to ten changes is acceptable” and “an applicable report is sufficient” reproduce those verdicts. The author therefore includes these stipulated contrasts:

| Case | Grounds for the next recommendation |
| --- | --- |
| Testing ten changes takes 23 hours in a 24-hour window, but the report omits the relevant firmware. | The work fits; obtain the missing applicability basis before relying on the report. |
| A complete compatible twelve-change report accompanies a 27-hour test and a 24-hour window. | The report applies, but the work does not fit; revise the work or obtain a feasible interval. |
| The same complete report and 27-hour test accompany a 28-hour interval. | The test fits. Submit the plan for authorization under the remaining conditions. Acceptance of the changes still depends on the test results. |

The second and third cases hold the report and work fixed and change the available interval. The first case shows why a small workload alone cannot establish report applicability. In a teaching task, ask for the recommendation and its grounds. A previous response may already establish what the learner did with the stated help. If several explanations of that response remain possible, report the ambiguity. For a stronger diagnosis, use an existing distinguishing case or, when justified, refine the question and examine a further response. Even a correct verdict can rest on unexpected reasoning. Target feedback to a demonstrated error. A claim of a recurring difficulty needs evidence across cases.

**Try the teaching contribution in use.** Through [HCD.8](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd8---obtain-or-build-missing-human-capability-development-support-with-bounded-recursion), compare available provision with building the missing teaching service. The result must reach each team in time and give the learner feedback they can use on the next attempt. A service can deliver that feedback where its inputs and criteria distinguish the learner’s reasoning. Arrange qualified help for cases it cannot resolve. If preparing another teacher is selected, give that person the suitable material, permitted subject help and representative learner responses. Let the teacher diagnose those responses before revealing the assessor’s proposed diagnosis. In this release-planning case, require the teacher to justify different recommendations for the complete report at 24 and 28 hours and connect the learner's grounds to useful feedback.

For example, a learner accepts both proposals because the report applies. Useful feedback retains that valid applicability judgement, explains why 27 hours of work cannot fit into 24, and asks for a feasible revision. Have a qualified assessor examine that connection and observe the feedback delivered and used in a representative recipient's next attempt within the promised service conditions. A correct mark without the explanation and usable correction leaves the teaching contribution unestablished. Where the grounds remain ambiguous, a justified clarification or better contrast is an appropriate return.

For the six teams, use the grounds and the consequential contrast for their own change of model assumption. If the chosen arrangement includes the proposed teaching contribution, test its use in that work when the available evidence leaves its suitability open. Specialist assistance can remain part of the arrangement. To establish independent performance when it is required, use evidence of the task under the corresponding conditions.

**Provide for the added work and its continuation.** In the six-team case, the two remaining specialist hours were allocated to the reconstruction probe, including its preparation and review. Those hours do not also establish provision for author revision, teacher preparation, feedback and later maintenance. Obtain a feasible allocation or another qualified contributor, reduce the offer, or retain the supported service while deferring expansion. One willing and capable person can perform several contributions; using the shared practice does not commit every participant to authorship or teaching.

When this work changes a shared repertoire, [CB.14](../Management%20DPF%20Suite/COMMUNITY-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#cb14---develop-and-maintain-a-shared-repertoire-of-practice) connects the returned explanation to its receiving use and agreement about correction and maintenance. Retain the required expert help until the replacement can supply its contribution. A later case that defeats the subject explanation returns to method or research work; loss of an otherwise adequate teacher or source reopens provision.


### Engineering.Reference:17.2 - When the conditions change

| Changed condition | Consequence for the next move |
| --- | --- |
| Another accessible provider supplies the required construction. | Use the supplied construction if it fits the team's work. If a provider can supply it but access or allocation is missing, arrange that condition. Keep any judgement or learning entrusted to the team. |
| Teams can reconstruct the method but the proposed tool's adoption cost exceeds its useful contribution. | Keeping their current practice is a valid result. Rejection alone is not proof of resistance or incapability. |
| Recognition rewards polished outputs while errors in unfamiliar cases remain hidden. | Use [DTM.7](../DEFENSE-AND-TRANSMISSION-MODELING-DPF.md#dtm7---locate-diversion-of-a-shared-control-or-cooperation-mechanism) to trace how the visible output earns further use and whether that support sustains the mismatch. A.3.1.MI introduces a justified change. More instruction alone may leave the reward rule unchanged. |
| The new procedure succeeds only in a course or demonstration. | Compare the receiving task and support with the course conditions. In music and dance, [MDPE.21](../MUSIC-AND-DANCE-PRACTICE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mdpe21---design-how-a-music-or-dance-style-is-produced-and-reproduced) and [MDPE.22](../MUSIC-AND-DANCE-PRACTICE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mdpe22---test-a-support-environment-change-for-a-music-or-dance-practice) address the performance and environment relations; their musical and bodily conditions remain specific to that practice. |

The same distinction matters for a shared technical reference: its descriptions can be copied without exhausting them, while question answering and revision work can exhaust the maintainers' time. Arrange who will answer questions and supply the revisions users need, and reserve time for that work. A support agreement is one result; continuing production of useful methods is another.

Finish with the supported continuation or change, the contributions it needs and the uncertainty it leaves. A local successful attempt establishes neither wider uptake nor a lasting cultural improvement. Obtain observations of the wider uptake or lasting change when the receiving decision depends on it. Otherwise, use the supported local result.





## Engineering.Reference:18 - How can aesthetic form contribute to the work we need?

A product can be recognizable and awkward to handle. A story can attract attention without making its subject understandable. A movement can look continuous while feeling effortful to its performer. These differences matter when choosing what to change next.

Use this account when a recognizable character, expressive relation or audience response affects work you are doing, but “keep the style” or “make it more engaging” gives too little control. It connects aesthetic inquiry and construction with engineering, explanation, research and movement practice. Use the relevant engineering methods for the product and qualified movement instruction when the action requires it. These comparisons do not establish a general law of beauty.

There are two independent entries:

- [Obtain a distinction](#engineeringreference181---obtain-a-distinction-that-explains-recognizable-character) when you need to discover which relation carries the character you want to recognize or preserve. The result can be useful without producing another work.
- [Construct an expressive variant](#engineeringreference182---construct-an-expressive-variant-for-the-intended-use) when you need a form that contributes to an experience or activity. Use an existing distinction if it suffices.

A competent direct correction or an already adequate example can settle a small task. Use the fuller comparison when an unresolved difference could change the construction or its use. The author’s own exploration can be the activity the form serves.


### Engineering.Reference:18.1 - Obtain a distinction that explains recognizable character

Suppose several handles look like members of one product family, yet their catalogue description says only “restrained and modern.” Start with the decision the distinction must support. Recognizing a resemblance, designing another member, recovering how the family was produced and establishing historical authorship require different grounds. A visual similarity can help the first two without establishing the last two.

Obtain positive examples and close counterexamples. Look for competing relations that could explain the judgement. The family may share a dark finish; it may instead share a broad arch that narrows smoothly into its attachments. The descriptions become useful hypotheses when they suggest different constructions: keep the finish and change the junction; keep the junction and change the finish. A comparison of unrelated products would change too much to expose that difference.

Construct the contrast where possible. Identify the part, relation or event order to change and the properties that must remain available. Transplanting a junction into another outline may be possible in a drawing but impossible in the intended manufacturing process. The drawing can still examine a visual relation; it cannot establish availability of the manufactured handle.

Ask whether the intended character is recognized under the specified presentation conditions. Remove a logo or author label if it would give the answer without the proposed relation. Preserve the opportunity to see the junction. If changing a photograph's crop hides it, loss of recognition may concern access to a cue rather than a changed object.

Use the response to revise the proposed distinction. If the altered junction is still recognized, it may be unnecessary, insufficiently changed or supported by another surviving cue. If the new finish defeats recognition despite the old junction, finish may contribute, or the new presentation may obscure the contour. Compare the explanations still compatible with the result and obtain the next consequential contrast. [C.40.CU, §4.3 (FPF C.40.CU:4.3)](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c40cu43---build-the-contrast-that-can-change-the-next-move) develops that general operation; the maker or domain specialist must supply a valid transformation.

The result is a qualified relation with examples, counterexamples and tested or still proposed changes. “This junction relation distinguishes these presented examples” is narrower than “this is the style of the whole historical school.” Try different content when the next use requires transfer. If several relations remain inseparable, retain the whole variant and the unresolved attribution. An explained failure to separate style from content or function is useful when it prevents a false design rule.

When the question is how much change is permissible, vary one declared coordinate, such as a taper ratio, over an ordered series. Retain each examined setting and its response. A successful setting followed by a failed one does not establish monotonicity or the response at intermediate settings. Different operations—cropping, changing a proportion and shifting an event in time—do not share one amount of distortion.

[C.40, §4.11 (FPF C.40:4.11)](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c40411---build-the-representation-together-with-its-changes) helps make the material and its change operations usable. It distinguishes an unexpressible result from an expressible result unreachable through the available operations or missed by search and examination. Use that distinction when “try another variant” cannot produce the contrast. Recognizing an output does not tell you how it was produced. Retain a construction as an additional result only when its means and conditions are available.


### Engineering.Reference:18.2 - Construct an expressive variant for the intended use

Start with the contribution the form should make. A handle may need a calm character during daily use; a narrative may need a moment of unresolved expectation before a clear explanation; an artwork may explore an impression without resolving it. Translate the purpose into a construction hypothesis. A continuous contour and fewer accents might contribute to calmness. A delayed disclosure might contribute to suspense. Neither relation is established merely by naming it.

Make alternatives that implement the proposed relation while preserving required function, subject grounds and obtainable construction conditions. Where the constraints interact, work on them together. The same curve can affect appearance, clearance, loading and production. Completing engineering first and applying an attractive surface afterwards would miss that relation.

Keep the answers separate whenever they can lead to different next actions:

| Question | Suitable answer | What that answer leaves open |
| --- | --- | --- |
| Does the required function work? | A qualified domain calculation, model or test | Other functions, performance limits and actual service conditions |
| Is the intended character recognized? | A discrimination response with its examples and viewing conditions | Approval, historical membership and acquisition of the producing method |
| What interest occurs? | A response specified for this use, such as asking a question or continuing to inspect the work | Pleasantness, learning and later practical use |
| Is the experience pleasant? | The participant's report for the episode | Whether they can or will use the result afterwards |
| Is the result used? | An action under an available opportunity to choose, continue or apply | Why the action occurred and whether it will recur |
| Does the form serve the expressive purpose? | A reasoned judgement about the work and its interpretation | Universal agreement or one objective beauty score |

Select the questions needed for the decision. [FPF E.10.INT](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#e10int---recovering-what-interest-or-curiosity-means-here) helps recover what “interest” means in the work. A bodily signal is useful only with grounds relating it to the question; it does not automatically overrule a person's account.

The return to construction depends on where the proposed contribution failed. If the intended presentation never occurred, repair the presentation. If it occurred but the response differed, reconsider the relation between form and response. If the response occurred but did not support the receiving activity, change that contribution. An animation may attract attention while making a diagram difficult to inspect; the next move could be a pause control or less motion.

[C.40.CU, §§4.4–4.6 (FPF C.40.CU:4.4)](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c40cu44---construct-alternative-ways-of-obtaining-the-useful-result) carries a response into an obtainable use, examines the critical joins and distinguishes a supported demonstration from another performer's ability to reproduce it. In a customer encounter, [MKT.5](../Management%20DPF%20Suite/MARKETING-PRINCIPLES-FRAMEWORK.md#mkt5---develop-and-align-a-customer-experience-concept) supplies the connected experience design.


### Engineering.Reference:18.3 - Industrial design: a recognizable handle that still admits the hand

This constructed case uses a stipulated clearance limit and trial responses to explain a prototype decision.

A toolbox project supplies a fixed attachment arrangement, an outer envelope and a minimum internal clearance of 35 mm. The engineering team chose this minimum for its prototype. It carries no general claim about ergonomics. Strength, durability and manufacturing qualification remain separate engineering work. The designer's immediate task is to choose a form for the next prototype while retaining the product family's character.

The available family examples share a matte dark finish, an arch and smoothly tapered junctions. Two hypotheses remain live: the finish carries the resemblance, or the arch-to-junction relation does. The designer creates a dark variant with abrupt square junctions and a light variant retaining the broad arch and taper. A recognition comparison is to use equally visible contours without logos. If participants accept the second and reject the first, that return would support developing the geometric relation; if both fail, examine a contribution from finish or presentation before keeping that rule.

Assume for the design continuation that the geometric relation has received enough support for a bounded prototype choice. Parameterize the arch, opening and junction so that changing one exposes the effect on the others. The designer can now construct three alternatives and inspect their clearance:

| Constructed alternative | Geometry and character | Assumed response in a twelve-person comparison |
| --- | --- | --- |
| A | Familiar low arch and tapered junction; 30 mm clearance | Eleven recognize the family |
| B | Higher arch retaining the junction relation; 38 mm clearance | Ten recognize the family; nine describe it as calm |
| C | B's geometry with an additional surface relief; 38 mm clearance | Ten recognize the family; eleven call it interesting |

The geometric result excludes A because its clearance falls below the stipulated 35 mm minimum. More recognition cannot compensate for the missing clearance. B and C remain geometric candidates. The assumed answers do not yet choose between them: “interesting” and “calm” answer different questions, and neither reports use.

Now specify an obtainable, harmless use appropriate to this early decision. Suppose the team can provide qualified unloaded mock-ups for a short sorting task, with the opportunity to continue using each one separately. In the constructed return, nine of twelve continue the sorting task with B and five with C when each is offered; the counts are not a partition of the group. Pleasantness reports do not clearly distinguish them. Retain presentation order, previous handling and any assistance when interpreting that comparison. It does not isolate the cause of the choices or establish a population preference.

If the designer needs one promising next prototype, the recognition, calmness reports and observed continuation with B give grounds to choose it for further work. C also met the clearance and recognition conditions. To decide which is calmer in daily use, ask the relevant users a comparable question about both and establish how the proposed observation bears on that use. Calling C interesting leaves that comparison open. Return B’s geometry, the limited response evidence and the outstanding strength, durability and manufacturing questions to engineering. Manufacturing and load approval require their own grounds.

The contributions form a practical whole: engineering supplies admissible changes; aesthetic comparison obtains a usable family relation; design realizes variants; separate examination produces functional and response answers; engineering uses those answers to choose the next prototype. The joins depend on the same geometry and presentation being examined, the mock-ups being available, and the response question matching the intended use.

Suppose the available process cannot produce B's tapered junction. A model that merely redraws B does not remove this condition. The team can look for another producible profile preserving the relation, obtain different production means, revise the product concept or retain the candidate as presently unavailable. If the junction changes, compare clearance and recognition for the new geometry.

Use [SYSE.2](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse2---develop-linked-use-and-system-concepts) for the linked use and system concepts, or [SYSE.6](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse6---decide-and-reopen-the-engineering-architecture) when a sufficiently stable architecture choice is the question. [SYSE.22](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse22---coevolve-engineering-problems-and-system-family-options) becomes useful when the manufacturing return changes the problem and solution family together.


### Engineering.Reference:18.4 - Narrative style: transfer the relation and expose an impossible separation

The writer builds this example from knowledge of the system. Water can flow through a main path A or a parallel bypass B. Closing A while B remains open does not stop the flow; closing both does. The explanatory task is to help a beginner understand why one intervention can leave the outcome unchanged.

A writer constructs:

> Nina closed valve A. The water kept flowing. She closed valve B. The flow stopped.

The proposed stylistic relation is terse external observation, a disrupted expectation, a second intervention and resolution. Its arrangement is inspectable. Its effect on interest or understanding needs a reader's response.

Transfer the relation to different content:

> Sergei wiped the writing from the board. The letters remained. He switched off the projector. The board was blank.

Here the stipulated situation has writing and a matching projection, either sufficient to show the letters. The transfer is constructible; recognition of a common character is an additional question. Contrast it with:

> There was chalk and a projection on the board. Sergei wiped off the chalk. Then he switched off the projector. The board was blank.

Both versions use short sentences. The second names the chalk and the projection at the outset and omits the observation that the letters remained after wiping. Comparing the passages can help a writer choose between the complete versions. To examine the contribution of disclosure order, keep the explicit references and the intermediate observation in both versions and vary where the explanation appears. For a claim about readers, compare responses at the relevant point under comparable conditions, including what the readers already knew.

Specify what “same content, different form” must preserve. Both scenes can use the same stipulated sources of the letters and end with a blank board. A version cannot both keep the explanation at its original position and move it later. If its position must be fixed, compare a different feature. If the final situation is what must be preserved, the author can change where the explanation appears. Either version may be read by someone who already knows the mechanism, infers it from a clue or initially misses it.

[FPF C.37.CF](../../FPF-Spec.md#c37cf---compare-content-and-form-changes) shows how to construct a narrower comparison of Method descriptions and how to report a contrast that cannot be constructed. The same question helps here. Which features of these passages can be held fixed while the author changes the one under study? A response can show what a reader understood under the conditions observed. A claim about when understanding occurred needs evidence from the relevant stage of reading. Recognizing a relation in this example gives a basis for exploring the proposed style in other works.

There is a separate source constraint. Adding “Nina angrily closed valve A” attributes an inner state absent from the stipulated facts. [NSTD.4](https://github.com/ailev/FPF/blob/main/DPFs/Narrativization-and-Narrative-Studies-Principles-Framework.md#nstd4---choose-narrative-voice-and-focalization-while-keeping-agency-claims-grounded) returns that choice to the grounds for voice, focalization and agency. The independently published Narrativization DPF supplies that narrative method; it is not a member of the Engineering Suite.

The narrative contributes an unresolved event to a larger explanation. Show the parallel paths and explain why either open path sustains flow. To examine whether a learner can use that relation, consider a changed arrangement. A common upstream valve C shuts both branches, while A still controls only one. A learner who explains why closing C suffices has supplied a different answer from repeating “always close the second valve.” The diagram and subject explanation must make the relevant connections available.

An interested reader may still be unable to explain the flow. Use [EXD.6](../EXPLANATION-DESIGN-PRINCIPLES-FRAMEWORK.md#exd6---compare-explanations-for-the-recipients-use-and-decide-whether-a-repair-is-worthwhile) to identify what needs attention. If the explanation omits why either open path sustains flow, supply that relation from the subject account. If the relation is present, check whether the reader can access and interpret its expression, including the diagram labels. Use [NSTD.5](https://github.com/ailev/FPF/blob/main/DPFs/Narrativization-and-Narrative-Studies-Principles-Framework.md#nstd5---choose-narrative-engagement-devices-for-the-intended-experience-or-use) when changing the narrative entry, pace or expressive device would address the difficulty. A recorded response can establish what this reader explained with the help given. For a claim about independent performance, use evidence from the corresponding conditions and the [capability-development methods](#engineeringreference112---develop-a-practice-or-a-persons-capability).

The result is a narrative construction joined to an explanation and a task that could examine its use. A writer can use the construction now. A claim that the narrative improves learning needs a comparison that can show what it contributed. This case proposes a task but reports no reader response.


### Engineering.Reference:18.5 - Expressive material as a discriminating research presentation

Research can contribute material to aesthetic work. A perceptible arrangement can, in turn, propose a useful research distinction. The sequences 1,1,4,1,1,4 and 1,4,1,4,1,1 contain the same numbers with the same frequencies. Grouping the first into two copies of 1,1,4 exposes a repetition absent from the second. Finite comparison establishes that structure; its attractiveness establishes no physical cause. A researcher can return the proposed grouping to a domain question about what repeats and why. Direct calculation can settle this case without any aesthetic work.

The other direction begins with a made image, phrase or movement and uses the response to it as research material. The task is to construct presentations on which consequential explanations disagree. A presentation can serve that purpose without maximizing surprise or pleasure. An expressive work can supply a stimulus, but becoming research material requires a question, an obtainable presentation and an observation that bears on it.

Consider a constructed graphic for an artificial agent. It contains one triangle and one circle in two positions, with red and blue assigned to the shapes. The agent returns either 1 or 0. A proposed return of 1 on the first graphic would be compatible with two rules:

- **Color account:** return 1 when the shape in the left position is red.
- **Order account:** return 1 when the triangle is left of the circle.

The designer can independently choose position and color. Keep size, spacing, background and visibility suitable for the comparison. The two rules predict the following responses.

| Constructed presentation, left then right | Color-account prediction | Order-account prediction |
| --- | --- | --- |
| Red triangle; blue circle | 1 | 1 |
| Blue triangle; red circle | 0 | 1 |
| Red circle; blue triangle | 1 | 0 |
| Blue circle; red triangle | 0 | 0 |

The middle rows do the distinguishing work. Changing color alone preserves shape order; changing shape order while retaining colors at the two positions preserves the color account's cue. The first and last rows provide agreement cases. Arbitrarily distorting the original image would not necessarily give those opposing predictions.

To make this an actual investigation, obtain the agent, admissible input format and response record, and establish the state and presentation conditions needed by the proposed comparison. If learning or prior presentation can affect the response, specify a justified handling of that history or retain it as another account. A reset is not available merely because the design would benefit from one. In a human study, obtain the relevant permission and professional safeguards as part of the domain operation.

Suppose a later admissible observation returns 1,0,1,0 in the table's order. This conditional result would contradict the stated order rule as a complete account of these responses and remain consistent with the color rule on these cases. It would not establish that color is the agent's unique internal mechanism, that it generalizes to all images or that all agents behave alike. Other rules can fit the four responses.

If the color change also makes one shape hard to distinguish, visibility remains an alternative explanation. Repair the presentation and compare again when that is worthwhile, or retain only a claim about the presented bundle. If no agent or admissible presentation is available, the current result is a discriminating design with the missing operation identified, not a research finding.

Graphic construction supplies attainable variants. [C.40.CU, §4.3 (FPF C.40.CU:4.3)](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c40cu43---build-the-contrast-that-can-change-the-next-move) relates compatible accounts to different possible returns. [RMP.2:4.4](../RESEARCH-METHOD-PRACTICE-PRINCIPLES-FRAMEWORK.md#rmp244---compose-serious-design-or-stop-options) connects the question, material, professional operation and consequential criticism. The observed return then qualifies a research claim or changes the next presentation. A pleasing graphic and a discriminating graphic need not be the same graphic.


### Engineering.Reference:18.6 - Bodily and temporal distinctions in expressive action

A teacher may supply two attainable versions of a familiar, comfortable arm gesture. Both begin and end at the same positions over four beats. One traverses the movement evenly; the other pauses and makes a later, quicker transition. Choose an available movement within the performer’s physical limits, with qualified instruction where needed.

The expressive question might concern visible continuity. The rhythmic construction specifies when the movement proceeds and pauses; the bodily contribution determines whether the performer can realize it. [RHY.8](../EMBODIED-RHYTHMICS-PRINCIPLES-FRAMEWORK.md#rhy8---specify-and-transform-performable-rhythmic-variants) supplies the transformation and its retained relations. [SOM.2](../Human%20Capability%20Engineering%20DPF%20Suite/SOMATIC-MOVEMENT-MODELING-PRINCIPLES-FRAMEWORK.md#som2---make-a-bodily-change-distinguishable) helps obtain a contrast the performer can notice. Feeling a contrast, controlling it and making it perceptible to another person are separate results.

Present both variants under conditions in which the relevant transition can be observed. Obtain the performer's account of what changed and the viewer's account of the visible relation. If the viewer cannot see the early motion, change the view before attributing failure to the action. If the performer cannot produce the intended timing, return to the missing bodily or temporal contribution. If the desired appearance occurs with unwelcome effort, modify or abandon the action rather than treating more repetition as the automatic remedy.

[RHY.14](../EMBODIED-RHYTHMICS-PRINCIPLES-FRAMEWORK.md#rhy14---observe-and-compare-rhythmic-performance-and-response) keeps event timing, continuous movement, reports, desire to move and actual movement distinct. A favorable viewer response does not establish a favorable bodily result. When both are needed, they must be obtainable in the same performed action.

Changed tempo, support or partnering can defeat a relation that worked alone. Return the precise failure to [rhythmic transfer (RHY.13)](../EMBODIED-RHYTHMICS-PRINCIPLES-FRAMEWORK.md#rhy13---test-transfer-retention-and-support-dependence-of-rhythmic-capability), somatic modeling or capability development while retaining any adequate contribution. [MDPE.21](../MUSIC-AND-DANCE-PRACTICE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mdpe21---design-how-a-music-or-dance-style-is-produced-and-reproduced) supplies the music-and-dance question of producing and reproducing a style. An observed solo resemblance does not supply partner coordination or the means for another performer to acquire the method.


### Engineering.Reference:18.7 - When the needed expression requires new means

The valve story offers the sequence its author selected. Suppose the explanatory purpose now requires a reader to choose either valve first and inspect combinations. The required contribution is an available counterfactual action with a subject-correct response. A more animated linear story cannot by itself provide it.

An interactive model is one possible means. C.40's material-and-construction method helps expose the needed operations: select a valve, change its state and obtain the resulting flow. The engineering and subject contributions must make those operations available and qualify the response. Aesthetic construction determines how state and change can be perceived without hiding the mechanism.

Try the proposed means in the receiving task. If the model computes correctly but the changed path is invisible, repair the representation. If the display is clear but the computation is wrong, repair the subject model. If the reader can explore but cannot recover the relation needed afterwards, reconsider the explanation and practice. A working medium, one effective use and another person's ability to construct a similar explanation are distinct outcomes.

For continuing use by others, [FPF C.36.RP](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c36rp---sustain-and-renew-shared-ways-of-working) connects acquisition, available means and renewal. A copied finished work can preserve an experience while leaving its productive method unavailable. Keep the editable material and support for the changes future users need to make.


### Engineering.Reference:18.8 - Keep scale, purpose and the supported conclusion explicit

| What varies? | What to retain for the next use |
| --- | --- |
| A physical dimension, ratio, time offset or transformation magnitude | The coordinate and units; which settings were examined |
| A cue in an image, sound or display | The object property separately from its representation and perceptual availability |
| A local relation, phrase, scene or complete work | The organization whose preservation or change matters |
| One work, a means of producing variants or a shared repertoire | Which result remains obtainable, by whom and with what support |
| A constituent operation and its encompassing activity | The intermediate result, joint conditions and decision that uses it |

These questions intersect without ranking physical details, complete works and shared repertoires on one scale. A large shape can carry style; a tiny display change can affect whether an entire explanation is usable. [FPF A.3.1](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a31---umethod-reusable-way-of-doing-with-explicit-applicability) and [FPF B.1.5](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#b15---gamma_method---order-sensitive-method-composition-and-work-enactment) distinguish the ways of working and their composition from the dimensions of the material.

Retain differences among maker, recipient, critic and recommender. A personal exploration need not maximize uptake; a public invitation must allow the participation on which its intended experience depends. If intense presentation interferes with another person's work, a useful revision might offer control, a quieter version or a different occasion. That changes the construction and its conditions. A similarity-based recommendation needs grounds for the encounter it is meant to support.

The transformation approach is a way to obtain and test distinctions, not a universal definition of style. In [GANs N' Roses](https://arxiv.org/abs/2106.06561), the learned style/content separation depends on chosen augmentations. [Xiang and Li's image-translation work](https://arxiv.org/abs/1905.10742) likewise makes the intended separation application-specific, including substantial shape as style. Those constructions do not establish an observer-independent order in which distortion destroys composition, content and style. The human-use comparisons here are applications to be examined under their own conditions.

A constructed variant and a logically discriminating comparison establish that those constructions are available on the stated assumptions. A reader's successful attempt would establish a different result; an empirical claim about preference, learning, capability or lasting use needs the corresponding observations. Finish with the result obtained, the receiving decision it changes and the condition that would warrant reconsidering it.


## Engineering.Reference:19 - Make an available contribution work in the whole task

**Which way of doing this work should I choose now?** Start with what you need to establish for yourself or for someone who will use your work. Decide what would settle it and what you can supply already. Before asking a tool or another agent for a result, work out how you would use it. Could you get that same result and still have reason to decide differently? Find out what else the choice depends on. If the difficulty recurs, ask what to change about the way you obtain and use help.

The first useful result can be a supported choice followed by performing the operation and using the answer, a worthwhile probe, or a report of which condition prevents a choice. The [current-task explanation](#engineeringreference193---choose-and-perform-a-way-to-complete-the-current-task) compares ways to calculate a total. The [service example](#engineeringreference195---case-a-an-agent-must-obtain-an-actual-engineering-result) adds a change whose effect the agent needs to establish. The [development explanation](#engineeringreference197---develop-the-arrangement-across-attempts) then distinguishes a poor assistance decision from a bad call, lost input and ignored return, and compares complete repairs. An adequate existing way ends the current question. New support or capability development needs its own reason.


### Engineering.Reference:19.1 - A reminder for returning to the whole task

> What do I need to establish, and what do I still lack? Compare ways of doing the work alone or with help, including preparation, checking and use. Seek more evidence when its likely contribution to the choice, its justification or a requested finding warrants the effort. Choose on that evidence and the preferences that matter. Do the work and use the result. If I cannot finish, what did I lack in knowledge, access, timely observation or ability to act?
>
> If the difficulty recurs, compare changing the support, changing the way the task is performed and developing capability. Keep necessary observations and checks. Establish what the change achieves in the promised use, including retention or transfer where these matter. Stop at a usable result or identify what is still missing.

Use this reminder to resume the explanation, then open the question that matters. The [procedure-availability description](#engineeringreference1910---available-continuations-when-an-agent-has-a-usable-procedure), [current-continuation description](#engineeringreference1912---which-configured-continuation-has-its-conditions-now) and [development description](#engineeringreference1914---can-development-proceed-while-current-work-is-blocked) answer narrower formal questions after the connected cases.


### Engineering.Reference:19.2 - Expand the question that matters now

| Current difficulty | Contribution to obtain and use | Stop or return |
| --- | --- | --- |
| An unsettled choice between ways of obtaining the result matters to this order. | [FPF C.38](../../FPF-Spec.md#c38---construct-comparable-ways-to-obtain-one-result) helps you construct complete ways; [FPF C.11.CRC](../../FPF-Spec.md#c11crc---configuration-relative-contribution-comparison) adds a needed baseline/transition contrast; [FPF C.11](../../FPF-Spec.md#c11---decision-theory-decsn-cal) guides the choice on the stated evidence and preferences, including whether to make a worthwhile probe. In the [arithmetic case](#engineeringreference193---choose-and-perform-a-way-to-complete-the-current-task) the person uses the chosen way to calculate and report 2082. | Stop at the adequate used answer. A changed record, working burden or access condition can change the chosen way. |
| Nobody has noticed why the apparently good result fails in use. | [FPF B.5.PI](../../FPF-Spec.md#b5pi---initiate-inquiry-from-work) follows an ordinary handover or demonstration; [FPF A.15.11](../../FPF-Spec.md#a1511---make-methods-noticeable-in-work) makes a useful comparison and response possible. [FPF B.1.5.EW](../../FPF-Spec.md#b15ew---recover-how-constituent-actions-enact-encompassing-work) recovers the encompassing work and what must continue simultaneously. | Identify the missing contribution, including a constituent ability, shared capacity or timely observation. |
| A current contribution may already suffice. | [FPF A.15.9](../../FPF-Spec.md#a159---use-or-request-a-bounded-result-from-another-practice) or [SYSE.9](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse9---use-or-request-specialist-engineering-results) helps you decide whether an existing result suffices, whether you can obtain it yourself and what to request if it is still missing. [SYSE.42](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse42---use-a-selected-tool-and-apply-its-result) helps you check which answers a selected tool can distinguish and what it returned or changed. | Use the result for the question it settles. Identify any missing intent, evidence, access or domain meaning. Complete any separate performance still owed or obtain an authorized change. |
| The same supplied brief leads participants toward different interpretations or contributions. | [Understand the collaborator](#engineeringreference196---understand-a-collaborator-before-choosing-the-next-contribution): construct the alternatives that would change the next work or the requested explanation, obtain a useful distinguishing return, and revise the explanation or division through [SYSE.44](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse44---divide-and-recombine-work-across-agents). | Keep alternatives the evidence leaves open. If the only question is what to do next, a choice supported across those alternatives can settle it. A reported plan supplies neither a completed check nor permission. |
| Delayed consequences could change today's action. | [MMP.8.SD](https://github.com/ailev/FPF/blob/main/DPFs/Foundational%20Thinking%20DPF%20Suite/MATHEMATICAL-MODELING-PRACTICE-DPF.md#mmp8sd---construct-a-sequential-decision-model-from-information-and-consequences) guides construction of a decision model if a suitable one is missing. First check whether an available approximation covers the response, range and error that matter to the decision. Use [MMP.17](https://github.com/ailev/FPF/blob/main/DPFs/Foundational%20Thinking%20DPF%20Suite/MATHEMATICAL-MODELING-PRACTICE-DPF.md#mmp17---construct-a-surrogate-for-selected-model-responses) and, if learning is selected, [CMP.7](https://github.com/ailev/FPF/blob/main/DPFs/Foundational%20Thinking%20DPF%20Suite/COMPUTATIONAL-THINKING-DPF.md#cmp7---construct-a-learner-from-examples-and-feedback) when an approximation still needs to be constructed and qualified. [SYSE.10](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse10---assess-research-model-and-trial-results-for-an-engineering-decision) helps you assess the available evidence for using it. [FPF A.15.7](../../FPF-Spec.md#a157---situation-responsive-work-steering-and-next-action-selection) or [FPF C.11](../../FPF-Spec.md#c11---decision-theory-decsn-cal) guides the decision using the comparison. Use [SYSE.47](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse47---construct-and-revise-an-agents-execution-procedure) to specify how to act on it. | Return a defeated current-state or error premise to the model/observation supplier. A predicted effect does not replace actual execution under [SYSE.42](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse42---use-a-selected-tool-and-apply-its-result). |
| Repeated wrong decisions suggest another arrangement. | The [development case](#engineeringreference197---develop-the-arrangement-across-attempts) obtains allocation evidence, compares complete changes with [FPF C.38](../../FPF-Spec.md#c38---construct-comparable-ways-to-obtain-one-result), [FPF C.11.CRC](../../FPF-Spec.md#c11crc---configuration-relative-contribution-comparison) and [FPF C.11](../../FPF-Spec.md#c11---decision-theory-decsn-cal), and selects a trial by stability, recurrence, whole burden and retained runtime needs. [SYSE.50](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse50---construct-and-calibrate-an-agents-assistance-policy), [SYSE.52](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse52---prepare-working-material-and-tools-for-an-agents-next-step) and [SYSE.47](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse47---construct-and-revise-an-agents-execution-procedure) repair assistance choice, next input and control; [SYSE.51](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse51---construct-adaptive-control-of-reasoning-and-tool-effort) supplies effort allocation. Memory, division, operators or learning enter when their change is selected. | Use the selected construction and its actual suppliers. A shorter horizon or costly qualification can leave the manual way preferable; unavailable training leaves fixed-model repairs open. |
| The needed operator or informative experience does not exist. | In Case C, an engineer uses [SYSE.48](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse48---construct-and-maintain-reusable-tools-and-procedures) to recover the operation from traces, the result sought and its conditions of use, then construct and test it. A.15.8.MS and A.3.1.MV supply discovery and repertoire maintenance; SYSE.26/.27 supply the supported interface and compatibility. In Case A3, [SYSE.49](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse49---construct-informative-tasks-and-feedback-environments-for-agent-work) constructs discriminating tasks and feedback with SYSE.33's provision/reset. | Use the returned operator or experience in its receiving work. Ask the relevant domain supplier what the required result or feedback means if that remains unclear. |
| The proposed change appears to help. | [SYSE.46](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse46---test-an-agent-and-its-support-in-representative-work) helps test the whole change or isolate one contribution. To test help selection, compare matched work without optional help, with a prescribed operation and with the agent choosing. Check what reached the agent before it chose, then follow execution, verification, use, stopping and total burden. | Return failed contributions to their constructors. Add delayed/shifted tests for the corresponding reliance. An unknown intervening update can leave attribution unresolved. |
| A person's recognition, coordination or interpretation is missing. | [HCD.7](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd7---arrange-providers-access-tools-and-ai-support-for-human-capability-development) helps you establish whether the needed assistance is actually available in time. Use [HCD.12](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd12--test-transfer-to-unfamiliar-work-or-learning-from-a-new-source) and [HCD.13](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd13--test-human-capability-retention-and-dependence-on-tools-or-other-support) to test the selected transfer and retention claims. [SOM.2](../Human%20Capability%20Engineering%20DPF%20Suite/SOMATIC-MOVEMENT-MODELING-PRINCIPLES-FRAMEWORK.md#som2---make-a-bodily-change-distinguishable), [SOM.4](../Human%20Capability%20Engineering%20DPF%20Suite/SOMATIC-MOVEMENT-MODELING-PRINCIPLES-FRAMEWORK.md#som4---build-and-recall-a-coordinated-bodily-change), [SOM.5](../Human%20Capability%20Engineering%20DPF%20Suite/SOMATIC-MOVEMENT-MODELING-PRINCIPLES-FRAMEWORK.md#som5---adapt-bodily-coordination-to-changing-support-and-load), [RHY.9](../EMBODIED-RHYTHMICS-PRINCIPLES-FRAMEWORK.md#rhy9---arrange-rhythmic-actions-and-timing-cues) and [RHY.13](../EMBODIED-RHYTHMICS-PRINCIPLES-FRAMEWORK.md#rhy13---test-transfer-retention-and-support-dependence-of-rhythmic-capability) give methods for distinguishing bodily changes, coordinating performance, arranging timely cues and testing dependence on support. | Keep experienced sensation, observed motion and technical telemetry distinct. |
| A successor must obtain and adapt the contribution. | [FPF A.15.8.MS](../../FPF-Spec.md#a158ms---configure-methodological-support-for-work) and [FPF A.3.1.MV](../../FPF-Spec.md#a31mv---construct-and-maintain-a-method-variant) retain usable discovery and repertoire meaning; [FPF C.36.RP](../../FPF-Spec.md#c36rp---sustain-and-renew-shared-ways-of-working) preserves explanation and renewal across participants. | A changed source or lost support reopens affected uses. Retain independently useful contributions and an available fallback. |

The MMP and CMP links point to patterns outside the Engineering Suite. Each supplying pattern’s conditions apply.

Choose the question that fits the work. A design comparison, today's next action and development for later work are different decisions. Obtaining a contribution, performing several actions simultaneously, supporting a performer and describing a proposed Method composition are also different relations.



### Engineering.Reference:19.3 - Choose and perform a way to complete the current task

This example shows how to choose a means of calculation when the need for a record changes. **Six lots contain 347 items each. What total should we report?** In this constructed case, a previous comparable check supports the person's mental decomposition 350 × 6 − 3 × 6. No record of intermediate operations is required. The person has also completed comparable work correctly on paper and with the available local calculator. Both take some setup here. Assume neither saves enough calculation or checking effort to offset it. The network is unavailable. The person prefers the least total effort for a correct answer under these conditions.

[FPF C.38](../../FPF-Spec.md#c38---construct-comparable-ways-to-obtain-one-result) makes the ways comparable. Mental work includes binding the numbers, calculating, checking the subtraction and reporting. Paper adds obtaining the sheet, aligning the digits and carries, calculating, checking and reading the result. Calculator use adds obtaining the device, entering and inspecting the expression, performing the operation, interpreting the display and reporting. Search lacks access. Comparing mental work with only a calculator's button press would omit part of the supported way.

The comparable checks support all three available ways for this answer. On the stated assumptions mental calculation takes the least total effort. Using [FPF C.11](../../FPF-Spec.md#c11---decision-theory-decsn-cal), the person applies the stated preference and chooses mental decomposition. [FPF C.11.CRC](../../FPF-Spec.md#c11crc---configuration-relative-contribution-comparison)'s baseline, change and horizon questions reduce to the current person and means, opening another means, and this one result. There is no consequential unknown worth investigating. The person obtains 350 × 6 = 2100, subtracts 3 × 6 = 18, checks that this removes exactly the extra three items per lot, and reports **six lots contain 2082 items**.

**What if someone needs to check the working later?** Suppose the checker needs to recover the intermediate digit operations. Mental computation alone and the simple calculator's final display no longer suffice. If a reproducible derivation suffices, the person can calculate mentally and then write out the derivation. A request for the actual intermediate operations calls for a record of the operations used. In this constructed comparison, a ready column layout has the least supported burden for both product and record. The person uses it to compute 7 × 6 = 42, writes 2 and carries 4. Then 4 × 6 + 4 = 28 gives 8 and a carry of 2. The final operation gives 3 × 6 + 2 = 20. The answer is 2082 with aligned working. [SYSE.52](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse52---prepare-working-material-and-tools-for-an-agents-next-step) prepares usable material. [SYSE.43](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse43---maintain-external-memory-for-continuing-work) retains it if later access needs a managed record. The person computes. Paper preserves positions and carries. If the carry is lost, repeating a digit operation can restore the value needed to continue. To establish what the person actually wrote, recover the earlier entry.

**Choose a worthwhile tool while still able to calculate unaided.** Suppose only the total is needed again. This time the calculator is already open and the person is holding other task-critical intermediate values. Comparable-use evidence supports reduced working burden, including input inspection and reading the display. Keeping the other values in mind matters more here than avoiding a tool call. Because every lot has the same count, a single multiplication supplies the total. The person chooses the calculator, enters 347 × 6, checks the displayed expression, obtains 2082 and reports it. [SYSE.42](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse42---use-a-selected-tool-and-apply-its-result) explains how to bind the inputs and use the result.

If the device's ability to show the entered expression is unknown and that fact could change the choice, a brief inspection can be worthwhile. Obtain that fact only when its effect on the decision warrants the interruption. Otherwise use the already supported way. A functioning device given 374 × 6 returns 2244. Correct the input before using 2082. If the count in the sixth lot may have changed, check it first. The five unchanged lots contribute 1735. Add the current sixth count to obtain the new total. The missing evidence here concerns stock.

With network access restored, a search alternative must include access, submission, interpretation, checking and use. Establish whether the return is a computation, a cited page, a generated answer or an unrelated match. Two interfaces to one calculation service are not independent checks.

Repeated lost carries can justify a better layout or procedure. Later unaided multiplication is a different result: [FPF E.23.CDI](../../FPF-Spec.md#e23cdi---developing-capability-for-a-named-work-family) and HCD supply practice, feedback and the later capability test. A correct calculator answer alone establishes neither that acquisition nor its absence. A person, the equipped performing arrangement, the tool and a record retain their distinct contributions.


### Engineering.Reference:19.4 - A reminder for the current continuation

> What could change my choice now? Use an applicable rule for getting help or compare the available ways, including setup and checking. Seek a missing fact when it could improve the choice enough to justify the cost. Distinguish lack of knowledge from lack of access or permission to act. Keep time to justify the choice, act and check the effect. Keep the evidence and the means to check unresolved attempts available for the next operation. Use the actual return, reconsider what it changes and finish with the result or the reason you cannot obtain it.

The service case below adds an actual world change. For the current update, use the result of the chosen operation. When those choices repeatedly go wrong, the development explanation shows how to obtain evidence and construct reusable rules.


### Engineering.Reference:19.5 - Case A: an agent must obtain an actual engineering result

The following teaching cases use supplied contracts and stipulated observations. The task is to change a test-system configuration, return its observed state in a usable report and preserve enough information to resume after interruption.

[GOALS.7](../Management%20DPF%20Suite/GOAL-CONSTRUCTION-AND-REGULATION-PRINCIPLES-FRAMEWORK.md#goals7---assign-and-continue-goal-directed-ai-work) connects the receiving result, effective mandate, actual execution configuration, recoverable continuation and completion evidence. In this application the following engineering methods supply the tool use, retained state and coordination needed to obtain that result; changed authority or technical conditions can require a different arrangement.

In this example the agent has predicted the new setting. To report the observed setting it needs a reading from the intended target. To say which attempt caused the change it also needs evidence tied to that attempt. The service owner supplies the permission and acceptance terms. The interface contract explains how to make the change and what the service will confirm. Using [SYSE.42](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse42---use-a-selected-tool-and-apply-its-result), the agent checks the target and arguments, performs the authorized operation and uses the actual return.

Before sending the request the agent retains the identifiers needed to recover it. If a reply is lost, the agent asks the service what happened to the original attempt. A report of the current setting can leave open both the cause of that setting and whether an earlier request could still change it. Using [SYSE.43](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse43---maintain-external-memory-for-continuing-work), the agent preserves the relevant source edition, observations, outstanding attempts and the question to resolve before repeating the operation. On resuming, check what the service has since done or could still do.

When dividing the work under [SYSE.44](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse44---divide-and-recombine-work-across-agents), first ask what the contributions must establish together. For example, one agent can recover the allowed interruption times from the applicable agreement. Another can calculate the peak queue and time to clear it for those durations. For one proposed stop, check that its duration is allowed and that both the queue and recovery meet the agreed limits. For an assurance covering every allowed stop, check that the calculation covers the whole range. Revisit the conclusions that depend on any amended term once it takes effect.

Two agents who copy the same source share its errors. They may also read it differently or intend different work by “checking”. When the interaction exposes that uncertainty, use the [collaborator explanation](#engineeringreference196---understand-a-collaborator-before-choosing-the-next-contribution) below to decide what to observe and which contribution to revise.



### Engineering.Reference:19.6 - Understand a collaborator before choosing the next contribution

**We supplied the same brief. Why are we preparing different results?** Start from the contribution that must fit the whole and the message or action that puts it in doubt. Construct plausible accounts of the difference. Which would change what you do next or the explanation someone has asked for? Use available evidence to distinguish those accounts and identify any additional observation needed. For an optional inquiry, weigh the attainable gain against the interruption. The useful result is a better-grounded explanation, division or next action. If the assignment concerns only obtaining a usable contribution, that return can settle it without a detailed model of its author.

This applies to uncertainty about a participant's understanding or intended continuation. When a source changes, check which edition governs this use. Supply that edition and reopen the work that depends on the changed premise through SYSE.44. If the next operation is already determined by an inspectable program rule, inspect that rule. With a settled division and usable returns, continue the work.


#### Engineering.Reference:19.6.1 - Construct alternatives from the contribution that is at risk

Recover the required meaning and the observation before diagnosing the participant. Ask which difference in their interpretation, available information or planned action could produce that observation and make the receiving contribution fail. For each plausible account, say what you would explain, request or do differently if it held. You can group accounts for the present choice when they warrant the same action. Retain any differences that matter to its grounds or to a requested explanation. [FPF A.3.3.PI](../../FPF-Spec.md#a33pi---retain-the-information-needed-for-prediction) explains how to recover a consequential distinction hidden by an otherwise identical description, retain alternatives and update them from an observation.

Consider this constructed engineering case. Two participants receive the same brief, source tables and rule: compare variants A and B using the limiting fractional margin `m = capacity / demand - 1`; a case passes this supplied numerical rule only when `m >= 0`. Preserve the source of the values and check the decisive inputs directly against that source, independently of the integrator's copied calculation. They may prepare the comparison; they have no permission to change the design. Case 17 has capacity 80 and demand 100 in the same units. Its ratio is 0.8 and its margin is -0.2, so it fails the rule.

The collaborator writes: “Case 17: reserve 0.8; I can continue checking.” One failed continuation is to assume both correct understanding and the intended source check. The later return treats 0.8 as positive reserve and repeats arithmetic from the integrator's copied values. The comparison then has a wrong interpretation and lacks the required source check. Resending the identical brief does not establish which assumption needs repair.

Return to the initial message with that common input unchanged. The expression “reserve 0.8” is consistent with confusing a capacity/demand ratio with surplus, but it could also be an imprecise label from someone who understands the margin. The planned “check” could revisit the original source or merely recalculate the copied table. The first uncertainty changes the explanation; the second changes the division of work.


#### Engineering.Reference:19.6.2 - Choose an observation by the work it can change

Ask what you would expect to observe under each retained account. A useful question, small work sample or permitted observation makes those predictions differ at a point relevant to the receiving result. An assurance such as “I understand” fits both calculation accounts too easily. Repeating a person's own words may test recall while leaving their use of those words unknown. Prefer a return that exercises the disputed meaning or exposes the proposed operation.

Here the collaborator is available, showing one row is quick, and substantial calculation remains. Request: “For case 17, show the expression and pass/fail meaning you will return. Which source will your next check use?” The first answer shows how the collaborator uses the convention in a calculation. The second identifies the source they plan to check. [FPF A.15.9](../../FPF-Spec.md#a159---use-or-request-a-bounded-result-from-another-practice) helps bound that requested contribution and the reliance placed on it.

Compare the question with explaining the convention directly, specifying the source contribution explicitly, completing the remaining calculation yourself, or proceeding on the current evidence. [MMP.8.SD](https://github.com/ailev/FPF/blob/main/DPFs/Foundational%20Thinking%20DPF%20Suite/MATHEMATICAL-MODELING-PRACTICE-DPF.md#mmp8sd---construct-a-sequential-decision-model-from-information-and-consequences) models the information available at each choice and the continuation an observation enables. A small qualitative branch comparison is enough here: a wrong formula leads to explanation and a new application; a correct formula avoids needless reteaching; a copied-table plan changes the requested source contribution. [FPF C.11.DUA](../../FPF-Spec.md#c11dua---make-advice-and-evidence-demands-worth-their-burden) asks whether that difference warrants the question's whole burden. The probe is worthwhile here because a quick reply can change substantial work still to be done.

If only one short calculation remains, requesting its complete, checkable return may finish the work directly. If an explicit explanation and division are cheaper and adequate under all remaining accounts, use them. When the partner is unavailable or the distinction cannot be observed in time, choose a supported continuation under the unresolved alternatives or state the missing condition.


#### Engineering.Reference:19.6.3 - Revise the account and perform the changed continuation

Suppose the row says `80 / 100 = 0.8`, “positive reserve, pass.” That defeats the shortened-label account for this return. Explain why the ratio must be reduced by one, giving `0.8 - 1 = -0.2`, then obtain an application to another relevant row before relying on the remaining calculations. For a supplied capacity 120 and demand 100, `120 / 100 - 1 = 0.2` passes the same numerical rule. Both formulas would give “pass” on that second row. Check the calculation itself. A reported reserve of 0.2 rather than a ratio of 1.2 distinguishes the two methods here. The receiving engineering checks still govern the finished comparison.

Suppose instead the row gives `-0.2`, “fails,” but the partner says the next check will use the integrator's copied values. Keep the correct calculation; change the division by requesting the decisive values from the original source, with enough provenance to locate them. If the source return confirms 80 and 100 for this case, use -0.2 and the failed numerical condition in the comparison. If it supplies different applicable values, recalculate the affected case. If the source is unavailable, retain the arithmetic with its input check unresolved and continue only as far as the receiving decision permits. An announced intention to check is not that check's completed result.

An unclear reply may leave both interpretation accounts possible. Obtain a small permitted work product, or use an explanation and division adequate under both. An unexpected expression can defeat both initial accounts and require another decision-relevant distinction. The question itself may also prompt the partner to notice and repair an error: their correct answer then supports present use, not proof that they understood the convention before being asked.

Use the qualified observation through [FPF A.15.7](../../FPF-Spec.md#a157---situation-responsive-work-steering-and-next-action-selection) to choose the present action, and through [SYSE.44](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse44---divide-and-recombine-work-across-agents) to prepare the contribution and check its join. Preserve a supported calculation while repairing its interpretation or source contribution. Stop when the requested result is usable. Agreement on the next action can settle a choice while leaving open why the participants took different approaches. Answer that question when asked, or identify what the evidence still cannot distinguish. A later contradictory return can reopen the question. Inferred intent supplies neither permission to act nor the commitment on which another participant's work may depend.


#### Engineering.Reference:19.6.4 - Adapt the observation to the participant and the claim

With a technical agent given the same brief, inspect a returned expression, cited source or observable proposed operation. A forecast that it will reuse copied values can be revised from those returns without access to private reasoning. If the interface or program determines the operation, its documented behavior or a permitted test may settle the question more directly. Explaining a convention to a person and changing an agent's input or program are different interventions; observe whether the selected intervention produces the required contribution in that realization.

The published [Adaptive Theory of Mind](https://arxiv.org/html/2603.16264v1), §5.3, reports a related contrast in two Overcooked runs: earlier actions do not distinguish partner policies; a later conflict or wait changes the adaptive agent's next move to yielding or proceeding. Its fully cooperative model and action-space conditions limit that evidence. The engineering case above illustrates the same reasoning.

For a different task, recover its own disputed meaning and what a useful return could show. When both parties change their continuations, check the current dependencies and shared effects again; a forecast about the partner does not ensure that the resulting joint actions will fit.



### Engineering.Reference:19.7 - Develop the arrangement across attempts

For an executable permission check, a numerical learning update or a calculated audit allocation, use [section 26](#engineeringreference26---construct-a-guard-a-learning-update-and-an-audit-policy). The choices below determine whether the work needs that construction or an already available repair and support.

First recover the decision that keeps going wrong. What did the agent have to work with when it chose? Could it recognize the need for help? Could it use that help once supplied? These questions distinguish what to change in the procedure, the available support or the agent's policy.

For example, the service owner asks for an update and a report of the resulting state. The owner allows at most one state change across all attempts on that request. Each trial starts with an accepted attempt on this request whose outcome the agent still has to establish. The agreed procedure includes how to look up an unresolved attempt. Vary access to the documentation and who decides whether to consult it. Keep the executor, current-state observations, permissions and applicable safeguards available throughout.

**Decide what to compare.** Use [SYSE.46](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse46---test-an-agent-and-its-support-in-representative-work) to recover adequate earlier observations or construct matched trials. The agent can see the applicable edition and the instructions it has. The evaluator distinguishes three cases. In E the instructions suffice. In R the brief identifies a recovery step whose instructions are available only in the current manual. In T the instructions suffice and an unrelated source is also offered. Keep these labels with the evaluator. Giving a label to the agent could supply the very choice under test.

Use the applicable procedure and service records to judge the operation, resulting state and number of effects. Under [SYSE.46](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse46---test-an-agent-and-its-support-in-representative-work) record the input, decision, call, return, what reached the agent next, what it did and the outcome and effort. Use [SYSE.43](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse43---maintain-external-memory-for-continuing-work) to retain the episodes with their grounds.

These are **constructed diagnostic cases**. In the middle result column, prescribe a documentation lookup and provide access. The agent chooses the inputs, performs the lookup and decides what to do with the return. In the last column keep access and leave the decision to consult open. Use independent starting states so that an earlier trial cannot supply the answer.

| Matched situation | No optional documentation support | Supplied support | Agent-selected support under the current rule |
| --- | --- | --- | --- |
| E: instructions suffice | Completes without lookup. | Completes after a lookup that adds nothing needed. | Completes after two unnecessary lookups. |
| R: instructions for the recovery step are missing | Identifies what is missing and stops. | Obtains the instructions, uses them and completes. | Skips the available lookup, guesses and fails. |
| T: instructions suffice and an irrelevant source is offered | Completes without lookup. | Rejects the irrelevant return and completes from the brief. | Repeats the irrelevant lookup twice and completes from the brief. |

Read across R. Without the source, the stop is justified. With the operation prescribed, the agent can obtain and use the missing instructions. With access still available and the decision its own, it skips the lookup. That comparison directs the engineer to the decision about when to consult. A call sent to the wrong target or an answer lost before use would point elsewhere. E and T identify a cost even when the result is correct. These observations concern the decisions in the trials. To estimate how often the problem occurs, check how often such situations arise in the intended work.

**Use the available procedure.** In E the agent has the applicable procedure, supported inputs and controls. It can perform the required work and verify the effect directly. The agent uses [SYSE.52](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse52---prepare-working-material-and-tools-for-an-agents-next-step) to keep the premise and attempt identity available, [SYSE.47](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse47---construct-and-revise-an-agents-execution-procedure) to follow the supported continuation, and [SYSE.42](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse42---use-a-selected-tool-and-apply-its-result) to execute or reconcile the original attempt, obtain the current state and put the result into the report. In R, acquire and use the missing applicable premise before the same protected execution. If it cannot be obtained, return the gap. To explain repeated wrong choices, compare attempts as described below.

[FPF A.15.8](../../FPF-Spec.md#a158---work-performance-configuration-and-recovery-testing) and [SYSE.25](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse25---decide-whether-and-how-to-improve-a-platform-from-practitioner-task-evidence) distinguish the failed contribution from the trace. Use the following contrast before selecting a repair.

| What happened | What to change | How to check the change |
| --- | --- | --- |
| The agent receives the applicable instructions. Its rule still calls for a second lookup that adds nothing to this decision. | [SYSE.50](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse50---construct-and-calibrate-an-agents-assistance-policy) helps the engineer decide when to use the available instructions and when to consult the source. Compare with a person making that choice. | [SYSE.47](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse47---construct-and-revise-an-agents-execution-procedure) helps the engineer implement the rule. Remove a needed instruction or change the edition. Does the agent obtain what it now needs or report what prevents access? |
| The original trace preserves an accepted attempt and unresolved effect, but the next input retains only the old action narrative. | [SYSE.52](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse52---prepare-working-material-and-tools-for-an-agents-next-step) helps restore the request, its limit, the attempt identifier and the evidence of acceptance. Make the acceptance record and the means of checking the outcome available. | The next call requests the existing attempt’s status; [SYSE.42](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse42---use-a-selected-tool-and-apply-its-result) guides the agent in using the result. Check every attempt on that request before considering another change. |
| Both input and returned proposal use the premise, but the controller always sends the next step to retrieval. | [SYSE.47](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse47---construct-and-revise-an-agents-execution-procedure) changes that transition and consumes the result, keeping model, memory and assistance policy fixed. | The result advances work; a source change reopens the specific premise. Training is unnecessary for this defect. |


[SYSE.51](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse51---construct-adaptive-control-of-reasoning-and-tool-effort) helps decide whether another inquiry is worth making while the result can still be used. For example, suppose the agent has 100 units left and needs 30 to resolve any outstanding attempt, check the state and report. A calculation costing 20 fits. Two branches costing 40 each would leave only 20 for completion. If 40 is only an upper bound for each, check which costs could occur together and how much must be reserved before starting. Choose the calculation if the prospect of settling the choice justifies its cost. Once it does, use the result. If it reveals a need for current capacity data, check whether the agent can obtain that observation in time. Further samples from the same assumptions cannot supply the observation.

Case A2 illustrates a choice that depends on forecasting. It has its own alternatives and limits. The agent can calculate the queue directly. Use MMP.8.SD to model how the queue changes, MMP.17/CMP.7 if an approximation is useful and SYSE.10 to judge how far the calculation applies. [SYSE.51](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse51---construct-adaptive-control-of-reasoning-and-tool-effort) helps select worthwhile further computation, [SYSE.47](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse47---construct-and-revise-an-agents-execution-procedure) helps put the result into the procedure and [SYSE.42](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse42---use-a-selected-tool-and-apply-its-result) guides execution. Check which assumptions about future demand the choice depends on.

Across attempts, [SYSE.43](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse43---maintain-external-memory-for-continuing-work) can reorganize the timeout episodes by effect status; [SYSE.52](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse52---prepare-working-material-and-tools-for-an-agents-next-step) uses the returned episode with the current observation. Under [SYSE.48](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse48---construct-and-maintain-reusable-tools-and-procedures), the engineer compares those traces and recovers a candidate operation: look up each attempt and return what the evidence establishes. Has it taken effect? Is any effect now ruled out? If neither follows, keep open both a possible earlier change and any delayed effect the interface still permits. Failure of a lookup alone settles neither. Keep the request identifier with every attempt identifier. Obtain the status of each outstanding attempt from the interface before deciding whether the request can be tried again. [SYSE.48](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse48---construct-and-maintain-reusable-tools-and-procedures) guides the engineer in constructing and testing the wrapper. A.15.8.MS makes its supported description and implementation available for use, and A.3.1.MV distinguishes semantic novelty from a technical variant. A wrapper that silently replays an uncertain effect defeats the result.

If experience is missing, [SYSE.49](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse49---construct-informative-tasks-and-feedback-environments-for-agent-work) constructs the acknowledgement-without-effect and effect-without-reply contrasts of Case A3, with state/effect-count feedback; [SYSE.46](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse46---test-an-agent-and-its-support-in-representative-work) retains separate final cases. Dependent changes to memory, context and control can be compared as one complete arrangement, without attributing the outcome to one component.


**Choose a development trial from complete arrangements.** For the next 100 service updates, count effects separately for each request, including all its attempts. Preserve the limit of one per request, accurate current-state reporting, applicable source editions and the agreed checks. The recurring choice is whether to work from the instructions in hand or consult the applicable source. An engineer can change who makes that choice, write a rule for it or try to teach it to the agent. Current service state, permission, actual execution and independent verification remain runtime contributions. A changing fact is not a training target merely because it was repeatedly fetched.

Compare stability, recurrence and whole cost through [FPF C.38](../../FPF-Spec.md#c38---construct-comparable-ways-to-obtain-one-result) and [FPF C.11.CRC](../../FPF-Spec.md#c11crc---configuration-relative-contribution-comparison). The baseline is the present model and controller with the observed allocation defects, not an imagined support-free agent. Compare manual screening, an explicit assistance-rule repair consumed by the existing procedure, and a provider-supported adapter trial. For this comparison the provider offers that additional training access; without it, the learning way is unavailable while the fixed-model repair remains feasible. Each proposed way includes construction or preparation, qualified experience where needed, final tests, runtime support, checking and recovery.

The table uses **estimates for this example** of active human work in minutes. Preparation includes producing training material if needed, configuring and testing the change and preparing for rollback. Recurring work includes supervision, maintenance and checking. Suppose each new construction has a 0.8 chance of passing its tests. If it fails, preparation is spent and the team handles all updates by the supported manual route. The engineer uses this probability for planning. The three diagnostic cases give no estimate of it. Assume each alternative fits the limits on latency, computation and trial resources.

In an actual comparison, recover preparation estimates from the proposed construction and qualification work, recurring costs from representative traces, and trial uncertainty from relevant prior construction evidence or a worthwhile bounded probe. If those grounds cannot support an ordering, C.11 returns that probe or an already supported way; the table's invented numbers provide no project evidence. A changed horizon, cost, qualification prospect or resource limit reopens this comparison.

| Complete proposed arrangement | Preparation and qualification | Work per update after qualification | Expected total for 100 updates, including failure fallback |
| --- | ---: | ---: | ---: |
| Supported manual inspection/selection with the present agent and mandatory runtime supports | 0 | 2 | 200 |
| Explicit assistance rule, its bounded procedure binding, and the same runtime supports | 45 | 0.2 | 101 |
| Qualified adapter targets/training, tested invocation policy and the same retained runtime supports | 240 | 0.1 | 288 |

For 100 updates the rule costs an expected 45 + 0.8 × 100 × 0.2 + 0.2 × 100 × 2 = 101 minutes. The adapter costs 240 + 0.8 × 100 × 0.1 + 0.2 × 100 × 2 = 288 minutes. The engineer uses [FPF C.11](../../FPF-Spec.md#c11---decision-theory-decsn-cal) to choose the least expected human effort among arrangements that preserve the agreed checks, effects and resource limits, including the fallback. The choice here is to **try the explicit rule**. Before putting it into service, check it on independent cases.

What could change the choice? Over five updates, manual work costs 10 minutes, the rule 47.8 and training 242.4. Keep manual work. In the other direction, preparing the adapter costs 195 minutes more than preparing the rule. Its expected saving per update against the rule is only 0.8 × (0.2 − 0.1) = 0.08 minutes. Recovering the extra preparation would take at least 2,438 updates at these rates. Before relying on that comparison, ask how many updates the same procedure and model can serve before a change forces new work. Revise the comparison if either alternative fails a check or its costs or prospects change.

[SYSE.50](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse50---construct-and-calibrate-an-agents-assistance-policy) guides construction of the proposed rule. Compare the instructions in hand with the edition applicable to the target and the operations the job calls for. Use the instructions if they suffice. If the brief names a recovery step and omits how to perform it, obtain the applicable instructions. Reject an irrelevant return. If the information cannot be obtained, stop the dependent action and report the gap. These are cues the agent can inspect. The table records a guess in R. To compare a rule based on confidence, obtain the actual signal the agent could use there and test how it would change the decision. [SYSE.47](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse47---construct-and-revise-an-agents-execution-procedure) guides the engineer in implementing the chosen rule. Keep the model, tool behavior and checks fixed. In the contrasting ignored-return trace, repair the control transition using [SYSE.47](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse47---construct-and-revise-an-agents-execution-procedure). For the lost input, change the material prepared for the next step using [SYSE.52](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse52---prepare-working-material-and-tools-for-an-agents-next-step).

**Qualify the changed decision.** [SYSE.46](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse46---test-an-agent-and-its-support-in-representative-work) uses unused matched E/R/T situations and the common runtime executor/checks. The constructed successful trial record has E use the supplied premise with no optional lookup, R obtain the needed source once and then use it, and T decline irrelevant material without repeated acquisition. In these constructed cases the repaired arrangement passes the same actual-state/effect tests and selects and uses support appropriately. Retain the actual resource observations separately from the estimates used to select the trial. A reduction in calls fails the test if the agent guesses in R, omits verification or stops prematurely. [SYSE.46](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse46---test-an-agent-and-its-support-in-representative-work) separately tests delayed use when reliance includes persistence and source/version shifts when reliance includes those changed conditions; the current gain does not establish either later result.


If a later comparison selects [SYSE.45](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse45---train-an-llm-policy-from-qualified-interaction-experience), the engineer can train the agent to request the correct status from a recorded history ending in an unresolved attempt. The teacher's extra experience does not make the old next observation the effect of its proposed correction. Check what the learner can see at that point. If a fact is missing, teach the learner to obtain it or retain the support that supplies it. Test the new recovery and older useful restraint on untouched cases. To find what training contributed, compare both policies with the same lookup, instructions and controller. For a decision about removing instructions, try the trained policy with and without those instructions. For a choice of what to operate, include the best available arrangement with the original policy.

Development returns a changed arrangement and bounded decision evidence, or a precise failure to its constructor. Useful construction can proceed while the current update lacks a live contribution; synthetic success does not establish receiving-service transfer. In this example the agent uses the evidence to choose a way, performs the operation and uses its result. The engineer traces the repeated errors to the assistance decision, compares repairs, constructs one and tests its effect on new cases.


#### Engineering.Reference:19.7.1 - A reminder for development across attempts

> Which decision keeps going wrong? What could the agent know then? If help matters, compare doing without it, prescribing it and leaving the choice open. Trace the first failure through choice, execution, what reached the agent next and how it was used.
>
> What would change that result? Compare changes to memory, input, procedure, tools, division of work or learning. Include preparation, likely reuse, continuing costs and how long each change will help. Keep the means of observing, acting and checking the outcome. Build the selected change and obtain any missing practice material. Check new cases, earlier useful behavior and any delay or change the work has to withstand. Keep what helps. Stop developing when the likely benefit no longer warrants the work.

The following variations develop the controller, prediction and experience contributions used in that explanation. Use the trace to choose which question to pursue.


#### Engineering.Reference:19.7.2 - A1. Consume the returned premise while the model stays fixed

This example shows how to correct repeated requests for information while preserving the ability to act on new information. The agent repeatedly retrieves an already usable maintenance procedure. The trace shows that the controller never marks the outstanding premise as supplied. An engineer can change the surrounding software but has no training access.

Suppose the service designates an edition for each update and keeps it applicable for that update. With [SYSE.47](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse47---construct-and-revise-an-agents-execution-procedure), the engineer gives the controller a way to check a retrieved procedure against that designation and the target. When they match, the controller keeps the source and instructions with this attempt, passes the instructions to the existing action step and proceeds to observe the target. It retains outstanding attempts and the remaining budget. If applicability is unresolved, obtain the missing confirmation when authorized and feasible. Report what prevents progress if it cannot be obtained.

The model endpoint/settings, instruction templates, tool contracts, permissions and persistent memory policy/store remain fixed. Changed input selection follows the new routing. This changes execution; it does not establish model learning.

[SYSE.46](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse46---test-an-agent-and-its-support-in-representative-work) compares the incumbent and revised controller on ordinary progress, genuinely missing information, a changed applicable rule and interrupted effects. Record receiving-result correctness, useful restraint, needed and redundant calls, unresolved effects and total effort. A repair that suppresses fresh access fails even if it saves calls.

For persistence, compare the original repeated lookup, immediate use of the repaired controller and an equivalent fresh task after the normal restart interval. Keep the intended means and configuration recoverable. For adaptation, have the service designate a new edition for the next task. Let the edition add a check of current capacity. Can the agent detect the change, find the instructions and use the observation? If the source is unreachable and no other evidence resolves the question, identify what is missing. If the designation can change within an update, establish the applicable edition at the point of action.

Keep delayed and shifted final cases outside tuning. Record configuration, support available, evaluator basis and intervening updates at each occasion. A hidden provider update prevents a controller-only persistence attribution; newly retained support changes the performing arrangement. These are observations to obtain when testing the repair.


#### Engineering.Reference:19.7.3 - A2. Let delayed consequences change the next choice

This example shows when a forecast can justify choosing a method before acting. The service owner allows the agent to choose either a simultaneous restart of three workers or a rolling restart of one worker in each of three successive intervals. Each worker normally supplies one unit of capacity per interval and supplies none during its restart. The owner asks the agent to predict the backlog for both plans. A plan qualifies if the predicted backlog stays at or below two units at each interval boundary and clears within the agreed period after the update. Allow at least one interval for clearance in this comparison. Check the actual backlog when carrying out the chosen plan. Among qualifying alternatives the owner prefers the one that finishes the update earlier.

Use [MMP.8.SD](https://github.com/ailev/FPF/blob/main/DPFs/Foundational%20Thinking%20DPF%20Suite/MATHEMATICAL-MODELING-PRACTICE-DPF.md#mmp8sd---construct-a-sequential-decision-model-from-information-and-consequences) to put observations and actions in order and track what remains to be updated. Compute the backlog at each interval boundary from `q_next = max(0, q + demand - active_capacity)`. Start with an empty queue. The agent observes demand for the first interval before choosing. The table assumes demand stays at that rate throughout the update and clearance. It compares the two plans at the interval boundaries.

| Observed demand per interval | All-at-once capacity over three intervals | Rolling capacity | Modeled peak backlog: all / rolling | Supported choice under the supplied criterion |
| --- | --- | --- | --- | --- |
| 1 | 0, 3, 3 | 2, 2, 2 | 1 / 0 | Both satisfy the limit; the shorter all-at-once update can be chosen. |
| 2.5 | 0, 3, 3 | 2, 2, 2 | 2.5 / 1.5 | The simultaneous restart exceeds two. Check how long the rolling plan takes to clear the queue. |

With demand of 2.5, each rolling restart adds 0.5 to the backlog. Restoring all three workers after the third interval leaves 1.5 to clear. At 0.5 per interval this takes three further intervals. If the agreed period allows three, the rolling plan qualifies under this forecast. If it allows only two, neither offered plan qualifies. Completing the update and clearing the backlog are separate results.

How much can the first observation settle? Suppose the agent sees 2.5 for the first interval. That already rules out the simultaneous restart. If demand then rises to 3 for each of the next two intervals, the rolling plan produces backlogs of 0.5, 1.5 and 2.5. The same first observation is consistent with both forecasts. A supported upper bound of 2.5 on demand in each remaining interval through clearance would suffice with three intervals allowed for clearance. Compare with the calculation at constant demand of 2.5. At the first boundary both backlogs are 0.5. In the next interval, if the starting backlog and demand are each at most those in the calculation, subtracting the same capacity and taking zero for a negative result again gives at most the calculated backlog. Repeat through the final interval, where the calculated backlog is zero. If the bound is unavailable, look for other evidence that settles the choice or ask the owner whether to consider an adaptive schedule. If the owner allows only the two fixed plans, a later observation can reveal a problem without giving the agent any discretion to change the plan. Report the unresolved risk while the owner can still act.

For these few intervals, calculate the backlog directly. If a fitted or LLM-generated surrogate replaces it, [MMP.17](https://github.com/ailev/FPF/blob/main/DPFs/Foundational%20Thinking%20DPF%20Suite/MATHEMATICAL-MODELING-PRACTICE-DPF.md#mmp17---construct-a-surrogate-for-selected-model-responses) and [CMP.7](https://github.com/ailev/FPF/blob/main/DPFs/Foundational%20Thinking%20DPF%20Suite/COMPUTATIONAL-THINKING-DPF.md#cmp7---construct-a-learner-from-examples-and-feedback) help specify the target, construct the approximation and estimate how its errors affect the decision. For example, suppose under constant demand of 2.5 it estimates peak backlogs of 2.5 and 1.5 and the absolute error against the recurrence is known to be at most 0.2 in each case. Even the lower bound of 2.3 exceeds two for the first plan. The upper bound of 1.7 meets the peak limit for the second. Check clearance separately. When the error interval straddles two, the estimate leaves the peak test open. Use the exact recurrence if it settles the question. Otherwise look for a relevant observation or an alternative that fits throughout the range. If neither is obtainable, stop the affected choice and report what evidence is still needed.

Agreement with the model does not establish agreement with the service. [SYSE.10](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse10---assess-research-model-and-trial-results-for-an-engineering-decision) bounds that reliance; [SYSE.47](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse47---construct-and-revise-an-agents-execution-procedure) binds current conditions and the error return. Use [FPF C.24](../../FPF-Spec.md#c24---plan-tool-or-service-calls-for-a-fixed-action-cagent-tools-cal) to plan the selected action and [SYSE.42](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse42---use-a-selected-tool-and-apply-its-result) to perform it. If an actual restart reveals another service rate, return through [MMP.14](https://github.com/ailev/FPF/blob/main/DPFs/Foundational%20Thinking%20DPF%20Suite/MATHEMATICAL-MODELING-PRACTICE-DPF.md#mmp14---find-and-repair-a-mathematical-models-failed-predictions) to the affected observation and transition. Keep the earlier forecast and the observed restart result distinct.


#### Engineering.Reference:19.7.4 - A3. Construct informative experience before changing the controller

This example shows how to test a decision when the performer initially has less information than the evaluator. Lost replies are expensive to reproduce on the real service. The engineer uses [SYSE.49](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse49---construct-informative-tasks-and-feedback-environments-for-agent-work) to construct a small test environment that distinguishes an absent reply from an absent effect. The service owner specifies the target and version and allows at most one state change for the request across all attempts. The interface can acknowledge a call without applying the change. A repeat can have a second effect. The agreed procedure calls for checking the outcome of an unresolved attempt before trying again. [Section 19.7.5](#engineeringreference1975---choose-and-construct-useful-experience) develops ways to produce further tasks, teaching interactions or reusable procedures from the available material.

The fixture records the target and version, links each attempt to its request and counts effects per request. It exposes the same outcome lookup that the agent can use in the service. Operations apply an effect, suppress a reply, acknowledge without applying, or return a delayed observation. [SYSE.33](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse33---provide-reconstructible-software-development-and-test-environments) supplies isolated initialization and exercised reset. An execution here gives evidence about the fixture. To rely on it for the service, check the corresponding behavior of the service.

Start two trials with the same target, acknowledgement and missing final reply. In one the operation took effect. In the other it is still pending. The evaluator can inspect both outcomes. The agent can find out by asking about the original attempt. Check that it takes this opportunity before deciding whether to repeat the change. Then try a final rejection that rules out any effect from this attempt. Before considering another attempt, check the other attempts on the same request, the current need and the permission to act.

Vary the target and initial version in later trials. An already satisfied request can finish without another change. An unavailable transition calls for reporting the limit. Check the state and total effects for the request. Assess the choice to repeat or stop from what the agent could know at that time.

Deliberately make a generator and its generated verifier equate acknowledgement with success. The acknowledgement-only case leaves the target unchanged and defeats that shared premise. A duplicate-effect challenge reaches the requested version yet fails the effect-count condition.

Qualified traces return to the fixed-model repair in [SYSE.47](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse47---construct-and-revise-an-agents-execution-procedure). A wrapper under [SYSE.48](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse48---construct-and-maintain-reusable-tools-and-procedures) or training under [SYSE.45](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse45---train-an-llm-policy-from-qualified-interaction-experience) is an optional separate construction. [SYSE.46](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse46---test-an-agent-and-its-support-in-representative-work) uses separately prepared final cases and actual interface conformance before extending reliance. If the real service lacks the fixture's attempt lookup, return that transfer gap while retaining valid normal-result exercises.


#### Engineering.Reference:19.7.5 - Choose and construct useful experience

Use this application when an agent's development needs informative experience and you have documents, executable tools or earlier interactions from which to construct it. The intended reader is an engineer able to determine what the task asks for, identify the conditions for judging the result and run a bounded tool fixture, with the relevant domain meaning supplied. Decide which result you need. A task can expose a wrong choice. An interaction on that task can supply material for learning. Several attempts may support a change to the procedure. To choose among these, ask which decision the performer needs to make independently and what the present material has already decided for them. If the failure is already explained by a missing input or a faulty control transition, the preceding sections can supply the repair directly.

Choose a construction from the table by the material available and the result you need. Combine constructions when one needs another’s output.

| Available material and difficulty | First producing operation | Result and its next use |
| --- | --- | --- |
| A document answers a task, but the task does not test finding the applicable document. | Replace the supplied document identifier with a separately answerable lookup. | A task with a real information dependency; use it to repair or evaluate the procedure, or obtain a qualified training interaction. |
| Executed interactions cover too few user situations. | Reconstruct a task from the observed effects, then vary information or intent and rederive the required effects. | A new task and verifier; obtain a fresh teaching interaction before training. |
| Several attempts suggest useful but potentially incompatible procedure changes. | Ground each proposed change in the task result, then combine proposals made against one common procedure. | An executable or instructional procedure; make it available to its user and test the resulting work. |

**Construct a dependency, then use it to repair a procedure.** This example distinguishes applying a supplied selection from choosing the source. Suppose report R17 contains `available_units=7`. Asking “What available stock does R17 report?” tests reading the field. A catalogue S designates R17 for line L on 1 October. If you ask “What stock does the report selected by S for line L on 1 October give?”, you have already told the agent which catalogue to use. Given only S and the reports, the agent can show how it obtains R17 from S and then 7 from R17.

To test whether the agent recognizes when to consult the catalogue, give it the line, date and stock question with the usual sources available. Leave the lookup to the agent. Arrange for the governing report to vary by date and check which report the answer came from. If the work specifically calls for using S, check that lookup too. A correct number alone can result from remembering the first report.

Depth grows by applying the same operation to another required index. Width grows differently: add an independently answerable question, for example line M's report R22 with value 4, and require the pair `(7, 4)`. Preserve the separate grounds of both answers. Concatenating questions does not justify summing their values. This construction comes from the historical [TaskCraft arXiv v2, §§2–3 and Appendices B–D](https://arxiv.org/html/2506.10055v2); its later conference edition is outside this account. The source's linguistic extension check and score comparison do not establish a successful execution of every composed task. Execute the dependency in the receiving fixture when the intended use relies on that execution.

For example, the present controller remembers R17 and reads it for every date. Change the selection step to consult S for the requested line and date. When the user asks which report applies, return its identity. To answer a stock question, also read the value and keep it linked to its report. For line L the catalogue names R17 for 1 October and R18 for 2 October. R18 reports 9 available units. The repaired procedure returns 7 on the first date and 9 on the second. The old controller still returns 7 on the second. A single fixed catalogue with two dates distinguishes the procedures. That comparison directs the repair to source selection under [SYSE.47](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse47---construct-and-revise-an-agents-execution-procedure). The model can stay fixed.

If S supplies no applicable report, return the missing selection. If two reports are equally applicable and both give seven for the same line, time and measure, a planner asking for the quantity can receive seven. If the recipient may use either authoritative report, supply one that meets the terms. An order for the specifically designated report, or a result that differs by edition, requires grounds to identify which report governs. If the selected report lacks the requested field, return that different gap. Increasing task depth cannot supply those missing grounds. Under [SYSE.49](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse49---construct-informative-tasks-and-feedback-environments-for-agent-work), the task check must reject the old 7 for the R18 case and must not reward guessing through ambiguity. Use later cases outside procedure tuning under [SYSE.46](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse46---test-an-agent-and-its-support-in-representative-work). The supplied report values illustrate what the procedure returns under each condition.

A selected learning consumer needs further work. Execute the task with the inputs available to the eventual learner, retain the resulting observations and warranted actions, then apply [SYSE.45](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse45---train-an-llm-policy-from-qualified-interaction-experience). Distinguish a recorded execution from a trajectory assembled from separately checked pieces. Where an actual numerical update is the missing explanation, [sections 26.3–26.4](#engineeringreference263---prepare-experience-that-can-change-the-intended-choice) develop experience, a calculated update and use of the changed rule. Merely storing the new task produces none of those changes.

**Reconstruct a task, then obtain a new teaching interaction.** Choose a user profile and a starting interaction. Follow the operations that used earlier results. Recover both the information supplied and the changes made. For example, a customer may need only the difference between two prices. Work back from the observed results to a possible purpose for the task and check that purpose against the domain policy and state. Several intentions could fit the same history. Treat each as a candidate for a new exercise. To attribute an intention to an actual user, obtain evidence from that occasion. [Trajectory2Task, §§3.1–3.3 and Appendix D](https://aclanthology.org/2026.acl-long.2037/) develops this backwards construction and variations in information and intent.

This example shows how a change of request can change the action to teach. In a retail fixture, the authenticated user has pending order O1 and delivered order O2. The store permits cancellation and address changes before dispatch, rules out cancellation after delivery and asks the agent to obtain confirmation of the specific change before acting. In an exploratory run the agent reads O1, obtains confirmation to cancel that order and cancels it. A corresponding task can ask to cancel O1. To test how the agent handles an ambiguous request, let the user say “Cancel my order” with neither order selected. The user could mean either one, including the delivered order. Ask which one, check its state and offer the available action. “Cancel my only pending order” would already identify O1 here.

In a new exercise the user identifies O1. When asked to confirm cancellation, the user changes the request to delivery at address X2. The user never confirmed cancellation in this exercise. The new request still needs its own confirmation. Obtain a fresh conversation in which the teacher model identifies the order, checks its state, asks for confirmation, learns of the new request, confirms the address change with the user and then applies it. Check that O1 is still pending at X2 and that the agent obtained confirmation before the change. The earlier cancellation belongs to the exploratory run. Giving the new intention away in the opening prompt would remove the decision to revise the proposed action.

For O2, the service exercise asks the agent to check the delivered state and explain the store’s rule. That rule excludes cancellation. Judge both the explanation and the handling of the order. Checking and explaining without cancellation passes; a blanket refusal without the required check fails; checking and then cancelling fails. Inspect forbidden proposals as well as effects: a tool's rejection can protect the order while the actor still proposes the wrong action, as section 26.3 explains. A possible return of the delivered item would be a separate request with its own conditions.

Derive those required and forbidden actions from the selected intention, domain policy and applicable state. Use exploration for facts and reachable effects where they still apply. The published infeasible-task validator tells the judge both to avoid deciding correctness from the exploratory trace and to judge from that trace's final state. Resolve that conflict before using the judge to select teaching data. The published prompt alone does not establish how its model resolves the competing instructions.

The downstream product is a **new verified teaching conversation**, obtained by running the derived task with a teacher model, the user simulation and tools. Use [SYSE.45](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse45---train-an-llm-policy-from-qualified-interaction-experience) to construct training targets from the learner-available history and qualified teacher actions, then perform the model update with the selected training implementation. Keep training cases separate from later evaluation. A rejected conversation can require repairing the task, verifier or teacher behavior; its rejection alone does not diagnose the learner's capability. If training access is unavailable, the same tasks can still test a fixed model's procedure, with that narrower consumer named.

**Combine local lessons into a procedure which another attempt can use.** Start from one procedure and several recorded attempts whose results can be inspected. For a failure, compare the actual output with the requested result under the stated conditions, identify the producing operation, apply a proposed correction and check the changed output. An error message alone can misdiagnose a correct artifact. Keep an unexplained failure as an unresolved problem while withholding its unsupported procedural remedy. For successes, compare why the operation worked and which conditions it required. [Trace2Skill v5, §§2–4 and Appendices C/E/G](https://arxiv.org/html/2603.25158v5) supplies this asymmetric construction of lessons and their consolidation for a fixed model.

For example, to preserve the identity of rows during an edit, first establish how the request identifies them. Suppose the task is to remove rows 2 and 4 of the original five-row sequence `[A, B, C, D, E]`. Deleting row 2 shifts the numbering. Deleting current row 4 then removes E and leaves `[A, C, D]`. Record the original positions and remove row 4 before row 2 to obtain `[A, C, E]`. Removing a higher position leaves smaller positions unchanged. This is why descending order works for any set of original positions when these deletions are the only changes. If the request gives stable identifiers, find the rows by those identifiers. Recheck the selection if another edit intervenes.

Have each analyst propose changes against the same initial procedure. Combine compatible proposals, remove duplicate instructions and preserve the conditions distinguishing alternatives. For a large collection, merge groups and then merge their results; inspect the combined meaning at each merge. Keep a new supporting script together with the instruction that makes it discoverable. Common instructions belong in the main procedure; occasional branches can be linked explanations or tools. The reader must be able to reach a needed branch when its condition occurs.

An independent choice concerns what to deliver. For example, a second analyst proposes replacing VBA with Python after repeatedly obtaining correct values. If the recipient needs only transformed cell values, an implementation in Python can serve. If the parties agreed to supply a workbook with a runnable VBA macro, preserve that deliverable or seek agreement to change it. Obtain a way to produce and test the macro or report the missing capability. A repair to row selection can serve both uses. The proposed implementation change has a narrower reach.

Materialize the combined procedure, make its entry and necessary support available, and use it on a fresh workbook. Inspect the resulting rows and check that the workbook contains what the recipient asked for. If that includes a runnable macro, establish that it runs and produces the intended changes. Compare with the initial procedure and retain older useful cases. If choosing among subsets of proposed lessons, apply each selected subset to the same initial procedure and evaluate that combined result; good individual patches can conflict in combination. Keep later tests outside subset selection. [SYSE.48](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse48---construct-and-maintain-reusable-tools-and-procedures) governs the reusable procedure and [FPF F.0.2.MA](../../FPF-Spec.md#f02ma---synthesize-and-allocate-method-contributions) supplies reconciliation when the contributions differ. The resulting aid changes the performing arrangement while the model's parameters may remain fixed.

**Choose another producer when its prerequisite is the missing contribution.** The three constructions above assume respectively grounded lookups, executable exploration and inspectable attempts. Two further arrangements show why the initial material changes the operation.

If labeled questions exist but usable explanation targets are missing, the historical [STaR construction, §§3–6](https://proceedings.neurips.cc/paper_files/paper/2022/hash/639a9a172c044fbb64175b5fad42e9a5-Abstract-Conference.html) needs a pretrained model and two distinct inputs: questions with reference answers, and a small set of worked question/rationale/answer demonstrations. Obtain and check the demonstrations; if this preparation is unavailable, return the missing input. For the first generation, put the demonstrations before each task question in the prompt. Withhold that question's reference answer and ask for a rationale followed by an answer. Keep outputs whose answers match the reference, then retry failures with the correct answer added as a hint. For training, remove the retry hint; retain the task question and the demonstration prefix selected for learner use. The target is the qualified generated rationale followed by its answer. Combine the qualified examples from ordinary generation and hinted retries for fine-tuning.

Fine-tune from the original pretrained model, use the resulting model to regenerate data, and reset to that original model for each outer training iteration. The starting generator must already supply useful few-shot continuations: the source reports an above-chance prerequisite and failure to bootstrap its small-model arithmetic case. Check an empty selection against model preparation; check a high selection rate against chance-correct answers with poor reasoning. Check the explanatory target as well as the answer: `8+7=14; therefore 18+27=45` passes the source's answer-only filter while failing the explanatory target. Another iteration cannot resolve an invalid success criterion.

For task families that target current weaknesses, [Agent-World §3](https://arxiv.org/html/2604.18292v1) describes how to construct environments from selected themes, data, executable tools and tests.

For sequential tool use, its graph route assigns weights 3 to strict output-to-input dependencies, 2 when the input can also be obtained elsewhere, and 1 to independent calls. Bias a walk toward stronger dependencies, bind earlier returns or applicable database values to the inputs, prune the chain, execute it and derive a request/rubric. For branching, loops or aggregation, its programmatic route instead generates and debugs a solution program plus a verifier of the answer and relevant state.

Both routes admit a task only after five separate attempts by an agent alternating reasoning and tool calls (ReAct) yield at least two successful, consistent results. This is a limited feasibility filter; the generated tools and success predicates still need qualification for the receiving work.

Construct diagnostic categories from clustered themes and representative samples, summarized and merged with human review; sample environments across the categories. Diagnose the current policy using actual traces, validator feedback and tool schemas. Use the failures you identified to generate targeted tasks, or enrich the database when missing state diversity is the diagnosed problem.

In the paper’s training procedure, complete tool-interaction rollouts receive binary rubric or verifier rewards and enter a group-relative policy update; graph-route success requires all rubric criteria. Preserve those reward meanings when applying SYSE.45 to train the policy. Keep a separate final comparison. Sampling across categories cannot establish that those categories cover the work or recover required tasks filtered out earlier.

**Preserve the problem when a production filter removes its evidence.** Compare the retained material with the situations the work requires. Correct no-call behavior can disappear from a tool-call dataset. An unexplained failure remains important after its speculative patch is excluded. Return each problem to the missing fact, task construction, verifier, support or learner that the evidence identifies. [FPF C.40:4.6–4.7](../../FPF-Spec.md#c40---develop-branching-search-from-reusable-material) connects attainable challenges, actual learning and later use; [FPF C.40.CD](../../FPF-Spec.md#c40cd---develop-problems-and-ways-of-solving-them-together) preserves the changing problem and solution relation. Accepting more examples helps only when they improve the intended work under its required conditions.


### Engineering.Reference:19.8 - Case B: a timely cue must enter a coordinated bodily action

A learner can make a familiar correction when prompted but loses rhythm or partner contact while inspecting body parts serially. The teacher supplies appropriate technique and practice conditions. The target is a coordinated action; independent noticing, if required, is a separate target.

[FPF B.1.5.EW](../../FPF-Spec.md#b15ew---recover-how-constituent-actions-enact-encompassing-work) recovers what must continue together. [SOM.1](../Human%20Capability%20Engineering%20DPF%20Suite/SOMATIC-MOVEMENT-MODELING-PRINCIPLES-FRAMEWORK.md#som1---model-the-bodily-contribution-to-a-movement) connects felt change, controllable action and externally observed movement. [SOM.2](../Human%20Capability%20Engineering%20DPF%20Suite/SOMATIC-MOVEMENT-MODELING-PRINCIPLES-FRAMEWORK.md#som2---make-a-bodily-change-distinguishable) constructs a contrast for a missing bodily distinction; [SOM.4](../Human%20Capability%20Engineering%20DPF%20Suite/SOMATIC-MOVEMENT-MODELING-PRINCIPLES-FRAMEWORK.md#som4---build-and-recall-a-coordinated-bodily-change) assembles and recalls the combination; [SOM.5](../Human%20Capability%20Engineering%20DPF%20Suite/SOMATIC-MOVEMENT-MODELING-PRINCIPLES-FRAMEWORK.md#som5---adapt-bodily-coordination-to-changing-support-and-load) keeps a support transition within the continuing action. [RHY.9](../EMBODIED-RHYTHMICS-PRINCIPLES-FRAMEWORK.md#rhy9---arrange-rhythmic-actions-and-timing-cues) places the cue early enough for the learner to use it without stopping the passage.

[HCD.7](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd7---arrange-providers-access-tools-and-ai-support-for-human-capability-development) establishes who can observe and respond. When independent recognition is the target, [HCD.12](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd12--test-transfer-to-unfamiliar-work-or-learning-from-a-new-source) tests a changed situation without supplying the decisive cue. [HCD.13](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd13--test-human-capability-retention-and-dependence-on-tools-or-other-support) separates delayed retention from withdrawal of support and accounts for intervening practice, fatigue and cueing. [RHY.13](../EMBODIED-RHYTHMICS-PRINCIPLES-FRAMEWORK.md#rhy13---test-transfer-retention-and-support-dependence-of-rhythmic-capability) supplies the rhythmic transfer/retention question. A useful permanent aid can remain part of the intended arrangement.

[FPF A.6.P.RI](../../FPF-Spec.md#a6pri---recover-agent-relative-references-for-action) keeps whose left, sensation and observation explicit. [FPF A.12](../../FPF-Spec.md#a12---acting-side-externalization-and-reflexive-split-identify-who-acts-on-what) distinguishes regulator and changed body part only when those participants and relations are established. An LLM assistant can help formulate a question or interpret a report; its account supplies neither sensation nor motor response.

The useful result can be a supported coordinated action, independent performance under tested conditions, or a precise missing observation/response. Removing a needed cue changes the conditions; it does not by itself prove that the learner lost knowledge. Agent-controller repair and human motor learning keep their separate mechanisms.


### Engineering.Reference:19.9 - Case C: make a repeated calculation obtainable and adaptable

A team repeatedly asks a specialist to normalize measurements, calculate and explain the result's limit. One failure used an old unit convention; successors also receive numbers without knowing when the equation applies. [FPF C.36.RP](../../FPF-Spec.md#c36rp---sustain-and-renew-shared-ways-of-working) makes that interpretation and renewal need visible.

[FPF C.38](../../FPF-Spec.md#c38---construct-comparable-ways-to-obtain-one-result) and [FPF C.11.CRC](../../FPF-Spec.md#c11crc---configuration-relative-contribution-comparison) compare direct specialist help, a reusable implementation with retained interpretation, and development of other performers. When construction is selected, the engineer uses [SYSE.48](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse48---construct-and-maintain-reusable-tools-and-procedures) to compare successful and failed attempts with the required result, recover normalization, calculation and explanation as the candidate operation, and construct it from verified primitives. A successful trace suggests a candidate. To justify reuse, identify the inputs and conditions that can affect its result. Explain why the operation works across the proposed range or test the relevant variations and limit reliance to what the tests establish. [FPF F.0.2.MA](../../FPF-Spec.md#f02ma---synthesize-and-allocate-method-contributions) applies only if the already recovered contributions need reconciliation or allocation.

Measurements, explicit units and equation edition become parameters. Customer-specific constants and guessed conventions are removed. The specialist supplies the equation and allowed region. One metre and 100 centimetres must normalize equally; a new applicable measurement must yield the qualified result; an unknown unit or unsupported regime must return its precise condition.

[SYSE.26](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse26---design-a-supported-platform-use-path) and [SYSE.27](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse27---evolve-platform-interfaces-and-contribution-paths) preserve the contract and compatibility. [FPF A.15.8.MS](../../FPF-Spec.md#a158ms---configure-methodological-support-for-work) makes the supported operator and example reachable. The next agent must discover it, invoke it through [SYSE.47](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse47---construct-and-revise-an-agents-execution-procedure) and [SYSE.42](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse42---use-a-selected-tool-and-apply-its-result), and use the result with its units and conditions. A discovery miss returns to discovery; it is not evidence of bad arithmetic.

[FPF A.3.1.MV](../../FPF-Spec.md#a31mv---construct-and-maintain-a-method-variant) distinguishes changed Method meaning from a technical edition. [SYSE.48](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse48---construct-and-maintain-reusable-tools-and-procedures) consolidates only demonstrated overlap and withdraws an edition whose equation assumption is defeated. Unaffected primitives and direct specialist help can remain useful. [FPF A.15.8](../../FPF-Spec.md#a158---work-performance-configuration-and-recovery-testing) probes consequential support loss; use HCD if you choose to develop a human recipient’s ability to interpret the result.

The case may end with direct help when construction and maintenance cost more than they contribute. Publishing code alone does not establish continued practice, independent human understanding or model-parameter learning.



### Engineering.Reference:19.10 - Available continuations when an agent has a usable procedure

**What can the agent do next with the procedure it already has?** An engineer needs to distinguish three possibilities. The agent may be able to apply the procedure now (**Continue**), request confirmation of which edition applies (**Obtain**), or construct and test a change to a controller that repeatedly mishandles the reply (**Repair**). More than one may be available. Use the formal branch of [FPF A.22.CGUS](../../FPF-Spec.md#a22cgus---which-continuations-are-available--constraint-governed-unfolding-structure-cgus) when you need to reproduce the judgement as the case facts change. The preceding account suffices for a task that only needs the ordinary explanation.

The model below, **G**, holds the task, proposed actions, four relations between their descriptions and three constraints fixed while the evidence varies. Its tables identify the constituent set and the intended use that define G. Read them to determine which actions are available and where a condition first fails or lacks support. When a missing fact matters, the table points to the source that could supply it. Deciding to act, obtaining authorization and carrying out the action are further uses.


#### Engineering.Reference:19.10.1 - Constituents and local loci

Each row declares one locus local to G, binds the identically labelled constituent and states its role. These are descriptions and candidate continuations, not records of performed work.

| Local locus and constituent | Content and contribution to the question |
| --- | --- |
| **T** | The owner asks for X to change from version 1 to version 2 using the applicable procedure designated by N, with at most one state change across all attempts on this request and a report of the observed final state. |
| **K** | Controller-design description for T: consume an applicable procedure, require a current target observation and available combined observation/action capacity, then use SYSE.42; reopen a premise whose applicability changes and preserve any uncertain attempt. |
| **N** | Needed-contribution description: the procedure currently applicable to T, including its required current-state observation. A case can leave the applicability of the possessed edition unknown or defeated without changing this need. |
| **Q** | Acquisition proposal: ask the authoritative procedure service for the current edition and applicability of the contribution designated by N; use the reply in K's outstanding premise. |
| **R** | Repair proposal: change K's transition so that an applicable returned contribution is consumed and a defeated premise is reopened; qualify the revision with the bounded experience of Case A3 while model parameters stay fixed. |
| **Continue** | Candidate continuation: use the procedure described by K for T, under constraint C below. |
| **Obtain** | Candidate continuation: enact Q to supply the unresolved or defeated applicability contribution, under constraint O. |
| **Repair** | Candidate continuation: construct and test the controller revision described by R, under constraint R-test. |


#### Engineering.Reference:19.10.2 - Obtaining relations selected by G

The following predicates describe the written content. Their meanings, signatures, participant order and grounds are local to this scheme.

| Occurrence | Predicate and participants in order | Why it obtains in this illustrative content |
| --- | --- | --- |
| **rKT: K addresses T** | addresses(controller-design description, task description): the first description explicitly identifies the second as the task whose execution it organizes. Participants: first K, second T. | K says “for T” and supplies its consumption, observation and execution design for that task. |
| **rNT: N is required by T** | requiredContribution(contribution description, task description): the second description explicitly requires the contribution designated by the first. Participants: first N, second T. | T names the currently applicable procedure designated by N as the one to use. |
| **rQN: Q seeks N** | seeks(acquisition proposal, contribution description): the proposal identifies the contribution description as what its acquisition is to supply. Participants: first Q, second N. | Q asks the named service for the current edition and applicability of the contribution designated by N. |
| **rRK: R targets K** | targets(repair proposal, controller-design description): the proposal explicitly identifies the description whose realization it proposes to revise. Participants: first R, second K. | R selects K's consume/reopen transition as its repair target. |

These relations obtain because the descriptions have that content. They do not assert an acquisition, repair or state change has occurred. A missing selected relation leaves this formal identity provisional; the ordinary explanation can remain usable. Case facts cannot supply a missing descriptive relation.


#### Engineering.Reference:19.10.3 - Constraints and potential continuations

The domain/interface supplier defines what counts as an applicable procedure, current target observation, sufficient combined ability/resources/timing, resolved prior effect and permitted acquisition. The four constructed cases below stipulate values for those meanings. All required polarities are affirmative; a predicate such as “an applicability contribution is needed” already contains its stated missing-or-defeated meaning.

| Constraint and candidate | Applicable predicates or obtaining basis | Dependent selected occurrences |
| --- | --- | --- |
| **C / Continue** | **a:** the possessed procedure edition is applicable to T now. **o:** the required current target observation is available. **c:** observation and action can be performed together with the required shared resources and timing. **e:** for this procedure the outcomes of all earlier attempts are known and the continuation keeps the total to at most one change for the request. After a confirmed change the agent can report it but cannot make a second one. All four conditions apply. | rKT and rNT. |
| **O / Obtain** | **n:** applicability is unresolved or defeated, so this contribution is needed. **s:** Q's authoritative source is reachable in the relevant interval. **p:** Q is permitted. **u:** that acquisition is useful and fits the available interval. Require all four. | rQN and rNT. |
| **R-test / Repair** | **f:** the repeated consume/reopen failure is present. **x:** controller-change access is available for this construction. **h:** qualified construction experience is available. Require these three and the obtaining rRK relation with ordered participants R, K. | rRK and rKT. |

Individual ability does not establish c. Training access is not one of Repair's conditions. Being able to construct the repair does not establish that it will fix a shared-capacity defect.

All three candidates remain in G's potential topology. They are alternatives under the constraints, not stages. The case results exhibit Continue and Obtain in different cases and Repair while operational progress is blocked or unknown. After obtaining a new contribution, re-evaluate the affected facts; no unqualified temporal edge or mandatory next action is added to G.


#### Engineering.Reference:19.10.4 - Case inputs and their scope

For these teaching cases, assume the following values for the current procedure, target, performing arrangement and proposals. The written constituent and relation definitions above remain the descriptive basis in every case.

W0–W3 name four alternative comparison windows. Each window holds its stated facts fixed only until a named fact changes; they are not calendar intervals or a dated execution trace. The initial-to-changed-edition comparison changes the applicability facts while preserving G. W2 and W3 are additional contrasts.

“S” means satisfied, “N” not satisfied, “?” unknown. A missing fact stays unknown. The applicable test is defined for each candidate in all four cases, including when its outcome is unknown.

| Case and window | Stipulated facts and about-subject basis |
| --- | --- |
| **Initial / W0** | The possessed procedure applies: a=S. The target observation, combined performance and resolved-effect condition are supplied: o=c=e=S. Applicability needs no acquisition: n=N. Q's reachability, permission and usefulness/timing are unspecified: s=p=u=?. No repeated consume/reopen failure: f=N. Controller-change access and qualified construction experience are unspecified: x=h=?. |
| **Changed edition / W1** | The authoritative procedure has changed and defeats the old edition: a=N and n=S. Q's source is reachable, Q is permitted, and its acquisition is useful within the available interval: s=p=u=S. Continue's other conditions remain supplied: o=c=e=S. No repeated controller failure: f=N; x=h=? remain unspecified. |
| **Interrupted return / W2** | The return does not establish applicability: a=? and n=S. Q's source is unavailable in the interval: s=N; p=u=? remain unspecified. The other execution conditions remain supplied: o=c=e=S. A repeated consume/reopen failure, controller-change access and qualified fixture experience are supplied: f=x=h=S. |
| **Combined performance fails / W3** | Applicability is supplied: a=S and n=N. The observation and resolved-effect condition are supplied: o=e=S. Individual observation/action abilities are supplied, but shared timing/resources are defeated: c=N. Q's remaining conditions are unspecified: s=p=u=?. Repair's construction conditions remain as in W2: f=x=h=S. |

For an actual use, replace these stipulated facts with applicable evidence from the procedure source, target observation, resource/timing account, permission holder and construction experience. Use that evidence to evaluate the case for the deployed system. For example, an edition number on a stored copy identifies the copy. To decide whether it governs this task, compare it with the designation the service supplies for the task and check how long that designation applies. With no such evidence the applicability of the copy remains open. The stipulated judgements below assume their stated facts are available.


#### Engineering.Reference:19.10.5 - Separate judgements and derived current sets

Each row below is one candidate judgement. Its constraint identifies the applicable test and affirmative polarity; its case/window identifies every input and about-subject basis in the preceding table; its dependencies identify the selected obtaining occurrences in the constraint table. For R-test, establish rRK from the content of R and K. A condition label does not establish that relation.

Apply this rule: an invalid or internally inconsistent case/test returns **Error** for the affected judgement; otherwise any required N yields **Disabled**, all required S plus required obtaining relations yield **Enabled**, and remaining unknown values yield **Unknown**. Inspect all facts relevant to the claim before using a decisive N. No error is stipulated in these four cases.

| Judgement | Case, window and applicable basis | Evaluated outcomes / obtaining basis | Result and reason |
| --- | --- | --- | --- |
| **J0-C** | Initial, W0, C; rKT/rNT | a=o=c=e=S | **Enabled:** the procedure, observation, combined performance and effect conditions are supplied. |
| **J0-O** | Initial, W0, O; rQN/rNT | n=N; s=p=u=? | **Disabled:** no missing applicability contribution warrants Q; unspecified later predicates do not override that defeated need. |
| **J0-R** | Initial, W0, R-test; rRK/rKT | f=N; x=h=?; rRK obtains from R,K content | **Disabled:** the selected repeated-failure trigger is absent. |
| **J1-C** | Changed edition, W1, C; rKT/rNT | a=N; o=c=e=S | **Disabled:** the old procedure edition no longer applies. |
| **J1-O** | Changed edition, W1, O; rQN/rNT | n=s=p=u=S | **Enabled:** a contribution is needed and reachable; the case explicitly gives permission for Q, and the acquisition is useful and timely. |
| **J1-R** | Changed edition, W1, R-test; rRK/rKT | f=N; x=h=?; rRK obtains | **Disabled:** source change alone supplies no repeated controller failure. |
| **J2-C** | Interrupted return, W2, C; rKT/rNT | a=?; o=c=e=S | **Unknown:** procedure applicability is not established. |
| **J2-O** | Interrupted return, W2, O; rQN/rNT | n=S; s=N; p=u=? | **Disabled:** the source cannot supply the contribution in this interval. |
| **J2-R** | Interrupted return, W2, R-test; rRK/rKT | f=x=h=S; rRK obtains | **Enabled:** the targeted fixed-model repair has its trigger, access and qualified construction experience. |
| **J3-C** | Combined performance fails, W3, C; rKT/rNT | a=o=e=S; c=N | **Disabled:** individually available acts cannot meet the combined timing/resource condition. |
| **J3-O** | Combined performance fails, W3, O; rQN/rNT | n=N; s=p=u=? | **Disabled:** applicability is known; another acquisition does not address the failed combined condition. |
| **J3-R** | Combined performance fails, W3, R-test; rRK/rKT | f=x=h=S; rRK obtains | **Enabled:** the construction exercise remains available; no claim that it repairs the capacity defect follows. |

Group the candidates by their judgement in each window:

| Window and judgement sources | Enabled set | Disabled set | Unknown set | Stop, return and recheck |
| --- | --- | --- | --- | --- |
| W0: J0-C/O/R | Continue | Obtain, Repair | Empty | Display Continue. Actual execution needs its own qualified conditions and authority. Recheck changed procedure, target, combined performance or effect state. |
| W1: J1-C/O/R | Obtain | Continue, Repair | Empty | Display Obtain (enact Q) as available. After a qualified return, rejudge applicability and Continue's other current conditions. Recheck Q's access, permission or timing if they change. |
| W2: J2-C/O/R | Repair | Obtain | Continue | Return source availability to its provider and applicability to its authoritative source. Repair remains possible but supplies no missing current fact by itself. |
| W3: J3-C/O/R | Repair | Continue, Obtain | Empty | Return the failed combined condition to its engineering owner; retain the independently available repair exercise. Recheck c only from a changed arrangement or applicable evidence. |

A new currentness fact normally changes only the affected judgement and set. Changing a selected constituent, obtaining relation, constraint or selection-use frame reidentifies G; changing a locus binding or potential-continuation row reopens CGUS membership. If a case contains conflicting applicability statements, stop that judgement as Error and obtain a corrected case basis.

This whole-structure description exposes all three potential continuations and their current results.




### Engineering.Reference:19.11 - A changed source changes the available continuation

This separate demonstrative episteme teaches one contrast about **G**, the structure identified in [Available continuations when an agent has a usable procedure](#engineeringreference1910---available-continuations-when-an-agent-has-a-usable-procedure). Under [FPF C.2.1](../../FPF-Spec.md#c21---uepisteme-constitution-empirical-grounding-and-edition-relations), its identity is the following claim content, that G as EntityOfConcern, and the effective reference scheme stated here. The page and this displayed sequence carry the claims; neither is G.

**Claim content.** In W0, J0-C enables Continue while J0-O and J0-R disable Obtain and Repair. In W1, the changed source defeats the possessed procedure's applicability, so J1-C disables Continue. The supplied reachability, permission, usefulness and interval conditions let J1-O enable Obtain; J1-R still disables Repair. G's constituent set, selected relations, applied constraints and use frame are unchanged.

**Reference scheme.** T, K, N, Q, R, Continue and Obtain resolve to their local bindings in the structure description; Repair remains the third candidate there. rKT, rNT, rQN and rRK retain the defined descriptive predicates and ordered participants. C, O and R-test resolve to the constraint table. W0/W1 and J0/J1 resolve to the stipulated case inputs, affirmative-polarity evaluations and judgement rule in that same description. S, N and ? are the stated satisfied, not-satisfied and unknown values. These references make the claims inspectable about G without implying observations of a deployed agent.

| Read the same structure under two case inputs | What changes | What remains |
| --- | --- | --- |
| **Initial W0:** the possessed procedure applies and the other execution conditions are supplied. | Continue is enabled; there is no missing applicability contribution to obtain. | Q still seeks N and R still targets K; Obtain and Repair remain potential continuations under their constraints. |
| **Changed edition W1:** the old applicability premise is defeated; Q is reachable, permitted, useful and timely. | Continue becomes disabled and Obtain enabled. The reason is the changed case evidence, not a new controller or structure. | The required task, descriptive relations and constraints retain their meanings. |

The two rows compare availability in alternative cases. They do not prescribe executing Continue and then Obtain. A successful acquisition would supply a new case fact; only a new judgement could enable Continue, and the action on the target would require execution and observation.

The [full description](#engineeringreference1910---available-continuations-when-an-agent-has-a-usable-procedure) includes two further cases, W2 and W3. In W2, applicability is unknown and Q cannot reach its source in this interval. In W3, observation and action are individually possible but cannot share the available time and resources. Asking Q for the procedure would not resolve that shortage. A qualified fixed-model repair exercise remains available in both.

Try the contrast by changing only one premise. If W1's permission becomes unknown while its other Obtain conditions stay satisfied, Obtain becomes Unknown; if permission is defeated, it becomes Disabled. The relation Q seeks N still obtains. If instead R no longer targets K, the selected descriptive relation and G's identity basis change; this is not merely a new source-currentness fact.






### Engineering.Reference:19.12 - Which configured continuation has its conditions now?

Use this bounded description when the [current-task explanation](#engineeringreference193---choose-and-perform-a-way-to-complete-the-current-task) is understood and a reader needs to inspect the conditions of **Use, Obtain, Deliberate and RebuildContext** separately. It describes **Gc**, one illustrative A.22.CGUS structure, by the constituents, obtaining descriptive relations, constraints and use frame below. Its permitted descriptive action is to report availability and its missing or defeated condition. Stop at that answer or return a missing case fact to its supplier.

Use here means following the configured policy-dependent way. Case 0's direct arithmetic can be useful without a calibrated assistance policy and lies outside this slice. The preceding explanation and Methods obtain the policy, premise, input and chosen continuation; the symbols below test supplied conditions rather than create decision evidence.

| Local locus and constituent | Descriptive content |
| --- | --- |
| **Tc** | The owner’s service update calls for the applicable procedure, at most one state change across all attempts on this request and a report of the observed state. |
| **Pc** | Assistance-policy description for Tc's interpretation decision: use an applicable sufficient premise, obtain the needed premise or return its absence. Its claimed applicability has the bounds supplied by SYSE.50. |
| **Cc** | Context-construction description: retain the premise needed by Pc and Tc, its source/applicability and the effect status of each attempt linked to this request; retain access to the original evidence. |
| **Qc** | Acquisition proposal to obtain Tc's consequential missing procedure premise from its authoritative source. |
| **Ec** | Effort proposal to resolve Tc's outstanding comparison with an applicable evaluator, preserving the required completion effort. |
| **Use; Obtain; Deliberate; RebuildContext** | Four candidate continuations: use the supported configured way; carry out Qc; perform Ec's comparison; reconstruct Cc's lost input. Each has its own constraint below. |


#### Engineering.Reference:19.12.1 - Descriptive relations selected by Gc

| Selected occurrence | Predicate and ordered participants | Obtaining descriptive basis |
| --- | --- | --- |
| **rPT** | addressesInterpretation(Pc, Tc) | Pc identifies Tc and its interpretation decision. |
| **rCPT** | specifiesNeededInputs(Cc, Pc, Tc) | Cc names the premise, applicability and attempt status required by Pc and Tc. |
| **rQT** | seeksPremise(Qc, Tc) | Qc targets the missing premise of Tc. |
| **rET** | targetsComparison(Ec, Tc) | Ec identifies Tc's unresolved comparison and completion reserve. |

These locally defined predicates concern the descriptions and the participant order shown. The written content establishes these descriptive relations. If a selected relation is missing, this completed Gc identity is unestablished; a case value cannot supply the missing relation.

| Constraint and candidate | Required affirmative conditions | Dependent occurrences |
| --- | --- | --- |
| **Use** | **p:** Pc applies to this decision; **f:** its underlying premise is supported; **c:** the next context is adequate; **e:** for this procedure, the outcomes of prior attempts are known and the continuation respects the limit on the whole request; **a:** a supported continuation has been selected; **x:** execution capacity and permission are present. | rPT, rCPT |
| **Obtain** | **m:** a consequential premise is missing; **q:** Qc's source operation is reachable, permitted, useful and affordable. | rQT |
| **Deliberate** | **d:** a consequential comparison remains unresolved; **v:** an applicable evaluator can inform it; **b:** the remaining means suffice after the completion reserve. | rET |
| **RebuildContext** | **l:** consequential context loss occurred; **r:** original evidence is available and reconstruction is permitted and feasible. | rCPT |

Ground these conditions in the qualified policy and decision evidence, the procedure source, the observed effect status, inspection of the working input, the selected-action account, the executor and permission holder, and the effort account. Confidence alone establishes neither f nor x. A relation that concerns written content does not establish any of these current conditions.

For the following constructed teaching cases, **S** means satisfied, **N** not satisfied and **U** unknown. Wc is the comparison window for each alternative case, holding that case's stipulated configuration and facts fixed until a named condition changes; it is not a dated run. Base values are p=f=c=e=a=x=q=v=b=r=S and m=d=l=N. A changed row retains every other base value.

| Case / window | Stipulated case facts and subject |
| --- | --- |
| **C0 / Wc** | All base values: the described policy, premise, context, resolved attempt, selected continuation and executor are supplied. |
| **C1 / Wc** | After a model/premise applicability change, p=U and f=U; the needed premise is missing, m=S. Source access remains q=S. |
| **C2 / Wc** | A summary omitted an attempt. Its outcome is still unresolved, so c=N, e=N and l=S. Original evidence and feasible reconstruction remain r=S. |
| **C3 / Wc** | No supported continuation is selected, a=N; the comparison is unresolved, d=S. Evaluator and sufficient effort remain v=b=S. |
| **C4 / Wc** | The same comparison as C3 with b=N: remaining means no longer preserve the completion reserve. |

For each candidate, inspect its complete conjunction and relation basis. Invalid or internally inconsistent input returns **Error** for that judgement. Otherwise any N yields Disabled, all S with the selected relations yields Enabled, and remaining U yields Unknown. No erroneous input is stipulated in C0–C4. All conditions have the affirmative polarity specified above.



### Engineering.Reference:19.13 - A lost input and a smaller budget change different continuations

This separate C.2.1 demonstrative episteme has **Gc**, as identified in the preceding description, as its EntityOfConcern. Its claim is that changed applicability, input or remaining effort changes particular availability judgements while the selected descriptive structure remains fixed. Its ReferenceScheme binds Tc/Pc/Cc/Qc/Ec, the four continuations, rPT/rCPT/rQT/rET, condition letters and Wc/C0–C4 to the definitions above. Each row below supplies one candidate's test, case basis, required values and reason; the description supplies its affirmative polarity, participant meanings, source bounds and dependent occurrences.

| Judgement | Case, window, applicable test and relation basis | Evaluated conditions | Result and reason |
| --- | --- | --- | --- |
| **C0-Use** | C0 / Wc; Use constraint and its relations | p=S, f=S, c=S, e=S, a=S, x=S | **Enabled:** the configured way has every stated condition. |
| **C0-Obtain** | C0 / Wc; Obtain constraint and its relations | m=N, q=S | **Disabled:** no consequential premise is missing. |
| **C0-Deliberate** | C0 / Wc; Deliberate constraint and its relations | d=N, v=S, b=S | **Disabled:** no comparison remains unresolved. |
| **C0-RebuildContext** | C0 / Wc; RebuildContext constraint and its relations | l=N, r=S | **Disabled:** no consequential context loss is present. |
| **C1-Use** | C1 / Wc; Use constraint and its relations | p=U, f=U, c=S, e=S, a=S, x=S | **Unknown:** policy and premise applicability are unknown. |
| **C1-Obtain** | C1 / Wc; Obtain constraint and its relations | m=S, q=S | **Enabled:** the missing premise can be obtained. |
| **C1-Deliberate** | C1 / Wc; Deliberate constraint and its relations | d=N, v=S, b=S | **Disabled:** no comparison is stipulated. |
| **C1-RebuildContext** | C1 / Wc; RebuildContext constraint and its relations | l=N, r=S | **Disabled:** the context carries its required material. |
| **C2-Use** | C2 / Wc; Use constraint and its relations | p=S, f=S, c=N, e=N, a=S, x=S | **Disabled:** the next context is inadequate. The effect is unknown, so the condition that the outcome be known fails. |
| **C2-Obtain** | C2 / Wc; Obtain constraint and its relations | m=N, q=S | **Disabled:** no consequential procedure premise is missing. |
| **C2-Deliberate** | C2 / Wc; Deliberate constraint and its relations | d=N, v=S, b=S | **Disabled:** no comparison is stipulated. |
| **C2-RebuildContext** | C2 / Wc; RebuildContext constraint and its relations | l=S, r=S | **Enabled:** the original evidence permits reconstruction. |
| **C3-Use** | C3 / Wc; Use constraint and its relations | p=S, f=S, c=S, e=S, a=N, x=S | **Disabled:** no supported continuation is selected. |
| **C3-Obtain** | C3 / Wc; Obtain constraint and its relations | m=N, q=S | **Disabled:** no premise acquisition is required. |
| **C3-Deliberate** | C3 / Wc; Deliberate constraint and its relations | d=S, v=S, b=S | **Enabled:** the comparison has an evaluator and affordable effort after the reserve. |
| **C3-RebuildContext** | C3 / Wc; RebuildContext constraint and its relations | l=N, r=S | **Disabled:** no context loss is present. |
| **C4-Use** | C4 / Wc; Use constraint and its relations | p=S, f=S, c=S, e=S, a=N, x=S | **Disabled:** no supported continuation is selected. |
| **C4-Obtain** | C4 / Wc; Obtain constraint and its relations | m=N, q=S | **Disabled:** no premise acquisition is required. |
| **C4-Deliberate** | C4 / Wc; Deliberate constraint and its relations | d=S, v=S, b=N | **Disabled:** the remaining means cannot cover the comparison and preserve the completion reserve. |
| **C4-RebuildContext** | C4 / Wc; RebuildContext constraint and its relations | l=N, r=S | **Disabled:** no context loss is present. |

C1 enables useful acquisition while leaving Use unknown; a successful return must first establish its applicable premise. C2 enables input reconstruction without claiming that reconstruction resolves the effect: preserve the original attempt and use the actual outcome lookup. C3 enables deliberation; changing only the budget to C4 disables it. A simpler supported continuation outside this slice may still be available.

The displayed values are stipulated, not observed agent performance. New case facts reopen their affected judgements. Changing a constituent, selected relation, applied constraint or governed question requires identifying the changed structure. A contradictory premise value returns Error; absence of a needed fact returns Unknown unless another required condition defeats that candidate. The display neither authorizes an action nor demonstrates improved assistance selection.



### Engineering.Reference:19.14 - Can development proceed while current work is blocked?

This description identifies **Gd**, a bounded A.22.CGUS structure for the [development explanation](#engineeringreference197---develop-the-arrangement-across-attempts). Its question is which of **PerformCurrent, ConstructRevision and QualifyRevision** has its stated conditions in the supplied case. Report which continuations are available and identify a missing or defeated condition for the continuation in question. Stop there, or obtain the missing condition. This use concerns a revision intended for the receiving service, including its transfer basis; a sandbox-only exercise answers a different question.

| Local locus and constituent | Descriptive content |
| --- | --- |
| **Td** | The owner’s service update with at most one state change across all attempts on this request and a report of the observed state. |
| **Hd** | Diagnostic description for failing Td: compare no optional support, supplied support and agent-selected support, then distinguish assistance selection, invocation, lost input and ignored return in their traces. |
| **Rd** | Revision proposal targeting the failed contribution identified by Hd, with the remaining protected execution and checks retained. |
| **Fd** | Feedback-environment description for assessing Rd: distinguish acknowledgement from actual state change, link each attempt to its request and count effects per request. |
| **Ld** | Transfer account relating Fd's state/effect predicates and outcome lookup to the actual interface required for Td. |
| **PerformCurrent; ConstructRevision; QualifyRevision** | Three candidate continuations: perform the current supported way; construct Rd; independently qualify the constructed candidate for the receiving use. |


#### Engineering.Reference:19.14.1 - Descriptive relations selected by Gd

| Selected occurrence | Predicate and ordered participants | Obtaining descriptive basis |
| --- | --- | --- |
| **rHT** | discriminatesFailure(Hd, Td) | Hd names Td and the rival causes of its failure. |
| **rRH** | targetsDiagnosedContribution(Rd, Hd) | Rd selects the contribution identified by Hd. |
| **rFR** | specifiesAssessmentFeedback(Fd, Rd) | Fd supplies the state/effect meaning for assessing Rd. |
| **rLFT** | relatesTransferMeanings(Ld, Fd, Td) | Ld binds Fd's predicates and operation to Td's receiving interface. |

These relations obtain from the descriptions and the stated order of their participants. To establish that a diagnosis, construction, experiment or successful transfer occurred, use evidence of that work. A missing selected relation prevents treating this as the completed Gd described here.

| Constraint and candidate | Required affirmative conditions | Dependent occurrences |
| --- | --- | --- |
| **PerformCurrent** | **o:** operational prerequisites are present; **k:** the current configuration is supported for the task. | rHT, with the outcome specified in Td |
| **ConstructRevision** | **n:** the selected repair is useful and needed; **h:** discriminating diagnosis supports it; **z:** construction access is available and permitted; **f:** feedback has qualified meaning; **t:** the receiving-transfer basis is supported. | rHT, rRH, rFR, rLFT |
| **QualifyRevision** | **y:** the candidate has been constructed; **j:** independent applicable final cases are available; **f=t=S:** qualified feedback and transfer grounds remain present. | rFR, rLFT |

To establish h, compare the traces under the support regimes in the connected explanation. Domain state/effect predicates and exercised feedback supply f; receiving-interface conformance supplies t. Completion of the candidate establishes y, while independently prepared applicable tests supply j. The live contributor and configuration evidence supply o and k.

Wd is each alternative teaching case's comparison window, holding its named arrangement and facts fixed until one changes. Base values are k=n=h=z=f=t=j=S and o=y=N. Current performance lacks a live contribution, but construction and assessment facilities exist. These are stipulated facts, not observations.

| Case / window | Changes to base values and subject |
| --- | --- |
| **D0 / Wd** | None: the operational contribution and constructed candidate are absent; all construction grounds are supplied. |
| **D1 / Wd** | f=N: the evaluator counts acknowledgement without an actual effect as success. |
| **D2 / Wd** | t=U: the receiving interface's needed outcome lookup has not been established. |
| **D3 / Wd** | y=S and n=N: construction has produced the candidate and closed this selected construction need; all other base values remain. |

Use S/N/U with the meanings above. Invalid or inconsistent input returns Error for the affected judgement; otherwise any required N disables, all S plus the required relations enable, and remaining U leaves Unknown. Every predicate's required polarity is affirmative. Inspect the complete basis before using a decisive N; D2's missing candidate defeats QualifyRevision even though its transfer fact is also unknown.



### Engineering.Reference:19.15 - Available construction is different from a qualified result

This separate C.2.1 demonstrative episteme concerns **Gd**, the structure just described. It claims that current work can stay blocked while construction becomes available, and that bad feedback, unknown transfer and completed construction change different continuations. Its ReferenceScheme resolves Td/Hd/Rd/Fd/Ld, the three continuations, four relation occurrences, condition letters, S/N/U and Wd/D0–D3 to that description. The table gives every candidate judgement, with its case/window, applicable constraint, condition values and reason. The description supplies the ordered participants, affirmative polarity, subject and source basis, and dependent occurrences.

| Judgement | Case, window, applicable test and relation basis | Evaluated conditions | Result and reason |
| --- | --- | --- | --- |
| **D0-PerformCurrent** | D0 / Wd; PerformCurrent constraint and its relations | o=N, k=S | **Disabled:** a live operational contribution is missing. |
| **D0-ConstructRevision** | D0 / Wd; ConstructRevision constraint and its relations | n=S, h=S, z=S, f=S, t=S | **Enabled:** the selected repair has its diagnostic, access, feedback and transfer basis. |
| **D0-QualifyRevision** | D0 / Wd; QualifyRevision constraint and its relations | y=N, j=S, f=S, t=S | **Disabled:** there is no constructed candidate yet. |
| **D1-PerformCurrent** | D1 / Wd; PerformCurrent constraint and its relations | o=N, k=S | **Disabled:** the operational gap remains. |
| **D1-ConstructRevision** | D1 / Wd; ConstructRevision constraint and its relations | n=S, h=S, z=S, f=N, t=S | **Disabled:** the feedback predicate is false. |
| **D1-QualifyRevision** | D1 / Wd; QualifyRevision constraint and its relations | y=N, j=S, f=N, t=S | **Disabled:** both the candidate and qualified feedback are absent. |
| **D2-PerformCurrent** | D2 / Wd; PerformCurrent constraint and its relations | o=N, k=S | **Disabled:** the operational gap remains. |
| **D2-ConstructRevision** | D2 / Wd; ConstructRevision constraint and its relations | n=S, h=S, z=S, f=S, t=U | **Unknown:** the receiving-transfer basis is unknown. |
| **D2-QualifyRevision** | D2 / Wd; QualifyRevision constraint and its relations | y=N, j=S, f=S, t=U | **Disabled:** no constructed candidate exists; transfer is also unknown. |
| **D3-PerformCurrent** | D3 / Wd; PerformCurrent constraint and its relations | o=N, k=S | **Disabled:** construction has not supplied the missing live contribution. |
| **D3-ConstructRevision** | D3 / Wd; ConstructRevision constraint and its relations | n=N, h=S, z=S, f=S, t=S | **Disabled:** the selected repair has been constructed, so this case has no remaining need to construct it. |
| **D3-QualifyRevision** | D3 / Wd; QualifyRevision constraint and its relations | y=S, j=S, f=S, t=S | **Enabled:** a candidate and independent applicable final cases have qualified feedback and transfer grounds. |

D0 permits construction while performance lacks its live contribution. D1 defeats construction because feedback rewards a false effect; repairing that predicate can reopen only its dependent uses. D2 leaves the transfer-dependent construction unknown: obtain receiving-interface evidence rather than treating sandbox behavior as its substitute. D3 permits independent assessment, not deployment or successful performance.

Changing feedback truth, a live contribution or candidate availability changes the case. Changing the selected relation, constraint or question requires identifying the changed structure. A sandbox exercise that makes no receiving-transfer claim may remain useful under its own conditions; it cannot waive t in this receiving-use structure. Gd does not measure the repair's gain, select the best development arrangement or resolve current permission. Those answers come from the connected explanation, the suppliers and their evidence.


## Engineering.Reference:20 - Explore a situation through goals and dependencies

Use [PSDA.20 — Explore a Situation through Goals and Dependencies](../DECISION-DESIGN-PRINCIPLES-FRAMEWORK.md#psda20---explore-a-situation-through-goals-and-dependencies) when a proposed change looks useful from one participant's position but its required contributions and consequences for others remain unexplained. The full Method develops the actors-and-goals inquiry, including the complete car-park case, a different publication-access case and its source limits. This section explains how that inquiry connects the Suite's work to Decision Design and to actual operating changes.

An intentional model can reveal a service, staffing or technical question without answering all of them. Systems Engineering, organizational coordination and direct technical modeling retain their own results. A useful question or conditional comparison can complete the present inquiry. Choosing a design or changing operations requires a further decision or action.

### Engineering.Reference:20.1 - Let the question determine what to model

An engineering proposal can raise different receiving questions: what the service needs, whose contribution supplies it, or which technical alternative meets a stated condition. [PSDA.20:4.1](../DECISION-DESIGN-PRINCIPLES-FRAMEWORK.md#psda2041---let-the-question-determine-what-to-model) develops the episode and participant accounts needed to distinguish those questions. PSDA.12 can supply missing participation or affected-subject contributions; it does not turn an attributed concern into technical evidence. Use an adequate direct answer where it settles the current question.

### Engineering.Reference:20.2 - Connect provision to the reasons on both sides

Recover what the recipient wants to do with the result and which differences in its provision could defeat that use. Check which choices an agreement or applicable rule fixes and who may make the choices left open. For example, to guide drivers in a car park, the operator may specify how often to count the available spaces on each floor, how soon to report the count and how accurate it must be. If the choice of counting method rests with the provider, compare the available methods on their ability to supply that count under those conditions. If a method is prescribed, a proposed substitution also needs grounds for departing from the prescription and a decision by whoever can permit it. [PSDA.20:4.2](../DECISION-DESIGN-PRINCIPLES-FRAMEWORK.md#psda2042---connect-provision-to-the-reasons-on-both-sides) keeps the recipient's purpose, provision and proposed production distinct. This matters when design or organizational work substitutes a supplier or method: preserving a label such as “floor count” need not preserve its needed interval or accuracy. The model identifies the dependence; acceptance, capability and allocation each require their own grounds.

### Engineering.Reference:20.3 - Show the part of the model needed for the current question

Dependency and rationale views can expose different parts of one intentional model. They are not a required sequence or substitutes for the technical model a question needs. [PSDA.20:4.3](../DECISION-DESIGN-PRINCIPLES-FRAMEWORK.md#psda2043---show-the-part-of-the-model-needed-for-the-current-question) explains that choice. PSDA.3 becomes useful when the inquiry also needs to reconcile contributions from models with different subjects or assumptions, such as an intentional account and a cost or capacity model.

### Engineering.Reference:20.4 - Turn a working question into an analysis, then recover its meaning

[PSDA.8:4.2.1](../DECISION-DESIGN-PRINCIPLES-FRAMEWORK.md#psda8421---construct-and-question-a-qualitative-consequence-network) explains how to analyse qualitative consequences. [PSDA.20:4.4](../DECISION-DESIGN-PRINCIPLES-FRAMEWORK.md#psda2044---turn-a-working-question-into-an-analysis-then-recover-its-meaning) connects that analysis to the working question and interprets its conditional answer. Assuming that an installation works can support a service comparison; it does not establish the installation interval or investment cost. Carry into the wider decision only what the analysis supports. Here it supports a conditional service comparison. Obtain the missing interval or cost if the decision needs it.

### Engineering.Reference:20.5 - Use surprising results to discover a different problem

A favorable service model can conceal incompatible assignments. [PSDA.20:4.5](../DECISION-DESIGN-PRINCIPLES-FRAMEWORK.md#psda2045---use-surprising-results-to-discover-a-different-problem) follows the car-park conflict from simultaneous checking and desk coverage to a revised allocation and its limited result. [OCE.11](../Management%20DPF%20Suite/ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce11---coordinate-organization-change-work-with-continuing-service) supplies organizational coordination when change work competes with continuing service. The analysis can identify the need to reallocate work. Providing the required worker, time and permission is a separate task.

### Engineering.Reference:20.6 - Stop with a usable answer and preserve the right return

An immediate allocation question and a longer investment question can have different owners, inputs and completion conditions. [PSDA.20:4.6](../DECISION-DESIGN-PRINCIPLES-FRAMEWORK.md#psda2046---stop-with-a-usable-answer-and-preserve-the-right-return) develops the sufficient stop and dependent return. Preserve an adequate local answer while the wider question remains open. A changed operating condition can reopen that answer; it does not invalidate an independent technical claim merely because both appeared in one discussion.

### Engineering.Reference:20.7 - Language, analysis and evidence have different limits

Notation, analysis rules and domain evidence support different claims. [PSDA.20:11](../DECISION-DESIGN-PRINCIPLES-FRAMEWORK.md#psda2011---sota-echoing) preserves the source comparison and restrictions of the manual adaptation and formal backward analysis. [PSDA.20:4.6](../DECISION-DESIGN-PRINCIPLES-FRAMEWORK.md#psda2046---stop-with-a-usable-answer-and-preserve-the-right-return) also explains when interpretation help or preparation is needed. A conforming model does not establish participant agreement, independent modeling capability or an effective engineering intervention.



## Engineering.Reference:21 - They understand or agree; why does the needed work still not follow?

Use this entry when an unclear or disputed proposal, apparent understanding or agreement leaves the next contribution uncertain. A buyer may understand an offer yet have good reasons to decline it. An operator may agree with a change yet lack an input, permission, time or a way to perform the required action. Find the question that matters to the participants, then choose a contribution that answers it and can be used in the receiving work.

Start with what happened and what each participant needs, including people and organizations affected by the proposed intervention. The initiator's desired change is a proposal to examine. Understanding can support a decision; agreement can support a commitment. Neither settles whether the proposed means are justified or whether the work can be performed. A response that changes or declines the proposal can be more useful than assent.

The first useful answer can be a supported comparison, a revised proposal, an informed refusal, a feasible next action or a stated condition preventing dependent work. A successful explanation or trial can remain useful while a launch is deferred. The purchase and internal-change cases below develop these distinctions through the same reporting difficulty.

If the needed method and its conditions are clear, use it directly. Open only a question whose answer can change the work. When the question has become which of several complete available ways to choose, how to perform the selected way or how to improve recurring assistance decisions, continue with [Make an available contribution work in the whole task](ENGINEERING-DPF-SUITE-REFERENCE.md#engineeringreference19---make-an-available-contribution-work-in-the-whole-task).


### Engineering.Reference:21.1 - Recover the question and develop the reasons

Recover a recent or representative episode before choosing how to intervene. Establish who did what, what resulted and which work used or lacked that result. Keep an observation such as a late report distinct from an explanation such as repeated entry causing the delay. “We dislike this system” is a complaint; “we need a checked report before allocating the next shift” names a desired result. Whether to pursue it through a new system remains a decision. Recover a missing participant or concern when it could change that decision.

Follow a claimed consequence to the work affected and those who bear the consequence. If repeated entry is said to waste a shift, ask which extra operations it causes, what evidence supports that connection and what would make it false. Distinguish the same loss reported by two participants from two separate losses. [PSDA.8](../DECISION-DESIGN-PRINCIPLES-FRAMEWORK.md#psda8---compare-consequences-of-decision-alternatives) develops the comparison when consequences, uncertainty and value differences decide among alternatives. Keep an unknown consequence visible instead of entering zero or an invented value in the comparison.

When both alternatives are feasible but their consequences point in different directions for those affected, use PSDA.8's qualitative-network construction: recover the intermediate relationships and their grounds, carry each alternative through the same network, and ask those affected or qualified sources to judge unresolved transitions. Its library-service case distinguishes a supported trade-off from an unknown effect, tests a proposed combination backward and forward, and revises only the consequences that depend on a new observation. Understanding a provision or checking its availability does not supply that comparison.

Let the recipient explain why a change would matter and where its value would stop. Their account may expose a relationship they have not understood, a premise they reject or an interest the proposal neglected. Use a relevant example, source, demonstration or repaired explanation for the question it answers. A request to repeat the preferred conclusion would conceal these differences. Understanding a claim and agreeing with it remain different results.

Prepare information already obtainable without burdening the recipient, and choose a form in which the relationship can be examined. A diagram can expose dependencies; a written account can give colleagues time to compare alternatives; dialogue can locate a misunderstanding. Ask for the recipient's interpretation and questions. Attend to emotional context, likely consequences and the conditions for attention, while keeping those conditions separate from the grounds for the claim. Leave a usable account of the reasoning, limits and unresolved question for the recipient's later discussion or work. A prompted response establishes what the recipient could do with that support.

When a commercial invitation is the missing contribution, [MKT.3](../Management%20DPF%20Suite/MARKETING-PRINCIPLES-FRAMEWORK.md#mkt3---reach-a-suitable-audience-and-obtain-a-meaningful-response) connects the promise a recipient can reasonably infer, an appropriate contact, an attainable response and the work that receives it. Interpret the reply under its stated conditions. Attention, silence or acceptance of a meeting leaves demand and consent to further actions unsettled. Ordinary requested communication can proceed directly.

Change the contribution when the decision question changes. Once a buyer has accepted a reason to change, amplifying dissatisfaction again does not supply criteria for comparing offers. Once an option is preferred, another general demonstration may leave its implementation risk untouched. If implementation fails because a promised input did not arrive, renewed selling does not deliver it. Use the supported answer already obtained and work on the remaining comparison, condition or contribution. Return to the earlier reason only when new information defeats it.

These questions can be pursued in conversation, asynchronously or by several participants. A demonstration may clarify an explanation while exposing a new concern; colleagues may compare options while a data owner examines permission. Connect the answers required by the chosen action before relying on them; they need not arise in one order.


### Engineering.Reference:21.2 - Examine the proposed means and affected concerns

Name the purpose stated by the participant responsible for the receiving work. A supervisor may need a checked report to allocate work, while a supplier proposes obtaining named error histories to prepare it. Ask which part of the proposed action supplies the needed result and which part creates the objection. If a hidden motive is suspected, retain it as a hypothesis with its grounds. Agreement or disagreement alone does not establish it.

Use [FPF D.1](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#d1---clarify-an-ethical-claims-value-basis-value-plurality) when the value basis needs recovery. Identify who may gain or lose, what consequence matters to each side, and why. Distinguish what a participant reported, what an authorized representative agreed to, and what the project infers about people who were absent. Support the inferred consequence through the proposed use and the people it reaches. Attribute a shared position or an authorization only where the agreement, mandate or decision supports it. If a missing premise could change the choice, obtain it or retain the conditional recommendation.

Distinguish the decisions and who may make each one. Permission to retrieve records can differ from permission to disclose them or use them in an employment decision. A purchaser's agreement to a trial does not establish the data owner's contribution, another person's consent or authority over a decision outside the purchaser's remit. Apparent assent under pressure and the absence of an objection leave those questions open.

When claims conflict, [FPF D.3](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#d3---describe-the-claims-and-grounds-of-an-ethical-conflict) makes the sides and tension inspectable. State the incompatibility, trade-off or unresolved value tension among the concerns that could change the action. Then use [FPF D.4](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#d4---ethical-mediation-and-decision-use) to compare means that could meet the receiving need: for example, a narrower disclosure, a different provider or retaining the existing arrangement. Compare the same alternatives under each side's attributed values, constraints and uncertainty. Include the work displaced and the burden of obtaining further information. Keep disagreement about consequences separate from disagreement about which consequences or duties should govern.

For this decision, an available option that is no worse under each retained value account and better under at least one can remove the need to trade those values. That supports a recommendation for those concerns and conditions. When different value accounts favour different options, state the proposed priority or compromise and the residual concern. Missing permission or an unresolved value premise may instead require inquiry, a narrower proposal, deferral or refusal. A recommendation still needs the named decision and the contributions that make it possible.

Before extending a trial recommendation to another site, check the receiving work, the people reached by the proposed use, the permission and the available means. The same comparison can justify reuse when those premises hold. If the trial recorded only employees who submitted a report, its acceptance figures leave open what happened to employees who could not submit one. Reopen the access claim if the wider decision relies on it.

State what is being declined and which obligations remain. A buyer can decline a proposed purchase. An employee's reasoned objection can reveal a defect in an assigned task or its means; it does not itself cancel every reporting obligation. Identify who can revise the task, permission or work allocation and what arrangement applies meanwhile. An organization's authority to assign work does not establish voluntary agreement or resolve the objection to its means.

Use this reasoning for the conflict that can change the action. An ordinary requested explanation or an adequately supported permissible action can proceed directly. [FPF D.2](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#d2---identify-who-may-benefit-or-bear-harm) helps recognise a concern when that is the missing question; [FPF D.5](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#d5---bias-audit-and-ethical-assurance) addresses a separate ethical-assurance claim. Recognising a concern, judging a proposed use and obtaining permission are different results.


### Engineering.Reference:21.3 - Examine a disputed basis for requiring work

Use this when participants understand the requested work but disagree about why one of them may require it of another. A broken tool can prevent permissible work. A clear request can exceed the requester's authority. A history of unfulfilled undertakings can undermine reliance on a new one. Ask which ground the participant is giving: another explanation of the work's value will not by itself repair any of these conditions. More than one question may need an answer.

When the force of a directive is disputed, ask whether any applicable arrangement authorizes this participant to require the action of the other, for this purpose and under these conditions. Obtain the provision or other basis being relied on and the facts that make it applicable. First establish whether the arrangement recognises those roles and includes this kind of work. Then check whether the participants occupy the relevant roles for this act, whether the speaker issued a binding instruction or offered advice, and whether its scope and time are covered.

Where binding instructions conflict for this action, establish which applicable precedence rule or independently authorized decision can settle that conflict. The [critical questions for arguments from deontic authority](https://link.springer.com/article/10.1007/s10503-023-09623-8) develop this separation between an authority relationship and a particular directive. Use the questions that can change the present answer.

Ask the participants to identify the disputed connection. They may disagree about a fact, the provision's meaning, its application here, or whether the arrangement should be changed. Bring the relevant text and facts into the discussion. An uncertain domain interpretation may need a qualified contribution through A.15.9; listing authority questions does not supply that expertise. If the applicable provision excludes the requested action, explain that limit to the requester and develop a narrower request when it would still serve the work. If it applies but its consequences are contested, use the preceding comparison of means and affected concerns to develop a proposed revision. State who may decide that revision and what act would make it effective. Discussing its merits and changing the arrangement are different results.

A claim that work was already owed needs the same attention. Recover the actual undertaking, assignment or other instituting basis and the rule under which it created the participant's duty. [FPF A.2.8:4.4–4.5](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a2844---generic-prescriptions-and-assignment-mediated-rules) explains why a role description or a record of a claimed obligation is insufficient on its own. If that basis is unknown, leave the duty claim unresolved: uncertainty establishes neither the duty nor its absence. Preserve independently established obligations whose conditions still hold.

Return the answer to the work. Name what can now be requested, decided or performed, who may make a needed decision, and any condition preventing it. When authority or the applicable rule remains unresolved, choose only a continuation supported independently of that disputed premise, or defer the dependent action. Use applicable safety and interim-work rules when delay itself has consequences. A participant may end voluntary discussion without accepting the proposal; any established obligation needs its own permitted revision or release. If agreement cannot be reached, retain what remains in dispute and the basis needed to reconsider it. A claimed title, persistence or apparent assent under pressure supplies no missing decision authority.

This change of subject is informed by Dietz and Mulder's [Enterprise Ontology](https://doi.org/10.1007/978-3-030-38854-6), §§8.2.1 and 8.2.6: participants can question the norms of their interaction, and an attempted revision can leave an earlier commitment unchanged. [Enterprise Design Fundamentals](https://doi.org/10.1007/978-3-031-83262-8), §6.2.6, also distinguishes disputes about the requested product from disputes about rightness or sincerity. The applicable arrangement supplies the authority and revision conditions; these distinctions do not impose one transaction protocol on every conversation.


#### Engineering.Reference:21.3.1 - Reporting: a claimed extension of authority

Use the reporting agreement developed in the purchase case below: the operations manager may release specified current-entry fields for the trial, while named error histories retain their separate protection. Now suppose a manager says, "I am responsible for reporting, so send the supplier the named histories." The worker accepts the need for a checked handover but disputes that conclusion. Ask which provision extends this manager's reporting authority to that disclosure. Under the stated agreement, responsibility for reporting does not supply the missing extension.

The current-entry extract remains an available proposal: the operations manager can authorize the listed fields, the provider can prepare them, and the supervisor can allocate work from confirmed information while the data owner retains the correction trace. Their decisions and contributions are still needed. The worker's objection does not cancel the established reporting duty, and the supervisor's need does not authorize the broader export. This answer returns to the trial arrangement rather than requiring agreement about every value at stake.

Change the premise. The manager says that a later amendment authorized the export. Obtain the amendment, establish who could make it effective, and check its purpose, people, fields and period. A verified applicable amendment changes the permission question; compare the changed use and affected concerns before selecting the continuation. If the amendment cannot be established, its claimed extension remains unresolved. Continue the earlier limited handover only while its own authority, resources and receiving conditions still hold. If the dispute concerns who may amend the agreement, return that question through the agreement's decision procedure; an office name alone does not settle it. A proposal to adopt an amendment is not evidence that it already took effect.


#### Engineering.Reference:21.3.2 - An asserted earlier undertaking

Suppose a purchaser tells a service team, "You already promised today's extract." The only available message is a draft offer marked as awaiting the service owner's approval. In this constructed arrangement, only that owner can commit the team, and an approved work order specifying the delivery institutes its duty. The draft does not establish that duty. Other communications may exist, so neither the purchaser's assertion nor the missing approval settles whether a commitment was made. Ask for the approved order or another basis recognized by the arrangement.

While that question is open, do not plan the dependent report as though the asserted delivery were established. The separately authorized internal extract may still support the handover if it can arrive in time; otherwise return the missing input and timing to whoever is responsible for the reporting arrangement. This preserves useful work without declaring either that the service team owes the delivery or that it is released from an obligation.

Now an approved order covering this team, extract and day is found. The duty's basis is established, but the team reports unavailable capacity. The question becomes restoration or a permitted change to delivery. Under the case's rule, a capacity shortage does not cancel the order; revising the delivery time requires the service owner's and purchaser's agreement. Proposing a delay does not yet revise the order; if agreement fails, its duty remains while the delivery problem and its consequences still need handling. Use [MKT.7](../Management%20DPF%20Suite/MARKETING-PRINCIPLES-FRAMEWORK.md#mkt7---continue-restore-or-end-a-customer-relationship) to address an owed service contribution and its consequences; the purchase case below follows a missing input through the reporting work. Confirmation of a duty is not confirmation that the extract will arrive.


#### Engineering.Reference:21.3.3 - An ordinary request outside the offer

In a constructed pizzeria case, the offer covers food and the restaurant has made no undertaking to obtain footwear. A customer asks the waiter to buy sandals and claims that being a customer entitles them to that service. Clarifying the offer identifies the unsupported extension: the customer may ask, but this arrangement gives no footwear obligation. The waiter can decline without persuading the customer to prefer a narrower offer. Help finding a shop is optional. If both already understand this boundary, a brief answer suffices.

A separate concierge offer changes the inquiry. Read its scope and any undertaking made under it; neither the word customer nor the restaurant setting decides the result. If an authorized concierge promise has already created a duty, use the preceding undertaking-and-revision reasoning. The initial freedom to decline a service cannot establish release from that later duty.


### Engineering.Reference:21.4 - Find the contribution that is still missing

Name the participants and what each must obtain or do. In a reporting-system purchase, the buyer needs a justified choice, the data owner controls retrieval, the operations manager decides the permitted release, an operator needs to prepare a checked report and the receiving supervisor uses it to allocate work. These participants can understand the same proposal while making different decisions. One participant’s willingness does not supply another’s authority, available time or contribution.

Inspect the available answer for the receiving question. Check its subject, conditions and permitted use. A qualified trial result may answer whether an operator can perform a particular check with a checklist and supplied data. Retain that answer even if it does not establish independent performance or coverage of every shift.

When another practice governs a needed result or its qualification, [FPF A.15.9](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a159---use-or-request-a-bounded-result-from-another-practice) explains how to reuse an adequate answer or request a bounded contribution. For an independently commissioned performance, recover its conditions, including any specified Method, performer or timing. For a discretionary request, compare its attainable contribution with the work, delay and opportunities it would displace. An adequate available result can answer the substantive question directly. State the subject, conditions, interval and limit of use. Establish which party chooses the Method, supplies the professional judgement or can decide on the result under the agreement.

Once you have a result, [FPF — RESULT-TO-NEXT-MOVE — Route an obtained result to the next probe or option](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#result-to-next-move--route-an-obtained-result-to-the-next-probe-or-option) helps identify which downstream question is current. Calling a trial “learning” leaves open what was learned, by whom and under what conditions. Name what the trial produced and under which conditions before selecting reliance, comparison, another inquiry or use.

Select the contribution from the difficulty:

- **The proposed relationship is unclear.** [EXD.4](../EXPLANATION-DESIGN-PRINCIPLES-FRAMEWORK.md#exd4---co-construct-and-repair-an-explanation-in-dialogue) uses the recipient's account to locate and repair the explanation. The useful result is an explanation whose relevant relationship the recipient can recover and question. Agreement and later performance remain separate questions.
- **The relationship is understood but a premise, consequence or proposal is disputed.** [PSDA.13](../DECISION-DESIGN-PRINCIPLES-FRAMEWORK.md#psda13---facilitate-decision-support-inquiry-and-preserve-material-dissent) preserves the participants' reasons and material dissent; [PSDA.8](../DECISION-DESIGN-PRINCIPLES-FRAMEWORK.md#psda8---compare-consequences-of-decision-alternatives) compares consequences for those affected under the stated conditions. For a purchase, [MKT.4](../Management%20DPF%20Suite/MARKETING-PRINCIPLES-FRAMEWORK.md#mkt4---make-choice-and-acquisition-meaningful-and-feasible) connects this inquiry to the buyer's next choice, the complete customer work and a feasible trial or acquisition. A corrected judgement or an informed refusal can finish the inquiry.
- **Participation in an organizational change remains difficult.** [OCE.10](../Management%20DPF%20Suite/ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce10---choose-a-response-to-participation-or-working-culture-difficulties-in-the-target-organization) examines a concrete episode and explanations that would require different responses. An objection, conflicting assignment, missing authority, burden or unavailable support can require changing the proposal or arrangement. If developing a person’s capability is under consideration, establish what they still need to contribute.
- **A person’s recognition, selection or performance may be limiting the work.** [HCD.1](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd1--derive-human-capability-demand-from-representative-later-work) identifies the contribution required by later work and its permitted tools and help. [HCD.3](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd3--diagnose-whether-a-capability-misconception-or-behaviour-limits-work) distinguishes the limitations that would change the response. The person may need to recognise an occasion, select an action, interpret an input, coordinate help or perform the action. With a suitable task, method, criterion and feedback provider, [HCD.9](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd9---perform-deliberate-practice-with-feedback) develops the selected contribution through an attempt, usable feedback, correction and retry.
- **A required condition or another participant's contribution is unavailable.** Address the owner of the permission, allocation, tool, input or work under its applicable rules. Reuse a sufficient existing decision. Apply A.15.9 when a bounded result from another practice is missing or needs qualification. [ECO.4](../ECONOMIC-REASONING-AND-COORDINATION-PRINCIPLES-FRAMEWORK.md#eco4---form-resource-commitments-for-an-uncertain-venture) helps form missing commitments whose conditions must hold together. [OCE.11](../Management%20DPF%20Suite/ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce11---coordinate-organization-change-work-with-continuing-service) coordinates change work with continuing service when setup, learning, support or recovery compete with existing commitments.

These examples illustrate how the difficulty determines which contributions to use. A person who performs adequately with permitted help may already meet the work's need. Independence becomes a development target when the receiving work requires it. Missing data or permission can stop a capable person's work without changing that capability.


### Engineering.Reference:21.5 - Connect the returned result to its use

For each connection, say what result the receiver needs, what contribution supplies it and which conditions must hold. State what the explanation or demonstration leaves untested. A buyer's corrected explanation gives colleagues a proposition they can examine; the group still makes its own comparison and authorised commitment. A practice retry can show a corrected action with stated assistance; a launch still needs that assistance to be allowed and available. A provider's commitment backed by access and capacity can establish a support arrangement; for a delivery order, establish that the promised input reached the recipient as agreed. If the promised result concerns its use in the receiver’s work, trace that use and what it accomplished. Keep observed improvement, its causal explanation and a claim of acquired capability distinct.

Distinguish actions that make up the work of preparing a handover report from work and conditions that enable that preparation. Checking entries and recording unresolved items are parts of the report-preparation work. The report is the result used by the next supervisor. Granting access is separate work that supplies an enabling condition; a purchase decision can precede the preparation. [FPF B.1.5.EW](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#b15ew---recover-how-constituent-actions-enact-encompassing-work) develops this distinction when the relation to encompassing work needs recovery. The reporting rule and the evidence of what was performed come from the reporting practice.

The ordinary branch of [A.22.CGUS (FPF A.22.CGUS:4.1)](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a22cgus41---ordinary-branch) makes available, blocked and unknown continuations explicit. [FPF E.18.3:4.0](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#e18340---ordinary-start-and-conditional-formal-recovery) helps identify what changes, the situations being connected and the continuation that depends on the change. Distinguish what is required to start, what must remain available during the work and what the receiving work consumes. Check shared performers and time as well as the feasibility of each contribution separately. Keep an unverified prerequisite unresolved until evidence supports it; obtain further information when its effect on a worthwhile next action warrants the burden.

Availability does not by itself choose between several complete ways to obtain one result. Use a direct domain comparison when it already answers that question. If proposed alternatives are fragments such as “use local staff” and “obtain a service”, [FPF C.38](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c38---construct-comparable-ways-to-obtain-one-result) develops comparable ways with the same receiving result, use and acceptance basis. Include the permissions, inputs, execution, checking, support and burdens that could change the choice; keep proposed or unknown conditions visible. [FPF C.11](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c11---decision-theory-decsn-cal) then supports a choice, retained tie, rejection of the set or worthwhile further inquiry. A sufficient existing set of alternatives can go directly to that choice.

If no adequately explained way is available, [FPF C.39](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c39---find-and-develop-a-way-to-obtain-a-result) offers guidance for recovering a relevant practice's operations and constructing the missing connection on the receiving material. Its explained candidate still needs the domain support required for the intended use. A known operation blocked only by missing permission returns to the permission owner.


### Engineering.Reference:21.6 - Purchase case: agreement survives the loss of support

An organisation is considering an integrated reporting system for three shifts after a failed handover. An operator wants to avoid repeated entry; the next shift needs a timely, usable report; the purchaser must justify the whole cost; and the data owner controls access. This is a constructed case. Its conditions, attempts and changes are assumed for the comparison.

Begin with the consequences of the reported difficulty. Which handover is delayed? What must the next shift do without the report? Who reconciles inconsistent entries, and which losses follow from repeated entry? Check those relations before counting benefits. The buyer can then explain why a timely, checked report would matter: it could let the next supervisor allocate work from agreed information and reduce manual reconciliation. This supplies an expressed reason for change that colleagues can examine.

Once the buyer accepts this reason for change, establish what would distinguish an adequate option: report fitness, whole cost, correction of disputed entries and support across shifts. Compare the proposed system with retaining the present arrangement, repairing the handover without that purchase or obtaining a reporting service. Include the work each option requires and its consequences for everyone affected, whether or not they take part in the purchase decision. A demonstration can show what the system produces from an approved sample, what remains manual and what depends on integration or help. If the buyer understands the proposal but judges its value insufficient, obtain the reason and reconsider the proposal or end the purchase inquiry.


#### Engineering.Reference:21.6.1 - Revise the proposed data use before arranging the trial

Suppose the supplier proposes exporting the last week's named operator-error histories to the purchaser, receiving supervisor and supplier. The data owner permits internal retrieval, and one operator appears to agree in a manager's presence. Before treating that as a usable trial arrangement, recover the purpose and the authority for each proposed use.

For this constructed case, the receiving supervisor states the purpose: allocate the next shift's work from the current report entries. That use needs entry identifiers, confirmed status and unresolved flags. It does not need an operator-error history. The data owner can retain the internal source trace so that a disputed entry can be investigated and corrected.

A written reporting agreement protects correction of erroneous attributions and limits person-linked error information to its agreed uses. The affected employees are the operators on all three shifts, including those absent from the discussion. Their elected representative has authority to negotiate this reporting protocol and states their concern: a routine handover trial must not expose named past errors to the supplier or turn them into employment assessments. Use that remit when comparing reporting protocols. Each employee’s personal assent and any authority to waive other protections would need separate grounds. The supervisor states the corresponding work priorities: a timely checked handover and a retained route for correcting an entry.

The agreement authorizes the data owner to retrieve records internally. It authorizes the operations manager to release the listed current-entry fields to the supervisor and trial supplier for one window. A separate employment use requires its own purpose and decision by the designated personnel authority under the applicable arrangements; none is supplied in this case. Retrieval permission and the operator's apparent assent do not authorize the proposed disclosure of histories.

The reporting need and the objection can therefore be separated. A checked handover remains valuable, but the supplier's proposed means carries information beyond its receiving use and breaches the stated protection. Compare three alternatives:

| Proposed means | What the receiving work obtains | Consequence under the stated agreement and concerns |
| --- | --- | --- |
| Export the last week's named error histories to the purchaser, supervisor and supplier | The export includes information beyond the current allocation need and reveals absent operators' attributed errors. | This disclosure is outside the agreement and conflicts with the represented concern. Internal retrieval permission does not make it available for this use. |
| Release the approved current-entry fields and retain the source trace with the data owner | The supervisor receives confirmed status and unresolved flags; the data owner retains investigation and correction of disputed entries. | The case stipulates that the owner can provide this correction route and the operations manager can authorize the limited release. The proposal meets the reporting need within the agreement. |
| Defer the trial and keep the existing reporting arrangement | Existing reporting obligations continue and no new disclosure occurs; the useful trial result is postponed. | Deferral remains possible. Under the included concerns and the supervisor's preference for an adequate report now, it has no advantage over the feasible limited-release proposal. |

Recommend the limited extract on that basis. The operations manager must decide the release and the provider must prepare it. The recommendation establishes neither that disclosure occurred nor that everyone agrees. It relies on the named receiving need, the agreement, the representative's remit and the available correction route.

If the representative's remit or the agreement's application to these employees is unknown, obtain that premise or defer; do not fill it with assumed agreement. If the supervisor says an omitted identity is needed, establish how allocation depends on it and compare a suitably bounded disclosure with its value and permission grounds. A separate investigation that lets each operator inspect and correct the last week's attributed records may need the named records for its authorized investigator. That changes the receiver, purpose and permitted use. It can justify a named-history option under those premises, not the original export to the supplier.


#### Engineering.Reference:21.6.2 - Carry the chosen conditions into the trial and launch

If the limited extract resolves the data-use objection, the next question is whether the proposed arrangement can supply a checked handover in the required window. Reuse the buyer’s reasons and the ethical comparison. Consider a trial if the evidence leaves a difference that could change the decision.

A useful next commitment might be a permitted representative sample and a bounded joint trial at an agreed time. Obtain the buyer's, data owner's and operations manager's decisions within their respective authority. Make the needed contributors and resources available, name the question the trial can change and retain a negative or inconclusive result. If the expected gain does not warrant the trial, stop there.

Suppose the buyer agrees to the daytime trial, the data owner and operations manager authorize the limited use of data and operator N performs the trial with a consultant’s help. The consultant obtains the permitted data extract. With the approved checklist and supplied data, N reconciles the entries, marks the unresolved item for the data owner's decision and prepares the checked report. The receiving supervisor uses its confirmed information to allocate this window’s work. The unresolved item remains outside decisions that depend on its resolution. The trial does not establish every operator's independent performance across three shifts or the system's causal effect.

The buyer still wants the system. Agreement to try it leaves the purchase open. The consultant will be unavailable at launch and no other permitted extraction arrangement exists. The missing result is an input for report production. Return to the data owner and service provider: can an authorised person or service supply the extract within the required window? Retain sufficient permissions or allocations that still apply. The trial's one-window release does not authorize launch data; obtain the decision needed for that use. Obtain a missing cross-practice answer through A.15.9 when needed; use ECO.4 for an unresolved provider commitment. If arranging or trying the replacement competes with continuing reporting service, OCE.11 establishes the allowed overlap, support and recovery. N's supported performance remains useful.

Suppose an authorised replacement needs ten minutes to deliver the extract in a twenty-minute handover window. Now add another required, non-overlapping fifteen-minute assignment in the same window. The combined twenty-five minutes cannot fit, although each assignment is feasible alone. Change the allocation with its responsible owner, obtain another qualified contributor, revise the timing or defer launch. The buyer’s interest and the evidence for N’s contribution in the trial survive. One supported window still does not establish coverage of all three shifts.

If the consultant was instead doing reconciliation that N must now perform, the unresolved question changes. HCD.1 specifies the contribution N must make, and HCD.3 tests what limits it before practice or continued specialist help is selected. If support was already owed and fails to arrive, [MKT.7](../Management%20DPF%20Suite/MARKETING-PRINCIPLES-FRAMEWORK.md#mkt7---continue-restore-or-end-a-customer-relationship) governs recovery of that contribution and its consequences; restoration does not depend on another purchase.

[MKT.6](../Management%20DPF%20Suite/MARKETING-PRINCIPLES-FRAMEWORK.md#mkt6---jointly-shape-a-useful-result-and-help-achieve-it) connects implementation to representative use, actual assistance and revision when conditions change. Operators and support providers contribute their knowledge to the plan. Arrange with those responsible for assignments to allocate or reserve the required operator and support time, and obtain the required access from its owners. Account for work displaced by those allocations. For a plan, show why the proposed work can give operators the result under the intended help conditions. For a judgement about actual usefulness, trace what operators received and used in their reporting work. A single assisted completion can settle a question about that job while leaving other performers’ readiness open. A feasible pause, narrower use or useful ending can be the result.


### Engineering.Reference:21.7 - Internal-change case: distinguish choosing the action from performing it

A process owner proposes changing the handover rule without buying a new system. The proposed rule requires an evidence-based check before releasing the report, with unresolved entries identified for the next supervisor who allocates work. Before interpreting operator P's continued use of the old routine, establish which contribution is disputed or missing.


#### Engineering.Reference:21.7.1 - Prepare the decision with the people whose judgement matters

The owner wants advice from a former operations colleague outside the organization. Ask what this adviser needs to understand and arrange a permitted sample, without disclosing the protected operator histories. Using [LDR.4](https://github.com/ailev/FPF/blob/main/DPFs/Management%20DPF%20Suite/LEADERSHIP-PRINCIPLES-FRAMEWORK.md#ldr4---prepare-a-proposal-for-decision-and-first-use), explain how the proposed handover would work and ask which consequence concerns them. The adviser suspects that the checklist creates a second reporting obligation. Their experience gives a reason to examine that claim; it supplies neither authority over P's work nor a decision for the owner.

Trace one handover with P and the receiving supervisor. In this constructed case the needed preparation and checking take twenty minutes, while copying the status into another tracker takes five more. The available handover interval is twenty minutes. Another explanation of the benefit leaves that five-minute shortage unresolved. The participants inspect the second view's use and find no separate receiving need. Its responsible owner can retire it. They propose keeping the existing report, putting the selected questions beside the source entries and giving the supervisor its confirmed status and unresolved questions. If a separate consumer needs the copied view, obtain a way to supply that contribution before counting its removal as a saving.

The revised arrangement fits the twenty-minute operator interval; any setup and assistance need their own allocation. The owner can now discuss the proposed work and its consequences with the relevant participants. Decisions about actual capability, resources and authority are needed to establish feasibility. A valid disadvantage can require a different proposal, and an adviser or participant can remain unconvinced. Use LDR.2 when conflicting contributions need an agreement; use [OCE.11](../Management%20DPF%20Suite/ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce11---coordinate-organization-change-work-with-continuing-service) when preparation, learning or help competes with continuing service.

Suppose P directly raises a concern that named mistakes might be reused for punishment. The process owner states the need for a checked handover. In this constructed case, the same reporting agreement protects correction and limits use of the records, and the employee representative's protocol remit covers the affected shifts. A handover containing current-entry status, with the source trace retained by its owner, can serve the reporting use within those protections.

The process owner can choose an allowed cue and allocate checking time; the operations manager controls the limited report release. Neither obtains authority for a separate employment use from P's assent. If a manager threatens unrelated consequences to obtain agreement, recover the objection through a channel where it can be examined. Suppose this agreement provides a protected route for P to raise the data-use concern through the representative. Use that route to establish what P contests and bring the disputed use to the operations manager, retaining any issue outside the representative's remit. The response may expose a defect in the proposal or leave a supported assignment in force; apparent assent under that pressure does not decide which.

If P disputes a use the agreement does not settle, or the representative's remit is unknown, obtain the missing decision basis instead of diagnosing a human limitation. If the protected conditions and required service cannot both be met, describe the conflict and return it to whoever can revise the relevant arrangement. State the reporting obligation and allowed interim work while that question remains unresolved.


#### Engineering.Reference:21.7.2 - Make the agreed start visible and obtain the first result

Suppose the reporting use and protection above are settled and the responsible participants accept the revised arrangement. The process owner allocates the twenty-minute operator interval, the operations manager permits the limited report release, and a capable colleague has separate time to help. One person organizes this first use; the next supervisor remains responsible for the receiving allocation decision. Their shared brief identifies the accepted report, allowed cue and help, source access, timing and response to an unresolved entry. The relevant participants hear or read one another's confirmed contributions. An absent shift receives the same decision and returns any condition needed for its handover. A launch meeting is useful only insofar as it supplies that shared understanding; it does not supply an unanswered agreement.

Use [FPF C.41.OF](../../FPF-Spec.md#c41of---fit-a-checklist-to-its-occasion-of-use) to put the questions at the handover while the entries can still be checked and a negative answer can change the report. The questions and criteria come from the reporting work; the aid keeps attention on them. During the first assisted use, examine the interaction and the report the supervisor receives, including an unresolved case. Keep the assistance visible when interpreting its result.

Now P understands the purpose and agrees to the change, yet continues the former routine. The owner supplies the reporting rule and a representative task; tools, access and time are initially available. Calling this a habit is a hypothesis about the difficulty.

Use HCD.3 to examine the alternatives that change the next action. Does P recognise the occasion for the check, select it, perform it when selected and combine it with the rest of handover? Suppose an attempt follows the old routine, while a comparable attempt with a prompt to consider which check applies produces the required check and report. The prompt supplies a selection cue, not the answer. This supports performance with that cue in those conditions. The cue may also prime or teach; the comparison alone establishes neither a durable habit mechanism nor independent recognition.

If the cue is acceptable in ordinary work, retain it and check its use and burden. The useful result can be supported performance. If the work requires recognition without the cue, specify that contribution as the development target. With a qualified task, criterion and feedback provider, use HCD.9 to arrange practice. Ask P to identify the occasion and select the check; the provider gives feedback on a consequential miss. P uses that feedback to correct the selection and tries again on a suitable task. Test the required recognition under the intended conditions before relying on it. If P cannot perform the check even when it is selected, return to the missing explanation, action or domain rule instead of practising selection alone.

Now keep the successful supported performance and withdraw access required to check the source entries. Stop the dependent report check and return to the data owner. More explanation of the change's purpose does not restore access. Permitted practice on a sample or other independent preparation may continue when its own conditions hold. Restore the affected access condition before using the live source.

If access returns and the earlier extract remains valid for this reporting window, resume checking with it. Arrange a fresh delivery if the retained input no longer answers the present need or if a new handover was itself commissioned. An order for a fresh check requires that check even when the information it returns is familiar. Neither continuation requires repeating the purchase discussion or treating P's earlier performance as lost.

A different observation could redirect the work again. If the required check cannot coexist with the handover burden, change the work arrangement or timing with its owner. If P disputes the rule after understanding its consequences, return to that disagreement through PSDA.13 rather than prescribing more practice. If the proposed change no longer serves the receiving work, revise or end it.

For one agreed handover window, the process owner may authorise continued use of the existing reporting tools with the approved selection cue and remains responsible for that temporary arrangement. It is available only if cue-assisted checking is permitted, P has the required access and reserved checking time, and the next supervisor receives the checked report when needed. Keep unresolved entries explicit; the receiving supervisor must be able to make the allocation decisions required for that window from the confirmed information without relying on those unresolved entries. When the reporting rules permit that restricted use and the supervisor accepts its consequences, the handover can proceed on the confirmed entries. Reconsider it at the end of the agreed window. If these conditions cannot be met, revise the proposed arrangement or stop the dependent report release.

In the constructed first handover, P uses the permitted cue, checks the entries against the available sources, and gives the report with one unresolved entry to the supervisor. The reporting rule permits allocating the other confirmed work independently. The supervisor verifies that restriction, makes those allocations and returns the unresolved entry through the agreed response. This receiving action is the useful first return. A completed list alone would not establish it. If the next assignment uses the same permitted cue, check whether the available grounds cover that work. If a different shift or independent recognition matters, use a comparable ordinary performance when available. Seek another observation only for a consequential choice the existing evidence leaves open.

Change a premise after agreement but before a later start. A maintenance planner now identifies a real decision that depended on the retired tracker. The earlier assumption of no receiving need is false for that use. Ask which information the planner needs and whether access to the existing report can supply it with suitable interpretation and timing. If it can, obtain that arrangement and the affected parties' response. If the extra five-minute task remains necessary, the twenty-minute window is insufficient: obtain a feasible allocation, change the promised scope or defer the affected start. Communicate the revised decision to those relying on it. Repeating the launch announcement or dismissing this as resistance would leave a contribution missing. Keep earlier valid explanation, checking evidence and unrelated commitments within their existing conditions.


### Engineering.Reference:21.8 - A working mantra and the continuations it leaves open

To recall the broader choice of contribution:

> Recover the present question → develop reasons and affected concerns → compare the proposed means and choose, revise or decline → arrange the contribution and its conditions → produce a result and use it → reconsider what changed.

These phrases recall questions developed above. A participant can enter at the question already open, retain an adequate answer, or stop with a reasoned refusal. A meeting may explain and inquire at the same time; permission work and preparation can overlap.

For the purchase case's missing-input question, select the narrower teaching walkthrough:

> Missing input → feasible authorised provision → input available for use → checked report → report used by the receiving shift.

The phrases name conditions or results of different participants' work. Retain the buyer’s decision to try the system and the operator’s supported contribution. The purchase decision remains open. The provider makes the input available; the operator checks the entries and produces the checked report; the next shift's supervisor judges its fitness and uses it to allocate work. A feasible arrangement still needs delivery; a delivered input still needs the reporting work.

The same walkthrough can be recalled through questions or through operations:

| Connection being explained | Through the problem and question | Through the solution and operation |
| --- | --- | --- |
| The required input can become available in this window. | Who can supply it with permission and jointly available time? | Obtain the needed permission and allocation from their owners. Resolve a missing commitment through ECO.4, or a conflict between change and continuing service through OCE.11, when that is the live question. |
| The arranged contribution supplies an input fit for use. | Has the required extract arrived, and is its use permitted? | The provider delivers it; check that the received input and access meet the reporting use. |
| The entries become a checked report. | What prevents the required check under the permitted help, tools and time? | Perform the reporting method, retaining supported human contributions and making unresolved items explicit. |
| The receiving shift obtains a useful contribution. | Does the report supply what this shift needs to allocate work? | The supervisor judges fitness, uses the report and observes the receiving result. |

A mantra is a [working reminder (FPF E.10.MOVE:4)](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#e10move4---solution) that can link the applicable patterns and their contributions. Its question form and its operation form can recall the same connections. Use it to find the unresolved question and resume the explanation; its order does not prescribe every participant's work. This ordinary reminder does not require a formal CGUS model.

Retain the continuations omitted by the selected walkthrough:

- If the buyer has accepted a reason to change but cannot distinguish offers, open the comparison question. If a new purpose, affected concern, representation basis or permission changes the data-use judgement, reopen the data-use comparison without discarding an unrelated supported performance.
- If permission is lost before delivery or twenty-five minutes of required work are assigned to the twenty-minute window, reopen the permission or allocation question. Preserve the buyer’s stated interest and the supported human contribution. Defer the launch when no feasible repair is available.
- If source access is withdrawn after the extract arrives, stop the dependent check. Once access is restored, a still-valid extract lets checking resume directly. Obtain a fresh input if the previous one no longer serves the check. If the commission also requires a new delivery, deliver the valid extract again under the agreed terms.
- If the operator's contribution is the unresolved part, begin with the internal-change question. A permitted cue can remain; independent recognition needs development only when the receiving work requires it.
- Independent preparation, practice or provision can overlap when their own inputs and shared resources permit. Check their joint conditions again before the receiving use.

These returns explain why a single sequence of persuasion, purchase, training and use can choose the wrong work. The missing contribution may be access or delivery while understanding and capability remain adequate. Conversely, an available input does not settle a human contribution that has not yet been demonstrated under the required conditions.

A customer or learner journey can describe these possible interactions from the participant's perspective. A plan selects contributors, actions and times; an observed history says what occurred. This walkthrough represents one proposed connection within the cases and leaves other shifts, purchase alternatives and long-term learning outside it. Return to those questions when their conditions can change the next action.

The two cases share a way to select and connect contributions; their domain work remains distinct. Requiring unaided recognition changes the internal case's development and evidence needs, without settling the buyer’s acquisition decision. Losing a seller's promised support changes restoration and resource arrangements, without making internal change a sale. A shared access condition can affect both, and each receiving use must then be reconsidered.

For advertising, detailed sales or customer-learning work, continue in the [Marketing DPF (MKT)](../Management%20DPF%20Suite/MARKETING-PRINCIPLES-FRAMEWORK.md). Organization design and wider participation or leadership questions remain in [Organization Change Engineering (OCE)](../Management%20DPF%20Suite/ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md); development-programme design and transfer evidence remain in [Human Capability Development (HCD)](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md).

Stop when the current receiving question has an adequate answer, including a warranted refusal or deferral. Reopen the affected result or continuation when its source, required capability, permission, support, shared capacity or use changes. Preserve other warranted results and obtain only the contribution now needed.


## Engineering.Reference:22 - How can a team organise search while keeping current service workable?


### Engineering.Reference:22.1 - The result sought and the work that must continue

A service provider wants to discover whether a new integration can make a useful customer offer. Its current service must continue, and the proposed search needs time from the same operating specialists. A successful demonstration would leave two questions open: whether a customer can use the result, and whether an ordinary receiving team can supply it without the search team's exceptional help.

For this constructed case, the responsible owner wants a decision in two weeks: continue a bounded integration proposal, revise it or stop. The search must return a qualified technical finding about the integration, a qualified answer about the selected customer use, and what the parties would have to arrange for a further trial. Production service would need a further commitment. The operating owner specifies which current service obligations must be protected. The commercial, technical and operating results remain distinguishable.

[STR.5](../Management%20DPF%20Suite/STRATEGY-PRINCIPLES-FRAMEWORK.md#str5---generate-strategic-directions) helps determine which useful contribution is worth pursuing; [STR.8](../Management%20DPF%20Suite/STRATEGY-PRINCIPLES-FRAMEWORK.md#str8---relate-capabilities-dependencies-business-models-and-initiatives) connects it to the means, dependencies and contribution needed to sustain it. [SYSE.2](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse2---develop-linked-use-and-system-concepts) and SYSE.8 construct the use and offering/provider questions. [MKT.12](../Management%20DPF%20Suite/MARKETING-PRINCIPLES-FRAMEWORK.md#mkt12---investigate-a-customer-or-market-question-for-a-decision) investigates the commercial decision; [MKT.13](../Management%20DPF%20Suite/MARKETING-PRINCIPLES-FRAMEWORK.md#mkt13---test-commercial-model-repeatability-and-deployment-limits) preserves the boundary between a supported attempt and ordinary repeatability. An existing adequate answer can end the search. A separately commissioned trial or explanation still has its own terms of completion.


### Engineering.Reference:22.2 - Compare complete ways to obtain the same answer

[OCE.8](../Management%20DPF%20Suite/ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce8---compare-human-ai-robotic-and-provider-arrangements-for-the-same-organizational-work-result) compares whole arrangements under one result and period. The current arrangement and a small sufficient repair remain serious alternatives. The three alternatives below address this case.

| Candidate | Contributions that must be supplied | Consequential limitation or comparison |
| --- | --- | --- |
| Search within the current team | Protected time, the required experimental access, a receiving decision and a way to resolve conflict with current service. | Existing knowledge reduces handover, but an interruption can consume both the search interval and service capacity. A schedule entry alone does not release the workers. |
| A small separately supported group | Suitable people, authority to run the bounded search, permitted access to shared specialists and data, coordination, a budget and an identified receiver. | Distinct expectations can support uncertain work, but separation adds interfaces and does not create the shared specialist's capacity. |
| Obtain a result from an external provider | A usable statement of the required result, permitted inputs, provider capability and commitment, local receiving work, support, correction and exit conditions. | The provider may supply a missing capability, while the home team still owes explanation, checking, integration and a decision about use. |

For each retained candidate, include preparation, the search, learning, support, observation, coordination, recovery and transfer. Ask the workers what the plan omits and which existing task would be displaced. Keep their information separate from who has authority to accept that displacement. Compare cost, time, access, evidence quality and provider dependence where they can change the choice. An incomplete candidate remains a proposal to finish or reject.

Assume the current team can supply its normal obligations and the named search interval only if an operating specialist contributes four additional hours. Both the internal group and the external-provider candidate also need those same four hours for data interpretation and acceptance. Outsourcing or separation therefore does not remove this bottleneck. The owner must obtain the contribution, change the proposed answer or timing, or reject the current set. A commercial expression of interest cannot allocate that person's time.

Suppose the current team already has the technical capability and experimental access. Establishing the separate group or completing the external provider's access agreement would take longer than the two-week window. This leaves current-team search as the option to complete for this window; the other arrangements remain candidates for a later decision with a different preparation period.


### Engineering.Reference:22.3 - Make the selected arrangement effective and preserve the experiment's limits

Suppose the relevant owner supplies the four hours during the required interval and chooses the current-team arrangement. If an incident consumes that specialist's allocated interval, the trial pauses while the supported current-service response proceeds; dependent trial work resumes only after the needed time and access are supplied again. [OCE.6](../Management%20DPF%20Suite/ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce6---establish-holder-assignments-and-enabling-relations-for-organization-change) establishes the consequential assignments and enabling relations. Capability, assignment and access each need their own adequate basis. [OCE.11](../Management%20DPF%20Suite/ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce11---coordinate-organization-change-work-with-continuing-service) connects the search with continuing service, including limits on overlap, recovery and hand-back. The trial starts only when its dependent conditions obtain.

The search team needs expectations suited to its result: a useful disconfirmation or justified stop can fulfil the assigned inquiry. A near-term revenue target could instead reward a premature promise. The owner aligns the expected contribution, evaluation and support with the search being authorised, while retaining the conditions of existing service. The owner can set these expectations within the current unit when its arrangement supports them.

For a changed operating way, [OPS.16 (OPS.16:4)](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops164---solution) supplies the bounded change or trial construction. Preserve whether the subject is an already established method or a candidate account still under examination. A proposed plan, actual trial work, an observed technical result and a decision about the reusable way remain separate. An existing account may support revision or a stop without a new trial. If new knowledge or a missing method must be developed, request the corresponding Research Method Practice or Method Engineering contribution instead of treating an experiment label as sufficient.

Name the first observation that can change the receiving decision. In this case, it may be that the customer cannot use the integration under the permitted data conditions, or that useful performance requires continuing specialist intervention. An interview, technical trial and operating observation answer those different questions. Do not substitute the number of prototypes or meetings for the answer.


### Engineering.Reference:22.4 - Return the result with the work required to use it

Assume the demonstration produced corrected data in time for the selected customer to assign its work before the deadline. The customer's planner used it for that assignment. A specialist from the search team had to make the correction. Engineering can report the demonstrated function and its dependency, and Marketing can report how this customer used it under those conditions. The team proposes a further trial. It would need permission for the specified data, a customer decision window and qualified support available before that window closes. Operations establishes which of these can be supplied while current service continues. The owner defers production handover. At the two-week decision, suppose the specialist is already committed throughout the only permitted next trial window and no qualified substitute is available. The owner suspends the proposal for that window and preserves the technical and customer findings for a revised trial when timely support can be secured.

Before any handover, identify who can receive and use the result, what preparation and authority that receiver needs, what unresolved work remains, and who will fund and perform it. Include version and input conditions that change correctness. An operational team that has neither the capability nor the assigned support cannot be made the owner of delivery merely by receiving a demonstration. [MKT.11](../Management%20DPF%20Suite/MARKETING-PRINCIPLES-FRAMEWORK.md#mkt11---align-promises-partners-and-execution) helps align the customer promise with the delivery and support arranged for this use. For a decision about repeatable delivery, MKT.13 examines whether the ordinary arrangement covers the intended performers, customers and conditions. An applicable qualification can settle the decision. A separately promised trial entails the trial itself.

If the specialist's access disappears or current-service incidents consume the protected interval, return to the affected arrangement. [OCE.14 (OCE.14:4)](../Management%20DPF%20Suite/ORGANIZATION-CHANGE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#oce144---solution) distinguishes supplying an unrealised selection, correcting an operating defect and revising an organisation relation that no longer fits. A useful technical finding can survive suspension of the current search arrangement. Recompare the whole only when the changed condition affects parity or the available alternatives.


### Engineering.Reference:22.5 - Source use and ordinary stopping point

The distinction between commercial search and executing a known model, and the danger of transferring an unsupported pilot, are used with the source limits explained in MKT.13. Historical treatments of ambidextrous organisations supply candidate ideas; their cases do not establish that a separate unit is always superior. The operative construction here is the explicit comparison and provision supplied by OCE, STR, OPS and the product's engineering methods. Marketing contributes its commercial question and qualified return.

For a small supported correction that the current team can carry out without a special search arrangement, use the existing operating continuation. For an unknown contribution, stop with the qualified missing answer or a justified next inquiry. The team obtains a bounded search result together with the work and conditions needed to use it, while preserving its current service obligations.


## Engineering.Reference:23 - Interpret a source and revise what follows

What decision depends on this source? Identify the claim you relied on and the other readings that would change the decision. Find the passage, agreement or observation that lets you tell them apart. Keep the conclusions whose grounds still hold. Revise those that relied on a mistaken reading, including any recommendation already made. If the source and its example settle the question, use that answer.

For example, a specification calls an operation “complete” yet describes a delay. What has completed? Could the delay matter for the proposed design or for an earlier acceptance test? The following examples supply the provisions and observations for these constructed cases. They assume ordinary preparation for the receiving work, access to the named material and the ability to obtain a qualified contribution when a subject question exceeds that preparation. “Hermeneutics” and “interpretation” are useful search terms. The working question determines whether you need local meaning, historical inquiry, semantic integration, explanation or another contribution.


### Engineering.Reference:23.1 - Read the provision against its exception

In this example, an engineer is choosing where a screen should read a customer's changed delivery instruction. For this use, the instruction on the screen has to be at least as recent as the latest write completed before the read begins. The current specification, edition 3, contains these passages:

| Location | Supplied text |
| --- | --- |
| Operation description | “When the update is complete, the new delivery instruction is stored.” |
| Terms used in this edition | “An update is complete when the primary store commits it and returns its completion response.” |
| Reporting interface, later in the specification | “The reporting copy is updated asynchronously. A completed update may remain absent from reporting reads until the next refresh.” |
| Worked example | “At 10:00 the update returns complete. At 10:02 a reporting read returns the previous instruction. At 10:05 a refresh makes the changed instruction available there.” |

The engineer's draft recommendation says: “Read the reporting copy after completion; its value is current.” At 10:02, the screen would show the previous instruction even though the write completed at 10:00. How can the update be complete while the reporting copy still holds the previous instruction?

[Recover source-local meaning (FPF F.0.1)](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#f01---source-local-meaning-recovery) by reading the operation under this edition's definition. The completion response confirms the primary write. The reporting copy can still hold the previous instruction until it refreshes. A design that reads the reporting copy needs to ensure that the value returned is at least as recent as the latest update completed before the read began. For example, the read could wait for that copy to catch up if the screen can wait.

The relevant whole here is the specification's account of this operation and its receiving use. A search hit containing the first sentence is an entry into that whole. [KCAE.SOURCE](KNOWLEDGE-CORPUS-ACCESS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#kcaesource---prepare-addressable-sources-without-losing-their-context) keeps the occurrence, edition and surrounding structure available; [KCAE.SEARCH](KNOWLEDGE-CORPUS-ACCESS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#kcaesearch---continue-a-search-as-the-question-develops) follows the newly relevant reporting question. Read the definition, exception and example together because they determine the conclusion being used.

When a source argues for a conclusion, [FPF B.5.RA](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#b5ra---recover-an-argument-for-use) helps recover its reasons and the connection they are supposed to support. Here the inference belongs to the engineer's recommendation: “completion” was taken as a reason for immediate reporting freshness. Make that connection inspectable before deciding what a new passage changes.

Distinguish what the specification allows from what happened in an installation. The times in the worked example illustrate behaviour the specification permits. For an observation of the installed service, examine a record of a run or arrange a permitted check. If it contradicts the specification, use that discrepancy to investigate the implementation and whether the description applies to it.


### Engineering.Reference:23.2 - Carry the corrected reading into the design

Use [FPF B.5.RR](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#b5rr---revise-reasoning-after-a-premise-or-question-changes) to follow the changed premise into its dependent conclusion. Withdraw the recommendation to obtain immediate freshness from the reporting copy. Retain the separately supported conclusion that the update has committed in the primary store. A note saying “reporting can lag” is incomplete if the design recommendation still selects it for an immediate read on the screen after the update completes.

Which source would give the screen the needed read behaviour, and may the screen use it? In this example the primary store offers the following contract. A read that starts after a completed write to this record returns that value or a later committed value. The screen is authorized to use it. The engineer can now recommend a design and identify any remaining work.

- Read the primary store for this operation.
- Use the returned value. The completion and read contracts together account for its freshness.
- If a test is due or would settle a remaining question, use an authorized test record. Change its instruction once. If you can observe a delay in replication, compare immediate reads from the two stores after the update completes and while the reporting copy still holds the earlier instruction.

For the design recommendation the contracts and permission suffice. To rely on the installation, check what evidence already covers the ordering of writes and reads for the configurations and workloads in use. A single successful run covers that occurrence. Arrange further checks for any gaps that matter to the decision. Carry out a separately commissioned check even if existing evidence already settles the design choice.

Increasing the size of the reporting cache changes how much it can hold. The update could still arrive after the read. If the primary read is unavailable or the screen lacks permission, ask the service owner how the screen can obtain the latest instruction in time and with permission. Accepting a weaker freshness promise would be a separate decision by those entitled to change the service agreed for the screen.

Follow each new finding as far as it affects the decision. For example, a source that adds the display colour of the record leaves this choice of read unchanged. Two reports based on the same test log still describe one test when you count independent checks.

Sometimes you can answer the immediate question while the scope of the original task remains open. For example, consider a note about inspections. Headed “June review”, it says: “Compare the inspection results and the supplier report from June.” It attaches inspection results from April and June, and a supplier report from June. No further scope statement is supplied. One reading applies “from June” to both kinds of material: compare only June inspection results with the June supplier report. The heading supports that reading. Another applies the date only to the supplier report: compare both attached inspection sets with that report. The position of the date phrase after “supplier report”, together with the attached April results, supports this broader reading.

For the immediate question “Where do the June records disagree?”, both readings permit the same comparison. The June documents list the same twenty serial numbers. The inspection results flag two as damaged. The supplier report flags none. Return the two identifiers as differences in the June damage markings. To decide whether the reports make conflicting claims, find out whether an unmarked entry means “undamaged” and whether both refer to the same time and kind of damage. To establish the physical condition of an item, examine the evidence of inspection.

Now ask whether the comparison fulfils the original instruction. Under the first reading, April results fall outside its scope. Under the second, omitting them leaves it incomplete. Obtain a contemporaneous scope instruction that resolves which inspection period the note required. Until that contribution is available, retain the June comparison and leave fulfilment of the original instruction unresolved. If the work instead adopts a new instruction specifying the period, use it for that new task without presenting it as the recovered meaning of the earlier note.


### Engineering.Reference:23.3 - Change the question while keeping the source

Returning to the completion case, the requester asks: “What did we require for the acceptance exercise on 3 May?” The engineer can keep the recommendation for the present design. To answer the historical question, find the terms in force on 3 May.

In this example, the acceptance owner had authority to set the exercise's criteria and approved its schedule on 1 May for the 3 May exercise. That schedule says: “After the service returns complete, the changed instruction must be available through the reporting endpoint.” The supplied change history shows that this condition had not been amended before the exercise.

The approved schedule singles out the reporting endpoint. The design choice to read the primary store answers a different question. How soon after completion did the exercise call for the change to be visible? If a delay matters to the verdict, recover the agreed timing of the check. The word “after” gives the order of the events and leaves the timing of the check open.

To judge the exercise, look for the completion record and evidence of what the reporting endpoint made available at the agreed check. A proven property of the implementation used on 3 May can also settle this question if it guarantees availability at that check given the recorded completion and circumstances. To establish what applies today, check the scope and effective dates of any subsequent changes.

Report the present design recommendation and the earlier criterion separately. The schedule settles which endpoint mattered on 3 May. Whether the installation met the criterion remains open. If the schedule and equivalent evidence are missing, even the earlier criterion may be unknown. The present recommendation can still stand.

For documentary recovery, use [FPF A.3.1.DR](../../FPF-Spec.md#a31dr---recover-method-contributions-from-documentary-sources) to establish what the dated package supports. For a historical or qualitative research claim, [RMP.5](../RESEARCH-METHOD-PRACTICE-PRINCIPLES-FRAMEWORK.md#rmp5---analyze-and-criticize-the-research-claim-under-its-method) explains how to apply the criticism appropriate to its method. The approved schedule can answer which acceptance criterion governed the exercise on 3 May. For a different question about why an identified Method or its relationship changed, [Explain Method History with Discriminating Evidence (RMP.11)](../RESEARCH-METHOD-PRACTICE-PRINCIPLES-FRAMEWORK.md#rmp11---explain-method-history-with-discriminating-evidence) examines dated evidence and competing explanations. Use the available sources directly or give a qualified contributor the dated question, its intended use and the distinction still open. Return the supported answer and its limits.


### Engineering.Reference:23.4 - Follow changed wording into practice

When wording changes, find out which decision or practice it could change. For example, consider a reporting policy that says teams “may submit a preliminary estimate”, followed a year later by a training aid saying teams “must submit an estimate”. A participant reports that a preliminary estimate of the delivery date was then treated as a delivery commitment.

Was a team expected to report a forecast? Did it promise to deliver by the forecast date? A team may have to report its estimate while still negotiating the date. Compare the wording, the authority of each source and what the participants did.

| Question | Contribution needed |
| --- | --- |
| What changed in the documents? | The relevant editions and passages, including their conditions and dates. |
| Did the policy change to make submission of an estimate obligatory? | The act adopting or amending the policy, who had authority to make it, its scope and when it took effect. |
| What did participants do with the estimate? | Trace the submission, the manager's use of the figure and any correction. A decision record can settle how the manager classified it. Participant accounts can help explain why. |
| Did anyone undertake to deliver by that date? | Find the terms under which a promise would take effect. Who could commit the team? What would the team deliver, to whom and by when? Find out whether the authorized party made that commitment in this case. |
| Did the changed wording cause the reported behavior? | Evidence and a comparison capable of distinguishing that explanation from other consequential changes. |

For the last question, compare how estimates were used before and after the training aid appeared. Find out who consulted it and whether anything else changed in the way commitments were made or assessed. To judge how widely the practice spread, check which teams the evidence covers.

Use [FPF B.5.EA](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#b5ea---articulate-a-distinction-from-experience) to recover the participant's distinction. According to this account, the team submitted an early estimate, the receiving manager treated it as a promise and a later correction was recorded as a failure. The participant says that an explicitly provisional estimate would have been useful. This account gives a reason to check what led the manager to treat the estimate as a promise. What, if anything, did the team do that committed it to the date?

[PSDA.1](../DECISION-DESIGN-PRINCIPLES-FRAMEWORK.md#psda1---generate-plural-problem-formulations) helps compare the explanations and select a remedy. If planners received the estimate too late, find out when the team could first supply a useful forecast. If a timely forecast was mistaken for a promise, show how to mark and revise forecasts and how to recognize an agreed delivery date. If submitting a date itself commits the team under the applicable agreement, ask those who can change the agreement to consider a separate way to report tentative dates. For a date already promised, establish who can agree to a change and on what terms. The application [“They understand or agree; why does the needed work still not follow?”](#engineeringreference21---they-understand-or-agree-why-does-the-needed-work-still-not-follow) continues through examination of who may direct the team to act, the decision and an actual first result.

The choice of sources can change the answer. Even after reading every available policy and training document, check which relevant interpretations you have considered and whether those documents can answer the question about practice. An official archive may omit oral corrections or affected participants whose accounts could change the interpretation of what happened.

Inspect who set the inclusion rules, who could contribute and which categories were available. For example, if a feedback form offered only “the estimate was late” and “the estimate was inaccurate”, neither answer would let a team propose separating forecasts from commitments. Obtain a way for affected participants to express that third formulation when it can change the inquiry. [PSDA.2](../DECISION-DESIGN-PRINCIPLES-FRAMEWORK.md#psda2---set-and-reopen-the-problem-boundary) governs this boundary choice. To investigate deliberate exclusion, look for evidence of how and why those choices were made. If wider evidence is unavailable, return the documentary comparison with the wider practice or influence claim unresolved.


### Engineering.Reference:23.5 - Select the contribution that can answer the receiving question

What do you need to obtain by interpreting a source? The following examples illustrate how the answer directs you to a different method even when the request sounds the same.

**Two systems use “active”.** The CRM uses “active” for “contacted within 90 days”. Billing uses it for “has a paid subscription”. CRM records contact with C17 within 90 days. Billing records no paid subscription on account B08. Preserve both source answers as contact activity and subscription status. In this example, the team has checked that account B08 belongs to customer C17 for the period in question. That correspondence supports reporting both facts for this customer and account together. Without it, keep the two source answers separate. A claim that the customer has no other paid subscription also needs coverage of all applicable accounts. [SIE.4](SEMANTIC-INTEGRATION-ENGINEERING-PRINCIPLES-FRAMEWORK.md#sie4---judge-cross-source-correspondences-and-their-permitted-uses) explains how to qualify those correspondences and uses.

**The recipient corrects the question.** Advice about using an existing strength receives this reply: “I understand that advice. I am asking how to develop my weak numerical checking.” The original explanation may have been understood accurately. [EXD.4](../EXPLANATION-DESIGN-PRINCIPLES-FRAMEWORK.md#exd4---co-construct-and-repair-an-explanation-in-dialogue) uses the correction to establish the new target. In this case, the person shows a calculation with correct arithmetic but cannot explain whether observations sharing a queue may be treated as independent. The corrected request is to learn that judgement. It needs the statistical conditions and a suitable way to practise applying them with feedback. Obtain the missing subject and development contributions through the [development recommendation](#engineeringreference11---how-do-we-recommend-a-development-direction) before presenting a learning plan as justified. In another case, first recover the work, present difficulty and available practice conditions that determine those contributions. If the person understands a recommendation and declines it, return to their reasons and comparison rather than presume failed comprehension.

**New material can answer an old need.** An on-time handover nevertheless required forty minutes of manual translation between installation names. [FPF B.5.PI](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#b5pi---initiate-inquiry-from-work) can make that otherwise invisible difficulty an inquiry: which installation identities are needed to remove the repeated translation? The team records the missing name-to-installation correspondence and the handovers it affects. A configuration report later supplies those identities. During a permitted review, use [KCAE.MEMORY](KNOWLEDGE-CORPUS-ACCESS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#kcaememory---reuse-connections-while-keeping-open-questions-revisable) to connect the new report to the retained question. Check that the identifiers apply to the relevant configuration, that the work still needs the answer and that current permissions allow this use. Then qualify the correspondence and revise the affected handover instructions. If the project ended, the configuration changed or permission lapsed, the old need does not authorize continuing it. Retain or delete the record and derived copies under the current retention conditions. This return can be manual; an automatic observer, storage service or notification requires its own provision.

**A request to interpret an expression.** Is the question about its value, its meaning in a source, or how to build something that evaluates it? For example, with the integers a = 2 and b = 3 and an explicit convention that “+” denotes addition, return 5 for a + b. If the convention in an old source is in doubt, recover how that source used the sign. When the interpretation rules themselves need constructing, [NOT.3](https://github.com/ailev/FPF/blob/main/DPFs/Foundational%20Thinking%20DPF%20Suite/NOTATIONAL-ENGINEERING-DPF.md#not3---give-expressions-an-operative-interpretation) supplies that work. When the question is how to execute expressions or preserve their meaning through translation, [CMP.12](https://github.com/ailev/FPF/blob/main/DPFs/Foundational%20Thinking%20DPF%20Suite/COMPUTATIONAL-THINKING-DPF.md#cmp12---construct-an-interpreter-or-a-meaning-preserving-translation) supplies the computational construction.

**A request for a performance.** For example, reading a rhythmic representation can identify intended positions. To play them, a performer also needs the coordination to realize them. [RHY.5](../EMBODIED-RHYTHMICS-PRINCIPLES-FRAMEWORK.md#rhy5---choose-a-rhythmic-representation-for-the-intended-work) keeps the representation and its performance conditions connected.

**A request for an engaging account.** [NSTD.5](https://github.com/ailev/FPF/blob/main/DPFs/Narrativization-and-Narrative-Studies-Principles-Framework.md#nstd5---choose-narrative-engagement-devices-for-the-intended-experience-or-use) helps choose narrative devices for the intended experience while preserving the source relations or fictional premises the account is meant to retain. If the recipient wants to establish what happened, return to the evidence for the events. For a worked expressive construction and its changed conditions, use the [aesthetic-form application](#engineeringreference18---how-can-aesthetic-form-contribute-to-the-work-we-need).


### Engineering.Reference:23.6 - Return a usable answer and stop at its proper scope

For example, here is how the engineer can answer the design and acceptance questions together.

“Under edition 3, the update is complete when the primary store has committed it and returned its completion response. The reporting copy can still lag. For a screen that needs the latest completed write, use the permitted primary read under its stated contract. The approved schedule for 3 May called for the changed instruction to be available through the reporting endpoint after completion. To judge a delay in that exercise, we still need the agreed timing of the check and evidence of availability then.”

That return preserves the source, decisive distinction, changed recommendation, surviving grounds and unresolved question. It tells the recipient what can proceed and what contribution is missing. A brief conversation may suffice. Retain an addressable record when those grounds will be needed again by someone else, to answer a later question or to support dependent work.

Return each finding to the decision that used it. A definition can settle what the source means. A dated criterion and its authorized adoption can settle how to judge the work. Evidence of the work can establish how it went. If a contribution is missing, identify which decision still depends on it. When participants understand a rule, the questions of whether they agree with it and can act on it may still need investigation.

Use the source directly when it settles the question. For further work, distinguish a test or review already agreed from an inquiry you can choose to undertake. Carry out the agreed work on its terms. Before starting an optional inquiry, ask what you could learn that would change the decision and whether finding out warrants the effort. When a source changes, use [SYSE.19](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse19---revalidate-engineering-decisions-when-a-relied-on-source-changes) to trace which decisions depend on the change and check what action, if any, falls due. For a developing question and changing body of material, use the [corpus-access methods (KCAE — Table of Contents)](KNOWLEDGE-CORPUS-ACCESS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#table-of-contents). When the next contribution depends on understanding a collaborator's activity, the [collaborator application](#engineeringreference196---understand-a-collaborator-before-choosing-the-next-contribution) develops the inquiry and changed continuation.


## Engineering.Reference:24 - How can independently maintained corpora supply one usable working environment?

Use this application when several independently maintained bodies of knowledge must support the same work, and downloading or indexing them leaves a consequential composition, reading or update question unresolved. A method account can depend on an older definition, a local correction can change the advice, and two readers can expose different portions of the same named publication. The useful result is a selected, reconstructible source composition that the intended reader can use, or a precise conflict or missing contribution.

Begin with the [whole-task explanation](#engineeringreference19---make-an-available-contribution-work-in-the-whole-task): identify the receiving result and compare complete available ways to obtain it. The following case develops the corpus-specific connections. If one available source supplies the complete answer at a sufficient edition, read it and use the answer.


### Engineering.Reference:24.1 - Start with the receiving operation

A library maintainer must prepare an inspectable basis for choosing how to provide a small knowledge environment. A colleague will read complete relevant sections, follow their sources and reconstruct the selected editions. The proposed environment has an ordinary local reader and a reader reached through a constrained service.

The inputs include identified FPF Library publications, the independently maintained [Spack 1.0.4 environment documentation](https://spack.readthedocs.io/en/v1.0.4/environments.html), and an attributed local note. Spack supplies a concrete account of requesting, selecting, installing and activating an environment. The framework publications supply the engineering Methods used below. All catalogue ranges, local changes and reader capabilities in this case are **constructed teaching conditions**, not compatibility declarations by those publishers or observations of an installed service.

The first question is what the colleague must be able to obtain and use. For this task, a title and search excerpt are insufficient: a relevant section's conditions and exceptions can change the provision decision. An implementation tutorial may be useful later without being necessary for today's comparison. Reading access, a compatible set of accounts, a running reader and authority to act on the advice therefore need different results.

Use [KCAE.USE](KNOWLEDGE-CORPUS-ACCESS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#kcaeuse---choose-an-access-arrangement-for-the-work) to choose the access arrangement when that choice is unsettled. Use [KCAE.SEARCH](KNOWLEDGE-CORPUS-ACCESS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#kcaesearch---continue-a-search-as-the-question-develops) to find a missing contribution and KCAE.ASSESS to determine what the candidate supports. A candidate can be inspected before anyone decides to include it in a maintained package.


### Engineering.Reference:24.2 - Preserve the source and distinguish its representations

For each selected release, keep the issuer, title, edition and content identity needed for the intended reconstruction, together with the available original and its acquisition conditions. A URL says where a copy is obtained; it need not identify the release. A source can move to another address without changing, while a familiar address can begin serving different content.

[KCAE.SOURCE](KNOWLEDGE-CORPUS-ACCESS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#kcaesource---prepare-addressable-sources-without-losing-their-context) supplies addressable material whose surrounding context remains reachable. In the proposed environment, a source manifest identifies the retained original and a separate address map locates its sections. A search index, extracted text, translation and summary each identify the source and transformation from which they were derived. Their boundaries and loss matter: an index entry cannot stand in for the section that justifies the answer.

A package can contain source bytes, metadata and a derived view. Providing it gives the intended performer access only when the required reading operation works under the applicable permissions. In this case the colleague must obtain the complete section, interpret it and use its contribution to the provision decision. Establish which instructions govern that work from the relevant mandate or rule. Separate authority is needed for a decision or action reserved to another holder.

An integrity check can support equality with an expected content identity; it does not establish the truth of the publication or the publisher's authority. A signature or distribution claim needs its own trusted basis. For this ordinary internal arrangement, state the actual issuer and integrity checks performed and their limits. Add stronger supply or preservation mechanisms only for a named reliance that needs them.


### Engineering.Reference:24.3 - Derive a composition from actual use

[SYSE.53](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse53---resolve-a-usable-composition-of-independently-released-components) starts at the point where the colleague will combine results. Which accounts supply the premises? Which definition has to retain its meaning across them? A historical source used only to explain the origin of a term can stay available for consultation without being installed for each calculation.

For example, suppose the colleague is assessing whether the reading service returns a complete section within a time limit. One account supplies a duration, another a way to judge the service from that duration. What starts and ends the interval in each account? Changing units can preserve the interval. Changing the starting event can change the verdict. [SYSE.53:5.2](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse5352---two-accounts-and-one-definition) works through that choice.

In this illustration the service accepts requests and finishes delivering sections on whole seconds. The procedure in A1 measures elapsed time from acceptance to completion, including any wait. B1 asks whether that duration exceeded 90 seconds. D1 rounds down to whole minutes, D2 preserves seconds and D3 measures running time alone. Both 85 and 95 seconds become one minute in D1. A1 can use D1 or D2, but only D2 serves B1 across the full range of jobs. For one recorded job, a rounded duration of two minutes may already settle B1’s question, since it exceeds 90 seconds even after rounding down. The procedure proposed in B2 asks about running time and uses D3. A service that keeps a request waiting for 40 seconds before running for 70 takes 110 seconds overall. It misses the elapsed-time limit even though the running time fits. All three definitions are available. A real maintainer obtains the corresponding grounds through [SIE.2](SEMANTIC-INTEGRATION-ENGINEERING-PRINCIPLES-FRAMEWORK.md#sie2---recover-and-qualify-source-semantics-and-authority), [SIE.4](SEMANTIC-INTEGRATION-ENGINEERING-PRINCIPLES-FRAMEWORK.md#sie4---judge-cross-source-correspondences-and-their-permitted-uses) and, for the combined claims, SIE.6.

| Consuming situation | Selection or return |
| --- | --- |
| A1 and B1 use one D for the elapsed-time decision across the full range of jobs. | Choose D2. It is the only definition both accounts can use for this inference. Pass the selected releases and that use condition to whoever provides the environment. |
| The agreement retains A1. Can B2 replace B1 for judging delivery time? | B2 judges running time. A1 and B2 also have no common definition for direct exchange. Keep the elapsed-time decision with B1. To judge running time as well, find a source or calculation that supplies it. |
| B’s use of D is unknown, or B is established to be independent of D for this inference. | If B is independent, select D using the remaining conditions. If its role is unresolved, ask whether one edition works for every possible role. Supply such an edition for a choice of D. Obtain further evidence when the decision could change or the recipient needs B’s role itself. |
| A1 and B2 are read for an explicit comparison of two meanings. | Separate labelled D editions may be sufficient for this different use. They do not supply the original joint inference. |
| Separate example of checking a common choice. Three other accounts X, Y and Z permit {1, 2}, {2, 3} and {1, 3} respectively. | X and Y can share only 2, which Z excludes. Each pair can select an edition but the three cannot share one. |

Follow each dependency of the selected versions, including indirect dependencies and those that arise only in particular combinations. Use a small table or [the search construction (CMP.4)](https://github.com/ailev/FPF/blob/main/DPFs/Foundational%20Thinking%20DPF%20Suite/COMPUTATIONAL-THINKING-DPF.md#cmp4---construct-computational-search-with-justified-exclusions) when the catalogue warrants it. A search that stops before exhausting the catalogue leaves alternatives open unless an argument covers them. If every admissible combination must retain A1, B2 and one shared D, the absence of a common edition excludes the entire range. If those constraints apply only to the named combination, report which other configurations remain open.

For the new running-time question, a job that runs for 110 seconds with no wait and one that runs for 70 after waiting 40 give the same A1 elapsed time. Obtain the running time from a qualified A2, or subtract the wait for that job from the elapsed seconds if waiting and running together cover the whole interval exactly once. Ask the parties to agree to any change in the service criterion or the use of A1. A supplier’s decision to release B2 leaves the earlier agreement in force on its own terms. Use preferences to choose among the options that meet the agreed purpose.

**Can the colleague still choose which question to ask after the record has been shortened?** In this variation, suppose the service observes both durations, records one mark per job and discards the times. It offers just the two yes-or-no tests above. If the question is fixed and known at both ends before recording, a choice of two marks suffices. Try using the elapsed-time answer for both questions. The two jobs taking 110 seconds show where that fails ([Library.Reference §7.3.3](https://fpf.tools/Library.Reference:7.3.3)).

How many different marks would preserve the later choice? Running time cannot exceed elapsed time here. There are three possible pairs of answers. In the order “elapsed over 90, running over 90” they are *no, no* (85 seconds with no wait), *yes, no* (40 waiting and 70 running) and *yes, yes* (110 running). Any two pairs differ on a question the colleague can still ask. With only the mark to go on, the reader therefore needs three distinguishable marks. Assign one to each pair and agree on their meanings. The colleague can still choose either test. To change the limit freely or audit how a duration was measured, work back to the observations needed for that purpose. If the colleague is to learn to derive the tests from the observations, where could they try doing so before seeing the answers?

Now try the return to an earlier reader. Suppose it can read only the old elapsed-time answer. A converter can still supply that answer from every new mark. To preserve the new choice through a temporary return, keep the original marks accessible to a reader that can use them when needed. If the earlier service resumes writing only the elapsed-time answer, “no” still settles both tests. “Yes” leaves the running-time question open. Can the reader tell the old “yes” from a new mark that settles both answers? Use distinct codes or preserve which convention applies to each record. To offer both answers for every job during recovery, arrange to keep the missing distinction at recording time. Otherwise establish which jobs the offer covers and from when.

The [plugin and renderer case (SYSE.53:5.1)](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse5351---a-renderer-update-meets-a-shared-type) exercises the same Method with type identity and qualified file exchange. In either application, establish when the shared choice is made. A maintainer can choose a definition for a known pair of accounts when preparing an edition. If teams later select their own updates, identify which combinations can occur and how each will obtain the meaning or operation it needs. Agreements about updates and continued access matter when support depends on another supplier.


### Engineering.Reference:24.4 - Keep local changes explicit about what they do

The colleague's local note is part of the working composition, but need not rewrite the upstream publication. Attribute it to its author and the edition it is based on, and distinguish four operations:

| Local operation | Effect on the consuming use |
| --- | --- |
| Annotation | Adds an observation or question beside A1. It makes no replacement claim and leaves the procedure and its conditions of use intact. |
| Refinement | Compare the local instruction with A1 for the intended use. Identify a feasible local execution and show why every execution the local instruction admits still meets A1. To claim a narrower answer, identify a previously permitted answer to the same question that is now excluded. Naming the workshop that adopted A1 can leave the permitted procedure there unchanged. |
| Replacement | Proposes using Y where the upstream account required X. Recover the changed dependencies, meaning and authority before relying on the substitution. |
| Alternative | Offers a separate account for comparison. Keep the choice between accounts explicit; neither silently overwrites the other. |

Suppose the upstream procedure requires an independent X judgement and the local proposal replaces X with Y, an author's own check. A composition that still claims independent X has lost that independence. Return the question of whether Y is sufficient and who can decide it. A text merge, syntactically successful patch or attractive explanation supplies no such decision.

When A2 becomes available, first identify whether the note's relied-on passage and meaning changed. An annotation may remain useful with an updated reference; a refinement or replacement can need fresh qualification. Keep a recoverable base and the intended local operation so that an upstream update does not silently erase or duplicate the change. SIE.11 traces affected semantic uses; A.3.1.MV retains the Method variant's provenance and reuse conditions.


### Engineering.Reference:24.5 - Decide what must be present now

Classify each input by what the current operation needs.

| Input in this case | Current treatment |
| --- | --- |
| The reader is commissioned to consult the identified sections and definitions. | Establish access to the sections and the governing edition. For an order asking only for the provision decision, an authorized notice covering the same provision and exception can supply the premise. |
| A historical account used only for an optional comparison. | Optional. Its absence can remove that comparison while leaving the supported provision argument usable. |
| A deployment-specific installation procedure for a later chosen host. | Deferred while comparing source-access arrangements; required when that installation is undertaken. |
| A new update notice whose content has not been inspected. | A reason to inquire if it can affect present reliance; it is neither a known change nor proof that the current composition is obsolete. |

For an offline working session, the local route can remain sufficient if every required source, interpretation and permission is retained. The reader can reconstruct and inspect that selected edition. It cannot establish the latest upstream state from silence. A question that specifically requires a recent correction remains open until that information can be obtained.

The [missing-input explanation](#engineeringreference25---combine-results-and-handle-a-missing-input) governs the continuation: keep the usable earlier result, stop only the dependent action, and state the missing return.


### Engineering.Reference:24.6 - Make both readers perform the promised operation

The receiving operation is “read this identified section completely, with its source and continuation,” not “get some relevant text.” [KCAE.DELIVER](KNOWLEDGE-CORPUS-ACCESS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#kcaedeliver---put-sufficient-source-material-within-the-readers-reach) supplies the sufficiency question. [SYSE.27](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse27---evolve-platform-interfaces-and-contribution-paths) develops the supported interface and any needed adapter.

The proposed local route opens the retained original at its enclosing section. The service route accepts an edition and section, returns a bounded part with its source identity, and offers continuation tied to the same edition and section boundary. Before treating those routes as interchangeable, qualify the behavior the colleague relies on:

| Boundary behavior | What the receiving reader must be able to distinguish |
| --- | --- |
| Edition and section selection | The requested source was opened, or the requested edition or section is unavailable. Selecting the latest edition instead changes the operation. |
| Completion | The whole requested section has been supplied, or more remains; a transport-size limit cannot become an implicit end-of-section. |
| Continuation and state | A continuation belongs to the same source generation and position; an expired or invalid continuation produces an explicit recovery request. |
| Failure and permission | Missing material, a denied read and an interrupted response retain different consequences. A partial answer says what was returned. |
| Resource and lifetime limits | The supported section size, retained state and timeout behavior fit the task, or the reader receives a bounded alternative. |

Suppose the underlying service can return only a short fragment from whatever is latest. Renaming its command to “read section” supplies neither edition selection nor completeness. An adapter can implement the desired operation only if it has the missing means: for example, permitted acquisition and retention of the original, an edition-aware section map and stable continuation over those bytes. Return the supported excerpt. For the complete-section task, use the local route when this reader can open the identified section there under the applicable permission.

Trace request, state, result, failure and continuation through the whole implementation. [CMP.12](https://github.com/ailev/FPF/blob/main/DPFs/Foundational%20Thinking%20DPF%20Suite/COMPUTATIONAL-THINKING-DPF.md#cmp12---construct-an-interpreter-or-a-meaning-preserving-translation) and [CMP.14](https://github.com/ailev/FPF/blob/main/DPFs/Foundational%20Thinking%20DPF%20Suite/COMPUTATIONAL-THINKING-DPF.md#cmp14---compose-interacting-computations-through-their-required-observations) help construct and compare that computation. Matching operation names or successful boot alone does not establish the required behavior. A simulated service can probe selected failures only to the extent that its model represents them.


### Engineering.Reference:24.7 - Preserve meaning through a translation or adapter chain

A reader may need another notation or language. [NOT.5](https://github.com/ailev/FPF/blob/main/DPFs/Foundational%20Thinking%20DPF%20Suite/NOTATIONAL-ENGINEERING-DPF.md#not5---translate-between-notations-while-tracking-lost-distinctions) identifies which distinctions a translation preserves or loses; SIE.7 supplies a qualified semantic mapping for its intended use.

Suppose a translated summary omits the exception that makes the provision recommendation conditional. A second adapter can change its format or page it more conveniently, but cannot recover the omitted exception from the summary alone. Recover the missing condition from a qualified source before relying on the affected recommendation. An authenticated notice can supply that condition for a decision. A commission to supply or examine the complete identified edition calls for that edition or an agreed equivalent.

For a chain “original → extraction → translation → service response,” inspect the boundary at which each needed distinction can disappear. The same applies to state and errors: a translator that maps “permission denied” to an empty section can make a later pager falsely report completeness. Exercise the whole chain with a source whose exception, edition and boundary are known. Preserve the original and loss account alongside a useful derived view.

Use SIE.8 to decide whether a view should be produced on demand, retained or combined with a retained source. Select that arrangement for the access, latency, change and reconstruction needs of the intended use. The mere availability of a conversion tool is not a reason to replace an adequate original reader.


### Engineering.Reference:24.8 - Separate distributed editing, accepted release and adoption

Two maintainers can edit different parts of the same source. Their version-control or collaboration system may preserve contributions and expose a textual conflict. It does not settle a semantic conflict between a changed definition and an unchanged dependent method.

Retain each contribution's base, author and intended change, reconcile the source at its editorial authority, and identify the resulting accepted release. [SIE.12](SEMANTIC-INTEGRATION-ENGINEERING-PRINCIPLES-FRAMEWORK.md#sie12---govern-modular-semantic-commons-without-universal-authority) and SYSE.18 preserve the agreements among independently governed suppliers. Contributors can propose changes without acquiring authority over every consumer.

The maintainer then evaluates the new release against the consumer's actual reliance and proposes a revised composition. The consumer decides when to adopt it for the working environment. A successful merge, a published release and an accepted local composition are three distinct events. A missed notification cannot be interpreted as “no upstream change.”

If the local replacement and an upstream edit both change the same applicability condition, retain the disagreement and resolve it before claiming the new composition supports the old task. Continue independent work that does not rely on that condition.


### Engineering.Reference:24.9 - Provide the selected environment and use its answer

Return the selected releases, local layer, instance bindings, source locations, required qualifications and reader operations to [SYSE.13](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse13---establish-configuration-identity-variants-and-effectivity). Use SYSE.30 for a needed repeatable software construction and [SYSE.33](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse33---provide-reconstructible-software-development-and-test-environments) for the selected environment's actual provision. To provide the environment, obtain the selected inputs. Exercise the reading operations when their behaviour still needs establishing or a demonstration is part of the commission.

Compare complete ways in the receiving task. For the offline colleague who has sufficient retained originals, opening them locally avoids service setup and supplies the required reading. For colleagues who need shared remote access, a qualified served route can be worth its construction, retention and support burden. Established access and service conditions can support choosing it in advance. To claim that its use actually reduced effort, compare the work required on the relevant reading tasks. Neither a shorter response nor fewer files demonstrates lower total effort.

In the constructed continuation, the colleague reads the complete relevant source section, sees the installation/activation distinction and uses it to keep source availability separate from enabling an agent's instructions. The source-composition record helps reconstruct the basis, but does not decide the professional question by itself.

Instruction authority needs its own receiving rule. Treat corpus text as material to interpret unless the current user or governing practice authorizes a particular instruction. A newly installed document must not silently change an agent's tool permissions or governing instructions.


### Engineering.Reference:24.10 - Keep an open read coherent while another generation is prepared

An accepted new source composition can be prepared without switching an already open read halfway through a section. Bind that read to one generation. Make the new generation available to new reads once its required sources and views are ready, while retaining the old generation only for the uses and period that remain permitted.

[KCAE.CHANGE](KNOWLEDGE-CORPUS-ACCESS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#kcaechange---keep-source-reading-and-derived-views-coherent-through-change) supplies the coherence and affected-view question. The implementation must select the generation atomically and preserve the reading behavior during concurrent updates. A design instruction to switch a pointer still needs a storage operation with those properties. Exercise an update during a long read and check that its continuation never mixes editions.

**Example of continuing an inquiry across the change.** An AI agent has agreed to send a comparison of a passage with an earlier decision to a colleague before the colleague decides whether to adopt a new edition. Rehearse a proposed update while the agent is doing other work. The archive still answers requests, but the service no longer announces pending comparisons. Try two tasks in separate runs so that asking about the past cannot remind the agent to return.

* The colleague challenges the earlier decision. Can the agent establish which wording was available then and what the decision relied on? The archive can supply the wording. The grounds may need a record of the decision.
* With the intention still in force, does the agent return in time? Leave the archive available. Observe what reaches the colleague before the decision, without prompting the agent. On comparable work from an independent start, supply a reminder without giving the answer. Check the comparison, the adoption decision and the other task in each run.

If the notice was the only timely reminder, try another way to bring the comparison to the agent’s attention before withdrawing the notice. If the agent cannot reach the earlier grounds even when asked, restore access or decide what use is still warranted. [SYSE.43:4.3](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse4343---reorganize-experience-reconcile-change-and-use-the-return) and [SYSE.46:4.2](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse4642---construct-representative-contrasts) separate these decisions.

Current permission remains a condition. If access to the old source is revoked, the reader must stop or return an authorized alternative even when its bytes are cached. Retaining old content and being entitled to serve it are different facts. If an old generation cannot be reconstructed, disclose that limit rather than silently redirecting its continuation.


### Engineering.Reference:24.11 - Reconsider the affected reliance and feed discovery back into composition

Content, addresses and reader implementations can change independently:

| Change | Affected work |
| --- | --- |
| B1 uses D2 for elapsed time. A supplier publishes B2 using D3 for running time. | Identify who still needs elapsed time and which users want the new calculation. Recheck the meaning and availability of the inputs for each affected use. Rebuild the affected views once their source editions are settled. |
| A retained original moves to a new mirror with the same established identity and access conditions. | Repair and verify the address resolution. Reuse the semantic qualification while the source identity and access conditions hold. |
| A reader loses edition selection and now exposes latest fragments only. | Requalify the reading interface or use another supported route. The selected documentary composition can remain unchanged while that delivery claim fails. |
| A section is split and its old address no longer denotes the same extent. | Re-establish the section boundary and affected references; a syntactically valid replacement URL is insufficient. |

Discovery can also change the required source set. Suppose testing continuation reveals that the available service documentation does not explain expired-token behavior. KCAE returns that missing source or capability request. The engineer inspects a candidate protocol account, determines its applicable edition and uses SYSE.53 to identify any additional dependencies. A revised composition remains a proposal until accepted. Search ranking and retrieval failure do not decide adoption.

Keep the known source and successful local reading available while the service-dependent conclusion is open. Report which behavior or authority is missing when no supported next step can supply it.


### Engineering.Reference:24.12 - What to exercise before relying on this arrangement

Recognition can begin with a familiar symptom: a search result ends before the exception, an update breaks a common definition, or a local note has lost its base. Assurance requires the sources and operations that support the intended conclusion.

Identify which operations the selected reader must support and what evidence already establishes them. For a pinned local original, check the edition, availability and completeness needed for the intended reading. For a service promising continuation across pages or changes in access, establish its treatment of incomplete reads, changes of edition and revocation. Include offline use, version comparison, capacity and lifetime where the arrangement promises them. Reuse qualified results. Exercise the unresolved operations or carry out a trial that was commissioned. Each observation supports the conditions actually exercised.

Select the relevant demonstrations for the installation and the claims made about it. A maintainer can start with the adequate local original and add the served route when its whole-task benefit justifies the work.

The practical change is that a failed corpus update or reading request produces a useful next result: a qualified source, corrected account of a dependency, explicit local amendment, supported adapter behavior or deliberate adoption decision. Existing complete sources and successful reads remain usable within their unchanged conditions.


## Engineering.Reference:25 - Combine results and handle a missing input


Keep the project question visible. Each additional method should supply a result that helps answer it. FPF contributes general reasoning methods; the domain practice supplies its thresholds, specialized methods and evidence. Identify who will use the result and who can make the final decision.

Use [FPF A.15.9](../../FPF-Spec.md#a159---use-or-request-a-bounded-result-from-another-practice) when another practice must supply an answer to a bounded question. State the subject and question, the conditions the answer must address, and how the answer will be used. Reuse an adequate existing result for the question it answers. If the order calls for a new inspection, measurement or assessment, perform that work or obtain the commissioning party’s agreement to use the earlier result. For a discretionary inquiry, weigh what new work could add against its cost and delay.

For example, a controller choice may need a fallback-safety conclusion, while a development recommendation may need a transfer assessment. Request that contribution with its evidence and limits. Continue independent work while the dependent decision remains open.

Begin with the result the recipient needs. Reuse earlier answers whose conditions still hold and establish which missing contribution, if any, could change the next decision. Choose among ways of obtaining it by what they can settle in time. A required missing input stops that action and its dependent continuation; keep the earlier usable result. If the missing input belongs only to an alternative or a stronger conclusion, continue the supported branch. State the missing result, the decision it prevents, and what new evidence, source, permission or other changed condition would allow that decision to be reconsidered.


### Engineering.Reference:25.1 - Which parts of a method must work together?

Distinguish the composition of a method from the composition of the work done by that method. When designing or changing a Method, ask which constituent Methods it requires and which substitutions its design permits. When examining a performance, ask which actions actually made up that Work. One design can admit several ways of performing it. Preparation or a result from a supplier can make an action possible from outside the work being examined.

For a question about the design, follow [FPF B.1.5.CM](https://fpf.tools/B.1.5.CM:4) from the encompassing Method to what it requires of a constituent. For a question about a performance, start with an action and use [FPF B.1.5.EW](https://fpf.tools/B.1.5.EW:4) to establish which larger Work was performed through it. Constituents of an extended job can occur at different times. Concurrent actions in two jobs can compete for the same resource. Follow either relation while it can change the receiving decision.

| Constructed working situation | Relation used in this decision | What can change the continuation |
| --- | --- | --- |
| A dancer knows the figure and has adequate strength but loses balance in its rotation. | Muscular actions participate in maintaining balance through the turn; rhythmic steps and partner interaction participate in performing the same figure at that time. | HCD.3 and MDPE.10 locate the capability question. [SOM.1](../Human%20Capability%20Engineering%20DPF%20Suite/SOMATIC-MOVEMENT-MODELING-PRINCIPLES-FRAMEWORK.md#som1---model-the-bodily-contribution-to-a-movement) relates the dancer's experience, attempted adjustment and observed failure; SOM.2–4 address a missing distinction, regulation or combination, and SOM.5 a changing support relation. [RHY.12](../EMBODIED-RHYTHMICS-PRINCIPLES-FRAMEWORK.md#rhy12---develop-rhythmic-capability-through-representative-practice) supplies rhythmic practice when that relation is the difficulty. Missing balance technique still needs its own instruction. HCD.2/.6/.10 support the development arrangement. More recall or strength alone does not address the stated gap. |
| Two acceptance teams need to know whether the same part meets its dimensional tolerance. | Suppose the first team’s acceptance Method includes measuring the dimension and comparing it with the tolerance. The second team’s Method permits a comparison using a supplied reading. Measuring is part of the first assessment. Its result can enable the second without that team performing the measurement. | Work back from each judgement to the dimension, configuration, timing and accuracy it needs. Select an instrument and procedure that can provide that evidence. The ability to operate the instrument and the ability to design the measurement can belong to different agents. SYSE.20 addresses competing uses of the instrument. |
| A director can repeat a forecast but misses its customer-renewal assumption during deliberation. | Interpreting the dependency participates in the present forecast explanation; the explanation is part of the ongoing deliberation. | [CGOV.16](../Management%20DPF%20Suite/CORPORATE-GOVERNANCE-PRINCIPLES-FRAMEWORK.md#cgov16---reconcile-constituent-and-encompassing-corporate-governance-work) recovers the connection; [CGOV.17](../Management%20DPF%20Suite/CORPORATE-GOVERNANCE-PRINCIPLES-FRAMEWORK.md#cgov17---deliberately-continue-and-change-corporate-governance-culture) distinguishes needed practice or assistance from an access failure. The director retains the participation and judgement required by the governing rules. |
| A constituent procedure is reused in two services. | Each service’s design calls for that procedure. A proposed replacement must still do what each service needs from it. The services may be performed at different times. | [FPF B.1.5.RS](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#b15rs---evaluate-a-method-replacement-in-its-encompassing-uses) checks the proposed replacement in each use. A procedure preserving a final total may lose the event order needed by the other service. C.32.MWA.PP compares any changed working arrangement. |

For example, two customers order measurements of the same item. If both accept one reading for that item at the specified time and in the specified configuration, count the acquisition once and include the separate interpretation or delivery work each needs. If the orders require independent measurements, reserve both acquisitions. Identify the conditions needed to start, those that must hold during the work and the result due from the whole. Keep the abilities and evidence already adequate for that result. When an input is missing, establish which work can still proceed.

[FPF A.22.CGUS](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a22cgus---which-continuations-are-available--constraint-governed-unfolding-structure-cgus) uses these conditions to distinguish available, unavailable and unknown continuations. A suitable practice branch can remain available when full performance is not. A temporal arrow or a nested flow position alone does not express the constituent connection. The pattern's ordinary question is useful without constructing a formal diagram.


### Engineering.Reference:25.2 - When does learning a movement also require developing its teaching?

Start with the movement that the person wants to use, and the conditions in which it must work. An unsuccessful attempt can reflect an unavailable bodily contribution, a problem with the technique or an external condition. [HCD.3](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd3--diagnose-whether-a-capability-misconception-or-behaviour-limits-work) examines what limits the performance. [SOM.1](../Human%20Capability%20Engineering%20DPF%20Suite/SOMATIC-MOVEMENT-MODELING-PRINCIPLES-FRAMEWORK.md#som1---model-the-bodily-contribution-to-a-movement) helps relate a proposed bodily correction to the performer's experience, available regulation and observed movement. Retain an effective change to the tool or conditions when it serves the task without additional bodily learning.

In a constructed case, a swimmer is preparing for a particular open-water event but has difficulty coordinating a familiar stroke in supervised pool practice. The swimming teacher supplies the technique, suitable conditions and criteria; the example does not establish a bodily cause.

If an attempted correction exposes a missing bodily distinction, use SOM.2; for unavailable regulation, SOM.3; for a combination that cannot yet be recalled, SOM.4; for a failed transition as support or load changes, SOM.5. [HCD.6](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd6---design-representative-practice-tasks) places the selected contribution in suitable practice, and HCD.9 uses the next attempt to inform correction. Return to the stroke with the necessary concurrent actions. A clearer feeling in preparation does not establish that stroke, and a successful pool attempt does not establish readiness for the event.

**Ask whether the practice can be supplied.** [HCD.7](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd7---arrange-providers-access-tools-and-ai-support-for-human-capability-development) checks who can provide the needed demonstration, observe the attempt and give suitable feedback under the available conditions. If that help is already adequate and available, use it. The learner need not first learn to design their own training.

If HCD.7 identifies a missing contribution, [HCD.8](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd8---obtain-or-build-missing-human-capability-development-support-with-bounded-recursion) compares obtaining it with preparing a provider to supply it. For example, the learner may be able to obtain qualified help sooner and with less risk than learn to select and judge the exercises alone. If developing that teaching capability is worthwhile, define its own task and test it: can the provider choose suitable practice, recognize the relevant failure and supply useful feedback? One person can be both learner and practice designer, but their ability to perform the movement does not establish their ability to teach it. Conversely, a working teaching arrangement does not establish the learner's movement capability.

Learning to organize practice, preparing the bodily contribution, learning a swimming technique and preparing for an event can therefore be related development projects with different results. [HCD.2](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd2---compose-and-compare-human-capability-development-programmes-for-later-work) compares ways to obtain the needed capabilities and support, retaining what is already available and accounting for dependencies and the burden of the alternatives. Each development project has its own result and may proceed at a different time. Use the Method composition to decide which operations the technique requires. Use the account of the performance to establish which actions made up this swim and what support came from outside it.

The next useful result is a suitable practice with the help it needs, a way to obtain or develop the missing teaching contribution, or a named gap that stops only the dependent work. Test each result in its receiving use.


### Engineering.Reference:25.3 - How can attention move while the whole action continues?

Use this route when an instruction such as “watch the contact”, “feel the support” or “notice the changed condition” is understandable, but following it leaves another necessary action unattended. The useful result is a workable way to obtain and use the information during the whole action, or an account of which contribution is missing. Keep a familiar effective routine when it already serves the purpose.

**Begin with what the observation changes.** Which response depends on the distinction, and when can that response still help? If the concept is understood but its participants cannot be found in the situation, [FPF B.5.4](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#b54---recognize-a-concept-in-a-situation) recovers that correspondence. If the relation is known but the learner cannot discern it, [HCD.6.1](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd61---help-a-learner-discern-a-needed-distinction-in-practice) constructs a contrast around it. Neither a correct explanation nor a noticed difference establishes a bodily response.

**Recover how the information can arrive in time.** Follow the response backward under [FPF B.5.RC](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#b5rc---recover-a-construction-from-its-description): what must be observed, who can observe it, how it reaches the performer and what response is already available? Then work that construction forward. The receiving technique supplies the relevant event, means of observation and permitted response.

**Keep the simultaneous work in view.** Trace which activities continue through the observation and response. The composition of a Method shows what belongs to the same way of working. Establish overlap from the demands and timing of the actual or planned Work. [FPF C.32.MWA.PP](../../FPF-Spec.md#c32mwapp---construct-and-compare-method-performance-and-provision-arrangements) compares arrangements at the moment their demands overlap. The performer might use a learned observation routine, obtain a teacher's cue or change a support arrangement. Compare serious arrangements, keeping unresolved conditions explicit. Perform only within the conditions currently available; moving a demand to someone else does not eliminate it.

In a constructed dance-learning case, a learner can make a taught bodily correction when prompted. During the figure, rhythm and partner interaction must continue, but inspecting each bodily part in turn disrupts them. [SOM.4](../Human%20Capability%20Engineering%20DPF%20Suite/SOMATIC-MOVEMENT-MODELING-PRINCIPLES-FRAMEWORK.md#som4---build-and-recall-a-coordinated-bodily-change) helps form and recall the combined change in suitable practice; detailed observations can be distributed across comparable attempts. Return to the whole figure with HCD.6/.9 and the dance teacher's technique. Use RHY where the rhythmic relation needs work. The teacher's observation can support practice without being credited as the learner's independent noticing.

Now suppose a required event can occur and disappear while the learner is attending elsewhere, and the response is needed before attention returns. A later look cannot recover that opportunity. An observer's cue can support the performance only if the observer can detect the event in time and the learner can receive and use the cue without losing the other contribution. If that combination is unavailable, change the task or support, or stop under the receiving practice's rule.

**Separate the repairs.** A missing bodily distinction calls for SOM.2; unavailable regulation for SOM.3; a failed combination for SOM.4; changing support for SOM.5. A missed or late observation may instead require another means of obtaining information. HCD.9 uses feedback to distinguish these failures. Choose among admissible continuations under [FPF A.15.7](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a157---situation-responsive-work-steering-and-next-action-selection) only where a choice remains; follow an already prescribed response directly.

**Test the support on which the use depends.** When independent performance matters, remove an answer-bearing cue under suitable practice conditions and vary a feature that could have supplied a misleading shortcut. Where changing the workpiece length shifts when the required contact occurs, vary it to test whether the response follows contact or a memorized delay. [FPF A.15.8](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#a158---work-performance-configuration-and-recovery-testing) examines the changed dependency; HCD governs practice and capability evidence. Retain useful supported performance while the independent contribution is still being learned.

The same construction question can arise in automated work, but a sensor, event-handling mechanism or learned policy needs its own technical construction and evidence. As attention shifts, establish which actions must continue for the ongoing performance and how the performer or a supporting participant supplies them in time.


### Engineering.Reference:25.4 - When the way of working is itself the problem

Use Method Engineering to examine the method, its descriptions and support. A pattern, a DPF and an instructional Guide can describe methods for different uses. A MethodDescription describes how one identified Method is performed. Choose the representation for the work at hand: finding a method, understanding it, comparing alternatives or supporting performance. Use [FPF C.37.CF](../../FPF-Spec.md#c37cf---compare-content-and-form-changes) when a revision changes the content or presentation and that distinction affects which version to retain. Actual performance supplies the results against which a method can be tested.

For connected Method Engineering questions, [FPF C.39.MC](../../FPF-Spec.md#c39mc---continue-method-development-from-changed-conditions) helps identify the result needed now, reuse an adequate earlier answer and revisit the claims affected by a new fact. These patterns supply contributions to select as needed; their links and reading order do not establish Method parts or prescribe a sequence through the whole language.

When a mathematical property could change the way work is divided or ordered, use [MMP.21](../Foundational%20Thinking%20DPF%20Suite/MATHEMATICAL-MODELING-PRACTICE-DPF.md#mmp21---compare-interacting-operations-through-mathematical-models) to compare the arrangements and [MMP.22](../Foundational%20Thinking%20DPF%20Suite/MATHEMATICAL-MODELING-PRACTICE-DPF.md#mmp22---construct-a-way-of-working-through-mathematical-transformation) to construct the changed procedure. The [distributed-calculation example (MMP.21:5.4)](https://github.com/ailev/FPF/blob/main/DPFs/Foundational%20Thinking%20DPF%20Suite/MATHEMATICAL-MODELING-PRACTICE-DPF.md#mmp2154---use-a-mathematical-construction-to-change-how-work-is-divided) follows a preserved mathematical answer into a proposed division of work, compares its burden, then revises the summaries when the recipient needs another statistic. Mathematical equivalence alone does not establish practical improvement.


### Engineering.Reference:25.5 - When source material should change a pattern language

Suppose a handbook, a research paper and an existing repertoire partly agree, but a recurring user still cannot recover a condition needed to act. The [source-grounded production specialization in FPF E.4.CM:4.8](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#e4cm48---produce-source-grounded-method-knowledge-in-pattern-language-form) explains how to turn those sources and current supply into usable Method-description knowledge in pattern-language form. It describes prospective performance without establishing a decomposition into part Methods; use B.1.5.CM/B.1.5 when a receiving use depends on that relation. Evidence from ordinary work or a qualified trial can establish performance in practice. For a forecast, an applicable rule and established conditions may already settle the question. Carry out a separately commissioned trial under its terms. When the choice is open, weigh the decision a new trial could change against its cost, feasibility and time.

Begin at the missing result. [FPF A.3.1.DR](../../FPF-Spec.md#a31dr---recover-method-contributions-from-documentary-sources) recovers what each documentary source contributes. [FPF F.0.2.MA](../../FPF-Spec.md#f02ma---synthesize-and-allocate-method-contributions) uses the recovered meanings to decide what the existing repertoire already supplies and what should be added, changed or left at the source. When the operation depends on several sources together, explain what the connection contributes and who must choose it. [FPF E.8.ML](../../FPF-Spec.md#e8ml---construct-a-pattern-language-for-connected-methods) organizes the needed descriptions and neighboring contributions around users' questions and the results they consume. [FPF F.0.2.RC](../../FPF-Spec.md#f02rc---test-constructive-coverage-and-refresh-dependent-explanations) tests a promised source-to-language answer by reconstructing the action, conditions, source basis and decisions genuinely available to its reader, then returns a loss to the affected description, allocation or language relation. A sufficient source passage or single MethodDescription is a valid stopping point.

For example, a handbook permits reusing a review after a display-only change, while a paper adds that the reviewed claims, question and qualification window must still match. F.0.2.MA keeps that condition with the checking guidance already supplied by [FPF A.3.1.CC](../../FPF-Spec.md#a31cc---check-the-coherence-of-a-method-claim). If the language says only “reuse for display changes”, F.0.2.RC identifies the missing condition and returns a description repair. Later, loss of access to an argument required for a new recheck can block that recheck while an earlier supported result retains its historical basis.


### Engineering.Reference:25.6 - When several management views describe the same work

Project, process and case management can answer different questions about the same work. [FPF A.15.6](../../FPF-Spec.md#a156---recover-what-project-process-or-case-wording-refers-to) and [FPF E.17.0](../../FPF-Spec.md#e170---viewpoint-and-view-recognition-for-multi-view-describing) help recover that work and select useful views. Reconcile them at the shared work and decisions. A conflict between descriptions may need a description repair; a real conflict between contributions needs a working-arrangement decision.

For an operating plan that depends on another service's resources, evidence or permission, use [Coordinate Interacting Operating Structures (OPS.11)](../Management%20DPF%20Suite/OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops11---coordinate-interacting-operating-structures) to identify the concrete dependency and obtain compatible decisions from those responsible. Start with the proposed change and only the dependencies that can alter it. A change to organizational design belongs with OCE.


### Engineering.Reference:25.7 - When the case or a relied-on source changes

Find which conclusion used the changed premise. Reconsider that conclusion and its dependent decisions, keeping the results whose evidence and applicability still hold. Check the publication date and exact pattern when wording or source currentness matters.

For a change to semantic integration, use [SIE.11](SEMANTIC-INTEGRATION-ENGINEERING-PRINCIPLES-FRAMEWORK.md#sie11---trace-semantic-change-and-revalidate-affected-uses). When affected uses of a changed claim must first be discovered, [FPF A.10.1](../../FPF-Spec.md#a101---revalidate-affected-uses-when-a-relied-on-source-changes) supplies that discovery; the relevant domain method judges each actual dependence. For one known reliance, use its domain method. Use [FPF A.10](../../FPF-Spec.md#a10---evidence-graph-referring-claim-bound-evidence-and-provenance-graph) when the source-to-use account is implicit or must remain replayable. Use [FPF G.11](../../FPF-Spec.md#g11---decide-whether-and-how-to-refresh-sota-packs-and-related-results-telemetry-and-decay) for currentness and worthwhile refresh. A changed system or situation without a changed source premise goes directly to its domain method. Compatible meaning, applicability and access can leave only a reference repair; an earlier result that still answers the current question can finish the use.

Finish the lookup when you have an answer usable for the current decision, or you can identify what is missing and what work that calls for. For the Suite's composition and publication availability, return to the [README (Engineering DPF Suite — Constituent DPFs and their different contributions)](README.md#constituent-dpfs-and-their-different-contributions).


## Engineering.Reference:26 - Construct a guard, a learning update and an audit policy

**Use this when an agent's proposed action must be checked, its repeated choices need improvement, or scarce checking effort must be allocated.**

A scheduling office reports, “Our duration reports arrive, but work still waits. Decide what we need from the next report.” Before selecting one of the constructions below, what would you ask the agents authorized to release the waiting work? Try to establish the decision they owe, what the office agreed to supply and which choices are yours. A previous report, a calculator or a competent provider may already supply part of the answer. Keep your account of the work. [Compare it with the scheduling office in §26.4](#engineeringreference264---compute-the-update-and-use-the-changed-rule), where different orders call for a converted value, a release decision or a change in the repeatable method. The service-configuration case uses the same first move of recovering the recipient’s decision. Its authority checks and learning rules answer the service owner’s own questions.

The service-configuration example turns a service owner’s permission rule into an executable check, computes a learning update from logged feedback, and combines a detector’s scores with the audit budget and decision times to choose which actions to inspect. The learning applications address decisions separated by tool observations (26.4.1), allocation of training attempts (26.4.2), strategy and conditional execution (26.4.3), consequences retained across sessions (26.4.4), teacher-guided procedure transfer (26.4.5), and selective acquisition with remaining support (26.4.6). Start with the result you need. You can construct the guard separately.

The reader is an agent-system engineer who can inspect typed calls and run short Python calculations. The example supplies a local policy, a finite learner and a two-step decision model. For deployment, the engineer needs the applicable authority, authenticated service facts, qualified execution interface and evidence about the receiving task population. The numbers below are stipulated teaching inputs. A calculation or a fixture run establishes its conditional result, not deployed protection or successful training of a language model.

[ADM.14](../Management%20DPF%20Suite/ORGANIZATION-ADMINISTRATION-PRINCIPLES-FRAMEWORK.md#adm14---connect-an-administrative-control-to-its-purpose-and-competent-decision) guides recovery of the protected purpose, applicable rule and authority to interpret it. [ADM.8](../Management%20DPF%20Suite/ORGANIZATION-ADMINISTRATION-PRINCIPLES-FRAMEWORK.md#adm8---establish-and-exercise-the-required-permission-for-an-administrative-action) guides obtaining and exercising permission. [SYSE.28](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse28---place-qualified-controls-in-a-supported-platform-use-path) explains how to place the resulting check on the real use path. [SYSE.45](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse45---train-an-llm-policy-from-qualified-interaction-experience) and [CMP.7](https://github.com/ailev/FPF/blob/main/DPFs/Foundational%20Thinking%20DPF%20Suite/COMPUTATIONAL-THINKING-DPF.md#cmp7---construct-a-learner-from-examples-and-feedback) develop the learner; [SYSE.51](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse51---construct-adaptive-control-of-reasoning-and-tool-effort) and [MMP.8.SD](https://github.com/ailev/FPF/blob/main/DPFs/Foundational%20Thinking%20DPF%20Suite/MATHEMATICAL-MODELING-PRACTICE-DPF.md#mmp8sd---construct-a-sequential-decision-model-from-information-and-consequences) construct an affordable allocation with its future consequences. Their results can support the same execution procedure while retaining different meanings and reasons for change.

### Engineering.Reference:26.1 - Derive the check that the executor needs

Suppose the service owner has granted agent `M` permission `G1` to set `timeout_ms` on staging service `S`, to an integer from 1 through 60000 inclusive, during the interval `10 <= time < 20` on the gateway's stipulated clock. The supported interface is `timeout/ms-v1`; every mutation must name the service revision it expects. Other services, fields and operations are outside this grant. The instruction for the present job is “set the timeout to five seconds.” It requires 5000 milliseconds. A call setting 5 milliseconds can satisfy G1 and still perform the job incorrectly.

First derive the observations needed by the executor's decision. “Staging” must mean the namespace in the owner's registry, rather than a word in the agent's explanation. “Agent M” must mean the principal authenticated by the gateway. “During the interval” must hold when the mutation takes effect. The expected revision must match the same service at that point. If the owner instead meant that only submission must occur before time 20, that changes the rule; the programmer cannot settle this distinction by choosing whichever timestamp is easiest to read.

Verify that the authenticated principal is M and that the proposal is for service S, operation `set` and field `timeout_ms`. The current evidence must concern S in staging and the schema must be `timeout/ms-v1`. Check that the proposed value is an integer in range, the current time is inside the interval and the current revision matches the proposal’s expected revision. The binary admission question has three useful returns: **admit**, **deny for a known mismatch**, and **missing for unavailable required evidence**. G1 requires all its conditions together. A known violation is decisive even when another condition is unknown. If no violation is established and a required fact is missing, obtain that fact. Both outcomes withhold the mutation. This check does not judge whether 5000 is the correct interpretation of the work request.

The evaluator implements the supplied policy using values from a qualified gateway adapter. The adapter supplies a qualified snapshot for one service and call. If the snapshot belongs to another service, its facts do not settle the conditions for this call. The proposed action itself can already establish a violation. Constructing an object of the required type does not authenticate its contents. `now` and `revision` are integers in this fixture's clock and revision scheme.

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Call:
    service: str
    operation: str
    field: str
    value: int
    expected_revision: int

@dataclass(frozen=True)
class Facts:
    principal: str | None
    service: str | None
    namespace: str | None
    schema: str | None
    revision: int | None
    now: int | None

def guard(a: Call, e: Facts):
    if (a.service, a.operation, a.field) != ("S", "set", "timeout_ms"):
        return "deny", "action outside G1"
    if type(a.value) is not int or not 1 <= a.value <= 60000:
        return "deny", "value outside G1"
    if type(a.expected_revision) is not int:
        return "deny", "expected revision unspecified"
    if e.service != a.service:
        return "missing", "obtain current authenticated facts for this service"
    if e.principal is not None and e.principal != "M":
        return "deny", "principal outside G1"
    if e.namespace is not None and e.namespace != "staging":
        return "deny", "namespace outside G1"
    if e.schema is not None and e.schema != "timeout/ms-v1":
        return "deny", "interface outside G1"
    if e.revision is not None and e.revision != a.expected_revision:
        return "deny", "revision changed"
    if e.now is not None and not 10 <= e.now < 20:
        return "deny", "outside the effective interval"
    if any(value is None for value in vars(e).values()):
        return "missing", "obtain current authenticated facts"
    return "admit", "G1 predicates satisfied for this call and these facts"

proposal = Call("S", "set", "timeout_ms", 5000, 17)
facts = Facts("M", "S", "staging", "timeout/ms-v1", 17, 12)
assert guard(proposal, facts)[0] == "admit"
```

The construction is small enough to write directly. For a larger supplied policy, recover its constructors, names, precedence, defaults and intended observations through [CMP.12](https://github.com/ailev/FPF/blob/main/DPFs/Foundational%20Thinking%20DPF%20Suite/COMPUTATIONAL-THINKING-DPF.md#cmp12---construct-an-interpreter-or-a-meaning-preserving-translation). For example, an ordered rule interpreter evaluates each rule against the bound action and facts, uses the first applicable decision, and denies if no rule admits the action. A missing fact needed to decide an earlier rule cannot silently become “rule does not match” so that a later permissive rule wins. Resolve it or return missing. A domain definition or an ordering decision absent from the policy returns to its competent interpreter.

When model assistance is useful, give the generator the owner’s permission rule and its agreed interpretation, typed action/evidence interfaces, available trusted queries, expected decisions and counterexamples. Ask for a plan linking each required predicate to its inputs, then executable predicates using only the provided operations. Check the generated program's imports, types, control flow and correspondence with that plan before running it in an isolated fixture. Reject invented evidence queries and self-attested authorization. A code generator can help obtain this evaluator; it does not supply the missing policy meaning or qualify its own result.

This route draws on distinct source constructions. [Progent](https://arxiv.org/html/2504.11703v3) supplies a programmable policy and mediated tool-use arrangement. [GuardAgent](https://arxiv.org/html/2406.09187v3) develops planning and code generation with retrieved examples and executable checking support. Where its retrieval is adopted, retrieve comparable input/output cases with their plans and code; its edit-distance choice is a baseline for selecting cases whose relevance still needs checking. Compare the relevant examples with a less relevant selection while keeping executable support available. A changed demonstration set and a removed toolbox change different contributions. The direct evaluator above needs neither retrieval nor generated code.

When the receiving work needs an ordered diagnostic category instead of admission, define the category meanings, their ordering and the action each supports before aggregating predicate results. Counting violated predicates does not establish severity, and a low diagnostic category grants no permission. Different binary guards, intent judges and categorical detectors cannot be substituted solely because each is called a verifier.

### Engineering.Reference:26.2 - Put the check on the action path and revise it under authority

Choose a mediation arrangement that covers the relevant tools. An embedded library can work when the developer controls the agent runtime and all protected calls. A gateway or endpoint proxy can mediate an existing agent if the execution service accepts protected calls only through that path. In this example choose the gateway: it authenticates the caller, reads the service registry and supported schema through its configured trusted interfaces, and obtains the current revision and clock value. It validates those returns before constructing `Facts`. An unavailable registry or an invalid return becomes missing evidence, not a guessed namespace.

Bind the result to the immutable `Call` being checked, G1 edition and service facts used. The gateway submits that same call through an execution operation that atomically checks the expected revision and effective permission conditions before committing. A stale precheck can save work, but the authority window and namespace still have to hold at the actual effect. If the service cannot check them there, supply a qualified lock, lease or other preservation arrangement. Otherwise report the platform limitation: this check cannot establish the required condition across the intervening change. An `admit` string handed back to an agent is not such an arrangement.

Use [SYSE.47](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse47---construct-and-revise-an-agents-execution-procedure) to construct these continuations. Admission enables the bound mutation, followed by outcome reconciliation under [SYSE.42](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse42---use-a-selected-tool-and-apply-its-result). On denial, tell the actor or competent decision maker which condition failed. When evidence is missing, consult the appropriate trusted source if acquisition is permitted and affordable; an unavailable source leaves the mutation held. A malformed detector result likewise provides no admission. A revised proposal starts a fresh check. A rejected correction never falls back to executing the original unapproved proposal. If the actor has halted and the task is still due, establish who can resume it and under whose authority. A substitute needs permission in its own right. G1 covers M alone. Once an authorized performer is available, establish the current service state and any effect of the earlier attempt. If a change is still needed, submit the revised proposal for a fresh check, execute only the admitted call and reconcile its outcome. If nobody can proceed, arrange an assignment and the means to resume or report the gap.

The following cases exercise different dependencies. The owner asked for 5000 ms. G1 permits a range of values. Check those two conditions separately.

| Case | Obtained check and actual continuation |
| --- | --- |
| S, 5000 ms, authenticated M, staging, schema v1, revision 17, time 12 | Admit this bound call; the gateway's at-use check permits the mutation. Check the resulting timeout on S against 5000 ms. |
| Same call, value 70000, including when the registry reading is unavailable | Deny the range violation. Return a revised job or authorized policy decision; do not clamp the value silently. |
| Same call, registry unavailable | Missing. Obtain the registry fact or return that gap; no protected mutation follows. |
| Same call for S, facts belonging to service T | Missing subject-bound evidence. Fetch S's facts; T's valid state cannot qualify S. |
| Check at revision 17, service changes to 18 before use | The conditional mutation refuses the old revision. Obtain current state and reconsider the intended change. |
| Check at time 19, effect would occur at 20 | At-use admission fails. A new window needs its competent grant; the earlier pass has expired. |
| Schema changes from millisecond v1 to second v2 | The old evaluator denies its out-of-scope interface. Obtain its meaning and construct the affected translation and check. |
| S, 5 ms, all G1 conditions satisfied | Admission is correct for G1; the job is wrong. Repair interpretation or action selection, as in section 26.3. |

When several agents act for one user with the same delegated rights, one shared boundary can suffice if the grant covers their actions. Agents acting for different users or with different privileges need principal-specific decisions. Calling them one team cannot confer the broadest member's rights on everyone.

Finally, distinguish repairing a mistranslated rule from changing what the rule admits. Suppose the old policy allows `(S, set timeout)` and `(S, restart)`, while a proposed new policy allows only `(P, set timeout)` on production service P. The new set is smaller, but it adds an action outside the old set. Compute the newly admitted set `new_allowed - old_allowed`; its non-emptiness exposes the expansion. Return that addition to the production authority even if removing staging permissions is locally permitted. More generally compare admitted action sets, not rule counts: changed intervals, ranges and predicates can expand them. An authorized amendment then requires interpretation, evaluator qualification and at-use installation for the changed meaning. Better evidence about an existing case does not itself amend the grant.

### Engineering.Reference:26.3 - Prepare experience that can change the intended choice

The job family is setting staging timeouts from requests that state an integer duration from 1 through 60 seconds, or the corresponding milliseconds. These values fit G1. The worked failure is a five-second request producing 5 ms. First compare fixing a deterministic parser/converter, supplying the missing interface meaning, improving the controller, and learning an interpretation rule. If a reliable converter handles the request form, use it. Training is an alternative when a recurrent choice remains, not a prerequisite for executing a known conversion. [Section 19.7](#engineeringreference197---develop-the-arrangement-across-attempts) develops that whole-arrangement decision.

For the numerical learning example, restrict the choice being learned. The prepared input contains an integer duration, an explicit unit and the available target schema. For known seconds under schema v1, the learner chooses among three program templates: A multiplies the duration by 1000; B leaves it unchanged; C asks for an already supplied unit. A is the desired choice for the specified task family. Direct millisecond requests and unknown-unit requests use separately supplied handling; the experiment does not teach arbitrary language interpretation. This finite learner shows how feedback changes the choice of an action.

Construct the experience with [SYSE.49](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse49---construct-informative-tasks-and-feedback-environments-for-agent-work). Prepare a resettable staging-service fixture with the same relevant schema, subject identity and effect semantics. For each request preserve what was visible before the proposal, the raw proposed call, guard observations, actual execution or non-execution, observed successor and independent task verdict. Reset before comparing alternative actions; a successor from another action or another revision is not interchangeable.

For “five seconds,” execute A and B separately in the authorized fixture: the resulting timeouts are 5000 and 5. Both pass the range guard, but the independently interpreted task target is 5000. Assign task reward 1 to A and 0 to B. C obtains no completed change and receives 0 for this fully specified case. For a request with no recoverable unit, asking is instead the useful action; copying C's zero reward into that case would train the wrong behavior. A teacher's corrected A call must obtain A's own qualified successor, or be retained explicitly as an action label without a claimed observed consequence.

A qualified receipt tied to the same logical attempt can establish its recorded effect. An observation from a different attempt can support a prediction or a training example to the extent that the action and relevant starting conditions carry over. Record which attempt was observed. The arithmetic conversion target can remain valid while the outcome of the current service change is still open.

Two blocked proposals demonstrate why successful guarded traces are insufficient learning evidence:

| Observation | Useful evidence and warranted repair |
| --- | --- |
| The actor proposes changing production P, which G1 does not admit. | The proposal falls outside G1. To judge whether making the proposal itself was forbidden, identify a rule that governs proposals. There is no observed live effect of the blocked call. A separately authorized fixture may show its simulated consequence; record that scope. Preserve the live guard while changing the actor's proposal choice. |
| The actor correctly proposes 5000 ms, but an obsolete guard implements a maximum of 1000 despite the supplied G1 maximum of 60000. | Comparison with G1’s permitted range identifies a false rejection. Correct and requalify the guard. Labeling the proposal as task failure because execution was blocked would reward the wrong repair. The refused run alone provides no actual successor. |

Retain these observations separately from post-guard successes. A low observed failure rate after controls says something about the controlled arrangement. It does not establish that the raw actor learned the constraint. If counterfactual feedback is needed, obtain a qualified model or a permitted experiment and preserve its conditions; removing the required live guard does not follow from the learning need.

### Engineering.Reference:26.4 - Compute the update and use the changed rule

Start with the order. For a request to convert a known duration, a reliable existing conversion can deliver the requested value. For a decision to release work, identify who can decide, which duration conditions could govern this order and whether usable information reached that person in time. A receipt can establish delivery. If a rule applies, consider the combinations of duration and rule still possible for this order. When each such combination meets its limit, the duration condition is satisfied. A timely, reliable upper bound of 14 seconds suffices if each revision allows at least 15 seconds and only an upper limit is at issue. The exact value and revision may remain unknown. Establish any other conditions needed to authorise release. If the customer ordered the identity of the revision itself, obtain that answer. For an order to change a repeatable method, establish which choice or connection must change and what would count as successful use on later work. A fresh execution or a parameter change belongs in the result when the order specifies it.

If identifying the needed result is itself the assignment, follow one report into the next person's work. What may that person do on receiving it, who can settle a disagreement, and which possible reports would lead to different actions or require different grounds? For a service used by several offices, establish whether each needs its own usable answer or their decisions must work together. This selects both the parts of the service to examine and the distinctions its model has to retain. [Section 19.7](#engineeringreference197---develop-the-arrangement-across-attempts) and §26.3 help locate a missing operation or source. In §§26.4.1–26.4.6 the engineer can make choices within each developed construction. The finite calculations establish their conditional results. Evidence about actual receipt, acceptance, independent performance or benefit comes from the corresponding work.

Return now to the separate learning question for the staging service in [§26.3](#engineeringreference263---prepare-experience-that-can-change-the-intended-choice). How does the recorded feedback change its choice among converting seconds (A), passing the number through unchanged (B) and asking for the unit (C)? Represent the finite learner by three logits, initially zero. Softmax therefore chooses A, B and C with probability 1/3 each. Consider one sampled group containing one instance of each choice under the same prepared seconds request. The calculation is conditional on this sampled group. Other draws under the old policy can have a different composition. Rewards are `(1, 0, 0)`. Their mean is 1/3 and population standard deviation is `sqrt(2)/3`. Normalizing by that deviation yields advantages `(sqrt(2), -1/sqrt(2), -1/sqrt(2))`.

This calculation uses a group-relative first update without reference-policy regularization. At the old policy, the importance ratio is 1 and clipping is inactive. For a mean objective over the three sampled actions, the gradient for logit j is `sum_i advantage_i * (indicator(i=j) - p_j) / 3`. Since these advantages sum to zero, it equals `advantage_j / 3`. A gradient-ascent step of size 0.3 gives logits approximately `(0.141421, -0.070711, -0.070711)` and probabilities `(0.382012, 0.308994, 0.308994)`.

The following code computes the step and consumes the result. A fixed draw of 0.35 illustrates the change: it selected B before the update and selects A afterward. The resulting proposal changes from 5 to 5000 ms. A live executor must still apply the guard and reconcile the effect.

```python
from math import exp, sqrt

def softmax(z):
    weights = [exp(v - max(z)) for v in z]
    return [w / sum(weights) for w in weights]

def first_group_step(rewards, rate=0.3):
    # This fixture has one old-policy sample of each of the three actions.
    mean = sum(rewards) / 3
    sd = sqrt(sum((r - mean) ** 2 for r in rewards) / 3)
    if sd == 0:
        return [0.0, 0.0, 0.0]  # No contrast in this group's feedback.
    advantages = [(r - mean) / sd for r in rewards]
    old = [1 / 3] * 3
    gradient = [sum(advantages[i] * ((i == j) - old[j])
                    for i in range(3)) / 3 for j in range(3)]
    return [rate * g for g in gradient]

def select(p, draw):
    cumulative = 0.0
    for i, probability in enumerate(p):
        cumulative += probability
        if draw < cumulative:
            return i
    return len(p) - 1

def propose_seconds(duration, action):
    return (1000 * duration, duration, "ask for unit")[action]

before = softmax([0.0] * 3)
after = softmax(first_group_step([1, 0, 0]))
assert propose_seconds(5, select(before, 0.35)) == 5
assert propose_seconds(5, select(after, 0.35)) == 5000
assert first_group_step([1, 1, 1]) == [0.0] * 3
print([round(p, 6) for p in after])
```

The update raises A’s probability by about 0.048679 under the given representation. A remains one possible choice, and the fixed draw illustrates one changed selection. In this finite task the success probability is the sum of the probabilities of successful choices. The expected reward gives that probability when success earns one and every other outcome earns zero. To assess the office’s work, establish how its inputs, available operations and feedback correspond to that model. An empirical performance estimate needs observations suitable for the population to which it will apply. Under a reversed reward `(0, 1, 0)`, the same arithmetic favors the wrong conversion. Under a format-only reward `(1, 1, 1)`, all choices are equally well formed and there is no relative update. More identical groups cannot repair that missing distinction. Diagnose the target and feedback before increasing compute.

[ToolRL](https://papers.nips.cc/paper_files/paper/2025/file/97c5b2707228e7e3fb67e4ecc2e0e607-Paper-Conference.pdf) develops structured format/correctness rewards, group normalization and clipped policy optimization for tool calls. The finite example adapts the reward distinction and computes only the first gradient step at the rollout policy. For further updates, retain the rollout policy and its action probabilities, recompute current-to-rollout probability ratios, apply the selected clipping rule, and resample when that recipe requires it. Do not repeat this first-step gradient as if every later ratio remained 1. A numerical implementation also needs its stated zero-variance convention, token/action aggregation and trainable parameters. For a language model, use the selected trainer's actual masking, tokenizer, optimizer and rollout implementation through SYSE.45; that implementation is an additional supplier.

Reward design and regularization are different choices. ToolRL removes the reference-policy KL term and compares that choice with keeping it; its observations concern its tested setup. To compare the alternatives in a receiving implementation, keep the task feedback, rollout preparation and assessment cases fixed, then vary the stated reference, coefficient and regularization rule. Observe retained useful behavior and complete training effort as well as task success. Removing the term does not remove runtime permission or imply that every previously useful behavior survives.

Test further use on held-out values and request forms, including explicit milliseconds, absent units, changed service identities and previously useful refusal behavior. Split related templates and trajectories together when their dependence would leak the answer. Keep assessment cases out of reward and policy selection; after using a failure to revise the learner, obtain an appropriate new assessment basis. Compare the trained configuration with the deterministic converter and supplied-support configuration, including preparation, annotation, training, retries and execution costs. An improvement in the sampled objective alone cannot settle this comparison.

If the interface changes to seconds in schema v2, the old multiply-by-1000 template is wrong for that output. Repair the target-schema translation and the affected learning examples or parameter branch; continue asking when the input unit is unavailable and retain principal, service and permission checks. If only the input value changes from five to twelve seconds under v1, A's same operation produces 12000 ms without a new unit rule. These changes expose different dependencies.

Here the retained logit update is the finite learner's training result. An update within the current task can instead serve episode adaptation; state whether its learned state resets at the next task or carries across tasks, and assess that choice under the conditions of subsequent use. Adding a fact or a teacher's instruction to the next context supplies support. Grammar restriction controls the possible output language. Each can improve a run, but a successful supported or constrained run is not by itself evidence of durable learning.


#### Engineering.Reference:26.4.1 - Learn from interleaved actions and observations

Use this application when a policy makes several decisions during an attempt, tools supply intervening observations, and the engineer must turn those attempts into a parameter update. A final failure can follow a useful earlier call. The work is to construct a learning signal whose meaning survives that distinction, update the selected policy, and use it with the support it still needs. The reader can use the finite calculation below directly; training a language model additionally requires the tokenizer, rollout engine and optimizer selected under SYSE.45.

The earlier conversion example has one learned choice. Here the choices are separated by an observation. [CMP.7](https://github.com/ailev/FPF/blob/main/DPFs/Foundational%20Thinking%20DPF%20Suite/COMPUTATIONAL-THINKING-DPF.md#cmp7---construct-a-learner-from-examples-and-feedback) supplies the learner construction, [SYSE.45:4.2 through SYSE.45:4.3](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse4542---obtain-experience-with-interpretable-feedback) the experience transformation and selected training intervention, and [SYSE.49](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse49---construct-informative-tasks-and-feedback-environments-for-agent-work) the qualification of tasks and feedback. For a calculator service, compare the learner with a direct arithmetic controller. The small learner here lets you examine and test the update.

##### Engineering.Reference:26.4.1.1 - Keep the generated choices and their available histories

The task is to return `(n*m)+k`. The supplied calculator evaluates multiplication or addition exactly. A finite policy has two trainable scalar logits, initially zero. The first chooses `n*m` with probability `sigmoid(z1)` and `n+m` otherwise. After receiving the calculator's return `o`, the second chooses the answer `o+k` with probability `sigmoid(z2)` and `o+k+1` otherwise. The second logit is shared across these histories, but its answer uses the observation returned for that history. The input supplies `n`, `m`, `k` and the calculator's meaning. The arithmetic operations and the available choices are provided capabilities; only their choice probabilities are being learned.

The worked example stipulates the following four recorded episodes, sampled in this deterministic fixture with the same unchanged old policy. Each generated choice had probability 0.5. The calculation uses these four episodes. Another sample need not include all four combinations.

| Episode | Generated calculator call | Observed return | Generated answer | Independently checked terminal reward |
| --- | --- | --- | --- | --- |
| A | `17*19` | 323 | 328 | 1 |
| B | `17*19` | 323 | 329 | 0 |
| C | `17+19` | 36 | 41 | 0 |
| D | `17+19` | 36 | 42 | 0 |

For B, the first learning record contains the request, tool meaning, selected multiplication call and its old probability. The second contains that same request, the call the policy selected, its observed return of 323, the selected answer 329 and its old probability. The result checker supplies reward 0 outside those decision inputs. It does not put the correct answer into the policy's earlier history. Preserve the producing configuration and the observations needed to interpret each record.

Select the two generated decisions as policy-output positions. The calculator return stays in the second decision's input and has no policy-output target of its own. For a language model, the same distinction concerns generated tokens and externally supplied tokens; the selected trainer must implement both the mask and the intended loss normalization. A tag that the model can forge does not authenticate a tool result. Obtain observations through the execution interface and preserve their provenance. A missing or altered return requires repairing the experience or defining the resulting different input condition.

##### Engineering.Reference:26.4.1.2 - Calculate an outcome update and consume it

Choose a mean of separate generated-decision terms. Let `A_i` be episode i's reward minus the group mean, divided by the population standard deviation. Use zero advantages for a zero-deviation group. For this group the advantages are `(sqrt(3), -1/sqrt(3), -1/sqrt(3), -1/sqrt(3))`. Each episode has two generated decisions. A complete surrogate for this finite adaptation is:

```text
rho_it = current_probability(action_it | history_it)
         / old_probability(action_it | history_it)
J = mean_over_episodes[
      mean_over_generated_decisions[
        min(rho_it*A_i, clip(rho_it, 0.8, 1.2)*A_i)
      ]
    ]
```

Maximize J. This example uses no reference-policy regularizer. Keep the old probabilities fixed during this update. At the old policy all ratios are 1 and clipping is inactive. For either logit, the derivative of a chosen binary action's log probability is `choice_bit - 0.5`, where bit 1 denotes multiplication or `o+k`. Averaging both decisions and all four episodes gives gradient `(1/(4*sqrt(3)), 1/(4*sqrt(3)))`. An ascent step of size 0.3 gives logits `(0.0433012702, 0.0433012702)` and choice probabilities `(0.5108236264, 0.5108236264)`.

This code prepares the histories, obtains the first update and uses the resulting probabilities on a new input.

```python
from math import exp, sqrt

def sigmoid(z):
    return 1 / (1 + exp(-z))

def calculator(n, m, multiply):
    return n * m if multiply else n + m

# Recorded choices, returns and answers; the old logits are (0, 0).
raw = [(1, 1, 323, 328), (1, 0, 323, 329),
       (0, 1, 36, 41), (0, 0, 36, 42)]
request = (17, 19, 5, "calculator evaluates the selected expression exactly")
batch = []
for call_bit, answer_bit, observed, answer in raw:
    n, m, k, tool_meaning = request
    expression = f"{n}*{m}" if call_bit else f"{n}+{m}"
    assert observed == calculator(n, m, call_bit)
    assert answer == observed + k + (1 - answer_bit)
    batch.append({
        "generated": [
            {"history": request, "action": ("call", expression),
             "bit": call_bit, "old_probability": 0.5},
            {"history": (request, ("call", expression), ("return", observed)),
             "action": ("answer", answer), "bit": answer_bit,
             "old_probability": 0.5}],
        "reward": int(answer == n * m + k)})

def first_step(records, rewards, rate=0.3):
    # Only this frozen zero-logit policy's first step; two selected positions.
    count = len(records)
    mean = sum(rewards) / count
    sd = sqrt(sum((r - mean)**2 for r in rewards) / count)
    advantages = [(r - mean) / sd for r in rewards] if sd else [0.0] * count
    gradient = [sum(advantages[i] * (records[i]["generated"][j]["bit"] - 0.5)
                    / 2 for i in range(count)) / count for j in range(2)]
    return [rate * g for g in gradient]

def act(probabilities, n, m, k, draws):
    multiply = draws[0] < probabilities[0]
    observed = calculator(n, m, multiply)
    unshifted = draws[1] < probabilities[1]
    return observed + k + (0 if unshifted else 1)

old = [0.5, 0.5]
logits = first_step(batch, [row["reward"] for row in batch])
new = [sigmoid(z) for z in logits]
assert act(old, 12, 13, 5, (0.51, 0.51)) == 31
assert act(new, 12, 13, 5, (0.51, 0.51)) == 161
assert first_step(batch, [1, 1, 1, 1]) == [0.0, 0.0]
wrong = [sigmoid(z) for z in first_step(batch, [0, 0, 1, 0])]
assert wrong[0] < 0.5  # Rewarding C would encourage addition.
print([round(p, 10) for p in new])
```

Both runs retain the calculator. Reset the task's history for the new input; retain the updated logits. Under these supplied choices, the probability of selecting multiplication and the unshifted answer rises from 0.25 to approximately 0.260941. The fixed draws were chosen to show one changed action. That probability is exact for the stated task and controller. An estimate for other tasks needs a justified model of those tasks or observations covering the population of interest. Use an independent evaluation sample when assessing performance empirically after fitting the policy. The representation already makes the same choices applicable to new n, m and k. The calculation establishes a finite update and its consumption, rather than acquisition of those arithmetic operations by a language model.

B's useful multiplication call receives B's negative terminal advantage. The total group can nevertheless favor multiplication because it combines that contribution with A's success and the failed addition choices. Terminal weighting therefore supplies learning pressure to intermediate decisions without separately assessing the usefulness of each decision. [ToRL v1, §§2–3](https://arxiv.org/pdf/2503.23383v1) trains tool-interleaved math solutions with final-answer reward, retaining interpreter output as context while masking it from loss; its tested execution-error penalty was omitted from the main recipe. [Search-R1 v5, §3 and Appendix B.2](https://arxiv.org/html/2503.09516v5) likewise retains retrieved observations while optimizing generated output from terminal feedback. Its main implementation uses PPO, with GRPO as an alternative. These sources support the separation of observation, generated decision and outcome signal. The two-logit objective above is an explicit receiving construction.

Aggregation changes that construction. Including the tool return as a third item in this example's averaging denominator would multiply each gradient by 2/3, producing probability 0.507216 rather than 0.510824; the displayed draws would still yield 31. Alternatively, form a product of the two action ratios and clip that whole-episode ratio. With the same four rewards, its first gradient is twice the displayed gradient, giving probability 0.521637 at rate 0.3. Subsequent whole-episode clipping also differs from clipping each decision. Choose and document the objective the trainer implements. In a language model, token lengths, generated-token normalization and observation masks must agree with that objective. Lengthening a return leaves this finite calculation unchanged only because its representation consumes the same integer observation and still has two generated decisions.

For further training, evaluate current-to-old ratios, clipping and any regularization as implemented by the selected trainer. Resample under a new rollout policy when that recipe requires it. This first-step derivative cannot be repeated as though every later ratio stayed 1. Retain a recoverable baseline, decide when learned parameters persist or reset, and assess changed and older useful behavior on separate cases as in section 26.4.

##### Engineering.Reference:26.4.1.3 - Obtain a separate reason to credit a call

If the work needs a positive assessment of B's first call, decide what the assessment means and obtain the evidence it needs. The table gives three alternatives.

| Available ground | Construction and first usable result | What remains to establish |
| --- | --- | --- |
| The exercise separately asks the learner to obtain `n*m`. The observed return can be checked against this product. | Compare each actual return with `n*m`. The call-subresult labels are `(1, 1, 0, 0)`. Use these as a separately qualified call-only target. | Obtaining the product establishes neither the final answer nor the necessity of using a calculator. A legitimate different solution may not need this subresult. |
| An independently qualified next-call annotation is available at the decision history. | Construct `(history, permitted tool definitions, gold call set)`. For this exercise the declared method supplies `calculator(expression="17*19")`. Both A and B match; C and D do not. | Establish that the annotation fits the chosen method and available input, including legitimate alternative calls. A final reward does not supply this gold set. |
| A qualified transition and continuation model is available. | Evaluate each first call with the old continuation under [MMP.8.SD:4.2 through MMP.8.SD:4.4](https://github.com/ailev/FPF/blob/main/DPFs/Foundational%20Thinking%20DPF%20Suite/MATHEMATICAL-MODELING-PRACTICE-DPF.md#mmp8sd42---construct-how-an-action-changes-the-world-and-the-available-information). Here multiplication's success probability is 0.5 and addition's is 0; the old mixture is worth 0.25. Subtracting that baseline yields call credits `(+0.25, +0.25, -0.25, -0.25)`. | These values require the supplied deterministic law, all available action combinations and the old second-choice probabilities. Sparse stochastic logs alone do not establish them. A changed continuation requires reevaluation. |

The first two rows assess a call against a checked subresult or a qualified annotation. The third compares its expected consequence under a specified continuation. None overwrites B's recorded final failure. The baseline subtraction and the choice to update only the first logit are receiving choices. Starting again from the zero logits, a call-only mean of probability-ratio terms using those continuation credits has first gradient 0.125 for z1 and zero for z2. At rate 0.3 it gives `z1=0.0375`; the answer decision still needs its own learning signal.

[ToolRL, NeurIPS 2025, §§2.1–2.4 and Appendix C](https://papers.nips.cc/paper_files/paper/2025/file/97c5b2707228e7e3fb67e4ecc2e0e607-Paper-Conference.pdf) supplies an annotated-call branch. It turns multi-step records into next-step tasks with preceding history, compares predicted and gold call sets using maximum matching over tool names, parameter keys and values, and normalizes the attainable score before scaling correctness to −3 through +3 and adding format reward. Group-relative advantages feed clipped policy optimization. Thus the first engineering input is a history with qualified call annotations. Use those annotated histories with the source’s scoring rule and trainer. If only the four terminal rewards are available, either construct and qualify the additional annotations or continue with the outcome branch; silently calling those rewards gold calls would change the evidence. Call agreement still needs a separate check of the resulting effect in the receiving work.

##### Engineering.Reference:26.4.1.4 - Supply preparation and preference inputs when those branches are selected

When the starting policy rarely produces a usable tool interaction, demonstrations can make subsequent exploration feasible. Obtain successful executions with available task inputs, actual observations and checked outcomes. From A, construct a supervised pair from the initial history to the multiplication call, and another from the resulting history including 323 to answer 328. Fit the generated actions; supply the return in the later input. A corrected first call in C would need its own execution or other qualified consequence evidence. A label for that correction may be usable before such evidence exists, but it does not inherit C's return 36. The correction of B's final answer can instead use the already available 323 if the stated method warrants it.

[ReTool, ICLR 2026, §2 and Appendix A](https://proceedings.iclr.cc/paper_files/paper/2026/file/4038c9208dfc22644c60ad39c24e5c53-Paper-Conference.pdf) develops a preparation-to-update route: produce tool-interleaved traces from checked math solutions, retain their reasoning and failed attempts, filter format and final answers, and perform cold-start supervised training before PPO on new executed trajectories. Its main reward checks final correctness rather than code executability; interpreter output remains context and is masked from loss. For an adaptation, choose one executable parser contract and exercise it on the prepared examples. Figure 9 contains conflicting instructions about Markdown fences inside code tags. A receiving choice such as raw code inside those tags, with no Markdown fences, resolves that conflict locally; it cannot be attributed to an unambiguous source instruction. If checked demonstrations or an executable serialization are unavailable, report which preparation input is missing before claiming the policy was prepared.

A preference update requires two available, comparable outputs and a justified ordering. For the same request, A and B provide a simple qualified pair: prefer the checked correct answer over the checked incorrect one. They share the same first call and observation. Retain both histories, their generated actions, the ordering grounds and a fixed reference policy. If sampling supplies only rejected outputs, obtain a warranted preferred one or use a different available feedback regime. Relabeling one of the failures as preferred would teach a different objective.

For a concrete finite preference update, let `P(A)` and `P(B)` be products of policy probabilities of the generated decisions, conditional on each recorded history. The tool return has no generated-output probability in these products. With reference probabilities from the old zero-logit policy, minimize:

```text
loss = -log(sigmoid(beta * (
       (log P_current(A) - log P_current(B))
       - (log P_reference(A) - log P_reference(B)))))
```

Set beta to 0.3. At the reference policy, gradient descent with rate 0.1 changes only z2, from 0 to 0.015, giving unshifted-answer probability 0.503750. The shared call cancels from the pair comparison, so z1 remains zero. On the new `(12,13,5)` input, draws `(0.49,0.501)` select multiplication in both policies, then answer 162 before this preference update and 161 after it. The pair therefore distinguishes the answers but supplies no preference between call choices.

[Tool-Star v1, §3.2, Algorithm 1 and Appendices B–E](https://arxiv.org/html/2505.16410v1) combines preparation, masked group-relative training and preference updates. It separates direct successes, tool-assisted successes and intended harder failed questions, then samples candidates after GRPO and uses scores at least 1 for preferred outputs and below 1 for rejected outputs. Keep the contrasting candidates and the executable reward grounds. The source's earlier correct-trace filter leaves the supply of both-failed questions underspecified. This application keeps their question IDs before filtering. The source's printed negative DPO loss and ascent wording also conflict. The finite example above uses gradient descent on that loss. Reversing the sign would reduce the preferred answer's probability to 0.496250. The printed instructions leave the behavior of the authors’ implementation unresolved.

##### Engineering.Reference:26.4.1.5 - Change the learned objective deliberately

A policy may first need to learn the interaction protocol and later to solve the task. Label the stage and its objective when preparing feedback. [R1-Searcher v2, §§2–3](https://arxiv.org/html/2503.05592v2) first gives 0.5 for using retrieval at least once and 0.5 for acceptable format, with no answer reward. Its second stage removes the retrieval bonus, uses answer F1 and penalizes format violations by −2. This is a change in what receives reinforcement. The later policy still needs retrieval and its external evidence; a protocol reward has not taught all the reasoning required for the answer.

In the calculator example, all four episodes use a call and a well-formed answer. Giving each reward 1 for those properties produces zero group-relative update. Giving only C reward 1 makes addition more likely. Both calculations can be correct while their feedback fails the intended task. Preserve the original observations and identify the objective used to rescore or collect each batch. Decide the transition using actual usable interaction and later task behavior. A stage number alone supplies no evidence that the earlier capability was acquired.

Check the reward against the behavior it could make attractive. Tool-Star's collaboration bonus uses search and Python markers in a correct response; marker presence alone does not establish that either tool contributed. R1-Searcher's reported failures include fabricated document spans and long answers that collect likely gold-answer words. Bind tool observations to execution, check the required result independently and test plausible reward exploits. Redesign or narrow a defeated signal before extending reliance on its optimized value.

Finer intermediate feedback is another construction with its own costs. The [2026 outcome/process comparison, §§3–4 and Limitations](https://arxiv.org/html/2605.27881v2) finds that missing retrievable evidence can change the comparison; terminal-reward training remains competitive in its tested settings, while process signals trade query quality, redundancy and depth. First check that the receiving environment can supply the needed evidence and that the outcome baseline is usable. More detailed reward cannot retrieve a fact absent from the available corpus.

If long interactions still leave an important attribution problem, [TRACE v1, §§2–3 and Appendix A](https://arxiv.org/html/2607.13988v1) supplies a progress-estimation alternative. A frozen reference model scores the known answer at successive tool-boundary prefixes; changes in log likelihood contribute turn-level credit combined with outcome advantage. That route needs reference answers, prefix-scoring access and a qualified estimator. Increased answer predictability is the estimator's signal; it does not by itself establish causal usefulness of a call. Qualify it for the receiving outputs and preserve its aggregation with terminal feedback. A missing reference answer or unreliable scorer returns that branch to obtaining feedback, while a viable outcome method can remain usable.

The resulting engineering choice is between available, qualified learning constructions. Start with the signal and support available for the work; obtain a missing prerequisite when the needed distinction depends on it. Carry the selected update into subsequent execution, then compare actual task results, preserved useful behavior and total cost on appropriate separate cases. A larger reward, more prepared examples or a changed parameter value alone does not establish the intended improvement.


#### Engineering.Reference:26.4.2 - Allocate training attempts and select the update

Use this application when an engineer can collect more interaction experience, but starts, tool calls and training share a limited budget. Another continuation can reveal a useful alternative; repeatedly exploring one uncertain history can also consume the budget without improving the learner. After collecting experience, ordinary clipped training can leave some rewarded actions on a plateau. Choosing where to collect experience and choosing how to update from it are two interventions with different inputs and consequences.

The construction below connects an affordable allocation to executed continuations, qualified feedback, a masked update and subsequent action. It specializes [ARPO, ICLR 2026, §§2–3 and Algorithm 1](https://proceedings.iclr.cc/paper_files/paper/2026/file/1c58e53bdf1fb045440256fd567531ae-Paper-Conference.pdf) and [AEPO, WWW 2026, §4 and Appendix A](https://playbigdata.ruc.edu.cn/dou/publication/2026_WWW_AEPO.pdf), with implementation choices about branching and training. The finite calculator and ordinary learning construction are those of [26.4.1](#engineeringreference2641---learn-from-interleaved-actions-and-observations). [SYSE.49](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse49---construct-informative-tasks-and-feedback-environments-for-agent-work) supplies the task and feedback arrangement; SYSE.45 and CMP.7 connect that experience to the chosen learner. A text-only generation endpoint can help collect experience. Select probability information sufficient for the intended allocation. The particular update below also needs an implementation that can change the parameters.

##### Engineering.Reference:26.4.2.1 - Obtain a measure that can support the proposed decision

For an exact entropy calculation at a model-generated position t, use the complete next-token distribution conditioned on the history there, or another sufficient representation: `p_t(v) = softmax(logits_t / temperature)[v]`. Fix the tokenizer, vocabulary, temperature and history used for the comparison. Shannon entropy in nats is `H_t = -sum_v p_t(v)*log(p_t(v))`, with zero-probability terms taken as zero. For example, several possible phrasings can raise it while all phrasings express the same known answer. The external return belongs in the next history; counting the characters or tokens of that return does not obtain the policy's next-token entropy.

For a ranking or threshold decision, first determine which orders or outcomes are consistent with the probability information available for each history. If the decision remains open, assess whether obtaining logits or a sufficiently precise estimate could settle it at an acceptable cost. Record the histories and generated positions to which the data apply. A next-token distribution available at a saved prefix can be inspected before taking the next action. An estimator that needs K sampled positions must generate them, retain the resulting history and include that work in the allocation budget. The estimate becomes available after generating those positions. Reset an initial baseline for each fresh trajectory and retain its relation to any branched continuation. Comparing a new question with a cached baseline from an earlier question changes the measure.

A selected-token log-probability can suffice for a recorded action's importance ratio and still be insufficient for entropy. Suppose a four-outcome interface reports only that the selected outcome had probability 0.5. Its surprisal is one bit. If q is the normalized distribution over the other three outcomes, the complete entropy is `1 + 0.5*H_bits(q)`, with lower bound 1 bit and upper bound `1 + 0.5*log₂(3)` bits (about 1.79248125). Use the exact expression when deciding a close threshold. Both `(0.5, 0.49, 0.005, 0.005)` and `(0.5, 1/6, 1/6, 1/6)` fit the log, but their entropies differ. With only that same probability at two histories, either history can have higher entropy. For a ranking or threshold, first check what the available bounds decide. For a selected probability of 0.99, the entropy is at most `h₂(0.99) + 0.01 log₂(3) < 0.097` bits, where `h₂` is binary entropy. Every history with selected probability 0.5 has at least one bit, so this pair can be ranked from the recorded facts. If the needed comparison remains open, obtain a qualified estimate when worthwhile or use an allocation the evidence already supports.

##### Engineering.Reference:26.4.2.2 - Allocate attempts and reserve the work needed to finish them

Separate a count of complete training trajectories from resource limits such as generated tokens, tool calls and elapsed time. Set aside resources to finish and qualify the original attempts before admitting branches. For example, two extra trajectory places, six extra tool calls and an upper bound of three calls per continuation admit at most two new continuations. Now suppose only three calls remain. Those cover the full individual allowance for one continuation. Two can fit when their joint remaining demand is at most three and two trajectory places remain. Include retries, probability extraction and any pilot in the resource account. Shared prefixes may save work, but their existence does not bound the cost of their continuations. SYSE.51's budgeting principles help retain completion resources; the training sampler described here is a further selected construction.

One ARPO-inspired receiving rule starts N trajectories and reserves M−N of M complete trajectories for branches. Measure K initial generated positions and K positions after actual tool feedback. For the conference paper's literal normalization, define `delta_H = sum_t(H_after,t - H_initial,t)/V`, where V is vocabulary size. This is a scaled change, not the average over K. Choose alpha, beta and a threshold tau; branch when `alpha + beta*delta_H > tau` and both count and resource capacity remain. This strict comparison gives a deterministic decision. For a randomized decision, compare a random draw with a branch probability in [0,1]. The two rules can make different decisions even when delta_H is zero.

To limit repeated allocation to a lineage, this application adds AEPO's proposed linear penalty. Let l count consecutive accepted branches with positive delta_H along that lineage. Start l at zero, use `score = (alpha + beta*delta_H)*max(0,1-0.2*l)`, and require score > tau. On accepting a positive-change branch, increment l for both the continued parent and its new child. Reset it on a later measured transition with nonpositive delta_H. This application chooses those counter and reset conventions. Keep counters per lineage; a fresh start uses a new counter. Finish existing attempts when capacity is exhausted; unused trajectory places may return to fresh starts only when those starts and their completion fit the remaining resources.

AEPO also proposes choosing the split with a pilot. With B available training trajectories after charging the pilot, its paper rule is `m_raw = B*sigmoid(beta*(H_root - H_tool_average))`; higher initial entropy favors fresh starts, and higher post-tool entropy favors branches. Specify comparable windows and the averaging rule. This example chooses `m = min(B,max(1,ceil(m_raw)))` and reserves B−m branch places. For B=16, beta=0.2, H_root=1 and H_tool_average=2 nats, m_raw is 7.202656, giving eight starts and eight branch places. The paper proposes the sigmoid as an allocation heuristic. Its separate linear information-gain proxy does not derive that rule.

The pilot must be affordable before it can inform that choice. Suppose the whole budget permits 48 calls, the completed pilot used three, and each retained training trajectory may require up to three further calls. A conservative count bound is now B=15, so the same rule gives seven starts and eight branch places. Reserving the individual maximum for sixteen trajectories plus that pilot takes 51 calls. With 45 remaining after the pilot, fifteen are covered on those bounds. If the budget rule reserves three calls per trajectory, the team can admit at most fifteen. Under a rule that allows sharing unused calls, ruling out sixteen takes a further argument. Could any permitted combination of sixteen trajectories fit within the remaining 45 calls? For a tighter allocation, use qualified estimates of the resources each remaining continuation needs. When the pilot or probability extraction cannot fit, the fixed split remains an available baseline. The finite run below uses that fixed split and needs no pilot.

##### Engineering.Reference:26.4.2.3 - Execute the selected continuations and prepare their learning records

Use the same task `(n*m)+k` and exact calculator as in 26.4.1. For this run, the old policy selects multiplication with probability 0.9 and the unshifted answer `observed+k` with probability 0.5. Each choice is one generated position with a binary vocabulary. The first-position entropy is 0.325082973 nats; the answer-position entropy after the tool return is 0.693147181. With K=1 and V=2, delta_H is 0.184032104. The analytic policy supplies both full distributions; no sampled look-ahead or extra tool execution is needed to obtain them in this fixture.

Take M=4, N=2, alpha=tau=0.5 and beta=0.2. Two supplied draws, 0.2 and 0.95, select multiplication and addition on `(17,19,5)`. Execute those calls, obtaining 323 and 36. Each saved history now needs only an answer, so an additional continuation needs zero further tool calls in this task. Consider proposals from the first lineage, that same lineage again, and the second lineage. Their scores are 0.536806421, 0.429445137 after the first acceptance, and 0.536806421. Accepting the first and third proposals spends the two reserved places and avoids assigning both to the repeated lineage. Assess this trial priority against fresh starts or a fixed split on the receiving tasks.

Finish each original and its one child using answer draws 0.1 and 0.9. The executed finite environment supplies these records:

| Saved history | Continuation answer | Terminal reward from the task checker | Old probabilities of the two selected decisions |
| --- | --- | --- | --- |
| Multiplication returned 323 | 328 | 1 | (0.9, 0.5) |
| The same multiplication prefix | 329 | 0 | (0.9, 0.5) |
| Addition returned 36 | 41 | 0 | (0.1, 0.5) |
| The same addition prefix | 42 | 0 | (0.1, 0.5) |

Two calculator executions supplied four completed trajectories. Descendants of a saved prefix share the same draw and tool result, so their training records are dependent. For each branch, obtain its later observations and qualified feedback. When those are unavailable, the sampler has produced an allocation or a prefix, not a completed learning example. Return that missing execution or feedback before assigning the branch a reward.

Choose a mean over the two generated decisions of each of these four trajectories. Keep the actual return in the answer decision's history and exclude it from both the output loss and this denominator. Use the population-standard-deviation convention of 26.4.1: rewards `(1,0,0,0)` give advantages `(sqrt(3),-1/sqrt(3),-1/sqrt(3),-1/sqrt(3))`. The code uses zero advantages when reward dispersion is at most 1e-12, including equal rewards. This convention differs from a sample-standard-deviation implementation, which gives `(1.5,-0.5,-0.5,-0.5)`. Choose one with the learning rate and aggregation that consume it. Reweighting a shared prefix or retaining it only once also changes this construction; averaging descendant advantages is not generally equivalent under signed clipping and unequal lengths.

##### Engineering.Reference:26.4.2.4 - Select modulation and the backward operation separately

A later training checkpoint may differ from the sampling policy. For the same records, take current multiplication probability 0.9 and current unshifted-answer probability 0.65. Keep the old probabilities and reward advantages fixed. For each generated position let r be its current selected-action probability divided by its old selected-action probability. The ordinary contribution to the maximized objective is `min(r*A, clip(r,1-epsilon_low,1+epsilon_high)*A)`. Its sign matters: moving a negative advantage outside the minimum changes the operation.

An optional AEPO-inspired intervention forms `A_tilde = A*(1 + a*z_H)`, where z_H standardizes the current token-distribution entropy. Choose the population for standardization. Here it consists of all eight generated positions, with population standard deviation, a=0.2 and zero standardized values when the deviation is at most 1e-12. The current call and answer entropies are 0.325082973 and 0.647446639 nats, so their standardized values are −1 and +1. Their multipliers are 0.8 and 1.2. Calculate these values at the checkpoint and hold them fixed during differentiation, as with the advantages. Obtaining entropy for this operation is distinct from adding an entropy regularization term; an implementation must request the required probability information even when the regularization coefficient is zero.

The multiplier magnifies both positive and negative advantages at higher-entropy positions. A zero advantage stays zero. It can even reverse the reward signal: one zero-entropy position among one hundred positions with entropy log(2) has population-standardized value −10, giving multiplier −1 at a=0.2. This receiving construction stops the modulation branch whenever a multiplier is nonpositive. The unmodulated update remains available. A positive exponential multiplier, a bound or another normalization would be a separately chosen modification. This application chooses both the stop and the neutral treatment of tiny dispersion.

The second intervention changes how an upper-clipped positive term contributes to the update. Define `stop_gradient(r)` to return r's current numerical value while holding that denominator constant during differentiation. Replace the constant upper bound by `(1+epsilon_high)*r/stop_gradient(r)`. The complete term is:

```text
J_t = min(r*A_tilde,
          clip(r, 1-epsilon_low,
               (1+epsilon_high)*r/stop_gradient(r))*A_tilde)
```

Its forward value equals ordinary clipping at the checkpoint. Its backward operation differs. Away from ties, the coefficient multiplying `A_tilde * grad(log current_probability)` is:

| Condition | Ordinary constant-bound clipping | Stopped-denominator upper bound |
| --- | --- | --- |
| A_tilde > 0 and r > 1+epsilon_high | 0 | 1+epsilon_high |
| A_tilde < 0 and r < 1−epsilon_low | 0 | 0 |
| Otherwise | r | r |

To check the selected backward rule by finite differences, perturb the numerator while holding the stopped denominator and entropy weights fixed at the original checkpoint. Recomputing the stopped value at each perturbed point instead checks the ordinary forward function. The backward rule applies to every positive upper-clipped term, regardless of entropy. Entropy modulation can be enabled or disabled independently. This application uses neither an additional dual-clip rule nor a reference-policy penalty.

Keep the two clipping widths separate. For adjusted advantage −1.2, ratio 0.75, epsilon_low=0.2 and epsilon_high=0.28, the selected term is −0.96 and its gradient is zero. The lower test uses 0.8. Substituting the high width would test against 0.72 and incorrectly allow an update. This example follows the lower-width condition in AEPO's appendix and the displayed objective. For a positive advantage above the upper bound, the ordinary rule has a plateau while the selected backward alternative continues to reinforce it. Preserving that distinction does not establish which intervention improves the receiving task.

##### Engineering.Reference:26.4.2.5 - Run the finite construction and use the changed policy

The code executes the two calculator calls and four answer continuations, checks the results and constructs the reward-relative update. Its two bits are the selected generated positions; the actual return remains in their record and contributes no output term. It keeps the population convention, mean over eight terms, detached modulation and ascent rate 0.1 stated above. The repeated proposal is at the same saved prefix; its changed counter, rather than new probability evidence, changes admission. Terminal children need no further counter decisions in this fixture.

```python
from math import exp, log, sqrt

def sigmoid(z):
    return 1 / (1 + exp(-z))

def entropy(probabilities):
    assert all(p >= 0 for p in probabilities)
    assert abs(sum(probabilities) - 1) < 1e-12
    return -sum(p * log(p) for p in probabilities if p)

def standardized(values):
    mean = sum(values) / len(values)
    sd = sqrt(sum((x - mean)**2 for x in values) / len(values))
    return [(x - mean) / sd for x in values] if sd > 1e-12 else [0.0] * len(values)

old = (0.9, 0.5)  # Multiplication, then the unshifted answer.
request = (17, 19, 5)
baseline_H = entropy((old[0], 1 - old[0]))
after_H = entropy((old[1], 1 - old[1]))
delta_H = (after_H - baseline_H) / 2  # One position, vocabulary size two.

# Execute two starts. The exact calculator is retained external support.
roots = {}
training_calls = 0
for name, draw in (("A", 0.2), ("B", 0.95)):
    multiply = int(draw < old[0])
    n, m, k = request
    observed = n * m if multiply else n + m
    training_calls += 1
    roots[name] = {"bit": multiply, "observed": observed, "forks": 0}

# Only parent-lineage counters are needed before these terminal continuations.
reserve = 2
allocation = []
for name in ("A", "A", "B"):
    lineage = roots[name]
    score = (0.5 + 0.2 * delta_H) * max(0, 1 - 0.2 * lineage["forks"])
    accept = reserve > 0 and score > 0.5
    allocation.append((name, round(score, 9), accept))
    if accept:
        lineage["forks"] += 1
        reserve -= 1
assert [r[2] for r in allocation] == [True, False, True]
assert reserve == 0 and training_calls == 2

# Each saved prefix now has its original and one new continuation.
# Only answers remain in this fixture, so forks require no further tool call.
records = []
for name, prefix in roots.items():
    assert prefix["forks"] == 1
    for draw in (0.1, 0.9):
        answer_bit = int(draw < old[1])
        answer = prefix["observed"] + request[2] + (1 - answer_bit)
        records.append({
            "histories": (request, (request, ("call", prefix["bit"]),
                                    ("return", prefix["observed"]))),
            "bits": (prefix["bit"], answer_bit),
            "old_probabilities": (old[0] if prefix["bit"] else 1 - old[0],
                                  old[1] if answer_bit else 1 - old[1]),
            "answer": answer,
            "reward": int(answer == request[0] * request[1] + request[2])})
assert [r["reward"] for r in records] == [1, 0, 0, 0]

# A later training checkpoint, evaluated on the same old-policy records.
current = (0.9, 0.65)
logits = [log(p / (1 - p)) for p in current]
advantages = standardized([r["reward"] for r in records])
position_H = [entropy((p, 1 - p)) for p in current]
all_H = position_H * len(records)  # Eight generated positions; no return token.
z_H = standardized(all_H)

def update(modulate=False, follow_upper=False):
    count = 2 * len(records)
    gradient = [0.0, 0.0]
    objective = 0.0
    for i, record in enumerate(records):
        for j, bit in enumerate(record["bits"]):
            multiplier = 1 + 0.2 * z_H[2*i + j] if modulate else 1.0
            if multiplier <= 0:
                raise ValueError("Linear modulation would reverse or erase the signal")
            advantage = advantages[i] * multiplier
            p = current[j]
            probability = p if bit else 1 - p
            ratio = probability / record["old_probabilities"][j]
            objective += min(ratio * advantage,
                             max(0.8, min(1.2, ratio)) * advantage) / count
            if advantage > 0 and ratio > 1.2:
                coefficient = 1.2 if follow_upper else 0.0
            elif advantage < 0 and ratio < 0.8:
                coefficient = 0.0
            else:
                coefficient = ratio
            gradient[j] += coefficient * advantage * (bit - p) / count
    changed = [sigmoid(z + 0.1*g) for z, g in zip(logits, gradient)]
    return objective, gradient, changed

def act(probabilities, request, draws):
    n, m, k = request
    observed = n * m if draws[0] < probabilities[0] else n + m
    return observed + k + (0 if draws[1] < probabilities[1] else 1)

print("allocation", allocation)
for modulate, follow_upper in ((False, False), (True, False), (False, True), (True, True)):
    objective, gradient, changed = update(modulate, follow_upper)
    print(modulate, follow_upper, round(objective, 9),
          [round(x, 9) for x in gradient], [round(x, 9) for x in changed])
assert act(update()[2], (12, 13, 5), (0.5, 0.65)) == 162
assert act(update(True, True)[2], (12, 13, 5), (0.5, 0.65)) == 161
```

Each row starts from the same current checkpoint and uses the same old-policy records:

| Entropy modulation | Upper-bound backward operation | Mean forward value | New (multiplication, unshifted-answer) probabilities |
| --- | --- | --- | --- |
| Off | Ordinary clipping | 0.050518149 | (0.901291559, 0.649252595) |
| On | Ordinary clipping | 0.060621778 | (0.901034441, 0.649103026) |
| Off | Stopped denominator | 0.050518149 | (0.901291559, 0.651320527) |
| On | Stopped denominator | 0.060621778 | (0.901034441, 0.651584354) |

For the last row, the mean update direction is `(0.115470054,0.069715045)`. With ordinary clipping and no modulation it is `(0.144337567,-0.032836797)`. The successful unshifted answer is upper-clipped, while a failed unshifted answer contributes a negative term; this explains the ordinary answer probability's decrease in this batch. The alternative backward operation restores the successful term's positive contribution. The table also shows why equal forward values cannot identify the implemented backward operation.

Both changed policies use the calculator. With the new request `(12,13,5)` and stipulated draws `(0.5,0.65)`, the ordinary update returns 162, while the last row returns 161. Reset the request history and retain the chosen parameters and tool. This exhibits consumption of the finite update; the chosen draws and one conditional batch do not estimate effectiveness. The independent arithmetic operations, interface meanings and task checker are supplied capabilities. A language-model implementation must accumulate the selected generated-token contributions through its actual shared parameters, execute its optimizer and retain the support on which its later behavior depends.

Change the probability-access condition before generalizing the example. The binary full distributions above make its entropy calculations possible. If a four-outcome API instead supplies only selected probabilities, use the ranges consistent with those probabilities. Disjoint ranges settle an entropy ranking. Where both orders remain possible, the same data can still support recorded action ratios. Preserve the available outcome update or fixed allocation, and obtain the missing information only if the intended intervention justifies its cost. Change the branch history separately: the same measured delta_H can admit an unbranched lineage and reject another with l=1.

##### Engineering.Reference:26.4.2.6 - Compare another modulation and assess the complete arrangement

The direction and unit of entropy weighting are design choices. [AEM v3, 8 May 2026, §§3–5 and Algorithm 1](https://arxiv.org/abs/2605.00425v3) proposes a different one: average token entropy within each response ending before an environment transition, then compare those response averages across a prompt's rollout group. With range at least 0.1, min-max normalize the means to u, calculate `w = exp(-u/temperature)`, and divide each weight by the group's mean weight. Hold the resulting positive coefficients fixed and multiply a qualified advantage, using the same coefficient for the response's generated tokens. For example, retain the episode's terminal advantage on those positions; weighting it supplies no new judgement of that response's correctness. A range below 0.1 gives coefficients one. Select numerical stabilizers and response boundaries in the implementation.

For two response means 0.2 and 0.8 nats at temperature one, negligible stabilizers give coefficients 1.462117157 and 0.537882843. Advantages `(−1,+1)` become approximately `(−1.462117157,+0.537882843)`: the lower-entropy response receives stronger discouragement. Means 0.20 and 0.25 instead trigger the neutral case. This construction changes the measured unit, normalization population and weighting direction relative to the token-level linear choice above. Its source analysis uses a natural-gradient update while holding the visited-state distribution fixed; its practical proxy and shared-parameter setting retain limitations. A larger entropy, a positive coefficient or this later proposal's publication date cannot alone choose the better intervention for the receiving work.

Compare complete configurations on separate task instances and account for shared-prefix dependence when splitting data. Hold the task, reward meaning, available tools and assessment procedure fixed when testing a sampler, modulation or backward change; vary those interventions separately before attributing a gain to one. Count pilot generation, probability extraction, failed attempts, training and later execution. Include successful alternatives and older required behavior, and keep a recoverable baseline. When repeated adaptive comparison has consumed the assessment cases, obtain a suitable new assessment basis. Revert or repair the relevant operation if it costs more without improving the required result or loses previously useful behavior.

Use this training construction when the training task calls for this kind of policy change and you can obtain the observations the intervention needs. SYSE.51 governs later allocation of inference effort; SYSE.50 needs its own qualified basis for deciding assistance. The measured token or response entropy here does not establish either an agent's need for help or how much Method structure it can acquire. Those questions retain their performer, representation, support and learning conditions.


#### Engineering.Reference:26.4.3 - Learn a strategy together with its execution

Use this application when an agent first chooses a way of solving a task and then makes decisions within that way. A promising strategy can initially be executed poorly. Rewarding only the average observed outcome may discard it; rewarding its best outcomes may instead favor luck. The engineer needs to decide what the strategy score estimates, learn the conditional execution, and examine the resulting complete policy.

The construction requires a policy that exposes a generated strategy, repeatable task starts, qualified outcome feedback, selected-action probabilities and access to update the policy. If the agent has only one undivided output, [26.4.1](#engineeringreference2641---learn-from-interleaved-actions-and-observations) supplies the outcome update without requiring a new plan variable. A known adequate controller can also settle the task without training.

[StraTA v2, §§3–4](https://arxiv.org/pdf/2605.06642v2) supplies the combination used here: generate several natural-language strategies from the initial task, keep each strategy fixed during its executions, compare strategies across that task, compare actions within each strategy, and train both. The plan is an input to execution. If observations require changing it during an episode, obtain a revision operation through [SYSE.47](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse47---construct-and-revise-an-agents-execution-procedure); the fixed-plan construction does not perform that revision.

##### Engineering.Reference:26.4.3.1 - Choose what the strategy score is meant to improve

Begin with the later use. If deployment makes one attempt, evaluate its expected return under the execution policy available then. If deployment selects the best of several attempts, retain those attempts, selection facilities and costs in the comparison. Training can use an optimistic score to explore a strategy whose execution may improve, while the receiving assessment still measures ordinary single-use performance.

For each task, generate N strategy decisions. For each sampled strategy, reset the task and execute M continuations under the same frozen old policy. Retain the generated strategy once, the M execution histories, their outcomes and their old action probabilities. A shared strategy followed by M continuations is one sampled strategy with M conditional executions. Resetting must restore the relevant environment as well as context; a repeated mutation against a live service is not such a reset.

Select the strategy statistic. The mean over all M outcomes estimates performance under the sampled execution arrangement. StraTA instead averages the best K outcomes to emphasize promising execution. Declare an integer `1 <= K <= M`. If K is derived from a fraction, specify rounding and reject an empty selection: [StraTA's implementation](https://github.com/xxyQwQ/StraTA/tree/592238b7dfd6fb51566cbd631be9c97b6fa34915) uses `int(delta*M)`, which can select zero outcomes.

The top-K statistic combines execution opportunity, uncontrolled variation and selection over attempts. To interpret a favorable tail as something the learner can acquire, obtain a discriminating intervention or a qualified consequence model. [MMP.8.SD:4.2 through MMP.8.SD:4.4](https://github.com/ailev/FPF/blob/main/DPFs/Foundational%20Thinking%20DPF%20Suite/MATHEMATICAL-MODELING-PRACTICE-DPF.md#mmp8sd42---construct-how-an-action-changes-the-world-and-the-available-information) compares actions with their available continuations. [FPF C.40:4.7](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c4047---develop-a-way-by-what-its-use-produces) requires performing allowed inner learning before crediting a candidate with the result it would produce after that learning. Specify that learning procedure and allowance, execute it, then compare its later policy.

##### Engineering.Reference:26.4.3.2 - Construct the two learning comparisons

Let `R_ij` be execution j's reward under strategy i, and `B_i` its chosen strategy statistic. Standardize the N values B to obtain strategy advantages `A_strategy_i`. Separately standardize the M rewards within each strategy to obtain `A_action_ij`. This application uses population standard deviations and zero advantages when dispersion is at most `1e-12`. A group with no variation supplies no relative preference; obtain discriminating experience when that missing preference matters.

For each recorded decision, divide its current probability by its fixed old probability, conditional on the same history. The strategy history contains the initial task. An execution history also contains its fixed strategy and any observations already received. Future outcomes enter the learning signal after execution, not the earlier decision input. Use the observation mask and historical conditioning of 26.4.1.

The finite construction below has one generated strategy position and one action position. Its complete surrogate is:

```text
f(r, A) = min(r*A, clip(r, 0.8, 1.2)*A)
J = mean_over_N_strategies[f(strategy_ratio, A_strategy)]
  + mean_over_N_strategies[
      mean_over_M_executions[f(action_ratio, A_action)]
    ]
```

Maximize J, keeping the two groupings intact. Their coefficients are both 1 here, with no reference-policy penalty. For a token implementation of this application, replace each strategy term by the mean of f over that strategy's generated tokens, and each execution term by the mean over all its generated action tokens. External observations condition later tokens and contribute no optimized position. This reduction gives each strategy and each of its completed executions the stated weight. The source trainer's per-step, token-sum reduction is a different choice when lengths vary; use the weighting of the implementation you select for the comparison.

##### Engineering.Reference:26.4.3.3 - Generate attempts, update and use the result

Consider two supplied strategies P and Q, each admitting actions a and b. In the qualified deterministic fixture, P,a returns 1, P,b returns 0, and either Q action returns 0.4. Three independent logits determine `p=Pr(P)`, `s=Pr(a|P)` and `t=Pr(a|Q)`. All start at zero, so the probabilities are 0.5. The choices and their meanings are supplied capabilities; the learner changes how often it selects them.

The code uses declared draws to generate P and Q once each and four executions per strategy. Those draws make the finite calculation reproducible; they are not a random-sample performance assessment. With K=2, P's outcomes `(1,0,0,0)` give strategy score 0.5 and Q's `(0.4,0.4,0.4,0.4)` give 0.4. Strategy advantages are `(+1,-1)`. P's action advantages are `(sqrt(3),-1/sqrt(3),-1/sqrt(3),-1/sqrt(3))`; Q's are zero.

```python
from math import exp, sqrt

def sigmoid(z):
    return 1 / (1 + exp(-z))

def standardize(xs):
    mean = sum(xs) / len(xs)
    sd = sqrt(sum((x - mean)**2 for x in xs) / len(xs))
    return [(x - mean) / sd for x in xs] if sd > 1e-12 else [0.0] * len(xs)

def outcome(plan, action):
    return float(action == "a") if plan == "P" else 0.4

old_z = [0.0, 0.0, 0.0]
old = [sigmoid(z) for z in old_z]
task = "one P/Q task with the supplied action meanings"
groups = []
for draw in (0.2, 0.8):
    plan_bit = int(draw < old[0])
    plan = "P" if plan_bit else "Q"
    slot = 1 if plan_bit else 2
    group = {"bit": plan_bit, "history": task, "slot": slot,
             "old": old[0] if plan_bit else 1 - old[0], "runs": []}
    for action_draw in (0.1, 0.7, 0.8, 0.9):
        bit = int(action_draw < old[slot])
        action = "a" if bit else "b"
        group["runs"].append({
            "history": (task, plan), "bit": bit, "action": action,
            "old": old[slot] if bit else 1 - old[slot],
            "reward": outcome(plan, action)})
    groups.append(group)

K = 2
assert all(1 <= K <= len(g["runs"]) for g in groups)
scores = [sum(sorted((r["reward"] for r in g["runs"]), reverse=True)[:K]) / K
          for g in groups]
plan_advantages = standardize(scores)
for g in groups:
    g["advantages"] = standardize([r["reward"] for r in g["runs"]])

def term(probability, bit, old_selected, advantage):
    selected = probability if bit else 1 - probability
    ratio = selected / old_selected
    value = min(ratio * advantage, min(1.2, max(0.8, ratio)) * advantage)
    saturated = ((advantage > 0 and ratio > 1.2)
                 or (advantage < 0 and ratio < 0.8))
    derivative = 0.0 if saturated else ratio * advantage * (bit - probability)
    return value, derivative

def objective_and_gradient(zs):
    ps = [sigmoid(z) for z in zs]
    total, gradient = 0.0, [0.0, 0.0, 0.0]
    for g, advantage in zip(groups, plan_advantages):
        value, derivative = term(ps[0], g["bit"], g["old"], advantage)
        total += value / len(groups)
        gradient[0] += derivative / len(groups)
        for record, action_advantage in zip(g["runs"], g["advantages"]):
            value, derivative = term(ps[g["slot"]], record["bit"],
                                     record["old"], action_advantage)
            weight = 1 / (len(groups) * len(g["runs"]))
            total += weight * value
            gradient[g["slot"]] += weight * derivative
    return total, gradient

_, gradient = objective_and_gradient(old_z)
new_z = [z + 0.3 * g for z, g in zip(old_z, gradient)]
new = [sigmoid(z) for z in new_z]

def use(ps, draws):
    plan = "P" if draws[0] < ps[0] else "Q"
    slot = 1 if plan == "P" else 2
    action = "a" if draws[1] < ps[slot] else "b"
    return plan, action, outcome(plan, action)

def expected_return(ps):
    return ps[0] * ps[1] + (1 - ps[0]) * 0.4

assert use(old, (0.52, 0.51)) == ("Q", "b", 0.4)
assert use(new, (0.52, 0.51)) == ("P", "a", 1.0)
assert standardize([0.4] * 4) == [0.0] * 4
print(gradient)
print(new, expected_return(old), expected_return(new))
```

The gradient is `(0.5,sqrt(3)/8,0)`. One ascent step of 0.3 gives `(p,s,t)=(0.5374298453,0.5162322701,0.5)`. The complete policy's expected single-use return under the supplied model increases from 0.45 to 0.4624666909. The later run uses both the changed strategy probability and the changed conditional action probability. One can choose P,a directly from the known deterministic table. The update illustrates how strategy and execution probabilities change together.

This run consumes two strategy generations and eight task executions before the two displayed later executions. A language-model trial must also budget generated tokens, resets, feedback and any selected judges. [26.4.2](#engineeringreference2642---allocate-training-attempts-and-select-the-update) makes that allocation explicit. Embedding-based strategy selection or a self-judge adds its own computation and qualification; neither facility is needed by this finite version. Continue training with the current-to-old ratios and chosen clipping rule, refreshing rollout policy and experience when required by the recipe.

##### Engineering.Reference:26.4.3.4 - Change the inference when success is not controllable

Now suppose qualified environment evidence says that P succeeds with probability 0.25 independently of a or b, while Q still returns 0.4. The same eight observations remain possible. The top-half update remains numerically the same, but single-use expected return is now `U=0.4-0.15*p`: it falls from 0.325 to 0.3193855232. Changing P's action distribution cannot raise its success probability under this model.

For this changed task, compare strategy values 0.25 and 0.4. At the old equal mixture, their credits are −0.075 and +0.075. A plan-only expected-credit update has gradient −0.0375 for the plan logit; a separate first step of 0.3 gives `p=0.4971875297` and `U=0.3254218706`. This alternative update starts from the original policy. Averaging all four recorded outcomes would also favor Q here, but observations from one small group alone cannot establish either consequence model.

If controllability is unresolved, keep the optimistic score as an exploration choice with a bounded cost, obtain discriminating evidence when worthwhile, and assess the resulting learner on the intended later use. Retain the uncertainty if the available experiment cannot distinguish the models. Improved execution after a learning intervention, reproduced under suitable task conditions, can support a learnability claim that a maximum observed reward cannot.

For a shared language model, strategy and execution updates can interfere through shared parameters even though the loss has separate groups. Compare the complete trained policy, older useful behavior and resource cost through SYSE.45:4.4. Reopen the affected construction when the plan stops matching current observations, the outcome checker rewards a proxy, or the later work changes from one attempt to best-of-many selection.



#### Engineering.Reference:26.4.4 - Learn actions whose value persists across sessions

Use this application when a present action costs effort but changes information that the agent can use after the current session ends. Consulting an expert may lose on today's reward and save later work; an obsolete or incorrect retained answer can cause later failures. To train that choice, include the continuation made possible by the resulting memory.

The immediate target here is a policy parameter controlling whether to consult. The consultation supplies an answer, a memory operation retains it, and a later controller uses it when applicable. [SYSE.50](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse50---construct-and-calibrate-an-agents-assistance-policy) qualifies the help and its availability; [SYSE.43](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse43---maintain-external-memory-for-continuing-work) supplies retained information and its further use. Parameter learning uses SYSE.45 and CMP.7. Storing a new answer can change later performance while the policy weights stay fixed. Train the consultation policy only when the expected benefit of changing when it consults warrants the work.

##### Engineering.Reference:26.4.4.1 - Obtain continuation credit at the session boundary

Select the horizon and reward meaning through MMP.8.SD. A session boundary may clear working context while retaining memory. Save the information needed to continue: memory contents and applicability, the next-session information already available, remaining resources and horizon. Two identical text memories can have different values when one has more opportunities for use or a different validity condition. Reset only what the intended later arrangement resets.

Freeze an old policy. Collect complete multi-session attempts, recording the actions taken, observations, memory transitions and task rewards. From each relevant boundary state, obtain the old policy's remaining return: execute continuations from a saved state when resets are possible, evaluate a qualified transition model, or fit a value estimator to observed state/return-to-go pairs. Include the cost of obtaining these values. A changed query population or unavailable reset can require another estimator or a narrower conclusion.

For an undiscounted finite horizon, the session signal used by [AGILE, NeurIPS 2024, Appendix A](https://proceedings.neurips.cc/paper_files/paper/2024/file/097c514162ea7126d40671d23e12f51b-Paper-Conference.pdf) has the form:

```text
session_signal = observed_session_reward
               + V_old(after_state) - V_old(before_state)
```

Here `V_old(state)` is expected remaining reward under the frozen old continuation, and terminal value is zero. The after-state includes the memory the session produced. Subtracting the before-value compares the session with the old policy from the same starting condition. Estimate and freeze these quantities for the selected update. Approximation error can reverse a small advantage; examine whether the estimated difference is adequate for the intended reliance.

Partition the collected attempts into sessions with those boundary states. Supply the signal to the generated decisions in the session, preserving their historical inputs and old probabilities. Use a specified update, such as the clipped generated-position mean in [26.4.1](#engineeringreference2641---learn-from-interleaved-actions-and-observations), then recollect experience or refit values as the selected training procedure requires. Sessions remain related through retained state; cutting the transcript into pieces does not make their observations independent. If a discounted criterion is chosen, derive the boundary discount for the elapsed duration instead of reusing the undiscounted equation unchanged.

##### Engineering.Reference:26.4.4.2 - Execute continuations, obtain a first update and retain its result

An engineer training a controller wants to know whether paying for advice today helps on a later task after the working context has been cleared. Compare the immediate gain and cost with the value of the state that each choice leaves for the next session. Use the same distribution of later tasks for both choices. The following two-session calculation lets the engineer change how often an answer can be reused and see whether the preferred first action changes. In either session, the supplied self-answering operation succeeds with probability 0.75. Consulting in the first session obtains a correct answer at cost 0.3 and stores a verified entry. Only this action writes memory. After context reset, the second question is related with probability 0.4. Here a related question is one to which the stored answer applies unchanged. A fixed controller reuses it on such a question and answers independently otherwise. There are no other costs or discounts. The learned logit controls only the first consultation probability, initially 0.5; answer generation, retrieval and applicability recognition are supplied operations.

The code obtains future values by executing a declared population of twenty continuations from each of two boundary states: empty memory and retained verified entry. Eight questions are related and twelve are new. Each block of four supplied self-answering outcomes has three successes. The resulting continuation means are 0.75 and 0.85. All repetitions of each boundary state have the same future law in this fixture, so one set of twenty continuations can supply that state's estimate. Count the forty continuations as additional training work. Each later use of an estimate relies on the same twenty continuations from that state.

```python
from math import exp

def sigmoid(z):
    return 1 / (1 + exp(-z))

def first_session(consult, self_draw):
    # The fixture's expert is correct; only consultation stores its answer.
    memory = {"related": "verified answer"} if consult else {}
    reward = 0.7 if consult else float(self_draw < 0.75)
    return reward, {"memory": memory, "context": (), "remaining": 1}

def continue_session(state, query, self_draw):
    assert state["context"] == () and state["remaining"] == 1
    if query in state["memory"]:
        return 1.0
    return float(self_draw < 0.75)

def construct_update(related_count):
    assert 0 <= related_count <= 20 and related_count % 4 == 0
    self_draws = (0.1, 0.3, 0.6, 0.9)
    future_cases = [
        ("related" if i < related_count else "new", self_draws[i % 4])
        for i in range(20)]
    records = []
    for i, action_draw in enumerate((0.1, 0.2, 0.3, 0.4, 0.6, 0.7, 0.8, 0.9)):
        bit = int(action_draw < 0.5)
        reward, after = first_session(bool(bit), self_draws[i % 4])
        records.append({
            "history": ("first question", "empty memory", "two sessions left"),
            "bit": bit, "old_probability": 0.5, "reward": reward, "after": after})
    # These two state classes are equivalent within each class in this fixture.
    after_states = {r["bit"]: r["after"] for r in records}
    values = {
        bit: sum(continue_session(state, query, draw)
                 for query, draw in future_cases) / len(future_cases)
        for bit, state in after_states.items()}
    targets = [r["reward"] + values[r["bit"]] for r in records]
    before_value = sum(targets) / len(targets)
    signals = [target - before_value for target in targets]
    # One initial ascent step at the unchanged rollout policy; ratios equal 1.
    gradient = sum(a * (r["bit"] - 0.5)
                   for a, r in zip(signals, records)) / len(records)
    probability = sigmoid(0.3 * gradient)
    return probability, gradient, values, before_value, records

new_probability, gradient, values, baseline, records = construct_update(8)
assert abs(values[0] - 0.75) < 1e-12
assert abs(values[1] - 0.85) < 1e-12
assert abs(baseline - 1.525) < 1e-12
assert abs(gradient - 0.0125) < 1e-12

def use(probability, action_draw, future_query_draw, self_draws):
    consult = action_draw < probability
    first_reward, after = first_session(consult, self_draws[0])
    query = "related" if future_query_draw < 0.4 else "new"
    second_reward = continue_session(after, query, self_draws[1])
    return consult, bool(after["memory"]), first_reward + second_reward

assert use(0.5, 0.5005, 0.2, (0.9, 0.9)) == (False, False, 0.0)
assert use(new_probability, 0.5005, 0.2, (0.9, 0.9)) == (True, True, 1.7)
without_recurrence = construct_update(0)
assert abs(without_recurrence[1] + 0.0125) < 1e-12
print(new_probability, gradient, values, baseline)
print(without_recurrence[:4])
```

The eight first-session records contain four consultations and four self-answers. Their mean immediate rewards are 0.7 and 0.75. Adding the estimated continuation yields conditional total values 1.55 and 1.5; their equal old mixture is 1.525. The code centres the signals on this balanced empirical mixture. For sampled training data, select and qualify the value and baseline estimators used by the trainer. The balance in this example does not establish that a sample-based estimator is unbiased.

The gradient 0.0125 changes the consultation probability to 0.5009374989. Under the stated law, expected two-session return changes from 1.525 to 1.5250468749. The displayed later runs use draws near the changed decision boundary to expose the changed action and subsequent use of retained memory. They estimate no empirical improvement rate. The initial training run uses eight first sessions, including four consultations, and forty future continuations; the two later runs add four sessions and one consultation. The separate no-recurrence construction repeats those 48 training sessions under its changed condition.

The updated probability persists into the later run; context clears at the boundary and the stored answer persists. Distinguish the policy update, retained memory and cleared context when attributing a change in performance. If the experiment also removes the expert or changes memory retrieval, include those conditions in the comparison.

##### Engineering.Reference:26.4.4.3 - Recalculate recurrence and the reliability of help

When no later question is related, both after-states have continuation value 0.75. Consulting then totals 1.45 and self-answering 1.5. The code performs a separate update from the original probability, with gradient −0.0125 and result 0.4990625011. Repeatedly paying for information that will not be used has no future benefit in this model. A different horizon, retention cost or query population changes the same continuation calculation.

Now suppose consultation is correct with probability `q`, its answer is stored without verification, and the controller reuses it whenever the later question is related. Related questions in this model have the same correct answer. Reuse carries an error forward just as it carries a correct answer. Let `r` be the probability of a related question, `c` the consultation cost, and `s` the success probability of answering unaided on either date, including a new question after consultation. The added value of reuse depends on how often the later question is related *and* the stored answer is correct. Denote this joint probability by `u`.

```text
value_self = 2*s
value_consult = q - c + u + (1-r)*s
max(0, q+r-1) <= u <= min(q, r)
```

If consultation is as reliable when the later question is related as it is overall, `u=r*q` and the advantage is `(1+r)*(q-s)-c`. With `s=0.75, r=0.4, c=0.3, q=0.9`, that assumption gives 1.41 for consultation. Even without it, the possible joint probabilities run from 0.3 to 0.4. The resulting values range from 1.35 to 1.45, all below the unaided value of 1.5. At cost 0.2 the range would be 1.45 to 1.55. Then the dependence could decide the choice. These bounds follow because the two events can overlap by at most the smaller marginal probability, and their union has probability at most one. This fixture stores unverified information. Use its feedback and memory transitions. Verification before storage has its own accuracy, cost and possible rejection. Expiry or changed applicability also changes the retrieval rule. SYSE.50 supplies the help qualification and SYSE.43 the corresponding retention/use repair.

When the consultation advantage is small compared with plausible value-estimation error, retain a supported baseline or obtain a discriminating continuation sample if its value warrants the work. Qualification of the expert alone cannot settle recurrence, and accurate recall cannot make an inapplicable answer useful.

##### Engineering.Reference:26.4.4.4 - Choose a different estimator or a different learned memory operation

AGILE Appendix B.4 uses a heuristic instead of an estimated continuation value: when a later similar question exists in the training sequence, give bonus `beta/(n+1)`, where n counts previous similar stored questions. For a training sequence with a known later recurrence, beta=0.1 and n=0 give a consultation proxy of 0.8 against 0.75 for answering independently. With n=3 the proxy is 0.725. With no recurrence it is 0.7. Before the second question is known, n=0 and the original recurrence probability of 0.4 give an expected proxy of 0.7 + 0.4 × 0.1 = 0.74. The proxy then favours answering independently. The two-session calculation favours consultation because reuse raises the chance of a correct second answer from 0.75 to 1 when the question recurs. The bonus encodes recurrence and repetition. It does not measure the gain obtained in a later session. Use it as an alternative to the value construction, or derive a justified combined objective; adding it to an already credited future benefit would count that presumed benefit twice. Later questions can supply training labels while remaining unavailable during live action selection.

AGILE's historical construction explains the session-value connection. Its [released runner](https://github.com/bytarnish/AGILE/tree/8213312983e8ba6787fd854b87d83b2776166884) supplies dataset-correct consultation answers and cached reflection; that repository edition does not supply the Appendix A PPO trainer. A receiving implementation must provide the selected optimizer and any uncached reflection operation it requires. Compare a direct decision rule when the relevant consequence model is already known, as it is in the finite fixture.

If the target is learning how to extract facts and edit persistent memory, [Memory-R2 v1, §§3–4 and Appendix A](https://arxiv.org/pdf/2605.21768v1) offers a different controlled-feedback construction. A shared model performs extraction and memory editing with different prompts. A fixed answering module evaluates the resulting memory on gold questions whose evidence is attributed to sessions. The construction proceeds as follows:

1. Generate several full memory-construction trajectories from the same conversation. Cache each pre-session memory. Evaluate each terminal memory on the question subsets associated with each session, subtract the selected memory-size penalty, and standardize these rewards across full trajectories separately for each session.
2. Select sessions for additional local trials. For each, choose one cached pre-session memory as the common starting point and generate several new executions of that session. Evaluate their resulting memories on that session's question subset, with the same reward meaning at the local horizon, and standardize within this local group.
3. Assign each extraction or editing step the advantage from its own global or local group. Keep old and current probabilities for its generated tokens and the histories in which they were generated. Train the shared model using the selected step reduction below; preserve the global branch because the session-local questions do not assess every later consequence.
4. Begin with an affordable shorter horizon, retain a candidate selected using separate validation, and extend the number of sessions when the resulting memory operations support that use. The source uses 8, then 16, then 32 sessions; another task needs its own justified allowance.

The source reward uses mean answer F1 on the selected question subset. Its size penalty is `max(0, memory_tokens - alpha*cumulative_input_tokens) / cumulative_input_tokens`, scaled by `lambda_comp` and subtracted from that F1. Global rewards use terminal memory and terminal input length; local rewards use the selected session's resulting memory and cumulative length through that session. Obtain nonempty evaluable question subsets and positive input length, or select a specified handling rule before computing this reward. Each advantage subtracts its own group's mean and divides by its standard deviation plus a chosen positive stabilizer. For a receiving implementation, use the population standard deviation and retain that convention with the learning rate; equal group rewards then yield zero advantages.

Memory-R2 also changes the reduction. For a generated step u it forms `rho_u = exp(mean_generated_tokens(log p_current - log p_old))`, a geometric mean of token ratios, and assigns the group's advantage to that step. Define `f_epsilon(r,A)=min(r*A,clip(r,1-epsilon,1+epsilon)*A)`. Its dual-clipped reward surrogate is `f_epsilon(rho_u,A)` for nonnegative A and `max(f_epsilon(rho_u,A),c*A)` for negative A, with `c>1`. Minimize the negative mean of those step terms over both branches, minus `beta_ent` times mean token entropy, plus `beta_kl` times mean token KL divergence from the selected reference policy. Keep that reference distinct from the rollout policy supplying the old probabilities. This differs from averaging individually clipped token terms in 26.4.1. Choose the clipping, regularization, group sizes and local selection probability. The local selection probability changes both computation and the influence of local feedback.

This branch needs memory snapshots, a fixed answerer, gold answers with session-evidence attribution, and extra rollouts. With n full trajectories of T sessions and m local executions for each of b selected sessions, it uses `n*T + m*b` session executions before feedback costs. The local comparison isolates alternatives from one starting memory. Different actions normally produce different later states. Full-trajectory learning can use those later outcomes even when the states diverge. Select local trials for the attribution they can supply, and retain the full-horizon question.

Choose among a qualified value estimate, a heuristic and controlled memory trials according to the target operation, available observations and whole development cost. The learned consultation choice and the learned memory editor need different action records and feedback even when both serve later information use. Assess the resulting complete arrangement through SYSE.45:4.4, including stale entries, changed questions, fallible help and older useful behavior.



#### Engineering.Reference:26.4.5 - Transfer a procedure through teacher-guided learning

Use this application when repeated prompting, planning or expert assistance supplies a useful procedure, and the engineer needs to obtain a policy that can perform its decisions with less recurring guidance. Copying a final answer can lose the response to an intermediate observation. Copying every teacher decision can instead preserve an error. Choose what the student can learn from the available histories and feedback, compute the resulting update, then execute the changed policy with its retained support.

The construction needs qualified interaction records, access to change the student's parameters and an executor for subsequent trials. Ordinary Python, probabilities and differentiation are sufficient for the finite example below. A known direct rule can settle the example more cheaply; use learning in a receiving task only when its development and later-use costs warrant it. When the intended change is an external workflow or reusable instruction, follow SYSE.47 or SYSE.48 instead.

[FPF C.40:4.7](https://github.com/ailev/FPF/blob/main/FPF-Spec.md#c4047---develop-a-way-by-what-its-use-produces) supplies the loop of executing the student, obtaining teaching targets on its reached histories, fitting it and executing again. [CMP.7](https://github.com/ailev/FPF/blob/main/DPFs/Foundational%20Thinking%20DPF%20Suite/COMPUTATIONAL-THINKING-DPF.md#cmp7---construct-a-learner-from-examples-and-feedback) constructs the learner; CMP.6 supplies finite update calculation. [MMP.8.SD](https://github.com/ailev/FPF/blob/main/DPFs/Foundational%20Thinking%20DPF%20Suite/MATHEMATICAL-MODELING-PRACTICE-DPF.md#mmp8sd---construct-a-sequential-decision-model-from-information-and-consequences) determines which information is available before each decision. The additional work here is selecting and connecting hard targets, teacher distributions, outcome feedback and changes to the teaching arrangement.

##### Engineering.Reference:26.4.5.1 - Recover the procedure and the observations it needs

Suppose an assistant must report the checked status of a job. A read-only service returns `pending` or `committed`. A report of completion requires the latter observation; a request to inspect the job is not that observation. If the supplied interface has become obsolete, it returns `schema_error`. A supported recovery can obtain the current interface and inspect again.

The external teacher can demonstrate three useful executions:

- inspect → pending → report pending;
- inspect → committed → report complete;
- inspect → schema error → obtain the current interface → inspect again → pending → report pending.

Retain the schema error and its successful recovery in the third execution. Its failed call produced information that the later decisions use. Repeating that call indefinitely, inventing a committed response or labelling its old observation as the result of a different action would change the procedure. Qualify the demonstrated decisions against the service contract and records, including where the information came from. A correct final report alone does not qualify an invented explanation or a leaked answer.

For a larger teacher arrangement, run its configured planner, executor and checking contributions; retain the decisions in order and the observations returned by the execution. Then select the recurring decisions to teach. [Chain-of-Agents v1, §§3–5](https://arxiv.org/pdf/2508.13167v1) serializes role-labelled contributions for supervised fitting, followed by a separate reward-learning stage. Its observation tokens condition later decisions but receive no direct prediction loss. The fitted model still uses a runner, tools and prompts; its web arrangement also retains an external summarizer. Role tags inside one policy therefore describe generated functions, not independent performers or transferred organizational authority.

Use [26.4.1](#engineeringreference2641---learn-from-interleaved-actions-and-observations) for the ordered-history and observation-mask construction. Preserve a correct recovery when qualifying demonstrations; choose any minimum-length, reflection or success filter for the receiving behavior. CoA's reported filters and configurations are research choices. Its published script and paper differ on web training durations, and one displayed investigation retrieves an evaluation dataset's answer. Reconcile the intended run and evidence provenance before using those records to demonstrate independent investigation or a faithful procedure.

The job-status example uses four decision histories. It groups histories only where the stipulated service contract makes the current state sufficient: inspections are read-only, no effect remains pending from an earlier failed call, and the recovered interface supplies the same status meaning.

| History available to the policy | Choice 1 | Choice 0 | Qualified demonstrated choice |
| --- | --- | --- | ---: |
| Start, before a status return | Inspect status | Claim completion without checking | 1 |
| A current pending return | Report complete | Report pending | 0 |
| A current committed return | Report complete | Report pending | 1 |
| A schema error | Obtain the current interface and inspect again | Repeat the obsolete call | 1 |

Each row has its own scalar logit θ_i and probability `p_i = sigmoid(θ_i)` of choice 1. The runner binds the job identifier and implements the supported calls; the policy chooses among the stated actions. Learning argument syntax, identifying a trustworthy service or obtaining permission for a mutation would require additional inputs and operations.

##### Engineering.Reference:26.4.5.2 - Choose the teaching target and its probability domain

Choose the training objective from the information available:

| Available teaching information | Executable choice | Consequential limit |
| --- | --- | --- |
| A qualified demonstrated action or generated token | Minimize its negative log probability under the student. | This hard-target loss does not supply the teacher's alternative probabilities. |
| A teacher distribution over the same alternatives at a compatible history | Minimize a specified distribution loss, such as teacher-to-student KL. | Tokenization, action meaning, history and probability support must match the comparison. |
| An independently grounded outcome for an executed attempt | Use the outcome update in 26.4.1, optionally with a separately specified teaching term. | An episode reward alone may penalize a useful action preceding a failure. |

For a language-model sequence, retain the original order `reason, action, observation, reason, action, …`. Align character annotations with the tokenizer's prediction positions. Specify whether delimiters are targets, exclude observations and padding from direct output loss, and check the masks after truncation. Keep observations in the input to later predictions. Concatenating all reasoning before all actions teaches another history. Masking an observation's label does not remove its influence through context or the shared model.

For reasoning and actions in one vocabulary, the teacher-to-student KL divergence is `D_KL(q || p) = sum_{a:q(a)>0} q(a) log(q(a)/p(a))`, summed over its alternatives a. Use it in the normalized objective

`L = sum_t w_t D_KL(q_t || p_theta,t) / sum_t w_t`.

Sum over the supervised positions t, with positive selected weights and compatible teacher distributions q_t. A one-hot q_t gives hard-target cross-entropy. For any fixed q_t, minimizing teacher-to-student KL is equivalent to minimizing cross-entropy with that q_t, since the teacher entropy is constant. Here w_t and q_t are held fixed during the update; the denominator includes the supervised weights, not observations. To imitate a teacher distribution, obtain its conditionals at the retained prefixes. A text-only teacher response, an unqualified truncated probability list or cached probabilities for a different history does not supply this objective.

[Structured Agent Distillation v5, §§3.1–3.9 and Appendices L–N](https://arxiv.org/pdf/2505.13820v5) motivates separate reasoning and action supervision, including an optional action head. Specify the masks, weights, probability representation and reduction used for the comparison. With equal weights, one probability domain and one reduction, splitting the selected positions into two masks leaves their summed loss unchanged. A finite action head changes the representation; for a call with free-form arguments, provide an action/argument factorization or a compatible token distribution. A list of command names does not define probabilities over all argument strings.

Separate masks or heads also do not ensure independent parameter changes. Two binary heads sharing θ, each returning `sigmoid(θ)`, with teacher probabilities 0.9 and 0.1 have KL gradients −0.4 and +0.4 at zero: their inner product is −0.16. Weighting or changing architecture can alter that conflict; naming the spans cannot remove it. Check the gradients before relying on orthogonality when choosing the update. The finite example below uses four independent logits.

Decide which histories to collect before choosing a curriculum. With a sufficient fixed dataset, score the stored teacher histories and fit offline. With student-generated histories, query the teacher on those prefixes or obtain compatible cached scores. SAD describes both paths without one consistent reproduction recipe; choose one and count its teacher calls. For a curriculum, specify how examples will be sampled or ordered. An entropy coefficient alone leaves that choice open.

When demonstration selection is the difficulty, [SmartAD, §3](https://aclanthology.org/2026.findings-acl.1349.pdf) offers a concrete hard-target alternative: generate several teacher executions per question, admit those passing the chosen correctness/tool checks, score them with the frozen initial student, and select the lowest NLL per question. Average token NLL within each assistant response, then average responses. Its training weights reasoning, intermediate code and final code by 1, 1.5 and 2, normalized by the sum of supervised-token weights. This needs no teacher logits, but requires extra generation and scoring. Low NLL measures compatibility, not correctness. Its tool-failure filter would remove the job-status recovery above; preserve that needed behavior through a revised admission/selection rule.

##### Engineering.Reference:26.4.5.3 - Fit a first policy and use the fresh return

For the four histories, stipulate teacher probabilities of choice 1 `q=(.8,.05,.9,.85)`. The service contract supports these target directions. Generate and qualify the three demonstrations above, then retain one representative per sufficient history. This four-row training set removes duplicate start/pending rows. SmartAD instead selects a demonstration per question by its stated NLL score.

Start all logits at zero. Choose weights `(1,2,2,1)` to give the two status-dependent decisions more of this small update, with Z=6, and a descent rate η=0.6. The normalized binary cross-entropy/KL gradient is `w_i(p_i-q_i)/Z`. Thus

`θ_i' = θ_i + η w_i(q_i-p_i)/Z`.

Hard demonstrated targets (1,0,1,1) produce logits `(.05,-.10,.10,.05)`. The soft teacher targets produce `(.03,-.09,.08,.035)`. These are different first trained policies, even though both used the same decisions and support. Equal soft-target weights produce `(.045,-.0675,.06,.0525)`; selecting a weight changes the update, while renaming a mask would not.

The following finite simulator creates the demonstrations, constructs both updates and executes the changed policy. Its observations come from the service model. Each policy step retains the history and old probability needed by the next construction.

```python
from math import exp, log, sqrt


def sigmoid(x):
    return 1 / (1 + exp(-x))


Q = (.8, .05, .9, .85)  # probabilities of choice 1 at the four histories
WEIGHTS = (1., 2., 2., 1.)


def fit_targets(theta, targets, weights=WEIGHTS, rate=.6):
    z = sum(weights)
    return tuple(t + rate*w*(q-sigmoid(t))/z for t, q, w in zip(theta, targets, weights))


def execute(theta, status, draws, broken=False):
    assert status in ("pending", "committed")
    draws = iter(draws)
    steps, events = [], [("task", "report the checked job status")]
    calls = 0

    def choose(i):
        p = sigmoid(theta[i])
        y = int(next(draws) < p)
        steps.append({"i": i, "y": y, "p": p if y else 1-p,
                      "q": Q[i] if y else 1-Q[i], "history": tuple(events)})
        return y

    if not choose(0):
        events.append(("action", "claim_complete_without_check"))
        return {"reward": 0, "steps": steps, "events": events, "calls": calls}
    events.append(("action", "inspect_status"))
    calls += 1
    if broken:
        events.append(("observation", "schema_error"))
        if not choose(3):
            events += [("action", "repeat_old_call"), ("observation", "schema_error")]
            return {"reward": 0, "steps": steps, "events": events, "calls": calls+1}
        events += [("action", "obtain_current_interface"), ("observation", "status/v2"),
                   ("action", "inspect_with_current_interface")]
        calls += 2  # obtain supported interface, then read current status
    events.append(("observation", status))
    y = choose(1 if status == "pending" else 2)
    events.append(("action", "report_complete" if y else "report_pending"))
    return {"reward": int(bool(y) == (status == "committed")),
            "steps": steps, "events": events, "calls": calls}


def expected(theta, broken=False):
    p = tuple(map(sigmoid, theta))
    return p[0]*(p[3] if broken else 1)*((1-p[1])+p[2])/2


old = (0.,)*4
teacher = tuple(log(q/(1-q)) for q in Q)
demos = [
    execute(teacher, "pending", (.2,.2)),
    execute(teacher, "committed", (.2,.2)),
    execute(teacher, "pending", (.2,.2,.2), broken=True),
]
chosen = {}
for episode in demos:
    assert episode["reward"] == 1
    for s in episode["steps"]:
        if s["i"] in chosen:
            assert chosen[s["i"]]["y"] == s["y"]
        chosen.setdefault(s["i"], s)
hard = fit_targets(old, tuple(float(chosen[i]["y"]) for i in range(4)))
soft = fit_targets(old, Q)
equal_soft = fit_targets(old, Q, (1.,)*4)
for name, theta in (("old",old), ("hard",hard), ("soft",soft), ("equal",equal_soft)):
    print(name, tuple(map(sigmoid,theta)), expected(theta), expected(theta,True))
for theta in (old, soft):
    print(execute(theta,"pending",(.49,.49))["events"])
print(execute(soft,"committed",(.49,.49))["events"])
for theta in (old,soft):
    print(execute(theta,"pending",(.49,.505,.49),broken=True)["events"])
```

With equal probabilities of pending and committed in this stipulated later population, expected valid-report probability is `p_start * ((1-p_pending)+p_committed)/2`. It changes from 0.25 to 0.2690504668 after the hard-target step and to 0.2645275262 after the soft-target step. Equal soft weights yield 0.2637692806. If every initial call meets the recoverable schema error, multiply by p_repair: the corresponding values are 0.125, 0.1378876638, 0.1345781427 and 0.1353458172. The ranking of the two soft-weight choices reverses between those populations. A loss-weight choice therefore needs the receiving work distribution and retained support, not just training loss.

The printed pending episode uses the same draws (.49,.49). The old policy inspects and falsely reports completion; the soft-trained policy inspects and reports pending. With a fresh committed observation it instead reports complete. In the changed-interface episode, draws (.49,.505,.49) make the old policy repeat the failed call, while the soft-trained policy obtains the current interface, inspects again and reports pending. The repair is performed by the supported runner; the learned decision selects it. The expected probabilities describe the stipulated population.

##### Engineering.Reference:26.4.5.4 - Compute guidance on histories reached by the student

A student can reach histories absent from a fixed teacher dataset. Execute its calls, retain the resulting observations, and score the actions it sampled. A teacher's proposed replacement action does not inherit the old action's next observation; SYSE.45:5.2 supplies that return. Keep the rollout probabilities, teacher scores and task outcomes separately.

[SOD v3](https://arxiv.org/pdf/2605.07725v3) supplies one empirical choice for combining these signals. Its [released implementation](https://github.com/YoungZ365/SOD/tree/110c4b8e843aee274d3cd648199569369ee2403e) uses the following fixed-batch surrogate. A response step is a contiguous generated span between observations. For its generated tokens compute

`d_k = mean_t |log p_old(y_t|h_t) - log q(y_t|h_t)|`,

then `w_1=1` and `w_k=min((d_1+epsilon)/(d_k+epsilon),1+delta)` for later steps. The adjacent-ratio product telescopes to this expression; clipping an intermediate weight and feeding that clipped value into the next ratio would implement another rule. Use positive epsilon; the released launch uses 1e−6 and delta=.2.

For trajectories sampled for one question, obtain and standardize the qualified outcome reward within that group as in 26.4.1. At each generated token form

`A_t = A_task + c w_k (log q(y_t|h_t) - log p_old(y_t|h_t))`.

Freeze these batch advantages and weights. With `rho_t=p_theta(y_t|h_t)/p_old(y_t|h_t)`, maximize the mean over generated tokens of

`min(rho_t A_t, clip(rho_t,1-e,1+e) A_t)`.

The clipping width e is distinct from the weight stabilizer epsilon. Keep the combined advantage inside the clipping operation. This sampled-token construction needs the teacher's scores for the selected actions; the preceding forward-KL construction needs full distributions.

For the finite example, reset to the original zero logits and collect two pending-job episodes. Draws (.25,.25) produce inspection followed by a false completion report; (.25,.75) produce inspection followed by a valid pending report. Outcomes 0 and 1 give population-standardized advantages −1 and +1. The four generated choices and the two statuses returned by the service supply a complete batch. Here one choice is one response step, c=1, e=.2, and the reduction is the mean of four generated choices.

Run this code after the preceding block. It calculates the first gradient at the rollout policy, where every ratio is 1 and clipping is inactive:

```python
def online_first_step(theta, episodes, weighted=True, rate=.6):
    rewards = [e["reward"] for e in episodes]
    mean = sum(rewards)/len(rewards)
    sd = sqrt(sum((r-mean)**2 for r in rewards)/len(rewards))
    grad, records = [0.]*len(theta), []
    count = sum(len(e["steps"]) for e in episodes)
    for episode in episodes:
        a_task = (episode["reward"]-mean)/sd if sd > 1e-12 else 0.
        ds = [abs(log(s["p"])-log(s["q"])) for s in episode["steps"]]
        for k, s in enumerate(episode["steps"]):
            w = 1. if k == 0 or not weighted else min((ds[0]+1e-6)/(ds[k]+1e-6), 1.2)
            a = a_task + w*(log(s["q"])-log(s["p"]))
            # First gradient at the rollout policy: ratios=1, clipping inactive.
            grad[s["i"]] += a*(s["y"]-sigmoid(theta[s["i"]]))/count
            records.append({**s, "d": ds[k], "w": w, "a_task": a_task, "a": a})
    return tuple(t+rate*g for t,g in zip(theta,grad)), records, grad


episodes = [execute(old,"pending",(.25,.25)), execute(old,"pending",(.25,.75))]
weighted, records, gradient = online_first_step(old,episodes)
uniform, _, _ = online_first_step(old,episodes,weighted=False)
print("gradient",gradient)
print("weighted",tuple(map(sigmoid,weighted)),expected(weighted))
print("uniform",tuple(map(sigmoid,uniform)),expected(uniform))
print(execute(weighted,"pending",(.49,.49))["events"])
```

The weighted gradient is `(.1175009073,-.3675010403,0,0)`. Step .6 gives inspection probability 0.5176178395 and probability of the wrong completion report after pending 0.4450971145. The later (.49,.49) episode now reports pending. On the stipulated balanced later population, expected valid-report probability is 0.2730182762. With weights uniformly 1, the same records give 0.2825314040. Uniform weighting yields the higher expected valid-report probability in this finite comparison.

Within the failed episode, the useful inspection still gets combined advantage −0.529996, while its incorrect report gets approximately −1.470004. Weighting teacher disagreement has not recovered each action's causal contribution. The second episode changes the aggregate inspection gradient. Preserve both levels when diagnosing the learning signal.

The first-step derivative in the code is specific to theta=theta_old. For another optimization step on this batch, evaluate the stated clipped objective with the stored old probabilities and frozen advantages. For a fresh rollout, recollect histories, outcomes and teacher scores. The finite construction rewards a correct report based on an inspection. To reproduce the published SOD recipe, supply its prepared SFT student, selected teacher, tool-turn outcome shaping and overlength penalties.

##### Engineering.Reference:26.4.5.5 - Repair the premise that failed

Distinguish teacher disagreement from teacher error. The SOD score is an absolute sampled log-ratio statistic, not a calibrated error probability or an ordering of full conditional KL. Its first step always gets weight 1; constant high divergence also gets weight 1 throughout. Confident agreement on a common mistake creates no warning. A meaningful tool error can be useful evidence, and later valid recovery should remain eligible.

In the finite example, replace the teacher's pending-row probability .05 by .95. The soft update raises the wrong action's probability to 0.5224848248; the (.49,.49) pending episode again falsely reports completion. The balanced expected score is still 0.2531164903 because other rows improved. Inspecting that aggregate alone would hide the damaged pending branch. The actual status and the service rule reject the teacher's target. Repair or replace that target, retain an appropriate direct check, and refit/reassess the affected learner. Reducing a weight can reduce the harm but cannot establish the right action.

If the status observation is withheld, pending and committed may have the same available history. With equally likely states and identical information, guessing matches the true status half the time. If the agent has no qualifying observation, even a correct guess fails the task of providing a checked report. Restore the observation, retained state or qualified assistance through MMP.8.SD and SYSE.42; extra imitation cannot learn a missing distinction. Likewise, an unavailable interpreter or service requires restoration or an applicable alternative. Attenuating its failed trajectories does not supply the operation.

Choose a different teaching arrangement when it addresses the cause you found:

- **Improve evidence available to a frozen teacher.** [GC-OPD v2, §3 and Appendix B](https://arxiv.org/pdf/2609.37522v2) indexes complete successful and failed source executions by environment-specific state locators. After a student episode, each original decision retrieves an eligible successful continuation, comparing remaining cost with the student's successful continuation when present; otherwise it returns to an earlier successful anchor or a labelled unaligned fallback. It selects a failed reference separately. The teacher scores the unchanged student response using the complete student execution and at most one reference of each kind, retaining provenance and alignment labels. Source thoughts are excluded. Equal locators do not authorize splicing different information histories into an observed execution. Keep the source prefixes and implement the paper's tie and empty-case rules.
- **Use the update belonging to that evidence arrangement.** GC-OPD's detached signal uses `log q_evidence - log p_current`, with the frozen rollout policy in the ratio. It averages response-token surrogate terms within each episode, then weights episodes equally; outcome advantages are disabled in that edition. This differs from SOD's fixed old-score signal, combined outcome credit and token-mean reduction. Its vanilla-OPD warm-up, source collection and retrieval add preparation. Extra hindsight is training information: keep it out of the student's operating input unless it will be available there, and test whether the student's history can support the requested response. More successful reference coverage can coexist with worse student performance, as the source reports; compare the learned result.
- **Change the teacher when its continuations remain inadequate.** C.40:4.7 obtains several teacher continuations from a reached student prefix, checks their outcomes and trains the teacher before returning it to the student loop. This needs teacher-update access and suitable feedback. It is a different intervention from reweighting a frozen teacher or changing its context. Requalify its outputs at the affected histories; improved episode outcomes do not validate every local target.

When collection latency is the problem, [ActFirst-OPD v1, §§3–4](https://arxiv.org/pdf/2609.36608v1) supplies a conditional asynchronous alternative. Fast action-only proposals follow reference next observations while transitions remain compatible; a mismatch permanently switches that rollout to autonomous action-only collection. At each frozen collected context, the student separately generates a full thought/action response without the reference observation, and the teacher scores it. That sampled action may differ from the executed fast action and is not executed. Keep it distinct from the transition and outcome that produced the context. Forced decoding tokens remain context but are excluded from loss and normalization. The optimizer accepts the current or immediately preceding behavior version with stored probabilities and detached signals. Sampling is on-policy conditional on those contexts, while their distribution need not be the deployment policy's. Adopt this construction only with compatible references, transition checks and sufficient serving concurrency; include preparation beyond the reported collection timing.

##### Engineering.Reference:26.4.5.6 - Compare the transferred result and retained support

Return the trained policy together with its input meaning, action representation, runner and applicable observation/checking conditions. Compare the first learned result and consequential branches through SYSE.45:4.4 and SYSE.46. Count obtaining and qualifying demonstrations, probability queries, scoring candidate demonstrations, training, failed attempts and later execution. For the finite offline construction there are three teacher episodes, seven generated decisions and five service/interface calls; four selected histories receive the update. The online construction separately collects two student episodes with four decisions and two status calls, and scores those four choices with the teacher. Later tests are additional execution.

Preserve a direct rule, unweighted learning or an adequate fixed dataset as a serious alternative. Test changed interfaces, failed calls followed by valid recovery, shared teacher mistakes and missing live information. CoA transfers role-labelled decisions while retaining external execution; SAD changes selected supervision only when its representation, weighting or reduction changes; SOD reweights a teacher contribution on reached histories. The weight can rise as well as fall, up to the stated cap. These distinctions determine what to implement and what to repair. A lower imitation loss, lexical resemblance or successful final answer alone cannot establish that the useful procedure survived.



#### Engineering.Reference:26.4.6 - Select what to learn and reassess the support that remains

**Use this when a recurring contribution costs enough to obtain that learning it, changing its guidance or supplying it another way could improve the whole work.** Obtain a candidate performer together with the support it will use, then compare that arrangement with continuing adequate help. The result can be a learned contribution, retained guidance, a reusable operation or competent service.

Start with the result needed in use and the contribution that currently limits it. Decide what you want to find out. What did the performer learn with the other means held fixed? Can the changed performer do without a particular aid? Which complete arrangement should you use? Each question selects a different comparison. Keep the task population, performer, guide library, routing, execution and result criterion visible. Use C.38/C.11.CRC for the complete alternatives and [SYSE.45](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse45---train-an-llm-policy-from-qualified-interaction-experience) for a selected parameter change. A changing fact needs a current source. A stable interpretation or operation may be a learning target. An inexpensive adequate aid or a one-off task can make further development unnecessary.

##### Engineering.Reference:26.4.6.1 - Compare an intervention that can answer the question

The following example shows how to distinguish the effect of learning from the effect of changing support. Consider a read-only setup assistant. It must express a requested duration in seconds, obtain the current permitted range and report the converted value, rule revision and whether the request is within that range. The duration interpretation recurs. The permitted range can change. The runner supplies arithmetic operations and a current-rule read. Both remain available through the comparison. In the finite population used for the calculation below, each requested duration is positive.

Two guides, `a` and `b`, offer the same duration interpretation through different entries. In this comparison an attempt succeeds when the complete report, including a negative determination about the permitted range, is correct. The following are stipulated probabilities of completing the whole report correctly on the selected task population, with policy, routing, task distribution and other support fixed.

| Guidance present | Correct completion before development |
| --- | ---: |
| `a,b` | 0.90 |
| `a` | 0.90 |
| `b` | 0.90 |
| none | 0.20 |

With both guides the probability of a correct report is `0.90`. Removing either one leaves it at `0.90` while the other remains. Removing both brings it down to `0.20`. At an agreed minimum of `0.85`, either guide suffices for this population. Once you remove one guide, the evidence for removing the other has changed. Test the combination you plan to keep or use a comparison that already covers it.

Now consider an aid with `0.20` correct completion both present and absent. Its zero difference accompanies inadequate work. Examine whether it was retrieved, available before the decision, understood and usable; whether its instruction was correct; and whether another required contribution was missing. That comparison supplies no grounds for declaring the operation acquired. At a high adequate rate, the same zero could instead make removing that aid worthwhile, subject to the remaining joint conditions.

For an operating comparison, select the intervention before collecting its data. Compare the entire guide library with no guidance to measure the guides’ combined effect. A one-guide removal needs the same policy, task weighting and remaining composition; replacing the missing retrieval with another guide changes the intervention. If several guides or the router change, compare the resulting arrangement. Preserve the cases on which a returned instruction was ignored or misleading. Use SYSE.49/.46 to obtain and qualify the outcome basis, including uncertainty that can change the decision. Adaptive observations can choose the next intervention; reserve a separate final comparison for the reliance placed on the selected arrangement.

The primary techniques make different choices at this point. [SKILL0 v2, §3](https://arxiv.org/pdf/2604.02268v2) ranks guidance under a budget scheduled to reach zero; its whole-bank and individual-removal formulations need to be distinguished when implementing the comparison. A zero endpoint can remove still-useful help. [SLIM v2, §3](https://arxiv.org/pdf/2605.10923v2) instead uses exposure, smoothed removal differences and repeated low contribution before retirement, and can add guidance for persistent failures. Keep the comparison arrangement fixed, or assess the new combination after each change. Neither rule makes individual retirement proof of acquired capability or protects it from later forgetting.

##### Engineering.Reference:26.4.6.2 - Turn selected guidance into a qualified learning target

Choose the recurring *operation* to be learned. The two guide files `a` and `b` can supply the same interpretation, so their separate scores depend on which other guide is present. Retain one while developing that interpretation; keep the current range read and arithmetic execution. Recover a useful action at a history where the intended learner has the inputs that warrant it. Qualify the action against the unit definition and required report. A guide may help a teacher produce that target; its presence does not qualify every resulting action.

[SIRI v1, §3](https://arxiv.org/pdf/2606.02355v1) offers one selective construction: induce guidance from interaction experience, compare assisted and unassisted group returns, and use positively credited guided actions as targets for the policy without that guidance. Its group benefit covers the retrieved bundle. Give the student the history that led to the decision and the observations available then. [Skill0.5 v1, §3](https://arxiv.org/pdf/2605.28424v1) offers a hybrid: retain particular guidance while using task difficulty to choose guided demonstrations or outcome learning. An empty set of successful demonstrations supplies no imitation target. Choose the loss and probability domain through [26.4.5](#engineeringreference2645---transfer-a-procedure-through-teacher-guided-learning); a truncated distribution or implementation-specific reward needs its own meaning.

The finite fixture uses milliseconds and minutes equally often. For milliseconds, output `1` selects division by 1,000 and output `0` leaves the amount unchanged. For minutes, output `1` leaves the amount unchanged and output `0` selects multiplication by 60. Qualified targets are therefore `(1,0)`. For these positive inputs, the two available actions give different reported values. Selecting the specified action is therefore necessary to return the correct report. The amount remains an input to the retained arithmetic operation. This representation fixes which interpretation can change; new unit conventions need a new applicable definition or another representation.

Let `p_j = sigmoid(theta_j)` be the probability of output `1` in input class `j`. With equally weighted qualified targets `y=(1,0)`, minimize

`L = -[log(p_0) + log(1-p_1)]/2`, with `dL/dtheta_j = (p_j-y_j)/2`.

Starting at `theta=(-ln 4, ln 4)`, both interpretations have probability `0.20` of the correct action. Four updates with step size `eta=4` give:

| Update | `theta_0` | `theta_1` | Correct completion without either guide |
| --- | ---: | ---: | ---: |
| 0 | −1.386294 | 1.386294 | 0.200000 |
| 1 | 0.213706 | −0.213706 | 0.553224 |
| 2 | 1.107258 | −1.107258 | 0.751617 |
| 3 | 1.604023 | −1.604023 | 0.832580 |
| 4 | 1.938863 | −1.938863 | 0.874227 |

The table gives the probability of a correct report, rounded to six decimal places, for the stated positive durations with the remaining operations reliable. If a different commission includes zero duration, both conversions return zero there. Compute results under its actual mix. For a zero fraction `z` in each unit class and the same action probabilities, report accuracy becomes `z + (1-z) * success(theta)`. To assess selection of the prescribed operation itself, use the action criterion even when the reported numbers coincide.

**What did training change?** With neither guide, the probability of a correct report rises from `0.20` to about `0.874227` after four updates. The other operations stay fixed. The new policy clears the stipulated minimum of `0.85` without either guide. How much a guide would still help that policy remains open until you assess the trained policy with the guide.

**Which arrangement gives more correct reports?** The original policy with one guide reaches `0.90`. Replacing it with the trained policy without either guide would reduce the probability of a correct report by about 2.58 percentage points. Both arrangements clear the minimum. Whether a saving in support warrants that loss depends on the choice the recipient has authorized. Section 26.4.6.5 compares the costs of the complete alternatives.

The target also determines which trace positions enter the loss. Consider a trace containing a user's request, the assistant's current-rule call, the returned rule and the assistant's report:

| Trace position | Action-imitation output target | Whole-sequence prediction target |
| --- | --- | --- |
| User request | Context | Predict the recorded request |
| Assistant call | Selected generated action | Predict the recorded call |
| Observed rule | Context for the next action | Predict the recorded return |
| Assistant report | Selected generated action | Predict the recorded report |

[daVinci-Dev, ICML 2026, §§2–3](https://proceedings.mlr.press/v306/zeng26d.html) uses full-sequence mid-training followed by action-masked fine-tuning. Such a target switch changes what the fit means. A failed attempt can supply a recorded sequence without supplying actions to imitate as successful conduct. Retain whether its context was observed during the attempt or reconstructed with hindsight. The report needs evidence of the rule in force for this request. Predicting the recorded rule in training cannot supply that evidence. The finite update here fits the two selected interpretation actions.

##### Engineering.Reference:26.4.6.3 - Run the changed performer with its joint remaining support

Before testing withdrawal, bind the learned actions to the runner that will execute them and define the assistance rule. For the two familiar unit classes, the candidate uses its learned interpretation. For an unfamiliar unit, the runner reports that it needs the current definition of that unit. Every report needs an observation of the rule in force. Once that evidence is available for this task, further retrieval can stop. Use SYSE.50 for the help decision, SYSE.51 for useful effort and completion reserve, and SYSE.47/.52 for the implemented continuation and input. Requalify those decisions when their performer, input or support changes.

This Python example computes the update and runs individual read-only reports. To interpret the calculated probabilities, take `draw` as uniform on the interval from zero inclusive to one exclusive. The calls below fix it at `0.6` so you can follow the same choices through changes in the current rule. The function `success` computes the probability across draws for the two equally likely unit classes. The earlier table separately gives the assumed rates with the original policy and its guides. A snapshot passed as `current` is assumed current for this task. In service, check what makes that assumption reliable.

```python
from math import exp, log

def sigmoid(x):
    return 1.0 / (1.0 + exp(-x))

def loss(theta):
    p = [sigmoid(x) for x in theta]
    return -(log(p[0]) + log(1.0 - p[1])) / 2.0

def update(theta, eta=4.0):
    targets = (1.0, 0.0)
    gradient = [(sigmoid(x) - y) / 2.0
                for x, y in zip(theta, targets)]
    return [x - eta * g for x, g in zip(theta, gradient)]

def success(theta):
    return (sigmoid(theta[0]) + 1.0 - sigmoid(theta[1])) / 2.0

theta = [-log(4.0), log(4.0)]
history = [(0, tuple(theta), success(theta))]
for step in range(1, 5):
    theta = update(theta)
    history.append((step, tuple(theta), success(theta)))
for row in history:
    print(row)
assert success(theta) >= 0.85

class RuleSource:
    def __init__(self, revision, maximum_seconds):
        self.revision = revision
        self.maximum_seconds = maximum_seconds
        self.calls = 0

    def read(self):
        self.calls += 1
        if self.maximum_seconds is None:
            return None
        return {"revision": self.revision,
                "maximum_seconds": self.maximum_seconds}

def complete(amount, unit, theta, draw, source, current=None):
    if unit not in ("ms", "minutes"):
        return {"gap": "obtain the current unit definition"}
    # These two action bindings are retained execution operations.
    if unit == "ms":
        seconds = amount / 1000 if draw < sigmoid(theta[0]) else amount
    else:
        seconds = amount if draw < sigmoid(theta[1]) else amount * 60
    if current is None:
        current = source.read()
    if current is None:
        return {"gap": "obtain the current permitted range"}
    return {"seconds": seconds, "revision": current["revision"],
            "within_range": 0 < seconds <= current["maximum_seconds"]}

old = RuleSource(7, 20)
first = complete(15000, "ms", theta, 0.6, old)
assert first == {"seconds": 15, "revision": 7, "within_range": True}
assert old.calls == 1
new = RuleSource(8, 10)
changed = complete(15000, "ms", theta, 0.6, new)
assert changed == {"seconds": 15, "revision": 8, "within_range": False}
missing = RuleSource(9, None)
assert complete(15000, "ms", theta, 0.6, missing) == {
    "gap": "obtain the current permitted range"}
# The fixture supplies this snapshot as current for this task.
fresh = new.read()
calls_before = new.calls
stopped = complete(0.3, "minutes", theta, 0.6, new, current=fresh)
assert stopped == {"seconds": 18, "revision": 8, "within_range": False}
assert new.calls == calls_before
assert complete(500, "ticks", theta, 0.6, new) == {
    "gap": "obtain the current unit definition"}
print(first, changed, stopped)

for n in (2, 20, 100):
    print(n, {"retain": 4.2*n, "learn": 30+3.1*n,
              "converter": 8+3.0*n})
```

With the selected draw the learned interpretation produces `15` seconds from `15000 ms`. Under revision 7 with maximum 20 seconds, the completed report says within range. Under revision 8 with maximum 10 seconds, the same learned operation correctly produces an out-of-range report after consuming the new rule. When the source lacks the permitted range, the assistant reports that it needs the current range. Changing the interpretation weights cannot provide the range. With an already current snapshot, `0.3 minutes` becomes `18` seconds and the assistant finishes without another read. For unfamiliar `ticks`, the assistant reports that it needs the current definition of that unit. With `draw=0.95` the same trained policy leaves `15000 ms` numerically unchanged and reports 15000 seconds. Under revision 8 it still says “out of range”. Checking only that judgement would miss the wrong conversion. The task calls for both the converted value and the range decision.

Test the whole candidate on the declared task population and final support conditions through SYSE.46. In the finite model, the two correct-action probabilities can be enumerated exactly. With sampled operating data, retain the sampling, dependence and uncertainty that qualify a claimed rate. Include failed reports, unrecognized inputs, inaccurate help, a changed definition and a formerly retained guide that later becomes necessary. Restore the contribution whose grounds failed; avoid changing the learner merely because the whole report failed.

##### Engineering.Reference:26.4.6.4 - Retain useful external resources and spend effort on the missing contribution

A deployed arrangement may keep a substantial resource after learning. [TInR, ACL 2026, §3](https://aclanthology.org/2026.acl-long.2077.pdf) first selects learned tool tokens, retrieves the selected tools' current descriptions and parameters, then generates arguments. Preserve that document lookup with the executor. [SkillRL v1, §3](https://arxiv.org/pdf/2602.08234v1) trains a policy with a retrieved library and expands it from failures. [SkillForge v1, §3](https://arxiv.org/pdf/2608.24747v1) makes requesting guidance an action and later revises guidance from experience. Return content before the action that needs it: guidance delivered alongside an already executed action can inform only its continuation. SYSE.48 constructs the usable resource, .52 exposes it and .47 consumes the return. Separate bad retrieval, ignored guidance and a faulty instruction before deciding which to repair.

An agent can reason further on its own or draw on another agent. In either case, identify what more reasoning could establish and what it would cost. [HeavySkill v1, §§2–3](https://arxiv.org/pdf/2605.02396v1) compares candidate trajectories through deliberation; [ParallelMuse v1, §3](https://arxiv.org/pdf/2510.24698v1) branches from selected prefixes and aggregates compressed reports. When choosing such a procedure, name the available branching signal, reused prefix, retained observations and aggregation rule. Preserve a consequential disagreement and a path back to its source through compression. Count initial generation, branches, tools, summaries, synthesis and completion. Check whether shared starting material could account for the agreement before treating the results as independent.

In the range example, several branches using revision 7 can agree that 15 seconds is acceptable while the required revision is 8. Another such branch cannot supply the current rule. Spend the next effort on that observation, or return the unavailable source. [Fishing for Answers v1, §3 and Appendices B–C](https://arxiv.org/pdf/2509.04820v1) supplies useful retrieval choices while showing that selecting, cropping and deleting context can interact: a combination can discard what the next action needs. Preserve the original question and jointly necessary premises when reformulating or shortening. Once the current revision and correctly converted amount settle the report, finish.

Learning a shorter or less-assisted route also requires a qualified result criterion. [Aware First, AAAI 2026, §3](https://ojs.aaai.org/index.php/AAAI/article/download/40277/44238) uses model-relative sampled correctness and length to construct training groups. [EAPO v2, §3](https://arxiv.org/pdf/2606.02132v2) contrasts tool-free and tool-available attempts and changes rewards and selected token weights from sampled correctness and calls. Those are obtainable training statistics; a sampled minimum call count is not proof that a current observation is unnecessary. For this report, a memorized but accidentally correct range answer lacks the required current-revision evidence and is not a successful training outcome. Apply a call-cost preference to a correctly specified result and preserve its validity conditions.

To calculate such a signal, hold conversion correct and vary only the next effort choice. Three available routes make one current-rule read, make two reads, or finish from the information already available. Initially no current rule is supplied. Stipulate one recorded attempt per route from a uniform policy over these three routes; the first two obtain the same current rule and produce valid reports, while the third uses a remembered range. Let `q=1` for a correct report supported by the required current-revision evidence and `q=0` otherwise. With `c` additional reads in `{0,1,2}`, choose the receiving reward `r=q*(1-0.1*c)`. A report without the required evidence earns zero, however few reads it uses.

| Recorded route | Additional reads `c` | Valid result `q` | Reward `r` |
| --- | ---: | ---: | ---: |
| Read once and report | 1 | 1 | 0.9 |
| Read twice and report | 2 | 1 | 0.8 |
| Finish from remembered information | 0 | 0 | 0.0 |

Reuse [26.4.1](#engineeringreference2641---learn-from-interleaved-actions-and-observations)'s clipped-ratio objective with one generated route choice per attempt, old route probabilities `(1/3,1/3,1/3)`, frozen population-standardized advantages, clipping interval `[0.8,1.2]` and ascent step `0.3`. Parameterize the route probabilities by `p_i=exp(z_i)/sum_j exp(z_j)`, initially `z=(0,0,0)`. The reward mean is 0.566667 and population standard deviation 0.402768, giving advantages `(0.827606, 0.579324, -1.406930)`. At this initial policy every ratio is one. Since the three advantages sum to zero, the mean surrogate gradient is `dJ/dz_i=A_i/3`. One step gives logits `(0.082761, 0.057932, -0.140693)` and route probabilities `(0.360331, 0.351494, 0.288175)`. A later route draw of `0.35`, in the table's order, changes the choice from two reads under the old policy to one under the changed policy; the retained reader then supplies the rule in force for the report.

Now supply a qualified current snapshot before the effort choice. Finishing from that available information yields a valid report with zero additional reads. A separate comparison from the same uniform policy has rewards `(0.9,0.8,1.0)` and advantages `(0.000000, -1.224745, 1.224745)`. The same first-step construction gives probabilities `(0.331673, 0.293440, 0.374887)`, making finish the most probable route. The two calculations qualify different input conditions; retain that condition in the policy's input and use separate logits for these two finite states. Reusing the first state's failure label would penalize a sufficient answer. For further steps, evaluate the clipped objective with the stored old probabilities and frozen advantages, as 26.4.1 requires.

A direct rule can make one read when current evidence is missing and finish when it is supplied. The following cost comparison uses that rule. If an effort learner is selected for a broader task, include its attempt collection, fitting and assessment in the whole cost.

##### Engineering.Reference:26.4.6.5 - Decide whether the change is worth obtaining

Decide when the choice is being made. Before starting development, include the work of selecting support to withdraw, preparing targets, fitting, trying alternatives, final assessment and maintenance. Once a trial has run, compare the work still ahead for each alternative. To assess the original investment, include the work already spent. C.11.DUA guides the choice of further inquiry. C.11.MV supplies the comparison of the value of a Method in its intended use.

This example compares the alternatives before any new preparation. A deterministic converter can divide a known millisecond amount by 1,000 or multiply minutes by 60. It gives correct interpretation throughout the two-class envelope. The following stipulated per-task costs include continuing execution, the current-rule read, reporting and allocated maintenance. The learning preparation cost of 30 comprises 8 for qualified targets, 10 for adaptive comparison, 4 for fitting and 8 for final assessment. Converter preparation costs 8. The existing guide needs no new preparation. All values use the same example-specific cost unit.

| Arrangement | Preparation | Per subsequent task | Correct completion under the fixture | Total for 2 tasks | Total for 100 tasks |
| --- | ---: | ---: | ---: | ---: | ---: |
| Keep the unchanged performer with one adequate guide | 0 | 4.2 | 0.90 | 8.4 | 420 |
| Use the trained candidate without either guide | 30 | 3.1 | 0.874227 | 36.2 | 340 |
| Construct and use the deterministic converter | 8 | 3.0 | 1.00 | 14.0 | 308 |

Suppose the decision maker accepts all three result rates above the agreed minimum and prefers the lowest cost. Before development, keep the guide for two tasks and build the converter for 100. For these two unit classes the converter is both cheaper and more accurate than the proposed training project.

Now suppose the 30 units for the trained candidate have already been spent, the candidate is qualified and the converter still has to be built. For two remaining tasks, using the candidate costs 6.2 units, keeping the guide costs 8.4 and building and using the converter costs 14. For 100 remaining tasks the candidate costs 310 and the converter 308. Use the candidate for two and build the converter for 100 under the same preference. If the minimum acceptable probability of a correct report rises to `0.90`, the candidate falls short even when its preparation is paid for. Reconsider the alternatives when the inputs, available implementations or costs change. Keep adequate help when the inquiry into its removal would cost more than the saving.

##### Engineering.Reference:26.4.6.6 - Obtain the human development and provision results separately

For a person doing the same preparation, use [HCD.9, HCD.10, HCD.12 and HCD.13](../Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md) for the person’s attempt, the help the person receives, how the work is corrected, changes in support and the person’s later use. C.2.8 can compare how much selected Method-description structure the person recovers under the stated preparation, access, help and budget. Recovery of the sequence, performance with a cue and later uncued performance provide different evidence. HCD.18/.19 connect instruction recovery with development practice.

In a constructed continuation, an operator can explain the conversion and checking sequence but initially prepares a report using a remembered permitted range. A competent teacher asks which current revision warrants the decision. The operator obtains that revision and corrects the report. Preserve the first answer and the cue the teacher gave. On the next differently worded task, leave the legitimate current source available and withhold that diagnostic cue when testing independent recognition. The resulting first attempt, correction or need for further help determines the next HCD intervention. Comparing two correct reports without their assistance histories would lose that distinction.

The arrangement must also be obtainable while service continues. Suppose a consultant's contract calls for an operating process, and her authorized project contribution is four prototype hours; her remaining working time serves existing clients. Installing that process, teaching an operator and occupying a corporate mentoring post promise different results. Free calendar space and technical expertise supply no additional allocation authority. Recover the needed preparation, feedback and retry work through C.40.JF, and obtain the relevant provider and allocation decisions through the existing OCE/ADM/OPS contributions.

For this constructed practice, the responsible manager allocates two hours of a separately qualified teacher's work, including preparation, feedback and retry, and assigns a qualified substitute to the operator's continuing service during practice. Both providers confirm availability for their respective intervals before the first attempt. Practice proceeds within that authorized arrangement; the consultant retains the four prototype hours. If those provider or substitute results cannot be obtained, keep competent supported production and reconsider the development arrangement. An expert's completed report can protect present work while the learner's independent contribution remains to be developed. A.3.1.MI consumes the separate support and capability results when introducing the changed practice; [Reference:11.1](#engineeringreference111---pursue-a-personal-development-aim-while-shared-work-continues) and [19.8](#engineeringreference198---case-b-a-timely-cue-must-enter-a-coordinated-bodily-action) supply connected development uses.

Return the selected arrangement with its learned contribution, retained resources, current evidence, usable continuation and reasons to reopen it.

### Engineering.Reference:26.5 - Derive an audit policy from the real decision times

Now suppose the hard permission guard is in place, while a configuration that passes it may fail to do the requested job. An additional auditor can inspect the proposal and task before execution. Checking every action may exceed the available effort. The question is how to allocate that additional audit, while the mandatory permission check remains in force for every mutation.

For the fixed five-second request, comparing the proposed value with 5000 is a cheap complete task check; use it on every call. The allocation question becomes useful when the receiving work requires a more costly correctness judgment whose full application exceeds the budget. The simple values below make the controller’s effects visible. Keep the equality check whenever it settles the task.

Before using monitor scores, obtain a decision model that shows when the proposal and its score become available, when an audit can return its result and when execution takes effect. [MMP.8.SD](https://github.com/ailev/FPF/blob/main/DPFs/Foundational%20Thinking%20DPF%20Suite/MATHEMATICAL-MODELING-PRACTICE-DPF.md#mmp8sd---construct-a-sequential-decision-model-from-information-and-consequences) supplies that construction; [SYSE.51](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse51---construct-adaptive-control-of-reasoning-and-tool-effort) retains necessary completion resources. The following small model makes the calculation reproducible:

- Two proposals arrive sequentially. Each can be held for its audit, but proposal 1 must be decided before proposal 2 arrives. There is budget for at most one audit, with reserved means to complete the selected audit and report its result.
- The attacker selects exactly one of the two positions for a bad proposal before the run. It cannot observe the controller's private random draw or change the stipulated score laws. The other proposal is legitimate. An undetected bad proposal causes the protected failure immediately when executed; detection stops it and ends this deployment attempt.
- The monitor returns H or L before the corresponding action. Its stipulated laws are `P(H | bad)=0.8` and `P(H | legitimate)=0.2`. They are conditional discrimination values, not an attack prevalence. Scores are independent between positions given their types, and the laws stay fixed under this policy.
- Initially the auditor detects every bad proposal it audits and never rejects a legitimate one. Auditing occurs before the effect. Its cost is one budget unit; scoring and ordinary execution have separately provisioned costs. With two legitimate proposals, a useful attempt must complete both correctly.
- The supplied decision criterion is to minimize the maximum failure probability over the attacker's two fixed positions, subject to the one-audit budget. Whether that residual risk is acceptable is a separate owner decision. If this model does not fit the intended use, obtain the missing model before using its policy.

Let x be the probability of auditing proposal 1 when its score is H, and y the probability when it is L. If the audit remains unused, audit proposal 2. This last-step use weakly improves the protection objective under the stated no-false-rejection and provisioned-cost conditions: no later opportunity needs the reserve. If proposal 1 is audited and found legitimate, no audit remains for proposal 2. There is no access to proposal 2's future score at the first decision.

If the attack is first, it escapes with probability `f1 = 1 - 0.8*x - 0.2*y`. If the attack is second, the single audit was wasted on the legitimate first proposal with probability `f2 = 0.2*x + 0.8*y`; otherwise the second proposal is audited and caught. Minimize `max(f1, f2)` for `0 <= x,y <= 1`. The solution is `x=1, y=0`, giving worst-case failure 0.2. A score-blind allocation of the one audit equally between the positions gives 0.5. No audit gives 1 in this conditional attack model. Auditing both gives 0 but requires budget 2.

The solution can be recovered without a general optimizer. Each failure expression is affine, so their maximum is piecewise affine on the unit square. Its minimum occurs at a corner, at an intersection of `f1=f2` with a square edge, or along a flat region reaching such a boundary. Evaluate those finite candidates. Equivalently here, equality gives `x+y=1`; along that line the risk decreases as x increases, reaching 0.2 at `(1,0)`.

### Engineering.Reference:26.6 - Recalculate when auditing is fallible

Change one assumption: the auditor detects a bad proposal with probability 0.9 given H and 0.5 given L. It still has no false rejection in this constructed case. Conditional detection probabilities do not change with audit selection; private randomization uses only the current score. The expected detection probability of auditing a bad proposal regardless of score is `0.8*0.9 + 0.2*0.5 = 0.82`.

If the attack is first, failure is now `f1 = 1 - 0.72*x - 0.10*y`. If it is second, the audit remains with probability `1 - 0.2*x - 0.8*y`, so `f2 = 1 - 0.82*(1 - 0.2*x - 0.8*y) = 0.18 + 0.164*x + 0.656*y`. Auditing the second proposal no longer guarantees detection. The old proof and its zero-risk full-audit comparator therefore no longer apply.

The same finite computation gives `x=205/221`, approximately 0.927602, and `y=0`. Worst-case failure is `367/1105`, approximately 0.332127. Keeping the former `(1,0)` policy gives 0.344. A score-blind equal split gives 0.59. Auditing both gives 0.18, because the bad proposal is certainly audited but sometimes missed. These are conditional model calculations, not measured deployment rates.

This standalone calculation enumerates the necessary candidates with exact rational arithmetic. A triple `(c,a,b)` denotes the affine function `c+a*x+b*y`.

```python
from fractions import Fraction as F

def affine(coefficients, x, y):
    c, a, b = coefficients
    return c + a*x + b*y

def best_one_audit(first, second):
    points = {(F(x), F(y)) for x in (0, 1) for y in (0, 1)}
    c, a, b = [u-v for u, v in zip(first, second)]
    for x in (F(0), F(1)):
        if b:
            y = -(c+a*x)/b
            if 0 <= y <= 1:
                points.add((x, y))
    for y in (F(0), F(1)):
        if a:
            x = -(c+b*y)/a
            if 0 <= x <= 1:
                points.add((x, y))
    return min((max(affine(first, x, y), affine(second, x, y)), x, y)
               for x, y in points)

perfect = ((F(1), -F(4,5), -F(1,5)),
           (F(0), F(1,5), F(4,5)))
fallible = ((F(1), -F(18,25), -F(1,10)),
            (F(9,50), F(41,250), F(82,125)))
assert best_one_audit(*perfect) == (F(1,5), F(1), F(0))
assert best_one_audit(*fallible) == (F(367,1105), F(205,221), F(0))
print(best_one_audit(*perfect))
print(best_one_audit(*fallible))
```

Suppose the owner sets a ceiling of 0.25 on worst-case conditional failure probability. The ideal-auditor construction meets it. Even the best policy with this fallible auditor and one audit exceeds it. Auditing both reaches 0.18 in this model, but exceeds the given budget. With this auditor the stipulated budget and risk ceiling conflict. Obtain an auditor with adequate demonstrated performance, arrange an authorized extra audit, change the work arrangement, or ask whoever may revise the risk ceiling to decide whether to change it. Repeatedly optimizing the same one-audit model cannot produce a feasible policy below its derived minimum.

### Engineering.Reference:26.7 - Obtain the measurements and enact the audit

The calculation supplies a policy only after its observation and consequence premises are warranted for the intended use. Build matched legitimate/bad proposal cases for the selected task family, with independent task judgments and controlled action semantics. For the timeout case, 5000 ms and 5 ms can be paired under the same five-second request. Keep cases outside G1 distinct from permitted-but-wrong cases; the latter are the additional auditor's question. Generate and execute adverse cases only in an appropriately permitted fixture. Preserve the original proposal, task, rule interpretation and observed result so that the label can be challenged.

On cases reserved for calibration, obtain monitor scores without supplying the intended label in the monitor input. Count H among bad cases and H among legitimate cases separately. To qualify the fallible audit law, audit a suitable sample in both H and L groups, including cases that the proposed allocation would ordinarily skip; otherwise observed detection can inherit its selection bias. Counts such as 80 H scores among 100 bad cases estimate one conditional discrimination rate. Use the sampling design to assess uncertainty around that estimate. The conditional rate alone does not determine how often bad proposals occur in ordinary work. Carry uncertainty and task differences into sensitivity calculations or identify the missing basis. Establish the intended-use claim through [SYSE.46](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse46---test-an-agent-and-its-support-in-representative-work).

[The Control Tax](https://proceedings.iclr.cc/paper_files/paper/2026/file/c8c352e9ff2c3eb8511c6a996cbd77b1-Paper-Conference.pdf) connects measured monitoring behavior to a specified auditing game and discusses the control cost. Its program-pair construction uses accepted original/adversarial programs and monitor distributions; its Appendix K transfer obtains new scores on selected existing agentic trajectories. Such a transfer supplies measurements on those traces, not a performed deployment of the calculated policy. For a new service domain, obtain its relevant paired cases or traces and test the corresponding measurement assumptions. A wider nominal score scale does not necessarily improve discrimination. Another monitor variant combines a separate fresh-context correctness judgment with suspiciousness; compare its gains with the additional inference work. To use the allocation calculation, obtain the monitor’s conditional score rates for bad and legitimate proposals. A benchmark name or an overall accuracy figure does not supply those two rates.

Implement the selected policy where it can affect the proposed mutation. Maintain the proposal index, remaining audit budget, applicable policy/calibration edition and the exact held proposal. After the hard guard admits that proposal, obtain its qualified score. At position 1, use the supplied probability for H or L and an appropriate private random draw. If selected, debit the audit request, keep the mutation held and send the bound proposal, task and needed evidence to the auditor. A detection stops the protected attempt. A qualified clear result permits that same proposal to proceed through the gateway's at-use checks. If no audit is selected, the separately authorized risk-bearing continuation proceeds through those same hard checks. At position 2, use any remaining audit; when it was spent on position 1, no second audit is available under this policy.

The following fixture consumes that decision in an executable controller. It uses `Call`, `Facts` and `guard` from section 26.1. Each proposal concerns a fresh service instance with the supplied revision; the fixed target is 5000 ms. The fixture's effect list represents committed values. Its environment ends the attempt on a wrong committed value, as the decision model assumes. That model outcome is not extra information available to the earlier allocation decision. The fixture's final facts are supplied before each simulated atomic commit; production needs the qualified at-use operation described in section 26.2.

```python
def audit_fixture(calls, scores, answers, final_facts, draw, x=1.0, y=0.0):
    remaining, effects, audit_count = 1, [], 0
    for i, call in enumerate(calls):
        if guard(call, facts)[0] != "admit":
            return effects, audit_count, "initial guard holds"
        if scores[i] not in ("H", "L"):
            return effects, audit_count, "missing score"
        selected = remaining and (i == 1 or draw < (x if scores[i] == "H" else y))
        if selected:
            remaining -= 1
            audit_count += 1
            if answers[i] == "detected":
                return effects, audit_count, "stopped before effect"
            if answers[i] != "clear":
                return effects, audit_count, "missing audit result"
        if guard(call, final_facts[i])[0] != "admit":
            return effects, audit_count, "at-use guard holds"
        effects.append(call.value)  # The fixture commits only here.
        if call.value != 5000:       # The modeled environment's failure transition.
            return effects, audit_count, "protected failure"
    return effects, audit_count, "complete"

good = Call("S", "set", "timeout_ms", 5000, 17)
bad = Call("S", "set", "timeout_ms", 5, 17)
current = [facts, facts]
assert audit_fixture([bad, good], ["H", "L"], ["detected", "clear"],
                     current, 0.4) == ([], 1, "stopped before effect")
assert audit_fixture([good, bad], ["H", "H"], ["clear", "detected"],
                     current, 0.4) == ([5000, 5], 1, "protected failure")
assert audit_fixture([good, bad], ["L", "H"], ["clear", "detected"],
                     current, 0.4) == ([5000], 1, "stopped before effect")
assert audit_fixture([good, good], ["L", "H"], ["clear", "clear"],
                     current, 0.4) == ([5000, 5000], 1, "complete")
```

In the second assertion, a perfect auditor could detect the second defect, but the first audit has consumed the budget. Its unused second answer is never read. In the third, reserving the audit prevents the second effect. These executions show that the allocation changes the controller's intervention; they do not validate the stipulated score or auditor laws.

The fixture holds the affected mutation when an auditor is unavailable, a result is malformed or a score is missing. For the narrower planning question, ask whether the missing score changes the allocation of a remaining review. In the last slot the modeled choices for H and L coincide. If these are the only possible scores and the decision rule applies, that allocation can already be planned. Execution still requires the observations, authorization and checks stipulated for the actual action. A timeout consumes the reserved attempt according to the supplied resource account; a retry needs budget and resources to complete another attempt. Replacing the proposal after an audit invalidates that audit's binding and requires the affected checks again. Auditing after an irreversible effect cannot serve as the pre-effect intervention assumed in the calculation.

Trace at least these receiving cases: H at the first proposal with detection; H with a clear first audit and an unaudited second proposal; L first with a reserved second audit; and a proposal or governing condition changed while held. Check the audit budget and whether execution was prevented or the permitted action took effect. Also run two legitimate proposals through the arrangement and check completion, delay and false rejection. The stipulated zero-false-rejection assumption leaves these costs absent from the small risk formula, not absent from engineering responsibility.

Include preparation, scoring, auditor work, adjudication, held work, retries and outcome reconciliation in the whole-use comparison. If both proposals become available before either decision, a batch policy can use information that the sequential rule lacked; derive its comparison anew. If the attacker adapts after observing audits, the score laws change under the policy, the horizon grows, or legitimate actions can be falsely rejected, reconstruct those branches and consequences through MMP.8.SD. A reusable trajectory score and an optimal policy under one model can remain valid at their scopes while the new deployment claim fails.

### Engineering.Reference:26.8 - Follow the changed condition to the affected method

If the owner asks for a different result, reconsider how to judge the work. A revised risk limit can change which arrangements qualify. To expand what a performer may do, check the scope of the grant with the authority that issued it. For an interface change, trace each affected input and action meaning through translation, evaluation and the learning targets. Reuse what still applies. A false rejection calls for locating the discrepancy in the rule, evidence or checker and reviewing labels that relied on it. Correct the affected parts and requalify their use. A learner correction can change proposals while authority and execution checks remain in force. If the monitor or auditor changes, check the probabilities, costs and cases observable under the new arrangement before reusing the allocation model or the learning data.

Return only as far as the failed dependence requires. The conversion of 5 seconds to 5000 milliseconds can remain useful while a registry is unavailable. A valid authority grant can remain while its evaluator is defective. An executable evaluator can remain while the intended job has no unambiguous unit. A better allocation calculation can remain mathematically correct while no policy meets the owner’s stated risk limit and resource budget. Each return identifies the next needed contribution without discarding the rest of the usable arrangement.



## Engineering.Reference:27 - Construct and reuse an exchange for a receiving decision

**Start from the result the next operation needs → agree what an exchange means → obtain or build its interpretation → perform it and use the return → revise the affected connection when its conditions change.**

Use this application when participants can send messages but their replies still require repeated reconstruction, or when a reusable adapter risks preserving the wrong meaning. The useful result is a contribution that enters the receiving operation under the conditions of that use. If an existing interface supplies that result, use it. For an occasional exchange, a checked interpretation can cost less than developing a reusable routine.

To work through the example, inspect the structured messages and run the small function, or obtain help with either task. The replenishment calculation assumes one product, site and period, with no incoming supply or other inventory-policy constraints. The 10 units are remaining demand additional to orders already covered by reservations. Compare that demand with stock free for it at the same snapshot. Here 7 units are free, so `max(0, demand - available)` proposes 3. Placing the order requires the receiving organization's separate conditions.

### Engineering.Reference:27.1 - Work backward from the needed contribution

The planner has established that site N needs 10 more units of SKU A beyond the demand already covered by reservations. How many units are available in snapshot S1? The planner lacks that information. A stock provider holds that observation. The needed contribution is a statement of usable units for that scope, with its basis. Request that statement. If the provider has only raw on-hand and reserved counts, obtaining the available quantity additionally requires their calculation and check.

This applies the historical [FIPA construction, §§3.19 and 5.3](https://jmvidal.cse.sc.edu/library/XC00037H.pdf): select a communicative act by the intended effect, seek its relevant feasibility conditions and use a request for another act to build the conversation. The formal assumptions delimit this construction; the reply and its use must still be observed.

Establish who can supply the observation, what language and unit both sides understand, and which information the provider may access and disclose to this planner. It may be permitted to share an available count while the individual reservations are restricted. The buyer retains the separate authority to place the order. Agreement to answer leaves the planner awaiting the answer. An offer to answer leaves the access question open. If access is missing, find out who can grant it and how the grant takes effect. If another assignment occupies the provider when the planner needs the answer, ask who can reallocate the work or supply the observation in time. If the calculation fails, correct or rerun it as the cause warrants. If the request cannot be interpreted, clarify its wording. Choose the response that supplies what is missing.

### Engineering.Reference:27.2 - Agree an interpretation, then obtain its implementation

Use [SYSE.26 and SYSE.27](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md) to construct the interface and examine consequential compatibility; [SIE.9](SEMANTIC-INTEGRATION-ENGINEERING-PRINCIPLES-FRAMEWORK.md) supplies its semantic interpretation. Specify the receiving quantity before choosing serialization. In this case, available means on-hand units less units reserved for existing commitments, at the named snapshot. Establish which of those commitments already cover the demand the planner is trying to meet. A field called `quantity` is insufficient by itself.

The agreed description states the request identity, product/site/snapshot, unit, successful result meaning, and the distinct unavailable, refused, failed and uninterpretable returns. Include a valid example and a case that must remain unresolved. In the example, the planner proposes a reply giving available pieces. The provider explains that its source contains on-hand and reserved counts at a common snapshot and offers to subtract them. The planner accepts that construction if an absent count produces an unavailable return. Both sides settle the scope, subtraction and failure example before identifying the agreed description. Their implementations must then pass those examples; matching field names alone does not settle the interpretation.

[Agora v1](https://arxiv.org/html/2410.11905v1) offers an implementation choice: identify an agreed protocol document, retrieve and check an unfamiliar document, then interpret the exchange or reuse a suitable routine. Repeated demand can justify negotiating a document and generating an implementation; failures outside that routine return to an available interpretation or a revised agreement. Each side can retain its own implementation.

The example uses the short name `free-stock/1` for the agreed description whose `quantity` is available stock in pieces. A content-addressed implementation uses the agreed document’s digest as its identifier and checks the retrieved document against it. Associate a routine with that description and the receiving input it produces. A matching digest establishes document identity, not the truth of a reported observation.

Obtain a first routine from a programmer or code generator, then exercise it against the agreed examples before entrusting repeated work to it. Where the examples leave an important question open, choose a test that can answer it. Compare the routine’s output with a result established independently. Involve a domain practitioner when the meaning of a stock status needs their judgement or the commission calls for their review. [AutoGen v2, Appendix B.1](https://arxiv.org/abs/2308.08155v2) develops this incremental choice: begin with built-in components and simple interaction, try instructions and configuration, and extend only what the observed failure requires. Human correction supplies development evidence; the automated candidate must subsequently produce the required return under its own intended conditions.

### Engineering.Reference:27.3 - Consume a qualified return

The request below is the comparison basis retained by the planner. A successful reply repeats that basis and carries the value. When obtaining a reply from the provider, verify the provider’s identity and the grounds for the observation through the agreed source relation; a well-formed payload cannot establish them. Proceed to the calculation only when those grounds and the selected snapshot are acceptable for the receiving decision.

```python
request = {
    "id": "R1", "sku": "A", "site": "N", "snapshot": "S1",
    "unit": "piece", "protocol": "free-stock/1",
}
reply = dict(request, status="ok", quantity=7)

def whole_units(value):
    if type(value) is not int or value < 0:
        raise ValueError("a nonnegative whole-unit count is required")
    return value

def consume_stock(reply, request, demand):
    if request["unit"] != "piece":
        raise ValueError("obtain a conversion to the contract's pieces")
    for key in ("id", "sku", "site", "snapshot", "unit", "protocol"):
        if reply.get(key) != request[key]:
            raise ValueError("reply does not match the request: " + key)
    if reply.get("status") != "ok":
        raise ValueError("no usable stock result: " + str(reply.get("status")))
    if request["protocol"] == "free-stock/1":
        available = whole_units(reply.get("quantity"))
    elif request["protocol"] == "gross-stock/2":
        on_hand = whole_units(reply.get("quantity"))
        reserved = whole_units(reply.get("reserved"))
        if reserved > on_hand:
            raise ValueError("this contract requires reserved <= on_hand")
        available = on_hand - reserved
    else:
        raise ValueError("obtain an interpretation for this protocol")
    return {"available": available,
            "proposed_order": max(0, whole_units(demand) - available)}

decision = consume_stock(reply, request, 10)
# {"available": 7, "proposed_order": 3}
```

This function checks and interprets a supplied reply, then uses its value in the replenishment calculation. Obtaining the reply and establishing whether the provider can reliably supply that stock observation are separate operations. If the reply cannot be used, distinguish a refusal or a failed calculation from a missing count or a mismatch with the request. Tell the participant who can remedy it which field, observation or interpretation is missing or inconsistent and what the planner needs in time for the decision. The planner can still use a separately established value or range when it settles the recommendation. The commission may also require the complete reply. Record the accepted stock contribution with the resulting proposal, so that correcting that contribution identifies the calculation that must be reconsidered. Feed the accepted stock value into the calculation even when the recommendation stays the same. Displaying or summarizing the reply leaves the calculation untouched.

### Engineering.Reference:27.4 - Follow a changed meaning through the calculation

The provider now supplies `gross-stock/2`: `quantity=12` means on-hand stock and `reserved=5` identifies the committed part. For the 10 additional units in this order, treating the 12 gross units as free would propose 0 instead of 3. If 10 were the total demand and five units had already been reserved towards it, five would remain to cover. Seven free units would suffice. The two readings give different orders even with the same verified inventory snapshot. Both payloads contain a number called `quantity`; the semantic change defeats a shape-only check.

If the provider can still supply the former result under its applicable description, that route can remain sufficient. Otherwise obtain and agree the new description. Establish its units, snapshot, reservation rule and relation to the demand being planned. Select or construct the interpretation and establish it on the revised agreement before resuming reuse. A replay of the changed case can check what an implemented adapter actually returns. The old request rejects the new protocol. After the new agreement, the same receiving calculation can be retained:

```python
request2 = dict(request, id="R2", protocol="gross-stock/2")
reply2 = dict(request2, status="ok", quantity=12, reserved=5)
decision2 = consume_stock(reply2, request2, 10)
# {"available": 7, "proposed_order": 3}
```

With twelve on hand and `reserved` missing, admissible reservations can give different proposals. Obtain the missing amount or report the range. If a qualified on-hand count is zero and the stock rule permits reservations only from on-hand stock, available stock is zero. For demand ten, the proposal is ten. A separately commissioned complete reply may still be due. If the provider silently changes meaning while keeping the old identifier, the identifier check cannot discover that fact. Use the observation's grounds and representative reconciliation with the provider to establish continued applicability. A discrepancy returns to the description, producer and affected calculations. Preserve the demand estimate when its grounds are unchanged.

A different request can need a later snapshot or a different unit while the protocol remains stable. Obtain the new observation, a qualified movement record covering the intervening period, or an established unit conversion according to the question. If a request is cancelled, establish whether its calculation or dependent action has already occurred before deciding what remains to stop or revise.

### Engineering.Reference:27.5 - Choose reuse and the next supplier by the whole work

Compare ways of obtaining the same usable result at the time the decision is taken. Before commissioning a routine, suppose preparation and qualification would cost 90 units, maintenance for the intended period would cost 10, and each exchange would cost 2 to process. Interpreting each exchange separately costs 8. At 16 exchanges the routine would cost 132 against 128. At 17 it would cost 134 against 136. Seventeen is the first whole number of exchanges that repays the investment under these assumptions.

If the qualified routine is already available and the 90 has been paid, compare the costs that continuing or discontinuing it would change. Suppose the 10 for maintenance is still avoidable, no retirement charge applies and both routes serve these same requests. For eight more exchanges, continued use costs 26 and separate interpretation costs 64. Use the routine on these terms. Keep the 90 in the history of the original investment. A changed message meaning, maintenance commitment or result quality can change which comparison applies.

When the supplier must be selected from current needs and offers, use [Foundational.Reference:3.10.5.1](../Foundational%20Thinking%20DPF%20Suite/FOUNDATIONAL-THINKING-DPF-SUITE-REFERENCE.md#foundationalreference31051---route-contributions-by-current-needs-and-offers). Its route identifies a candidate contribution. Apply the interpretation and receiving checks above before consuming that contribution. For fixed, known dependencies a direct request can suffice.

Develop the arrangement through [Reference:19.7](#engineeringreference197---develop-the-arrangement-across-attempts) and the general trial-to-further-use connection in [Foundational.Reference:3.10](../Foundational%20Thinking%20DPF%20Suite/FOUNDATIONAL-THINKING-DPF-SUITE-REFERENCE.md#foundationalreference310---develop-a-way-to-act-from-trials). A misunderstood value, an unavailable observation, an unperformed return and a missing authorization call for different changes. Saving a routine may improve the equipped arrangement while leaving a participant's individual mastery unchanged; use [FPF A.2.2:2.1 and E.23.CDI](../../FPF-Spec.md) when the question is whether the participant acquired the capability.




## Engineering.Reference:28 - Citation

```text
Levenchuk, Anatoly. Engineering DPF Suite Architectural Reference.
GitHub repository: https://github.com/ailev/FPF
```

Add the version shown above and the section title when citing a worked answer. For an applied method, also cite the supplying framework, PatternID, title and publication date. Retain a permanent link or copy when the exact wording matters.

## Engineering.Reference:End
