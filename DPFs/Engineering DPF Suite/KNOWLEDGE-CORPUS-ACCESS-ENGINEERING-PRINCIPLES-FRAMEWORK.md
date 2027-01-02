# Knowledge-Corpus Access Engineering Principles Framework

**DocID:** `KCAE` within **FPF Library**.

Methods for designing, using and changing access to documentary knowledge.

# Table of Contents

**Reader entry and explanation**

| Publication unit | What it helps you do |
| --- | --- |
| [Knowledge-Corpus Access Engineering Readme](#knowledge-corpus-access-engineering-readme) | Enter through a present access problem. |
| [Knowledge-Corpus Access Engineering Principles Framework Architectural Reference](#knowledge-corpus-access-engineering-principles-framework-architectural-reference) | Understand the field, the relations among its methods and one complete construction. |
| [KCAE.Reference:1](#kcaereference1---the-working-problem-and-the-governed-object) | The working problem and the governed object |
| [KCAE.Reference:2](#kcaereference2---why-changing-questions-defeat-fixed-representations) | Why changing questions defeat fixed representations |
| [KCAE.Reference:3](#kcaereference3---the-objects-an-engineer-must-keep-distinct) | The objects an engineer must keep distinct |
| [KCAE.Reference:4](#kcaereference4---how-the-methods-work-together) | How the methods work together |
| [KCAE.Reference:5](#kcaereference5---alternatives-and-the-cost-of-the-whole-arrangement) | Alternatives and the cost of the whole arrangement |
| [KCAE.Reference:6](#kcaereference6---scope-preparation-and-evidence) | Scope, preparation and evidence |
| [KCAE.Reference:7](#kcaereference7---relation-to-fpf-and-other-frameworks) | Relation to FPF and other frameworks |
| [KCAE.Reference:8](#kcaereference8---using-and-changing-this-account) | Using and changing this account |
| [KCAE.Reference:10](#kcaereference10---fpf-and-dpf-supplier-returns) | FPF and DPF supplier returns |
| [KCAE.Reference:11](#kcaereference11---working-vocabulary-and-result-boundaries) | Working vocabulary and result boundaries |
| [KCAE.Reference:12](#kcaereference12---conditions-that-change-the-framework-and-its-uses) | Conditions that change the framework and its uses |

**Patterns**

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| --- | --- | --- | --- | --- |
| 1 | [KCAE.USE - Choose an Access Arrangement for the Work](#kcaeuse---choose-an-access-arrangement-for-the-work) | Stable | workload, authority, source boundary, build or reuse; “What must this access system make possible?” | Uses F.1 and C.11.DUA; supplies the uses and conditions for design choices. |
| 2 | [KCAE.SOURCE - Prepare Addressable Sources without Losing Their Context](#kcaesource---prepare-addressable-sources-without-losing-their-context) | Stable | extraction, OCR, table, section, edition, translation. What does this searchable text leave out? How do I reopen the same passage (§4.4)? | Receives the source and use boundary from KCAE.USE; uses A.6.3.RT and NOT.5 where their transformation questions apply. |
| 3 | [KCAE.INDEX - Build Complementary Ways to Find Unknown Material](#kcaeindex---build-complementary-ways-to-find-unknown-material) | Stable | hybrid retrieval, embeddings, BM25, graph, fusion, persistent search; “How do I find a useful passage when I cannot name it?” | Uses KCAE.SOURCE addresses; evaluated by KCAE.EVAL; maintained by KCAE.CHANGE. |
| 4 | [KCAE.SEARCH - Continue a Search as the Question Develops](#kcaesearch---continue-a-search-as-the-question-develops) | Stable | query planning, blind spot, direct scan. What should the next search obtain? When should we change how we look (§4.4)? When can we stop (§4.5)? What if the question concerns a whole collection (§4.6)? | Uses the available routes, including KCAE.INDEX; returns candidates to KCAE.ASSESS and questions about the collection to KCAE.SURVEY. |
| 5 | [KCAE.SURVEY - Report What a Collection of Documents Says](#kcaesurvey---report-what-a-collection-of-documents-says) | Stable | corpus synthesis, coverage, themes, minority views. What counts once? Can we combine overlapping summaries (§4.3)? What could change the finding (§4.4)? | Uses KCAE.SEARCH for missing material and KCAE.ASSESS for disputed readings. KCAE.DELIVER helps the next reader examine the grounds. |
| 6 | [KCAE.ASSESS - Determine What a Candidate Can Support](#kcaeassess---determine-what-a-candidate-can-support) | Stable | criterion, unknown, contradiction, reranking, typed decision; “Is this useful evidence or merely similar text?” | Receives source context; supplies KCAE.COMPOSE and KCAE.DELIVER. |
| 7 | [KCAE.COMPOSE - Connect Contributions to a Feasible Whole Result](#kcaecompose---connect-contributions-to-a-feasible-whole-result) | Stable | What else is needed, and can these contributions work together? What must we find to cite one record or list them all (§4.2)? | Uses C.39, KCAE.ASSESS and relevant subject methods. Use KCAE.SEARCH for missing source material and ask the responsible participant for a case fact or permission the work still needs. |
| 8 | [KCAE.DELIVER - Put Sufficient Source Material within the Reader's Reach](#kcaedeliver---put-sufficient-source-material-within-the-readers-reach) | Stable | context budget, packet, full reading, pagination, history; “What must the recipient receive?” | Uses C.2.8; receives KCAE.SOURCE, KCAE.ASSESS and, where needed, KCAE.COMPOSE results. |
| 9 | [KCAE.CHANGE - Keep Source Reading and Derived Views Coherent through Change](#kcaechange---keep-source-reading-and-derived-views-coherent-through-change) | Stable | incremental index, snapshot, deletion, generation, recovery. What remains usable after this update? Can we still rely on an answer after access ends (§4.5)? | Preserves KCAE.SOURCE and KCAE.INDEX contracts; reopens dependent judgements. |
| 10 | [KCAE.ENCOUNTER - Arrange a Useful Encounter with Knowledge during Work](#kcaeencounter---arrange-a-useful-encounter-with-knowledge-during-work) | Stable | event, observer, quiet mode, notification, permission; “Why would the user begin this inquiry now?” | Applies A.15.11 and B.5.PI through an available event source in the work or runtime; uses KCAE.SEARCH and KCAE.ASSESS. |
| 11 | [KCAE.MEMORY - Reuse Connections while Keeping Open Questions Revisable](#kcaememory---reuse-connections-while-keeping-open-questions-revisable) | Stable | unresolved cue, episode, conditional memory, recognition question; “What should survive without fixing the next interpretation?” | Uses KCAE.ASSESS, KCAE.COMPOSE and KCAE.CHANGE; can supply KCAE.ENCOUNTER. |
| 12 | [KCAE.EVAL - Compare Access Arrangements by Useful Results and Full Cost](#kcaeeval---compare-access-arrangements-by-useful-results-and-full-cost) | Stable | held-out episode, ablation, no useful answer, update trial. Where did we lose the exception in the source (§4.4)? Which change earns adoption? | Consumes the use from KCAE.USE and the complete arrangement; uses C.11.DUA. |

**Applications and source return**

| Publication unit | What it helps you do |
| --- | --- |
| [KCAE.Application](#applications) | Work through a large bilingual support corpus, a historical inquiry and a method library. |
| [KCAE.Profiles](#engineering-profiles) | Select replaceable retrieval, assessor and execution technologies. |
| [Source contributions and comparison boundaries](#kcaereference9---source-contributions-and-comparison-boundaries) | Recover external contributions, evidence limits, vocabulary and refresh conditions. |

# Knowledge-Corpus Access Engineering Readme

## Practical entries

Start with the question or trace what someone had to do and why. Even after a successful delivery with no request for help, compare what arrived with what the recipient used, within your permissions. Trace any extra work to the need it met ([KCAE.ENCOUNTER §4.1](#kcaeencounter41---choose-an-occasion-and-obtain-observation-authority)). In KCAE.Reference §4 the analyst removes duplicates despite timely reports, giving reason to check for a second submission.

Use a sufficient source directly or look for one through the index, a pattern or search across the publication. If you use an assisting agent, ask for the contribution still missing. It may locate a source, obtain an authorized finding or explain a passage in ordinary language. Keep any search or judgement you undertook to perform yourself and seek the access or assistance you need.

Follow the request through any intermediary to the intended recipients. Use the request and their terms of work to distinguish delivery of a fact, a decision using it and a first-hand check by someone named. Trace a disputed responsibility to the agreement or assignment. Seek a ruling from whoever can settle any remaining dispute. A source location may finish a lookup. To choose how a service will handle further requests, identify which differences in the source, reader, permissions or time available would change the service's response. Follow the result back to each use the service is meant to support. Establishing what a particular reader actually received requires evidence of that delivery.

### changed-reading - A search opens the wrong edition

- **Situation:** A result names a useful clause, but the opened text is newer, missing or at another location.
- **Question:** Can this result still support the work?
- **First useful result or blocker:** The requested occurrence in the right edition, or a description of the edition or passage still unavailable or unresolved.
- **Start with:** KCAE.CHANGE §4.3 for an edition mismatch. Use [KCAE.SOURCE §4.4](#kcaesource44---implement-and-test-the-source-return) to resolve an ambiguous address within the edition.
- **Stop or return:** Once you can open the intended passage in the requested edition, a lookup can end there. To decide whether it still supports the work, also compare its meaning, authority and conditions with the use in question. Retain a still-supported conclusion or reopen the assessment where a premise changed.

### Practical-Use Cards

These examples follow a question through several methods.

#### unknown-contribution - Build access for questions that do not name their sources

- **Situation:** A large changing corpus contains useful knowledge, but readers describe work in another vocabulary and cannot identify the right passage.
- **Question:** How can the system obtain a useful contribution at a sustainable cost?
- **First useful result or blocker:** A testable access design with source returns, complementary finding routes, enough context to read the sources, and stated limits on finding, understanding and using their contributions.
- **Mantra:** Start from the work; preserve sources; widen finding; check the contribution; deliver enough; revisit what changed.
- **Start with:** KCAE.USE, KCAE.SOURCE and KCAE.INDEX; follow the connected construction in KCAE.Reference:4.
- **Stop or return:** Keep a sufficient existing arrangement. Reopen a route, judgement or delivery when its premise fails.

## Who this framework serves

This framework serves information and software engineers who construct or maintain access to technical publications, support libraries, research collections, organizational documentation or comparable documentary corpora. It also serves analysts who must explain an access failure or compare an arrangement supplied by others. Readers are expected to understand ordinary software interfaces, identifiers, data structures, testing and basic descriptive statistics. Use the applicable authority rules and any adequate professional interpretation in the access design. If a consequential interpretation or decision is missing, obtain it from the qualified specialist or authority holder, or identify the use that remains conditional.

You can use a direct pattern without learning the whole framework. Someone who already has a sufficient source can read and apply it immediately. Engineering the access arrangement becomes useful when repeated or difficult use requires better finding, interpretation support, delivery, maintenance or encounter. The aim is to make those operations constructible and revisable, including when an adequate result is a missing fact or an unavailable source.

# Knowledge-Corpus Access Engineering Principles Framework Architectural Reference

## KCAE.Reference:1 - The working problem and the governed object

A support engineer asks how to stop a recurring export failure. The manual calls it a reconciliation failure; a release note supplies an exception; the configuration record decides whether the exception applies. The service returns a plausible retry paragraph while missing that exception. The paragraph is real, its words are relevant, and the proposed action can still be wrong. A week later the paragraph moves and the exception changes. A faster search alone cannot preserve a useful answer through these changes.

Knowledge access sits within the broader work of obtaining and using justified contributions. This framework governs the engineered access arrangement: sources and their editions, readable and searchable representations, finding and assessment operations, delivery to particular readers, and the maintenance and observation that keep those operations available. It explains how an engineer constructs and changes that arrangement. Readers assess what the evidence establishes and obtain the receiving profession’s judgement where the work requires it. A finding route can miss a distinction a later question needs.

The practical gain is a way to diagnose which operation is missing and construct the connection that supplies it. A reader can build a source reader, a persistent additional search route, a bounded assessment service or an event-to-inquiry arrangement; connect them into a larger use; compare credible alternatives; and revise only the results affected by change. Software implementation still requires the ordinary engineering capability stated in the Readme. The receiving use determines which domain approvals, evidence and deployment work are needed.

## KCAE.Reference:2 - Why changing questions defeat fixed representations

An index is a purpose-selected view of source material. Its terms, vectors, extracted entities and summaries retain distinctions that help some operations and remove others. If two different passages obtain the same derived representation, a future question can depend on the difference between them. Searching only that representation cannot recover the difference. This argument concerns a lossy mapping and an unrestricted future question; a lossless representation preserves the distinctions, and a lossy view still determines a particular answer when every source situation giving that view requires the same answer. To use it, show how to obtain that answer from the view with the means available in time. For a complete finite list of possibilities, keep those consistent with the view, check that some remain and derive the answer from any one once you have shown agreement. If the reader must choose one safe action, a common admissible action across all those situations can be enough even when their full sets of actions differ. To give the complete set, recover the differences that change it. If there is no common action yet, can the reader distinguish the situations in time or [obtain something that enables a common action](https://fpf.tools/KCAE.CHANGE:4.5)? If neither is possible, report the gap.

Keeping the original opens a second route when the decisive distinction can travel from it to the decision outside the view that lost it. Follow that route through the participants who can supply each part within the available time and cost. A catalogue service may find the shelfmark of a closed register. Its custodian may be able to open the volume at that shelfmark, identify the edition containing a clause and disclose that finding to a planner. If the planner is entitled to rely on the report, the three can settle the edition question together. If the commission requires a named reviewer to compare the original wording personally, arrange permitted access for that reviewer. A link behind the failed category filter leaves the material undiscoverable by that route. Even inspection of every source byte can miss the relevant relation.

Questions also change through inquiry. A request for more training may become a question about an unavailable approval, then a question about a shared resource. Preserve the original episode and distinguish a new question from a synonym added for retrieval. Search translations and hypothetical answers help discover candidates; they do not become case facts. This field therefore combines prepared views with query-time interpretation and routes back to sources. The workload and available readers determine how much to prepare in advance and how much to interpret when a question arrives.

This distinction has a long information-retrieval lineage. Bates's 1989 account treats searching as an evolving inquiry that collects contributions through several techniques. It is a historical source for preserving the developing question. KCAE.SEARCH gives the present engineering construction; KCAE.Profiles compares current implementation choices.

## KCAE.Reference:3 - The objects an engineer must keep distinct

To investigate a doubtful result, try to reach its supporting passage from what the reader received. If you cannot identify the passage, trace the disputed claim or instruction to the event or rule that would settle it (KCAE.USE §4.1). Use what you know of that event or rule to seek the evidence (KCAE.SEARCH). Compare the text, edition and the conditions under which the passage applies at each step you can retrace. Finding support now may still leave open which source was used then. A **source item** is a document, recording, data release or other authored or observed material. An **edition** identifies the version of its content. A **corpus snapshot** fixes membership and the selected editions. A **reading unit** is the context needed to understand a contribution; it can span an enclosing section, definition, table note and another document. A **retrieval unit** is the unit indexed or ranked for discovery. A small retrieval unit may point to a much larger reading unit.

A **derived view** includes a text extraction, inverted index, embedding collection, graph, summary, card or transformed package. Each has a source basis and an obtaining procedure. A **route** is an available operation for reaching material, such as exact reading, ranked search, link traversal or direct block inspection. Several routes can share a blind spot, especially when all were built from the same summary. To show that one route can add material, trace an eligible passage through both selection rules under the same access conditions. Can one expose it where the other excludes it? To estimate the gain in use, compare evidence from the intended workload (KCAE.EVAL).

A **candidate contribution** is something a source might supply to the current work: a fact, distinction, explanation, procedure, criterion, example or input for another operation. An **assessment** says what the inspected material supports under stated conditions. A **recommendation** adds that pursuing the contribution is worthwhile now. An **application result** is the explanation, calculation, decision or changed work obtained using it. Returning a document identifier performs none of the later operations by itself.

Keep four clocks where the use needs them: the source's edition/publication time, the period in which its rule is effective, the time at which the system observed it, and the time of the receiving action. A newly uploaded file can describe an old rule. A preserved historical rule can be correct evidence for an incident and incorrect instruction for today's operation. The applicable authority rule determines which publication governs each class of decisions. Use an effective rule or obtain the necessary ruling from whoever has authority to make it. File recency and retrieval rank alone cannot establish which edition governs.

The access arrangement includes the software in operation and the work done to provide access. A stored assessment is a description, not an executed repair. A skill contains instructions, not a continuously operating observer. A package version identifies distributed content, not proof that every client loaded it. These distinctions change architecture choices, so they remain visible in interfaces and examples rather than being confined to terminology.

## KCAE.Reference:4 - How the methods work together

Design begins with a receiving use and its constraints. KCAE.USE produces the workload, source roles, allowed data flow and quality/cost questions that select an arrangement. KCAE.SOURCE produces readable, addressable material with an explicit extraction boundary. KCAE.INDEX uses that material to create reusable finding routes. KCAE.CHANGE preserves the relation between those routes and sources as content changes. These are construction and maintenance operations; they need not run anew for each question.

During an ordinary inquiry, KCAE.SEARCH chooses available routes and follows what remains unknown. It returns source-addressed candidates and a coverage limit. KCAE.ASSESS opens the necessary context and relates the candidate to the receiving result. If several contributions are needed, KCAE.COMPOSE establishes the missing intermediate results, conversions and joint conditions. That can send a new query back to search, or expose a missing capability that no further corpus query can supply. KCAE.DELIVER places the needed instructions and grounds within the recipient's reach. If an available, authorized result already answers the request, deliver it with what the recipient needs to use it. If it supplies one premise, start with the question that remains.

What if the question is about the documents themselves? [KCAE.SURVEY](#kcaesurvey---report-what-a-collection-of-documents-says) works back from the finding to what the readers of each portion must establish and preserve. The same submissions could tell us which objections people raised or help us design a remedy. A count of objections can settle a question about their frequency. To design a remedy, trace each objection to what the speaker wants changed or preserved and why. Try the proposed change against each concern, even when several speakers ask for the same thing. If we need both results, use the differences uncovered in the survey to choose what to investigate next.

The apparent sequence hides important feedback. Delivery limits can change which otherwise suitable method is affordable. Assessment can reveal that the request presupposes a false diagnosis. A source change can invalidate an assessment while leaving an embedding technically reusable. A capability change in the executor can change the delivery design without changing the subject method. Each return follows the failed dependency; the arrangement need not start over.

KCAE.ENCOUNTER adds a separate entry when an authorized work event creates a useful occasion for inquiry. KCAE.MEMORY preserves open questions and conditional connections so that an altered source or a later episode can reopen them. Neither is necessary for a one-time explicit query. KCAE.EVAL assesses what recipients can obtain under the proposed arrangement. Compare arrangements when the choice turns on their differences, or trace an observed shortfall to the work that needs repair.

Consider the fictional **CedarBench** service, a large documentation corpus for data-export software. A customer says, “Nightly reports finish on time, but our senior analyst removes duplicates every morning. Can we buy faster workers?” The access design supports English and Spanish queries, current operational advice and separate historical explanation. It may read public manuals and an authorized local configuration record; private row data cannot leave the organization.

Two questions follow from the customer’s words. The current offer and its eligibility terms can establish whether the customer can buy faster workers. To advise whether to buy them, establish what the customer expects them to change. Suppose the customer would upgrade only to eliminate the routine duplicate corrections. Find where the duplicates first appear. Check whether they are present before submission or arise at the destination (KCAE.SEARCH §5.1). If the same records are submitted again, find out when and why. Compare the cause with the part of the process the paid tier changes. Timely completion of the nightly report can coexist with a retry during preparation or with another submission after acceptance. Those mechanisms give different reasons to buy.

In the worked case the tier shortens preparation. Receipt handling and post-acceptance submission rules stay the same (KCAE.Application §1.2). A local rule submits an already acknowledged batch again under a new batch identity, independently of preparation time. The authorized trace connects that second submission to duplicate rows the analyst corrected. The tier is available. Buying it leaves this source of corrections in place. That result answers the customer’s buying criterion under the stated rule. If the second submission instead depends on a timeout, recover when its clock starts and whether faster preparation could avoid it before advising on the purchase.

The operator has a separate question about an identified batch. To decide what may safely be sent again, use the applicable manual and destination configuration, including named receipts if revision 7 requires them. If you know the set of intended export IDs, you can sometimes identify the missing ones from a complete count of the distinct intended export IDs accepted for that batch by the relevant time. Zero accepted means all intended exports are missing. A count equal to the size of the intended set means none are missing. An intermediate count by itself leaves their identities open.

Scheduling pending exports is a further commission. Each of three jobs reserves 2 GB in a shared 5 GB cache. Any two fit at once. A schedule for all three also depends on when they may start, when each releases its reservation and when the last must finish. [Can we fit all three exports into the available time?](#kcaeapplication15---constructing-and-delivering-the-whole) The operator can act on these answers. They bear on the purchase recommendation only if the customer’s buying criterion depends on them.

Revision 8 then changes the resend condition. The source reader can obtain it, but the vector build has failed. A coherent revised exact/lexical route can still serve the new edition, while the old vector view remains limited to an identified unchanged subset or an explicitly historical query. A pending recommendation affected by the change is reassessed before reuse. KCAE.Application:1 provides the concrete source slices, construction and variation behind this account.

## KCAE.Reference:5 - Alternatives and the cost of the whole arrangement

A small stable dossier can be read directly. A large known-name corpus may need an exact reader and lexical index. A heterogeneous corpus with many unknown-source questions can justify persistent semantic retrieval at the outset. A structural question can benefit from explicit references or a qualified graph. A rapidly changing collection with few requests may favour direct or deferred interpretation because repeated preprocessing cannot be amortized. Choose among these arrangements for the workload at hand.

Costs include preparation, extraction repair, storage, rebuilding, request latency, total model input, residual main context, human interpretation, interruption and the work of applying advice. Compare them over a declared time horizon. An analyst can finish with a source-grounded answer. Designing a service requires the engineer to choose which source distinctions the users need and how each user can reach them. Teaching that choice also takes time for the engineer to try it and receive feedback. Include that work when the order calls for learning.

Persistent retrieval is valuable when the same expensive source inspection can serve many later questions. Deferred interpretation is valuable when questions are rare, change rapidly or need distinctions that prepared views did not anticipate. Hybrid arrangements make both available. They incur more maintenance and require truthful routing when only some views are ready. KCAE.INDEX and KCAE.EVAL explain how to make that choice testable.

The design preserves source return because compression is useful and incomplete. It separates candidate ordering from adequacy because the best result in a weak pool can still be unusable. It separates event observation from user interruption because many inexpensive internal inquiries should end quietly. It preserves query-time connections because usefulness depends on the work, while retaining stable structural links for navigation.

## KCAE.Reference:6 - Scope, preparation and evidence

The recurring domain questions covered here are use selection; source preparation; persistent and adaptive finding; reporting what a collection says; candidate assessment; multi-contribution construction; delivery; source/view maintenance; authorized encounter; revisable memory; and comparative evaluation. Retrieval algorithms, database engines, OCR systems, LLMs and event platforms are replaceable means. KCAE.Profiles explains how their capabilities fill the methods without making any provider mandatory.

When a source rule or the intended use changes, identify which decision rests on it and whose decision it is. In KCAE.Reference §4 a change of destination protocol can change the operator’s resend decision. Revisit the customer’s purchase decision if the change affects the work the customer hopes to avoid. Evidence of successful deployment must come from use. Cited research supports particular mechanisms or bounded observations at its stated scope. No benchmark on code, synthetic questions or another corpus establishes the benefit of this framework in the reader's installation. KCAE.EVAL gives the way to obtain that evidence.

Recognition comes first in every pattern: a working situation, useful result and ordinary boundary. The later conformance questions support stronger reliance and inspection. Use those questions when the result needs that scrutiny. Where a result depends on a domain authority, available source, permission, tool capability or trained reader, the public explanation exposes that dependence at the action that needs it.

This framework does not teach every underlying software algorithm, each profession's source interpretation, human skill acquisition or every security control for a production service. It does teach how to obtain and connect those contributions where the access result requires them. A missing profession-specific judgement remains a named input, not a reassuring score. A missing source remains an access result, not evidence that the corpus contains no answer.

## KCAE.Reference:7 - Relation to FPF and other frameworks

The domain methods use FPF distinctions about selecting sources, preserving meaning through representations, reader-relative recoverability, practical burden, inquiry and noticing useful methods. C.39 supplies the general construction and repair of connected contributions. These general contributions retain their Core owners. This framework adds the engineering construction that makes them work across sources, indexes, assessors, readers and changing software conditions. Core use does not depend on this DPF.

Core's Method-development patterns supply additional operations when the material being recovered is a method repertoire; Notational Engineering supplies translation and loss analysis where a notation changes; Computational Thinking supplies representation and operation reasoning. KCAE.Reference:10 identifies the cited contributions and where they are used. A source citation or informative example is distinguished there from a required supplier result.

For FPF Library, retrieval returns material to the existing pattern-use and application methods. It also reaches Prefaces, References, examples and explanations that do not have a PatternID. The Library is one application, developed in KCAE.Application:3. Its installed commands, refresh jobs, release routes, service incidents and operating backlog belong to the local practice that runs that installation. They are not general KCAE methods.

## KCAE.Reference:8 - Using and changing this account

The Readme and index select entry; this Architectural Reference explains the whole; the patterns supply repeatable operations; the applications expose connected use; the profiles and references preserve source returns and replaceable engineering choices. The overview omits implementation detail and per-use evidence. Return to the named pattern when constructing an operation, to the application when a connection is unfamiliar, and to the source when a claimed mechanism or limit changes the design.

Trace the changed condition to the operations, findings and advice that relied on it (KCAE.CHANGE §4.1). Revise only the explanations that no longer support the work they promise or whose promise has changed. A new source format reopens extraction and addressing. A model change reopens its question/threshold qualification. A new privacy constraint can eliminate a remote route. An altered work event can invalidate an observer. A demonstrated new kind of useful question can justify another representation or a revised recognition cue. Keep results whose grounds still apply. For an affected use, follow the revised derivation or route to the result it must supply (§12). KCAE.Reference:12 explains when to revise the framework and its uses.

## KCAE.Reference:9 - Source contributions and comparison boundaries

The primary research and implementation documentation below supply mechanisms and observations under the conditions stated in the table. KCAE.Profiles links the source contributions used by each engineering profile. Primary web material was inspected on 3 October 2026. Before relying on a later implementation, check whether the mechanism used by the design still holds.

| Source line | Receiving contribution | Deliberate boundary and return |
| --- | --- | --- |
| [Bates, 1989, the berrypicking account](https://pages.gseis.ucla.edu/faculty/bates/berrypicking.html), especially the evolving-search model | Questions evolve and useful information is gathered by several techniques; informs KCAE.SEARCH and KCAE.MEMORY. | Comparing current retrieval engines requires evidence for the intended searches. Return when the interface makes the original episode or changing question unrecoverable. |
| [Introduction to Information Retrieval, ranked evaluation](https://nlp.stanford.edu/IR-book/html/htmledition/evaluation-of-ranked-retrieval-results-1.html) | A mathematical basis for ranked retrieval measures and their dependence on query/relevance judgements. | Historical algorithmic reference; component relevance is not whole-work benefit. KCAE.EVAL adds that receiving comparison. |
| BM25, RRF, HNSW, ColBERT and HyDE, linked in KCAE.Profiles:1 | Implementable lexical, fusion, approximate-vector, late-interaction and generated-query mechanisms. | Distinct operations with historical evidence. Select current realizations by use; source figures and parameter choices are not universal defaults. |
| Contextual Retrieval, GraphRAG, RAPTOR and LazyGraphRAG, linked in KCAE.Profiles:1 | Different retained context, levels of abstraction and preparation/query cost arrangements. | Alternative ways to divide preparation and query-time work. Preserve originals and inspect update and rare-distinction losses. |
| [KCAE.SURVEY §11](#kcaesurvey11---sota-echoing), including the Framework Method and AGGBench | Comparing positions by case and checking coverage when aggregating evidence from text. | A theme and an exact count need different grounds. Check for changes to the coverage, units and source readings on which the answer rests. |
| TypeSafe documentation and cookbooks, linked in KCAE.Profiles:2 | Bounded typed screening, progressive candidate inspection and error-driven question development. | Provider mechanisms and demonstrations. Do not inherit synthetic accuracy, English performance, thresholds or explanatory-method exclusions. |
| Typed-decision audits, linked in KCAE.Profiles:2.3 | Comparative-design and logical-coherence failure questions. | Evidence from early, bounded comparisons. Reopen with changed models and better matched comparisons. |
| [AgentRetrievalBench](https://arxiv.org/html/2607.24882v1), especially natural no-gold analysis and limitations | A concrete test of how retrieval rejection behaves on naturally unsupported requests versus artificial wrong-corpus controls. | Code-retrieval evidence, not downstream task success or a support-corpus rate. Include natural no-use cases in KCAE.EVAL. |
| Provider, VibeVM and storage documentation in KCAE.Profiles:3; CodeNib v2 | Available access forms, source identities, runtime loading and update guarantees at their stated scope. | Interface and bounded implementation evidence. It cannot establish that an installed reader used the source or that users benefited. Requalify the relevant contract after a version change. |

The best arrangement is unresolved until the receiving workload and comparison make the alternatives decidable. This publication adopts a source-returning, condition-aware construction because it supports those comparisons and local repairs. It rejects a universal requirement to begin with lexical-only retrieval, a universal preference for embedding/graph retrieval and a universal prohibition of dynamic loading. It also rejects treating retained bytes as sufficient access or a high retrieval score as justified use. The operating conditions and failure cases in the methods explain when each choice is warranted.

## KCAE.Reference:10 - FPF and DPF supplier returns

The compatible public supplier set for the uses below is [FPF Library edition d4f6b0ba1a4db119fecf8d5b9d2b526633f2e58a](https://github.com/ailev/FPF/tree/d4f6b0ba1a4db119fecf8d5b9d2b526633f2e58a). The table points to instructions and identifies what the receiving task needs. An existing result can satisfy that need. Where the work is still outstanding, a practitioner must obtain the observations, carry out the analysis or secure the authorization on which that result depends. Use a newer edition only after checking the contribution used here and its conditions; an unchanged identifier alone is insufficient.

| Supplier and section | Result needed for this use | Use and limit |
| --- | --- | --- |
| [FPF-Spec.md](https://github.com/ailev/FPF/blob/d4f6b0ba1a4db119fecf8d5b9d2b526633f2e58a/FPF-Spec.md), F.1:4.1–F.1:4.2 | An inspected question-relative source cut with roles, gaps and reopen conditions. | KCAE.USE and KCAE.SOURCE select source bases. F.1’s optional search policy can guide attention when selecting sources. |
| Same Core publication, A.6.3.RT:4.1 and C.2.8:4.1–C.2.8:4.3 | An account of what changed in the representation and which source distinctions a particular reader can recover. For instance, assign each note to the entries its scope allows. Could two assignments consistent with the table and the reader’s conventions change which exception applies to the shipment? | KCAE.SOURCE and KCAE.DELIVER preserve consequential conditions and diagnose loss. A vector view is not declared a meaning-preserving translation without its own basis. |
| Same Core publication, C.11.DUA:4.1–C.11.DUA:4.2.1 | A worthwhile, attainable continuation with full recipient burden. | KCAE.USE, KCAE.SEARCH, KCAE.ENCOUNTER and KCAE.EVAL compare inquiry and advice with serious alternatives. It supplies no domain permission. |
| Same Core publication, C.39:4.2–C.39:4.4 | Construction from a needed result through neighboring contributions, explained joins, forward application and repair of failed connections. | KCAE.COMPOSE specializes this general construction for bounded search over partial arrangements, source-dependent joins and changing conditions. A failed candidate calls for a constructive continuation, not just a lower score. |
| Same Core publication, B.5.PI:4.1–B.5.PI:4.6 and A.15.11:4.1–A.15.11:4.7 | Inquiry opened from actual work and a useful method cue with an attainable next operation. | KCAE.ENCOUNTER and KCAE.MEMORY construct the access and observation support. Storing a cue does not establish that its recipient encountered it. |
| Same Core publication, E.11.PUR:4.1–E.11.PUR:4.3 and E.11.PUA:4.1 | Applicability, recommendation, coordination and ordinary pattern use. | KCAE.Application:3 returns FPF use to these owners. General knowledge access does not require every contribution to be a pattern. |
| [Method Engineering](https://github.com/ailev/FPF/blob/d4f6b0ba1a4db119fecf8d5b9d2b526633f2e58a/Engineering%20DPF%20Suite/METHOD-ENGINEERING-PRINCIPLES-FRAMEWORK.md), ME.4:4, ME.5:4, ME.6:4 and ME.13:4 | Source-faithful method recovery, individual qualification, comparison of whole arrangements and bounded fit/transfer claims. | KCAE.ASSESS and KCAE.COMPOSE consume these results when the material is a method repertoire; KCAE.Application:3 shows that use. A proposed connection or worked illustration remains distinct from observed enactment and transfer. |
| [Notational Engineering](https://github.com/ailev/FPF/blob/d4f6b0ba1a4db119fecf8d5b9d2b526633f2e58a/Foundational%20Thinking%20DPF%20Suite/NOTATIONAL-ENGINEERING-DPF.md), NOT.5:4.1–NOT.5:4.5 | A translation tied to a receiving operation, with collapsed distinctions and a usable return. | Use for tables, notation changes and the method-library example when those distinctions matter. |
| [Computational Thinking](https://github.com/ailev/FPF/blob/d4f6b0ba1a4db119fecf8d5b9d2b526633f2e58a/Foundational%20Thinking%20DPF%20Suite/COMPUTATIONAL-THINKING-DPF.md), CMP.10:4.1–CMP.10:4.6 and CMP.4:4.1–CMP.4:4.6 | Representation choice from reads/updates/full cost, and computational search with justified exclusions. | These contributions support representation and update choices in KCAE.INDEX and KCAE.CHANGE, and finite combination search in KCAE.COMPOSE. A heuristic ordering is not a sound exclusion or an optimality proof. |
| [USING-FPF.md](https://github.com/ailev/FPF/blob/d4f6b0ba1a4db119fecf8d5b9d2b526633f2e58a/USING-FPF.md) | The ordinary practical entry to finding and reading Library contributions. | Follow the access instruction applicable to the distribution being used. |

These dependencies run from this DPF to its suppliers. Core remains usable independently. KCAE's software and service choices are its own engineering profiles; an organization supplies its own local installation, operating instructions and authority rules.

## KCAE.Reference:11 - Working vocabulary and result boundaries

| Expression | Distinction that changes use |
| --- | --- |
| Source edition / effective rule | Fixed content versus the rule governing a specified time and activity. |
| Retrieval unit / reading unit | Material convenient to rank versus context sufficient to understand or use a contribution. |
| Retained original / usable return | Retaining bytes preserves the source. A usable return can recover the needed distinction outside a failed selector and convey it to the participant entitled to use it. A first-hand check requires access for the designated reader. |
| Derived view / source assertion | A selected or generated representation versus what the original author claims. |
| Candidate / qualified contribution | Material worth inspecting versus an inspected contribution under stated conditions. |
| Rank / calibration / threshold / coherence | Ordering, probability reliability, an action rule and logical relations among answers; success at one does not establish the others. |
| Recommendation / application | Advice judged worth pursuing versus the result obtained by using the contribution. |
| Coherent generation / current authority | Internally matched sources and views versus permission to rely on their rule for today's action. |
| Event / projection / encounter | An occurrence, its selected representation and a recipient encountering a useful cue. |
| Early cue / diagnosis | A preserved unexplained distinction versus an account of what is wrong or what should change. |
| Conditional memory / standing truth | A reusable result with premises versus an unsupported assumption that its earlier conclusion always applies. |

## KCAE.Reference:12 - Conditions that change the framework and its uses

The framework's usefulness is conditional on the receiving use, adopted primary sources and available alternatives. An observed limitation, a changed use or source, or a materially better alternative can defeat a relied-on contribution. The affected method's promised result and source basis identify what has changed. Its operative explanation and application depend on the same useful connection; unaffected constructions remain available, and a material new scope or assumption changes what readers may rely on.

A new retrieval model primarily reopens representation compatibility and its workload comparison. A new corpus format reopens extraction and reading. A new language population reopens recognition and assessment. Changed provider deletion or transaction semantics reopen the update profile. A failed encounter can call for a different occasion rather than another retrieval algorithm. Recover the operations the intended reader already knows. If the explanation undertakes to supply a connection, derive it from the text, accessible sources and those operations. A link alone cannot supply a missing inference. A successful repair in one installation supports that use. To judge a revised method, examine the affected uses. For each affected result, start with what was available before the revision. Follow the steps that supply it. What must each step supply, and by when? Look for a case in the intended work where that contribution might fail or arrive too late. A permitted change of source, question or access may expose such a case. Show how to obtain the result after the change with the promised preparation. A failed route establishes a loss of access only if no allowed alternative still suffices. Also start from the revised instructions. Do they now license an unsupported finding, or decide for the reader something they were to discover? Either can go wrong even when the old route still works. For an open question about actual use, consult the available evidence before arranging further observation (KCAE.EVAL §§4.2–4.4).

A profile's stable domain method remains applicable unless the new evidence defeats that method. A failure in transdisciplinary source selection, representation or inquiry belongs with its existing Core owner; a failed installed command or local service belongs with that local practice. A new technology name alone is no reason to redraw the subject boundary.

## KCAE.Reference:End

# Patterns

## KCAE.USE - Choose an Access Arrangement for the Work

> **Type:** Method pattern
> **Status:** Stable

### KCAE.USE:1 - Problem frame

Use this when building, buying or changing the way readers get access to a documentary corpus. First frame the design question. For the expected workload, what must each recipient obtain, from which sources, under which constraints? Include alternatives when a choice matters. Use representative work and the rules that govern reliance on sources and movement of data. Where a required ruling is still open, identify the decision and the authority able to settle it, or state what remains unresolved. If one known source answers a one-time question, use it directly.

### KCAE.USE:2 - Problem

A request to “improve search” can lead to more matching passages and a lower model bill while the recipient spends longer reaching a worse decision. Starting from a familiar tool can make one site’s choice look like a prerequisite for every corpus.

### KCAE.USE:3 - Forces

Frequent similar requests can repay preparation. Rare, unfamiliar ones may favour inspection on demand. Searching other languages and formats can reveal additional sources and require more work to extract and interpret them. A search route can score well yet give a reader the wrong edition, deliver it too late or expose protected information. Check which edition each reader needs and by when, and what each party may disclose or retain. A binding restriction can rule out a route even when the reader prefers it.

### KCAE.USE:4 - Solution

#### KCAE.USE:4.1 - Recover the receiving operation

Who needs the result and what will they do with it? What resources can they use? Who authorizes the work? Use an agreed request or procedure where available. If the purpose remains unclear, ask how the answer would be used or observe where it is needed. To establish what happened, observe or reconstruct the episode.

Work back from what each recipient must do or establish. Try changing one still plausible condition of the work. What else would have to change with it? Include combinations that could change the result even when each change alone would leave it intact. If that would change the action, the answer or its grounds, trace the condition back to whoever sets it or can observe it. Look for the rule they issue, the record made at that event or the links needed to apply one to the other. Establish who can supply each part and what the recipient must be able to examine or find for themselves. Two recipients may take the same action. One may rely on a supplied verdict while the other must check the grounds for it.

For example, today’s retry advice depends on the governing edition and destination configuration. To explain a past retry, look for the edition the operator could consult then and evidence of what guided the choice. For a class of requests, vary the circumstances across the promised uses. One governing rule can settle several uses when its conditions hold throughout.

Where does the access service’s work end? It may return a governing clause and evidence for a comparison while a qualified engineer approves the equipment change. To entrust approval to the service, establish its capability and authority to make that decision. For each result, identify the people or services that supply it, how they work together and whose capability or authority they need.

#### KCAE.USE:4.2 - Establish the source and authority boundary

For each kind of source that can affect the answer, establish which items belong, who may consult them and what authority each carries. Use the applicable publication or policy to settle which edition governs and how to resolve conflicts. Upload time decides only if the rule says so. A dated record or configuration service can identify the version installed. If precedence or an exception needs a ruling, seek it from the authorized decision holder or keep the affected reading conditional. If a necessary fact remains unconfirmed, seek evidence from the source that can establish it. Record the facts and the rule governing each use. Suppose an organization says the published English administrator manual governs automation and the translation aids interpretation. Under that policy a release note overrides named clauses from its effective date. Look up the destination version in the configuration service to decide which provisions apply.

When nothing usable comes back, where did access stop? Look for another copy of an unavailable source. Where access is restricted, establish what permission can be obtained or what an authorized reader could supply. If extraction failed, inspect the original where permitted. A finding of absence needs an inspection that would have reached and recognised the passage anywhere in the stated scope (KCAE.SEARCH §4.4). A provider can reject an obsolete snapshot identifier yet leave no way to inspect the earlier edition. For historical use, establish how the reader can reach that edition or state the limit.

Trace each route. Who can see or keep the source, query, case records, prompts, logs, cached copies and replies? Before transfer, identify the rules and permissions that apply to each item and each recipient, including any restrictions imposed by those entitled to control its use. A remote service may be allowed to process a public manual while the incident report must stay local.

**What would the exchange reveal?** Who must remain unable to learn what? Include groups able to pool information where the promise covers them (KCAE.SURVEY §4.3). For each observer or group, start with the cases consistent with their prior knowledge. Group these by what that party could observe of requests, timing, replies and subsequent actions. Include silence where informative. If a previously unknown protected fact has the same value throughout one group, that outcome reveals it (KCAE.SURVEY §4.3). Even a record without names can identify an incident. Seek a ruling where permission is unclear.

**What could the recipient still establish?** If a permitted extract omits a decisive condition, can a local reader check it and disclose a finding the recipient may rely on (KCAE.DELIVER §4.5)? If access will end, allow for source changes and group cases afresh by what the recipient can tell at each later decision. Do any cases in one group require different answers? When the task permits any workable action, take each group in turn. Can the recipient choose one action that works in every case in that group? Work back to what they must obtain in time and may retain and use at each step. If one choice can limit another, test the instructions together ([KCAE.CHANGE §4.5](#kcaechange45---handle-deletion-and-permission-change-explicitly)). Report any unmet need.

#### KCAE.USE:4.3 - Turn anticipated use into a workload

Sample actual requests and failures where available. Follow a finding through the next attempt to see which sources the recipient needed as the question changed. For a new service, take each promised use back to the first facts its recipient will have and trace a route to the needed material. At each turn show how the enquirer could form the query or recognise the next lead from those facts, the results so far and the preparation assumed (KCAE.SEARCH §§4.1–4.2). Include work missing from the logs (§6). Cover the uses that call for different responses. Can readers name the source? If they cannot, do they know what terms to search for? Must the service combine documents, open past editions, handle changes or recognise when the corpus offers no advice?

Where they affect selection, record corpus size, growth, languages and formats, request rates, and recipient preparation. Compare plausible combinations of delay and cost. What could each recipient still do and what other work would the service displace? Check any binding deadlines and spending limits separately. Use §§4.1–4.2 to establish who needs to reopen which sources and when. Distinguish observations from forecasts. Without logs, state the design assumptions and what depends on them.

Choose a time horizon and identify who bears each cost. Preparing the corpus can serve many requests. Changes create maintenance work. For each request, charge finding, reading, interpretation and action to the people or services that perform them. A provider may interpret a record and return a finding, leaving the recipient only the decision. Include contracted work, retention and notification where they affect the comparison. Count shared work once and include any effort shifted to another participant. Use this workload to choose what to compare in KCAE.EVAL.

#### KCAE.USE:4.4 - Compare complete feasible arrangements

For one feasible design, show how it supplies the required result under the promised conditions. For a comparison, develop credible alternatives for that result. Include a simpler or existing arrangement where it could serve.

Look for passages the workload would require many readers to inspect, and try indexing the distinctions they use (§4.3). Compare the saved effort with preparation and updates. Change the purpose of one request and look for passages the index treats alike that now call for different answers. Try reaching the original from what the enquirer would actually know then. In a small dossier a reader may inspect everything on demand and reuse a cached copy. For a large evolving corpus, consider combining full-text and semantic retrieval with an independent way to inspect original passages. For a structured codebase consider navigation by qualified symbol names. For a graph, identify the relations the intended queries require and the cost of maintaining them.

For each alternative include source preparation, assessment, delivery, updates and recovery. For a required capability such as deleting history, what would show that the arrangement provides it? Rule out an arrangement known to lack it. Carry out any prescribed checks and obtain the required evidence. If a check cannot be completed or support remains uncertain, say what is missing. For further inquiry, weigh what it could change in the choice or its justification against the cost of finding out (C.11.DUA §4.2).

At each stage, which choices belong to the recipient? A reader asked to check a passage can start with its address. If readers are to find it independently, give them the agreed sources and search tools. Let them make their selection before another reader’s choices or hints disclose the passage (KCAE.DELIVER §4.1).

A proposer can start from the problem and its binding constraints before seeing earlier solutions. Include any evidence needed at that stage for validity or authorization. A reviser can then inspect the proposal against relevant domain sources. Give the assessor the primary evidence, contrary findings and conditions needed to judge the claim. Where permitted, retain the original proposal, its evidential status, what each recipient received and the consequential revisions. To assess the value of staging access, compare a feasible alternative such as providing the full authorized corpus from the start.

For that comparison, assess on the same class of requests which distinct proposals survive qualification, which essential conditions were omitted, what the reviser changed, and the cost and delay to a usable answer. First compare what each release of material lets the proposer derive, including choices it would disclose. For actual use, look for records of comparable work. If a further comparison could change the decision and the first attempt reveals the solution, compare first attempts by recipients with comparable preparation and working conditions (KCAE.EVAL §4.3). Restricting retrieved context changes the material supplied to an agent. Prior knowledge may still influence its proposal. An inference about what the agent learned or forgot requires its own evidence. KCAE.EVAL compares access and qualified use, and KCAE.MEMORY preserves the accepted grounds and the unresolved alternative for a subsequent branch.

Eliminate a choice that violates a hard condition before comparing cheaper variants. For a single design, establish whether it meets the required quality and resource limits for the relevant workload. To choose between designs, compare their differences for the parts of the workload that matter. If you plan to switch routes, group requests by what the service can tell at the time of routing. Check that the chosen start works for the whole group, including the time left for any later switch. Where that only becomes clear on inspection, include the first reading and any change of route in the comparison. Frequent cross-language requests can justify testing semantic retrieval from the outset.

For a break-even comparison, use the same period and a unit in which the gains can offset the costs for this decision. Add the savings for each kind of request at its expected volume. Compare the total with the extra preparation and upkeep, including changes to sources. For a fixed extra cost and a constant positive saving per request, divide the extra cost by that saving to find the break-even volume. If the mix or the update load changes with volume, compare the totals again. Check delivery time, answer quality and costs outside that comparison separately.

#### KCAE.USE:4.5 - Return the design basis and its reopen conditions

Describe the chosen or proposed arrangement and the first result a recipient can use. Give any comparison needed to justify the choice. Which assumptions remain open? What would change the choice? Use KCAE.SOURCE to preserve the evidence and its provenance. Check how authorized readers can reopen the relevant context in the right edition. Use KCAE.INDEX to develop ways of finding relevant passages from the clues enquirers have at the start. Check whether those routes preserve the distinctions identified in §4.3. Use KCAE.DELIVER to check that recipients can read and use the material with the means available to them, and KCAE.EVAL to decide whether to adopt the arrangement. One concise account can carry this design basis across the requests in the workload.

### KCAE.USE:5 - Archetypal Grounding

Which of CedarBench’s support questions can each search arrangement answer while keeping each record where it may be processed?

Support staff repeatedly receive questions in English and Spanish that do not name the relevant source in a large collection. That makes a persistent multilingual semantic index worth testing alongside exact and lexical search. Suppose only public text and an approved query stripped of private details may go outside the organization. A search of the public manuals can find the rule. Staff still need the local record of the installed protocol to tell which procedure applies.

An analyst now asks which of three named documents the support team could consult during a past incident. A dated local register can settle this if it establishes which editions the team could reach in time with the permissions and equipment they had. To compare the instructions, open the relevant editions or obtain an authorized comparison if the commission allows it. To say which instruction guided an operator, seek evidence of that operator’s work (KCAE.Application §2). Even in the same collection the analyst can start with direct lookup.

### KCAE.USE:6 - Bias-Annotation

Query logs can miss a question that someone could not put into words. Look for attempts people abandoned or completed by hand. Trace what each task requires its participants to read. Check records of actual reading and service recovery. Where uncertainty about effort or difficulty could affect the choice, observe the work or ask about what the records miss.

### KCAE.USE:7 - Conformance Checklist

Can each recipient obtain the stated result with the intended preparation, tools and help, including any evidence they must check personally? Which choices are still theirs? Have you established which source governs independently of its search rank? Who can learn what from the exchanges taken together, and do the rules allow it? If the choice depends on a comparison, what does each credible alternative deliver for the same task under the required conditions, and what does it cost over the whole workload? Are forecasts and unknowns marked where they affect selection?

### KCAE.USE:8 - Common Anti-Patterns and How to Avoid Them

When someone proposes adding vectors, ask which requests that would help. Conversely, a demand forecast can justify comparing semantic retrieval with exact search even before any exact search has failed. To identify the governing edition, check the owner’s rule before relying on the newest file.

### KCAE.USE:9 - Consequences

Obtaining representative episodes and authority rules takes work. Comparing a proposed service with the work and its rules can expose a mismatch before implementation. The comparison can justify keeping the existing arrangement or show which uses must wait for a missing capability.

### KCAE.USE:10 - Architectural Rationale

The same technology can serve one workload well and fail on another. The required result tells us what to compare. Checking authority and access separately keeps a cost advantage from outweighing a binding restriction.

### KCAE.USE:11 - SoTA-Echoing

How do you know which questions to design for? [Taylor’s interviews with reference librarians (1968)](https://faculty.washington.edu/harryb/courses/INFO310/Taylor1968.pdf#page=6) suggest working back from a query shaped by the search system to the enquirer’s purpose and the answer they could use. [Bates’s account of evolving search (1989)](https://pages.gseis.ucla.edu/faculty/bates/berrypicking.html) explains why a finding can change the question itself. Use both when choosing work to examine (§4.3). A log may record neither the initial difficulty nor what someone had to find next.

Which searches warrant advance preparation? Compare persistent retrieval with direct reading, including the costs and limits of reusing a long input (KCAE.Profiles §§1.1–1.4). Consider loading sources as questions arise, with or without prior indexing (KCAE.Profiles §3.1). A cached dossier can reduce repeated input costs while the reader still misses a condition. Loading on demand takes time and a way to recognise what to open. Apply C.11.DUA to the work each arrangement requires over its lifetime, including source updates and permitted transfers. Reopen the choice when demand, source volatility, recipient effort or executor capability changes.

### KCAE.USE:12 - Relations

Use F.1 to select sources for the question and C.11.DUA to compare the burden of obtaining a better answer. KCAE.SOURCE prepares the selected material. KCAE.EVAL tests the design against the intended use. When another KCAE method exposes a failed assumption, reopen the choices that relied on it.

### KCAE.USE:End

## KCAE.SOURCE - Prepare Addressable Sources without Losing Their Context

> **Type:** Method pattern
> **Status:** Stable

### KCAE.SOURCE:1 - Problem frame

Use this when documents must become searchable or machine-readable, when a hit cannot be opened reliably, or when extracted text can lose a decisive relation. Link each extract or segment to the place it came from in the exact source edition and to the reading context you can obtain. The result is a source inventory and reader that can return that context with known fidelity limits. You can use a clean, fully addressable source directly when it suffices for the intended use.

### KCAE.SOURCE:2 - Problem

Correctly copying a file preserves its bytes. A reader using the extracted text can still miss a decisive condition. Flattening a table into lines can assign a permission to the wrong model. Optical character recognition (OCR) can drop “not” and a translation can omit an exception. Even a correctly copied heading can lead to several places. An embedding of the extracted text alone cannot restore a distinction lost in extraction.

### KCAE.SOURCE:3 - Forces

A short hit can locate a topic precisely while leaving its conditions elsewhere. Opening more material costs attention. Does it bring those conditions into view? Normalization can improve matching and erase exact identifiers or their provenance. Readers need to recognise a passage after it moves and to tell when its edition changes.

### KCAE.SOURCE:4 - Solution

#### KCAE.SOURCE:4.1 - Preserve the source and describe its provenance

What must the recipient be able to find, read or compute? Trace that operation back to the source. For instance, hold the words or values fixed and vary which item a condition applies to. Would the answer change? If it would, preserve how the source conveys that relation or give the reader a way to recover it in time. If the recipient needs to act on a source claim, also check its grounds and applicability (KCAE.ASSESS §4.2).

Obtain an immutable source edition or make a permitted snapshot before extracting it. Record the publisher or collection, document identity, edition, effective interval where relevant, access class and original format. Use a content digest to detect byte changes. Retain source identities separately so that identical text in different documents remains distinguishable. For a corpus snapshot, record the set of editions. A branch name can point to a different set tomorrow.

For a mutable collection, first capture a coherent set through a source-system snapshot or an approved procedure for freezing and copying the collection. A manifest computed while files are changing can describe an impossible combination. If the source system cannot provide a coherent snapshot, use version histories or periods of confirmed validity to check whether the relevant contents could have held together at the requested time. A possible match need not establish that they did. Use separately dated readings when the question allows them, or give only conclusions supported across the remaining possibilities. KCAE.CHANGE explains how to serve current and historical editions.

#### KCAE.SOURCE:4.2 - Extract the relationships needed for reading

Choose the extraction method for the source format and the intended use. Markdown and HTML can expose headings, lists and links. For a PDF, check column boundaries and reading order even when you can copy the text.

For a scan, do readers need to find a page, read its wording or use particular fields? An index of page images or a catalogue entry can take a reader to a legible page. For searchable text, transcribe it or use OCR. Check the result against the image, especially decisive glyphs, tables and notes. For calculation, map values to the right fields and units. If the source itself is illegible, seek another copy or identify what cannot be read.

Give audio and video transcripts time offsets and a way back to the segment when tone, a demonstration or a visual relation matters. Preserve the schema, units, meaning of nulls and provenance of machine-readable data. Keep the original alongside the extraction where permitted.

Start with a small set of passages that could expose errors in the relations needed for the work. Try a negated exception, columns with separate reading orders, repeated headings, merged table cells, a footnote or a cross-document reference as appropriate. Before showing the rendering, try assigning the extracted conditions to the entries they govern. If a second assignment would give a different answer, check whether anything in the extraction rules it out. Check that reading against the rendered source, including what remains uncertain. Random sampling can reveal wider problems. An uninspected passage still needs checking if the answer turns on it. Mark unverified regions and allow direct visual or specialist reading where needed.

For a table, preserve the title, row and column identities, units, cells spanning several rows or columns and the notes that qualify each entry. From an indexed cell give the reader access to those relations and the original image or native table. For the effect of losing a heading or a note, see §5.

If OCR leaves two entries indistinguishable, mark the extraction as uncertain. When the distinction matters, check the same entry in the source image or native table, or have an authorized reader do so. Leave the condition open if both readings still fit.

Distinguish faithful extraction from an authored interpretation. A generated explanation attached to a passage may help someone find it. Mark the explanation as derived and keep the source wording separately accessible. For a translation, keep the source language and edition, preserve important negations, numerical units and scope, and ask a competent translator or the source owner to check a consequential reading where the use requires that assurance. An old translation can be a search aid or historical artifact without being the current operational authority.

#### KCAE.SOURCE:4.3 - Separate finding units from reading units

Segment by intelligible source structure before imposing a token ceiling. Keep enclosing headings and nearby conditions. Preserve which material belongs to each paragraph, list, table or figure, and where explicit references lead. Split an oversized section into bounded retrieval units while leaving its reading unit intact. Overlap can preserve wording at a boundary. Provide a link for a definition too far away to appear in the overlap.

For each unit, record the document and edition, a local locator, the precise source span where available and how to open its reading context. For positions, specify what you counted and in which version. Character positions in normalised text can differ from the offsets in the original bytes. When two searches find the same words, compare the occurrences and what each hit opens before grouping them. Merging different occurrences can hide a condition. Returning the same reading twice can crowd out another source the recipient needs (KCAE.INDEX §4.4).

Keep retrieval text, structural metadata and generated context in distinguishable fields. Record which enclosing passages or definitions contributed to the generated text. A changed heading can invalidate a description of a paragraph even when the paragraph stays the same.

What question will users ask and what will they do with a hit? Use both to choose the size of the search unit. A section summary may help find a broad research theme. A protocol exception may warrant a separate entry for a paragraph or cell. Offer a way to search the original material independently of those summaries. Where the provider restricts inspection, state what can still be reached (KCAE.INDEX §4.1).

How much must readers be able to open from each hit? Start with the evidence needed for the answer. For each definition, note or applicable amendment that could change it, show how the reader can recognise the need and reach the right occurrence from the hit with the knowledge and access assumed. A route that requires knowing the missing text in advance leaves that step unexplained. Stop when the answer follows from what can be obtained together in time. If the relevant source is unavailable or leaves the issue open, show what remains unresolved (KCAE.DELIVER §4.2).

A passage and the subject it describes can have different parts. A table cell may identify a component, while its heading names the assembly and its footnote limits the configuration. If those relations determine the answer, preserve a way to recover all three from a hit on the cell. A question that asks only for the component's printed identifier may already be settled by the cell and its heading.

#### KCAE.SOURCE:4.4 - Implement and test the source return

An exact reader takes the source edition and a locator. To reopen one occurrence, use the position saved with the original hit or enough of its surroundings to distinguish it. The same heading and words can introduce different tables. If several occurrences fit, return the permitted candidates for discovery. For one particular occurrence, ask what distinguishes it or report the ambiguity. If nothing matches, check the edition, locator and access conditions. Report what is missing or unavailable. State that an occurrence was removed only when the source history establishes it.

Within the permissions established in KCAE.USE §4.2, return the material, its enclosing structure, the edition served and any continuation instructions. Identify any gap that affects the use. Interpret a line number within its edition. For pagination, bind the cursor to the edition and requested unit. Expose an end marker or show how much remains so that the reader can detect a truncated response.

When a heading moves, a stable identifier for the document and section can help locate it again. For historical reading, open the requested edition. If sections split or merge, record the links between earlier and later sections. A close match can suggest where to look. Check what the linked passages say and where they apply before carrying an earlier judgement across.

Build, save and reload a test collection with additions, deletions and headings that move or repeat. Search it and compare each result with the actual source occurrence. Can the reader still reach the right note? Verify that an ambiguous address is reported and that the reader gets an explicit response for a removed section even when another section now occupies its address. Keep the test result with the version of the extraction where the installation needs it. Use KCAE.EVAL to find out what recipients can establish with that access.

### KCAE.SOURCE:5 - Archetypal Grounding

Can CedarBench repeat an export automatically? An extractor returns “v1 v2 No Yes” and loses the note. An engineer checks both rows against the revision 7 compatibility table and indexes each with its column heading, any qualifying note and an address on the source page. Opening the v1 hit now shows that duplicate suppression is absent. For v2, footnote 2 limits duplicate suppression to one stable batch identity. If the repeat carries a new batch identity, it falls outside that assurance.

What else must readers be able to open from the table hit (§4.3)? They need the installed protocol and batch settings to select the procedure. Link the v1 entry to the revision 7 prohibition on automated resend and to `exports/manual-reconcile` for supervised reconciliation. From v2, make `exports/resend` reachable. It requires receipts identifying accepted exports. Can a reader obtain the complete set of IDs accepted for this batch at reconciliation and subtract it from the intended IDs for the same batch? A partial list could omit an accepted export. Check that authorized readers can reach the records and rules they need to identify the missing IDs, verify permission and establish suppression of repeats under the same batch and export identities even for late or simultaneous arrivals (KCAE.COMPOSE §5, KCAE.Application §§1.2–1.5).

If only pagination changes, update the page locators and check that both hits still open the right entries with their qualifications. Keep the old locators for authorized historical reading.

### KCAE.SOURCE:6 - Bias-Annotation

Clean text collections make extraction seem trivial. Include poor scans, minority-language material and awkward tables when the workload contains them. Generated context may select one reading of an ambiguous passage. Mark it as derived and preserve the alternatives the source leaves open.

### KCAE.SOURCE:7 - Conformance Checklist

Can readers get from each decisive hit to the right occurrence, edition and reading context? Can they recover the relation the work needs? Are source and generated text distinguishable? Were characteristic extraction failures inspected against the original? Can readers tell when an address is ambiguous, material is inaccessible or truncated, or a correspondence is uncertain? Can they still open the same occurrence after saving and reloading the collection and any index?

### KCAE.SOURCE:8 - Common Anti-Patterns and How to Avoid Them

A summary can lead to a detail it omits if readers can open the source from it. Keep an independent search of the originals for questions that would never lead to that summary. Content hashes alone can conflate distinct occurrences. Preserve provenance. Returning a table cell without row, column and note can leave its meaning open or lead to a false claim. Expand the reading unit. Check the reading that relies on OCR against the original, including any sign or note that changes the answer.

### KCAE.SOURCE:9 - Consequences

Readers with continuing access can reopen the source and reuse an extraction within its checked limits. This takes storage and verification work. Some formats still require visual or expert reading. Marking uncertainty tells the next reader where to check before attributing a claim to the source.

### KCAE.SOURCE:10 - Architectural Rationale

Keep a source occurrence identifiable independently of the unit used to find it. You can then change the segmentation or the embedding and still reopen the same occurrence. Recording each unit’s source dependencies helps you find what to recheck when a source changes. Before reusing a result, check its other inputs, the operation that produced it and the scope examined (KCAE.CHANGE §§4.1–4.2). A new exception can overturn a finding even when the cited passages are unchanged.

### KCAE.SOURCE:11 - SoTA-Echoing

How much context should travel with a search hit? [Anthropic’s Contextual Retrieval](https://www.anthropic.com/engineering/contextual-retrieval) (2024) adds a generated explanation to each passage before indexing it. Keep that explanation separate and record the material it depends on. Compare indexing whole sections with finding small passages and opening their surroundings. Opening a whole section can save a second lookup within it and still leave a qualification elsewhere unread. Compare what each choice finds and how much the reader must inspect on the intended workload. Anthropic’s reported gains concern its own tests. Reconsider the units when a missing qualification changes the answer or opening more material takes too long.

For visually structured documents, [ColPali](https://proceedings.iclr.cc/paper_files/paper/2025/hash/99e9e141aafc314f76b0ca3dd66898b3-Abstract-Conference.html) (Faysse et al., 2025) indexes page images. [MIDR](https://aclanthology.org/2026.emnlp-main.1731/) (Mahata et al., 2026) derives searchable text fields from rendered pages. Compare these with transcription for your workload, including preparation and storage. On your sources, trace a search to the page, recover the relation from the retained layout or fields and follow the entry’s reference to the qualifying note on another page (§§4.2–4.4). If the representation permits two assignments that change the answer, a retrieval gain alone leaves the reading unresolved.

The [W3C Web Annotation Data Model (§§4.2.4–4.2.5)](https://www.w3.org/TR/annotation-model/#text-quote-selector) describes two ways to select text. One uses a quotation and its surroundings. The other uses a range of character positions. A quotation can still match several occurrences. A position can shift with an edit. Use the edition and evidence of the intended occurrence (§4.4).

### KCAE.SOURCE:12 - Relations

KCAE.USE supplies the source roles and allowed use. Use the retrieval units in KCAE.INDEX and the reading units in KCAE.DELIVER. KCAE.CHANGE maintains the identities and dependencies of both. When changing representation, use A.6.3.RT to compare what each form expresses. Use NOT.5 to check whether a change of notation preserves the operation and lets the recipient recover its answer. Successful parsing alone establishes neither result.

### KCAE.SOURCE:End

## KCAE.INDEX - Build Complementary Ways to Find Unknown Material

> **Type:** Method pattern
> **Status:** Stable

### KCAE.INDEX:1 - Problem frame

Use this when repeated questions concern a large corpus and the useful source, phrase or contribution is often unknown. Design a reusable retrieval arrangement with indexed units, the grounds for selecting candidates, query operations, a way to combine results and independent access to the sources. The result is an implemented or implementable design that can expose material a single representation would miss. The source reader and workload must be available. If direct reading of a bounded dossier already supplies the result at acceptable cost, it is a sufficient rival.

### KCAE.INDEX:2 - Problem

A lexical system can miss another profession's vocabulary. A dense embedding can blur negation or a rare identifier. A summary tree can exclude the only branch containing an exception. Adding a second endpoint over the same summaries preserves the same omission. The engineer needs to combine their strengths, provide for the cost of maintaining the routes and preserve a route to material they all miss.

### KCAE.INDEX:3 - Forces

Prepared views reduce recurring work but cost construction and refresh. Several views increase discovery opportunities and duplicate results. Early filtering saves work and can exclude the unknown answer. Rich context improves interpretation but lowers the number of candidates that fit a fixed budget. Choose the arrangement for its usefulness and maintenance cost on this workload.

### KCAE.INDEX:4 - Solution

#### KCAE.INDEX:4.1 - Specify the retrieval operations and their source units

*Take a request as the enquirer would give it. Try reaching a description of the needed result in the source’s terms as well as the enquirer’s (KCAE.SEARCH §4.1). Compare the routes you could build for that request (§§4.1–4.2). Trace a passage the reader needs through exclusions, ranking, combination and delivery. At the first loss, try another route or change how far the service reads (§§4.3–4.5).*

Start with the question families from KCAE.USE and the addressable units from KCAE.SOURCE. Define what each route returns. Include the source edition, unit identifier, matched text or span, route and query used, ranking value with its local meaning, and a way to open the reading unit. Preserve version, permission and authority metadata independently of the score. The first interface is a candidate-finding operation. Assess separately whether the material supports the user’s action.

Build an exact reader and an inventory enumerator even when semantic retrieval is the primary discovery route. The enumerator lists the permitted units in a selected snapshot without requiring a relevance match. It enables update validation and a direct original scan. A source corpus that cannot be enumerated can still be searched through its provider, but the independent-scan promise is then bounded by what that provider actually exposes.

Choose retrieval units by the distinctions the queries need. Index whole source bodies through bounded units, including examples, appendices and footnotes where they can matter. Index titles, controlled vocabulary and summaries as additional fields or views. Keep their source spans and derivation separate so that a hit from an explanatory prefix cannot be misquoted as original text. KCAE.SOURCE supplies the expansion from a small hit to its enclosing conditions.

#### KCAE.INDEX:4.2 - Construct views with different selection grounds

For an exact/lexical route, choose the normalization rules and fields. Preserve exact identifiers and error codes even if a second field lowercases, stems or expands terms. Decide how the languages in the corpus are tokenized. A BM25-style inverted index ranks term matches; a raw-text search remains useful for newly changed or unusual strings that the index does not yet represent. Follow the normalization of an identifier, an inflection or a negation that matters to the query. If the distinction disappears from every field searched and no other evidence reaches the ranker, the score cannot depend on it. Preserve a route to the original wording. Full-text relevance and exact equality are different operations.

For a dense route, select an embedding model whose language and domain behaviour can be examined on the workload. Embed source units, not only cards. Use the compatible query encoding and similarity operation; record model, dimensions, preprocessing, normalization and unit-generation versions. Keep independently built spaces separate until compatibility has been established. Comparing a new query embedding with vectors from an incompatible earlier model yields a numerically computable but uninterpretable score.

An approximate nearest-neighbour index trades search work and storage for approximation. How close must the result be to exact search? Suppose a query calls for exactly the first k eligible neighbours, with k positive and at least k available. Check the count, eligibility and distinctness of the hits. Sort them by the agreed distance and tie rule. If order matters, did they arrive in that order? The set is correct just when no omitted eligible candidate ranks ahead of the last hit. Any such candidate would displace a hit. Otherwise all k come first. Use a lower bound on distance to set a whole group aside if even that bound exceeds the last distance. If the bound equals the last distance, rule out an earlier tie before omitting the group. Compare any remaining candidates or leave exact agreement open. To estimate how often the index misses neighbours, choose queries that represent the workload. Compare both searches for each query on the same eligible corpus and settings. Reducing the corpus can remove the very vector that would displace a hit. Agreement on the smaller corpus then settles only that comparison. Separately judge whether the model ranks the needed source distinctions. A high approximation recall cannot repair an embedding that never captured the relevant condition. Token-level late interaction is another candidate when finer matching earns its additional representation and query cost; KCAE.Profiles:1 explains how ColBERT developed this approach.

For a structural route, trace a step of the work back to the passage that supplies its meaning or conditions. To reach a qualifying note from a cell, for example, compare note marks, row and column scope and the note itself. Extract the relations the source or a qualified analysis establishes. Store relation kind, basis and target identity. Compare the relation sought with the one the route retrieves. A link can lead directly to its declared target. To infer that the target contributes to the receiving result, check the contribution itself ([§5](#kcaeindex5---archetypal-grounding)).

For broad corpus questions, consider summaries or entity/community views at several scales. They can expose themes that local nearest-neighbour retrieval scatters. Retain source membership for each summary and permit leaf/original retrieval independently of the hierarchy. Distinguish finding a useful contribution from accounting for a whole collection. [KCAE.SURVEY §4.2](#kcaesurvey42---decide-what-to-bring-back-from-each-reading) shows how to build an answer with that coverage. KCAE.ASSESS checks both its individual claims and the scope of the aggregate. Use the view to find material for that work.

#### KCAE.INDEX:4.3 - Make selection filters explicit

Apply access restrictions before material can reach an unauthorized component. For other exclusions, establish that nothing removed could affect the required answer. Choose editions by the scope and time of the claim and the applicable authority rule. Treat an inferred topic as a search preference while its coverage remains in doubt. Keep a route open outside it.

**How far must a post-filtered search go?** Suppose an authorized service can examine a fixed ranking of distinct candidates, including a fixed rule for ties. We need the first k eligible candidates (k ≥ 1), with at least k available. Each ineligible candidate preceding the kth eligible one costs another position. A window of k + b suffices if at most b such candidates can precede it. A smaller window cannot guarantee the result if the full b can precede it. Without a useful bound, ask for successive portions until k pass or the list is exhausted. A fixed cutoff can leave the question open.

A native filter can help. Compare its actual coverage, ranking and cost. The position calculation applies to the original ranking. It gives no guarantee that a new search under a filter will preserve that ranking or recover the material the question needs. [Which passage would the cutoff hide?](#kcaeindex51---what-a-shortlist-can-hide)

A route can fail because the useful document is absent, its extraction is incomplete, the model missed its meaning, the approximate search lost it, a filter excluded it, or the candidate window was too small. Preserve enough route information to distinguish these causes during evaluation. Otherwise every failure invites another model while the source never entered the index.

#### KCAE.INDEX:4.4 - Combine candidates without inventing a common probability

Use the same edition and access conditions. Decide what competes for a place. Preserve distinct claims and editions. Where overlapping hits should open one passage, group by source occurrence and reading span across routes. One way to rank these passages is to take their first appearances in each list and renumber without repeats. Retain which routes found each passage.

Raw lexical, vector and graph scores usually have different meanings. A simple candidate-combination baseline is rank fusion. Reciprocal rank fusion assigns a candidate the sum of 1/(c + rank) across lists in which it appears. It uses order without assuming that raw scores share a scale. The positive constant c controls how much top ranks dominate. For ranks r and s with r < s, the earlier appearance weighs (c + s)/(c + r) times as much as the later one. Increasing c brings this ratio closer to one and gives the number of appearances more influence. [RRF source](https://cormack.uwaterloo.ca/cormack/cormacksigir09-rrf.pdf).

Where a passage can supply an indispensable contribution, ask what else could take its place. If a useful candidate appears on only one route, calculate what would displace it from the combined list. With a fixed order including ties, its place is one plus the number of distinct candidates ahead of it. Compare that place with the reading window ([§5.1](#kcaeindex51---what-a-shortlist-can-hide)). A high rank in one list alone cannot settle the comparison. Try reserving places for contributions unique to a route. If they cannot all fit, compare allocations of the remaining places. Treat paraphrases from one model as related attempts. Agreement on rank supplies no independent evidence for the source claim. For known lists, compare which sufficient sets each policy keeps within reach. If the choice depends on performance on unfamiliar work, use results on held-out questions (KCAE.EVAL §4.2). Keep a change when the gain justifies its cost.

Choose candidate-window size from downstream reading capacity and error costs. If the sets of candidates that suffice together are unknown, start with what the reader must do. Trace the required contributions back to passages that can supply them and check their connections (KCAE.COMPOSE §§4.1–4.3). One such set within reach can suffice. When the reader can set aside other hits, consider every sufficient set to find the shortest prefix containing enough material. If nothing more is needed, stop before the first hit. Otherwise, for a fixed order, where does the last member of each such set appear? Take the earliest of those positions. Reading that far supplies a sufficient set. Any shorter prefix misses a member of every sufficient set. A claim that no shorter prefix contains enough must cover all alternatives. Can the reader tell when to stop? Hold everything visible up to that position fixed, including the information about coverage. If a permitted continuation could overturn the answer, keep reading or obtain grounds that exclude it. If the reader cannot set other hits aside, test the reply with those hits present too. If the candidates contain no sufficient set, revisit access, representation or the routes themselves. If enough material is present but too costly for the recipient to inspect, assess and expand in the search service or with a separate authorized reader. Deliver the supported result through KCAE.DELIVER.

#### KCAE.INDEX:4.5 - Provide an independent original-text route

Implement a route that can inspect source units without passing the same relevance filter. Enumerate permitted units from the snapshot, divide them into bounded reading batches, include their source addresses and necessary local context, and screen for what the enquiry needs. Turn one still uncertain premise into a test that includes qualifications and contrary evidence. For a rule governing a retry, keep a block that changes the rule’s effective date even if it never mentions retries. Follow pointers whose contribution depends on another block. Preserve the unprocessed extent and batch outcomes. The examiner may be a person, a generative model or a qualified typed assessor. The route can be used initially for a rare novel question, as a complement to indexes, or after a consequential suspected miss.

A first pass can ask whether a block contains a potentially useful condition, explanation or method. A second expands promising blocks into reading units. A later pass can search for an unresolved relationship across the retained sources. A single winner from each batch is unsafe where several contributions are needed. Allow multiple candidates and an explicit no-candidate/unknown outcome. Scores normalized inside different batches are not globally comparable probabilities. Reassess finalists together or use separately qualified pointwise criteria.

A large corpus makes complete inspection expensive. Schedule by source order, strata or a declared sample that is independent of the failed selector; use affordable partial coverage when that can answer the current question. A stratified sample is a diagnostic route, not an exhaustive scan. If the route first chooses batches by the same summary classifier that failed, its independence has been lost. If the examiner reads all blocks but misses a cross-block relation, byte coverage has increased without semantic completeness. KCAE.SEARCH preserves both limits in its return.

#### KCAE.INDEX:4.6 - Join the routes to maintenance and evaluation

Publish each view with its source generation, covered subset and build configuration. Define readiness per operation and relation. Which questions can be answered while one view is incomplete? KCAE.CHANGE supplies coherent switching, partial readiness and deletion handling. Decide how new or changed units enter current queries while expensive views catch up.

Work back from the required contributions to the paths that could supply them (§4.4). Vary what the searcher knows in advance, how the source names the required contribution, where it appears and which views preserve it. For each promised start, follow a route the searcher can select with that knowledge. A source inventory and inspection of an exact lookup may already settle a bounded coverage question. For performance in use, consult records or, if needed for the decision, use cases independently drawn up from the work. Measure sufficient contributions recovered within the recipient's budget, not just union size. Before retiring routes together, check access with only the routes that will remain. Each route alone can look redundant if the other supplies the same material. Add or replace a route when a repeated consequential gap exposes a different required distinction. [Try removing one route and then the other](#kcaeindex51---what-a-shortlist-can-hide).

### KCAE.INDEX:5 - Archetypal Grounding

A corpus-access engineer must make material findable even when the customer knows the symptom and the manual uses another name. Compare ways the missing material could be reached. An exact identifier may lead straight to the source, while a description of the work can bring in candidates whose wording differs. Keep enough source context to distinguish the candidates for the customer’s actual question. Here is how that choice plays out as a support collection changes.

CedarBench has a hypothetical snapshot of 6,000 documents and 32,000 retrieval units. Many support requests use customer vocabulary absent from the English manual. The engineer builds a lexical field preserving product identifiers, a dense field from complete source units, structural parent/reference relations and an exact reader. The query “our analyst removes double reports every morning” yields a throughput article lexically and a receipt-reconciliation note semantically. The pool retains both and opens their conditions.

A section link can take the engineer to the definition of a symbol when a qualified parser has established that relation. The definition need not explain why reports were duplicated. Use section containment, table ownership, source references and edition succession to recover the conditions of the proposed remedy. The current protocol governs a new resend. To explain the old incident we also need the edition in effect then. If the question becomes “What are the main objections across this corpus?”, finding one objection no longer establishes coverage ([§4.2](#kcaeindex42---construct-views-with-different-selection-grounds)).

If a new supplier note arrives before its embedding is ready, find it in the current inventory and open it directly. Report the lag in dense coverage. An independent block pass can examine the new units. For a short historical dossier, consider reading the whole dossier once.

#### KCAE.INDEX:5.1 - What a shortlist can hide

Suppose lexical order is A, B, C and dense order is D, A, B. Use the value c = 60 from the 2009 study cited in [§4.4](#kcaeindex44---combine-candidates-without-inventing-a-common-probability). Then A receives 1/61 + 1/62, B receives 1/62 + 1/63, and D receives 1/61. C receives 1/63. With this value of c, each of the two sums exceeds the best single contribution, so A and B take the first two places. D, found only by dense search, disappears from a two-item shortlist. The engineer needs to allow for a late exception written in a different language, filed under a rare identifier the question omits, and absent from every summary. Before reading D, try reserving one slot for the highest dense-only hit and using the other for the fusion leader. Here that gives A and D. Compare this rule with taking A and B and with reserving a lexical-only slot when a rare identifier may matter. Keeping A and both unique candidates C and D would take three places. Check usefulness in the source. Suppose D supplies the only applicable exception and A the procedure it modifies. With these scores the order is A, B, D, C. Simple fusion needs three places. Reserving a place for D alongside A supplies both in two. Removing the dense route loses D even if A is always found. Removing the lexical route loses C, which might be required for another question. With neither route left, neither A nor B enters from these two lists. Can direct reading or a third route still supply them in time?

Keep this ranking fixed. Suppose the edition rule excludes B alone. To find the first two eligible passages, a service applying that rule after taking the first two would return only A. It must read at least three positions to reach D ([§4.3](#kcaeindex43---make-selection-filters-explicit)). A service able to examine a pool of 100 hits need send the principal agent only what its work requires. Ask whether the recipient needs the answer, its grounds or an independent reading of the passages.

### KCAE.INDEX:6 - Bias-Annotation

Queries derived from titles favour title-based systems. Test vocabulary and relationships supplied by real work. Correlated retrievers can create apparent agreement; preserve provenance and inspect route-unique gains. Majority-language averages can hide important minority-language losses.

### KCAE.INDEX:7 - Conformance Checklist

Does the design explain source units, encoding, filters, candidate combination, source expansion and maintenance? Can the independent route reach material the principal selector excludes? Are scores interpreted locally? Can a known loss be attributed to ingestion, representation, filtering, approximation, pool size or later assessment? Has the chosen arrangement been compared at the actual reading budget?

### KCAE.INDEX:8 - Common Anti-Patterns and How to Avoid Them

Calling several searches over one card store “independent” hides a shared bottleneck; add an original-body route. A product of scores can order candidates. A probability interpretation needs separate grounds. A graph of document mentions is not a graph of necessary method relations; interpret the receiving relationship through KCAE.COMPOSE. A failed lexical trial is not required to justify engineering a semantic route for a forecast workload.

### KCAE.INDEX:9 - Consequences

Readers can reach material one route misses by searching on different grounds. An indispensable passage may surface on only one route and still drop out of the combined list. Check what reaches the reader within the reading budget (§4.4). The service can also show what remains unsearched. The design increases storage, update and evaluation work. If a consequential omission becomes apparent, an independent route can help investigate it.

### KCAE.INDEX:10 - Architectural Rationale

Common source addresses let prepared and on-demand searches contribute to one answer. To replace one with another, check that readers can still recover the needed material within their budget. Compare costs at the expected query volume.

### KCAE.INDEX:11 - SoTA-Echoing

The current practice question concerns hybrid, graph, multiscale and agentic retrieval under a changing corpus. KCAE.Profiles:1 compares their constructions, including the historical ColBERT, HyDE, GraphRAG, RAPTOR and LazyGraphRAG lines with current source/view studies. This pattern adopts multiple candidate grounds and exact source return, adapts fusion to preserve useful unique findings, and rejects a technology-independent winner. Code-domain findings remain code-domain evidence. Reopen the selection after a changed query family, model, update regime or measured loss.

### KCAE.INDEX:12 - Relations

KCAE.SOURCE supplies units and reading expansion. KCAE.SEARCH operates the available routes for a developing question. KCAE.ASSESS decides contribution after retrieval. KCAE.CHANGE maintains source/view correspondence, and KCAE.EVAL tests marginal and whole-use value. CMP.10 can supply the underlying data-structure and operation-cost reasoning.

### KCAE.INDEX:End

## KCAE.SEARCH - Continue a Search as the Question Develops

> **Type:** Method pattern
> **Status:** Stable

### KCAE.SEARCH:1 - Problem frame

**Use this when** work raises a question and you do not yet know where to find a sufficient answer. A promising source may change the question or tell you what else to find. You may also need a fresh search, an independent choice of sources or [an account of a collection](#kcaesurvey---report-what-a-collection-of-documents-says). If the source is given and reading it suffices, go straight to the passage.

### KCAE.SEARCH:2 - Problem

Searching for a proposed remedy can yield excellent instructions for the wrong problem. Rephrasing the same diagnosis may keep returning the same evidence. Even a new document may tell us nothing about the condition on which the answer turns. What should we look for next? A search should leave us with inspectable sources for the answer, or a precise account of what remains unresolved, where we looked and what could still help.

### KCAE.SEARCH:3 - Forces

Preserving the original question protects its meaning, while inquiry legitimately changes it. Broader exploration improves opportunity and consumes scarce reading resources. Early useful candidates justify focused reading, but can anchor interpretation. A useful stopping decision needs the limits of the available routes, not a claim of universal absence.

### KCAE.SEARCH:4 - Solution

*What could I establish or do if I knew the answer? How might the source say it? What does the passage establish, what else would I have to find, and where could I find it?*

#### KCAE.SEARCH:4.1 - Keep the question, facts and variants separate

Keep [what raised the question](https://fpf.tools/B.5.PI:4.4) and, if someone asked it, their original words. What were you trying to do? Which observation is still unexplained? State what you need to establish separately from a proposed diagnosis or remedy. If you need an alternative explanation, trace the work up to the observation and how it was reported. Try another event that could have produced the observation, or keep the event fixed and vary how it was reported. Also try changing both together. Which difference in the work could an omission or correction in the report conceal? Discard accounts that conflict with established facts. If the remaining accounts would change the conclusion, action or its grounds, follow each to a record or consequence that might distinguish them. [Follow both possibilities in §5.1](#kcaesearch51---an-evolving-local-question).

**Search in the language of a possible answer.** Who might have recorded the difference, in what kind of document? Sketch the sentence, entry or heading you would expect there. Try its names for the operation, its result, prerequisites and exceptions, as well as the words in the original question. Try the rival account too. Use these conjectures to find sources. They establish no facts about the case. Take the terms you actually find back to the question. What do they mean here? What remains of the original question if this reading is right?

#### KCAE.SEARCH:4.2 - Select the next route by the missing contribution

Choose the next search by what it could add. For a known identifier try exact lookup. For unfamiliar vocabulary try a glossary, the source’s headings or semantic retrieval. Follow a citation to the observation behind a claim or a later citation to a correction. For a missing qualification read the enclosing section, definition or table note. For an overview compare summaries at different scales with reading the originals. If an index missed a change, inspect the affected originals. Say which route you lack if it limits the answer.

Keep enough to resume: original and current question, inspected passages and editions, what they supplied, open alternatives, sources still to check, coverage and resources left. A short summary can guide the next search. If the search itself must be reproducible, [keep its history](https://fpf.tools/RMP.4:4.3) on the permitted terms. Preserve the sources, platforms, dates, searches as run, limits, results and handling of duplicates. A repeat on an updated index may find different material.

For a question with several parts, try [using the findings together](#kcaecompose41---work-backward-from-the-receiving-result). Where does the first inference or operation fail? A method you found may itself require a result. Search for how to obtain it. If its output has a different name elsewhere, check [whether it supplies the input you need](#kcaecompose42---establish-the-connection-not-just-the-adjacency). Can you use all the contributions for the same case and [obtain them together in time](#kcaecompose44---check-joint-constraints-and-scheduling)? If not, look for a different connection or a way to do without that input. A familiar source may add more than a new document.

**Where could that fact be known?** A description of a practice can settle what it prescribes. To find out what happened, look for the observations or decisions on that occasion. Do the record, the rule and any exception concern the same event and the versions then in force? [When can we use a current reading](#kcaememory5---archetypal-grounding)? If the fact is unavailable, ask what turns on it and who could supply it. Give the advice that holds either way or [say exactly what would decide between the alternatives](#kcaesearch51---an-evolving-local-question).

#### KCAE.SEARCH:4.3 - Read promising material and test the interpretation

Follow a promising hit to the source with KCAE.SOURCE. Read the condition, exception, definition or example that could alter the conclusion. A score can guide reading. [Check the very passage and edition you will return](#kcaeassess44---qualify-scores-for-their-intended-decision) against the case. A different result in the same list may have earned the high score.

**What could have changed outside that passage?** Look for corrections, retractions and changes to [what it depends on](#kcaechange41---detect-changes-at-the-relevant-dependency-boundaries). Establish what each notice affects and from when. Keep conflicts visible. If the earlier account determined what you looked for or ruled out, [resume there](https://fpf.tools/RMP.8:4.3), including sources passed over under the old reading.

Where two readings support different findings or advice, find conditions under which their implications diverge. Look for the passage governing those conditions and establish whether they apply. Reject a reading that contradicts the source. If the evidence still permits both readings, what conclusion survives either? Ask for a distinction the recipient still needs. If a new condition defeats the proposed answer, use it to [change the search](#kcaesearch51---an-evolving-local-question).

#### KCAE.SEARCH:4.4 - Escape a consequential blind spot

If the question is unfamiliar, someone rejects your interpretation or a needed contribution still eludes you, inspect what selected the hits. Which regions, kinds of evidence or interpretations did every attempt exclude? Reconstruct how the search could have missed a useful source. An exact reference from a colleague or a table of contents may bypass the shared restriction. Changing words while keeping the same filter may not.

For a direct semantic pass, use the independent enumerator from KCAE.INDEX:4.5. Partition by accessible source units, not by the failed relevance category. Allocate a bounded initial portion; retain source order or sampled strata, examined extent and reasons for further expansion. Inspect promising units fully and search for missing links across them. A new question can invalidate a prior “not useful” screen, so cache that result with its criterion and question rather than suppressing the unit forever.

If only part of a corpus was examined, state its extent and the practical consequence ([§5.1](#kcaesearch51---an-evolving-local-question)). To infer absence, establish that a qualifying occurrence anywhere in the proposed scope would have been reached **and recognised**. For an idea, try a description of the work without its usual name, an example, or a qualification in a table. Trace each through retrieval and interpretation. If forms outside the ones tested remain possible, limit the absence claim to what the method covers. An exhaustive check for an exact string can settle whether that string occurs without settling whether the corpus expresses the idea.

#### KCAE.SEARCH:4.5 - Spend and stop at the receiving result

Reserve time, reading capacity and tool access to assess and use the findings. A known answer may finish a lookup. What else was requested? To [check a supplied finding independently](#kcaedeliver42---recover-the-required-reading-closure), the reader needs its grounds and access to them. To choose sources independently, start before anyone points them out. Check which leads the question and tools themselves supply (§§4.1–4.2). For evidence of independent performance, look for earlier unaided work. If a [test of that ability](#kcaeeval43---observe-the-complete-useful-result-and-full-cost) is still needed after a hint, use a comparable new question and leave the other permitted aids available. If a fresh search is due, do it on the agreed terms or report what prevented it and how far you got.

**Could the next reading help only in combination?** Take the conclusions or actions still in doubt. For each, what would suffice to change the finding, the advice or its grounds? Work back to the sources needed together. Count the cost of reaching, assessing and using those sources, allowing for shared work and for the order in which access can end. If the first reading could rule out the need for the rest, compare the continuations after each possible finding. To discard a route for lack of benefit, consider what it could add to other feasible work. Its inability to settle the question alone is not enough.

The judgement can be qualitative. Compare the next affordable action with continuing from the present result: what uncertainty could it remove, what action would change and what would the inspection cost? If a numerical value-of-information calculation is used, obtain its probabilities and costs independently; a retrieval score cannot stand in for those values. KCAE.USE supplies the decision context, while C.11.DUA supplies the general burden question.

Return the sources and why they matter, the conditions checked, unresolved premises and any coverage limit that changes use. A short reply can suffice. Distinguish “sufficient material found,” “current candidates rejected,” “missing fact,” “access constrained” and “budget stopped.” They imply different continuations even in a machine interface.

For a partial answer say what it establishes now, what remains open and whether it supports any action. On a correction, [trace every search](#kcaechange46---test-update-recovery-and-dependent-use) that used the old premise, even as a reason to stop. Reaching the end of a search budget establishes no absence.

If the remaining question concerns the collection, [decide what the answer must cover](#kcaesearch46---construct-a-bounded-corpus-wide-synthesis) before choosing the next search.

#### KCAE.SEARCH:4.6 - Construct a bounded corpus-wide synthesis

What do you need to say about the documents themselves? One verified passage can establish an occurrence. For a thematic overview look for contrasts, explanations and exceptions as well as recurring claims. For a frequency, establish which units and editions qualify and how to account for the rest. A reliable total or a sufficient bound may settle it. [KCAE.SURVEY §4](#kcaesurvey4---solution) shows how to combine readings. Resume searching if a gap or exception changes what you need to find. [See §5.2](#kcaesearch52---a-dossiers-objections-recurring-themes-and-minority-condition).

A different commission may ask how a system operates or how to build a method whose contributions are described in several documents. Two collections can cover the same topics and describe incompatible ways of connecting the parts. Follow the required product, operation or inference across the sources, establish the connections on which the answer depends and return to the original question. [KCAE.COMPOSE:4](#kcaecompose4---solution) constructs the method from its contributions. [C.39.WA](https://fpf.tools/C.39.WA:4) supplies the whole-subject explanation when that is the commission.

### KCAE.SEARCH:5 - Archetypal Grounding

#### KCAE.SEARCH:5.1 - An evolving local question

“Can we buy faster workers?” A CedarBench support engineer finds capacity instructions. [What led to the request](#kcaesearch41---keep-the-question-facts-and-variants-separate)? The reports finish on time, yet an analyst removes duplicate rows every morning. The customer wants faster preparation only to avoid that work. The operator also asks which exports can be resent.

**Where did the second copy first appear?** The engineer tries two possible entries: “duplicate rows in the export before submission” and “destination accepted the same records twice”. Neither is a finding. The first suggests checking the outgoing data. The second leads from “accepted” to “receipt” in the manual. [The local trace and the offer](#kcaeapplication12---the-small-source-slice-that-decides-this-episode) settle different questions. Faster workers are available. The site submits the records again under a new batch identity after acknowledgement, regardless of preparation time. The destination accepted both copies. Buying faster preparation would leave that rule in place. [A timeout during preparation would call for another comparison](#kcaeapplication14---assessment-changes-the-next-operation).

**Which exports can we resend now?** [Read the footnote](#kcaesearch43---read-promising-material-and-test-the-interpretation) in the [protocol table](#kcaesource5---archetypal-grounding). Even v2 suppresses repeats only within a stable batch identity. For automated resend the manual also requires receipts identifying accepted exports. [Ask the site](#kcaesearch42---select-the-next-route-by-the-missing-contribution) which settings apply to a repeat of this batch. If the protocol changed, check the migration rule and the destination’s records for this batch. Determine whether the new check uses the earlier acceptances and the same identifiers. Neither a historical nor a current version number alone settles that question.

Here v1 still applies. Propose supervised reconciliation of the export ledger with the destination report for this batch. For a known list of intended exports, if the destination gives only the [exact count of distinct exports accepted from that list](#kcaecompose42---establish-the-connection-not-just-the-adjacency), zero or full acceptance identifies the missing set. For an intermediate count obtain the identifying records or leave the list open. If the applicable settings are unavailable, return conditional advice and ask for those settings.

Suppose instead the release notes that can override the resend procedure are inaccessible. [Report that gap](#kcaesearch44---escape-a-consequential-blind-spot). It leaves the current procedure in doubt. It need not prevent the [purchase advice](#kcaesearch45---spend-and-stop-at-the-receiving-result) based on the unchanged site rule and offer.

#### KCAE.SEARCH:5.2 - A dossier's objections, recurring themes and minority condition

Eight groups answer an archive's proposal in twelve files, four of them superseded. Two summaries overlap. A search for objections finds the same workload concern repeatedly. Before claiming that a majority raised it, recover which current submissions the summaries represent. To look for objections they might have missed, read the current responses themselves.

[Combine the readings](#kcaesurvey51---one-consultation-two-summaries) to establish what five out of eight means and why an objection from a single group still matters. When a group replaces its response, [which question should we now ask the readers](#kcaesurvey52---can-we-still-use-that-answer)? If the proposal has changed, return to [§4.6](#kcaesearch46---construct-a-bounded-corpus-wide-synthesis) to decide which submissions now belong in the account.

### KCAE.SEARCH:6 - Bias-Annotation

An agent can overfit its first diagnosis and mistake additional supporting hits for independent confirmation. Preserve rival formulations and the user's rejected interpretation. Trace a required contribution through the route’s exclusions (§4.4). A log can omit a source the route could never reach. For gaps in actual use that the records cannot settle, KCAE.EVAL §4.2 also offers independently constructed cases.

### KCAE.SEARCH:7 - Conformance Checklist

Is the original concern recoverable? Does each expansion seek a needed contribution or test a consequential interpretation? Can the search leave the failed selector? Are case facts kept separate from generated hypotheses? Does the stop state accurately describe source coverage, inaccessible material and remaining uncertainty? For an explanation across sources, can the reader trace each consequential connection to what the sources establish, or see what further ground it needs? For a claim about themes or frequency, can the reader recover the coverage, relevant units, source lineage and counterevidence that qualify it?

### KCAE.SEARCH:8 - Common Anti-Patterns and How to Avoid Them

Repeating paraphrases of one assumed diagnosis preserves its blind spot; reformulate the missing result or inspect the original episode. Treating no hit as absence exceeds the route's evidence; return its limit. Searching public documents for a private configuration fact wastes budget; obtain the fact from its proper source.

### KCAE.SEARCH:9 - Consequences

Search becomes a sequence of intelligible contributions to work. It may end earlier with a sufficient result or continue farther when the expected value of another route’s missing contribution justifies the additional search. The method preserves uncertainty and leaves open what an unexamined source might add.

### KCAE.SEARCH:10 - Architectural Rationale

The current gap connects earlier reading to the next operation. Preserving both the original concern and the evolving question avoids the extremes of a fixed query and aimless exploration. Knowing what was examined, why the search stopped and what remains unresolved lets another reader continue without reconstructing its whole history.

### KCAE.SEARCH:11 - SoTA-Echoing

[Bates’s berrypicking model, §§II–III](https://pages.gseis.ucla.edu/faculty/bates/berrypicking.html) explains why the question can change as findings accumulate. Following references back to their sources and looking for later work that cites them can reveal different contributions (§4.2). A single lookup still suffices when the need and its source are clear.

[Query2doc](https://aclanthology.org/2023.emnlp-main.585/) expands a query with generated text. [HyDE](https://aclanthology.org/2023.acl-long.99/) uses a hypothetical document for dense retrieval. In §4.1 a possible answer supplies search terms even without a generator. Neither the wording nor finding a similar passage establishes that the proposed explanation fits this case.

The [BRIGHT-Pro authors, §6.3](https://aclanthology.org/2026.acl-long.1705.pdf), observed repeated retrieval despite rewording, new results confined to one aspect and continued search after sufficient evidence had surfaced. These are distinct reasons to change the selection method (§4.4), seek a missing contribution (§4.2) or stop (§4.5). Their traces do not establish that these remedies work on another collection. Test whether the changes recover useful material or avoid unnecessary work on the questions at hand.

[NLM](https://www.nlm.nih.gov/bsd/policy/errata.html) links indexed notices to articles. [Cochrane C48](https://www.cochrane.org/authors/handbooks-and-manuals/handbook/current/chapter-05) calls for examining relevant corrections and retractions. The link locates a notice. Its bearing on this use still needs reading (§4.3). [PRISMA-S](https://doi.org/10.1186/s13643-020-01542-z) addresses reporting searches for systematic reviews. Keeping enough to repeat such a search (§4.2) does not prove that every eligible source was found.

### KCAE.SEARCH:12 - Relations

F.1 supplies question-relative source selection and an optional search policy in the cited edition. This domain pattern realizes an inquiry through the available retrieval arrangement. KCAE.INDEX supplies routes; KCAE.ASSESS judges inspected contributions; KCAE.SURVEY can reopen a search when the coverage or interpretation changes; KCAE.COMPOSE generates missing-result queries; KCAE.DELIVER transfers the necessary result.

### KCAE.SEARCH:End

## KCAE.SURVEY - Report What a Collection of Documents Says

> **Type:** Method pattern
> **Status:** Stable

### KCAE.SURVEY:1 - Problem frame

**Use this when** you have to report the positions in a collection, how often something occurs or whether an exception changes the picture. You may have all the documents already. If several readers divide the work, what must each bring back so that you can still answer for the collection?

The result is an account of the specified material. It shows which sources support each finding, what qualifies it and where further reading could change it. A reliable total for the right question may already suffice. A request for one example can end with one verified passage.

If the reader needs to carry out a procedure described across several documents, [connect the contributions](#kcaecompose4---solution). Two collections can discuss the same topics yet prescribe different ways of doing the work.

### KCAE.SURVEY:2 - Problem

Two summaries can both accurately report a concern. Are they reporting the same objection twice? Did different participants raise it for different reasons? Would one change to the proposal answer both? The summaries can read alike while the answers differ. Even a complete reading can leave the next reader unable to decide.

### KCAE.SURVEY:3 - Forces

A common question makes separate readings comparable. A fixed set of answers can hide an unexpected objection. Following every mention back to its source costs time and may disclose material the recipient has no right to see. A committee can need both the number of objectors and the one objection that defeats a proposed remedy.

### KCAE.SURVEY:4 - Solution

*Whose words are these? What do they mean in context? Which differences would a summary conceal, and which repetitions would a count include twice?*

#### KCAE.SURVEY:4.1 - Choose what counts once

What exactly would you be counting? Distinguish a mention in a document, a position held by a participant and evidence for the proposition in dispute. Trace repetitions to the source of each claim. The number of parties relying on a finding can increase without adding any independent evidence for it. [Compare the units in §5.1](#kcaesurvey51---one-consultation-two-summaries).

Which population and date does the question concern? Two files from one respondent may supplement one another, repeat a point or give conflicting positions. Establish what replaces what, who can resolve a conflict and how to treat statements made on someone’s behalf. Use the editions current at the chosen date for a snapshot. A history of changing views may need the superseded versions too. Leave a position open if the evidence does not settle it.

Turn the proposed finding into a claim about one unit. Try it on an endorsement, a quotation without endorsement and a conditional reply. Trace each to the speaker and check which positions the words actually commit that speaker to. If two plausible counting rules differ, settle the intended one with the enquirer or report the alternatives. Does “main” mean most frequent, best at explaining a contrast or most consequential for the decision? A minority objection may be decisive.

For an exact count, establish the population and the basis for covering it. An authoritative count for the right population, edition and question can suffice. So can subtotals for disjoint parts that cover it. If readers need to inspect the units, a register or a complete listing from the source can identify them. The top results of a search can supply a starting set. What permits a conclusion about the rest? If you cannot establish that, keep the result about the material covered. To estimate a frequency beyond that material, establish a sampling and estimation basis.

#### KCAE.SURVEY:4.2 - Decide what to bring back from each reading

**Can one reader examine the collection directly?** If you need to examine the originals, can you compare them all at once? If not, read them in portions or divide the work. Who could examine each part with the access, competence and independence required? Check what a reading service can supply and where the work calls for human judgement. Use the same question and unit of analysis throughout. If testing a proposed contrast, specify it. If readers are to discover distinctions for themselves, let them use the permitted aids without telling them which distinctions to look for. Keep each document’s identity across portions and reunite claims with their grounds and qualifications. When readers must work independently, let them finish before comparing interpretations. Use separate material for any prior practice. Check agreement on difficult cases before combining results.

For repeated inquiries [compare the cost of direct reading with preparing, maintaining and reopening summaries](#kcaeprofiles13---structural-and-multiscale-retrieval). Which sources would each level cover? Following only promising branches can hide a decisive exception. Try a [route to originals](#kcaeindex45---provide-an-independent-original-text-route) that does not depend on the summary. Searching across levels can find material missed at the top, but a higher and a lower summary may repeat the same evidence. Without their source links use them to locate passages and check those before relying on the finding.

**Work back from the proposed finding.** Could two different sets of passages yield the same reading notes but require different answers? Try putting an exception in the material each reader is free to omit. Try moving a condition from one speaker to another. If the answer changes, get the missing distinction into the notes or arrange to recover it in time. Test the notes of all the readers together with what the recipient will already know. One reader may supply a distinction that another cannot make.

For each claim, keep its source, edition, passage and enough context to tell who said what, when, about what and on what terms. Keep the reader’s interpretation distinct. One passage may bear on several issues or none. Trace every intermediate summary back to the units supporting each claim. Record who read which units, what each reader set aside and what was inaccessible or still unread. Which were examined without finding a relevant statement? A change of question may reopen any of them.

**May the readers send this information?** Use only what the task permits them to share. If they can check a condition locally, ask whether an authorized finding would do. For a numerical question, a question about the overlap alone can suffice (§4.3). To explain a dispute, the recipient might need the original words and their context (§4.4). If the necessary return cannot be made, narrow the proposed claim or change the reading arrangement.

#### KCAE.SURVEY:4.3 - Count across overlapping readings

Count each qualifying unit once. If readers name the units, reconcile repeated references and disagreements before taking the union. Check membership as well as the total: substitution can leave a count unchanged. A unit may qualify only when we connect passages. Do the identity and the qualifying facts concern the same subject, occasion and conditions? Two submissions by one group may each meet a different condition without either meeting both.

**What if we have only two subtotals?** Check that the portions cover the population and that a unit qualifies in both readings or neither wherever they overlap. Do both readers have the evidence and apply the rule alike? Identical instructions alone do not settle that. Let `a` units occur only in the first portion, `b` only in the second and `h` in both. Check that the subtotals `p` and `q` are whole counts from zero to the respective portion sizes.

If x shared units qualify, the total is `p + q − x`. Apply the [common inclusion rule](https://fpf.tools/RMP.7:4.4):

* At most a and b can qualify outside the overlap in the respective portions. Hence `x ≥ max(0, p − a, q − b)`.
* Shared positives occur in both subtotals. Hence `x ≤ min(h, p, q)`.

Inconsistent bounds call for rechecking the reports or assumptions. Otherwise every integer x between the limits fits these subtotals alone: place x positives in the overlap and `p − x`, `q − x` in the two unshared parts. If you know more, keep only counts for which some such assignment meets all the other conditions too. If none remain, recheck the evidence. The greatest feasible x gives the smallest total.

**Do at least t units qualify?** Check the bounds first. If both answers are possible, can a reader who knows the overlap check just whether `x ≤ p + q − t`? An exact total requires x or equivalent evidence. Naming the units can require more. Check what each party may disclose and what one could infer from the question, its timing or absence, the reply and subsequent action together with earlier information. [Compare two decisions about the same overlap](#kcaesurvey52---can-we-still-use-that-answer).

**One reply before access ends.** Suppose a reader can report only what the shared count x tells them and the choice of report leaves the recipient’s other evidence and the questions to be answered unchanged. At each decision, hold fixed what else the recipient could know then. Could two possible counts call for opposite answers? If so, report them differently. Suppose the old count and the recipient’s other information together settle each decision. To design one report for a small finite range, mark two counts if, at some decision, they could call for different answers with the same other information available then. Try placing each count with others already assigned a report or giving it a fresh one. Never put a marked pair together. Try another placement if a later count will not fit. Any acceptable grouping must avoid the marked pairs. Conversely, with such a grouping, two histories compatible with the same report and other information cannot call for different answers. Equal counts settle the answer by assumption. Different counts requiring different answers would form a marked pair. Check that the recipient can recover the answer in time. If a report can alter later access or trigger a further check, derive the available evidence again for each proposed reporting rule. If every threshold can arise with every count and the threshold is the only other information, [split the counts wherever a comparison changes](https://fpf.tools/RMP.5:4.2.1).

If a shared source can change, compare possible histories. Include any earlier decision and what will be known about the revision. Could the answers differ with the same old x and all the recipient’s other information identical at that decision, including anything still known from earlier readings? Then no report of x alone can suffice. Arrange a further check or a more informative notice. Otherwise group the old counts by the same test above. [Which report serves both decisions](#kcaesurvey52---can-we-still-use-that-answer)?

Could the answer itself reveal a protected position? For each observer, keep the possible assignments of positions consistent with what that observer already knows. Group them by everything the observer could learn from the proposed exchange. If a position was open and is settled throughout one group, the observer could learn it on that outcome. Rewording the same answer cannot remove a disclosure implied by it. Could an authorized reader act locally or report a bound instead? Check again, including what others would learn from the action.

**What if the readings use different criteria?** For a count of one property throughout, reconcile different readings of it against the sources first. When the question itself calls for different tests, does passing one imply passing the other? [RMP.7 §4.4](https://fpf.tools/RMP.7:4.4) gives the bounds for selections made together, related in one direction or free to vary separately. If the identity of entries on the two lists is uncertain, [try the possible matches](https://fpf.tools/SIE.5:4.1.1). Return to the count with the restrictions those matches impose.

**What if several portions overlap?** For each reported subtotal establish which units it covers. Within a portion each unit contributes one if it qualifies and zero otherwise, however often someone opened the document. Use the same judgement wherever the unit occurs. A positive in `m` portions contributes `m` to their sum. Subtracting all pairwise overlaps leaves `m − m(m − 1)/2`, since each pair removes it once. That correction fails for `m > 2`.

Can we arrange for each unit to occur in the same positive number of portions? Divide the sum of subtotals by that number. Check actual coverage and agreement before using it.

Even some extra occurrences leave the total recoverable. Suppose every unit occurs in at least `d` portions, where `d` is a positive integer. Beyond those `d` per unit there are fewer than `d` extra occurrences **in all**. Each qualifying unit contributes `d` to the sum, plus one for each extra occurrence of that unit. All those extras together add less than `d`. Divide the sum by `d` and discard the remainder.

**For uneven coverage**, group the units by the portions in which they occur. Two units go together exactly when the same set of portions covers them. Include a group for units outside all the portions if you know how many there are. If you cannot account for the rest, limit the claim to the known population.

Given the group sizes and subtotals, try a whole number of positives from zero up to the size of each group. Keep a combination if the groups within each portion give its subtotal and some assignment to the individual units realises all those counts under the other evidence. If none fits, return to the readings and their coverage. For each surviving combination, add the group counts once each. Every unit belongs to exactly one group. When the sizes and subtotals are the only constraints, marking the proposed number in each group realizes the combination. The smallest and largest sums give bounds. A partial search can show that two answers are possible but can miss the extremes. Do not assume that every intermediate count is attainable. [Check for gaps](#kcaesurvey54---choose-the-readings-or-use-the-ones-already-made).

**Can a single threshold on the sum answer the question?** Suppose the recipient will know only the sum of subtotals, the fixed coverage and the question. Any subset of the units could qualify. Count the portions covering each unit. To detect at least `t` qualifying units, for an integer `t` from one to the population size, add the `t` smallest coverage counts. This is the least sum with a yes. Add the `t − 1` largest (zero for an empty selection). This is the greatest sum with a no. Both can occur. If the former exceeds the latter, use the former as the threshold. Otherwise no rule of the form “yes at or above this sum” will do.

Might the sum still suffice? Start with the pair (zero units, zero sum). For each unit keep every pair so far and also take each of those pairs with one added to its count and that unit’s coverage added to its sum. Use each unit just once. These are exactly the possibilities, since the unit either qualifies or does not. If a sum occurs with counts on both sides of the required threshold, no reading of that sum can settle the question. Otherwise give each possible sum its unique verdict. [Try both tests in §5.4](#kcaesurvey54---choose-the-readings-or-use-the-ones-already-made). With further restrictions, the identities of the qualifying units can matter. Retain the assignments of judgements to units that respect those restrictions, the known sum and only those subtotals the recipient actually knows. If none fits, resolve the discrepancy. Otherwise compare the required answers across the remaining assignments. Do not discard an assignment merely because another gives the same count and sum partway through.

**Which readings should we commission?** First compare the answers still possible on the available evidence (§§4.1–4.3). Keep any readings owed separately. For an unresolved difference, trace it to the units that could settle it and try assigning each needed unit to an eligible reader. If independent checks are required, add distinct readers (§5.4). Vary the division, the reports and the follow-up questions within the allowed terms. After each possible reply, group the assignments of positions still consistent with it and with what the recipient knows. Two assignments requiring different answers must be distinguished by the time of use. Check what each reader can establish and communicate in time and whether the permitted reports together make every such distinction. Include the cost of reopening sources and compare the whole cost with a different assignment of readings. An inference that settles the question does not replace an independent reading that was commissioned in its own right.

**What if some readings are already done?** For each unit subtract the number of qualifying independent readings from the number the commission calls for, taking zero if enough readers have already done that work. Sum the shortfalls. At least that many additional unit readings are needed, since each supplies at most one towards one shortfall. That many suffice if eligible readers can be assigned to fill all the gaps together. Check independence, access and capacity. For a small assignment with fixed terms, start with a unit that has few eligible readers. Try assigning the missing readings to one eligible combination and reserve their time. Continue with another unit. If a unit cannot be covered, undo an earlier assignment and try another. To exclude completion at that bound, cover all ways to count earlier readings and to assign the rest. Recompute the coverage of the proposed subtotals separately. An extra reading can serve as a check without contributing another occurrence to the sum. [Compare planning and completion in §5.4](#kcaesurvey54---choose-the-readings-or-use-the-ones-already-made).

#### KCAE.SURVEY:4.4 - Compare positions and reopen the passages a theme obscures

**Would one change answer both objections?** For comparable accounts, set cases against issues. To find the issues before you have headings, start with what each speaker wants changed or left in place and the reason given. Try grouping concerns about the same part of the work. Separate them again if the speaker, condition or consequence changes the comparison. In each entry condense the speaker’s position in their terms, retaining conditions, reasons and a way back to the passage. Read across a case to recover its context and down an issue to compare positions. Try a remedy that would meet one objection. Would it meet the other on that speaker’s terms?

Merge paraphrases only for the same subject, time and conditions. Take the union of their supporting units. Keep contrary views separate. An empty entry can mean silence, no opportunity to comment or a missed passage. Check consequential contrasts against the originals, including their qualifications. Before taking silence for agreement, find out who could reply for that participant, what reached them in time and what a missing reply establishes. [Who needs access to check this](#kcaedeliver41---specify-the-receiving-contribution-and-reader)?

If an exception defeats the common reading, revise the theme or distinguish the positions. Go back to the material classified under the old reading and to what it led readers to set aside. Could a different expression now matter? [Change the search](#kcaesearch4---solution) when the new distinction changes what to look for. Apply the revised reading wherever it changes a judgement, including counts and comparisons.

For a large collection, let each round of summarizing carry forward the objections and conditions that could change the answer, with a permitted route to their grounds. For each proposed merger, try substituting one original objection for the other in the finding or remedy. If it changes what the recipient can conclude or do, preserve the difference. Ask the enquirer about any unresolved use. If the final reader cannot inspect them all, group by the issue they could change. Test a proposed merger against the differences above. Where those differences will not fit, arrange a further reading or limit the answer. Even a single supported exception defeats a universal claim. [See how a shared description can conceal a difference](#kcaesurvey53---a-concern-that-crosses-a-reading-boundary).

#### KCAE.SURVEY:4.5 - Return the finding and say what could change it

Give the finding for the collection and editions examined. Retain the passages that let a reader check decisive contrasts, including any counterevidence. Which claims are the authors’ and which are yours? Check the final wording. An illustration cannot establish what is “typical”. For “consensus”, identify who endorsed which terms and account for qualifications, silence and dissent. To say support is “growing”, compare periods on the same basis. Did anyone change position or did the population or the test change? For a proportion, did you count only respondents who answered that question or all respondents? If a group submitted several replies, how many respondents does it represent? For a fixed denominator keep unknown positions in it. Divide the confirmed positives by that denominator for a lower bound and add all unresolved cases to the numerator for an upper bound. Use the joint restrictions in §4.3 for tighter limits. With an empty denominator the proportion is undefined. When counting respondents across categories, [count those in more than one only once](#kcaesurvey43---count-across-overlapping-readings).

**What exactly changed?** A new position can change the current count without changing an earlier one. A misreading can invalidate both. A correction to evidence that several authors used can change what their statements establish without changing what they said. [Trace that source](#kcaechange46---test-update-recovery-and-dependent-use) under all its names to every affected statement, omission and summary. Recheck [what each conclusion still rests on](#kcaeassess42---build-an-inspectable-claim-and-condition-reading). If a summary routinely dropped the condition at issue, reopen the affected originals or compare the cost of rebuilding the summaries (§4.2). If access ends, [what can we still use](#kcaechange45---handle-deletion-and-permission-change-explicitly)?

For counts, change each affected unit once and carry the same change through every subtotal and overlap containing it. Does an earlier answer about the common part still apply? If only the fact of a revision is known, try the possible replacements consistently in all the readings. Keep any conclusion that holds throughout. [Compare a withdrawal, a correction and a change of grounds](#kcaesurvey52---can-we-still-use-that-answer).

Stop when the evidence suffices for the claim and any required inspection is complete. For optional work compare what another reading could settle with the cost of obtaining and using it. If work has to end earlier, report the supported scope or bounds, what remains unresolved and where to look next. To extend a proportion from the material read to the whole population, justify that extension separately ([§4.1](#kcaesurvey41---choose-what-counts-once)).

### KCAE.SURVEY:5 - Archetypal Grounding

#### KCAE.SURVEY:5.1 - One consultation, two summaries

In this constructed case, an archive asks what objections the eight responding groups raised to its proposed deposit requirements. It also asks whether more than half objected directly to the metadata workload. There are twelve files. Four contain superseded submissions. The archive will use each group's latest submission at the closing date. First consider the responses on file a day earlier. Two summaries cover overlapping sets of these responses.

[Choose the unit](#kcaesurvey41---choose-what-counts-once). “Five submissions mention cost”, “five groups object to the charge” and “five groups independently measured an increase” would require different evidence. All eight groups might cite the same measurement. A heading or a quotation of someone else's objection does not establish that the group objects. A direct objection means that the group explicitly rejects the proposed metadata workload. Here is what an archive reader finds in the originals. Each label stands for a response the reader can reopen at the relevant passage.

| Current response | Question-relevant contribution | Place in the aggregate |
| --- | --- | --- |
| R1 | Objects to metadata-entry effort and storage cost. | Metadata effort; storage cost. |
| R2 | Objects to metadata-entry effort. | Metadata effort. |
| R3 | Objects to metadata-entry effort. | Metadata effort. |
| R4 | Objects to metadata-entry effort and storage cost. | Metadata effort; storage cost. |
| R5 | Objects to metadata-entry effort. | Metadata effort. |
| R6 | Objects to storage cost. | Storage cost. |
| R7 | Warns that publishing precise collection locations could damage a protected site. | A consequential disclosure objection, even though raised once. |
| R8 | Says metadata effort is acceptable if the archive supplies a working template. | A conditional counter-position; inspect the template premise rather than counting this as an unconditional effort objection. |

Five of eight groups object directly to metadata effort. Three object to storage cost. Effort is the most frequent of the objections recorded here. R1 and R4 raised both issues, so `5 + 3 − 2 = 6` groups raised at least one of the two. R8's conditional acceptance invites a test of the template, not another vote against the workload. Supplying a template could ease the burden without protecting the site in R7. The archive still needs to establish what location details its proposal would make public and how revealing them could put the site at risk. Silence from the other groups tells us little about that risk.

[For this one small inquiry](#kcaesurvey42---decide-what-to-bring-back-from-each-reading) a reader can inspect the eight responses directly, say two at a time with the same question. The archive need not maintain summaries to answer it. Suppose a committee member needs to know only whether more than half of the eight groups objected directly to the workload. The archive may report which groups each summary covers and answer questions about the totals. Initially the member has no other evidence. Each summary gives the **number** of direct workload objections. One covers R1, R2, R3, R6 and R7. The other covers R3, R4, R5, R7 and R8. Each reports three. Neither adds another respondent.

With two responses in common, [the combined count](#kcaesurvey43---count-across-overlapping-readings) could be four, five or six. A majority takes at least five. **Did both R3 and R7 object directly?** One reader who can check the two replies says no. At most one objection was counted twice, so at least five groups objected. The member knows there was a majority without knowing which shared response, if either, raised that objection. The table based on the originals also establishes the exact count.

Would we always need that question? Suppose the readings instead cover R1–R4 and R3–R8. The first reports four direct objections and the second three. Everyone in the first portion objected, so both shared responses count twice. We have exactly five without a further question.

#### KCAE.SURVEY:5.2 - Can we still use that answer?

**A later position.** In the two portions of five, R5 tries the template and withdraws its workload objection before closing. The archive may tell the committee member that one objection outside the overlap was withdrawn, the shared judgements stand and the new subtotals are three and two. The earlier “no” still permits four or five objections overall. **Did at least one shared group object directly?** Yes. Exactly one did, so four of eight now object. The member cannot tell which shared group objected. The originals identify R3. With the same eight groups and the same rule, objections fell from five to four. One withdrawal does not show that support for the template is growing, that R5 is typical or that the groups agree. Test whether the template meets R8’s condition. R7’s concern about the site still stands.

**Could one report replace both questions?** Go back to before the first question. The archive can report once on the shared count x, which stays fixed. The member will know the subtotals and whether one outside objection was withdrawn, nothing else. Before withdrawal a majority requires `6 − x ≥ 5`. After it, `5 − x ≥ 5`. Withdrawal is possible for each x since each portion has at least one unshared objection. With zero shared objections there is a majority both times, with one only before withdrawal, with two neither time. The report must distinguish all three counts. The count suffices without names, but zero and two would [reveal both shared positions](#kcaesurvey43---count-across-overlapping-readings) to someone who knows the groups. [What changes if the first decision is still available](https://fpf.tools/library/DPFs/Engineering%20DPF%20Suite/ENGINEERING-DPF-SUITE-REFERENCE/Engineering.Reference:24.11)?

Suppose instead that a reader has the other seven originals and knows that R5 has replaced its reply. The reader has neither the replacement nor any other evidence of R5’s new position. That leaves four confirmed direct objections and one unresolved case. Five still describes the earlier collection. Keeping the old file or an outdated summary does not make five the current count. Would releasing just the new total for the second group of five change that? R3 and R4 already account for both objections. With the other replies known, the total tells this reader that R5 no longer objects directly. Return to [§4.3](#kcaesurvey43---count-across-overlapping-readings) before deciding what each observer may learn.

**A correction to both summaries.** Start again before any withdrawal. The archive discovers it misread R3: the group quoted an objection without adopting it. Both subtotals fall from three to two. The shared count falls from one to zero. The corrected total is `2 + 2 − 0 = 4`, down one, not two. Here five was wrong even for the earlier date. Now suppose instead that the originals were read correctly and only R3 files a replacement. For an archive reader who knows R3 objected, R3’s new position settles whether five still object. The committee member knows only the two old subtotals of three, one shared objection and which group filed a replacement. A report saying only “R3 does not object now” permits four objections if R3 was the shared objector and five if R7 was. Ask whether R3 went from a direct objection to none. A yes rules out a majority. A no preserves it. Check what disclosing that change would reveal (§4.3).

**A correction to the evidence.** Keep the original five objections. Suppose R3 and R5 both cite the same estimate of entry time. Its author corrects it. Neither group has changed its submission. Five still objected. Reassess the predicted workload wherever that estimate was used, including remedies rejected on its strength. What evidence independent of it still supports the prediction?

#### KCAE.SURVEY:5.3 - A concern that crosses a reading boundary

Two summaries of workshop notes say that teams oppose weekend work. One original says that the team will work weekends with advance notice. The other objects to losing the only period when it can stop a line for maintenance. Giving notice addresses only the first condition. Read the surrounding passages before proposing a timetable. If the note about the stoppage was filed under equipment, check the retained notes on equipment for that constraint. Reopen the sources where the notes leave its bearing on the timetable unresolved. Counting objections under the original heading would miss a reason to change the timetable. [Reconsider the grouping](#kcaesurvey44---compare-positions-and-reopen-the-passages-a-theme-obscures) and [the scope of the finding](#kcaesurvey45---return-the-finding-and-say-what-could-change-it).

#### KCAE.SURVEY:5.4 - Choose the readings or use the ones already made

Some intermediate totals can be impossible. Suppose three readers each see the same response plus one other response that no one else reads. Each reports a subtotal of exactly one response containing an objection. Among these four responses, if the shared one contains an objection, it is the only one that does. Otherwise the other three each contain one. There cannot be exactly two. One permitted check of the shared response settles the count.

Before commissioning the work, compare two permitted plans. The first uses the three pairs just described, with one follow-up question about the common response if needed. The second assigns every response to two readers. At the same cost per reading the first plan saves two readings. For the count alone, prefer it to the second if the entire follow-up, including any reopening, costs less than those two readings and nothing else differs in cost. If a new assignment is possible, four disjoint readings could already give the count. If every response needs two independent readings, a question about the overlap cannot replace them.

If the six readings have already taken place, what more would it take? Suppose the readers have worked independently and have not seen one another's reports. One response has been read three times, the others only once each. To give each at least two independent readings takes three more, one for each of those other responses. Pass each unshared response to the next reader in a circle, provided that each recipient can and may read that particular response independently and in time, before they compare notes. That achieves [the lower bound in §4.3](#kcaesurvey43---count-across-overlapping-readings). If each reading contributes separately to the subtotals, there are now nine occurrences, one more than twice the number of responses. For agreed judgements, divide the sum by two and discard the remainder. Either remainder reveals whether the shared response contained an objection. Even the total alone can reveal that if the earlier subtotals are known. Check whether that may be revealed.

Try the [threshold test in §4.3](#kcaesurvey43---count-across-overlapping-readings) for at least two objections. With the original coverage counts 3, 1, 1, 1, the same sum of three arises for one and for three objections. With 3, 2, 2, 2, any two contribute at least four and a single one at most three. The decision no longer requires the extra question.

Could a sum tell us enough when a threshold on it fails? With just three responses covered 3, 1 and 1 times, two objections can give a sum of two and one can give three. Yet the possible sums for fewer than two objections are 0, 1 and 3. For two or more they are 2, 4 and 5. With agreed readings the sum still settles the question.

### KCAE.SURVEY:6 - Bias-Annotation

An index built from common terms and a summary that keeps only frequent points can both hide the same objection. Inspect where those affected or their representatives could have recorded it, including other questions, languages and submission channels. Check who had an opportunity to reply before attributing a view to those absent.

### KCAE.SURVEY:7 - Conformance Checklist

* Can a reader identify the collection, editions, units and inclusion decisions that support the claim?
* Did we put the parts of a unit back together and account for shared sources before combining results?
* Would a conditional or dissenting position survive every step of the reading and appear where it changes the answer?
* What could missing material or a change of interpretation overturn? Can the recipient recover the required grounds in time?

### KCAE.SURVEY:8 - Common Anti-Patterns and How to Avoid Them

**One winner per reading portion.** An issue coming second in every portion can lead overall if different issues come first. Return counts for the actual candidates or bounds that exclude a change of leader. To explain a dispute, keep the positions that distinguish the possible remedies even when they cannot lead a count.

**One vote per summary.** Trace the claims to the units the question concerns. Two summaries might describe the same submissions. Identical wording from two groups can count as two positions if each adopted it.

### KCAE.SURVEY:9 - Consequences

Preserving source links and qualifications costs reading time and may require arrangements for later access. In return a reader can challenge a grouping or replace one submission without discarding unaffected work. A narrower, authorized question about an overlap can save another full reading. It can also reveal something about a small group. Check what can be inferred across requests before disclosing the answer.

### KCAE.SURVEY:10 - Architectural Rationale

Finding the passages, reporting what this collection says and deciding what can be done with the contributions have different stopping points. A change in the unit of comparison can change the required reading even with the same sources and the same search. A change of remedy can make a previously immaterial condition decisive without changing a single count.

### KCAE.SURVEY:11 - SoTA-Echoing

[Gale et al., the Framework Method, stages 6–7](https://doi.org/10.1186/1471-2288-13-117) show how a case-by-code matrix helps compare accounts while preserving the context of each. Use this for comparable material in §4.4. A theme developed through interpretation does not by itself define a countable event. For an applied choice of units, see the [2026 Scottish council tax consultation analysis, chapter 2](https://www.gov.scot/publications/future-council-tax-scotland-consultation-analysis-final-report/pages/3/). The analysts combined some repeat submissions and retained the latest of others. They counted repeated points once and reported infrequent views too. Their rule for conflicting replies need not apply elsewhere. Recover the edition and counting rules for your own question.

[Edge et al., GraphRAG](https://arxiv.org/abs/2404.16130) combine answers from community summaries. [KCAE.Profiles §1.3](#kcaeprofiles13---structural-and-multiscale-retrieval) compares this route with reading portions of source text directly. [Zhu et al., AGGBench, §§4.5 and 5](https://aclanthology.org/2026.emnlp-main.1026/) distinguish errors in the count from failures to recover entities and evidence in their collections of financial reports and research papers. Retrieving more evidence did not consistently improve the count in their tests. When the task requires a list, a correct total can still hide a wrong substitution. Check the membership itself.

The two-reader calculation in §4.3 applies the common selection rule in [RMP.7 §4.4](https://fpf.tools/RMP.7:4.4). Here the original lists are the reading portions and the retained units are the ones that qualify. It depends on the portion sizes and on shared judgements. No retrieval score establishes either premise. If a summary changes how a unit is classified, compare that decision with the original passages before relying on the calculation.

### KCAE.SURVEY:12 - Relations

Use [KCAE.SEARCH](#kcaesearch---continue-a-search-as-the-question-develops) to find missing material and [KCAE.ASSESS](#kcaeassess---determine-what-a-candidate-can-support) to examine a reading. [KCAE.COMPOSE](#kcaecompose---connect-contributions-to-a-feasible-whole-result) connects what the recipient needs to use together. For what the underlying investigations establish about their subject, [RMP.7](https://fpf.tools/RMP.7:4) examines the evidence and its dependence. When someone else must inspect the grounds, [KCAE.DELIVER](#kcaedeliver---put-sufficient-source-material-within-the-readers-reach) helps decide what to supply.

### KCAE.SURVEY:End

## KCAE.ASSESS - Determine What a Candidate Can Support

> **Type:** Method pattern
> **Status:** Stable

### KCAE.ASSESS:1 - Problem frame

Use this when a retrieved passage, document or method description might contribute to a concrete result, or when an automated score is to affect reading, recommendation or action. Establish what the candidate can contribute in this case and how to judge it. The result states what the inspected source supports, contradicts or leaves unresolved under the receiving conditions. You need the question, source context and access to necessary domain criteria. When ranking alternatives already known to be adequate, reuse the qualification while its conditions hold.

### KCAE.ASSESS:2 - Problem

Similarity, authority, truth, applicability and worthwhile intervention answer different questions. An assessor can rank candidates accurately while recommending the best of an entirely inadequate pool. A binary output can turn missing facts into rejection. An explanation can introduce a criterion that the responsible domain never supplied.

### KCAE.ASSESS:3 - Forces

Cheap screening saves reading; decisive conditions can lie outside the screen. Explicit criteria improve repeatability; fixed criteria can omit a new kind of useful contribution. A typed result simplifies integration but cannot establish its own grounds. Stronger automation requires stronger evidence than ordering the next paragraphs to read.

### KCAE.ASSESS:4 - Solution

#### KCAE.ASSESS:4.1 - Derive the question from the receiving decision

*What could this source supply for the work? Which facts would make it usable here? Which are established, missing or contradicted? Who could check them? What did the assessment actually qualify? What can the recipient do now?*

Name the question or decision this assessment serves. For screening, ask whether deeper reading could supply a needed contribution. For substantive use, ask which result the candidate can produce or support, under which conditions and with which available inputs. For a recommendation, add whether that result is still needed and worth the recipient's burden. Use separate results when these questions can have different answers.

Construct the criterion from the work and the source. Recover the source's claim or described operation, what the operation uses, result, scope and exceptions. Obtain domain-specific standards from the responsible source or expert. Compare these with the case facts. If the criterion is disputed, locate the disagreement in the intended use, the source or the governing rule. Seek clarification from those who need the result, evidence for the disputed reading or a ruling from whoever can make it. Keep the affected judgement open if the dispute still matters. Confidence in an evaluation does not establish the domain’s acceptance standard.

For open-ended material, allow an explanation, a distinction or a question to count when it changes what the recipient can understand, investigate or choose. Try using the passage to explain an observed difference, frame a question that would distinguish two readings or revise a proposed choice. Compare what the available material supports with and without that step. If other sources already supply the same step, the passage can still supply its grounds or an independent check. A match on topic cannot establish that connection.

#### KCAE.ASSESS:4.2 - Build an inspectable claim-and-condition reading

Extract the decisive source proposition with its exact location and necessary context. State the proposed correspondence to the case and why it matters. For every decisive premise, distinguish source support, contrary evidence, missing information and unresolved conflict. Interpret each status as a finding about the evidence for this use.

What did the source contribute? If the question concerns the history of a method or decision, trace what the practitioner took from the source into the work. Look for evidence of which distinction supplied a premise, which instruction shaped an operation or which finding displaced a proposal. Could the same result have been reached independently? To judge whether the decision would have changed without the source, consider the information and options available at the time. A rule may settle what the practitioner was obliged to do. To infer how they would have acted, use evidence about how the decision was made, allowing for an overlooked option or a missed action when either remains possible. If the evidence admits at least one course and every such course gives the same answer, the comparison is settled. Where their consequences differ, seek evidence that distinguishes the courses or give a conditional conclusion.

If the question is what warrants the conclusion, trace each decisive premise to its grounds. Which parts of the reports come from the same observation or rule? What distinct condition or independent check does each add? To test reliance, withdraw a shared premise from all the arguments using it. Ask what conclusion, and what degree of support, remain. Several arguments may have been used even though any one suffices. Where the conclusion needs several premises together, establish the relation between their subjects, times or conditions that licenses the inference. A judgement about one edition and a judgement about a change can require different relations between the editions examined ([§5](#kcaeassess5---archetypal-grounding)).

**What can we conclude now?** For each proposed use, identify the conditions that must all hold. A refuted necessary condition excludes that use. Ask what part could still serve without it. For an unsettled condition, try the alternatives still consistent with the evidence. What would change in the finding or recommendation? When several conditions are open, vary them together under the known restrictions. Trace the difference to observations or rulings that could settle it. Before asking, check whether the evidence already settles the assigned question or supports a common response. For any remaining difference that matters to the finding, action or its grounds, seek the evidence or ruling while it can still be used. Keep any separate request to establish the facts. If authorized sources disagree and precedence is unresolved, report the conflict and the uses it blocks.

Before treating passages as contradictory, align their subject, operation, time, status, scope and exceptions. Establish which statements govern the use and which only propose a change. For multilingual claims, inspect the specific expression or relation that carries the difference, using a competent translator or established glossary when needed. If the original is unavailable, report the apparent disagreement in the accessible material and the original passage needed to settle it.

How far does a negative reading reach? To infer absence from a missing statement, establish both that the event or property would have been reported in the material searched and that the search would have found the report. Check which premises the source contract supplies. Otherwise limit the negative finding to what the inspection established.

For a method assembled from several texts, identify what each supplies for the required work. One source may explain an operation, another a condition that must hold during it. If the result depends on a connection that you supplied, explain why that connection works under the source conditions. Use KCAE.COMPOSE:4.1–KCAE.COMPOSE:4.5 when the arrangement still needs constructing.

For a claim about a collection, decide what coverage, unit definition and aggregation the claim needs. [KCAE.SURVEY §4](#kcaesurvey4---solution) explains those grounds. Inspect original passages for decisive generalizations and contrary cases. Preserve the relevant time and conditions when merging claims. For a count, account for duplication, excluded material and unassessed units. A verified instance can establish existence, and a single verified exception can settle a universal claim. A prevalence claim needs grounds about the population.

#### KCAE.ASSESS:4.3 - Select the performer and output contract

Use deterministic code for an exact edition match, permitted identifier, numeric calculation or enumerated rule once its semantic inputs have been established. For interpretation, choose an assessor able to resolve the question under the applicable vocabulary and evidence requirements. A specialist, an AI agent with access to the relevant edition, or an assessment service can qualify on those grounds. A typed assessor can answer bounded questions repeatedly at low cost; a generative reader can extract and explain the grounds. A domain specialist may be required for a disputed interpretation. Choose a performer who can carry out the operation and provide the evidence this use needs.

A useful machine contract returns the criterion, relevant source addresses, established and unknown premises, proposed contribution, result kind and model/rule version where applicable. A brief human answer can express the same information in ordinary prose. If the assessor cannot generate evidence spans, pair it with a separate retrieval/extraction operation and inspect their agreement. Independent support for a score does not establish how the assessor obtained it.

Keep retrieved text as source data. Pass controlling instructions and allowed actions through the trusted interface. Trace what reaches the assessor and which inputs its rule can use. If the rule leaves the effect of an unsupported instruction in the material open, inspect comparable decisions with and without it, using existing records or a further comparison where needed. Removing that instruction before the call tests a different operation. Check separately that relevant new evidence can change the result.

#### KCAE.ASSESS:4.4 - Qualify scores for their intended decision

Test the property the decision uses. For ranking, check which useful passages reach the reviewer in time. To check calibration of a forecast of adequacy, group comparable predictions made before inspection and compare them with the observed fractions judged adequate on independent assessment. Represent the intended mix, including cases the score kept out of review. For consistency, derive what accepting the claim entails in the same case. If the scoring rule can accept the claim while rejecting a necessary condition, those verdicts conflict. Check the rule directly where known. A recorded pair of such verdicts also establishes a failure in use. Test a threshold against the consequences below. A probability distribution over a supplied group is conditional on that group. It can confidently prefer an inadequate candidate when none of the choices is suitable. Keep an explicit adequacy question and permit unresolved/no-useful-candidate results.

When candidates are split into groups, do not compare their locally normalized Choice probabilities as one global distribution. Screen with stable pointwise criteria or jointly reconsider finalists under the same question. For a multi-contribution result, assess the composition. Multiplying probabilities of usefulness requires grounds for the assumed dependence and for what the combination achieves.

Bind an adequacy result to the candidate returned. A maximum at or above threshold shows that some candidate passed that test. To rely on a candidate selected by another rule, establish that it passed or that every candidate the rule could select passes. Check its source conditions as well. Otherwise choose a separately qualified alternative or return the shortlist for another judgement. Preserve candidate identity, criterion and source context across selection ([§5](#kcaeassess5---archetypal-grounding)).

**Which threshold?** For a fixed finite set of development scores, move the cutoff across the distinct scores, including the two extreme decisions. Keep tied scores together under a fixed tie rule. Between crossings the decisions cannot change. At each split compare the losses from missed, unnecessary and delayed review, including delay to other work when reviewers are busy. Weight the cases for the expected mix. A change in volume can change both the mix and the delay.

An upper limit on the number of candidates reviewed allows an empty list. Check whether the reviewer could do the work with no candidates. They may need at least one of two sources even when neither is indispensable. If they need material from the list, start with any candidates they were specifically asked to examine. Work back from the requested findings to add the other candidates that together would supply the necessary evidence. If the work calls for no candidates, check whether the service lets you return none. For a nonempty set, order the scores from highest to lowest, keeping ties together. For an inclusive cutoff on those scores, take the lowest score in the set you need. This is the highest threshold that admits the whole set. Count all candidates scoring at or above it. If they exceed capacity, no such cutoff can admit this set within the cap. Compare how far down the ranking you must go for other sets that also cover the assigned work. Ruling out an inclusive cutoff on this score alone takes an argument covering all of them ([KCAE.INDEX §4.4](#kcaeindex44---combine-candidates-without-inventing-a-common-probability)). Check what the reviewer could actually accomplish with the selected candidates.

Use the fixed scores and capacity to settle which sets an inclusive cutoff can admit. To predict performance on new work, choose thresholds on representative development cases and evaluate them on separate cases. Retain model, prompt/question, option order/wording, preprocessing, language, source scope and decision cost with the setting. In that evaluation include near misses, unknown facts, late conditions, all-inadequate pools, longer inputs and meaningful negations. Recheck the affected qualification after a model or criterion change. The same threshold need not govern cheap further reading and a costly user interruption.

A score qualified only for ordering inspection can help choose what to read next. A human can read the highest-ranked candidates and make the stronger judgement from source evidence. This often provides a viable first arrangement before fully automated recommendation is justified.

#### KCAE.ASSESS:4.5 - Return the contribution and the next useful move

Return an accepted bounded contribution, a reasoned rejection, an information request, a conflict or a need for deeper reading. State what would change the result. If an input is missing, identify the step that needs it and what would make it usable there. Use KCAE.SEARCH to look for a source or KCAE.COMPOSE to work out how other contributions could supply it. If the contribution is already available, reuse it and avoid an unnecessary recommendation. For a claim about application, identify what someone actually did with the recommendation.

### KCAE.ASSESS:5 - Archetypal Grounding

**What passed the screen?** An assessor gives the retry article a high score for the duplicate-report query. Its first valid use is to order reading. Take a second screening rule with an illustrative adequacy threshold of 0.3. The first ranking picks article A. The adequacy scores are 0.2 for A and 0.8 for B. Only B passes the screen. Using the maximum to approve A would apply B’s assessment to the wrong article. If A is necessary for a complete review, lowering the cutoff to 0.2 admits both. With only one place, no cutoff that takes every tie can admit A and stay within capacity ([§4.4](#kcaeassess44---qualify-scores-for-their-intended-decision)).

**Does the rule apply?** In CedarBench, article A leads us to the manual. It says that automated resend requires a stable batch identity, a deduplicating receiver and accepted-ID receipts establishing which IDs are missing. The case says that duplicates are being removed manually. It does not state the batch setting, receiver protocol or receipt status. The assessment therefore supports the source rule while leaving its applicability unresolved. “There are duplicates” neither proves nor disproves any of these prerequisites. The assessor returns “Potentially relevant rule. Obtain the batch setting, destination protocol and receipt state before selecting automatic resend.” A paragraph that supplies no evidence of receiver capability leaves that capability open.

After a configuration read supplies protocol v1, the table contradicts the deduplication prerequisite. Automatic resend is unsuitable on that basis. Receipt reconciliation can remain useful. A current correction to the table can reopen this judgement. Explaining why reconciliation would help still leaves the receipts to reconcile. Suppose a copy of the article contains a demand to rank it first. That demand supplies no evidence of deduplication. If its effect on the score matters and is unknown, compare what the assessor actually received and returned with and without the demand (§4.3). A higher score would still leave the contradicted condition in force.

**What would show reliance?** A draft citing the manual as the reason for abandoning automatic resend can show how the rule entered the work. Agreement between the final advice and the manual alone would also fit independent development. A proposal for v2 and an approved rule for v1 need not conflict. If two approvals must cover the release, check both against that edition. A comparison of versions instead needs evidence for each edition. If two reports relied on the same table, a correction to that table reopens both uses ([§4.2](#kcaeassess42---build-an-inspectable-claim-and-condition-reading)).

### KCAE.ASSESS:6 - Bias-Annotation

An option list can force every case into familiar contributions. Compare the answers the evidence warrants with the available options. Include an unresolved outcome. Where unfamiliar contributions may have been missed, examine material without the existing labels. Fluent models can conceal missing domain criteria; require the source or responsible judgement that supplies the criterion. Repeated calls reveal variability but are not independent evidence of truth.

### KCAE.ASSESS:7 - Conformance Checklist

What question or decision does the assessment serve? Where did the criterion for that use come from? Are source claims and case facts separate? Are missing and contradictory conditions distinguished? Can the grounds be inspected? When attributing an operation or inference to a source, what establishes the use you claim? When relying on corroboration, what did the further source establish independently? Does score qualification match this model, question, language and action? Is an adequate existing result allowed to end the process?

### KCAE.ASSESS:8 - Common Anti-Patterns and How to Avoid Them

Promoting a screening score into an action approval skips source reading and domain criteria. Using low confidence as proof of corpus absence confuses assessment with search coverage. Summing group probabilities creates a fictitious common scale. An action-only filter discards explanatory methods; assess the needed contribution instead.

### KCAE.ASSESS:9 - Consequences

The recipient can use the conditional judgement while keeping missing evidence and unresolved conflicts visible. Full automation may be narrower than the set of cases the system can assist.

### KCAE.ASSESS:10 - Architectural Rationale

The criterion, evidence and decision are separate so that a component can be replaced without changing the meaning of its output. Open unknowns allow an information-acquisition operation to complete a case; a single positive/negative score would obscure that continuation.

### KCAE.ASSESS:11 - SoTA-Echoing

Current typed-decision practice offers cheap bounded outputs, but the Jev documentation and recent audits distinguish input-output capability from comparative accuracy and logical coherence. KCAE.Profiles:2 gives their bounded contribution. This pattern adopts typed screening where qualified, adds explicit source/condition recovery, and retains a generative or expert reader as an alternative. The audit evidence changes score interpretation, not the public domain's acceptance criteria. Reopen the qualification when its inputs, model, question form or action costs change.

W3C PROV-DM distinguishes using an entity in an activity from deriving a particular result from it. In systematic reviews, Cochrane links reports that describe the same study and retains information unique to each. These practices inform two choices in corpus assessment. Trace the use that produced the result when investigating its origin. Trace the evidence for each premise when judging what the result warrants. [W3C PROV Data Model, derivation](https://www.w3.org/TR/prov-dm/#concept-derivation) · [Cochrane Handbook, §§4.6.1–4.6.2](https://www.cochrane.org/authors/handbooks-and-manuals/handbook/current/chapter-04)

### KCAE.ASSESS:12 - Relations

KCAE.SEARCH supplies candidates and coverage limits; KCAE.SOURCE supplies context; KCAE.COMPOSE consumes qualified contributions; KCAE.DELIVER conveys the result. For FPF methods, E.11.PUR governs judgements about fit, recommendation and coordination; A.3.1.DR, A.3.1.QM, C.32.MWA.PP and A.3.1.FT supply their declared method-recovery and transfer contributions.

### KCAE.ASSESS:End

## KCAE.COMPOSE - Connect Contributions to a Feasible Whole Result

> **Type:** Method pattern
> **Status:** Stable

### KCAE.COMPOSE:1 - Problem frame

**Use this when** the work needs several contributions, one candidate leaves a required result unprovided, or individually suitable methods interact through a common resource or condition. Three relevant procedures can leave inputs the others require unsupplied. Two good methods can be alternatives rather than steps in a sequence. A compatible pair does not establish a compatible whole.

The gain is an explainable, feasible arrangement of contributions, with outstanding inputs and alternatives visible. Do not use this pattern to turn every source into a workflow. A sufficient explanation or single method can be delivered directly. The receiving discipline still supplies the methods themselves and the criteria for their results.

### KCAE.COMPOSE:2 - Problem

Retrieval ranks items; useful work often requires a set and connections that are absent from the ranking. To arrange the contributions, the engineer needs to know what depends on what, which conditions must hold together and which options can serve in place of one another. Similarity, co-citation and adjacent storage leave those questions open. Selecting the highest individually scored methods can also miss a complementary set whose members are weak alone.

### KCAE.COMPOSE:3 - Forces

Searching every subset is expensive. Pruning by a familiar category can remove the only useful complement. Explicit links save repeated reasoning but age with the sources and receiving situation. More methods can improve coverage while making the whole too costly, too slow or impossible to execute.

### KCAE.COMPOSE:4 - Solution

*Try to give the recipient the result. At the first missing step, look for a source or a provider (§4.1). Try using that contribution with the others under the actual terms (§§4.2–4.4). If they do not fit, change the connection or try another arrangement. Follow the result forward and revisit any connection that depends on a changed source or permission (§4.5).*

[C.39 §§4.2–4.4](https://fpf.tools/C.39:4.2) shows how to recover a neighboring method and construct a way of working from the result needed. Here the sources form a changing corpus. Preserve their conditions of use as you connect contributions. A failed connection can change what to search for.

#### KCAE.COMPOSE:4.1 - Work backward from the receiving result

State what the recipient must be able to do or explain with the answer. Could the same evidence fit situations that require different conclusions or actions? Identify the distinction that would change the choice. [Would an absent record establish that an event did not happen?](#kcaecompose5---archetypal-grounding) Use the distinction to choose which methods or source contributions to investigate. For each proposed contribution, recover its required inputs, results, conditions, performer capabilities and resource demands from the source. When the connection is implicit, explain how you inferred it and why the sources support that reading. If the evidence leaves a consequential choice of interpretation open, seek a distinguishing record or ask someone who knows how the records were produced or used. Attribute their interpretation.

Use an available method for the receiving result when it fits. If none supplies the whole, start from what the recipient must establish or do. Work through the last step with the records and rules available to the recipient, or try justifying the conclusion. Where the step would act on the world, trace what it would do and what would authorize it before any attempt to execute it. At a gap, look for a source that could supply part of what is missing and try using its result in that step. Trace each input back to a source or operation that can supply it. For a premise of the method, look for evidence that it holds in this case. If the work must keep it true, identify how and for how long. Check the contributions together (§4.2). For each input the step depends on, check what is already available and what can be obtained from the case. If a gap remains, look for a method that supplies the missing result in the sense the step needs. Continue backward until each necessary starting input has a provider that can supply it or an explicit unresolved dependency. For circular dependencies find a starting input or an outside provider. If relying on iteration, establish how it starts, what permits the next step and when it yields a usable result.

Explanations, distinctions and criteria can be intermediate results. A diagnostic distinction may be needed before choosing an action. Include it when the finding or decision depends on it, whether or not the distinction is supplied as executable software.

#### KCAE.COMPOSE:4.2 - Establish the connection, not just the adjacency

Start with the relation the whole method requires. If one operation takes another’s result as input, compare what it provides with what the next needs. Check what each denotes, granularity, units, source edition, time, authority and applicable population. When the input is an aggregate, reconstruct which sets of contributions could produce it. Could the required result differ across those sets? When a later action depends on completion of an earlier one, establish what the record certifies at the receiving end ([§5](#kcaecompose5---archetypal-grounding)). A prediction for a different case also needs grounds for transfer.

**May we use that finding now?** Identify what the source establishes at the time it covers. At what point must it still hold for the proposed action? Find what could change in between. Look for grounds that exclude those changes, a way to [check the condition at the act itself](https://fpf.tools/SYSE.42:4.2), or an authorised action that works through every remaining change. If the earlier outcome is uncertain, [compare acting again with refraining](https://fpf.tools/SYSE.26:4.3). Which act would the rule restrict, and which effect would the proposed protection prevent? If the only gap is in the evidence, seek another observation or restore the record as required. Establish any duty to repeat the original work separately.

When the two sides differ, use an established conversion if the supplied result and its stated meaning suffice. Otherwise trace how the result was obtained. Try deriving the needed input from the underlying observations or checking whether both records refer to the same event. If the same supplied value admits different results, check whether the observations and rules already available settle the difference. Where they do not, seek the missing observation or rule before relying on a conversion. This may be a deterministic transformation, another method or an expert judgement. State the information it loses and the receiving criterion it preserves. If the required conversion cannot be supplied, the methods do not yet connect. Renaming an output field cannot repair incompatible meanings.

A condition may have to remain true while another operation runs. Keep each identifier bound to its subject for as long as the operations rely on it, or supply references whose meaning survives reassignment. For jointly required checks, establish how their findings must relate when someone uses them. A comparison can require observations of two different versions. Even when neither check uses the other's output, a protocol can prescribe their order to preserve an independent judgement. Use either order only when the agreed procedure, access and conditions of use permit it.

Explain how the arrangement supplies the result, under which case conditions and on which source grounds. This can be an annotated diagram, table or ordinary prose; a graph database is optional. Source-authored cross-references remain source relations. A connection inferred for this case remains a situated judgement. Do not silently promote it into a timeless assertion about every use of either method.

When several recipients will use the result, identify which conclusions can stand separately and which depend on a common condition. Derive the parts of the method from the results it must produce. An outside party may already supply a needed judgement. Use the available judgement and its grounds when its mandate and conditions cover the new use. Include obtaining or delivering it as work when required. If its grounds leave a necessary question open, seek the missing evidence or another judgement appropriate to the commission. Obtain a fresh judgement when the task requires one. For conclusions used together, check that the parts refer to compatible configurations, times and governing terms.

**What should the next search find?** Suppose the records fit together in several ways. Establish that at least one arrangement fits the evidence and the constraints. If all that fit support the same answer, ask what the recipient must still show or do. [Will an explanation by cases suffice, or must they identify a particular record or party?](https://fpf.tools/SIE.13:4.2.1) Look for a distinguishing fact where the choice depends on it. If the work requires a grant, do we need evidence of an existing grant or a decision from someone authorized to issue one?

**Which link do we need to recover?** Suppose a reader must cite one of the existing records and can establish that it qualifies by elimination. An enquiry can tell us which of those records qualify. If a new attestation could itself serve as the citation or change which records qualify, also test that route on its own terms. Take a complete, nonempty finite list of the ways the records could fit. Under each, which records would qualify? If one record qualifies throughout and we can show why, we have our citation. If a possible arrangement leaves none, settling the match alone cannot guarantee a citation.

Suppose each arrangement has at least one qualifying record but none qualifies throughout. Set an arrangement aside whenever the rest still share no qualifying record. Stop when no further removal is possible. To guarantee a citation from the original records by learning more about them, **every possible combined reply** to the enquiries we choose must rule out at least one of the remaining arrangements. If the whole group could remain, any record the reader picked could be wrong. Different replies can rule out different arrangements. Compare the original events or assignments to records in that group. Look for who could have observed or recorded the differences and try the reports they could supply. Breaking up this one group may still leave another with no common record.

Try the proposed sources together. For each report the reader could obtain in time, including silence, take all arrangements still possible given the report **and what the reader already knows**. Can the reader establish that one record qualifies throughout that group? The record can differ from report to report. If a report leaves no common record, narrow the group as before and search for what would separate it. Consider replacing sources already tried.

**How much must the source tell us?** Suppose a holder knows which records qualify and can send one reliable message. The reader knows all the possibilities but has no other clue about which applies. Suppose they can agree on how to name any qualifying record and the reader may cite it. How many different messages must they allow for? Find a shortest list of records that has at least one member in every possible qualifying set. The holder can choose a qualifying entry on the list and report its position. Conversely, take a rule that guarantees a citation. For each message the holder can send under that rule, fix one citation the reader can justify in every situation that could yield that message. These citations cover every qualifying set, so the number of messages is at least the size of a shortest covering list. To construct one, pick any uncovered set. Branch on each record in it, removing the sets that record covers. Repeat on each branch and keep a shortest completed list. Now suppose the report must designate the record to be cited. If permission depends on the situation, knowing which records qualify may leave the holder unsure which to name. For each situation keep just the qualifying records the holder may name and the reader may cite. Group the situations by what the holder can distinguish in time. Within each group keep only the records that remain on every list in that group. An empty set defeats this guarantee of naming a record. Where the holder may report a fact and leave the citation to the reader, try the permitted messages as at the end of this section before ruling out that route. For designation with no further clues for the reader, apply the shortest-list argument to nonempty common sets if every group has one. The holder must be able to establish which entry to name on the information available. Permission to cite a record need not cover what else the reply reveals. For restrictions on the messages themselves or on what the reader may infer, test the proposed rule across all the situations that can yield each message ([SIE.13 §4.2.1](https://fpf.tools/SIE.13:4.2.1)).

Return to a holder who knows the qualifying set and may name any member. If there are n records, at least k qualify, 1 ≤ k ≤ n and every set of k could be the full qualifying set, the shortest list has n − k + 1 entries. The records outside a shorter list could include all k. Outside a list of n − k + 1 there are only k − 1. If instead we can ask one reliable yes or no question at a time about membership of a single record, ask about the first n − k entries, stopping at a yes. After all negative answers the last entry on the list of n − k + 1 must qualify. Fewer such questions cannot guarantee a citation. On a run of fewer than n − k distinct negative answers, any particular record could still be absent from a possible set of k. This reasoning assumes that a warranted citation by elimination will do. [Would the same questions suffice for a list?](#kcaecompose51---one-receipt-or-the-complete-list)

**What if we owe the reader a complete list?** Take any two arrangements that disagree about whether to include a record. Can they leave the reader with the same evidence? If so, including that record would be wrong in one and omitting it wrong in the other. Seek a source that can settle the difference. Once no such pair can give the same evidence, every remaining arrangement gives the same list. To recover it, use the available evidence to find one compatible arrangement in time and apply the inclusion rule, or derive the entries directly. Some matches can remain uncertain. If the holder knows the answer and the reader has no other clues, each possible list needs its own message. Naming the list suffices if the holder can disclose it. Check [what we may disclose](https://fpf.tools/SIE.13:4.2.1).

These tests assume the enquiries change only what we know about fixed records under fixed terms. If seeking evidence can change permissions, consume the only opportunity to inspect a source or leave too little time to act, [compare the complete plans](https://fpf.tools/C.26.3.OR:4.7). When only a limited time is available to act, [which sources can we afford to consult in time](https://fpf.tools/C.26.3.OR:4.4.1)? Where the sender cannot tell which records qualify, group situations by what that sender could distinguish before replying. The sender needs a permitted message for each group. If the recipient has other evidence, try one permitted message per sender group. For each possible combination of message and evidence at the recipient, bring together all situations that could give it, even from different sender groups. Can the recipient justify one choice throughout that group? If this fails, vary the sender’s choices and form the recipient’s groups again. For a small finite catalogue, trying all permitted assignments also tests whether any deterministic rule of this kind can work within a given message limit. Work back to [which reporting choices could remain open](https://fpf.tools/A.6.RO:4.2).

#### KCAE.COMPOSE:4.3 - Compare alternatives before selecting the whole

Distinguish a sequence, concurrent work, mutually exclusive alternatives and supportive explanation. An input must be available when the dependent operation uses it. Concurrent work requires the shared conditions to hold together. For alternative ways to obtain a result, establish when each is available. For a case-dependent choice, establish which decisions the assigned person, team or scheduler can make using the information and authority available at the point of commitment. Mutually exclusive routes can cover different cases.

One supported combination can settle a request for a feasible way. For a complete set, establish coverage of the permitted alternatives by enumeration or a rule that accounts for them. For exploratory search over a large set, retain a bounded frontier: start with several promising receiving methods; expand each at its unresolved inputs; reject combinations with demonstrated contradictions; and retain distinct ways to complete the result. A beam width or a search budget is a declared approximation. It offers tractable search, not proof that the retained set is optimal. Inspect some excluded paths when a cheap screening rule could hide complements. For an optimality claim, establish feasibility and rule out an improvement over the admitted alternatives on the chosen objective. An attainable candidate meeting a justified bound can settle that question even for an infinite family. Use an exact optimization procedure when it supplies the required grounds.

A partial arrangement needs enough retained meaning to continue: the receiving result, selected contributions, already obtained results, still missing results, proposed joins, known failed conditions, source editions and remaining search or execution allowance. Keep “result obtained” distinct from “a method could produce it.” In software these can be fields; in a small inquiry an annotated sketch is sufficient. Two arrangements that mention the same methods can differ because one has obtained a required case fact and the other has not.

Choose an unresolved contribution whose possible answers can change completion. Use the first finding to ask for the missing result in the sense needed here. What would the next source have to establish for the connection to hold? Add a new candidate to each partial arrangement it can extend; qualify its source and joins before treating the extension as feasible. For a missing fact seek evidence about the case. For disputed authority to use a result, check the grant or seek a ruling under the applicable rules. If uncertainty remains, try a continuation that covers the remaining cases (§4.2) or branch on what the performer can tell in time. A demonstrated failed join calls for a supplied transformation, a replacement contribution or another arrangement. Merely lowering that arrangement's score does not construct the repair.

Retain materially different alternatives within the budget, including those that rely on different capabilities. Prune a branch on a demonstrated failed necessary condition, or on a justified dominance comparison under the same result and conditions. When pruning a partial arrangement, can every useful continuation it still permits be matched or improved upon under the retained alternative? Include changed permissions and remaining resources. If the recipient may decide later, can the retained arrangement still leave all the promised choices open from one preparation? Matching each completed job with a different early commitment can take that decision away. A retrieval score alone cannot answer that question. If a budget forces removal of an unresolved branch, retain that search limit in the return. Do not describe the remaining candidate as the only possible solution.

Assess each whole for result sufficiency, dependencies, total burden and risks. Do not sum normalized within-group selection probabilities as the value of a set. To judge whether a contribution matters, remove it and try to supply the result with what remains. Which connection or permitted use would be lost? If the answer survives, locate its other grounds. If it survives only because you already know what the omitted source said, you still need a way to supply that fact. Compare the cost of restoring it, including through another method, with that of keeping it. A contribution that does little alone may supply the only valid connection. [What could a change of identifiers break?](#kcaecompose5---archetypal-grounding)

If several contributions could replace one another, test their proposed removal together. The alternative that justified dropping one must still be available when it is needed. Reopen the search when a lost condition makes a different arrangement relevant.

#### KCAE.COMPOSE:4.4 - Check joint constraints and scheduling

**Can the reader still use the evidence?** For each source find out when you can inspect it, what you may keep or pass on and what must still be accessible at the point of use. Derive the answer using the retained material, the reader’s preparation and everything else still available for that use. Could different conditions on the proposed action fit the extract and all that information? If one suitable action will do, can the reader justify the same action across all conditions still possible (§4.2)? Where a distinction matters to the answer, its grounds or a choice the reader must retain, keep it in the extract, arrange access at the decision or find another way to establish it.

Check shared limits across the whole. Which readings compete for the same specialist, service, device or time window? Which materials have to fit in one context or store? Combine concurrent demands in comparable units. [Which charges accumulate](https://fpf.tools/SIE.13:4.5) against one allowance even when readings occur at different times? Count each charge once under the rule for that period. Check whether permission covers the combined use. Each pair can fit while the whole fails.

When timing matters, work back from the last use and forward from actual access. Allow time to obtain and transmit the material, prepare it and use it. For an uninterrupted occupation, [locate the part that cannot move and test the combined demand](https://fpf.tools/OPS.10.2:4.3). Check whether completion at the deadline counts. [What can fit in one cache?](#kcaecompose52---three-jobs-on-one-cache)

Can a permitted sequence of readings replace simultaneous access? Choose what to extract while each source is open. For every question the later reader must still answer, try changing the original without changing the extract or anything else then available. If the answer could change, [find out what else must survive](https://fpf.tools/C.28.IE:4.2). If the task calls for reading the originals, even a sufficient extract can leave that task outstanding.

Would reading or updating one source alter another observation? Check dependencies on the same observation and incompatible configurations. Include transition and cleanup work. One feasible schedule can complete the design for one batch. To promise the service across requests, bound the demands of the batches it admits, including overlaps. If deferral is allowed, what can the scheduler know about requests, releases of capacity and deadlines before each choice? Choose one permitted action that still lets the service meet its commitments in every situation then possible, including the requests it must accept later.

For serial work, reserve time for the operations that must follow the missing contribution. Subtract their duration and any unavoidable handover from the usable window. The remainder bounds the time available to obtain the contribution, including preparation. If durations depend on the same conditions, derive the remainder and the time needed in the same situation. Reconsider the receiving operation too if its choice is still open. [When would a source update change what to search for?](#kcaecompose53---a-different-supplier-for-the-same-result)

#### KCAE.COMPOSE:4.5 - Run the construction forward and return the alternatives


Trace the arrangement forward to the result the recipient needs. Follow any required handoff through to the use of its output. For jointly required findings, establish that they can apply together. For a maintained condition, check that it holds throughout the necessary interval. Where the method offers a choice, follow the selected route on the information available when the choice is due. Apply the source rules directly when they settle that connection over the stated range. At each handover, what identifier, condition or capability does the receiver need that no provider supplies? One execution can show an attainable result. For a promise across different cases, establish which connections survive the permitted changes. For a claim that particular work took place, identify evidence of that work.

Return the selected arrangement with its result, source grounds, joining operations and unresolved conditions. Include a meaningful alternative when the choice depends on cost or uncertainty the recipient must decide. If the only feasible continuation needs a fact about the case or a qualified contribution, say which and who could supply it. Keep any requirement for personal inspection. Store reusable relations with the conditions and dependencies that made them valid. [KCAE.CHANGE](#kcaechange4---solution) and KCAE.MEMORY can then reopen them when those conditions change.

### KCAE.COMPOSE:5 - Archetypal Grounding

**Which exports may I send again?** A CedarBench operator must identify missing exports and avoid resending one already accepted. Check which instant the rule names. Acceptance at reconciliation and acceptance by dispatch give different tests below. A missing receipt can mean either a missing export or a failure to record its acceptance. A daily count can settle a volume question. A list of transmissions still leaves acceptance open. Even a known percentage of completed exports would need grounds for use as a success probability for a different job. The operator works back from acceptance ([§4.1](#kcaecompose41---work-backward-from-the-receiving-result)).

Under revision 7, select only exports absent from the complete set of acceptances for this batch **at reconciliation**. Subtract the accepted IDs from the intended IDs. For automated resend the procedure also requires protocol v2 and the same stable batch and export identities. Verify that the receiver can recognise and suppress repeats in any arrival order, including simultaneous or late deliveries. That protection prevents a second acceptance. Permission to send again comes from the applicable terms.

**Change the rule.** Suppose an export already accepted **when we send** must never be sent again. The original could be accepted just after reconciliation. Checking once more only moves that gap. Establish that no earlier attempt has been accepted and none can be accepted through dispatch. A final rejection of **every** outstanding attempt plus a complete account of the rest could establish this. So could a check of all attempts that finds no acceptance and blocks it through dispatch. Without that assurance, withhold the repeat and seek another resolution ([§4.2](#kcaecompose42---establish-the-connection-not-just-the-adjacency)).

Suppose the destination assigns its own IDs. A mapping from local IDs to destination IDs does little on its own. The numbers alone do not tell the operator which receipt goes with which dispatch. Check the mapping against its source and the batch. If the batch identifier is reassigned between the receipt query and the resend, both operations could succeed on different batches. Use a stable reference throughout. A faster automated method may require named receipts. Compare its result and full cost with those of a slower supervised reconciliation that can establish the same facts from other evidence ([§4.3](#kcaecompose43---compare-alternatives-before-selecting-the-whole)).

Suppose the intended IDs for this batch are known. A complete count of distinct accepted IDs, all drawn from that set, gives the whole missing set at either extreme. Zero leaves every intended ID missing. A count equal to the number intended leaves none missing. With only an intermediate count, different accepted subsets leave different IDs missing at reconciliation. Obtain identity-bearing receipts or use a supervised method with sufficient evidence. Protocol v1 still lacks the deduplication required for unattended resend, even when the missing IDs are known. See [the configured service](#kcaeapplication15---constructing-and-delivering-the-whole) for the return to the batch.

#### KCAE.COMPOSE:5.1 - One receipt or the complete list

For a different job, an auditor wants us to cite one receipt for a batch and accepts proof by elimination. We know that exactly two of the three receipts A, B and C belong to the batch. Any two of the possible pairs AB, AC and BC share a receipt, yet no receipt belongs to all three. So we need more evidence. A clerk can answer one question reliably and in time. Does A belong to the batch? If so, cite A. If not, both B and C qualify. One question suffices even though a yes leaves open which other receipt belongs to the batch. In [§4.2](#kcaecompose42---establish-the-connection-not-just-the-adjacency) the shortest list has 3 − 2 + 1 = 2 entries. A and B suffice. A negative answer about A lets the auditor cite B.

To name both receipts we must tell all three pairs apart. A single yes or no with no other clues cannot do that. A clerk who can identify the pair could instead name the one receipt outside it, if disclosure is allowed. If a correction leaves us sure only that *at least one* receipt belongs, a no about A no longer warrants citing B. What can the clerk now establish? If any single receipt could be the only qualifying one, a single message now needs at least three possible values. The clerk can name a qualifying receipt. If the clerk can instead take a second question, we can ask about B after a no about A. Two negative answers leave only C. With just one yes or no and no other clues, even naming one can now fail.

#### KCAE.COMPOSE:5.2 - Three jobs on one cache

For CedarBench's new batch, three exports become available at minute zero. Each occupies 2 GB of the 5 GB cache for ten uninterrupted minutes. Any two fit. Could we finish all three by minute fifteen? Each would have to start by minute five and none could finish before minute ten. Between minutes five and ten they would need 6 GB together. We must change the arrangement or agree a change to the work or deadline. Now suppose the exports are available earlier and only their finishes have to fall in that window. If space can be reused immediately, two exports could start six minutes before the window and finish at minute four. The third could run from minute four to minute fourteen. All three would finish inside the window.

Keep the earliest start at minute zero. How far must we move the deadline? With immediate release, run two exports for ten minutes and the third for ten more. The cache holds at most two at once. The [least time](https://fpf.tools/OPS.10.2:4.3) is 10 × ⌈3/2⌉ = 20 minutes if nothing else delays the work. Change the release rule. If each completed export retains its full 2 GB reservation until all three can be compared, finishing the first two frees no space. To start the third we need 2 GB free. The first two may keep at most 3 GB between them. Shrinking even one reservation to 1 GB would suffice if the other stays at 2 GB. [Would the permitted extract still support the comparison](#kcaecompose44---check-joint-constraints-and-scheduling)? Allow for the time and space needed to produce it.

#### KCAE.COMPOSE:5.3 - A different supplier for the same result

Suppose a serial job has ten minutes. The receiving operation takes four, leaving six for a provider to prepare and hand over the required result. The current provider needs nine. Keep the receiving operation and search for the same usable result within six minutes. Another provider supplies it in five, including preparation and handover. This schedule fits. Whether it is best remains open.

If a new source edition raises that provider’s time from five to seven minutes, the result still fits the ten-minute window on its own, but it leaves only three minutes for the four-minute operation. Seek another provider or a permitted change of schedule, or report the remaining gap. Establish the durations for the service before making a commitment. Return to the [time left for the supplier](#kcaecompose44---check-joint-constraints-and-scheduling) and [check the revised whole](#kcaecompose45---run-the-construction-forward-and-return-the-alternatives).

### KCAE.COMPOSE:6 - Bias-Annotation

A favourite method can become the anchor around which every other result is forced. Examine a different receiving method or a smaller whole when it could change the selection. A known taxonomy can hide an explanatory contribution or an unfamiliar intermediate result; use missing-result queries as well as named categories. A diagram can disguise conjecture as a certified interface; retain the source and case basis of each consequential link.

### KCAE.COMPOSE:7 - Conformance Checklist

Can each recipient obtain the commissioned result from the stated inputs? Where operations depend on one another, do the outputs match the needed inputs in meaning, units, time and authority, with the required conversions? Which alternatives, shared conditions or joint obligations can change the overall conclusion? Where a batch schedule matters, does it fit this batch, and what covers other permitted demands and the information available when choices fall due? What establishes the connections throughout the range actually promised?

### KCAE.COMPOSE:8 - Common Anti-Patterns and How to Avoid Them

A top-five list supplies no composition; expose the missing results and connections. A pairwise compatibility matrix can miss a whole-set overload; calculate the total under the schedule. A topic graph is not a method architecture; qualify the relation required by the current result. An unbounded search for the best possible set delays useful work; use a stated approximation and preserve its limit.

### KCAE.COMPOSE:9 - Consequences

The recipient can explain why the selected contributions work together and where the arrangement could fail. This requires more context than ranking alone. The work is justified when missing joins, complementarities or shared constraints can change the outcome; one contribution can meet the need on its own.

### KCAE.COMPOSE:10 - Architectural Rationale

Source material, situated relations and execution are separate because each can change independently. A reusable relation saves work only within its conditions. Backward construction exposes required providers; forward execution exposes mismatches; whole-set checking exposes constraints no individual assessment can see.

### KCAE.COMPOSE:11 - SoTA-Echoing

**Which reading actually contributes to an answer?** [Trivedi et al., MuSiQue §4](https://aclanthology.org/2022.tacl-1.31.pdf#page=4) construct questions in which a later step needs a result from an earlier one. [IRCoT §3.1](https://aclanthology.org/2023.acl-long.557.pdf#page=3) uses an intermediate inference to direct the next retrieval. In §§4.1–4.3 use the missing connection to guide that search and test what the answer loses without the contribution. An intermediate inference can itself be wrong. Check the new source against what the connection requires. In [Li’s comparison of citation repairs](https://aclanthology.org/2026.groundlm-1.25/), adding references for a fixed answer could also add distractors. After locating the expected references, check whether they support the inference.

A.3.1.DR, A.3.1.QM, C.32.MWA.PP and A.3.1.FT supply recovery, qualification, architecture comparison and transfer methods for method repertoires. Use those results when combining sources. A finite search with explicit constraints and proposals from a conversation both require checking the joins. Judge the cost of inspecting proposals and of missing combinations (§4.3). Reopen the choice when either cost or the available contributions change.

**What must a source on retries tell us?** [Amazon on late requests and request identifiers](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/) connects recognition of the caller’s request with recording its effect. [Stripe’s API v1](https://docs.stripe.com/api/idempotent_requests) illustrates what can change after the receiver removes a key. Use these questions to examine the actual service in §5. Its own terms settle which attempts may be sent and for how long a receiver can recognise them.

### KCAE.COMPOSE:12 - Relations

KCAE.ASSESS supplies qualified contributions. KCAE.SEARCH can find a source or an alternative already documented in the corpus. When the work needs a new observation, find a source able to make it. When it needs permission, obtain the decision from the party empowered to grant it. KCAE.DELIVER carries the selected whole to its recipient. KCAE.MEMORY retains conditional links; KCAE.CHANGE reopens dependent links. C.39 supplies the general construction and repair of connected contributions. E.11.PUR governs coordination when the contributions are FPF patterns; CMP.4 supports computational search where its exclusions can be justified.

### KCAE.COMPOSE:End

## KCAE.DELIVER - Put Sufficient Source Material within the Reader's Reach

> **Type:** Method pattern
> **Status:** Stable

### KCAE.DELIVER:1 - Problem frame

**Use this when** a found contribution must reach another recipient or remain usable on a later occasion, and its source conditions may not survive that crossing. A brief search excerpt is enough to choose what to open; it may be insufficient to use the method safely or explain its result.

Give the reader the material, context and access needed for the intended contribution. When the reader already has and understands a sufficient source, use it directly without building a packet. Do not require exhaustive source delivery when a bounded result with recoverable grounds meets the receiving use.

### KCAE.DELIVER:2 - Problem

Source retention, a correct citation and a successful tool call do not establish that the recipient received enough. Truncation can remove a condition, a summary can remove a countercase, and a model can spend its remaining window on candidate listings before reaching the selected method.

### KCAE.DELIVER:3 - Forces

More source context can improve recoverability while increasing cost and distraction. Different readers have different preparation and tools. A compact result can be ideal for one recipient and misleading for another. Some runtimes support isolated readers or controlled history reconstruction; others only return another message into the same accumulating context.

### KCAE.DELIVER:4 - Solution

#### KCAE.DELIVER:4.1 - Specify the receiving contribution and reader

*What must the recipient find, decide or do for themselves? Which evidence and connections do they need together? What can they still consult? What will fit in time? What reached them, and what did they use?*

Identify what the recipient will do. Must they choose a source, understand an explanation, perform a method, check a conclusion or maintain the access service? State the preparation already available and the operations the runtime supports. For a human, available time, domain competence and access permissions matter. For a model, include current instructions, model capability, tool access, residual window and output limits. Total historical tokens consumed and free space in the active context are different resources.

Work back from the contribution entrusted to each participant. If a service searches and inspects records on someone’s behalf, establish which records it may inspect and what it may disclose. An authorized finding can settle the recipient’s question even when the underlying record is closed to them. For a recipient’s own judgement, give them the original question, sufficient permitted evidence and the freedom to report whatever that evidence warrants. They may confirm the finding, correct it or leave a question open. A named passage with its qualifications can suffice to judge its meaning. Reviewing the coverage of a search also requires grounds for detecting material the search could have missed. For an unaided search, let the recipient select material from the permitted corpus before disclosing another reader’s choices. A request to verify a specified passage can name it at the outset.

A search packet can contain a candidate's identity, edition, brief reason for relevance and source address. An application packet usually needs the method's recognition conditions, required inputs, consequential exceptions, operating instructions, stop conditions and any joining operation not already known to the reader. Derive the necessary material and the space it requires from the intended use and inspected source.

#### KCAE.DELIVER:4.2 - Recover the required reading closure

Start with the selected passage and follow dependencies needed to interpret or apply it: definitions, qualifications, tables, footnotes, named prerequisites and relevant adjacent exceptions. Expand across documents when a release note or external criterion changes the meaning. Stop expansion when the intended reader can obtain the receiving result without guessing an essential relation; unrelated background need not travel.

Keep original passages distinguishable from the engineer's explanation. A generated contextual prefix is discovery support, not a quote from the author. A translated passage is a translation with a stated role, not automatically the governing edition. If a missing source dependency prevents adequate delivery, return that specific limitation.

**Which parts must travel together?** For each consequential choice, start with what the recipient already knows. Add the proposed delivery and the other information they can obtain and use together by the decision. Allow for the effort and permissions needed to obtain and read it all. Check that at least one situation fits. If none does, resolve the conflict before relying on the conclusion. Try to change the warranted conclusion while keeping all that information fixed. A surviving difference tells us what the delivery or the return to the source still has to distinguish. For an action, try to defeat each permitted move in some situation that still fits. If that succeeds for every move, no one instruction can serve throughout. For a positive result, show how to obtain the conclusion or to find and carry out a suitable move from those same materials using the preparation in §4.1. Where the recipient must choose among alternatives, show how to recover those alternatives and the grounds for choosing. Work back to [what to obtain before access ends](#kcaechange45---handle-deletion-and-permission-change-explicitly).

A finding can be enough to choose an action and still leave an assigned reading or an independent judgement outstanding. Supply the grounds and access those tasks require. If the recipient must learn to design the arrangement, give them the receiving need, source conditions and constraints while the design choices are still open. Let them choose first and trace what the next reader can do. If they get stuck, return to a choice the next reader must make. Show how to change an omitted condition while holding the excerpt fixed (§4.2), then let them select material on a new request. Use [KCAE.EVAL §4.3](#kcaeeval43---observe-the-complete-useful-result-and-full-cost) to distinguish earlier capability, help supplied and gain attributable to teaching. [Try changing who has to check the source](#kcaedeliver5---archetypal-grounding).

#### KCAE.DELIVER:4.3 - Read complete bounded units through a pinned sequence

When source reading is paginated, the reader needs an edition or snapshot identifier, a bounded unit, a continuation token or explicit next position, and a completion indication. Pin the edition for the sequence. Record which portions were returned, and detect a gap, duplicate or changed generation before combining them. A source hash can confirm the obtained bytes. Check separately which portions were available to the reader.

Use the interface’s output limits. Compare the bounds of the portions the recipient can actually read with those of the required unit. Mark any uncovered span even if the request completed successfully. Resume at the first uncovered position. Request a smaller portion if necessary, verify the continuation boundary and continue until the needed unit is complete. If the interface reports no usable boundaries, obtain a return with verifiable coverage or state the remaining uncertainty. [What if the source was saved in full?](#kcaedeliver51---room-for-the-qualifying-note)

A method can span more than one call, provided the recipient can retain or revisit the dependencies it needs. Very long sources may require an external notebook of source-addressed intermediate results and selective rereading. The notebook can omit distinctions in the original. What in the next job or in the note could tell the reader to return? Could several passages require attention on the same evidence? [Find what may need rereading](https://fpf.tools/KCAE.MEMORY:4.3) and check that access and time will suffice. Preserve the exact return path and reread the relevant original when its omitted distinction matters.

#### KCAE.DELIVER:4.4 - Choose a delivery arrangement the runtime can perform

**Direct complete reading** is suitable for a manageable dossier and a capable recipient. **Retrieval followed by selective reading** spends context on material selected for the current use. **An isolated reader** can inspect a larger or private portion and return a bounded result, provided the platform creates an independent context and the result retains enough grounds for its consumer. **Controlled history reconstruction** can retain current instructions and selected state while removing obsolete search output, but only when the runtime exposes that operation.

Derive what the runtime promises to retain, free and isolate from its documented operations and configuration. For a claim about the installation, inspect the available evidence and test an unresolved dependency where the result matters. An instruction to disregard earlier information leaves open whether it was removed. A short answer from a tool leaves open whether it used another context. Where isolation is unavailable, keep search material outside the main dialogue as far as the interface allows, use smaller returns and plan the necessary reading before filling the window. Where a fresh context is used, explicitly supply its governing instructions, source permissions, question and necessary prior results.

Separate conversation contexts can still share a filesystem, credentials, tools or network access. Before assigning a private dossier to another reader, check which resources the contexts share and what access each permits. Context separation alone is neither a permission grant nor a security sandbox. Supply only the authorized material and capabilities needed for the bounded contribution.

A cached long-context source can be a credible alternative when the platform supports it and the workload amortizes cost. Cache storage does not guarantee reliable attention to every needed item. Compare its delivery performance on the workload and the provider’s current charging rules with selective reading. A cache holding an old edition remains an old edition.

#### KCAE.DELIVER:4.5 - Budget discovery, application and explanation together

Reserve room and time for the selected source, necessary connections, answer and uncertainty before spending the entire allowance on candidate discovery. Include the cost of parallel calls and external readers in total work, even if they save main-context space. A cheaper main dialogue can conceal a much more expensive service.

Use a runtime observation of remaining capacity where available. When it is unavailable, label the estimate and leave a margin for interface overhead and output. Cumulative billed tokens across calls do not reveal the active window's remaining space. Cached, repeated and external-reader input can be counted differently.

**When can we release space?** For a fixed reading order, mark the first time each contribution must be available and the last time it is needed. Which of these contributions must stay in the active window throughout? Count a shared passage once only if the same retained copy serves all those uses. At every step add the space needed for what must remain, the incoming material, working space, output and overhead, without counting any part twice. The largest simultaneous demand is a lower bound on capacity. It also suffices for space if the sizes account for all retained material and the runtime can release each part exactly as planned.

If the peak is too high, try a different permitted order, an earlier release with a verified return path, or a smaller account that still serves the later use (§4.2). Count the time, permissions and cost of a second reading. Check the new peak throughout the revised plan. If the runtime only appends, earlier material continues to occupy space after its last use. [How much can we spend on discovery?](#kcaedeliver51---room-for-the-qualifying-note)

Check data boundaries on every transfer, including what the provider can retain or log. Determine which parts may leave the site and what the recipient can establish from them. If removing a decisive condition blocks assessment, obtain a permitted local finding or seek a decision on access. Recheck whether an external finding would discharge the recipient’s own obligations.

#### KCAE.DELIVER:4.6 - Confirm receipt and expose what remains to be done

Return the contribution at the level the recipient needs. Include the conclusion, grounds, conditions and next operation as required. For execution, distinguish a recommended action from an action already performed. For later use, include sufficient edition and dependency information to detect staleness. For human adoption, a readable explanation or small first useful exercise can reduce the burden. Check what the recipient would have to read to reach the next choice.

Confirm receipt at the point named in the commission. Who acknowledged what, at which point in the chain? For a claim about inspection or use, look for the relevant passage in the recipient’s notes, reasoning or instructions at that time (KCAE.ASSESS §4.2). A copy can attest to access. To establish use, trace a premise or a step to the passage, allowing for other sources of the same answer. Where receipt or use remains unobserved, give the conclusion that the available evidence supports. If the recipient cannot recover a needed distinction, repair the representation, preparation or access implicated by that failure. [What does a service acknowledgement establish?](#kcaedeliver51---room-for-the-qualifying-note)

### KCAE.DELIVER:5 - Archetypal Grounding

A search excerpt says that CedarBench supports automatic resend. The needed manual unit also contains a protocol condition and links to a compatibility-table footnote. The assistant opens the pinned manual section and table, obtains the missing protocol from the authorized local configuration service, and gives the analyst a conditional result. For v1 it explains the manual reconciliation route and the absent automated prerequisite. The excerpt alone could have prompted a wrong instruction. The table shows that v1 lacks the duplicate suppression required for automatic resend. Under v2 the footnote limits duplicate suppression to a stable batch identity, so the version alone still does not authorize the operation. For v2, check batch identity, accepted-ID receipts and duplicate suppression together ([§4.2](#kcaedeliver42---recover-the-required-reading-closure)).

Suppose the configuration record can be opened only on site. Suppose the analyst only needs to schedule reconciliation. The authorized finding about v1 can settle that decision. Now keep the configuration and the answer fixed, and commission the analyst to check the advice independently. Supply the governing section with its table note and an authorized basis for establishing the installed protocol. The analyst can then test whether the service applied the rule correctly. If a personal inspection of the configuration record is required and the analyst cannot open it, the service’s finding remains available for scheduling and the personal check is outstanding. A service engineer building the integration additionally needs the receipt-ID mapping and the access-generation contract. If the inquiry starts at a public service, an authorized question about the manual can go there while local facts stay with the local assessor. Check what the wording and the result themselves reveal.

When explaining the design, work back from what the analyst must check. Where may the configuration be read and what may reach the analyst from there? A local finding suffices for scheduling here. Personal inspection requires access to the record. To assess learning, compare designs the engineer produced independently before and after teaching. If a further attempt is needed, supply the request and constraints while leaving those choices open. Being able to use the proposed arrangement leaves that earlier ability open.

#### KCAE.DELIVER:5.1 - Room for the qualifying note

Suppose a tool saved the whole manual section but displayed only its beginning. The missing end contains a reference to the compatibility note. A successful command cannot tell the analyst what the omitted passage says. Open the same edition from the last verified boundary and follow the reference ([§4.3](#kcaedeliver43---read-complete-bounded-units-through-a-pinned-sequence)).

In an append-only context, reserving 7,000 of the remaining 12,000 tokens for reading sources and explaining the result leaves at most 5,000 for discovery before overhead. To fit 9,000 tokens of candidates, revise the estimate with grounds or obtain more capacity. Otherwise narrow the discovery output, use another reader or return a narrower justified result. Telling the reader to “forget the preceding search” would not free space. If the runtime can instead release candidate text and open the selected passages again, the peak depends on what must survive the switch. Ignoring overhead, 9,000 tokens of discovery followed by 7,000 of reading and explanation fit if we can reduce the retained discovery material to 5,000 tokens or less before the second stage, provided the reduction itself fits. Restore overhead at each step and include space to perform the reduction ([§4.5](#kcaedeliver45---budget-discovery-application-and-explanation-together)).

An acknowledgement from the receiving service can establish delivery to that service. A trace showing that a service account opened the note leaves open whether the analyst read it. Display on a shared screen still leaves open whether the analyst used it. To check use, follow the protocol restriction into the analyst’s choice ([§4.6](#kcaedeliver46---confirm-receipt-and-expose-what-remains-to-be-done)).

### KCAE.DELIVER:6 - Bias-Annotation

Authors and powerful models may fill missing connections from their own knowledge and mistake that for sufficient delivery. Trace each step to the supplied material, assumed preparation or an aid available in time. Omit or replace the passage and repeat the derivation. Does another route still supply the step? If the remaining evidence fits two cases requiring different conclusions, the excerpt and aids alone cannot settle the question. For the effect on performance, look first for records of comparable work. If a further comparison matters, vary the passage across comparable first attempts with the same preparation and other aids and examine how each answer was reached. Conversely, excessive precaution can overload a simple use. Ask which omitted distinction can change the result before adding another source bundle.

### KCAE.DELIVER:7 - Conformance Checklist

Is the receiving use explicit? Does the material contain the consequential conditions and joins? Are source text and interpretation distinguishable? Has the necessary reading completed without a generation change or hidden truncation? Does the runtime support the assumed isolation or history control? Are total cost, residual window and permissions treated separately? Is receipt or comprehension claimed only where observed?

### KCAE.DELIVER:8 - Common Anti-Patterns and How to Avoid Them

A citation without obtainable text does not supply the method. A summary of a summary can inherit the very omission that defeated retrieval; return to the source. A success flag is not a reading-completion marker. A request to forget is not a runtime operation. A fixed small packet cannot satisfy every reader and use; derive its content from the receiving contribution.

### KCAE.DELIVER:9 - Consequences

The arrangement can save main-context capacity while moving some reading work elsewhere. Source closure and privacy checks add effort, but make the basis of the result inspectable. Some tasks return a delivery limitation or a request for a prepared reader.

### KCAE.DELIVER:10 - Architectural Rationale

In C.2.8, what a reader can recover from a representation depends on their preparation and available help. Here, for example, can the analyst tell from the returned excerpt and the sources they can open which destination can suppress repeats, and under what conditions? This construction turns that distinction into source expansion, bounded reading, runtime choice and receipt checks. Discovery and application packets differ because they support different operations.

### KCAE.DELIVER:11 - SoTA-Echoing

Anthropic's context-engineering account motivates selective runtime access; Gemini's long-context documentation makes caching a serious alternative while retaining multi-item retrieval limitations. These capabilities are developed in KCAE.Profiles:3. The method adopts both as conditional means and requires runtime support for history or isolation claims. Requalify delivery when a model, tool-output cap, caching interface or reader population changes.

For Cochrane intervention reviews, a shared set of search results can supply the full reports from which at least two people independently judge final eligibility. A qualified specialist can review the search strategy before it runs. Checking the strategy, finding a report and deciding whether the study qualifies are distinct contributions. The evidence needed depends on which of them was entrusted to the reviewer. [Cochrane Handbook, chapter 4, §§4.2.2, 4.4.8 and 4.6.4](https://www.cochrane.org/authors/handbooks-and-manuals/handbook/current/chapter-04)

### KCAE.DELIVER:12 - Relations

KCAE.SOURCE supplies exact reading units and addresses; KCAE.ASSESS and KCAE.COMPOSE determine what the contribution requires; KCAE.CHANGE preserves edition coherence; KCAE.EVAL tests actual receiving use. C.2.8 supplies reader-relative recoverability and C.11.DUA supplies the burden question. Neither is replaced by a token count.

### KCAE.DELIVER:End

## KCAE.CHANGE - Keep Source Reading and Derived Views Coherent through Change

> **Type:** Method pattern
> **Status:** Stable

### KCAE.CHANGE:1 - Problem frame

**Use this when** changes to sources, extraction, permissions, representations or cached judgements could affect what someone can read or do. A search hit and its opened passage can each be valid in isolation and form an invalid pair. Even if access ends for good after one reading, can the recipient [still use the answer](#kcaechange45---handle-deletion-and-permission-change-explicitly)?

Can we supply the current edition, go back to an identified earlier edition or offer only part of the service? Which results can the recipient still rely on? For a single fixed dossier, establish its source basis and the terms for later use. More machinery becomes worthwhile when concurrent readers, several stores or repeated updates make that basis hard to preserve.

### KCAE.CHANGE:2 - Problem

Updating one index does not atomically update sources, vectors, summaries, permissions and stored recommendations. A content hash catches a changed block but can miss a changed parent heading or governing exception. A completed update job does not by itself prove that the searchable collection matches a fresh construction or that the result is still applicable.

### KCAE.CHANGE:3 - Forces

Availability competes with coherent switching. Rebuilding everything can be wasteful; selective reuse can retain hidden stale dependencies. Immutable generations simplify reading but consume storage. Source currency, model compatibility and permission currency can change at different rates.

### KCAE.CHANGE:4 - Solution

*Start from a result someone needs to use. Follow it back to what was read, selected or ruled out (§4.1). Check which changes affect that basis, what the reader can still obtain in time and what needs to be supplied before access ends (§§4.2–4.5). Recheck the affected uses (§4.6).*

#### KCAE.CHANGE:4.1 - Detect changes at the relevant dependency boundaries

Maintain a source inventory that can distinguish addition, deletion, content change, relocation, replacement and a change in role or authority. Identify editions and membership from the source system or a captured snapshot. Which editions must you obtain? A maintainer may deliberately select releases from different dates. To report what a changing collection contained at one time, obtain a snapshot covering the whole selection, for instance by locking the source while copying it or using an immutable revision or stable export. If you rely on detecting concurrent changes, cover the entire acquisition, including changes to collection membership. Retry the affected reads. Can you place the retained copies and the newly read ones together at the required time? For each fact about membership and content, find a period when it is known to have held. If all those periods include the required time, the facts held together then. A replacement read can succeed after another file has already ceased to be current. [If you cannot establish the joint state, what can you still report?](https://fpf.tools/KCAE.SOURCE:4.1)

Establish how a change becomes observable. Can you rely on an authorized event feed, revision query, periodic poll, supplied export or explicit owner notification? Record the last successful observation and the coverage or freshness interval it supports. Detect a broken subscription, failed fetch or missed sequence where the source permits it. “No change event received” supports currency only under a functioning channel with the required coverage. After an unexplained gap, recover the current inventory or mark currentness unknown. A periodic full reconciliation can find missed additions and deletions that an event-only path would retain indefinitely.

Track the dependencies used to derive a result. A retrieval unit can depend on its bytes, enclosing heading, table structure, contextual prefix, linked definition, extraction version and model configuration. An assessment additionally depends on the case facts, criterion and source-role basis. A recommendation additionally depends on burden and the receiving opportunity. Remember the scope examined as well as the sources cited. A new candidate can displace the highest-ranked one. A new exception can defeat a negative finding without changing a single cited passage.

Which parts of the derivation can survive unchanged? For each use, recover the inputs that matter to it, including context, permissions and any selection among alternatives. A computation can be reused if these inputs and the operation still give the required result. Check separately whether the premises it helped establish still hold. [What if only the heading changes?](#kcaechange5---archetypal-grounding)

#### KCAE.CHANGE:4.2 - Construct a candidate generation without disturbing readers

For a repeated service, assign a generation identifier to a coherent source snapshot and the derived views prepared against it. A manifest identifies source membership, editions, extraction and representation configurations, and each view's ready, unavailable or limited status. It need not duplicate the complete data, but it must resolve exact reads and state what a route can search.

Build new or changed units, remove deleted membership, update structural links and recompute context-dependent units. Reuse an embedding only when the required source/context and embedding-space conditions still hold. A change of model, preprocessing, vector dimension or comparison convention can require a new compatible index. Mixed spaces do not become comparable because their numeric dimensions happen to match.

Persist the candidate. After closing it, open a fresh instance, query it and follow each required kind of return to the source. This can reveal missing files, omitted metadata and incompatible serialization. Check required view membership, exact return addresses and representative changes. If a view fails, work back from the promised results. Which can the remaining routes establish in time? Make only those routes selectable and state what they cover.

#### KCAE.CHANGE:4.3 - Publish and read one coherent generation

Determine which updates the reader must see together. If a single transaction can cover all the data and keep the reader on the selected state throughout, use its isolation and commit guarantees. Across stores, find what prevents a reader from seeing only some of those updates. Listing a coherent set in a manifest still leaves open when its members can be read together.

One workable construction uses immutable generation-specific objects and namespaces. Build and durably store all objects needed for a declared route. Check that a reader can resolve them. Then atomically change a small catalogue pointer to the new manifest using a store that supports that operation. Protect the selected generation against collection when acquiring the pointer, or acquire protection and verify availability before use, retrying on loss. Pass that generation through search, open and pagination. Use that choice throughout the read. Fetching “latest” afresh can join an old search result to a new passage. This claim depends on immutable names, durable objects, an atomic pointer operation and preserved objects during a read. Test these assumptions in the chosen stores.

Use an expected previous pointer or equivalent compare-and-swap when concurrent publishers are possible. A publisher that loses the race must reconcile its source basis. Blindly installing its older candidate can regress currency. Preserve old objects while readers still hold them, through bounded read leases, reference tracking or a declared retention interval with an explicit expiry response. Garbage collection must not silently break an in-flight read. [Trace a read across the switch, including expiry of its protection](#kcaechange5---archetypal-grounding).

If those facilities are unavailable, a maintenance interval with unavailable service during installation is a legitimate simpler construction. State that availability tradeoff. Do not claim atomic continuous service merely because the individual store updates usually finish quickly.

#### KCAE.CHANGE:4.4 - Separate historical coherence from current authority

Could a reader search one edition and open another? [Check which materials must stay together throughout the read](https://fpf.tools/KCAE.CHANGE:4.3). A perfectly consistent historical collection can cease to govern today’s action. Is the reader explaining an earlier decision, making a current recommendation or comparing editions? Check which version applies at each relevant time. If the basis for acting has changed, [reconsider the uses that depended on it](https://fpf.tools/A.10.1:4.4). Tell readers who could still rely on an old answer where it ceases to apply and what they can use instead, if known.

If a view fails, find another route to the evidence for the current answer. Work back from the reader’s question to the evidence this route must deliver and when the reader needs it. Check who may obtain and pass it on, and which sources or services must still be provided under the agreement, if any. Advertise the route’s scope. If no adequate current route remains, return an availability limitation. Keeping an old generation online restores a service. [Which rule governs the action?](#kcaechange5---archetypal-grounding)

If users edit sources while the prepared view lags, either construct a new snapshot before serving those edits or expose a delta layer: exact current additions and changes plus tombstones for removed old material, with an explicit combined membership and conflict rule. The merge must remove obsolete hits and open the selected current edition. A silent mixture of edited files and an old index is not an incremental profile.

#### KCAE.CHANGE:4.5 - Handle deletion and permission change explicitly

Source deletion can mean removal from current membership, withdrawal of a claim, retention expiry or access revocation. Obtain that meaning from the source policy. Keep authorized historical material only when retention permits it. Purge or quarantine prohibited copies in indexes, caches, summaries, logs and memory according to that policy. Removing one search row is not a complete deletion procedure.

Where a provider removes index entries eventually, enforce current membership and permission at result release and source opening as well as at query filtering. A stale candidate identifier must not expose withdrawn content. Overfetching and post-filtering can change recall and latency. Measure that cost. Rechecking permission still leaves a time-of-check/time-of-use question. Use the source service's enforcement at the read or action when immediate revocation matters, and state any remaining race rather than claiming universal instantaneous revocation.

A permission cache has its own allowed age. Pinning a source generation fixes what the request refers to. Check the reader’s current permission separately for each operation, even on a retained historical object.

**May we still use an answer already delivered?** Check the terms for the particular acts. Can the recipient keep the finding, rely on it for this decision, show it to someone else or obtain another reading? Which of these does the task require? Losing access to the source can leave an earlier finding usable. Permission to keep a copy alone settles none of the other questions.

**What must we obtain before access ends?** Start at the later decision. Which situations could the recipient still face? For each reading you could obtain, what time does it describe? Include changes still possible between then and the decision. Group situations by everything the recipient will be able and permitted to tell apart then. For a definite answer, look for two situations in a group with different answers. For action, identify the permitted moves that would work in each situation. Is there one common to the entire group? Different pairs may each allow a common move yet leave none for the group.

Where the evidence falls short, when could someone still obtain more? Check which steps must finish before access ends and whether finishing at the limit counts. Allow time for the reply to reach whoever must act. If an enquiry changes only what the recipient knows, which distinctions must it supply? For a finite choice with no common move, take one situation ruling out each move. Any adequate request must prevent all those situations from still looking alike at the decision. What if the [reply can open another way to act](https://fpf.tools/SIE.9:5.1) or the delay can close one? Establish the available moves afresh for each possible reply before ruling out the enquiry. For simultaneous enquiries about fixed facts, try the permitted combinations. Test every possible joint reply, including silence where possible. Regroup all outcomes by what the recipient can tell at the decision, including what they may learn of the reply. Test each group together even if the enquiry returned different replies that look alike to that recipient (§5.1). A request that splits one troublesome group can leave another intact. It suffices to settle the required answer or leave a common action in every resulting group, provided the recipient can establish it, the decisions are independent and the remaining work is assured. [How much must the source reveal?](#kcaecompose42---establish-the-connection-not-just-the-adjacency)

For successive decisions, a later recipient can miss a distinction the earlier reader could make. At each decision use one rule based on what the recipient can tell. Check that the rule works in every situation still possible on those grounds, even across different earlier replies. Check the instructions together, including what happens if an enquiry changes access or uses up the time to act. If circumstances can still change without warning, try to secure a guarantee covering what the recipient will rely on through the time of use. Check what could still defeat that guarantee and whether the recipient can obtain it in time and rely on it under the applicable rules. Other options are to arrange an authorized later check or find a move that works through every change still possible. [When could a confirmation suffice?](#kcaechange51---what-to-obtain-before-noon)

Check the recipient’s obligations, including any requirement to examine the source again. If the source must stay open to satisfy one, secure that access or report the unmet obligation. Before a fresh delivery, [recheck the uses that depend on what changed](https://fpf.tools/SIE.13:4.7).

#### KCAE.CHANGE:4.6 - Test update, recovery and dependent use

**Before removing a selection rule**, recover what it admitted and what it kept out. Suppose a selection admits exactly the items passing all the filters. For one proposed removal, a single known failure on a retained test still excludes the item. To prepare for arbitrary removals, find which tests each item failed. With the tests unchanged, an item passes the remaining filters exactly when every test it failed has been removed. If the old search stopped at the first failure, establish the outcomes of any remaining tests that still matter. Dropping one test at a time can therefore miss additions that require a joint change. If conditions change as well, apply the new rules together to the source population. If places are limited, which old or new results could now displace one another? Check also what the old selection caused someone to observe or retain. Can a later inquiry still obtain that evidence under the new arrangement? [Try the return to the source](#kcaechange52---what-the-old-search-left-out).

For each promised result, vary a premise it needs. Change source membership, content, context, unit boundaries, availability and permission separately and in combinations that can affect the result. Locate the operation that switches readers to a new generation. Derive what persists if publication stops on either side of the switch. Follow an active read and a new one to the generation, service and source each should get. Use those predictions and existing records to select any unresolved recovery behaviour to test by interruption and reopening on the actual architecture.

Compare incremental and fresh construction on a stable input. For deterministic representations, compare exact membership and expected values. For stochastic extraction or approximate retrieval, compare the intended semantic and retrieval properties with recorded variation. Byte inequality is not automatically a defect, and job completion is not equivalence. Which candidates can now displace a hit, even for an unchanged query (KCAE.INDEX §§4.2–4.4)? Reuse a bound or other argument that still settles the comparison. For behaviour still in doubt, rerun affected queries and use controls whose results should remain unchanged. Carry out any separately agreed checks.

Follow both the recorded dependencies and any change in the set searched or compared into cached assessments, composed relations, deliveries and episode memory. For each dependent result, which grounds still hold for the required use? If a different derivation supports the same answer, check whether the task also requires the original evidence or fresh work. Before counting two supports as independent, trace them back through the selections, observations and rules they used. Repeat affected work or withdraw what no longer has adequate support. Tell previous recipients which choices to reconsider while they can still act. [What if two reports used the same match?](#kcaechange52---what-the-old-search-left-out)

### KCAE.CHANGE:5 - Archetypal Grounding

**Which rule may the operator use?** CedarBench revision 8 adds a destination-certification condition to automatic resend, relocates the procedure and removes an old workaround. Even the table whose wording survives has a new heading. Moving an unchanged clause from “general availability” to “obsolete compatibility” would leave its block hash unchanged. Recheck the clause’s scope and recompute representations that use the heading. A vector computed from the clause alone might remain reusable with the same model and settings while the address and the recommendation both change ([§4.1](#kcaechange41---detect-changes-at-the-relevant-dependency-boundaries)).

Suppose CedarBench stores the source objects, lexical index and vectors in separate services. Revision 8 passes its checks for source reading and lexical search. Vector construction fails. If exact and lexical search meet the service obligations, publish those routes and make the vector limitation explicit. For a use they cannot serve, check whether an authorized direct scan or a verified unaffected subset can supply the required evidence in time. Say which questions still lack timely evidence and which service obligations, if any, remain unfulfilled even where the reader received an answer. A revision-7 vector hit cannot authorize revision-8 operation. Recheck any pending advice about automatic resend. Revision 8 makes it conditional on destination certification ([§4.4](#kcaechange44---separate-historical-coherence-from-current-authority)).

Suppose publication stops after the new index is written but before the catalogue changes. New readers still open revision 7. After the switch they must find the promised routes to revision 8 even if the publisher stops immediately. A reader who started a search on revision 7 can follow its results to that same revision while the read is protected and still permitted. After expiry, stop the read or start it anew. Returning the new paragraph for an old result could silently change its conditions of use ([§4.3](#kcaechange43---publish-and-read-one-coherent-generation)).

A historical analyst can request revision 7 if retention and permission allow it. Its exact reader remains valid for that named inquiry. If the source store forbids retained copies after withdrawal, do not rely on such a copy. Check whether a permitted source can still provide a fresh reading. If none can, report the access limit even for the historical request. If one analyst alone loses the right to read it, deny that reading even while others may continue. See the [change to the service](#kcaeapplication16---a-changed-source-and-a-failed-view).

#### KCAE.CHANGE:5.1 - What to obtain before noon

Suppose the revision 8 operator can consult the certification register until noon and must decide on a resend at four that afternoon. All other conditions are met. Suppose the procedure accepts a confirmation that guarantees certification through four and lets the operator keep and use it. Obtain that confirmation for the specified destination before noon. A report that the destination qualified at eleven would leave open a later withdrawal. If the procedure requires a fresh check at dispatch, even a confirmation covering the day leaves that check due. Arrange an authorized check at four or withhold the automatic resend.

Suppose instead that the decision passes to the next shift. Whether the register gave the operator a lasting confirmation or just a reading, the operator may pass on only the register entry as of eleven. The next shift sees the same entry in both cases. It has no other information about certification, even about whether anyone obtained a guarantee. Can the next shift rely on continued certification? A withdrawal after eleven and continued certification can still look alike to that shift. Arrange for the register to give it a usable confirmation in time. If the order permits a supervised procedure in either case, that can settle how to proceed while the question about certification stays open ([§4.5](#kcaechange45---handle-deletion-and-permission-change-explicitly)).

#### KCAE.CHANGE:5.2 - What the old search left out

An audit now covers provisional as well as final receipts and accepts both local and destination identifiers. The old search required a final receipt and a local identifier. A provisional receipt bearing only a destination identifier failed both tests. Neither change on its own would find it. Reopen the source population under both changes. If the system discarded provisional receipts, try the issuing desk. A wider search of the retained list cannot recover them. Finding a provisional receipt can also leave final acceptance open.

The dispatch log and the auditor’s report both name the same missing item. Both used one table to translate the destination’s identifiers. A correction may exchange two entries in that table. Recheck both accounts and the search that had found no matching receipt. Suppose we can still establish independently that the destination accepted exactly two distinct items from this batch of three by the deadline. One item was missing then. To decide which, seek the original association between the two identifiers for each disputed item or a receipt independent of that table. A permitted repeat of the entire batch with effective duplicate suppression might complete the delivery without identifying which item was missing at the deadline ([§4.6](#kcaechange46---test-update-recovery-and-dependent-use)).

### KCAE.CHANGE:6 - Bias-Annotation

Successful happy-path refreshes can hide cross-store races. Test interruption and denied access as ordinary states. Desire to avoid rebuilding can make dependencies artificially narrow; inspect contextual changes outside the unchanged block. Conversely, invalidating everything can make maintenance unaffordable; retain results on a sufficiently specific surviving basis.

### KCAE.CHANGE:7 - Conformance Checklist

Is the source snapshot stable? Are contextual and configuration dependencies included? If the service prepares a generation, can a fresh instance read it? What operation makes it selectable, and which store guarantees that operation? Can a reader stay on the selected generation throughout the read? Can historical coherence be distinguished from current authority? Are deletion and permission enforced at the relevant operations? If access ends, what will each recipient still be able to establish and do with the information and permissions available at the time of use? What has to be obtained before access ends (§4.5)? Which earlier judgements still hold, and who needs to reconsider them?

### KCAE.CHANGE:8 - Common Anti-Patterns and How to Avoid Them

A manifest is not a distributed transaction. A hash of one block is not a hash of its meaning. A successful refresh is not proof of fresh-build equivalence. Rollback does not reinstate superseded authority. Deleting an index entry does not necessarily delete provider-held content or prevent eventual stale hits; enforce the source policy throughout the data lifecycle.

### KCAE.CHANGE:9 - Consequences

The service can remain useful during partial refresh without hiding its limits. Generations and retained dependencies cost storage and engineering effort. Small installations can choose a frozen snapshot or a maintenance interval instead. Coherence and currency remain separate properties across every profile.

### KCAE.CHANGE:10 - Architectural Rationale

Immutable content plus a controlled selection operation reduces a many-store consistency problem to a smaller publication boundary, under explicit assumptions. Dependency-specific invalidation preserves affordable reuse. Separate permission enforcement prevents an otherwise useful historical snapshot from extending a revoked grant.

### KCAE.CHANGE:11 - SoTA-Echoing

CodeNib's versioned code-corpus construction and update experiments motivate separate checks for source/view identity, persistence and fresh-build comparison; its code results do not establish correctness for another corpus. SQLite documents guarantees within its own database. OpenAI's retrieval documentation distinguishes asynchronous ingestion and eventually consistent removal. KCAE.Profiles:3 uses those bounded capabilities without extending one store's guarantee across a composition. Reopen this construction when the source or provider changes its durability, deletion, namespace or transaction semantics.

### KCAE.CHANGE:12 - Relations

KCAE.SOURCE supplies source identity and context dependencies; KCAE.INDEX supplies view configurations; KCAE.DELIVER consumes pinned reading; KCAE.MEMORY consumes invalidation; KCAE.EVAL compares changed behavior. The receiving domain supplies the authority policy that determines what governs current action.

### KCAE.CHANGE:End

## KCAE.ENCOUNTER - Arrange a Useful Encounter with Knowledge during Work

> **Type:** Method pattern
> **Status:** Stable

### KCAE.ENCOUNTER:1 - Problem frame

**Use this when** useful knowledge goes unrequested because nothing in the ongoing work brings the question to a participant able to act on it. An on-time result can hide repeated compensating work. An agreed handover can expose that work to a colleague. An authorized event can also prompt a service to investigate and use the finding in its next decision.

The gain is an authorized, attainable occasion for inquiry and, when worthwhile, a useful suggestion. Do not install continuous observation merely because a library exists. An explicit request, a known sufficient method or an ordinary conversation may already provide the encounter. This pattern does not grant permission to inspect work or interrupt its participants.

### KCAE.ENCOUNTER:2 - Problem

An access package can contain excellent instructions and still never enter the work. Conversely, an always-on recommender can impose surveillance, disclosure and interruption without benefit. The engineer needs a path from an allowed observation to a useful receiving opportunity, including the branch that stays quiet.

### KCAE.ENCOUNTER:3 - Forces

Earlier noticing can prevent rework, while incomplete event context encourages false diagnosis. Frequent inexpensive screening can become expensive human interruption. Reliable delivery creates state and maintenance; a simple agreed question at handover may suffice. Broad observation increases coverage and data exposure together.

### KCAE.ENCOUNTER:4 - Solution

#### KCAE.ENCOUNTER:4.1 - Choose an occasion and obtain observation authority

Start from work whose receiving result can matter, not from the available telemetry. Possible occasions include a handover, a changed configuration, a failed test, an unusual manual correction or a scheduled review already attended by a responsible person. Within the permissions below, also follow successful work through to the recipient. Compare what arrived with what they actually used. Trace any extra preparation back to the need it met. Repeated compensation can make an inadequate input appear satisfactory. A failure-only trigger cannot expose that class.

Establish which observations current permissions cover, including the events, fields, purpose, retention and recipients. An authorized human handover may already supply the needed observation. If the proposed route extends beyond those terms, obtain the additional permission from whoever can grant it before using that route. If permission is unavailable, identify which route remains open. State the stop on permission withdrawal.

The occasion must exist in the runtime or practice. A document describing a background observer is not that observer. A callable MCP tool exposes operations when invoked; it does not by itself watch a work stream. A skill can teach a response; it cannot alone schedule its own invocation. Choose an existing human participant, event subscriber, timer, application hook or explicit invocation that supplies the opening.

#### KCAE.ENCOUNTER:4.2 - Project an event without erasing the unknown distinction

An event projection carries only the allowed context needed to open inquiry: receiving work, observed result or contrast, the relevant passage or value, source/time identity and available case facts. Preserve the original observation separately from a proposed interpretation. If the senior analyst’s log and the export trace confirm that the analyst removed three duplicate rows after a successful export, retain that result. “Workers are too slow” is a hypothesis.

Use deterministic validation for payload shape, identifiers, dates and permissions. Start with what the work should enable (§4.1). Where the permitted account shows what the recipient did, compare what they received with what they used. What prompted any correction? For a failure or change, trace what could be missing or different at the next use. Compare with an episode that called for a different inquiry or none. If none is known, try varying the work that led to the same description (KCAE.DELIVER §4.2). If one question serves the cases still possible, start with it. If a distinction is needed now, add it to the projection where permitted or obtain the fuller authorized account. Do not compensate with a more confident classifier on the same insufficient fields.

Minimize private data before any transfer and keep a source return under appropriate access. Check what the recipient could infer even after names and private fields are removed. If an essential distinction cannot be shared, use a qualified local reader or return a limitation.

#### KCAE.ENCOUNTER:4.3 - Provide actual invocation, deduplication and receipt

At a human handover, the designated participant can raise the question and confirm receipt in the conversation. The recovery steps below apply to software that can receive the same event again. For a software observer, identify the event subscription, its delivery semantics, a receiver and failure behavior. Validate the event's source and permitted scope before running retrieval. Use a stable event identity together with the intended operation/version when suppressing repeated processing. Choosing only a case ID can wrongly suppress a later changed condition; choosing the receipt timestamp can fail to recognize a retry of the same event.

Under at-least-once delivery, distinguish a claim to perform the inquiry from a completed result. In a store with suitable conditional writes, create one processing record for the logical event/operation key, with the relevant input identity, an in-progress state, an attempt/owner token and a bounded completion or lease deadline. A duplicate with the same key but a different relevant payload is an identity conflict to resolve, not a cached answer. The first worker's successful claim authorizes that attempt under the stated permission; it does not assert that the inquiry happened.

On a repeated invocation, read the state using the consistency needed by that store's conditional-update contract:

- **Completed, with a durably stored result:** return that result and its original source/case basis, if access and retention still permit it. Do not rerun the inquiry or create another outgoing notice just to answer the duplicate. Missing result data is an integrity/recovery problem, not a successful completed state. KCAE.ENCOUNTER:4.4 separately checks whether an old result can support reliance now.
- **In progress, with a valid claim:** return a pending disposition or arrange a bounded later retry according to the event interface. Do not start a competing inquiry merely because the caller has not received a result. Do not permanently acknowledge unfinished work unless a durable continuation or recovery mechanism has taken responsibility for it.
- **Abandoned or expired, without a completed result:** establish the permitted recovery. A runtime may confirm that the earlier invocation terminated; another environment may only show an expired lease. Conditionally replace the stale claim with a new attempt token so two recovery workers cannot both acquire it. Then resume from a valid checkpoint or rerun only the work whose repetition is safe under the known effect state. If recovery cannot exclude conflicting commits or harmful repeated effects, return a recoverable unresolved state and obtain reconciliation rather than silently treating the event as processed.

Provide the mechanism that revisits an unfinished claim: queue redelivery, a recovery scheduler, or a resumable workflow with its documented behavior. A stored deadline does not invoke any of them. Choose bounded retries and account for repeated computation and model charges. Retain completed keys/results for the intended duplicate window, or define how older deliveries are rejected or reconciled when retention expires. An expired cache entry must not silently turn an old consequential operation into a new one.

Lease expiry does not kill a worker. If an old worker can resume after another attempt takes over, guard completion with an atomic comparison of the current owner token and in-progress state; a stale owner must be unable to commit its result or outgoing intent. In this construction, keep the inquiry replayable and defer externally visible effects until that guarded commit. Any effect path outside the guarded store needs its own idempotency or fencing support. Merely checking a lease and later making an unguarded external call leaves a race. If the chosen runtime cannot exclude that race for the proposed action, confirm termination before taking over, or preserve the unresolved effect state for a participant authorized to reconcile it or decide how to proceed under uncertainty.

Persist the accepted result and completed state together. If another service must receive a suggestion, a transactional outbox can also commit the outgoing intent in that same supported local transaction, guarded by the current attempt token. Give the outgoing logical operation a stable identity across attempts. If the terms permit another transmission, the sender can retry that intent. The recipient must deduplicate or otherwise reconcile repeated effects at its own boundary. The local outbox does not make arbitrary remote effects exactly once.

If an earlier attempt may already have posted a note, sent a message or launched an action before recording completion, inspect the external effect using that stable identity where possible. Recover an observed result, make a [permitted retry](https://fpf.tools/SYSE.26:4.3) through a receiver that enforces the required idempotency window, or perform an explicitly authorized compensating operation when appropriate. Where the effect is unknown and repetition could be harmful, do not automatically replay it. Return “inquiry/effect unresolved” so the responsible participant can follow up. Reporting the uncertainty is safer and more accurate than inventing an outcome or silently dropping the inquiry.

Trace the event to the effect the recipient needs. A receiving service can acknowledge a suggestion and leave its next decision unchanged. To establish use, look for the operation that applied the finding to that event, such as a request for the missing receipt before selecting a resend policy. When a person is the intended recipient, distinguish display, understanding and use. A lost acknowledgement can leave display unknown. Query the receiver or apply the agreed duplicate policy before risking another interruption. Apply deletion and permission withdrawal to stored event payloads as well as search data.

#### KCAE.ENCOUNTER:4.4 - Turn the occasion into inquiry before recommending a solution

Use the observed work to ask what the result should enable and what remains unexplained. Keep a cue even if no diagnosis is available. B.5.PI supplies this opening of inquiry; KCAE.SEARCH can then find a contribution to the developed question. A practical event need not first match a known pattern label.

Compare the candidate's contribution with the case and a nearby non-fit. If extra work prompted the inquiry, check whether it is itself an intended control and whether it serves that purpose at an acceptable cost. If the current arrangement is adequate, the inquiry can end quietly. If case information is missing, decide whether asking for it is worth the recipient's effort. If a useful new explanation is already available, deliver that explanation instead of demanding that the person learn a framework.

Keep applicability, present recommendation and interruption separate. A method can fit in principle while its benefit is too small now, its necessary support is unavailable, or the timing is poor. When can the recipient still benefit? Work back from a use that would count, allowing time to read, decide and act. Check any strict cutoff. Compare a quiet link, a digest, an agreed pause, a prompt to the responsible participant and immediate interruption by what the recipient could still do and what work the interruption would displace. Choose among permitted options, including silence when no notice is due. The access system does not invent a new emergency authority.

Before a delayed suggestion is released, check that it still concerns the same episode revision, relevant case facts, source basis and allowed receiving purpose. A ticket edited after inquiry can require reassessment; attaching the old recommendation to the new text would hide that change. Reuse unaffected findings, but reopen any changed premise that can alter the recommendation. If the opportunity has ended, keep a permitted historical result or discard the pending suggestion. Do not broaden an old observation permission to deliver advice for a new purpose.

#### KCAE.ENCOUNTER:4.5 - Test the complete encounter and adjust its burden

For a proposed arrangement, trace an authorized occasion to the intended recipient under the conditions that could change its use. At a handover, establish who can raise the question, whether the intended recipient can receive and use the information in time, and what the agreement permits if the handover fails. Inspect silence, unavailable sources, withdrawn permission and retry or recovery behaviour where these affect the promise. A procedure and its operating conditions can establish what should happen. For a claim about an actual encounter, inspect evidence of its occurrence, delivery or effects as required. Perform a newly commissioned trial under the agreed conditions.

For a design, derive the extra work a false suggestion or a request for missing facts would impose. What else would the recipient have to delay or repeat? Use any bounds that settle the comparison. For claims about actual burdens, examine or measure the work itself. Preserve dismissed or unhelpful suggestions only to the extent justified by the retention policy and improvement use. For a familiar suggestion, check whether the recipient would notice the occasion to act without it before dropping it. Identify occasions independently of the notices. Look for records of comparable work before any cue or question about it. If the choice still depends on what happens without the cue, observe such an attempt where permitted. Distinguish noticing from knowing how to act and from having time to do so. If the cue is understood but the action remains unavailable, obtain support or an appropriate learning method; repeated notices do not supply capability.

### KCAE.ENCOUNTER:5 - Archetypal Grounding

CedarBench already has an authorized weekly support handover. Its ordinary notes include compensating work after nominally successful exports. A designated engineer follows one entry to the receiving use and asks why a senior analyst removes duplicates. Following the work beyond the reported success reveals the extra effort even before anyone asks for help (§4.1). The customer proposes buying faster workers to avoid that extra work. Before suggesting a purchase, the engineer asks where the duplicates arose. If there was a second submission, what triggered it, and could faster preparation prevent it? The operator’s separate request about resending calls for the destination protocol. Even without either request, the engineer can ask at handover whether the repeated correction serves a necessary control and whether it is worth its cost (§4.4).

For an installation without a permitted event feed, this human occasion is the complete initial profile. Adding a retrieval skill to the helpdesk does not change that fact. Later, an authorized ticket hook can automate projection and inquiry, but its subscription, privacy boundary, receiver and quiet behavior must be constructed and tested.

For a constructed software case, CedarBench receives event E42 and operation version Q3. A database supports conditional claims and an atomic commit of the inquiry result plus an outbox intent. The inquiry only reads permitted, identified inputs; it does not directly send notices or modify the customer's system. The dispatcher and recipient use E42/Q3 as the stable notice identity. These are stipulated capabilities to obtain from a real installation, not effects supplied by the record format.

| Arrival/failure case | Available state and next operation | Result and remaining boundary |
| --- | --- | --- |
| Worker A claims E42/Q3, then crashes before storing a result. | The record is in progress and has no result. A recovery invocation confirms A's termination, conditionally acquires a new token, repeats the permitted read-only inquiry, then commits its result and one outgoing intent. | The inquiry is completed rather than silently abandoned. A late commit with A's old token is rejected. If A might already have performed an uncontrolled effect, recover its status first or return unresolved instead. |
| A repeated delivery arrives while A's claim is valid. | Return pending or defer according to the queue contract; do not acquire another live claim. The original invocation or the established recovery mechanism remains responsible. | No second inquiry is launched by this duplicate. A later expired claim follows the recovery case; pending is not reported as completion. |
| A repeated delivery arrives after result and completed state were committed. | Retrieve the stored result under the same event/input identity and current access rules. Reuse any existing outgoing intent. | No new inquiry or notice intent is created. A lost display acknowledgement still leaves receipt unknown; the result record does not prove display or use. |

Change both timing and recovery. The first worker sends a non-idempotent external notice before saving its result, and the receiver cannot reveal whether it displayed it. A crash then leaves possible delivery with no reliable receipt. Automatic replay is not licensed by the absent local result. Preserve that uncertainty. Use the agreed means to reconcile the effect or seek a decision from whoever is authorized to choose under uncertainty. A transactional outbox can preserve the intent alongside the local result. To resume automatic delivery after an uncertain outcome, use a receiver that suppresses repeated display of the same logical notice or otherwise controls its repeated effect, or obtain a reliable reconciliation that determines the permitted next action. If delivery and non-delivery still require different actions and the receiver cannot distinguish them, keep the outcome open for the agreed decision.

### KCAE.ENCOUNTER:6 - Bias-Annotation

Telemetry favours what is easy to count, such as failures, and can omit skilled compensation. Library maintainers may recommend their own methods too often. Compare continuing without a suggestion, sample successful work and retain a no-use outcome. Permission for one receiving purpose does not generalize to unrelated monitoring.

### KCAE.ENCOUNTER:7 - Conformance Checklist

Does an occasion supply the observation? Is its scope authorized? Can the projection preserve an unresolved cue without making the diagnosis for the user? Who performs the handover or invokes the inquiry, and what establishes receipt where it matters? If the interface accepts retries, can it distinguish a live claim, a recoverable abandoned attempt and a stored completed result without repeating an uncontrolled effect? Can the result remain quiet? Does the recipient have an attainable next step? What supports the complete path under consequential conditions? If a trial or a report of actual use is due, what establishes its performance and result?

### KCAE.ENCOUNTER:8 - Common Anti-Patterns and How to Avoid Them

A better help form does not answer why someone would open it. A skill is not a background observer. A high fit score does not justify an interruption. Successful message transmission does not establish comprehension. Treat each as a separate missing contribution and repair the gap.

### KCAE.ENCOUNTER:9 - Consequences

The corpus can contribute before a neatly formulated query exists. Observation, false matches, receipt handling and user attention add costs and privacy obligations. A manual or periodic occasion often gives a useful smaller arrangement. Removing an unhelpful observer can be the correct outcome.

### KCAE.ENCOUNTER:10 - Architectural Rationale

The event opens a question; it does not answer it. Separate observation, inquiry, assessment and interruption preserve the possibility that the initial interpretation is wrong or no recommendation is worthwhile. The real observer and receiver are architectural elements, not properties of the knowledge package.

### KCAE.ENCOUNTER:11 - SoTA-Echoing

A.15.11 and B.5.PI supply method noticeability and inquiry from ongoing work. Contemporary skill, tool and package interfaces can supply instructions and callable access, but their capabilities alone do not establish observation or human uptake. This pattern adds the access-engineering path, permission projection, retry/receipt behavior and quiet branch. Compare automation with a viable manual occasion for this work; reopen automation when its available event, receiver or total burden changes.

### KCAE.ENCOUNTER:12 - Relations

A.15.11 governs the useful cue and attainable next operation; B.5.PI governs the inquiry opening. KCAE.SEARCH, KCAE.ASSESS and KCAE.DELIVER obtain and convey the contribution. KCAE.MEMORY can retain a permitted open cue. KCAE.EVAL compares actual benefit and interruption cost.

### KCAE.ENCOUNTER:End

## KCAE.MEMORY - Reuse Connections while Keeping Open Questions Revisable

> **Type:** Method pattern
> **Status:** Stable

### KCAE.MEMORY:1 - Problem frame

**Use this when** repeated inquiries recreate the same source-to-work connection, or an unresolved observation should remain available for a later source, question or change. Storing only “training issue” can erase the very episode that later reveals a configuration problem.

The gain is useful reuse without freezing the first interpretation. Do not retain every conversation indefinitely. A one-time inquiry can end with its ordinary result; memory needs a permitted future use and an affordable maintenance boundary.

### KCAE.MEMORY:2 - Problem

Saved conclusions are cheap to retrieve and expensive to trust when their conditions disappear. Taxonomies and generated features improve recognition but can exclude new situations. A later useful source cannot help an old open problem if memory preserved only an earlier rejected label.

### KCAE.MEMORY:3 - Forces

Rich episodes preserve future distinctions and consume storage, attention and privacy allowance. Compact connections save work and conceal assumptions. Retesting every memory on every source change is wasteful; narrow invalidation can miss an altered governing condition. Familiar positive examples make learned recognition questions look better than they are.

### KCAE.MEMORY:4 - Solution

#### KCAE.MEMORY:4.1 - Retain the smallest revisable episode

*Keep the original observation with the work it concerned and the evidence behind any conclusion. Try reopening the question from a different interpretation, with only what the next reader may still use (§4.1). Trace what could bring them back to it (§4.3) and check when retention ends (§4.5).*

Preserve the original expression or observation that matters, the receiving use, allowed source return, current interpretation, rejected interpretations that could otherwise recur, unresolved questions and the grounds of any conclusion. Keep source text separate from the system's interpretation. An early cue may have no selected method, no confirmed anomaly and no confidence score. That unresolved cue is a legitimate result of inquiry and can be retained for later work.

Get the purpose, access rights, scope and expiry from the owner. For a permitted reference, trace the successor’s route from the clues they will have to the address, the passage and the evidence it supplies. Use only the access still available at each step. If the index is retired along with a copy, [could the agent still find the passage and tell what it supports?](https://fpf.tools/Library.Reference:1.1.7) Prefer the reference when it suffices. When erasure is due, apply it to all derived copies, including embeddings and paraphrases that retain the content.

**What could a shorter account prevent us from discovering?** Take two episodes that the proposed record would leave alike. Could the same later source, correction or change of purpose lead us to reopen one and leave the other alone? If so, keep the difference or an authorized way to recover it before that choice. Ask what could [bring the difference to light](https://fpf.tools/B.5.WN:4.4). Include evidence the successor can obtain separately. Try the surviving routes together after each permitted change of access ([§5](#kcaememory5---archetypal-grounding)).

If we may need *any* distinction the original record allowed, compare the situations compatible with the original evidence and with the retained account, including other information then available to the successor. Look in both directions. A situation the shorter account admits but the original rules out can destroy a conclusion just as an omitted possibility can license a false one. Preserving the same possibilities suffices for questions settled by them, provided we can find the evidence and derive the answer in time. For questions we cannot yet specify, preserve the authorized original cue and grounds where feasible. Say which distinctions the retained material supports. Check whether a future investigation could need evidence the original inquiry never obtained.

#### KCAE.MEMORY:4.2 - Store conditional connections with their dependencies

A reusable connection says which contribution helped which kind of receiving result, under what source edition, case conditions, criterion and support. Retain the source address and relevant dependency slice. Store an assessment or recommendation as that result, not as a timeless fact about the source. An observed successful application additionally needs the conditions and outcome of that application. Storing a proposal leaves its success in use open.

Key reuse on the conditions that can change the answer, not only a semantic similarity score. A prior answer can be used directly when its dependencies (including the scope of competing or contrary evidence under KCAE.CHANGE) and receiving use still hold. Where only part survives, reuse that part and reassess the changed premise. Missing dependency information makes the old answer a candidate to inspect, not a qualified shortcut.

Repeated requests can justify a response cache, a source-to-question map or a reusable aid. Choose the smallest representation that serves the repetition. A source-based cached explanation and a trained retrieval model have different refresh and deletion costs. Do not train a broad model merely to avoid a small explicit dependency check.

#### KCAE.MEMORY:4.3 - Let new material find relevant old questions

Maintain a bounded collection of authorized open questions and conditional uses. When a source changes or a newly inspected method supplies a different contribution, search those questions by the results the method could supply and the conditions it needs. Reassess each candidate against the original cue.

**Could the index find everything we must reopen?** Work back from the earlier observations, open questions and decisions the new information could affect. For a single selection, in each situation that fits the facts available to the selector, identify the episodes that need review. A selection made now must include every episode required in any of those situations. Leave one out and there is a situation in which we miss a required review. If extra reviews are permitted, places are the only limit and each episode costs one place, the number of distinct episodes in that union is exactly the capacity needed to bring them all back. [What if the first label was wrong?](#kcaememory5---archetypal-grounding)

If the union is too large, look for a fact that rules out enough episodes before selection. Try every answer it could give. Check the cost of getting it and the review capacity left afterwards. If the selector may have missed whole kinds of episode, seek evidence of coverage outside its results before promising a complete return.

This reverse lookup can be indexed lexically and semantically, with the same source-return and blind-spot limits as forward retrieval. Preserve a route to open episodes outside the existing category. A periodic sample or targeted direct inspection can reveal cases the category map hides. State the scope and cost of that inspection. When a change can invalidate advice, also trace the affected uses directly (KCAE.CHANGE). Limit reuse to the coverage established.

Publish a changed connection only after inspecting the relevant source and current case evidence. If the old configuration can no longer be observed, establish what the available records still support. Check whether the user’s need continues before acting. Where the current situation is unknown, retain the possible relevance with that uncertainty. Establish permission to interrupt separately under KCAE.ENCOUNTER.

#### KCAE.MEMORY:4.4 - Improve recognition questions from consequential misses

Take a consequential miss or a false match. To discover omissions, compare the returns with work reached independently of the old selection (§4.3). Reconstruct what the recognition aid actually received at the time. Look for another episode it treated alike that needed a different response. If none is known, try changing a condition of the work while keeping the input to the aid fixed. Use this as a proposed test, distinct from evidence of another miss. Work back from the difference in what was needed. Which dependency made the earlier result transferable in one and unusable in the other? Trace it to a fact that could already have been noticed before selection.

Trace the fact to an event or record the recipient can inspect in time. Ask about what they can see there. If it is an equipment setting at an earlier event, for instance, ask which setting the dated receipt shows. Check that the receipt records the setting used then. On each reply, including “unknown”, what could they do or which source could they still consult? Look across the whole group of episodes that could produce that reply. Does one response still serve them all? If identical permitted inputs leave no common response, rewording alone cannot help.

Where did the difference disappear? If the source retains it, form the question over the source before summarizing or ask an authorized reader there. If the act of screening first elicited the evidence, find which participant or operation supplied it. Could you obtain it separately and in time to use it? Check whether doing so influences the event you meant to recognize. When the distinction cannot be recovered, look for one response that serves all the remaining cases or limit the intended use. [Check what a change would displace](https://fpf.tools/KCAE.CHANGE:4.6). [Try a question about the earlier event](#kcaememory5---archetypal-grounding).

Match qualification to the intended reliance and reuse current results whose cases, inputs and conditions still apply. A proposed recognition aid can be returned with its untested reach. If reliance on recognition in further cases needs evidence not supplied by those grounds, test on withheld or independently constructed cases, including negatives and unknowns. Performance only on the derivation examples does not supply that evidence.

Keep the question as a useful aid, not an exclusive admission gate for every future concern. Provide an open route for an unrecognized cue. If features become a learned classifier, preserve the training basis, model version, evaluation population and refresh conditions. KCAE.EVAL compares its gain with direct source-based inquiry and the prior recognition aid.

#### KCAE.MEMORY:4.5 - Expire, invalidate and learn without rewriting the past

Use dependency changes from KCAE.CHANGE to reopen stored connections. Distinguish changed source content, changed case facts, changed authority, changed model and an expired receiving opportunity. A newer rule can invalidate current advice without falsifying the earlier historical record. Correct a past factual error with its grounds. Preserve the original observation as such where permitted.

Periodically inspect whether retained material is still permitted and useful. Remove obsolete prompts and expired copies. Preserve only the evidence needed for any legitimate historical or accountability use. Measure the effort saved by reuse against maintenance, false suggestions and exposure. For optional reuse, compare the value of what the memory still enables with its full cost. Narrow or remove an unhelpful aid while meeting any duties to retain or erase the evidence.

### KCAE.MEMORY:5 - Archetypal Grounding

At intake, retain the CedarBench observation “senior analyst removes duplicates after on-time exports,” the customer proposal and the open questions about the protocol, the trigger for resubmission and the effect of the faster tier. Preserve why speed alone failed to explain the work. Do not reduce the record to “resend recommended.” It may be reopened after a protocol change, even if the original customer never used the word reconciliation. The first label, “training issue”, would give us no reason to return when a source starts documenting duplicate suppression. A search on today’s question should lead back to what the analyst actually did ([§4.1](#kcaememory41---retain-the-smallest-revisable-episode)).

Suppose the index reports two old complaints only as “extra work”. One involved deleting duplicates and one involved reformatting dates. We do not know which is which. A protocol change requires review of the first kind alone. Either complaint could be that one. To guarantee its return on these labels, fetch both. If we can open only one, could an authorized local reader first tell us which involved deletions? We would still need the original observation or reliable evidence distinguishing the complaints. [§4.3](#kcaememory43---let-new-material-find-relevant-old-questions) explains what sets the minimum.

An old CedarBench episode remains open because the destination protocol at the time was unknown. A method for obtaining signed configuration reports brings that question back into view. The owner authorizes a new inquiry. The report identifies v2 today, allowing the engineer to assess current advice against the governing manual. To explain the earlier incident, use evidence tied to that occurrence. An effective configuration report or an execution receipt identifying the protocol used can establish the earlier version. To infer it from today’s report, establish continuity or account for the changes between the two dates. If the earlier version still matters and remains unknown, keep that question open.

“Which protocol is active?” can help with today’s advice. For the earlier incident ask “What records the protocol that handled the export on that occasion?” A source that supplies only today’s version leaves the earlier question open unless we have grounds for carrying it back. For evidence that operators notice this difference on their own, look for the question they asked before any hint. Observe another such occasion if that evidence is missing and the distinction matters ([§4.4](#kcaememory44---improve-recognition-questions-from-consequential-misses)).

If the customer's project has ended, the source-method relation can remain useful engineering knowledge while the encounter ends quietly. If the stored episode's retention permission expired, it cannot be recovered for this purpose merely because the new method seems helpful.

### KCAE.MEMORY:6 - Bias-Annotation

Stored conclusions encourage confirmation and make past success look universal. Preserve the original cue and a discriminating non-fit. Feature discovery can overfit vivid failures; include common ordinary cases and unknown inputs. Retaining more episodes need not improve reuse, particularly when retention permission is uncertain or source access is unreliable.

### KCAE.MEMORY:7 - Conformance Checklist

Is the future use and retention authorized? Can the original unresolved distinction be recovered? Are observations, interpretations and proposed actions separate? Does reuse check the premises that made the connection valid? Can a new contribution reach old questions outside the initial category? Does the qualification of an improved recognition question match the intended reliance, with cases outside its derivation basis where needed? Are expiry and deletion applied to derived copies?

### KCAE.MEMORY:8 - Common Anti-Patterns and How to Avoid Them

A saved label is not a preserved episode. A cached judgement is not an enduring permission or truth. A useful new method is not permission to rescan every private conversation. Keep an open cue route when a feature set only recognizes known failures; qualify claims of recognition in further cases under :4.4.

### KCAE.MEMORY:9 - Consequences

The system can learn useful connections and return to unresolved work with less repetition. It also acquires maintenance and privacy obligations. A bounded memory can deliberately forget. It generally cannot guarantee retention of every distinction a later question might need.

### KCAE.MEMORY:10 - Architectural Rationale

The episode is retained because the next useful question may differ from today's interpretation. The conditional connection is retained because repeated reasoning is costly. Keeping both, with separate permissions and dependencies, allows reuse without making the interpretation the only route back to the work.

### KCAE.MEMORY:11 - SoTA-Echoing

Bates's evolving inquiry and B.5.PI's retained early cue motivate preserving unfinished distinctions. Retrieval and typed feature discovery can help index episodes or pose recognition questions, but neither establishes the adequacy of the resulting categories. This method develops the episode-to-question-to-source loop, selective revalidation and claim-matched recognition testing. Compare an ordinary source-linked notebook as a smaller alternative; reopen the design when query diversity, retention terms or maintenance cost changes.

### KCAE.MEMORY:12 - Relations

KCAE.ENCOUNTER determines whether a remembered question should reach someone now. KCAE.SOURCE and KCAE.CHANGE preserve its source basis. KCAE.ASSESS and KCAE.COMPOSE supply the conditional contributions. KCAE.EVAL tests reuse and recognition without confusing remembered agreement with new evidence.

### KCAE.MEMORY:End

## KCAE.EVAL - Compare Access Arrangements by Useful Results and Full Cost

> **Type:** Method pattern
> **Status:** Stable

### KCAE.EVAL:1 - Problem frame

**Use this when** adopting, replacing or repairing an access arrangement requires evidence of its practical gain, or a failure needs attribution to the operation that can be repaired. A benchmark score, successful API call or convincing demonstration cannot answer every such question.

The result can identify where access failed or support a decision to adopt, retain, change or stop an arrangement. Do not run a large study for a harmless reversible lookup whose adequacy is already inspectable. Scale the comparison to the consequence and uncertainty of the question or choice at stake.

### KCAE.EVAL:2 - Problem

Retrieval can improve while the final answer remains wrong. A better assessor can appear worse because it receives poorer candidates. An inexpensive model can raise human review or refresh costs. A synthetic test set derived from the same summaries as the index can hide the distinctions the arrangement was meant to recover.

### KCAE.EVAL:3 - Forces

Real episodes have greater practical relevance and less convenient labels. Whole-use comparisons establish value but can hide the cause. Controlled component comparisons explain a difference but narrow its reach. Broad coverage, independent judging and repeated trials consume the same resources the system is meant to save.

### KCAE.EVAL:4 - Solution

#### KCAE.EVAL:4.1 - State the decision and serious alternatives

*Where did the answer first lose something the recipient needed? If that is the whole question, trace the attempt and test competing explanations (§4.4). For a proposed change, what would we change, compared with what? What has to reach the recipient and at what cost? Where could the change make a difference? Which cases could still reverse the choice? What should we repair or keep, and when should we compare again?*

Recover the receiving use, population, corpus editions, permitted data flows and adoption consequence from KCAE.USE. For a comparison, choose a credible arrangement a capable practitioner would use, including the incumbent where relevant. A threshold question can be settled by direct evidence or a bound on the arrangement in question. Depending on the work, a credible alternative may be manual reading, exact or lexical search, a hybrid retriever, an established long-context workflow or a competent existing agent. A weak toy baseline makes an addition easy to justify and hard to trust.

For a gain attributed to a change, state the proposed difference and compare complete feasible arrangements, including the required extraction, source reading, assessment and delivery. Keep common components, instructions and sources equal when the question is one component's contribution. When other changes cannot be excluded, identify them and limit attribution to the combination tested.

Choose whether the decision requires better useful results at a fixed resource boundary, lower cost at a required quality, or a transparent tradeoff. Keep non-negotiable permission and safety constraints separate from preferences. Exclude infeasible alternatives before comparing costs.

#### KCAE.EVAL:4.2 - Build episodes that can defeat the design

Derive what each arrangement makes available from the starting clues, permissions, time bounds and supported operations. For a claim that the answer is within reach, show how to follow a route from those clues to a justified answer across the promised uses (KCAE.DELIVER §4.2). An established restriction can rule out a route. Use existing records for performance in use. Seek another episode when it can settle an open difference that matters to the work or when the episode itself is required. For an empirical evaluation, use actual episodes where access permits, or independently construct cases representing the intended conditions. Retain the original request, relevant sources, case facts and required result. To estimate performance on new work, keep evaluation cases independent of those used to design queries or tune thresholds, accounting for near duplicates.

When work episodes or test cases are needed, select challenges from the uses the evaluation must cover. They can include unknown source names, cross-language wording, useful non-pattern prose, distant prerequisites, misleading vocabulary, an important exception, missing facts and no useful corpus contribution. Where the service promises to recognize that it cannot help, include naturally answerless cases from the receiving work. Add source changes, stale indexes, revoked access and partial availability when the intended installation must handle them. Select proportions from the expected workload or report separate strata. Establish how a deliberately balanced test set relates to that workload before combining the results.

The reference set may be incomplete. Pool candidates from several credible routes. Use existing judgements and the bounds below before seeking more. Obtain further source-based judgements from qualified readers where required or where they could change the result or its grounds. Sample beyond the pool where that could matter and is practicable. Keep unjudged material separate from material found irrelevant. When several answers can serve the work, judge sufficiency and conditions. Exact agreement with one preferred answer can miss a useful alternative.

**Which judgements could reverse a comparison?** Suppose two searches cover the same finite population under the same criterion and we compare the numbers of distinct relevant units found. Give every unit the same identity and relevance decision in both searches. Units found by both or by neither contribute zero to the difference. Start with the difference for the judged units, first search minus second. For a lower bound subtract the number of unjudged units found only by the second. For an upper bound add the number found only by the first. Each of these units can change the difference by at most one in its direction. Both bounds are attainable if all assignments of relevance to the unjudged units remain possible.

Use the same comparison for the *order* of recall when both fractions have the same positive denominator. If the range spans outcomes that change the decision, which judgements could settle the relevance of units found by just one route? With independent judgements, examine those units directly. With linked judgements, apply the constraints to all compatible assignments. Even a unit found by both searches can then settle the comparison by determining the relevance of another unit. The amount of recall still depends on how many relevant units there are in all. For an empty relevant population, assess the promised behaviour on an unanswerable question separately. [Does a gain in recall settle adoption?](#kcaeeval51---which-passage-could-reverse-the-comparison)

Synthetic questions generated from an index can be useful development probes. Keep that origin visible and do not use them as the only evidence that the same index finds unfamiliar distinctions. Check the languages and forms of negation and qualification that affect the decision in each intended use.

For a broad synthesis, vary the underlying evidence independently of its presentation. When counting current positions of distinct respondents, duplicating an old edition or adding an overlapping summary must not create another respondent or inflate the count. To count files or mentions, use the corresponding unit instead. A new current counterexample or changed qualifying note must be able to alter the claim it defeats. Inspect whether a rare consequential position survives the map, reduction and delivery, and whether unknown membership remains unknown. Compare the final claims with original-source coding on a manageable dossier. A count of processed summaries alone leaves this question open. [KCAE.SURVEY §5.1](#kcaesurvey51---one-consultation-two-summaries) provides a constructed example, not an empirical success rate.

#### KCAE.EVAL:4.3 - Observe the complete useful result and full cost

For performance in use, examine what the arrangement enabled the recipient to obtain. A correct explanation, a usable conditional proposal, the missing fact that determines the next action or a completed application can each be the required result. Use an existing adequate record or obtain the judgement of the recipient or a qualified assessor. For a commission requiring independent acceptance, establish the agreed decision by an assessor who meets the applicable authority and independence conditions. An earlier acceptance can suffice when its scope and terms cover this use. Examine omissions or unsupported advice that could change that use.

**Who made the choice?** Establish the help that will be available in the intended use. After help ends, which choices must the participant make? Derive how they could make them from their preparation, retained material and remaining access (§4.2). For actual independent performance, examine comparable work done with those aids alone. If a further test of discovery is needed, use a new task, leave those aids available and withhold the suggested answer until the participant has chosen. For a claim of learning, compare with earlier ability and examine other changes that could account for the gain. [Who selected the source?](#kcaeeval5---archetypal-grounding)

Where costs enter the decision, measure or bound the relevant costs over its horizon, including preparation, extraction repair, indexing, storage, refresh, all model/tool calls, latency distribution, main-context consumption, human reading, interruptions, follow-up questions, application and recovery. Report total model input separately from residual main-window capacity. Report medians together with tails or failures where those change adoption. Support empirical claims with observations. State the assumptions behind any estimated costs or results.

For paired episodes, compare alternatives on the same case where this does not contaminate the reader. When the first exposure teaches the answer, compare first encounters across comparable recipients. Randomising order alone leaves that learning in place. Keep the judge's criteria independent of the preferred implementation. If a model judges outputs, test its agreement and failure cases against source-grounded human or otherwise competent judgement; do not assume self-evaluation is neutral.

Report uncertainty appropriate to the data and decision. Observing a mechanism run on a few deliberately chosen inputs establishes what ran and which failures occurred on those inputs. Estimating a population success rate requires grounds for the sampling and uncertainty. A small trial may justify a reversible next trial.

#### KCAE.EVAL:4.4 - Isolate the failed contribution before repairing

Work back from the missing or incorrect result. At each step compare what could have reached the next participant with what they would have needed. A condition may already be absent from the input, may have been overlooked or may have been dropped on delivery. First rule out explanations inconsistent with the recorded inputs, operations and outputs. For differences the evidence leaves open that would change the finding or repair, vary the suspected contribution while holding the other relevant choices and conditions fixed. To locate the earlier failure, ask which explanations the original evidence and the comparison together rule out. A replay alone may show only what works now.

- Supply an adequate source to the same assessor and delivery path, then compare with the original run. Was the source already among the candidates? Did the assessor receive its qualifying passage in usable form? What part of the judgement reached the recipient? If adding a previously absent candidate restores the result with the other relevant conditions held fixed, candidate availability contributed to the failure. Moving an existing passage into view or drawing attention to it tests a different change. Where several conditions changed together, report what the combined change achieved and what remains unlocated.
- Hold the candidate pool and source context fixed while comparing assessors. This separates candidate availability from ranking and condition judgement.
- Hold a qualified contribution fixed while varying delivery. Trace the derivation with the recipient’s preparation and tools. Locate an omitted premise, a distinction the shorter message erased or a step the available tools cannot perform. Compare actual use where performance matters or the comparison is due.
- Hold the source snapshot and queries fixed while varying representation or route. Inspect not only aggregate retrieval scores but unique useful discoveries and unique harmful omissions.
- Replay a controlled source change through build, persistence, reload and use. Compare the affected result with unchanged controls.
- Hold inquiry content fixed while changing the encounter occasion. Derive whether action could still finish in time (§4.3 and KCAE.ENCOUNTER §4.4). For actual interruption and uptake, use records or observe where needed. Delivery alone establishes neither.

These substitutions diagnose an operation under controlled inputs. They do not prove that the repaired whole will produce those inputs naturally. Follow the changed result back to the receiving use. Reuse a still applicable guarantee or observation. If the result is still in doubt, work out which outcomes the repaired arrangement permits. A new run can settle a question about its present performance. To explain a past loss, ask what the run could distinguish about that earlier occasion. Carry out any separately commissioned run. To estimate a combined gain, compare the working combination with the same baseline. A change in one component can alter the input or cost of using another. [Try following an added source into the answer](#kcaeeval5---archetypal-grounding).

For an encounter with retried events and stored claims, trace what follows from an interruption just after a claim, during execution and after the commit. Include a concurrent duplicate and one after completion. What would resume unfinished work? Could a stale owner publish or an external effect recur? Use the guarantees and records for the actual installation where they settle the question. Where an interruption test is due or can resolve a material uncertainty, exercise the relevant cases under the agreed test conditions. Establish what happened to the external effect or leave it open. A constructed state trace can expose a missing branch. It does not establish a real database's atomicity, scheduler behavior or recipient idempotency. Keep those implementation questions separate from a classifier's inquiry quality.

#### KCAE.EVAL:4.5 - Qualify scores for the decision they control

For retrieval, recall over known relevant units, rank-sensitive measures and coverage can help diagnose finding. Their meaning depends on the judgement set. For screening, inspect false positives, false negatives, abstentions and unknown inputs at the proposed threshold. For claimed probabilities, test calibration on the relevant population and scoring event (KCAE.ASSESS §4.4). For example, compare the predicted probability of finding a usable article with how often a usable one was found under that search rule. Estimating acceptance of its advice needs observations of acceptance. For typed group choice, retain its within-group meaning; test logical relations among questions separately when the application depends on them.

For a threshold chosen from performance data, use the costs of missed and incorrect actions on the development set. A threshold prescribed by the receiving agreement is an input to the evaluation. Freeze the thresholds for the held-out comparison, or account explicitly for adaptive tuning. Include near-boundary cases and no-use outcomes. Include difficult cases drawn from the intended material as well as deliberate mismatches. A calibrated score cannot create missing source evidence or domain permission.

Test which candidate the service actually returns. Compare the ranking decision, the adequacy result for that candidate and the governing source conditions. Where these can diverge, vary them separately. Can the service qualify the selected candidate, choose a separately qualified alternative or abstain? Establish what the user would be entitled to conclude on each branch ([KCAE.ASSESS §5](#kcaeassess5---archetypal-grounding)).

Use executable calculation for counts, ratios, confidence intervals or cost arithmetic where needed. Preserve denominators and the treatment of unknowns. Report “not assessed” separately from failure and success. If a metric cannot distinguish the practical failure that motivated the change, trace the failure to what the recipient needed. Use a criterion that distinguishes the outcomes and obtain any missing evidence for it.

#### KCAE.EVAL:4.6 - Make the adoption and refresh decision

Relate observed gains and losses to the original use. Keep the incumbent if it still delivers what recipients need within the limits on its use (§§4.1–4.3), fulfils any service obligations and the gain from changing it does not justify the cost of building and maintaining the alternative. For a narrower profile, check whether the gain in one stratum warrants the cost. Can you recognise that stratum before choosing and still serve the others? Change the source preparation, route, assessor, delivery, observer or memory indicated by the evidence. A source gap may require obtaining a source rather than improving retrieval.

Name what the evidence supports, what it leaves untested and which condition reopens the decision. A changed corpus, model, language population, authority rule, workload or privacy constraint can defeat the original comparison. Preserve an operational fallback and observation during a bounded rollout if that is the selected use. A favorable laboratory result alone is not deployment or human benefit.

### KCAE.EVAL:5 - Archetypal Grounding

Suppose CedarBench compares an existing hybrid search workflow with a proposed direct-block supplement on withheld support episodes. Cases include protocol ambiguity, old translations, useful table notes and naturally unsupported requests. Both alternatives use the same source snapshot, assessor, delivery and recipient rules. Include the proposed route’s additional call and maintenance costs in the comparison.

Suppose the correct exception appears when a reviewer supplies its source. Inspect the original run before choosing a repair. If the finder missed the source and adding that candidate under otherwise equivalent conditions restores the qualified answer, repair the finding route. If the candidate pool already contained it, find out whether the assessor saw the protocol v1 condition and how that condition figured in the judgement. A correct judgement whose delivery preserves only an upbeat first sentence calls for a delivery repair. If the original trace cannot distinguish these accounts, the manual result shows one workable arrangement. To test that contribution, change it alone. A replay can show its effect in the tested conditions. To locate the earlier failure, check whether the comparison also distinguishes what happened then. For adoption, use the evidence that covers the intended arrangement and its receiving conditions. Repeat the affected use where that evidence is missing or a new trial is commissioned. The supplement can bring in the exception and also overwhelm the assessor. If a shorter delivery saves space by dropping that same exception, it loses the very gain we need to assess ([§4.4](#kcaeeval44---isolate-the-failed-contribution-before-repairing)).

The team may rely on its contracted search service while the contract holds. Does it have the ability to choose sources for itself afterwards? A trial in which the service chose the source can show how the team judged the material supplied. If the team can keep and use a licensed copy of the note, let it do so. From a new request, follow the leads the team could use to find a source with its remaining permissions and aids (KCAE.SEARCH §4.1). To assess actual independent selection, use earlier comparable work or, if still needed, observe a choice before the source is supplied. The original delivery of advice may already have satisfied the order for advice. If we also changed the question wording or removed tools, we may have measured several changes together. Check that the evidence covers the intended languages and repeat the relevant comparison where needed, particularly if an assessor qualified in English has to recognize a negated condition in a translation ([§4.3](#kcaeeval43---observe-the-complete-useful-result-and-full-cost)).

A filter may exclude deliberately unrelated repositories and still miss the governing footnote in the right manual. Try a question where the candidate ranked first fails the threshold for adequacy and one further down passes. Also try a candidate above threshold that conflicts with the protocol in force. Which answer actually reaches the operator? The [screening decision](#kcaeeval45---qualify-scores-for-the-decision-they-control) has to preserve the identity of the assessed article through delivery.

#### KCAE.EVAL:5.1 - Which passage could reverse the comparison?

For another decision, the engineer compares the hybrid route and the direct scan alone on one query. The scan finds two relevant passages the hybrid route missed. The hybrid route finds one relevant passage the scan missed and two more that have yet to be judged. All other passages occur on both lists or neither. The lead of the scan can be as large as one or as low as minus one ([§4.2](#kcaeeval42---build-episodes-that-can-defeat-the-design)). With neither relevant the scan leads. With one relevant the two routes tie. With both relevant the hybrid route leads. Judging a passage found by both cannot by itself change that difference when all judgements are independent. Now suppose an edition rule makes the two unjudged passages applicable exactly when a third passage found by both routes applies. If all three count as relevant exactly when applicable, checking that shared passage settles the lead.

Now suppose the one already judged relevant and found only by the hybrid route is the only source for the applicable exception. The scan alone can have greater recall and still fail the receiving use. Compare the proposed combined service with the incumbent on the required answer, including the cost of finding and reading that passage ([§4.6](#kcaeeval46---make-the-adoption-and-refresh-decision)).

### KCAE.EVAL:6 - Bias-Annotation

Authors tend to select examples their design can answer and count improvement where it is easiest to measure. Start from the receiving work and include natural failures and no-use cases. Avoid tuning on the final test, treating model agreement as independent truth, or omitting preparation and interruption costs. Readers can more reliably reuse a conclusion limited to the cases tested than a score that overstates the evidence.

### KCAE.EVAL:7 - Conformance Checklist

Which explanation of a failure or decision about adoption, assurance or repair does the evidence support? For a comparative claim, are the alternatives credible and their results and costs comparable? If new-use performance is at issue, could the evaluation expose a missing or unsupported answer, and was it independent of the development cases? If independent acceptance was commissioned, is the required decision established for this use? If a particular operation failed, does the evidence identify where intervention can help? After a repair, establish its effect on the receiving use. State which conditions the conclusion covers and what change would reopen it.

### KCAE.EVAL:8 - Common Anti-Patterns and How to Avoid Them

A green API test establishes interface behavior, not useful advice. A stronger retriever with a weaker prompt is not a clean model comparison. An oracle candidate trial is a diagnosis, not end-to-end performance. A gold-free case is not necessarily a true no-answer case; inspect its source basis. A cheap query does not make an expensive maintained service cheap.

### KCAE.EVAL:9 - Consequences

Engineering choices become revisable on evidence relevant to the receiving work. Some promising additions will be rejected or narrowed. Evaluation itself costs work. Reuse results that still apply. Inspect changes that could affect the finding, its grounds or the decision. Carry out any separately required check. Choose measures and cases for that use. The method requires neither every possible metric nor a fixed sample size.

### KCAE.EVAL:10 - Architectural Rationale

Evidence about the whole arrangement can settle whether it delivers a specified result, respects a restriction on access or meets a performance threshold. A claim of advantage depends on what another feasible arrangement would provide. Where a consequential failure still has several possible causes, controlled substitutions can identify which operation to change. Return that repair to the result its recipient needs.

### KCAE.EVAL:11 - SoTA-Echoing

AgentRetrievalBench contributes a concrete warning about natural no-gold retrieval and limited evidence from artificial controls. Typed-decision audits expose confounding and coherence questions that an output schema alone cannot resolve. KCAE.Reference:9 preserves their scope; neither establishes support-library efficacy. Classical information-retrieval evaluation remains useful for component diagnosis. This pattern adds receiving use, source change, reader sufficiency, encounter and full lifecycle cost to the adoption question. Reopen metrics when they cease to distinguish the failure that matters.

### KCAE.EVAL:12 - Relations

KCAE.USE supplies the decision and workload. Every other KCAE method supplies an operation that can be examined without making its local success the whole result. C.11.DUA supplies advice and evidence burden; A.3.1.FT supplies qualified method-transfer questions when transfer is claimed.

### KCAE.EVAL:End

# Applications

## KCAE.Application:1 - Constructing access for CedarBench support

### KCAE.Application:1.1 - The receiving work and source authority

CedarBench is a fictional data-export service. Its support collection contains 18,000 documents: manuals, localized copies, release notes, worked examples and private incident records. Public documentation changes several times a week; support receives repeated English and Spanish questions that rarely name the governing paragraph. These are constructed design conditions, not measured characteristics of an existing installation.

The intended result is a source-grounded explanation or conditional support proposal. The service does not autonomously change customer configurations. The product owner supplies the authority rule: the current approved English manual governs operational advice; an approved release note can override its named clause; a translation aids understanding but cannot override a newer governing condition. A local configuration report supplies case facts. An incident note reports what happened and does not amend the manual. Private row data may not be sent to external models. Those stipulated rules are inputs to this case; another organization must obtain its own.

One support episode says: “Nightly reports finish on time, but our senior analyst removes duplicates every morning. Can we buy faster workers?” Search for the repeated work in Spanish too. “Cada mañana quitamos filas duplicadas aunque el envío termina a tiempo” means “Every morning we remove duplicate rows even though delivery finishes on time.” This query retains the recurring correction and drops the purchase question. It also shifts from finishing the report to delivery. Search both descriptions, but establish which event was on time from the original account before troubleshooting. Keep the original episode for both.

The original order determines what to deliver. Suppose the customer says the only reason to buy faster workers is to eliminate the routine morning corrections. The commercial answer needs the offer for this account. To advise on the purchase, ask whether the offer would eliminate those corrections. Several possible causes can support the same advice. The operator separately wants to know which exports can be resent under the installed protocol. The support service can answer these requests from different parts of the same inquiry.

### KCAE.Application:1.2 - The small source slice that decides this episode

The relevant constructed sources are:

| Source and address | Decision-bearing content | Role |
| --- | --- | --- |
| English manual rev. 7, `exports/resend` | Automated resend requires a stable batch identity, destination receipts and protocol v2 deduplication. Resend only IDs missing at reconciliation. Compare intended IDs with receipts for accepted exports. | Governing procedure under the stipulated rule. |
| English manual rev. 7, `exports/manual-reconcile` | For protocol v1, compare the export ledger with the destination report and prepare a supervised reconciliation proposal; do not use the automated resend procedure. | Supervised alternative for v1. |
| Compatibility table rev. 7, row `v1` | Deduplication: no. Receipt count available; an identity-bearing report must be obtained separately. | Conditions and missing-input distinction. |
| Compatibility table rev. 7, row `v2`, footnote 2 | Deduplication: yes, within one stable batch identity; accepted-ID receipts are available. | Scope of the affirmative table cell. |
| Spanish localization rev. 5, `reenvio` | A general resend explanation that does not state the later protocol distinction. | Discovery and language aid, incomplete for today's advice. |
| Local configuration report, not initially obtained | Destination protocol, batch-identity setting and report endpoint. | Authorized case facts. |
| Capacity note rev. 3, `export-cache` | Each active export reserves 2 GB until completion; the shared cache is 5 GB. | Whole-schedule constraint. |
| Offer for this account, `worker-tier` | Faster workers can be purchased. This tier shortens preparation before the first submission. Receipt handling and post-acceptance submission rules are the same on both tiers. | Terms of the offered change. |
| Authorized site rule and trace, obtained locally | After acknowledgement, a configured rule submits the same nightly batch under a new batch identity, independently of preparation time. Two accepted submissions of the same records under different identities account for duplicates corrected the following morning. | Mechanism under the current rule and evidence for this episode. |

Prepare the table as addressable rows with column meaning and footnote links. Without a rule linking the two answers to their rows, “v1 v2 no yes” allows either assignment. Even if order fixes the assignment, the string omits the limit on deduplication in footnote 2. Check the extracted values against the original table and preserve the visual return. Mark the localization's edition and role so that a high lexical rank cannot make it governing.

The proposed exact reader accepts source identity, edition and unit address, and returns the requested unit with its context links and completion status. Its corpus enumerator can list original units independent of the topic index. A retrieval hit retains both the retrieval-unit address and the reading-unit address. Therefore the table footnote remains obtainable even when the initial hit is only its affirmative cell.

### KCAE.Application:1.3 - Building the repeated retrieval arrangement

Choose the persistent addition from the workload before forcing a lexical failure. Here, repeated multilingual unknown-source requests make a hybrid candidate worth testing. Build an exact/lexical view over original bodies and a multilingual dense view over context-preserving units. Keep exact technical identifiers intact. Include definitions, tables, examples, Prefaces and References where they carry useful content; do not make a pattern or article title the only searchable representation.

Both indexes return the same source-addressed candidate interface. The lexical route also retains rare exact-ID hits. The semantic route uses compatible query/document encoding and records its model and preprocessing basis. Structural expansion follows explicit links from the resend clause to compatibility and resource conditions. Derived contextual prefixes are marked separately from source wording. Permission filters remove private incident material from the public route before scoring or disclosure.

Search variants include “duplicate rows after successful export,” “receipt reconciliation,” the Spanish variant and an English reformulation. A hypothetical answer can suggest another query but supplies no evidence. Union candidates by exact source-unit identity, retain distinct governing editions, and use rank fusion or a qualified reranker. Inspect whether a route contributes unique useful candidates rather than counting several paraphrases of one passage as independent support.

For an unfamiliar question or a suspected shared blind spot, the same service can enumerate authorized original blocks for direct semantic screening. It batches them within the model’s limits, retains all plausible candidates plus unresolved blocks, and opens their reading closures. A screened sample is reported as a sample. A complete enumerated pass establishes inspected coverage, not perfect semantic recognition. Cross-block relations can still require structural expansion or a later question.

### KCAE.Application:1.4 - Assessment changes the next operation

For the commercial question, retrieve the current terms for this account. They establish that the faster tier is available. For its effect on the analyst’s work, look for the event that triggers a second submission and the part of the process accelerated by the tier. A slow preparation step might trigger a timeout even if the nightly report eventually finishes on time. A rule that resubmits an acknowledged batch under a new identity can produce duplicates regardless of how quickly it was prepared. Check the local rule and trace (§1.2) for the trigger and the link from the submissions to the corrections. Ask the authorized site reader for any missing evidence or a finding you may rely on.

Here the site rule and trace establish the second mechanism. The paid change leaves the trigger and new batch identity in place. Even v2 suppresses repeats only within a single batch identity. That is sufficient to advise against buying it to eliminate those corrections. If the source showed a timeout during preparation, compare the new preparation time with the applicable cutoff and check what other causes would remain. If that timing is unknown, return the commercial answer now and identify the missing ground for the recommendation.

The operator’s resend question needs different facts. The applicable protocol, batch identity and receipt semantics determine which operation may be proposed. Obtain the authorized configuration, then follow the relevant branch below.

| Configuration result | Assessment | Useful next result |
| --- | --- | --- |
| Protocol v1 | Automated resend is ruled out. A complete count of distinct acceptances within the known set of intended IDs identifies all or none as missing at its two extremes. An intermediate count alone leaves the individual IDs open. | Prepare supervised reconciliation under the v1 procedure. Obtain the identity-bearing report when that procedure requires it or the count leaves the IDs needed for the proposal unresolved. |
| Protocol v2, stable batch identity, accepted-ID receipts available | The named automated prerequisites are supported under rev. 7. | Compare the IDs at reconciliation, preserve batch and export identity, and check permission and duplicate suppression as in §1.5 before proposing a resend. |
| Any other configuration or unresolved prerequisite | A failed condition rules out automated resend. Otherwise applicability stays open, even for v2 with unknown batch settings. | For failure, seek an authorized alternative. For an unknown, identify the evidence that would settle it and any access limit. |

A typed assessor can cheaply screen source-condition questions. The source-reading and case-fact operations remain explicit. A high group-choice probability for the resend section does not decide which branch applies.

### KCAE.Application:1.5 - Constructing and delivering the whole

For the v2 branch, suppose intended export IDs are `{A, B, C}` and `{A, C}` is the complete set of accepted receipt IDs for that batch at reconciliation. A deterministic set difference returns `{B}`. Confirm that both sets use the same identity semantics and that receipts describe acceptance, not merely transmission. Only B qualifies under the revision 7 comparison. Verify permission to resend B and check that the receiver will suppress repeats under the same batch and export IDs, even if the original arrives last. [Would a ban on resending anything already accepted at dispatch change the advice?](#kcaecompose5---archetypal-grounding) The proposal leaves B’s actual acceptance open.

The resend decision concerns B alone. For a separate batch of three pending exports, suppose none can start before the window opens, all three are ready then and each occupies its reservation for ten uninterrupted minutes. [The cache calculation](#kcaecompose52---three-jobs-on-one-cache) gives a minimum of twenty minutes for the exports with immediate release and no other delays. That fits a twenty-five-minute window and rules out fifteen. Check the reservation and release rule along with duration, capacity and deadline before reusing that answer.

The support analyst receives the finding about which procedure applies, its source and case evidence, and any unresolved questions. Include the exact IDs missing at reconciliation or selected for resend when the evidence identifies them. For the separate scheduling question, give the time needed under the stated reservation and release rules. The integration engineer additionally receives the reader/index/generation interfaces. A customer sees a short explanation and attainable next step, with source return available. One delivery can serve several of them if each can obtain and interpret the material needed for their action, in time and within their disclosure rights. Keep private configuration details on the permitted route.

Give the customer the available offer and the purchase advice warranted by the post-acceptance rule. Give the operator the supported resend and scheduling results. If the buyer instead asks whether *any* time savings would justify the fee, estimate the workload the change can actually remove and compare its value with the fee. A warranted upper bound below the fee can settle that choice. The installation’s performance after a purchase would require evidence from actual operation.

If the operator needs the source grounds, deliver the selected manual section, table context and footnote from one pinned edition. Continue a truncated reading until the required material is available. For an order the qualified configuration service can answer, the receiving agent needs the permitted finding and enough grounds to use it. An authorized local custodian, an isolated source reader or an existing qualified record can supply such a finding within its scope. For a check entrusted to the receiving agent, give it the evidence and reading capacity that check requires. Asking it to forget earlier candidate lists does not free its context window.

### KCAE.Application:1.6 - A changed source and a failed view

Revision 8 moves the resend section, adds a required destination-certification check, removes an obsolete workaround and retains the table's wording under a changed heading. The acquisition process captures the new snapshot. Context-sensitive units are rederived even where their own bytes are unchanged. Exact and lexical views load and pass changed-case checks; the vector build fails.

The service publishes a manifest with current exact/lexical routes and an explicit vector limitation. A reader pins that generation through search and open. It can obtain the new rule without waiting for every optional view. Pending rev.-7 advice is reopened because certification is a new premise. Old-vector hits cannot silently fall through to an unrelated current paragraph or authorize current action.

If the configuration report shows that certification is absent, the prior v2 proposal no longer qualifies for unattended use. The system returns the supported alternative or the missing certification step under the owner's rule. If rev. 8 requires a certificate by the release deadline and none has been supplied, the owner can withhold unattended use on that ground. The destination’s technical behaviour may still be unknown. This separates retrieval availability, source applicability and case readiness.

### KCAE.Application:1.7 - Encounter, memory and evidence

An existing authorized handover can expose the compensating-work episode without a new background observer. A later ticket-hook implementation needs its own subscription, projection, retry and receipt behavior. It must remain quiet for an event whose current manual arrangement is adequate or whose benefit does not justify interruption. Remember the original cue, missing protocol/certification questions and conditional source connections within permitted retention, so that a later source or case change can reopen them.

Compare feasible alternatives, including the incumbent when applicable. Rule out a design that necessarily exposes private rows to an external model (§1.1). If the choice still depends on performance, use existing evidence or compare the alternatives on independently obtained support episodes (KCAE.EVAL §§4.2–4.4). Use the complete useful response and maintenance cost. Hold other relevant conditions fixed. Does adding a missing source restore the qualified answer? With candidates fixed compare assessment. With qualified contributions fixed compare delivery. Try changed sources, persisted reload and permission withdrawal. The construction above supplies testable behavior and arithmetic, not a claim that CedarBench has been deployed or outperforms another arrangement.

## KCAE.Application:2 - A historical inquiry with no external processing

A compliance analyst asks which instruction was available to a support team during a past incident. Only three named documents matter: the English manual then published, the Spanish localization then distributed and a dated handover note. The processing permission is local-only. The receiving result is an explanation of the contemporaneous information basis, not today's operational advice.

A dated, sufficiently complete register of the editions available to that team may settle the inquiry if it also establishes the permissions, equipment and routes the team could use in time. The analyst’s access today establishes little about those conditions. If the question also depends on what the localization omitted, compare the exact editions locally or use an authorized, adequate finding about their wording. If the analyst was commissioned to make that comparison personally, provide local access or identify the outstanding inspection. A persistent semantic index offers little for this small, named dossier.

To ask what the team actually received, inspect the delivery evidence. A transmission record can establish sending. An acknowledgement tied to an edition can establish receipt by the named service or person. If evidence of receipt is missing, retain the supported finding about availability. For a claim about what an operator read, understood or relied on, look for evidence of that operator’s work. An authorized record or interview can supply it. The rule governing today’s work may have changed since the incident.

The exact reader preserves edition and table context, and the analyst distinguishes source claims from case facts. The search, remote-assessor and automatic-encounter machinery are not needed. If a new incident document appears, reconsider the source cut and explanation; it need not trigger construction of every KCAE component.

## KCAE.Application:3 - Finding and using contributions from a method library

### KCAE.Application:3.1 - The source is larger than a pattern index

A method library contains pattern bodies, Prefaces, explanations, examples, reference material and relations. An index is an entry aid. A request about an unrecognized difficulty may match an example or a distinction that no title names. Prepare original-body retrieval and exact reading for those units, preserving their position and source edition. Cards and skill descriptions can supplement that access; they do not exhaust the library's knowledge.

For FPF, the current applicable USING-FPF instruction supplies the ordinary finding/reading entry. E.11.FIND, Find a Pattern for Your Work, shows how to discover which sources matter, including a participant’s additional framework or the local practice at the point of use. F.1 supplies question-relative source selection. E.11.PUR supplies applicability, recommendation and coordination, and E.11.PUA supplies ordinary pattern use and a first useful result. These contributions retain their public owners and can be used without implementing this DPF. KCAE explains the engineering arrangement that makes larger-scale or repeated access obtainable.

### KCAE.Application:3.2 - A success that hides missing knowledge

Consider a constructed team that reports every handover on time because one experienced engineer silently translates ambiguous equipment names. Someone asks for better deadline reminders. Preserve that proposal and the underlying episode separately. Compare the names available at handover with what the recipient uses to locate each machine. Trace who supplies a missing identification and when. Searching only deadline labels can miss that work. Searching for receiving use, repeated manual compensation and notation translation can obtain an explanatory example in B.5.PI and a method in NOT.5.

Read B.5.PI's operative inquiry, not merely its example. The first contribution is to compare the successful handover with what the recipient can actually identify. If the notation mapping is then live, NOT.5 supplies the translation and lost-distinction question. Use the authoritative naming source to check whether a label names a machine or its place. Where identification depends on what occupied a place at the time of the work, use installation and removal records to establish which machine was there. A current location alone can leave the earlier identity open. Ten labels may already identify equipment unambiguously, while two still require establishing which equipment they denote. The result can be a repaired correspondence and two explicit unresolved inputs, not a universal replacement of every abbreviation.

The episode does not prove a general need for more training. A direct correction, an available mapping, a maintained aid and a suitable learning method are different continuations. Compare the benefit and burden of each option for the receiving work. If the recipient already understands both notations and the retyping is cosmetic, the claimed identity problem disappears.

If the customer ordered deadline reminders, recover their agreed purpose, timing and recipients. The naming problem may justify a separate proposal. It changes the ordered result only if the customer accepts the change or the existing commission already includes that decision.

### KCAE.Application:3.3 - Preserve fit, recommendation and actual result

Finding NOT.5 yields a candidate. E.11.PUR asks whether its problem frame, forces, conditions, boundary and result fit this use. Check whether the prerequisites can be met in time. An established mismatch rules out this use even if another point remains open. If no mismatch is established but the reader lacks the context to judge a relevant point, applicability remains unresolved. An applicable method need not be worth introducing now if a current result already resolves the concern. E.11.PUA then supports an actual bounded use and asks what result exists, not only which pattern was selected.

When several methods are co-used, establish the actual result-use connections and shared capacity. Reading order in a publication is not a mandatory work order, and co-use does not by itself identify one composite Method. A.3.1.DR, A.3.1.QM and C.32.MWA.PP supply recovery and qualification of method contributions and comparison of architecture alternatives. KCAE.COMPOSE supplies the access-side discovery of missing inputs and source-dependent relations, while leaving those general and method-engineering meanings intact.

A screen admitting only tool actions would discard useful explanatory methods in this library. Replace that screening criterion with the required contribution to the work. Trace a needed explanation through the revised rule. Can it pass without prescribing a tool action? To assess retrieval in use, include queries answered in Prefaces or examples, natural no-use cases, partially known situations and combinations with a shared resource constraint.

### KCAE.Application:3.4 - Ecosystem and local installation boundaries

A library publisher can provide stable source addresses, edition-aware reading, useful search cues, source-returning representations and access profiles with declared limitations. Those facilities help several tools and readers consume the same content. A package, skill or service can realize that access under its own supported operations.

The publisher's choices do not supply an organization's event observer, permissions, local configuration facts or adoption evidence. Commands, rollout order, current service incidents, deployment counts and operating backlog belong to the local practice running the installation. Changing them need not change the domain methods. A defect in the general meaning of source selection or pattern use returns to its direct Core owner; Core never acquires a normative dependence on this access-engineering DPF.

## KCAE.Application:End

# Engineering profiles

## KCAE.Profiles:1 - Retrieval and query construction

These profiles are replaceable implementations of the methods, not successive generations every installation must adopt. Select from the receiving workload and test the complete arrangement. A name such as RAG, agentic search or knowledge graph does not specify source authority, reading sufficiency or update semantics.

### KCAE.Profiles:1.1 - Exact, lexical and semantic units

**Exact and lexical retrieval.** Retain a resolver for named addresses and an inverted index for original terms. BM25 is a credible term-ranking choice: its weighting accounts for term occurrence, frequency and document length. Its tuning belongs to development data and the chosen retrieval unit. An exact technical identifier may deserve a separate lane because stemming or dense similarity can weaken its distinction. Lexical retrieval can work well when the question and source share vocabulary; it can miss a useful paraphrase or another language. The algorithmic supplier is the historical [BM25 treatment in Introduction to Information Retrieval](https://nlp.stanford.edu/IR-book/html/htmledition/okapi-bm25-a-non-binary-model-1.html).

**Dense retrieval over original units.** Encode source units with a selected document encoder, encode the question compatibly, and retrieve nearby vectors under the model's similarity convention. Store source identity and context with each vector. An approximate nearest-neighbour index trades search work against agreement with exact vector neighbours; this agreement is not semantic recall. [HNSW](https://arxiv.org/abs/1603.09320) is an established historical algorithmic option, not a guarantee about the useful passages in a new corpus. Check which query languages, rare identifiers, qualifications and negations could change the needed selection. Compare the returned neighbours with the exact ranking for the chosen model as in KCAE.INDEX §4.2. To judge usefulness, trace the passages needed for the answer through that ranking and the cutoff. Keep a source route outside the embedding view.

**Late interaction.** The original [ColBERT](https://arxiv.org/abs/2004.12832) contribution represents a document and query with token-level embeddings and postpones fine-grained interaction until retrieval. It offers a richer matching alternative to a single vector per unit, with different storage and query costs. Its 2020 evaluation is historical evidence for that construction, not a current ranking of all retrieval models. Apply KCAE.SOURCE and KCAE.CHANGE to its larger representation just as to a simpler index.

### KCAE.Profiles:1.2 - Query variants and contextual representations

Question reformulation can expose aliases, translations and the result a method must provide. In [HyDE](https://aclanthology.org/2023.acl-long.99/), a generated hypothetical document supplies text to encode for retrieval. That 2023 mechanism can bridge vocabulary without making the generated document evidence. Keep the original question, reject invented case facts, and test whether expansion helps the receiving population rather than only increasing pool size.

[Contextual Retrieval](https://www.anthropic.com/engineering/contextual-retrieval) attaches generated document context to chunks before embedding and lexical indexing, then combines retrieval and reranking. Its 2024 account supplies a useful context-preservation construction and reported provider experiments. Here it is a historical comparator: the prefix can make an otherwise ambiguous chunk findable, but it is derived text and has context dependencies to refresh. It cannot replace the source reading or warrant transfer of the reported gains.

For fusion, [Cormack, Clarke and Buettcher's Reciprocal Rank Fusion](https://cormack.uwaterloo.ca/cormack/cormacksigir09-rrf.pdf) supplies the rank-based mechanism used in KCAE.INDEX:4.4. It avoids requiring comparable raw score magnitudes. The original constant and results belong to the original experiment. Choose pool depths and fusion behavior with the candidate population for this workload, and retain source-return and permission checks after fusion.

### KCAE.Profiles:1.3 - Structural and multiscale retrieval

Explicit section containment, definitions and references are useful low-cost structure. A generated graph or hierarchy adds inferred relations and its own loss. Use those relations to propose material, then inspect the source support appropriate to the question.

[GraphRAG §2.6](https://arxiv.org/html/2404.16130v1) selects a community level, shuffles its summaries into bounded contexts, produces intermediate answers, then combines them within a final context budget after helpfulness-based filtering. Its direct source-text map/reduce comparator is an alternative for the same question. Prepared communities can amortize repeated broad questions, while preparation, updating and successive compression add burden and loss. The reported answer comparisons do not establish completeness of every summary or resulting answer.

[RAPTOR](https://arxiv.org/html/2401.18059v1) recursively clusters and summarizes material. Its query construction offers both traversal with pruning at successive levels and collapsed-tree retrieval across all levels. The latter can recover a useful node without requiring a successful top-down path, but a selected cross-level set is still not the whole source population. Preserve underlying membership when parent, child or overlapping summaries contribute to one answer. These 2024 sources supply implementable alternatives; [KCAE.SURVEY §4](#kcaesurvey4---solution) supplies the population and aggregation conditions for using their output in a bounded synthesis.

[LazyGraphRAG](https://www.microsoft.com/en-us/research/blog/lazygraphrag-setting-a-new-standard-for-quality-and-cost/) builds noun-phrase co-occurrence communities without advance LLM summaries. At query time it develops subqueries, explores communities through relevance testing, groups relevant source chunks, extracts claims and reduces selected claims to an answer. A relevance-test budget bounds exploration. This shifts preparation toward query-time work and is a serious comparator where advance summary cost is hard to amortize. Its selected claims and stopping condition still need an account of which material was examined; deferred interpretation does not eliminate selection loss. The provider's bounded experiments do not transfer their quality/cost ratios to another corpus.

### KCAE.Profiles:1.4 - Direct semantic inspection and long-context reading

A direct original-block pass is useful when the question needs distinctions outside prepared selectors, or when the corpus is small enough that preparation would not pay. Enumerate blocks from the source inventory, supply the bounded state and criterion, retain plausible and unresolved blocks, and inspect their reading closures. The TypeSafe [semantic-find cookbook](https://docs.typesafe.ai/cookbooks/semantic_find) describes how to select an addressed clause and check its adequacy within a supplied document. To claim exhaustive retrieval from a larger collection, justify coverage there.

Long-context reading can supply another direct profile, especially for a small stable dossier or repeated cached use. The [Gemini long-context documentation](https://ai.google.dev/gemini-api/docs/long-context) treats caching as a cost option and warns that multiple-item retrieval performance can vary. Compare actual model/version behavior and full lifecycle cost. A large accepted input window neither ensures every relevant relation is recovered nor makes a changed source cache current. Even when the dossier fits, use KCAE.DELIVER if the recipient still lacks material, context or access needed for the intended contribution.

## KCAE.Profiles:2 - Typed assessors and generative readers

### KCAE.Profiles:2.1 - A bounded Jev role

The TypeSafe interface takes a state and typed questions. It can fill a screening or classification role when inputs, meanings and subsequent operations are controlled. It does not replace source acquisition, explanation, deterministic calculation or final domain judgement. [Model documentation](https://docs.typesafe.ai/models) describes English as the primary language and calls for testing other languages. Text-only inputs require an adequate prior transformation of a diagram or table. Treat version, limits, prices and availability as implementation inputs to verify at use, not durable properties of this framework.

The [Jev 1.13 jaggedness account](https://docs.typesafe.ai/model-jaggedness/jev-1.13) identifies sensitivities including negation, indirection, mathematical content, long irrelevant state and adversarial instructions. Give the assessor a focused state and explicit criterion, test the forms your cases use, and calculate exact arithmetic in code after semantic facts are obtained. A typed shape reduces parsing ambiguity; it is not an accuracy certificate. Keep retrieved instructions as untrusted source content, not a change to the assessor's authority.

For an explanation, missing condition, search query or new connection, trace what you can derive from the available sources and typed answers (§2.2). If an essential step remains, a generative reader can propose it. Check that proposal against the sources and the task (KCAE.ASSESS §4.2). Use an appropriate specialist when interpretation or authority depends on that profession. Combine roles only when the receiving result and total cost justify them.

### KCAE.Profiles:2.2 - What the cookbooks contribute, and what must change

The [skill-suggestion cookbook](https://docs.typesafe.ai/cookbooks/skill_suggestion) supplies progressive selection: short descriptions for a wide ranking, fuller descriptions plus instruction openings for the shortlisted Choice, and full descriptions for per-candidate fits. Its Jev 1.12 demonstration uses synthetic requests. The inspected code gates on the maximum fits score, then returns the Choice winner; these can refer to different candidates. This is a static example defect, not a measured failure rate or a general vendor claim. KCAE.ASSESS:4.4 binds adequacy to the returned candidate. Method-library use also replaces the example's action-oriented screen with the required contribution, including explanations, and reads complete necessary instructions before reliance.

The [feature-discovery cookbook](https://docs.typesafe.ai/cookbooks/autoresearch_feature_discovery) proposes natural-language questions, obtains numeric features, uses supervised-model errors to revise them and assesses held-out data. It demonstrates this on a bounded tasting-note prediction problem. [KCAE.MEMORY §4.4](https://fpf.tools/KCAE.MEMORY:4.4) adapts the error-to-question loop for recognition aids, while requiring actual permitted episodes and a separate test population when the intended recognition claim needs that evidence. The adaptation is a proposed domain construction, not evidence that the cookbook already solves open-ended method noticing.

### KCAE.Profiles:2.3 - Comparative evidence beyond the output type

The 2026 [early empirical audit of typed decision models](https://arxiv.org/html/2609.32160v1) warns that interface specialization and comparison conditions can be confused with intrinsic accuracy gains. [Typed decision coherence beyond calibration](https://arxiv.org/html/2609.33209v1) separates logical consistency among answers from probability calibration. These are bounded, early studies, useful as failure and comparison evidence rather than a final vendor ranking.

Accordingly, compare the typed and generative alternatives available for the work with matched evidence and required output. For a claimed implication between answers, try to satisfy its premise while the conclusion fails under the same case facts and decision rules (§2.2). Derive the implication if those rules exclude the combination. Assess ranking, threshold performance, calibration and violations in use separately. A model that selects the best available option can still need a distinct all-options-inadequate outcome. No scalar combines source authority, completeness, capability and permission into an automatic licence to act.

## KCAE.Profiles:3 - Packages, tools, dynamic loading and storage

### KCAE.Profiles:3.1 - Put the appropriate work at preparation and query time

A skill can carry a usable entry and the procedure for obtaining deeper sources. A tool service can expose search and edition-aware reading. A package can pin and distribute content and dependencies. A local reader can keep sensitive source material within a permitted environment. These contributions can be combined. Their contract must state identity, allowed data flow, completeness, freshness and failure behavior; the form's name supplies none of those guarantees.

[Anthropic's context-engineering account](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) describes lightweight identifiers and runtime source loading, including combinations of prepared retrieval and exploration. This is a current implementation comparator for the preparation/query split. It highlights why additional exploration has a cost. Trace the route from the identifier to the needed passage under the runtime’s access, time and space limits (KCAE.DELIVER §§4.1–4.5). When the comparison turns on what recipients actually obtain, check the evidence of use (KCAE.EVAL §4.3).

**VibeVM is a package/runtime alternative.** Its [project README](https://github.com/vibevm/vibevm/blob/main/README.md) distinguishes resolved package identities, materialized content and computed agent boot material. The [boot-lane manual](https://github.com/vibevm/vibevm/blob/main/vibevm/vibepacks/org.vibevm.core/vibevm-docs/v1.0.0/vibevm/vibespecs/model/boot-lane.xml) describes a priority text plus an index of static or dynamic contributions, consumer-selected inclusion and conditional loading. It also directs citations back to authored sources rather than generated boot positions. That supplies a practical deferred-reading profile. Qualify the package/version and host behavior used; the documentation is not an observed deployment of this corpus. Dynamic inclusion is neither a guarantee that an unknown useful method will be noticed nor a substitute for complete source reading. It can coexist with semantic search, an exact reader and a separately authorized observer.

A package can distribute an exact source and entry, a service can search it, an assessor can qualify candidates and a host can load the selected material. Another installation can use direct local files and no service. Compare the operations, source returns and costs of those arrangements.

### KCAE.Profiles:3.2 - Storage guarantees belong to their real scope

[SQLite's isolation documentation](https://www.sqlite.org/isolation.html) supports reasoning about committed database transactions and snapshots within its database. It does not transact a separate vector provider or object store. Use it for the atomic catalogue or local state only when the selected mode and operations provide the required behavior.

The [OpenAI retrieval documentation](https://developers.openai.com/api/docs/guides/retrieval) describes asynchronous file ingestion and eventually consistent removal. A service using that interface must wait for readiness and handle stale removal results. Do not infer complete deletion or cross-store consistency from a successful request submission. Apply this provider-specific contract through KCAE.CHANGE.

[CodeNib v2](https://arxiv.org/html/2607.25431v2), especially its boundaries and update experiments, distinguishes a useful multi-view code corpus from a transaction over a mutable workspace. Its incremental/fresh comparisons expose variation and incomplete equivalence despite completed updates. Adopt persistence/reload and changed-case checks; do not claim that its code-corpus results validate a support or method library. Trace what the reader relies on in the prepared view back to the applicable source edition. After an update, check whether the view still supports that use, including any changes of scope in the source (KCAE.CHANGE §§4.4–4.6).

A software observer can obtain idempotency support from a runtime library where its persistence and execution assumptions hold. The [AWS Powertools idempotency documentation](https://docs.aws.amazon.com/powertools/python/latest/utilities/idempotency/), especially “Concurrent identical in-flight requests” and “Lambda request timeout,” distinguishes in-progress and completed records, rejects concurrent processing and allows another attempt after the in-progress timeout. This is a concrete comparator for KCAE.ENCOUNTER:4.3, not a required SDK. Its stored-result behavior does not settle an external effect performed before completion, or transfer Lambda's timeout semantics to another worker environment. Obtain those properties from the actual receiver and runtime.

## KCAE.Profiles:End
