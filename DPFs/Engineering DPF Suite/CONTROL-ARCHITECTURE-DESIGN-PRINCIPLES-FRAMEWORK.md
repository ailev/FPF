# Control Architecture Design Principles Framework

**Edition:** [CAD, 22 November 2026](#cadreference8---names-and-continuing-references).

Use this framework when a control design must reconcile what can be observed in time, what the controller must remember, how decisions are divided, which commands remain feasible, and what the implementation can execute. It helps construct and compare those arrangements for an engineered dynamical system, including the choice to keep one sufficient controller.

The quantitative methods principally cover sampled linear models with bounded uncertainty and specified feedback-law candidates. The planning-and-feedback branch also gives a continuous-time error-bound construction under its own conditions. The framework covers this part of control engineering. Identification, unrestricted controller synthesis and physical qualification require their own methods.

# Table of Contents

- [Readme](#control-architecture-design-principles-framework-readme)
- [Control Architecture Design Architectural Reference](#control-architecture-design-architectural-reference)
  - [CAD.Reference:1 - What the language helps obtain](#cadreference1---what-the-language-helps-obtain)
  - [CAD.Reference:2 - The objects and independently useful contributions](#cadreference2---the-objects-and-independently-useful-contributions)
  - [CAD.Reference:3 - Information, tracking and execution must describe the same loop](#cadreference3---information-tracking-and-execution-must-describe-the-same-loop)
    - [CAD.Reference:3.1 - How information changes a command margin](#cadreference31---how-information-changes-a-command-margin)
    - [CAD.Reference:3.2 - A complete joint design and a changed delay](#cadreference32---a-complete-joint-design-and-a-changed-delay)
  - [CAD.Reference:4 - The layered planning-and-feedback branch](#cadreference4---the-layered-planning-and-feedback-branch)
    - [CAD.Reference:4.1 - The recurring whole problem](#cadreference41---the-recurring-whole-problem)
    - [CAD.Reference:4.2 - Why these four contributions belong together](#cadreference42---why-these-four-contributions-belong-together)
    - [CAD.Reference:4.3 - Connect dynamics, decisions and computation by their actual quantities](#cadreference43---connect-dynamics-decisions-and-computation-by-their-actual-quantities)
    - [CAD.Reference:4.4 - Reuse the external foundations without losing the subject transition](#cadreference44---reuse-the-external-foundations-without-losing-the-subject-transition)
    - [CAD.Reference:4.5 - Several legitimate entries and their returns](#cadreference45---several-legitimate-entries-and-their-returns)
      - [CAD.Reference:4.5.1 - Keep a qualified loop and govern its commands](#cadreference451---keep-a-qualified-loop-and-govern-its-commands)
    - [CAD.Reference:4.6 - Worked joint revision](#cadreference46---worked-joint-revision)
    - [CAD.Reference:4.7 - Recognition, assurance and the cost of the arrangement](#cadreference47---recognition-assurance-and-the-cost-of-the-arrangement)
    - [CAD.Reference:4.8 - Source boundaries, bias and future change](#cadreference48---source-boundaries-bias-and-future-change)
  - [CAD.Reference:5 - What is covered and what must be supplied](#cadreference5---what-is-covered-and-what-must-be-supplied)
  - [CAD.Reference:6 - Why one language, with independent uses](#cadreference6---why-one-language-with-independent-uses)
  - [CAD.Reference:7 - Sources, external suppliers and consequential change](#cadreference7---sources-external-suppliers-and-consequential-change)
  - [CAD.Reference:8 - Names and continuing references](#cadreference8---names-and-continuing-references)

## A. Choose the information available to control

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| --- | --- | --- | --- | --- |
| A.1 | [CAD.5 - Choose Observations and Internal State for Control](#cad5---choose-observations-and-internal-state-for-control) | Stable | Delayed observation; partial sensing; action history; information state; set estimation. “Which sensors and memory let this controller act within its limits?” “Can any action work with these observations?” | Uses A.3.3.PI and C.32.LCA; the main use is self-contained. CAD.2–CAD.4 are conditional receivers of :4.7. |

## B. Design a planning-and-feedback architecture

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| --- | --- | --- | --- | --- |
| B.1 | [CAD.1 - Derive a Control Decomposition from the Whole Problem](#cad1---derive-a-control-decomposition-from-the-whole-problem) | Stable | Control decomposition; information; horizon; computational burden. “Should these decisions be separated?” | Uses C.39 and MMP.9; CAD.2 develops the selected exchange; CAD.4 compares whole candidates. |
| B.2 | [CAD.2 - Construct the Planning and Feedback Interface](#cad2---construct-the-planning-and-feedback-interface) | Stable | Reference meaning; state reconstruction; sample-and-hold; reset; tracking dynamics. “What does the lower loop receive?” “How old can the report be?” “Should we send a target or a shift (§4.3)?” | Uses the selected decomposition and MMP.18; CAD.5:4.7 supplies the estimate-based branch. |
| B.3 | [CAD.3 - Construct a Jointly Admissible Command Domain](#cad3---construct-a-jointly-admissible-command-domain) | Stable | Invariant error; input reserve; constraint tightening; continuation. “Which commands can remain feasible?” | Uses CAD.2's connected dynamics; CAD.5:4.7 when state is estimated; returns to CAD.1 or CAD.2 on incompatibility. |
| B.4 | [CAD.4 - Co-design and Realize the Whole Control Architecture](#cad4---co-design-and-realize-the-whole-control-architecture) | Stable | Model order, gains, rates, deadlines and shared processors. “Can this design meet the duty? Can any permitted setting work? Which arrangement should we implement?” | Uses applicable results from CAD.1–CAD.3 and CAD.5, draws on MMP.21 and MMP.22 for scheduling and execution, and informs the system design decision in SYSE.6. |

# Control Architecture Design Principles Framework Readme

Within FPF Library, **CAD** is the reference code and document identifier for the **Control Architecture Design Principles Framework**. A reference such as `CAD.5:4.5` identifies a pattern section; `CAD.Reference:3.2` identifies the Architectural Reference's joint example. The local pattern numbers are addresses, not an execution order.

**Suite:** [Engineering DPF Suite](https://github.com/ailev/FPF/blob/main/DPFs/Engineering%20DPF%20Suite/ENGINEERING-DPF-SUITE-REFERENCE.md#engineeringreference0---engineering-specialization-and-maintenance) — control knowledge and design Methods for constructing, changing and sustaining engineered dynamical systems.

## Enter from the control question

| Your working difficulty | Obtain first | Direct entry |
| --- | --- | --- |
| A useful observation arrives after the action deadline, or different channels reveal different parts | An observation and memory arrangement, its error bound and the actions it permits; or a precise information limitation | [CAD.5](#cad5---choose-observations-and-internal-state-for-control) |
| One calculation cannot use the needed horizon, information and execution time together | A justified division of decisions and its couplings, an assessment of the existing division, or grounds to retain one controller | [CAD.1](#cad1---derive-a-control-decomposition-from-the-whole-problem) |
| Planner and feedback code use a “reference” with different timing or meaning | The actual exchange and its derived error dynamics | [CAD.2](#cad2---construct-the-planning-and-feedback-interface) |
| A stable controller cannot follow the requested command within state or actuator limits | A joint command and error domain for the required interval, including continuation or terminal conditions when required, or a demonstrated incompatibility | [CAD.3](#cad3---construct-a-jointly-admissible-command-domain) |
| Will the proposed loop meet its deadlines on a shared processor? Is a more accurate model, faster planner or extra sensor worth the resources? | Assess a design, establish whether any allowed design can meet the duty or compare feasible alternatives and their implementation requirements | [CAD.4](#cad4---co-design-and-realize-the-whole-control-architecture) |

You can use CAD.5 without adding a planner or splitting control into layers. If the lower loop is qualified, you can retain it and change command admission. If a current, complete observation and a simple controller meet the task, you can keep them and stop there. Read the [Architectural Reference](#control-architecture-design-architectural-reference) when several results must fit together or a change reopens their conditions.

The intended reader can work with state-space models, feedback laws, bounded sets and elementary optimization. A reader who lacks those means needs instruction or a qualified control-engineering contributor. The examples are mathematical constructions. Before relying on a physical installation, establish its model, uncertainty and execution premises.

# Control Architecture Design Architectural Reference

## CAD.Reference:1 - What the language helps obtain

A controller acts on information that can be partial, old or costly to obtain. If the plant response is still open, follow the operation that depends on it. Vary the response and its timing to find what lets that operation succeed (CAD.1 §4.1). When the response has a deadline, work back through the plant dynamics. At what times can the actuator apply the input and still leave the plant time to respond? Allow separately for the delay between issuing and applying the command. A later decision may come due while earlier commands are still in an actuator queue. Include those commands, the available actuation and the continuation the task requires in the model. When planning and feedback are separated, their different models and time scales add another coupling: an attractive nominal command may be impossible for the lower loop to realize.

Start with the decision the control design must support. For one installation the actual configuration can settle which dynamics matter. For a family of installations, establish where each design will be used, whether a single control law must serve the family and what the controller can know when it chooses an action. To qualify one architecture, show how its observations, command meanings, error allowances and execution conditions let it deliver the behavior in question. To rule out a guarantee with the available information, show that for every permitted policy using that information, some admissible course of events defeats the guarantee. A coarse bound can leave that question open.

CAD.5 constructs the information available to a specified controller. CAD.1–CAD.4 develop a planning-and-feedback arrangement when there is reason to separate the decisions. The two branches can be used independently. Their quantitative results connect where an estimate, command or timing claim from one enters the other.

A precise delayed sensor leaves recent disturbances unknown. A larger model can reduce modeling error while missing the deadline. A gain that reduces tracking error can consume more input authority. Conservative sets can protect a guarantee while excluding a useful design. All of these must be judged against the same task; a smaller isolated error measure is not automatically a better control result.

FPF C.43 supplies the common Method for connecting observation, choice and action in ongoing control. Apply it when the available assessment, alternatives and execution conditions need to become one coherent continuation; an adequate architecture can remain unchanged. CAD specializes the engineering construction of the information, command and timing relations. Its state sets, error bounds and feasible commands give quantitative answers under declared models; they do not by themselves settle the legitimacy of a goal, the economics of competing resource uses or a developing subject's next worthwhile problem. A changed information delay returns to CAD.5 and its dependent bounds; an unavailable correction can reopen CAD.3 or the architecture choice; a changed goal first changes the task against which those results are used.

[Which disturbances can wait for the next plan?](https://fpf.tools/C.43:4.1.5) The tracker can stay on course while using up the actuator range needed for the next reference change. Return the limits on that change to the planner. [CAD.2 §4.3](https://fpf.tools/CAD.2:4.3) derives the permissible shift from the uncertainty in the tracking error. Read the relation backwards to find how fresh the report must be.

[Is a new planner taking over?](https://fpf.tools/C.43.CT:4.3) If the last command may still be in transit, compare sending an increment with sending an absolute target. Which can the successor choose before an acknowledgement arrives? [Work out both ranges](https://fpf.tools/CAD.2:4.3) at the time each command could take effect.

[C.43 §4.5.1](https://fpf.tools/C.43:4.5.1) coordinates contributions without requiring a common period. CAD.2 specifies the order of events, behavior between updates and resets. CAD.5 keeps track of sample phase, information age and observation gaps. CAD.4 checks the shared schedule. A change of phase alone can make a command miss the update it was meant for. Recalculate which observations reach each decision and which commands reach the plant. Work at different rates can continue together while the shared resources and dynamics permit it.

## CAD.Reference:2 - The objects and independently useful contributions

The plant, sensors, actuators and controller computers are systems. A dynamical model is a mathematical description of selected behavior. A feedback law prescribes how to choose an input. A controller can compute and issue the command while a separate actuator applies the plant input. One device may carry out both functions. A design Method constructs or assesses an arrangement; one run of that Method is design work. The framework describes Methods and their relations. A model or feedback-law revision can change the required computation without requiring a different physical plant; changing a processor can change timing without changing the law.

In CAD.5, a *channel* is a realizable observation alternative with a measurement meaning, uncertainty, sample times, arrival conditions and resource demands. An *information state* retains what is needed to update the compatible possibilities and choose the next action. It can be a history, a sufficient recursive state or a conservative set representation; it is not necessarily another sensor or a physical control layer. The estimate $\hat x$, the true model state $x$, estimation error $\eta=x-\hat x$, nominal state $z$ and tracking error $e=x-Pz$ have different meanings. For each state component, trace what it represents in the plant and how a sensor reading constrains it. For example, a reading of shaft angle may leave the driven part’s position uncertain if there is play in the linkage.

In CAD.1–CAD.4, *planner*, *tracker* and *layer* name functional contributions in a control organization. To decide how far to follow one, start with the behavior due at the plant. Which decisions supply it, which control laws implement them and which physical controllers perform them in time? Several functions may share a processor or one function may use several processors. To identify a constituent of the design Method, establish which operation its construction requires. An engineer may instead use the result of an earlier supplier test. To claim that a particular controller executed a command, use evidence of that execution. These relations let the designer change an allocation while retaining the parts of the model on which the required behavior still depends.

When the issue is timing, specify the measured quantity. A sensor may deliver a sample every 100 ms. A requirement that a valve begin opening within 300 ms of a pressure drop concerns an event and a physical response. It also depends on when the observation becomes usable, how and when the controller chooses, and when the actuator starts moving. A plotting convention that puts a slower trace above a faster trace establishes their display order. To claim a planning and a tracking layer in service, identify which implementation supplies the target and which uses it to correct deviations. For a proposed design, state that allocation as a design choice and test it against the timing requirement.

Choose the detail of each model for the control question. Try varying a state component omitted from the planning description. Compare the admissible commands in the resulting states, accounting for what must remain possible afterwards. An incompatible pair exposes a loss. To justify one command, check it across all states consistent with the report and through the required continuation ([CAD.5 §4.6](https://fpf.tools/CAD.5:4.6)). Keep the distinctions the task needs, establish a bound that settles the question across the group or identify the information needed before acting. When the decisions interact, check whether distinctions removed from their separate models determine which states, commands and delays are possible together. This gives the engineer grounds for using a reduced model at a particular layer. Control layers can use models of comparable detail or models that preserve different distinctions.

| Recurring design question | What its Method constructs | Why the result can be needed independently |
| --- | --- | --- |
| Information sufficient for action | CAD.5: channel/timing alternatives, sufficient memory and update, estimation uncertainty and admissible action or impossibility | A single controller may need better observations without a different decomposition. |
| Useful separation of decisions | CAD.1: alternative decompositions, reasons for each split and exposed losses | A timing or horizon problem can change the split while sensing remains adequate. |
| Meaning and behavior of an exchange | CAD.2: reconstruction, command, hold/interpolation/reset rules and error dynamics | A communication or reference representation can change without replacing either controller. |
| Feasible command and continuation | CAD.3: compatible error and command sets, state/input margins and continuation conditions | A larger demand can exceed a previously useful domain while the architecture remains unchanged. |
| Realizable whole choice | CAD.4: feasible configurations, comparison under common demands, execution and revision conditions | A processor, solver or scheduling change can alter the preferred realization. |

These are connected problem families with independent uses. CAD.4 assesses complete designs, including whether a single controller can do the job. CAD.5:4.8 compares information arrangements. This Reference explains the quantities shared by those Methods and the conditions under which their results can be combined.

## CAD.Reference:3 - Information, tracking and execution must describe the same loop

### CAD.Reference:3.1 - How information changes a command margin

CAD.5 constructs compatible state histories from the measurements available before the action. Past inputs must be the inputs applied to the plant; a planned input or a measured value treated as current can produce a different information set. A run-wide bound $V_\eta$ must cover startup and every allowed delivery mode, not only a favorable observation window.

When the interface is

$$
u=K(\hat x-Pz)+Qz+Rv,
$$

CAD.5:4.7 derives the estimate-based version of CAD.2's tracking equation:

$$
e^+=Fe+Hz+Gv+w-BK\eta.
$$

Use the request limits $U$ and disturbance set $W$ of CAD.5 §§4.6–4.7. If the actuator can deviate from the request, allow for this both in the plant update and when finding which requests respect the applied-input limits. CAD.3 therefore receives the effective forcing $W\oplus(-BK)V_\eta$. For every admitted nominal state and command, its state and input tests become

$$
\lbrace Pz\rbrace\oplus E\subseteq X,\qquad
\lbrace Qz+Rv\rbrace\oplus KE\oplus(-K)V_\eta\subseteq U.
$$

The separate set sums are sufficient enclosures, not assertions that tracking and estimation errors are independent. A tighter joint representation may recover a useful design that these separate margins reject. A failure of a sufficient enclosure is consequently different from CAD.5's indistinguishability proof that no action can meet the demand.

**Can the errors that would break the limit occur together?** Start with an allowed initial state and the information available at startup. Generate each sample from the plant state at sampling with an allowed measurement error. Follow the delivery schedule. At each decision update the estimate with the samples the controller uses. Calculate the input for the reference in force and advance the plant with the executed input and an allowed disturbance. Keep the same history for all these calculations. One permitted history that violates a limit rules out the guarantee for this design. To establish the guarantee, cover all permitted histories, for instance by enclosing the reachable combinations of plant state, estimate and reference at each step and checking the errors and inputs over that enclosure.

A required command range can call for fresher observations. Conversely, a sensor or estimator change can enlarge $V_\eta$, shrink the usable command range and invalidate a performance claim. CAD.4 includes the cost of obtaining and updating the estimate. If a larger planner delays a packet, check which sample the controller uses and its age at the decision. A later arrival before the same read can leave both unchanged. Reuse the previous error bound while its assumptions still hold. If they fail, return to CAD.5 for a new bound and to CAD.3 for the affected margins.

What must the planner still be free to choose? Two states may admit one command in common. To [keep every admissible command available](https://fpf.tools/CAD.3:4.4), the planner may need to tell those states apart. To do so again at the next update, it may have to retain a distinction that changes none of today's commands.

### CAD.Reference:3.2 - A complete joint design and a changed delay

Consider the constructed scalar plant

$$
x_{k+1}=x_k+u_k+w_k,\qquad |w_k|\le .005,
$$

with $|x|\le .65$, $|u|\le .06$, initial $x_0=z_0=0$, and a requested nominal motion satisfying $|z|\le .5$, $|z_{k+1}-z_k|\le .04$. The required tracking bound is $|x-z|\le .11$, including intervals in which the nominal command uses the full rate $.04$. The lower law is $u=-.5(\hat x-z)$. Assume its update is completed every fast tick. The planner needs two fast ticks to calculate a new segment and supplies one every four ticks. Each calculation starts at least two ticks before its segment takes effect, and each new segment starts at the preceding segment's terminal nominal state. Hold $z=0$ until the first segment is available. These timing and joining conditions are premises to establish for an actual realization.

The installed scalar sensor measures the full state $x$ with error at most $.005$. Suppose that at each decision from tick 2 onward the controller uses a sample at most two ticks old. Propagating its measured value through the actual intervening inputs (CAD.5 §4.5) gives

$$
|\eta|\le r=.005+2(.005)=.015.
$$

Until the first sample is used, propagate the known $x_0$ through the executed inputs. At tick $k$ the resulting error radius is at most $.005k$ because only the disturbances are unknown. Propagation from $x_0$ alone gives a radius at most $.01$ through tick 2 and $.015$ at tick 3. Thus the uniform bound $.015$ covers startup. Even a first use at tick 4 would suffice if the controller uses a sample at most two ticks old at every decision from tick 4 onward. Check both the first use and the ages thereafter. Only delayed measurements are available here. A current reading with the same accuracy would give a smaller radius without retaining past inputs for this reconstruction.

CAD.2 models the timed segment by $d_k=z_{k+1}-z_k$, so

$$
e_{k+1}=.5e_k-d_k+w_k+.5\eta_k.
$$

CAD.3 obtains the invariant radius

$$
E=\frac{.04+.005+.5(.015)}{1-.5}=.105.
$$

The initial error is inside it. The input bound is $.5(E+r)=.06$; the state bound is $.5+E=.605\le .65$; the required tracking bound is met. At the end of a nominal motion, holding $z$ sets $d=0$, which stays inside the same admitted increment set and preserves the continuation. The conclusion is conditional on the stated sample, plant and timing bounds.

If the planner needs two more ticks after it receives an observation, it cannot use that observation in a plan due one tick later. If alternatives can be prepared in advance, check whether selection, verification and delivery can finish in time for the next read (CAD.4 §4.3). The joined segment permits an advance of $.04$ each tick with one plan every four ticks. Could a held target do the same? A jump of $4(.04)=.16$ would give the same advance over a block but violate the per-tick limit. Even if only the block advance mattered, a jump from alignment with zero estimation error would request $.08$ of input, above $.06$. Use CAD.4 to compare the resulting design with designs using another controller or a faster planner. Include the cost of each option. A sensor giving current readings becomes a candidate only if the equipment choice can be reopened.

Now suppose shared computation increases the maximum observation age to four ticks. If the first sample is still used by tick 2, CAD.5 gives $r=.025$. The same construction gives $E=.115$ and an input bound of $.07$. It no longer establishes the tracking and input limits. Reducing the allowed increment to $.03$ gives $E=.095$ and an input bound of $.06$ but gives up the required $.04$ rate.

Can this controller actually miss the tracking limit? Suppose the controller first uses the tick 0 sample at tick 2 and keeps using it through tick 4. At each decision from tick 5 through tick 10 it uses the sample taken four ticks earlier. Estimate the state by propagating that sample alone with the executed inputs (CAD.5 §4.5). Hold the plant and reference at zero for four ticks with zero disturbances and measurement errors. Prepare two joined segments in time to start at ticks 4 and 8. Each advances the reference by $.04$ per tick. From tick 4 on, take each disturbance to be $-.005$ and each measurement error at sampling to be $+.005$.

For $k=4,\ldots,10$ the executed inputs cancel in $\eta_k$, leaving the sum of the four intervening disturbances minus the error of the sample taken at $k-4$. At ticks 4 through 7 this gives $0,-.005,-.01,-.015$, then $-.025$ at ticks 8 through 10. The tracking equation gives $e_8=-.095$, $e_9=-.105$, $e_{10}=-.11$ and $e_{11}=-.1125$. Through tick 10 the largest input magnitude was $.0425$. At tick 11 the plant is at $.1675$ and the reference at $.28$. The tracking error exceeds the limit before the next input is applied.

This history rules out the guarantee for that estimator and feedback law if the schedule admits it. If the schedule excludes it, check the histories it permits. A tighter joint bound may then suffice. With the installed sensor, check whether rescheduling can restore the old age bound. Compare that change with revising the interface or controller. Where a change of equipment is possible, return the cost and benefit of fresher measurements to the system design decision (SYSE.6).

When computation is shared, check whether the observations used by the controller still meet the timing and error assumptions of CAD.5 §§4.5–4.7. If the previous estimate of uncertainty no longer covers them, propagate the revised uncertainty through the feedback law (CAD.2) and recalculate the affected tracking and actuator margins (CAD.3). Does the resulting command range still admit the required motion (CAD.4)?

## CAD.Reference:4 - The layered planning-and-feedback branch

This branch applies when separate planning and feedback decisions are worth considering. Its exact-state construction remains useful when the state itself is available. The estimate-based connection is in CAD.5:4.7 and CAD.Reference:3; use it wherever the implemented law acts on an estimate.

### CAD.Reference:4.1 - The recurring whole problem

A layered control architecture divides decisions while controlling one connected behavior. The division is useful when it lets different calculations use appropriate information, horizons and execution resources. It becomes harmful when each calculation relies on a behavior that the others do not supply.

The difficult question is therefore not just which operation follows another. It is whether the chosen decomposition, models, command meanings, error bounds, feasible commands and execution arrangement can all be true of the same closed loop. A later result can change an earlier design premise. The four Methods are separately usable because these questions arise independently; their results must still agree wherever one receives another.

To check a proposed split, follow each interaction lost in separating the calculations. Derive the tracking error under the exchanged command, its timing, the loop dynamics and the allowed uncertainties. The state clearance and actuator authority needed to contain that error limit what the upper decision may request. Those limits reshape the useful model, horizon and decomposition, while the resources needed to compute and execute them change timing again. Compare and realize this connected choice under one demand, and return a changed condition to the premise it invalidates.

### CAD.Reference:4.2 - Why these four contributions belong together

CAD.1 answers a functional design question: which decisions should become distinct and why? Its result determines which interactions are no longer solved together. A long-horizon optimizer and a fast feedback law are useful only if their separation addresses a difficulty, such as calculation time or unequal access to information.

CAD.2 answers a modeling and realization question: what behavior does that separation produce? It turns a selected command into an exchange with units, time, interpolation, feedback and reset semantics, then derives the joint evolution. This can reveal that a presumed “same reference” is a different signal after implementation. The result constrains the decomposition: an upper model that cannot be related to the lower dynamics under useful conditions is a reason to retain more state, change the command or abandon that split.

CAD.3 answers a feasibility question: which behaviors can be requested without contradicting the conditions of their realization? Tracking error measures performance and consumes physical clearance and correction authority. A command envelope that makes the bound large can leave no useful actuation range; a smaller envelope can restore feasibility but prevent the required task. This result therefore constrains both the interface and the original functional choice. It also distinguishes a possible next action from a domain in which operation can continue.

Can a proposed configuration serve the required duty? Would another be worth building? CAD.4 works back from the required motion and available resources to the choices of model, command, controller and schedule that can work together. A different processor, horizon or model order can change which commands arrive on time. That can change the error dynamics and the command domain. Use [CAD.4 §4.4](#cad444---search-jointly-with-bounded-conclusions) to vary the choices together or rule out a family when all its settings fail a necessary condition.

The order of use can vary. A part that relies on another part’s claim needs that claim and the conditions that make it useful. An inherited result can supply it. A changed condition can withdraw it. A missing result can block one architecture while leaving another usable.

### CAD.Reference:4.3 - Connect dynamics, decisions and computation by their actual quantities

The common quantities make the reasoning inspectable. The task sets a demanded progression, cost or reachability condition. A candidate command class S says what the planner may send. The interface yields an error evolution, such as $e^+=Fe+Hz+Gv+w$. S and the mismatch domain bound its forcing. An invariant E bounds the difference between nominal and realized behavior. The inclusions $Pz+E\subseteq X$ and $Qz+Rv+KE\subseteq U$ then restrict S. These are the exact-state formulas. When feedback uses an estimate, CAD.5:4.7 adds estimation error to both the forcing and the input allowance.

These quantities constrain one another. Enlarging S can enlarge E, which can make the proposed S inadmissible. Reducing E by changing a gain can increase the size of KE and consume more actuator authority. Reducing the planning model can shorten computation while increasing H or the mismatch set. A longer update interval can fit the computation and enlarge the change the tracker must absorb. A bigger model can remove an important residual but leave no time to use the result.

Thus “more accurate”, “faster” and “more robust” are incomplete comparisons until their quantities and costs are named. A more accurate nominal prediction does not imply a smaller implemented error if it arrives late. A smaller tracking error does not imply a better task result if the permitted command range becomes too small. A feasible computation does not imply safe execution if its output is applied at the wrong instant.

The engineer can change an interface, spend more computation or select another sensor or actuator within the design mandate. Before narrowing the command envelope, work through the required operations together. Can one permitted policy still deliver the duty on the information available, including each option the planner must retain until a later choice (CAD.3 §4.4)? If the restriction changes the promised behavior, give the proposed restriction and its consequences to whoever may revise the mission through SYSE.6. Compare the candidates against the original mission. A design for fewer commands may reveal what limits the others. Establish separately whether the planner could still do the work with that choice removed.

### CAD.Reference:4.4 - Reuse the external foundations without losing the subject transition

C.39 supplies the reasoning from a needed result back to necessary operations and forward through their joins. Here that reasoning asks whether the result called “a feasible controller” includes a realizable command, its timing and a continued path, rather than stopping at the existence of a feedback gain.

MMP.9 supplies the account of what model reduction removes. CAD.1 and CAD.2 use that account to decide whether the missing state creates memory or forcing that the planner must retain or the tracker must absorb. Calling the lower loop “fast” does not establish that its omitted dynamics are negligible.

MMP.18 supplies the general construction of compatible exchanges and scales. CAD.2 fills its control-specific content: which signal is held, which state is propagated, what resets, and how a reference change enters the error. A well-typed exchange still needs this behavior.

MMP.22 supplies the transformation from mathematical operations to workable performance. CAD.4 consumes it when choosing what to precompute, what data are available at the deadline, what resource is shared and which result can arrive. The computation is part of realizing the selected control behavior; successful algebra alone does not enact it.

C.30.LCA then helps describe the resulting control structure adequately. It can expose an unrepresented latency or lower guarantee. It does not establish the guarantee's truth. Conversely, a valid error calculation does not ensure that a view shows the assumptions needed by the next engineer.

These foundations remain useful outside control engineering. The subject contribution here is their specific connection to control decisions, error dynamics, admissible commands and execution.

### CAD.Reference:4.5 - Several legitimate entries and their returns

An engineer replacing a communication interface can start at CAD.2. Preserve the task, qualified model and existing controller law if they remain unchanged. Derive what the new delay or interpolation does to their connection, then return only the affected error and command assumptions to CAD.3. If the new interface cannot support any useful domain, the change reaches CAD.1 or the system architecture decision.

An engineer asked to increase speed can start at CAD.3. Hold the implementation and model fixed while testing the enlarged command class. If correction authority is exhausted, CAD.2 can investigate a continuous segment instead of a larger jump. CAD.4 compares that repair with a changed gain, faster planner or different plant arrangement. Start with the uncertainty that matters and revisit the results it affects.

Moving the same software onto a shared processor? Use [CAD.4 §4.3](#cad443---include-execution-in-the-design-equations) to establish when a sample is taken, which command arrives in time and when the actuator uses it, including unfinished work from earlier periods. Reuse the control result if the new arrangement preserves its premises. If the age of observations changes, revisit CAD.5. Carry any change of applied command into CAD.2 and the affected margins in CAD.3.

An engineer with a simple controller that already serves the intended use can stop before any of these expansions. That controller is the baseline if alternatives are compared. In a layered design, a guarantee for the tracking loop applies only to commands within that loop’s qualified range. Check what the planner can issue.

#### CAD.Reference:4.5.1 - Keep a qualified loop and govern its commands

When an existing loop tracks and rejects disturbances adequately, but abrupt or excessive commands violate constraints, command admission can be the remaining problem. [Garone, Di Cairano and Kolmanovsky's survey, §2.1 and §6.1](https://merl.com/publications/docs/TR2016-102.pdf) develops reference and command governors as additions before a stabilized loop. They modify commands using the current closed-loop state and predicted constraint admissibility, rather than merely applying a fixed low-pass filter.

For the basic held-command construction, use a model whose state includes the plant and controller. For each candidate command, hold it fixed in that model. From each proposed starting state, check the current limits and follow all allowed trajectories through the required interval. For continuing sampled operation, one way to cover an indefinite interval is to start with state-command pairs that meet the current limits. Keep the command unchanged. Remove a pair if the model permits no next step with that command or if any allowed transition leads outside the remaining set. Repeat. For an initial pair in a set that passes this successor test, induction justifies continued holding at the sampling instants. An unfinished elimination alone cannot justify it ([CAD.3 §4.4](https://fpf.tools/CAD.3:4.4)). A scalar reference governor selects an admitted step (the largest if attained and desired) along the line from the previous command toward the desired one; a command governor can optimize the command vector. The previous command supplies continuation only under the construction's admissibility and initialization conditions. Scalar search is smaller, while the restricted search direction can sacrifice response.

As a control architecture option, a governor can preserve a qualified lower controller and avoid introducing a reduced planning model. Compare its reference distortion, progress and computation with the required task. If filtering makes the requested arrival time unattainable, constraint satisfaction alone has not solved that task. After a change to the lower controller, sensor or timing, check whether the governor model and its admissible sets still cover the realized behavior. Revise the model or sets wherever their premises no longer hold.

Later constructions change different premises: observer-dependent domains in CAD.2–CAD.3, online cost adaptation in CAD.1, and inexact computation or controller switching in CAD.4. Use those developments only with their corresponding models and conditions.

### CAD.Reference:4.6 - Worked joint revision

Return to the exact-state, disturbance-free axis of CAD.2:5 and CAD.3:5. Feedback runs every tick. The planner needs two ticks to prepare and deliver a checked command. Given this division of work (CAD.1), should we hold a target or send a timed segment? Double the requested average advance of the reference from 0.025 to 0.05 per tick while retaining the four-tick planning interval.

CAD.2 derives how a jump at a block boundary and smaller increments at each fast tick affect error. CAD.3 turns that difference into actuator reserve. With the original gain of 0.5, the first jump from $x=r=0$ to a held target of $0.2$ requests an input of $0.1$, above the limit of 0.06. If the joined segment advances by at most $0.05$ in either direction at each tick and the starting error has magnitude at most $0.1$, the sampled model gives $|u|\le0.05$. If the next segment is missing, keeping the reference at the last endpoint without a jump preserves that bound. The reference can then miss its progress requirement. If the gain can change, [CAD.4 §5.1](#cad451---compare-rates-at-the-same-requested-progression) shows how to keep even the four-tick held target at the cost of a larger tracking error allowance.

For the segment design, check the starting error and every increment seen by the fast controller, including the handover. The interface also requires a continuous join. With the data available one block ahead, planning fits the four-tick interval. Check the timing of the generator, feedback and actuator too. [CAD.4 §5.2](#cad452---carry-the-mathematical-result-into-execution) shows why one tick of actuation delay can defeat the input limit even when the segment arrives in time. The reason for separating planning from feedback can still hold.

The error margin helps determine which commands the planner can issue. When the requested rate of advance changes, check whether those commands still let the reference advance that fast within the actuator limit. That test can change the choice of architecture even if the tracking error bound still holds.

### CAD.Reference:4.7 - Recognition, assurance and the cost of the arrangement

An engineer can recognize a candidate organization from a layered diagram and a candidate behavior from a plausible trace. Mathematical invariance establishes a conditional property. Before physical reliance, match model steps to sampling, command delivery and actuation in the installation. Compare the model’s predicted change under the applied input with the observed change, accounting for measurement error. A discrepancy can expose an inadequate model or disturbance bound. For a guarantee, justify those bounds and the execution conditions throughout the promised range. Use the grounds the intended claim requires.

Compare what cheaper or more specialised local decisions gain with the cost of keeping them compatible. Retain an adequate direct controller when the extra benefit would not justify that cost.

A whole-use inspection therefore asks whether the selected split has a useful reason, whether the derived exchange is the one realized, whether its command/error dependence closes, whether continuation and performance are distinguished, and whether implementation conditions fit. These questions use the full constructions of CAD.1–CAD.4.

### CAD.Reference:4.8 - Source boundaries, bias and future change

The constructions compared in the patterns answer different quantitative questions. To combine two results, derive the premises of the receiving calculation from the first result and the other assumptions for this same loop. State any additional premise still needed. The cost-elimination branch, sampled linear margins, continuous error-based safety transfer, reference governing and a specific two-layer co-design each retain their own models and qualifications. The direct derivations and explicit returns here make a first use possible without claiming complete coverage of control engineering.

The running linear case makes computations transparent but can bias intuition toward easy matching, full-state access and deterministic timing. Its general lesson is to derive and reconnect the consequences of a split. Its numerical margins, feasible domain and fallback remain local to the stated model.

When a source revises a relied-on condition, reopen that condition and its consumers. When a physical model or execution fact changes, reopen the claims that use it even if no source publication changed. A new paper can improve a method; a failed application can expose a missing family of problems. Either can justify revising the framework's scope, while an unchanged adequate supplier remains available.

## CAD.Reference:5 - What is covered and what must be supplied

The first quantitative use needs a usable plant model, initial conditions, uncertainty sets, candidate channels and delivery conditions, a specified feedback law or finite family, required state/input limits, and a control objective. CAD.5 develops information and action constructions for that class. CAD.1–CAD.4 add planning models, command reconstruction, error sets, joint constraints and execution choices when their assumptions fit.

The methods do not promise arbitrary nonlinear or learned-controller synthesis, identification of an unknown plant, security of a communication channel, or certification of a physical installation. Those tasks require their own methods. An unsupported disturbance envelope or an unbounded communication delay can defeat a mathematically correct conclusion here. Obtain the missing model or guarantee, restrict the intended use, or retain the negative result. The separate continuous-time branch in CAD.3:4.5 needs its stated derivative, Lipschitz and forward-containment premises; sampled constraints do not establish intersample safety.

A proposed architecture, a mathematically qualified model and a physically qualified implementation support different claims. For a guarantee, reconstruct the usable observations and applied inputs at each decision. Bound the error over the allowed run and find one command per information state that works for every compatible history (CAD.5 §§4.4–4.7). Check the required continuation (CAD.3 §4.4) and whether execution meets the assumed timing (CAD.4 §4.3). To establish what happened in a run, follow the actual observations and commands to actuation (CAD.2 §4.3).

The examples favor transparent linear calculations and explicitly bounded uncertainties. Exact sets can be expensive and outer sets conservative. A stochastic expected-cost task may justify a different estimator and schedule; CAD.5:11 compares that alternative. An unqualified biological analogy or a component score cannot replace the chosen model and control criterion.

## CAD.Reference:6 - Why one language, with independent uses

The information and layered branches share a control-engineering question: which implemented arrangement can produce the required behavior under the available information, actuation, time and resources? Their shared state, error and timing meanings make a result from one branch usable by the other. Keeping those connections explicit reduces the amount a reader must privately derive when a sensor, command or processor changes.

The language is narrower than systems engineering. SYSE.5 constructs the engineered system's functional organization and bearer alternatives; SYSE.6 decides the broader architecture. A control result is one input to those decisions. Putting all specialist derivations inside their general explanations would not remove the need to learn control modeling or maintain its source conditions. Conversely, a control engineer changing one sensor need not reopen the whole system design when its interfaces and required effects remain satisfied.

Two separate framework accounts could expose the same Methods, but would still need to maintain the common estimation/tracking/input/timing connection. One account with direct entries keeps that connection available while allowing independent change. Quantization can change CAD.5 and the bounds that consume its result without changing a valid decomposition. A new command governor can change CAD.3 or CAD.4 without changing an adequate information state. A common file does not require a common calculation or a fresh pass through every Method.

The gain is an obtainable connected explanation and localized adaptation, not a measured reduction in learning time or engineering cost. The costs remain substantial: modeling, set computation, numerical qualification, physical evidence and the effort to understand the selected branch. A direct existing controller, a suitable external design or a competent provider can be the cheaper sufficient route. Where the complete needed method is known, use its result rather than recreate it for this framework.

## CAD.Reference:7 - Sources, external suppliers and consequential change

The full source comparisons belong with the affected Methods. CAD.5:11 distinguishes the historical diversity-enabled sweet-spot model, internal prediction and applied-action feedback, bounded-set estimation and stochastic sensor scheduling. DeSS compares complementary components under a task and resource model; IFP concerns a controller's reuse of internal information. Neither establishes the other. The bounded-set construction was selected because the task requires hard sampled constraints.

CAD.1–CAD.4:11 compare decomposition, reduced-model interfaces, invariant margins, governors, safety filters, inexact computation and switching under their different conditions. A reference governor can preserve a qualified loop; a safety filter changes the applied control law and therefore the error calculation; separate stable switching modes do not establish a common invariant domain. A more recent result matters when it changes the usable construction or comparison, not merely because it has a later date.

| External supplying publication | Contribution used here | Receiving use and return |
| --- | --- | --- |
| [FPF Core](https://github.com/ailev/FPF/blob/main/FPF-Spec.md), C.32.LCA | General construction of complete control-architecture alternatives and their joint conditions | CAD supplies the specialized numerical constructions. When the task or the wider design changes, check which conclusions the system designer now needs and which premises of each calculation still apply. For instance, if a decision moves, will its inputs and the resulting command still arrive in time? Reuse derivations whose assumptions still hold. |
| FPF Core, C.30.LCA | Adequacy of a control-structure view | A view must expose the information, authority, timing and lower guarantees needed for its use. Its adequacy does not prove a control bound. |
| FPF Core, A.3.3.PI | Retaining information needed by future prediction and update | CAD.5 constructs a sufficient internal state and explains what a reduction must preserve. |
| FPF Core, C.39 and C.32 | Construction of useful connected ways and whole architecture alternatives | CAD.1 and CAD.4 use those general operations with control-specific models, alternatives and constraints. |
| [Systems Engineering DPF](https://github.com/ailev/FPF/blob/main/DPFs/Engineering%20DPF%20Suite/SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md), SYSE.5 and SYSE.6 | Functional organization, bearer alternatives and the system architecture decision | CAD results can supply that wider work. Control feasibility neither chooses every system bearer nor settles the whole project. |
| [Mathematical Modeling DPF](https://github.com/ailev/FPF/blob/main/DPFs/Foundational%20Thinking%20DPF%20Suite/MATHEMATICAL-MODELING-PRACTICE-DPF.md), MMP.9, MMP.18, MMP.21 and MMP.22 | Model reduction, compatible coupled models, scheduling with the information available to each participant, and ways to put mathematical operations into practice | CAD.1–CAD.4 provide the control-specific receiving operations. Recheck the affected error and deadline bounds when the model exchange, information available at a scheduling decision or implementation changes. |

These remain external contributions. Core does not require this DPF for its own applications. Select an obtainable edition of a supplying publication and the exact relied-on content before applying it. If a relied-on premise changes, revisit its receiving use. If only the carrier or publication date changes, inspect compatibility rather than assuming either breakage or preservation.

For the domain construction, a changed plant, measurement model, uncertainty, command objective, admitted switching, timing or resource arrangement reopens the dependent calculation. Revisit the imported claim affected by a source correction. Unchanged information, interface or model results remain usable under their original conditions.

## CAD.Reference:8 - Names and continuing references

This is the **22 November 2026** edition of **Control Architecture Design Principles Framework (CAD)**, a constituent of the Engineering DPF Suite in FPF Library. Cite the framework and edition together with the full PatternID and section needed for the claim or calculation.

*Control architecture design* here means designing the organization of observations, retained information, control decisions, exchanges and execution for the engineered dynamical behavior stated in CAD.Reference:1–2. The design can retain a single controller. **CAD** is a local reference code for this named framework in FPF Library, not the general engineering abbreviation for computer-aided design.

Each complete Method has one body below. This Reference explains the framework and its conditional connections.

## CAD.Reference:End

# A. Choose the information available to control

## CAD.5 - Choose Observations and Internal State for Control

> **Type:** Method pattern
> **Status:** Stable

### CAD.5:1 - Problem frame

**Use this when** an engineered controller has to act before a complete, accurate observation is available. A rapid channel may reveal only part of the situation; a more complete channel may describe an earlier state. You need to choose the channels and their timing, determine what the controller must remember or predict, and establish what control those arrangements can support.

For example, an inspection result can arrive after two control updates while a simpler sensor reports one critical quantity immediately. To use both sensors, the controller must relate their observations to the same evolving system, account for actions already performed, and retain uncertainty about unobserved disturbances.

This is a specialized method for **sampled linear control with bounded uncertainty**. It constructs a sufficient information arrangement for a specified control task and a given state-feedback law or a finite set of such laws. It also supplies a stronger negative result when indistinguishable situations require incompatible actions. It does not synthesize arbitrary nonlinear controllers, identify an unknown plant, or infer biological mechanisms from a control analogy.

The intended practitioner can use state-space models, bounded sets and feedback laws. Start with the required controlled quantities, admissible state and input sets, operating horizon, a usable plant model, and realizable sensor and execution alternatives. For one workable arrangement, connect the information available at each decision to an admissible action and the required continuation. Establish that the internal state can be updated in time with the resources available. For an architecture choice, compare the arrangements against the same control task.

Retain a simpler qualified arrangement when it works. A current complete observation can remove the need to reconstruct a delayed state. An unobserved but sufficiently bounded component can remove the need for a sensor. If the only question is whether a diagram represents a constructed control structure adequately, use C.30.LCA.

### CAD.5:2 - Problem

An accurate observation of the past is not an accurate observation of the present. Between sampling and acting, the plant has evolved under the inputs actually applied and the disturbances it experienced. A record of issued commands establishes the applied inputs only under an actuation model that warrants that inference. Combining the latest values from several channels can therefore create a state that never existed. A point estimate can also hide alternatives that demand different actions.

The value of reducing estimation error depends on its effect on control. Error in a harmless direction may cost more to remove than error in a direction that exhausts an actuator margin. Conversely, a low average error can coexist with an unacceptable possible trajectory.

The design problem is to obtain enough timely information for the required action and continuation, at an acceptable sensing, communication, memory and computation cost.

### CAD.5:3 - Forces

| Force | Consequential tension |
| --- | --- |
| Freshness and completeness | A rapid partial observation may constrain the next action more usefully than a delayed complete one; neither dominates without a plant and a task. |
| Prediction and unobserved disturbance | Known actions allow a past observation to be propagated, but prediction cannot reconstruct disturbances that no available channel distinguishes. |
| Compact internal state and retained dependence | A small representation is cheaper; discarding correlation, sample time or applied-input history can invalidate its next update. |
| Estimation and control | A sensor can improve estimation while leaving the limiting action unchanged. A smaller error bound can enlarge the set of feasible commands. |
| Rigorous bounds and execution cost | Exact feasible sets can be expensive. An outer approximation is usable if its additional uncertainty still permits control before the deadline. |
| A chosen realization and architectural necessity | Removing one internal path tests that realization. It does not establish that every controller without that path fails. |

### CAD.5:4 - Solution

Construct the possible current states from the information available at the action time. Determine whether **one action**, chosen with that information, works for all those states and admits the required continuation. Use failures of that construction to change the observation, its timing, the internal representation or the control demand. For an assessment of a given architecture, return what its available information permits. If the decision calls for a choice, compare complete alternatives under the same demand.

#### CAD.5:4.1 - Fix the action time and the control-relevant distinctions

Use the sampled plant model

$$
x_{k+1}=A x_k+B u^a_k+w_k,\qquad w_k\in W,\qquad x_0\in X_0.
$$

Here $u^a_k$ is the input applied during the update, which can differ from the requested command. Specify state or output constraints, input limits and the duration for which they must hold. The discrete guarantee covers sample instants; physical constraints between samples require a qualified intersample model and bound. A tracking problem can use deviation coordinates about a known reference; changes of that reference must remain in the model.

For the direct construction below, $A,B,W,X_0$ are known, $W$ and $X_0$ are bounded, and the executed input is available to the estimator. Known actuator queues can first be included in the plant state. Account for actuation error wherever it affects a constraint, a state update or the observations used for control. If the discrepancy is unbounded, show that its relevant effects remain bounded before relying on the bounds below.

State what is available **before** selecting $u_k$. A packet that arrives after that selection cannot support that action. Include sampling phase, transmission, computation and actuation timing in this account. Where the control argument relies on fresh updates, establish the maximum usable observation age and the gap between required samples. Delivery delay alone leaves the sampling interval open.

Ask which situations remain possible given the observations and executed commands in this history. The controller must issue the same command in situations it still treats alike. If the task is to find one command, a difference can be left unresolved when one command works throughout the set and supports the required continuation. If a planner must retain [the full choice](https://fpf.tools/CAD.3:4.4), a difference matters as soon as it changes which commands can be used. An incompatible pair suffices to rule out a common action at that history. Section :4.6 tests the whole set and the reach of an impossibility claim.

Begin with the least elaborate plausible arrangement. Include a qualified current sensor, a fixed observer meeting the task, or no observation of a harmless stable component. Any of these can be the selected arrangement if it meets the task.

#### CAD.5:4.2 - Form realizable observation and timing alternatives

For each offered channel $j$, specify its observed quantity $C_jx$, error model, sampling rule, delivery rule and resource demand. For a nonsaturating bounded-error channel, a packet contains

$$
(j,\tau,y),\qquad y=C_jx_\tau+v,\qquad v\in V_j,
$$

where $\tau$ is the sample time and $k-\tau$ is its age when used. The channel's constraint on the sampled state is the set

$$
M(j,\tau,y)=\lbrace x_\tau:y-C_jx_\tau\in V_j\rbrace.
$$

If the channel quantizes the noisy reading, find the cell of readings that produce this symbol, including its rule at the thresholds. Keep a proposed $x_\tau$ if some error allowed for it puts $C_jx_\tau+v$ in that cell. For a common error set $V_j$, the possible noise-free readings therefore belong to the cell plus $-V_j$. Apply any shared error constraints across packets in §4.3. A saturated extreme cell may be unbounded; do not replace it with a small symmetric error interval. For adaptive thresholds, retain or communicate the thresholds used for that sample.

What quantity might be worth measuring? Look for a set of still possible histories that no command can serve together (§4.6), or a command the planner could lose by treating them alike. Trace back to a quantity that could differ before the deadline. Try locations and times where it could be measured. Which histories would still give the same report after allowing for sensing error, delay and loss? Where they still conflict, try a second observation or a different earlier action. Check the complete arrangement, since either change can affect what is observed next. For a specified channel and schedule, construct their timing and information conditions directly. For a choice among a finite set, construct the feasible alternatives. A bound valid across a family can settle the comparison for that family. Include the resource coupling that can change their timing: two sensors sharing a bus, for example, need not retain their isolated delivery bounds. Trace a sample from acquisition to use under that load. From the sampling rule, queue service and loss policy, determine which combinations of gaps, delays and losses are allowed. An observed maximum alone describes the runs observed. A fixed periodic schedule or an explicitly bounded family of allowed modes supplies timing conditions for the error calculation. The number of cases and the cost of set propagation still have to fit the design and execution effort. Arbitrary online sensing policies require a separate policy construction.

A rapid narrow channel, a slow complete channel and their combination are useful candidates when the problem suggests them. Future-disturbance preview is different from a delayed observation of the current plant; give it its own prediction model rather than treating its timestamp as negative measurement delay.

Determine how speed and accuracy are related for the proposed design. Use the device, encoding, bandwidth, energy or other physical constraints to establish that relationship. If a fast complete channel fits the same total budget, it may remove the reason for a heterogeneous arrangement.

#### CAD.5:4.3 - Construct an internal state that can be updated

Let $D$ be the largest allowed measurement age. A general sufficient representation retains the compatible joint set of recent states

$$
\xi_k=(x_k,x_{k-1},\ldots,x_{k-D}),\qquad \xi_k\in\Xi_k,
$$

together with the applied-input history, sample identities and the schedule or arrival mode needed for subsequent updates. At startup retain only states at nonnegative times and use $X_0$; do not invent a prehistory. The set $\Xi_k$ represents states compatible with the initial condition, model, applied inputs and all observations already incorporated.

Propagate each retained history with the executed input and the disturbances that history admits. If a bias or other shared state constrains later disturbances or measurement errors, retain the information needed to enforce that dependence. The state update is

$$
T(\xi_k,u^a_k,w_k)
 =(A x_k+B u^a_k+w_k,\mspace{5mu}x_k,\ldots,x_{k-D+1}).
$$

For a packet arriving at the next action time, intersect this predicted set with the measurement constraint on its **historical component** $x_\tau$. With several packets, intersect all their valid constraints. If delivery carries information, retain histories that could also produce the observed arrival pattern, including silence by the decision time. To rule out a threshold crossing from silence, check that every otherwise compatible history with a crossing requires some report to arrive by then. A report triggered by the crossing and guaranteed to arrive is one way to establish this. Project the updated set onto its first component to obtain $X_{k+1}=\pi_0\Xi_{k+1}$.

This construction gives a sufficient internal state. It preserves the correlation between a past observation and the present through intervening dynamics and actions. A smaller representation may also suffice. Separate marginal intervals need not preserve that correlation; using them as a Cartesian outer approximation is safe only when the ensuing larger uncertainty is carried into control.

A practical realization can use a replay buffer, an observer with equivalent sufficient memory, or a recursive outer set such as an interval, polytope or zonotope. In each case, the represented set must contain every state compatible with the stated model and data. Approximation may enlarge that set; it may not discard a possible state merely to obtain a feasible control.

#### CAD.5:4.4 - Preserve the information needed by the next update

At each action time, use the following causal order:

1. Propagate the previous representation using the executed input and the allowed disturbance.
2. Constrain the retained histories by each new packet at its sample time and by what the arrival pattern, including silence, implies under the delivery rule (§4.3). Then obtain the current-state projection.
3. Use the projection for a current-state estimate. Choose an action from the full information available by the decision time, including any dependence between past observations and future disturbances. The projection alone suffices when it preserves the admissible actions and continuations needed for the duty. Apply the action by its deadline and retain the executed input for the next update.

Once no future packet can refer to a state older than $D$, project it out if the retained representation still preserves every constraint it places on future disturbances, observations and actions. This is different from throwing away the dependence between retained states. Duplicate packets do not supply additional independent information. In a bounded-set construction, independent noise need not be assumed: common error sources must be represented jointly or enclosed conservatively. With an uncertain timestamp, use the union of the admissible timestamp hypotheses, not their intersection.

If the compatible set becomes empty, the current model, bounds, packet, timestamp or executed-input record is inconsistent. A reset to an arbitrary point would discard the inconsistency. Use a separately qualified fallback, obtain a new trusted initialization, or declare the demanded continuation unsupported. Packet loss or delay outside the allowed family likewise invalidates the relevant bound until a qualified recovery applies.

Reduce the internal representation when its update and control use remain sufficient. One exact reduction is available when $s=T_rx$ has closed dynamics $T_rA=A_rT_r$, the needed observations factor as $C_j=C_{rj}T_r$, the admissible future disturbances, errors and packet arrivals can be determined from the retained state and history, and the control law and constrained quantities depend only on $s$. To construct $T_r$ for linear observations, constrained outputs and feedback, start with a basis of their combined row space. Multiply those rows by $A$ and add a basis for the new directions. Repeat until the span stops growing. Express the products in that basis to obtain $A_r$. Check the dependence of errors, disturbances and arrivals separately. Then use $s^+=A_rs+T_rB u^a+T_rw$ and the corresponding observation sets. If an omitted component influences a required future quantity, its influence must instead be retained or bounded.

Thus two histories may be merged only when the merged representation still supports every required future update and action under the allowed future observations and disturbances. Equal current estimates are not enough. A.3.3.PI develops this general sufficiency test; here the joint-state construction provides a control-specific realization.

#### CAD.5:4.5 - Obtain a usable error bound

Choose a representative $\hat x_k$ and compute an enclosure $V_{\eta,k}$ such that

$$
x_k=\hat x_k+\eta_k,\qquad \eta_k\in V_{\eta,k}.
$$

The enclosure can be obtained directly from $X_k-\hat x_k$. To qualify a continuing controller, obtain a bound valid over the whole allowed run, including startup, admissible delays, sample gaps and loss modes. A bound from one favorable packet sequence is insufficient.

For scalar propagation over $d$ steps with coefficient $a$ and known executed inputs, start with a radius $\epsilon$ **in state units** at sampling. For $y=cx+v$, $c\ne0$, $|v|\le b$, use centre $y/c$ and radius $b/|c|$. With saturation or incomplete observation, bound the compatible state set first. Given disturbance radius $q$, a sufficient propagated radius is

$$
r(d)=|a|^d\epsilon+q\sum_{i=0}^{d-1}|a|^i.
$$

Propagate the centre through the same updates, adding each executed input’s effect and the centre of the disturbance interval used for the radius $q$. For $|w|\le q$ the latter centre is zero. The second term in the radius covers uncertainty about unobserved disturbances. A more accurate old sample does not remove it.

For a multidimensional plant, a finite-window construction gives a sufficient bound without requiring every sensor to observe every coordinate. Take available samples with times $\tau_i\in[k-L,k]$, subtract their known input responses, and stack them:

$$
r_i=y_i-C_i\sum_{s=k-L}^{\tau_i-1}A^{\tau_i-1-s}B u^a_s,\qquad
r=O x_{k-L}+n,\qquad O_i=C_i A^{\tau_i-(k-L)}.
$$

The stacked noise has components

$$
n_i=C_i\sum_{s=k-L}^{\tau_i-1}A^{\tau_i-1-s}w_s+v_i.
$$

Obtain $N$ by applying these linear maps to the allowed joint disturbance and measurement-error set; separate component bounds give a conservative enclosure if the joint set is unavailable. Retain shared disturbances when practical. If $O$ has full column rank, choose a left inverse $J$, $JO=I$. For example, select independent rows with a matrix $S$ until $SO$ is square and use $J=(SO)^{-1}S$. Other choices may amplify noise less. Form

$$
\hat x_k=A^LJr+\sum_{s=k-L}^{k-1}A^{k-1-s}B u^a_s.
$$

A sufficient error enclosure is

$$
V_\eta=\left(\bigoplus_{s=k-L}^{k-1}A^{k-1-s}W\right)
       \oplus(-A^LJ)N.
$$

The Minkowski sum $\oplus$ adds all allowed elements of its operands. This enclosure may be conservative because the same disturbances occur in both terms; it does not assume their independence. If the extra uncertainty matters, substitute the stacked noise expression into the estimation error. Collect the coefficients of each shared disturbance before bounding the result over the original joint set (§5.5). Cover the admissible window and schedule modes by a common bound or by mode, including startup from $X_0$. Poor conditioning of $O$ can make a full-rank window useless for the required control margin.

Check the rank of $O$ for the samples actually available by the deadline. Full column rank gives the left inverse above. Observability with all scheduled samples does not ensure that a shorter or interrupted window has that rank. The task itself may need less. A stable hidden component may have a small enough reachable set; a reduced state from :4.4 may suffice. If the window has no left inverse, return to the compatible-set construction and the required actions rather than declaring every such design impossible.

#### CAD.5:4.6 - Establish control under that information

First establish that the observations and earlier executed inputs admit at least one history. Inconsistent observations call for checking the information model. Choose one action using the information available now and test it over all compatible possibilities. Check whether the limits apply to requests, applied inputs or both. For example, suppose a request $u$ results in $u^a=u+d$ with $d\in D$. For a limit $U_a$ on applied input, require $u+d\in U_a$ for every possible execution. In the tests below use $U$ for the requests satisfying that condition and any separate request limits. Include the effect $Bd$ in the disturbance as well. If every disturbance can occur with every execution error, replace the original $W$ by $W\oplus BD$. For coupled effects use the admitted joint possibilities or a conservative enclosure. Include persistent actuator state in the model when needed. Meeting the next-state constraint alone does not establish the applied-input limit. When any $x\in X_k$ can occur with any $w\in W$, the robust inputs for the next-state requirement $R_{\mathrm{next}}$ are

$$
\mathcal U(X_k)=
\lbrace u\in U:A X_k\oplus\lbrace Bu\rbrace\oplus W\subseteq R_{\mathrm{next}}\rbrace.
$$

This inclusion also supplies a sufficient test when the product $X_k\times W$ encloses the possible pairs. For a halfspace $h^\top x\le b$ of $R_{\mathrm{next}}$, the product-set test is

$$
\sup_{x\in X_k}h^\top Ax+h^\top Bu+\sup_{w\in W}h^\top w\le b.
$$

Evaluate the suprema for the constraint directions using the sets' support functions where available. Require the proposed input to be available for every compatible history. When state and disturbance are coupled, let $J_k(u)$ be the set of pairs admitted by those histories under that input. A superset can certify an upper limit but can also contain a violating pair that is impossible in operation. The exact halfspace test is $\sup_{(x,w)\in J_k(u)} h^\top(Ax+Bu+w)\le b$. For example, suppose $x\in\{-1,1\}$, $w=-x$ and $x^+=x+u+w$. Then $u=0$ gives $x^+=0$ for both states. Combining the separate ranges allows the impossible pair $(1,1)$ and loses that conclusion. A failed outer bound is a reason to recover the dependence when it matters to the design.

One feasible step does not establish a continuing guarantee. A sufficient construction for a specified feedback $u=K\hat x+g$, with constant $g$ in the selected operating mode, uses $F=A+BK$:

$$
x_{k+1}=F x_k+B g+w_k-BK\eta_k.
$$

Find a set $R$, containing the allowed initial states and contained in the required state set, for which

$$
F R\oplus\lbrace Bg\rbrace\oplus W\oplus(-BK)V_\eta\subseteq R,
\qquad
K(R\oplus(-V_\eta))\oplus\lbrace g\rbrace\subseteq U.
$$

With the applicable input and execution conditions included as above and a valid uniform error bound, these conditions prove state and input admissibility by induction. For a stable $F$, one constructive candidate is the reachable sum of the forcing set $D_f=\lbrace Bg\rbrace\oplus W\oplus(-BK)V_\eta$:

$$
R_\infty=\bigoplus_{i=0}^{\infty}F^i D_f.
$$

Use a finite outer approximation with a bounded tail, and enlarge it for the specified initial set if necessary; verify the inclusions after enlargement. For example, if an induced norm satisfies $\lVert F\rVert\le q_F<1$ and $D_f$ lies in a ball of radius $d_f$, the ball of radius $d_f/(1-q_F)$, enlarged to contain the initial ball, is invariant. A Euclidean norm larger than one does not prove that no other norm or set works.

These are sufficient conditions, not a universal synthesis algorithm. A stable hidden mode may be handled without measurement; an unstable or tightly constrained uncertain direction may exhaust the input or state margin. Failure can mean excessive approximation, a poor given feedback, an infeasible information arrangement, or an infeasible demand. Distinguish them.

For a feasible observation history, intersect the admissible action sets for all histories still indistinguishable at the time of choice. An empty intersection rules out a guaranteed next action at that point. Pairwise checks can miss this failure. Suppose an unobserved planar integrator $x^+=x+u$ can start at any vertex of an equilateral triangle of side 2, and its next state must lie in the unit disk. A translation can place any two vertices at opposite ends of a diameter. The smallest circle containing all three has radius $2/\sqrt{3}>1$, so no translation meets the requirement for the full set.

To exclude an information arrangement from initialization, show that every permitted causal policy can be forced to fail. Earlier actions can change which observations will be available. For a sufficient obstruction start with possible histories giving the same initial information. For each common command still allowed, carry forward possible continuations giving the same next information. If every permitted choice can be met by such a continuation up to a decision where no command serves the remaining histories together, no rule using those observations can guarantee success. Keep the histories consistent with the whole command sequence. A conflict after just one earlier choice can rule out that choice alone. To look for an earlier command that avoids the conflict, propagate all the histories under a candidate command. Group them by the information that could be available at the next choice, including any possible silence. Check the continuation for each group. The command may separate conflicting histories or make a common continuation feasible. A counterexample shows why that earlier choice matters. In the scalar integrator $x^+=x+u$, let $x_0$ be 1 or 3, observe its sign at each tick, allow $|u|\le3$, and require $x_2=0$. If the first command is 0, both states remain positive and need different final commands. To separate their signs, subtract a value strictly between 1 and 3. Choosing their midpoint gives command $-2$ and states $-1$ and 1 with distinguishable signs. The next command can bring either to zero. In :5.2–:5.3 the adverse disturbance histories remain indistinguishable for any earlier common commands. That is what allows the negative result there to cover the channel arrangement.

#### CAD.5:4.7 - Connect the information result to a layered control construction

The method can be used without a layered architecture. When CAD.2 supplies a nominal state $z$, command $v$, reconstruction $P$ and control interface, replace its exact-state feedback by the implemented estimate:

$$
u=K(\hat x-Pz)+Qz+Rv,\qquad e=x-Pz,\qquad \eta=x-\hat x.
$$

For $x^+=Ax+Bu+w$ and $z^+=A_pz+B_pv$, the derived error dynamics are

$$
e^+=F e+H z+G v+w-BK\eta,
$$

where $F=A+BK$, $H=AP+BQ-PA_p$, and $G=BR-PB_p$. The additional forcing $-BK\eta$ is the effect of acting on the estimate.

Use the effective disturbance set $W\oplus(-BK)V_\eta$ in CAD.3's invariant-error construction. Take $W$ and $U$ as in §4.6, including any execution error in both affected tests. To certify the constraints using separate bounds, check every allowed nominal state and command for $\lbrace Pz\rbrace\oplus E\subseteq X$, and

$$
\lbrace Qz+Rv\rbrace\oplus K E\oplus(-K)V_\eta\subseteq U.
$$

These sums are conservative enclosures, not assertions that tracking and estimation errors are independent. A joint set can retain their correlation when the separate bounds are too costly.

CAD.4 compares the memory, communication and worst-case completion time each estimator needs, the packet timing it tolerates and the error bound it guarantees at each decision. After a sensor change or extra load on a shared processor, check the samples actually available, their errors, ages and gaps against the estimator’s assumptions. A replacement sensor or even an increase in age within the established limits can leave $V_\eta$ valid while changing the cost or time left to act. If the guarantee no longer applies, derive a new error set. Check what this changes in $E$, the input margin and the nominal motion the planner can request. Consider a tighter joint set when separate bounds would exclude a useful option.

The added result is the construction of observation availability, internal information state and estimation uncertainty. Use CAD.1–4 for decomposition, operational interfaces, tracking bounds and the whole architectural comparison.

#### CAD.5:4.8 - Compare whole alternatives and return to the failed dependence

When comparing channel-and-schedule alternatives, establish for each relevant alternative the information update, its cost and delay, the error bound and the control conclusion. Keep the demanded behavior, initialization and resource accounting on a comparable basis. A bound that excludes a family can settle its part of the comparison. If a sufficient design test fails, determine what remains open about feasibility. To test what a particular realization owes to an internal path, remove that contribution while keeping the rest of the law fixed where this is feasible. To challenge necessity for the task, try a permitted alternative without that path. For example, retune the remaining gains and test the resulting law against the same requirement. A successful alternative refutes necessity for the task it meets. Failure of one alternative leaves the others open (§5.4).

For an order asking for one workable arrangement, give a feasible design, its cost and its margin under the stated conditions. To claim it is the best of a finite family, compare the same objective and rule out improvement by any alternative, through a direct comparison or a bound covering several alternatives. Otherwise return the best qualified member found and the unresolved alternatives. A stochastic design can instead minimize an explicitly selected expected cost, but its covariance or a finite successful simulation is not a deterministic bound for this method's hard constraints.

Return according to what failed:

| Observed failure | Useful design return |
| --- | --- |
| The whole set of histories compatible at this decision has no common admissible action | Check whether an earlier permitted action can avoid that information state. If the conflict is unavoidable, change the observations, their timing or the actuation, or seek an authorized change in the required behavior. |
| A feasible set is too large only after coarse approximation | Retain a useful correlation or use a tighter representation; include its execution cost. |
| Estimation uncertainty fits, but the given feedback violates an input limit | Evaluate another feedback and its continuation, a feasible physical redesign, or a revision of the demand by the party authorized to change it. Do not label this a sensor impossibility. |
| A longer observation gap or shared-resource delay breaks the bound | Restore a qualified timing arrangement or recalculate the information and control sets for the changed timing. |
| A stable unobserved component fits the task without intervention | Retire a channel and its history only if the remaining observations still support every required decision. |
| A mode switch changes the permitted error or invariant set | Prove that the actual state and information representation enter the new qualified set, or retain a common valid bound. |

#### CAD.5:4.9 - Make the result executable and reusable

For a feasible arrangement, return the channel meanings and timing, initialization, internal state and update, control law, and the argument for admissible behavior under the plant and resource conditions. For an impossibility result, give the conflicting histories or other grounds for exclusion. State whether they rule out an action at one decision history, the specified law, or every permitted policy from initialization. A failed sufficient calculation can leave feasibility open. For a comparison, explain which alternatives qualify, which are excluded and which remain undecided.

Connect sample timestamps and identities, executed inputs and the estimator's update to the components that supply and use them in the implementation. Qualify computation and transport deadlines under the proposed shared load. Select an already qualified behavior for missing data, inconsistent data and late completion; “hold the last command” is not automatically safe.

For a specified arrangement, explain what the available observations and retained state permit and which changes would invalidate that conclusion. When commissioned to design the arrangement, identify the sensing and memory choices the designer made and how each supports the required action.

### CAD.5:5 - Archetypal Grounding

#### CAD.5:5.1 - A rapid partial observation and a delayed complete observation

A control engineer has to choose sensors and decide which earlier measurements and inputs the controller should retain. A fresh measurement of only part of the state and an older measurement of the whole state can each leave a relevant uncertainty. The following design compares using either source alone and using them together against the same state, input and budget limits. The plant has two normalized deviation coordinates:

$$
x_{k+1}=
\begin{bmatrix}1.2&0\cr 0&0.8\end{bmatrix}x_k+u_k+w_k,\qquad
|w_{1,k}|\le0.04,\quad |w_{2,k}|\le0.02.
$$

The initial state is known to be zero. At every sample the requirement is $|x_1|\le0.08$, $|x_2|\le0.06$, with $|u_1|\le0.12$, $|u_2|\le0.08$. Inputs are executed without delay and their executed values are available. All specified packets and computations finish before the relevant input selection. These are assumptions of a mathematical design case, not measurements of a physical installation.

The offered sensor packages are:

| Package | Observation available before $u_k$ | Error bound | Sensor-resource cost |
| --- | --- | --- | --- |
| F | Current $x_{1,k}$ only | $0.01$ | 1 |
| S | Both coordinates at $k-2$, at every tick after startup | $0.005$ per coordinate | 1 |
| H | Both current coordinates | $0.005$ per coordinate | 3 |

The sensor budget is 2. Estimator execution and transport capacity are assumed separately qualified for F+S; the sensor cost is not a claim about total implementation cost. Compare F, S and F+S under this budget, and retain H as the simpler alternative if the budget changes.

With F+S, check where the delay in S would exhaust the error allowance. Only F can report the first coordinate without delay. Use F there and propagate S’s second coordinate using the executed inputs.

$$
\hat x_{2,k}=0.8^2y_{2,k-2}+0.8u_{2,k-2}+u_{2,k-1}.
$$

For this implementation, retain the two applicable input values and the delayed packet's sample time. The uncertainty bound is

$$
r_1=0.01,\qquad
r_2=0.8^2(0.005)+(1+0.8)(0.02)=0.0392.
$$

Before the first delayed packet arrives, propagate the known initial state and inputs; the second-coordinate uncertainty is at most $0.02$ after one update and $0.036$ after two. The same bound $0.0392$ therefore covers startup. Incorporating S's first-coordinate information as an additional intersection is permissible but unnecessary for the following guarantee.

Choose $u_i=-a_i\hat x_i$, with $a_1=1.2,a_2=0.8$. Then $x_i^+=a_i\eta_i+w_i$, so

$$
|x_1^+|\le1.2(0.01)+0.04=0.052<0.08,
\qquad
|x_2^+|\le0.8(0.0392)+0.02=0.05136<0.06.
$$

Whenever the required state bounds hold,

$$
|u_1|\le1.2(0.08+0.01)=0.108<0.12,
\qquad
|u_2|\le0.8(0.06+0.0392)=0.07936<0.08.
$$

The initial state is admissible, and these inequalities establish the state and input requirements for every subsequent tick and every disturbance and measurement error within the stated bounds. This is a continuing conditional guarantee, not an inference from a plotted trajectory.

One run makes the internal information visible. Let measurement errors be zero and take $w_1=0.04,w_2=0.02$ at every update. At $k=1$, $x_2=0.02$, but no S packet has arrived and its prediction is zero. At $k=2$, $x_2=0.036$, while S reports $x_{2,0}=0$. At $k=3$, S reports $x_{2,1}=0.02$; the propagated center is $0.0128$, not the current $x_{2,3}=0.0488$. The difference $0.036$ is due to the two unobserved disturbances. The controller applies $u_{2,3}=-0.01024$. On the next tick its prediction includes this executed input. Reusing the old observation without that input would no longer implement the qualified update.

#### CAD.5:5.2 - Why the individual channels do not suffice

With F alone, the second coordinate is never observed and does not influence the observed first coordinate. Consider two runs with opposite second-coordinate disturbances and otherwise identical information. The controller chooses the same second-coordinate commands in both. After five updates, half their separation is

$$
0.02(1+0.8+0.8^2+0.8^3+0.8^4)=0.067232>0.06.
$$

No common center can place both states inside the required interval. This excludes every causal controller using F alone under the stated assumptions, not just $u=-A\hat x$.

With S alone, the latest two first-coordinate disturbances are unobserved when the next command is chosen. Even with perfect older observations, the next first-coordinate interval has unavoidable half-width

$$
0.04(1+1.2+1.2^2)=0.1456>0.08.
$$

The same indistinguishability argument rules out the required all-time bound. Improving the old measurement's accuracy cannot recover these disturbances before their consequences matter.

F+S is therefore sufficient where either offered channel alone is insufficient, under the same sensor budget and timing assumptions. The benefit of combining channels is specific to this task and the packages compared. The comparison leaves open whether another package would do better.

#### CAD.5:5.3 - Increase the delay, then change the design or the demand

Suppose bus contention changes S's age from two ticks to four, while F and the requirements remain unchanged. The reconstructed second-coordinate radius becomes

$$
r_2(4)=0.8^4(0.005)+0.02(1+0.8+0.8^2+0.8^3)=0.061088.
$$

The same controller's next-state bound is $0.8r_2(4)+0.02=0.0688704$, which exceeds $0.06$. More decisively, four unobserved disturbances plus the next one yield the half-width $0.067232$ from :5.2 even if S's old measurement is exact. F still reveals nothing about the second coordinate. Thus a different filter or gain using the same available information cannot restore this hard bound.

The required behaviour cannot be guaranteed with these channels and timing. For a redesign, consider restoring the qualified two-tick transport arrangement or obtaining a timely observation of the second coordinate. A change to the required behaviour or to the plant calls for the corresponding authority. If the sensor budget becomes 3, H alone supports the same feedback with next-state bounds $0.046$ and $0.024$; its input bounds are $0.102$ and $0.052$. H needs no delayed-observation reconstruction. It is now a simpler sufficient choice.

A different task can also justify less information. If the allowed second-coordinate deviation becomes $0.12$, retain F and set $u_2=0$. The unobserved stable second coordinate has the invariant bound

$$
|x_2|\le\frac{0.02}{1-0.8}=0.1<0.12.
$$

S, its delayed packet processing and its input-history reconstruction are then unnecessary. This is sufficient for the changed task; it is not a cheaper solution to the original $0.06$ requirement.

#### CAD.5:5.4 - What an internal-path ablation does and does not establish

For the scalar noiseless plant $x_{k+1}=a x_k+u_k$, with a one-tick delayed observation $y_k=x_{k-1}$, the predictor

$$
\hat x_k=a y_k+u_{k-1},\qquad u_k=-a\hat x_k
$$

uses the executed-input history. Removing that input term while retaining the remaining gains gives $u_k=-a^2x_{k-1}$. At $a=1.2$, the resulting characteristic polynomial is $\lambda^2-1.2\lambda+1.44$; its roots have modulus $1.2$, so this ablation is unstable.

It does not prove that every controller lacking that input-history path is unstable. Retuning the memoryless delayed-output law to $u_k=-0.6x_{k-1}$ gives roots of $\lambda^2-1.2\lambda+0.6$, both with modulus $\sqrt{0.6}<1$. The latter establishes stabilization of this noiseless model, not the original predictor's performance or a bounded-disturbance constraint guarantee.

Use the first comparison to explain why the tested realization depends on its internal path. Use an impossibility argument such as :5.2–:5.3 when claiming that the available information cannot meet a requirement under any controller in the stated class.

#### CAD.5:5.5 - Recover two coupled coordinates from observations at different times

The general construction in :4.5 is not a coordinate-by-coordinate delay correction. Consider

$$
A=\begin{bmatrix}6/5&1/5\cr 1/10&4/5\end{bmatrix},\qquad B=I,
$$

with disturbance radii $(.04,.02)$ and measurement-error radius $.005$. At time $k=2$, use a first-coordinate observation sampled at time 0 and a second-coordinate observation sampled at time 1. Both samples and the applied $u_0,u_1$ are available before this estimate is used. After subtracting the known input response,

$$
r=\begin{bmatrix}y_{1,0}\cr y_{2,1}-[0\ \ 1]u_0\end{bmatrix},
\quad
O=\begin{bmatrix}1&0\cr 1/10&4/5\end{bmatrix},
\quad
J=O^{-1}=\begin{bmatrix}1&0\cr -1/8&5/4\end{bmatrix}.
$$

Thus $\hat x_2=A^2Jr+A u_0+u_1$. The second measurement contains $w_{02}$, the second coordinate of the first disturbance, so it is related to the uncertainty in the subsequent propagation. Writing $w_0=(w_{01},w_{02})$, $w_1=(w_{11},w_{12})$, and the two measurement errors as $v_1,v_2$, substitution gives

$$
\eta_1=\frac65w_{01}-\frac3{10}w_{02}+w_{11}
       -\frac{141}{100}v_1-\frac12v_2,
$$

$$
\eta_2=\frac1{10}w_{01}-\frac1{40}w_{02}+w_{12}
       -\frac{47}{400}v_1-\frac{33}{40}v_2.
$$

The exact coordinate radii for the stated box of original uncertainties are $(.10355,.0292125)$. Using the separate Minkowski enclosure in :4.5 gives the larger radii $(.11155,.0612125)$: the same $w_{02}$ was allowed to vary separately in two occurrences. Both enclosures are valid; retaining the shared variable can save a margin that a conservative test would spend.

This calculation supplies a finite-window error set, not a controller or an all-time guarantee for this new plant. The next use is :4.6 with the required actions and continuation, or :4.7 when a planning-and-feedback interface is already selected. Repeated use also needs the other allowed sample windows and startup to be covered.

### CAD.5:6 - Bias-Annotation

The finite model and channel catalog can omit a better physical realization. Sensor-resource prices are contextual, and error or delay bounds need engineering grounds. An exact mathematical result cannot establish those grounds.

The bounded-set construction favors robust guarantees and can be conservative. A stochastic expected-cost problem may favor a different sensor schedule or estimator. Neither answer should be presented as the optimum for the other's criterion.

A compelling biological or organizational analogy can suggest a useful design question without supplying the engineered plant, uncertainty set or execution guarantee. Internal information reuse also admits different mathematical and physical realizations; a chosen block diagram is not evidence of a unique anatomy.

### CAD.5:7 - Conformance Checklist

- The controlled task, action time, initialization and allowed uncertainty are explicit, including the meaning of an executed input.
- Each observation constrains the state at its sample time; admissible sample gaps, delivery modes and resource coupling are included.
- The internal representation can be updated without discarding a control-relevant dependence; approximations enclose all compatible states.
- The control conclusion uses one action for the available information, and a continuing guarantee includes a valid error bound and continuation argument.
- One arrangement meets the commission when its information, admissible actions, required continuation and implementation fit the stated plant and resource constraints. A comparison considers alternatives under that same demand.
- A changed delay, observation or internal-state reduction returns to the affected calculation.
- An ablation, a failed sufficient bound and an information-based impossibility have different stated scopes.

### CAD.5:8 - Common Anti-Patterns and How to Avoid Them

| Failure | Repair |
| --- | --- |
| Treating the most recently received values as simultaneous current state | Retain sample times and propagate their constraints through actual intervening inputs and disturbances. |
| Selecting sensors solely by total estimation error | Calculate the actions, constraints and continuation that the remaining uncertainty permits. |
| Assuming a complete delayed observation removes uncertainty | Retain the disturbances accumulated since the sample; test whether any action can tolerate them. |
| Keeping only an estimate and losing the means to update it | Construct sufficient history or an equivalent recursive state; verify the next update after the proposed reduction. |
| Turning a smaller covariance or successful simulation into a hard bound | Use the stated stochastic conclusion or derive a separate bounded-set guarantee. |
| Calling a conservative test failure a physical impossibility | Recover the admissible joint histories. Establish the incompatible actions and which earlier policies can reach or avoid the conflict. |
| Removing an internal path, keeping all gains, and concluding the path is universally necessary | To look for a counterexample, try retuning without that path under the same requirement (§5.4). To establish necessity, exclude every permitted alternative without the path (§4.6). |
| Adding a second sensor without including shared transport and compute load | Recalculate timing and the resulting error under the joint realization. |

### CAD.5:9 - Consequences

The result connects observation selection to the actions and continuation the controller can achieve under the remaining uncertainty. It can justify a combination of channels, a retained internal history, a tighter representation, or the removal of unnecessary sensing.

The cost is explicit modeling and calculation. Exact joint sets can grow too expensive, and robust outer sets can reject useful designs conservatively. The result remains conditional on the model, bounds, timing and implementation. It supplies neither a general guarantee for learned perception nor a complete treatment of nonlinear, state-dependent sensing and actuation.

### CAD.5:10 - Rationale

Information matters through distinctions the next action must respect. A measurement can refine an old state while leaving recent disturbances unresolved. Applied-input history makes predictable change available to the controller; it does not create missing information about unpredictable change.

The method therefore joins three constructions: compatible state histories, a sufficient internal update, and a common action with a qualified continuation. In §5.1 the two channels suffice together because the rapid channel restricts a direction whose uncertainty grows too quickly, while the delayed complete channel is sufficient for the slower direction. Under the relaxed limit in §5.3 the unobserved direction stays within that limit without intervention.

This separates two ideas often discussed together. **Diversity-enabled sweet spots (DeSS)** concern a favorable whole arrangement of components with different limitations under a specified task and resource model. **Internal feedback pathways (IFP)** concern reuse of internal action, prediction or state information in a controller's realization. One does not prove the other; the information and control calculations must establish how the two are connected in the controller under study.

### CAD.5:11 - SoTA-Echoing

How can a designer choose realizable observations and sufficient internal memory for bounded-error sampled control? The method joins state estimation and robust control constructions through their information, timing and admissibility conditions.

- [Nakahira, Liu, Sejnowski and Doyle, 2021, “Diversity-enabled sweet spots in layered architectures and speed–accuracy trade-offs in sensorimotor control”](https://doi.org/10.1073/pnas.1916367118) supplies a historical model of complementary pathways. Retain its demand for a whole-task and resource comparison; do not universalize its speed–accuracy relation or infer IFP from that DeSS model.
- [“Internal Feedback in Biological Control: Architectures of Diversity and Delays,” 2022 version](https://arxiv.org/pdf/2109.11752v3) supplies a related mathematical contrast between fast partial and delayed observations. Its selected-model and ablation comparisons do not establish necessity across all retuned architectures. Sections :4.6 and :5.4 retain that distinction.
- [Li, Sarma, Sejnowski and Doyle, 2023, “Internal feedback in the cortical perception–action loop enables fast and accurate behavior”](https://doi.org/10.1073/pnas.2300445120), especially its estimation and attention constructions, makes the role of internally available actions and predictions explicit. Adapt that mechanism, with its stated model limits. Do not adopt its asserted scalar no-IFP optimum: in the one-tick-delay, unit-white-noise model of pp.3/11 at $a=1$, the proposed gain $k_1=-1/4$ yields stationary state variance $80/27$, while $k_1=-1/2$ yields $12/5$; both closed loops are stable. This comparison uses the article's state-only cost, not a control-effort penalty. The guarantees here use the separately stated bounded-disturbance criterion.
- [Casini, Garulli and Vicino, “Adaptive Threshold Selection for Set Membership State Estimation with Quantized Measurements,” author copy linked to the 2025 publication](https://www3.diism.unisi.it/casini/pdf/TAC_2025.pdf), §§3–6, develops feasible-set updates and adaptive quantization ([IEEE Transactions on Automatic Control](https://doi.org/10.1109/TAC.2025.3545704)). Adopt the set interpretation and explicit outer-approximation cost. Its higher-dimensional threshold choice targets output uncertainty, so control constraints and heterogeneous delivery timing still need the construction here. In particular, output uncertainty and its asymptotic boundedness are not the same requirement as the all-time state and input constraints in :4.6.
- [Dutta, Wilde and Smith, 2023 version, “A Unified Approach to Optimally Solving Sensor Scheduling and Sensor Selection Problems in Kalman Filtering”](https://arxiv.org/pdf/2304.02692v2), §§II–IV, offers an alternative when the selected criterion is weighted expected estimation or LQG cost under finite-horizon resource constraints. Its mixed-integer construction can compare schedules under that stochastic formulation. Do not relabel its covariance result as a hard feasible-state bound; use it when its criterion is the required one.

Choose between these approaches by the required conclusion, permitted uncertainty model and executable cost. A fixed observer or current complete observation can remain preferable. Reopen the construction when the demanded constraint, admissible timing, sensor model, available computation or a relevant stronger result changes the design conclusion; a later publication date alone does not establish dominance.

### CAD.5:12 - Relations

[SYSE.5](https://github.com/ailev/FPF/blob/main/DPFs/Engineering%20DPF%20Suite/SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse5---develop-an-engineered-systems-functional-organization-and-bearer-alternatives) develops the engineered system's functional organization and bearer alternatives. This method supplies a specialized construction for its observation, internal information and control-use contributions. Its qualified alternatives and limitations can enter SYSE.6's broader architecture decision; they do not decide that whole architecture.

C.32.LCA supplies the general construction and comparison of a control architecture. This specialized method develops the mathematical information construction for the bounded class stated in :1. C.30.LCA qualifies the corresponding control-structure view rather than deriving the estimator or controller.

A.3.3.PI supplies the general test for retaining information needed by future prediction and update. Sections :4.3–:4.5 construct sufficient internal state and error bounds for the present control problem.

[CAD.1–4](#cad1---derive-a-control-decomposition-from-the-whole-problem) supply the connected quantitative construction of decomposition, interfaces, tracking bounds and whole control alternatives. Section :4.7 provides the explicit composition: estimator error enters their forcing and input constraints, while their execution arrangement constrains this method's observation age and computation time.

### CAD.5:End

# B. Design a planning-and-feedback architecture

## CAD.1 - Derive a Control Decomposition from the Whole Problem

> **Type:** Method pattern
> **Status:** Stable

### CAD.1:1 - Problem frame

**Use this when** a control problem seems to call for different planning and reaction times, but “add a strategic, tactical and operational layer” does not tell you which decisions belong where. You may also have an inherited hierarchy whose purpose is no longer clear.

Establish what the whole loop must do, for how long and under which operating conditions. If the plant response is still open, follow the operation that depends on it. Vary the response and its timing and trace the consequences for those involved. Separate the responses and limits that must hold together, including through changes of mode, from preferences for comparing feasible designs (§4.1). Determine which decisions could be separated and which interactions each proposed separation would have to preserve.

Retain a qualified controller that meets the task and implementation constraints unless a different arrangement earns its added cost and risk.

### CAD.1:2 - Problem

A hierarchy can divide a diagram while leaving the original difficulty untouched. A planner assumes commands can be realized, a tracker assumes commands change slowly, and neither assumption follows from the split. Conversely, trying to solve every decision at the fastest rate can make a good control formulation impossible to execute.

The design problem is to change the organization of decisions while retaining enough of their interactions to obtain the required behavior.

### CAD.1:3 - Forces

| Force | Consequential tension |
| --- | --- |
| Long-horizon choice and rapid correction | A larger look-ahead can improve a plan while consuming time needed for reaction. |
| Simplification and lost interaction | An easier subproblem can omit actuator limits, memory or coupling that determines feasibility. |
| Local improvement and whole performance | A better isolated planner can issue commands that make the combined system worse. |
| Functional separation and realization | Different decision rates do not require different processors; shared processors introduce interference. |

### CAD.1:4 - Solution

#### CAD.1:4.1 - Formulate the unsplit question

[Express the behavior of the whole in acceptance tests](https://fpf.tools/SYSE.2:4). State the controlled quantities, objective or preference, hard constraints, operating domain, disturbances, measurements and available actions. Distinguish how fast the dynamics and disturbances evolve, how long a choice matters and how long it takes to make and execute. Faster updates help only if observation, computation and actuation support them.

Use a centralized mathematical formulation when it helps reveal coupling, even if that formulation is too expensive to run. It can be a finite-horizon objective with dynamics and constraints, a reach-and-avoid problem, or a reference-following requirement. It is the common comparison basis, not a promise that one optimizer must solve everything.

Test a qualified simple controller against the same conditions. If it already suffices, it can answer a request for a workable architecture. For a comparison, identify the benefit another arrangement would have to provide and its cost. Use a bound, analysis, operating record or trial that can settle the remaining difference.

When a qualified existing loop has adequate tracking and disturbance rejection but requested commands violate constraints, compare adding a reference or command governor before redesigning that loop. Use the joint plant-controller model, admissible initial conditions and qualified command-update rule described in [CAD.Reference:4.5.1](#cadreference451---keep-a-qualified-loop-and-govern-its-commands). Trace the delayed or modified command through the loop. Check whether the command and the response respect the limits and deliver the performance specified in §4.1. If so, keep the candidate and compare the effects of delay or distortion on the objectives. Otherwise use the missed response or violated limit to specify what another interface, planner or controller must achieve.

#### CAD.1:4.2 - Separate decisions because their information and effects differ

Start from the inputs available to the unsplit controller. Change one allowed choice and propagate both responses under the same conditions. Follow the difference through the duty or until its remaining effect can no longer matter to the duty. Vary what the controller cannot tell apart before acting. For each possible history, work out which commands could still meet the duty. Look for one command common to all those histories and a way to continue on each subsequent report. If the planner needs the full choice, compare the sets of commands themselves (CAD.5 §§4.1, 4.6). Bound the cost of obtaining the needed observations and computing the command. Group decisions when their information, effects and timing support one useful calculation or law. For each proposed group, distinguish the control function, the operations that implement it and the equipment that executes them. Several functions may share a processor, and one function can depend on operations performed by several devices. Check the control or execution relation that matters to the original problem before drawing a part–whole conclusion from the layer diagram.

**Would faster decisions help?** [Work back from when the correction must take effect](https://fpf.tools/C.43:4.5). Find when an uncorrected response could first miss the target or breach a limit. From the plant dynamics determine when the drive can still correct it. Work back through the steps that must wait for the sample, allowing for queues and concurrent work (CAD.4 §4.3). Subtracting separate upper bounds for sequential steps can give a sufficient cutoff. Before excluding a later sample, check whether the delays can occur together and whether the correction would then be too late. Try planning without the faster dynamics and bound their effect under tracking (§4.3).

When choosing an architecture, consider a single loop. Allow for communication as well as computation. Do the delays justify [separating the decisions](https://fpf.tools/C.32.LCA:4.4)? Could faster computation bring a joint decision back within time? On an inherited hierarchy, trace the interactions its guarantees must cover. An incompatibility can finish an assessment. For a redesign derive [which commands the tracker can accept](https://fpf.tools/CAD.2:4.3).

#### CAD.1:4.3 - Expose what the split removes

To construct a split, give the formerly coupled decisions separate variables. State exactly how the quantities on the two sides must agree to solve the original problem. Only then relax that relation to obtain separately solvable subproblems (§5).

For each relaxation, recover its price. Replacing equality by tracking allows an error; removing full dynamics requires a realizability condition; replacing continuous interaction by periodic exchange introduces stale information and intersample evolution. Removing future disturbance information requires a prediction or uncertainty treatment.

Use MMP.9 when reduction is involved: derive the retained evolution and identify terms depending on omitted state, past inputs or unresolved quantities. A term does not disappear because the upper model has fewer states. Decide whether it is retained through memory, bounded as mismatch, supplied by a lower closed loop, or left as an unresolved limitation.

The first candidate is complete enough to continue when every removed interaction has a proposed receiving treatment in CAD.2 or CAD.3. A treatment may fail; naming it does not establish it.

#### CAD.1:4.4 - Make the slow decision account for fast consequences

Do not optimize the slow part as if the faster part were free. Eliminate or approximate the fast response inside the slow objective when the model permits it.

For each proposed slow action, insert it into the fast dynamics. Work back from the required response to fast commands that can still achieve it, given the information and limits at each decision. Put their effects, delays and costs back into the slow comparison. If several responses remain, establish who can select one. Where the slow plan relies on a guarantee, retain only responses enforceable by a single feasible rule across the unresolved conditions. Recheck the margins during the transient and over the admitted forecast errors.

**When can the fast loop cancel every disturbance?** Start at zero. In a linear model, holding the state at zero requires $0=B_s s+B_f f+w$ at each step. Keep $s$ fixed for a block. If $B_f$ is invertible and the fast controller knows $s$ and the current disturbance $w$ in time, the only possible correction is

$$
f=-B_f^{-1}(B_s s+w).
$$

For a proposed $s$, the least fast input bound in the chosen norm is the supremum of the required magnitudes over the admitted steps and disturbances. Keep $s$ only if that bound fits. This suffices for exact cancellation when each such correction can be made immediately and independently at every step. If the fast controller cannot distinguish two cases requiring different corrections, even more actuator capacity cannot restore exact cancellation.

**Which feasible action costs least under the forecast?** Charge both input norms at each step. Among feasible slow actions minimize the cost for the $k$ forecast disturbances $\widehat w_i$ in the block.

$$
k\lVert s\rVert_s+\sum_{i=1}^{k}\lVert B_f^{-1}(B_s s+\widehat w_i)\rVert_f.
$$

**How much could the forecast change the choice?** Put $D=\sum_i\lVert B_f^{-1}(w_i-\widehat w_i)\rVert_f$. By the triangle inequality the cost for each fixed $s$ changes by at most $D$. Before the block, bound $D$ by maximizing each term over its admitted disturbances and adding the upper bounds, or use the joint forecast-error set. After the block, measured disturbances can give the realized $D$. A forecast advantage greater than $2D$ survives. The forecast minimizer costs at most $2D$ more than the best action for the realized block in the same feasible set. If twice the bound on $D$ already fits the permitted cost excess, this comparison needs no finer prediction. A larger bound alone cannot show that a new forecast would pay.

For coupled inputs, delay or saturation, check the whole sequence and what the controller can tell in time. When exact elimination fails, use a qualified response model, a bound or joint optimization. State what the approximation leaves open and test the combined result.

#### CAD.1:4.5 - Preserve the whole question through the next design move

Pass each candidate's controlled behavior, reason for separation and lost interactions to CAD.2. Specify what the receiving controller is to achieve at and between command times.

Keep candidates comparable under the same task, disturbance class and resource limits. A slower update with a smaller demanded reference change may look better only because the task was weakened. Retain a whole alternative until its decisive incompatibility or disadvantage is understood.

### CAD.1:5 - Archetypal Grounding

A constructed actuator model is $x_{k+1}=x_k+u_k$, with $|x|\leq1$ and $|u|\leq0.06$. An existing fast law follows a reference. A planning calculation takes two fast sampling periods on a dedicated resource that finishes one plan before starting the next, so it cannot produce a new result every fast tick. Planning remains useful because it chooses future reference segments; the fast law supplies inexpensive execution.

Let the planner choose a trajectory $z$ and the tracker correct deviations. First require $x=z$ at every tick. A target position alone leaves the time of arrival open. A timed trajectory fixes the requested positions. A velocity segment needs a starting position and timing to determine those positions. For a symmetric tracking error allowance, subtract the magnitude of each requested position from 1. The smallest remaining margin along the trajectory limits the common allowance. Check that the tracker can deliver it within the input limit (§4.3 and CAD.3 §§4.1–4.3).

One candidate sends a new held value every four ticks. Another sends a timed segment whose intermediate values the fast task can generate. They differ in the interaction removed by planning: the first assumes a jump can be tracked within the input limit; the second assumes a known continuous segment and a reliable clock. CAD.2 derives those consequences. Neither candidate has yet earned a safety claim.

Suppose the only task is stabilization around one fixed equilibrium and the existing fast law meets every limit. Keep the simpler controller until a slower decision offers a benefit.

**How large a fast actuator would we need?** Start at $x_0=0$ and hold zero for four ticks. Use $x_{i+1}=x_i+s+f_i+w_i$. The added input $s$ stays fixed. At each tick the fast controller learns $w_i$ before setting $f_i$. Permit any $s$ between $-0.08$ and $0.08$ and each $w_i$ between 0 and $0.10$. For a forecast of zero throughout, charge $|s|/2+|f_i|$ per tick. Choosing $s=0$ would cost nothing under the forecast but demand $|f_i|=0.10$ at the upper extreme.

With the original fast input limit $|f|\le0.06$, §4.4 requires both $|s|\le0.06$ and $|s+0.10|\le0.06$. The endpoints suffice because every intermediate correction lies between them. This leaves $-0.06\le s\le-0.04$. The forecast cost is $6|s|$, least at $-0.04$. If all four disturbances turn out to be $0.10$, the cost becomes $0.40+2s$, least at $-0.06$. Both decisions keep the state at zero.

To minimize the required fast capacity instead, take $s=-0.05$. The extreme corrections differ by $0.10$, so one must have magnitude at least $0.05$. Centering them attains it.

### CAD.1:6 - Bias-Annotation

Organizational hierarchies and biological analogies make layered pictures persuasive. They do not determine a control decomposition. The linear example favors a tractable model; nonlinear or partially observed plants can require a different split and different assurance.

### CAD.1:7 - Conformance Checklist

- The unsplit behavior, constraints, information and resource conditions are recoverable.
- Each proposed separation serves a control need. An assessment of an existing separation identifies what it preserves, what it loses, and how that affects the requested behavior.
- Removed interactions have explicit receiving treatments or remain visible gaps.
- Slow choices include material fast consequences.
- The compared candidates serve the same demand.

### CAD.1:8 - Common Anti-Patterns and How to Avoid Them

“Slow is accurate; fast is inaccurate” merges optimization quality, model fidelity and tracking error. State the quantity and comparison. “Three layers are necessary” replaces construction with a diagram; try a single loop when designing the controller. Which decisions can share the available observations and still take effect in time, including communication and computation (§4.2)? Separate them only where needed. When planning and tracking are separate, check which commands the tracker can execute with the available actuator capacity and constrain the plan accordingly.

### CAD.1:9 - Consequences

The result is a smaller set of explainable architecture candidates. The whole-problem comparison can rule out a split before tuning even when its individual controllers look promising. The cost is retaining the original problem long enough to compare whole behavior instead of judging each box independently.

### CAD.1:10 - Architectural Rationale

The method starts from coupled behavior because a decomposition is a change to that coupling. Introducing agreement before relaxing it makes the lost condition recoverable. The subsequent error and feasibility calculations must account for the condition lost in the split.

### CAD.1:11 - SoTA-Echoing

**When should the decisions be separated?** Sections :4.1–4.3 derive the split from the whole problem. The alternatives include retaining a qualified loop, adding a governor if needed, or using a single constrained controller. Separation earns its additional interface and assurance work when differences in information, prediction horizon or execution resources prevent those simpler arrangements from meeting the same demand. If a single MPC formulation can retain the relevant coupling and meet the deadline, decomposition still has to offer a gain that outweighs maintaining its interfaces.

**Adopt** [Matni, Ames and Doyle, §2.2](https://arxiv.org/html/2401.15185) on decomposing the problem and relaxing coupling. Check what the split can lose (§4.3). **Adapt** [Goel, Chen and Wierman, §§II–IV, equations (4)–(5)](https://arxiv.org/html/1704.07785v2) to charge the slow decision for the fast corrections it entails. Their two-rate performance bound does not determine a layer count or cover actuator limits. In §4.4 we test feasibility first. Our forecast comparison keeps the same feasible actions and exact cancellation on both sides. It gives no comparison with an unrestricted controller that can let the state depart from zero.

A contemporary alternative is to keep the stabilized dynamics fixed and combine online optimization of references with a governor. [Nonhoff, Al Torshan and Müller, 2026 preprint, §§II–IV](https://arxiv.org/html/2601.23160v1) construct this combination for disturbed linear systems under strong convexity of the steady-state costs, compact convex constraints and their bounded-disturbance and initialization assumptions. Their performance statement concerns regret against varying optimal steady states; it is not a solution for arbitrary trajectory or mission objectives. Retain that alternative when changing costs, rather than preview-dependent motion, create the upper decision. The governor comparison in [CAD.Reference:4.5.1](#cadreference451---keep-a-qualified-loop-and-govern-its-commands) explains when the existing loop can remain.

Reopen the split when measured computation, required preview, available observations or permitted command distortion changes. A newly feasible single-loop or governor solution can remove the reason for a larger architecture; a missed task requirement can justify developing it.

### CAD.1:12 - Relations

C.39 supplies the general construction of a way to obtain a result; CAD.1 supplies the control-specific decomposition. MMP.9 supplies model reduction. CAD.2 consumes the selected candidate and makes its exchanges operational. CAD.4 compares whole candidates, including the unsplit alternative. SYSE.5 consumes the resulting functional organization when developing the engineered system.

### CAD.1:End

## CAD.2 - Construct the Planning and Feedback Interface

> **Type:** Method pattern
> **Status:** Stable

### CAD.2:1 - Problem frame

**Use this when** a planner and a lower controller have been chosen, but their combined behavior is not determined by their separate models. A reference jump, stale state estimate, model reset or held input may be the event that makes the connection fail.

Recover the commands and exchanges the interface must support. Trace what each command means when issued, when it takes effect and how it becomes an actuator action. A general command rule can cover a whole class. An individual exchange can reveal a mismatch. If the guarantee covers successive commands or a switch of mode, establish the behavior across those transitions. The first useful result is the connected evolution of plant, planning state and interface error, including the events between updates.

If a qualified interface supplies this evolution under the current timing and command conditions, reuse it. A diagram or a matching data type is not that result.

### CAD.2:2 - Problem

Models can agree at one exchange instant while diverging between exchanges. A planning state can be initialized from the plant without representing every relevant plant state. A controller can track a smooth signal yet fail when the implemented interface replaces it by steps.

Design how the exchanged variables affect the connected system over time.

### CAD.2:3 - Forces

| Force | Consequential tension |
| --- | --- |
| Simpler planning state and hidden behavior | Projection removes quantities that can still affect control. |
| Sparse exchange and timely correction | Holding information saves work while increasing mismatch. |
| Reinitialization and continuity | A fresh estimate can improve planning while creating a command jump. |
| Convenient implementation and faithful semantics | Units, frames, clocks and interpolation can change the implemented law. |

### CAD.2:4 - Solution

#### CAD.2:4.1 - Define the exchanged behavior

Use MMP.18 to establish meanings, units, coordinate frames, observation times, validity intervals and the operation performed between messages. A target, an input, an output trajectory and a constraint are different commands. State which one the lower computation receives.

Start with the quantities the plan must deliver. For each planning coordinate, trace how changing it should affect the plant outputs in their own units and frame. For linear reconstruction, propose a plant deviation for each unit planning deviation and use those vectors as the columns of $P$. Test their output effects below and their motion in §4.2. For a planning state z and plant state x, a reconstruction $Pz$ can define an error $e=x-Pz$. A measured projection $z=\Pi x$ is a different map. Even if $\Pi P=I$, initializing $z=\Pi x$ leaves $e=(I-P\Pi)x$, which need not vanish.

If the controlled quantity is $y=Cx$ and the planner predicts $y_p=C_pz$, then

$$
y-y_p=Ce+(CP-C_p)z.
$$

For exact agreement the sum must vanish. To remove the second term for every planning state, try solving $CP=C_p$ column by column. Otherwise bound the sum, retaining any established cancellation. State reconstruction, output matching and physical identity are separate questions.

#### CAD.2:4.2 - Derive the error instead of assuming tracking

For the linear case, express both models at the fast sampling instants:

$$
x^+=Ax+Bu+w,\qquad z^+=A_pz+B_pv.
$$

Here w is an admitted bounded mismatch or disturbance, not a name for all unknown behavior. Select an interface law

$$
u=K(x-Pz)+Qz+Rv.
$$

Substitute $x=Pz+e$ before simplifying. The error equation is

$$
e^+=Fe+Hz+Gv+w,
\quad
F=A+BK,\quad H=AP+BQ-PA_p,\quad G=BR-PB_p.
$$

$K$ changes the error correction. To cancel $Hz$ for every $z$, solve $BQ=PA_p-AP$. To cancel $Gv$ for every $v$, solve $BR=PB_p$ with the same reconstruction $P$. If $P$ is still open, keep its output conditions from §4.1. A column of either right-hand side outside the range of $B$ rules out that match for this $P$. If the plan restricts the pairs $(z,v)$, check $Hz+Gv$ on those pairs. The terms can cancel there even when neither matrix vanishes. Bound any remaining mismatch or redesign the interface. A stable F does not remove forced error from H, G or w.

Use MMP.9 to construct and qualify a reduced model before relying on it here. A fitted upper model with unexamined hidden-state memory is not made adequate by a convenient matrix dimension.

#### CAD.2:4.3 - Add the clock, held values and reset events

Specify the fast interval, slow update interval, which variables evolve between slow updates, and the event order at a shared instant: observation, computation, command acceptance and actuation. Apply each update to the values then available, carrying unchanged variables forward. If the timing allows either event to run first, derive both orders. To identify the order used in a run, trace the sample and command identifiers through acceptance to the drive. Equal readings alone can leave the order open.

When $z$ and $v$ are held for $N$ fast steps, derive the dynamics for constant $z$ by setting $A_p=I, B_p=0$ in the residual equation. With F, H and G for that mode, repeated substitution gives

$$
e_N=F^Ne_0+\sum_{i=0}^{N-1}F^i(Hz+Gv+w_{N-1-i}).
$$

When the next planning state is $z_{\mathrm{new}}$, the same physical x gives

$$
e_{\mathrm{new}}=e_N+P(z-z_{\mathrm{new}}).
$$

A reset is an error input even for a stable tracker. For a planning state propagated every fast step, use :4.2 instead of the held model.

**How far may the planner move the target?** At reset the target moves and the plant stays put. In one coordinate let `e` be the signed tracking error just before the jump (state minus target), `d` the target shift and `E` the allowed error magnitude just after. To keep `|e − d| ≤ E`, choose a shift between `e − E` and `e + E`. If the planner only knows that `e` lies in `[l,u]` with both ends possible, the largest error sets the lower limit and the smallest sets the upper. This leaves `[u − E, l + E]`. [Reverse the design](https://fpf.tools/C.32.LCA:4.4) for a planner free to choose any shift in `[a,b]`. The tracker must first bring the error into `[b − E, a + E]`. Reversed bounds leave no common choice.

**How old can the tracker’s report be at the jump?** Let `[l,u]` now bound the error at the instant the report describes. Count the age `t` up to application of the new target. Suppose the proposed shift does not affect the timing or the motion before the jump. Over this interval let the error change by a known amount `c` plus a remainder bounded in magnitude by `rt`, with `r ≥ 0`. Use [the input actually applied](https://fpf.tools/CAD.5:4.4) where known. Include uncertain execution in the bound.

The error just before the jump lies in `[l + c − rt, u + c + rt]`. The shifts covering that interval therefore satisfy `u + c + rt − E ≤ d ≤ l + c − rt + E`.

A known change `c` moves both limits equally. Check the required shift against both. To keep **every** shift in `[a,b]` available, require the lower limit to be at most `a` and the upper at least `b`. Thus `rt` may not exceed the smaller of `a + E − u − c` and `l + c + E − b`. Use the change `c` for the age being tested. For **some** real shift to cover the interval, the lower limit must not exceed the upper. This gives `(u − l) + 2rt ≤ 2E`. If `u − l > 2E`, even a fresh report gives too wide a bound. Otherwise this test allows an age up to `(2E − (u − l))/(2r)` for positive `r` and imposes no age limit for zero `r`.

For a shift command, intersect the intervals for the update phases still possible at the decision. Taking only the longest delay can miss a different `c`. An empty intersection may reflect loose bounds. Two possible errors more than `2E` apart at the jump, indistinguishable to the planner, rule out every common shift. No interval of radius `E` can contain both.

**Could we change the command instead of waiting for confirmation?** When planning changes hands, the successor may be unsure which target the regulator is following. Suppose the receiver applies the command exactly once. For each history the successor cannot yet rule out, take the plant coordinate `x` and the active target `s` **together**, just before application.

* Sending a shift `d` gives the target `s + d`. The shift must lie within `E` of `x − s`.
* Sending an absolute target `q` leaves error `x − q`. The value sent must lie within `E` of `x`.

Intersect the intervals for the **value to send**. When the bounds on `x − s` or on `x` are at most `2E` apart, their midpoint meets the corresponding error limit. The plant could have followed several targets closely, leaving little spread in `x − s` even when `x` varies widely. Conversely, uncertainty about the target alone can rule out a common shift while leaving an absolute command available.

Check which values the interface admits and which meet the plan in every history. One shift can produce different targets. If the format changes the delay, or if we wait for an acknowledgement, derive the possibilities again. This test covers the jump alone. [Check the motion up to it and the continuation afterwards](https://fpf.tools/CAD.3:4.4).

Model a known delay through the state and commands available to the controller. Replacing $x_k$ by $x_{k-\tau}$ changes the law for a delay of $\tau$ steps. Augmenting the state with the necessary history lets us derive the resulting dynamics. If an estimator supplies x, include estimation error and its qualification. A full-state result cannot simply be relabeled output feedback.

A variable delay or missed update needs an explicit admissible timing set and an error model covering it. A bound for one fixed period does not establish a bound for arbitrary switching among periods.

#### CAD.2:4.4 - Return an interface that can be tested and changed

Give CAD.3 the combined evolution, initial-error condition, admissible command class, mismatch class and exact moments at which each required constraint must hold. Use any form that conveys these design values and preserves the meaning and time convention of every exchanged quantity.

A failed error bound has several possible repairs: change the reconstruction, retain an omitted mode, alter feedforward, reduce command jumps, supply an interpolated segment, shorten latency or choose another split. The error equation identifies which change addresses the failure. Do not reflexively raise every update rate.

For a design, determine the effect of boundary events admitted by the interface contract, such as a simultaneous update, delay, reset or missing command. For a claim about an implementation, establish how it handles the events relevant to the duty. Exercise an event when its effect is unresolved and the test can distinguish the alternatives, or when the test itself is required. To design the test, propagate the competing event orders or command rules from the same allowed initial conditions. Try a permitted command change. For a test that must tell the rules apart, collect what could be observed under each, allowing for measurement error and all starts and disturbances still possible on what the tester knows. Do the two sets overlap? A difference for each fixed start can disappear when the start is unknown. A shared observation leaves the rules open on that outcome. If outputs coincide, try observing the internal update or its time. Such a test can expose a discrepancy with the interface model.

### CAD.2:5 - Archetypal Grounding

#### CAD.2:5.1 - A held reference

A planner updates the actuator’s reference less often than its feedback loop runs. Use the jump between two held references to derive how much tracking error the interface must allow.

For the constructed plant $x_{k+1}=x_k+u_k$, choose

$$
u_k=(1-a)(r_k-x_k),\qquad a=\tfrac12.
$$

With a held reference r, $e_{k+1}=ae_k$. Let the reference change by $\Delta r_j$ between the end of block $j$ and the start of block $j+1$, after $N$ steps. The error immediately after that change obeys

$$
e_{j+1,0}=a^Ne_{j,0}-\Delta r_j.
$$

At reset the possible errors before the jump and the allowed shifts have centres zero and radii $a^N E$ and $\delta$ respectively. The [compatible range in :4.3](https://fpf.tools/CAD.2:4.3) gives invariance for every initial block error in $[-E,E]$ and every $|\Delta r_j|\leq\delta$ exactly when

$$
a^N E+\delta\leq E,\qquad\text{equivalently}\qquad E\geq E_{\min}=\frac{\delta}{1-a^N}.
$$

Here $a=1/2$. The fast steps between jumps contract the error, so this check covers them too, provided $|e_{0,0}|\leq E$. With $N=4$ and $\delta=0.1$, the least radius meeting the inequality is $8/75$. A tolerance of $0.12$ also passes with an initial error within that tolerance.

#### CAD.2:5.2 - A continuous reference segment

Now let the fast computation generate r from a timed segment and let $d_k=r_{k+1}-r_k$, with $|d_k|\leq v_{\max}$. The same plant and gain give

$$
e_{k+1}=ae_k-d_k,\qquad
E=\frac{v_{\max}}{1-a}.
$$

The planner can still update every four ticks. What changed is the command trajectory between updates. At $v_{\max}=0.05$, $E=0.1$. Include any handover jump in the actual increment $d_k$. A planned increment of 0.02 and an additional jump of 0.01 give 0.03 at that tick. The same sampled bound holds while every actual increment stays within 0.05 and the initial error is within $E$. A command contract requiring continuous joins also requires checking continuity at handover.

If a new segment is unavailable, holding the current reference gives $d=0$, which remains within this command class. This is an error-bound argument for that fallback, not evidence that holding position satisfies every mission requirement.

### CAD.2:6 - Bias-Annotation

A common output makes unlike models appear interchangeable. Check the mapping and missing dynamics. The linear branch makes exact substitution easy; nonlinear models need the same semantic work but may require set propagation or different Lyapunov constructions.

### CAD.2:7 - Conformance Checklist

- The command's meaning, applicability time and between-update behavior are explicit.
- Projection, reconstruction and controlled-output comparison are distinguished.
- The error dynamics include the mismatches, updates, resets and transitions admitted during the duty covered by the claim.
- The stated initial set and timing class match the implementation being considered.
- Estimation or delay is represented wherever the law uses it.
- For a guaranteed reference change, the command works across the histories indistinguishable to the planner. The bound covers the age of the report at application and uncertainty about which commands have taken effect.

### CAD.2:8 - Common Anti-Patterns and How to Avoid Them

Matching array dimensions does not match quantities; recover their meanings and maps. Resetting the upper model does not reset the plant; derive the new error. Using a continuous reference in analysis and a held target in code changes the architecture; analyze the implemented exchange. Independent stability of two components does not establish stability of their connection.

### CAD.2:9 - Consequences

The interface becomes a design object whose consequences can be calculated and tested. A small change to interpolation or initialization may replace an expensive change to controller bandwidth. The cost is modeling events and time conventions that a block diagram suppresses.

### CAD.2:10 - Architectural Rationale

The reconstructed state provides a mathematical reference for comparing the planning model with plant behavior. Substitution exposes both the desired correspondence and the residual terms. Making update events part of the same evolution allows feasibility to be established for the connected system.

### CAD.2:11 - SoTA-Echoing

**Which relation between planning and realization is sufficient to use?** For the stated linear branch, define the state reconstruction and tracking interface, then derive the residual and event equations. The tracking law follows the form used by [Stamouli, Tsiamis, Morari and Pappas, §3.2, Theorem 1](https://arxiv.org/html/2504.10461): feedback on the reconstructed-state error with nominal and input feedforward terms. A matching-model alternative is a discrete-time simulation-function construction; its usable output-distance guarantee needs a verified invariant sublevel set, not only decrease outside it. Section :4.2 adapts the law by retaining nonzero nominal mismatch H and bounded w; :4.1 also retains the output-matching residual. These substitutions do not inherit the source theorem: CAD.3 derives the bound for the resulting equation.

This choice makes a failed exact match actionable, at the cost of bounding more forcing and possibly shrinking the usable command domain. If the existing closed-loop model supports a governor, use that whole model as explained in [CAD.Reference:4.5.1](#cadreference451---keep-a-qualified-loop-and-govern-its-commands); adding a reduced planning model and P is unnecessary unless it supplies a useful decision or computational gain. The held-value and continuous-segment cases in :5 are constructed applications of the residual equation, not interchangeable implementations of one reference.

For partial observations, [Castroviejo-Fernandez and colleagues, §§3–6](https://arxiv.org/html/2401.02054v1) describe an alternative based on state and disturbance estimation with time-dependent error bounds for reference governing. Adopt their requirement to carry observer error into constraint predictions when choosing that branch; its extra observer and set computations replace the full-state premise, not merely the notation x. Section :4.3 therefore returns an estimator-based implementation to the connected-dynamics derivation. Reopen the interface when its measured quantities, reconstruction, hold, interpolation, reset or delay changes; compare bounds and computation for the same exchange behavior and timing before choosing between these constructions.

### CAD.2:12 - Relations

CAD.1 supplies the decomposition and lost interactions. MMP.9 supplies a qualified reduction; MMP.18 supplies exchange and scale compatibility. CAD.3 consumes the derived error and timing modes. CAD.4 returns implementation changes that require this derivation to be reopened. C.30.LCA can then test whether a control-structure view exposes the relations that the construction uses.

CAD.5:4.7 supplies the estimate-based version of the interface when exact state is unavailable. It derives the additional forcing from estimation error; the observation model and timing must describe the same implemented loop.

### CAD.2:End

## CAD.3 - Construct a Jointly Admissible Command Domain

> **Type:** Method pattern
> **Status:** Stable

### CAD.3:1 - Problem frame

**Use this when** a connected controller must respect state, output or actuator limits while following commands from another computation. The upper plan may be feasible in its own model while leaving too little authority for correction below.

Start with the connected dynamics and the limit or limits the proposed command domain must respect. For each consequential limit, derive how deviation consumes its margin. Establish that the admitted commands and corrections meet the required limits together. One inequality can certify all the required limits when its satisfaction entails them. A command fails the required guarantee if it violates a necessary condition or an admissible realization violates a limit. A loose sufficient bound can leave a feasible command undecided. For continuing operation, construct a command domain with an invariant error bound and an admissible continuation. For a finite duty, bound the errors through the last required instant and establish the terminal or handover conditions in :4.4. A demonstrated incompatibility returns the design for revision.

A simulation establishes the behaviour of its modeled run. To extend that conclusion, show why the simulated cases or a bound cover the commands and disturbances admitted throughout the duty.

### CAD.3:2 - Problem

The layers can make mutually inconsistent promises. The tracker guarantees a small error only for modest commands, while the planner assumes that error before restricting its commands. Tightening an upper constraint by an arbitrary tolerance conceals that circular dependence. A feasible first command can also lead to a state from which no later command is feasible.

Establish simultaneous compatibility and the continuation required up to the task's stated endpoint.

### CAD.3:3 - Forces

| Force | Consequential tension |
| --- | --- |
| Planning freedom and correction authority | Aggressive nominal commands consume input needed for error rejection. |
| Tight bounds and defensible bounds | A smaller assumed error enlarges the command domain but can invalidate its own premise. |
| One feasible step and continued operation | Current feasibility does not ensure a viable successor. |
| Sampled evidence and continuous constraints | A bound at update instants can miss a violation between them. |

### CAD.3:4 - Solution

#### CAD.3:4.1 - Construct an invariant error set

For the linear interface of CAD.2, write

$$
e^+=Fe+Hz+Gv+w.
$$

To propose a command set S, trace the motions requested by the task through the planning update in CAD.2. Collect the nominal states and commands they require as pairs $(z,v)$ in S. Include any choices the planner may make on its own. Bound the remaining mismatch or disturbance from the plant, actuator and timing assumptions by a bounded set W. Use the initialization and reset rules to obtain the errors that E must contain at startup. A sufficient one-step condition is

$$
FE\ \oplus\ \lbrace Hz+Gv:(z,v)\in S\rbrace\ \oplus\ W\ \subseteq E.
$$

Here $\oplus$ is addition of sets. Once the displayed inclusion is established, substitution and induction keep the error in E for every permitted command sequence. Preserve correlations between z and v when they materially reduce conservatism; replacing S by a Cartesian product can enlarge the forcing unnecessarily.

One usable construction takes a positive-definite M and the norm $\lVert e\rVert_M=\sqrt{e^\mathsf{T}Me}$. Verify

$$
q=\lVert M^{1/2}FM^{-1/2}\rVert_2<1,\qquad
d\geq\sup_{(z,v)\in S,\ w\in W}\lVert Hz+Gv+w\rVert_M.
$$

The triangle inequality gives $\lVert e^+\rVert_M\leq q\lVert e\rVert_M+d$. Therefore

$$
E=\lbrace e:\lVert e\rVert_M\leq\varepsilon\rbrace,\qquad
\varepsilon\geq\max\lbrace\lVert e_0\rVert_M,d/(1-q)\rbrace
$$

is invariant. For a range of initial errors use the supremum of their norms. For a stable fixed F, a positive-definite solution of a discrete Lyapunov equation is a candidate M; verify the displayed norm inequality for the values used. Failure of this sufficient construction does not prove that no controller or invariant set exists.

For multiple timing modes, one sufficient condition for arbitrary admissible switching is a common set E containing the initial error and preserved by every admitted mode and reset map. This includes resets caused by a changed reference or error coordinate. Each step then starts in the same E, so induction covers any admitted sequence.

Separate invariant sets for the frozen modes are not sufficient by themselves. With mode-dependent or within-period phase sets $E_i$, prove that every allowed transition from mode or phase i to j, including its reset, sends the admitted part of $E_i$ into $E_j$ for all admitted commands and disturbances. Include initialization and the evolution within each phase. A boundary-map proof can use this construction, but a bound only at period boundaries leaves the intermediate phases uncovered.

#### CAD.3:4.2 - Translate error into planner and actuator constraints

The inclusions below use $x=Pz+e$ and applied input $u=Qz+Rv+Ke$. If the law gives a request instead, allow for execution error in the error dynamics and in every affected input limit (CAD.5 §4.6). For the stated applied input require

$$
Pz+E\subseteq X,\qquad Qz+Rv+KE\subseteq U.
$$

These constraints reserve physical room and actuator authority for correction. For an output constraint use the actual output map, including the mismatch term in CAD.2:4.1.

To find the correction needed in a row with error term $he$, put $p=M^{1/2}e$. Then $\lVert p\rVert_2\le\varepsilon$ and $he=hM^{-1/2}p$. Its largest value over that ball is $\varepsilon\lVert hM^{-1/2}\rVert_2$. Cauchy–Schwarz gives the bound. For a nonzero row and positive radius, take $p$ of length $\varepsilon$ along $(hM^{-1/2})^\mathsf{T}$. A zero row needs no allowance. This worst value is exact for the ball, which may include unreachable errors. For example, if $X=\lbrace x:Lx\leq b\rbrace$ and E is the ellipsoid above, each row must satisfy

$$
L_iPz+\varepsilon\sqrt{L_iM^{-1}L_i^\mathsf{T}}\leq b_i.
$$

If $U=\lbrace u:Du\leq f\rbrace$, the input row becomes

$$
D_i(Qz+Rv)+
\varepsilon\sqrt{D_iKM^{-1}K^\mathsf{T}D_i^\mathsf{T}}\leq f_i.
$$

Thus the amount of tightening comes from the connected dynamics and geometry. It is not a universal safety percentage.

Enforce these conditions at every instant covered by the claim. If z evolves between slow updates, an upper constraint checked only at those updates does not bound $Qz$ at every fast instant. Propagate the nominal trajectory or bound its intermediate states. Continuous-time constraints require a continuous evolution argument, not denser-looking sampled plots.

#### CAD.3:4.3 - Close the dependence between commands and error

The proposed command domain determines d, while the resulting E restricts the command domain. Solve for a compatible pair. Start with a desired command envelope, construct a valid E, then test the state and input inclusions. If these sufficient tests fail, try a tighter joint bound or revise the envelope, interface, gains, model or timing. Check which of the originally required operations remain achievable. Obtain a decision from the mission holder if the proposed revision changes what the system must deliver.

For a finite list of nested nonempty bounded sets $S$ of permitted pairs $(z,v)$, suppose you can evaluate the finite suprema in §4.1 and check the rows in §4.2 throughout each set. Keep the model, gain, initial set, disturbance set and norm in §4.1 fixed, with $q<1$. Start with the smallest set. For each set take the least radius given by that formula, using the supremum for $d$. Try the row tests in §4.2. Enlarging the set cannot reduce this radius or remove a command that failed a row, so stop at the first failure of these tests. Check the duty and continuation separately on the candidates you kept. A later candidate might still work under a sharper argument. A more direct formulation searches for S and E satisfying the error inclusion and the physical constraints together. For finite-dimensional parameterizations this can be an optimization or feasibility problem. No generic solver or convergence guarantee follows from writing that problem.

Do not treat repeated tightening as automatic convergence. A mapping that sends candidate planning sets to newly permitted sets can reverse inclusion: larger commands produce larger errors and smaller permitted commands. Alternating bounds may remain separated. Establish a nonempty self-consistent pair and its inclusions; do not use a numerically stationary iteration as the proof.

When a bound is conservative, try retaining command correlation, phase-dependent sets or a better model while keeping the hard constraints in force. For a fixed qualified loop, compare a joint state-command admissible set with the separate command and error envelopes used here. [CAD.Reference:4.5.1](#cadreference451---keep-a-qualified-loop-and-govern-its-commands) gives the governor entry, and :11 identifies a construction using time-dependent estimation bounds. Establish its successor conditions for the actual command rule before replacing this sufficient construction. If an actuator cannot deliver the proposed input and the choice of command is open, look for another admissible way to produce the effect. Allow later commands to depend on the information available when each is chosen (§4.4). If you establish that no permitted policy can do it, or the impossible input itself is prescribed, take the incompatibility to those who can change the plant, the architecture or the terms of operation (CAD.Reference §4.3).

#### CAD.3:4.4 - Construct a continuation, not only one permitted command

For a finite duty, show that a permitted policy reaches the agreed terminal condition by its deadline and satisfies the constraints required along the way. If the policy is still to be designed, work back from the terminal condition. At each earlier choice seek a command that respects the current limits and leaves a feasible continuation after every allowed outcome. Group histories by the information available then and require one such command for each whole group (§4.4 below and CAD.5 §4.6). Start the forward check with the admitted initial errors and bound the errors reachable at each successive instant under that policy. Check the applicable command and physical limits using the corresponding bound at each instant. The final bound may be sufficient even when it cannot be preserved for another step. Include a safe handover or shutdown if the duty requires one. Work may finish at a terminal state with no successor in the previous operating mode. For continuing operation, each decision must leave an admissible continuation. For the nominal update $z^+=A_pz+B_pv$, seek a set Z such that every admitted z has at least one permitted v with $z^+\in Z$.

Start with a set $Z_0$ of nominal states. To retain all feasible continuations, start for instance with all states appearing in $S$. Repeatedly remove states without such a successor:

$$
Z_{n+1}=
\lbrace z\in Z_n:\exists v,\ (z,v)\in S,\ A_pz+B_pv\in Z_n\rbrace.
$$

At an exact fixed point $Z$, check initialization in $Z$. At each step restrict the planner to commands $v$ satisfying both $(z,v)\in S$ and $A_pz+B_pv\in Z$. Choosing among them preserves a next choice by induction. A finite iteration gives an outer candidate. Check the successor condition before relying on it. Gridding requires an error bound.

**Which differences must reach the planner?** Let $\mathcal C(z)$ contain exactly the commands that pass both tests at $z$. Suppose the planner must choose using only a report. For each possible report take the intersection of $\mathcal C(z)$ over all states in $Z$ that could give it. Any command in that intersection keeps the next nominal state in $Z$. A command outside it loses this justification in at least one possible state. A conservative domain can exclude commands that a sharper argument would admit.

* For **one command**, a nonempty intersection suffices at this decision. Which commands leave a common choice after **each** possible next report? Repeat for as long as required. For indefinite operation exhibit a family of information sets covering initialization. In each, give a common command that returns to the family after every possible report. If a device instead leaves several commands available, [check the choices actually left open](https://fpf.tools/C.32.LCA:4.6).
* For **every command in the original set** to remain available without admitting others, states sharing the report must have identical sets. Otherwise a command in just one set would have to be both offered and withheld. Reporting which set applies suffices at this decision. Can the source obtain and deliver that distinction in time?
* **What if we have to update that report ourselves?** Suppose the nominal states and commands are finite, any of those states can be the known starting state and the only new information is the command applied to the nominal model. Start by grouping states with the same command set. If one command from a group leads to different groups, [split the original group by destination and repeat](https://fpf.tools/MATH.2:4.3.1). Members separated by a split need different answers after that command or a further common sequence. Keep the final group as the report. It gives both the present command set and the next group for each offered command.

  **Can we retire the old source of state information?** Suppose the successor will have just the handover report and then the applied commands. For each report, find all the possible nominal states at handover. To keep exactly the available commands after every permitted sequence, those states must lie in a single final group of the calculation above. Then the successor can start there and update the group after each command. Check that it can do both in time. If the states lie in different groups, follow the reason for their split. Either they require different offers already or a sequence possible in both leads to different offers. The report followed by the very same commands cannot tell the successor which offer to make. Obtain the missing distinction while the source is still available or provide another way to observe it. A promise of one admissible continuation needs only the earlier common-command test, with its check of future choices.

With observations arriving during operation, use [CAD.5 §4.4](https://fpf.tools/CAD.5:4.4) to recover what the planner can tell after each update. Before ruling out a design from initialization, [check whether earlier choices could prevent the conflict](https://fpf.tools/CAD.5:4.6).

An alternative is to exhibit a smaller terminal set T and an explicit admissible terminal law. A finite plan ending in T then has a feasible continuation by appending that law. For receding-horizon use, the standard shift argument also needs the actual next nominal state, retained feasible tail, modeled uncertainty and implementation to match the argument. A measurement-based reset must preserve the initialization and feasibility conditions or use an independently qualified recovery.

If a new optimization fails or misses its deadline, continuing a previously feasible tail can be legitimate only while its assumptions hold. “Use the previous plan” is not a universal fallback.

#### CAD.3:4.5 - Use a continuous-time branch only with its stronger premises

Let D be the domain of the connected continuous state on which the model and the bounds below apply, including the reference and any controller state on which the argument depends. Start the trajectory in D and suppose a differentiable function V satisfies, throughout D under the admitted input law,

$$
V\geq c_e\lVert x-Pz\rVert^2,\qquad
\dot V\leq-\alpha V+\beta\lVert w\rVert^2,
$$

with positive $c_e,\alpha$, nonnegative $\beta$, and $\lVert w(t)\rVert\leq\bar w$. Let $\tau_D$ be the first exit time from D, with $\tau_D=\infty$ if there is no exit. For every $0\leq t<\tau_D$ on which the solution exists, integration gives

$$
V(t)\leq e^{-\alpha t}V(0)
+\frac{\beta\bar w^2}{\alpha}(1-e^{-\alpha t}).
$$

Consequently $\lVert x-Pz\rVert\leq\varepsilon$ on that interval, where
$\varepsilon^2=\max\lbrace V(0),\beta\bar w^2/\alpha\rbrace/c_e$.
If h is Lipschitz with constant $L_h$ on a state domain containing both x(t) and Pz(t), requiring
$h(Pz(t))\geq L_h\varepsilon$ implies $h(x(t))\geq0$ on the same interval.

To claim the conclusion for all future time, separately establish continued existence and containment of the connected trajectory in D under the allowed reference evolution and disturbances, for example through a forward-invariant subset of D containing the admitted initial states. A tracking-error bound alone does not prevent the reference and plant from leaving the region where the derivative or Lipschitz bound is valid.

This is a sufficient construction for the stated connected dynamics and admissible input law. For example, if $e=x-Pz$ obeys $\dot e=Fe+Gw$ with stable (Hurwitz) $F$, solve $F^\mathsf{T}M+MF=-I$ for positive definite $M$ and try $V=e^\mathsf{T}Me$. Use $2e^\mathsf{T}MGw\leq\lVert e\rVert^2/2+2\lVert MGw\rVert^2$ and the extreme eigenvalues of $M$ to obtain the constants. For any proposed $V$, check the derivative, domain, actuator feasibility and treatment of the moving reference. Sampling, estimation, saturation and delay must either occur in that dynamics or be covered by its perturbation bound.

#### CAD.3:4.6 - Separate recognition, mathematical assurance and physical reliance

An engineer can recognize a promising design from a shrinking error trace or a plausible margin. The invariance and continuation arguments establish conditional properties of a mathematical model. For the installation, bound each constrained quantity using measurements with their errors and timing, justified physical limits or both. Compare actual resets, execution delays and excursions with those admitted in the proof. A physical test can expose a mismatch. Extending the guarantee to untested runs also needs grounds for the model, parameter and disturbance limits and execution bounds over that duty.

A decrease condition that applies only outside a threshold does not, in discrete time, prevent a jump from inside to outside. Verify an invariant-set inclusion or use a one-step bound valid on the entire proposed set. Likewise, a small average error is not a worst-case constraint bound.

### CAD.3:5 - Archetypal Grounding

For the held-reference case of CAD.2, $a=1/2,N=4,\delta=0.1$ give $E=8/75$. Since $|u|=(1-a)|e|$, a sufficient input bound is $4/75\approx0.05333<0.06$. Requiring $|r|\leq1-E=67/75$ also suffices for $|x|\leq1$. This position tightening is conservative: the scalar convex update can support less restrictive position arguments. It is not claimed to be the maximal command domain.

Now allow the reference to jump by up to 0.2 in either direction at the start of each four-tick block. Hold it constant for the rest of the block. This permits an average change of 0.05 per fast tick within each block. Then $\delta=0.2$, $E=16/75$, and the sufficient input bound is $8/75\approx0.10667$. An initial jump from $x=r=0$ to $r=0.2$ commands $u=0.1$, which violates the limit. Saturating u changes the error dynamics and requires a new analysis.

For continuous joined segments with $|d_k|\leq0.05$, $E=0.1$ and $|u|\leq0.05$. Choose $|r_k|\leq0.9$ and initialize $|x_0-r_0|\leq0.1$. Then the stated state and input limits hold at every fast sample. Generate the next reference by clipping $r_k+d_k$ to the interval $[-0.9,0.9]$, with $|d_k|\leq0.05$. The choice $d=0$ is always available, so the reference domain has an explicit continuation. This proves model feasibility even at a boundary; it does not promise arrival at every requested target or continuous physical safety between samples.

### CAD.3:6 - Bias-Annotation

Robust envelopes can be unnecessarily restrictive, especially when correlations are discarded. Conversely, nominal examples can make the operating domain look larger than the evidence warrants. Keep sufficiency, necessity, conservatism and empirical observation distinct.

### CAD.3:7 - Conformance Checklist

- The bound covers the actual initial condition, command class, mismatch and timing modes.
- Switching uses a common invariant set or proved transitions between the admitted mode or phase sets.
- A continuous-time claim ends at the first exit from its proof domain unless continued existence and containment in that domain are established.
- Every claimed constraint is tied to the instants or continuous intervals covered by the bound.
- Nominal commands leave justified correction authority.
- The command/error dependence closes without a circular assumption.
- The permitted choices and information available at each update support the required continuation or an explicit limit on the duration of the claim.
- Physical reliance is no broader than the model and implementation evidence.

### CAD.3:8 - Common Anti-Patterns and How to Avoid Them

A tolerance selected first and justified afterward can consume imaginary authority; derive it with the command domain. A nonempty feasible set can contain dead ends; test successors. A sampled safe plan is not a continuous safety argument. A stable controller plus actuator saturation is a different closed loop from the unsaturated proof.

### CAD.3:9 - Consequences

The designer obtains commands that the whole architecture can support under stated conditions, or a precise reason to revise it. Some planning freedom is exchanged for dependable correction. The result may be conservative and computationally expensive; those costs belong in CAD.4.

### CAD.3:10 - Architectural Rationale

The lower guarantee and upper assumption concern the same connected behavior. Error propagation and constraint propagation therefore form one coupled construction. Adding continuation prevents a one-step solution from being mistaken for an operating strategy.

### CAD.3:11 - SoTA-Echoing

**How can a command domain support continued constrained operation?** Sections :4.1–4.4 combine robust error containment, constraint tightening and a separate continuation argument. This construction adapts [Stamouli and colleagues' constraint-propagation construction, §§4–5](https://arxiv.org/html/2504.10461). Their Proposition 1 establishes output and input limits at the slow samples. To extend the input guarantee to every fast sample in (16), they set $Q=0$, eliminating the feedforward term $Q\bar{x}_\ell$ in (11). The state of the planning model still enters the tracking error. Here each claimed time interval is explicit, and direct set inclusion establishes invariance without extending a decrease-only condition into a global bound. The price is a sufficient domain that may exclude useful commands.

An alternative for a fixed qualified loop is a governor's joint state-command admissible set ([CAD.Reference:4.5.1](#cadreference451---keep-a-qualified-loop-and-govern-its-commands)). It can retain relations discarded by one common error envelope. [Castroviejo-Fernandez and colleagues, §§4–6, especially Proposition 2](https://arxiv.org/html/2401.02054v1) further use observer-error bounds and a sequence of admissible sets with a proved successor relation. Adapt that idea when a worst-case constant disturbance envelope is unnecessarily restrictive; the extra assumptions on estimation and disturbance variation, and the set computation, must be worth the enlarged domain. This motivates the return in :4.3 rather than weakening a hard constraint.

A predictive safety filter is another alternative when the requested object is a plant input and a finite backup trajectory can be computed. [Milios, Wabersich, Berkel and Schwenkel, §§II–IV](https://arxiv.org/html/2404.05496v2) distinguish recursive constraint satisfaction from additional stability guarantees and supply separate stabilizing conditions. Adopt that distinction in :4.4 and CAD.4:4.2. Such a filter needs its model, terminal ingredients and online computation; inserting it after the tracker changes the law analyzed in CAD.2.

For continuous dynamics, the [Matni–Ames–Doyle treatment, §4.5](https://arxiv.org/html/2401.15185) supplies a distinct safety-transfer line. Section :4.5 adapts the connection through an explicit error margin, conditional on remaining in the derivative and Lipschitz domains; it does not assume that every nonlinear controller supplies those premises. Reopen the selected containment construction when conservatism prevents the task, the admitted switching or disturbance changes, or the intended claim changes from constraint satisfaction to convergence or completion.

### CAD.3:12 - Relations

CAD.2 supplies the connected dynamics for the chosen interface and timing. CAD.1 is the return when no useful command domain exists for the selected split. CAD.4 uses the size and cost of the feasible domain in whole-candidate comparison. MMP.18 supplies general compatibility reasoning; this pattern supplies the control-specific invariance, margin and continuation construction.

For feedback on an estimated state, CAD.5:4.7 supplies the extra forcing and input allowance. Use its run-wide error bound, including startup and allowed delivery modes, before qualifying the resulting command domain.

### CAD.3:End

## CAD.4 - Co-design and Realize the Whole Control Architecture

> **Type:** Method pattern
> **Status:** Stable

### CAD.4:1 - Problem frame

**Use this when** you need to establish whether a controller can meet the required duty with the available sensors, actuators and computing resources. You may be designing a new loop, comparing architectures or revisiting a design after a change of model, hardware, rate or operating demand.

To qualify a proposed arrangement, establish how its information, commands, dynamics and implementation fit together. To decide whether any design in a family can work, identify the choices allowed to vary and the conditions each design must cover. One qualified design settles existence. Ruling out the family requires grounds excluding every allowed choice. An unsuccessful search leaves unexamined possibilities open unless a common incompatibility covers them. To choose among alternatives, compare feasible whole arrangements under the same demand and resource limits.

For a local parameter adjustment within a qualified architecture, use the relevant controller-design method directly. Retain the whole design result where its grounds still cover the changed behavior, interfaces, resources and constraints. Reopen the conclusions that depend on a changed premise.

### CAD.4:2 - Problem

A detailed planning model may improve prediction but miss its deadline. A faster tracker can use more computation or amplify measurement noise. A longer planning interval can save resources while increasing command mismatch. A design assembled from individually preferred choices may have no feasible joint setting.

Which configurations let the control, model and resource assumptions hold together, and what would it take to realize one?

### CAD.4:3 - Forces

| Force | Consequential tension |
| --- | --- |
| Fidelity, horizon and execution time | More planning information can arrive too late to be useful. |
| Strong correction and implementation limits | A gain that shrinks error can increase input, noise sensitivity or computation. |
| Feasibility and performance | Staying within limits does not establish progress, optimality or adequate tracking. |
| Design model and running system | A proven nominal schedule may differ from actual latency, sharing and failure behavior. |

### CAD.4:4 - Solution

#### CAD.4:4.1 - Form complete candidates

Start from the motion or other behavior due at the plant. Which limits apply at planning instants, at every feedback step or throughout the motion? Fix the initial conditions to cover, the allowed disturbances, the time available and the resources the designer can use. Keep an adequate single controller in the comparison. [CAD.1 §4.1](#cad141---formulate-the-unsplit-question) gives the common task even when the proposed designs divide it differently.

**What can the designer change?** Work back from a limit that matters. Follow the required action back through the actuator, computations and observations (§4.3). Vary a proposed restriction, recompute the margin and check for other restrictions that bind at the same time. Consider changes to that part of the loop and to the demand it places on the others. For a late correction, compare getting the measurement sooner, doing less work after it arrives and reserving an earlier slot on the processor. Use [CAD.5](#cad5---choose-observations-and-internal-state-for-control) when the choice changes what the controller can know.

For each arrangement, distinguish the architecture choices that define the calculation from the parameters free to vary within it. Model order, prediction horizon, update periods, command representation and processor allocation can determine which gains, model coefficients and solver tolerances are useful. Keep the choices coupled. A smaller model may fit the available time but leave more mismatch for feedback to absorb. Use C.39 to connect operations, [C.32.LCA](https://fpf.tools/C.32.LCA) for the control alternatives and SYSE.6 for their place in the system design.

Specify the model and operating domain, controller law, implementation resources, commands and their timing, and reset rules. If control decisions are divided, specify which ones each part makes and what the parts exchange. Derive the admissible commands and how the controller can continue from each required start. For a family, identify what must be chosen once and what can depend on observations during operation. If one design must cover a range of conditions, keep its fixed choices common to that range. Its decisions may differ only when the information available in time permits the distinction.

For an assessment, follow each required behavior to the decisions and physical effects on which it depends. Determine which conditions must hold together, including how loads or delays can coincide and what the controller knows before acting. Choose the detail of each model by whether the distinctions it removes could change that conclusion. A plant-wide bound can answer a question about one output. A component certificate can answer a question about the whole loop when the interface and the other parts preserve its premises and entail the required behavior.

**What changes in the loop and what changes in its model?** Giving a control layer its own observations, timing or authority can change the actions it can take. Adding a state to an analyst’s model can distinguish two responses to the same disturbance while leaving the controller untouched. Establish which changes the proposal makes and how each affects the required result or the evidence for it.

**What does an existing bound still cover?** For a single loop, start with the plant and its feedback law. For a split design, use CAD.1–CAD.3 to establish the decomposition, connected dynamics and admissible commands. After a change, check which laws, command histories, disturbances and initial states the error proof covers. Reuse it within that range and re-establish any premise outside it. Apply the new law to the corresponding states and errors. Can the actuator deliver the requested input throughout? An excess at a reachable state defeats the full-delivery assumption. An excess only in an outer bound calls for a closer reachability check.

If the actuator clips the requested input, derive the behavior under the applied input. If the task allows a narrower set of starts, substitute the feedback law into the input limits. Find the tracking errors for which the actuator can supply the requested input under the allowed commands and estimation errors. Check that the tracking error starts and stays in that range. [Section :5.1](#cad451---compare-rates-at-the-same-requested-progression) shows how the same error proof can survive a change of gain while the input test fails.

#### CAD.4:4.2 - Evaluate feasibility before ranking attractive scores

For each candidate, establish the connected error behavior, physical constraints and continuation under its own admitted conditions. Include initialization, transitions, planned modes and fallback behavior. Keep a candidate open if a missing premise could change the feasibility decision.

Then compare the tracking envelope, settling, progress, resource consumption, disturbance rejection or cost that matters for the task. Use the same demand and perturbation class across candidates. An average objective cannot compensate for violating a hard constraint.

**Will the error vanish?** Determine how the nominal command evolves and what drives the tracking error in the implemented loop. For $e_{k+1}=Fe_k+g_k$ with fixed $F$, exact state feedback in CAD.3 §4.1 gives $g_k=Hz_k+Gv_k+w_k$. With the estimate in CAD.5 §4.7, include $-BK\eta_k$ in $g_k$. Check the sum, since contributions can cancel.

If $e_k\to0$, then $g_k=e_{k+1}-Fe_k\to0$. For the converse, suppose $\lVert F\rVert\le q<1$ in the chosen induced norm. If $g_k\to0$, then $e_k\to0$. The effect of the initial error and of any fixed finite number of forcing terms decays. Once the forcing stays below any chosen $\epsilon>0$ in norm, the subsequent contributions sum in norm to at most $\epsilon/(1-q)$.

Under the same contraction bound, if $g_k\to g_*$, subtract the fixed point $(I-F)^{-1}g_*$ from the error. The remaining forcing $g_k-g_*$ tends to zero, so the error approaches that fixed point. With exact state feedback, $w_k=0$, $z_k\to z_*$ and $v_k\to v_*$, a nonzero $Hz_*+Gv_*$ therefore leaves a nonzero limiting error. A bounded command domain alone establishes neither nominal progress nor zero error.

When the performance claim requires optimality, robust stability or task completion beyond these arguments, supply the corresponding result for the actual connected model. Do not infer it from the presence of MPC, a Lyapunov function for one component, or an optimizer's successful return.

#### CAD.4:4.3 - Include execution in the design equations

**When must each result be available?** Work back from the physical action, through delivery, selection and calculation, to the observations each calculation uses. Separate what can be prepared ahead of the observation from what must wait for it ([MMP.22 §4.4](https://fpf.tools/MMP.22:4.4)). Separate the work needed to issue the current input from a controller state update that can wait until after issue. Schedule that update before its first dependent use.

For an isolated periodic task due by its next release, a response bound no greater than its period suffices if the consumer can use delivery at that boundary. For separate feedback and planning tasks under these conditions, check both.

$$
C_{\mathrm{fast}}\leq T_{\mathrm{fast}},\qquad
C_{\mathrm{plan}}\leq T_{\mathrm{plan}}.
$$

Each $C$ bounds the elapsed time from release to required delivery. If the consumer reads first at the boundary, every delivery must precede it. A bound $C<T$ suffices. With $C=T$, determine whether arrival at the boundary is possible. An upper bound above the deadline can be too loose to decide. One admissible late job defeats the guarantee.

**Can the jobs share the hardware?** Use response bounds that include blocking, preemption, other traffic and communication. One way to establish them for a fixed periodic workload is to reserve slots over a common cycle. Start each operation when its release and all inputs are guaranteed, respecting the order of simultaneous events. Reserve enough time on each resource for the maximum required work, including transfer and scheduling overhead. Respect exclusive use and any limits on interruption. Check each delivery against its own deadline. A window in which mandatory work exceeds available capacity excludes that allocation. Enough total capacity can still leave a critical delivery late.

With variable durations, keeping early results until the assigned publication time and leaving unused slot time idle can preserve a fixed schedule. Check startup and the transition to the next cycle. If the same timing conditions recur, including release phases, queues, remaining work and time to each deadline, the schedule can repeat. More generally, find a set of such conditions covering startup and show that every permitted cycle from it meets the deadlines and returns to the set. The plant state can change throughout.

If delivery can extend past the next release, check both the sustainable rate of completions and the time from each release to its delivery. Identify the command in force while later results are still in preparation. [Section :5.2](#cad452---carry-the-mathematical-result-into-execution) shows how a pipeline can meet the rate and miss the deadline.

**What does the plant receive?** Follow each sample through the actual read, publication and actuation times. With variable timing, carry the possible observation ages into CAD.5 and the resulting command sequences and delays into CAD.2. Recompute the affected margins in CAD.3. Even an early completion can change the input if the controller uses each result immediately. Preparing a future segment can absorb the delay for a predetermined reference. For a response to a new observation, count the time from the observation to the action it can still affect. Faster hardware helps only with the part of that delay the hardware can shorten.

For a design, account for unit conversions, numerical tolerances, update order, saturation and reset behavior that can affect the required duty. When assessing an installation, establish which control law the controller executes and how it handles those effects. For a layered controller, check how its lower loop turns the received command into a plant input. Use applicable evidence already available. If an unresolved effect could change the finding, the decision or its justification, bound its influence or test the implementation to establish what it does. Check whether the evidence covers the operating conditions in the claim. Even if the evidence settles the engineering question, carry out any new test prescribed for this use by the commission or an applicable rule. Include the optimizer’s constraint tolerance in the margin analysis if it can consume physical clearance.

**When must the solver stop?** An inexact result may suffice. Derive an acceptance test from the constraints, continuation and performance required of the command. Include numerical error and check the conditions at the time of use. If a later step can replace the accepted proposal or the fallback, check the command that will actually be issued. A proof covering all permitted replacements can supply this check in advance. See the command governor in §11.

Work back from when the action must take effect on each possible path. Reserve time to check and apply an accepted result, to finish a failed check and put the fallback into effect, or to detect a missing result and act. For sequential work with a common deadline, bound the total time still needed on each path. Subtract the largest of these bounds from the deadline. If finishing at the deadline counts, stopping by the resulting time suffices. For a strict deadline, stop earlier unless every possible path from that instant finishes in time. Before ruling out a later stop, check whether any path could actually miss the deadline. The separate steps may never take their longest times together.

For shared resources or parallel work, respect any prescribed schedule. Where the design leaves scheduling decisions open, choose the participants’ rules together ([MMP.21 §4.1](https://fpf.tools/MMP.21:4.1)). At each decision, a participant must take the same action in all cases they cannot yet distinguish. One set of rules that respects the resource limits and meets all deadlines in every permitted history establishes that the work can be scheduled. If the deadline must hold whatever choices the participants retain, check every jointly possible combination of those choices.

Mutually exclusive responses can use the same reserved slot if the schedule allows it and whoever selects the response can distinguish the outcomes in time. Allow time to obtain the outcome, select the response and switch. On each path check all jobs that can actually overlap, including preparation for alternatives that may never be used. Stop solving early enough to keep every required response available. If a path cannot fit, prepare the fallback earlier, shorten the computation or change the arrangement.

Specify what happens to unfinished work and late output. Do you cancel the late job, give it another period and skip the next release, or queue the next job behind it? If jobs can queue, include the backlog and any limit on it. When, if ever, can a late result replace the fallback? These choices affect the workload and can leave different controller states. Derive the command actually applied and the state used on the next update for each permitted sequence of misses. Return those sequences to the timing and control calculations. If every update must arrive on time, show that the schedule excludes misses even when the controller could tolerate them.

#### CAD.4:4.4 - Search jointly, with bounded conclusions

Work in both directions. For each proposed architecture, use its timing to derive what commands and observations the controller can receive. From the required motion, derive the necessary plant response and the deviation the task permits. Where planning and feedback are separate, work back through the tracking law to what the planner must deliver. Use the connected equations to express the tracking, actuator and timing limits in terms of the same design choices. Find settings that meet them together. If tuning changes execution time or the command class, update the affected limits.

One practical search enumerates a few structures and solves for the continuous settings within each. Reuse a certificate that covers the new setting or rederive the affected bound. A reachable violation excludes a setting. An empty intersection of necessary conditions excludes the family they cover. Failure of a sufficient test can leave feasible choices open.

**Which gains can support a given update period?** For a scalar integrator $x^+=x+u$ with exact current state, no disturbance or delay and $u=(1-a)(r-x)$, choose $0\le a<1$. Hold each reference for an integer $N\ge1$ feedback steps. For $e=x-r$, let $E_0$ bound $|e|$ just after the first reference is set, including any initial jump. Let $\delta$ bound the magnitude of each subsequent jump. During the hold each step multiplies the error by $a$. At the next change the new error is $a^N e-\Delta r$, starting from the previous block’s initial error $e$.

To cover every combination of an error in $[-E,E]$ and a jump in $[-\delta,\delta]$, require $E\ge E_0$ and $a^N E+\delta\le E$. The extremes with opposite signs show why both contributions count. The smallest radius for this test and the corresponding bound on required input magnitude are

$$
E_*=\max\left\{E_0,\frac{\delta}{1-a^N}\right\},\qquad
U_*=(1-a)E_*=\max\left\{(1-a)E_0,\frac{\delta}{\sum_{i=0}^{N-1}a^i}\right\}.
$$

For fixed $N$, $E_0$ and $\delta$, increasing $a$ weakens the gain. The sum in the denominator grows or stays fixed, so $U_*$ cannot rise. The factor $1-a^N$ shrinks, so $E_*$ cannot fall. An input limit therefore sets a lower bound on $a$ and an error tolerance an upper bound, unless a test accepts all settings or none. For each period the schedule permits, obtain $\delta$ and $E_0$ for the required motion and intersect the two ranges.

**Would more frequent updates help?** Keep the gain and fast tick fixed. A shorter block gives less time to correct a jump. For a fixed jump bound $\delta$, the sum in the denominator of $U_*$ loses terms, so the contribution of jumps to the required input bound can rise. For a fixed limit $|u|\le u_{\max}$, this input test requires $\delta\le u_{\max}\sum_{i=0}^{N-1}a^i$. A shorter block can therefore reduce the permitted jump.

Now fix the rate limit $v\ge0$ instead. In each block of $N$ ticks require the net change $\Delta r$ to satisfy $|\Delta r|/N\le v$. A held target can make the entire change at the block boundary, so use $\delta=Nv$. The contribution of jumps to the required input bound is now $v$ divided by the mean of $1,a,\ldots,a^{N-1}$. Shortening the block removes the smallest terms, so this contribution can fall. In both comparisons the initial error can still determine $U_*$ through $(1-a)E_0$. When switching periods, use the error reachable at the switch. Check travel, continuation and the required trajectory separately. Finite travel or correlated jumps may allow a tighter analysis than this interval test. See [the comparison at a fixed rate](#cad451---compare-rates-at-the-same-requested-progression).

Compare the feasible candidates on the performance and cost measures the task supplies. Where the task gives no exchange rate between them, keep the trade-offs visible. A Pareto comparison can expose a choice between a faster design and one that needs less computation. Include the work of installing, initializing and switching to each design. Use the task’s priorities to choose among the remaining alternatives or return the unresolved trade-off to the system designer ([C.32.LCA §4.10](https://fpf.tools/C.32.LCA:4.10)). State what the search covered. A winner on a grid, within one controller class or in a local search need not be the best architecture overall.

Investigate the active limitation. If actuator reserve fails, altering the reference interface may help more than enlarging the processor. If timing fails, a reduced model or shorter horizon may help more than increasing gain. If a reduced model loses an important mode, a larger controller budget may be unavoidable. Use the identified limitation to reopen the affected choice in CAD.1–CAD.3.

#### CAD.4:4.5 - Qualify the realization and its revision conditions

Separate mathematical consequence, model qualification and implementation observation. Simulation can reveal an omitted mode or a bad reset. Tests on the target execution arrangement can expose deadline misses. Physical experiments can challenge the model, disturbance envelope and actuator assumptions.

Before relying on the design, determine which operating changes would invalidate each conclusion and how to detect them. Trace changes in command range, disturbances, observation age, actuator capability, model order or shared load to the equation, set inclusion or comparison that relies on the old value. What would first make a required continuation impossible? What can the loop do now that keeps the system within limits and still lets it prepare for the next required manoeuvre? Work back from both requirements, checking whether an action at either time limit would still work. For example, use the error interval that must hold before a target change (CAD.2 §4.3). A controller can meet the present limit and already be unable to enter that interval in time. Where both duties apply, obtain the signal and complete the response in time for both (C.43 §4.1.5). Compare what the monitor could receive with and without the change, allowing for delay and error. If the reports can still agree, cover both cases until they can be distinguished (§4.3).

If a response depends on detecting a failure, establish who or what detects it and when the result is available to the controller. Check that this leaves enough time to act. At each step before the result is available, check that the same action works in all cases the controller cannot distinguish. From the states reachable at intervention, check the transition, continued operation or shutdown and any return to normal control ([CAD.3 §4.4](#cad344---construct-a-continuation-not-only-one-permitted-command)). Holding the previous reference preserves the constraints only where the resulting evolution stays admissible. Repeated holds can preserve an error bound yet miss the required arrival time. If an overrun or a residual outside the modeled disturbance set defeats a premise, rely only on results that cover the changed conditions.

The resulting control architecture returns to SYSE.6 with its feasible domain, performance, resource needs and unresolved constraints. When redesign is called for, compare changing the sensors, actuators or plant structure with retuning the controller. If the proposed response is unattainable or no longer helps, work with those affected to find what other response might serve their purpose and how to test it (SYSE.2). Take any proposed change to a commitment to those authorized to revise it.

### CAD.4:5 - Archetypal Grounding

#### CAD.4:5.1 - Compare rates at the same requested progression

Can we double the average rate of reference motion from $0.025$ to $0.05$ per fast tick? Keep the fast tick duration fixed. Use the sampled axis $x_{k+1}=x_k+u_k$ of CAD.2:5 with exact current position, no disturbance or actuation delay, and initial alignment before the first command. Keep $|r_k|\le0.9$, $|x_k|\le1$ and $|u_k|\le0.06$. Start with $u_k=(r_k-x_k)/2$. Each new position is the midpoint of the previous position and the reference, so the position limit holds without the conservative tightening of CAD.3:5.

Initialization supplies the first command. At the start of each block of $N$ ticks the data for the next block are available. A separate processor takes two ticks per command, one at a time, through checking and delivery. On a boundary tick, delivery precedes reading. A fresh command every block therefore requires $N\ge2$. The sampled model takes reference generation, feedback and actuation at the tick. Section :5.2 identifies what that assumes of the realization.

For each rate $v$, require the design to accommodate any net reference change of magnitude up to $Nv$ per block within the available travel. A held target can take the full jump at the start of the block, including the first one. Thus $E_0=\delta=Nv$ suffices in :4.4. At $a=1/2$ the error bound is $E=Nv/(1-2^{-N})$ and the input bound $E/2$ (CAD.2:5.1). For a joined segment, choose increments of magnitude at most $v$ that sum to the requested change. Equal increments keep the reference between the endpoints. The per-tick limit gives $E=2v$ (CAD.2:5.2). These are errors relative to different references. If the task prescribes position at every tick, compare both motions with that same timed trajectory.

| Command and rate over a block | N | Error bound E | Input bound | Two-tick planning time fits? |
| --- | ---: | ---: | ---: | --- |
| Held, 0.025 per tick | 1 | 0.05 | 0.025 | No |
| Held, 0.025 per tick | 2 | 1/15 | 1/30 | Yes |
| Held, 0.025 per tick | 4 | 8/75 | 4/75 | Yes |
| Held, 0.05 per tick | 1 | 0.1 | 0.05 | No |
| Held, 0.05 per tick | 2 | 2/15 | 1/15 | Yes |
| Held, 0.05 per tick | 4 | 16/75 | 8/75 | Yes |
| Joined segment, increment at most 0.05 per tick | 4 | 0.1 | 0.05 | Yes |

At the original rate the held targets at $N=2$ and $N=4$ meet the input limit and leave enough time for planning. Compare their computing costs and the resulting motion. At twice the rate, both schedules still leave enough planning time. To decide whether the large input bounds reflect a real violation, start at $x=r=0$. At $N=4$ a first jump to $0.2$ requests $u=0.1$ (CAD.3:5). At $N=2$ a jump to $0.1$ brings $x$ to $0.075$ after two steps. A further jump to $0.2$ then requests $(0.2-0.075)/2=1/16>0.06$. These commands defeat the guarantee for the chosen gain.

**Must we change the command interface?** If the gain is free, keep the held target and try :4.4. For $N=2$ at the higher rate, $0.1/(1+a)\le0.06$ requires $a\ge2/3$ for this interval test. Choosing $a=2/3$ gives a gain of $1/3$, an error bound of $0.18$ and an input bound of exactly $0.06$. With four ticks between updates, $a=0.9$ gives $E_*=0.2/(1-0.9^4)\approx0.582$ and $U_*\approx0.0582$. Both choices keep the position between the preceding position and the new target because $x^+=ax+(1-a)r$.

The joined segment at the original gain limits error relative to its own reference to $0.1$ and leaves $0.01$ of input margin. It requires a clocked generator and continuity checks. Choose among these options only after checking the tracking tolerance and motion due. The comparison leaves the benefit of additional layers open.

**Does an error bound survive stronger feedback?** For the reuse question in :4.1, now allow initial misalignment and use a joined segment with the original increment limit. Take $e=x-r$, $x^+=x+u$, $u=-(1-a)e$ and a reference increment $d$. Then $e^+=ae-d$. Assume the actuator delivers the requested input. With $|a|\le0.5$, $|d|\le0.05$ and $|e_0|\le0.1$, the error stays within $0.1$ because $0.5(0.1)+0.05=0.1$. Changing $a$ from $0.5$ to $0.25$ preserves that calculation. The feedback gain $1-a$ rises from $0.5$ to $0.75$. At an allowed start with $|e_0|=0.1$, the requested input magnitude rises from $0.05$ to $0.075$, exceeding a limit of $0.06$.

If the task allows a narrower start, the input limit with the new gain permits $|e|\le0.06/0.75=0.08$. From that interval the next error magnitude is at most $0.25(0.08)+0.05=0.07$. Thus the actuator can supply the correction at every step from those starts. A design required to accept the original starts still has to cover them.

#### CAD.4:5.2 - Carry the mathematical result into execution

At tick 0 the generator is following a four-tick segment whose endpoint at tick 4 is known. The planner proposes a segment for ticks 4 to 8. Check its applicability time, start at the planned join, travel within $[-0.9,0.9]$ and increments of magnitude at most $0.05$ per tick. Under the two-tick assumption the checked segment arrives at tick 2. Buffer it until tick 4. At the join, use it only if the time and actual reference still match. The fast controller tracks the generated reference at each tick.

Keep a hold ready at the end of the active segment. If the next segment is missing or rejected, keep the reference fixed and continue feedback. The zero increment preserves the error bound from an admitted start. But if the reference must advance from $0.2$ at tick 4 to $0.4$ at tick 8, losing even one increment defeats that deadline. Only three increments of $0.05$ remain. Discard a stale segment and check the next join from the reference actually reached.

The four-tick schedule leaves two ticks after normal delivery to prepare the switch. A two-tick schedule has no such slack. If a further serial check must finish before reading, equality no longer suffices. Account for the final selection, generation and feedback on the fast processor as well. Establish that the actual times preserve the sampled law or include the delay in the dynamics.

**What if actuation takes one more tick?** Suppose a test reveals that the plant applies the previous input, so $x_{k+1}=x_k+u_{k-1}$. Include the pending input in the state (CAD.2 §4.3). From $x_0=r_0=u_{-1}=0$ advance the segment by $0.05$ each tick. With the original gain, $u_0=0$, $u_1=0.025$ and $u_2=0.05$. At tick 3 the position is only $0.025$ while the reference is $0.15$. The error magnitude is $0.125$ and the next requested input is $0.0625$. The error already exceeds the former bound, and the actuator cannot deliver the requested input within its limit. The table still describes the undelayed model. Use the delayed equation in CAD.3 to revise the command domain or redesign the loop.

**Does throughput establish latency?** Apply :4.3 to a pipeline with one job released every 5 ms. Two stages on separate processors take 4 ms each, with immediate transfer. The first job completes at 8 ms and the second at 13 ms. Delivery every 5 ms is sustainable, but each job misses a deadline 5 ms after its release. A consumer allowing 8 ms can use this arrangement if the intervening commands are admissible and delivery precedes reading. For a different implementation, a 6 ms upper estimate alone would leave a 5 ms deadline undecided.

### CAD.4:6 - Bias-Annotation

A cost model calibrated on one processor can favor that hardware. A narrow search can make the chosen interface look indispensable. State which parameters were free to change and keep alternatives whose decisive conditions remain unknown.

### CAD.4:7 - Conformance Checklist

- Which design or family is being assessed? What must the designer choose once for the whole operating range? At each step, does the controller take the same action in all cases it cannot yet distinguish, and does it work in each? A claim of existence needs a solution or a proof that one exists. A claim of impossibility must exclude every allowed choice.
- Which settings meet the tracking, actuation and execution limits together? Establish feasibility and continuation before ranking performance. If a sufficient test fails, look for a reachable violation or a tighter bound.
- A convergence or optimality claim has its own applicable grounds.
- State the execution and communication times the design relies on. Can the work fit on the available resources, including work left from earlier releases? Can each participant make the required choices with the information available in time? Do the deadlines hold for the choices the design leaves open (§4.3)? Check which sample and command take effect at each required instant. For an installation, establish that its behavior meets those premises.
- Compare alternatives under the same duty and constraints, including the cost of changing over. State which choices were examined, which were ruled out and which remain open.
- After a failed check or a missing result, is there still time to act from the state then reached? Check constraints, progress and any required recovery for the permitted sequences of misses. Refer conclusions that depend on changed premises to the responsible designer for reassessment.

### CAD.4:8 - Common Anti-Patterns and How to Avoid Them

Combining the best designs for separate layers can destroy feasibility. Compare complete settings. Choose update periods from the motion the plant must follow and the time needed to act.

The controller can act too late even when the predicted runtime fits. To guarantee a deadline, bound the time until the action takes effect under the permitted workload and delays. Include time spent checking a result that may be rejected or waiting for a missing result. If this leaves too little time to switch, stop solving earlier or prepare another response.

Even if the fallback starts in time, the reference or the plant may reach its target too late. From every state reachable when switching begins, check the transition and the subsequent motion against the constraints and progress deadlines. Reuse an existing bound only where it covers that response.

### CAD.4:9 - Consequences

The choice can change model order, command representation, rates, controller parameters and hardware together. This broadens the search but can avoid tuning an infeasible arrangement. A bounded search may find a usable design while leaving other choices unresolved.

### CAD.4:10 - Architectural Rationale

Computation can change the age of a measurement or the instant a command takes effect. Either change can affect the tracking error and the input the controller requests. Where the change falls outside the earlier analysis, recheck which commands the loop can follow within the plant’s limits. In comparing designs, retain intermediate results such as the timing and error bounds, with their assumptions, so that the designer can reopen just the affected conclusions.

### CAD.4:11 - SoTA-Echoing

**What should change when the design misses its target or exceeds its budget?** [Verhoek, Stamouli, Pappas and Matni, 2026 preprint, §5.2, Eq. (18)](https://arxiv.org/pdf/2610.20900#page=11) couple model dimensions, sampling ratios, horizons and controller parameters in a design problem for a two-layer architecture controlling a linear time-invariant plant. Their stability, feasibility and computation constraints depend on the chosen planner, tracker and timing model. Sections :4.1–4.4 use that dependence in a bounded search. The formulation leaves the choice of search algorithm open. Include a qualified loop with modified command admission among the alternatives when it is available. The joint search can reveal incompatible local choices at the price of more settings to examine and qualify. A computation-cost estimate helps screen those settings. Delivery by a deadline needs timing evidence for the chosen implementation.

**Which work must finish before actuation?** [Cervin, *Improved Scheduling of Control Tasks*, pp. 2–4](https://www.artes.uu.se/events/gsconf99/cervin.pdf#page=2) separates output calculation from a later state update to reduce control latency. The update still consumes time and must precede its next use. [Henzinger, Horowitz and Kirsch, *Giotto*, pp. 87–88](https://ckirsch.github.io/publications/journals/ProcIEEE03-Giotto.pdf#page=5) fix when inputs are sampled and results become visible while allowing different physical schedules. Section :4.3 uses this distinction to preserve the timing of the control law when execution times vary. Waiting to publish can cost response time. For immediate publication, derive the effects of the resulting variation.

**Can we use an intermediate result from the solver?** In the notation of [Garone and Kolmanovsky, 2021 preprint, §IV](https://arxiv.org/pdf/2111.10234#page=7), let $x$ be the state of the plant and controller, $v_o$ the previous command and $r$ the desired reference. For their command governor, choose a set $P$ of state-command pairs from which holding the command satisfies the constraints now and at every subsequent step. A proposal $v$ passes if $(x,v)\in P$ and it satisfies (8),

$$
\lVert v-r\rVert_Q^2\le \lVert v_o-r\rVert_Q^2-\lVert v-v_o\rVert_Q^2.
$$

Here the positive definite matrix $Q$ defines the weighted norm. The simple rule issues the proposal if it passes and holds $v_o$ otherwise. Why can holding work even when $(x,v_o)$ lies outside $P$? Start with a pair in $P$. After one step with that command, the remaining trajectory under the same command still respects the constraints. Each accepted pair in $P$ renews this argument.

**Which command can we reach?** Let $x_v$ be the equilibrium under command $v$. Project $r$ in the same norm onto the nonempty closed convex set $R_P=\{v:(x_v,v)\in P\}$ to obtain $r^*$. The commands allowed by $P$ at the current state can differ from $R_P$. For constant $r$, [Theorem 2](https://arxiv.org/pdf/2111.10234#page=7) concerns finite-time arrival of the command at $r^*$, which equals $r$ when $r\in R_P$. Check [A2–A5](https://arxiv.org/pdf/2111.10234#page=4), initialization in $P$ and the progress condition on the issued command. Whenever $\lVert x-x_{v_o}\rVert<\varepsilon'$ in (9), the feasible command must reach $r^*$ or decrease the squared weighted distance to $r^*$ by at least the fixed amount $(\delta')^2>0$ in (10). Holding an admissible command can leave that distance unchanged.

**Which command does [Algorithm 1](https://arxiv.org/pdf/2111.10234#page=8) issue?** Compute $r^*$ first. Approximately minimize squared weighted distance to $r^*$ subject to $(x,v)\in P$. Apply the simple rule to the proposal, still using $r$ in (8). Its result $v_p$ is provisional. If the solver returns no proposal in time, use the response verified for a missed result in §4.3.

Use fixed positive thresholds. If $\lVert x-x_{v_o}\rVert\le\varepsilon'$ and $\lVert v_p-v_o\rVert_Q<\delta'$, issue the command obtained by stepping from $v_o$ toward $r^*$ by $\delta''$ in the Euclidean norm or by the remaining distance if smaller. If already there, keep $v_o$ in this branch. If either threshold test fails, issue $v_p$. In §4.3 allow time through delivery of the final command, including projection, tests and any replacement. Compare the cost of constructing $P$ and testing commands with the cost of changing the solver, hardware or tracker.

**Can the governor issue the replacement?** Check admissibility at the state of use. The equilibrium neighborhoods in A3 give a sufficient test for a step toward the projection. If $v_o\in R_P$, convexity puts the whole segment to $r^*$ in $R_P$. Take the Lipschitz constant $L$ of the equilibrium map $v\mapsto x_v$ (A2) for the command and state norms used here. Choose the thresholds so that $\varepsilon'+L\delta''<\varepsilon$, where $\varepsilon$ is the radius in A3. The step moves the equilibrium by at most $L\delta''$. Since the state was within $\varepsilon'$ of the old equilibrium, it is now within $\varepsilon$ of the new one. Thus the new pair belongs to $P$.

Check these premises at every replacement or prove them for all reachable replacements in advance. An initial pair in $P$ alone need not put its command in $R_P$. Where the test does not apply, establish admissibility another way, for instance by checking the new pair directly in $P$. If the implementation needs a different response, verify the resulting rule again for constraints, progress and timing.

**Will the issued command reach the projection?** The following argument suffices under A2–A5 for constant $r$ when Algorithm 1 runs to completion at every step. In addition to admissibility, establish (8) for the command issued on every branch. For any replacement $v$ on the segment from $v_o\in R_P$ to $r^*$ this follows from projection. The projection property gives $\langle r-r^*,v_o-r^*\rangle_Q\le0$. Since $v-v_o$ and $r^*-v$ both point along the step or are zero, $\langle r-v,v-v_o\rangle_Q\ge0$, which gives (8) by expanding the squares. Outside those premises justify the decrease separately or supply another convergence argument.

Sum (8) over time. In the weighted norm, the sum of squared command changes is bounded by the initial squared distance to $r$, so the changes tend to zero. By A5 the state approaches the equilibrium for the current command. By A2 the distance between the equilibria for successive commands tends to zero too. Eventually the state test passes at every step. If the governor still issued the provisional command because the second test failed, its change would be at least $\delta'$ in the weighted norm. Such changes must cease. Each subsequent step therefore goes straight toward $r^*$ by $\delta''$ or covers the remaining distance. The command reaches $r^*$ after finitely many steps and stays there. Establish any required settling time of the plant separately.

**Can missed updates be part of the design?** [Vreman and colleagues, extended weakly-hard model, Definitions 4–5 and pp. 3–4](https://arxiv.org/pdf/2101.11312#page=2) distinguish cancelling a job at its deadline (Kill) from giving it one more period and skipping the next release (Skip-Next). [Seidel, Maggio and Allgöwer, §§I and III](https://arxiv.org/pdf/2603.20146#page=3) incorporate permitted miss patterns and the Kill or Skip policy into controller synthesis. They discuss Queue separately. With a job waiting, both the late job and the queued job may finish in the following period. Where the task permits misses, model the chosen policy and how the actuator responds during a miss. Check that the implementation respects the modeled miss patterns and responses and that the resulting motion meets the plant constraints and task deadlines.

**When can we switch controllers?** [Wang, Di Cairano and Sanfelice, 2024, §§III–V](https://www.merl.com/publications/docs/TR2024-091.pdf) combine mode-specific admissible sets with explicit switching and Lyapunov conditions. When a fast transient and a less oscillatory final approach favor different controllers, carry the switching conditions and transitions into :4.2 and CAD.3:4.1. Check that the state reached in one mode permits the next and that the sequence preserves the required behavior. Stability in each mode alone leaves that question open. Reopen the choice when task demand, computing interference or the cost of maintaining those mode conditions changes.

### CAD.4:12 - Relations

Use the decomposition, connected dynamics and admissible commands from CAD.1, CAD.2 and CAD.3 wherever their conditions still hold. Use C.39 to construct the connected operations. Use [MMP.21 §4.1](https://fpf.tools/MMP.21:4.1) to check which scheduling decisions each participant can make in time and [§4.3](https://fpf.tools/MMP.21:4.3) to check whether the work fits the deadlines and shared capacity. Use [MMP.22 §4.4](https://fpf.tools/MMP.22:4.4) to determine what each must receive, store and deliver in time. Take the resulting control design, its operating limits, performance, resource needs and unresolved constraints to the system architecture decision in [SYSE.6](https://fpf.tools/SYSE.6).

Use C.30.LCA to identify which dependencies the control structure view shows. Derive their effects on behavior in the control model. For an installation, establish which signals and commands the loop uses and how the plant responds.

CAD.5 supplies observation, internal-state and estimator alternatives with their error and execution conditions. Shared computation can change their observation age, so a different implementation can reopen that information result and the dependent CAD.3 margins.

### CAD.4:End

# License

Copyright (c) Anatoly Levenchuk. This framework's original text and worked examples are licensed under [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/). Cited third-party works retain their own terms.
