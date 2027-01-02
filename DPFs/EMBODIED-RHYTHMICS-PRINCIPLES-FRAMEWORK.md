# Embodied Rhythmics Principles Framework

**DocID:** `RHY` within **FPF Library**.

> A pattern language for recognizing, representing, shaping, performing, learning and observing rhythmic relations.

- **Author:** Anatoly Levenchuk, with AI-assisted development and review
- **Edition date:** 22 November 2026 · [Edition and reuse](#edition-and-reuse)
- **License:** © 2026 Anatoly Levenchuk. Original framework text: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Third-party material retains its own terms.

Start with your question and the rhythmic work it concerns. It may concern a past take, a planned passage or a way of arranging a class of performances. The Table of Contents locates the Methods, the Readme shows how they can work together, and the Architectural Reference explains their conditions, sources and why they are organized this way. Cite RHY and the relevant Method or Reference section. The Parts group related Methods for reading.

Find this framework in the [FPF Library DPF catalogue](https://github.com/ailev/FPF/tree/main/DPFs).

# Table of Contents

## Public units

| Unit | Title | Use |
| --- | --- | --- |
| Readme | [Embodied Rhythmics Principles Framework Readme](#embodied-rhythmics-principles-framework-readme) | Choose a direct entry or a connected use. |
| Architectural Reference | [Embodied Rhythmics Principles Framework Architectural Reference](#embodied-rhythmics-principles-framework-architectural-reference) | Understand the language, prerequisites, shared examples and limits. |
| RHY.Reference:1 | [Problem frame - Work with performed rhythm](#rhyreference1---problem-frame---work-with-performed-rhythm) |  |
| RHY.Reference:2 | [Problem - The useful relation disappears between descriptions and actions](#rhyreference2---problem---the-useful-relation-disappears-between-descriptions-and-actions) |  |
| RHY.Reference:3 | [Forces - Preserve the relation at an affordable cost](#rhyreference3---forces---preserve-the-relation-at-an-affordable-cost) |  |
| RHY.Reference:4 | [Solution - Connect the contributions through their results](#rhyreference4---solution---connect-the-contributions-through-their-results) |  |
| RHY.Reference:5 | [Archetypal Grounding - Connected uses and consequential returns](#rhyreference5---archetypal-grounding---connected-uses-and-consequential-returns) |  |
| RHY.Reference:5.1 | [An ornament interrupts a partnered figure](#rhyreference51---an-ornament-interrupts-a-partnered-figure) |  |
| RHY.Reference:5.2 | [A syllable sheet survives, but a phrase does not](#rhyreference52---a-syllable-sheet-survives-but-a-phrase-does-not) |  |
| RHY.Reference:5.3 | [More appearances do not yet explain a practice's future](#rhyreference53---more-appearances-do-not-yet-explain-a-practices-future) |  |
| RHY.Reference:6 | [Bias-Annotation - What the examples and sources do not travel with](#rhyreference6---bias-annotation---what-the-examples-and-sources-do-not-travel-with) |  |
| RHY.Reference:7 | [Conformance Checklist - Check the combination that is being used](#rhyreference7---conformance-checklist---check-the-combination-that-is-being-used) |  |
| RHY.Reference:8 | [Common Anti-Patterns and How to Avoid Them](#rhyreference8---common-anti-patterns-and-how-to-avoid-them) |  |
| RHY.Reference:9 | [Consequences - Useful corrections with bounded conclusions](#rhyreference9---consequences---useful-corrections-with-bounded-conclusions) |  |
| RHY.Reference:10 | [Architectural Rationale - Why the methods are divided this way](#rhyreference10---architectural-rationale---why-the-methods-are-divided-this-way) |  |
| RHY.Reference:11 | [SoTA-Echoing - Source contributions and their limits](#rhyreference11---sota-echoing---source-contributions-and-their-limits) |  |
| RHY.Reference:12 | [Relations, source return and renewal](#rhyreference12---relations-source-return-and-renewal) |  |
| Edition | [RHY.Edition - Edition and reuse](#edition-and-reuse) | Cite, adapt and return to this publication. |

## Part I - Find and shape the rhythmic relation

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| 1 | [RHY.1 - Locate the Rhythmic Difficulty in a Performed Activity](#rhy1---locate-the-rhythmic-difficulty-in-a-performed-activity) | Stable | pulse; accent; timing complaint. Where does the difficulty occur, and what could address it? Why did we miss the entrance at the right tempo? | A recognizable performed activity; RHY.2–.4 when the contrast exposes their question. |
| 2 | [RHY.2 - Select the Changes and Relations Needed to Understand a Rhythm](#rhy2---select-the-changes-and-relations-needed-to-understand-a-rhythm) | Stable | onset; duration; movement; grouping. Which changes and relations must the account preserve? | The receiving rhythmic question; FPF A.22 for selecting a structure. |
| 3 | [RHY.3 - Shape Rhythmic Articulation while Preserving Needed Continuity](#rhy3---shape-rhythmic-articulation-while-preserving-needed-continuity) | Stable | continuous motion; sustain; accent. How can an articulation retain the continuing contribution? | RHY.2 when the needed contribution is unclear; relevant performing technique. |
| 4 | [RHY.4 - Distinguish and Align Timing Events in Rhythmic Performance](#rhy4---distinguish-and-align-timing-events-in-rhythmic-performance) | Stable | perceptual center (P-center); attack; weight arrival; partner cue. Which events and timing relation does this task need? | RHY.2 for the selected events; RHY.10 when shared correction is needed. |

## Part II - Represent, compare and vary

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| 1 | [RHY.5 - Choose a Rhythmic Representation for the Intended Work](#rhy5---choose-a-rhythmic-representation-for-the-intended-work) | Stable | syllables; gesture; score; drum stroke. Which representation supports the intended operation? | An intended use and interpreting convention. Use Notational Engineering for general representation work. |
| 2 | [RHY.6 - Translate a Rhythm without Erasing Needed Distinctions](#rhy6---translate-a-rhythm-without-erasing-needed-distinctions) | Stable | translation; duration; rest; cycle phase. Which distinctions survive translation? Can the player make a suitable choice with the information available before entry? | RHY.5 or an existing representation. Recover a missing distinction from an available source, or state the limit. |
| 3 | [RHY.7 - Characterize and Compare Rhythmic Structures for a Stated Question](#rhy7---characterize-and-compare-rhythmic-structures-for-a-stated-question) | Stable | intervals; complexity; similarity; comparison. Which difference matters to the comparison or decision? | RHY.2/.5 for the compared structures; observation where the claim concerns response. |
| 4 | [RHY.8 - Specify and Transform Performable Rhythmic Variants](#rhy8---specify-and-transform-performable-rhythmic-variants) | Stable | variation; transformation; feasibility. How can a variant preserve what the performance needs? | RHY.2/.7 when structure or comparison is unresolved; RHY.9 for its performing arrangement. |

## Part III - Arrange and coordinate performance

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| 1 | [RHY.9 - Arrange Rhythmic Actions and Timing Cues](#rhy9---arrange-rhythmic-actions-and-timing-cues) | Stable | performer; instrument; cue; action allocation. How can rhythmic actions and timely, usable cues coexist? How early must my partner recognise the change (§4.3)? | Available actions; MDPE.3 when the whole music-or-dance configuration needs change. |
| 2 | [RHY.10 - Establish a Shared Rhythmic Reference and Coordinate Phase, Tempo, and Correction](#rhy10---establish-a-shared-rhythmic-reference-and-coordinate-phase-tempo-and-correction) | Stable | shared reference; phase; tempo; correction. How do we establish and regain coordination? Who should adjust after a gap, and by how much (§4.3)? | RHY.4/.9 when timing events or contributions are unresolved. |
| 3 | [RHY.11 - Coordinate Simultaneous Rhythmic Layers](#rhy11---coordinate-simultaneous-rhythmic-layers) | Stable | simultaneous layers; voice and gesture; interference. How can contributions continue together? Where can I place an accent so the answer comes through? How far can I move it and still keep the pulse (§4.4.1)? | RHY.9/.10 for allocation and reference; separate constituent capability when required. |

## Part IV - Practise, test and observe

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| 1 | [RHY.12 - Develop Rhythmic Capability through Representative Practice](#rhy12---develop-rhythmic-capability-through-representative-practice) | Stable | representative practice; whole phrase; balance; assistance. What practice addresses this failure? How can the learner choose an accent or a cue before I suggest one? | Human performing technique; HCD.6/.9/.10 when task, feedback or practice schedule needs design. |
| 2 | [RHY.13 - Test Transfer, Retention, and Support Dependence of Rhythmic Capability](#rhy13---test-transfer-retention-and-support-dependence-of-rhythmic-capability) | Stable | transfer; retention; support dependence. What did the performer, device or group contribute? Could one fixed timing pass the test (§4.2)? Which earlier and later performances support transfer, retention or a change in capability? | An adequately specified task and available comparison; HCD.12/.13 for human probe design. |
| 3 | [RHY.14 - Observe and Compare Rhythmic Performance and Response](#rhy14---observe-and-compare-rhythmic-performance-and-response) | Stable | observation; matching; omission; movement; response. What does the available observation establish? How accurate must the recording be to settle the accent’s position (§4.2)? | The observation or decision needed. Use FPF C.16 and A.19.CPM for measurement and comparison conditions. |

# Embodied Rhythmics Principles Framework Readme

## Practical entries

Bring a question from your own rhythmic work. The following cases offer starting points. Use the Table of Contents for a different action, difficulty or result.

What part of the passage does the next performance, explanation or decision depend on? Identify who or what will use the result and in what form. A bandleader choosing tonight's take may need only the timing of the ending. To reproduce a held note, a sequencer also needs its release time in a form it can read. A player asked to cue the ending needs to know who can see the cue in time to act. For a lesson, identify which choice the learner must make and what the score, teacher or partner may supply. You can work directly or ask an agent for an analysis in your own terms or help with a correction. Trace each proposed cue or release to what the performer could use in time, including what a partner could feel through contact. If the agent chose a timing the score leaves open, treat it as an arrangement to consider. A short demonstration can communicate a rhythmic relation that a label leaves unclear.

**We kept the tempo and still missed the entrance.** Which entrance did each of us mean? Compare the [place in the phrase and the intended offset](#rhy1042---distinguish-placement-pace-and-grouping-before-correcting) before adjusting the pace. If we agree on the place, [what could each of us still change when we recognised it](#rhy943---make-the-information-usable-before-the-dependent-action)? Follow the movement through the next sound or transfer of weight. [Try the repair with both parts going](#rhyreference4---solution---connect-the-contributions-through-their-results).

### RHY-DIRECT-01 — Recover a duration lost in a change of notation

- **Situation:** A syllable string retains the attacks from a score, but the performer cannot tell when to stop the sound.
- **Question:** What information must accompany the string for this use?
- **First useful result or blocker:** A translation or timed demonstration that conveys a prescribed duration, a way for the player to choose the release and cue the others if needed, or a finding that the required timing or permission to choose is unclear.
- **Start with:** RHY.6, using the source score or performance and the receiving convention.
- **Stop or return:** Use the translation when it preserves the relation needed for the operation. If the string leaves the release open, check what this player may choose. For a prescribed release, find what tells them when to stop or report what is missing. For a free choice, check what the other players need in time to follow it.

### Practical-Use Cards

These cases connect several Methods. Start where the work needs a contribution, and use results already established under suitable conditions.

#### RHY-CARD-01 — Make a variation work with a partner

- **Situation:** An ornament is easy alone but makes the next shared movement fail.
- **Question:** What must change while retaining the passage the pair wants?
- **First useful result or blocker:** A finding about the relation that failed, a suitable correction to try, or a performing contribution that is still missing.
- **Working reminder:** Follow the missed transition back to the movement and cue on which the partner depends. Preserve the other actions needed in the figure. An existing observation of the pair can settle whether their change worked. If you need to know who responded to whom, look at each partner in turn. What cues were available to them in time? What did they do in that passage? Could a shared count alone account for it?
- **Start with:** RHY.1–.4 for the contrast and relation; RHY.8–.11 for a changed variant, allocation, reference or simultaneous combination.
- **Stop or return:** Keep a usable variant under the conditions in which it worked. Use RHY.12 for a human capability the performer needs to develop and RHY.14 to assess what an observation establishes. If the tempo, passage or partner changes, check whether the change affects a result on which you rely.

#### RHY-CARD-02 — Turn a supported exercise into an available capability

- **Situation:** A learner succeeds with counting, a gesture or a simplified movement but fails in the intended performance.
- **Question:** Which relation or constituent capability is missing, and which support still matters?
- **First useful result or blocker:** A finding about performance with the relevant support or without it, a representative exercise and attempt addressing the missing relation, or a prerequisite for other instruction.
- **Working reminder:** Identify what the learner is to read, execute or choose. Supply the phrase and support the task requires. If the learner must choose an accent, a cue or a way to observe the difficulty, check what the choice of material already gives away. For a judgement about the learner’s own choice, use an earlier attempt with the relevant support or, if needed, listen or watch before showing a solution. If the choice itself needs teaching, [compare different ways to bring out the phrase](#rhy11441---keep-a-common-time-while-allowing-different-actions). Practise the relation in the whole action and identify who supplied each contribution in the observed performance.
- **Start with:** RHY.2/.5/.6 for the task information, RHY.12 for practice and RHY.13 for the particular transfer, retention or support question.
- **Stop or return:** A suitable earlier performance can already support the intended assignment, including one with the same responsive partner. If the passage requires a technique the performer lacks, establish how they can acquire it with the support available. Obtain qualified instruction when its technical or physical demands call for it. For a claim about transfer, recover what the learner did under the earlier conditions and what carried into the changed task. To establish a gain, compare what that person could do earlier and later with the relevant support. A claim that particular lessons produced the gain needs grounds for their contribution.

#### RHY-CARD-03 — Make a rhythmic practice available to its next users

- **Situation:** A recording or syllable sheet survives, but another group cannot obtain the intended way of performing or varying the phrase.
- **Question:** What must remain available for this passage, and what can the receiving group already use?
- **First useful result or blocker:** A usable receiving arrangement, an identified missing contribution or a bounded dependence on help.
- **Working reminder:** Follow a mark or sound to what the next player must do. If the syllables leave the release open, use the instructions or an account of the practice to tell whether the player may choose. For a specified release, find a source that conveys it (§5.2 of the Architectural Reference). Make the way of performing it and any needed help available to the receiving group. For provision, check that the group can obtain the timing information, cues and help the passage requires. When the question concerns a performance, establish what the group played and what support it used. Plan continuation when the case requires it.
- **Start with:** RHY.2/.5/.6 and FPF C.36.RP; for music and dance use MDPE.17–.19, with RHY.9–.13 for the relevant performing and learning contribution.
- **Stop or return:** For a request to make the practice available, report what the next users can obtain and under what conditions. A claim about performance, retention or cultural continuation needs evidence of that result. If asked to restore access, address the obstacle to obtaining or using the carrier, instruction, technique or receiving arrangement.

#### RHY-CARD-04 — Respond to a changing rhythmic practice

- **Situation:** One variant is appearing more often, and someone proposes changing what performers learn or preserve.
- **Question:** What has changed in the observed practice? Which possible development matters to the proposed teaching or preservation decision?
- **First useful result or blocker:** A finding about the observed change, or a material limit on what the evidence establishes. When a choice is requested, return the grounded recommendation or authorized decision to keep, change or preserve alternatives. If uncertainty prevents the choice, identify what remains unresolved.
- **Working reminder:** Identify the performers and occasions the claim covers. Distinguish variants by what changes in the phrase. Check which performances could enter the record. Could a change in opportunities to perform or be heard explain the counts? For a teaching choice, compare what each variant lets the group do in the passages it needs. Weigh the value of further inquiry against its cost.
- **Start with:** MDPE.20 for musical or dance development; RHY.2/.7/.8 for structures and variants, RHY.9–.14 for the performance or response that the decision needs.
- **Stop or return:** The group may have grounds for its choice while the population mechanism remains unknown. Reconsider the affected conclusion when the population, observation conditions, performing constraint or purpose changes. For a cultural claim outside music and dance, use an appropriate method and evidence for that field.

# Embodied Rhythmics Principles Framework Architectural Reference

## RHY.Reference:1 - Problem frame - Work with performed rhythm

Use these Methods to work with attacks, rests, sustained sound or movement, accent, timing, grouping, a shared reference and other rhythmic relations. Identify what the work requires, such as recognizing a relation, representing or varying it, performing it, teaching it or describing what happened. The intended use determines which details matter.

Use knowledge of the activity sufficient to recognize the passage and judge the result, or obtain the contribution you need from a qualified source. Explaining a phrase, developing a bodily action and evaluating a robot’s timing require different preparation. Use the relevant performing, engineering or statistical expertise when the question depends on it.

Begin with the available material and its intended use. Retain a familiar correction that already works. When it is a reasonable candidate for the passage, try it directly if the result is not yet known. If you are unsure what to try, follow the passage to the point where a performer or listener needs a cue, a movement or a sound. What can they actually use there? Use RHY.1 §§4.1–3 to try competing explanations of a difficulty. Compare corrections, representations or contributing Methods where they could affect the result.

## RHY.Reference:2 - Problem - The useful relation disappears between descriptions and actions

A person can count a figure and place the feet on the count while the partner still cannot use its timing. A syllable string can preserve attacks while losing sustain and rest. A mathematically clear variant may require a movement the performer cannot yet execute. A successful assisted attempt may cease to work when the assistance disappears.

Different failures call for different work. A representation has to preserve what its user needs. An arrangement must supply the actions and cues required together. A learning task must develop the relevant contribution and return it to the intended whole. An observation must cover the result or distinguish the alternatives in question. Address the missing relation and keep the results that remain supported.

A surviving description raises a further question when someone needs the practice. Can the next user or group obtain and perform the work after the original performer or teacher becomes unavailable? Use the relevant Methods for transmission and continuation to answer that question.

## RHY.Reference:3 - Forces - Preserve the relation at an affordable cost

| What to balance | Choice it creates |
| --- | --- |
| A manageable representation and a usable performance | An onset list makes some comparisons easy; duration, movement or another reference must remain available when the operation depends on it. |
| A clear articulation and a continuing contribution | Making an accent stronger can interrupt the sound, movement or contact which the rest of the performance needs. |
| A convenient timing measure and the participant's task | The detected attack, felt arrival and partner-readable cue can call for different corrections. |
| Practicable exercise and the intended whole | Removing a difficult constituent can permit practice while also removing the relation that had to be learned. |
| A trustworthy conclusion and limited time | An existing observation may answer the question. Claims about transfer, retention or a wider population can require evidence from other conditions. |
| Shared cultural access and distinctive practice | An easily copied carrier can erase a distinction or embodied technique that makes the practice useful. |

Use the tensions that bear on the observation, correction or other result you need. Obtain further evidence when its value warrants the work.

## RHY.Reference:4 - Solution - Connect the contributions through their results

The fourteen Methods can be used separately or together. Their order in a case depends on the results the work requires. Return to an earlier question if a contribution is missing or its grounds have changed.

Before dividing up the passage, ask what the recipient needs to establish, accept, change, explain or learn to choose. Follow the player's action out to the phrase, partner or ensemble whose result matters. Then work inward. Which permitted change in a gesture, response, arrangement or source of timing could change the finding or choice? Include those contributors and their relations. Two players may owe a joint release while each follows a separate cue from the same clock. Keep the relation between their releases even when neither follows the other. For a commission to teach someone to arrange the release, establish which design choices are theirs. They might select the sources of timing, or devise a gesture that gives both players timely access to a common click already prescribed. For practice in choosing, leave those choices open in the passage they will arrange. If assessing what they can choose before help, use work from before they saw the solution. In a duet, the score may allow a backing track to supply the pulse or require one player to produce it. The playing method specifies what the passage requires. For a proposed arrangement, identify who will perform each action and what equipment or recorded material they can use. For an actual performance, establish who acted and what they used. Two tracks in a recording may document different takes. Check which performances belong to the occasion in question before using them together.

Hold the question fixed while choosing what to keep in the account. Suppose the bandleader will accept a take if the gap between the two releases is at most half a beat. A qualified report that the gap was at most a quarter of a beat settles that decision. A report saying only that it was under one beat also permits a three-quarter-beat gap. Seek a more discriminating observation if acceptance depends on it. Now suppose the next assignment is to follow a change initiated by the other player. Equal release times fit both following the same count and one responding to the other's cue. Follow the cue to the player who could use it, and the response back to the joint passage. Stop when the distinctions still open leave the requested finding, action and explanation intact. Counting more layers or using a finer time grid helps only when it recovers a distinction needed there.

Use RHY.1 to locate the difficulty and RHY.2 to identify the changes or relations needed to explain it. Use RHY.3 to coordinate articulation with an action that must continue and RHY.4 for timing events relevant to the task. In a rehearsal, these distinctions can turn “make it clearer” into a correction the performer can try.

Use RHY.5 to choose a representation and RHY.6 to translate it while preserving the distinctions needed later. RHY.7 supports a comparison and RHY.8 the construction of a variant that retains the required relations and conditions of feasibility. A drawing or numerical result may answer a structural question. For a claim about real performance or response, use relevant observations.

Use RHY.9 to allocate actions and timing cues. Use RHY.10 for a shared reference or correction and RHY.11 when layers must continue together. Establish which contributing techniques are available. A missing action requires different work from misalignment between two actions the performers can already carry out.

**Where would an accent help?** Sing or move through the end of one part and the start of the next. What already stands out? In movement, trace where the effort builds or eases. If a particular touch is required, keep it and find when it is possible. When you can choose the place, [try bringing out the close while leaving room for the reply](#rhy11441---keep-a-common-time-while-allowing-different-actions). Watch, listen or feel for the difference through the next entrance. If someone must act on the accent, check when they can recognise it.

**What would the next entrance cost the preceding part?** Start with the sound, contact or change of support the other performer needs. When could it work in the phrase and still leave time to recover? Would either edge count? From each usable time work back through the movements that could produce it. For each, find what the performer must already have done and what they can still change. The end of one action is the starting condition for the next. At a shared instant the player needs one position, direction of travel and distribution of support that serve both. A hand can be on time yet moving away from where the next stroke must begin.

If the choice depends on a partner, go back along the other part too. When can the partner tell which entrance to signal? Can the player pick up the difference [before the movements must diverge](#rhy11441---keep-a-common-time-while-allowing-different-actions)? If they cannot, try a preparation that leaves both entries open, move the information earlier or give the cue to someone who can already tell. Then follow the change forward. Does the cue still reach everyone who needs it? Can they keep their own parts going and meet again? For a free phrase the next meeting may be the release.

**Which part of the work can change?** A new division of the parts can solve tonight’s entrance. If the same person has to learn both parts, use that division to practise the overlap and then put the parts back together. For a correction the performer cannot yet make in motion, [find what they can notice in time and which movement they can deliberately change](https://fpf.tools/SOM.1:4.3). When the choreographer can change the phrase, [try another way of showing the relation](https://fpf.tools/MDPE.29:4.2). A smoother transition may take away the turn of the hand that told a partner to come in. Restore the cue or change how the pair meets before relying on the new phrase.

Use RHY.12 to develop a human rhythmic capability through representative practice. Use RHY.13 to examine a claim about transfer, retention or support dependence for a person, a technical performer or an equipped arrangement. Use RHY.14 to obtain, interpret or compare observations of performance and response. A controller that needs development calls for its engineering or training Method.

| Available result | Next use when needed | Return when the result is insufficient |
| --- | --- | --- |
| A localized difficulty and selected relation | Choose a correction, representation or variant through RHY.3–.8 | Return to the actual passage if the description hides a consequential change. |
| A represented or transformed rhythm | Arrange its actions and cues through RHY.9 | Recover a prescribed duration, reference or technique where needed. If the music leaves a choice open, establish who chooses and whether the partners can act on it in time. |
| Available actions and an identified relation between them | Coordinate reference and layers through RHY.10/.11. A record of the joint passage may already establish the contribution required of a particular performer. | Reconsider the arrangement or develop the contribution the evidence shows to be missing. A solo test of mutual adjustment removes its responsive partner. |
| A successful exercise | Use RHY.12 to restore the intended performance when needed. Use RHY.13 to assess performance under a changed condition. | Preserve the narrower success. If the full performance fails, examine which differences could explain it. |
| A performance or reported response | Use RHY.14 to establish what was observed and what it supports for rehearsal, design, teaching or a report. | Correct an observation condition if it matters and the correction is attainable, or state what remains unknown. |
| A usable rhythmic way of working | Use C.36.RP and, in music or dance, MDPE.17–.20 when the task requires another user to obtain the practice, an account of its continuation or a forecast. | Identify a limit on receipt, continuation or forecasting. Address it when the requested work calls for a repair and the affected conditions can be changed. |

During rehearsal, identify the relation the next action needs. Restore any missing contribution. Return to the passage to check the correction.

## RHY.Reference:5 - Archetypal Grounding - Connected uses and consequential returns

The following cases stipulate their observations to illustrate the conclusions that can be drawn from them.

### RHY.Reference:5.1 - An ornament interrupts a partnered figure

A foot ornament lands on the count, yet a partner misses the next transition. With RHY.1 the pair finds a break in the continuing motion the partner reads.

Distinguish the contact, the continuing motion and the cue the partner reads (RHY.2). At the same tempo, compare the weight transfer with and without the ornament. Try a smaller ornament. If the accent vanishes before the transfer recovers, change how the accent is made or who supplies it (RHY.3, RHY.8). Check when the partner can see and use that preparation (RHY.4, RHY.9). RHY.10 and RHY.11 connect the shared reference to the actions that must continue together.

If the change preserves the accent and continuing motion and the partner now makes the transition, retain the change for this pair and tempo. That can suffice for their booking. For a substitute or a faster passage, check whether motion, recovery and timely use of the cue remain possible (RHY.13). Suppose instead that the next transition also succeeds when the partner cannot see the ornament. That leaves the pair a usable version with the view blocked. To find out whether the partner followed the visible movement in the first take, return to [what guided that particular entry](#rhy944---try-the-receiving-relation-while-the-passage-continues).

In a turning figure the dancer instead loses balance despite sufficient strength and recall. Balancing is part of turning, itself part of performing the figure together. A reduced turn offers narrower practice. Obtain balance instruction and restore the turn within the partnered figure (RHY.12). The corrected ornament remains usable.

### RHY.Reference:5.2 - A syllable sheet survives, but a phrase does not

A syllable sheet marks only the start of each two-second cycle. The recording reveals a one-second sound followed by a one-second rest. Beat gestures locate the pulse. Make the release recoverable from a recording, score or demonstration (RHY.2, RHY.5, RHY.6).

If the group hears the release but needs to see how to coordinate it with the gesture, arrange a demonstration (C.36.RP). If the available record suffices, go straight to performance (MDPE.17). Allocate voice and shared reference (RHY.9–.10) and practise sustain and release (RHY.12).

Reproducing and varying the phrase without the demonstrator establishes performance with the remaining support. Later retention needs evidence over time (RHY.13). The recording documents this realisation. Use historical evidence for lineage (MDPE.18).

The performance can qualify the group for rehearsal. If leading calls for inventing a variation, establish who devised it and what the teacher or score supplied. If choosing among available variations suffices, establish who made that choice. Compare the first proposal or selection with the material and help available then. If you have only the finished performance, you may still lack evidence of who proposed or selected the variation.

For continuation use MDPE.19. Can the later players recover and perform the phrase in time from a score, recording or available demonstrator? Arrange separately promised or necessary teaching and rehearsal. Reassess if the provider changes. One group’s success leaves population-wide continuation open.

### RHY.Reference:5.3 - More appearances do not yet explain a practice's future

Suppose a dance group is considering whether to replace a familiar variation with one seen more often in recent videos. It uses MDPE.20 to ask what its next teaching programme should retain. With RHY.2 and RHY.7, it distinguishes the variants by the relation used in the figure. It has adequate demonstrations of both.

The new variation works well in a stationary passage. The earlier variation gives the group a readable transition into travel. The recent videos concentrate on stationary passages. More appearances could reflect changes in performance opportunities, selection for recording or both. They leave the comparative value in other passages and the wider cultural trend open.

Using RHY.8 and RHY.9, the group arranges each variant for the passage it serves and teaches the difference. The demonstrated local uses support that decision. If a later question concerns loss of the familiar practice, use MDPE.19 to examine access to the method and its use by recipients. Counts of visible clips answer a different question.

## RHY.Reference:6 - Bias-Annotation - What the examples and sources do not travel with

Much of the detailed source material concerns music and dance. The rhythmic operations also apply to performance with instruments, robots and other embodied systems when the relevant relation and criterion fit. Use a demonstrated technique, perceptual result or learning effect within the population, apparatus and task its evidence covers. Justify an extension on its own grounds.

An onset list and a finite cycle can make a calculation manageable. For an onset question, the representation can omit sustained sound or movement. If the result depends on how those develop, keep that information in the representation or obtain it from another source.

For human practice in RHY.12, ensure that the learner can obtain the needed instruction and attempt a manageable part of the movement. For cultural transmission and forecasting in music and dance, the cases use MDPE.17–.20. Claims in other fields require grounds appropriate to the practice and population concerned.

## RHY.Reference:7 - Conformance Checklist - Check the combination that is being used

- Can the participants identify the passage and the relation the question concerns?
- What can the intended user recover from the representation, conventions and cues available in time? For an instruction, compare the performances it allows with those the passage calls for (RHY.6 §§4.3–4). Which choices must stay open? Which missing distinctions can a companion source supply in time? What can the available material establish?
- Are the required actions, cues and constituent capabilities available together under the conditions of the whole?
- If learning is at issue, which choice belongs to the learner, what may the teacher or partner supply, and where can the learner make that choice in the intended performance?
- Does the conclusion preserve the task input, assistance, observing procedure and conditions that supported it?
- Would another observation improve the requested finding or decision enough to justify the work?
- When another participant must continue the practice, can that participant obtain and use the needed contribution?

Use the questions relevant to the task. Reuse an adequate result while its evidence and conditions still apply.

## RHY.Reference:8 - Common Anti-Patterns and How to Avoid Them

| Consequential mistake | Practical correction |
| --- | --- |
| Tighten timing because the contact is measurable, although the partner needs a different cue. | Compare the receiving timing events through RHY.4 before choosing a correction. |
| Treat an onset-only string as complete instructions for sustain and rest. | Use RHY.5 or RHY.6 to recover the duration or release from a source that carries it. Judge interpretation of the required duration only when the task supplies it. An explicit recall task can instead ask for a pattern the performer received earlier. |
| Credit a simplified exercise as performance of the original figure. | Retain what the exercise establishes under its own conditions. Use RHY.12 if the missing relation needs practice and RHY.13 when changed-condition evidence is needed. |
| Discard unmatched events and report average timing error as a complete performance. | Use RHY.14 to report omissions, additions and ambiguous matches separately from timing error for matched events. |
| Call a frequent or geometrically central rhythm a future cultural attractor. | Use MDPE.20 to assess a proposed mechanism and the evidence relevant to the cultural question. Use RHY to identify which variants or performances are being compared. |

## RHY.Reference:9 - Consequences - Useful corrections with bounded conclusions

A local finding can support a specific correction, such as changing a cue, recovering a duration, restoring continuing movement, revising an arrangement or developing a missing action. Keep the contributions that still work. Use a calculation or representation for the operation it supports and an observation of practice for a claim about performance.

Examining the relevant relation takes attention and may require a demonstration or comparison. A stronger claim can require specialist technique, sensing or research. Identify the contribution needed and whether it can be obtained under the working conditions.

The result can be an action ready to use, a bounded finding or a specific obstacle. Further inquiry is warranted when it could supply a result the task still needs at an acceptable cost.

## RHY.Reference:10 - Architectural Rationale - Why the methods are divided this way

A notation system can support several operations, and the same operation can use different systems. Organizing the repertoire by system would repeat those operations. An onset representation makes some comparisons easy. In brush playing, sustained sound and continuous movement, what happens between events can matter. Choose a representation for the relation its user needs. Distinguish constructing or interpreting it from performing the passage.

Assigning actions and cues defines an arrangement. A shared reference lets performers adjust their timing, while joint performance shows whether contrasting layers coexist and the passage can continue. Examine the constituent technique when the required action is unavailable. Designing practice, testing a capability and reporting an observation each answer a different question. Use their results together where the task depends on the connection.

Use Notational Engineering for general representation design, human-development Methods for learning tasks, practice and assessment, and Music and Dance Practice Engineering for broader performance arrangements and cultural work. Use RHY for the rhythmic relation that those tasks require.

The number of rhythmic layers, the duration examined and the composition of the Work answer different questions. A live player's sweep can sustain both pulse and sound while an accent comes from the other hand. A jointly played passage can also use pulse supplied by an outside recording. Determine which operations the performing method assigns to each player and which outside results it uses. For a past take, establish which actions actually contributed to it. A description of the whole take can be very detailed or preserve just the common ending. Choose its distinctions for the same receiving question. A Method can specialize another, use its guidance or consume its result.

Check whether an available method or a combination supplies the result a recurring rhythmic operation needs under its conditions. When the operation has its own useful result and the existing repertoire leaves it unavailable, that gap warrants developing a method for it.

## RHY.Reference:11 - SoTA-Echoing - Source contributions and their limits

Which distinctions come from the practice of performance? Which claims require observations of performers or listeners?

Toussaint describes geometric structures and transformations of rhythms. Gjerdingen’s work on smooth rhythms gives the historical reason to examine the continuous course as well as sharply marked events. Retain the discrete relation, the continuous course or both when the performance question needs them.

Cha’s [Takadimi reconsidered](https://doi.org/10.1177/0305735614528063) identifies information about the implicit beat, duration and rest that a performer may need to recover. The [original Takadimi account](https://www.takadimi.net/documents/TakadimiArticle.pdf), conducting proposals and Nelson’s *Solkattu Manual* give different ways to connect syllables, movement, phrase and reference. Choose among them for the intended work. A claim of comparative teaching advantage requires evidence from the relevant learners, tasks and conditions.

[Jacoby and colleagues](https://doi.org/10.1038/s41562-023-01800-9) report reproduction results under their study conditions. [Miton and colleagues](https://doi.org/10.1098/rspb.2020.2001) give grounds to consider movement conditions, although they did not find the predicted increase in stability. [Marjieh and colleagues](https://arxiv.org/abs/2502.12847) studied interacting mechanisms in melodic transmission with fixed stimulus timing. To propose a hypothesis about rhythmic transmission, trace where a mechanism from that account could affect a phrase as it passes between performers. For a separate movement hypothesis, a learner might shorten a held note to prepare a movement. Compare the release with the movement required and with it omitted, keeping the timing instructions the same. Allow for differences in what the learner heard and retrieved, and try the mechanisms together when they can interact. Look for a comparison that could distinguish the predictions under the timing conditions of interest. A conclusion about change in a rhythm population requires grounds for that population.

The [duo study by Acosta and colleagues](https://doi.org/10.1525/mp.2026.2437360) separates the first attack after silence, the time it takes the players to settle together and the tempo they keep. [RHY.10 §4.2](#rhy1042---distinguish-placement-pace-and-grouping-before-correcting) uses these distinctions to choose where to listen for a fault. [RHY.11 §4.3](#rhy1143---check-simultaneous-demands-not-just-separate-schedules) asks how the division of the work could change that result. The studies there compare assignments within a performer. To choose for a particular pair, establish what both can do under the same arrangement.

Use the syllable system, structural comparison, practice schedule or account of cultural change that answers the question. Reconsider an affected choice when new comparative evidence changes its grounds. Other performance and representation findings remain usable within their conditions.

## RHY.Reference:12 - Relations, source return and renewal

Use the following contributions when the rhythmic task requires them.

| Supplier | Contribution and receiving use |
| --- | --- |
| [FPF Core](https://github.com/ailev/FPF/blob/main/FPF-Spec.md) | Use A.22 to select a structure, C.16 and A.19.CPM for measurement and comparison, B.1.5.EW for simultaneous constituent and encompassing work, C.36.RP to make a way of working obtainable, and C.11.DUA to assess the value and cost of further inquiry. |
| [Notational Engineering (NOT)](https://github.com/ailev/FPF/blob/main/DPFs/Foundational%20Thinking%20DPF%20Suite/NOTATIONAL-ENGINEERING-DPF.md) | NOT.1/.3/.5/.6/.8 supply general selection, interpretation, translation and complementary representations; RHY.5/.6 apply the needed contributions to rhythmic work. |
| [Mathematical Thinking (MATH)](https://github.com/ailev/FPF/blob/main/DPFs/Foundational%20Thinking%20DPF%20Suite/MATHEMATICAL-PRACTICE-DPF.md) | When a formal comparison is needed, MATH.2 constructs equivalence classes that preserve the operations used by RHY.5; MATH.18 establishes which consequences transfer through an interpretation used by RHY.6. |
| [Human Capability Development (HCD)](https://github.com/ailev/FPF/blob/main/DPFs/Human%20Capability%20Engineering%20DPF%20Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md) | HCD.6/.9/.10 supply representative task, feedback and practice construction; HCD.12/.13 supply human capability probes. RHY.12/.13 retain the rhythmic task and its limits. |
| [Music and Dance Practice Engineering (MDPE)](https://github.com/ailev/FPF/blob/main/DPFs/MUSIC-AND-DANCE-PRACTICE-ENGINEERING-PRINCIPLES-FRAMEWORK.md) | Use MDPE.3 to choose or assess a performing configuration. A plan can specify required performers, instruments and conditions. Check availability when committing to perform, and use evidence of the occasion to establish who and what actually took part. MDPE.12 guides broader evidence use, and MDPE.17–.20 give receiving, source, continuation and forecast methods for the two cultural routes. |
| Somatic Movement Modeling (SOM) and choreography | Use SOM.1 to test a proposed bodily correction in the continuing phrase. Use MDPE.29 to compose from a physical relation or image. Bring any change of support, timing or cue back to the players who depend on it. |

Use the Readme for practical entries, this Reference for their connections and each Method for instructions, examples and source qualifications. Obtain instrumental or dance technique, curriculum design, population-research methods or specialist sensing from the relevant practice when the requested result needs them.

When a notation convention, arrangement, support, timing criterion, source finding or supplier’s contribution changes, reconsider the uses that depend on it. Keep unaffected conclusions. When readers repeatedly misunderstand an instruction, follow the step from what they had in time. Compare what the wording and their conventions allow with what the passage requires. Repair a missing distinction where it affects the work. If the distinction was present, look for what kept them from using it (§§4–5). For a missing operation, check whether an existing method or combination supplies it. For the earlier and current addresses of RHY.7, RHY.7:4.1 and RHY.13:4.4, see [Edition and reuse](#edition-and-reuse).

## RHY.Reference:End

# Part I - Find and shape the rhythmic relation

## RHY.1 - Locate the Rhythmic Difficulty in a Performed Activity

> **Type:** Method
> **Status:** Stable

### RHY.1:1 - Problem frame

**Use this when** “keep the rhythm,” “find the pulse” or “make it clearer” leaves the difficulty unidentified. Choose a passage, movement or interaction that retains the difficulty. One missed entrance may be enough. A short series of beats may reveal accumulating drift. A slower change may take several phrases to distinguish from ordinary variation. For example, a player may lose the pace, or a partner may miss the cue to enter despite a steady pace.

Start with enough knowledge of the activity to recognize the occurrence, from your own work, an observation or another qualified source. Identify the difficulty precisely enough to answer the question or choose a correction when needed. For example, can the partner recognize the weight change when the dancer’s foot reaches its marked position on the count?

If the task is to correct a known difficulty, use a suitable existing correction. Inspect its effect in the passage when that result is still needed. Use the method when different accounts of the difficulty would change the finding or the correction.

### RHY.1:2 - Problem

Repeating the steps at a steady tempo may preserve their order while a partner still cannot anticipate a change. After an instrument change, two sounds that start at the same recorded instant may be heard in different temporal positions. More counting or closer alignment can improve the measured timing while leaving the partner’s or listener’s difficulty unresolved.

### RHY.1:3 - Forces

| Force | Practical tension |
| --- | --- |
| Several references coexist | A count, the music, a movement and a partner's response may support different timing judgements. |
| Simplification | A shorter or simpler passage can make a difficulty easier to locate. It can also remove the condition under which the difficulty occurred. |
| Feedback has a point of view | What the performer hears or feels may differ from what another participant can use. |
| Investigation takes practice time | A short comparison can support a rehearsal choice or a finding about the performance while leaving the cause of the difficulty unresolved. |

### RHY.1:4 - Solution

#### RHY.1:4.1 - Recover the failed contribution

Locate the occurrence, what someone intended or attempted, and the contribution the passage needed. Establish who performed the phrase, transition, entrance or repeated motion, who needed its result, and which conditions mattered. These can include the music, tempo, contact or equipment. Use an existing observation or ask a participant for information they can supply.

Describe what a participant could observe. “The rhythm is bad” might mean “the second player cannot enter after the fill” or “the partner cannot tell when the dancer has finished transferring weight.” Keep the artistic intention that makes this narrower question worth answering.

Choose observations that bear on the intended result. A footfall recording can establish when contacts sounded. A partner’s account can establish when the transition felt clear or unclear to that partner.

#### RHY.1:4.2 - Form the rhythm-specific alternatives

To find competing explanations, take the first thing that went wrong for the player or partner. Go back through what led into it. What should have happened, what could each of them have noticed by then, and what would that have let them prepare? Try keeping what you observed the same and changing one of those answers. If the passage could still have sounded or looked that way, work out what correction each account suggests. Keep the alternatives that matter to the requested finding or correction. For example, ask which of the following differences the case gives you reason to examine.

- the pace drifts, or the pace is stable but the performer is displaced relative to a reference;
- the needed events or their order are wrong, or those events occur in the required order but their grouping or accent cues a different entrance;
- the physical action itself is late, or it occurs on time but becomes usable as a cue to the receiving participant later;
- a continuous movement is lost while individual articulations remain correctly placed;
- the component action fails on its own, or it works alone and breaks down with a partner, another rhythmic layer or a bodily contribution such as maintaining support.

Choose the comparison the observed difficulty calls for. Causes can combine. Correcting a sequence may leave its grouping unresolved, and delayed recognition can add to a physical delay. If the evidence leaves several explanations open, say which they are.

#### RHY.1:4.3 - Choose a contrast that separates the alternatives

Look for a manageable comparison that preserves the relevant conditions. If a new trial is needed and feasible, repeat the passage while varying a condition that could distinguish the explanations. For example, keep the sequence and pace while changing the accent sound, compare a transition with and without its ornament, or compare the same movement alone and with the responding partner.

Work out what the contrast would establish. For a sequence or grouping question, recover the events and their order. If the sequence matches, keep it and the other relevant conditions fixed while comparing entrances under changed grouping or accent cues. For timing, compare the physical event with the moment the receiver can use the cue intended for that action. A late event directs a correction towards production or delivery. If the event is on time and its cue becomes usable later, examine receiving timing. Drift in both versions calls for examining pace or reference correction. If one timbre sounds late at the same physical start time, examine the envelope and listener’s alignment in RHY.4. If an accent interrupts an otherwise continuous motion, use RHY.3 to examine their coexistence.

**The pace holds. Which entrance failed?** Compare the entry with the return specified by the arrangement or the players’ agreement (§5.3). If the intended return matters, look for evidence from the attempt. For a player, ask which return they meant then and what led them to it if their account would help. Ask before suggesting a count. For an automatic entry, trace the target and the cue the controller actually used. A fresh demonstration may help with the next entry. To interpret the earlier one, use evidence of the target at that time. Resolve any disagreement with the intended grouping or [intended displacement](#rhy1042---distinguish-placement-pace-and-grouping-before-correcting). For the intended return, which preparations could still have led to the entry in time? If the player could not yet tell two returns apart, could they have prepared for both and chosen later? Check [the cue from the player’s position](#rhy943---make-the-information-usable-before-the-dependent-action). If the cues distinguish the returns in time, check whether the player could use them. Where the effect of overlap matters and remains open, compare that preparation with and without the preceding part still going. Losing the entry only then gives you a reason to [change the overlap](#rhy1143---check-simultaneous-demands-not-just-separate-schedules).

Keep the conditions needed to reproduce or interpret the difficulty. Success in a slow isolated action leaves performance at the required speed open. A simpler, comfortable comparison is enough when it answers the question.

#### RHY.1:4.4 - Select the next result, with its limits

Report what the comparison establishes and what remains open. If the task calls for a next move, use that result to choose one. For example, you can

- select the relevant changes and their relations through RHY.2;
- change articulation while retaining the required continuous motion through RHY.3;
- distinguish and align the relevant timing events through RHY.4;
- agree which cue supplies the shared reference, change the allocation of performers or instruments, or practise the limiting coordination when the contrast identifies that need.

Use an existing observation when it settles the question. Seek a further measurement when a result it could provide would justify its cost by improving the finding, the choice or the grounds for relying on it. Even with an unresolved cause, a feasible reversible trial may be worthwhile. State what correction is being tried and what remains unknown.

When someone needs to continue the work, give them the passage, intended use, observed contrast and uncertainty they need. A spoken rehearsal instruction may suffice.

### RHY.1:5 - Archetypal Grounding

#### RHY.1:5.1 - A sound changes, and an entrance seems late

Suppose a keyboard player replaces a short sound with one that rises slowly. The note starts at the same sequencer position, but another musician hears the new entrance as late.

The player checks the sounding result for any delay between the sequencer command and the acoustic onset. Using the same onset criterion for both recordings, the player then compares the sounds in the same passage at the same physical start time. This gives RHY.4 a specific question about the effect of the envelope on the heard position. The comparison has yet to establish the size of a correction or a general difficulty with the player’s rhythm.

#### RHY.1:5.2 - Known steps fail during a turn

Suppose a dancer remembers a figure and can perform its stepping pattern without rotation. During the turn, correcting balance disrupts the intended weight timing. The comparison locates a difficulty combining balance regulation with the timed weight change during rotation. Repeating the remembered steps alone leaves that coordination untested.

For practice, work on the constituent coordination under the rotational demand and then reintegrate it into the figure. Rotation, weight timing and balance regulation must work together. Success without rotation establishes performance only under that condition. A medical explanation or strengthening programme would need its own basis.

#### RHY.1:5.3 - A count no longer needs investigation

An ensemble agrees that the entrance follows the fourth audible stroke. The player enters after the third. That settles whether the entry met the agreement. In rehearsal, try entering after the fourth stroke. If the player had aimed for the third, the agreed count gives them a correction. If they already aimed for the fourth and came in early, the same recording leaves the choice of correction open (§4.3).

### RHY.1:6 - Bias-Annotation

A teacher’s preferred notation or exercise can suggest a diagnosis before any comparison. Check which evidence distinguishes it from other plausible accounts and whether the difference matters to the question or intervention. An observer may need precise visible timing while the performer or partner needs a felt transition. Deliberate displacement can also serve the performance.

### RHY.1:7 - Conformance Checklist

- The question identifies a troublesome activity and the contribution someone needs.
- Each retained alternative changes what the evidence would establish, the limits of that conclusion or a correction worth considering.
- The comparison preserves the conditions on which its interpretation depends.
- The finding and any proposed next move follow from the available result. The account identifies causal claims the evidence leaves open.
- From the passage, the instruction and what the next participant already knows, can you locate the next action and what it needs? If actual recognition matters, use evidence from that participant (§4.4).

### RHY.1:8 - Common Anti-Patterns and How to Avoid Them

| Recurring failure | Repair |
| --- | --- |
| Prescribe more counting because the complaint contains “rhythm.” | Check whether the difficulty concerns pace, placement, grouping, continuous movement or a receiving participant's timing cue. |
| Infer performance capability from isolated success. | Qualify the result to the observed task. To establish performance under the original demands, use suitable evidence with the partner, speed or simultaneous contribution that mattered. |
| Require instrumented measurement before a reversible rehearsal choice. | Use the available contrast when it already distinguishes the next action; reserve stronger evidence for a stronger conclusion. |

### RHY.1:9 - Consequences

The practitioner can locate the difficulty in a performance, choose a relevant rhythmic method or give feedback. This finding can be narrower than a full explanation of the performance. If the task changes or a transfer is claimed, check which conclusions the original comparison still supports.

### RHY.1:10 - Architectural Rationale

Locating the difficulty connects the intended whole performance to a rhythmic contribution one can examine or correct. Do this before making a detailed representation when competing interpretations would change what it represents. A failed correction can also reopen the question.


### RHY.1:11 - SoTA-Echoing

Gordon Dang’s [Balboa roadmap](https://gordondang.com/dance/roadmap/) compares pulse, foot pickup and posture in practice. Use a bounded contrast when it can distinguish the difficulty in the activity at hand. The roadmap offers teaching proposals for Balboa.

MDPE.8 helps select the larger music or dance activity and its development question. Use that result when available. Here the practitioner compares timing, grouping, articulation or receiving cues, including how they work together.

In London and colleagues’ [comparison of P-center procedures](https://doi.org/10.3758/s13414-019-01747-y), interpretation of timing depends on the observing task. Preserve the observing task when interpreting a timing judgement. A rehearsal contrast can support a trial at lower cost than a controlled study. Evidence from such a contrast supports a conclusion about the conditions compared. The diagnostic approach here combines these considerations.

### RHY.1:12 - Relations

RHY.2 develops the selected structure needed for the localized question. RHY.3 and RHY.4 address two different results: retaining a continuous carrier and choosing the event whose timing matters. RHY.9–RHY.11 address configuration and coordination; RHY.12–RHY.13 address development and transfer.

MDPE.8 and MDPE.1 frame a larger music or dance undertaking. HCD.1 helps identify a human contribution needed later. Use C.11.DUA to decide whether more inquiry is worth its cost.

### RHY.1:End

## RHY.2 - Select the Changes and Relations Needed to Understand a Rhythm

> **Type:** Method
> **Status:** Stable

### RHY.2:1 - Problem frame

**Use this when** a score, count, waveform, movement trace or attack list omits a distinction needed to explain, reproduce or change the rhythm. Start from the activity or material and the question it must answer. Where can a player enter? What must a partner recognize? Which difference between versions must an analysis preserve?

Identify the changes and relations the question needs. Show them in a form the recipient can use, such as an annotated recording, a demonstration with an explanation or a small diagram. Develop a fuller notation or mathematical model if the work requires it.

### RHY.2:2 - Problem

An attack list can preserve order while omitting a continuous movement. An interval histogram can preserve frequencies while losing order. A video may show contact while leaving the transfer of weight unknown. A later comparison or correction that depends on the missing relation needs another source or a qualified conclusion.

### RHY.2:3 - Forces

| Force | Practical tension |
| --- | --- |
| Selection makes analysis usable | Too much detail hides the question; too little erases a consequential relation. |
| Events can be convenient units | Smooth changes may have no unique start or stop to segment. |
| Several grains can matter | Local articulation may depend on a phrase, a continuous carrier or another participant's activity. |
| A recording supports limited claims | Visible, audible, felt and measured changes can require different observations. |

### RHY.2:4 - Solution

#### RHY.2:4.1 - Start with the required discrimination

Identify the distinction the question requires. A player might need to enter after the third or after the fourth attack. An accent might come from pressure or a break in contact. A partner might need to recognize whether a weight transfer is partial or complete.

Start from the choice still entrusted to the user. For a question about a missed cue, follow the player's entry to the phrase it was to continue, then back to the movement, sound or reference the player could actually use. Ask whether changing a part or its connection to the other player could change the answer while the recorded count stays the same. For a question confined to the time of a sounding attack, a single timed trace with the right event and reference can suffice.

Choose a manageable passage that preserves the relation the question needs. A longer recording already at hand can supply that evidence. Include its boundaries where they matter. A cyclic interval can cross the return to the next cycle, an entrance may depend on the preceding cue, and understanding a continuous change may require observing more than its peak.

#### RHY.2:4.2 - Identify what actually changes

Locate the relevant action or change and identify the body, instrument or material that changed. It might be a movement, sound-producing action, contact or change of load. For a claim about a perceived grouping or accent, identify the listener or partner, the task they performed and the conditions of their response.

Select suitable units for the question. They may be bounded actions, portions of a continuous trajectory, identifiable positions on that trajectory, or relations among several such contributions. Define a start, completion or threshold only when it serves the question. If more than one boundary is plausible, preserve the alternatives or use an interval.

A peak detector reports a peak under its detection rule. To count actions from peaks, use an established correspondence for this passage or check one by aligning the trace with independent evidence of the actions. Look for several peaks during one gesture, a single peak shared by several gestures, gestures without peaks and peaks with no corresponding gesture. If the correspondence is uncertain, keep the peak count. Can you still count the actions? Consider all ways the peaks and actions could correspond under the timing and technique, including shared peaks, missed actions and extra peaks. If at least one account fits and every one gives the same total, you can report it even when the order of particular actions remains open. Otherwise give the count or bounds the evidence does support (RHY.14 §4.2).

#### RHY.2:4.3 - Preserve the relations that affect the result

Keep order, separation, grouping, recurrence, phase, accent or coupling where the question depends on it. Give the relevant reference. A timestamp may locate a sound in a recording, while “after the singer’s pickup” tells the player when to enter. Other questions may require a position within an eight-unit cycle or the arrival perceived by a partner.

Preserve the course of a continuous action when it matters between selected positions. A brush can remain in contact as pressure varies. A dancer can continue a weight path while a foot articulates an extra sound. Marking only the accents would lose the continuous change in each case.

Identify whether a relation is observed or proposed. An instruction to align sound and movement states an intended coincidence. To report an observed coincidence, use evidence of both events and their relative timing.

#### RHY.2:4.4 - Try the selection against the question

Use the selected information to answer the question or reconstruct the relevant part of the activity. Build another permitted passage by varying what you left out while keeping the selected information fixed. Check whether it calls for a different reading or action. For a list of attacks try stopping each sound early or holding it to the next attack, where permitted. Check the resulting entrance, rest or other action that the account must guide. Vary omitted features together where they interact. A permitted change that forces a different answer establishes the loss even without a performance. For a question about what happened, look first for an existing observation. Use a trial for a remaining question it could answer under the trial conditions.

Keep the question and its interpretation fixed while comparing models. Compare the performances each account allows. A stricter prescription keeps at least one feasible performance, allows none the original excluded and excludes at least one the original allowed. One score permits a note attacked at beat 2 to end at beat 3 or 4. A proposed refinement keeps all its requirements and prescribes release at 3. A playable version remains and the formerly permitted release at 4 is excluded. Writing the same release in seconds on a known beat reference can leave precisely the same performances possible. Changing the question from permitted release to how a partner responded calls for another decision about what to observe.

For a definite answer about a performance or a usable action, establish that at least one passage fits the conditions. For a factual answer, derive what holds throughout the passages still possible. For an action, find one that works throughout. With a finite list, discard an action as soon as a permitted passage rules it out. What remains can be used without learning which passage it is. Where the performer may respond to later cues, keep the same preparation up to the cue and check the permitted continuations with the information then available. Agreement in one contrast suffices only if it covers the alternatives that matter. If the selection leaves a necessary distinction open, recover it or report the limit. Otherwise the simpler account suffices for this use.

For a numerical analysis, keep the rule that produced the numbers. An onset detector's threshold, the treatment of a cycle boundary, or the choice of a perceived rather than physical event can alter the result.

#### RHY.2:4.5 - Hand over a usable account

Show the selected units and relations, and identify the occurrences or portions of the activity they represent. Give a receiving user enough of the source or a suitable demonstration to recover the intended reading when needed. State uncertainty that affects the finding or its use.

Use A.22 for the selected structure of the activity and C.2.1 for its description. In that description distinguish what was observed from what is proposed.

The selection is sufficient when it answers the current question, including a question about what the available material can establish. If the question requires a relation still missing, identify what remains open. Use RHY.5 when the representation needs development for repeated use and RHY.7 when alternatives need comparison. A focused observation may supply a missing relation.

### RHY.2:5 - Archetypal Grounding

#### RHY.2:5.1 - Equal interval counts, different entrances

Consider two constructed versions of a repeated eight-unit cycle with identical short sounds. A has attacks at 0, 1, 2 and 4. B has attacks at 0, 1, 3 and 4. The next cycle starts at 8.

The cyclic intervals are (1, 1, 2, 4) for A and (1, 2, 1, 4) for B. Each cycle has two intervals of length 1, one of length 2 and one of length 4. Their histograms agree. An entrance on the third attack falls at 2 in A and at 3 in B.

For the exact time of the third attack, preserve attack order and times relative to cycle start. The interval histogram suffices for frequencies. If these two versions are the only possibilities, the answer to “Does the third attack occur before position 4?” is yes in both. The performer can act on that answer with the exact version still open. To draw a conclusion about perceived meter or listener preference, use evidence of that response.

#### RHY.2:5.2 - A contact trace leaves out the load change

Suppose a dancer’s foot touches the floor before the partner can use the weight transfer as a cue. A dance recording shows the contact. Its timing may answer a question about foot placement. To explain the partner’s response to the transfer, the account also needs evidence of the load change and of how or when the partner responded.

For this take, look for a simultaneous record of loading and of the partner’s response, with a common time reference. A new trial can show how the pair coordinates under the tested conditions while leaving the earlier transfer unknown. If the available evidence establishes only foot contact, report that and identify what remains unknown about loading or the partner’s response. Use RHY.4 to compare the relevant times.

#### RHY.2:5.3 - A smooth sound has a rhythmic shape

Consider two smooth amplitude envelopes on continuously audible tones lasting two seconds. A follows a two-second rise-and-fall cycle. B repeats the same one-second rise-and-fall cycle twice. Both tones start and end at the same times.

Which modulation repeats once per second? A list of the two tones’ start and stop times is identical and leaves the answer open. Retain the amplitude course or its period. The period is two seconds for A and one second for B, so B satisfies the criterion. The attack list can still answer onset questions.

To find out what a listener hears as a beat, use evidence of the listener’s response under the relevant listening conditions.

### RHY.2:6 - Bias-Annotation

A grid draws attention to discrete positions, an amplitude plot to peaks. A motion trace may leave a partner’s response unrepresented. Check whether the familiar representation supports the distinction the work needs.

### RHY.2:7 - Conformance Checklist

- The selection supports a stated rhythmic question.
- The identified changes have performers, bodies or materials to which they belong.
- Each retained relation has a usable reference and an adequate basis for the claim being made.
- The treatment of continuity, boundary and order preserves the required discrimination.
- Proposed variants and observed occurrences remain distinguishable.
- For each intended use, do the account and the conventions available to that user determine the needed relation or show what is still open (§§4.4–5)?

### RHY.2:8 - Common Anti-Patterns and How to Avoid Them

| Recurring failure | Repair |
| --- | --- |
| Treat an interval histogram as a complete sequence. | Retain order and a reference when an entrance or transformation depends on them. |
| Force every smooth change into a unique onset list. | Use a trajectory, an envelope or alternative boundaries when those better preserve the needed relation. |
| Read weight arrival directly from an audible footfall. | Obtain the relevant load or response information, or limit the account to audible contacts. |

### RHY.2:9 - Consequences

A later comparison, representation or rehearsal can use a smaller account that preserves the relation it needs. Another question about the same activity may require a different selection.

### RHY.2:10 - Architectural Rationale

Choose which relation matters to the question and then how to encode it. A tool’s data format can otherwise hide a relation the activity needs. Revisit the selection if representation reveals an ambiguity or a better observation changes which units can be distinguished.

A phrase, a continuous action and a local articulation can constrain one another. A tap may fall within a phrase while the dancer’s weight is still shifting. If the response is to the transfer of weight, could the partner feel it in time to respond by the intended beat of the phrase? Compare when the transfer became perceptible with that beat and the time the response takes. Use the timing of the tap when the cue is its sound.

### RHY.2:11 - SoTA-Echoing

Godfried T. Toussaint’s *The Geometry of Musical Rhythm*, second edition (2020), chapters 1–2, develops attack and duration patterns. Use its geometric abstraction when it retains the distinction your question requires. Extend the account when the required relation involves continuous movement or a participant’s response.

In [“Smooth” Rhythms as Probes of Entrainment](https://doi.org/10.2307/40285585), Robert O. Gjerdingen reported informal observations of rhythmic responses to smoothly modulated sounds. This historical result motivates preserving continuous changes when the response matters. The proposed perceptual mechanism and a general segmentation rule require separate grounds.

For an entrance specified by attack order and position, an ordered sequence and its reference can be sufficient at lower cost than preserving the full trajectory. When continuous sounds or movements share the same attacks, their different courses may supply the distinction the question needs.

### RHY.2:12 - Relations

RHY.1 selects the working difficulty. RHY.3 uses the retained carrier–articulation relation, and RHY.4 examines timing correspondences. RHY.5–RHY.8 use the account for representation, translation, comparison and possible variants.

Use A.22 to select structure, C.27.TA to qualify a temporal claim and C.2.1 to connect the account to its subject and evidence. NOT.1 asks which distinctions an expression must preserve. RHY.2 helps identify those distinctions in the rhythm being represented.

### RHY.2:End

## RHY.3 - Shape Rhythmic Articulation while Preserving Needed Continuity

> **Type:** Method
> **Status:** Stable

### RHY.3:1 - Problem frame

**Use this when** attacks, accents or steps may interrupt a continuous motion or sound that the performance needs. An accent can break a brush’s sustained texture. A dancer’s ornament can interrupt the weight path a partner relies on. Use the method to find what happened or to shape a combination that will work.

A **continuous carrier** is the ongoing change or contact that supports the intended rhythmic effect over a specified interval. A movement that serves as the carrier can vary in speed. An **articulation** is a distinguishable change in the activity, such as an accent or a direction change. Identify how the two work together in the passage.

To try a variant, begin with a safe, familiar way to perform the simpler activity. For an account of an earlier performance, use suitable observations. The result can show how the articulation and carrier coexisted, identify a performable variant that sustains the required property and makes the articulation usable, or establish an incompatibility under the conditions examined. When separate attacks supply the whole intended result, use them directly.

### RHY.3:2 - Problem

An event list can locate accents and omit how to move between them. Improving each event in isolation can interrupt contact, create unwanted silence or disrupt the next transition. Giving priority to smooth motion can also erase the intended articulation.

### RHY.3:3 - Forces

| Force | Practical tension |
| --- | --- |
| Continuity and differentiation | A performance may need a sustained contribution and recognizable changes within it. |
| Several techniques can realize one effect | Pressure, trajectory, speed or division between performers can produce different costs and textures. |
| Local success can disrupt continuation | A strong accent may leave no workable preparation for the next one. |
| Perceived and physical results differ | A smooth trajectory need not produce a continuous sound or a usable partner cue. |

### RHY.3:4 - Solution

#### RHY.3:4.1 - State what must continue and why

Identify the interval, the contribution that must continue and the effect that depends on it. For example, brush contact can sustain a sound and a continuing movement path can make the next transition possible.

Follow the next movement or sustained sound back through the accent. Try marking where a break in contact, in sound or in support would first interfere with it. Check each effect the passage calls for. Where contact continues, for instance, could the sound still fade or the performer lose the ability to redirect the movement in time? A simpler version without the added articulation can provide a reference.

A path can remain continuous through a direction reversal even when instantaneous speed reaches zero. Use constant speed or constant force as a criterion only when the activity requires it.

#### RHY.3:4.2 - Identify the articulation and ways to produce it

Identify what difference should become distinguishable, who needs it and its reference. A listener may need to hear an accent, a partner to feel a pressure change or an ensemble to see a direction change.

Examine the available means for producing the articulation. A performer can vary the ongoing movement or use another hand or body part. Several performers can divide the sustaining and articulating work. Assess the means relevant to the passage with its technique and equipment.

Keep the shape of the articulation, including preparation, its most salient change and release where they affect the accent or the next action. The peak value alone can leave the performer unable to reconstruct the movement.

#### RHY.3:4.3 - Add one articulation and inspect both results

Choose a manageable passage containing both contributions. Work out what the articulation and the carrier require from the same means at the same time (§4.5). If they require incompatible movements of the same part, this arrangement fails. For a question about performance, examine a suitable existing passage or, if a trial is needed, add the articulation to the continuing activity. Check whether the required property persists, whether the articulation can be distinguished, and what the combination permits.

Where continuity fails, locate the interruption. Did the gesture take away a movement needed to sustain the sound, brush or weight transfer? Has another performer taken over? If the two actions compete, try reducing the articulation. If it loses its character before continuity returns, change how it is produced or who supplies it. In a dance, a partner might supply the accent while the dancer completes the transfer.

When the combined attempt leaves the failure hard to interpret and the distinction matters, use the simpler version for comparison. An existing contrast can supply the result.

#### RHY.3:4.4 - Test continuation under the needed variation

Include the following action when continuation is part of the intended use. Examine the range of timing, intensity or direction that the task requires. Evidence of one successful start from rest leaves repeated performance open.

When another participant must use the cue, work back from the next move. Allow time for the preparation that depends on the cue. From the participant’s position, could they see, hear or feel enough to recognise the cue in time? An upper bound on preparation time can suffice. Can they distinguish the cue with at least that much time left and stay ready until the move? To see how early they could tell, compare what the possible cues would look, sound or feel like as they unfold (RHY.9 §4.3). If the question concerns their response, establish how they actually responded. The performer’s own feeling or a camera view may leave that question open. If another performer or a controller sustains the carrier, examine how the contributors coordinate and whether the sustaining performer or controller can respond and recover as the passage requires.

Report which combinations the evidence supports under the stated conditions, their relevant costs and any incompatibility or unresolved condition. When asked to choose, select a viable combination, retain alternatives whose different costs matter, or state what prevents a choice. A different allocation, instrument or technique may help. Seek further evidence when the remaining uncertainty matters to the requested finding or choice and the test is worth its cost.

#### RHY.3:4.5 - Carry the constraints into performance or practice

For performance or practice, say what must continue, what may vary and what would indicate failure. For example, “Keep the underlying sound through the accent and leave the next sweep available.”

Qualify a successful trial to the conditions in which the passage was performed. When a player needs a technique, practise it and restore it in the whole activity. If two actions work separately and interfere in combination, locate where they first get in each other’s way. What would each explanation require you to change? Keep a correction you can justify under all of them. Find out more where the choice still depends on the cause. Practice can develop the player's coordination. An actuator limit or a conflict over a shared resource can require a change of control, equipment or allocation. For a proposed arrangement, establish whether its means meet the joint demand. For a claim about an actual passage, use evidence of how its required contributions worked together.

When the performance additionally requires a regular pulse with a changing choice of accents, use RHY.11:4.4.1 to construct that coordination. Retaining contact alone leaves the pulse period and accent placement unsettled. RHY.12:4.2.1 derives a player's practice from the joint action the passage requires.

### RHY.3:5 - Archetypal Grounding

#### RHY.3:5.1 - Two brush arrangements

Ed Soph describes one arrangement with a sustaining hand and an articulating hand, and another in which both hands sustain while pressure produces accents. These give a performer with the corresponding technique two allocations to consider for a passage requiring sustained texture and clear accents.

To assess either arrangement, listen for the texture and accent in the passage and include the next movement. Use an adequate observation or try the arrangement. Use the rhythmic method to identify the relation the passage needs. The performer’s brush technique supplies the means of producing it.

#### RHY.3:5.2 - An ornament inside partnered motion

Suppose a dancer adds a foot sound to a familiar partnered transition. The sound falls on the intended subdivision. Producing it halts the weight path and leaves the partner unable to continue.

Use the unornamented transition as a reference. The dancer already knows a smaller foot articulation that can leave the supporting movement available. Suppose the trials at a comfortable pace give these results.

| Variant | Weight path continues | Accent is distinguishable at the intended place | Partner can perform the following transition |
| --- | --- | --- | --- |
| Unornamented reference | Yes | Accent absent | Yes |
| Original added articulation | No | Yes | No |
| Familiar smaller articulation | Yes | Yes | Yes |

For this passage at this pace with this partner, choose the smaller articulation. Its accent is distinguishable, the movement continues and the partner can make the next transition. The original articulation met only the accent criterion. Keep the unornamented transition available if a later tempo or direction defeats the combination.

The table stipulates results for this example. For a claim about an actual passage, use evidence of the joint performance under the relevant conditions. If no available technique meets all three requirements, report the limitation. For performance, the simpler version is an option if the task permits dropping the accent. If the accent is required, a different technique or arrangement is needed.

#### RHY.3:5.3 - Motion continues while a robot signals an accent

Suppose a stage robot follows a continuous path and flashes a light for a human collaborator. The flash can mark a timing point while the robot keeps moving. To establish that the arrangement works in the passage, compare the cue time with the intended position in the movement and examine whether the collaborator can use it.

The robot uses separate actuators to sustain the path and produce the accent. The rhythm question concerns their continuing and articulated contributions and their usable timing. The control design and permitted operation require the corresponding engineering work and authority.

### RHY.3:6 - Bias-Annotation

A motion can look smooth while the sound breaks or a partner loses the cue. Judge the property the performance needs. A teacher’s preferred technique is one option. Where several techniques can preserve that property, consider the ones the performer can use under the actual conditions.

### RHY.3:7 - Conformance Checklist

- The carrier is identified by an ongoing contribution and a needed property.
- The articulation has a receiving participant or performance use.
- The evidence establishes whether the means examined preserve both contributions under the stated conditions, or identifies what remains unknown.
- If the performance requires a following action, its availability is established or the account identifies the limitation.
- The observation distinguishes physical continuity, perceived effect and effort where the distinction matters to the finding or choice.
- If a needed technique or capability is missing, the account identifies it. When development is required, it identifies the contribution that needs practice.

### RHY.3:8 - Common Anti-Patterns and How to Avoid Them

| Recurring failure | Repair |
| --- | --- |
| Improve accent timestamps while losing the sustained contribution. | Judge continuity and articulation together over the passage. |
| Demand constant speed as the definition of continuity. | State the actual property needed through reversals, accents and recovery. |
| Keep increasing accent force when continuation deteriorates. | Change its means, magnitude or allocation, or choose a different performable variant. |
| Test only the isolated peak. | Include the preparation and any following action on which the requested judgement depends. |

### RHY.3:9 - Consequences

A performer can vary an articulation and preserve its supporting activity when the technique and configuration permit both. An established incompatibility identifies what a different technique, arrangement or practice would need to supply.

### RHY.3:10 - Architectural Rationale

A carrier and an articulation can occur in the same movement or be produced by different parts of a performing whole. The method follows the relation between these two contributions across instruments, movements and arrangements.

Enacting a phrase may require a coordinated articulation, which itself relies on continuing bodily or actuator regulation. Practising each contribution separately can help locate a limitation; the performance still requires their joint enactment.

### RHY.3:11 - SoTA-Echoing

In [“Foundational Brush Technique”](https://www.moderndrummer.com/article/foundational-brush-technique/) (2021), Ed Soph teaches ways to combine sustained brush motion and accents. Use the described techniques for brush playing when they fit the passage. In another activity, identify what sustains the effect and what articulates it, then find the means that activity supports.

Gjerdingen’s [smooth-rhythm study](https://doi.org/10.2307/40285585) motivates keeping continuous change in an analysis. Designing a movement or instrumental technique to realize that change is a further practical construction. Use an appropriate technique for the chosen passage.

An attack list costs less attention and can suffice when attacks determine the result. Preserve the carrier and its course when changes between attacks affect the sound, movement or next action.

### RHY.3:12 - Relations

RHY.2 identifies the carrier and its relevant relations. RHY.4 distinguishes the timing points used to judge the articulation. RHY.8 develops variants; RHY.9 and RHY.11 address allocation and simultaneous layers. Use RHY.12 when a player needs to develop the coordination.

Use MDPE.3 to configure the performing whole and B.1.5.EW to examine how a present constituent action enacts the encompassing work. The performer also needs the brush, movement or actuator technique that can produce the required combination.

### RHY.3:End

## RHY.4 - Distinguish and Align Timing Events in Rhythmic Performance

> **Type:** Method
> **Status:** Stable

### RHY.4:1 - Problem frame

**Use this when** two apparently correct timing judgements disagree, or when aligning one recorded event fails to make the performance usable. A foot contacts the floor before weight transfer is clear to a partner; a sound starts on the grid but is heard as late; a controller sends a command before the instrument produces its effect.

Start with the timing relation the activity needs. Identify the events to compare, the basis for their reported positions and what the comparison establishes. If a correction or further observation is needed, specify the difference it should address.

In auditory research, a **perceptual center**, or **P-center**, is the perceived temporal location of a sound. A contact start, acoustic start, pressure maximum and a participant’s reported arrival are possible landmarks in different tasks. Choose the ones the particular question requires.

### RHY.4:2 - Problem

“The event happened on the beat” can refer to an instruction, a physical change, a detector's timestamp or a listener's experience. Correcting one while judging another can produce repeated adjustment with no useful improvement. A fixed offset borrowed from another sound, performer or task can introduce a further error.

### RHY.4:3 - Forces

| Force | Practical tension |
| --- | --- |
| Different events can belong to one action | Contact, force change and received information need not have one timestamp. |
| Observation and delivery can introduce delays | Camera or microphone timing, controller latency and a participant’s response can contribute different delays to a measured interval. |
| A correction can change the cue | Altering force or sound shape may change perceived timing as well as physical timing. |
| Some timing variation is intended | Useful coordination can require a stable displacement rather than coincidence. |

### RHY.4:4 - Solution

#### RHY.4:4.1 - Choose the relation the performance needs

Identify the reference and the event or response whose timing matters. A listener hearing an accent with the click is one target. An actuator contacting the surface when the command is due is another. A dancer may need a recognizable weight arrival early enough to respond.

For an intended alignment, establish whether the target is coincidence, a lead, a lag or a range. Use the performance intention and the relevant interaction. A displacement visible on a grid can be the intended expressive timing.

#### RHY.4:4.2 - Identify the relevant landmarks

Follow the parts of the action needed for the question. They may include a command, movement, contact, sound or load change, and a received cue. Identify the physical feature or response used to locate each relevant event.

For contact, a suitable rule might use the first sustained contact visible in a recording. For weight arrival, name the mechanical or task criterion. A footfall sound can locate audible contact while leaving that arrival open. For a perceived location, give the participant, reference and task used for the estimate.

Represent an uncertain location as an interval or a spread of responses when appropriate. Report a detector’s criterion and use the precision its observations support.

#### RHY.4:4.3 - Compare positions under compatible observations

To compare positions measured on different clocks, find a common timing reference independent of the difference you want to measure. For two recordings you can align the clocks at the same identifiable event on both, allowing for the time it took to reach each channel. If the clocks can drift, compare them again. For events between the checks, use a known relation between their rates or allow for the drift that could have occurred. Clocks can agree at both checks after one gained and then lost time (NOT.8 §4.2). Alternatively use an established timing calibration. Account for material recording or delivery delays. If a consequential delay is unknown, use a comparison that cancels it or identify which physical relation remains unresolved. To judge placement within a beat, [which timing errors cancel and how much can the others matter](#rhy1442---match-events-without-concealing-omissions-or-additions)?

A listener can adjust a reference click to match a repeated sound. In a synchronization task the listener taps with it, so the result includes the performed response. Preserve the observing task. Use its result to estimate the sound’s perceived location only to the extent the procedure supports that inference.

For a movement question, use a receiving task that gives evidence of the relation at issue. A partner can report when the transfer became usable or make an agreed continuation in response to it. The first answers a question about perceived availability and the second supplies evidence about the performed interaction. A claim about a general perceptual center in dance would need its own definition and evidence.

Begin with the observations already available. If the receiving participant can reliably distinguish the usable variant from the unusable one, that result can settle a rehearsal choice. Further timing precision is useful when it could change the finding or action enough to justify the measurement.

#### RHY.4:4.4 - Change the contribution that can improve the relation

If correction is called for, choose a contribution you can change. Work back from the target by the time needed to respond. Compare preparations for the possible entries. At the first move that must differ, check whether the player can already tell which entry to prepare (RHY.9 §4.3). Options include starting preparation or triggering the action at a different time, changing sound or pressure shape, using another cue or reallocating coordination work.

If a cue shifts with its trigger by the same amount, subtract the cue’s present position from its target position on the same time scale. A negative difference calls for an advance of that magnitude, a positive one for a delay. For a target window, subtract the present cue position from each end. Keep the shifts between those results, including a boundary only if the target includes it. If several present positions are possible, pair each with the target or window that goes with it. Keep the shifts that work in all the situations the player still cannot tell apart when committing. For a single target or a window, check which shifts preparation and delivery allow. A repeatable offset can justify trying this correction. In a trial, keep other consequential conditions stable enough to interpret the result. When shape, tempo, receiver or context changes, establish whether the old offset still applies using existing evidence or a new comparison if needed.

Check whether the adjustment improves the intended timing or continuation. Earlier contact may leave the received cue unchanged. If another needed contribution deteriorates, describe the trade-off. Compare another variant when the question calls for that comparison.

#### RHY.4:4.5 - Return the usable relation and its scope

Report the events, what the evidence establishes about their timing and the basis for that judgement. For an intended alignment, give the target. If a correction is proposed, explain what would change. For a correction that was tried, state the result and conditions. A performer continuing from the account needs to know what to attend to and, when a change is required, what to change.

Use a numerical estimate when its resolution supports the requested finding or action. An unknown sensing delay, variable response or ambiguous cue can limit the finding without establishing performer error. To transfer an estimate to other people, sounds or equipment, establish why it applies there.

### RHY.4:5 - Archetypal Grounding

#### RHY.4:5.1 - Correcting a slowly rising sound

Suppose the beat occurs at 500 ms and a sound starts acoustically at 500 ms. Under the chosen listening conditions, repeated click alignments place its perceived location near 540 ms.

One proposed correction starts the unchanged sound 40 ms earlier, at 460 ms. If the offset holds, its predicted perceived location is near 500 ms. The prediction uses the assumed offset. To check the heard position, use comparable click alignments for the shifted sound in the passage, repeating the comparison only if needed. For a different envelope, use an estimate that applies to it.

The stipulated observations support this predicted shift for the sound, listener and task in the example. An offset for another sound or listener requires a basis for that use.

#### RHY.4:5.2 - Contact, load and a partner's continuation

Suppose two dancers agree on the musical target but the follower cannot continue comfortably from the lead’s transfer. Video locates foot contact before the target. The pair still needs a basis for when the transfer becomes usable to the follower.

The pair selects a familiar, comfortable next step as its receiving task. The usable-arrival criterion is whether the follower can begin that step at the agreed musical point without an extra pause or recovery. They compare the original transfer with an already learned version whose preparation begins earlier while its foot contact remains unchanged.

Suppose the original transfer leaves the follower needing an extra pause. With the revised preparation the follower can continue at the agreed point and both dancers retain comfortable support. Use that preparation for this passage under these conditions. This comparison gives no reason to advance foot contact again. Its timing stayed the same while the follower’s result changed.

The choice uses the follower’s continuation under the stated conditions. For an actual passage, use corresponding evidence of the receiving task. A force peak locates a mechanical event. The observed continuation can establish usability here; estimating the partner’s perceived arrival requires a response task suited to that estimate.

If the receiving task is unclear or a proposed adjustment exceeds what participants can do comfortably, obtain suitable instruction for the remaining question or return to a manageable familiar version.

#### RHY.4:5.3 - A command timestamp hides delivery delay

Suppose an interactive instrument logs a command at the desired beat and produces acoustic output later. Relate the microphone and controller timestamps to a common reference. If the task is to correct an established physical delay, the developer can schedule earlier if the command is knowable then, or shorten the output delay. Check the result in the passage.

If the physical delay is removed but a soft sound still seems late, the perceptual question remains. An engineering latency correction and a perceptual alignment answer different parts of the relation.

### RHY.4:6 - Bias-Annotation

Check that the landmark being optimized represents the timing the receiving task needs. Retain the task and population behind a perceptual estimate. A researcher aligning a click, a performer tapping and a partner making a transition can give different answers because their tasks and response conditions differ.

### RHY.4:7 - Conformance Checklist

- The account identifies the events being related and, for an intended alignment, whether coincidence or displacement is wanted.
- Each reported location has a physical or response criterion and an adequate observation basis.
- The account handles measurement or response delays that can change the finding or decision.
- A proposed correction identifies a controllable contribution. A claim that the correction worked requires evidence that it produced the required effect under the stated conditions.
- The account states the sound, movement, receiver and conditions that affect reuse of the result.
- An unresolved difference does not become an unsupported diagnosis of poor timing.

### RHY.4:8 - Common Anti-Patterns and How to Avoid Them

| Recurring failure | Repair |
| --- | --- |
| Make recorded onsets coincide and declare perceived timing repaired. | Check the receiving task that motivated the correction. |
| Treat the highest force as a partner's perceived arrival. | Identify the mechanical criterion and the response criterion separately. |
| Average measurements from unlike response tasks. | Preserve what each task measured and compare only for a stated receiving question. |
| Reuse an offset after changing timbre, tempo or cue without considering its applicability. | Establish whether the offset still holds under the changed condition. |

### RHY.4:9 - Consequences

A practitioner can direct a correction at the contribution that matters to the performance. The comparison can identify different cue needs or show that an arrangement cannot meet both. Choose a resolution suitable for the finding or action, taking the cost of more precise observation into account.

### RHY.4:10 - Architectural Rationale

A physical change can supply a timing cue. What a recipient can use depends on the cue, the task and the conditions of reception. A response gives evidence about that relation within its observing procedure. Producer and receiver can use the comparison to agree on a correction and identify whose contribution needs to change.


### RHY.4:11 - SoTA-Echoing

London and colleagues’ [“A comparison of methods for investigating the perceptual center of musical sounds”](https://doi.org/10.3758/s13414-019-01747-y) (2019) compares adjustment and tapping. Interpret a reported position in light of the task that produced it. The study supports this distinction for musical sounds. A fixed offset for every sound or a measurement procedure for dance would need its own grounds.

Use physical onset when the question concerns the physical start. If heard or felt placement matters, use a corresponding perceptual observation. Obtaining it can cost more than reading an existing timestamp and answers a different question.

The application to partnered movement adapts the production–reception distinction to a different receiving task. In the dance example, the follower’s continuation shows whether the transfer is usable under the observed conditions. Revisit the result when a new timbre, interaction or sensing arrangement changes its basis.

### RHY.4:12 - Relations

RHY.1 identifies the ambiguous timing complaint; RHY.2 supplies the selected events and relations. RHY.3 changes articulation without losing its continuous contribution. RHY.10 uses the chosen references in ongoing coordination, while RHY.14 compares enactment and response.

C.16, **Measurement and Metrics Characterization**, governs the characteristic, measurement procedure and influential capture conditions. C.27.TA qualifies the temporal relation.

### RHY.4:End

# Part II - Represent, compare and vary

## RHY.5 - Choose a Rhythmic Representation for the Intended Work

> **Type:** Method
> **Status:** Stable

### RHY.5:1 - Problem frame

**Use this when** a count, syllable sequence, score, diagram or recording supports one rhythmic operation but leaves another difficult. A learner can repeat syllables and lose the cycle. A polygon can show the relative placement of attacks while leaving a musician’s entrance open. A movement score can preserve contacts but omit a change the partner needs.

Identify the operation. It may be reading an entrance, practising a phrase against a cycle, comparing variants, communicating an articulation or examining a timing difference. Establish what an available representation lets its user recover. For a representation the user will work with, make its reference and any necessary preparation available.

Use an adequate familiar convention directly. This method becomes useful when choosing the convention changes what can be recovered or done.

### RHY.5:2 - Problem

A syllable can specify a position within a beat, a sound class or part of a phrase learned through a practice tradition. A hand gesture can maintain a cycle without prescribing an accent. A geometric comparison can ignore the cycle origin. Choose by the distinction the work requires and what the convention lets its user recover.

### RHY.5:3 - Forces

| Force | Practical tension |
| --- | --- |
| Compactness and usable context | A short phrase can carry much for a prepared performer and little for a new reader. |
| Several rhythmic properties | Placement, duration, articulation, continuous motion and grouping may need different carriers. |
| Analysis and performance | A convenient calculation format can be difficult to hear, enact or remember. |
| Tradition and adaptation | A borrowed representation can support a new operation while losing a meaning of its original practice. |

### RHY.5:4 - Solution

#### RHY.5:4.1 - Choose what the representation must let someone do

Use the distinction established in RHY.2 or identify it in the activity. Specify who or what will use the representation, the operation and its conditions. A player hearing a cue once, a group rehearsing with replay and a program comparing stored patterns can use different information.

Identify the result to be recovered. Reproducing attack positions is one task. Reproducing a drum phrase may also require knowing the articulations and having the technique to perform them. To examine a timing difference, the user may need the continuous envelope.

#### RHY.5:4.2 - Match the convention to the rhythmic content

To find a convention worth trying, start just before the performer has to act. What could a player hear, see, feel or remember by then? For a robot, trace the signal to what its controller can use in time, including any state it retains. Which passages could the performer still mistake for one another? If no preparation leaves them able to finish them all, which passages rule out each possible start (§4.4)? Look for a change the player could pick up in time that separates some of those passages, such as a movement already used to mark a return. Check the choices left after each signal. Could the player use that change for this distinction while keeping the rest of the phrase going? Try marking the difference where the existing support first falls short (§4.4). The table gives examples for several rhythmic operations.

| Needed rhythmic operation | Candidate representation and what to retain |
| --- | --- |
| Locate an attack within a beat | Use a position-based syllable or subdivision grid with its beat, division and location convention. In Takadimi the syllable identifies a contextual position. The written duration is a separate property. |
| Preserve sound classes in a cyclic percussion pattern | A convention that distinguishes the relevant articulations, with their cycle positions. In the dūm–tak account of an iqa‘, a notated prototype leaves ornamentation to the performing practice. |
| Work with a phrase while maintaining an independent cycle | In solkaṭṭu practice a learned spoken phrase works with the gestures marking the cycle. Retain the correspondence among phrase, gesture and performing technique. |
| Compare cyclic placements or transform a pattern | Use ordered onsets or a geometric representation. Keep a distinguished origin when entry phase matters. Specify which transformations count as equivalent for the comparison. |
| Inspect microtiming or continuous shaping | Use a suitably captured sound or movement recording, or a time-varying trace, with its reference and observation rule. A coarse grid can still answer a positional question. Detail lost in that grid must come from a source that retains it. |

Give the convention and the instruction a user needs to interpret this material. A family name may cover several readings. With only a sheet, look for its key or a demonstration using that edition. Compare how the same mark is used where the readings call for different actions. One player’s choice may still be optional, so check the instructions before calling it prescribed. Use NOT.8 to construct the reference, segmentation or reading procedure when needed. Use the relevant rhythmic operation to choose the distinctions the procedure must preserve.

#### RHY.5:4.3 - Supply the reference and the meaning of an omission

Make the cycle recoverable when the operation uses it, and retain its origin when the operation depends on phase. If either direction is possible, retain the direction when reversing it would change the required reading. For a spoken phrase, give its relation to the maintained reference. A repeated gesture may mark a particular place in the cycle while leaving the accent to another instruction or to the performer.

When an empty position matters, establish what it means in this convention. A position with no new attack can contain a continuing sound or silence. It can also leave ornamentation open, omit another layer or mark an unobserved interval. Look back for a duration or release and check which part the silence or gap belongs to. If several readings remain, mark what is open before asking a player to reproduce a particular one.

For a beat-based task that needs unarticulated beats, locate them and give the user a way to keep their time. A sustained syllable with a continuing gesture, an explicit duration or rest, or a label for an unarticulated beat can supply different parts of the instruction. Make the endpoint recoverable when the final duration matters. A beat can be maintained or inferred between attacks.

Use the information the receiver will have during the task. A syllable phrase spoken with a beat gesture can carry timing that the same words in an unspaced line omit. For dictation, preserve what the listener needs to reconstruct the timing. For sight reading, use the score and its reference. Apply the reading conventions to just what will be available then, including any learned phrase (§4.4).

If the expression depends on a demonstration, recording or learned phrase, make the required contribution accessible. Prepared performers may use written syllables as cues for pronunciation, articulation and coordination they already know. A person new to the practice may need those contributions supplied.

#### RHY.5:4.4 - Use the representation and challenge its omission

Start with the operation and the conventions the user can rely on. For an entrance, follow the marks or gestures from the given reference to the intended position. For a choice, work out which alternatives the instructions permit. Show how to recover a specified result, including a complete list if required, for every expression in question. Two readings of the same available material that require different results expose a loss. If one playable move will do, [find one that leaves a way to finish under every reading still possible when the player must act](https://fpf.tools/RHY.6:4.3) or show why each move could fail. An expert can reconstruct the steps. Check which of them depend on knowledge the user would have. For actual use, look first for an existing reading or performance.

When adequacy remains in doubt, vary omitted features together where they interact (RHY.2). A known reading rule can already show that every permitted expression gives its user the needed answer. For example, move the articulation to another subdivision, change the spoken grouping within the same hand cycle, or keep the attack positions while varying sound classes. Establish whether the representation can distinguish the cases the user needs to distinguish.

A correct response shows which positions the reader gave under those conditions. To credit the notation, establish what the reader obtained from it and what a cue, memory or another source supplied. To establish instrumental technique, balanced rotation or sustained partner coordination, use evidence of the corresponding performance.

#### RHY.5:4.5 - Retain one representation or a useful combination

Use the simplest convention that serves the operation. When two operations are better served by complementary representations, keep a usable correspondence between their references. For example, when transforming an ordered pattern, mark which original events move together and which are replaced. Use the recording for the articulation and timing it still illustrates. Supply instructions for the new events if the transformation itself leaves them open and the user needs them specified.

When both representations are needed, explain how their positions and features correspond. Use RHY.6 to construct the rhythmic correspondence and NOT.6 to keep the views consistent. An additional view earns its upkeep when its information is needed.

Report what the user can recover and any missing convention, perception or performance capability. A finding about adequacy can finish the inquiry. If the task requires the missing contribution, obtain it or state the limit on that task. Revisit the choice when the intended operation changes.

### RHY.5:5 - Archetypal Grounding

#### RHY.5:5.1 - A spoken phrase and a three-beat cycle

In Nelson’s introductory account of solkaṭṭu, the spoken phrase and the hand gestures maintaining tāḷa have different jobs. In the three-beat example, the clap and finger gestures mark successive places. Any strong–weak–weak accent pattern would need another basis.

Suppose the learner must keep that cycle while changing the grouping of the phrase. Supply both the spoken phrase and the gesture convention. With three beats to a cycle and a known start, the learner can count the places even from identical pulses. Joining a stream of identical pulses without a starting mark or another phase reference leaves the three places indistinguishable. Emphasizing every clap would add an accent the convention itself does not prescribe.

This gives the learner an interpretable practice instruction. An observation of the learner coordinating the phrase and gestures can support a further finding about fluency.

#### RHY.5:5.2 - A polygon hides an entrance

Suppose the onsets in an eight-unit cycle fall at 0, 3 and 5. For a question about relative placement, a shape comparison can treat rotations as equivalent.

For an entrance marked by another performer, the unmarked shape leaves the origin open. Mark the start. With the origin at 0, reversing this figure exchanges 3 and 5 but leaves the set of attack positions unchanged. If the two attacks bear different sound marks, specify the direction too so the player can recover their order. The rotation-invariant view still supports comparison by shape.

#### RHY.5:5.3 - A timing grid beside a sound

Suppose two recorded phrases have attacks at the same grid positions but a listener hears the soft accents of one phrase later. The grid can support phrase counting. For the timing question, retain the sound and the task used to locate the accents. Use RHY.4 to examine physical and perceived positions.

Replacing the sound by more subdivision labels would not supply the omitted envelope or the listener's response.

#### RHY.5:5.4 - One attack can conceal two different instructions

Consider two instructions over two equal beats. A starts a tone on the first beat and sustains it until the end of the second. B starts at the same time, stops at the end of the first beat and leaves the second beat silent. With this beat reference, the attack-only syllable **ta** specifies the same onset in both cases. It leaves sustain versus silence open.

In Cha’s convention, **ta–ah** carries a tone through the next beat and **ta (ta)** marks a rest there. Give the convention when using the parentheses. In other Takadimi uses, parentheses can mark muted, unarticulated positions without specifying a rest. Cha also proposes voiced rest cues ending in *sh*. The voice supplies a rehearsal cue while the instrumental phrase remains silent.

Another option uses a two-beat guide and a duration instruction. For A, **start and continue to the end**. For B, **start, stop after one beat and remain silent**. A familiar gesture and duration notation can supply this information without introducing new syllables.

Either augmented representation answers the sustain-or-stop question. The bare **ta** leaves it open. Evidence of a performance with the teaching cue supports that assisted use. A claim about unprompted performance requires evidence from the conditions in which the learner must perform without the cue.

#### RHY.5:5.5 - Endpoints omit a needed position during movement

Consider two movement traces over two time units, with an agreed position axis and shared time reference. A starts at 0, reaches +1 at time 1 and returns to 0 at time 2. B starts at 0, reaches −1 at time 1 and returns to 0 at time 2.

The endpoint records at times 0 and 2 agree. To tell which side of the origin the movement occupies at time 1, use the time-1 sample or a recording that resolves it on the same reference. A is on the positive side and B on the negative. The endpoints alone leave that answer open.

These observations settle the position at time 1. Position or direction between samples may require more information, as in RHY.6:5.5. Reproducing the movement also requires bodily technique.

### RHY.5:6 - Bias-Annotation

A familiar convention can make its own distinctions feel inevitable. Judge it by the intended operation. A compact mnemonic can depend on substantial oral or embodied preparation. A more explicit diagram may suit a reader who lacks that practice.

### RHY.5:7 - Conformance Checklist

- The assessment identifies the rhythmic operation and its user, and establishes what the representation lets that user recover or what limits the conclusion.
- The assessment identifies the sign’s meaning under the convention used, or establishes which needed meaning the available material leaves open.
- The assessment establishes which distinctions the reference, grouping and omission conventions preserve for the operation. These can include unarticulated beats, sustain and silence.
- The evidence establishes what the user can recover. A contrasting use can expose a loss, and a reading rule that covers the assigned cases can establish adequacy directly.
- Interpreting the representation and physically performing it remain separately warranted.
- Complementary forms have a usable correspondence when both are retained.

### RHY.5:8 - Common Anti-Patterns and How to Avoid Them

| Recurring failure | Repair |
| --- | --- |
| Treat every spoken syllable as a note-value label. | Recover its position, sound-class or phrase role under the chosen convention. |
| Infer an accent from every cycle-marking gesture. | Separate reference marking from the performance's accent instruction. |
| Treat an onset-only syllable string as a complete duration and rest instruction. | Retain the needed beat reference, continuation and silence information in that form or an available companion. |
| Use an unmarked cyclic shape to prescribe entry phase. | Supply the origin and direction required by the entry. |
| Present a mnemonic without the performance knowledge it presupposes. | Supply the preparation the intended reader needs or identify what is missing for them. If the material serves a narrower audience, take the proposed change to whoever has authority to revise the brief. |

### RHY.5:9 - Consequences

A representation suited to its operation can remain compact. A complementary form costs effort to maintain but can preserve a further distinction without obscuring the first form’s use.

### RHY.5:10 - Architectural Rationale

The relation between subject, convention and operation determines which representation fits. A page, voice, gesture, recording or data structure can carry it. Organizing by medium alone would miss differences such as the several roles of a voiced syllable.

Apply notational design to the rhythmic distinctions the receiving work needs. Use an established convention when it already makes those distinctions available.

A voice can carry the phrase while a gesture maintains its reference. Putting every distinction into the spoken vocabulary may demand more reading and coordination. Transmitting only the words can also remove the reference needed to read them. Choose the combination that fits the operation and the user’s preparation.

### RHY.5:11 - SoTA-Echoing

Hoffman, Pelto and White’s [Takadimi article](https://www.takadimi.net/documents/TakadimiArticle.pdf) (1996) specifies syllables by their positions within the beat. Use that convention for a positional question. Comparing teaching effectiveness requires evidence beyond the authors’ pedagogical argument.

Jee-Weon Cha’s [reconsideration of Takadimi](https://doi.org/10.1177/0305735614528063) (2015, first published online in 2014), pp. 570–574, shows what onset-only strings omit and proposes signs for tied-over beats and rests. These signs can carry the sustain-or-rest distinction in the text itself. A suitable duration notation, timed demonstration or score can already supply it.

Hoffman’s [teaching recommendations](https://www.takadimi.net/teachingWithTakadimi.html) combine vocal practice and beat-keeping movement. Birch and Walsh’s [2022 conference abstract](https://www.music.org/images/conf/reg/ne/2022_NE_Schedule_20220214.pdf#page=18) proposes conducting in response to Cha. A beat gesture supplies a reference. An instruction, score or timed realization that distinguishes release supplies the remaining information for a sustain-or-stop question. These proposals offer different constructions. A comparative teaching claim needs further evidence. If access or the rhythmic task changes, check what the user can still recover.

David P. Nelson’s *Solkattu Manual* (2008), Introduction, distinguishes spoken phrases, tāḷa gestures and learned realization. Use that distinction when selecting what the receiving representation must carry. When using solkaṭṭu material, retain its practice-specific meanings.

Johnny Farraj’s [MaqamWorld account of iqa‘at](https://maqamworld.com/en/iqaa.php) distinguishes a rhythmic prototype from its ornamented realization. Where a symbol sequence leaves ornamentation open, identify the choices available in performing it.

Toussaint's *The Geometry of Musical Rhythm* (2020) supplies economical symbolic and geometric constructions. Retain only the equivalences that preserve the receiving question.


### RHY.5:12 - Relations

Use RHY.2 to identify the rhythmic distinctions, RHY.6 for translation, RHY.7 for comparing structures and RHY.8 for developing variants. Use RHY.12 or RHY.13 when the work concerns learning or transfer. A claim about the resulting capability requires evidence of the relevant performance.

Notational Engineering's NOT.1, NOT.3 and NOT.8 supply general selection, operative interpretation and temporal or embodied reading. NOT.6 coordinates complementary forms. Mathematical Thinking's MATH.2, **Treat Objects as the Same While Preserving Operations (Quotient)**, supplies the formal construction when a cyclic comparison deliberately identifies several presentations.

### RHY.5:End

## RHY.6 - Translate a Rhythm without Erasing Needed Distinctions

> **Type:** Method
> **Status:** Stable

### RHY.6:1 - Problem frame

**Use this when** rhythmic material must move between conventions or carriers and the receiving task depends on how it is interpreted. Examples include relating position syllables to the percussion articulations at those positions, relating a spoken phrase to an instrumental realization, and translating between an ordered cycle and a geometric representation.

Identify what the receiving operation must preserve, such as attack positions, grouping, sound classes, an entrance or a continuous shape. Produce the target representation and its correspondence where the source supports them. If the question is what can be recovered, an account of a preserved or missing distinction can be sufficient. State what a translation adds or loses.

Use an existing transfer directly when it preserves the interpretation the task needs. Examine the correspondence when the convention, abstraction or receiving operation could change that result.

### RHY.6:2 - Problem

The same syllable can have different roles across practices. Two expressions can also locate the same attacks while prescribing different articulations. Substituting a sign for each source sign may therefore leave the user unable to perform the intended phrase or answer the source question.

### RHY.6:3 - Forces

| Force | Practical tension |
| --- | --- |
| Shared timing and different meanings | Equal positions need not imply equal sound classes, phrase roles or bodily realizations. |
| Compact target and lost information | A useful target abstraction can collapse a distinction another user still needs. |
| Interpreted phrase and local signs | A correspondence may apply to a whole phrase rather than independently to each syllable. |
| Transformation and translation | Changing the target can alter the rhythmic proposal, not merely its notation. |

### RHY.6:4 - Solution

#### RHY.6:4.1 - Recover the source's rhythmic interpretation

Identify the source convention, any beat or cycle reference and the phrase’s relation to it. Retain articulation or realization distinctions on which the receiving task depends.

Use existing results from RHY.2 and RHY.5 when they establish the interpretation. For a recording, distinguish the features observed from the transcription chosen. For a prototype, preserve the choices left open to the performer. Where the meaning depends on a phrase or tradition, use a qualified source or a prepared practitioner if that meaning cannot already be recovered.

Specify the family covered by the proposed rule. A correspondence for four equal subdivisions leaves uneven subdivisions, tempo changes or free timing open unless it also accounts for them.

#### RHY.6:4.2 - Construct a shared rhythmic correspondence

Find a shared landmark, such as the same cue or cycle start. Follow the phrase from there in each convention, allowing for repeats, direction and changes of pace. If several alignments fit, try the receiving operation with each before committing to one. Preserve cycle identity and phase where entry or coordination needs them. Carry duration, articulation, grouping or continuous course when the receiving operation depends on those features.

When an intermediate description helps, use one that carries the distinctions needed here. For example, ordered positions and labels can relate the two readings of a percussion exercise. Use a direct correspondence when it already suffices.

For a duration-sensitive translation, locate continuation across a beat, release and prescribed silence as well as attacks. Preserve the meaning of a continuation sign in the receiving form. If the source provides only attacks, use an accessible companion that carries duration or report where duration remains unresolved.

If a source syllable names a sound class and the target sign specifies a beat position, derive the target sign from the position of this occurrence. Carry the sound label alongside it when needed. Where a phrase has a learned instrumental realization, establish the correspondence for that phrase.

#### RHY.6:4.3 - Expose collapsed distinctions

Check whether different admitted source cases have the same target reading. Try the answer for one source in the other. For a specified fact, different answers demonstrate the loss. Where players may choose, test the full set of readings together as below. Use an existing comparison or a rule covering the family when it provides the needed result.

If the pair needs different answers, add the missing distinction to the target, retain a companion representation, or give the receiver a way to locate the relevant event or phrase in an accessible source. Agreement on a fact means the receiver need not tell those cases apart for that fact. Show how to get their common answer from what will be available. With a finite list of possible sources, match the target to the list and apply the source rule to any match, once you know that a match exists and all matches agree. To return an answer from the target to the source question, establish whether the task needs the original expression, the same timing or a compatible performance. Looking up omitted content and interpreting the target answer perform different work.

Where the player must select one admissible action, several choices may work for each reading. Find when the player must commit to a choice and whether it has to differ across versions. A shared preparation may let the player wait for a later signal. Work back from the decisions needed to finish the passage. At each choice, keep the versions the player cannot yet rule out from what they can recognise in time. Find a move that works in all of them and leaves a way to finish using the signals the player can act on before each later move. A different playable continuation in each score helps only if the player can tell which one to use in time. A preparation that makes a later signal perceptible can change which moves are feasible now. For example, three arrangements reserve count 1, 2 or 3 respectively for a solo accent; the ensemble must place its accent on one of the other two counts. If only the first two arrangements are possible, count 3 works in either. With all three possible, every pair has a free count, yet none is free in all three. A distinguishing pickup can permit different choices if it reaches the player in time. Without that information the ensemble needs a change to the arrangement or the promise. A separate instruction to release together on count 4 can still be fully specified.

A richer target vocabulary cannot establish information already discarded from the source. For a trajectory represented by samples, state the basis for an interpolation or reconstruction if the receiver needs a position between them.

#### RHY.6:4.4 - Perform the receiving operation and return its result

Use the target to carry out the intended comparison, reading or construction, then interpret the result for the source question. For example, give a phase calculation as a position under the source cycle and direction. An established target result can be used directly when it has the required correspondence.

If the players will choose from the new score, check what it lets them play together. To preserve the full range of joint choices, compare what the players can select together under each reading. Check both for combinations the translation adds and for ones it rules out. If a player must retain a later choice, compare the options still open to that player after the same preparation, with the cues available then. Setting the choice in advance can preserve the list of complete performances while taking that choice away. A duet may allow either of two release counts and require both players to release on the same count. Writing both legal versions correctly leaves a question for the arranger. Do the two parts also permit one player to choose the first count and the other to choose the second? To preserve the duet's range, give them a joint choice they can make in time. For a commission to supply one playable arrangement, fixing the same count in both parts can suffice. For a question only about the latest permitted release, both parts already give the bound. The missing link matters when the answer depends on their coordination.

Correct target syllables can express the intended positions. To credit the performer with the corresponding instrumental or movement technique, use evidence of that performance.

For a target edit, compare the two readings on the same rhythmic reference. Try to find a performance that fits just one reading, for instance because of an attack position, duration or joint choice. A difference in notation alone can leave every relevant choice intact. Follow each edited occurrence back to the corresponding part of the source. Keep the assignments the source requires. Try retaining other old assignments together. If they prevent a completion, reconsider the ones the edit allows you to change. Try completing what the edit leaves open within the source rules, then translate forward to check the result. One completion can supply a proposal. To recover a prescribed reading, find what selects it among the possibilities. Preserve restrictions needed for the proposal’s identity or admissible performance. Report any conflict or missing assignment.

#### RHY.6:4.5 - Keep the translation at the needed scope

Keep the correspondence, its reference, any required companion and material losses available to the receiving user. For a given phrase align the two readings and check what that user can recover. For a family justify the correspondence across its intended range.

Return the target and its supported use, or name the missing correspondence and the result that remains open. Seek further comparisons when their likely contribution to the requested finding, reliance or construction justifies the effort. Revisit a correspondence when the source or target interpretation, reference, receiving question or permitted edits change its grounds. Use NOT.5 for the general questions of preservation, reflection and return.

### RHY.6:5 - Archetypal Grounding

#### RHY.6:5.1 - Positions survive while sound classes disappear

Suppose a percussion exercise has two attacks in one beat. In the local convention, D and T denote different sound classes.

| Beat position | Version A | Version B | Position-oriented target |
| --- | --- | --- | --- |
| 0 | D | T | ta |
| 1/2 | T | D | di |

The target shows the two attack positions identically in A and B. It answers where they fall. To reproduce the sound classes, retain their order at those positions, (D, T) for A and (T, D) for B.

Shift A’s attacks forward by one quarter of a beat, keeping their sound classes. The new positions are 1/4 and 3/4. Under the four-part convention their position syllables are ka–mi, with D on the first shifted event and T on the second. The old ta–di still specifies 0 and 1/2.

A user can also edit ta–di to ka–mi while keeping the two occurrences and their D/T order. Under the selected convention reconstruct D at 1/4 and T at 3/4. Translating this revised source gives ka–mi. With no edit, the original D and T remain at 0 and 1/2.

If the user inserts a third attack, the two-label companion leaves its sound class open. The three positions can answer a positional question. To reproduce a prescribed sound, recover its assignment from the source. If the assignment belongs to the musician, the musician can choose a sound that fits the phrase or leave the choice to the named performer for the agreed moment. Keep it open in the representation when that possibility is part of the music. Under this convention ka–mi moves the attacks. Check whether the user is free to shift them or has to keep them at their original times before changing the phrase.

The construction establishes positions and labels in this family. Deciding whether the changed phrase belongs to a particular musical prototype requires its practice-specific identity conditions.

#### RHY.6:5.2 - A phrase is not a string of independent stroke commands

Nelson describes learning spoken patterns and their instrumental realizations in parallel, without a universal one-to-one correspondence between syllables and strokes. Suppose the receiving task is to realize a supplied phrase on an instrument.

Retain the phrase’s place in the cycle and use its applicable instrumental realization from a prepared performer, lesson or other competent source. Align the relevant phrase portions. Two realizations can keep the same timing while differing in technique or sound. Leave that choice available unless the performance specifies one.

An established timing correspondence can support analysis while some instrumental choices remain open. To supply complete instructions to an unprepared player, also make the required realization and technique available.

#### RHY.6:5.3 - Rotating a cyclic picture changes a cue

Consider an eight-unit cycle with attacks at 0, 3 and 5. Shape comparison can treat rotations as equivalent. If the target operation selects a rotation by two units, the positions become 2, 5 and 7 under the original cycle reference.

For a performer who needs to enter, give the origin, direction and displacement needed to locate those positions. For a phase-independent shape comparison, “the same shape” can be sufficient.

If the target instead changes traversal direction, recover the new order separately. Rotation and reversal are different operations unless the declared comparison deliberately identifies both.

#### RHY.6:5.4 - Keep a sustained beat distinct from a silent beat

Reuse the two-beat instructions from RHY.5:5.4. The source supplies an onset at position 0 and either an endpoint at position 2 (A), or an endpoint at position 1 followed by a rest until position 2 (B). Units are beats; the interval ends at 2.

An onset-only target gives **ta** for both cases. In Cha’s extension, translate A as **ta–ah** and B as **ta (ta)**. Under that convention the two readings distinguish continuation from rest. Another scheme can combine a syllable sustained for the sounding duration, a gesture marking the beats and the appropriate endpoint.

If the source contains only the untimed string **ta**, it does not determine A or B. It can answer the onset-count question. For a sustain-or-stop instruction, use available duration information or, when the receiving work calls for it, ask a source that can supply it. Until then the duration remains unresolved.

With a duration-bearing source the translation can give a complete sustain-or-stop instruction. With the bare string it can give the qualified onset-only result. The two constructed cases demonstrate why the onset string leaves duration open.

#### RHY.6:5.5 - Reconstruct between samples only within the admitted family

Use the three samples from trace A in RHY.5:5.5, at times 0, 1 and 2 with positions 0, 1 and 0. For the position at time 1/2, suppose the admitted source family uses straight-line interpolation. At half a source time unit the first segment gives a position of +1/2 along the agreed position axis.

All three samples also fit a trace whose first segment follows position = time squared and whose second segment returns to 0 at time 2. At time 1/2 this trace gives position 1/4. If both traces are admitted, the samples leave the answer open. If those are the only candidates, a segment description or observation that distinguishes them suffices. For a larger family, check the position at time 1/2 across all traces still consistent with the available evidence. Seek another observation only if it can help settle a remaining question worth pursuing. Otherwise report the unresolved position.

The shared samples still establish positions at the sampled times, including the side at time 1. What becomes unresolved is the between-sample position. To establish the course of an actual movement, use a reconstruction justified for that movement or evidence of its course.

### RHY.6:6 - Bias-Annotation

A shared spelling may carry different meanings in two practices. Identify the syllable’s role in each. If the individual signs have no one-to-one mapping, a correspondence between phrases or a qualified partial translation may still answer the question.

### RHY.6:7 - Conformance Checklist

- Source and target conventions, references and receiving operation are identified.
- The account establishes which distinctions the target preserves for the operation, and what further source or correspondence is needed where it does not. These distinctions can include duration and silence when attacks alone are insufficient.
- Lost, added and unresolved distinctions receive a treatment the receiver can use.
- The target gives a justified answer to the source question or identifies the consequential limit. If the player may choose one action, it works across the readings still possible when they must choose, or a timely cue supports the choice between them.
- For an edited target, the account gives a compatible source interpretation, identifies a conflict or states which required assignment is missing.
- The argument for a family covers all the translations claimed.

### RHY.6:8 - Common Anti-Patterns and How to Avoid Them

| Recurring failure | Repair |
| --- | --- |
| Map a sound-class syllable to one position syllable everywhere. | Compute the target sign from each occurrence's position; retain sound class when needed. |
| Treat shared spelling as shared tradition-specific meaning. | Recover the phrase and convention before constructing the correspondence. |
| Turn every unarticulated position into a rest. | Distinguish a continuing event, prescribed silence and unavailable information before assigning a target sign. |
| Return a cyclic shape when the performer needs phase. | Preserve origin, direction and displacement for that use. |
| Present a transcription as a complete performance instruction. | Supply the missing realization or state the narrower operation it supports. |

### RHY.6:9 - Consequences

A qualified translation can support analysis, teaching or performance within its stated scope. A companion representation or accessible source can supply missing content without enlarging the target notation. Returning a target answer to the source question also requires interpreting its reference and meaning there.

### RHY.6:10 - Architectural Rationale

Translate the rhythmic relation under the conventions in use. The unit of correspondence may be an occurrence, a phrase or a portion of a trajectory because practices differ in how they build the whole from its parts.

Use NOT.5 to establish what the target must preserve and how its result returns to the source question. Supply the rhythmic interpretations, references and actions of this case. This division lets improvements in the general translation method carry over while the rhythmic practice supplies the meanings needed for this correspondence.

### RHY.6:11 - SoTA-Echoing

Nelson’s *Solkattu Manual* (2008), Introduction, distinguishes the construction of a phrase from its instrumental realization. Use a phrase-level correspondence where a learned phrase has a realization that its individual syllables do not specify.

The [Takadimi convention](https://www.takadimi.net/documents/TakadimiArticle.pdf) specifies the target position labels in the percussion example. To preserve the original sound classes, carry the D/T labels with their corresponding events.

Cha’s [Takadimi reconsideration](https://doi.org/10.1177/0305735614528063), pp. 570–574 and note 7, gives the sustain/rest counterexample and an extension that makes the distinction explicit. The extension can carry a duration distinction supplied by the source. A bare syllable string, its timed performance and a reading with the score give the receiver different information. Judge the translation by the distinction the task needs.

Toussaint’s *The Geometry of Musical Rhythm* (2020) describes cyclic constructions with different equivalences. Use rotation or reversal equivalence when it preserves the selected comparison. A performer’s entrance may require the phase or direction that a shape comparison discards.

A direct sign substitution can be the least costly adequate translation when the source and target meanings coincide throughout the admitted family.

### RHY.6:12 - Relations

Use RHY.5 to choose the receiving representation and RHY.2 to select the rhythmic content. RHY.7 and RHY.8 can use translations for comparison and transformation. For coordination through different forms, use RHY.10 with a shared reference.

Notational Engineering's NOT.5 governs translation and return; NOT.6 manages retained complementary representations; NOT.8 supplies temporal and embodied reading procedures. Mathematical Thinking's MATH.18 supplies interpretation-preservation arguments when a formal family of rhythmic translations calls for them.

### RHY.6:End

## RHY.7 - Characterize and Compare Rhythmic Structures for a Stated Question

> **Type:** Method
> **Status:** Stable

### RHY.7:1 - Problem frame

**Use this when** a claim that one rhythmic variant is simpler, more complex, more similar, more interesting or easier to perform needs examination. Two patterns can have the same numerical value and require different entrances. A regular-looking pattern can still be difficult for the intended performer. Establish the property in question for an explanation or for a rehearsal, design or teaching choice.

Start with the passages or variants and the question the comparison must answer. State the rhythmic properties and conditions used. The result may establish a difference, a tie, a trade-off or a material limit on what can be concluded.

Use a directly observable local difference when it answers the question. A player who entered after the wrong attack may need only the agreed entrance and its position.

### RHY.7:2 - Problem

Order, cycle phase, interval distribution, alignment with a meter, continuous shaping, perceptual response and execution demand are different bases for comparison. The precision of a number can make it harder to notice that the metric omits the property the performance or analysis needs.

### RHY.7:3 - Forces

| Force | Practical tension |
| --- | --- |
| Compression and discrimination | A summary simplifies comparison while merging some distinct patterns. |
| Structural and experienced properties | A calculation about a pattern does not by itself establish a listener's interest or a performer's difficulty. |
| Shared basis and useful variation | Normalizing tempo or phase can help one comparison while removing another task's constraint. |
| Inquiry effort | Further information may improve a finding or choice. Its value depends on what it could establish and the work needed to obtain it. |

### RHY.7:4 - Solution

#### RHY.7:4.1 - Identify the rhythmic difference the question requires

Identify the passages or specifications, the receiving activity and the question the comparison must answer. A player may need the position of an entrance, a teacher may need two contrasting exercises, or a designer may need to know whether an ornament fits the available coordination.

Specify what *complexity* means for this question. More distinct intervals, more displaced accents relative to a reference, greater difficulty recognizing or performing the passage, and greater reported interest are different properties. Keep separate results when more than one matters.

Use sufficient existing RHY.2 content selections and RHY.5 representations directly.

#### RHY.7:4.2 - Make the rhythmic reference and allowed equivalences compatible

For onset-based patterns, state the cycle or passage length, origin, direction, time unit and event convention when these affect the answer. For continuous material, retain the trajectory or envelope feature being compared and its temporal reference.

Try a change you propose to ignore. With the original reference, recalculate the requested position or derive which actions still fit. A changed position matters if the task asks for it. For a choice of one action, losing a particular option need not matter if another works throughout. To ignore a class of changes, show that all of them preserve the requested answer, choice or freedom to act (RHY.6 §§4.3–4). A shape comparison can identify rotations as equivalent. An entry comparison needs the phase relative to its cue. Relative durations can be divided by the cycle length. Restore actual tempo when execution depends on it. Keep normalized and original views when both questions remain live.

When the source conventions differ, use an adequate existing correspondence or construct one with RHY.6. Distinguish prescribed silence from an unobserved interval. Keep an allowed ornament when it can alter the property being compared.

#### RHY.7:4.3 - Obtain the structural properties that can distinguish the alternatives

Select an operation appropriate to the question.

| Comparison question | Rhythmic operation | Information the result leaves open |
| --- | --- | --- |
| Does the required event occur at the needed place? | Align ordered occurrences with the reference and compare their positions or intervals. | Sound quality, perceived timing and execution may still differ. |
| How do intervals repeat or vary? | Compute successive intervals in order. Use their counts as the summary when frequencies answer the question. Retain the ordered data if another use depends on them. | An interval histogram omits order and cycle phase. |
| Which separations occur between pairs of onsets in a cycle? | For each pair, compute the directed or shorter circular separation defined by the comparison. Compare the resulting relations or their distribution. | Different arrangements can have the same distribution. Perceptual effects need evidence of response. |
| How does articulation relate to a metrical reference? | Locate attacks and continuations against the stated grouping or accent scheme; inspect the displacement or unarticulated reference positions used by the selected syncopation measure. | The measure's value does not determine felt groove or difficulty in another metrical practice. |
| Does a continuous course meet a required rise, peak or release? | Align the relevant portions with the receiving reference. Compare time, extent or rate as the task requires, retaining assumptions about the course between observations. | The specification alone leaves the performer’s or listener’s response open. Use suitable observations of the realization for that question. |
| Does a performer have time to recover between assigned actions? | Map occurrences to the performing body part or mechanism; compare successive demands with its applicable recovery or coordination limits at the intended tempo. | A schedule compatible with supplied limits still needs the realization capabilities and conditions it assumes. |

Give the basis the recipient needs for a reported value. Show the calculation when your comparison produces it or the commission requires it. A documented result under the applicable procedure may already supply the value for this comparison. Cyclic gaps include the gap from the last onset to the first onset of the next cycle. Dropping it changes the gap list. To ask how uncertain the length of a gap is when you pick one gap uniformly from the cycle, count each gap once. Group equal lengths. For each length that occurs, divide its count by the total number of gaps to obtain its share p. To obtain the Shannon entropy in bits add p × log₂(1/p) over those lengths. Picking an instant uniformly in time gives a longer gap more chance of being picked. A summary by length can leave the order of the gaps open, as in [§5.1](https://fpf.tools/RHY.7:5.1). For a sum or histogram, keep the source sequence if later work needs a distinction that the summary omits.

Use C.16 to interpret a measurement and A.19.CPM to compare under a declared rule. Select the rhythmic feature itself from the receiving question and the operation that can establish it.

**Which variants are close?** For a fixed cycle of equally spaced positions, mark whether each position carries an attack under one convention. A position without an attack may still carry a sustained sound. Fix the origin and the number of attacks. Use the resulting sets of attack positions as points. If each mark can be edited independently, count the positions marked differently. The final count of attacks is fixed, but the intermediate edits may change it. If an edit must move one attack to an adjacent position without an attack, including across the end of the cycle, list all such moves instead. Start at one point and repeatedly add the neighbours of the points just reached. The first round that reaches a variant gives the fewest moves, since every route of that length has a previous point in an earlier round. If no new points appear, the remaining variants are unreachable. Moving one attack changes two marks however far it goes. Two equally sized changes in the list of marks can thus require different numbers of moves. When all rotations preserve the question and the edit rules, try each permitted alignment and take the smallest distance. Use the fixed origin again for an entry timed to a cue.

For a central member of a specified collection, one criterion is the smallest sum of distances to its members. Check how the choice changes with the collection, repetitions and distance. For a local optimum, choose the property the task rewards and compare its value with every allowed neighbour. What would let a performer move there (RHY.8)? To ask where repeated changes would lead, supply a rule for which moves occur (MDPE.20 §3.3).

#### RHY.7:4.4 - Separate a structural result from a response or performance claim

For a claim about how a performer or listener responded or how they respond under specified conditions, use suitable observations. Preserve the task, preparation, tempo, cues and arrangement on which the conclusion depends. Use an adequate existing result or RHY.14 to obtain and interpret a missing observation when warranted.

A structural contrast can suggest a trial. Whether to run it depends on what its result could establish and what obtaining it would cost. A calculated entropy, syncopation score or classifier output establishes a property under its procedure. To report interest, transferable capability or aesthetic judgement, use grounds appropriate to that claim.

When positions settle the question, report them. If a further distinction matters, compare the attainable information from another observation with its cost and displaced practice time under C.11.DUA. Where the question remains unresolved, identify the limit on the current result.

#### RHY.7:4.5 - Return the comparison at its warranted scope

State the relevant property for each alternative on the common basis. One variant may offer a clearer reference and another a desired articulation. Report the trade-off. To combine properties into a single score, use a rule that gives their values a defensible meaning for this question.

When a choice is requested and the comparison supports one, use it with C.11 and the applicable preferences and constraints. A recommendation can go to the decision holder, or an authorized practitioner can make the choice. If a new variant is needed, construct it with RHY.8. If an unknown response matters, use a suitable observation or RHY.14 to obtain one when warranted. Report the remaining limit if it cannot be resolved.

Report the comparison within the scope it supports, including any property still unknown. If it is meant to inform a later choice, say what the result permits there. Revisit only the properties affected by a changed question or condition.

### RHY.7:5 - Archetypal Grounding

#### RHY.7:5.1 - Equal interval entropy, different entrances

Consider two eight-unit cycles. A has onsets at 0, 1, 2 and 4, and B at 0, 1, 3 and 4. Their cyclic gaps are (1, 1, 2, 4) and (1, 2, 1, 4). In each gap distribution, length 1 has probability 1/2 and lengths 2 and 4 each have probability 1/4 when gaps are weighted equally.

Take each distinct gap length with positive frequency p. Multiply p by log₂(1/p) and add the contributions to obtain the Shannon entropy in bits. Here the two equally frequent short gaps of length 1 count as one length with p = 1/2. For each distribution the result is ½ × 1 + 2 × ¼ × 2 = 1.5 bits. That equality leaves the order of the four gaps open.

For a third attack required at position 2, A meets the requirement and B places it at 3. The ordered onsets answer this question. A claim about a listener’s experience of either pattern needs evidence of that response.

#### RHY.7:5.2 - The same pattern under two allocations

Suppose a controller must produce attacks at 0, 2, 4 and 6 of an eight-unit cycle. The mechanism specification requires at least three time units between consecutive attacks by the same actuator. Use that limit for this controller.

A single actuator would have two units between consecutive attacks, including the gap across the cycle boundary, violating its three-unit limit. Alternation assigns positions 0 and 4 to one actuator and 2 and 6 to the other. Each then has four units between its own successive attacks, satisfying that constraint.

The onset pattern remains the same. The two-actuator allocation satisfies the stated recovery limit, while an actual performance also requires working actuators, cues and control. Use RHY.9 for the remaining arrangement, or MDPE.3 when the wider performing configuration needs to change.

#### RHY.7:5.3 - A cue can help entry without supplying the wanted phrasing

In a partnered exercise, suppose A gives the partner a clear entrance cue but interrupts the continuous articulation the passage needs. B preserves the articulation but gives a less usable cue.

A offers a way to practise the entry if it can be practised separately with the needed cue intact. For a performance requiring B’s articulation, a separate cue may support entry without changing that articulation. If that combination is needed, use RHY.3 and RHY.9 to construct or assess it.

The observations establish a trade-off and identify a design question about the cue. A single ranking would require a justified basis for comparing clarity of entry with the desired articulation.

#### RHY.7:5.4 - Equal endpoints, different usable peaks

Two constructed four-second sound-control envelopes begin and end at level 0.2 and reach level 1.0. Each follows straight segments between its specified points. A reaches its peak at 1.5 seconds; B reaches it at 2.0 seconds.

The construction requires the peak by 1.75 seconds. The endpoints and peak levels tie. A reaches its peak in time at 1.5 seconds, and B misses the deadline at 2.0 seconds. Retain the specified courses for a later question about rates or intermediate values.

This settles a property of the proposed envelopes. Whether either realized sound provides a usable cue to the intended listener remains a different comparison.

### RHY.7:6 - Bias-Annotation

Interpret a syncopation measure under its metrical scheme and practice. Retain the reader’s preparation when it affects how the pattern is interpreted, and the observed listeners’ preparation for a claim about their response. A corpus classifier can distinguish categories without showing what helps a performer learn or interpret the passage.

### RHY.7:7 - Conformance Checklist

- The account identifies the compared material and the question the comparison must answer.
- The selected property and comparison rule can establish a relevant difference, a tie or a specific limit for that question.
- Tempo, phase, grouping and normalization are retained or deliberately set aside according to the question.
- Each numerical value has a procedure and a meaning. Any combination of values uses a rule applicable to those properties.
- Structural calculation, observed response and performance capability remain different claims.
- The result preserves a supported trade-off or material uncertainty when the available basis leaves the ranking open.
- Further inquiry is selected only when its possible result is useful for the current work.

### RHY.7:8 - Common Anti-Patterns and How to Avoid Them

| Recurring failure | Repair |
| --- | --- |
| Infer that two phrases are identical from their equal interval histograms. | Use the ordered occurrences and reference when order or phase matters to the question. |
| A higher syncopation score is called greater interest or groove. | Treat the structural score as one possible predictor; use the relevant response result for that claim. |
| Normalize tempo before judging execution difficulty. | Restore actual intervals and the performing arrangement's demands. |
| Collapse easier entry and preferred articulation into one unsupported score. | Preserve their comparison and construct or choose according to the actual priorities. |

### RHY.7:9 - Consequences

A compact comparison can answer a structural question or inform a later choice. If a priority or an unknown response prevents ranking the alternatives, report the comparisons the evidence supports. The unresolved difference can identify a feasible change to the variant or the practice when one is wanted.

### RHY.7:10 - Architectural Rationale

Use mathematical constructions for the selected structural property and the practice-specific grounds its interpretation needs. The same onsets can impose different demands after reallocation to limbs or actuators. Different patterns can also have equal values under a deliberately coarse measure.

The same comparison can serve several purposes. A teacher may prioritize a clear reference and a performer a particular articulation. If a choice depends on an unknown response, use RHY.14 to obtain or interpret suitable observations when worthwhile. Use the comparison with C.11 and the relevant preferences and constraints for the choice.

### RHY.7:11 - SoTA-Echoing

Toussaint’s *The Geometry of Musical Rhythm* (2020), chapters 8 and 17, develops interval constructions and distinguishes mathematical, cognitive and performance complexity. Preserve the stated equivalences when applying a construction. A claim about perception or learning also needs evidence of the relevant response or practice.

[Senn and colleagues (2024)](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0311877) found no overall effect of perceived complexity on urge-to-move ratings for their forty idiomatic drum patterns. Their comparison with earlier syncopation studies shows why the stimuli and the meaning assigned to complexity matter. The forty-pattern result can coexist with earlier inverted-U findings. To choose a complexity level for a performance, establish how the relevant findings apply to its conditions.

To locate an entrance from the gaps, keep their order, direction and starting point, then add the gaps up to that entrance. For recovery, measure between strikes of the same actuator, including across the return to the first beat. Use A.19.CPM for comparison, C.11 for choice and C.16 to interpret a measurement. Select the rhythmic features and their relations by the performance or analysis question.

In their [meter comparison](https://doi.org/10.1038/s44271-025-00360-0) (2025), Spiech and colleagues found different complexity–groove relationships for common and less-common meters among Western listeners. Preserve the metrical reference and relevant listener preparation when interpreting such comparisons. Familiarity is a proposed explanation. Establish its causal contribution separately for a claim that depends on it. Choosing a complexity level for a performance requires grounds for that use.

### RHY.7:12 - Relations

RHY.2 selects the relevant rhythmic content; RHY.5–RHY.6 supply representations and needed correspondences. RHY.8 uses the comparison to construct variants; RHY.9 supplies the performing arrangement. RHY.12 addresses human practice and RHY.13 examines transfer under the support available. RHY.14 supplies performance and response observations.

Use A.19.CPM to compare, C.16 to interpret a measurement and C.11 when choosing among alternatives. C.29 helps qualify a mathematical model’s use in the activity. Use C.11.DUA to decide whether another comparison or observation is worth its cost.

### RHY.7:End

## RHY.8 - Specify and Transform Performable Rhythmic Variants

> **Type:** Method
> **Status:** Stable

### RHY.8:1 - Problem frame

**Use this when** a rhythmic variant must retain a relation that the passage needs. An ending can change length but still have to arrive at the agreed point. An accent may move while the cycle must remain usable, or an articulation may change while the continuous movement must leave the next action available. Use the method to construct a variant or assess one already proposed.

Start with the passage or seed, the intended difference and the relevant performing conditions. Trace what performers do before, during and after the change. Use the musical aim, any score and the cues each performer relies on to distinguish what may vary in timing, duration and articulation from what must stay. Check what the change would take to perform. The result may justify a trial, establish compatibility with a constraint or identify one the proposal fails. Existing performance evidence can also establish that the variant works under the conditions it covers.

Use a familiar variant directly when it gives the intended change and performers can keep the relations they need. If reproducing an unchanged passage presents a difficulty, use RHY.1 to locate it and RHY.12 when practice is needed to develop missing coordination or technique.

### RHY.8:2 - Problem

A transformation preserves some properties while changing others. Moving attacks can disturb an entrance cue; enlarging a phrase can move its ending; preserving the total duration can still demand more rapid actions than the performer can make. A valid manipulation of a score may therefore give an unsuitable passage.

Construct or assess the wanted difference together with the relations that must survive it. Return the result to the performance conditions in which the variant is meant to work.

### RHY.8:3 - Forces

| Force | Practical tension |
| --- | --- |
| Continuity and novelty | A recognizable contribution must remain while something consequential changes. |
| Local transformation and whole passage | Enlarging or displacing one phrase changes its fit with preceding, simultaneous and following contributions. |
| Arithmetic and realization | A duration calculation can close correctly while the required actions remain unavailable. |
| Diversity and selection effort | A few examined variants can reveal a useful difference that a large collection of unexamined changes leaves unknown. Search or examine further variants when the gain is worth the work. |

### RHY.8:4 - Solution

#### RHY.8:4.1 - Fix the receiving use and retained relations

Identify the intended change and the relations that need to survive it. They may include an entrance or ending, cycle length, the ordering of articulations, a continuing carrier, a partner’s cue or the ability to perform the following phrase.

Identify the arrangement and preparation the change depends on. It might involve voice and beat gesture, one limb or alternating limbs, two dancers sharing contact, or a device with known recovery limits. Use an applicable RHY.7 comparison when it helps establish what to change. Reassigning the same pattern can alter the construction required.

#### RHY.8:4.2 - Choose a construction whose effect is understandable

Choose an operation from the rhythmic material and the intended change.

| Wanted change | Construction | Relations to examine after the change |
| --- | --- | --- |
| Enter at a different place in a cycle | Locate the entry itself on the cycle, allowing for any gap after its cue. Count both positions from the same origin, including any whole cycles. Subtract the present position from the intended one to get the displacement. Add it to each selected occurrence. Count whole cycles crossed and use the remainder for the position within the cycle. Move associated duration and sound labels with the occurrence when that is the intended transformation. | Entry cue, phase relative to other layers, and material crossing the cycle boundary. |
| Expand or compress a phrase | Scale its durations or add or remove a specified part of each repeated statement. Recalculate the phrase’s total span. | Tempo, internal articulation, available action intervals and fit with adjoining material. |
| Make a repeated ending reach a chosen point | Choose the statement and gap durations, calculate the span and work back from the endpoint. When the start moves, adjust the setup by the amount the new start requires. | The final articulation convention, the maintained reference and the available preceding material. |
| Distribute a given number of attacks over a cycle | Mark the required and forbidden onsets. If the interval pattern must be preserved, compare permitted rotations with these landmarks. If spacing is open, start with the required attacks. If none is required and you need at least one, try an allowed place for the first. For each further attack, try an allowed place in a gap between attacks. Check both resulting gaps, including across the cycle boundary. Try another permitted placement if an earlier choice leaves too little room. | Minimum intervals, entry, accent and intended style. |
| Change the articulation of a continuous contribution | Reposition or reshape its marked changes while retaining the required trajectory, support or sounding contribution. | Continuity, available movement or control rates, usable timing and the state needed for continuation. |
| Build a larger passage from familiar parts | Concatenate, overlap or alternate parts under explicit timing and allocation relations. | Boundary transitions, simultaneous demands and the whole passage's intended development. |

Use the construction supplied by the relevant practice. In Nelson’s treatment of a **mōrā**, three statements are separated by two equal-duration gaps. A gap is a structural separation and may contain sound. A **kōrvai** can form a larger shaped composition with a mōrā in its closing portion. Use the learned phrase grammar and setting when constructing either form or applying its name.

For three equal statements, let `s` be the duration of each statement and `g` the duration of each of the two gaps in the same pulse unit. The total is `D = 3s + 2g`. If `T` marks the boundary after the final statement, the start is `T − D`. Check which event the passage needs at its target. The final attack, its completion and a later arrival accent can have different times.

#### RHY.8:4.3 - Calculate the whole effect and recover omitted content

Apply the construction and examine the retained relations. Include the last-to-next-first transition when the cyclic result depends on closure. For a phrase joined to adjoining material, check its entry and exit. If an enlarged ending starts earlier, establish whether preceding material can be shortened or moved within the intended passage.

**Can the player enter earlier or later without changing the phrase?** Start with the attack you want to move. Which other attacks have to move by the same amount to keep their spacing? Follow each required spacing in turn. If you reach a fixed attack, that displacement is impossible while all those spacings stand. Check any timing shared with a cue or partner too.

For a group of consecutive attacks between fixed neighbours on one time line, keep all the internal intervals. Suppose only the two outside gaps can limit a common shift and each has a minimum for recovery. With the phrase already fitting, subtract each minimum from its present gap. The spare time before the first attack is how far you can move the group earlier. The spare time after the last is how far you can move it later. Moving the group shortens one outside gap by exactly the shift and lengthens the other by as much. No internal gap changes. Include a limiting position only when that much recovery time suffices. For several fixed cues or limits, work out which shifts each allows and keep those they allow together.

**What has to work on the way?** When editing a score you may be free to move the group at once. If you may move only one attack at a time and each intermediate version must respect all the fixed internal spacings, neither member of a linked pair can move first. If only minimum gaps matter along the way, move the last attack first for a later entry, then its predecessor and so on. Each move leaves room for the next. An internal gap first grows and then returns to its initial size. For an earlier entry start with the first attack. This assumes each attack can move by the full shift, no other constraints and both endpoints fit. If the performer has to change while playing, what can they still change by the time they know which entry is needed?

An onset-only syllable string can leave sustain or silence open. When the transformation must preserve a prescribed duration, recover it from a suitable source or report the limit on that use. When the player is to devise a duration, trace what depends on the release, such as a partner’s preparation for the next entry. Leave the player free to choose among durations that preserve those relations and fit the musical conventions. A choice entrusted to a partner during performance must remain available to that partner, with enough information for the other player to respond in time. For a positional question the onsets alone may suffice. RHY.5–RHY.6 develops the selection and translation of representations.

When transformations are combined, calculate their joint effect in the specified order. For example, when stretching a phrase from a fixed cycle origin, moving it before the stretch scales that displacement too. Moving it afterwards adds the displacement unchanged. Explain the chosen order through the resulting positions, durations and retained contributions.

#### RHY.8:4.4 - Establish the next warranted performance step

Check the proposed allocation against the relevant limits at the intended tempo. Include articulations, sustained contributions, cue reading and needed recovery. A new notation can specify an action while leaving the coordination needed to perform it unavailable.

To move a peak between fixed endpoints, use the prescribed peak height or try a height the passage allows. For straight ramps, divide the size of the rise and the size of the fall by their respective positive rate limits. Count the minimum rise time forward from the start and the minimum fall time back from the end. For an interior peak above both endpoints, a straight rise or fall spreads its whole change evenly over the time you give it. Less than the corresponding minimum time would exceed the rate limit. Any time at least that long suffices for that ramp under the rate limit alone. Keep the peak times between the two marks that also give the intended shift. If the marks are in the wrong order, no such peak fits at that height. If you may vary the height, try working the other way. For a peak time you want, multiply each available duration by its rate limit. Add the permitted rise to the starting level and the permitted fall to the ending level. The lower of those two ceilings limits the peak. Can you still reach a permitted height above both endpoints? Check the resulting variant against the rest of the performance.

Identify any conflict with a known constraint. An assessment can end with that finding. If the task is to choose a usable variant, rule out the conflicting one for that use. If a replacement is requested, construct or adapt one. One established fit can answer a request for a usable variant. When the commission calls for a comparison, or the choice depends on how remaining candidates differ, use RHY.7 and the applicable preferences and constraints in C.11. Seek a further observation when it could improve the result enough to justify the work.

For a needed trial, use a manageable passage, familiar techniques and conditions that expose the question. Use RHY.3 for articulation with its carrier, RHY.9 for the arrangement and RHY.10–RHY.11 for the shared reference or simultaneous layers. Locate the constraint in the proposed performance. A musician can practise a coordination that is within reach. If a mechanism cannot recover between attacks at the required tempo, use that limit to revise the variant, allocate the attacks differently or change the mechanism, as the brief permits.

#### RHY.8:4.5 - Return a variant that someone can enact and assess

Provide the passage or demonstration, timing reference, duration and articulation conventions, allocation and performance conditions needed to recover the intended change. A short demonstration may suffice. Repeated or distributed use may need a score, sound example or code. State what result the variant is meant to produce.

Distinguish the calculation, any demonstration and what remains to be tried if the intended use needs a trial. A proposal may be ready to try before reliable performance is established. Qualify observed success to the tempo, partner, support and other relevant conditions.

Return the variant, its supported use or the constraint preventing the required construction. Seek further variation when another wanted rhythmic action or performance possibility justifies it. If the intended use or a retained condition changes, check the affected parts of the construction and how they fit the passage. Before discarding a draft that cannot yet be played, ask what you could still build from it. Would a different order of edits, a joint change or a different allocation make a required variant reachable (§§4.3–4.4)? If permitted moves change, return to the first step or exclusion that depended on the old limits (RHY.7).

### RHY.8:5 - Archetypal Grounding

#### RHY.8:5.1 - Preserve an entrance while varying an eight-unit cycle

Consider an eight-unit cycle with three attacks at positions 0, 3 and 6. The next passage needs an attack at 0, exactly three attacks per cycle and at least two units between consecutive attacks by the assigned mechanism. The spacing requirement is stipulated for this case.

Displacing the whole pattern by one unit gives 1, 4 and 7. The cyclic gaps remain 3, 3 and 2, but the required attack at 0 is absent. This proposal fails the entry condition.

To move the attack at 6 to the start of the next cycle, shift each occurrence forward by two units, keeping track of the cycle it reaches (§4.2). For the repeating pattern take the positions modulo 8. The attack at the new cycle start comes from the preceding cycle. If the passage starts there, check that the opening also supplies it. Positions 0, 2 and 5 give cyclic gaps of 2, 3 and 3, including the gap from 5 to the next 0. This option meets the entrance, count and minimum-spacing requirements. Positions 0, 1 and 6 retain the entrance and count but violate the spacing requirement between 0 and 1.

Offer 0, 2, 5 as a variant, with its sound labels, reference and performing assignment. The calculation establishes the three positional requirements. A claim about actual performance requires evidence of its realization.

Suppose the music also fixes an attack at 4. From 0 to 4 and from 4 to the next 0 there are two spans of four units each. Place the third attack halfway through either span, at 2 or 6, to leave two units on both sides of it. Both versions meet the stipulated constraints. If the composer also requires the original cyclic gaps 3, 3, 2 in that order, none of its rotations fits both landmarks: no two attacks in that pattern are four units apart. The performer can take that conflict back to the composer.

#### RHY.8:5.2 - Enlarge an ending without moving its endpoint

Suppose a performer knows two statements, lasting three and four pulses. Construct a simple mōrā from three repetitions of one statement with two gaps of two pulses each. The ending must fit immediately before boundary `T = 32`, which follows the final statement’s last one-pulse articulation.

With `s = 3` and `g = 2`, the duration is 13 pulses and the start is 19. The statements begin at 19, 24 and 29; the last occupies positions 29–31 and ends at 32.

Using the four-pulse statement gives duration 16 and start 16. The statements begin at 16, 22 and 28. The last occupies positions 28–31 and finishes at 32. To preserve that endpoint, the preceding setup must give way three pulses earlier.

Suppose a repeatable three-pulse phrase in the setup can be omitted without losing the agreed cue. Omit one occurrence to make room for the longer ending. The statements change, the gaps and endpoint remain, and the setup now fits. If the phrase supplies an indispensable cue or must remain for another reason, this construction still conflicts with the setup. To obtain a workable variant, choose another ending or change the part of the setup or cue arrangement that can be changed.

The arithmetic applies Nelson’s statement-and-gap construction to the stipulated example. Cultural appropriateness and the performer’s ability to recite the enlarged ending while maintaining tāḷa require grounds in the relevant practice and joint performance.

#### RHY.8:5.3 - Move a swell while retaining a continuous carrier

Suppose an electronic instrument maintains a carrier while its amplitude control rises and falls over four seconds. The value starts and ends at 0.2, reaches 1.0 at two seconds and follows straight ramps. The specified control-rate limit is 0.6 units per second. The design requires an earlier peak while preserving the duration and endpoint values.

For this variant, keep the peak at 1.0. Reaching it at one second requires a rising rate of 0.8 units per second, above the 0.6 limit. Each ramp needs at least `0.8 / 0.6 = 4/3` seconds. Choose a peak from `4/3` seconds up to but excluding two seconds. At 1.5 seconds the rise requires `0.8 / 1.5 ≈ 0.533` units per second and the fall `0.8 / 2.5 = 0.32`. Both rates fit the limit. At four seconds the specified trajectory returns to 0.2, the value required for the next phrase.

The 1.5-second proposal is compatible with the supplied rate constraint and can be retained for the intended trial. It reshapes the amplitude envelope of the continuing carrier without adding an attack. A conclusion about heard phrasing or the device’s ability to perform the whole passage needs its corresponding evidence.

### RHY.8:6 - Bias-Annotation

A geometric difference matters when it changes the action or effect the performing practice needs. A familiar allocation can hide alternatives. Reassigning contributions may make a previously infeasible arrangement workable.

When borrowing a construction, identify the source and the new application. A claim that a newly constructed phrase belongs to the source tradition also needs a basis in that practice.

### RHY.8:7 - Conformance Checklist

- The wanted change and relations to preserve are recoverable.
- The construction specifies what happens to timing, duration, articulation and performing allocation where each matters.
- The calculation includes cyclic closure or phrase entry and exit where the result depends on them.
- For a changed ending, the account states the endpoint convention and establishes how the setup fits it or where a conflict remains.
- For sustain, silence or reference information the transformation requires, the account recovers what is prescribed, states what its author selected and keeps a performer's live choice available where the commission calls for it. Identify the limits of a transformation that lacks a required basis.
- Supplied constraints and jointly required capabilities are respected or returned as unresolved.
- Can the prescribed change be reconstructed from the instructions, reference and preparation available to the recipient (§4.5)? Preserve any choices entrusted to the performer. For an assessment, show what follows from the constraints and what was established by performance. If the commission concerns actual reproduction, use evidence of it under the stated conditions.

### RHY.8:8 - Common Anti-Patterns and How to Avoid Them

| Recurring failure | Repair |
| --- | --- |
| Rotate a pattern and lose a required entrance. | Preserve the receiving reference or choose a phase-compatible variant. |
| Enlarge every repeated statement but keep the former setup. | Recompute the total and move the start or alter the adjoining material. |
| Treat a mōrā gap as necessarily silent. | Recover its actual phrase content and duration from the selected construction. |
| Assume a duration absent from an onset-only string. | Recover a prescribed duration when it changes the answer. For a new phrase, establish who chooses, within which bounds and at what moment. Preserve any choice entrusted to the performer. |
| Infer reliable performance from a calculated variant. | Report the constraints the calculation establishes. To establish joint performance, use suitable evidence of the passage under the required conditions. |

### RHY.8:9 - Consequences

A practitioner can propose or assess a variant in its place in the larger passage and can test it there when a trial is needed. A rejected construction can locate the limiting phase, setup, allocation, coordination or continuing contribution. That finding can guide a different construction when one is needed.

One adequate variant may suffice. Retain several when their different contributions support uses the practitioner needs to distinguish.

### RHY.8:10 - Architectural Rationale

Moving or enlarging a local phrase changes how it joins the whole. The whole can also need a concurrent reference, support and articulation. This is why the method checks how the transformed relations fit the receiving performance.

Rotation can preserve a shape comparison, produce an offbeat entry or lose a required cue. Its use depends on the retained reference and the intended action. Apply the mathematical operation under those rhythmic conditions.

### RHY.8:11 - SoTA-Echoing

Nelson’s *Solkattu Manual* (2008), printed pp. 22–26 and 61–62, describes statement-and-gap construction, controlled expansion with adjustment of the setup, and larger shaped compositions. Retain the phrase conditions of that practice when using its construction. The duration identity can establish the span while leaving cultural fit and recitation skill to be assessed on their own grounds.

Toussaint’s *The Geometry of Musical Rhythm* (2020), chapters 21 and 31, offers evenly distributed seeds, phase transformations and constructions from performer allocation. Use these to generate interpretable alternatives. For a claim about preference, stylistic fit or training success, use the appropriate evidence from the practice.

Cha’s Takadimi critique in RHY.5–RHY.6 shows how omitted sustain or unarticulated reference positions can change a transformation. A beat gesture can mark positions with no new attack. To determine whether sound continues or stops there, use a duration-bearing score, a timed realization or a convention that also indicates release.

The three cases stipulate their inputs. This method combines preserving the required relations, constructing a variant, checking its fit with the whole passage and returning a qualified result for its intended use. Claims about observed performance need evidence of the particular realization.

### RHY.8:12 - Relations

Use RHY.2 to identify relevant changes and relations, RHY.5–RHY.6 for representation and translation, and RHY.7 to compare alternatives. Use RHY.3 to check whether the articulation can coexist with the continuing carrier, RHY.9–RHY.11 for configuration and coordination, RHY.12 for practice by a human performer, RHY.13 for transfer or retention, and RHY.14 for a needed observation of performance or response.

Construct performance variants through RHY.8. For a claim of novelty or diversity among them, C.17 helps identify the comparison and its grounds. Use C.18 when the work needs a record of what was generated, a reason to retain a variant for exploration or a front under stated criteria. Use C.11 when choosing among alternatives and C.11.DUA to assess further inquiry. Mathematical methods supply possible transformations. C.29 qualifies their application to the performance. If the variant is a specification, use E.10.D2 for its checkable claims.

### RHY.8:End

# Part III - Arrange and coordinate performance

## RHY.9 - Arrange Rhythmic Actions and Timing Cues

> **Type:** Method
> **Status:** Stable

### RHY.9:1 - Problem frame

**Use this when** a participant needs timing information while performing their part. A player may need both hands when a partner needs a visible cue. An attack can arrive too late to prepare a simultaneous entry, and a gesture visible in a demonstration can be hidden from the performance position. Use the method to address a difficulty, explain how a cue worked in a recorded passage or assess a proposed arrangement.

Identify the passage, who performs it, the action that needs a cue and when that information must be available. Establish how cueing fits alongside the other actions. Depending on the question, report what the arrangement achieved, retain a usable arrangement, propose one for trial or identify the missing contribution.

Use an adequate existing arrangement directly. For a question about instruments, support, placement or responsibilities in the wider performing whole, use MDPE.3. RHY.9 addresses production of the rhythmic action and access to its timing information within that arrangement.

### RHY.9:2 - Problem

Producing an event and giving another performer time to prepare can take different actions. A silent movement may be the partner’s cue to begin preparing. A count or gesture can occupy a hand, a channel or attention already needed for another part. Examine which actions and cues can coexist during the passage.

### RHY.9:3 - Forces

| Force | Practical tension |
| --- | --- |
| Production and communication | A sound-producing action may reveal timing only after another performer must begin preparing. |
| Economy and access | Fewer cues reduce demands but can remove a necessary reference. |
| Reuse and competing actions | A familiar gesture is available in isolation but may conflict with the passage. |
| Planning and realization | A calculation can show that the schedule allows time to prepare. To say what performers recognized or did, use evidence from the performance. |

### RHY.9:4 - Solution

#### RHY.9:4.1 - Recover the contributions and their receivers

Choose the portion that contains the cue and the result the receiver needs. An ending can be enough for a release. Include preparation, later events or a longer sequence when the requested result depends on them. Identify what must continue, what is articulated, who produces each contribution and who needs its timing information. Use RHY.2 and RHY.3 for any of these relations that remain unclear.

For each cue that matters, identify what its receiver needs to know. It could mark an entry, a cycle position, a change of pace, a release or an agreed place to resume. Use a shared convention when it fits. A record, explanation or demonstration can establish an existing meaning. Specify the intended meaning of a proposed new cue. Give the performers the intended meaning in time to use it. If the players need an agreement, establish which cue they accept, what it commits each of them to and what each may still choose (RHY.10:4.3). An existing convention or a decision by an authorized leader can settle a different commission. One coincident entry can show what happened on that occasion while leaving agreement open. The same head movement can mark an accent, a tempo change or preparation for an entrance. Work out what the player can still do before the cue is more precise. If every phrase still possible permits the same entry, that entry can suffice. If they require different choices, the distinguishing information must arrive before the player has to commit to the movement. RHY.6:4.3 develops the choice for several possible readings.

A solo performer may use an internal reference. A partner needs an accessible consequence of that reference to use it. An existing movement may already provide the cue. Add a signal when the receiving task needs one.

#### RHY.9:4.2 - Allocate production and cueing without losing another contribution

Identify who or what produces each required sound, movement and cue. When creating or changing an arrangement, allocate the affected actions to the available performers or equipment. Check where they overlap in the passage. A hand used for a reference gesture may also be needed for an instrumental stroke. Someone reading a score may miss a small movement at the edge of their vision.

**Who else could give the cue?** For each action, find who knows what to do soon enough and which movement or channel they could use. Include the time to get ready and to become available again. Start with an action that has only one possible performer or a tight window. Fit the others around it. When two parts need the same hand, can a single stroke make the sound and show the partner what comes next? Check both effects. When the parts compete for attention, compare the time the cue is visible from the playing position with the times the player must look away. Can the needed change be seen in time (§4.3)? If actual recognition remains in question, use evidence of the exchange from that position (§4.4). If a choice blocks another part, revisit it before ruling out the combination.

If the allocation causes a problem, identify the conflicting actions. For a requested repair, consider exposing an existing preparatory movement, improving the sightline, using another channel, reassigning a contribution or simplifying the articulation in conflict. Choose an arrangement that preserves the required rhythmic and stylistic relations. An extra or stronger signal helps only when the receiver can use it without losing another needed action.

Choose actions each performer or device can supply with the support available. When an allocation depends on a player learning a technique, RHY.12 helps design the practice. If it depends on a controller receiving a cue or an actuator recovering between attacks, check the timing and revise the cue, device or allocation where needed. The same entry may be playable with a partner who supplies the cue and remain untested without that help.

#### RHY.9:4.3 - Make the information usable before the dependent action

Follow the cue from its production to the receiver’s access, interpretation, preparation and action. An advance cue may identify the target time before the final attack occurs. The sound of that attack arrives later. RHY.4 can help distinguish the physical event from the feature or time the receiver uses.

For a controller or a measured arrangement, follow the time from sending a usable cue through its delivery, interpretation and preparation to the response the player owes. Use a common time reference or an established relation between clocks. Add upper bounds for successive stages when they cover the same path and apply together. Can the sender know and signal the change that early? Can the receiver hold the preparation until the target? If so, the total assures readiness by the target when it fits the time available. If the player must be ready strictly earlier, the bound must be smaller to settle the question on its own. When a bound leaves a doubt, check which combinations can actually occur. One attainable violation defeats an every-entry guarantee. To assess an allowed frequency of late entries, use evidence of that frequency or a justified bound for the relevant passages. Keep any additional actuation or sound delay needed by the receiving task.

Work back from the movement that would have to change. When could a player still prepare that movement and recover for the next event? What will tell the player which movement to make? A gesture can start early yet look the same for two different entries until the hand turns. Take each entry the partner may call for. From a time that works for that entry and leaves room to recover, subtract the time needed for that movement after the player recognises the difference. Could they recognise it in time to start? For a fixed movement time and a strict deadline, subtract the movement time from the deadline. The player must start before the resulting time. Allow for seeing and interpreting the turn, then for the time the partner needs to make it visible. By when must the partner know which way to turn? Where preparation overlaps the gesture, count only the work still to do at each point. Trace both preparations up to the turn. Try a shared starting movement that leaves the player able to reach either entry in the time remaining. Keep it only if it works with the preceding part and still lets the player see the turn. If the next beat can move, when will the gesture reveal its timing? If the player must commit before then, [find which placements would work for all the timings still possible](#rhy11441---keep-a-common-time-while-allowing-different-actions).

For a rehearsal choice not settled by the timing comparison, look first for a suitable observation. A short joint trial with a clear preparatory gesture may resolve a remaining question. Estimate a delay when the result it could establish for the explanation or choice justifies the work. A command timestamp can establish when the command was issued. Establish the action and the cue available to the receiver from evidence of those events.

#### RHY.9:4.4 - Try the receiving relation while the passage continues

For a question about a performance, use an adequate record or observation of the passage. To accept a joint entry, establish whether the required actions occurred together within the agreed timing. Include continuing parts when they belong to the acceptance condition. To explain that one player followed another's cue, establish what information reached the player, when it arrived and how it informed the response. A rehearsed entrance can coincide with a visible cue even when the player follows the music. A reliable account of the particular response may supply the missing ground.

If that distinction matters, look for a place where the gesture and another possible guide call for different entries. What could the player pick up in time, including the order of takes or a change in the partner’s breath? Follow the player’s preparation and response through that divergence. If only the gesture conveyed the change and the response tracked it, that supports following. If anticipation or chance could still explain the observation, keep that limit. Try a fresh, unannounced variation when it could settle the rehearsal question. A later success can guide the next arrangement while leaving the earlier take unexplained.

A gesture may be visible to both performers even when they disagree about the beat it marks. Use RHY.10 to examine their reference and adjustments. If producing or using the cue interferes with another simultaneous contribution, use RHY.11 to examine how the parts fit together.

When missed entries need a recovery plan, use a familiar return at a recognizable later point. If none is agreed, look ahead for a sound or movement both players can identify even when the missed part is absent. Allow enough time for the technique and the support available. Follow the practice’s existing limits and stopping conditions during a trial.

#### RHY.9:4.5 - Retain the useful arrangement and its scope

Describe the allocation, cue meaning and access that matter to the question. Retain the conditions on which the finding depends, such as sightline, tempo, preparation time, equipment or continuing support. These conditions also determine where a successful arrangement can be used again.

A calculation can establish timing feasibility under stated conditions or justify a trial. An observed local success can support retaining that arrangement in comparable use. Give the finding that answers the question, including any limit due to an unavailable cue, action or capability. For a wider claim about reliability or transfer, establish the additional conditions it requires.

If a change of passage, performer, channel, placement, tempo or preparation affects the answer, reconsider the allocation or cue relation that depends on it. Reuse relations whose conditions still hold.

### RHY.9:5 - Archetypal Grounding


#### RHY.9:5.1 - Will the receiver be ready by the target time?

In a constructed stage controller, the receiver must trigger an event at 2.00 seconds. The cue specifies that target on the receiver's time reference. From sending to receipt takes at most 0.05 seconds, and from receipt to readiness at most 0.40 seconds, including interpretation and preparation. Once ready, the receiver can wait and trigger the event at the target.

Sending at 1.65 seconds gives a readiness bound of 1.65 + 0.05 + 0.40 = 2.10 seconds. The limits alone do not guarantee readiness by 2.00 for that send. They do not imply a miss either. For example, delays of 0.02 and 0.30 give readiness at 1.97; delays of 0.03 and 0.40 give 2.08. Both histories respect the stated limits. To reject a guarantee for this particular installation, establish that a late history is attainable there or give another proof of the violation. For example, a synchronized record of this installation receiving the cue at 1.68 and becoming ready at 2.08 on an admitted run would establish that late case. Sending at 1.50 instead gives readiness by 1.95, leaving at least 0.05 seconds. This conclusion holds even if the two maximum delays never occur together.

Use the earlier send if the target is known and can be sent by 1.50. A record of this run can establish when the receiver was actually ready or triggered the event. If the order concerns sound reaching an audience, include the path from triggering to that acoustic event. If a change in delivery or preparation could use up the margin, reassess that bound; a design task can finish with an arrangement that supplies enough advance time.

#### RHY.9:5.2 - Preserve the sound while changing cue access

A constructed ensemble passage requires a player to sustain an already learned brush motion while making an accent with the other hand. The partner needs a visible preparation cue before entering. Suppose the accent stays on time in the third arrangement and the partner can see the cue before deciding to enter. The pair records the following results.

| Arrangement | Sustained motion retained | Partner enters without an added pause | Following action retained |
| --- | --- | --- | --- |
| Use the occupied hand to point | No | Yes | No |
| Keep the playing actions, leave the cue obscured | Yes | No | Yes |
| Keep the playing actions and expose an existing preparatory cue by changing the partner's position | Yes | Yes | Yes |

Retain the third arrangement under the observed conditions. Changing the partner’s position makes the existing cue accessible while both playing actions and the following action continue. If the performance position keeps this cue hidden and cannot change, the passage needs another way to make the cue accessible. Their timely joint entry can settle the choice of arrangement for this passage. Suppose the brush player is free to choose a short or a long pause. Compare what the partner can tell before the first movement that must differ. If all the available cues are still the same, seeing the gesture cannot guarantee the right entry for both pauses. If they differ in time, use §4.4 to assess actual following. An unannounced choice may help if existing evidence leaves that rehearsal question open.

#### RHY.9:5.3 - A beat gesture preserves reference but not sound duration

A learner recites an onset-syllable pattern while a teacher marks every beat. The gesture locates even an unspoken beat. To establish whether the earlier sound continues or a rest occurs, use the duration-bearing score, a timed demonstration or an agreed instruction that specifies it.

Use RHY.5 to choose a representation when one is needed and RHY.6 to check its correspondence with the performance. If the teacher also demonstrates the durations, the gesture marks the beats and the demonstration guides sustain and release. If either source becomes unavailable, identify which part of the performance can still be specified.

### RHY.9:6 - Bias-Annotation

The examples use visible and audible cues. Contact, proprioception and an equipped display can also guide action. Establish what the performer could perceive and use in the conditions of interest. A mathematical upper bound from a stage controller applies to the controller as specified.

### RHY.9:7 - Conformance Checklist

- Identify the receiving action and the timing information it needs.
- Establish which production, cueing and simultaneous demands fit together, which conflict or which relation remains open.
- For an advance cue, compare the available time with the delay and preparation that can occur together. Give the bounded guarantee, attainable failure or remaining uncertainty that follows. For a claim about an actual entry or its cause, identify the evidence for that claim.
- Examine the receiving relation at the relevant point in the passage, including continuation or recovery when it matters.
- Distinguish a proposal, what its timing calculation establishes and any performance supported by observations.
- Reconsider an earlier conclusion if a condition on which it depends has changed.

### RHY.9:8 - Common Anti-Patterns and How to Avoid Them

| Failure | Repair |
| --- | --- |
| Remove all non-sounding movement as wasted effort | Check whether it supplies preparation information to another performer. |
| Treat an attack as a sufficient cue for a simultaneous action | Establish advance reference or preparation when the receiving action requires it. |
| Add a signal that occupies a hand or attention already needed for performance | Identify the overlap. When a change is needed, consider reallocating the cue or changing access. Use the constraints of the arrangement to assess a proposal and suitable performance evidence to establish how the actions worked together. |
| Infer shared understanding from cue visibility | Establish which event each participant takes the cue to mark. Use RHY.10 if the reference is ambiguous. |

### RHY.9:9 - Consequences

Changing the sightline or timing of a cue can make an existing capability usable. The passage may reveal a coordination the performer has yet to acquire or a cue the current arrangement conceals. Additional practice alone cannot restore access to a hidden cue. Additional signals cost time or attention and may be unnecessary for this receiver.

### RHY.9:10 - Architectural Rationale

The cue has to be produced, reach a receiver and arrive in time for the receiving action. A preparatory movement can identify an event before it happens. A second channel can carry the cue while the first is occupied with producing sound. Improving one contribution in isolation may make their joint use harder.

When a change is needed, adjust the arrangement enough to make the rhythmic contribution usable. Check access to timing information and the ability to perform the required actions together as separate conditions.

### RHY.9:11 - SoTA-Echoing

[Bishop and Goebl](https://doi.org/10.1177/0305735617702971) compared features of cueing movements with the timing of followers’ entrances in duos. Peaks of acceleration could indicate beat position, while the relation between gesture timing and starting tempo varied. Look for the feature that conveys the needed difference (§4.3). An alignment found in the recording leaves open when this player recognised it (§4.4).

Gao and colleagues’ [Shimon study](https://doi.org/10.3389/frobt.2024.1461615) compared gesture conditions while pianists followed a preprogrammed robot. Head-plus-arm gestures helped in the changing-tempo conditions. The constant-tempo comparison did not show that benefit. The study supports considering this cue for anticipation under comparable conditions. The robot’s preprogrammed part left mutual adaptation untested.

Lau and colleagues’ [robot ensemble integration](https://doi.org/10.7717/peerj-cs.2632) connects mechanical realization and timing communication. The improved alignment at the end of the piece gives a reason to examine those dependencies. Alignment within a phrase requires evidence from that part of the performance.

Cha’s [Takadimi reconsideration](https://doi.org/10.1177/0305735614528063) identifies missing duration information. [Hoffman's teaching recommendation](https://www.takadimi.net/teachingWithTakadimi.html) uses beat-keeping movement, and Birch and Walsh’s [conducting proposal](https://www.music.org/images/conf/reg/ne/2022_NE_Schedule_20220214.pdf#page=18) offers a response to Cha. A beat reference can locate the next unarticulated beat. Sustaining or releasing a sound also requires duration information. The teaching proposals leave their comparative effectiveness open. This allocation method combines the contributions. Reconsider a cue when its usefulness to the receiver, accessibility or competing demands change.

### RHY.9:12 - Relations

Use MDPE.3 to configure the wider performing whole, RHY.3 to construct the carrier and articulation together, and RHY.4 to distinguish a physical or recorded mark from the timing the performer can use. RHY.5–RHY.6 address representations and their correspondence. Use RHY.10 for shared reference and correction, RHY.11 for simultaneous layers and RHY.12 for human practice when the allocated part calls for it. RHY.14 can supply a stronger performance or response comparison when the question warrants it.

### RHY.9:End

## RHY.10 - Establish a Shared Rhythmic Reference and Coordinate Phase, Tempo, and Correction

> **Type:** Method
> **Status:** Stable

### RHY.10:1 - Problem frame

**Use this when** the question concerns how performers locate an entry, beat, cycle position or phrase together. Even with a cue accessible to both, they may use the same spoken count and place it differently, drift apart or lose their relationship after a pause or change of pace. A recorded passage can also show how they stayed coordinated. If the required cue is inaccessible, examine that arrangement with RHY.9.

Identify the shared reference, the intended placement and any adjustments or recovery the passage calls for. The result may be an explanation of an observed coordination, an arrangement the performers can use, or a specific limit due to a missing cue, interpretation or capability.

Keep established coordination when it serves the passage. A deliberately delayed accent or expressive change of pace can already have the intended relationship to the other part. Preserve that relationship when considering a correction against an even click.

### RHY.10:2 - Problem

Matching pace leaves the entry and grouping open. Starting together leaves room for later drift. A visible beat may have several relations to an offbeat or cycle boundary. Correcting every difference can erase intended phrasing or lead performers to chase one another’s corrections.

### RHY.10:3 - Forces

| Force | Practical tension |
| --- | --- |
| Common reference and distinct parts | Performers need a usable relationship without making every action identical. |
| Prediction and feedback | Preparation relies on an expected continuation, while new information can require adjustment. |
| Responsiveness and stability | Rapid correction can reduce one discrepancy and create the next. |
| Support and independence | An external count can sustain performance without establishing unaided continuation. |

### RHY.10:4 - Solution

#### RHY.10:4.1 - Establish the reference the passage actually uses

Locate the entry, any recurring reference and the larger grouping the passage needs. Use a performance, notation or ordinary language to establish which event or feature marks each landmark. A pulse, a cycle beginning and a phrase accent may coincide once and diverge later.

When performers interact, identify the landmarks their parts need to share. Between successive shared landmarks, which divisions and movements may each performer choose independently? One player can count two equal divisions and another three over the same span. Even without a count, check how the players will recognise the next place to meet ([RHY.11 §5.1](https://fpf.tools/RHY.11:5.1)).

Use RHY.4 if the physical mark and the cue the performer receives disagree. Use RHY.9 if a necessary cue is unavailable during the passage.

#### RHY.10:4.2 - Distinguish placement, pace and grouping before correcting

Establish the intended relation from the phrase, score or players’ agreement. Is it coincidence, a deliberate offset, alternation or a common phrase arrival? What variation would still serve the music and the people performing it? Match the events that should correspond, including the return after a gap. Compare each with its intended place. If several matches remain possible and the correction depends on which is right, [check the correspondence](#rhy1442---match-events-without-concealing-omissions-or-additions) first.

- A roughly constant displacement at an otherwise matching pace calls for a placement question.
- A displacement that accumulates across comparable events calls for a pace, period or changing-delay question.
- A correct local beat with a wrong entrance can call for cycle position or grouping.
- A missing response during sustained sound or silence can call for a continuing reference or an unresolved duration.

These observations suggest explanations that can coexist. Changing delivery delay can resemble tempo error, and deliberate phrasing can resemble accidental lateness. When a consequential distinction remains open, use any adequate existing comparison or consider a small change that could distinguish the explanations. For source pace versus cue delivery, an independent source reference or a suitable second cue channel may settle the question. For matched events on a common time reference, the interval between receipts equals the source interval plus the change in delivery delay from the first event to the second ([§5.4](https://fpf.tools/RHY.10:5.4)). Obtain a further timing observation when what it could establish for the explanation or correction justifies the work.

**After silence, distinguish three results.** Compare the first attacks with the intended relation. If sustained alignment is called for, look for the first point from which the players stayed within tolerance for the specified span. Report how long that took from re-entry or how far the observation allows you to tell. To check pace, compare the beat intervals after re-entry with the intended intervals, even if the players never settled together. If only the entrance failed, keep the pace. When the players agree on the place in the phrase, work back through [the preparation and cue](#rhy943---make-the-information-usable-before-the-dependent-action) for that place. If they keep exchanging the lead while trying to recover, examine their combined corrections (§4.3). If they settle together but the music moves away from the intended pulse, compare both parts with that pulse. In a passage with only an agreed entrance and release, check those meetings directly.

#### RHY.10:4.3 - Choose how performers follow and adjust

Identify who can still adjust and which information each performer uses at this point in the passage. Who can change their timing in response to whom? What can each performer tell about those possibilities? A source can supply a reference without being able to follow. With a fixed recording only the live player can adjust (§5.2). Responsive partners can share adjustments throughout or let one lead. If the lead changes, identify what marks the handover and check that the others can recognise it before their next choice depends on who leads ([RHY.9 §4.3](https://fpf.tools/RHY.9:4.3)).

**What have the players agreed to do?** If the players need an agreement, ask each to name or show the cue and what they expect each part to do next. If the answers differ, could both fit the phrase? Settle what must hold together, who may still choose what and when the others need to know. Have the players confirm those terms. If the question concerns only what the cue conventionally means, use the established convention ([RHY.9 §4.1](#rhy941---recover-the-contributions-and-their-receivers)).

**Did they play it that way?** If only the timing matters, compare the corresponding arrivals with the intended relation, including any planned offset and permitted variation. Players can meet that timing by counting independently. To establish following, trace the sender’s available choices, the signal that reached the follower in time and the follower’s response to it. To assess a contribution that involves answering a responsive partner, keep the partner in the task. For an account of mutual adjustment, establish the needed dependence in each direction.

For a new arrangement, work back through each performer’s part. How long could the same preparation serve the alternatives? Would the player recognise the change in time to make the movements it requires? Give the cue and its meaning in time (§4.1). A demonstration or a short joint passage may help the players learn to respond. Two players can enter together and read the same nod differently. One accents the note and keeps the pace while the other takes up a faster tempo. Conversely, both can accept the nod as the sign to change pace and one can still miss the entry.

**How much should each partner adjust?** On one time reference, project where each would arrive at the next meeting if both continued as planned. For an unchanged pace, add the time for the remaining beats at each player’s pace to that player’s last arrival. Include any intended change before the next meeting. From B’s projected time minus A’s, subtract the intended difference in the same order. A planned delay of B counts as positive. Call this signed error `e`. If A shifts by `u` and B by `v`, counting delays as positive, the new error is `e + v − u`. To achieve the intended time difference exactly, A would have to shift by `e + v`. If the acceptable error runs from `L` to `U`, A may shift by any amount from `e + v − U` to `e + v − L` that A can actually perform. A negative delay calls for an advance.

First take B’s rule as given. If A can choose the shift directly, intersect the ranges across all situations A cannot distinguish in time. Keep only shifts compatible with preparing the following action. If A chooses a movement, check its effect in each situation. One movement could work even though no fixed shift would. When both partners can change their rules, choose them together before ruling out the arrangement. If no choice works, change who adjusts, arrange an earlier cue or revise the continuation.

**Can the partners make those adjustments together?** To find one workable plan, give each partner one response for each group of situations that partner cannot distinguish in time. In each situation use the same resulting shift in all comparisons involving that arrival.

**Who keeps the choice?** If B can still choose when to come in, try every entry B may choose from the preparation already made. Where A still cannot tell the choices apart in time, find a response A can use throughout. Could A prepare for them all and vary the stroke later? If both may choose independently, check every combination they may make ([RHY.6 §4.4](#rhy644---perform-the-receiving-operation-and-return-its-result)). For a fixed projected error `e`, suppose the players may independently choose any shifts in their respective closed, bounded windows. Pair B’s earliest entry with A’s latest. That gives the smallest possible `e + v − u`. Pair B’s latest entry with A’s earliest for the largest. If the permitted errors form an interval and it contains both extremes, it contains all the errors between them. If either falls outside, the players could miss the target while each keeps to their own window. Check the movements and continuation too. With linked choices, use the combinations the players can actually make under their agreement.

**Which responses can we rule out?** With fixed cues and finite options, start with a choice that has few alternatives. Rule out responses it makes impossible in any of the situations it must cover. If no response remains, try the next combination. Check each complete arrangement against all the demands, including preparation and recovery. To rule out every arrangement, account for every combination by a failed check or a conflict that excludes all its completions. Where a response alters what happens or becomes observable next, [follow the continuations it leaves open](https://fpf.tools/C.43:4.3).

**When can we choose the shifts by calculation?** Use this shortcut when the shifts leave unchanged which situations each player can tell apart in time, each player can choose a shift directly, and bounded closed time windows and bounds on differences fully describe the joint demands. Give the player one shift to use throughout each set of situations they cannot distinguish at that decision. Include the bounds from every situation in that set. Require `L ≤ e + v − u ≤ U`. This gives `v ≤ u + (U − e)` and `u ≤ v + (e − L)`. Begin with each shift at its latest permitted value. Whenever `y ≤ x + d` fails, lower the upper limit for `y` to the current limit for `x` plus `d`. Every feasible choice must respect the new limit since it already respects the old ones. Falling below an earliest time proves a conflict. Trace the reductions back to the demands that caused it. When every bound holds, the resulting shifts work together.

Suppose the list of bounded windows and difference constraints is finite and all endpoints and bounds are rational in one time unit. Each reduction then uses at least one step of a common subdivision, so this procedure stops. For many small steps, [combine bounds along paths instead](https://fpf.tools/CMP.1:5.1). For a window `[p,q]` on shift `x`, introduce a shared reference `z` and add `x ≤ z + q` and `z ≤ x − p`. Draw an arrow from `x` to `y` of length `d` for every bound `y ≤ x + d`. From a new source with zero-length arrows to every variable, find shortest paths allowing negative lengths. A cycle of negative total length would require a shift to be strictly earlier than itself. This rules out the arrangement. Otherwise denote the shortest distance to each variable `x` by `D(x)`. Read its shift as `D(x) − D(z)`. The path to `x` followed by the arrow to `y` gives `D(y) ≤ D(x) + d`, so every bound holds.

**Will the next correction undo this one?** When corrections alternate or grow, compare smaller corrections, a clearer reference or having one performer hold a steady pace for a while. What would each change leave of the intended phrasing? A reversal can accompany either convergence or divergence.

With equal unchanged periods, a constant intended offset and no other disturbance, the next uncorrected error repeats the present error. If A delays by `a e` and B advances by `b e`, each repetition multiplies the error by `1 − a − b`. For fixed gains a nonzero error shrinks in magnitude exactly when `0 < a + b < 2`. A sum above one reverses its sign. Compare with the phrase the performers intend to preserve. When the pace or cue delay changes, project the two arrivals again.

**What changes when the group grows?** Suppose `n ≥ 2` performers have the same fixed period and compatible fixed intended offsets. Pick one landmark as zero for the intended offsets. Starting from that zero, add the intended differences along the linked parts. If another route gives the same player a different offset, resolve that conflict first. If no chain reaches another group of players, its place relative to the first is still open. Agree on a link or supply that placement before using one correction across both groups. Check the assignments against all the parts. Subtract each player’s offset from their arrival time to obtain `xᵢ`. Everyone uses the same preceding meeting, with no disturbance or further delay. Each can make the full adjustment and shifts a fixed fraction `g` of the way towards **each** other performer's value of `x`, adding those shifts. For performer `i` they sum to `g(Σⱼ xⱼ − n xᵢ)`. For any pair, take the difference between their next values of `x`. The common period and the common sum cancel, so every signed discrepancy is multiplied by `1 − ng`. Nonzero discrepancies shrink exactly when `0 < ng < 2`. A response that works in a pair can amplify errors in a larger group. The shifts sum to zero because each pair contributes opposite amounts. At `g = 1/n` everyone reaches the old group mean advanced by one period. If the whole group was late, this still leaves it late.

For a shift proportional to the discrepancy from the **mean of the others**, the fraction of the way each player moves towards that mean is `h = (n − 1)g`. To retain this gain as membership changes use `g = h/(n − 1)`. For a nonzero discrepancy, moving towards that previous mean or staying put without overshooting requires `0 ≤ h ≤ 1`. Shrinking pairwise discrepancies alone can allow larger gains (§5.2). For a desired multiplier on the gaps, compare the players’ times after subtracting the intended offsets. Should the order of these adjusted times stay the same or reverse? For nonzero gaps use a positive multiplier `r` to keep the order, a negative one to reverse it and zero to close the gaps. Subtract it from one and divide by the number of players to get the share per partner, `g = (1 − r)/n`. Recheck both conditions if both matter.

Before using the gain, check that each player can obtain the required differences or their sum in time. Can they make the resulting shift and still prepare the following action? A player who has already committed to the next attack may be able to change only a later one. Project those arrivals again with the shifts the players can actually make. The same multiplier need no longer apply. Comparing the players only with one another leaves a common drift undetected. Compare with a reference independent of the correction to judge alignment with that reference. To guide an actual adjustment use only information available before the movement must change. An estimate that uses later arrivals can help reconstruct a performance after the event.

Even an exact match to the intended time difference leaves open who adjusted. Adding the same shift to both partners leaves the error unchanged. To distinguish their corrections, compare each actual arrival with its own uncorrected projection. Allow the range of arrival times supported by the uncorrected pace, disturbances and measurement error. If the observed arrival fits that range, timing alone may leave a response indistinguishable from no correction. To establish following, also trace the signal that could guide that correction and its use.

A controller can apply explicit feedback gains. Performers can also learn to adjust without calculating a coefficient. Interpret a model’s parameters under the assumptions of its particular mechanism. A fitted gain leaves the performer’s conscious strategy open.

#### RHY.10:4.4 - Preserve reference through gaps and plan a return

When later entry depends on a continuing reference, identify or provide what carries it through rests, sustained actions and unarticulated beats. Possibilities include a familiar internal pulse or count, visible or felt movement, a partner’s continuing part, or a timely cue. A score can tell you how many beats to wait. What lets you track them through the gap or recognise the return in time to prepare?

A gesture on each beat can locate a landmark. When the passage also requires a particular sound, establish whether it continues, stops or changes between landmarks. Use RHY.5–RHY.6 if the available material leaves that duration or its correspondence with the passage unclear.

If the passage needs a recovery plan, identify a recognizable re-entry that the performers could make after losing the reference. In a live passage, they may rejoin at a familiar landmark without restarting. If preparation time is too short, simplify, wait for a later agreed point or stop under the practice’s conditions. For a past performance, report the return or stop that the evidence supports.

#### RHY.10:4.5 - Try entry, continuation, change and recovery where needed

Examine the portion of the passage and the disturbance that matter to the question. For a proposed arrangement, check the timing, cues and permitted responses against §§4.1–4. To assess an actual performance, start with suitable observations of it. Consider a trial for an unresolved question about what the players can do under those conditions. A stable entry establishes that entry. A tempo change or a relation inside a phrase requires evidence from the corresponding part of the performance.

Compare the observed relationship with the intended one, including the sound, movement and partner task that must continue. When a correction restores the intended relationship and preserves those contributions, retain it. If the ensemble cannot enact the relation, examine the coordination with RHY.11. Use RHY.12 when practice by the players can supply the missing contribution.

Finish when the evidence supports the requested explanation, performance assessment or practice choice, or when you can state its limit. A local trial may suffice. Use RHY.14 for a stronger comparison and RHY.13 when the question concerns transfer or retention.

Reconsider a reference, following relation or recovery when a change of partner, tempo, grouping, cue, equipment or support affects it. Use established relations that still fit.

### RHY.10:5 - Archetypal Grounding

#### RHY.10:5.1 - A placement difference and accumulating drift

A constructed reference has event times 0.00, 0.50, 1.00 and 1.50 seconds. In the first response the events occur at 0.08, 0.58, 1.08 and 1.58 seconds. Each occurs 0.08 seconds after the corresponding reference event, and the intervals match. In the second the times are 0.00, 0.52, 1.04 and 1.56 seconds. The events are 0.52 seconds apart and their displacement from the reference grows by 0.02 seconds per interval.

Suppose the controller should coincide with the reference, the events have been identified correctly and the controller can re-enter at the future 2.00-second landmark. For this correction, the controller sets the output interval directly and the reference continues at its stated pace. In the first response, keep the 0.50-second interval and correct entry placement. In the second, shorten the interval to 0.50 seconds and re-establish entry at 2.00 seconds.

The times identify the change needed at the output. If the measurements come from a receiver, a growing delivery delay can yield the same series while the controller already runs at the required pace. Use §5.4 to locate the correction when that difference matters. Explaining a human performance requires evidence about that performer and passage. If the intended phrasing included an offset of 0.08 seconds, the first response would already meet the intended relation.

**The right pace after a missed entrance (§4.2).** Suppose two players agree to enter at the same instant after a rest. The leader chooses the shorter pickup. The second player enters 80 ms later than the leader and both continue at the intended pace. Both count the same number of beats. The pickup is their only signal for this choice. From the playing position the first difference between the leader’s short and long pickups becomes visible only 60 ms before the earlier entrance. The second player needs 100 ms from recognising the choice to sounding the note. Even immediate recognition leaves a shortfall of 40 ms for that entrance. That rules out following this cue in time with this preparation. The calculation leaves the cause of the observed 80 ms gap open. Ask the leader to show the difference earlier, or find a common preparation that leaves at most 60 ms of work, including recognition. To assess the revised performance, include the next beat. If the score instead requires the second player to echo the first 80 ms later, the same gap already fits. For that echo the visible difference leads the target by 140 ms. With the same 100 ms after recognition, at most 40 ms remain to recognise the difference.

#### RHY.10:5.2 - Two complete corrections can undo each other

Consider two ideal controllers that produce matched events with the same period. B is 0.10 seconds later than A. A delays its next event by a fraction `a` of the difference and B advances its next event by a fraction `b`. With no other disturbance, their next difference is `(1 - a - b) × 0.10` seconds.

If both correct the full difference, `a = b = 1` and the new difference is −0.10 seconds. The order reverses and the gap is as large as before. With `a = b = 0.5` the model gives zero difference at the next event.

The gains in this calculation belong to the stipulated controller. In a performance, delivery delay, noise, preparation and intended expression can change the useful adjustment. Examine what both participants’ corrections do together.

Suppose the only observations retained are the initial 0.10-second difference and a zero difference at the next event. Within this model they establish `a + b = 1`. They fit A making the whole correction, B making it, or both correcting by half. The shared landing can meet the ensemble's criterion in all three histories. To assign the following role to B on that evidence, distinguish B's own response to A. Individual event times from the same duet, with known uncorrected times and the stated model, can separate these corrections. In a human duet use evidence of the cue and the choice B actually made. An adequate observation from ordinary rehearsal can suffice.

Replace A by a fixed recording of the same part. The same result is possible with B doing all the adjusting. B can practise following that recording. The recording cannot tell us whether B could lead a partner through a change. Check whether B could even tell which sort of partner was present before inferring how B chose to respond (§4.3).

**Can a correction go too far even when the gaps shrink?** Give three players equal periods and the same intended arrival. Their offsets from the reference are 0, 0 and 60 ms. With `g = 0.6` per partner, each of the first two delays by 36 ms and the third advances by 72 ms. Next time their offsets are 36, 36 and −12 ms. The largest gap has fallen to 48 ms. But the third player has moved past the previous mean of the other two, and each of the first two has moved past 30 ms. Here `ng = 1.8` and `h = 1.2`. A limit of one on `h` would cap the gain per partner at 0.5. With `g = 1/3` the offsets all become 20 ms. The players now arrive together, still 20 ms late against the reference.

Now suppose the third player has already begun a stroke that fixes the next arrival at 60 ms late. Each of the others can delay by at most 20 ms without losing the following action. Applying their shares of the `g = 1/3` correction gives 20, 20 and 60 ms. The remaining gap is 40 ms. Could a different division close it? Even at their latest the first two arrive 40 ms before the third. If the phrase allows that gap, those shifts suffice for this meeting. If the players must coincide, look for an earlier indication before the stroke becomes fixed or agree where to rejoin (§4.4). At the next meeting use the arrivals the players can actually reach.

#### RHY.10:5.3 - Continue through a silent or sustained span

A constructed four-beat phrase has beats at 0.0, 0.5, 1.0 and 1.5 seconds and a new phrase at 2.0. Its first sound starts at 0.0. The supplied score says it continues for one second, followed by a one-second rest.

An onset-only recitation marks the first sound and the next phrase. A familiar four-beat gesture locates the intervening beat and cycle positions. The supplied score or timed demonstration specifies one second of sustain followed by one second of rest. Together these contributions specify when to release and when to re-enter.

Suppose the learner can already sustain and release the sound, performs the given durations and enters the next phrase while using the gesture. This observation supports the coordination with the gesture available. Use RHY.13 if the question concerns performance after the gesture is withdrawn.

#### RHY.10:5.4 - A changing delivery delay resembles a changed pace

In a constructed remote-cue case, the receiver obtains events at 0.10, 0.62, 1.14 and 1.66 seconds. Their 0.52-second intervals fit both a source whose period is 0.52 with constant delivery delay and a source whose period is 0.50 with growing delivery delay. The intended coordination is with the source performance.

Take the event matches and times as exact for this comparison. A source-side record aligned to the same time reference gives 0.00, 0.50, 1.00 and 1.50 seconds. Subtraction from the matched received times gives delays of 0.10, 0.12, 0.14 and 0.16 seconds. The delivery delay grows while the source period stays at 0.50 seconds.

The source period can remain at 0.50 seconds for the proposed repair. For an alternative channel, a constant delivery delay preserves the intervals but shifts receipt by that delay. Compare it with the time left for preparation (RHY.9 §4.3). To assess actual coordination, use a suitable joint observation or a feasible trial if needed. The calculation leaves the human response and the component responsible for the delay open.

If the source-side times were 0.00, 0.52, 1.04 and 1.56 seconds, the same received series would give a constant delay of 0.10 seconds. A further question could ask whether the source pace of 0.52 seconds was intended. Without an adequate second reference, report both explanations as open. For a needed further distinction, consider a feasible comparison with a familiar cue that would distinguish them.

### RHY.10:6 - Bias-Annotation

The calculations use periodic matched events to make the alternatives visible. For changing tempo, unequal subdivisions or continuous cues, use the landmarks and received features relevant to that performance. Estimates of human reaction or correction need evidence about the corresponding task and performers.

### RHY.10:7 - Conformance Checklist

- Entry, local beat and larger grouping are distinguished where the passage needs them.
- Establish the intended placement before treating a measured deviation as an error.
- Establish whether the proposed or observed adjustment fits the available cues and preparation, or identify which condition remains open.
- Where entry depends on a reference or on duration across a gap, identify the source for each property the entry needs and any material limit on what it establishes.
- Which cue did the players agree on, what did it settle and what could each still choose? For a proposed arrangement, can the partners keep those choices and still meet the demands of the passage?
- For the timing of an entrance or ending, compare the arrivals with the intended relation at that point. For a claim that one performer adjusted to another, identify the cue and response that support that direction of adjustment. If recovery is required, identify an achievable return or the constraint that prevents it.
- Limit a local success to the conditions it supports and revisit a conclusion when a relevant condition changes.

### RHY.10:8 - Common Anti-Patterns and How to Avoid Them

| Failure | Repair |
| --- | --- |
| Give everyone the same tempo and assume they will enter at the intended times | Keep the intervals fixed and shift one player’s start. If that changes the entry, specify its cycle or phrase position and what identifies it in time. |
| Chase every local accent as a lasting change of pace | Interpret the cue in the passage and distinguish local placement from period change. |
| Ask both partners to correct the full discrepancy | Project the next time difference and subtract the intended difference for that meeting. If both partners correct that whole error and nothing else changes the projected times, they reverse it. Choose feasible shares that reduce its magnitude (§4.3). |
| Infer internal coordination from a shared final arrival | Examine the particular internal relations the receiving task needs. |
| Infer unaided capability from continuation with support | State the support that was present. Use qualified evidence under unaided conditions, or test without that support if such a claim warrants a new test. |

### RHY.10:9 - Consequences

Performers can preserve an expressive timing difference and repair an unintended one. Distinguishing placement, pace, grouping and support shows why the same instruction to “keep time” might lead to incompatible corrections. A direct observation can settle many local questions without a quantified control model.

### RHY.10:10 - Architectural Rationale

Rhythmic coordination depends on which reference relates the actions and who can use whose information. Even with a shared vocabulary and the same nominal tempo, performers can disagree about a cycle boundary or whether to adjust. Establish what relationship they intend, what information sustains it and what adjustment occurred or is proposed.

A performer may identify the right beat and still lack time or technique to prepare the action. Changing a cue arrangement may solve the timing problem. Developing the ability to carry out the action addresses a capability problem.

### RHY.10:11 - SoTA-Echoing

Carvalho and colleagues’ [Kalman-filter ensemble model](https://arxiv.org/abs/2411.05971) distinguishes phase and period correction and allows the gains to vary. The reported quartet experiment used retrospective smoothing with phase correction. The formalism can help estimate a specified mechanism. Its retrospective result leaves the choice of a live controller and its gains open. Section 4.3 specialises [equations (3)–(4)](https://arxiv.org/pdf/2411.05971#page=2) to phase correction alone, using times relative to the intended placements. [Wing and colleagues (2014), equation (2.1) and Appendix A, (A1)–(A3)](https://doi.org/10.1098/rsif.2013.1125) give the ensemble model and derive the multiplier for equal gains, the stability range and the gain minimising asynchrony variance under their assumptions. We apply the multiplier in §4.3 without disturbances after allowing for fixed offsets. Section 5.2 checks an additional requirement on each player’s movement relative to the previous positions of the others. Which adjustments the participants can choose and perform together depends also on their cues and time windows.

In Li and colleagues’ [2026 violin study](https://doi.org/10.1038/s41598-026-46205-6), auditory correction depended on the performance conditions. The study did not find the predicted general increase in adjustment towards a recording. Keep the distinction between a partner’s ability to respond and what a performer could recognise about that ability (§§4.3, 5.2). After a change in cues or task, check which information and adjustments remain available. For a claim about actual responses, seek a new comparison only where existing evidence no longer suffices.

[Acosta and colleagues (2026)](https://doi.org/10.1525/mp.2026.2437360) varied visual access and the length of silences in guitar duos. First-onset synchrony and the time to settle were more sensitive to these conditions than estimated tempo. Section 4.2 uses the three observations to locate a correction. To credit a particular gesture, follow the signal and response in that performance (RHY.9 §4.4).

Nelson’s *Solkattu Manual* (2008), printed pp. 15–17, describes performing a phrase against a continuing gesture. Cha’s Takadimi critique identifies duration and unarticulated reference positions that an onset-only account can omit. These contributions explain how a beat gesture can locate positions in a gap while a score or timed demonstration supplies the sustain and rest in §5.3.

### RHY.10:12 - Relations

Use RHY.4 to establish which events or received features a timing claim concerns and C.27.TA §4.4 to relate their timing. Use C.27 to assess what those timings establish. RHY.9 addresses cue access and RHY.11 the simultaneous parts related by the reference. Use RHY.12 for practice by a human performer, RHY.13 for support dependence or transfer, and RHY.14 when the question requires a performance or response comparison.

### RHY.10:End

## RHY.11 - Coordinate Simultaneous Rhythmic Layers

> **Type:** Method
> **Status:** Stable

### RHY.11:1 - Problem frame

**Use this when** the question concerns how rhythmic parts work together. A performer may be able to produce each part alone and lose their intended relationship in combination. The voice may copy the beat gesture’s accents, a continuous movement may stop at each instrumental attack, or two regular sequences may require the same mechanism at incompatible times. The same method can explain a successful joint performance or assess a proposed one.

Identify what each part must retain and how it relates to the others. For a design task, construct a combination and check it against the passage. Try it when a feasible joint attempt would supply needed evidence. Report the observed coordination, the feasibility of a proposal or the particular conflict or missing capability the evidence supports.

Use an adequate joint performance and the evidence of it for the question it answers. Develop a practice sequence when the task calls for acquiring or recovering that capability.

### RHY.11:2 - Problem

A time line can show the intended coincidences, offsets and independent groupings of the parts while leaving their joint execution open. Aligning all their accents may make performance easier and remove a relation the passage requires. Examine what performers or mechanisms must do together as well as what the notation and separate performances establish.

Consider a regular pulse with accents that can move relative to it. An accent may shorten the next pulse interval or interrupt the sustaining movement. The supporting movement may also pull the accent towards a convenient turning point. The intended performance preserves the pulse and the chosen placement of the accent. Learning a fixed figure can make that figure available at the practised tempo and with the practised support. A claim about choosing different placements needs evidence of that range.

Even when both parts are on time, an accent can obscure the answer. If the performer can choose where to put it, what in the phrase suggests a place to try?

### RHY.11:3 - Forces

| Force | Practical tension |
| --- | --- |
| Common landmarks and distinct organization | Shared points aid coordination while the parts retain different intervals, accents or grouping. |
| Parts and whole | A part may be easy alone but conflict with another action, support or cue. |
| Analytical subdivision and practical attention | A finer grid can expose relations while overwhelming the performer. |
| Simplification and preservation | Removing an ornament can help coordination but removing the essential difference changes the task. |

### RHY.11:4 - Solution

*What must each part keep doing? Where must we meet, and where can we move independently? Who keeps time through the gaps? Which movements, signals and demands on attention overlap? What can we prepare together before we know the next choice? When must the movements begin to differ? Will we know by then where the next beat falls? Can we still recover for what follows? If an accent slips, did the supporting pulse move too? What can we change while keeping the relation the passage needs? How will we hear, see or feel whether it holds?*

#### RHY.11:4.1 - Recover what must obtain together

Identify the contributions that overlap and who or what produces each. For each, specify the order, duration, grouping, accent or continuous course the passage requires.

Include the entry and following action when they affect the answer. A combination may work until the last accent and prevent the continuation. Use adequate descriptions from RHY.2 and representations from RHY.5 when available.

Which relations must survive the overlap? Check what has to continue across each boundary in another part, including any span with no audible event (§§5.2–3).

#### RHY.11:4.2 - Find the relations that make joint timing recoverable

Locate the relevant shared landmarks, intended displacements and intervals. If two parts divide the same span into equal intervals, for instance two in one part and three in the other, subdivide until the number of units is a multiple of both counts. Six units suffice here. Mark each part’s events against the same start, retaining its grouping. A common subdivision can also show coincidences and alternation in other periodic parts.

Use a few shared arrival points or a demonstration when a fine count would add little or distract the performer. For a continuous contribution, relate a rise, turn or release to the other part and retain the course between those landmarks when it matters.

Use the relation the passage actually calls for. If the performers need meet only at agreed points, locate those points, derive what each must do to reach them and leave the intervening timing free within those limits. Such a passage can be specified without a common repeating grid. A singer may stretch a phrase over a held chord. Work back from the joint release to the breath or movement that will bring the players together. Leave the singer free to shape the line between the entry and the release.

#### RHY.11:4.3 - Check simultaneous demands, not just separate schedules

Identify which body parts, performers or mechanisms produce the actions. Check overlapping preparation, recovery, attention and access to cues. If allocation or access prevents a contribution, describe the conflict. Use RHY.9 to change the arrangement when a repair is requested.

A rhythmic layer is a course of events or movement with a role in the passage. A constituent method is part of how an encompassing action is performed. To identify the layers, trace what has to continue against what. To identify the methods, ask how each action contributes to the whole. Several operations may sustain one layer. One action may serve several layers. Performing two layers together does not make either method a constituent of the other (§§5.1, 5.4). A pulse can pass from one player to another. The two players may need different techniques to sustain that one layer. Keeping balance throughout a turn contributes to the turn even when it adds no rhythmic layer of its own.

**Who must sustain the reference?** Trace the required events back to what must continue between them. Identify who can supply that continuity, which support is allowed and who has to respond to changes. To establish responsibility use the agreed parts. To attribute an actual contribution, look for an observation that would differ if someone else had supplied it.

Find evidence that distinguishes the actual sources. Use a record that separates the contributions, a reliable account of who supplied each, or conditions that exclude all other sources. If the question is what someone could do without help, keep track of any reference they could still use ([§5.4](https://fpf.tools/RHY.11:5.4), [RHY.13 §4.3](https://fpf.tools/RHY.13:4.3)).

Follow each part from the first preparation through the return to a position from which it can continue. Where one player hands over to another, who keeps the pulse through the change? What can the incoming player hear, see or feel in time to take over before the other lets go? At the intended pace, work back from the next change through the handover. If the incoming player cannot start until after the outgoing player must stop, they cannot maintain continuous support. If joint execution still needs checking, use a record or try the overlap through that next change. A repeat has to leave the player able to begin again.

If the parts work separately, identify what combining them requires of the player, device or their coordination. When the performer lacks the combined skill, use RHY.12. When the combination lacks a timely cue, time for recovery or a way to supply both parts, change the means, timing or allocation. Try exchanging roles while retaining the same temporal targets and see what each assignment leaves possible. Check interference in both directions. An accent can disturb the supporting action and its phase can in turn limit when the accent can start (§5.4).

#### RHY.11:4.4 - Establish the joint relation and restore complexity selectively

For a new or difficult combination, use a feasible means of making its essential relation perceptible and achievable. A familiar demonstration of the combined phrase, an external reference, separately assigned parts, a compatible slower tempo or a simpler articulation can help. Check that the performer can use the means chosen and that it preserves the relation between parts.

When their joint execution still needs to be learned or tested, try the parts together. Restore an omitted contribution when the intended performance requires it and preserve the landmarks and grouping of each part. If one part begins to copy the other’s accents or tempo, identify the relation that was lost. An existing record of the combined passage may suffice for an assessment.

Choose changes compatible with the technique and the target passage. A slower tempo can change balance, gesture, phrasing or control. For a claim at full tempo, use evidence applicable there. A qualified timing or recovery bound can cover a range of tempi; the performer's realization at the claimed conditions needs its own grounds.

##### RHY.11:4.4.1 - Keep a common time while allowing different actions

When accents can be chosen independently of the pulse, distinguish the recurring events from the movement that produces them. Their intervals can remain regular while the movement speeds up, slows down, reverses or redistributes effort within an interval. The movement also has to leave the performer able to reach the next landmark (§5.4).

**Find a place for the accent.** If the place is prescribed, keep it and work on its delivery. When you have a choice, decide what the accent should bring out and what must remain clear beside it. Sing, play or move through each part and then both together. Where does one line come to rest? Where does the answering phrase begin? Follow the reply back to its first sound or movement. It can begin before the other part ends. What has the answering performer already had to hear, feel or do by then?

Listen for what already stands out without adding emphasis. A change of melodic direction, a longer sound or a return to a strong beat can each suggest a different place. If a note could belong to either group, sing it first as the end of one and then as the start of the next. Which reading carries the line where you want it to go? Try bringing out the last sound of the first group, then the start of the next. To make one stand out you can also lighten its neighbours. If the reply is lost, try letting the preceding sound die away sooner or shifting the emphasis back to the approach to the close.

**Where could the movement carry the accent?** Perform the phrase as it stands. What must continue and which action, if any, must carry the accent? Trace where the movement starts, gathers speed, turns, slows or stops. Follow changes of effort and contact even where the path barely changes. Pick out the changes that could make the intended gesture clear. Keep only those the phrase allows you to emphasise.

With the same support and path, try building speed early in the movement and easing off, then try gathering speed later. Adjust the rest of the movement to reach the required positions on time. If the accent must come from that continuous action, work within it. A separate tap can fall on the same beat and leave the action unchanged ([RHY.3 §4.2](https://fpf.tools/RHY.3:4.2)).

If a particular touch is required, find when the limb can make that touch. Allow for the approach and the return to the next action. An unweighted toe tap must fit while the foot is free of the body’s weight. Try an earlier or later tap within the permitted interval, or change the approach while keeping the required contact. If the choreography allows either the turn of the free foot or the arrival of weight to carry the accent, [compare the two through the partner’s next action](https://fpf.tools/MDPE.26:4.3).

**Compare whole phrases.** Keep the shared reference and the required relation between parts. Watch, listen or feel for the change from the lead-in through the response. Compare the phrase as it stands with the proposed version. For a judgment about what stood out to listeners, use their responses. If you still need evidence, ask a listener to indicate where one line settled and how the other began. For a comparison of first hearings, present each version to listeners new to the passage. To attribute a difference to the articulation, account for differences between listeners and performances ([§5.4](https://fpf.tools/RHY.11:5.4)). In a duet, compare the signals available to the partner before the response has to start (§4.4.1, ‘Will it work as a cue?’). For what the partner noticed, use their account or ask if necessary. Check what the partner actually did. Try changing the articulation at the same place, then moving it or giving it to another part where the music or choreography permits. A quieter attack can leave the other voice clear but lose the close. Keep the versions that bring out the intended sound or gesture and leave the other part clear. A changed reply can still work with the original placement.

**Will it work as a cue?** From the partner’s position, while they perform their own part, find the first difference they can use to choose a response. Work back from that response through the preparation it needs. If the accent comes too late, try an earlier sign in the approach or a preparation common to the possible replies. Where the partner must respond to the way the movement unfolds, a separate signal can restore timing while leaving that task open. For a claim that the partner followed the movement, [distinguish it from other available cues](https://fpf.tools/RHY.13:4.2).

**Place both actions against the passage’s reference.** Identify the beat, phrase or other reference and locate the accent relative to it. Hear, speak, demonstrate or represent the combined result with its gaps. Preserve every required displacement. Check which reference can continue independently of the accent. When the performer produces the support too, compare both actions with an independent reference if available (§5.4). With a fixed track you can move your accent without asking the track to wait. With a live partner, agree whether the partner should follow the change. Listen for any shift of the pulse that results.

**Prepare the accent while the support continues.** Choose a movement whose preparation and recovery fit between the required events. Begin early enough for the sound, contact or weight event to arrive at the chosen position. If a long excursion makes the accent late, earlier preparation or a shorter feasible excursion may preserve the required articulation. Preparation can begin between beats. A demonstration of the combined phrase can make the overlap easier to recover.

**Allocate effort for both results.** Keep any assignment the passage fixes. Find where in the movement you can articulate the accent without losing the required support. Vary the distribution or course of effort, checking the balance, contact, sound and continuation that matter in this passage. Does the altered articulation still count as the intended accent (§5.4)? Where the choice is open, compare sharing the work between movements with making one movement carry both contributions. For instance, one limb could sustain the reference while another articulates the accent. Can the player take weight, change direction or release pressure at the required moment and still give the partner the intended signal? Keep the version that leaves the necessary choices open at the next change.

**Use the intended relation to locate the correction.** Check the pulse before and after the accent as well as the accent’s position. Keep a deliberate delay if it serves the phrase. If the accent alone falls later than intended, check when the player could tell where it belonged. When the choice was clear in time, try changing the preparation or articulation while keeping the next pulse at its intended time. When it came too late, change [how the player learns the choice](#rhy943---make-the-information-usable-before-the-dependent-action) or what the player can prepare in advance. If the supporting cycle lengthens, restore it against the reference and examine the accent again. If both actions drift together, compare them with the intended musical reference. Their time difference can stay the same throughout the drift. Use RHY.10 when the task calls for adjusting the shared phase or tempo. In a dense passage a performer can use a familiar coordinated movement and examine a short record afterwards.

**Can I move the accent while keeping the beat?** If you know the score in advance, you can prepare each accent differently. When a partner chooses the placement during the passage, find what you can prepare before you recognise the choice. A reversal can take longer than reaching the first accent. Try a shorter stroke or a free limb. Keep the pulse going while you prepare, strike and recover.

**How can we find a preparation that keeps the choice open?** Start with the different contacts the music allows and the position, motion and support needed afterwards. Work backwards from each of those continuations. Which ways of reaching the contact leave enough time and freedom to continue? Trace them back to the moment the player can tell the requests apart. Two strokes can pass through the same place with opposite velocities. Could the player start **either** stroke from the way they would actually be moving then?

Try reaching such a preparation from the preceding action, keeping the reference going. Can the player still pick up the cue in that movement? A turn that frees a hand may hide the partner. If an earlier signal narrows the possibilities, repeat the question back to that signal for the choices then left open. Follow one feasible course through every interval in which the player cannot yet tell the requests apart. After a distinction becomes available, try the different continuations. For practice with just a few alternatives, rehearse them from the same start in an order the player cannot predict.

**Which positions can we offer on a cue?** Work from one common preparation at a time. For each available stroke, find how soon the accent could land after you recognise the cue. Then work back from the next supporting event. How late could that same stroke land and still leave you ready? Keep the positions that meet both demands.

Put the preceding beat at zero and the next at `P`. Suppose the player recognises the requested position at time `c`. From the common preparation a stroke takes `a` to reach the accent and needs `b` afterwards for recovery. If you can wait any required time before starting the stroke, the support continues undisturbed and these are the only timing constraints, the accent can fall anywhere from `c + a` through `P − b`. If the first exceeds the second, that stroke will not fit.

If you can choose the stroke after the cue, combine the ranges for all strokes available then. A promised position must lie in at least one range. To offer a continuous stretch, start with a range covering its beginning. For a finite list, extend the covered stretch to the farthest end of any range that meets it. Repeat until you reach the requested end or cannot extend any farther. A gap leaves some positions out even when both ends are playable. To keep the choice of stroke free as well, each offered stroke must work at every promised position.

**Who may choose the preparation?** Keep the positions reachable from each preparation separately. Can you select one preparation before the cue that covers every position the partner may request? If so, use it. To leave the preparation to the player and the position independently to the partner, offer only positions covered by **every** preparation left open. A position lost under even one of them would permit a request the player could no longer meet. Conversely, from any retained preparation the player can select a suitable stroke once the position is known. This assumes the player knows the preparation and can choose any available stroke in time. If the partner can observe the preparation, start with the positions reachable from every preparation that fits what the partner sees. This can suggest a wider offer. Now take each cue as the player receives it. Which requests could the partner make and signal that way, from which preparations? Keep together all the possibilities the player still cannot tell apart when the movements must diverge. [Find a stroke that works throughout that group](https://fpf.tools/Library.Reference:1.4.27), with a common start time too if the player must fix it then. A position reachable in every preparation may depend on different strokes. Could the gesture distinguish the preparations in time? When changing the offer or the cues, work out the groups again. [Check the choices on what each can tell](https://fpf.tools/C.32.LCA:4.4) (§5.4).

**How early do we need the cue?** With a preparation the player knows and a free choice of stroke once the position is clear, take each requested position in turn. First set aside strokes that leave too little recovery time. Subtract the shortest remaining time to reach the accent from its intended time. The player must recognise the request in time to start by then. For a fixed delay from showing the cue to recognising the request, [subtract that delay](https://fpf.tools/NOT.8:4.4) to find when the partner needs to show it. If no stroke leaves enough recovery time, an earlier cue alone cannot help.

To find one deadline for recognition over a whole closed stretch with a finite choice of strokes, start with the deadline for its first position. Each time a stroke reaches its last possible position within the stretch, check what happens just beyond it if the stretch continues. From that same boundary subtract the shortest approach time among strokes that still allow recovery beyond it. Until another stroke drops out, every later position gives at least as much time. Take the earliest of these deadlines, including the one for the start. If no stroke remains before the end, shorten the stretch or change the preparation.

These deadlines allow a suitable stroke to be selected after the cue. To leave every offered stroke usable for the whole stretch, first check recovery at the end for every one. At the beginning allow for the longest approach. This suffices under the same timing assumptions.

Across a finite set of preparations the player can tell apart, discard those that cannot cover the stretch. If you may select one in advance, take the latest deadline among those left. With none left you cannot offer that stretch. To keep all the original preparations free, none may have failed and the earliest deadline governs. If the player cannot tell them apart, keep only actions that work from every start still possible. If the stroke must start at the same time from each possible preparation, work back from each allowed contact range, allowing for recovery. Subtract the approach time for that preparation from both ends. Keep only start times shared by all the ranges and still available when the player can choose.

**What if the next beat can still move?** A gesture may specify the desired fraction of a beat before it settles how long that beat will last. At which point must the player choose a movement? When does that movement commit the player to a contact time?

Suppose you must fix both the stroke and its timing when you recognise the request at `c`. Keep the timing assumptions above, with the same approach and recovery times in seconds. Count from the preceding beat. Let `S` and `L` be the shortest and longest intervals still possible. You may place the accent anywhere from fraction `u` to fraction `v` of the interval, with `0 ≤ u ≤ v ≤ 1`. For the longest interval the accent must wait until at least `uL`. For the shortest it must arrive by `vS` and leave time to recover. An accent at time `t` works throughout exactly when

`max(c + a, uL) ≤ t ≤ min(vS, S − b)`.

The two extreme intervals impose these limits. Every intermediate interval gives at least as much room on both sides. Try each available stroke with its own approach and recovery. If the longest interval makes you wait past the upper limit for every stroke, hearing the same request earlier cannot help. How much uncertainty about the next beat can the player allow? For a stroke with upper limit `T`, you need `uL ≤ T` and recognition by `T − a`. For one exact positive fraction, two different durations require different contact times. With a tolerance, [how small can the worst error be if we fix the time](https://fpf.tools/Library.Reference:1.4.27)?

**Which fixed time comes closest?** For a desired fraction `p` of the beat and a fixed contact time `t ≥ 0`, the extreme fractions are `t/L` and `t/S` (`0 < S ≤ L`). The worst absolute error is the larger of `p − t/L` and `t/S − p`. Moving the contact later reduces the first and increases the second. The two agree at `t = 2pSL/(S + L)`, where the error is `p(L − S)/(S + L)`. For each stroke start with the interval from `c + a` to `S − b`. Apply any stricter limits the music imposes, such as `uL` and `vS`. Discard empty intervals. In each remaining closed interval take the time of equal errors if it fits, or the nearer endpoint otherwise. Compare the resulting errors across all those choices. If none remain, change a constraint or let the timing respond to the cue. For a permitted range of fractions, [when would a response have to change the time](#rhy1342---build-a-rhythmic-contrast-that-can-answer-the-question)?

**Could we choose the stroke now and time it later?** Suppose you will know the interval from the gesture by the same later time `d` for every possible beat length and you can wait until then before starting. Try the same stroke at the shortest interval, using `d + a` for the earliest accent. If it fits, take any permitted fraction you can reach and recover from on that shortest beat. Use that fraction for every longer interval. You will have at least as much time to reach the accent and to recover. This gives you a way to preserve the choice of timing even after you have committed to a stroke. If the cue only narrows the possibilities, apply the two limits to each group still possible on that cue, allowing for when you recognise it. If you can steer the movement in progress, work from what you could still change then.

[Work back to the partner’s gesture](#rhy943---make-the-information-usable-before-the-dependent-action). If several cues follow one another, check what each choice leaves possible at the next cue ([RHY.6 §4.3](https://fpf.tools/RHY.6:4.3)). Recheck after a tempo or reference change. [Practise varying the placement](https://fpf.tools/RHY.12:4.2.1).

Prescribing the position can leave the player free to choose the stroke. To find what the player can choose under the instructions, restrict the reachable positions to those the phrase allows and the other parts leave open. To assess the player’s own choice in performance, use evidence from a passage that leaves the placement open. If necessary, give the musical aim and constraints and watch which placement the player chooses and can realise while keeping the beat. For a recording, recover what the player knew and what others had decided before that choice. To test adjustment to the partner, [could one fixed contact time meet the requirement across all the takes](#rhy1342---build-a-rhythmic-contrast-that-can-answer-the-question)? See §5.4.

Pulse and accent share time. The player may organise them as one movement or adjust them separately. Correction of either must preserve the other. In singing, can the voice accent a syllable while the line continues through it? Check the sound of the line and how the singer reaches the following syllable. This leaves the timing mechanism open. To apply this construction to a different technique or [an engineered controller](https://fpf.tools/Library.Reference:1.1.8), look for continuing support, a variable event, means to produce both and feedback distinguishing their errors. Transfer of skill and performance of a machine each need their own evidence.

#### RHY.11:4.5 - Keep the combination that serves the passage

Examine the parts together, their required relationship and any continuation the passage calls for. When the combination fails, consider what the evidence establishes about the relation, allocation and execution capabilities involved. They can contribute together. Where the ensemble can allocate the parts, giving the accent to another available player can restore the combination under several explanations. When a named player must produce both parts, the same change can supply practice support. For that commission, judge the combined actions of the named player. If the choice of repair depends on which explanation holds, seek evidence that distinguishes it or state the remaining limit.

Report what the evidence establishes about the combination. It may support observed joint execution, a proposal within the checked constraints, a specific conflict or a remaining uncertainty. Separate performances give evidence about the parts. To report what happened jointly, use evidence of the combined passage.

Finish when the evidence answers the structural, performance or development question or establishes the limit on the answer. If a change in part, allocation, tempo, cue, grouping, performer or continuation affects the conclusion, reconsider that relation and retain the rest.

### RHY.11:5 - Archetypal Grounding

#### RHY.11:5.1 - Two against three, then a resource conflict

In a constructed six-unit cycle, part A has events at 0 and 3 and part B at 0, 2 and 4. The next cycle begins at 6.

| Position | Required contribution |
| --- | --- |
| 0 | A and B together |
| 2 | B |
| 3 | A |
| 4 | B |
| 6 | A and B together at the next cycle |

A has two intervals of three units and B three intervals of two. The combined sequence has successive gaps of 2, 1, 1 and 2 units. Counting or displaying the six positions shows both the shared start and the alternating attacks while preserving their different groupings.

Suppose one mechanism must perform all events and requires at least 1.5 units between successive actions. Even allowing one action to serve coincident A and B events, the two one-unit gaps violate its limit. Each part alone allows at least two units, so both separate schedules fit.

Two suitable mechanisms, one per part, remove that recovery conflict. A still has intervals of three units and B intervals of two. The allocation fits this constraint and can be proposed for a joint trial. Actual robot performance or a human performer’s two-hand skill requires evidence of its own.

#### RHY.11:5.2 - Phrase accents need not follow every beat gesture

Nelson's *Solkattu Manual* uses a three-beat gesture cycle with a three-syllable phrase at different rates. Consider its two-syllables-per-beat relation in beat units.

The gestures mark 0, 1 and 2, with the cycle restarting at 3. Syllables occur at 0, 0.5, 1, 1.5, 2 and 2.5. The three-syllable phrases begin at 0 and 1.5. Thus the second phrase starts between gesture beats.

Suppose a learner already performs both contributions alone. In the first constructed joint attempt, they restart the phrase at every gesture and lose the three-syllable grouping. An aligned display shows the two phrase starts across one gesture cycle; a familiar demonstration preserves that relation. In a subsequent stipulated attempt, the learner keeps the three gesture beats, both phrase groups and the return at 3.

The attempt supports joint coordination at this rate with the display and demonstration available. Retain that result for comparable use. A different tempo, unaided entry or a longer passage requires evidence under the corresponding conditions.

#### RHY.11:5.3 - Keep a continuous course while an accent crosses it

A constructed passage combines a familiar four-beat swell with an articulated accent at the third beat. The swell must continue rising until the fourth beat; the accent must not restart that course. The performer has the relevant safe instrumental technique.

Suppose the separate attempts preserve the swell and place the accent as required. In the first combined attempt, the accent causes the swell to restart audibly. For the second attempt the performer reduces the accent’s size within the learned technique. The swell continues, the accent remains recognizable at the third beat and the following release is retained.

The second combination meets the requirements in this passage. Both attempts can share the same attack positions while differing in the continuous swell. Use RHY.3 to find a different way to articulate the accent while preserving the required carrier when the present means cannot do both.

#### RHY.11:5.4 - Move an accent without moving the pulse

Consider four supporting events at beat positions 0, 1, 2 and 3, followed by the next phrase at 4. A second contribution must articulate at 1.75. The performer has a manageable sustaining movement and a short articulation. The question concerns their combination.

A demonstration or audible example gives the joint target. The accent comes three quarters of the way from beat 1 to beat 2. The next supporting event remains at 2, and preparation for the accent begins before 1.75. In the first stipulated attempt the accent lands at 1.75, but its large preparation delays the support to 2.15. In the second, the support arrives at 2, and the accent follows its familiar movement phase and also lands at 2. The two attempts miss different targets.

For the next candidate the performer uses a smaller learned articulation, starts preparing early enough for 1.75 and continues the support through preparation and release. In the stipulated trial the supporting events occur at 0, 1, 2 and 3, the recognizable accent arrives at 1.75, and the next phrase begins at 4. This meets both targets for the passage. Disappearance of the accent would leave one target unmet. These times specify this passage.

In brush playing one hand can maintain a sweep while the other makes a short stroke. In a partnered dance, contact with an unloaded toe can articulate an accent while the standing leg continues its cycle of pressure and release. The brush can change speed within each circuit and the support can change force. Even spacing of beats requires neither constant speed nor constant pressure (§4.4.1). Try the new assignment through the next action. Has changing who or what produces the accent disturbed the reference, or has the phase of the support moved the accent? If the foot must take weight before the accent has finished, try another articulation or an earlier permitted placement. Move the transfer only within its allowed time. Give the accent to another part of the body only if the passage leaves that choice open. Keep the sound or quality of contact the phrase requires.

**Who supplied the pulse (§4.3)?** The player given 1.75 can still choose the stroke. If a backing track may supply the pulse, the player can follow it. To maintain the pulse through a silent span and add the accent unaided, the same player must supply both. A mixed recording can sound identical either way. Check the separate tracks and what the performer could hear. Even a track containing only the player’s part may have been made with a click in the headphones.

Suppose the following phrase requires accents at 0.5 and 2.75. Prepare those accents at their new positions within the continuing pulse. The first combined figure leaves those placements untested. If the pulse stays regular and an accent slips to a beat, the corresponding attempt misses the requested placement. When the tempo changes, locate both the supporting events and the accents against the new reference. Keeping the old absolute accent times may lose their required relationship.

The first successful figure establishes local coordination. The later positions are prescribed too: carrying them out can show adjustment to changed targets and leave the performer's choice of preparation visible. To judge independent placement, give the performer a phrase whose entrance and support must survive an accent and leave its location for them to decide, or use an adequate record of such a decision. For a claim about a range, establish why the evidence covers the required phases, support and recovery conditions. For concrete brush and partnered-movement realizations, see [MDPE.11:4.5](https://github.com/ailev/FPF/blob/main/DPFs/MUSIC-AND-DANCE-PRACTICE-ENGINEERING-PRINCIPLES-FRAMEWORK.md#mdpe1145---balboa-brushes-and-event-timing) and the related practice in MDPE.10:4.6.

**Where should the brush player put the accent?** In a different passage, a singer’s line turns down from a high note and settles on a long sound. Another voice starts a soft pickup under that sound. The player wants to mark the close and let the listener hear the second voice take over. The pulse continues in the other hand.

In this constructed rehearsal the pulse holds and both singers enter on time in every version. To keep a previous hearing from giving away the pickup, play each version for listeners new to the passage. Ask where the first line came to rest and how the other voice began. With the sweep alone they hear the pickup but miss the close. A broad brush accent on the long note makes the close clear, but the reply seems to start on its first strong beat. A shorter stroke there lets the pickup through but loses the close. The player tries the broad accent at the earlier turn in the melody. It draws attention to the descent and fades before the pickup. Listeners to that version identify the close and sing back the whole pickup. Keep it for this passage. To attribute the difference to the stroke, allow for differences between listeners and takes.

If the second singer brings the pickup forward, compare its new onset with the end of the brush sound. The earlier accent may still work. Listen again if its effect on the reply remains in question. If its tail now covers the pickup, try shortening it at the turn. Can the player tell which version is needed before starting the stroke? A breath heard only after the stroke has begun can still guide a change of pressure if the player has time and control to make it. Otherwise try one stroke that works for both entrances, or agree on an earlier indication.

**How much freedom can the partner keep?** Suppose one beat lasts a second. From the same preparation two strokes can give the required accent. Use the timing assumptions in §4.4.1. One stroke takes 0.10 s to reach the accent and 0.45 s to recover. The other takes 0.40 s to reach it and 0.15 s to recover. The player recognises the requested placement 0.20 s after the beat.

The first stroke covers 0.30 through 0.55 s and the second 0.60 through 0.85 s. The partner could ask for an accent halfway through the beat or three quarters of the way through it. But at 0.57 s the first stroke would leave too little recovery time and the second would arrive late.

To offer **every** position from 0.50 through 0.75 s, the second stroke must cover positions immediately after 0.55 s. The player must recognise the request by `0.55 − 0.40 = 0.15 s`. At that time the two ranges meet. Any later recognition leaves a gap. If the player needs 0.10 s to recognise the request from the visible difference, the partner must make it visible by 0.05 s. Can they do that while carrying their own part? If they can, try the combined passage. The times here are assumptions for choosing what to try.

**May the player choose how to prepare?** Keep recognition at 0.15 s. In the first preparation either stroke is available. In a second preparation the supporting movement leaves only the first stroke available. From the first preparation the player can still meet every request from 0.50 through 0.75 s by choosing a stroke after the cue. From the other, only 0.50 through 0.55 s of that stretch remain. To keep either preparation and an independent choice of placement, offer this shorter stretch. To keep the entire stretch, require the first preparation. Even there we cannot also offer free choice of stroke throughout. At 0.75 s the first stroke cannot recover in time. At 0.50 s the second stroke cannot yet arrive. If the partner can see how the player has prepared before choosing, the longer stretch can remain available whenever both strokes are ready (§4.4.1).

**When must the player know the tempo?** Suppose the player recognises a request for the midpoint at 0.20 s. The interval could last 1.00 or 1.20 s. The first stroke can reach either midpoint, but one fixed contact cannot land at both 0.50 and 0.60 s. The player can commit to the first stroke if the player can tell the tempo from the gesture by 0.40 s. Start then for the shorter beat or wait until 0.50 s for the longer one. Both leave time to recover.

Suppose instead that any placement from 45% to 55% of the interval will do. In the longer beat 45% comes at 0.54 s. In the shorter beat 55% comes at 0.55 s, just leaving the first stroke its 0.45 s to recover. A single contact at 0.54 s works for either tempo. The partners can now decide whether the phrase allows that freedom. Is 0.54 s the best fixed choice for a midpoint? It errs by 4 percentage points in the short beat and 5 in the long one. [Balancing the two errors](https://fpf.tools/Library.Reference:1.4.27) gives 6/11 s, within the first stroke’s window. The worst error falls to 1/22 of a beat. A tolerance of 4 percentage points would require a change of timing. [When must the timing change](https://fpf.tools/RHY.13:5.2)? [Can the recording distinguish the responses](https://fpf.tools/RHY.14:4.2)?

### RHY.11:6 - Bias-Annotation

A common grid works particularly well for simple ratios and can draw attention away from the shape of a movement between landmarks. Continuous movement and flexible phrasing require the relations that matter between landmarks or across an unfixed span. The worked attempts are constructed demonstrations. Claims about learning speed or how well a cue works across learners need observations of those outcomes.

### RHY.11:7 - Conformance Checklist

- Each contribution and its essential differences are recoverable.
- Identify the shared landmarks or flexible relation the coordination requires and assess whether the available arrangement supplies them.
- Simultaneous demands and continuation are considered under the actual allocation.
- Distinguish evidence about the combined passage from separate performances and calculated compatibility.
- A pulse-and-accent use checks pulse regularity and requested accent placement separately, including continuation. When the performer chose the place, check how the accent shaped the phrase and what the other part could still do.
- For a range of accent placements, establish coverage of the required positions and any changed reference. Credit the placement, preparation or allocation the performer actually chose, with any prescribed target or supplied pulse identified.
- Give the supported explanation for a failure or identify which relation, allocation or capability remains uncertain.
- Support and changed conditions qualify the retained result.

### RHY.11:8 - Common Anti-Patterns and How to Avoid Them

| Failure | Repair |
| --- | --- |
| Make every part adopt the reference's accents | Preserve each part's grouping while showing their common landmarks. |
| Treat a combined time line as proof of joint execution | Examine the simultaneous demands and constraints. Use evidence from the combined passage, or try it when needed, to establish how performers actually execute it. |
| Repeat a whole figure when one middle coordination is missing | Locate the constituent or joint capability that the figure depends on. |
| Add complexity until the continuing contribution disappears | Restore one consequential contribution while retaining the joint relation. |
| Infer the composition of a method from exercise order or the tracks heard together | Recover which operations the performing arrangement requires of each player and which results it allows them to receive. Establish whose actions actually constituted the take when that matters. |

### RHY.11:9 - Consequences

A performer can preserve different accents, groupings and continuous courses in one passage. A failure can indicate a need for explanation, reallocation, a different realization or capability development. Keep a successful combination with its tempo, support and performing conditions.

### RHY.11:10 - Architectural Rationale

The whole can require a relation that neither part specifies alone. Its design can show the required relation; evidence of joint execution shows what the performers realized. Common landmarks make it easier to identify, and allocation determines which actions can use the same resources at the required time. Learned joint execution needs suitable evidence of performance.

A passage can have several rhythmic layers, and the methods that realize them can cut across those layers. Balance control may support several layers, and one layer may depend on several constituent methods. Use those relations to explain an existing allocation, assign work when needed or locate a coordination the performer still needs to learn.

### RHY.11:11 - SoTA-Echoing

Nelson’s *Solkattu Manual* (2008), printed pp. 15–17, gives a concrete construction for performing a phrase against a gesture cycle at several rates. The worked attempt in §5.2 stipulates the learner’s performance to illustrate that construction. A learning schedule for another performer depends on their task and practice conditions.

Toussaint’s *The Geometry of Musical Rhythm*, second edition (2020), gives discrete rhythmic constructions and compares the allocation of actions. A grid makes their relations calculable. A continuous course needs information between landmarks, and a claim of joint capability requires appropriate performance evidence.

[Friberg and colleagues (2019)](https://www.frontiersin.org/journals/psychology/articles/10.3389/fpsyg.2019.01024/full) asked listeners which events stood out in melodies. The contribution of pitch contour, timing, phrasing and metre varied across listeners. [Jones and Friberg (2023)](https://www.frontiersin.org/journals/psychology/articles/10.3389/fpsyg.2023.1269715/full) examined the dynamics pianists supplied when playing single lines without expression marks. They found shared tendencies as well as differences between players and styles. What draws attention in the material and what a player adds are two starting points for §4.4.1. Neither study tells us which accent will leave a second voice clear.

[Kushan and Margulis (2026)](https://mtosmt.org/issues/mto.26.32.4/mto.26.32.4.kushan_margulis.html) found that three singers’ reports of whom they listened to varied with the way the voices combined in two madrigals (§§2 and 7). The singers indicated this while singing, dividing their attention between the two tasks. When the texture changes, check again what the performer can pick up while carrying their part. What they attended to and what guided a particular entrance are separate questions.

Cha’s [Takadimi reconsideration](https://doi.org/10.1177/0305735614528063) proposes adding syllabic information. Birch and Walsh’s [conducting response](https://www.music.org/images/conf/reg/ne/2022_NE_Schedule_20220214.pdf#page=18) proposes maintaining a gestural reference. The gesture can locate a beat while duration information distinguishes a sustained sound from silence. These proposals help explain how different contributions can work together. The general account of joint coordination is a synthesis. Its effectiveness in a particular movement or equipped performance requires evidence from that use.

Earlier movement experiments illustrate interference between discrete and rhythmic actions. [de Rugy and Sternad (2003)](https://doi.org/10.1016/j.brainres.2003.09.031) reported phase-dependent interaction between discrete and rhythmic elbow movements. [Calvin, Huys and Jirsa (2010)](https://doi.org/10.1037/a0020403) found that a discrete wrist movement could speed or slow the rhythmic movement of the other wrist. These findings give a reason to examine interference in both directions. Brush playing and Balboa require their own realizations and teaching techniques.

[Krampe et al. (2000)](https://doi.org/10.1037/0096-1523.26.1.206) found different timing organizations across tempi in two bimanual tasks performed by professional pianists. Consider more than one possible organization and examine what a change of tempo requires. Identical temporal targets leave the biological mechanism open.

[Mårup, Møller and Vuust (2022)](https://doi.org/10.1038/s41598-022-11783-8) compared rhythm and beat assignments to voice, hands and feet in right-handed participants. Joint performance varied with assignment even when the separate parts were playable. [Mårup et al. (2024)](https://doi.org/10.1016/j.cortex.2023.11.019) found related differences in professional musicians under the assignments studied. Allocation is therefore a condition worth examining. Ranking assignments for other bodies, continuous brush movements or partnered weight transfer requires evidence for those uses.

Use an adequate learned combined pattern directly when the passage is fixed. Develop the additional range of accent choices when the receiving performance needs it. Reconsider the chosen realization when a changed phase, tempo, support or allocation exposes interference that the current means cannot resolve.

### RHY.11:12 - Relations

Use RHY.2 and RHY.5 for description and representation of the layers, and RHY.3 for carrying an articulation within a continuing action. RHY.9 addresses allocation and cue access. RHY.10 addresses reference and adjustment. C.32.MWA distinguishes structures that one performance can instantiate. Use RHY.12 for practice by a human performer. RHY.13 examines transfer or dependence on support for the performer or performing arrangement in question. RHY.14 addresses observations of performance and response for the intended use.

### RHY.11:End

# Part IV - Practise, test and observe

## RHY.12 - Develop Rhythmic Capability through Representative Practice

> **Type:** Method
> **Status:** Stable

### RHY.12:1 - Problem frame

**Use this when** a learner needs to develop a rhythmic relation for a passage. They may be able to count, describe or play the parts separately while the beat changes with the phrase rate, an accent interrupts a sustained action, or a partner’s cue is noticed too late to prepare a response. Use the same relation to assess what earlier practice established when that is the question.

Identify the part of the passage and the relation the learner needs. For a practice design, provide an exercise in which that relation can be attempted and checked. For actual teaching, use a representative attempt and report what it shows. An earlier attempt may already answer the question, and an unavailable prerequisite may limit what can be practised.

This method addresses practice by human performers, including people using instruments or working with partners or robots. HCD.6, HCD.9 and HCD.10 supply general methods of task design, feedback and scheduling. Use the relevant engineering or training method to develop a robot’s controller or learned policy. An adequate passage can be performed directly.

### RHY.12:2 - Problem

A learner may know the sequence and still lose a reference, duration or articulation while coordinating it with other actions. Repetition of the full passage can conceal the contribution that limits it. Separate practice can also leave their interaction untested.

For practice of a joint relation, keep enough of the passage for the learner to attempt it. When one contribution limits the combination, make that action available for correction and rejoin it to the passage where it is needed.

### RHY.12:3 - Forces

| Force | Practical tension |
| --- | --- |
| Isolation and coordination | A simpler exercise exposes one error but can remove the relation that makes the real passage difficult. |
| Stable reference and variation | Changing tempo, phrase or grouping can develop a needed capability while also introducing a new physical demand. |
| Assistance and later use | Counting, a score or a partner may supply a useful contribution; the intended performance may require keeping it or doing without it. |
| Local progress and wider claims | A better next attempt can guide practice. Retention over time and transfer to another use need evidence under the corresponding conditions. |

### RHY.12:4 - Solution

#### RHY.12:4.1 - Choose the relation to develop in the intended passage

Identify the target passage and any action that must continue afterwards. Use an observed attempt where one exists to locate the relation to develop. It may be keeping a reference through silence, articulating an accent over a continuous movement, coordinating different groupings, entering from a preparation cue or correcting placement while maintaining pace.

Use RHY.1 when distinguishing the remaining explanations could change the practice or the finding requested. Give the learner a recoverable musical aim, the constraints and the means of hearing, seeing or feeling the result. Specify a numerical tolerance when the intended use requires it. For prescribed playing, supply the target to the extent the task allows. For recall, identify the passage and let the player retrieve the prescribed part before supplying it. For a task that entrusts the performer with choosing a reference, an accent or a cue, leave that choice open until their attempt. If recognising the occasion for a change is part of the skill, include occasions to keep playing as before. Let the learner encounter both in the phrase. An exercise announced as “change on the next beat” can teach a response while doing the noticing for the learner.

Locate the contribution that limits performance, when there is one. Can the player hear, see or feel the relevant difference in time under the conditions of the passage? Can they deliberately produce the change on request, find where to use it and still make it while the rest of the movement continues? When the player must respond to a cue, work back from the response through preparation and recognition. When could the cue still guide the player? Check whether arrival at the limit counts (RHY.11 §4.4.1). If no usable distinction arrives in time and no common response works, change the task or the cue. Where the player’s use of an available distinction matters, start with evidence from an attempt. If that leaves a choice of teaching approaches open, choose an attempt whose outcomes would favour different approaches. If a demonstration would give away the choice, observe that choice first. Establish what they must sustain, start or release at the same time and which changes could make that possible (§5.3). Use adequate bodily, instrumental or perceptual instruction when available, and seek a qualified contribution if a needed technique is missing. Continue the encompassing activity under conditions the performer can manage.

**What if a bodily correction is still unclear?** Use [SOM.1 §4.3](https://fpf.tools/SOM.1:4.3) when the same sound or visible arrival could result from different movements and the difference changes what to practise. Work back from the next action. What must be free, supported or moving already? What can the player deliberately vary? Find a sign they can pick up in time to guide that change while playing. It may be a sound, a visible movement or a sensation. Check from the player’s position, with the attention and support the passage allows.

Observe what changes and whether the next action becomes possible. When the player has to distinguish a sensation, ask what they felt and when. A difference visible only to the teacher can guide the lesson. To establish what guided the player, trace the information that reached them and their response to it. If the change works alone, put it back against the other part at the point where the two compete. If a familiar correction already works in the passage, use it.

When the learner must design the explanation or rehearsal itself, begin with the request before suggesting how to represent the movement. If the cue and timing already settle the entry, the learner can design practice for that entry and explain why it suffices. What does the next performer need to do? Let the learner establish what the available cue and timing already settle. Where two explanations call for different actions, let them choose how to distinguish the explanations. What part of the passage and whose actions would they observe? Which aspects of timing, movement, preparation and response could a recording settle? After their attempt, compare what their account predicts with evidence from the passage and let them revise it (§5.1). If they could not choose an observation, take a missed entry. Trace what had to happen before it, from the signal through recognition to the movement. Look for the first difference the performers could detect through sight, sound, touch or a sensor available to them. A record may distinguish the predictions even when the performers could not tell in time. If none is accessible, show what they can still change on either account. Let the learner try the same search on another passage.

When the learner is planning a rehearsal, let them decide what help to give, what to keep in the passage as they vary it and where to listen or look on returning to it. Can they say what different outcome would change the lesson? If the assignment includes teaching, try the plan with the performer and listen for how the learner uses the result.

#### RHY.12:4.2 - Construct an exercise that preserves that relation

In the exercise, preserve the preparation, target relation and following action that the learner needs. Change a condition when doing so helps reveal or support that relation. Slowing a passage or removing a contribution helps only if the resulting task still exercises what the learner needs.

| Rhythmic difficulty | Practice construction | What must remain recoverable |
| --- | --- | --- |
| Phrase rate pulls the beat with it | Keep a familiar gesture or another accessible reference while changing syllables or actions per beat. Return to the original rate without restarting the reference. | Beat period, phrase grouping and the transition between rates. |
| Silent positions or sustained sounds disappear from an onset string | Combine the onset representation with a duration-bearing score, timed demonstration or agreed continuation/rest convention. Perform the duration while the reference continues. | Attack, continuation, release and silence as different contributions. |
| An accent stops a continuing movement or sound | Try a familiar smaller articulation with the continuing contribution. Enlarge or vary it when needed while preserving both. | The continuing course, the accent and the action after it. |
| Parts that are fluent separately fail together | Join a short overlap with the parts’ different landmarks. Show how one part continues through the other’s boundary. | Each part’s grouping and course, and the point at which they next coordinate. |
| The response to a partner’s change is late or produces repeated overcorrection | Use a manageable agreed change and an accessible preparation cue. Practise recognizing the change, responding and recovering at a familiar point. | Cue access, intended reference, permitted adjustment and recovery. |

RHY.3 and RHY.9–RHY.11 supply constructions to use or adapt. Check why a duration or grouping is open. If the learner needs to read a particular release, supply the missing information through RHY.5, RHY.6 or another suitable source. For a release to be recalled, use that information to check the attempt before offering help. If the commission leaves the release to the player, give the conditions it must satisfy, such as leaving a partner time for the next entry. Let the learner choose and try a duration, hear what happens and revise it. A demonstration on another phrase can teach the means while preserving that decision.

Choose assistance for the contribution it supplies. A beat gesture can locate unarticulated beats while the learner speaks a phrase. A duration-bearing score or demonstration can specify sustain or rest. A fixed recording can provide timing. Practice that depends on a responsive partner requires a source capable of responding. Use assistance available for practice. Distinguish a temporary teaching aid from the help available in the intended performance.

##### RHY.12:4.2.1 - Derive practice from the pulse-and-accent construction

[RHY.11 §4.4.1](https://fpf.tools/RHY.11:4.4.1) identifies the joint performance. The performer keeps the supporting time, places selected accents against it and continues. The support can lose its course or the accent can miss its place. Rehearse the relation that exposes both losses. Derive the means of producing the movement and the feedback for each contribution from the practice (§5.3).

Use a manageable supporting action and an identifiable accent. Try the combination the passage calls for. When a change within one continuous action supplies the required articulation, practising an added action separately can train a different technique. Identify or develop a component technique when its absence prevents the required combination or when the player also needs it separately. For joint practice, keep the preparation, accent placement and continuing support the passage calls for. If the player must be able to move an accent off a habitual support landmark, give them an opportunity to do that. A fixed figure with a prescribed coincident accent can be practised at that landmark. A teacher can demonstrate the combined timing or use an external reference while the learner places the accent. When the performer must also produce the support, bring that action into the combined passage and check whether the accent disturbs it. An available external reference can help reveal that change.

Use a short attempt or an adequate observation of one to examine the course and period of the support and the placement and character of the accent. A recording, visible movement and feedback the performer feels can answer different parts of those questions. An observer may also use the performer’s report. For a question about the partner's continuation, include evidence of whether they could continue. Check which aspect each observation establishes. If the same result can come from several movements, identify what to observe about the movement itself (§5.3). If commentary during the passage would disrupt coordination, give the correction afterwards.

For a change of weight, ask what the partner can feel through the contact. Can the dancer now free the former supporting foot at the required moment? Choose the check to fit the technique. If lifting that foot would change the movement under study, observe the transfer itself or [try the correction separately](https://fpf.tools/SOM.1:4.3).

If the support changes at the accent, examine which movement or effort could have displaced it. Try a smaller or differently allocated articulation that still meets the target. If the support is steady, establish where the player meant the accent to fall. Could they recognise that place in time? Restore a missing indication or help the player pick it up while moving. If the place is clear but the accent still waits for a familiar phase, try an earlier preparation or another path that preserves the required arrival. Demonstrate the revised overlap or use a suitable example, then retry the combination. A component exercise can restore a missing means. Return to the combined passage to see whether interference changed.

Once the combination is manageable, vary the position and then the sequence when the intended use calls for it. For a prescribed offbeat, announce the target in time to prepare. For improvisation, specify the phrase, continuing support and the entry another player must be able to make. Let the player find a place for the accent. Watch or listen through the whole exchange before suggesting a change. If they need help finding another way, have them sing the ending and the reply separately or trace the changing effort in a movement. What could they bring out while keeping the required action? Compare what comes through when the parts rejoin, as in [RHY.11 §4.4.1](https://fpf.tools/RHY.11:4.4.1). Return the choice to the player in another phrase. Can they recognise when to keep a placement as well as when to change it? Vary intensity, limb role, tempo or partner where later performance needs that change. Before training a response to a late command, check that the player can tell what to do in time to prepare and recover (RHY.11). After a repeated loss, return to the affected relation for correction.

If the performer cues others from an available pulse, retain that pulse and examine the cue they supply. To establish that the learner can maintain or choose the reference without the extra count, use a performance under those conditions. Reducing the count during practice can help them learn that contribution. Keep the instrument, music, partner contact and other support that belongs in the target performance. For claims about a new accent sequence, another reference or later retention, use evidence under those conditions. A memorized figure and a flexible choice can look alike in one coached performance. Choose physical cues, practice time and progression for the actual learner.

#### RHY.12:4.3 - Perform, locate one changeable action, and retry

Use HCD.9 with the selected rhythmic action. Observe whether the reference continues through the phrase boundary, release occurs before silence, the accent preserves the movement or the response corrects the intended displacement. Retain a sound first attempt. For a missed relation, identify feedback that could help on the next attempt.

Select a correction the learner can recognise and make while sustaining the other contributions. Identify when it must begin, what the learner can use to guide it then and how they will tell whether it helped. If feedback during performance would interrupt the target coordination, let the short attempt finish, give the feedback and invite another attempt (§5.1).

Distinguish interpreting the target from performing it. The learner may recover a phrase correctly and lose it when moving, or move fluently against a different reference. Improve the explanation or practise the particular action according to the evidence.

Stop or reduce the attempt when continuing would defeat the available technique, support or agreed operating limits. Fatigue, a lost sightline or unsuitable equipment may call for a changed condition rather than more repetitions.

#### RHY.12:4.4 - Rejoin the contribution and vary what later use requires

For a claim about the whole passage, use adequate evidence of the practised contribution together with the other required actions. If that coordination still needs to be learned, rejoin the actions in the passage. A new joint attempt can supply an observation of present performance. For a past attempt, report what the available evidence establishes. An isolated accent, count or turn can establish its own result while the combination remains unexamined.

Choose variation for the intended use. If capability across several tempos has yet to be developed, include the relevant physical demands. For a responsive partner task, include interaction. For entry at different cycle positions, practise recovering the reference from those entries. Keep other relevant conditions stable when doing so helps locate a difficulty.

Use HCD.10 to choose repetition, variation, spacing or interleaving for this learner and contribution. A stable version can help when a change removes the action being acquired. If a fluent familiar version conceals a needed choice or adaptation, introduce the variation that exposes it. Examine changes in timing and changes in the movement separately. If practice produces the required timing only by a movement that rules out the continuation, vary the preparation or the movement and check the continuation. For a claim about playing without the teacher’s feedback, use a performance without it. If detecting the need for correction is part of the claim, look for work that left that judgment to the learner. If feedback previously alerted the player to the difficulty, compare a passage needing correction with one that already works. Let the player locate the difference, try using a sign they can hear, see or feel while playing, then try a new pair of passages before receiving that feedback. After solo practice, use evidence of the ensuing exchange or try it with the partner if joint performance remains in question. A more regular solo part alone leaves open what happens to their joint timing.

A change of tempo changes the time for preparation, movement and recovery. Check whether the altered passage still exercises the intended relation. A slower turn can require different balance control, and a faster stroke can leave too little recovery time. Identify the particular technique or change of arrangement needed.

Keep assistance that belongs in the intended performance. If a claim concerns performance without a particular support, use suitable evidence from those conditions, or withdraw it for an appropriate test under RHY.13. Removing a necessary accessibility aid or the instrument changes the task and may change who or what performs it.

#### RHY.12:4.5 - Keep the result at the scope obtained

Describe the exercise, any correction and the conditions relevant to the requested use. A demonstration may suffice for the next practice. For a performed attempt, state what the learner did and what reference, cue, partner or tool contributed. For a proposed exercise, state what it will let the learner attempt. If the question concerns development, compare the learner's contribution before and after practice with the relevant support accounted for. When the teacher chose the earlier accent or cue, that take leaves open whether the learner could already have chosen it. An earlier ordinary performance in which the learner did have the choice can supply the comparison.

An improved attempt can support a finding or next step under its observed conditions. Use RHY.13 for a question about unfamiliar conditions, delayed retention or performance without a selected support. Use RHY.14 when the issue is how to observe the performance or distinguish it from a partner’s or listener’s response.

Finish with the requested exercise design, supported account of an attempt, next practice step or a prerequisite that prevents it. Revisit an exercise if a change of passage, learner, support or physical demand affects its suitability. Retain prior results within their conditions.

**In practice.** Identify the rhythmic relation the passage needs. What does an available attempt already show? For practice, keep the preparation, choices and continuation the learner must master. When the learner tries it, use the result to find any correction needed. Rejoin the parts or vary the passage as the intended performance requires.

### RHY.12:5 - Archetypal Grounding

The following teaching cases stipulate observations to illustrate practice choices. Claims about the effects of training or the schedule a learner needs require evidence about that use.

#### RHY.12:5.1 - Phrase and gesture keep different groupings

Suppose a learner practising Nelson’s solkattu exercise (RHY.11:5.2) resets a three-syllable phrase at each beat gesture. Count the opening gesture as beat 0. At two syllables per beat, the gesture at beat 1 coincides with the **last** syllable of the first group. Halfway to beat 2 the next group begins. Let both syllables at that join sound like “ta” in this exercise. Can the learner keep the second “ta” as the beginning of the group even though the first falls on the beat? The teacher demonstrates that change of place and asks the learner to keep the grouping through the following cycle. A successful repetition shows that the learner can perform the grouping with that support. When the next passage calls for the learner to choose the grouping, give its musical aim and hear the choice before demonstrating one.

**If the learner must design the rehearsal (§4.1).** The band wants two players to come in together. The learner checks the two attacks on a recording made with a common clock. The times settle how far apart the attacks were. Now one player must also recover when the other comes in unexpectedly early. Before showing a timing chart, ask the learner what the recording leaves open. Suppose they propose watching the lead-in, finding out when the partner can see the change and following both parts through the next beat. A rehearsal can then vary when the signal is visible and check whether a change in the partner’s preparation becomes possible. Suggesting that comparison at the outset would leave the learner to carry it out but would settle what to compare.

#### RHY.12:5.2 - The missing information was duration

A four-beat phrase at half-second beat intervals requires sound from 0 to 1 second, silence from 1 to 2 seconds, and a new attack at 2 seconds. The learner's onset-only prompt marks 0 and 2. The learner reproduces those attacks but releases the first sound almost immediately.

The teacher supplies the sustained sound and release in a timed demonstration and a duration-bearing representation. The learner performs the held sound to the release while a familiar gesture keeps the four-beat cycle. In the stipulated next attempt, the sound continues to 1, the following interval is silent, and the attack at 2 returns with the cycle.

The attempt meets the duration requirement with the demonstrated and represented duration available. The earlier loss does not establish a general timing deficit. Cha’s critique of Takadimi helps identify the missing duration in this onset-only prompt. A previously taught continuation/rest convention could supply it, while the beat gesture locates reference positions.

#### RHY.12:5.3 - A smaller supported turn succeeds while the original turn remains difficult

A dancer remembers a figure and has sufficient strength for its movements, but loses balance during its rotation and misses the following weight transfer. If the count already locates the transfer accurately, more counting does not address the observed loss during the turn.

A qualified dance teacher selects a familiar supported rotation with the relevant preparation and continuing transfer, and gives technique-specific feedback. In the stipulated attempt the dancer completes the smaller rotation and continuation. The original unsupported turn still fails. To develop that performance, work on the affected coordination and then return it to the figure. The dancer changed both the size of the turn and the support. The smaller unsupported turn remains untried. If deciding what to change next depends on that distinction, the teacher can compare the same small turn with and without support when both are appropriate. A gain confined to the supported version calls for examining what the support supplies before taking it away.

Use the rhythmic method to identify the contribution and its place in the figure, and the teacher’s professional technique for the movement itself. In the figure, balance control and rhythmic weight transfer must occur together. Their practice can occur at different times.

**Which movement did the accent require (§4.2.1)?** In a brush exercise the player has to change pressure without interrupting a sweep. A separate stroke could sound on time while the sweep stops. Follow the sweep through the sound and check how the player changes pressure. In partnered movement an audible tap leaves open whether the dancer moved their weight when the partner needed that transfer. Trace when the former supporting foot became free to move (§4.2.1) and what the partner could do next. For a question about sensation, use the dancer’s account. [How would we check the change itself](https://fpf.tools/SOM.1:4.3)? When testing transfer, restore the need to choose the movement while the partner continues.

**Who found the place?** In [the brush player’s rehearsal](https://fpf.tools/RHY.11:5.4), a teacher could point to the high note and leave the stroke to the learner. To practise finding the place, let the learner hear both singers and try an accent. If the reply disappears, have the learner sing it from its first sound while the teacher plays the proposed version. Then change roles. In the next phrase leave time for the learner to notice an overlap or keep a successful placement before offering help.

**Can the player use the rebound (§4.1)?** Two stick strokes sound alike. The learner can vary the height of the rebound. They cannot yet feel the difference but can see it in time to prepare the other hand’s entry. Suppose they use that sight to bring the other hand in on time. For a passage with that view, keep the visual reference. If watching the conductor puts the stick out of view, find out what else the player can use in time. A teacher watching the stick can report its height in both versions. That report alone settles neither what the player felt nor how they prepared the other hand.

### RHY.12:6 - Bias-Annotation

Fluent counting can coexist with difficulty controlling duration or movement. A teaching convention can supply a reference the learner would otherwise have to maintain. Identify which contribution the learner performed, the conditions that supported it and what remains open about the joint passage. A local limitation describes performance under those conditions.

### RHY.12:7 - Conformance Checklist

- Identify the rhythmic relation the exercise targets in a recognizable passage.
- For variable accents over a pulse, use evidence that distinguishes a misplaced accent from a disturbed pulse. A single record of the joint passage may cover both, including the continuation after correction.
- Identify the available target information, assistance and bodily or instrumental technique, and any missing prerequisite that limits the exercise.
- When feedback is needed, give the learner a change they can attempt. For a correction during play, check which indication the learner can use in time. Credit the action or choice they made under the observed support. To report a change in their capability, use comparable earlier and later work that actually called on that capability.
- For a claim about joint performance, establish whether the learner used the contribution with the other required actions in the passage.
- When the intended use requires variation, choose it for that use and identify which physical demands it retains or changes.
- State the support and conditions for the result. Revisit a conclusion when a change affects its grounds.

### RHY.12:8 - Common Anti-Patterns and How to Avoid Them

| Failure | Useful correction |
| --- | --- |
| Repeating syllables when the prompt omits duration | Supply the duration for a prescribed ending. Leave it open for the player’s choice. For recall identify the earlier phrase without giving away its ending. |
| Add more counting when balance is lost during rotation | Identify the balance contribution and use appropriate movement instruction when needed. Check its use in the rhythmic figure. |
| Infer that fluent separate parts can be performed together | Use evidence of their overlap and continuation. When joint performance needs development, practise that relation. |
| Increasing variation after every success | Choose the next change from the intended use and current limiting contribution. |
| Withdraw every tool to demonstrate mastery | Retain the supports that belong in the intended arrangement. Establish whether the performer can carry out the specified action without the particular assistance at issue. |

### RHY.12:9 - Consequences

An exercise can expose a rhythmic contribution for practice, give the learner another attempt and identify a missing prerequisite. It may also show that the prompt, performing arrangement or bodily technique needs attention. Practice time depends on the task and the learner. A claim about durable capability needs evidence from the relevant later conditions.

### RHY.12:10 - Architectural Rationale

A description can distinguish a phrase boundary, a gesture cycle, sound duration and movement continuation even when a performer must enact several together. Include the relations that matter to the target in practice so the learner can work on their coordination before any final test.

The relation of constituent methods to the encompassing performance differs from the relation between simultaneous rhythmic layers. Balance control can support several layers, and one layer can require several constituent actions. Practise an isolated contribution when it helps restore the joint result.

HCD supplies methods for practice design, feedback and scheduling. Here the practitioner constructs and interprets a rhythmic exercise and connects its result to the passage.

### RHY.12:11 - SoTA-Echoing

| Source contribution | Adopted use | Limit and alternative |
| --- | --- | --- |
| Nelson, *Solkattu Manual* (2008), phrase against gesture and rate changes | Practise a stable reference together with a phrase whose grouping differs. | These constructions come from a particular teaching tradition. Choose a sequence for the performer, passage and intended use. |
| Cha, “The Takadimi system reconsidered” (2015), compared with Hoffman–Pelto–White and beat-gesture teaching | Establish which beat positions the available reference locates and what information the performer received about sustain and silence before interpreting a failure. | Continuation/rest syllables and an accessible duration-bearing demonstration are possible resources. Comparative teaching effectiveness needs evidence from the relevant learners and task. |
| [Chiou and Chang (2016)](https://doi.org/10.1371/journal.pone.0149221) | In a trained 90-degree bimanual task, performance after feedback withdrawal varied with the information supplied during practice. Identify what a display or cue contributed before judging later independence. | The small study excluded learners who did not reach the practice criterion. Selecting a feedback regime for another learner, for free accent choice or for partnered movement requires evidence for that use. |
| [Caramiaux et al. (2018)](https://doi.org/10.1371/journal.pone.0193580) | The researchers measured timing and movement separately in immediate post-practice transfer tests. Use the target contribution when choosing practice variation. | Timing and movement responded differently. Greater variation of tempo did not help uniformly, and delayed retention was not tested. |
| [Plitchenko, Bégel and Palmer (2024)](https://doi.org/10.3389/fnhum.2024.1381232) | The solo and joint tasks distinguish how an individual practises from how the partners perform together. | The solo-feedback manipulation showed no direct change in the immediately following joint asynchrony measure. The fitted coupling differences concern the model. A feedback recommendation for another use needs grounds for that use. |

These sources support different aspects of practice. Use adequate tradition-specific instruction for a technique the learner needs. Reconsider a practice choice if a change in task, learner population or comparative evidence affects its expected contribution.

### RHY.12:12 - Relations

Use HCD.6 for a representative human practice task, HCD.9 for feedback and retry, and HCD.10 for practice arrangements. E.23.CDI distinguishes the learner, their development and later use. RHY.3 and RHY.9–RHY.11 address the performance constructions. RHY.5–RHY.6 address representations. Use SOM.1 to test a bodily correction and return it to the exercise in §4.2. Use RHY.13 for transfer, retention or dependence on support, and RHY.14 for observation and response. MDPE.8 places the rhythmic development within the wider music or dance practice.

### RHY.12:End

## RHY.13 - Test Transfer, Retention, and Support Dependence of Rhythmic Capability

> **Type:** Method
> **Status:** Stable

### RHY.13:1 - Problem frame

**Use this when** you need to know whether a rhythmic contribution remains available after an interval, in a changed passage or with different support. A new tempo, entry, phrase, partner or representation can change what the performer must supply. The answer may guide development or performance, or explain a previously observed attempt.

Identify the claim and the comparison that could settle it. Use an adequate existing performance or other relevant evidence. When the evidence leaves a question open, identify the missing condition or explain why the proposed probe cannot answer it.

Use a familiar performance under its established conditions. For human development, HCD.12 and HCD.13 supply methods for transfer and retention. Identify whether the relevant contribution belongs to a person in a particular role, an equipped performer or a group. For retention, establish the earlier capability and its availability again after the relevant interval, with the support needed to interpret both occasions. For a controller, assess the configuration or policy against its engineering criteria. A psychological explanation needs evidence for the proposed process.

### RHY.13:2 - Problem

A familiar count, gesture or partner may supply the reference attributed to the learner. Changing notation can remove duration information. Increasing the tempo can demand a movement the performer or actuator cannot make. If an interval elapses and the support also changes, either change may contribute to a different outcome. The comparison alone does not isolate their effects.

A useful probe therefore preserves the rhythmic contribution under investigation while making the changed condition and its possible consequences interpretable.

### RHY.13:3 - Forces

| Force | Practical tension |
| --- | --- |
| Representative change and attribution | A realistic new situation may change several conditions; that tests usability but may not identify why it failed. |
| Support and independence | Removing a prompt can expose an unlearned contribution or remove a legitimate part of the performing arrangement. |
| Retention and renewed learning | Demonstration, warm-up and earlier probes can change the capability being inspected. |
| Scope and testing burden | A small contrast can answer a local question. A claim about a wider range needs evidence that covers it. |

### RHY.13:4 - Solution

#### RHY.13:4.1 - State the needed continuation and the claimed contribution

Identify the contribution, who or what supplies it, the conditions under comparison and what is already known. A proposed performance can be assessed for feasibility before anyone has performed it. Choose the question the comparison must answer.

- **Transfer:** can an earlier rhythmic contribution be used in a meaningfully changed passage or condition?
- **Retention:** can the relevant contribution still be performed after an interval under the stated reference conditions?
- **Support dependence:** what remains available when a particular source of reference, information or assistance changes?
- **Combined use:** can the whole perform with the later passage, support and arrangement? Evidence about the whole arrangement may settle that question even if it leaves the cause of the outcome open.

Use the result sufficient for the assignment. If the intended use keeps the same participants and supports, an adequate observation of that combination can settle the question. For a change of partner, establish the cues, responses and timing required, and whether the evidence covers them for the partners allowed. Keep the original conclusion under the conditions that warranted it (§5.1).

Identify who supplies the reference, the entry, the articulation, information about duration and any other contribution needed. To assess the performer after a withdrawal, establish which of these contributions must continue, what will remain available and what the performer must now supply (§§5.1, 5.3).

#### RHY.13:4.2 - Build a rhythmic contrast that can answer the question

Identify the reference, grouping, duration, articulation and receiving task. Preserve the conditions needed for comparison and vary those whose change the claim concerns. Use RHY.2 and RHY.5–RHY.6 to establish what the source or representation supplies. If several conditions change together, the comparison may qualify their combined use.

| Selected change | Construct the probe | Interpretive condition |
| --- | --- | --- |
| Tempo | Specify the relations to preserve as the beat period changes. Include the time required for movement and recovery. | Correct interval ratios establish relative timing. Physical feasibility at the new speed depends on the available actions. |
| Entry or cycle position | Start from another meaningful point while retaining enough information to recover the reference. | A withheld answer cue can test recognition; an absent indispensable reference makes a different task. |
| Phrase or material | Keep the earlier contribution needed while changing the relevant grouping, duration or articulation. | Distinguish transfer of timing from newly required instrumental technique. |
| Representation or modality | Identify the information available in the new convention or channel. Check any skill needed to read or realize it. For performance from the new representation, supply the information and access to the convention it requires. For recall, identify the earlier phrase without supplying the part to be recalled ([§5.3](https://fpf.tools/RHY.13:5.3)). | An onset string leaves the sustain open if two releases fit the same attacks under the conventions and constraints available to the player. Evidence of remembered duration answers a different question. |
| Partner or responsive equipment | Examine the cues and responses under the new arrangement while the passage continues. | Following a fixed recording can establish alignment to that recording. A claim about reciprocal correction needs a responsive exchange. |
| Support | Change the named count, gesture, score or cue while retaining other required contributions. | Record which contribution was withdrawn; a changed instrument or provider may change the tested whole. |
| Delay | Use an interval relevant to the question and identify the reference conditions at either end. | Include intervening practice or changes that affect interpretation. The interval by itself leaves the cause of any difference open. |

If success depends on a new prerequisite, use adequate existing evidence if available. If a feasible check could distinguish a missing prerequisite from a performance failure, check it before attributing the failure. A known actuator recovery time can rule out a proposed tempo directly. For transfer through a new notation, establish what information the notation supplies and whether the performer can read it. If the required convention is unavailable, state what can still be assessed.

**Would the player have to change the timing?** Suppose the partner chooses how long the beat will last. We want to know whether the player can adjust the time of an accent to that choice. Start with what the player could tell **before** the partner’s gesture. Did the spoken instructions, an earlier movement or the order of attempts already tell the player which timing to use?

Take durations still possible on the same earlier evidence. For each, find the allowed contact times measured from the preceding beat. If the player can use one preparation and stroke to make contact at the same elapsed time throughout, success alone cannot show adjustment to the gesture. To rule out a fixed time, look for durations with **no contact time in common**. If placement from fraction `u` through `v` is allowed, the shortest possible beat of length `S` requires contact by `vS` and the longest of length `L` requires it no earlier than `uL`. Choose permitted durations with `vS < uL` if available. This rules out a single elapsed time even before you consider the movement. Otherwise `uL` fits both placement ranges, though a particular stroke may rule it out. [How large a change of tempo would force a timing change](https://fpf.tools/Library.Reference:1.4.27)?

**Does a change of stroke force a change of time?** A player may use different strokes and still land at the same instant. For each beat length, collect the contact times available by **any** stroke after the cue, including the time needed for recovery. Keep the times common to **all** beat lengths. Do this from one preparation reachable before the cue. If the player can tell the durations apart when choosing a stroke, any surviving time works from that preparation. Repeat for each preparation the player could have chosen. A single workable preparation leaves fixed timing possible. If some durations are still indistinguishable, check whether the player can reach the same time with one course of action until they can tell the durations apart. For a claim about the player's choice of timing, check what their action controls. A mechanism can change the contact time in response to a partner while the player repeats one command.

**Could the player succeed by responding?** From [one common preparation](#rhy11441---keep-a-common-time-while-allowing-different-actions), test continuations for every beat length still possible. For each duration, find when contact would fit the phrase and leave time to recover by the following beat. Could contact at the limit work? For a fixed time from the first movement that must differ to contact, subtract that time from each available contact time. When could the player tell enough to choose the next movement and still make contact in time? If some durations still look alike at that choice, require one continuation up to the next usable distinction. At that point check again what is still possible from the movement already in progress. Check the supporting movement too.

Two successful placements in disjoint ranges establish a difference in timing. To attribute it to the gesture, [follow the response where the possible guides diverge](#rhy944---try-the-receiving-relation-while-the-passage-continues) and establish [how the gesture entered the performance](https://fpf.tools/C.26.2:4.3.1). If the player has to choose the placement as well, leave that choice open.

**Will the observation resolve the difference?** Even if only different timings can succeed, the recording may still fit a single timing on both attempts. Before arranging the comparison, [check what all possible readings would show](https://fpf.tools/RHY.14:4.2). To infer a difference in a particular performance, use the observations from that performance (§5.2).

#### RHY.13:4.3 - Separate retained performance, support and new instruction

Use HCD.11 to assess what the person did, HCD.12 for transfer or learning from a new source and HCD.13 for retention or dependence on help. An existing take can establish a person's present contribution with the partner and tools the work requires. For a new probe of independent selection, observe the choice before supplying the answer. After a demonstration, identify what the learner reproduced and which choices, such as preparation or allocation, they still made. To establish a gain, compare their earlier and later performance of that contribution under comparable support. To attribute the gain to a particular exercise, seek grounds that distinguish its contribution from other practice or changes in the task. A partner-dependent choice can be observed in the duet. For a teacher’s choice of exercise, let the teacher hear the difficulty before naming it or supplying the exercise. For a player’s choice of cue, check whether the side of the stage, instrument or wording of the task already settled the choice.

For a retention claim, use comparable earlier and later tasks and support, or account for a consequential change. To examine the contribution of a particular support, compare performance under the relevant support conditions. A failed later attempt with assistance withdrawn can establish a failure under those combined demands. To investigate loss over time without the cue, look for an earlier attempt without it and a later one before renewed instruction. To investigate its immediate contribution, compare with and without it at the same stage, allowing for practice and order effects (§5.1).

Account for the order of attempts. Restoring a cue after a failure may help locate a difficulty, and the first attempt may give the learner practice. Report the retry as a later attempt. Seek another contrast when it could answer a material question at a justifiable cost.

For a performing device, identify the hardware, controller, calibration, retained settings and support on which the result depends. Separate restoring a setting and repeating a performance from acting under a changed condition (§5.4). To claim an improvement through training, use the relevant training and evaluation evidence. Replaying saved commands on the same calibrated device can suffice for a repeat engagement. If a different instrument or a live partner changes when the action must start, work back from the required effect, such as contact, a change of load, a visible movement or a sound (RHY.4 §4.2). When would that effect still serve the passage? Would it count at the limit? When could the controller recognise the cue and send a command that would produce the effect in time (§4.2)? Use a record or test the device if its actual response still matters and is unknown.

#### RHY.13:4.4 - Observe the contribution and interpret the result

Use a suitable observation of the relevant technique and arrangement. Conduct a new probe if the question needs one and it is feasible. Examine the required relation, such as continued reference, phrase grouping, sustain and release, timed entry, joint correction or coordination through an overlap.

For an attempted passage, distinguish the outcomes below. If no attempt occurred, report what the specification, physical limits or other evidence establish and which performance claims remain open.

1. The target relation is performed under the stated conditions. Use that result at this scope.
2. An interpretable attempt misses a required relation. Describe the failure. If its cause matters, look for evidence about retrieval, recognition, technique, physical demands or coordination with another contribution. Keep the cause open if the evidence cannot distinguish it.
3. A missing input, observation or prerequisite can make the attempt uninformative about the intended claim. An established physical limit can itself answer a feasibility question. Give the narrower result the evidence supports. Repair the condition if the remaining question warrants the work.

Keep what the earlier performance established under its familiar conditions. A failed novel passage describes performance under its own conditions. A correct structural answer establishes the relation calculated. To claim physical enactment, use evidence of the required actions. Use RHY.12 for needed human practice, RHY.9–RHY.11 for a change to the arrangement or coordination, and RHY.14 for a missing observation.

#### RHY.13:4.5 - Return a bounded conclusion and next use

State what the evidence shows about transfer, later performance or performance under the specified support. Name the changed conditions and the limits of the comparison. Which assignment can proceed? Would an existing observation cover the remaining condition? Choose practice when the performer needs to develop the contribution (§5.1).

Return the local conclusion when it answers the question. A claim about the cause of learning or the prevalence of a result across learners needs evidence for that claim. When a stronger conclusion matters, identify the additional contrast or observation that could change it and weigh its value against the burden through C.11.DUA.

When the passage, convention, performing whole, support, interval or intended range changes, check whether the conclusion still applies to the use in question. Keep the findings whose conditions hold.

**In practice:** identify the claimed contribution and its holder. Check what the changed condition requires, use evidence for that condition and state the scope of the result.

### RHY.13:5 - Archetypal Grounding

The following examples stipulate the probe conditions and outcomes to show how to interpret them. They do not set standard test conditions or report measurements from learners.

#### RHY.13:5.1 - A later success still uses the teacher's reference

At the earlier lesson, the learner was observed maintaining a three-beat gesture cycle against a two-syllables-per-beat phrase with the teacher giving the beat. The intended later use permits the learner's own gesture and calls for entry without the teacher.

At the next lesson, the first familiar attempt with the teacher's beat succeeds. In the following attempt without that external beat, the learner resets the gesture at the phrase boundary. The score and duration information remain available, so this contrast does not withhold a missing part of the phrase description.

The first attempt at the later lesson establishes performance with the teacher’s reference. The second shows that the learner missed the reset-free continuation without that reference in this passage. The first post-interval attempt without supported rehearsal remains unobserved. For independent continuation, the teacher keeps the supported passage available and selects practice in supplying the reference. The sequence leaves the cause of the second failure open.

For rehearsal the teacher can say, “With my beat you kept the phrase together. When I stopped giving it, the gesture started again with the phrase. Let’s work on keeping your gesture going there.” If the next assignment is simply to perform with the teacher, the first take may suffice (§4.5).

#### RHY.13:5.2 - Relative timing transfers to a changed beat period

An earlier recording shows this learner performing a four-unit phrase with attacks at units 0, 1 and 3 and continuing into the next cycle. The unit was 0.5 seconds: the attacks occurred at 0, 0.5 and 1.5 seconds, with the cycle returning at 2. The learner supplied the attacks using the agreed beat reference.

The next use has a 0.4-second unit and the same grouping and articulation. The target attacks are therefore 0, 0.4 and 1.2 seconds, with the cycle returning at 1.6. The learner understands the unchanged convention and can make the required familiar actions at that speed.

Suppose this tempo is new for the learner in this phrase. In the first attempt at 0.4 seconds per unit, with the same permitted reference and no demonstration of the changed passage, the learner preserves the relative positions and continuation within the accepted tolerance. The two performances support transfer of the earlier timing contribution to this tempo. If the earlier evidence consisted only of the score, the later take would still establish present performance at 0.4 seconds per unit. The same person's earlier contribution would remain open. A different entry position, new technique or responsive adjustment to a partner needs grounds for that further use.

**Did the timing have to change (§4.2)?** Return to [the two tempos](#rhy1154---move-an-accent-without-moving-the-pulse) in RHY.11 §5.4. The beat can last 1.00 or 1.20 seconds. An accent at 0.54 s fits both within the agreed range of 45% to 55%. Suppose the phrase also allows a beat of 1.30 s. Its earliest contact is 0.585 s, later than the 0.55 s limit on the one-second beat. From one common preparation the first stroke takes 0.10 s to reach contact and 0.45 s to recover. With that stroke and a cue understood at 0.40 s, the player could start at 0.40, 0.50 or 0.55 s for beats lasting 1.00, 1.20 or 1.30 s respectively. Contact at the midpoint of each beat leaves at least 0.45 s to recover. Did the player vary the timing, and [can we tell from the recording](#rhy1442---match-events-without-concealing-omissions-or-additions)?

On the short beat the latest acceptable contact allowing recovery is 0.55 s. On the 1.30 s beat it is 0.715 s. The first stroke must therefore start by 0.45 s or 0.615 s respectively. Suppose the player can only wait and then begin this stroke. If nothing distinguishes the two beat lengths for the player by 0.45 s, waiting longer misses the short beat. Starting by then puts the contact too early for the long one. If the player can steer a stroke already in progress, return to [RHY.11 §4.4.1](https://fpf.tools/RHY.11:4.4.1). Did an announced order of takes tell the player the tempo before the cue? Establish what the player could tell from the gesture and when they actually used it.

#### RHY.13:5.3 - Removing information is not a clean independence test

A learner has performed a sound lasting two beats followed by two silent beats from a duration-bearing prompt. A proposed “test without the score” supplies only attack syllables at the beginning of each four-beat cycle.

For a memory question, identify the earlier phrase without telling the learner when to release. Compare the performance with that earlier ending. For an interpretation question, check what the new string determines. An immediate release and a two-beat sustain fit the same attacks.

For the interpretation task, the teacher supplies a familiar duration convention and lets the learner read the phrase before demonstrating it. Suppose two previously unshown phrases have the same attacks and indicate different releases. The learner identifies which sign sets the release in each and plays both accordingly. This supports reading and performing those durations with the convention available. A suitable earlier reading could supply the same evidence. Alternatively, a timed demonstration can give the moment of release directly. Playing the demonstrated phrase establishes reproduction with that information available. The onset-only prompt and either later success leave recall and forgetting open. Cha's critique supplies the distinction between the onset and the missing duration.

#### RHY.13:5.4 - The new physical demand exceeds the equipped performer

A controller preserves a rhythm with attacks one, then two time units apart. Its reference configuration has a 0.5-second unit and an actuator that needs at least 0.45 seconds between the relevant actions.

At 0.4 seconds per unit, the gaps still span one and two units respectively, but the first interval is shorter than the actuator’s 0.45-second minimum. That known limit rules out the proposed configuration for this tempo.

The actuator limit answers the feasibility question. If a new arrangement is wanted, consider a different realization or actuator, or a slower tempo if the required tempo can change. Check the resulting performance when the later use depends on it. The controller’s timing construction remains valid for the specified rhythm. A replay of the first passage after reloading its saved configuration might still succeed. That would establish a return to the original conditions. It would leave the faster passage unplayed (§4.3).

### RHY.13:6 - Bias-Annotation

A teacher’s count may be supplying the learner’s reference. Hardware or support may be supplying a result attributed to a control policy. Identify what each supplied in the observed attempt. Retain accessibility aids and performance resources that belong to the intended arrangement, and limit the conclusion to the conditions examined.

### RHY.13:7 - Conformance Checklist

- A current assignment rests on what the relevant person or arrangement can supply. A transfer or retention claim connects that contribution to the same holder's earlier performance, the changed task or intervening interval, and the support on both occasions.
- The account identifies the rhythmic relation and the changed condition or interval at issue.
- The result states which needed information, convention, physical capability and support were present, absent or unknown.
- Instruction and earlier attempts are reflected in the result's scope.
- For an observed passage, the result identifies whose action or selection the evidence establishes, including a response made within a pair. A proposal ruled out by an established physical limit can be assessed before anyone attempts it. A claim of acquired capability establishes a change under comparable conditions; attributing it to particular instruction has grounds for that attribution.
- A failed or unresolved result states what is established and what remains open. Further testing, practice or a change of arrangement serves a remaining task.

### RHY.13:8 - Common Anti-Patterns and How to Avoid Them

| Failure | Useful correction |
| --- | --- |
| Calling a delayed unsupported failure forgetting | Separate the time and support questions, or retain the combined-use conclusion. |
| Testing duration interpretation from attacks alone | Try two releases against the same attacks and the agreed convention. If both fit and one is required, supply the missing indication for a reading task. To test recall, ask for a duration the learner previously received. |
| Treating a new movement's failure as loss of learned timing | Inspect its technique and physical demands before revising the earlier timing claim. |
| Claiming partner adaptation from fluent recorded accompaniment | Use evidence of the responsive exchange for a claim about reciprocal adjustment. |
| Taking simulated mastery as observed human capability | Report what the model establishes under the simulated conditions. A claim about a human performer requires suitable evidence about human performance. |

### RHY.13:9 - Consequences

A qualified result may settle a question about a past performance or guide a rehearsal. Keep what the earlier performance established under its familiar conditions. If the performer needs to develop a missing contribution, direct practice or support to it. Testing the whole later arrangement can establish whether it works while leaving the cause of a failure open.

### RHY.13:10 - Architectural Rationale

Tempo, representation, support and embodiment affect different parts of a rhythmic task. An unchanged relative pattern can exceed an actuator’s recovery time. A new notation can omit information an earlier one supplied. A new partner can change how the two performers correct one another. Interpret the comparison in light of the change it contains.

For a human performer, use HCD to design and interpret the capability comparison. RHY identifies the changed rhythmic condition and the relation the performer must preserve. For a claim about human development, include the instruments and assistance that belong to the performance. Use the applicable engineering or training methods for claims about a device, controller or its physical realization.

### RHY.13:11 - SoTA-Echoing

| Source contribution | Adopted use | Limit and alternative |
| --- | --- | --- |
| Cha’s Takadimi critique, original Takadimi conventions and Nelson’s phrase/gesture practice | Identify the reference the gesture supplies, any source of duration information and the learner’s performance of the relation. | Withdrawing a source can remove required information. Identify whether the task calls for memory, interpretation or enactment. |
| [Caramiaux et al. (2018)](https://doi.org/10.1371/journal.pone.0193580) | The researchers distinguish familiar from novel tempi, altered sequences, timing and movement. Use the distinctions relevant to the claimed transfer. | The study tested novice keyboard performance immediately. Claims about delayed retention or a generally suitable amount of variation require other evidence. |
| [PianoGym](https://doi.org/10.1371/journal.pone.0351141) | Its simulated learner and scheduling benchmark model mastery and fatigue under stated constraints. | The reported outcomes concern the simulator. To claim human retention or physiological safety, use evidence appropriate to the human learner and the conditions of practice. |

Use a performance contrast that answers the question under the conditions of interest. Reconsider the affected comparison if a source changes what the performer must supply, how a probe is interpreted or which claim the result supports.

### RHY.13:12 - Relations

Use HCD.12 and HCD.13 for human transfer, retention and support comparisons. E.23.CDI helps identify who or what has the capability and what has developed. Use RHY.2 and RHY.5–RHY.6 for structural and representational inputs, RHY.9–RHY.11 for performance arrangements and coordination, RHY.12 for needed human practice and RHY.14 for observations. Use C.11.DUA to judge whether the attainable result of further checking justifies its burden.

### RHY.13:End

## RHY.14 - Observe and Compare Rhythmic Performance and Response

> **Type:** Method
> **Status:** Stable

### RHY.14:1 - Problem frame

**Use this when** you need to establish what a performance or a response shows about rhythm. An existing observation may answer the question. A timing average can hide an unmatched attack. Equal attack positions can hide a break in continuous movement. A listener’s desire to move and the movement they perform may differ.

Identify the relation or response at issue and the passage in which it can be observed. Return the observation or comparison the evidence supports. If it leaves a material distinction open, name it. If further observation is being considered, weigh what it could establish against the work it would require.

Use MDPE.12 to combine different kinds of music-or-dance evidence for a wider question. For a rhythmic observation, match events, trace the course between them or examine the particular response at issue. Use the operation the question requires.

### RHY.14:2 - Problem

Observation selects what becomes visible. An onset detector can miss a quiet stroke or count a reverberation twice. A camera can show placement without revealing the pressure a partner uses. A request to tap changes listening into a task that includes producing an action.

Choose an observation that preserves the relation the question concerns. Examine any loss of information that could change the conclusion, such as a missed event or an interruption between two matched landmarks.

### RHY.14:3 - Forces

| Force | Practical tension |
| --- | --- |
| Resolution and relevance | Finer timestamps help when they measure the event relevant to the question on a suitable time reference. |
| Summary and continuation | A compact value can hide a missed event, changed grouping or interruption between landmarks. |
| Report and performed response | What a participant feels, intends and does can answer different questions. |
| Comparable conditions and actual use | Controlling a comparison can remove the partner, expressive variation or support needed by the real task. |

### RHY.14:4 - Solution

#### RHY.14:4.1 - Select the rhythmic result and an adequate observation task

Identify the rhythmic result needed. The question may concern event placement, duration, reference continuation, coordination, whether a partner can use a signal, effort, desire to move, pleasure or another specified response. Keep distinctions that can change the answer or its use.

Use an adequate observation if available. To design one, imagine the passage with and without the required contribution. Follow each version through the proposed recording or listener task. A shared report defeats a guarantee of telling the two apart from that report alone. For a decision in the passage include the other signs available in time. Check that the same information cannot occur both with and without the contribution over the range at issue. How can the observer use it to tell which occurred? Where both could give the same answer, look for another sign at the point of divergence or limit the finding to what that answer supports.

- For **event placement**, identify the events whose positions matter and what they are to be related to. The reference may be another observed event or one prescribed by the work.
- For **continuation**, examine the sound, movement or contact through the relevant span, including its preparation and release where they matter.
- For **interaction**, identify the joint result that matters. For an attributed response, establish whose cue was available, who could change the next action and what the receiver did with that information in this passage.
- For **experienced response**, use the participant’s account of that response under the stated listening or performing conditions. Ask for the account when it is needed and can be obtained.
- For **enacted movement**, identify evidence of the action in question. To judge its timing or coordination, relate it to the required reference.

Use RHY.4 if the target event or received landmark is unclear. Locate an attack, peak, weight transfer or judged perceptual position by a rule appropriate to that event. For a question about transfer or retention, RHY.13 identifies the conditions of the probe. Use the relevant observation here within those conditions.

#### RHY.14:4.2 - Match events without concealing omissions or additions

Start with the temporal relation the question asks you to compare. Select the passage, the events and a rule for identifying them. A question about how two performers end a freely phrased passage can be answered by the interval between their releases. If the task concerns a scored position, a pulse or another prescribed reference, establish which events should correspond to it and what ornament or displacement is permitted. Preserve ambiguities that could change the conclusion.

For a complete ordered phrase with one attack per place and no extras, check the counts and test the first against the first, and so on. For ornaments or missing attacks, keep the possible positions after each stroke. Advance by a match, omission or extra attack consistent with what you know. A single stroke may fit two windows. Count it twice only if it serves both parts by agreement. Discard assignments that cannot account for the rest of the phrase. Check which meet the performance requirements. Even if none pass, alternative accounts of a mistake can call for different corrections. Look for a distinguishing sound or movement and report any remaining ambiguity.

For a question about adherence to an intended time, compare each established match with its prescribed time, including deliberate offsets. A signed difference gives the direction of the deviation under the sign convention used. The absolute value gives its size. When the question concerns a stable offset or drift, examine how the intervals and differences change across the passage. Report any summary with its matched events and unresolved locations.

Before using a detector result to judge a performer, check event identifications that could change the judgement. A quiet attack, echo or changing sound envelope can affect detection. Use the recording or another suitable observation where it can distinguish a detector error from an event the performer produced. If it cannot, keep the identification open. Preserve confirmed performed events in the comparison.

For observations from different devices, apply RHY.4 to their time reference and recording delays. If an uncertain delay could explain an apparent timing error, state that limit on attributing the error to the performer. For a claim about a particular joint performance, also establish that the recordings cover that take. Check the origin of the records independently of their alignment (§5.1).

**Can the recording settle where the accent fell?** Suppose placement from fraction `u` through `v` of a beat is acceptable, with `0 ≤ u ≤ v ≤ 1`. Call the recorded times of the two beats `x` and `z`, with `x < z`, and that of the accent `y`. Find the time at each edge of the permitted range by going that fraction of the way from the first beat to the second. How far inside each edge is the accent?

    margin after the opening = y − ((1 − u)x + uz)
    margin before the close  = ((1 − v)x + vz) − y

Placement meets the requirement when both actual margins are nonnegative. A recording delay common to all three events cancels. A common positive change of time scale preserves both signs. To check recovery in seconds, establish the clock rate as well.

How accurately must we locate the events? Suppose each recorded time can still be off by at most `e` in the same units. Each edge can move by at most `e`, since its two weights are nonnegative and sum to one. The accent can move the other way by as much again. If both recorded margins are at least `2e`, the placement is within the agreed range. Could a smaller margin suffice? If all combinations of these errors are possible and the beats stay in order, the limit is exact. To reduce the first margin by `2e`, put both beats `e` later and the accent `e` earlier. Reverse those shifts for the second. Either margin below `2e` therefore allows a miss. If the errors are linked, [keep the combinations the recording permits](https://fpf.tools/C.16.IR:4.2).

**Did the time from beat to accent change between two takes?** On a calibrated clock subtract the time of the first beat from the time of the accent in each take. Each elapsed time can be off by `2e`. The difference can be off by `4e`. An observed gap greater than `4e` rules out equal elapsed times. With only these four timestamps, all combinations of errors in the closed ranges possible and admissible event order throughout, a smaller gap or equality still permits a common time. Each elapsed time can move continuously across its full error range, so the two ranges meet.

**Before recording, how far apart can we count on the contacts being?** For beats of lengths `S` and `L`, with `S ≤ L`, compare the latest allowed short-beat contact `vS` with the earliest long-beat contact `uL`. If placement alone constrains the player, the smallest difference in elapsed times between successful attempts is `D = max(0, uL − vS)`. Overlap permits a difference of zero. If preparation and recovery restrict the choice further, this remains a lower bound. For a tighter bound, keep only timings the player could actually combine. How close can those contacts come? Can they reach that separation ([RHY.13 §4.2](https://fpf.tools/RHY.13:4.2))? Check that the player can succeed in both attempts.

Suppose successful performances must differ by at least `D`. Could the record alone rule out a fixed time, even without assuming success when interpreting the record? In the least favourable direction the recorded gap could shrink by `4e`. If every successful pair is more than `8e` apart, every recorded gap will exceed `4e`. Even allowing `2e` either way on each observed elapsed time leaves the two ranges disjoint. A separation `D > 8e` suffices. What if the separations approach `8e` from above but never reach it? Every pair still passes this test, though we can promise no fixed extra margin. If the player can attain a separation of `D` and all those errors are possible, `D ≤ 8e` allows a recorded gap of at most `4e`, since the errors can reduce the gap by any amount up to `4e` or to zero. Then a fixed time could also explain that record if no further evidence excludes it.

For an actual record, extend each observed elapsed time by `2e` in each direction. Where the two ranges overlap, a fixed time still fits the four readings under these assumptions. To establish placement, check both margins for each take. At an exact edge, even a fine recording can leave success open. To guarantee a favourable reading under every allowed error, allow an actual margin of at least `4e` at each edge. Each recorded margin will then be at least `2e`. Conflicting observations call for checking the clock, event identification and error bounds. A common delay, linked errors or independently established beat times can change both bounds. Check what the available clock and observation procedure actually allow (§5.1).

#### RHY.14:4.3 - Preserve the relevant course between landmarks

When the question concerns sustained sound, continuous movement, changing pressure or a shaped envelope, select the portion that must continue or change. Observe that portion at a resolution that can reveal the consequential interruption, peak, release or reversal.

A few snapshots may establish the sampled positions. To assess a break between frames, compare the gap between observations with the shortest break that matters. If such a break could fit unseen, check first for a justified model or bound for the movement. For a quantity that must stay within a band, could it get outside and back between these two readings at its fastest possible rate of change (SOM.3 §4.3)? If the answer is still open, closer observations can help when available for that passage. More frequent images alone cannot establish changes in pressure that the camera cannot detect. State which features it supports. Equal starts, ends and peaks permit different paths between them.

For a human or partnered passage, a short demonstration, recording or observation of the partner’s response may answer the question. If continuation was lost, locate where it became unavailable. Visible motion may continue while contact pressure is lost. Use an adequate observation of pressure for that claim, or report what the partner experienced on the basis of their account.

Return the relevant trajectory, marked span or qualitative contrast with its reference. Use RHY.7 to compare structural properties when needed. Seek further samples if they can resolve a question worth the additional work.

#### RHY.14:4.4 - Elicit the response actually needed

For an experienced response, use an existing account or ask for the participant’s response to this passage. When the intended use can depend separately on pleasure and on the urge to move, ask about each. A single rating can hide opposite preferences (§5.3). Explain a scale if you use one. A participant’s description can suffice for a rehearsal.

Keep response tasks distinct when combining them changes what is measured. Tapping adds a performed action. Continuous rating takes attention during the passage. A body map reports where a sensation was felt. Asking afterwards reduces some competing demands and relies on recall. Interpret each response under the conditions in which it was obtained.

For movement, observe the entry, alignment with the beats, continuation through a gap or a stop. A partner's timely entry can establish that a duet met its target. If the question is whether the partner read a particular gesture, consider other ways they could have entered, such as a known count or another player's sound. A reliable participant account or a change communicated in time only through that gesture, followed by an identifiable response to the change, can support the reading. A camera may show the hand without showing what the player could see. Reconstruct the view, the moment the alternatives became distinguishable and [what the player did while the choice was still open](#rhy944---try-the-receiving-relation-while-the-passage-continues). A later trial may show what the pair can do now while leaving their earlier entry unexplained. Keep the live partner when assessing mutual adjustment. The producer's confidence and a listener's desire to move answer questions about their own experience.

Include differences in familiarity, reference interpretation, preparation, arrangement and opportunity to move when they affect the comparison. Someone instructed to remain still has a different opportunity to act from a freely moving participant. Use only the personal information needed for the comparison.

#### RHY.14:4.5 - Compare the observations and keep their consequences distinct

Compare observations under conditions appropriate to the claim. Identify the condition under comparison, whether deliberately changed or found in earlier performances, and other differences that affect the claim. A within-person or within-pair comparison may settle a local question. A population or causal claim needs a design adequate to it.

Choose the unit from the use of the result. A count of performers who made their entry can settle a participation threshold. A count that includes entries anywhere in the phrase can be the same for simultaneous and staggered entries. To accept a joint entry, use evidence that the required performers entered within the agreed timing in the same take. A report already made under that condition may suffice. Inspect particular events or responses when their order, distribution or relation can change the answer. Include missed actions, interrupted continuation and receiving responses when they affect interpretation. A smaller timing error for the matched attacks may coexist with an unusable sequence. Different listeners or purposes may favor different passages.

Use suitable grounds for timing, perception, interaction and burden. C.16 and A.19.CPM guide measurement and comparison. Use MDPE.12 when the result must be combined with wider performance, recognition or cultural evidence. If a choice is needed, use the method and authority that apply to it.

Report what was observed, under what conditions and what it establishes. State material limits on a comparison. A reference to an accessible observation, a short annotated recording or demonstrated contrast can suffice when the recipient can use it for the question at hand.

Finish when the evidence answers the question or the remaining limit is clear. Use C.11.DUA when deciding whether to seek another observation. If the event convention, detector, passage, participant, support or observation task changes, reconsider conclusions whose use depends on that change.

**In practice:** identify the relation or response at issue. Interpret the events, continuous course or participant’s account under the conditions observed. State what the evidence supports.

### RHY.14:5 - Archetypal Grounding

These constructed observations show how to interpret and calculate a rhythmic result.

#### RHY.14:5.1 - A smaller average hides an unmatched attack

The intended passage has five attacks at 0, 0.5, 1, 1.5 and 2 seconds, with no additional attacks. The local task accepts a deviation up to 0.10 seconds for event matching. It requires all five attacks.

Recording A contains attacks at 0.02, 0.52, 1.20, 1.52 and 2.02 seconds. Inspection confirms five performed attacks. The rule matches four, each 0.02 seconds late. The expected event at 1 has no match in its window. The performed attack at 1.20 falls outside every window. The two unmatched entries describe the failed correspondence under this rule. One displaced attack can account for both.

Recording B has exactly five attacks, all matched. Their signed deviations are −0.04, 0.03, −0.02, 0.04 and −0.01 seconds, giving a mean absolute deviation of 0.028 seconds. A’s mean of 0.02 seconds covers four matched attacks. B meets the complete-sequence criterion. A misses it.

Select B for this five-attack passage. If repair of A is wanted, examine the attack observed at 1.20 seconds. A task permitting that displacement as an ornament would need matching and success conditions that reflect it.

**An ambiguous correspondence.** Another fragment requires attacks at 0 and 0.12 seconds and allows a deviation of 0.10 seconds. The recording contains one confirmed attack at 0.06 seconds. It falls inside both windows and can satisfy only one expectation. The fragment fails the two-attack requirement. For a repeat of the whole fragment, that is sufficient. If the correction depends on which action was omitted, inspect an identifiable sound or movement in the recording. Where it gives no distinction, report the unresolved match.

**Can the recording settle the placement (§4.2)?** Two tracks from different rehearsals can both follow the same click. First establish which records belong to each take. Return to [the 1.20 s beat](#rhy1154---move-an-accent-without-moving-the-pulse). At 0.54 s from the first beat the accent is exactly at the 45% opening. A common recording delay leaves that judgement intact. If the contact alone could have happened a little earlier, the recording now allows a miss as well as a success. Check what the detector used to mark contact before asking the player to move it.

Now compare [the 1.00 s and 1.30 s beats in RHY.13 §5.2](https://fpf.tools/RHY.13:5.2) under the same 45% to 55% rule. Suppose the performer actually lands at 0.55 s and 0.585 s, the closest two successful times. Use only the start and contact times in each take, with errors of up to 5 ms on each timestamp in any combination. The first elapsed time could read 0.56 s and the second 0.575 s. The apparent difference is 15 ms. The two ranges, 0.550–0.570 s and 0.565–0.585 s, overlap. A fixed 0.5675 s fits these four readings. It would miss both targets. Relying on successful placement to exclude it would assume part of what we wanted to test.

With errors bounded by 4 ms instead, any two successful times are at least 35 ms apart. Their recorded difference is at least 19 ms. A fixed timing could account for at most 16 ms. This resolves the timing difference whenever both attempts succeed. To establish success from an actual record, still check both placement margins in each take. If the recording gives the two edge times exactly, the corresponding margins are zero. With errors still possible, both placement judgements remain open. To infer use of the partner’s gesture, return to [RHY.13 §4.2](https://fpf.tools/RHY.13:4.2).

#### RHY.14:5.2 - Sampled peaks do not show continued support

Two recorded movement variants have the same initial position, peak at the accent and final position. The receiving task needs a continuing sweep through the accent.

The video shows the motion between the three landmarks. A continues the sweep through the accent. B stops, accents and restarts. The intervening motion distinguishes the variants.

A meets the visible-continuation requirement. If the partner reports a loss of contact pressure, the report supplies the partner’s account of what they felt and the video still establishes visible motion. For a claim about pressure itself, use a suitable contact observation. A partner-response comparison can answer a question about how the partner received the contact. If that evidence is unavailable, state the corresponding limit.

#### RHY.14:5.3 - A listener's preference does not yet show movement

Ask “How much did you want to move?” and “How much pleasure did you experience?” A seated listener compares two passages using the same five-position scales for desire to move and for pleasure. Suppose the listener rates A at 5 for desire to move and 3 for pleasure, and B at 2 and 5 respectively. Movement was not observed.

This listener reports a stronger desire to move for A and greater pleasure for B. If that listener wants to try the passage that gave them the stronger desire to move, their ratings favour A. If they want to repeat the one they enjoyed more, their ratings favour B. Choosing what matters today, or how to weigh the two experiences, is still up to the listener. Claims about coordinated movement or another population require evidence for those outcomes.

For a session with other participants, the organiser can offer A for an exploratory trial when that is the decision entrusted to them. A claim about those participants' preferences requires evidence relevant to them. To establish that they moved together, examine the actions and their timing in the same session. Individual reports can still answer a question about the reported experience of those who responded.

#### RHY.14:5.4 - Equal endings leave internal coordination open

Two ensemble versions begin and end together. In A, a marked middle entry is also coordinated; in B, one player's entry comes after the others have passed the receiving cue. The recording preserves that middle passage.

The endpoints tie. The middle entry distinguishes the versions and A meets the coordination requirement at that cue. If B is to be repaired, use RHY.9 or RHY.10 to examine the cue or adjustment. Other internal relations can be assessed when they matter.

For a booking requiring only that final release, an adequate record of the endpoints can settle the timing criterion for both versions. If the next job requires the bassist to follow an unannounced change by the drummer, use evidence that distinguishes the bassist responding to the drummer, the drummer adjusting to the bassist and both following the same count. When a signal changes, trace the information and the following action in the same take. An adequate earlier take can qualify that contribution without a separate solo exercise.

### RHY.14:6 - Bias-Annotation

A timestamp, questionnaire score and participant’s observation each support claims about the task that produced them. Before treating a number as a measure of rhythmic quality, examine what matching, filtering or averaging discarded. Preserve differences between participants when they change the conclusion or its use.

### RHY.14:7 - Conformance Checklist

- The observation addresses the stated rhythmic question. Where it leaves important alternatives unresolved, the account identifies them.
- An event comparison reports unmatched expectations, unmatched observations and ambiguous correspondences that could change its interpretation.
- Continuous-course claims have observations or explicit assumptions adequate to their interval.
- Claims about an arrival, a participant's experience and who adjusted to whom have grounds for the particular result attributed. A joint timing criterion can be settled with individual adjustments still unresolved.
- The account describes comparison conditions and any recording or delivery effect that limits the result.
- The result answers the question within the conditions examined or states the material limit. A change in conditions calls for reassessment where it affects reliance on the result.

### RHY.14:8 - Common Anti-Patterns and How to Avoid Them

| Failure | Useful correction |
| --- | --- |
| Ranking timing after discarding unmatched events | Report timing for the matched events and describe the expected and observed events left unmatched under the rule. |
| Inferring uninterrupted movement from its beginning and end | Use evidence of the intervening course or a justified bound or model. If it is insufficient, identify the missing information. |
| Calling the fastest detector timestamp the perceived beat | Use the receiving landmark and task selected through RHY.4. |
| Treating pleasure, desire and movement as one response | Use reports of pleasure or desire for those experiences and evidence of movement for the action at issue. |
| Treating endpoint agreement as whole-passage synchrony | Use evidence of the internal relations covered by the synchrony claim. |

### RHY.14:9 - Consequences

A local observation can establish a rhythmic difference, explain a performance or inform a choice. Preserve its conditions of use. To extend the conclusion to another passage or population, or attribute an effect to a cause, establish the grounds for that extension.

### RHY.14:10 - Architectural Rationale

A calculation can establish the structure of a passage. Observing the performance can establish which events or movements took place. A participant’s account can establish what they experienced. To compare these results for the same passage, match the relevant events, examine the intervals at issue or elicit the particular response the question concerns.

Use RHY.4 to establish a timing relation or the correction required, and RHY.7 to compare rhythmic structures. Use the present method to establish a performance or response observation they need. MDPE.12 guides a wider comparison of music-or-dance evidence. General measurement and evidence rules apply to the claims made.

### RHY.14:11 - SoTA-Echoing

| Source or supplied contribution | Adopted operation | Limit and serious alternative |
| --- | --- | --- |
| London et al., [comparison of perceptual-center methods](https://doi.org/10.3758/s13414-019-01747-y), as used in RHY.4 | Tapping and aligning a click can yield different information about perceived timing. In §4.1 keep the task with the estimate and choose the one appropriate to the desired response. | A physical event timestamp is sufficient for a physical-event question; perceived placement may require another task. |
| [Body maps of the sensation of musical groove (2025)](https://pmc.ncbi.nlm.nih.gov/articles/PMC12503160/) | The online study asked about desire to move, pleasure and the locations of felt sensations. Keep questions separate when their answers serve different uses. | The reported body locations concern sensations. Evidence of movement is needed to establish which parts moved. The selected tracks limit conclusions about genre preference. |
| Lau et al.'s [robot ensemble integration](https://doi.org/10.7717/peerj-cs.2632), used in RHY.9 | Preserve the distinction between endpoint and within-passage coordination. | Reuse a sufficient endpoint result for an endpoint question; inspect internal relations only when the task needs them. |
| MDPE.12, with RHY.4 and RHY.7 | Use task-specific rhythmic observations in a wider comparison of performance and response when needed. | A timing or structural measure can answer its own question. A claim about a receiving participant’s response needs evidence of that response. |

If the organiser may choose by pleasure or desire to move, preserve both preferences. One overall rating can conceal a difference in ranking, even for the same listener (§5.3). If the distinction matters, use separate reports or ask for the missing response. The body-map study describes separate tasks. Use §4.4 to choose what to ask and §4.5 to interpret the answers. If the additional time affects the choice of task, use available estimates of the burden or establish what it would take (§4.5).

A single overall judgement suffices when it is the choice criterion. If only pleasure or only desire to move matters, use an account of that response or ask if needed. For a question about coordinated movement, use appropriate movement observations and account for the preparation and performance a new observation would require. Reconsider the response task if the aim, participants or relevant distinctions change.

For §4.2 we adapt the [measurement comparison in C.16.RM §4.3](https://fpf.tools/C.16.RM:4.3). Compare all reports two performances can produce when selecting the observation. For a given recording compare all performances it still permits. The two error limits in §4.2 follow from the stated timing assumptions. The change from a possible common timing to a detectable difference in §5.1 depends on what the recording preserves. Choose the detector, response scale and criterion for rhythmic quality to suit the observation needed. If the material, observation task, population or detector behaviour changes, check whether the procedure and its source still support the comparison being made.

### RHY.14:12 - Relations

Use RHY.2 and RHY.5–RHY.6 for the rhythmic structure and representation, RHY.4 for event and received timing, and RHY.7 for structural comparison. Arrangement and coordination findings can inform RHY.9–RHY.11. Use observations in RHY.12 for human practice or in RHY.13 for its specified capability question. MDPE.12 combines wider performance and cultural results. For general measurement, comparison, evidence and grounding, see C.16, A.19.CPM, A.10 and C.2.1. Use C.11.DUA when deciding whether to pursue further checking.

### RHY.14:End

# Edition and reuse

This publication contains fourteen methods, RHY.1–RHY.14, their applications and the conditions for using their sources. Cite Anatoly Levenchuk, the framework title, the edition date and the relevant PatternID or Architectural Reference address. To identify the passage you used, give a permanent link to the file at the commit you used or to an accessible archived copy. For rhythmic comparison, see [the earlier RHY.7](https://github.com/ailev/FPF/blob/1e57ccda08ebbb9d49b7b2190bc2740b72075a13/DPFs/EMBODIED-RHYTHMICS-PRINCIPLES-FRAMEWORK.md#rhy7---characterize-and-compare-rhythmic-structures-for-a-named-decision) and [the current RHY.7](#rhy7---characterize-and-compare-rhythmic-structures-for-a-stated-question). To identify the property to compare, see [the earlier RHY.7:4.1](https://github.com/ailev/FPF/blob/1e57ccda08ebbb9d49b7b2190bc2740b72075a13/DPFs/EMBODIED-RHYTHMICS-PRINCIPLES-FRAMEWORK.md#rhy741---name-the-difference-the-receiving-choice-needs) and [the current RHY.7:4.1](#rhy741---identify-the-rhythmic-difference-the-question-requires). For evidence about an attempted passage, see [the earlier RHY.13:4.4](https://github.com/ailev/FPF/blob/1e57ccda08ebbb9d49b7b2190bc2740b72075a13/DPFs/EMBODIED-RHYTHMICS-PRINCIPLES-FRAMEWORK.md#rhy1344---observe-the-contribution-and-interpret-the-failed-relation) and [the current RHY.13:4.4](#rhy1344---observe-the-contribution-and-interpret-the-result).

The preceding edition of this publication was dated 21 November 2026.

Use the [DPF catalogue](https://github.com/ailev/FPF/tree/main/DPFs) to locate this publication and related frameworks. A local copy can supply its instructions when links are unavailable. For a claim that depends on a source or stronger evidence, use the grounds specified in the relevant pattern.

Original framework text is available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Attribute Anatoly Levenchuk, retain the license reference and identify your changes. Independently created DPFs and LPFs may choose their own licenses; reuse of protected expression follows its applicable terms.

## RHY.Edition:End
