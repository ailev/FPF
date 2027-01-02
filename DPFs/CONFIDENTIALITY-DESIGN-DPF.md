# Confidentiality Design DPF

**DocID:** `CONF` within **FPF Library**.

A pattern language for doing shared work while protecting what the work itself could reveal.

- **Version:** 27 December 2026
- **Edition:** 1
- **Status:** Stable
- **Publication:** [FPF Library — Confidentiality Design](https://github.com/ailev/FPF/blob/main/DPFs/CONFIDENTIALITY-DESIGN-DPF.md)

Original framework text: © 2026 Anatoly Levenchuk, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Third-party material retains its own terms.

# Table of Contents

- [Architectural Reference](https://fpf.tools/CONF/confidentiality-design-dpf-architectural-reference)

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| --- | --- | --- | --- | --- |
| 1 | [CONF.1 - Arrange the Work Without Giving Away the Protected Fact](https://fpf.tools/CONF.1) | Stable | What could someone infer from our actions, even if every message is permitted? | The work to preserve, the observer’s prior knowledge and the fact to protect. |
| 2 | [CONF.2 - Preserve Confidentiality Through Handover, Exit and Partial Disclosure](https://fpf.tools/CONF.2) | Stable | What changes when someone leaves, even without a successor? | Any remaining work or duties, prior knowledge and current authority. See CONF.1 for what the work reveals. |

# Confidentiality Design DPF Readme

What does the undertaking restrict for each participant or observer? Distinguish learning a fact from using, retaining or passing it on. What must each participant still be able to establish or do? Trace the work from preparation to the last observable consequence. Try sharing less or moving a task. Check the work and the protection together.

- [Design the arrangement](https://fpf.tools/CONF.1:4) when each disclosure appears justified but their combination could betray a confidence.
- [Change the arrangement](https://fpf.tools/CONF.2:4) when participants, rights or purposes change, or a disclosure may already have occurred.
- For rights without a secrecy question start at [A.2.8.RT](https://fpf.tools/A.2.8.RT:4). For a timely authority check start at [A.21.AU](https://fpf.tools/A.21.AU:4).

# Confidentiality Design DPF Architectural Reference

## CONF.Reference:1 - The work that creates the disclosure

A protected fact may concern a person, a relationship, a method, a plan or the source of a contribution. The observer may be an individual, a service that acts on information or several parties able to combine what they know. Find what would count as disclosure under the actual undertaking. Knowing, using, retaining and passing on information are different acts. A use can be forbidden even if nobody new learns the fact.

Start with what each participant must decide, do, verify or contest. Try the same response in all the situations they cannot yet tell apart ([CONF.1 §4.2](https://fpf.tools/CONF.1:4.2)). Which differences must they be able to detect? Several different sets of distinctions may preserve their options. Follow those distinctions into actions. Even the [timing of a check](https://fpf.tools/CONF.1:4.4) can disclose which decision had to be made. Which checks can this observer identify? For each identifiable request, look for times that work in every situation that must look alike. If only counts are visible, can we vary which requests fill the same number of places in each slot? In either case, can we serve all the requests together (CONF.1 §4.4)? The party entitled to decide need not be entitled to every underlying fact. A visible decision can nevertheless settle such a fact. [Follow what the observer already knows and can see](https://fpf.tools/CONF.1:4.3). If an observation settles the protected fact, trace it back to the choice that produced it. On transfer [follow the observers across the change](https://fpf.tools/CONF.2:4.1), even when the rules now assign them different roles.

## CONF.Reference:2 - Which protection is called for?

For a competitive advantage, identify what a competitor could now reproduce or anticipate. Include knowledge supplied by each party, discoveries made together and what remains after release of the product. Establish applicable criteria for trade secret protection and reasonable measures with qualified advice. For personal information ask whose interests, purposes, rights and expectations govern each use. Where applicable, [GDPR articles 5 and 25](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng) address principles and design obligations. Neither personal information nor an employer's interest in secrecy settles the other's claims. Check also obligations to warn, report, explain or enable a challenge. Ask who bears the effect at the individual, organisational and public scales.

Use established protections for storage and communication within their assessed scope. Even perfect delivery solely to the intended recipients leaves the consequences of authorised use to be designed. When several arrangements meet the same access rules, compare what can be inferred under each and whether everyone can still do the necessary work. Preserve evidence of both conclusions within the protection itself.

## CONF.Reference:3 - A connected application

A funder wants to know whether at least eight of ten participants reached both agreed outcomes. Each outcome occurred for nine of the same ten. Each outcome was missed by one person. Even if those are different people, at least eight reached both. The two totals alone settle this threshold and leave each individual’s pair of outcomes open. For a minimum of nine the overlap matters. An authorised evaluator could return the threshold decision if it and prior reports together respect the terms. Suppose the report still covers the original ten after one leaves. If the funder knows that exactly eight of the other nine reached both outcomes, a decision on the threshold of nine settles whether the departing participant reached both. Reconsider the question, audience and subsequent reporting before making a new promise. See [HLP.3 §4.3](https://fpf.tools/HLP.3:4.3).

## CONF.Reference:4 - Limits and return

Use [D.7](https://fpf.tools/D.7:4) to test joint feasibility once the protection and opportunities to respond are known. Return here when a new audience, auxiliary fact, timing or visible alternative changes what must be tested. The patterns do not certify security or legal compliance. A finding is bounded by the observers, knowledge, powers and courses of work considered.

## CONF.Reference:End

# Part I — Disclosure through work and its continuation

## CONF.1 - Arrange the Work Without Giving Away the Protected Fact

**Type:** Method
**Status:** Stable

### CONF.1:1 - Problem frame

**Use this when** participants need different information to do their work or someone could learn a protected fact from what the participants do. Ask what each must distinguish and what their actions together would reveal.

### CONF.1:2 - Problem

Every authorised recipient can have just enough information for one step. The resulting work can still disclose what everyone agreed to protect. Which step should change?

### CONF.1:3 - Forces

Proof of fair treatment can disclose circumstances. Concealing the grounds of a decision can prevent a justified challenge. A change that reduces what one participant sees can expose the fact to another.

### CONF.1:4 - Solution

#### CONF.1:4.1 - Find the distinction that matters

What would change for a person, an organisation or others if someone learned a fact, could link two events or could act on a reliable guess? Name the observer, the source of their knowledge and what makes this disclosure consequential. Start before the first visible preparation. Include the facts that a relationship exists, that someone sought help or that an option is under consideration. Identify who is entitled to decide, who may demand an account, who would bear the loss and for how long the protection is due.

Establish the actual terms. A ban on giving out a document, a restriction on using a fact for another purpose and a promise to keep the fact unknowable require different tests. For the last, ask which alternatives must still be credible to this observer after the work. Is the protected distinction between particular alternatives, the ability to rule out all but one answer, or the amount the observer may learn? Specify prior knowledge and the combinations of knowledge against which protection is needed, even where pooling it is forbidden. Where protection is required against combination, treat the combination as an observer. If the observer already knows, return to what is still protectable ([CONF.2](https://fpf.tools/CONF.2:4)).

#### CONF.1:4.2 - Design from the decisions, not from the files

For each participant ask what they must be able to decide, do, verify or contest. Try that part of the work with what the participant already knows. Where a response could fail, compare what it would achieve with what the participant needs to do or establish under the actual terms. Trace the shortfall to the step where a fact about the case matters. Vary that fact within the permitted cases and try the same response again. Which differences do they need to know themselves? Could a participant already entitled to see the facts perform that part and send a narrower finding? What grounds for checking, contesting or complying must accompany it? Preserve freedom to choose where it was promised.

Which distinctions can this participant make in time using information they may rely on for this decision? Group the situations they cannot distinguish on that basis. For a guarantee, start with the responses that would meet their duties in one situation. Rule out any response unavailable, forbidden or inadequate anywhere in that group. Choose one response per group. Can the participants carry out those choices together? Apply §4.3 to what each observer could then learn. Consider the other permitted combinations before declaring the undertaking impossible. If no choice works, find out whether an earlier choice created the conflict. Vary the preparation, move the decision or provide an alternative means. If the very result owed to a participant necessarily tells that participant the protected fact, no packaging of that same result can meet both terms. Seek a competent change or decline the incompatible undertaking.

#### CONF.1:4.3 - Try to infer the fact from the whole course

Build the account available to each observer from what they can already know and everything they may see in order: who prepares, receives or hands over the work, what is requested, the answer, the absence or timing of a reply, observable actions and their consequences. Include what an observer can request next in response. A silence excludes only what would have made a signal observable by then.

For a finite comparison, work out what the actual arrangement could show. What can the observer infer? Start with histories consistent with their prior knowledge, including what they know of the rules. If the promise must hold even when the observer knows the rules in full, test it with those rules known. Keep the histories that could give that observer the whole account so far. At each new observation extend each surviving history through possible intervening events and remove incompatible continuations. Retain the link to earlier facts even if their current values have changed. If none survives, revisit the evidence and assumptions. Do not join fragments from incompatible histories to invent an alternative explanation.

For each reachable account at each protected time, inspect the protected answers still possible. If a forbidden conclusion follows, find the first observation that eliminates its last alternative. Trace that observation back to the decision that made it necessary. If specific cases must look alike, compare those cases directly, even if some third explanation survives. Check [what the first request reveals](https://fpf.tools/D.7:4.3). For simultaneous and successive decisions, [D.7 §4.5](https://fpf.tools/D.7:4.5) tests one workable set of choices for all participants.

#### CONF.1:4.4 - Change what the work reveals

What could we let the observer see instead? If several cases must look alike, start with each action the participant can justify throughout a group in §4.2. Follow it through to the observer. Can the participant choose actions that deliver what is owed and leave the same view across the protected cases ([D.7 §4.4](https://fpf.tools/D.7:4.4))? Where the views first diverge, try grouping outputs, changing the visible preparation, moving an operation inside an authorised setting or separating tasks where separation can be maintained. Retest the work including evidence and challenge. Rerun the inference from the start under the new rules: a newly predictable action can reveal the very distinction removed from the message.

**Can we leave the timetable visible?** Suppose the same requests must be assessed in several situations. A particular observer can recognise each request and see when it is handled. The promise is to give this observer the same view in all these situations. What else could they learn? First suppose the identity of the requests is already public and only their timing could give the difference away. We need one timetable and have to choose it before the checks begin. Who can choose the check time? For a protected choice of time by a right holder, include each exercise we must allow. In the situation where the holder selects a slot the check must take place in that slot. If only the time of the act is theirs to choose, [derive the usable check times](https://fpf.tools/A.21.AU:4.4) for each exercise.

For each request, [find when a check would be valid and timely](https://fpf.tools/A.21.AU:4.4) in each situation. Keep only the slots common to all those lists for that request. A time outside this intersection would fail in at least one situation or force an observable change. If a holder may require two different check times in situations the observer must be unable to distinguish, that request has no common slot. Whenever a list becomes empty, adding assessors cannot solve this timing problem. Could the visible event be a later notice instead? Would whoever is entitled to act receive the decision in time to do so?

Suppose each assessment occupies one assessor for one slot. A person, an organisation or an automated system may serve as an assessor if qualified and authorised. Check how many assessments the actual performers can carry out at once. Several service addresses may lead to the same assessor. Each assessor can handle any request and only one at a time. Suppose also that the retained slots for each request are consecutive and the only remaining restriction is how many checks can run together. [Find how many assessors you need and when they should act](https://fpf.tools/OPS.10.2:4.3) on those shorter lists. One such timetable serves every situation and reveals no difference in timing to this observer. The same conclusion need not hold if someone can see a change in assessor, a retry or a different action afterwards. Follow the work through the last protected use.

**What if only the counts are visible?** We can let appointments differ as long as the observer sees the same number of checks in each slot. Use the same finite timetable and the same total number of checks in every situation. Start again from each situation’s own list of usable slots for each request. Intersecting the lists would force a request to keep the same appointment even though the observer cannot identify it. Each assessment takes one slot. The slots it can use in each situation are nonempty and consecutive. Each assessment occupies one assessor. Each assessor can handle any request and only one at a time. There are no further scheduling restrictions. Find which requests can arrive together and how long each decision would be valid. A holder’s choice of the check time leaves a single usable slot in that situation. Count only actual checks, without dummy appointments. Choose the visible counts in advance. Suppose we can tell which checks are ready, with their last usable slots, before filling each slot. Leave the individual assignments open until then. Keep the assignments and decisions private.

How many checks will we have to finish by each time? For every block of consecutive slots, count in each situation the checks whose entire list of usable slots lies in the block. Keep the largest count for that block. Include only checks that can occur together in that situation. The common timetable must provide that many places in the block, even if a different situation sets the count for another block. To find one visible schedule with a given number of assessors, work with running totals of checks completed.

1. Allow zero before the first slot and require the full number by the end. Start the other totals at zero.
2. For each block, the total at its end must be at least the total just before it plus the count we kept for the block. Raise it if necessary. This also prevents the totals from falling.
3. Work backwards too. From the total at the end of a slot subtract the number of checks the available assessors can handle together in that slot. If the preceding total is smaller than that difference, raise it to the difference. We must do at least that much earlier.
4. As soon as a step calls for a positive total before the first slot or more checks than exist, stop. The proposed number of assessors cannot suffice, since every increase was necessary for any common schedule. Otherwise repeat steps 2 and 3 until nothing changes. Each total can rise only a finite number of times, by whole checks up to the total number of checks.

For each slot, subtract the previous total from the new one. The difference gives the number of places to fill. Step 3 ensures there are enough assessors. At the start of each slot, fill as many of these places as possible from the waiting requests, earliest closing time first. Why does this work even if the number of places changes from slot to slot? Suppose a check misses its deadline. At the first such deadline, [look back to the last earlier slot in which some place was left free or used for a later deadline](https://fpf.tools/OPS.10.2:4.3). After it, or from the start if there was none, all places went to requests due by the missed deadline. They and the missed request must have become ready in this block. Otherwise an earlier place would have gone to them. The missed deadline would therefore mean more checks confined to this block than places, which step 2 rules out. All checks fit. Since the timetable gives exactly as many places as checks, none goes unused.

**Could more assessors help at all?** Ignore the limit on simultaneous checks and work forwards once from zero. At each slot keep the largest total called for by step 2 over all blocks ending there. Every common timetable must have completed at least this many checks by then. Each candidate total adds the work confined to one block to the work already forced before it. Following the choices back gives disjoint blocks. They can demand work from different situations because the same visible counts must serve them all.

If the final total exceeds the number of checks, no number of assessors will suffice. Otherwise it equals that number because the full timetable is itself a block. All the block demands now hold by construction, so the increases give a schedule by the same argument. The largest increase is a sufficient number of assessors. To find the least constant number, consider the integers from zero to that upper limit. Apply steps 1–4 to the middle number, rounding down. If it works, discard larger numbers. Otherwise discard that number and all smaller ones. Repeat until one number remains. A larger team can follow the same schedule while the extra assessors remain idle.

**What does the dispatcher need to know in advance?** Keep the requirement of one visible sequence of counts for all these situations. Suppose we found a way to give that view with late assignments. Some holders choose the exact time of their checks. The service assigns a fixed set of other checks with the same windows throughout. Can the service fix all its own appointments at once before work begins?

Take two situations the dispatcher still cannot distinguish at commitment. The service must make the same assignments in both. If the holders together demand different numbers of checks in any slot, adding the same appointments leaves different visible totals. Adding assessors cannot conceal that difference under these terms. So the dispatcher must already be able to work out **how many checks the holders will require in each slot**.

Those counts also suffice for scheduling. Take the common sequence we found. In each slot subtract the known count due to holders. The places left are exactly those that would have served the other checks in a feasible late assignment. Fill them in advance by the same earliest-deadline rule. No names are needed for this calculation. What identities or evidence will be needed to do the checks, and by when? Could the dispatcher lawfully learn those counts in time? Would obtaining them reveal anything to the observer or force a holder to choose earlier than promised? If the observer may distinguish some situations, go back to §§4.2–4.3 before requiring the same totals across them.

Return to what the observer can actually see (§4.3). If the number of required checks differs between situations, publishing their complete counts already distinguishes them. If it is the staff roster that is visible, an unused appointment may look just like a used one. Find what would reveal the difference. Where a participant cannot tell when to serve a request or must settle its time earlier, return to §4.2.

Several possible answers can have very unequal likelihoods. If the protection sought limits what an observer may learn in probabilistic terms, including from published statistics, obtain a justified model of what observations reveal, including repeated use, prior information and the specified measure of protection. Logical alternatives alone do not establish it. If a required test cannot be made, limit the release or obtain specialist review. Keep independent duties concerning access, purpose and retention even if no inference is possible.

### CONF.1:5 - Archetypal Grounding

#### CONF.1:5.1 - Who tried the new process?

Two workshops each make a single trial piece. Only one process is used on each piece, old or new. A partner may know how many pieces used the new process, but must not learn whether North tried it. The contract also gives the partner a right to see South's process. The total is one. On that report alone either workshop could have used the new process. Seeing South's use of the old process settles North's.

Suppressing the written total would fail if the partner watches one special container arrive for each new piece and knows the rule. Ask what the total is for. If it determines a fee which uniquely reveals the count, having a trusted accountant compute that same visible fee will not solve the conflict. If the partner only needs to know that at most two pieces used the process, the production limits already establish that. If independent certification is also due, it can omit the count. Preserve a way to challenge the check. If the partner is owed the exact total, seek different terms before proceeding.

#### CONF.1:5.2 - Before the report

Now containers go directly to the workshop using them. Anyone who sees a special container arrive at North can identify the process before either report. A common delivery point would remove that clue only if subsequent collection and use do not recreate it. Check also the totals zero and two: either exact total settles North's use without South's report.

### CONF.1:6 - Bias-Annotation

Someone excluded from a meeting can observe the changed arrangements. Someone whose circumstances are being protected may need the grounds of the decision more than the organiser expects.

### CONF.1:7 - Conformance Checklist

Can each participant do the promised work and challenge an error? For each observer or combination from whom the fact must be kept, which facts follow at each stage? What stronger tests remain?

### CONF.1:8 - Common Anti-Patterns and How to Avoid Them

**Error: check each report separately.** Follow a single observer through all releases. **Error: hide every reason.** Provide a usable route to explanation under the actual rights.

### CONF.1:9 - Consequences

Protection can require a different division of work or an earlier decision not to offer a result. Improvements in transport security alone cannot remove an implication of the authorised output.

### CONF.1:10 - Rationale

The observable consequences of an arrangement are themselves evidence. The last lost alternative identifies a place to redesign; it need not be the cheapest or only place.

### CONF.1:11 - SoTA-Echoing

[Nissenbaum, *Privacy as Contextual Integrity*](https://digitalcommons.law.uw.edu/wlr/vol79/iss1/10/) relates flows to roles and norms. [US Census Bureau, ASM methodology, Disclosure Avoidance](https://www.census.gov/programs-surveys/asm/technical-documentation/methodology.html) explains complementary suppression. Here the second disclosure may be a physical action. [Dwork and Roth](https://www.microsoft.com/en-us/research/publication/algorithmic-foundations-differential-privacy/) address quantitative guarantees and composition for statistical analyses. The history test does not establish differential privacy.

### CONF.1:12 - Relations

[CGOV.8](https://fpf.tools/CGOV.8:4.3) treats duties to provide information; [A.21.AU](https://fpf.tools/A.21.AU:4.2) derives evidence for authority checks. Review what remains with [CONF.2](https://fpf.tools/CONF.2:4).

### CONF.1:End

## CONF.2 - Preserve Confidentiality Through Handover, Exit and Partial Disclosure

**Type:** Method
**Status:** Stable

### CONF.2:1 - Problem frame

**Use this when** a participant leaves, an existing result is to be reused, or part of a secret may already be known. Stop unauthorised uses when required. Identify what work and duties remain and who may use which facts now. For each observer, including anyone who has left, trace what they could already know and what they can infer from the change (§§4.1–4.3).

### CONF.2:2 - Problem

Withdrawal can remove the only means to check an earlier decision without removing the knowledge that creates the risk. How can the work continue on justified terms?

### CONF.2:3 - Forces

Continuity often favours overlap. A temporary overlap may be enough for an irreversible disclosure. Deletion and accountability can call for opposite treatments of a record.

### CONF.2:4 - Solution

#### CONF.2:4.1 - Reconstruct what crosses the change

Act on urgent duties at once. Start at the last justified arrangement if known. Otherwise reconstruct the courses still possible from authorised evidence and protect against the unresolved ones. Follow each protected distinction into results, decisions, what each participant or observer could have learnt, derived material, shared equipment and records kept elsewhere. Include what participants brought with them, what they produced together and what they must give back. Work back from any continuing task or accountability: what must be understood, verified, reproduced or challenged after the handover? Identify who could still supply it. If permitted, arrange continuity before losing contact or evidence. If contact has ended, use independent sources and mark any conclusions that can no longer be supported.

For each contribution, establish separately who may hold it, learn its contents, use it for the new purpose, transmit it or retain it as evidence. Find the effective time and basis of each change. Who can require a return, give consent or change the terms? What continues under another duty? An obligation to keep evidence need not permit general access. Where duties conflict obtain a competent resolution. Do not assume that ownership of a result carries the right to disclose all its inputs.

#### CONF.2:4.2 - Design the overlap and the separation

Trace any unfinished use and any new use. If work ends, check what remains even without a successor. Include work queued before the change. Check combinations of knowledge that matter for protection, including foreseeable prohibited ones, before, during and after the overlap. Can a participant connect an old observation to the new output? Can a party temporarily acting in two roles learn something neither role alone should reveal? Run [the inference test](https://fpf.tools/CONF.1:4.3) across the transition without resetting anyone's memory. See §5 for a link that survives deletion.

Where the overlap would disclose too much, try a narrower transfer of the capability: a demonstration without the underlying records, a verified finding instead of a source, independent custody with controlled consultation, or a replacement procedure using different inputs. Compare what the successor can actually do with what remains due, including independent checking and contest. An attestation that settles one decision can be insufficient for a later investigation. If an indispensable transfer remains impermissible, obtain new terms or change the work before responsibility moves.

#### CONF.2:4.3 - Separate loss of access from loss of knowledge

Stop uses that are no longer authorised. Determine what should be returned, withdrawn, corrected, destroyed, segregated, retained under restriction or independently recreated. Trace the consequences for copies and derived views through [KCAE.CHANGE §4.5](https://fpf.tools/KCAE.CHANGE:4.5). Test a late delivery, restoration from an earlier state and a request under the former role. Arrange for required evidence to remain available to the right participant. Obtain the appropriate evidence of each measure; mark what cannot be verified.

If some disclosure has occurred, distinguish what was possible to learn, what was learned, what remains uncertain and what further use or spread is still preventable. Reassess each audience separately. A fact known to one partner can remain unknown elsewhere. A missing detail may now complete what was once a harmless account. Preserve necessary evidence of the incident and pursue applicable containment, notification, protective and remedy obligations promptly. Do not wait for proof of actual reading if a duty turns on potential exposure.

#### CONF.2:4.4 - What can still be done?

Find who could take the decisive step with the evidence, authority and means retained. Where someone may contest a decision or finding, start with what they could dispute, even if nobody has objected. Trace it back to the evidence they would need and follow the authorised route from the party entitled to object to whoever can act in time. Check whether that route would reopen unrelated material. A duty to preserve the opportunity to challenge may call for action now. If a demonstration is required, arrange an authorised trial. When action falls due, establish what the responsible party actually does.

Can a former participant still act through the previous arrangement? Check both protection and the work that remains possible. Where permitted, notify those relying on earlier terms of any change in what they can use, in time to revise their plans. Reopen the comparison when the purpose, affiliation, audience or publicly available knowledge changes.

### CONF.2:5 - Archetypal Grounding

A materials partnership changes testing laboratories. The outgoing laboratory knows the order in which two suppliers submitted samples but not their results. The new laboratory has to determine whether the two batches passed and certify a joint pass only if both did. The suppliers were promised that the outgoing laboratory could not link individual readings to them. The joint report lists measurements in submission order without names. The outgoing laboratory will receive it as part of settlement. It could now attribute each reading. The report would defeat the promised confidentiality even if the former sample files were destroyed.

If the retiring laboratory needs only proof that its fees are due, send the contractually sufficient fee finding where it reveals no protected distinction. If a supplier is entitled to challenge the measurements, arrange authorised custody of the underlying evidence and a way for that supplier to check its own result. Confirm that the new laboratory can establish the batch identities and the validity of the test, or arrange a valid new test. If a repeat cannot establish the original state, preserve that limitation in the decision.

If the report already reached the former laboratory, withdrawal cannot establish that the readings remain unknown to it. Check duties towards each supplier and limit onward use. A later release to another audience still needs its own comparison.

### CONF.2:6 - Bias-Annotation

An organisation may count continuity for its own staff while leaving a former participant unable to defend an earlier action. Check both perspectives before removing the source.

### CONF.2:7 - Conformance Checklist

What can be linked across the change? Who has a continuing need and basis? What can still be protected? What must remain possible, what needs demonstrating and what is due now? If work ends, what obligations survive?

### CONF.2:8 - Common Anti-Patterns and How to Avoid Them

**Error: assume a replacement starts afresh.** Check prior affiliations and evidence. **Error: equate closing an account with recovery of secrecy.** Ask which copies, knowledge and obligations survive.

### CONF.2:9 - Consequences

An authorised custodian can preserve a route to challenge without transferring the entire history. Some uses may have to end even when retention is required.

### CONF.2:10 - Rationale

The history of knowledge follows observers. Authority follows the governing relationship. Continuing work depends on what those still responsible can establish and do, even when there is no successor. These three can change at different times.

### CONF.2:11 - SoTA-Echoing

The WIPO *Guide to Trade Secrets and Innovation*, [Part IV](https://www.wipo.int/web-publications/wipo-guide-to-trade-secrets-and-innovation/en/part-iv-trade-secret-management.html) and [Part VI](https://www.wipo.int/web-publications/wipo-guide-to-trade-secrets-and-innovation/en/part-vi-trade-secrets-in-collaborative-innovation.html), covers management, collaboration, background and new contributions, and termination. The [EDPB guidelines on data protection by design and by default](https://www.edpb.europa.eu/system/files/documents/files/file1/edpb_guidelines_201904_dataprotection_by_design_and_by_default_v2.0_en.pdf) address a different interest. Neither determines the actual agreement or applicable law.

### CONF.2:12 - Relations

[A.2.8.RT](https://fpf.tools/A.2.8.RT:4.2) traces changes of position. [A.21.AU](https://fpf.tools/A.21.AU:4.3) addresses enforcement. [C.32.MWA.TR](https://fpf.tools/C.32.MWA.TR:4) follows changes of provider.

### CONF.2:End
