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

What does the undertaking restrict for each participant or observer? Distinguish learning a fact from using, retaining or passing it on. What must each person still be able to establish or do? Trace the work from preparation to the last observable consequence. Try sharing less or moving a task. Check the work and the protection together.

- [Design the arrangement](https://fpf.tools/CONF.1:4) when each disclosure appears justified but their combination could betray a confidence.
- [Change the arrangement](https://fpf.tools/CONF.2:4) when participants, rights or purposes change, or a disclosure may already have occurred.
- For rights without a secrecy question start at [A.2.8.RT](https://fpf.tools/A.2.8.RT:4). For a timely authority check start at [A.21.AU](https://fpf.tools/A.21.AU:4).

# Confidentiality Design DPF Architectural Reference

## CONF.Reference:1 - The work that creates the disclosure

A protected fact may concern a person, a relationship, a method, a plan or the source of a contribution. The observer may be an individual, a service that acts on information or several parties able to combine what they know. Find what would count as disclosure under the actual undertaking. Knowing, using, retaining and passing on information are different acts. A use can be forbidden even if nobody new learns the fact.

Start with what each participant must decide, do, verify or contest. Try the same response in all the situations they cannot yet tell apart ([CONF.1 §4.2](https://fpf.tools/CONF.1:4.2)). Which differences must they be able to detect? Several different sets of distinctions may preserve their options. Follow those distinctions into actions. The party entitled to decide need not be entitled to every underlying fact. A visible decision can nevertheless settle such a fact. [Follow what the observer already knows and can see](https://fpf.tools/CONF.1:4.3). If an observation settles the protected fact, trace it back to the choice that produced it. On transfer [follow the observers across the change](https://fpf.tools/CONF.2:4.1), even when the rules now assign them different roles.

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

**Use this when** the people doing the work need different information or someone could learn a protected fact from what the participants do. Ask what each must distinguish and what their actions together would reveal.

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

Try doing the work with a single response across several situations. Find the actions that meet all obligations and are actually available in each. Keep a common action only if it lies in all the sets. If none does, find out whether an earlier choice created the conflict. Vary the preparation, move the decision or provide an alternative means. If the very result owed to a participant necessarily tells that participant the protected fact, no packaging of that same result can meet both terms. Seek a competent change or decline the incompatible undertaking.

#### CONF.1:4.3 - Try to infer the fact from the whole course

Build the account available to each observer from what they can already know and everything they may see in order: who prepares, receives or hands over the work, what is requested, the answer, the absence or timing of a reply, observable actions and their consequences. Include what an observer can request next in response. A silence excludes only what would have made a signal observable by then.

For a finite comparison, start with possible histories consistent with prior knowledge and the actual rules of the arrangement. Keep the histories that could give that observer the whole account so far. At each new observation extend each surviving history through possible intervening events and remove incompatible continuations. Retain the link to earlier facts even if their current values have changed. If none survives, revisit the evidence and assumptions. Do not join fragments from incompatible histories to invent an alternative explanation.

For each reachable account at each protected time, inspect the protected answers still possible. If a forbidden conclusion follows, find the first observation that eliminates its last alternative. Trace that observation back to the decision that made it necessary. If specific cases must look alike, compare those cases directly, even if some third explanation survives. Check [what the first request reveals](https://fpf.tools/D.7:4.3). For simultaneous and successive decisions, [D.7 §4.5](https://fpf.tools/D.7:4.5) tests one workable set of choices for all participants.

#### CONF.1:4.4 - Change what the work reveals

Try withholding a distinction, grouping outputs, changing the visible preparation, moving an operation inside an authorised setting or separating tasks where separation can be maintained. Retest the work including evidence and challenge. Rerun the inference from the start under the new rules: a newly predictable action can reveal the very distinction removed from the message.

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

Act on urgent duties at once. Start at the last justified arrangement if known. Otherwise reconstruct the courses still possible from authorised evidence and protect against the unresolved ones. Follow each protected distinction into results, decisions, knowledge acquired by people, derived material, shared equipment and records kept elsewhere. Include what participants brought with them, what they produced together and what they must give back. Work back from any continuing task or accountability: what must be understood, verified, reproduced or challenged after the handover? Identify who could still supply it. If permitted, arrange continuity before losing contact or evidence. If contact has ended, use independent sources and mark any conclusions that can no longer be supported.

For each contribution, establish separately who may hold it, learn its contents, use it for the new purpose, transmit it or retain it as evidence. Find the effective time and basis of each change. Who can require a return, give consent or change the terms? What continues under another duty? An obligation to keep evidence need not permit general access. Where duties conflict obtain a competent resolution. Do not assume that ownership of a result carries the right to disclose all its inputs.

#### CONF.2:4.2 - Design the overlap and the separation

Trace any unfinished use and any new use. If work ends, check what remains even without a successor. Include work queued before the change. Check combinations of knowledge that matter for protection, including foreseeable prohibited ones, before, during and after the overlap. Can a participant connect an old observation to the new output? Can a party temporarily acting in two roles learn something neither role alone should reveal? Run [the inference test](https://fpf.tools/CONF.1:4.3) across the transition without resetting anyone's memory. See §5 for a link that survives deletion.

Where the overlap would disclose too much, try a narrower transfer of the capability: a demonstration without the underlying records, a verified finding instead of a source, independent custody with controlled consultation, or a replacement procedure using different inputs. Compare what the successor can actually do with what remains due, including independent checking and contest. An attestation that settles one decision can be insufficient for a later investigation. If an indispensable transfer remains impermissible, obtain new terms or change the work before responsibility moves.

#### CONF.2:4.3 - Separate loss of access from loss of knowledge

Stop uses that are no longer authorised. Determine what should be returned, withdrawn, corrected, destroyed, segregated, retained under restriction or independently recreated. Trace the consequences for copies and derived views through [KCAE.CHANGE §4.5](https://fpf.tools/KCAE.CHANGE:4.5). Test a late delivery, restoration from an earlier state and a request under the former role. Arrange for required evidence to remain available to the right participant. Obtain the appropriate evidence of each measure; mark what cannot be verified.

If some disclosure has occurred, distinguish what was possible to learn, what was learned, what remains uncertain and what further use or spread is still preventable. Reassess each audience separately. A fact known to one partner can remain unknown elsewhere. A missing detail may now complete what was once a harmless account. Preserve necessary evidence of the incident and pursue applicable containment, notification, protective and remedy obligations promptly. Do not wait for proof of actual reading if a duty turns on potential exposure.

#### CONF.2:4.4 - What can still be done?

Find who could take the decisive step with the evidence, authority and means retained. Where someone may contest a decision or finding, start with what they could dispute, even if nobody has objected. Trace it back to the evidence they would need and follow the authorised route from the person entitled to object to whoever can act in time. Check whether that route would reopen unrelated material. A duty to preserve the opportunity to challenge may call for action now. If a demonstration is required, arrange an authorised trial. When action falls due, establish what the responsible party actually does.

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
