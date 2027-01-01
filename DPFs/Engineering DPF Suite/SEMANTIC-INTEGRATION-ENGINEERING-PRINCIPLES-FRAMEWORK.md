# Semantic Integration Engineering Principles Framework

**DocID:** `SIE` within **FPF Library**.

> A domain pattern language for making separately governed meanings and representations usable together for a named receiving use.

- **Author:** Anatoly Levenchuk, with AI-assisted development and review
- **Version:** 22 November 2026
- **Status:** Eternal alpha, open to correction as methods, sources, and applications change. The thirteen Methods support construction of a receiving-use integration, model reuse or development, semantic interfaces, affected-use revalidation, and modular semantic commons.
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) for original framework content; third-party material retains its own terms.
- **Publication:** [FPF Library repository](https://github.com/ailev/FPF)

Use the Readme to enter from a working difficulty, or the Table of Contents to open one available pattern. The Architectural Reference explains how the contributions work together and the scope of their use. For references to this version, use the [Citation](#citation).

# Table of Contents

Use the Readme to follow several methods through a receiving-use problem. Use this Table of Contents when you know the result you need.

`SIE.*` is the PatternID namespace. Numbers are stable addresses, not a Work sequence.

## Public units

| Unit | Reader use |
| :--- | :--- |
| [Semantic Integration Engineering Principles Framework Readme](#semantic-integration-engineering-principles-framework-readme) | Follow connected inspection, provider and semantic-commons uses, including changed premises and partial results. |
| [Citation](#citation) | Cite this edition or one pattern with its PatternID and date. |
| [Semantic Integration Engineering Principles Framework Architectural Reference](#semantic-integration-engineering-principles-framework-architectural-reference) | Understand how the contributions connect, why their boundaries matter, and which combined results the repertoire can support. |
| [SIE.Reference:1](#siereference1---meanings-identifiers-claims-carriers-and-world-side-referents-remain-distinct) | Meanings, identifiers, claims, carriers, and world-side referents remain distinct |
| [SIE.Reference:2](#siereference2---source-authority-and-receiving-authority-remain-separate) | Source authority and receiving authority remain separate |
| [SIE.Reference:3](#siereference3---pattern-relations-do-not-prescribe-a-lifecycle) | Pattern relations do not prescribe a lifecycle |
| [SIE.Reference:4](#siereference4---the-first-whole-result) | The first whole result |
| [SIE.Reference:5](#siereference5---use-the-repertoire-at-the-scale-of-the-missing-result) | Use the repertoire at the scale of the missing result |
| [SIE.Reference:6](#siereference6---qualify-the-combined-arrangement) | Qualify the combined arrangement |
| [SIE.Reference:6.1](#siereference61---a-shared-request-limit-changes-the-provider-result) | A shared request limit changes the provider result |
| [SIE.Reference:7](#siereference7---architectural-rationale) | Architectural Rationale |
| [SIE.Reference:7.1](#siereference71---source-contributions-behind-the-arrangement) | Source contributions behind the arrangement |
| [SIE.Reference:8](#siereference8---costs-perspectives-and-correction) | Costs, perspectives, and correction |
| [SIE.Reference:9](#siereference9---before-relying-on-the-whole-result) | Before relying on the whole result |
| [SIE.Reference:10](#siereference10---intended-use-and-ordinary-non-use) | Intended use and ordinary non-use |
| [SIE.Reference:11](#siereference11---patternid-and-reader-order) | PatternID and reader order |
| [SIE.Reference:12](#siereference12---supplied-pattern-repertoire) | Supplied pattern repertoire |
| [SIE.Reference:13](#siereference13---package-anatomy-and-direct-result-relations) | Package anatomy and direct result relations |
| [SIE.Reference:14](#siereference14---pattern-selection-and-first-returned-result) | Pattern selection and first returned result |
| [SIE.Reference:15](#siereference15---related-modeling-and-engineering-work) | Related modeling and engineering work |
| [SIE.Reference:16](#siereference16---fpf-neighboring-practice-and-authority-boundaries) | FPF, neighboring practice, and authority boundaries |
| [SIE.Reference:17](#siereference17---representative-case-coverage) | Representative case coverage |
| [SIE.Reference:18](#siereference18---publication-boundary) | Publication boundary |
| [SIE.Sources:1](#siesources1---source-use-and-currentness) | Source use and currentness |
| [SIE.Sources:2](#siesources2---edition-return) | Edition return |
| [Authoritative Pattern Bodies](#sie1---bound-the-receiving-use-and-semantic-contract) | Use the thirteen SIE bodies under their own entry conditions. |
| [SIE.Application - Cross-Pattern Application](#cross-pattern-application) | Inspect AP242/QIF, semiconductor identity, quality/provenance, high-change-provider, and semantic-commons cases. |
| [Semantic Integration Engineering Principles Framework Sources and Edition Notes](#semantic-integration-engineering-principles-framework-sources-and-edition-notes) | Check package anatomy, availability, sources, neighboring modeling work, owners, and edition limits. |

## Part I - Semantic Integration Engineering Methods

| § | ID & Title | Status | Keywords & Search Queries | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| 1 | [SIE.1 - Bound the Receiving Use and Semantic Contract](#sie1---bound-the-receiving-use-and-semantic-contract) | Stable | What receiving use, semantic loss boundary, authority, and validation obligation govern this integration? | FPF C.37; C.39.RQ; direct receiver and source-owner results |
| 2 | [SIE.2 - Recover and Qualify Source Semantics and Authority](#sie2---recover-and-qualify-source-semantics-and-authority) | Stable | What does each load-bearing source mean, under which edition, effectivity, authority, and access conditions? | SIE.1 or equivalent contract; FPF F.0.1, F.0.2; direct source owners |
| 3 | [SIE.3 - Construct or Reuse a Semantic Model for a Named Use](#sie3---construct-or-reuse-a-semantic-model-for-a-named-use) | Stable | Does an available model answer the receiving questions, or what semantic extension is needed? | SIE.1 or equivalent use; relevant SIE.2 source meanings; participants who can resolve a material uncertainty or whose judgement is required |
| 4 | [SIE.4 - Judge Cross-Source Correspondences and Their Permitted Uses](#sie4---judge-cross-source-correspondences-and-their-permitted-uses) | Stable | Which endpoint relation, difference, or incompatibility is warranted and usable here? | SIE.2; supplied SIE.3 result when required; FPF F.9 |
| 5 | [SIE.5 - Resolve Cross-Source Identity without Erasing Identifier Authority](#sie5---resolve-cross-source-identity-without-erasing-identifier-authority) | Stable | Do these source endpoints concern the same entity at the required grain and interval, or another relation? What can I still conclude if some links are uncertain or the lists overlap only in part? [Test the matches together](#sie5411---what-can-the-records-establish-together). | SIE.2; conditional SIE.4; direct MDM/domain authority inputs |
| 6 | [SIE.6 - Fuse Source-Qualified Claims without Erasing Conflict](#sie6---fuse-source-qualified-claims-without-erasing-conflict) | Stable | How can source claims be composed while preserving scope, authority, uncertainty, conflict, and non-comparability? | SIE.2, SIE.4; SIE.5 when identity is load-bearing; FPF C.2.1, A.10 |
| 7 | [SIE.7 - Specify Semantic Extraction and Transformation Mappings](#sie7---specify-semantic-extraction-and-transformation-mappings) | Stable | Which executable rules preserve the accepted correspondences, identities, claim branches, and losses? | SIE.2, SIE.4; conditional SIE.5 and SIE.6; FPF A.6.3.RT |
| 8 | [SIE.8 - Choose Virtual, Materialized, or Hybrid Semantic Realization](#sie8---choose-virtual-materialized-or-hybrid-semantic-realization) | Stable | Which available realization can meet the semantic, freshness, access, provenance, recovery, and combined resource conditions? | SIE.1, SIE.7; direct Data Engineering, platform, provider, and protection results |
| 9 | [SIE.9 - Connect a Receiving Use through a Semantic Interface](#sie9---connect-a-receiving-use-through-a-semantic-interface) | Stable | Which interface carries the required meanings, branches, provenance, and return paths into receiving Work? Which fields can we omit? How small can the reply be? | SIE.1, SIE.7, SIE.8; conditional SIE.4-SIE.6 results |
| 10 | [SIE.10 - Validate a Semantic Integration Result for Its Receiving Use](#sie10---validate-a-semantic-integration-result-for-its-receiving-use) | Stable | What does the evidence settle about the named receiving use, and which claimed premises still need validation? | SIE.1 or equivalent use; relevant SIE.2-SIE.9 results; direct domain and receiver acceptance criteria |
| 11 | [SIE.11 - Trace Semantic Change and Revalidate Affected Uses](#sie11---trace-semantic-change-and-revalidate-affected-uses) | Stable | Which receiving results depend on the changed semantic premise, and what can now continue? | Changed relied-on premise; relevant SIE.2-SIE.10 results; FPF A.10.1 when discovery is needed |
| 12 | [SIE.12 - Govern Modular Semantic Commons without Universal Authority](#sie12---govern-modular-semantic-commons-without-universal-authority) | Stable | How can users maintain and rely on shared semantic modules and their changes? | Actual shared-module uses; SIE.3, SIE.4, and SIE.11 when their results are needed |
| 13 | [SIE.13 - Construct a Semantic Integration for a Named Receiving Use](#sie13---construct-a-semantic-integration-for-a-named-receiving-use) | Stable | How can we combine the contributions under their joint conditions? Which missing result should we obtain next? [Can we cite a record, send a list or act while the match is open?](#sie13421---who-can-act-if-the-answer-is-clear-but-the-match-is-uncertain) | Receiving need and available results; SIE.1–SIE.11 where their contributions are needed; SIE.12 for actual commons work |

# Semantic Integration Engineering Principles Framework Readme

## Practical entries

To construct a semantic integration from several contributions, use [SIE.13](#sie13---construct-a-semantic-integration-for-a-named-receiving-use). Try answering the recipient’s question from the sources. At the first gap, work back to the missing distinction or contribution. Check it with the others under the same conditions, deliver the supported result and revisit the connections a change affects. Reuse adequate results. If a local result answers the question, stop there. The [worked construction](#sie135---archetypal-grounding) explains why these moves produce a usable whole.


Start from the query, decision or operation that needs a cross-source answer. If the order is for the join itself, start from what the joined records must show. If you are to establish what the join should support, use SIE.1 §4.1 to recover a use or propose one for confirmation. The constructed connections below show how meanings, identity, executable rules, and receiving use constrain one another. Reuse supplied results when their use and conditions still match; open the [Table of Contents](#table-of-contents) for another question or the [pattern-selection guide](#siereference14---pattern-selection-and-first-returned-result) for a missing result.

For each recipient, distinguish the output already specified from what you infer they need for their work. A reference to a field can finish a lookup. Deciding whether to act on that field requires its meaning for the subject and occasion in question. Designing an interface for repeated use also requires choosing which differences in future cases the interface must preserve. An account of what a recipient actually saw or did needs evidence from that occasion.

**We know the answer. Can we cite a record or act on it?** Try to change [which entries belong together](#sie5411---what-can-the-records-establish-together) without contradicting the sources. Then ask [what the recipient can still establish or do](#sie13421---who-can-act-if-the-answer-is-clear-but-the-match-is-uncertain) on what reaches them in time. If a source corrects an entry, [which earlier answers, omissions and decisions depended on it](#sie1347---reopen-changed-reliance-and-reconnect-the-result)?

The [Architectural Reference](#semantic-integration-engineering-principles-framework-architectural-reference) explains the repertoire and its [architectural rationale](#siereference7---architectural-rationale). You can ask an assisting agent: “Explain this and give me your comments in the language of my work, without framework jargon.”

### SIE-INSPECTION - Connect inspection evidence to the configured product

- **Situation:** Product-definition and inspection sources are accessible, but a quality engineer cannot tell which inspection result concerns the feature in the configuration being reviewed.
- **Question:** How can the receiving query return applicable evidence and expose the branches it cannot establish?
- **First useful result or blocker:** The required answer for a named feature, configuration, and effectivity, with the permitted incomplete branches; or the missing configuration or acceptance decision that prevents bounding that answer.
- **Start with:** [SIE.1](#sie1---bound-the-receiving-use-and-semantic-contract) when the receiving question is unsettled; [SIE.10](#sie10---validate-a-semantic-integration-result-for-its-receiving-use) when an existing result fails that question.
- **Stop or return:** Consider the interpretations consistent with the governing records. A complete applicable plan can show that no assignment was made. Hold a feature-specific join open if the interpretations differ on the answer. Where at least one interpretation fits and all give the same answer, return it when the contract accepts it. If no interpretation fits the required records together, resolve the conflict or establish the answer from independent grounds. Return a source-definition gap to its owner, a transformation defect to SIE.7 and the release or inspection-acceptance decision to the engineering or quality authority.

In [APP-SIE-01](#sieapplication1---app-sie-01---ap242-and-qif-product-lifecycle-query), the engineer asks for the QIF plan and result concerning feature `F` in released revision/configuration `R` at effectivity `E`. SIE.1 makes those inputs and the acceptable answer branches explicit. [SIE.2](#sie2---recover-and-qualify-source-semantics-and-authority) then supplies the source editions, local definitions, the rules or assignments that identify the feature, and the authority for each. If the available model cannot distinguish a planned inspection from an observation of that configured feature, [SIE.3](#sie3---construct-or-reuse-a-semantic-model-for-a-named-use) develops that missing distinction and tests it against those cases. An adequate existing model can be reused.

Those meanings allow [SIE.4](#sie4---judge-cross-source-correspondences-and-their-permitted-uses) to state a directed relation: inspection characteristic `C-17` concerns product feature `F-17` under the plan and configuration. [SIE.5](#sie5---resolve-cross-source-identity-without-erasing-identifier-authority) qualifies the feature endpoint at the required grain and effectivity. The relation permits navigation between the records; it does not make a characteristic identical to a product feature. A shared label can suggest a link. If the available plan excerpt leaves the assignment open, retain it as unresolved. If the complete governing plan for that effectivity makes no assignment, report the non-match. [SIE.6](#sie6---fuse-source-qualified-claims-without-erasing-conflict) uses these premises to combine definition, plan, and observation claims while retaining their sources and any conflict.

[SIE.7](#sie7---specify-semantic-extraction-and-transformation-mappings) turns the accepted relations into selection and transformation rules. The rules select the supplied released configuration, preserve both source identifiers, and expose an unknown unit or unmatched feature. [SIE.8](#sie8---choose-virtual-materialized-or-hybrid-semantic-realization) uses those required behaviours when comparing ways to supply the result; [SIE.9](#sie9---connect-a-receiving-use-through-a-semantic-interface) makes their meanings, timestamps, provenance, and failure branches available in the engineer's query.

The constructed application permits a qualified row set with unresolved local-extension and unknown-unit branches shown separately. SIE.10 can support that narrower answer only with matching evidence for all premises on which it relies. For the specified interpretation, apply the engineer’s reading rules to the rows. Do they keep an unknown unit separate from an unmatched feature? For a claim about how an engineer actually read the reply, use evidence of that reading. A different question can finish much earlier: a conversion that returns 1 millimetre for 1 metre fails the stated requirement of 1000 millimetres. That observation settles the question about the output. To choose a repair, compare the applicable rule, its implementation and the unit shown to the receiver. When the released configuration changes, [SIE.11](#sie11---trace-semantic-change-and-revalidate-affected-uses) follows the changed applicability through the relied-on identity, mapping, and receiving tests. The query supplies evidence; the responsible authorities still decide release and acceptance.

### SIE-PROVIDERS - Compare live availability under semantic and access limits

- **Situation:** Two provider APIs both expose an availability number, but their quantities and copying permissions differ from what a purchasing comparison assumes.
- **Question:** What does the buyer need to establish about supply, and what can the interface show from the records it may use?
- **First useful result or blocker:** Each quantity obtained, its provider, what it counts and when it applies. Show what the buyer can compare and where a difference in meaning or a limit on access leaves the question open.
- **Start with:** [SIE.2](#sie2---recover-and-qualify-source-semantics-and-authority) and [SIE.6](#sie6---fuse-source-qualified-claims-without-erasing-conflict) for unsettled meanings and comparison; [SIE.8](#sie8---choose-virtual-materialized-or-hybrid-semantic-realization) when those premises are supplied and realization is the remaining question.
- **Stop or return:** Exclude prohibited copying. If a shared limit defeats the proposed complete retrieval, say which comparison remains due. Supply a permitted partial report, establish another way to answer the question, or show those who can revise the access terms, the implementation or the scope of the enquiry exactly what prevents the comparison. Reopen the affected meaning and interface when a provider changes the quantity it reports.

In the constructed provider case of [APP-SIE-04](#sieapplication4---app-sie-04---high-change-provider-availability-without-a-materialized-graph) and SIE.6, Provider A reports 12 on hand and Provider B reports 9 available to promise. SIE.2 recovers the reservation and horizon rules behind the quantities. [SIE.3](#sie3---construct-or-reuse-a-semantic-model-for-a-named-use) can reuse a model that keeps both measures, providers, units, times, and horizons distinct. [SIE.4](#sie4---judge-cross-source-correspondences-and-their-permitted-uses) supplies the qualified product-family relation. SIE.6 retains separate provider claims: the numbers do not support a common “21 available” total. To name one provider able to supply eight units now, check the product and unit, the time the figure covers and whether the provider could deliver that many on the buyer’s terms. B’s nine suffice if B’s rules and delivery arrangements establish that at least eight are available for this order now. To say B has committed to the order, obtain evidence of that commitment. To name every qualifying provider, settle A's position as well, including reservations. To split an order between them, establish which quantities can be committed together under the buyer's terms.

Both providers prohibit replication. That prohibition is sufficient for SIE.8 to reject a copied availability store. If the question asks which remaining arrangement to use, compare query-time retrieval and any permitted hybrid with their latency, provenance, failure behaviour, and common resource demands. Develop only serious remaining alternatives. For each answer or comparison, identify what would substantiate the claims the buyer will rely on. For instance, check what a provider can establish about a quantity, its meaning and when it applies. Obtain any further evidence needed for the answer or owed under the agreement or applicable rules. For additional inquiry, weigh what it could establish for the choice or its justification against the burden and displaced work.

The [shared-request example](#siereference61---a-shared-request-limit-changes-the-provider-result) assumes four calls for A, four for B, and three for the required common trace, all under one ten-call allowance. The complete answer needs eleven calls before retries. With permission for an incomplete answer, A plus the trace needs seven: [SIE.9](#sie9---connect-a-receiving-use-through-a-semantic-interface) can expose “12 on hand at T” and “B not retrieved”, retaining the source and rule trace. B’s figure is unknown from this reply. Use SIE.10 to check timeliness and derive what the buyer can conclude from the reply and its agreed meanings (SIE.Reference §6.1). If both providers are mandatory, the result is a stop until the allowance or call demand is changed on supported grounds.

Suppose B keeps the same JSON field but changes its promise horizon. [SIE.11](#sie11---trace-semantic-change-and-revalidate-affected-uses) compares the meanings and finds the uses that consume them. An “available now” view returns to claim composition, mapping, interface, and receiving-use validation; a future-planning view may accept the new horizon after checking its own conditions. Product descriptions whose meanings are independent of that quantity can keep their earlier qualification. An inaccessible consumer interpretation remains unresolved. Purchasing decides how to act on the qualified or incomplete answer.

### SIE-COMMONS - Govern shared semantic modules

- **Situation:** Several organizations use a shared classification, and a proposed improvement would change which objects belong to one of its classes.
- **Question:** How can the shared model evolve while each consumer can still identify the meaning its work needs?
- **First useful result or blocker:** The proposed distinction and the users whose questions depend on it, or an unresolved definition or decision right that prevents the change.
- **Start with:** [SIE.12](#sie12---govern-modular-semantic-commons-without-universal-authority), with [SIE.3](#sie3---construct-or-reuse-a-semantic-model-for-a-named-use) for changed model content and [SIE.11](#sie11---trace-semantic-change-and-revalidate-affected-uses) for actual consumer reliance.
- **Stop or return:** Keep incompatible criteria in scoped modules when their users need them. A pair needing only one interface can complete that agreement; shared-module governance is useful when independently maintained modules and users create that further need.

In [APP-SIE-05](#sieapplication5---app-sie-05---a-modular-equipment-classification-commons), two manufacturers and a service partner share equipment classes. A proposal replaces “equipment with a replaceable drive” with “equipment serviced through a replaceable drive module”. Here the criterion is the supported service arrangement. X allows only separate drive replacement. Y also allows drive-module replacement. These cases expose the changed classification: X belongs to the earlier class but not the proposed one, while Y belongs to both.

SIE.3 uses those cases to make the meanings distinguishable. Under the constructed SIE.12 agreement, the authorized maintainers keep `equip:DriveReplaceable` for the earlier meaning and introduce `equip:DriveModuleServiceable` for the new one. Both definitions and their editions remain recoverable. Source owners continue to supply the product descriptions on which membership depends.

SIE.11 follows each consumer's question. The service partner adopts the new class for module-replacement planning, so [SIE.4](#sie4---judge-cross-source-correspondences-and-their-permitted-uses) revisits its correspondences and the query uses the revised relation. [SIE.10](#sie10---validate-a-semantic-integration-result-for-its-receiving-use) checks the integration premises, including the result that admits Y and excludes X. Manufacturer A still needs its spare-drive query under the earlier meaning and can retain matching evidence. The release supplies the access, dependencies, migration information, and notice those uses need. These two completed outcomes leave other consumers' migration to be established where it matters.

## Citation

If you use this edition, cite:

```text
Anatoly Levenchuk, with AI-assisted development and review.
Semantic Integration Engineering Principles Framework.
22 November 2026.
GitHub repository: https://github.com/ailev/FPF
```

For a particular pattern, add its PatternID and title. Retain the edition designation and date, and include a permanent link or stored copy when exact wording matters.

# Semantic Integration Engineering Principles Framework Architectural Reference

Semantic integration is professional Work that makes separately governed meanings and representations usable together for a particular receiver. Its governed object is the maintained semantic-integration arrangement: the use contract, qualified sources and needed model content, correspondences, identity and claim dispositions, executable mappings, realization, interface, validation, and their dependencies and maintenance. An ontology file, mapping table, graph database, registry, API, or pipeline can contribute to that arrangement; none is the whole by itself.

Begin with the query, decision, operation or engineering workflow and its recipients. For a join ordered on its own, establish what the joined records must show and how to check them. To find a use, ask about a recent or intended one. If none is known, trace what each source supplies to a stalled comparison or manual reconciliation. Propose the use and recipient for confirmation (SIE.1 §4.1).

Work back from what recipients must establish or do, separately and together, to the claims, distinctions, sources, authorities, allowable losses, currentness and tests required. State any incompatibility that a common value would hide.

An integration practitioner works with source experts and the receiving engineer, analyst, application team, or other owner of the use. A successful join may still answer the wrong question: the same code can name a product family in one source and a particular item in another, or two availability fields can carry different commitments. At the other extreme, requiring a common ontology or store for every source can delay a small useful answer and suppress a difference the receiver needs. The working problem is to connect the required meanings while keeping their authority, limits, and consequences recoverable.

The main trade-offs follow from that problem. A narrower source cut costs less but may omit a claim that changes the answer. Preserving more distinctions and provenance improves what can be inspected but increases source work, interface detail, and tests. Live access can preserve a source's control while making availability and repeatability harder to obtain; copying can support repeatable queries while adding permission, refresh, correction, and custody obligations. The contract makes these choices answerable to the receiving use. To see which distinctions in §1 a use needs, try following one answer back to the work it describes. For an inspection, locate the part actually examined and the occasion, then compare them with the part and revision the report names. For a lookup of a printed identifier the entry alone may suffice.

## SIE.Reference:1 - Meanings, identifiers, claims, carriers, and world-side referents remain distinct

| Working object | Question it answers | What it does not establish by itself |
| --- | --- | --- |
| term or designation | Which sign is used in one source? | one shared concept or referent |
| concept, type, or relation | Which meaning or classification does the source express? | that another source uses the same meaning |
| schema or semantic model | Which structures and constraints can be represented? | truth of the represented claims or fitness for this receiver |
| identifier | What entity does this entry pick out under the applicable rule or assignment? | cross-source identity, master identity, or authoritative value |
| claim | What is asserted with which scope, interval, source, and uncertainty? | agreement, preference, authorization, or action |
| data item or carrier | Where is a representation recorded or transported? | preservation of meaning through extraction or transformation |
| world-side referent | Which entity or occurrence the claim is about | that two descriptions identify it at the same grain and interval |

## SIE.Reference:2 - Source authority and receiving authority remain separate

A source owner can define a scheme or publish a value without authorizing the receiver's decision. A master-data steward can decide an enterprise identity without deciding product release or recall. The engineering authority can decide configuration and effectivity without owning a cross-source mapping. A data engineering team can operate a pipeline without deciding semantic equivalence. Establish who may make the receiving decision and who carries it out. A purchasing service can apply a rule approved by the buyer or pass the evidence to a buyer authorized to decide the case. One participant can establish a correspondence, approve a use and perform the conversion when its remit and capabilities cover all three. To attribute a particular decision or execution, trace the choice or action to the participant that made it.

Use SIE to make the semantic premises and losses available for inspection, test them for the named use and return unresolved decisions to those authorized to make them.

## SIE.Reference:3 - Pattern relations do not prescribe a lifecycle

The patterns have information dependencies, not one mandatory calendar sequence. `SIE.1` and `SIE.2` often expose the first stop. A practitioner may enter `SIE.5` when the use and source inventory already exist, `SIE.8` when a realization choice is current, or `SIE.10` when an existing interface needs validation. Discovery, alignment, mapping, implementation, and testing can iterate.

Reuse an adequate model. When adequacy is open, obtain a qualified model through `SIE.3`. With `SIE.11` follow changed meanings to dependent uses. A compatible reference repair can finish directly. Use `SIE.12` for participants needing joint maintenance of shared modules. A sufficient local agreement can settle a local interface.

## SIE.Reference:4 - The first whole result

The first useful whole is `SemanticIntegrationPackage@Use`. It is a connected, inspectable set of eight results, not necessarily one file and not necessarily RDF or a graph:

1. use contract;
2. source manifest;
3. correspondence set;
4. cross-source identity disposition when it is load-bearing;
5. source-qualified claim composition;
6. mapping specification;
7. realization and interface;
8. validation account.

The package references any SIE.3 model qualification on which it relies. Preserve identity premises where the answer depends on them; explain their non-use only when it affects interpretation or later reliance. A package may return explicit conflict or non-comparability. Positive validation requires matching evidence for every load-bearing premise of the claimed whole use or contract-permitted subset.

[SIE.13](#sie13---construct-a-semantic-integration-for-a-named-receiving-use) supplies the Method for constructing this whole: derive the needed contributions from the answer, connect their use conditions, obtain the next missing result, and bring the permitted combination into receiving use. The following sections explain the architecture and applications of that Method.

## SIE.Reference:5 - Use the repertoire at the scale of the missing result

The [package anatomy](#siereference13---package-anatomy-and-direct-result-relations) states what must be inspectable when the promised result is a whole semantic interface package. Use the Methods whose results are missing or whose qualifications need reopening. With a supplied use contract and qualified source meanings, [SIE.4](#sie4---judge-cross-source-correspondences-and-their-permitted-uses) can return one warranted correspondence or an incompatibility and stop. With an existing interface and its premises, [SIE.10](#sie10---validate-a-semantic-integration-result-for-its-receiving-use) can identify a failed receiving-use obligation without rebuilding that interface. Reuse an available result when its subject, source editions, use, and conditions still match; reopen the contribution whose premise changed.

Some relations need separate answers even when one practitioner handles them. A correspondence supplies a relation between meanings; [SIE.5](#sie5---resolve-cross-source-identity-without-erasing-identifier-authority) supplies a cross-source identity disposition when the answer depends on the same entity at a particular grain and interval. [SIE.6](#sie6---fuse-source-qualified-claims-without-erasing-conflict) then qualifies the composition of source claims. Identity can hold while claims conflict, and claims can be compared without merging their subjects. [SIE.7](#sie7---specify-semantic-extraction-and-transformation-mappings) specifies executable behavior from those premises; [SIE.8](#sie8---choose-virtual-materialized-or-hybrid-semantic-realization) compares ways of supplying it; [SIE.9](#sie9---connect-a-receiving-use-through-a-semantic-interface) carries the qualified result into the receiver's work. Their results constrain one another, while a defect can return to any supplying pattern.

A bounded interface package needs adequate models, its other load-bearing premises, and the required implementation and validation evidence. The five [applications](#cross-pattern-application) demonstrate interface and shared-module uses. Their differences change the work: AP242/QIF needs configuration and effectivity premises; semiconductor traceability makes identity grain and issuer rules central; an analytic can fail on a unit conversion or hidden default; live provider comparison may need qualified difference and non-comparability instead of a shared value. The shared-equipment commons adds module decisions, dependencies, and semantic change. Each application uses the same repertoire at the scope of its receiving question.

If a required distinction cannot be expressed, SIE.3 reuses, extends, or constructs the needed semantic content. An unresolved source definition still limits the dependent mapping or interface claim. SIE.11 compares changed reliance and obtains the affected domain results; its wider account is conditional on a receiving need. SIE.12 supplies shared-module maintenance and decision arrangements where users require them. The source, implementation, and receiving owners retain their respective returns.

Use [SIE.13:4.1–4.4](#sie1341---establish-what-would-let-the-receiver-continue) when the missing contribution is not yet known or the available results still need to be connected into the receiving answer.

## SIE.Reference:6 - Qualify the combined arrangement

Three questions remain distinct. Is each source meaning, correspondence, identity disposition, or composition rule supported? Does that result permit the particular use made of it? Can all relied-on results and their realization satisfy the receiving contract together? A true relation may be too lossy for one transformation. Two individually current sources may concern different effectivity intervals. Several feasible components may exceed a shared access limit. The relevant bodies answer their local questions; the whole-use conclusion also needs these joins and common conditions.

For the combination, bind the same receiving question and the actual subjects, grain, intervals, source and rule versions, accepted losses, authority, and failure branches. Where contributions use shared requests, credentials, storage, time, or operating support, compare their total demand with the applicable conditions, including required trace and recovery behavior. Establish who may obtain, copy and disclose the required content. For two independent uses of one reply, check that each recipient may receive it and can use it in time. Could they [learn something together](https://fpf.tools/D.7:4.5) that neither could learn alone? Where the terms protect against that inference, test the shared reply with everything they could combine. For a joint result, establish how the contributions count together. An agreed rule may combine independently supplied answers. When participants must exchange information or authorize the result, check those handovers, deadlines and powers. Keep a common source or derivation visible when several results rely on it; repeated citations or passing tests of the same premise are not independent support for a different claim. The realization comparison belongs in [SIE.8, Solution](#sie84---solution) and the bounded validation in [SIE.10, Solution](#sie104---solution). [SIE.13:4.2–4.6](#sie1342---derive-the-required-contributions-from-the-answer) constructs the required connections, obtains missing contributions and returns their combined result to the receiving use.

### SIE.Reference:6.1 - A shared request limit changes the provider result

Consider a constructed variation of [APP-SIE-04](#sieapplication4---app-sie-04---high-change-provider-availability-without-a-materialized-graph). The receiving contract allows an explicitly incomplete purchasing answer. Assume that adequate models and the required source, correspondence, identity, and composition premises have been supplied. Provider A still means “on hand”; provider B means “available to promise”; their claims must keep those meanings. Permissions allow live retrieval and the agreed immediate presentation, but prohibit replication.

For this illustration, four calls retrieve A's required rows, four retrieve B's, and three retrieve the common source and rule trace required even for a partial answer. All calls consume one gateway allowance of ten requests in the agreed request window; none is shared or counted twice. Retries also consume the allowance, and the contract accepts neither a copied cache nor deferral to another window for this answer. Each pair of contributions fits: 8, 7, or 7 calls. The complete answer requires at least 11 before retries, so pairwise feasibility does not establish the whole arrangement.

SIE.8 therefore cannot select that arrangement as supplying the complete result. Under the stated incomplete-answer permission, an A-only result with the required trace uses seven calls before retries and can be proposed with B explicitly marked as not retrieved under the request limit. SIE.9 must preserve A's on-hand meaning and the incomplete branch; it must not render B as zero stock or call the response a complete provider comparison. For example, an A source value `on_hand = 12` observed at `T` becomes a receiving row `12 on hand at T`, with its source and rule trace and the branch `B not retrieved`. It supplies no available-to-promise value.

Before validating this partial answer, use SIE.10 to check the grounds for each claim the buyer will rely on. Check timely delivery of the figure and its trace. Keep the buyer’s reply and other available information fixed. Could reservations change the amount free to order without changing the stock on hand? Could B have zero stock or some stock? Where both possibilities fit, the reply leaves that question open. Check that the agreed reading preserves those limits. If both providers are mandatory, return a stop and the missing result: for example, an access-owner decision changing the allowance or an implementation that demonstrably reduces calls while preserving meanings and trace. Omitting provenance is not an equivalent repair.

The quantities are construction assumptions, not measurements of providers. Actual use needs evidence for the gateway condition, call demand, permissions, freshness, behavior under failure, and the receiver's interpretation. Passing source lookups or several pairwise tests cannot supply that evidence for the whole. A changed allowance reopens the affected realization and use validation; an unchanged correspondence can remain usable.

**Constituent actions in ongoing work.** While processing an exchange, resolving a source identifier can constitute part of interpreting a correspondence, within an ongoing integration of the receiving information. If the receiving use changes from present eligibility to eligibility at an earlier date, a lookup of the present state can leave the earlier state open. Look for evidence of the state then, or establish continuity or reconstruct the changes between the two dates. The team may have parser and database skills but lack the intermediate meaning or temporal-identity account. Supply that contribution through the relevant SIE Method rather than treating a successful query as a successful integration. FPF B.1.5.EW helps recover the connection; SIE.8 and SIE.10 keep the whole arrangement and its warranted validation in view.

## SIE.Reference:7 - Architectural Rationale

The language is organized around the results that make a receiving use possible. Source recovery, relation truth, bounded identity, claim composition, executable semantics, realization, interface, and validation can fail independently and return to different owners. Keeping their Methods directly accessible permits a useful early stop and replacement of one contribution without inventing a new lifecycle for the entire arrangement.

| Serious alternative | When its contribution is enough | Why SIE keeps a different boundary for the combined use |
| --- | --- | --- |
| Use FPF and the owning engineering, data, MDM, or application practice directly | One representation, domain identity, configuration, pipeline, or decision result closes the question. | A recurring cross-source interface question still needs source-qualified correspondences, mappings, interpretation, and receiving-use validation joined together. SIE supplies that remainder and returns the other results to their owners. |
| Treat ontology engineering as the whole practice | The missing result is a model that expresses the required distinctions and questions. | An adequate existing model can support integration without a new ontology. Model construction alone does not supply identity dispositions, claim composition, executable mappings, or a usable interface. SIE.3 supplies that distinct model result. |
| Make a materialized knowledge graph the standard result | Permitted copying, a suitable refresh and correction arrangement, and reproducible queries meet the contract. | A graph is one realization. The live-provider case forbids replication, and useful incompatibility must remain expressible. Conversely, live federation is unsuitable when its access, availability, or repeatability cannot meet the use. |
| Use one canonical enterprise model and master identity | A responsible domain or MDM authority has supplied a bounded common model, identity, or authoritative-value result that the use can rely on. | Integration alone cannot grant that authority or erase local grains, versions, claims, and incompatible meanings. SIE preserves the supplied result's scope and the source identifiers that make correction possible. |
| Collapse the work into one prescribed lifecycle | A local team may use a repeatable plan for a recurring, stable situation. | A direct identity question, realization decision, or validation failure has different inputs and stops. The pattern language preserves those entries and conditional result relations; the local plan remains one use of it. |

The complete repertoire joins model adequacy, semantic interfaces, changed reliance, and commons maintenance through the results each supplies. Completing a small model or interface question remains useful on its own. A continuing service requires its operational results, and a commons requires the rights and dependencies of those who use it.

### SIE.Reference:7.1 - Source contributions behind the arrangement

The [source-use account](#siesources1---source-use-and-currentness) gives the qualified source cut and its dates. Standards, tools and practices each supply parts of the integration method. The receiving question determines which contributions have to work together.

Terminology and registry practice, including [ISO 704:2022](https://www.iso.org/standard/79077.html) and [ISO/IEC 11179-3:2023](https://www.iso.org/standard/78915.html), makes source objects, concepts, definitions, designations, items, and versions distinguishable. SIE.2 adapts that contribution into the smallest inventory needed by the receiver. This improves on schema inspection plus informal recollection: a mapping can point to the operative definition and edition. It still cannot infer a cross-source relation from a registry entry. FPF's source-local meaning and direct Bridge distinctions supply the separate generic questions used by SIE.2 and SIE.4.

[SKOS](https://www.w3.org/TR/skos-reference/) supplies different correspondence forms; [SSSOM 1.0](https://mapping-commons.github.io/sssom/1.0/spec-model/) makes endpoints, predicates, justification, provenance, and source versions inspectable. [OAEI 2025](https://oaei.ontologymatching.org/2025/results/) contributes task-dependent alignment evidence. [SIE.4](#sie411---sota-echoing) uses those contributions to separate candidate generation, direct relation judgment, and a receiving-use qualification. A two-column crosswalk or score can help find a candidate, but the chosen relation, permitted loss, and counterexamples determine whether it can support this transformation. A new endpoint sense or defeating counterexample reopens that row.

[ISO 8000-115:2024](https://www.iso.org/standard/88847.html?browse=tc) contributes identifier ownership, semantics, restrictions, and resolution inputs within its declared scope. [PROV-O](https://www.w3.org/TR/prov-o/) supplies distinctions for derivation, attribution, revision, specialization, and alternate descriptions. SIE.5 and SIE.6 adapt these into two different results: an identity disposition and a source-qualified claim composition. A merged key cannot replace the first, and provenance cannot settle the second's truth or authority. The SEMI and GS1 traceability sources in [SIE.5, SoTA-Echoing](#sie511---sota-echoing) make grain, issuer, and event-time failures concrete; they do not authorize a recall or establish an enterprise master identity.

[R2RML](https://www.w3.org/TR/r2rml/) and [QVT 1.3](https://www.omg.org/spec/QVT/) contribute bounded declarative mapping and transformation forms. The [Ontop line](https://ontop-vkg.org/research/publications.html) demonstrates a virtual realization over mappings. SIE.7 and SIE.8 adapt those contributions into an independently inspectable semantic rule and a choice among whole arrangements. This costs explicit specification and comparison, but it permits an implementation to change while preserving the required behavior. Neither RDF nor MOF nor a graph store is required. Failure of a mapping premise returns to the semantic rule; an implementation discrepancy returns to its implementer.

[SHACL](https://www.w3.org/TR/shacl/) supplies declared graph-constraint tests. [DQV](https://www.w3.org/TR/vocab-dqv/) and the data-quality sources in [SIE.10, SoTA-Echoing](#sie1011---sota-echoing) contribute dimensions, measurements, and process questions. SIE.10 retains their distinct evidence roles and asks what grounds cover the receiving use. A representative replay can supply evidence of the behaviour exercised. A passing shape can coexist with the wrong identity or a concealed stale branch. The arrangement therefore uses categorical pass, narrow, unresolved, and stop results under the contract, rather than a compensating overall score. Evidence for implementation and operation remains necessary when the conclusion relies on actual service behavior.

[LOT](https://doi.org/10.1016/j.engappai.2022.104755) contributes ontology requirements, development, publication, and maintenance to SIE.3. Sufficient model reuse remains a completed result. [LOT4KG](https://lot.linkeddata.es/LOT4KG/) distinguishes ontology work from graph construction and relates changes to dependent mappings, constraints, and validation; SIE.11 uses those relationships for graph realizations. [OBO Foundry principles](https://obofoundry.org/principles/fp-000-summary.html) contribute scoped module, term-stability, maintenance, and communication practices to SIE.12, with their community-specific rules qualified in the source account.

Reconsider the affected choice when a simpler qualified contribution supplies the same result, a represented use repeatedly needs a missing Method, or a source or case defeats a relied-on boundary. When the need is a reusable Method repertoire, [FPF C.39.RP](../../FPF-Spec.md#c39rp---organize-a-repertoire-for-method-development) returns inspectable alternatives, source contributions, relations, and gaps for that comparison; the integration-specific question stays in SIE.

## SIE.Reference:8 - Costs, perspectives, and correction

The gain is an answer whose meanings, sources, qualifications, and unresolved branches can survive into receiving work. The cost is source recovery, explicit relation and loss judgments, trace, implementation evidence, and representative tests. Allow for any evidence or trial the contract requires. Weigh further work against what it could change for the recipient, including the grounds for the same answer. A single correspondence question does not require a service architecture; a claim of a usable whole interface cannot omit a load-bearing identity or provenance obligation merely to stay cheap.

The source cut reflects the receiver's question and the sources practitioners can inspect. A well-documented schema or a familiar formal vocabulary can receive more attention than an inaccessible local rule. Source experts and receiving users may also differ over which distinctions matter. Make missing access, authority, meanings, and perspectives visible in the contract and inventory instead of treating absence as agreement. The five [constructed applications](#siereference17---representative-case-coverage) illustrate how to apply the methods.

If the origin of a discrepancy is unclear, trace what the source supplies through the mapping and its implementation to what the recipient receives. Compare what each step should preserve with what reached the next step (SIE.10 §4.1). Correct the result where the defect arose. Return a hidden default in the mapping rule to SIE.7, an unsafe interpretation of a partial response to SIE.9, unsupported identity to SIE.5 and the required domain authority, and a pipeline discrepancy to Data Engineering. For the AP242/QIF case, [SYSE.13](SYSTEMS-ENGINEERING-PRINCIPLES-FRAMEWORK.md#syse13---establish-configuration-identity-variants-and-effectivity) supplies the decision-specific configuration basis, including actual subjects and effectivity; SIE consumes those premises and can return a mismatch, but does not decide the engineering configuration. The other [owner boundaries](#siereference16---fpf-neighboring-practice-and-authority-boundaries) remain in force. Preserve unaffected qualified contributions and retest what the correction can change.

## SIE.Reference:9 - Before relying on the whole result

Recognition asks which available pattern can supply the next useful result. Assurance asks what supports the receiver’s use of the result. Use the checklists in the selected bodies and inherit their answers only while the subject, content, use, source versions, and relevant conditions match. For a combined package, answer these questions in the account the receiver needs:

- From the delivery and what the receiver can already use, reconstruct the question, supported claims, accepted losses, authority boundary and stopping point. Which words, fields or rules justify each? An early correspondence or inventory result must not be presented as a validated interface.
- Can every load-bearing correspondence, identity disposition, and claim-composition premise be traced through the mapping and interface, with its grain, interval, limits, and unresolved branches? Could different matches support the answer but leave the recipient unable to show the required evidence or choose a permitted action?
- Does the [whole arrangement](#siereference6---qualify-the-combined-arrangement) meet shared semantic, access, resource, currentness, provenance, and failure conditions? Which capability, evidence or authorised decision is still missing, and who can supply it?
- What establishes the meaning, behaviour and receiving interpretation on which the claimed result depends? Derive the permitted readings from the reply, the available context and the rules of use. Check any claim about actual use against existing evidence. Use a discriminating trial if it can settle a consequential question still open about performance, or carry it out when commissioned. A hard failure in a required branch still limits the whole.
- Identify the excluded or unexamined branches and their consequences from the reply and its agreed interpretation. Would any permitted reading support a wider claim than the evidence warrants? In the request-limit example, an A-only answer cannot stand for the complete provider comparison.
- Do a model gap, changed semantic premise, or shared-module decision reach SIE.3, SIE.11, or SIE.12 where needed? Are source, implementation, and receiving decisions returned to their owners, with unresolved dependence made visible?

These questions address the failures in the applications: field-name equivalence, merged identifiers without authority, source claims flattened into one value, healthy transport mistaken for semantic fitness, and missing branches hidden from the receiver. Repair the specific premise or interface, obtain the missing contribution, narrow under the contract, or stop.

## SIE.Reference:10 - Intended use and ordinary non-use

Use this framework when separately governed meanings, identifiers, claims or representations must work together for a recipient. Stop when the result answers the question commissioned. One warranted relation can finish a correspondence request. A prohibition on copying can finish a ruling on a copied store. For a request to supply a workable interface, carry the prohibition back to the permitted alternatives and complete the required connections. If the whole remains unavailable, identify the obligation still open and what prevents it. A useful early answer can be delivered while the rest of the order continues.

Do not use SIE for local modeling with no cross-source receiving-use question, physical data movement, pipeline operation, one application's schema design, master-data authority, product configuration or release, generic representation choice, or the receiver's operational decision. Obtain those results from their owning practices. A local mapping inside one source can remain local unless it changes a cross-source semantic result.

## SIE.Reference:11 - PatternID and reader order

`SIE.*` is the Semantic Integration Engineering PatternID namespace. Numbers are stable addresses, not steps or maturity levels. The Table of Contents gives reader order. A dependency names a result needed by one use; it does not require every lower-numbered body to run.

## SIE.Reference:12 - Supplied pattern repertoire

The repertoire supplies `SIE.1`–`SIE.13`. The model, change, commons and whole-construction entries return these domain results:

- `SIE.3 - Construct or Reuse a Semantic Model for a Named Use`: adequate reuse or the semantic development required by a demonstrated gap.
- `SIE.11 - Trace Semantic Change and Revalidate Affected Uses`: direct affected-use results, with a common account when a receiver needs it.
- `SIE.12 - Govern Modular Semantic Commons without Universal Authority`: a working shared-module arrangement for actual users.
- `SIE.13 - Construct a Semantic Integration for a Named Receiving Use`: the connected semantic integration, including acquisition of missing contributions, joint conditions and its bounded receiving result.


A supplied Method guides the work; an inaccessible source, unresolved meaning, missing right, or absent implementation result can still limit a particular use.

## SIE.Reference:13 - Package anatomy and direct result relations

[SIE.13](#sie13---construct-a-semantic-integration-for-a-named-receiving-use) constructs the whole from the required contributions below. The table identifies results to connect or reuse, not a required new deliverable from every pattern.


| Package part | Supplying body or return | Minimum inspectable content |
| --- | --- | --- |
| use contract | `SIE.1` | receiver, use, answer claims, tolerated loss/uncertainty, freshness/latency/quality, authority, evidence needed and required tests, stop and reopen |
| source manifest | `SIE.2`; SIE.3 qualification when needed | assets, schemes, editions/effectivity, meanings and identifiers used, owners/authority, provenance/access, gaps, and references to required model qualifications |
| correspondence set | `SIE.4` | endpoints, relation or incompatibility, orientation, bounded use, permitted loss, justification, source versions, material counterevidence and any unresolved relations |
| cross-source identity disposition | `SIE.5` | load-bearing endpoints, grain and interval, disposition kind, resolution rules and contexts or assignments and their issuers, evidence, authority boundary, downstream references for the relied-on identity; an explanation of unused identity only when it affects interpretation or later reliance |
| source-qualified claim composition | `SIE.6` | source claims, scope, interval, authority, uncertainty, derivation, relied-on identity premises, comparable/conflicting/non-comparable/unresolved relation, qualified view or explicit conflict |
| mapping specification | `SIE.7` | schemes, accepted semantic inputs, rules, conditions, cardinalities, units/codes, defaults, errors, loss, trace, expected behaviour, any cases needed to distinguish it and any tests due |
| realization and interface | `SIE.8`, `SIE.9` | virtual/materialized/hybrid decision, required implementation result, receiver contract, interpretation, currentness, errors, provenance, access assumptions and return path |
| validation account | `SIE.10` | evidence sufficient for the bounded disposition; every load-bearing layer and required cases for a positive use claim; material unexamined reach, pass/narrow/unresolved/stop, and reopen condition |

`SIE.1 → SIE.2` supplies the use and source cut. `SIE.2 → SIE.3` is conditional. `SIE.2` and any supplied use-fit model feed `SIE.4`–`SIE.6`. `SIE.4` can expose an identity question for `SIE.5` and supplies semantic premises to `SIE.7`. `SIE.5` supplies load-bearing identity premises to `SIE.6`, `SIE.7`, and `SIE.10`. `SIE.6` supplies a qualified composition or explicit conflict branch to `SIE.7` and `SIE.9`. `SIE.7 → SIE.8 → SIE.9 → SIE.10` connects executable semantics to realization, receiver, and bounded validation. SIE.11 revisits only affected reliance, using these dependencies where material. SIE.12 supplies shared-module arrangements when actual users require them. These relations may iterate.

## SIE.Reference:14 - Pattern selection and first returned result

| Working question | Start or return | First result |
| --- | --- | --- |
| How can the required contributions supply the receiving answer together? [Which records may we send and who can act?](#sie13421---who-can-act-if-the-answer-is-clear-but-the-match-is-uncertain) | `SIE.13` | `SemanticIntegrationPackage@Use`, a permitted partial result, or the question still unresolved or the condition that requires a stop |
| What must the recipient establish or do? Which distinctions can we omit without changing that result or its required grounds? | `SIE.1` | `SemanticIntegrationUseContract@Use` |
| What does each source mean and own? | `SIE.2` | `SourceSemanticInventory@Use` |
| Are the available models adequate, or what content must change? | `SIE.3` when adequacy is unsettled | `UseFitSemanticModel@Use` or the condition preventing a model result |
| Which endpoints correspond or remain incompatible? | `SIE.4` | `QualifiedCorrespondenceSet@Use` |
| Which identifiers concern the same entity at this grain and interval? [What follows even if the match stays open?](#sie5411---what-can-the-records-establish-together) | `SIE.5` | `CrossSourceIdentityDisposition@Use` |
| How can governed claims be composed without hiding conflict? | `SIE.6` | `SourceQualifiedClaimFusion@Use` |
| Which executable rules implement the accepted semantics? | `SIE.7` | `ExecutableSemanticMappingSpecification@Use` |
| Should the arrangement be virtual, materialized, or hybrid? | `SIE.8` | `SemanticRealizationDecision@Use` |
| What interface carries the meaning into receiving Work? | `SIE.9` | `ReceivingSemanticInterface@Use` |
| Is the result usable for the named receiver? | `SIE.10` | `SemanticIntegrationValidationAccount@Use` |
| What follows from a changed semantic premise? | `SIE.11` | qualified direct result, scoped gap, or a common affected-use account when needed |
| How should shared semantic modules be maintained? | `SIE.12` for users of the commons | `ModularSemanticCommonsAccount@Community` or the condition preventing the shared arrangement |

## SIE.Reference:15 - Related modeling and engineering work

Use SIE for the contribution that makes separately governed meanings usable together. The following working questions locate that contribution and the decisions that remain with neighboring practices.

| Working question | SIE contribution | Boundary retained |
| --- | --- | --- |
| Terminology and ontology across source models | `SIE.2` recovers source meanings, `SIE.3` qualifies or develops model content for an integration use, and `SIE.4` supplies correspondences | generic terminology, ontology, formal science, and local modeling remain with their direct owners |
| A model needed for a receiving integration answer | `SIE.2`, `SIE.3`, `SIE.4`, `SIE.7`, and `SIE.10` apply when the model supplies a named semantic-integration result | local model construction and research remain outside SIE |
| Formal apparatus needed by a semantic mapping or validation | the required formal apparatus may become a source, mapping, or validation premise | formal modeling itself is not an SIE lifecycle |
| Connected engineering descriptions and changed lifecycle information | SIE can return a qualified semantic interface, mapping package, identity/claim result, or affected-use result | SYSE gives methods for engineering descriptions, configuration, release, assurance and the digital thread. Use Data Engineering for pipeline operation and establish who can act in the undertaking. |

## SIE.Reference:16 - FPF, neighboring practice, and authority boundaries

FPF describes general distinctions for representation, grounding, evidence, source currency, identity, comparison and assurance. Method Engineering offers methods for establishing Method identity, qualification, fit and worth, managing repertoires and variants, and conducting trials, introduction and revision. Use Systems Engineering for engineered systems, descriptions, configuration, integration, release and assurance. Use Data Engineering for extraction, pipeline and service construction, orchestration, observability, reliability and recovery. Establish who actually performs or authorizes the work in the undertaking. MDM and domain authorities determine the master identifiers, authoritative values and survivorship rules within their mandates. Establish facts about the domain from evidence that bears on them. Applications and operating or decision owners govern authorization and risk acceptance within their authority. Establish actual outcomes from the work and its effects.

SIE supplies Methods for use-qualified model content, cross-source meanings and correspondences, identity and claim composition, executable mappings, realization, interfaces, validation, changed semantic reliance, and modular commons. For the action that depends on a result from elsewhere, use adequate evidence or an effective decision already in hand. Obtain missing expertise or evidence where needed. If a decision is outstanding, follow the applicable authorization rule. Act within your mandate or obtain the required decision, which may depend on several parties acting together.

## SIE.Reference:17 - Representative case coverage

The five constructed cases demonstrate the methods. Claims about deployment, analytic validity, provider performance or practical effects need evidence for that claim in its setting. To establish whether a release, recall or other domain decision was made, check who held that authority at the time. Look in the records of that work for what they decided about the items and versions in question, or obtain their account. Where the applicable rule requires a particular act or several parties to decide together, check what establishes that they did so. Keep an unconfirmed decision open.

| Case | What it tests | Boundary for reuse |
| --- | --- | --- |
| AP242/QIF | configuration/effectivity, feature identity, source-qualified composition, mapping, interface, and receiving-use validation | engineering and quality authorities retain release and acceptance; AP242 revision reopens affected premises |
| semiconductor traceability | identifiers from several issuers, the grain and interval of each assignment, conflicting evidence and disclosure limits | MDM/domain and recall authorities retain identity, value, and action |
| quality/provenance | mapping coverage, units, defaults, derivation, currentness, and a representative analytic | Data Engineering and source owners repair their results; quality measures do not decide use alone |
| high-change providers | sufficient model reuse, explicit semantic difference, virtual realization, availability/error branches, changed promise horizon, and non-comparability | providers retain source meanings and permissions; purchasing owns action |
| equipment-classification commons | module boundaries, local correspondences, identification, decision and release rights, semantic change, migration, and notice | contacts communicate; source owners and receiving users retain their respective decisions |

## SIE.Reference:18 - Publication boundary

This publication combines thirteen pattern bodies with the shared reader account. The bodies govern their Methods; the Readme, Architectural Reference, applications, Table of Contents, and boundary account help readers find and combine them.

Use an instructional Guide for sequenced learning and memory formation. Use the Engineering DPF Suite Reference for cross-framework discovery. To obtain a missing SIE result, use the method that supplies it.

For source qualifications, citation and edition information, see the [Sources and Edition Notes](#semantic-integration-engineering-principles-framework-sources-and-edition-notes).

## SIE.Reference:End


# Part I - Semantic Integration Engineering Methods

## SIE.1 - Bound the Receiving Use and Semantic Contract

> **Type:** Method pattern
> **Status:** Stable
> **Normativity:** Normative method guidance within SIE; examples are constructed and non-normative.
>
> **Primary working result:** a `SemanticIntegrationUseContract@Use` that names the receiving use and its recipients, required answer claims, source cut, tolerated loss and uncertainty, currentness, latency, quality, authority, grounds for acceptance and any required tests, stop conditions, and reopen conditions.

### SIE.1:1 - Problem Frame

**Use this when** a request says “integrate the data”, “align the models”, “build the knowledge graph”, or “make one source of truth”, but it is unclear who needs which answer and what they must be able to establish or do with it. Recover which results or means the requester has already prescribed and which design choices remain open. A team can deliver the requested integration while the people or systems using the values still cannot interpret them, rely on them or act on them safely.

The subject is one semantic-integration use: a specified query, decision, operation or engineering workflow and the recipients who use its answer under stated conditions. Recover the use from the commission and the work to be done. Confirm any proposed use with the party entitled to settle it (§4.1). Work back from it to what the answer must establish. The first result is a bounded contract that lets later workers decide which semantic loss, source age, unresolved row, and test outcome are acceptable.

The practical gain is a testable stopping rule before source, ontology, mapping, or platform choices accumulate. Do not use this pattern to authorize the receiving decision, decide product configuration, choose master identity, operate a data pipeline, or define generic evidence law. Obtain those results from their owners. Do not reopen a current contract merely because another source exists; reopen it when the receiver, use, answer, conditions, authority, or acceptance boundary changes.

### SIE.1:2 - Problem

Without a receiving-use contract, “semantic integration” expands toward every source and every possible reuse. Similar labels are merged without a loss budget, freshness is treated as an implementation detail, and a passing schema or sample query is reported as success. The project cannot distinguish an informative unmatched row from a defect, or a harmless delay from a stale answer that changes action.

Technology then supplies the hidden contract. A graph platform encourages graph-shaped outputs, a warehouse encourages copying, and an API encourages whichever fields are easiest to expose. None says which answer claims the receiver may rely on, who owns them, or when the correct result is to stop.

### SIE.1:3 - Forces

| Force | Tension |
| --- | --- |
| Breadth | More sources may enable future reuse, while every added source creates meanings, authority, currentness, and validation obligations. |
| Speed | A quick join can demonstrate access, while early conflation makes later correction expensive and hard to trace. |
| Loss | A useful common view often coarsens detail, while silent loss can reverse a decision or erase incompatibility. |
| Freshness and latency | Query-time access can be current but slow or fragile; copied data can be fast but stale and harder to govern. |
| Authority | Source owners, integrators, and receivers contribute different decisions; having access to or custody of a source gives no additional decision rights by itself. |
| Assurance | The receiver needs grounds that cover the promised use. Observing a few successful queries can leave an allowed branch unexamined. |
| Reuse | A broad contract appears reusable, while a small contract is easier to validate and reopen. |

### SIE.1:4 - Solution

*Work from the query to the finding or action it must support. Group the situations by what the recipient can tell in time, including the reply. What finding can they justify or what action can they take across each whole group? The terms of use determine whether that is enough.*

The semantic contract states what counts as a usable answer, including any permitted partial result. Work back from that use to the source contexts, meanings, permitted losses, service conditions and authority the answer requires. Whether any available arrangement can meet those terms remains to be established.

#### SIE.1:4.1 - Pattern-Use Unfolding

1. **Establish what the integration must deliver and for whom.** If only a join or model has been ordered, use the requested result and the terms for checking it. Leave further uses open. When the order leaves you to establish what the integration must support, trace a recent or intended use from its request to the work that consumes the result. Ask the requester about missing steps or commitments that affect the contract. If no one has proposed a use yet, inspect a result each source can supply and follow it to work that might need them together. Look for a comparison, handover or check that stalls or requires manual reconciliation. Propose the question and its recipient for confirmation. For each identified use, name the System or role that will use the result, the query, decision, operation, or workflow, the horizon, and the answer due and any separately useful intermediate result. For separate receiving decisions, establish what each recipient may see and accept by its deadline. For one joint result, identify whose contributions count under which rule and whether participants must exchange them or agree. One result can serve both uses if it meets both sets of conditions and the conditions on joint delivery.
2. **Express the answer as a test of use.** Given the situation and query, what must the recipient be able to establish or do by when? Specify the acceptable replies through the claims they must support, including scope, grain, effective interval and any evidence or form owed. Keep the value, its provenance, the authority for it and the receiver’s decision distinct. For behaviour under design this is [the acceptance test](https://fpf.tools/SYSE.2:4.0). Compare what the test would accept with what the receiving work requires (steps 4–7). Resolve any open terms with those entitled to decide them and obtain any required confirmation.
3. **Select the source cut.** If a source is missing, trace the claim to the event, rule or measurement that could establish it. Ask who records or defines it and where. Name the governed contexts and candidate sources required by the contract or able to affect the result or its grounds. Mark sources whose inclusion is uncertain rather than adding them silently.
4. **Choose which distinctions to preserve.** Hold the local value fixed and vary the object or work in which it occurs. Then hold the whole result fixed and vary its parts, timing or allocation. Which change would alter the requested finding, a recipient's permitted action or the grounds needed for either? Use those differences to select the entity kinds, part relations, model constraints and source claims needed at each scale. For a proposed coarser answer, check the agreed criterion over its full scope (step 7). If the recipient must retain a choice of responses, check which options they can still identify, justify and carry out. What has to be prepared before they decide? Try keeping each promised option available from that same preparation. One common response can suffice when only one is owed.
5. **Establish how current, prompt, available and accurate the answer must be.** Apply the limits in force, including any other measures of quality specified for this use. To find out whether the work calls for a time limit, try a later reply or an older observation. Could the receiver lose a warranted answer or the opportunity to act? If so, work back from when the receiver needs to finish, allowing time to interpret and use the answer. To bound the age of the information, trace what could change between the source event and that use. A fast reply can still be stale. Compare the resulting bounds with any limits already set by a rule or agreement. Where the choice is open, derive candidate limits for all the receiving systems and propose them to those entitled to set the terms. Mark what remains unsettled. Distinguish a deadline for one query, a bound for every admitted request and a percentile over a specified workload. For a target fraction of successes, define the population before any choice of which requests to serve. Specify what counts as one success for that target. Apply the agreed counting rule to refusals, retries and missing observations. If the rule is open, trace what the target is meant to secure for the recipient. Would an on-time partial reply deliver that? Whose losses would disappear if you counted only the requests served? Check separately what is owed on each request.
6. **Recover authority, permission, and protection boundaries.** Name who defines source meanings, who may grant access, who decides identities or authoritative values, who accepts semantic loss, and who owns the receiving action. Where the terms restrict inference, whose observations count together, what must remain open to them and for how long? Identify any missing authority or permission that blocks the use.
7. **Check what the test distinguishes.** Group the possible situations by what the recipient can tell in time, including the reply. When designing a deterministic rule, use one choice per group. To assess a guarantee for an existing rule, include every choice it leaves open. Check permissions and any evidence owed in each case.

   For an exact answer the cases in a group must agree. To design a guaranteed response, find one permitted choice that works throughout the group. If further decisions follow, find a plan that works from there in every case, using only what each participant can tell when choosing. To establish a guarantee for an existing rule, show that the rule provides a response in every required case and that every course it allows meets the agreed terms (SIE.3 §4.1). If each case allows a successful choice but none works throughout the group, could a reply help the recipient tell the cases apart in time or [make a common action possible](#sie951---when-does-the-desk-need-the-certificate)? If even knowing the case would leave no successful choice under the proposed arrangement, trace what prevents the recipient from acting. Look for another permitted way to achieve the effect, including a handover that supplies what is missing. Take any proposed change to the agreed use to those authorized to revise it.

   For a target fraction, assess the choice rule across the agreed population. Count successes under that rule and compare the result with the target ([§5.1](#sie151---which-service-should-get-the-query)). A late reply can defeat a guarantee yet leave the target within reach. If the rule falls short, [check what other choices could achieve](#sie941---pattern-use-unfolding) on the same information before requiring a new distinction. Consider a [different handover](#sie13421---who-can-act-if-the-answer-is-clear-but-the-match-is-uncertain) or agree on a narrower use where needed.

   Check what a definition, plan, proven bound or earlier observation settles. To choose a test, start with a permitted reply. Change one condition that would invalidate it while leaving the tempting match, such as the label or value, in place. Also try combinations of errors that could hide each other. State the expected response for each challenge. [SIE.10 §4.1](https://fpf.tools/SIE.10:4.1) covers the remaining evidence and any trial owed in its own right.
8. **State pass, narrow, unresolved, and stop outcomes.** Where the receiver accepts a bounded subset or a finding of incompatibility, state what can be delivered on those terms. Identify which required answer an unavailable meaning, edition, authority, permission or acceptance rule prevents. Return a common conclusion if the premises admit at least one interpretation and all admissible interpretations warrant it. Keep an unresolved required answer visible when delivering a permitted subset.
9. **State reopen conditions and next result.** Identify what would show that the proposed use or its grounds have changed and who may revise the terms. Distinguish a change already covered by those terms from one that needs a new decision. Name the smallest next result, often `SourceSemanticInventory@Use` from `SIE.2`.

#### SIE.1:4.2 - Record the Result

| Contract position | Required content |
| --- | --- |
| receiver and use | named recipients, query or operation, horizon, work each must complete, and any partial result they can use |
| answer claims | required propositions or fields, grain, scope, interval/effectivity, evidence or form, and any action served |
| source cut | governed contexts, candidate assets, inclusion reason, and known access limits |
| semantic boundary | distinctions to preserve, permitted loss, uncertainty treatment, unmatched/incompatible behavior |
| service conditions | freshness, response time, availability, recovery and quality limits needed for the use, their grounds and any limits already in force |
| authority and protection | authority over meanings, identifiers, values, access, loss and action, permissions and protections in force, including any limits on what recipients may learn together and for how long |
| validation | conditions, query, acceptable responses, their use and the evidence needed, including any new performance owed |
| disposition | pass, narrow, unresolved, or stop rules; next result and observable reopen conditions |

#### SIE.1:4.3 - What Changes in Practice

The team stops treating integration scope as the set of reachable sources. Every later correspondence, identity disposition, mapping rule, realization, interface field, and validation claim must answer to a named receiving use and loss boundary. When the receiving contract allows it, an explicit unmatched or incompatible result answers the question.

### SIE.1:5 - Archetypal Grounding - AP242/QIF Configuration Query

A quality engineer asks which QIF inspection plan and result concern feature `F` in released AP242 product-definition revision/configuration `R` at effectivity `E`. The initial request is “connect PLM and quality data in a knowledge graph.” In this case the engineer confirms that the graph is a suggested means and asks for the review answer. If a graph is itself an agreed deliverable, the contract retains it alongside any required evidence return. The resulting review contract is given below.

| Position | Constructed value |
| --- | --- |
| receiver/use | quality engineer preparing an evidence return for one configuration-bound review; query by revision/configuration, feature, and effectivity |
| answer claims | AP242 feature identifier and configuration/effectivity claim; QIF plan, characteristic, and result identifiers; relation disposition; source edition; timestamp; provenance; unmatched/incompatible status |
| preserved distinctions | product feature versus inspection characteristic; definition versus performed result; revision versus configuration; applicability/effectivity; source identifier and issuer; plan versus result |
| tolerated loss | display may coarsen source-local labels after exact identifiers and relations remain available; no unmatched feature or incompatible characteristic may become a positive relation. For this constructed evidence-return review, the receiver permits the qualified row set with unresolved local-extension and unknown-unit branches shown separately |
| currentness and latency | for this constructed review at time T, the receiver requires the released AP242 configuration applicable to the review, QIF observations from T minus 24 hours through T, and a response to this review query within two seconds. |
| authority | in this project the configuration authority identifies the applicable released configuration and effectivity, the quality authority decides inspection acceptance, and the integration team qualifies the mapping against the source definitions |
| tests | Qualify the supported match. Return unmatched or incompatible as such. Withhold a result for the wrong revision. Report stale data, missing provenance, an unknown unit and an unresolved extension even in combination. Signal an incomplete query on timeout. |
| stop/reopen | withhold each dependent result when the remaining configuration, effectivity, edition, identity, permission or acceptance uncertainty changes its use. Reopen when a relied-on AP242/QIF edition, review use or protected condition changes. |

Hold the feature label and measured value fixed. Move the result to an obsolete revision. Under the contract the revision must match R. Follow both returns through the acceptance rules. A rule that admits the obsolete result loses that distinction. To establish what the interface actually accepted, use evidence of its handling of both returns ([SIE.10 §5.1](https://fpf.tools/SIE.10:5.1)). This contract specifies the test. The applicable edition and its status come from SIE.2.

#### SIE.1:5.1 - Which service should get the query?

Each reply must still concern the right configuration and give the specified evidence. Consider a separate timing decision for twenty inspection queries. The dispatcher must choose one of two permitted services for each query. Both supply the right answers with the required evidence. For this fixed workload assume we know how each service would perform on each query, independently of the other choices. East would answer nineteen within two seconds, West just the remaining one. The dispatcher sees the same routing information for every query and has no other way to distinguish them before choosing. Use a deterministic routing rule here. On identical information it must make the same choice.

If at least nineteen must arrive in time, always choosing East works. Now require every reply within two seconds. Neither constant choice works. Suppose the source knows which query needs West and can flag it before routing, with permission and within the same time budget. Forward that query to West and the others to East. [When is the extra field worth sending?](#sie941---pattern-use-unfolding)

Return to the target of nineteen. If East lacks permission to receive one query, sending all twenty there is forbidden even if East would answer every one in time. If a required configuration reference is missing on a late answer, the evidence obligation still fails. The timing allowance changes neither condition.

### SIE.1:6 - Bias-Annotation

| Lens | Likely drift | Repair |
| --- | --- | --- |
| Governance | The integration team silently accepts loss or acts as source/value authority. | Name each decision subject and the direct authority relation; make absence a blocker. |
| Architecture | Platform boundaries define the semantic use. | Begin from the receiving result and keep realization alternatives open. |
| Ontology/Epistemology | A shared label or data field is treated as a shared meaning or true claim. | State answer claims, source contexts, preserved distinctions, and uncertainty separately. |
| Pragmatics | The contract becomes a complete requirements catalogue rather than a decision tool. | Consider a possible reply to the receiver’s question (§4.1). Could the same reply cover different recipients, times or assignments? Check the combinations the work permits. Keep the terms imposed by the commission and applicable rules. Also keep distinctions that can affect the result, its grounds, permitted use or when work must stop. |
| Didactics | Readers infer that SIE.1 must precede every other pattern. | Enter directly elsewhere when an equivalent current contract exists; verify compatibility instead of repeating it. |

### SIE.1:7 - Conformance Checklist

- [ ] The receiving Work and its recipients are explicit. What must each obtain, establish or do? If the order is for the join or model alone, what must it show and how will it be checked?
- [ ] The required answer and any useful intermediate result are expressed at the subject, grain, scope and interval the receiver needs.
- [ ] The source cut is justified by the use rather than by reachability.
- [ ] Preserved distinctions, permitted loss, uncertainty, and unmatched/incompatible behavior are explicit.
- [ ] Currentness, latency, availability, recovery, and quality are included where required for the result or its use.
- [ ] Meaning, identity/value, access, semantic-loss, and receiving-action authorities remain distinct.
- [ ] The proposed evidence covers the claimed distinction. Selected tests have expected outcomes, and any separately commissioned trial is specified. A target over a population and conditions on each reply are checked on their own terms.
- [ ] Pass, narrow, unresolved, stop, next-result, and reopen rules are stated.
- [ ] The contract claims no correspondence, implementation, validation, authorization, or outcome that has not been obtained.

### SIE.1:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | Repair |
| --- | --- |
| “Integrate all enterprise data.” | Name the required result and who will use it. Include the sources needed to establish or qualify it. |
| “The knowledge graph is the deliverable.” | If the receiver requires a graph, retain it and state what they must be able to recover from it. Otherwise compare ways to supply the requested answers. |
| “No information loss.” | Specify what must be recoverable. If the exact source is owed, check what the recipient obtains against the specified edition. If the recipient must be able to reconstruct the source from a representation, give a reconstruction using only that representation and what else the recipient has. Show that it recovers every source in scope, including the connections among its parts. If two distinct permitted originals yield the same available information, exact recovery of both is impossible. For a particular use, test the distinctions it needs (§4.1). |
| “Real time.” | Bound the age of the source information when the receiver uses it. Bound the delay from request to reply separately (§4.1, step 5). |
| “Single source of truth.” | Name source, identity, and value authorities and the claims each may establish. |
| “Every test must return a row.” | Define legitimate unmatched, incompatible, unavailable, and stop branches. |

### SIE.1:9 - Consequences

The contract limits source fan-out, makes semantic loss and authority visible, and gives implementation and validation a shared target. It can stop an integration before expensive model or platform work. It also makes conflicts and narrow usable subsets publishable outcomes.

The cost is early negotiation about the receiver, evidence, loss, and stop conditions. Some attractive future reuse remains outside the first package and must earn its own contract or compatible extension.

### SIE.1:10 - Rationale

Semantic adequacy is relative to a use. The receiving action, answer claim, source context, permitted loss and authority determine what evidence will establish a successful integration. Beginning there prevents a carrier choice from becoming an implicit ontology, authority model, and acceptance rule.

### SIE.1:11 - SoTA-Echoing

Which source distinctions matter? In §4.1 steps 2, 4 and 7, **adapt** [SYSE.2 §4.3](https://fpf.tools/SYSE.2:4.3) to derive tests of the exchange from the work the answer must support. Selecting fields from the chosen platform alone lets an unavailable distinction disappear from the promise. Trace each admissible reply to what the recipient could establish or do. Involve the recipient where the intended use is unsettled or evidence of actual uptake matters. Reuse a contract that already distinguishes the cases and covers the loss and authority decisions.

| Source line | Adopt, adapt, or reject | Role and limit |
| --- | --- | --- |
| Current FPF `C.37` | adopt | Bounds representation selection and co-use to a named use; does not supply the SIE package or application authority. |
| Current `C.39.RQ` | adapt | Situational criteria help state receiving Work and fit conditions; SIE adds semantic endpoints, loss, source, authority, and layered tests. |
| [DQV](https://www.w3.org/TR/vocab-dqv/) and [ISO/IEC 25012:2008](https://www.iso.org/standard/35736.html) | adapt | Supply quality dimensions and vocabulary; the contract selects only dimensions that change this use. |
| [Data on the Web Best Practices](https://www.w3.org/TR/dwbp/) | adapt | Contributes provenance, version, access, and reuse questions; no Web publication form is mandatory. |
| platform-first “single source of truth” | reject as default | A carrier and custody arrangement cannot establish cross-source meaning, authority, or receiving-use adequacy. |

Reopen this pattern when representative uses cannot express action-changing loss, authority, or validation obligations through the contract positions, or when a source line supplies a materially better first result.

### SIE.1:12 - Relations

- `SIE.2` consumes the source cut, answer claims, distinctions, and currentness questions to produce `SourceSemanticInventory@Use`.
- `SIE.4`–`SIE.10` consume the compatible contract positions relevant to their results; none may silently widen the receiver or accepted loss.
- `C.37` governs generic use-bounded representation selection. `A.10` and `A.10.1` govern evidence/provenance and generic affected-use questions.
- Identify the parties entrusted with the application, engineering and operating decisions, including any acceptance reserved to quality, safety or legal authorities. Use their effective decisions within their stated scope.
- A changed contract reopens the package branches that rely on the changed premise. `SIE.11` supplies affected-use discovery and integration revalidation where the affected results still need to be established.

### SIE.1:End

## SIE.2 - Recover and Qualify Source Semantics and Authority

> **Type:** Method pattern
> **Status:** Stable
> **Normativity:** Normative method guidance within SIE; examples are constructed and non-normative.
>
> **Primary working result:** a `SourceSemanticInventory@Use` that records the load-bearing source assets, local meanings, schemes, editions and effectivity, identifiers, claims, owners and authority scope, provenance, access, currentness, gaps, and any question or result to return to the responsible owner for this integration use.

### SIE.2:1 - Problem Frame

**Use this when** a bounded integration use exists, yet endpoint meanings are being inferred from labels, column names, class names, diagrams, sample values, or undocumented organizational knowledge. The recognizable failure is a mapping that runs while joining different concepts, editions, grains, or authority scopes.

Identify the source-local semantic premises on which the receiving use depends. The first move is to select one load-bearing source asset and recover its scheme, edition or effectivity, meaning, owner, authority, provenance, and access conditions. The first result is an inventory that identifies the usable premises and what is missing.

Distinguish what a source says, what an integrator infers and what another owner must decide. Do not use SIE.2 to construct an ontology, establish a cross-source correspondence, decide identity, fuse claims, or judge receiving-use adequacy. If model adequacy for a required distinction remains unsettled, request `UseFitSemanticModel@Use` from `SIE.3` or another qualified direct provider. Adequate reuse can finish that question; a missing distinction may require extension or construction.

### SIE.2:2 - Problem

Source inventories often list files and endpoints but omit the meanings that make their values usable. A table called `feature`, an API field called `available`, and an identifier called `partNumber` appear self-describing. Their meanings may depend on an edition, profile, configuration, interval, issuer, lifecycle state, organizational rule, or local extension.

When those dependencies are hidden, later workers can neither justify a correspondence nor trace a failure. A changed source looks like a schema defect even when the meaning changed; an access right is mistaken for authority; and a provenance record is mistaken for truth.

### SIE.2:3 - Forces

| Force | Tension |
| --- | --- |
| Selectivity | Reading every source is infeasible, while skipping one load-bearing definition can invalidate the package. |
| Formal and operative meaning | Standards and schemas provide inspectable definitions, while actual profiles, extensions, and Work can narrow or alter use. |
| Edition and effectivity | A stable name aids reuse, while its meaning or applicability can change across revisions, profiles, configurations, and intervals. |
| Authority | Publishers and stewards define bounded schemes or values, while the receiver may need a decision outside their scope. |
| Access | A source may be meaningful but unavailable, restricted, delayed, or legally unusable for the proposed integration. |
| Adequacy | Existing models reduce construction work, while forcing an inadequate model hides a semantic gap. |

### SIE.2:4 - Solution

Recover source semantics at the smallest grain that can change the receiving answer. Take a value the recipient needs. Follow it back from the file or screen to the rule for making that entry and to the object, event or other subject it describes. For example, does a part number on an order tell us which unit was fitted? Use SIE.Reference §1 to distinguish the term, concept, type, relation, schema, model, claim, data item, carrier, identifier and referent as needed. Qualify each relied-on premise by source identity, edition/effectivity, authority scope, provenance, access, currentness, and known gaps.

#### SIE.2:4.1 - Pattern-Use Unfolding

1. **Take the source cut from the use contract.** Include the sources due under the contract. Add others where they can affect an answer, its grounds, a test, a permitted loss or a decision to stop.
2. **Identify the source asset and carrier.** Record publisher or owning System, title or endpoint, profile/module, version or edition, publication and effectivity, retrieval location, and carrier kind. Keep the asset distinct from the concepts and claims it carries.
3. **Recover the local scheme and scope.** State the domain, population, lifecycle state, configuration, jurisdiction, or Work context in which the source definitions apply.
4. **Recover exact meanings.** For every load-bearing endpoint, record the designation, definition or operative rule, type/relation role, units or codes, and unresolved ambiguity. Where meanings compete, vary the object or event under the two proposed rules. They may give different entries, as for stock already reserved for another order, or support different inferences from the same entry. Compare the predictions with the operative definition and, for claims about practice, with observations of how such entries were made. Use source-local language before normalizing it.
5. **Resolve an identifier for this use.** Identify the entry, the kind and grain of entity it can designate, and the restrictions on its use. For an issued identifier, recover the applicable assignment, its authority and its interval. For a designation resolved by a rule, establish that rule and the context in which it picks out an entity. If the sources form or resolve entries differently for this use, compare their [languages of designations](../../FPF-Spec.md#e52l---languages-expressions-and-interpretation). When the rules agree, use that agreement and examine the particular bindings. State what remains unknown.
6. **Separate claims, data, and provenance.** Record which claim a data item represents, its scope and time, how it was derived, who or what supplied it, and which uncertainty or status accompanies it. Trace how the source obtained the entry, including defaults and corrections. Try producing the same entry under another permitted history, including one in which the supposed event never happened. Establish what the source would record, revise or omit under the rules then in force. To infer that the event occurred, check the reliability of that process for this use. Before inferring absence from a missing entry, check whether every qualifying event would have appeared in the material examined (§11).
7. **Recover authority and access.** Identify who sets the source conventions, who can issue or reassign an identifier, who decides authoritative values and who may approve extensions, grant access or authorize receiving use. Mark unsupported assumptions.
8. **Assess currentness and use adequacy.** Compare the source premise with the contract. State whether it is adequate, adequate only under conditions, unresolved, obsolete for this use, inaccessible, or missing.
9. **Locate the gap.** If the model cannot express a required distinction, request `UseFitSemanticModel@Use`. If the model allows the distinction but the source leaves the fact unknown, identify the observation or record that would settle it and who can obtain it.
10. **Record dependencies and next results.** Identify the exact definitions, editions, authority facts, and gaps consumed by `SIE.4`–`SIE.10`, plus observations that reopen this inventory.

#### SIE.2:4.2 - Record the Result

| Inventory position | Required content |
| --- | --- |
| source identity | owning/publishing System, asset or endpoint, profile/module, carrier, location |
| edition and applicability | version/edition, publication, effectivity/configuration/interval, local extension status |
| local semantic endpoints | designation, definition or operative rule, type/relation role, scope, a discriminating example or counterexample where ambiguity matters, units/codes |
| identifiers | entry and applicable syntax, resolution rule and context or assignment and its authority, use restrictions, entity grain, relevant interval and supported or unresolved referent |
| claims and data | source claim, represented data item, scope/time, uncertainty/status, derivation and provenance |
| authority and access | meaning, identifier, value, extension, access, and receiving-use authority scopes |
| qualification | adequate, conditional, unresolved, obsolete, inaccessible, missing, or model-gap return with reason |
| dependency and reopen | consuming package rows, known gaps, next result, and source/edition/meaning changes that reopen |

#### SIE.2:4.3 - What Changes in Practice

Mappings are grounded in the recovered source meanings. A later correspondence or transformation can point to exact source-local endpoints and editions, and a failure can return to the owner of the missing meaning, authority, access, or model. An inventory row can be useful even when its disposition is unresolved or inaccessible.

### SIE.2:5 - Archetypal Grounding - AP242 and QIF Source Cut

For the AP242/QIF query in `SIE.1`, the team inventories only source premises that can change the configuration-bound answer.

| Source row | Qualification for the constructed use |
| --- | --- |
| AP242:2025 edition 4 | Product-definition, configuration/change, and effectivity source for the case. Record the official publication identity and current stage 90.92, “to be revised”. The published edition supplies the model definitions. The project’s configuration decision or its governing rule establishes which released configuration applies to this query. |
| local AP242 exchange/profile | Record the exact application protocol/profile, implementation conventions, export version, local extensions, identifiers, and configuration/effectivity fields supplied. The standard title alone does not establish those facts. |
| QIF source | Record the applicable ISO 23952:2020 carrier/profile, plan, characteristic, and result meanings, identifiers, measurement context, status, and local quality authority. A QIF result identifier does not establish AP242 feature identity. |
| local source records | Record export or API occurrence, timestamps, derivation, access, issuer, local configuration or inspection status, and gaps. A reachable file is not automatically current or authorized for review. |

The inventory marks an unresolved local AP242 extension used by one feature class. Because its meaning can change the correspondence, the package stops that row and returns to the extension owner. Continue with rows whose interpretation and permitted use are independent of the missing definition. If neither AP242 nor QIF can express a required tolerance-state distinction, the inventory requests a qualified `UseFitSemanticModel@Use`; establishing the actual tolerance state also requires evidence about the feature.

### SIE.2:6 - Bias-Annotation

| Lens | Likely drift | Repair |
| --- | --- | --- |
| Governance | Custody or access is mistaken for semantic or value authority. | Record each authority scope and the evidence for it separately. |
| Architecture | The inventory mirrors the integration platform rather than governed sources. | Identify source assets and meanings independently of the selected realization. |
| Ontology/Epistemology | Term, concept, type, relation, identifier, claim, data, and referent collapse into one “field”. | Trace the value to its definition and the event or object it describes (§4.1). Keep the results distinct in the inventory and preserve unresolved senses. |
| Pragmatics | Exhaustive documentation delays the use without changing it. | Keep required sources and the premises needed together to support the answer, its use, the loss assessment, tests and stopping decisions (§4.1). |
| Didactics | A standards citation is read as proof that the local export conforms or is current. | Record the local profile, occurrence, evidence, extension, and effectivity separately. |

### SIE.2:7 - Conformance Checklist

- [ ] Each included source serves a named contract term or contributes to the grounds for meeting it.
- [ ] Source asset, carrier, local scheme, semantic endpoint, identifier, claim, data item, and referent remain distinguishable.
- [ ] Edition, profile/module, effectivity/configuration/interval, and local extensions are explicit where load-bearing.
- [ ] Definitions or operative rules include scope and at least one discriminating example or counterexample where ambiguity matters.
- [ ] The source entry, entity grain, relevant interval, restrictions and grounds for resolving it are explicit. For an issued identifier these include the applicable assignment and its authority.
- [ ] Claims retain provenance, scope, time, status, and uncertainty without treating provenance as truth.
- [ ] Meaning, identifier, authoritative-value, extension, access, and receiving-use authorities remain separate.
- [ ] Every row has an adequate, conditional, unresolved, obsolete, inaccessible, missing, or model-gap disposition.
- [ ] Consuming rows and reopen conditions are recoverable.

### SIE.2:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | Repair |
| --- | --- |
| Data dictionary by column name | Add the source-local definition, scope, edition, units or codes and authority. Where competing meanings matter, show a case in which they would yield different entries or different readings of the same entry (§4.1). |
| Standards title as implementation evidence | Inspect the local profile, export, extension, occurrence, and conformance evidence. |
| “Same ID format means same object.” | Recover each entry’s resolution rule and context or assignment and issuer, and state the supported entity, grain and interval. Use `SIE.5` for cross-source identity. |
| Provenance equals truth | Keep derivation and source authority separate from domain truth and receiving acceptance. |
| Read every source | Start from the contract and add premises needed for the agreed result or its use. |
| Patch a model gap in code | Return the missing semantic-model result before relying on the rule. |

### SIE.2:9 - Consequences

Mappings become reviewable against exact endpoints, and source changes can be traced to the rows that relied on them. Authority, access, and model gaps appear before implementation. The same inventory can support several direct pattern entries while each use retains its own qualification.

The cost is source-local reading and coordination with publishers, stewards, domain specialists, and access owners. Some attractive automation must wait because the source meaning or applicability is unresolved.

### SIE.2:10 - Rationale

For each source, trace the assertion back to the local rule and the subject it describes. Two entries can look alike while different rules govern what they establish. A qualified inventory can settle that question. To use the sources together, check whether their assertions concern the same object and conditions, overlapping populations, different states, or different relations needed together. For each mapping used, establish what the sources permit the recipient to infer. When commissioned to design the integration, also select how the mapping, an additional observation or bounded separate uses will make the result dependable under allowed changes. Keep local sources and their authority identifiable.

### SIE.2:11 - SoTA-Echoing

The best-known line combines terminology work, metadata-registry discipline, provenance, and source-local meaning recovery. The serious default is schema inspection plus organizational folklore. Its defect is not informality alone; it leaves no stable relation among the source claim, edition, authority, and mapping premise. SIE.2 adapts the line into a use-qualified manifest with an explicit inadequate-model return.

| Source line | Adopt, adapt, or reject | Role and limit |
| --- | --- | --- |
| FPF `F.0.1` and `F.0.2` | adopt | Recover each claim in its source with F.0.1. When the integration depends on what several claims mean together, use F.0.2 to construct or assess the needed relation and its consequences for the receiving use. A qualified inventory can complete a request for source meanings and limits. A mapping design calls for grounds that it will support the intended use. To claim implementation or actual performance, establish the relevant facts under the conditions of that claim. |
| [ISO 704:2022](https://www.iso.org/standard/79077.html) | adapt | Distinguish objects, concepts, definitions and designations with ISO 704. Use the receiving contract to decide which distinctions the integration must preserve. |
| [ISO/IEC 11179-3:2023](https://www.iso.org/standard/78915.html) and its [item-mapping amendment](https://www.iso.org/standard/89914.html?browse=tc) | adapt | Contribute registry-item identity, versions, definitions, and mapping metadata; no automatic cross-source identity or fitness follows. |
| [PROV-O](https://www.w3.org/TR/prov-o/) | adapt | Distinguishes entities, activities, agents, derivation, revision, invalidation, attribution, and primary source; provenance establishes neither truth nor permission. |
| schema-only discovery | reject as sufficient | Structure and samples can locate questions but cannot replace source-local meaning, edition, authority, and applicability. |

**Can we rely on an existing register?** Reuse its definitions and provenance when they explain how entries were made for this period. To infer absence, follow one more link. Would a qualifying event necessarily have appeared in this extract? If every such event triggers a report, reconciling the extract with an independent complete register of those reports can save a return to individual events. If a correction can disappear from the extract, compare [the source and the receiving view](#sie1354---which-receipt-can-we-cite) before drawing that conclusion.

Reopen when a source change alters a relied-on meaning, scheme, edition, effectivity, authority, access condition, or provenance chain, or when repeated cases show that an inventory position cannot support the downstream decision.

### SIE.2:12 - Relations

- `SIE.1` supplies the receiving use, source cut, answer claims, preserved distinctions, and stop conditions.
- `SIE.3` qualifies an available model for the named use or develops a missing distinction. Request that result when the recovered source model leaves the integration's model question unsettled.
- `SIE.4`, `SIE.5`, and `SIE.6` consume exact endpoint meanings, source claims, identifiers, editions, and authority limits.
- `SIE.7`–`SIE.10` consume the manifest, provenance, currentness, and gap dispositions relevant to implementation and validation.
- Domain sources, MDM, access owners, Systems Engineering, Data Engineering, and applications retain their respective meanings, values, permissions, operational results, and decisions.

### SIE.2:End

## SIE.3 - Construct or Reuse a Semantic Model for a Named Use

> **Type:** Method pattern
> **Status:** Stable
> **Normativity:** Normative method guidance within SIE; examples are constructed and non-normative.
>
> **Primary working result:** a `UseFitSemanticModel@Use`: a reused, extended, or constructed semantic model qualified for the questions and distinctions that its receiving use requires.

### SIE.3:1 - Problem Frame

**Use this when** an integration needs to express a meaning or answer a question and the adequacy of its available models is unsettled. For example, check what a source calls an inspection requirement. Does it specify a property of the feature, prescribe a check, or do both? The receiver may need to distinguish each from what someone actually observed on the configured feature.

Start with the question the model must help answer. Use its required distinctions and any examples needed to identify them. A contract or governing definition may settle the meaning. When local practice leaves open a difference that changes the answer, obtain a distinguishing record or ask a participant who can substantiate which meaning is in use. The first useful result can be confirmation that an existing model is sufficient, with its applicable edition and use conditions.

The object is the semantic model for that use: its concepts, relation meanings, constraints, and relevant commitments. The practical gain is a model whose distinctions can guide correspondence and mapping work. A stronger claim, such as adequacy for additional questions or valid inference in a formal language, needs evidence for those additional conditions.

If the supplied model is qualified for the unchanged use, reuse that result. If the only open question is a correspondence between adequately understood source meanings, use SIE.4. A new integration endpoint alone does not create a model-construction requirement.

### SIE.3:2 - Problem

Available models often look adequate because their terms resemble the receiving question. A field named `inspection` may cover a plan, a limit on a feature, an instruction to inspect it, an actual inspection or its result. Mapping every such field to one class can remove the distinction the receiver needs.

The opposite failure is to construct a larger ontology whenever a model question arises. That incurs design and maintenance work even when an existing model can answer the question. Both failures begin before formalization: the required meaning and its useful boundary have not been established.

### SIE.3:3 - Forces

| Force | Tension |
| --- | --- |
| Reuse | Existing meanings and tools save work, while an unrecognized gap can invalidate the receiving answer. |
| Domain understanding | Participants know their practice, while familiar words can hide different concepts, grains, or temporal commitments. |
| Expressiveness | Richer formalization can support useful inference, while its cost and restrictions may exceed the use. |
| Modularity | An extension can preserve reusable content, while incompatible commitments may require a different model. |
| Maintenance | Consumers need a stable reference, while the domain and its required questions can change. |

### SIE.3:4 - Solution

Select or develop only the semantic content needed for the named use. Qualify it against the required questions and any conditions that distinguish the answers and make its maintained edition accessible to the consumers who will rely on it.

#### SIE.3:4.1 - Pattern-Use Unfolding

1. **State the questions and answer distinctions.** Establish what the recipient needs to determine or decide, about which subject and at what grain or interval. Use the agreed question where it settles these distinctions. Obtain the participant’s own judgement when the commission requires it. Before a model exists, try varying the job, part or time while keeping the available descriptions fixed. Look for a change in the warranted answer, permissible action or its grounds (SIE.1 §4.1). For a proposed model, group cases by what the model and other information available at the time of use let the recipient distinguish. For an exact answer, those states must agree on the answer. To design a guaranteed response, find a permitted action that works throughout that group. If the model must preserve a choice, check that the recipient can identify, justify and carry out each promised option from one preparation made before the choice. A guarantee under a rule that leaves the choice open must cover every permitted continuation. If the action requires presenting evidence, check that the model distinguishes the fact from the evidence the recipient must supply. For successive choices, a guarantee also requires a feasible continuation on the information each participant will have when choosing. For a [target fraction of successes](#sie151---which-service-should-get-the-query), test the resulting rule across the agreed population. A model can suffice for that target even if it omits a distinction needed for a guarantee. Keep every choice within the permissions that apply in each case. Keep the grounds for any explanation they owe. Two fields can each replace the other while removing both loses the distinction. Restore a needed relation or constraint, then choose an encoding for the resulting model.
2. **Recover the available meanings.** Use the relevant SIE.2 results or directly supplied source meanings. Inspect candidate models' definitions, relations, constraints, examples, edition, access, and maintenance conditions where those can affect the use. Source labels alone cannot settle suitability.
3. **Try sufficient reuse.** Apply the model's definitions, relations and constraints to the questions. Use a discriminating case where its adequacy remains open. When its content and applicable conditions suffice, return that model and the qualification. This completes the Method. Leave an uncovered question explicit if a permitted narrower use can continue.
4. **Locate the gap.** Identify the missing distinction, relation, constraint, or incompatible commitment. Extend a module when the addition can preserve the existing commitments that consumers still use. Construct a different model when reuse or such an extension cannot supply the required content. Keep the reason tied to the gap.
5. **Develop the meaning before encoding it.** Trace a difference the model missed back to the work. Take situations the model leaves indistinguishable. For different answers, a pair can suffice. For a required action, keep the whole group in view if each pair admits an action but none works throughout. Work back from the warranted answers or allowed actions to what they concern and what would establish them. Describe what differs. To propose a relation, keep the roles in that description and vary what fills them (§5.2). State what can fill each role, at what level of detail and for which times. If the answer depends on who or what took part together on one occasion, try changing those combinations while retaining every pair the model records. Could each pair belong to a different occasion? If that changes the answer, preserve the complete relation or a way to trace its participants back to the same occurrence. Check the proposed definitions and constraints across the group. Where candidate meanings still give different answers, use a case that distinguishes them. If the difference turns on a tacit convention, examine a distinguishing case from the practice. An adequate existing account can settle its meaning for that use. Seek the practitioners’ interpretation where the meaning remains open or where their own judgement is commissioned. Obtain the stipulated agreement when adopting a definition requires one. Preserve a source disagreement that affects use. SIE.4 can establish a qualified correspondence between different meanings.
6. **Choose sufficient formalization.** A maintained vocabulary and relation description can be enough for some uses. When exchange, constraints or inference require a formal language, try expressing the needed relation and a consequence the recipient must be able to draw. Compare profiles on whether they can express the difference and support the inference. For a conclusion claimed to follow under every permitted interpretation, establish that at least one interpretation fits and derive the conclusion for all of them under the selected semantics. Read any competing interpretation back in the terms of the work. If it changes the answer, find the missing premise or limit the inference. If the recipient must compute the answer, work back from each result to entries and relations they can actually use. Suppose you can make a finite list of all possible combinations of source contents and observations and calculate the required answer in each case. For one feasible way to obtain the observations together, group the cases by what the recipient can tell in time. If each group gives one answer, you can tabulate that answer against the information available. Check that the recipient can use the table in time. For questions answered by matching rows, try [constructing the query on the available reports](https://fpf.tools/C.39.SC:4.3.1). Check the limits there on source constraints and duplicate rows. Check the properties claimed under that choice as well as the domain cases. Repair or qualify a model that passes an encoding check but answers the domain question incorrectly.
7. **Return a maintained, use-qualified model.** Identify the edition or stable content, covered questions, material limits, and the access and maintenance arrangement its consumers need. Return its meanings to correspondence or mapping work and its cases and qualifications to validation. A missing authoritative definition can leave one question unresolved while independently supported questions finish.

A small model can express these obligations in one short maintained description. When formalizing the model, obtain the assurance the selected language and use require. Formalization does not change which domain question the model must answer.

#### SIE.3:4.2 - Record the Result

| Result position | Content needed by the receiver |
| --- | --- |
| Named use | Questions, expected answer distinctions, and applicable subject, grain, time, or configuration. |
| Selected model | Reused model or developed module, its edition, definitions, relation meanings, and required commitments. |
| Reuse or development decision | The adequacy evidence, or the gap that justified an extension or different model. |
| Qualification | Covered cases, any counterexamples found, limits, unresolved questions, and any selected formal checks. |
| Continued reliance | Access, maintenance responsibility, relied-on source conditions, and change conditions that can reopen the result. |

The result can refer to an existing qualified model instead of reproducing it. Record a reason only where it helps a consumer interpret or rely on the selection.

#### SIE.3:4.3 - What Changes in Practice

The integrator can explain which distinctions the recipient needs the model to preserve. Can the recipient establish the answer or choose a permitted action with what the model and other available information let them distinguish (§4.1)? For guaranteed action, the choice must work across the whole group of cases still indistinguishable at that point. For a target fraction, assess the rule over the agreed population. A mapping author receives the meanings, distinguishing cases and grounds for reusing, extending or replacing the model. Develop only what the available model leaves unsupported.

### SIE.3:5 - Archetypal Grounding

#### SIE.3:5.1 - Reuse for Provider Availability

The receiving interface returns separately attributed provider quantities. Its questions are “How much is on hand now?” and “How much can this provider promise under its reservation and time-horizon rules?”

An available model distinguishes both measures, their provider, unit, observation time, and relevant horizon. The integrator checks the following cases:

| Case | Required model interpretation |
| --- | --- |
| Provider A reports 12 on hand; provider B reports 9 available to promise. | Two qualified quantities with distinct measure meanings. |
| Both values equal 12. | Numerical equality does not remove the difference between the measures. |
| The provider changes the promise horizon. | The horizon remains part of the promise meaning used by the receiver. |

The model represents these cases and has suitable access and maintenance conditions. The completed result references that edition for the two questions. It supplies no common quantity formed by adding the values; that operation would require a separately justified receiving meaning.

#### SIE.3:5.2 - Extend an Inspection Model

In this example the product definition sets limits on a characteristic of feature F in configuration R. The source calls this provision “requirement Q”. Which observations, if any, concern Q for that feature and configuration? The source model describes F and Q but represents no actual observation.

| Model content | Development and case |
| --- | --- |
| Existing feature and requirement | Reuse their qualified definitions and configuration applicability. |
| Observation | Keep the plan with no observation before the inspection. For a performed inspection, represent each observation separately, even on a repeat under that same plan. Distinguish a missing record from evidence that no inspection took place. |
| Observation relation | State which configured feature and applicable requirement it concerns. |
| Unit and time | Express the interpretation required for this observation and question. |
| Counterexamples | A planned inspection is not an observation; an observation of another configuration does not answer this question. |

The domain participants confirm those distinctions and identify any unresolved source-specific interpretation. The module can then supply SIE.4 and SIE.7 with the required meanings. In an AP242/QIF installation, its actual profiles, configuration relations, and inspection meanings must come from the qualified source results; the constructed model above is the working example, not a claim about a particular exchange's conformance.

### SIE.3:6 - Bias-Annotation

| Lens | Likely drift | Repair |
| --- | --- | --- |
| Governance | One participant's preferred vocabulary silently becomes the shared meaning. | Obtain the meanings needed by the receiving use and preserve unresolved authority or source disagreement. |
| Architecture | A platform choice determines the model's concepts. | State the questions and distinctions before selecting formalization or realization. |
| Ontology/Epistemology | A feature limit, an instruction to inspect, a plan, an observation and a result collapse because they share a label. | Keep the label and value fixed. Vary what the source could have recorded under its rules. Which readings would change the answer or the grounds the recipient can give (§4.1)? |
| Pragmatics | A new ontology is built despite adequate reusable content. | Try the existing model and finish when the use is supported. |
| Didactics | Readers cannot tell what follows from the diagram for their question. | Show how the model answers the question. If two cases need different answers or grounds, show how the recipient can tell them apart. |

### SIE.3:7 - Conformance Checklist

- [ ] The receiving questions and material answer distinctions are recoverable.
- [ ] Available model content is compared with those questions before development is selected.
- [ ] Sufficient reuse can complete the result.
- [ ] Developed content answers an identified gap and preserves relied-on commitments or qualifies the affected use.
- [ ] The grounds cover the promised questions. A case that would distinguish permitted from unsuitable use is examined where the answer depends on it.
- [ ] Formal checks match the selected encoding and claimed inference or exchange use.
- [ ] The reference available to the receiver identifies the applicable edition and its limits. The access arrangements cover that recipient and use.

### SIE.3:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | Repair |
| --- | --- |
| Model from familiar labels | Recover relation meanings and replay a discriminating question. |
| Construction as proof of progress | Return adequate existing content when it supports the use. |
| Hidden repair in a transformation rule | Develop the missing semantic distinction and give the rule a qualified premise. |
| Language validity used as domain adequacy | Check the domain answer as well as the selected formal properties. |

### SIE.3:9 - Consequences

A qualified model makes correspondence and mapping decisions more explicit and reusable. Small integrations can finish with a small model. Extensions expose their commitments to later consumers.

Count the work this use actually requires. An agreed definition can settle the question at the cost of locating and applying it. Competing meanings may call for a discriminating case, a conversation with those who know the local practice, or a formal check. A choice reserved to the source authority remains open until that authority decides. Larger scope creates additional content and maintenance obligations.

### SIE.3:10 - Architectural Rationale

Questions and counterexamples locate the distinctions that an integration must preserve. Reuse is therefore judged by its contribution to the question; extension is justified by a specific gap. Keeping model content, its maintained edition, its formal encoding, and its instances distinct makes both adequacy and later change easier to assess.

### SIE.3:11 - SoTA-Echoing

Try answering the recipient’s questions with the available definitions and relations. For the inspection in §5.2, check whether the model distinguishes the limits in Q, a plan to check the characteristic and an observation on the specified feature. Develop only what that trial shows to be missing. This adapts [LOT](https://doi.org/10.1016/j.engappai.2022.104755) and its [maintained resources](https://github.com/oeg-upm/LOT-resources).

A serious alternative for that same unsettled question is to develop the model together with a small knowledge-graph prototype, adapting the ontology-and-graph work described by [LOT4KG](https://lot.linkeddata.es/LOT4KG/). The prototype can reveal a missing relation when the receiving query is executed. Compare a bounded prototype with bounded model qualification, rather than charging it for a complete production platform:

| Answer to the same inspection-model question | Comparable work and useful evidence | Choice and accepted trade-off |
| --- | --- | --- |
| Qualify or extend the model before selecting its realization | Apply the definitions to distinguish a feature limit, a prescribed check, a plan, an inspection and its result at the required configuration, unit and time. Consult participants on unresolved conventions and obtain any judgement or agreement due (§4.1, step 5). Keep the model and cases sufficient for that query. | **Adapt** LOT in §4.1 (steps 1–5) and §5.2. This settles the semantic distinction without choosing graph encoding or query machinery. It supplies no evidence that an executable mapping or query is correct; SIE.7 and SIE.10 still need that evidence for their own claims. |
| Qualify the model through a small graph and executable query | Examine the same definitions and cases, then encode representative instances and the query. This adds encoding and execution work but can expose errors that a prose-only model trial misses. | **Adapt** the LOT4KG route when execution can settle an uncertainty material to model adequacy, especially when graph realization is already selected. In §5.2, the first unresolved issue is what counts as an observation; executing a query over a class that also includes plans cannot settle that domain meaning. The model-first route is selected for that issue, accepting deferred execution evidence. |

The comparison is qualitative and scoped to the same questions and counterexamples. A prototype's additional effort earns its place when it can change the qualification. Neither route can replace domain meaning with successful execution.

The remaining contributions constrain that choice:

| Source and comparison role | Operative move and limit |
| --- | --- |
| [LOT](https://lot.linkeddata.es/) expresses ontology requirements as questions the model should help answer or as statements. It covers implementation, publication and maintenance. | **Adopt** domain questions and participant validation where their judgement is needed. **Adapt** §4.1.3 and §4.1.7 so sufficient reuse can finish and the receiver can rely on a maintained model. The source does not decide local meanings or establish this model's adequacy. |
| LOT4KG supplies the coupled ontology/graph alternative. | **Adapt** its separation of ontology work and graph construction to the comparison above; **reject** treating graph construction as the only way to qualify a model. Its description explains how to try this alternative. A claim that it outperforms model-first qualification needs comparative evidence. |
| [OWL 2 Overview](https://www.w3.org/TR/owl2-overview/) supplies language and profile choices when formal semantics matter. | **Adapt** §4.1.6: check the properties claimed for the chosen language as well as the domain cases. Encoding validity cannot replace the model-adequacy question. |
| The public [ISO/IEC 21838-1](https://www.iso.org/standard/71954.html) scope supplies a possible top-level basis. | **Adapt** §4.1.2/6 only when that basis contributes needed coherence. It establishes neither a universal upper-ontology requirement nor local maintenance and versioning rules. |

Reopen the comparison if one required answer depends on a selected query or inference behavior that the model-only trial cannot settle, if a bounded prototype exposes a missed distinction, or if an available model can now answer the same cases with less qualification work. Return only to the affected question and §4.1.2–6. A qualified model for an unchanged use remains the sufficient direct result in §4.1.3.

### SIE.3:12 - Relations

- SIE.1 supplies the receiving question, preserved distinctions, and permitted scope.
- SIE.2 supplies source meanings and identifies model gaps.
- SIE.4 uses model meanings to establish qualified correspondences; SIE.7 uses them in executable mappings.
- SIE.10 validates the integration's claimed receiving result using the relevant model qualification.
- SIE.11 follows a changed model premise to affected uses. Use SIE.12 when independently governed participants depend on shared semantic modules and need arrangements for maintaining them.
- FPF guides claims about terms, kinds, relations and evidence. Establish the relevant domain meanings from the governing definitions, records of practice and participant judgements needed for this use.

### SIE.3:End

## SIE.4 - Judge Cross-Source Correspondences and Their Permitted Uses

> **Type:** Method pattern
> **Status:** Stable
> **Normativity:** Normative method guidance within SIE; examples are constructed and non-normative.
>
> **Primary working result:** a `QualifiedCorrespondenceSet@Use` whose rows identify exact source-local endpoints, relation or incompatibility, orientation, bounded use, permitted loss, justification and evidence, source versions, any known exceptions or counterevidence bearing on the relation, confidence where meaningful, and accepted, rejected, unresolved, or incompatible disposition.

### SIE.4:1 - Problem Frame

**Use this when** a query, decision, operation or engineering workflow needs a correspondence between governed sources. You may have to find which concepts, types, relations, fields, codes, model elements or claims could supply it, or judge a match already proposed. Typical triggers are a shared label, a crosswalk, an automated matcher result, a spreadsheet of “equivalences”, or a model-to-model mapping whose semantic premise has never been judged.

For one cross-source correspondence row and its named use, recover both endpoint senses and ask which direct relation, difference, or incompatibility is supported. The first result is a set that preserves accepted, rejected, unresolved, and incompatible rows rather than forcing every candidate into an equivalence.

The payoff is a defensible semantic premise for identity work, claim composition, executable mappings, and validation. Do not use SIE.4 to construct a missing semantic model, decide cross-source identity, define transformation code, or choose the authoritative value. A local relation inside one governed source remains with its source owner unless the cross-source use makes it an integration premise.

### SIE.4:2 - Problem

Correspondence candidates are cheap. Labels can be normalized, lexical similarity scored, hierarchies compared, and model structures aligned. Yet “similar”, “related”, “narrower”, “same field name”, and “safe to substitute here” answer different questions. A row can state a relation correctly even when using it would lose a distinction the receiver needs.

When candidate generation and qualification collapse, downstream mapping code inherits an unstated ontology and loss policy. Counterexamples are discarded as data-quality defects, source versions disappear, and a reviewer cannot tell whether the relation itself or only its use is unsupported.

### SIE.4:3 - Forces

| Force | Tension |
| --- | --- |
| Automation | Matchers can surface many candidates, while their scores do not establish relation truth or permitted use. |
| Reuse | A general crosswalk is attractive, while relation adequacy can change with receiver, grain, interval, and accepted loss. |
| Precision | Naming the relation the evidence supports avoids claiming more, even when the sources do not fully characterize it. |
| Coverage | Pressure favors filling every row, while unresolved and incompatible rows can be the most decision-useful result. |
| Direction | Transformation needs an orientation, while many conceptual relations are not symmetric or safely reversible. |
| Versioning | Stable mapping identifiers aid reuse, while endpoint meaning can change across source editions and profiles. |

### SIE.4:4 - Solution

Separate candidate discovery, direct relation judgment, and bounded-use qualification. For each row, identify exact source-local endpoints, state the relation or incompatibility and orientation, establish it from the evidence applicable to those endpoints and use a counterexample when it distinguishes disputed relations, then decide whether that relation may support the named use under a stated loss boundary. Keep the direct relation and its use qualification independently inspectable.

**Would the answer change if the definitions stayed fixed?** A new assignment in a plan can connect different items while both vocabularies stay the same. Establish that link from the applicable plan and qualify the items it identifies (SIE.5). To compare meanings across practices, identify what each expression means under its own rules. Where the comparison depends on a semantic relation between different local interpretations, use F.9. Identify the two exact sense cells, test the proposed relation and justify the direction and permitted loss for this use. The SIE row can refer to these results. A term row (F.17:6) serves a separate need to cite a naming decision.

#### SIE.4:4.1 - Pattern-Use Unfolding

1. **Take the question from the contract.** What answer, evidence or choice does the recipient need? Find where that use depends on relating the sources. If a match is already proposed, what could change if it were wrong?
2. **Identify what each source supplies.** Use the relevant `SIE.2` source rows, schemes, definitions, editions, profiles, effectivity, units, codes and local extensions. For a proposed match, bind the exact endpoints and recover their meanings. When no match has been proposed, start with the material the task identifies and use step 3 to find candidates.
3. **Generate candidates without promotion.** Where both sources cover one item or event, trace it through each and look for the assignment or operation connecting the entries. To compare models even without a shared instance, take a relation the receiving question uses. What can occupy each place in it? What else has to hold of those participants together? Look for a relation or combination in the other model that could supply that information. Carry each proposed pairing into the other relations that use the same participant. If two distinct pairings still fit all those conditions after you exchange two participants, the conditions alone cannot identify the intended pairing. Try both on the receiving question. If the difference matters, seek a distinguishing definition, assignment or observation. Lexical, structural, instance, expert, historical or matcher evidence may also suggest candidates. Keep the source and score where useful. Return each candidate to step 2 to establish its endpoints and meanings, then test the correspondence in steps 4–6. A match score alone cannot settle acceptance.
4. **State the direct relation or difference.** Try expressing the link as a claim in the terms of the work. If an inspection plan assigns a check to a part, the check concerns the part. Does the first class include the second? An item admitted by the second definition and excluded by the first defeats the claim. To establish it, derive every condition of the first from the second under the rules in force, or check a complete population when the claim is limited to it. Try the reverse separately. Use the narrowest warranted relation vocabulary. State the direction. Reading the same link back exchanges the endpoints and uses the converse relation. To assume that exchanging the endpoints always preserves the original relation, establish symmetry over the range claimed. Check transitivity separately. A pair may be excluded from a join while the relation remains unknown. To assert that an assignment is absent, use evidence that excludes it for this configuration, such as a complete governing plan.
5. **Check what warrants the relation.** Apply the definitions, governing assignment or other evidence to the endpoints and the range claimed. When a relation over a class is proposed, vary a relevant version, unit, grain or scope. One verified counterexample can defeat a general substitution. A complete governing plan can settle the relation for one pair directly. A service can also derive a correspondence by applying a valid inference to supported premises. In SKOS, two successive exactMatch relations entail a further exactMatch. Two successive broadMatch relations leave the direct broadMatch open. The rule and premises determine what the service can warrant. [SKOS Reference, mapping properties](https://www.w3.org/TR/skos-reference/#mapping)
6. **Qualify the receiving use.** Try the proposed substitution, comparison, join, navigation or transformation in the receiving work. Where it uses several correspondences together, follow the same participants through all of them. Hold fixed what the recipient can tell in time and vary what the result leaves open, together where necessary. If that could change the answer, evidence or options the recipient must retain, recover what is missing or limit the use (SIE.1 §4.1). State the permitted operations, accepted loss and forbidden uses. For a range of editions, establish where the same rule works and pass those conditions to [the engineer choosing the combination](https://fpf.tools/SYSE.53:4.2).
7. **Preserve evidence and authority.** Record justification, evidence source, reviewer or domain authority where required, uncertainty or confidence, and the owner of any unresolved domain judgment.
8. **Assign a row disposition.** Use accepted-for-use, accepted-with-loss, rejected, unresolved, or incompatible. A row can state a true broader/narrower relation yet be rejected for this use.
9. **State dependencies and tests.** Name whether `SIE.5`, `SIE.6`, or `SIE.7` consumes the row, plus a test or observation that reopens it.

#### SIE.4:4.2 - Record the Result

| Correspondence position | Required content |
| --- | --- |
| row identity and use | stable row identifier, receiver/use, consuming result |
| source endpoint | source, scheme/model, exact sense, edition/profile/effectivity, identifier |
| target endpoint | source, scheme/model, exact sense, edition/profile/effectivity, identifier |
| direct relation | relation or explicit difference/incompatibility, orientation, inverse/symmetry/transitivity qualification |
| use qualification | permitted operation, accepted loss, forbidden reuse, conditions |
| warrant | candidate origin, justification, evidence, authority, uncertainty/confidence where meaningful |
| challenge | grounds for the relation at the stated scope and discriminating cases where needed |
| disposition and continuation | accepted-for-use, accepted-with-loss, rejected, unresolved, incompatible; downstream reference and reopen condition |

#### SIE.4:4.3 - What Changes in Practice

The team stops treating a mapping spreadsheet as a bag of equalities. A proposed row can be tested against the applicable evidence or inference rule. A warranted relation can then be qualified for the operation the receiver needs. A person or service may perform both steps under the applicable terms. Unresolved and incompatible rows remain visible to the interface and tests.

### SIE.4:5 - Archetypal Grounding - Product Feature and Inspection Characteristic

In the AP242/QIF application, the lexical candidate `feature ↔ characteristic` is too broad. The source inventory distinguishes an AP242 product-definition feature, a QIF inspection characteristic, the plan relation that applies a characteristic to a feature, and a measured result concerning that characteristic.

| Candidate row | Direct relation judgment | Use qualification and disposition |
| --- | --- | --- |
| AP242 feature `F-17` ↔ QIF characteristic `C-17` | not identity and not class equivalence; the QIF plan asserts that `C-17` concerns the identified product feature under configuration/effectivity `R/E` | accepted-for-use as a directed `inspection-characteristic-concerns-feature` relation only after `SIE.5` qualifies the feature endpoint; no reverse substitution |
| AP242 feature type `hole` ↔ QIF characteristic type `diameter` | a diameter characteristic can characterize some holes, but the types are neither equal nor simply broader/narrower | accepted-for-use for navigation from a selected plan row with a qualified feature endpoint to its linked hole feature and diameter characteristic. Return their separate source identifiers and types with the plan relation; forbidden as a global type crosswalk |
| AP242 feature `F-22` ↔ QIF characteristic `C-99` | Only the shared local label supports this candidate. The accessible plan excerpt supplies no assignment at `R/E`. | Exclude the pair from the join and return the link as unresolved. If the complete governing plan for `R/E` contains no such assignment, return an established non-match for that configuration. |
| legacy feature class ↔ current QIF characteristic class | one local extension lacks an authoritative definition | unresolved and stopped for dependent mapping; return to the extension owner |

The set records the endpoint editions. A non-dimensional inspection characteristic refutes a rule that treats every inspection characteristic as a diameter. If a previously assigned feature is absent at effectivity `E`, that assignment cannot justify carrying the link forward unchanged to `E`. The set establishes semantic premises. Identity of the referents and executable joins require separate checks.

### SIE.4:6 - Bias-Annotation

| Lens | Likely drift | Repair |
| --- | --- | --- |
| Governance | A matcher or integrator silently becomes the domain relation authority. | Record the warrant, decision scope, and required domain authority for each accepted row. |
| Architecture | Available mapping technology limits the relation vocabulary. | State the semantic relation first; choose its carrier later. |
| Ontology/Epistemology | Similarity, correlation, broader/narrower relation, and equivalence collapse. | Use the narrowest supported relation and preserve uncertainty and counterexamples. |
| Pragmatics | Every possible endpoint pair is reviewed. | Restrict rows to relations that can change the contract or a dependent result. |
| Didactics | Direction arrows are read as a mandatory processing order. | Explain orientation as relation or transformation meaning, not lifecycle sequence. |

### SIE.4:7 - Conformance Checklist

- [ ] Every row serves a named receiving use and consuming result.
- [ ] Both endpoints reference exact source-local senses and applicable editions/profiles.
- [ ] Candidate generation is distinguishable from relation judgment.
- [ ] The direct relation, difference, or incompatibility uses the narrowest warranted kind and states orientation.
- [ ] Symmetry, transitivity and any claim that the mapping can be reversed have grounds of their own.
- [ ] The grounds support the relation over its claimed scope. Where examples distinguish plausible relations, their consequences for the proposed use are explicit.
- [ ] Permitted operation, semantic loss, conditions, and forbidden reuse are explicit.
- [ ] Evidence, uncertainty/confidence, and decision authority are inspectable.
- [ ] Rejected, unresolved, and incompatible rows remain available to downstream interfaces and tests.
- [ ] The set claims neither cross-source identity nor executable transformation by implication.

### SIE.4:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | Repair |
| --- | --- |
| Same label, therefore same meaning | Recover endpoint senses and test counterexamples. |
| Matcher score as truth | Treat the score as candidate evidence; obtain a relation warrant and use decision. |
| Every relation is `sameAs` | Distinguish identity, equivalence, broader/narrower, related, concerns, transforms-to, difference, and incompatibility. |
| One global crosswalk | Qualify rows by use, source editions, loss, and forbidden reuse. |
| Symmetric spreadsheet mapping | For reverse use, start from what the target supplies. Which sources could yield it? To recover the original, show how to select it uniquely with the information available. Check permission for that use separately. |
| Delete failed rows | Retain rejected, unresolved, and incompatible dispositions for receiver and validation behavior. |

### SIE.4:9 - Consequences

The correspondence set gives mapping and interface work explicit semantic premises and preserves negative results. It makes version and loss dependencies visible and allows a narrow use to proceed while other rows remain unresolved.

The work depends on what remains to be established for the row. A similarity score can nominate a correspondence. An automated check with sufficient grounds can establish the relation and apply a use rule within its mandate. If the use requires approval of a new loss, obtain the decision from whoever holds that authority. Running an approved mapping can deliver its result. Attributing the choice of mapping to its operator requires evidence that the operator made that choice.

### SIE.4:10 - Rationale

A direct relation and permission to use that relation answer different questions. Keeping them separate allows a true relation to be rejected for a loss-sensitive use and a qualified narrow relation to support one operation without being promoted globally.

### SIE.4:11 - SoTA-Echoing

The best-known line combines explicit relation vocabularies, mapping metadata, alignment evaluation, and direct Bridge truth. The serious default is a two-column crosswalk plus confidence score. Its defect is that it hides endpoint senses, relation algebra, bounded-use loss, and counterexamples. SIE.4 adapts current mapping practice into a set that records negative dispositions and qualifies each relation for its receiving use.

| Source line | Adopt, adapt, or reject | Role and limit |
| --- | --- | --- |
| Current FPF `F.9` | adopt | Governs each direct cross-context Bridge and separate bounded-use claim; a package row must not replace Bridge truth. |
| [SKOS Reference](https://www.w3.org/TR/skos-reference/) | adapt | Supplies distinct mapping relation forms and cautions through their semantics; SKOS does not prove a candidate relation or authorize substitution. |
| [SSSOM 1.0](https://mapping-commons.github.io/sssom/1.0/spec-model/) | adapt | Contributes inspectable subjects, predicates, objects, provenance, justification, confidence, and source versions; metadata completeness is not relation truth. |
| [OAEI 2025 results](https://oaei.ontologymatching.org/2025/results/) | adapt | Demonstrate task- and track-dependent alignment evaluation; benchmark performance does not decide a local row. |
| label-only or score-only crosswalk | reject as sufficient | It can nominate candidates but cannot establish endpoint senses, relation, permitted loss, or authority. |

**How far can we reuse the mapping?** In SSSOM we can identify the [subject](https://mapping-commons.github.io/sssom/1.0/subject_source_version/) and [object](https://mapping-commons.github.io/sssom/1.0/object_source_version/) source versions. For a single exchange, qualifying one pair of versions can suffice. To spare users that check on each upgrade, establish which changes preserve the relation and the permitted operation across the range offered. If a new plan assigns the characteristic to a different feature, even an unchanged relation between the types leaves the new assignment to check (§5).

Reopen when an endpoint meaning or edition changes, a counterexample defeats the relation or use qualification, the receiver's loss boundary changes, or a better relation vocabulary materially changes action.

### SIE.4:12 - Relations

- `SIE.2` supplies exact endpoint senses, editions, profiles, authority limits, and model gaps.
- `SIE.3` is a conditional return when available models cannot express a required endpoint distinction.
- `SIE.5` consumes rows that expose a load-bearing cross-source identity question.
- `SIE.6` uses correspondences to decide which source claims are comparable or composable without erasing scope or conflict.
- `SIE.7` uses accepted rows within their scope to assert correspondences. Other dispositions determine what to withhold or report.
- `SIE.10` tests correspondence truth and use qualification independently from mapping execution.

### SIE.4:End

## SIE.5 - Resolve Cross-Source Identity without Erasing Identifier Authority

> **Type:** Method pattern
> **Status:** Stable
> **Normativity:** Normative method guidance within SIE; examples are constructed and non-normative.
>
> **Primary working result:** a `CrossSourceIdentityDisposition@Use` that states, for each load-bearing endpoint pair or set, what counts as the same entity for the decision and any interval on which that judgement depends, identity-related disposition, the source entries, the rules and contexts or assignments and issuers that resolve them, evidence, authority boundary, unresolved cases, and the exact mappings, claim compositions, interfaces, and tests that may consume it.

### SIE.5:1 - Problem Frame

**Use this when** an integration needs to decide whether records or identifiers from different sources concern the same entity, a part, a version, a variant, an alternate description, a family, or different or unresolved entities. The recognizable failure is a join, merged key, or `sameAs` assertion that makes identifiers appear unified while erasing their issuers, grains, intervals, and authority.

For one bounded cross-source identity question, establish what must remain the same for the named use. If time or effectivity can change the attribution, identify the relevant interval. The first result is a disposition that downstream work can inspect and challenge without replacing source identifiers or master-data authority.

The payoff is that the integration can join only warranted cases, identify which branches remain unresolved, and preserve source trace. Do not use SIE.5 to create identifiers, choose enterprise master identity or survivorship, decide authoritative values, or prove a source claim true. Those decisions remain with identifier owners, MDM, or the direct domain authority.

### SIE.5:2 - Problem

The same real-world item can carry manufacturer, supplier, enterprise, lot, serial, package, event, and temporary process identifiers. Conversely, the same character string can be reused by different issuers or at different times. Version, configuration, part-whole, and alternate-description relations can be mistaken for identity because they support some joins.

If an integration collapses those distinctions, the merged record no longer shows which source made each claim, the identifier it used, or the time and issuer rules that qualify that use. Contradictory events appear to concern one thing without evidence, and a master key silently becomes a domain decision.

### SIE.5:3 - Forces

| Force | Tension |
| --- | --- |
| Joinability | A common key makes computation easy, while premature merging can create false identity and irreversible provenance loss. |
| Grain | Receivers want one “item”, while wafer, die, device, package, lot, feature, version, and event answer different questions. |
| Time and effectivity | Identity may be stable across one interval, while reuse, replacement, split, merge, and revision change the warranted claim. |
| Authority | Identifier issuers and master-data stewards govern different schemes and decisions; crosswalk custody transfers neither authority. |
| Incomplete evidence | A bounded decision is needed, while some pairs must remain unresolved without blocking independent rows. |
| Reuse | A disposition can help several mappings, while its grain, interval, and use boundary prevent blanket equivalence. |

### SIE.5:4 - Solution

*Start with the finding or action that depends on the match. Follow each entry to the assignment or rule that identifies its subject at the relevant time. Change a doubtful match and follow the changes it forces in other entries. Keep what still holds across the possible accounts (§4.1.1).*

Decide what the source entries designate at the grain required by the receiving use. Establish the interval when the attribution depends on time. Preserve every source identifier and the applicable context or assignment, including its issuer when it was issued. Compare the entity criteria, relation evidence, version/effectivity, and authoritative decisions that matter. Return same, different, part, version, variant, alternate-description, family, or unresolved only at the precision supported. A useful link can hold between different things.

#### SIE.5:4.1 - Pattern-Use Unfolding

1. **Name the receiving identity question.** State which mapping, claim composition, query, or decision needs an identity premise and what a wrong merge or split would change.
2. **Set the identity criterion for the receiving use.** Try replacing the unit at the same location, or repeating the operation on the same unit. Check which change would make a statement about the earlier unit or occasion unusable for this decision. Use the applicable rules to establish whether the records must identify the same location, unit, occurrence or other subject. Include composition, version, state, jurisdiction, issuing organization or effectivity when differences there could change the attribution. For an occurrence, the assignments themselves can establish which event the identifiers designate. Its internal composition need enter only where the attribution depends on it.
3. **Resolve each source entry.** Use SIE.2 to establish what each entry can designate. Recover its assignment and issuing authority when it was issued, or the rule and context used to interpret it. Retain the applicable syntax, restrictions, source edition and provenance. If the evidence leaves several candidates or fails to identify one, record that outcome.
4. **Separate candidate relation kinds.** Consider same individual at the stated grain, different individuals, part/whole, earlier/later version or specialization, variant, alternate description, an individual satisfying a type criterion, or membership in a declared product family. When several readings still fit, check which trace or decision differs between them. Return an answer common to every admissible reading at the requested grain. Preserve any finer relation still in doubt.
5. **Collect discriminating evidence.** Use the evidence that establishes the relevant attribution, such as an issuer record, source assertion, physical characteristic or event history. Examine configuration, effectivity or a possible counterexample when it can change the conclusion. A shared string or co-occurrence is only candidate evidence.
6. **Recover authority.** Identify who may bind a source identifier, govern the master identity, decide authoritative values or establish the domain relation. SIE records the disposition for its stated use under those authorities.
7. **Assign the narrowest warranted disposition.** State conditions, confidence or uncertainty where meaningful, rejected alternatives, and unresolved evidence. Preserve source IDs even for accepted same-entity rows.
8. **Link consumers to the identity disposition.** Reference the disposition from every mapping, claim composition, interface row, and identity test that relies on it. Never copy only the merged key.
9. **Test difficult cases and reopen.** Select the alternatives that could change this use, such as identifier reuse, another part or assembly, or a split in the event history. When different admissible identities still entail the same required conclusion, return that conclusion and the limit on exact attribution. State the source or observation change that reopens the row.

##### SIE.5:4.1.1 - What can the records establish together?

You may be able to answer a new question about past work even when you cannot establish which entries in two logs describe the same event. Ask what the recipient needs to establish and for which time. Use a direct answer if the evidence already settles that question.

**Which uncertainty matters?** To test whether the evidence settles a question, try to change the answer while keeping the evidence fixed ([FPF C.2.6:4.1.1](https://fpf.tools/C.2.6:4.1.1)). For records from different sources, keep the entries and what you know about how they were made. Vary which entries refer to the same occurrence. If you change one match, which other matches have to change with it? Test the recipient's conclusion on the resulting account of *all* the affected entries. To draw a conclusion about what happened, establish which source claims you can rely on. Otherwise the answer may concern only what the sources report.

**How were the entries made?** Start with the event the question concerns. What would each party have observed and recorded? Follow an observation into the report you can read. Could a later stage have filtered it out, copied it twice or combined it with another? To infer that an event did not occur from a missing entry, establish that it would have produced a visible entry under the conditions in force. A shortlist based on similar names can miss a possible match.

**Build an account that fits.** For each entry try a subject and an occurrence that could have given rise to it. Use the issuer’s assignments and the configuration in effect at the event. Which version of the rule governed its recording? Which version produced the extract? Distinguish when something happened, when it was recorded and what could have reached a decision maker by a given time. Follow any shared assumption into the other entries it constrains. An assignment to the right subject can still refer to a different occasion.

Work back from the records too. Could the proposed events and their reporting histories together have produced what you see, including the omissions? Allow for events with no record, repeated reports and reports in error wherever the evidence leaves them possible. If no account fits, trace the contradiction back to the records, recording rules and assumptions used to derive it. Check each premise against the sources, including which subjects and times they cover and what could be missing. Resolve the conflict or leave the affected conclusion open. One account that fits establishes possibility. For a definite conclusion rule out every remaining account that would defeat it. [What if two entries with the same identifier play different parts?](#sie1354---which-receipt-can-we-cite)

One common case has two complete lists of the same occurrences, each occurrence recorded once on each list. Here is how to use that fact.

1. For each entry in the first list, mark the entries in the second that could refer to the same occurrence. Keep a doubtful pairing possible unless you have grounds to exclude it. Retain restrictions that apply across entries. Which assumptions about timing or source coverage must hold for all of them together?
2. Try to account for both lists together. Choose an entry with few alternatives, try one, and reserve its partner. Follow the consequences for the remaining entries. If you run out of partners or contradict a known fact, undo that choice and try another. If you can rule out every arrangement, revisit the records and assumptions, including completeness. An inconsistency cannot establish what happened.
3. Take one complete arrangement that fits. Answer the question on it. Now try to overturn that answer by rearranging the pairs while respecting the same facts. To test a particular link, try to complete the lists without it. To test a claim about every member of a group, try to place a counterexample anywhere in that group. A second arrangement giving another answer shows what remains open. For a firm answer, exclude every arrangement that would overturn it. Stopping after a few attempts may leave the question open.
4. When answers differ, look for a trace that would distinguish the arrangements. Before relying on that trace, consider each result it might give. Could arrangements giving different answers still look the same? If so, that result would leave work to do. [Which change of partner could affect the group?](#sie551---which-tests-belong-to-the-spares)

**For a count**, try to make the number as small and as large as the evidence allows. A bound can settle a decision before you know the number. Does each pair tell you on its own whether to add one to the count? If several pairs together determine whether to count an item, count such items in each complete arrangement or model that dependence explicitly. When you already have a pairing and need only to know whether the count can change, try the cycle test below. Seek the minimum and maximum when you need the extremes.

When each contribution depends on one pair alone and only the allowed pairs and the one-to-one rule constrain the match, you can use a linear assignment solver. Give each contributing pair one point and every other allowed pair zero. Minimize and maximize the sum over complete assignments using only allowed pairs. Each assignment describes one possible pairing and its score counts exactly the contributions in that pairing. If the solver treats zeros as missing links, score each contributing pair two and each other allowed pair one. Subtract the number of pairs from the total. Every complete assignment uses the same number of pairs. If there are further restrictions on combinations, include them in the calculation or use the simpler bounds only as outer limits. If either list can omit or repeat an occurrence, establish what coverage and repetition are possible before drawing an inference from unused entries.

**Could another match change the count?** For two complete lists, start with a feasible pairing. Suppose the permitted pairs and the rule to use each entry once are the only constraints. On the first list draw an arrow from one entry to a different entry whenever the first could take the second’s partner under the pair restrictions. Follow the arrows. Can we return to the entry where we started without visiting any other entry twice? Along such a cycle, give each entry its successor’s partner. This yields another feasible pairing. Conversely, any other pairing gives each entry the former partner of exactly one entry, with each partner taken once. Following these transfers brings us back to the start. The entries that change partners therefore form disjoint cycles. A proposed new pair is possible exactly when the corresponding arrow has a path back.

For an additive count, label each arrow with the change in the contribution from the entry at its tail if it takes the proposed partner. A cycle with nonzero sum changes the count. If all cycle sums vanish, no rearrangement changes it, even though individual attributions can change. [Try a corrected timing restriction](#sie551---which-tests-belong-to-the-spares).

**Can we check all the cycles without listing them?** For an entry on the first list, follow the arrows outward, keeping every entry reached. Do the same with the arrows reversed. Entries reached both ways, including the start itself, form one group. Repeat from an ungrouped entry. These groups collect entries that can reach one another. An arrow between groups belongs to no cycle. Within each group give one entry the value zero and follow arrows to reach the others. On an arrow from u to v with change d, require `value(v) = value(u) + d`. Set each new value on the first visit. Test the equation on every arrow within the group. If all agree, adding the differences around any cycle gives zero. If they disagree, two paths from the start to one entry have different sums. Complete both with the same path back to the start. At least one closed walk now has a nonzero sum. Split it wherever it revisits an entry. The sums of the resulting cycles add to the original sum, so one cycle changes the count. Reassign along it to exhibit the alternative.

Read a reassignment back as a proposed history of the work. Check, for instance, that the new test times fit when the units could have been present. With further restrictions a cycle alone may be impossible to carry out, yet several cycles together can fit. Test the complete arrangements against those restrictions.

**What if the lists overlap only in part?** Establish what counts as one item and whether it can occur more than once on either list. Suppose each list contains each of its items once. The lists have `n` and `m` entries and share exactly `k` items. Is the overlap known before or after selection? Establish what each side retained and whether keeping an item on one side constrains the other. [Use the bounds for those selections](https://fpf.tools/RMP.7:4.4) if they settle the question. To [count across overlapping readings](https://fpf.tools/KCAE.SURVEY:4.3), check whether the same judgement applies wherever a unit occurs. If evidence about particular entries matters, include those entries even when they contribute nothing directly to the count.

1. Which entries could match? Which could be absent from the other list? Add `m − k` empty places to the first list and `n − k` to the second. Allow an entry to take an empty place opposite it only if it could have no counterpart. Never pair two empty places.
2. Match the two extended lists completely under the known restrictions. Every empty place takes a real entry. This leaves exactly `k` real pairs. Conversely, any possible arrangement with `k` real pairs can put its remaining entries against the empty places. Renumbering empty places supplies no new evidence.
3. Apply the question to each possible arrangement. To count how many items qualified on both sides, give one point only to real pairs meeting both conditions. Keep the restrictions on the other entries too. A record excluded from the count may be the only possible partner of a retained entry.

When several values of `k` are possible, keep the answers from all feasible values, including zero if the lists could be disjoint. A failed match may rule out one proposed overlap. If none works, return to the evidence for coverage, identity and the restrictions on matches. Use the assignment calculation above only when the permitted pairs, including the empty places, express all those restrictions and the contributions add up pair by pair. [Which question survives a gap in coverage?](#sie552---a-scheduled-test-may-be-missing)

**One record or the whole list?** Start with a complete account that fits and identify its qualifying records. For a proposed citation, try to complete the matches with that record disqualified. If you can, try another from the first set. Anything outside that set already fails in one account. If none survives, [what would a further enquiry have to distinguish](https://fpf.tools/KCAE.COMPOSE:4.2)? To list all and only the qualifying records, test every member of the first set for possible exclusion. Also try to bring in any record outside it. The count can stay fixed when one record replaces another. The list is settled exactly when no member can leave and no outsider can enter.

When new evidence excludes a pairing, remove the accounts that need it and check that at least one remains. When a correction allows a pairing previously excluded, include the newly possible arrangements before relying on the conclusion.

**Back to your decision.** State the result at the precision established. Keep the alternatives that matter to a different use. When a correction lets one entry take a different place, check who else could have occupied either place. Follow those dependencies even to records whose own contents have not changed ([SIE.11](#sie11---trace-semantic-change-and-revalidate-affected-uses)). When the answer stands, [can the recipient act on it without identifying the match?](#sie13421---who-can-act-if-the-answer-is-clear-but-the-match-is-uncertain)

#### SIE.5:4.2 - Record the Result

| Identity question | What to record for the decision |
| --- | --- |
| identity question and use | receiver, the finding or action that depends on the match, wrong-merge/wrong-split consequence |
| entity boundary | kind and criterion for the same individual or occurrence. Include part–whole relations, version, configuration, effective interval and context where they can change the attribution |
| source identifiers | each source entry, the supported referent, remaining candidates or unresolved designation, the relevant rules and context or the assignment and its issuer, restrictions, edition and provenance |
| candidate relations | alternatives that matter here, such as the same entity, a part, version, variant or alternate description, and any distinction the sources still leave open. Retain restrictions on which links can hold together when a conclusion relies on them |
| warrant | the grounds for the disposition. Record material counterevidence, exceptions, rejected alternatives and uncertainty where they affect the conclusion or its use |
| authority | scheme-local, master-data, domain, and receiving-decision scopes |
| disposition | narrowest warranted relation or unresolved result, conditions, source-ID preservation rule |
| downstream and reopen | mapping/composition/interface/test references and the change or observation that reopens the disposition |

#### SIE.5:4.3 - What Changes in Practice

The integration stops minting a common key as proof of identity. Every load-bearing join points to a disposition with grain, interval, source identifiers, evidence, and authority. If a match remains open, find an account that fits the evidence and try to overturn its answer by changing the matches (§4.1.1). Give the finding if at least one account fits and all that fit support it. Keep the remaining alternatives explicit in the interface and its tests.

### SIE.5:5 - Archetypal Grounding - Semiconductor Recall Trace

A recall-triage query crosses a wafer identifier from a fabrication source, die coordinates, device serials, package identifiers, supplier lot identifiers, GS1 event identifiers, and an enterprise material master. The receiving question is whether a shipped device can be traced to an affected fabrication lot.

| Endpoint question | Constructed disposition |
| --- | --- |
| wafer `W-204` and supplier lot `L-88` | not identity; the supplier record asserts that the wafer is a member/output associated with the lot under a bounded process interval. Preserve both identifiers and relation provenance. |
| die coordinate `(x17,y9)` on wafer `W-204` and device serial `D-771` | Suppose the packaging record shows that this die was incorporated in the serialized device. Trace the die as a constituent of that device for the recorded interval. A serial assigned to the singulated die itself can instead identify the same die as the wafer coordinate when the designation rule or identifiable context establishes that referent. In either case retain both source identifiers, their applicable intervals and the assignment, issuer or context that establishes each designation. |
| device serial `D-771` and package code `P-55` | unresolved because the package identifier is reused after rework and the event history lacks effectivity. Keep the exact package history open. Test whether this uncertainty changes the lot-level answer. |
| enterprise material master `M-12` and device serial `D-771` | The master record describes a product class and carries the enterprise attributes it governs. To classify the particular device, establish that it meets the class criterion. Membership in a catalogue family would require the catalogue's own grouping rule. The master and the device each retain their identity. |
| GS1 event `E-901` and device `D-771` | event and object are different entities; the event may concern the device. Never merge their identifiers. |

Tests cover reused package identifiers, a die split/merge error, contradictory supplier events, a missing cross-enterprise link, and a later correction. If the records admit at least one package history and every such history traces the shipped device to the affected lot, the interface can return that lot finding while keeping the `P-55` history unresolved. If at least one history fits and every admissible history excludes the affected lot, return that negative finding. If some lead to the affected lot and others exclude it, obtain the distinguishing rework or effectivity evidence or report the attribution still open. MDM or the domain steward may later decide a master identity. SIE.5 leaves that decision to them. Return to [varying the match while preserving the evidence](#sie5411---what-can-the-records-establish-together).

#### SIE.5:5.1 - Which tests belong to the spares?

For a separate decision about spare devices, an engineer asks whether the tests of two spare units both passed. One log identifies the units tested. A and B are the main units, C and D the spares. A second log gives a reliable result for each of the four runs in order. Run 1 failed. Runs 2, 3 and 4 passed. Each unit was tested once. The logs cover the same tests, but the link between the entries is missing. The only timing constraint is that A and B were tested in the first two runs. Either order is possible. The entries for C and D give no time. A device number alone would leave the test occasion open if a device could be retested. Two test identifiers can refer to the same run by their assignments. Check the issuers’ records.

A and B together account for runs 1 and 2. That leaves 3 and 4 for C and D. Both spares passed. The engineer can also report one failure among A and B without knowing which unit failed. To name the unit to remove, the engineer needs the missing link. Could the engineer instead ask the test crew to remove the unit from run 1? The run number identifies the unit for the crew if they still have the link. For removal, check that both parties have the necessary authority and that the crew can receive the order and carry it out in time. Return to [the receiving action](#sie13421---who-can-act-if-the-answer-is-clear-but-the-match-is-uncertain).

**Now correct one entry.** B could also have been tested on run 3. Everything else stays the same. Start with A, B, C and D on runs 1, 2, 3 and 4 respectively. In [§4.1.1](#sie5411---what-can-the-records-establish-together) the new arrow from B to C says B can take C’s run. Can C’s loss of a place change the group result? Follow B → C → A → B. B takes run 3, C takes run 1 and A takes run 2. B and A contribute nothing to the count of spares that passed. C’s contribution drops from one to zero. Give B the value zero. On B → C and C → A the changes are zero and −1 respectively, giving C zero and A −1. The zero change on A → B would now require B to have value −1. This disagreement locates the cycle that changes the answer. The change to B’s timing matters even though nobody corrected C’s entry. Here are two accounts with B on run 3.

| Possible account | Run for A | Run for B | Run for C | Run for D | Did both spares pass? |
| --- | --- | --- | --- | --- | --- |
| First | 1 | 3 | 2 | 4 | Yes |
| Second | 2 | 3 | 1 | 4 | No |

Even finding a ticket confirming run 3 for B would leave the two answers open. A reliable entry saying whether the failed run tested a spare would settle the question. A new test can tell the engineer about present functioning. By itself it cannot identify the unit in that earlier run. If a single clock supplied several times with the same unknown error, check each proposed account with one correction for all those times. Separate corrections might produce an impossible account.

#### SIE.5:5.2 - A scheduled test may be missing

Return to the original timing condition. Now the first list names four units scheduled for testing. The four runs tested four different units, only three from the list. Any listed main unit that was tested occupied run 1 or 2. Add one empty place to each list. One listed unit has no run and one run tested an unlisted unit. Use the [extended lists in §4.1.1](#sie5411---what-can-the-records-establish-together).

How many listed spares passed in these runs? If a spare was absent, A and B occupied the first two runs, so the other spare passed. If a main unit was absent, both spares ran and at most one failed. At least one spare passed either way. Both could have passed, with A first, the unlisted unit second and the spares last. Knowing that the failed run concerned neither spare would still leave a question. To tell whether both spares were tested, look for the crew’s record of which listed unit went untested, or match the spares to the units actually tested in the run records. A record that names only the failed unit can leave this second question open. A listed unit can have no run at all. Allow for that when bounding the count (§4.1.1). A gap in reporting raises a further question. Would the event have left a record we could see? Compare the [missing receipt](https://fpf.tools/KCAE.COMPOSE:5).

### SIE.5:6 - Bias-Annotation

| Lens | Likely drift | Repair |
| --- | --- | --- |
| Governance | The integration registry becomes the de facto master-data authority. | State the bounded disposition and retain MDM/domain decision ownership. |
| Architecture | One canonical key is required because the platform prefers it. | Carry a surrogate technical key only with source IDs and the identity disposition it indexes. |
| Ontology/Epistemology | Same individual, part, version, variant, alternate, and family relations collapse. | Fix grain and interval, then choose the narrowest warranted relation. |
| Pragmatics | Every identifier pair receives a costly adjudication. | Decide only pairs that are load-bearing for the receiving use; leave independent rows untouched. |
| Didactics | “Same” is read as timeless universal identity. | Display conditions, interval/effectivity, scheme, and forbidden reuse beside the disposition. |

### SIE.5:7 - Conformance Checklist

- [ ] Which finding or action depends on the attribution? What could a wrong merge or split change?
- [ ] The referent kind and identity criterion are clear. The conclusion retains the distinctions in composition, version, context or interval on which that criterion depends.
- [ ] Each entry can be traced to its source and edition. The rule and context or the assignment and its issuer, the restrictions and the available evidence support the stated result, including an unresolved result.
- [ ] Useful non-identity relations are not compressed into a boolean same/different field.
- [ ] Shared strings, co-occurrence, and crosswalk membership are treated only as candidate evidence.
- [ ] The evidence supporting the disposition is inspectable, together with any material counterevidence, unresolved uncertainty or counterexample.
- [ ] Scheme-local, master-data, domain, and receiving-decision authority scopes remain separate.
- [ ] Accepted same-entity rows do not delete source identifiers.
- [ ] Every dependent mapping, composition, interface, and test references the disposition.
- [ ] Reuse, split/merge, version/configuration, part-whole, contradiction, and absent-link cases are tested where applicable.
- [ ] Where several matches depend on one another, the answer accounts for those dependencies and for the possibility of missing or repeated records. At least one account fits the premises of a definite answer. The grounds exclude a different answer at the resolution claimed.

### SIE.5:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | Repair |
| --- | --- |
| Same string, same entity | Resolve each entry under its own assignment or contextual rule, then compare the entities at the required grain and interval using evidence for the claimed relation. |
| Universal `sameAs` | Use the narrowest relation and record unresolved or different cases. |
| Master key by integration fiat | Return master-identity and survivorship decisions to their authority. |
| Version equals object | State whether the use concerns one continuing entity, a version-specific configuration, or a relation among them. |
| Part joined as whole | Fix the entity grain and preserve part-whole relations explicitly. |
| Drop unresolved rows | Expose them as interface and validation branches with dependent actions. |

### SIE.5:9 - Consequences

The package can join warranted identities without losing source trace and can stop only the branches that depend on unresolved identity. Corrective source or steward decisions can be replayed against explicit consumers. The method also reveals when the useful relation is part, version, membership, or event participation rather than identity.

The cost is domain evidence and authority work. Some convenient global keys remain technical indexes rather than semantic truths, and some desired traces return incomplete.

### SIE.5:10 - Rationale

A formation rule determines whether an identifier is well formed. For each entry, recover what its source establishes under the applicable rule, context or assignment. Then ask what the evidence establishes about the relation at the required grain and interval. A record of reassignment can link two entries to the same entity before its serial number is known. Where the evidence permits several identities, preserve those alternatives. Retaining the source entries allows the engineer to reconsider the result as new evidence appears. Master-data and domain decisions remain with their responsible authorities.

### SIE.5:11 - SoTA-Echoing

Which links do we need to settle? For a decision under an agreed model of error and loss, [Sadinle’s partial estimate](https://arxiv.org/pdf/1601.06630#page=20) can leave doubtful links for review. This can save adjudication where the loss is acceptable. For a guarantee under the source constraints, keep even an unlikely alternative if it can defeat the conclusion. The work in §4.1.1 can settle the question without settling all the links. In either approach, establish what the identifiers denote and who can decide the attribution.

| Source line | Adopt, adapt, or reject | Role and limit |
| --- | --- | --- |
| Current FPF identity and relation law | adopt | Keeps identity and direct relations as explicit claims; generic law does not decide a domain pair. |
| [ISO 8000-115:2024](https://www.iso.org/standard/88847.html?browse=tc) | adapt | Contributes identifier owner, use restriction, semantics, and resolution inputs; excludes identifier creation, query/response syntax, and resolution method and does not decide equivalence. |
| [PROV-O](https://www.w3.org/TR/prov-o/) | adapt | Supplies specialization, alternates, derivation, attribution, revision, and invalidation relations useful to evidence; provenance relations are not blanket identity. |
| [SEMI traceability standards](https://www.semi.org/en/products-services/standards/traceability) and [GS1 EPCIS 2.0.1](https://ref.gs1.org/standards/epcis/2.0.1/) | adapt | Supply semiconductor and event-based identity/traceability probes; scheme use does not create enterprise master identity or authorize recall. |
| [Sadinle, *Bayesian Estimation of Bipartite Matchings for Record Linkage*](https://arxiv.org/abs/1601.06630) and [*Quality assessment in data linkage*, §5](https://www.gov.uk/government/publications/joined-up-data-in-government-the-future-of-data-linking-methods/quality-assessment-in-data-linkage) | adapt | Reason about links together and follow false or missed links into the intended analysis. A plausible match can guide inquiry. A guarantee under the stated facts has to survive the alternatives those facts leave open. |
| [Console, Guagliardo and Libkin, *On Querying Incomplete Information in Databases under Bag Semantics*](https://www.ijcai.org/proceedings/2017/138) | adapt | Use the range of counts over possible completions. Here the constraints come from how the two records were made. The complexity results for their query languages do not carry over by analogy. |
| [Bienvenu et al., *Recent Advances in Logic-Based Entity Resolution*](https://sigmodrecord.org/publications/sigmodRecord/2509/pdfs/03_Principles_Bienvenu.pdf) | adapt | In LACE, constraints restrict which merges can coexist. A merge can hold throughout the preferred solutions or only in some. In §4.1.1 the receiving question can concern a count even when a particular merge remains open. Restrict the alternatives to preferred solutions only if the use warrants that restriction. |
| [Kuhn, *The Hungarian Method for the Assignment Problem*](https://doi.org/10.1002/nav.3800020109) and [SciPy, full bipartite matching](https://docs.scipy.org/doc/scipy/reference/generated/scipy.sparse.csgraph.min_weight_full_bipartite_matching.html) | adopt within §4.1.1 | Optimize an additive count over allowed one-to-one pairings. Neither the algorithm nor the score establishes that the lists are complete. |
| [Tassa, *Finding All Allowed Edges in a Bipartite Graph*, Theorem 2.2 and Algorithm 2](https://arxiv.org/pdf/1107.4711#page=3) | adapt in §4.1.1 | With a perfect matching, a return path tests whether a proposed exchange can be part of another perfect matching. To test a count, we also sum the changes along the cycle. That step needs additive contributions. Further restrictions can couple cycles. |
| [A. Volgenant (2004), *Solving the k-cardinality assignment problem by transformation*](https://doi.org/10.1016/S0377-2217(03)00205-4) | adapt in §4.1.1 | Reduce a prescribed number of pairs to a full assignment. The records must supply the possible overlaps and the conditions for leaving an entry unmatched. The reduction preserves feasible matches under those conditions. It cannot establish that a source would have recorded every event. |
| golden-record or score-only merging | reject as sufficient | It may support candidate generation or a steward decision. Preserve source identifiers, relation kinds and authority. |

Reopen the affected dispositions when an issuer reassigns one code, or when a change to a formation or resolution rule alters which entries a query can accept or resolve. New event or configuration evidence, a changed grain or interval, and repeated failures to express an action-changing relation can also reopen the result.

### SIE.5:12 - Relations

- `SIE.1` supplies the receiving use, any action it calls for, identity-sensitive answer claims, loss boundary, tests, and stop.
- `SIE.2` supplies the source entries with the contexts for their rules or the issuers of their assignments, restrictions, source claims, editions, provenance and authority gaps.
- `SIE.4` may expose an identity question but does not answer it merely by accepting a semantic correspondence.
- `SIE.6` consumes identity dispositions when composing claims about the same bounded entity; it preserves contradictory claims separately.
- `SIE.7` and `SIE.9` reference dispositions rather than copying only merged keys.
- `SIE.10` tests every load-bearing identity premise. MDM and domain authorities retain master identity, authoritative values, and action.

### SIE.5:End

## SIE.6 - Fuse Source-Qualified Claims without Erasing Conflict

> **Type:** Method pattern
> **Status:** Stable
> **Normativity:** Normative method guidance within SIE; examples are constructed and non-normative.
>
> **Primary working result:** a `SourceQualifiedClaimFusion@Use` that preserves each source claim, subject and any relied-on identity premise, scope, interval, authority, uncertainty, derivation, and relation to other claims, then returns a qualified view, explicit conflict, non-comparability, or unresolved result for one receiving use.

### SIE.6:1 - Problem Frame

**Use this when** a receiving answer must combine claims from separately governed sources and a simple union, priority rule, average, overwrite, or “golden record” would hide differences in meaning, subject, time, authority, or uncertainty. The recognizable failure is one clean value whose provenance can be displayed but whose conflict or non-comparability can no longer be recovered.

For one receiving question, state the source claims and the subject relation it requires. The first result is either a qualified view with its derivation or a conflict, non-comparability or unresolved branch.

The receiver can interpret the answer and its grounds. Do not use SIE.6 to decide domain truth, authoritative value, survivorship, risk acceptance, or action. The authorized domain or receiving participant may use the composition to choose. Preserve the basis for that choice.

### SIE.6:2 - Problem

Claims that share a field name can concern different concepts, entities, grains, intervals, or authority scopes. Claims that do concern the same entity can disagree without either being malformed. A timestamp does not settle whether one claim supersedes another; a source rank does not explain why the rank applies; and an average can be meaningless across different measurement definitions.

If composition silently collapses these differences, later validation can test only the fused value. It cannot test the losing claim, the identity premise, the conflict rule, or the receiver's permitted use. Provenance survives as a list of sources but no longer constrains meaning.

### SIE.6:3 - Forces

| Force | Tension |
| --- | --- |
| Simplicity | Receivers may prefer one view even when the source claims warrant several qualified rows or an explicit conflict. |
| Authority | Some sources are authoritative for bounded claims, while no source may own the whole receiving question. |
| Time | Newer claims may supersede older ones, while differing intervals, effectivity, or observation times can make them jointly informative. |
| Identity | Composition needs a subject relation, while an unresolved identity premise must stop only the dependent branch. |
| Uncertainty | Quantification can support comparison, while unlike confidence, status, or evidence forms should not be normalized without warrant. |
| Performance | Precomputed canonical values are convenient, while preserving source-qualified alternatives and derivation costs storage and query work. |

### SIE.6:4 - Solution

Compose claims only after their meanings, subjects, scopes, intervals, authority, uncertainty, and provenance are explicit. Classify the relation among claims before applying a rule. Preserve the source claims and any relied-on identity premises in the result. Return a qualified view only under a stated rule and use boundary; otherwise return conflict, non-comparability, or unresolved.

#### SIE.6:4.1 - Pattern-Use Unfolding

1. **Name the receiving question and any action the answer must support.** State what the composed answer may change and which outcomes are acceptable: one qualified row, several rows, conflict, non-comparability, unresolved, or stop.
2. **Identify the source claims.** Reference `SIE.2` rows and `SIE.4` correspondences. Record each proposition or data-derived claim, scope, interval/effectivity, units, status, uncertainty, derivation, source, and authority.
3. **Bind the subject relation needed by the use.** Reference `SIE.5` when composition depends on claims concerning the same entity. For separately attributed claims about distinct subjects, preserve their subjects and attribution. Keep an explanation of unused identity only when it affects interpretation or later reliance. A correspondence alone does not establish subject identity.
4. **Test comparability.** Try stating each claim for the same proposed comparison. Reconstruct what each side counted, observed or authorized, for which subjects, units and times. A common unit may still count stock on one side and promises on the other. Keep any conversion and its limits visible. Preserve non-comparability as a result.
5. **Classify the claim relation.** Distinguish compatible conjunction, refinement, overlap, duplication, supersession under a justified rule, contradiction, non-comparability, and unresolved relation. Where the claims can be compared, try to describe a case that satisfies them all under the same assumptions, allowing for uncertainty. Different cases for each pair need not fit all the claims together. Failure to find a case is inconclusive. To establish a conflict, show that the constraints leave no joint possibility, for instance because satisfying some claims rules out another. For refinement, compare what the two claims permit for the same receiving question under the established interpretation. Match their subjects, meanings and applicable times or conditions. Show a case the proposed refinement admits and why every such case satisfies the earlier claim. To establish a strictly narrower answer, identify an answer to the receiving question that has been ruled out. A later report about a different time can instead supersede an earlier report for a current decision under the applicable rule.

   **What overlaps?** For two lists that may count the same items, use SIE.5 §4.1.1. For claims about the same quantity, compare the values each allows. The ranges overlap in part if you can exhibit a common value, a value allowed only by the first and one allowed only by the second. Neither claim then settles what the other adds. To rely on both, check that their grounds admit a common case. Two estimates can permit the same value under incompatible assumptions. If the receiving rule lets you rely on both, keep only values attainable when both hold. What can the recipient now conclude that neither could settle alone?
6. **Choose a bounded composition rule.** Examples include retaining all qualified claims, selecting one claim under an explicit domain authority/effectivity rule, deriving a new claim through a stated calculation, or returning conflict. Choose from the receiving operation. For a threshold, use the admissible joint values to bound the quantity that actually matters. For a common action, keep options the receiver can take under the terms in every case still indistinguishable at the decision. Check what evidence of the claims the receiver can pass on with that action. For a guarantee, require success in each of those cases. For a target fraction, apply the [same test as the recipient](#sie141---pattern-use-unfolding) to the results of the rule over the agreed population. [Which of those options can the participants carry out together?](#sie13421---who-can-act-if-the-answer-is-clear-but-the-match-is-uncertain) For a list of individual claims, retain the distinctions needed to settle membership. Explain any loss that affects reliance.

   **Can one claim settle just one side of the question?** For the same subject and time, work out what must be true whenever the receiving test succeeds. A source that rules out a necessary condition can rule out a candidate even if it could never justify acceptance. To see what you still need, keep the source answer fixed and vary what the two rules treat differently. Take one case that passes and one that fails. Trace the difference to what the source counted or excluded. For a threshold, express the quantity the recipient needs in terms of the reported quantity and any missing contributions. Substitute that expression into the threshold to find what bound on the missing contributions would settle it. Use any bound already available before asking for more. For a definite answer, check that each possible outcome, including silence where possible, with what the recipient already knows, leaves only passing cases or only failing ones. Several checks may be needed. Check whether the receiver needs that distinction before seeking it (F.9:4.2, SIE.4).
7. **Construct the qualified output.** Include the source claims or stable references, applied rule, any relied-on identity premise, derived value if any, provenance/trace, authority boundary, uncertainty, conflict/non-comparability status, and permitted receiving use.
8. **Expose failure and challenge.** Define missing-source, stale-source, unresolved-identity, incompatible-unit, contradictory-authority, and unsupported-default branches. Do not convert them into null or a chosen value without the contract's permission.
9. **State downstream and reopen conditions.** Identify mappings and interfaces that consume the composition and the source, identity, rule, authority, or use change that reopens it.

#### SIE.6:4.2 - Record the Result

| Composition position | Required content |
| --- | --- |
| receiving use | question, any action served, acceptable output branches |
| source claims | propositions or data claims, meanings, subjects, scopes, intervals/effectivity, units, status, uncertainty, source and derivation |
| identity premise | referenced `SIE.5` disposition when composition relies on identity; an explanation of unused identity only when it affects interpretation or later reliance |
| comparability | compatible dimensions and any difference that prevents comparison |
| claim relation | conjunction, refinement, overlap, duplicate, qualified supersession, contradiction, non-comparability, unresolved |
| composition rule | rule, authority/evidence basis, conditions, rejected alternatives, semantic loss |
| output | qualified view or explicit conflict/non-comparability/unresolved result, provenance/trace, permitted use |
| downstream and reopen | mapping/interface references, failure branches, changes that reopen the composition |

#### SIE.6:4.3 - What Changes in Practice

The team stops treating a canonical value as the natural output of integration. A receiver can see why claims were combined, retained separately, or stopped, and can return to the source, identity, authority, or rule that changes the answer.

### SIE.6:5 - Archetypal Grounding - Provider Availability Claims

Two providers expose availability for the same buyer-recognized product family. Provider A returns `onHand = 12` at 10:00; Provider B returns `availableToPromise = 9` at 10:02. A purchasing integration initially proposes a single `available = 21` value.

The source inventory shows that `on hand` is current physical stock before reservations, while `available to promise` is the quantity B can offer under its reservation rules for the stated horizon. That figure alone does not establish a commitment to this buyer. The values are not additive and are not globally equivalent. A product-family correspondence exists, but individual inventory objects are not asserted identical.

| Claim relation question | Constructed result |
| --- | --- |
| Can the two values be summed? | non-comparable for summation because definitions, allocation rules, and authority scopes differ |
| Which provider can supply eight units now? | For one source, establish that one provider can deliver eight units of the right product now on the buyer’s terms. If the buyer needs a commitment, also check that the provider has made it for this order. For a complete list, settle both providers under their own rules. Use A's reservations and B's promise horizon where their values determine eligibility. |
| What if Provider A reports 12 and a later status reports 4? | classify by source occurrence, observation interval, and justified supersession rule; retain both claims and derivation rather than overwriting silently |
| What if product identity is unresolved? | retain the `SIE.5` alternatives. If there are admissible bindings and all of them give the same answer to the buyer’s question, return it with the identity limit. Withhold an individual match or recommendation that changes with the binding |
| What if one API times out? | return available source-qualified rows plus an incomplete-result flag if the contract permits; never substitute zero |

**Example of deriving the missing comparison.** Suppose the buyer needs to know whether A had at least eight units free at 10:00. Take one product in one stock pool. Under A's rule for this example, every unit on hand was either reserved or free, never both, and only units on hand could be free. Fewer than eight on hand would settle a negative answer. With twelve on hand, four reserved would leave eight free and five would leave seven. Ask A whether at most four of those twelve units were reserved at that instant. Either answer settles this question. An exact reservation count would add nothing to this decision.

Now suppose the buyer needs the exact number free. Two reliable reports cover that same stock at 10:00. One gives a range of two to four reservations, the other four to six, including the endpoints. Each reservation covers one unit of stock and each reserved unit appears once in the count. Suppose these are their only constraints on the twelve units. Four reservations fit both reports, three fit only the first and five only the second. Either report on its own leaves the count open. Together they establish four reserved and eight free. For the earlier question about **at least** eight free, the first report alone would suffice.

If both providers' systems display `available`, qualify each heading by what its source counts. Under A’s rule, “at least eight free” implies “at least eight on hand” **for A at the same instant**. The converse can fail. With twelve on hand and five reserved only seven would be free. That possibility illustrates the rule before we use the two reports. Their joint evidence excludes it at 10:00. B's figure of nine concerns another provider and may cover a different horizon. Check the horizon (SIE.11:5.2). For example, B might count an inbound delivery that will arrive tomorrow. To name one supplier now, stop if B alone meets all the buyer's terms. To list every eligible supplier, check A as well, including whether its earlier balance still applies.

The interface can return two qualified provider rows, explicit non-comparability for arithmetic aggregation, and a missing-source branch. Purchasing owns supplier choice and risk acceptance.

### SIE.6:6 - Bias-Annotation

| Lens | Likely drift | Repair |
| --- | --- | --- |
| Governance | A source priority table silently decides truth or business action. | Name the authority and claim scope for every selection or supersession rule. |
| Architecture | The target schema requires one value and erases alternatives. | Change the output shape or expose conflict/non-comparability as first-class branches. |
| Ontology/Epistemology | Data values, claims, facts, and decisions collapse. | Record propositions, scope, uncertainty, derivation, and receiver decision separately. |
| Pragmatics | Every disagreement becomes an elaborate dispute. | Check the subjects and periods. What could the recipient conclude from each claim and from the claims together (§4.1)? Classify only relations that can affect the answer, its required grounds or the use of the claims. Retain independent claims without forced comparison. |
| Didactics | “Fusion” is read as merge or averaging. | Hold the single value fixed and vary the source claims in ways that would still produce it. Check whether the recipient’s proposed inference holds throughout. Where the claims cannot support that inference, show which claims to retain separately and why (§5). |

### SIE.6:7 - Conformance Checklist

- [ ] The receiving question and every allowed output branch are explicit.
- [ ] Source claims retain meaning, subject, scope, interval/effectivity, units, status, uncertainty, source, and derivation.
- [ ] Every load-bearing subject identity premise is referenced and tested.
- [ ] Comparability is judged before aggregation or selection.
- [ ] Compatible, refining, overlapping, duplicate, superseding, contradictory, non-comparable, and unresolved relations are distinguishable.
- [ ] A composition rule states its authority/evidence basis, conditions, rejected alternatives, and loss.
- [ ] Source claims remain recoverable from the output.
- [ ] Missing, stale, unresolved-identity, incompatible-unit, contradictory-authority, and default branches are explicit where applicable.
- [ ] The result does not claim domain truth, authoritative value, preference, authorization, or action beyond its source and receiver boundaries.

### SIE.6:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | Repair |
| --- | --- |
| Last write wins | State why time establishes supersession for this claim and interval; otherwise retain both. |
| Trusted source always wins | Name the scope of the source’s authority and preserve losing claims and conflict. |
| Average the values | Establish compatible meaning, subject, unit, interval, and aggregation semantics first. |
| Null means zero or absent | Preserve missing, unavailable, unknown, not applicable, and zero as distinct branches. |
| Provenance after fusion | Keep source claims and derivation as inputs to the composition, not decoration on the result. |
| One canonical fact | Return a qualified view only when the use and authority rule warrant it; otherwise return plural claims or conflict. |

### SIE.6:9 - Consequences

Receivers obtain explainable views and conflict branches. Corrections can target the source claim, identity premise, composition rule, or receiving use without reconstructing an opaque golden record. Different receiving uses can justify different bounded views of the same preserved claims.

The cost is richer output and explicit rule ownership. Some applications must handle plural, incomplete, or conflicting results instead of one scalar value.

### SIE.6:10 - Rationale

A source claim asserts something about a subject within a stated scope. Composition is a new derivation whose premises and authority must remain inspectable. Preserving the inputs is what makes conflict, correction, and changed-use replay possible.

### SIE.6:11 - SoTA-Echoing

The best-known line combines claim individuation, provenance, authority-aware data integration, and explicit uncertainty. The serious default is master-record survivorship or source ranking. Those Methods can be valid under an authorized MDM use, but they are defective as a universal semantic-integration default because they hide non-comparability and transfer authority. SIE.6 adapts the line by making the qualified composition or explicit conflict the domain result.

| Source line | Adopt, adapt, or reject | Role and limit |
| --- | --- | --- |
| Current FPF `C.2.1` | adopt | Keeps claims as distinct representational objects; SIE supplies the cross-source use composition. |
| Current FPF `A.10` | adopt | Governs claim-bound evidence and provenance reliance; evidence law does not choose the domain truth or action. |
| [PROV-O](https://www.w3.org/TR/prov-o/) | adapt | Supports derivation, attribution, revision, and invalidation traces; provenance alone establishes no truth, priority, or comparability. |
| MDM survivorship and golden-record practice | adapt only under direct authority | May supply an authoritative-value result for a bounded domain; SIE preserves its source and scope rather than generalizing it. |
| last-write, average, or global source-rank defaults | reject as universal | Each may be a justified local rule, but none is semantically safe without compatible claims and authority. |

**How far do the claims settle the question?** Under the chosen rule (§4.1), check that at least one combination is possible and see which conclusions hold across all remaining combinations. In §5 one authoritative figure for free stock can settle several thresholds for the same product, pool and instant. A bound may suffice for one. At A the stock on hand divides into reserved and free units. To find the reservation limit for the order, subtract the quantity needed from the stock on hand. If the result is negative, that stock cannot suffice. Otherwise, if still in doubt, ask A whether reservations exceeded that limit. Even a settled answer about eligibility can leave the provider choice open. [Can the recipient give one instruction that works across the remaining matches?](#sie13421---who-can-act-if-the-answer-is-clear-but-the-match-is-uncertain)

Reopen when a source claim, identity premise, authority rule, interval, uncertainty model, or receiving use changes, or when representative conflict cases cannot be expressed without hiding action-changing information.

### SIE.6:12 - Relations

- `SIE.2` supplies source claims, meanings, editions, authority, provenance, currentness, and gaps.
- `SIE.4` supplies the qualified correspondences needed to compare claim predicates or values.
- `SIE.5` supplies load-bearing subject identity dispositions; claim conflict does not alter those identities by itself.
- `SIE.7` may implement the qualified composition rule but must preserve its branches and trace.
- `SIE.9` determines how to report qualified views, plural claims, conflict, non-comparability and incomplete information from a source under each recipient’s disclosure terms.
- `SIE.10` tests the composition rule and negative branches. MDM, domain, and application owners retain truth, value, preference, authorization, and action.

### SIE.6:End

## SIE.7 - Specify Semantic Extraction and Transformation Mappings

> **Type:** Method pattern
> **Status:** Stable
> **Normativity:** Normative method guidance within SIE; examples are constructed and non-normative.
>
> **Primary working result:** an `ExecutableSemanticMappingSpecification@Use` that states source and target schemes, accepted correspondence premises and any relied-on identity or claim-composition premises, extraction and transformation rules, selection and cardinality, units and codes, conditions, defaults, errors, information loss, trace, tests and any examples needed to distinguish expected responses.

### SIE.7:1 - Problem Frame

**Use this when** accepted semantic correspondences must become repeatable extraction or transformation behavior, or existing code contains joins, conversions, defaults, and exclusions that cannot be traced to their semantic premises. The recognizable failure is a pipeline that runs successfully while changing meanings, merging unresolved identities, dropping conflicts, or inventing values through defaults.

For the named use, specify the executable semantic rules independently of the pipeline that may run them. First bind each output claim to accepted input senses and any relation, identity or composition results it relies on. The specification must be precise enough to implement and test without reopening its semantic choices in code.

Data Engineering or another implementer receives the mapping specification, and validation can trace its rules to their premises. Do not use SIE.7 to choose virtual versus materialized realization, build or operate the pipeline, or authorize access. A correspondence set is an input, not executable behavior; a running transform is evidence, not the specification itself.

### SIE.7:2 - Problem

Mapping logic is often dispersed across SQL, ETL configuration, model transformations, lookup tables, API adapters, and undocumented operator knowledge. The same “mapping” word then refers to a semantic relation, an extraction query, a unit conversion, a data movement, and the Work that ran it.

When these objects collapse, semantic review happens after implementation and cannot identify what was intended. Defaults conceal missing inputs, many-to-one mappings drop distinctions, identifiers are normalized without issuer context, and error rows vanish. A code diff reveals mechanics but not the receiving-use claim it is allowed to produce.

### SIE.7:3 - Forces

| Force | Tension |
| --- | --- |
| Executability | Rules must be precise enough to run, while binding them to one technology can hide their semantic intent. |
| Completeness | Every output branch needs behavior, while invented defaults make an incomplete rule appear total. |
| Performance | Efficient joins and precomputation matter, while optimization must preserve semantic premises and trace. |
| Cardinality | Source and target structures differ, while one-to-many and many-to-one choices can create loss or duplication. |
| Error handling | Operational systems prefer a value or null, while semantic failure needs distinct unresolved, incompatible, stale, and source-error branches. |
| Change | Stable rule identifiers aid maintenance, while source editions and accepted correspondences can invalidate a rule. |

### SIE.7:4 - Solution

*Start with what the receiver counts as one result. Follow the records that could support it through each join or split. Compare the results, their multiplicity and the evidence that survives with what the receiver needs (§4.1, steps 5–9).*

Specify semantic mapping rules separately from their implementation. Bind every rule to a receiving-use contract, the source and target schemes, accepted correspondence premises, and any identity or claim-composition premise on which that rule depends. Make selection, cardinality, conversions, defaults, errors, loss, trace, and tests explicit. Require implementations to preserve these behaviors or return a named discrepancy.

#### SIE.7:4.1 - Pattern-Use Unfolding

1. **Name the output claim and receiver.** State the target field or proposition, its meaning, grain, interval/effectivity, and any action it supports.
2. **Bind source and target schemes.** Reference the `SIE.2` source rows and target interface/model definitions, editions, profiles, units, codes, identifiers, and access assumptions.
3. **Bind semantic premises.** Identify the accepted `SIE.4` rows that warrant a positive mapping and any `SIE.5` identity or `SIE.6` composition or conflict results it needs. An unresolved premise stops the dependent assertion. Use the reported dispositions to specify the response. [Can the requested conclusion still hold across all the admissible matches?](#sie5411---what-can-the-records-establish-together)
4. **Specify selection and extraction.** State source records, predicates, joins, windows, configuration/effectivity filters, ordering, and behavior for missing or duplicate inputs. For a negative answer, specify how the rule distinguishes no event from no visible record. What must the source cover? Which [corrections](#sie1354---which-receipt-can-we-cite) must the extraction still find if it filters on an earlier event date?
5. **Specify transformation.** Start with an allowed input. From the source definitions and the receiving rule, derive what to return or why to withhold a value independently of any particular implementation. For a design, you can construct an input that meets the source rules. A small case worked by hand can help you start. Check actual data only through permitted access. Trace each split, aggregation, conversion, normalization and lookup back to the source and target rules that warrant it. Vary the entries and state which operation applies in each case, including when to withhold the value. Specify the direction, inputs and derivation so another implementer can reproduce it. Name the authority for any conversion or code table.
6. **Specify cardinality and identity preservation.** State one-to-one, one-to-many, many-to-one, or conditional behavior. Keep source identifiers and disposition references when rows combine or split.

   **What counts once?** Start with what counts as one result for the receiver. For an admissible input, form the combinations allowed by identity, role and time together. Where the links remain uncertain, derive the result separately for each way the records can fit. Pooling possible joins can count mutually exclusive links together. Several combinations may justify one result, describe separate results or leave the match open. Vary allowed omissions, repeats and overlaps. Which required result would be lost or counted twice? If several paths supply evidence for one occurrence, preserve each required source link even when the occurrence counts once. To obtain the exact count by counting the returned occurrences, establish that each occurrence in scope contributes once and only those in scope contribute. If some identities remain open, can you [establish the same total across all admissible correspondences](#sie5411---what-can-the-records-establish-together)? That can settle a request for a number while leaving a request to name the occurrences open. [What would joining every matching row count?](#sie75---archetypal-grounding---ap242qif-mapping-rules)
7. **Specify defaults and errors.** Distinguish absent, unknown, not applicable, inaccessible, stale, incompatible, unresolved, source failure, and actual zero or empty value. When several failures coincide, preserve every distinction needed to act, repair or establish the result. If one failure prevents a check, leave that check open. Permit a default only when the contract and semantic warrant state its meaning and loss.
8. **State information loss and forbidden reuse.** Try making two allowed inputs produce the same output. Vary a value within the rounding interval, change its provenance or add a conflicting entry. Hold fixed what else the recipient can use in time. If the common output leaves the recipient unable to establish the required answer or its grounds, restore the distinction by a permitted route or limit the use (SIE.1 §4.1). If one workable action will do, try one instruction across all cases that still look alike. For a promised choice, can the recipient still take any of the offered options when the choice is due, starting from the same preparation? If the reply falls short, [test a different reply](https://fpf.tools/SIE.9:4.1) or limit the use. A reply may have to supply a document even if it tells the recipient nothing new. What did the parties agree to supply, in what form and by when? State what was dropped or coarsened and where that loss is accepted.
9. **Specify trace and expected behaviour.** Identify each rule and how to trace its input to its output. State the expected response where different inputs or source conditions could change a promised use. Use a discriminating example, boundary or error case when it makes the required behaviour testable.
10. **Define implementation conformance and reopen.** State observable behavior an implementation must match and source, premise, contract, or target changes that invalidate the rule.

#### SIE.7:4.2 - Record the Result

| Mapping position | Required content |
| --- | --- |
| rule and use | stable rule identifier, receiver, output claim, grain, interval/effectivity |
| schemes | source/target assets, models/schemas, editions/profiles, fields/types/relations, units/codes |
| semantic inputs | correspondence dispositions, conditions for an accepted mapping, required identity and composition or conflict results |
| extraction | selection, joins, filters, windows, effectivity, duplicates, missing-input behavior |
| transformation | direction, construction/decomposition/aggregation, conversions, lookups, derivation |
| cardinality and identifiers | source-target multiplicity, split/merge behavior, source-ID and premise preservation |
| defaults and errors | distinguished states, permitted default and meaning, coexisting failures, blocked checks, quarantine or stop |
| loss and trace | accepted/forbidden loss, provenance, rule and premise references, input-output trace |
| examples and conformance | observable input-to-output behaviour over the promised branches, discriminating cases where needed, reopen conditions |

#### SIE.7:4.3 - What Changes in Practice

Semantic rules and their premises become independently reviewable. Data Engineering can optimize or replace an implementation while preserving the mapping behavior, and a failed output can be traced to a source premise, rule, implementation discrepancy, or receiving-use change.

### SIE.7:5 - Archetypal Grounding - AP242/QIF Mapping Rules

The AP242/QIF package needs a row set for the configuration-bound inspection query. Its specification includes these constructed rules:

| Rule | Semantic and executable behavior |
| --- | --- |
| `MAP-SIE-APQ-01` | Select the released AP242 product-definition revision/configuration supplied by Systems Engineering and filter features by effectivity `E`. Do not select “latest” as a substitute. |
| `MAP-SIE-APQ-02` | For each accepted `SIE.4` plan-characteristic-concerns-feature row, join exact source identifiers only under the referenced `SIE.5` feature disposition. Preserve AP242 and QIF IDs and issuers. |
| `MAP-SIE-APQ-03` | Compose AP242 definition/effectivity and QIF plan/result claims through the referenced `SIE.6` result. Emit compatible qualified claims, explicit contradiction, non-comparability, or unresolved branches; never overwrite. |
| `MAP-SIE-APQ-04` | Convert units only through the contract-approved code/unit table and retain original value, unit, conversion rule, precision, and loss. An unknown unit stops that result row. |
| `MAP-SIE-APQ-05` | Report the applicable reasons together (SIE.9:5). When both objects are identified, distinguish an incomplete plan excerpt leaving assignment unknown from a governing plan establishing no assignment at this revision and effectivity. |

Suppose two distinct observations concern one characteristic and two plan excerpts each confirm the same assignment. Joining each observation to each excerpt produces four rows. The receiver asks for observations. On evidence of the two observation identities and full coverage, return two observations and preserve both plan references for each. Counting the rows would count supporting combinations. Counting distinct values could lose an observation when both readings agree. For a question about the number of characteristics the same evidence gives one ([§4.1, step 6](#sie741---pattern-use-unfolding)).

Positive examples cover one known configuration/feature/characteristic/result chain. Boundary cases cover one-to-many characteristics and repeated results. Negative cases cover an obsolete revision, incompatible feature, unresolved identity, unknown unit, contradictory result status, and absent QIF plan. A SQL view, R2RML mapping, QVT transformation, or application code may implement the rules. None changes the specification without reopening the affected rule.

### SIE.7:6 - Bias-Annotation

| Lens | Likely drift | Repair |
| --- | --- | --- |
| Governance | Mapping code silently decides source priority, identity, or authoritative value. | Require references to accepted premises and the direct authority for conversions or defaults. |
| Architecture | A tool's expressiveness defines the semantic rule. | State implementation-independent behavior and return an implementation gap when the tool cannot preserve it. |
| Ontology/Epistemology | Correspondence truth, transformation rule, performed transformation, and output claim collapse. | Keep the rule and its evidence separate from execution occurrences and resulting claims. |
| Pragmatics | The specification reproduces every implementation detail. | Include only behavior needed to preserve semantics, errors, trace, and conformance. |
| Didactics | Examples are copied as the complete rule. | State the rule for the allowed inputs. Derive the expected response independently of the implementation. Use an example as a test only for the behaviour it distinguishes. |

### SIE.7:7 - Conformance Checklist

- [ ] Every rule names a receiving output claim and use.
- [ ] The specification identifies the source and target schemes, editions/profiles, meanings, units, codes, and identifiers used by each rule.
- [ ] Accepted correspondence premises and any relied-on identity or composition premises are referenced rather than re-decided in code.
- [ ] Selection, joins, filters, windows, effectivity, duplicates, and missing inputs are explicit.
- [ ] Transformations, conversions, external lookups, and their authority are explicit.
- [ ] Cardinality, split/merge behavior, and source-identifier preservation are specified.
- [ ] Absent, unknown, not applicable, inaccessible, stale, incompatible, unresolved, source failure, zero, and empty values remain distinguishable where relevant.
- [ ] Defaults have a semantic warrant, accepted loss, and test.
- [ ] Information loss, forbidden reuse, provenance, and input-output trace are inspectable.
- [ ] The specification defines observable conformance for the promised branches, including interacting errors, boundaries or changes where they affect a receiving use.
- [ ] The specification claims no running pipeline, service level, or receiving-use validation.

### SIE.7:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | Repair |
| --- | --- |
| SQL execution treated as semantic justification | Recover the semantic rule, premises, loss, errors, and tests; check the SQL implementation against them. |
| Crosswalk equals transformation | Add selection, direction, cardinality, conversions, defaults, errors, trace and observable results over the allowed inputs. |
| Null for every failure | Define distinct semantic and operational states and their receiver behavior. |
| Latest record wins | Use the direct configuration/effectivity or justified interval rule. |
| Replace the source entries with a normalized identifier and lose their meaning | Keep the original entries and how they were resolved. Preserve the context for a rule and the issuer for an assignment. Reference the identity disposition. |
| Hidden unit conversion | Record source/target units, authority, precision, loss, and counterexample tests. |

### SIE.7:9 - Consequences

Implementers receive a bounded contract that can survive technology change, and reviewers can distinguish a semantic defect from an implementation defect. Before adopting a faster implementation, check that over the required inputs it still yields the promised answers, distinguishes missing or conflicting evidence as agreed and preserves the links from each claim to the rules and inputs the recipient is entitled to inspect (§4.1, steps 6–9). In §5, joining faster but counting four observations instead of two fails that test.

The cost is specifying the rules and any cases needed to test them before or alongside coding. Some tools cannot represent the required branches or trace and must be wrapped, changed, or rejected for this use.

### SIE.7:10 - Rationale

A semantic correspondence states a relation; an executable mapping states how source occurrences produce target claims under conditions. Making that extra structure explicit gives the implementer a specification of the selected meaning and grounds for returning a gap. The undertaking determines who may choose or change that meaning.

### SIE.7:11 - SoTA-Echoing

The best-known line combines declarative mapping languages, model transformation, traceability, and representation-preservation checks. The serious default is code-first ETL that leaves semantic premises and loss implicit. SIE.7 makes the receiving-use mapping contract independently recoverable, including its negative states. Code and its documentation can carry that contract. Derive the acceptable results and losses from the source meanings and agreed use (§4.1, steps 5–9). Compare the code’s behaviour with that derivation. Include missing and conflicting inputs.

**Where should we remove duplicates?** If an occurrence has a reliable key, grouping by that key before a join can reduce repeated work. Before replacing the rows by one, check what the join will need from each row. Try changing which values occur together while keeping the proposed summary fixed. If the join would select a different required result or lose evidence the receiver needs, keep those combinations or compute the affected part of the join first. Keep the evidence the receiver may need from each row. If one key covers assertions with different effects, apply the source rules for those assertions first ([EPCIS error declarations](#sie1354---which-receipt-can-we-cite)). Reopen the grouping rule when the source changes what the key identifies.

| Source line | Adopt, adapt, or reject | Role and limit |
| --- | --- | --- |
| Current FPF `A.6.3.RT` | adopt | Governs preservation through representation transition; it does not specify this domain mapping. |
| [R2RML](https://www.w3.org/TR/r2rml/) | adapt | Demonstrates declarative relational-to-RDF mapping structures; RDF and relational sources are optional technology families. |
| [OMG QVT 1.3](https://www.omg.org/spec/QVT/) | adapt | Contributes model-query/view/transformation and trace forms; MOF/QVT is not mandatory. |
| [PROV-O](https://www.w3.org/TR/prov-o/) | adapt | Supports derivation and activity/agent/entity trace; provenance does not prove semantic preservation. |
| code-first ETL with implicit semantic premises | reject as sufficient | Execution must be checked against an independently recoverable rule, loss, and branch contract. |

Reopen when an input or target scheme changes, a correspondence/identity/composition premise changes, a counterexample defeats the rule, the receiver changes accepted loss, or implementations cannot produce the required claims, error responses or evidence under the agreed conditions.

### SIE.7:12 - Relations

- `SIE.1` supplies the output claims, accepted loss, service conditions, tests, and stop.
- `SIE.2` supplies source and target semantics, editions, identifiers, units/codes, provenance, and gaps.
- `SIE.4` supplies accepted correspondence premises; `SIE.5` and `SIE.6` supply identity and composition results when a rule relies on them.
- `SIE.8` consumes rule behavior and implementation conditions to compare realization alternatives.
- `SIE.9` determines which outputs and error branches each recipient needs and may receive. Keep the distinctions needed to trace the rules even when several branches share a reply.
- `SIE.10` tests both specification semantics and implementation conformance. Data Engineering supplies methods for pipeline construction, operation, observability, reliability and recovery. Use the actual service arrangement to identify the responsible providers.

### SIE.7:End

## SIE.8 - Choose Virtual, Materialized, or Hybrid Semantic Realization

> **Type:** Method pattern
> **Status:** Stable
> **Normativity:** Normative method guidance within SIE; examples are constructed and non-normative.
>
> **Primary working result:** a `SemanticRealizationDecision@Use`: a supported choice, sufficient rejection, worthwhile probe, or missing-input result for a named semantic-integration use. A positive choice identifies the implementation results it still requires.

### SIE.8:1 - Problem Frame

**Use this when** accepted semantic mappings exist and the current question is whether to evaluate them at query time, persist integrated results, or combine both. Enter also when a graph database, warehouse, federation, cache, search index, API composition, or “virtual knowledge graph” has already been proposed and its semantic consequences need comparison.

For the named integration use, derive the criteria for choosing a realization from the use contract and mapping specification. The result may be a bounded choice, probe, rejection or missing-input return. The responsible providers retain physical implementation and operation.

The payoff is a realization selected because it preserves the required meanings and service conditions, not because one carrier is fashionable or already available. Do not use SIE.8 to build, deploy, or operate a data service, select a whole enterprise platform, authorize access, or prove that the interface works. Data Engineering, platform, security, provider, finance, and other direct owners supply those results.

### SIE.8:2 - Problem

Materialization can improve latency and independence from source availability but creates copied state, invalidation, custody, storage, and refresh obligations. Virtual access can preserve source currency and authority but inherits source latency, availability, access, and query-capability limits. A hybrid can isolate hot or stable subsets but adds coherence and branch complexity.

When the choice is made from technology labels, these consequences remain hidden until operation. A copied graph is described as semantic truth, a federation as automatically current, or a cache as harmless optimization. The same mapping semantics can yield different provenance, currentness, error, and recovery behavior in each realization.

### SIE.8:3 - Forces

| Force | Tension |
| --- | --- |
| Freshness | Virtual reads can observe current source state, while network and source delays can still make answers stale or inconsistent. |
| Latency | Materialization and caching can respond quickly, while refresh and invalidation may violate the use's time boundary. |
| Availability | Copies can survive source outages, while they can conceal that authority or access conditions changed. |
| Source authority | Querying the source keeps custody visible, while a receiver may need stable snapshots and reproducible answers. |
| Security and permission | Fewer copies reduce exposure, while live federation can broaden runtime credentials and cross-source disclosure. |
| Provenance and reproducibility | Materialized snapshots aid replay, while virtual results need captured queries, source versions, and occurrence metadata. |
| Operability and recovery | A simpler runtime can reduce failure modes, while hybrid arrangements add invalidation and coherence responsibilities. |
| Cost | Storage, compute, licenses, egress, support, and provider dependency trade differently across cases. |

### SIE.8:4 - Solution

*What must reach the receiver, in which state and by when? Which inputs can we obtain then? Which could we prepare earlier? What could change in between? When would we have to stop or switch, and how would we know?*

Use a decisive restriction when it settles whether a proposed arrangement can serve the contract. For an order asking for one workable design, establish that the chosen arrangement satisfies the relevant conditions for source access, rule execution, copied state, provenance, currentness, failure, protection, operation, recovery, exit and joint resource demand. For a claim of preference, compare the serious alternatives for the same use. Trace differences in the answers, delay, risk and burden to those affected. Use the agreed basis for weighing them or, if it is open, establish whose priorities would favour each option. Return a supported choice, sufficient rejection, worthwhile probe, or missing-input result for the named use.

#### SIE.8:4.1 - Pattern-Use Unfolding

1. **Fix the receiving result.** Reference the `SIE.1` answer, `SIE.7` rules, required source/identity/claim branches, and validation conditions that a successful candidate must preserve.
2. **Apply decisive exclusions.** A known source prohibition or other sufficient condition can defeat an arrangement. Record the condition and evidence needed for that conclusion and stop developing the excluded alternative. If no serious candidate remains, return the bounded rejection or identify the missing result.
3. **Develop the relevant realization.** For an order for one workable design, follow the virtual, materialized or hybrid branch below that supplies it, then check the complete design. For a comparative order, develop the alternatives needed to establish the claimed preference. To try a virtual option, take one question from the agreed use. Trace what the reply must establish back through the mapping to the inputs still needed at query time. Use the source’s permitted operations to decide what it can select or calculate there and what a mediator must obtain and combine. Trace access, credentials, execution and delivery times, availability, provenance capture and the response to failure.
4. **Describe a serious materialized alternative.** When copying remains a candidate, state copied or derived state, snapshot identity, refresh/invalidation, storage and custody, source deletion/correction behavior, provenance, recovery, and exit. If an input will arrive too late, work back to a permitted earlier snapshot and the dependencies it needs. What changes could invalidate it before use? Establish continued validity, provide a timely way to detect and handle those changes, or restrict what the recipient may conclude. To rely on a warning, [work back from when a safe alternative could still take effect](https://fpf.tools/C.27.RTA:4.4.1). Include the time to recognize the change and respond. Would a correction at the boundary still count? Who has to respond? For a guarantee, would the warning reach that person or service in time whenever a different action is required? For a [timeliness target over many requests](#sie141---pattern-use-unfolding), count the effects of late warnings under the agreed rule. If a change can escape detection, group the histories that look alike to that participant at the decision. For a guarantee, find one permitted response that works throughout each group, including histories with different undetected changes ([§5](#sie85---archetypal-grounding---provider-availability-without-replication)). Include results already delivered or queued when the source changes. [Which evidence would still reach the desk?](#sie1354---which-receipt-can-we-cite)
5. **Describe a hybrid where warranted.** Try separating what must be read live from what can be prepared lawfully in advance and kept valid until use. Follow each mixed result back to its versions and effective dates. For example, a current quantity can still concern the wrong product if a stored correspondence expired. State coherence, invalidation, and fallback behavior. Confirm permission for each subset selected for copying.
6. **Check the chosen arrangement and explain any preference.** Use the conditions that can change the receiving result: freshness, latency, availability, access, protection, source authority, reproducibility, provenance, operability, recovery, cost, and semantic loss. Include concurrent source calls, shared credentials, trace, retries, support, and other demands within each applicable resource envelope. Every pair of contributions may fit a shared limit even when the demands of all the contributions together exceed it. [Which requests count against the limit before the order is known?](#sie1345---compare-the-complete-arrangement-and-its-permitted-branches)
7. **Examine relevant failure and change cases.** Use the source outages, corrections, access changes, mapping changes, stale or partial refresh, provenance loss, and recovery cases needed for the proposed conclusion. Existing evidence can suffice to exclude a proposal. For a positive choice, try the receiving task through those changes and failures. Check how the arrangement would meet any agreed terms in the cases they cover, including any duty to stop or report an incomplete result.
8. **Choose or identify worthwhile further work.** Select a supported arrangement, reject it, or return the missing result. Account for any check due in its own right. Commission an optional probe only when what it could establish for the choice or its justification warrants the full burden, including displaced work. Keep an unresolved comparison explicit when further inquiry is unavailable or not worthwhile. State the reasons for the disposition that its receiver needs.
9. **Name implementation returns for a selected choice.** Identify the Data Engineering, platform, provider, security, legal, finance, or operating results required to realize that choice.
10. **Return the conditions needed by this result.** For a selected realization or supplied receiving result, give `SIE.9` its service, error, currentness, and fallback meanings. Retain observations that can reopen the conclusion where they change continued reliance.

#### SIE.8:4.2 - Record the Result

A sufficient rejection of one proposed arrangement is complete with the receiving use, named proposal, decisive grounds and evidence, scope, and material limits. It does not require a comparison with unrequested alternatives or an implementation and interface design.

| Decision content | When it is needed | Content supplied |
| --- | --- | --- |
| Receiving use and disposition | Every result | The question and proposed arrangement or comparison scope, supported choice/rejection/probe/missing-input result, grounds, and material limits. |
| Decisive exclusion | A proposed arrangement is rejected on sufficient grounds | The condition that defeats it, the evidence and applicability needed for that condition, and the scope of the rejection. |
| Candidate arrangements and comparison | The engineer must justify a workable realization or a preference | The relevant conditions for the chosen realization, including required semantic branches, access, state, provenance, timing, protection, operation, failure, recovery, exit and joint demand. A claim of preference also needs a deciding difference from the alternatives. |
| Failure/change evidence | The supplied conclusion depends on it | Evidence for its load-bearing conditions. One qualified prohibition can suffice for rejection; positive selection needs the relevant failure and change cases for the claimed arrangement. |
| Further inquiry | A probe is proposed | What can be established in time, which checks are required and, for a further proposal, how its contribution to the choice or its grounds warrants the effort, delay and displaced work. |
| Implementation returns | A realization has been selected | Required results from the responsible providers, what is supplied or still missing, and the acceptance evidence needed to realize that choice. |
| Interface semantics | A selected realization or receiving result needs them | Currentness, source/error, incomplete-result and fallback meanings supplied to SIE.9. |
| Continued reliance | A condition can materially change the result's use | The observation, source change, or receiving change that reopens the affected decision. |

A positive choice cannot use the rejection boundary to omit a condition on which that choice relies. The selected arrangement and its implementation returns remain qualified by all the semantic, service, access and resource conditions they depend on.

#### SIE.8:4.3 - What Changes in Practice

The team can compare different ways to deliver the same semantic result. It can tell which evidence supports a design choice and what remains to be implemented and operated before relying on the service.

### SIE.8:5 - Archetypal Grounding - Provider Availability without Replication

Two providers expose current availability through governed APIs. Provider A means “on hand”; Provider B means “available to promise”. `SIE.4` preserves the semantic difference and `SIE.6` permits a qualified side-by-side answer but forbids arithmetic fusion. Neither provider permits replication of its availability state.

If the question is only whether a proposed copied availability store may serve that contract, the completed answer is: “Reject the proposed copied availability store for this purchasing use: the qualified provider conditions prohibit copying the required availability state.” The contract, proposal, and provider conditions identify its scope and grounds. This concludes that question without a latency study, credential design, recovery plan, or alternative selection.

When the receiving question also asks which remaining arrangement to use, continue with the following comparison:

| Candidate | Constructed comparison |
| --- | --- |
| materialized common graph | excluded by the providers' prohibition on copying availability state; that condition is sufficient without developing its implementation, recovery, and exit |
| query-time virtual mapping | obtains metadata and values at query time and preserves source custody and timestamps. This route depends on timely access to both, the credentials and query limits, and the agreed timeout or incomplete-result branches |
| hybrid metadata plus virtual values | retain an authorized current copy of stable product-family correspondences, mapping rules and source metadata. Retrieve availability values live and invalidate the copy when an applicable definition or product relation changes |

Suppose the only live source for the required correspondences is unavailable throughout this buyer’s decision window. A permitted local copy is already in place. Its maintainer confirms that it covers the requested products and remains valid through that window. Maintaining it fits the allowance. Suppose the hybrid can consult the copy and retrieve the live values with their trace together in time. Choose it for this order if the complete arrangement also meets the remaining terms (§4.1, steps 6–7). The fully live route lacks the correspondences at the deadline. If both routes meet the contract under other conditions, an engineer commissioned to provide one workable design may choose either.

Now let one correspondence be revocable while the live source is unavailable. A warning can arrive after the buyer acts. If the same stored mapping would yield an incorrect claim after revocation, the two situations can call for different answers before any warning arrives. To retain the earlier guarantee, secure validity through use or a way to detect the change and correct the answer in time. Otherwise, check whether the buyer accepts a branch that withholds the dependent claim either way ([§4.1, step 4](#sie841---pattern-use-unfolding)).

For the hybrid, obtain credential handling, concurrent calls, timeout behaviour, observability and recovery from the implementation providers. Supply SIE.9 with the separately attributed quantities, timestamps, provider errors and permitted incomplete responses. An operating-service claim needs evidence from the implementation.

### SIE.8:6 - Bias-Annotation

| Lens | Likely drift | Repair |
| --- | --- | --- |
| Governance | Materialization silently transfers custody, authority, or permission. | Record source rights, retention, correction, and use authority for every copied state. |
| Architecture | The incumbent platform determines the answer, or every conceivable alternative requires full design. | Use a decisive exclusion when it settles the question. For a feasible design, qualify its complete arrangement. For a preference, also compare the serious alternatives on the receiving basis. |
| Ontology/Epistemology | A graph or warehouse is treated as the semantic arrangement itself. | Keep mapping premises, claims, provenance, and validation independent of carrier. |
| Pragmatics | Every unresolved comparison commissions a probe. | Keep required checks. For an optional probe, vary a condition of use, such as concurrent demand or source availability (§4.1, steps 6–8). What could you observe in time that would affect the choice or its grounds? Weigh that gain against the full burden, including displaced work. |
| Didactics | “Virtual is fresh; materialized is fast” becomes a universal rule. | Show source latency, snapshot reproducibility, invalidation, and failure conditions that reverse the slogan. |

### SIE.8:7 - Conformance Checklist

Apply the checks below to the conclusion you are returning.

**For every result**

- [ ] The receiving question, named proposal or comparison scope, disposition, grounds, and material limits are recoverable.
- [ ] The evidence supports that disposition at its stated scope; it creates no broader feasibility, running-service, or achieved-performance claim.

**For a sufficient rejection**

- [ ] The decisive condition and its qualified evidence defeat the named proposal for this use.

That rejection completes the Method when it answers the requested question. The following comparison and implementation checks do not become prerequisites for it.

**For a live comparison or positive selection**

- [ ] A successful candidate preserves the receiving result, mapping rules, and required semantic branches.
- [ ] The chosen arrangement covers its required access, state, execution, provenance, failure, operation, recovery, exit and joint resource demand. A claimed preference has grounds that distinguish the alternatives.
- [ ] Freshness and latency are defined for the receiving use.
- [ ] Source authority, custody, permissions, correction/deletion, and retention consequences are explicit.
- [ ] Security/privacy and runtime credential differences are compared where they can change the result.
- [ ] Reproducibility and provenance behavior are specified for the candidate's virtual occurrences and copied state.
- [ ] Relevant outage, access, mapping, correction, refresh, provenance-loss, and recovery cases support the proposed conclusion.
- [ ] For a selected realization, the required implementation and operating results remain with their direct owners, and SIE.9 receives the required currentness, error, incomplete-result, and fallback meanings.

**For a proposed optional inquiry**

- [ ] Its attainable contribution to the choice or its grounds justifies the full burden, including displaced work.

### SIE.8:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | Repair |
| --- | --- |
| Assuming a graph is required | Establish the answers and any required form. Compare realizations that can supply both. |
| Virtual means no state | Record the state the virtual arrangement needs. Depending on the use, this can include mappings, caches, credentials, query occurrences, source snapshots and provenance. |
| Materialized means reliable | Test refresh, invalidation, correction/deletion, recovery, and source-authority changes. |
| Hybrid means best of both | Expose coherence, invalidation, fallback, and doubled operating responsibilities. |
| Product feature checklist | Compare serious arrangements on use-sensitive criteria, joint resource demand, and relevant failure cases. |
| Decision equals implementation | Name the build, provider, security, and operating results still missing. |

### SIE.8:9 - Consequences

The bounded realization decision exposes source, semantic, and operating trade-offs and the conditions for reconsidering it. Interface designers learn when a result may be treated as current and how to handle failure. Implementers can check that the chosen arrangement still returns each claim with its agreed meaning, source, applicable time and any limit on its use.

Establishing that one design works can require coordination with operational owners. Justifying a preference also costs the work of comparing serious alternatives. A decisive restriction can settle a rejection on its own (§4.2). A selected candidate may still stop because access, security, service, provider, or cost evidence is missing.

### SIE.8:10 - Rationale

Choosing virtual or materialized access changes when and where mappings execute, which state is copied, how provenance and currentness are established, and which failures reach the receiver. Those changes can alter semantic adequacy, so SIE owns the bounded comparison while direct practices own implementation and operation.

### SIE.8:11 - SoTA-Echoing

The best-known line combines declarative mappings, virtual knowledge-graph systems, data federation, materialized integration, and operational data-product practice. The serious default alternatives are “materialize one canonical graph” and “federate everything live”. Each can be correct under conditions; each is defective as a universal answer because it hides a different set of currentness, access, provenance, and recovery obligations. SIE.8 uses these contributions to compare whole arrangements that supply the same semantic result.

| Source line | Adopt, adapt, or reject | Role and limit |
| --- | --- | --- |
| [Ontop virtual-KG line](https://ontop-vkg.org/research/publications.html) | adapt | Demonstrates query-time virtual realization over mappings; it does not make virtual RDF mandatory or supply source access and receiving acceptance. |
| [R2RML](https://www.w3.org/TR/r2rml/) | adapt | Supplies one declarative mapping form usable in virtual or materialized arrangements; relational/RDF technology is optional. |
| [Data on the Web Best Practices](https://www.w3.org/TR/dwbp/) | adapt | Contributes access, version, provenance, reuse, and persistence questions; Web publication is not required. |
| universal canonical graph | reject as default | Materialization is one candidate and cannot transfer source authority or erase incompatibility. |
| universal live federation | reject as default | Query-time access does not guarantee freshness, availability, permitted disclosure, or reproducibility. |

**Can the copy outlast a change?** In HTTP a change can invalidate cached responses along the path taken by the request ([RFC 9111 §4.4](https://www.rfc-editor.org/rfc/rfc9111.html#section-4.4)). Other caches may miss it. Apply that question to the copies in §5. Compare the cost of checking with the source before use against the cost of securing validity through the decision. When neither is available, compare the permitted responses for every history still possible on the buyer’s information. A response common to all can still serve the buyer if it meets the contract (§4.1, step 4). HTTP cache rules alone cannot settle the validity of a correspondence.

Reopen when source access or replication rights change, measured latency/availability defeats the use, refresh/invalidation fails, mapping or source semantics change, security/provenance conditions change, or a new candidate materially improves the comparison.

### SIE.8:12 - Relations

- `SIE.1` specifies what the reply must establish, what evidence each recipient needs or is owed, which alternatives are permitted and what service and protection conditions apply.
- `SIE.7` supplies executable semantic behavior and loss/error branches every candidate must preserve.
- `SIE.2`, `SIE.5`, and `SIE.6` supply source authority, identity, claim, provenance, and currentness conditions.
- `SIE.9` consumes the selected realization's currentness, latency, availability, provenance, error, access, and fallback semantics.
- `SIE.10` tests the realized candidate and receiving workflow; it can narrow or fail the decision's assumed conditions.
- Data Engineering, platform, provider, security, legal, finance, and Operations owners supply implementation and operating results.

### SIE.8:End

## SIE.9 - Connect a Receiving Use through a Semantic Interface

> **Type:** Method pattern
> **Status:** Stable
> **Normativity:** Normative method guidance within SIE; examples are constructed and non-normative.
>
> **Primary working result:** a `ReceivingSemanticInterface@Use` defining a query, view, API, message, schema, report, or other boundary that carries the required meanings and branches to the receiver with interpretation, source and provenance, currentness, accepted loss, access assumptions, errors, unresolved returns, and a path back to the owning source or decision. For a request to minimize the exchange, include the alternatives and the grounds for the minimum.

### SIE.9:1 - Problem Frame

**Use this when** you have semantic mappings or an integrated state, but a person or service still needs a way to obtain, interpret, challenge or return a result for a particular use. A working endpoint can hide source meanings, currentness, unmatched rows, conflicts or the difference between “no value” and “source unavailable”. If the recipient may not learn whether a source record exists, can they still act on the reply and ask for a review by identifying the reply itself (§4.1, steps 4–8)?

What must the recipient establish or do? Which cases must they be able to tell apart? What may each participant learn from the whole exchange, including a request for review (§4.1, steps 4–8)? Choose an interaction and response that carry the meaning of the integrated data into that work, including every branch the recipient needs. If the receiver asks for the smallest exchange, agree what to minimize and which alternatives to compare (step 4). Supply an interface contract and a candidate interface. Establish the receiver’s authorization and the service’s operating adequacy separately when the use requires them.

The recipient should be able to interpret the result, recognize a failure and obtain the grounds their work requires. Leave the application’s wider user experience, the decision itself, operation of the service and acceptance of engineering or quality results to those responsible for them. If a required branch, interpretation, provenance or freshness condition, route back to the source or test of the receiving use cannot be expressed or traced, stop and identify which use this prevents. Report the gap to an authorized party without revealing protected information (steps 5–8). Do not recommend that interface for the affected use.

### SIE.9:2 - Problem

Integrated data can remain unusable because the receiver cannot ask the relevant question or distinguish the answer's conditions. An API may omit source edition and effectivity; a report may list a fused value without conflict; a schema may use one null for unknown, not applicable, stale, and timeout; a user may have no path to challenge an identity or mapping premise.

When designers treat the interface as a means of transport alone, the rules for interpreting an answer can stay buried in internal documentation. Recipients may rely on the answer beyond its scope or reconstruct the meanings for themselves. When recipients reconstruct meanings independently, they can combine the same data under different rules without realizing it.

### SIE.9:3 - Forces

| Force | Tension |
| --- | --- |
| Minimality | A smaller reply can be easier to use and maintain. Omitting a source, a known loss or a failure that matters to the recipient can defeat a decision or a later review. |
| Receiving the result | The receiver needs to interpret the result and be able to return a disputed premise for review. A programmatic interface needs a stable schema, stable branch codes and a return path the caller can follow. A human-readable interface needs to explain the branch and show where to raise the question. |
| Abstraction | Receiver-friendly names reduce burden, while source identifiers and meanings must remain recoverable. |
| Performance | Rich provenance and alternative claims cost bandwidth and attention, while omitted trace defeats challenge and validation. |
| Security | The receiver needs enough source information to rely, while disclosure can violate provider, privacy, or protection conditions. |
| Evolution | Stable interface promises aid use, while source or mapping changes must not be hidden behind unchanged field names. |

### SIE.9:4 - Solution

*Take the finding, action or review each recipient needs. Work back to what the exchange must add to the information, permissions and means they already have. Test a shorter reply against the same uses and disclosure limits (§4.1, steps 4–8).*

Design the interface from the questions or actions the reply or notice must support and the meanings each branch must convey. For each recipient preserve the interpretation, source and version, currentness, accepted loss, identity and claim status, provenance, access assumptions, errors, unresolved returns and paths back to the source that the use requires. Check separately what the exchange may reveal. Bind every field and branch to the use contract, mapping rules, and selected realization.

#### SIE.9:4.1 - Pattern-Use Unfolding

1. **Name the receiver interaction.** Identify what the recipient needs to establish or do. Describe what starts the exchange, such as a query from a caller or a change at the source. Who or what can initiate the query or detect and report the change in time? Specify the timing and inputs for the query, message or report and how the recipient gets the result. For several recipients, specify what each may receive and act on, and when. Check that everyone entitled to the shared delivery can receive and use it as intended. A joint decision may also need them to exchange results or authorize a common action.
2. **Select the interface form.** Trace how a recipient could notice the need, obtain the reply and use it in time. If a form is prescribed, check it for that use. Otherwise try an authorized message at the source event if the recipient cannot know when to ask. For repeated calculations, a query or API whose schema the receiving program can interpret may suffice. If the form falls short or the choice calls for comparison, consider alternatives for the same work, such as an accessible view, report, file or a form both people and machines can use. Do not inherit the internal realization shape automatically.
3. **Define semantic inputs.** Specify which identifiers the interface accepts from a request or event report, how it validates their form and how it resolves them. Supply any required issuer, assignment context, configuration or effectivity, time window, units, locale or code context, and permissions.
4. **Define result claims and interpretation.** To propose the first fields, try giving the answer in the recipient’s words. Trace each claim and qualification back to the record, rule or evidence needed to use it. Carry what the recipient cannot already obtain in time, including any document they must present (§5.1). For each output, state meaning, grain, scope, interval/effectivity, units/codes, source identifier behavior, accepted loss, and permitted use. Consider the proposed response together with the rules, records and other context each recipient is entitled and able to use by the time the answer or action is due. Hold that whole body of information fixed and vary the admissible source state (SIE.3:4.1). Establish that the premises used for a positive or negative conclusion admit a possible situation. The information may determine the requested answer, justify a particular choice under the agreed criterion, or support a guaranteed action throughout the remaining possibilities. Preserve any grounds the recipient is asked to give.

   Where a necessary distinction remains unavailable, establish how it could reach the recipient in time. A qualified result computed at the source or an authorized lookup may suffice. Distinguish conflicting claims from missing or inaccessible evidence. Return the branch the contract provides, together with any answer that has sufficient independent grounds. A single response can serve different questions if it supplies what each needs and the whole exchange is permitted (step 5). If suppliers can vary their reports, [choose which combinations to allow](https://fpf.tools/A.6.RO:4.5). If the proposed reply meets these needs, continue with step 5 unless you still need to choose fields, justify a minimum or test a target fraction of successes.

   **What can we omit?** Withhold one field and repeat the comparison for every recipient. What would they still know? What could they still do with the reply? A field can let them present evidence of something they already know. Keep the deletion if the shorter reply still supports each agreed use and meets the terms for the whole exchange, including any prescribed fields. Try again on what remains until no single deletion works. If every subset is admissible and adding fields never defeats a satisfactory response, no proper subset of what remains suffices. If a proper subset worked, adding fields from the remaining response back to that subset until just one field was missing would give a working single deletion. If these conditions fail, test joint removals too. To claim a minimum, specify the cost, show that the proposed reply works and exclude every cheaper admissible alternative. Compare other subsets of the original fields and other ways of encoding the response where those are open to choice ([§5](#sie95---archetypal-grounding---ap242qif-review-interface)).

   **How can we find the fields to keep?** Suppose we can send a fixed subset of a finite set of fields. For a small catalogue compare the permitted subsets directly. For each proposed format, group the possible situations by everything the recipient can tell in time, including the reply received. In each situation establish which actions are available, permitted and successful with **that reply**. For a guarantee, find an action common to the whole group. Repeat for each group and each recipient. This test assumes one independent decision per recipient. Include the time to obtain and use the reply and any conditions on the reply as a whole.

   **Can one failed choice rule out others?** Suppose the possible situations are finite and stay the same across formats. In each situation establish what each field would show each recipient and what else they could tell in time. Assume that keeping or dropping a field leaves the other observations unchanged. The recipient can tell situations apart exactly when the other evidence or at least one retained field differs in a way they can observe.

   For an exact answer, keep the question and the right answer in each situation fixed as the fields change. Take each pair of situations that the other evidence leaves indistinguishable and that require different answers. Mark the fields that would distinguish that pair. We must keep at least one of those fields. Meeting this condition for every such pair suffices to determine the answer, since any two situations still indistinguishable now agree. Check separately what the recipient must be able to show or do.

   **Which fields does a guarantee require when several actions would do?** First check that in each situation [the same actions remain available, permitted and successful](https://fpf.tools/A.6.RO:4.3) whichever subset we send. The actions can differ between situations. In a group with no common action, remove a situation whenever the rest still share none. If just one remains, no subset can help in that situation. Otherwise mark the fields in which the recipient could see a difference among the remaining situations. Without at least one of those fields the recipient must still make one choice for them all, and every choice still fails somewhere. Even when every pair shares an action, a larger group may need splitting [for a choice of record](#sie1354---which-receipt-can-we-cite).

   **What if changing the reply changes the actions?** A [certificate](#sie951---when-does-the-desk-need-the-certificate) can open another service. A delay can close one. Compare the subsets directly with their own actions and costs. Carry a conclusion that a group must be split over to another subset only if the group would still lack a common action and could become distinguishable only through the marked fields. When changing a choice, [restore alternatives](https://fpf.tools/SYSE.53:4.5) excluded on its account.

   **How far can the marks take us?** For each group you have proved must be split, keep at least one of its marked fields. When cost depends only on the fields, try a least-cost permitted subset meeting these restrictions. Test the proposed reply. For a new conflict under the fixed assumptions above, mark the fields that could separate the cases and add the corresponding restriction. It excludes the subset just tried and preserves every adequate one. If no field could split a group that must be split, no subset works. If a failure rules out only the tested subset, remove just that one. If the evidence leaves a cheaper subset open, the minimum remains open. With finitely many candidates and a decisive test for each, this ends with a working subset or none left. The first success has minimum cost because every cheaper alternative has been ruled out.

   **What if the target is a fraction of successes?** Check the obligations that still apply to individual requests. A field needed to guarantee timely service can be optional for a [target fraction](#sie151---which-service-should-get-the-query).

   For a small finite workload and a fixed set of candidate fields, try each permitted subset with the actions it makes possible. Suppose the recipient must give the same instruction on the same information. There are finitely many options. Each request counts once. We know the outcome of each choice for each request, including any delay caused by supplying these fields. The choices for different groups are independent, and the objective concerns one total for the workload. Group the requests by everything the recipient can distinguish at the time. In each group keep only actions available and permitted for every member. For each request, identify what the applicable rules and commitments prescribe even if the request does not count as a success. Exclude any action that would breach those terms on even one request in the group. If none remains, this subset fails. Otherwise choose one remaining action with the most successes in that group. Add those counts and compare with the target. This total is attainable because the choices are independent. No rule using these fields can do better because it must make the same choice throughout each group.

   When the cost depends only on the fields chosen, compare the costs of the subsets that work. Rule out every cheaper permitted subset before claiming a minimum for these fields. If the cost also depends on the actions, compare the costs of complete plans meeting the target. The plan with the most successes may cost more than necessary. If choices share a resource limit, serving one request can change the outcome of another. For interacting decisions or a change in what the sender can learn or disclose, [compare the complete plans](#sie13421---who-can-act-if-the-answer-is-clear-but-the-match-is-uncertain).
5. **Expose qualified branches.** Represent matched/qualified, unmatched, incompatible, unresolved identity, source-qualified conflict, non-comparability, stale, inaccessible, timeout/source error, and partial result where applicable. For each participant, trace each reason for withholding to the answer, remedy or evidence they need. Try more than one reason at once. If one status could hide a repair still due or a check never run, keep that distinction where permitted. Use independent indications where one code would hide a required distinction. If specified cases must look alike, try one reply for them. If certain answers must [remain possible](https://fpf.tools/D.7:4.3), keep the situations consistent with what the observer could learn. For each answer the protection rule says must remain possible, can you find a situation consistent with the observer’s information that supports it? In both tests include the [whole exchange](https://fpf.tools/D.7:4.5), the time of the reply, the way to challenge it and what observers could learn by comparing accounts. Repeat step 4 with what each recipient can still use. If the receiver must make the very distinction they may not learn, report which use the interface cannot support on those terms.
6. **Expose provenance and currentness.** Who needs the source and edition, observation or retrieval time, rule versions, derivation and freshness status? Provide the evidence required for each use. Where a reference suffices, give a stable reference. From the recipient’s starting information trace how it resolves to the required evidence under their access rights and within the time available.
7. **State access, protection, and authority assumptions.** Explain what the interface verifies, what the caller or event source supplies, who may send and receive it, what may be disclosed, and which actions remain unauthorized by the semantic result.
8. **Provide challenge and return paths.** Give the receiver a way to identify the disputed response and reach someone authorized and able to trace it, including when the receiver cannot tell which source, rule or operation failed. A reference to the reply can let a review service recover the grounds without telling the receiver whether a source record exists. If another participant must decide the challenge, what could the service pass on in time? Starting with the reply reference, trace the records the reviewer could use at any permitted challenge time. Would they still identify the evidence for that particular reply and leave time for a finding? Where necessary, compare tracing disputed replies on demand with preserving the evidence when each reply is issued. Check what each route would disclose (step 5) and whether the receiver could still use a correction in time. If both routes work, compare the effort of obtaining, protecting and reviewing the evidence for the same workload.
9. **Bind service behavior without claiming it.** State latency, availability, pagination/volume, ordering, idempotence or snapshot expectations only where semantic use depends on them; obtain implementation/operation evidence separately.
10. **Define conformance and reopen.** Give representative requests or triggering events and the replies or notices due for each. Include what happens after an error, which versions must still work together, how users learn of changes or withdrawal and what would prompt reconsideration of the interface.

#### SIE.9:4.2 - Record the Result

| Interface position | Required content |
| --- | --- |
| receiver interaction | recipient and receiving Work, who requests what or which source reports which event, timing, answer or notice due and any next action |
| interface form | query/view/API/message/schema/report/file and why it fits the Work |
| request or event input semantics | parameters, acceptable identifier forms and resolution context, configuration/effectivity, windows, units/codes, permissions |
| reply or notice semantics | claims, grain, scope, interval, units/codes, source IDs, accepted loss, permitted use |
| branch model | qualified, unmatched, incompatible, unresolved identity, conflict, non-comparable, stale, inaccessible, source error, partial |
| provenance/currentness | source/edition, times, rule versions, derivation/trace, freshness status |
| protection/authority | verified and assumed conditions, disclosure limits, action not authorized |
| challenge/return | stable path to source, semantic premise, mapping, implementation, or direct decision owner |
| service/conformance | service conditions needed to establish a finding, provide evidence or act, representative requests or events and the responses due, errors, compatibility/deprecation, reopen |

#### SIE.9:4.3 - What Changes in Practice

The designer can work out what to send from what each recipient must be able to establish, demonstrate or do in time and what the exchange may reveal. A field can make an action possible even when it tells the recipient nothing new. The receiver can challenge a reply before diagnosing the fault. Where the receiver needs to distinguish a missing observation from a withheld result, the designer can show how to tell them apart or why the proposed terms prevent it.

### SIE.9:5 - Archetypal Grounding - AP242/QIF Review Interface

The quality engineer uses a view or API with request parameters `productDefinitionRevision`, `configuration`, `featureIdentifier`, and `effectivity`. Suppose the engineer may see all the findings below. The candidate response preserves these positions:

| Response position | Constructed behavior |
| --- | --- |
| `feature` | AP242 source identifier, issuer/profile, configuration/effectivity, source edition, and receiver-friendly label |
| `inspectionCharacteristic` | QIF source identifier, plan and characteristic meanings, source edition, and correspondence disposition and reference if available |
| `inspectionResult` | source-qualified QIF claim, observation time/status, unit and original value, provenance, and any conversion rule |
| `identityDisposition` | referenced `SIE.5` result and its grain/interval, not a copied boolean |
| `claimStatus` | qualified, conflict, non-comparable, or unresolved with the `SIE.6` composition reference |
| `freshness` | released AP242 configuration/effectivity used, QIF observation window, retrieval time, and stale status |
| `rowDisposition` | matched only when qualified. Otherwise report applicable findings together — unmatched-feature, unmatched-characteristic, unresolved-assignment, no-assignment, incompatible, unresolved-identity, unknown-unit, unresolved-extension, missing-provenance, stale, source-error or prohibited. Mark dependent checks still open. |
| `returnPath` | response reference and review contact, with the source, rules and responsible owner where known and disclosable |

A known match returns a qualified row. A feature absent at effectivity `E` returns unmatched rather than the nearest label. An unresolved identity returns that branch without claiming no inspection exists. Two identified objects can still have an unresolved assignment when only an excerpt of the plan is available. Return no-assignment when the complete applicable plan rules out the assignment. A source timeout returns partial/incomplete only if the contract permits it. The responsible participants decide whether to accept the result or release the configuration.

Could we reduce the status fields? Suppose a repair desk needs to know independently whether the unit is unknown and whether provenance is missing. All four combinations are possible when both checks run. The rest of the response and everything else the desk can learn by the decision leave all four combinations open. A single priority code that reports only the first problem found would leave the desk unable to tell whether it must repair one problem or both. Two separate indications work. So does one code with four possible values if every combination may be reported and both parties know the interpretation.

Start with a response containing the four-way code and both indications, all consistent and permitted. Leave the rest unchanged. Dropping the code first leaves two fields, neither of which can then be dropped. Dropping both indications instead leaves one. Which design wins on transmission cost still depends on its encoding. If the second check never ran, the four values for completed checks no longer suffice to show what remains open ([§4.1, steps 4–5](#sie941---pattern-use-unfolding)).

#### SIE.9:5.1 - When does the desk need the certificate?

A repair desk must get a part repaired by the deadline. It can send one request to one of three services. Either the north or the south plant made the part. Each plant’s local service can repair only its own parts. A central service can handle either, provided the desk attaches a signed certificate of coverage for the lot. The desk knows that the lot is covered. The reply is its only way to obtain the certificate in time.

The basic reply leaves the plant unknown. The engineer must choose one of four permitted formats for all requests. Compare only the extra cost of the reply. Sending no extra fields costs nothing. Adding the plant code costs two units, adding the same certificate for either plant costs one and adding both costs three. Assume the plant code is the only way for the desk to identify the plant before choosing. Each service can finish in time when its conditions are met.

With neither addition the desk could choose the wrong local service and cannot use the central one. The code lets it choose the right local service. The certificate lets it choose the central service without knowing the plant. With both it can do either. The minimum extra cost is one. With a budget of one, [requiring the reply to distinguish the plants](#sie941---pattern-use-unfolding) would rule out the only workable addition.

What makes the certificate worth sending? If the central service can check coverage itself in time and accepts the request without the attachment, the minimum falls to zero. If instead the central service is unavailable, only the plant code can guarantee the right local choice. The minimum rises to two. For a separate question asking which plant made the part, the code is needed in all three arrangements.

### SIE.9:6 - Bias-Annotation

| Lens | Likely drift | Repair |
| --- | --- | --- |
| Governance | Interface access is mistaken for permission to act or disclose. | State verified/assumed permissions, disclosure limits, and the direct action authority. |
| Architecture | Internal graph or warehouse schema becomes the public contract. | Design for the findings or actions the reply must support and preserve realization independence where useful. |
| Ontology/Epistemology | Field name, status code, and claim meaning collapse. | Define every output and branch with scope, source, time, and permitted use. |
| Pragmatics | Full provenance can overwhelm routine use. | Give each recipient the permitted summary they need and a stable way to challenge the reply. Keep the detailed grounds available to those authorized to check them. |
| Didactics | Error branches look like exceptional implementation failures. | Keep the request fixed. Show how incomplete evidence, confirmed absence, conflict, incompatible units and an operational failure can call for different replies or remedies. A plan excerpt omitting the assignment can fit both a plan that contains it elsewhere and one that lacks it. Return unresolved unless the available evidence settles the link. A complete governing plan can rule it out (§5). To assess an actual unaided response, use work done before the complete plan or the answer was supplied. |

### SIE.9:7 - Conformance Checklist

- [ ] For each request or triggering event, the specification identifies who uses the result in the receiving Work, what each recipient may learn and what each needs to establish or do.
- [ ] The form is chosen for receiving use rather than copied from internal realization.
- [ ] For each request or event report the interface specifies acceptable inputs, how to resolve them, required configuration or effectivity, windows, units or codes, and permissions.
- [ ] For replies and notices, the claims state meaning, grain, scope, interval, source identifiers, loss, and permitted use.
- [ ] Qualified, unmatched, incompatible, unresolved identity, conflict, non-comparability, stale, inaccessible, source-error, and partial branches can be distinguished where required. For each recipient, check whether two branches they must tell apart could yield the same information by the deadline (§4.1, steps 4–5).
- [ ] Source/edition, observation/retrieval time, rule versions, derivation/trace, and freshness are recoverable where required. Follow the references with each verifier’s access (§4.1, step 6). Check the whole exchange against disclosure terms, including what observers can infer together (step 5).
- [ ] Protection, disclosure, and authority assumptions are explicit; the interface grants no unstated authorization.
- [ ] Trace a challenge from the information in the recipient’s hands to an authorized reviewer without assuming the recipient can locate the fault (§4.1, step 8).
- [ ] The specification covers latency, availability, snapshots and volume wherever a finding, presentation of evidence or action depends on them. Claims about actual performance stay within the evidence.
- [ ] Representative requests or triggering events, replies or notices, errors, behavior across versions and when an interface is retired, and grounds for reconsidering the design are specified.
- [ ] A claim that no field can be dropped is supported on the remaining reply. A claimed minimum covers the alternatives and cost the receiver asked about. Each exclusion holds for the actions, evidence and time available with the reply it excludes.

### SIE.9:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | Repair |
| --- | --- |
| Expose the integrated table | Start from what the recipient needs to establish or do. Design the claims and branches that serve that use. |
| One null or HTTP error hides a required distinction | Check who needs to tell absence and unresolved claims apart from access restrictions, timeouts and implementation failures. Give each recipient the distinctions they need if disclosure permits. If a distinction is still missing, report which use is affected to those who can resolve the issue, observing the same disclosure limits. |
| Provenance available only in logs the responsible participant cannot use | Supply the required source and freshness evidence to those entitled to use it. Give the recipient a way to refer the reply for review without revealing a protected source. |
| Hide source IDs behind one key | Retain the source entries, the contexts or assignments used to interpret them and the disposition supporting any identity on which the interface relies. |
| Endpoint is available, therefore usable | Validate meanings, branches, currentness, service conditions, and representative Work through `SIE.10`. |
| Semantic result authorizes action | Name the application, engineering, quality, safety, legal, or other decision owner. |

### SIE.9:9 - Consequences

The semantic arrangement becomes directly usable and challengeable. A receiver can rely on a negative finding only if it can be distinguished from a failure to obtain the answer. Implementations can evolve behind a stable bounded contract while preserving source and rule trace.

The cost is a richer branch model and deliberate presentation of uncertainty and provenance. Some internal schemas or protocols must be wrapped rather than exposed directly.

### SIE.9:10 - Rationale

An integration result has practical value only when it crosses into receiving Work without losing the conditions that make it meaningful. The interface carries interpretation, qualification and return paths. The receiving participant uses the result within its authority and refers other decisions to their designated owners.

### SIE.9:11 - SoTA-Echoing

An agreed API can make a response easy to obtain and parse. For each permitted reply, derive what each recipient can establish and do with it in time, including which reasons for withholding they need to distinguish. In §4.1 use the exchange and provenance practices below to make those distinctions available. A smaller reply can cost less to send and more to interpret or verify.

| Source line | Adopt, adapt, or reject | Role and limit |
| --- | --- | --- |
| [Data on the Web Best Practices](https://www.w3.org/TR/dwbp/) | adapt | Use its questions about metadata, provenance, versions, access and reuse even for a private exchange. Best Practice 22 recommends explaining gaps and conditions of access. [RFC 9110 §§15.5.4–5](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.5.4) allows a server to use 404 to avoid revealing that a resource exists. In §4.1 check both what the recipient may learn and which replies the agreed protocol allows. |
| [GS1 EPCIS 2.0.1](https://ref.gs1.org/standards/epcis/2.0.1/) | adapt | Use the event identifiers and query semantics for exchange between enterprises. In the REST binding (§12.4), the server must return 403 when an authenticated client lacks permission for the operation. If the required reply would disclose too much, reconsider the exchange. Decide identity and the receiving action on their own grounds. |
| [ISO 10303-242:2025](https://www.iso.org/standard/84300.html?browse=tc) and [ISO 23952:2020](https://www.iso.org/standard/77461.html) | adapt | Supply unlike versioned engineering source/interface cases; their model scopes and direct authorities remain intact. |
| [Birnick et al., *Hitting Set Enumeration with Partial Information for Unique Column Combination Discovery* (2020)](https://hpi.de/fileadmin/user_upload/fachgebiete/naumann/publications/PDFs/2020_birnick_hitting.pdf) | adapt | Find columns whose values differ between two rows. Try a selection that separates the pairs found so far, then look for a missed pair. For an exact answer in §4.1, we need only separate pairs that require different answers and still look alike on the other evidence. When the suitable actions in each case stay fixed, a guarantee may require splitting a larger group. A field with one constant value can change which actions are possible (§5.1). |
| internal-schema or transport-first API | reject as sufficient | Reachability and schema shape cannot establish semantic interpretation, provenance, loss, branch behavior, or receiving-use fitness. |

**When is it worth ruling out several replies at once?** Dropping fields can give a small reply quickly (§5). To justify a minimum, a difference that every adequate reply must preserve can exclude many candidates at once. Compare the remaining replies directly when establishing that necessity would cost more than testing them. In §5.1 four trials suffice, and testing only what the fields distinguish would miss the certificate. For a target fraction even an unsplit group can contribute enough successes (§4.1).

Reopen when the receiver, question or action changes, a source/mapping/realization premise changes, observed service behavior violates a semantic condition, branch handling causes unsafe interpretation, or a protocol change defeats compatibility.

### SIE.9:12 - Relations

- `SIE.1` supplies the intended use, answer claims, loss, service conditions, tests, and authority boundary.
- `SIE.2` supplies source meanings, identifiers, editions, access, provenance, and currentness.
- `SIE.4`–`SIE.7` supply correspondence, identity, composition, and executable mapping references and branches.
- `SIE.8` supplies selected realization, service assumptions, fallback, and missing implementation results.
- `SIE.10` validates the candidate interface and representative receiving workflow.
- The relevant application or professional participants decide on authorization and risk acceptance. Establish any claimed outcome from the receiving work. Data Engineering and Operations remain responsible for running the service.

### SIE.9:End

## SIE.10 - Validate a Semantic Integration Result for Its Receiving Use

> **Type:** Method pattern
> **Status:** Stable
> **Normativity:** Normative method guidance within SIE; examples are constructed and non-normative.
>
> **Primary working result:** a `SemanticIntegrationValidationAccount@Use` that supports a bounded pass, narrow, unresolved, or stop conclusion with appropriate evidence and reopen conditions. A positive receiving-use claim covers all of its load-bearing obligations.

### SIE.10:1 - Problem Frame

**Use this when** you need to judge whether a candidate semantic interface or mapping package is fit for a receiving use. Enter especially when one test family already passes and is being used as evidence for the whole: valid JSON, conforming RDF shapes, successful ETL, high matcher score, complete provenance, good data-quality metrics, or one successful demonstration.

Judge one semantic-integration result against one receiving-use contract for an identifiable package revision that you can inspect. The first move is to identify the receiving claim being judged and whether known evidence already settles a bounded failure or unresolved result. For a positive claim, identify its load-bearing obligations and the evidence that can test them. The first result can be a supported local failure, scoped uncertainty, or qualified positive use.

The receiver can see which result it may rely on, under which source editions and conditions, and which gaps remain. Do not use SIE.10 to authorize product release, accept a quality result, approve a recall, certify a service, or prove business effectiveness. Those with the relevant authority can use the validation account when making those decisions.

### SIE.10:2 - Problem

Semantic integrations fail across several independent layers. A carrier can be well formed while meanings are wrong; correspondences can be defensible while transformation code violates them; identity rows can pass while claim conflicts are flattened; provenance can be complete while source claims are stale or false; quality dimensions can look good while the representative workflow receives the wrong answer.

One aggregate “quality” or “confidence” score hides which premise failed and what must reopen. It also encourages compensating a hard stop, such as unresolved identity or unauthorized source use, with strong results elsewhere.

### SIE.10:3 - Forces

| Force | Tension |
| --- | --- |
| Layering | Separate tests localize defects, while the receiver needs a whole-use conclusion. |
| Positive evidence | Expected matches demonstrate a path, while negative and unlike cases reveal hidden compression and defaults. |
| Coverage | A positive use claim needs its load-bearing premises supported, while a bounded failure can be settled by sufficient defect evidence. |
| Automation | Schemas, shapes, queries, and metrics scale checks, while semantic and authority judgments often require input from participants with relevant domain knowledge or authority. |
| Change | Stable evidence is reusable, while source editions, rules, interfaces, and receiving conditions can invalidate only some results. |
| Decision pressure | Stakeholders want a pass or fail. The evidence may support only a narrower use or leave the result unresolved. |

### SIE.10:4 - Solution

*Work from the agreed use to the evidence each step needs. Put the separate results together under the same conditions. If they still permit a late or wrong answer, find what would exclude it or narrow the conclusion (§4.1).*

A decisive defect can settle a claim at once. A positive result for the whole use or a permitted subset needs matching evidence for every premise it depends on, including how the reply supports the intended interpretation. A claim about how someone actually interpreted it needs evidence from their work. Keep hard stops and unexamined premises visible.

#### SIE.10:4.1 - Pattern-Use Unfolding

Use the [receiving test](https://fpf.tools/SIE.1:4.1) at both ends of the check. A demonstrated failure can settle the claim at step 2. A missing premise can settle which claim to withhold. For each remaining obligation in steps 3–10, use a rule, an earlier result covering these conditions or a new observation. For a trial, reproduce its conditions, observe the answer and compare the resulting use with what was expected. To rely on separate checks, establish that their conditions hold together. What do they imply for the recipient acting on the information available in time? For a guarantee, check every combination the separate results allow. For a target fraction, establish what they imply for the count across the workload (step 8). Look for a combination that could defeat the claim. Is that combination possible in operation? Establish what rules it out, try the interaction under those conditions or limit the conclusion. A prescription alone leaves actual performance open. Carry out a trial ordered in its own right.

**Could the evidence change while the response stays the same?** Keep the displayed answer fixed. Vary the source assignment, the time a correction arrives or the edition that produced a stored value. Work out independently what the recipient could justify in each case. Follow the input through the deployed selection and conversion to what that recipient can retrieve and interpret. An unchanged display can be adequate for the number and wrong for a citation. [Try the two histories of a receipt](#sie1354---which-receipt-can-we-cite).

1. **Identify the validation subject.** Name the mapping, interface, or package result and receiving use being judged. Record the revisions and conditions on which the conclusion depends.
2. **Choose the conclusion and inspect known evidence.** Take the relevant answer claim and stop condition from `SIE.1`. If a demonstrated defect already defeats it, return that bounded failure with sufficient evidence. If a necessary technical premise is unresolved, identify the affected claim. Apply the receiving authority’s separate acceptance rule. When a required record is absent at the contractual deadline, the authority can refuse that release while the technical property remains unknown. Keep the grounds for that decision distinct from evidence of a technical failure. For a positive claim, derive all load-bearing distinctions, loss, currentness/service/quality, authority, protection, branch, and representative-use obligations.
3. **Validate carrier and schema.** Test parseability, declared schemas/shapes, required fields, datatypes, cardinalities, identifiers, and branch encodings. Treat a pass as structural only.
4. **Validate semantic-model and endpoint adequacy.** Test whether source and target concepts, types, relations, constraints, units/codes, and any supplied model express the required distinctions throughout the scope claimed. Use discriminating cases where these distinctions remain in doubt.
5. **Validate correspondences and mappings.** Challenge the accepted `SIE.4` relations under the conditions of use. Establish whether the `SIE.7` rule preserves selection, cardinality, conversion, defaults, errors, loss and trace where the claim relies on them. For implementation behaviour, use suitable execution evidence or a conformance argument that covers the actual implementation.
6. **Validate identity and authority.** For each identity disposition used in the conclusion, establish what the source entries designate at the grain the claim requires. Check the issuer, version, effective interval, part–whole relation, reuse or split/merge where differences there could change the attribution. Preserve any unresolved branch that affects the finding or decision. Verify required authority and permission inputs from their governing basis.
7. **Validate claim composition.** Test `SIE.6` comparability, conflict, non-comparability, supersession, incomplete-source, and uncertainty branches. Confirm that source claims and derivation remain recoverable.
8. **Validate realization and interface behavior.** Test currentness, latency, availability, snapshot/caching, invalidation, source failure, partial results, access/protection, provenance, error semantics, and challenge paths required by `SIE.8` and `SIE.9`. If disclosure is restricted, check what each finding or combination of findings could reveal to those able to compare them. A timed response establishes this execution’s elapsed time. For a guarantee across loads, establish a bound under the admitted joint request and resource conditions. A percentile requires evidence for the specified request population and measure.

   For a target fraction, take the agreed population before selection and apply its counting rule to successes, refusals and retries. Track which cases went unobserved. Start with the confirmed successes. For an upper bound add every unresolved request that could count as a success. Tighten these bounds using restrictions on which outcomes can occur together. Compare the resulting range with the target. Suppose at least nineteen of twenty requests must succeed. With eighteen successes and one miss, the outcome of a single unobserved request can decide the result. Two known misses defeat it. Check separately the evidence and permissions required for each reply. To infer performance beyond this workload, establish [which requests and conditions the observations represent](https://fpf.tools/SYSE.36:4.1).
9. **Validate provenance, currentness, and quality.** From each output used, follow the references available to its verifiers to the sources and rules that support that result (SIE.9 §4.1, steps 6–8). Match the source and edition to the question and the time it concerns. Compare the age of the information at use, the delay before the reply and the measured quality with the limits established for this use in SIE.1. Do not treat provenance or process conformance as truth.
10. **Establish the receiving result.** Follow the qualified output to the action or judgement the recipient needs. Apply the agreed meanings and rules to what the recipient has in time. Across situations consistent with that information, derive the answer or show how to choose an action that meets the terms (SIE.9 §4.1). A different exact answer required on identical information establishes a gap. If the question is whether the instructions guarantee the result, follow every choice they permit, including a choice to stop. A working choice for each group settles only what the recipient could do. For a target fraction apply step 8. To judge actual behaviour, use matching earlier work first. Where a further observation could settle a material question at justified cost, choose circumstances that distinguish the responses. For unaided recognition, use evidence from before the changed condition was pointed out. A replay tests the response in that trial. To explain a past choice, establish what reached the recipient then and how it entered the work. For an order to run the query or observe the workflow, obtain evidence of that performance. If the order also calls for a particular reviewer’s independent judgement, establish what that reviewer examined and decided with the assistance permitted by the order.
11. **Assign dispositions at the supported scope.** Use pass, narrow, unresolved, or stop for tested claims, and preserve any material unexamined reach. A positive narrow result states the contract-permitted subset and covers all of that subset's load-bearing premises; excluded branches remain explicit. A hard stop cannot be offset by scores elsewhere.
12. **Record repairs, returns, and reopen.** Send source, semantic, mapping, implementation, authority, or receiver defects to their direct owners; state which layer and consumers require retest after change.

#### SIE.10:4.2 - Record the Result

| Validation position | Required content |
| --- | --- |
| subject and use | package/interface revision, source/rule versions, realization/test state, receiver and use |
| obligations | premises relevant to the claimed conclusion; all load-bearing contract obligations for a positive use claim |
| layer result | layer, tested claim, method/case, evidence, expected/observed result, pass/narrow/unresolved/stop, defect owner |
| dependency | source, correspondence, identity, composition, mapping, realization or interface premise consumed |
| coverage | examined cases and matching earlier results; material unexamined or unresolved premises, distinguished from passing ones |
| use disposition | supported local failure or gap, or positive result with its conditions and full load-bearing coverage; excluded subset and hard stops |
| continuation | what needs repair, who can supply a missing decision or source finding, which uses are affected and what to retest when a condition changes |

#### SIE.10:4.3 - What Changes in Practice

The team stops asking whether “the integration” passed one test. Each claim has an appropriate layer, evidence, and owner. A bounded subset can be used without hiding excluded rows, and a source or rule repair triggers focused revalidation instead of an automatic full rebuild or a silent continuation.

### SIE.10:5 - Archetypal Grounding

#### SIE.10:5.1 - Positive AP242/QIF Subset Validation

The constructed AP242/QIF package is frozen with named AP242/QIF source occurrences, correspondence set, identity dispositions, claim-composition rules, mapping specification, hybrid realization, and review interface. It uses SIE.1:5's stipulated receiving contract: the preceding 24-hour observation window, two-second response limit, and permission to return qualified evidence while showing unresolved local-extension and unknown-unit branches separately.

| Layer | Constructed probe and result |
| --- | --- |
| carrier/schema | Requests and responses conform. Findings can coexist and an unperformed check is distinguishable from a negative result. |
| semantic-model/endpoints | AP242 feature/configuration/effectivity and QIF plan/characteristic/result senses are recoverable. One local extension remains undefined; rows that consume it are unresolved. |
| correspondence | The assigned pair joins. A shared label with no assignment in the accessible excerpt leaves the link unresolved. A complete governing plan with no assignment establishes a non-match at that revision and effectivity. Both objects can be identified in either case. A non-dimensional characteristic rules out treating every characteristic as a diameter. Return partial coverage when the receiving contract permits it. A contract for the complete set still needs the unresolved assignment settled. |
| identity/authority | Known feature identifier relation passes at revision/configuration/effectivity grain; obsolete revision and unresolved local ID stop their dependent branches. Engineering and quality authority remain external. |
| claim composition | Compatible AP242 definition/effectivity and QIF plan/result claims retain sources; contradictory result status returns conflict; incompatible intervals remain non-comparable. Passes for qualified branches. |
| transformation | Known match, split and conversion give the specified results. An unmatched feature stays unmatched. Here inspection confirms that the implementation collects each available finding independently before filtering rows and marks blocked checks. In a separate check a row with an unknown unit and missing provenance reports both and remains outside the qualified results. |
| realization/interface | Stable semantic metadata is available; volatile source data is queried under captured occurrence times. The one-second response meets the two-second deadline for this review query. Timeout returns an incomplete answer only where the contract permits it. Challenge paths resolve to the relevant premises. |
| provenance/currentness/quality | Every accepted output row recovers sources, rules, and times. The configuration matches the released review basis; QIF observations six hours before T meet the 24-hour window, while a 25-hour control returns stale. Undefined-extension rows remain visibly unresolved outside the qualified set. |
| receiving workflow | The quality engineer retrieves a known result, recognizes unmatched/incompatible/conflict states, and stops on unresolved configuration or identity. For the test in SIE.1 §5, suppose the engineer submits the matching evidence for R and the interface records it for review. The engineer also tries to submit a result with the same label and value from an obsolete revision. The interface blocks that submission for R and identifies the revision mismatch. Passes for the bounded subset. |

The quality engineer can use the qualified rows under the **narrow** permission in SIE.1:5. Report unresolved extensions and unknown units separately as agreed. A further failure such as missing provenance still needs its own disposition before a partial return is authorized. If an assignment needed for the requested feature is also unresolved, the contract gives no permission to omit it. Obtain the governing plan, report that the requested relation is still open, or agree with the recipient on a further partial return. A complete governing plan can establish the absence of an assignment for that revision even while other rows remain open. If the release authority requires a signed inspection record by its deadline and that record is missing, it can refuse release on those grounds. The unrecorded technical property can remain unresolved. A definition or unit-table repair reopens only the affected rows and receiving tests.

#### SIE.10:5.2 - A Decisive Defect and a Changed Receiving Meaning

In a constructed mapping probe, an input of 1 metre produces an output labelled 1 millimetre; the receiving contract requires 1000 millimetres. The known input and required conversion settle the verdict on this output. To assign the repair, inspect the applicable rule and what actually ran. A specification that prescribes the wrong factor returns to its author through SIE.7. If it specifies the correct conversion, trace the selected rule version, execution and output labelling to locate the failure. An order confined to judging this output can finish before its cause is known. If the source unit is unavailable instead, the conversion premise remains unresolved at that scope.

A supply interface still displays a quantity as available now. The provider now reports how much it can promise for a later date. Try a product with nothing free now and a firm receipt of five tomorrow, all five available to promise for tomorrow. A check for a numeric response passes. Even a correct reply of five to the new question fails the present-use test if the interface offers those five for immediate dispatch. Testing only a product with the same quantity at both dates could miss the change. [SIE.11 §5.2](https://fpf.tools/SIE.11:5.2) follows it to the other uses.

After repair, a positive conclusion for that receiving use needs the corrected interpretation and every other load-bearing condition. Reuse earlier evidence for premises it still supports. For example, a verified product identity may survive the repair, while the claim about immediate dispatch needs evidence about stock available now. Fixing the known error alone cannot establish the whole result.


### SIE.10:6 - Bias-Annotation

| Lens | Likely drift | Repair |
| --- | --- | --- |
| Governance | The validation team is treated as the authority for release, quality, safety or a business decision. | Give the semantic conclusion and its conditions to whoever is authorized to make the remaining decision. |
| Architecture | Available automated tests define all validation layers. | Add qualified semantic, identity, authority, and receiving-work evidence where automation cannot decide. |
| Ontology/Epistemology | Well-formed representation, true relation, supported claim, and usable decision collapse. | Test each claim against the evidence it calls for, then establish which claims the receiving decision needs together. |
| Pragmatics | A decisive failure still triggers every layer test. | Finish the bounded failure with sufficient evidence; require full load-bearing coverage for a positive whole-use or permitted subset claim. |
| Didactics | A score invites compensation across hard stops. | Use categorical layer dispositions with evidence and state that stops are non-compensatory. |

### SIE.10:7 - Conformance Checklist

Apply the checks to the conclusion claimed. For a positive result, cover each load-bearing obligation with the appropriate grounds. Use the cases below where they distinguish live outcomes. Existing evidence can do that work. A bounded failure or unresolved result needs grounds for that conclusion and its effect on the original question.

- [ ] The subject, receiving use, and conditions required by the conclusion are identified.
- [ ] Known decisive evidence can finish a bounded failure or scoped gap; material unexamined premises remain distinct from passing ones.
- [ ] Carrier/schema pass is not reported as semantic or receiving-use pass.
- [ ] The endpoint or model can express the distinctions the question requires. Any example or counterexample used supports the stated scope.
- [ ] The grounds for the correspondence and those for the mapping's actual behaviour support their respective conclusions.
- [ ] Each identity disposition, authority condition and unresolved branch on which the answer relies is qualified for its use.
- [ ] Claim composition preserves required distinctions such as conflict, non-comparability, incomplete source and recoverable source claims.
- [ ] Realization/interface tests cover currentness, failure, partial results, access/protection, provenance, and challenge paths as applicable.
- [ ] The evidence covers the features of receiving Work that determine the claim. A claim about an actual performance has evidence of its occurrence, and any newly commissioned trial was performed.
- [ ] The positive, boundary, negative, unlike or changed-source cases selected address failure modes left open by the other evidence.
- [ ] Whole-use disposition is pass, narrow, unresolved, or stop with no score-based compensation of hard stops.
- [ ] Trace the defect or open premise to the party able to correct it or supply the decision or finding. Follow its dependencies to the uses and checks affected by a change (§4.1, step 12).
- [ ] No external release, acceptance, authorization, effect, or universal correctness claim is implied.

### SIE.10:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | Repair |
| --- | --- |
| Valid schema, therefore valid integration | Identify which claims about meaning, relations, identity, composition, mapping, provenance, quality and receiving Work the result depends on. Check what the grounds for those claims establish together for the same use (§4.1). |
| One quality/confidence score | Record layer-specific evidence and categorical dispositions; preserve hard stops. |
| Happy-path demonstration | Could the same reply hide a different source, edition or time of correction? Check what the recipient could justify in each permitted case. Look for combinations of conditions that could defeat the promised service (§4.1). Obtain the distinguishing evidence or a sufficient argument that already covers it. |
| Provenance completeness means truth | Test the source claim and receiving adequacy; provenance only makes derivation inspectable. |
| High alignment benchmark score | Validate local endpoint relations and use loss against representative cases. |
| All-or-nothing readiness | A known defect can finish a bounded failure. A positive subset result requires the contract's permission and all premises on which that subset relies. |
| Semantic validation authorizes release | Return the account to the engineering, quality, safety, legal, or application authority. |

### SIE.10:9 - Consequences

A wrong answer can be established before its cause is known. To locate the fault, trace the failed claim to the relevant source, semantic, identity, composition, mapping, realization, interface, quality, or receiving-use layers. A bounded useful result can proceed without hiding excluded branches, and later changes can trigger focused replay through explicit dependencies.

A positive conclusion can require several kinds of evidence and collaboration with domain and receiving practitioners. One decisive finding can settle a bounded failure. Some integrations that appear technically complete remain unresolved or stop because their identity, authority, or representative-use premises are missing.

### SIE.10:10 - Rationale

Semantic integration can bring several claims together. In this validation programme, a layer groups checks by the question they answer, such as which item a record identifies or what a reported value means. Some checks depend on the result of another. Others can supply independent grounds for the same receiving decision. A positive conclusion requires support for every load-bearing premise of the claimed whole use or contract-permitted subset.

An analyst can explain the difference in a handover. “Sensor 4” on one worksheet identifies the probe at the return line. On another it identifies the probe at the inlet. Knowing that both readings use degrees Celsius settles the **unit correspondence**. To use their difference as the change over time at one site, the analyst also needs **referent correspondence**. Both readings would have to concern that site at the respective times under comparable measurement conditions. If the site is uncertain, use the installation history at each reading to check for moves or replacements. For a change over time, subtract the earlier reading from the later one at that site. For a difference across the circuit at an instant, establish that the inlet and return readings refer to that instant under comparable conditions. Then subtract the return reading from the inlet reading. To follow a particular parcel of fluid we would also need to account for its travel.

### SIE.10:11 - SoTA-Echoing

What can local checks establish together? **Adapt** [Pact’s provider states](https://docs.pact.io/getting_started/provider_states) in §4.1 to choose a state that exposes a difference at the boundary. Keep [the contract test](https://docs.pact.io/consumer/contract_tests_not_functional_tests) as small as the consumer’s reliance permits. Its reach ends at the interaction. **Adopt** [SYSE.2 §4.3](https://fpf.tools/SYSE.2:4.3) to derive what the receiver could do with the answer. In §5.2 the promise for tomorrow cannot establish availability now. For an open question about actual use, compare existing evidence with the responses that would settle it before deciding whether a joint trial is worthwhile. Keep any trial due in its own right.

**What would one failure establish?** For a service objective, [*The Site Reliability Workbook*, “Implementing SLOs”](https://sre.google/workbook/implementing-slos/) uses the ratio of good events to total events. In §4.1 step 8 choose the events from the receiving task. Counting only completed calls can hide an unanswered request. Where each request needs a timely answer, an aggregate target that permits misses can conceal a violation ([SIE.1 §5.1](#sie151---which-service-should-get-the-query)).

| Source line | Adopt, adapt, or reject | Role and limit |
| --- | --- | --- |
| [SHACL](https://www.w3.org/TR/shacl/) | adapt | Supplies declared RDF graph constraint validation; passing shapes do not establish all semantics, identity, truth, or use fitness. |
| [DQV](https://www.w3.org/TR/vocab-dqv/) and [ISO/IEC 25012:2008](https://www.iso.org/standard/35736.html) | adapt | Supply quality vocabulary and a data-quality model; choose what to measure from what the recipient must establish, demonstrate or do. |
| [ISO 8000-61:2016](https://www.iso.org/standard/63086.html) | adapt | Contributes data-quality management process questions; process conformance does not prove fitness of the answer for its receiving use. |
| [OAEI 2025 results](https://oaei.ontologymatching.org/2025/results/) | adapt | Provide alignment-evaluation tasks and evidence; a local correspondence set still needs evidence for its intended use. |
| one conformance gate or aggregate score | reject as sufficient | Unlike layers and hard stops must remain separately visible before a whole-use conclusion. |

Reopen when a relied-on source, model, identifier, correspondence, composition, mapping, realization, interface, quality threshold, or receiving workflow changes; when new evidence defeats a claim used in one of those checks; or when a representative case exposes an untested load-bearing obligation.

### SIE.10:12 - Relations

- `SIE.1` supplies the receiving obligations, accepted loss, authority, representative cases, and stop rules.
- `SIE.2` supplies source meanings, editions, authority, provenance, access, currentness, and gaps.
- `SIE.4`–`SIE.9` supply the correspondence, identity, claim-composition, mapping, realization, and interface subjects and their branch contracts.
- Current FPF `A.10` and `A.10.1` govern evidence/provenance reliance and generic affected-use discovery.
- `SIE.11` traces changed source, model, mapping, or interface premises to the receiving uses that rely on them. Matching earlier validation remains usable for unaffected results; material changes reopen the relevant premises and receiving interpretation.
- Applications, Systems Engineering, quality, safety, legal, MDM, Data Engineering, and Operations owners consume the bounded account and retain their own acceptance, authorization, operation, and outcome decisions.

### SIE.10:End

## SIE.11 - Trace Semantic Change and Revalidate Affected Uses

> **Type:** Method pattern
> **Status:** Stable
> **Normativity:** Normative method guidance within SIE; examples are constructed and non-normative.
>
> **Primary working result:** qualified results for the semantic-integration uses affected by a changed premise; an `AffectedSemanticUseRevalidationAccount@Change` assembles them when a receiving use needs a common account.

### SIE.11:1 - Problem Frame

**Use this when** a relied-on source definition, model commitment, identifier meaning, mapping premise, or interface interpretation changes and the integration's continued use needs a decision. A familiar warning sign is an unchanged API field that now answers a different question.

Start by comparing the earlier and later meaning at the receiving question. A compatible documentation move can finish with a reference repair. A changed meaning can require repair or renewed validation of the integration results that relied on it.

The object is the affected semantic reliance and its consequences for receiving uses. The gain is a justified continuation, repair, narrowed use, or scoped unresolved result. To assert that all uses remain unaffected, establish adequate coverage of the relevant uses and their reliance.

Use the applicable domain Method directly for a known operational change that does not alter a relied-on source or semantic premise. If one already identified use is the whole question, resolve it with the relevant domain Method and retain the source, currentness and result-specific grounds that the use needs. Use A.10 when the source-to-use account is still implicit or needs to be made replayable. A.10.1 is needed when affected uses must be discovered across a scope.

### SIE.11:2 - Problem

A source update can be treated as harmless because the schema still parses, or as universally disruptive because its version changed. Both responses miss which uses depend on the changed meaning. Some consumers use a definition that changed; others use a different proposition from the same source; still others are merely mentioned in nearby records.

Indiscriminate revalidation consumes work without settling those differences. An incomplete search can create the opposite error: one repaired mapping is reported as proof that the entire integration remains valid.

### SIE.11:3 - Forces

| Force | Tension |
| --- | --- |
| Selectivity | Only affected reliance needs reopening, while hidden consumers can remain dependent on changed meaning. |
| Continuity | Matching earlier results save work, while changed assumptions can invalidate them. |
| Coverage | A local answer can finish promptly, while a wider no-impact claim needs wider support. |
| Authority | An integrator can repair its mappings and interfaces, while source and receiving decisions retain their owners. |
| Evidence effort | Additional inquiry can change a decision, while unavailable or low-value information can consume the work needed for repair. |

### SIE.11:4 - Solution

*Which answer could change, for whom and since when? Can we still answer the same question? Which uses depend on this distinction? Where can we keep the earlier evidence?*

#### SIE.11:4.1 - Pattern-Use Unfolding

1. **Compare the relied-on meaning.** Identify what the receiving question depended on in the earlier source or premise and what the later content says. Include changed applicability, subject grain, interval, assumptions or limits where relevant. If the difference is unclear, hold a displayed value fixed and try accounting for it under each rule. Then hold the underlying events fixed and compare what the two rules would report (§5.2). A notice from the definition owner can establish the continued meaning and applicability of a specified clause when accepted for this use. If the available evidence still permits different answers, identify the unresolved premise.
2. **Finish a compatible repair when sufficient.** If the meaning and applicability remain adequate, retain the supported use. For a request to repair a reference or supply the new text, follow the reference under the intended reader’s access rules. Check the target edition and the permissions at each step. To establish working access, use evidence that this route serves the material under those permissions. A version or URL change alone does not require every downstream Method to run again.
3. **Find affected uses when their scope is unsettled.** Apply A.10.1 to discover which uses rely on the changed premise within the question's scope, using source-side and receiver-side evidence or an index that adequately covers both. Distinguish a material dependency from a mention. Retain coverage gaps that limit the intended conclusion.
4. **Select the integration result that the change can alter.** Use the domain returns below. Follow a further consumer when the changed premise could affect its result, required grounds, obligation to act or ability to use the result. A number can stay the same while the old justification fails. The physical proximity of files is not a dependency rule.
5. **Repair or revalidate that result.** Apply its defining Method to the changed premise. Reuse earlier evidence whose conditions still match. Return a supported continuation, repair, permitted narrower use, or scoped gap. Source truth, master identity, product release, and application decisions go to the owners of those decisions.
6. **Return the completed branch.** Give the receiver the result it needs, with the changed premise and remaining limits where those affect reliance. A completed direct result is sufficient for its own receiving question.
7. **Combine results when a receiver needs the wider answer.** State the covered uses, their relevant results, unresolved uses or discovery gaps, and the continuation that those results support. A broader no-impact conclusion requires the corresponding coverage; completed local branches cannot supply unexamined ones.

**When does the change apply?** Establish which definition governs each observation. One query may return earlier rows under one definition and later rows under another. Before comparing across the change, hold the receiving question fixed. Recover a common measure from each side where the evidence permits. If some records are missing, consider all assignments of meanings and values that fit together. Establish that at least one fits. A conclusion that holds throughout can survive even when no exact conversion is possible. Otherwise seek the distinction that changes it or qualify the comparison (§5.2).

**A correction can affect an entry that nobody edited.** When two records competed for the same place, changing one entry can free that place for the other. Follow each reassignment that could affect the answer. Include shared assumptions about coverage, timing and repeated entries. Recompute the result the recipient uses. A new pairing can become possible without changing a total, or a count for one group can lose its support even though the overall count stays the same. [SIE.5 §4.1.1](#sie5411---what-can-the-records-establish-together) shows how to test this.

**What did we leave out?** Follow the earlier selection rule back to the population it examined. Could the changed premise have excluded a record, suppressed a warning or made a search appear complete? Use the retained inputs or recover the affected part of the source. If selection also changed which events could occur, what would have reached the recorder under the other rule? [Find the occasions for use outside the log](https://fpf.tools/SYSE.2:4.1). Reapplying a query to the old records can tell you what it would return on those records. For a claim about a different course of work, follow the change from the first action it could affect (SYSE.2 §4.6). If the old output is all that remains, establish [what it still rules out](#sie1347---reopen-changed-reliance-and-reconnect-the-result). Trace the correction through stored results and notices to decisions already made and those still open. Compare the arrival and access times for each version with the earlier decision time. For a claim about actual use, inspect the basis of that decision. For a correction now, check who can still revise the action and when the change could take effect.

A correction can also leave the result of a calculation intact and change who owes a response. Where the use depends on who may or must act, [check the party, the grounds and the choices still available](#sie13421---who-can-act-if-the-answer-is-clear-but-the-match-is-uncertain) before returning an unchanged answer for use.

Perform the checks the receiving use requires. For optional inquiry, use `C.11.DUA` to weigh what it could establish for the finding, decision or grounds for reliance against its cost, delay, downside and displaced work. If further inquiry would not justify that burden, state what remains unresolved and what the available evidence still supports.

#### SIE.11:4.2 - Domain Returns

| Changed reliance | Integration result to revisit |
| --- | --- |
| A concept, relation, or model constraint | SIE.3 model adequacy and any affected SIE.4 correspondence. |
| Identifier assignment, formation or resolution rule, entity grain or interval | Follow the changed premise to its direct users. Reassignment may affect one entry. A general rule may change the entries SIE.2 can resolve or the requests SIE.9 accepts and the SIE.10 tests for those requests. Reopen a SIE.5 identity disposition and its dependent uses when the changed premise supported that disposition. |
| Source-claim scope or interpretation | SIE.6 composition, conflict, or non-comparability result. |
| A transformation premise | SIE.7 mapping and its affected outputs. |
| Availability, permissions, freshness or service conditions | Revisit the test in SIE.1 if the intended use or promise changes. Check the affected SIE.8 realization or SIE.9 interface against the applicable test through SIE.10 even when the promise stands. |
| Receiving meaning or acceptance condition | SIE.1 receiving contract, affected semantic premises, SIE.9 interface and SIE.10 validation. |

This table locates the defining result; the dependency determines which returns are needed and their useful order.

#### SIE.11:4.3 - Record the Result

For a direct repair, use the result already needed by its consumer. For a common account, retain the following content at the scope the receiver needs:

| Account position | Receiving content |
| --- | --- |
| Change and reliance | Earlier relied-on meaning, later meaning, and the affected question. |
| Covered uses | Dependencies and the basis for the stated discovery scope. |
| Direct results | Completed repairs, revalidation, permitted continuation, or narrowed uses under their defining Methods. |
| Unresolved reach | Unexamined or inaccessible reliance, discovery gaps, and their effect on the conclusion. |
| Continued use | What the receiver can now rely on and which changed conditions would reopen it. |

The account summarizes its constituent results.

#### SIE.11:4.4 - What Changes in Practice

The maintainer can say which interface meaning changed, which mapping or identity result was revisited, and what can continue. A corrected local reference can finish immediately. A broader claim remains bounded by the uses discovered and assessed.

### SIE.11:5 - Archetypal Grounding

#### SIE.11:5.1 - Compatible Reference Repair

A publisher moves a vocabulary definition to a new documentation address. The integrator can compare both texts and the intended reader can open the new one. The definition, applicability, and access needed by the mapping remain compatible.

The integrator updates the reference used by that mapping. Its existing qualification still answers the unchanged question. That completes the reference-maintenance request.

Suppose the engineer cannot open the new definition, but an authoritative notice identifies the old and new editions and confirms that the definition and its scope are unchanged. The mapping may keep its qualification if that evidence meets its terms. To complete a working-link repair, check the target and working access under the intended reader’s permissions (§4.1, step 2). Return a gap in meaning or in reader access to the owner of the affected result.

#### SIE.11:5.2 - Changed Promise Horizon

A provider changes `availableToPromise` from the quantity it can offer for immediate dispatch after allowing for reservations to the quantity it can offer for dispatch on a future date. The provider can make either offer now. The API field and its numeric type stay the same. The semantic-integration maintainer compares the two meanings and inspects how the consumers use the quantity.

| Use | Reliance and result |
| --- | --- |
| Present-availability endpoint | Its mapping treated the quantity as answering “available now”. That premise changed. Repair the mapping and interface meaning, or withhold that answer until a qualified present-time source is supplied. SIE.10 checks the supported receiving result. |
| Future planning view | It can use the new quantity when it exposes the horizon and the receiving question agrees. Validate those conditions instead of assuming that every use must stop. |
| Descriptive product catalogue | Its definitions and product descriptions do not consume the changed quantity. Where that independence is established, retain its matching result. |
| A consumer with unavailable interpretation | The maintainer cannot determine how it uses the quantity. Return that scoped uncertainty; the other completed branches retain their own results. |

If the service owner needs an integration-wide continuation decision, the account combines those results and the remaining uncertainty. It does not state that all uses are unaffected. The provider controls its source definition; the integrator controls the supplied semantic interface; each application owner determines whether the qualified answer is adequate for its decision.

**Which date changed the answer?** In the [Shopify inventory reports](https://changelog.shopify.com/posts/inventory-reports-now-show-on-hand-quantity) covered by the change of 1 October 2026, earlier dates retain available quantity. Later dates, starting on the 1st, show quantity on hand. Take a constructed comparison for the same active item and location. The report shows 8 for 30 September and 10 for 1 October. Did the quantity available for sale rise?

Under [these inventory states](https://help.shopify.com/en/manual/inventory-and-locations/fundamentals/inventory-states), subtract the units committed or unavailable on 1 October from 10. Fewer than two such units means a rise, two a tie, more than two a fall. For the question about a rise it suffices to learn whether there were fewer than two. Test with one and with two. The same reported quantities require different answers (§4.1). Ask instead about physical stock. If the earlier 8 excluded three such units, stock fell from 11 to 10. If they excluded none, it rose from 8 to 10. The missing distinction has moved to the earlier date.

### SIE.11:6 - Bias-Annotation

| Lens | Likely drift | Repair |
| --- | --- | --- |
| Governance | The integration maintainer appears to authorize the application's decision. | Return the qualified integration result to the receiving decision owner. |
| Architecture | Every linked component is treated as an affected consumer. | Follow the changed proposition through dependencies that can alter results. |
| Ontology/Epistemology | An unchanged field name is read as unchanged meaning. | Compare the definition, applicability, and receiving interpretation. |
| Pragmatics | All validation restarts after every source version change. | Retain matching results and finish sufficient direct repairs. |
| Didactics | A list of completed checks looks like complete coverage. | State which uses the evidence covers and preserve unresolved reach. |

### SIE.11:7 - Conformance Checklist

- [ ] The compared change concerns a premise used by an identified receiving question.
- [ ] Compatible reference repair can complete without a wider account.
- [ ] Discovery, where needed, supports the stated scope and distinguishes dependencies from mentions.
- [ ] Each affected integration result uses its defining Method.
- [ ] Each earlier result reused for this conclusion is valid under the conditions of the use under review.
- [ ] Independently supported branches finish at their own scope.
- [ ] A common account has a receiving use and preserves unresolved coverage.
- [ ] A wider no-impact claim has support for the uses it covers.

### SIE.11:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | Repair |
| --- | --- |
| Schema compatibility as semantic compatibility | Compare the question answered by the field, including its horizon and applicability. |
| Every reference occurrence requires revalidation | Establish whether the result relies on the changed proposition. |
| One repaired branch clears the whole integration | Bound the conclusion by discovered and assessed uses. |

### SIE.11:9 - Consequences

Supported uses can continue while affected branches receive focused repair. Dependency evidence becomes useful because it points to a changed receiving result. Local completion no longer waits for an unnecessary integration-wide account.

Finding hidden reliance and interpreting source changes can require domain and receiver participation. A wider assurance claim may remain unavailable while an actual consumer or later definition is inaccessible. The result preserves that limitation without erasing completed branches.

### SIE.11:10 - Architectural Rationale

The changed proposition, rather than the changed carrier, determines semantic impact. Use the relevant domain methods to resolve each affected result. Discovery identifies where those questions arise. Keeping those contributions distinct permits reuse, independent completion, and limits on wider conclusions.

### SIE.11:11 - SoTA-Echoing

Which uses must change when one premise changes? **Adopt** A.10 and A.10.1 for comparison and discovery. **Adapt** the [Shopify reporting change](https://changelog.shopify.com/posts/inventory-reports-now-show-on-hand-quantity) as a test of §4.1. Applying today’s definition to the whole history could reverse a trend (§5.2). This notice establishes the split for the affected reports. Inspect the actual coverage and any restatement before applying it to an export.

**Check selectively or rerun the suite?** In either case establish the receiving scope and update the tests for the use under the changed definition. In §4.1 steps 3–7 investigate dependence when that saves enough work or lets an independent use continue sooner. In §5.2 the catalogue can continue as soon as we establish its independence. Checking every identified use can cost less for a small suite or give better evidence when dependencies are hard to trace. Include the work of establishing independence in the comparison. Neither route clears an unidentified consumer. One known use can finish on its own grounds (§1).

**Adapt** [LOT4KG](https://lot.linkeddata.es/LOT4KG/), *Knowledge Graph Update*, in §§4.1–4.2. From an ontology or source change follow the affected mappings, graph content, constraints and validation. A graph update still leaves the applications’ reliance to establish. In other realizations follow the corresponding semantic dependencies. **Reject** a version change alone as evidence of failure and an unchanged carrier as evidence of continued fitness.

Reopen the choice in §4.1 when a missed use, a faulty dependence claim or a change in cost could reverse it. Each changed result still needs the evidence for its use.

### SIE.11:12 - Relations

- A.10.1 governs affected-use discovery when the scope of reliance needs to be found.
- SIE.2 supplies the source meaning, edition, authority, and access premises used in the comparison.
- SIE.3–SIE.9 supply the domain results located in §4.2; SIE.10 supplies validation for the affected receiving claim.
- SIE.12 supplies the module dependencies and material-change arrangements when participants depend on shared semantic modules.
- Use the relevant source, master-data, engineering and operating methods to revalidate affected results. Return an outstanding decision to the party authorized to make it for the use in question.

### SIE.11:End

## SIE.12 - Govern Modular Semantic Commons without Universal Authority

> **Type:** Method pattern
> **Status:** Stable
> **Normativity:** Normative method guidance within SIE; examples are constructed and non-normative.
>
> **Primary working result:** a `ModularSemanticCommonsAccount@Community` showing how the participants can maintain and use shared semantic modules, who may decide changes and releases, and which dependencies they must preserve. Distinguish a proposed arrangement from one adopted or used.

### SIE.12:1 - Problem Frame

**Use this when** independently governed participants depend on shared semantic modules and need an arrangement for maintaining them. A typical failure is a changed shared term whose consumers cannot determine who could approve the change, which meaning their interface uses, or how to migrate.

Start with one module and the uses that depend on it. Establish its scope, who can decide its content and release, and how its users can obtain an identifiable maintained edition. Try a change that could affect one of those uses. Show how the participants could decide, release and use it under the proposed or existing terms. To claim agreement, establish who adopted those terms (§4.1, step 8).

The object is the shared maintenance and reliance arrangement for semantic modules. The gain is continued reuse with explicit local commitments, contribution rights, dependencies, and change consequences. A compatibility claim covering additional users needs support for those users' relevant reliance.

A team or a pair maintaining one interface can use its ordinary model and interface agreement when that suffices. A repeated file or shared repository alone does not establish a commons that needs this Method.

### SIE.12:2 - Problem

Reusable semantic assets acquire users outside their original project. A term, class, relation, or mapping then carries assumptions into interfaces maintained by other participants. Changes can break those assumptions even when the shared file remains available.

One response is to require every participant to adopt one centrally controlled model. Another is to allow local changes without a recoverable relation to the shared meaning. Both can defeat useful reuse: the first can suppress necessary domain distinctions, while the second makes compatibility impossible to assess.

### SIE.12:3 - Forces

| Force | Tension |
| --- | --- |
| Shared meaning | Common modules reduce repeated work, while participants retain distinct purposes and source authority. |
| Local development | Extensions can answer local questions, while consumers need to know which shared commitments still hold. |
| Decision rights | Maintainers need power to release a module, while contact or repository access alone cannot establish that remit. |
| Stability | Users need to recover the meaning they relied on even as maintainers correct an error or change the definition for a new use. |
| Participation | Open contribution can improve coverage, while unresolved proposals still need a usable decision path. |

### SIE.12:4 - Solution

*Whose work needs a shared meaning? Where can a local distinction stand? Who can change which meaning? Which editions could then be in use together? What must reach each user before the change takes effect?*

Define a shared module arrangement that serves the users who depend on the modules. Make its semantic scope, decisions, dependencies, and releases usable in their integration work. Preserve local modules and disagreement where convergence is unnecessary or unsupported.

#### SIE.12:4.1 - Pattern-Use Unfolding

1. **Identify the shared use.** Name the users and questions that depend on the module. Trace each user’s answer to the definition, rule or relation it needs. Try a change one user could make locally. If another could no longer interpret an exchange, try maintaining the relevant meaning or a correspondence together. Keep the distinctions the users can maintain separately. If one interface agreement meets the need, complete that agreement through the relevant SIE Methods.
2. **Set module boundaries.** State the module's domain, concepts and relations, intended uses, material exclusions, and relation to local extensions. Use SIE.3 for content that needs model development and SIE.4 for qualified correspondences between different module meanings.
3. **Establish identification and dependencies.** Resolve each term or module from the identifiers, editions and definitions available to its consumers. If they leave a needed distinction open, supply it in the namespace, edition reference or mapping. Identify the dependencies of each supported use, including the edition that produced a saved result. Compare the work of qualifying independently selected combinations with that of qualifying and maintaining a joint release (§11). Check that meanings remain compatible for each supported use in every combination reachable in service, during changeover or in recovery. Include [previously authorized switches and fallback combinations](https://fpf.tools/SYSE.53:4.5). For independent choices, vary each edition across its permitted range in combination with the others. If a combination fails, determine what must change together or in a [specified order](https://fpf.tools/C.31.IA:4.2). For each installer, group the states they cannot distinguish before switching. Try one action per group and [check the installers’ choices together](https://fpf.tools/SYSE.53:4.5). Could the same installer have to make two different choices when only another installer could tell the situations apart? Change the proposed choices together or find a timely notice or check that separates incompatible choices ([§5.1](#sie1251---equipment-classes-shared-by-three-organizations)).
4. **Assign the decisions and communication.** State who may propose changes, decide module content, release an edition, resolve a disagreement under the community's rules, and communicate with users. Record the scope of each responsibility. A source owner retains its source meaning and issuance authority.
5. **Make contribution workable.** Help the proposer compare what users need to conclude with what the shared module lets them conclude. Trace any difference to the definitions, rules or correspondences in steps 1–3. Try a definition or wording that supplies a missing distinction, clarifies a disputed one or lets users interpret a new exchange. For a wrong result, use the source meanings and the receiving rule to propose a correction or the withdrawal of a faulty mapping. Check the proposal against the intended use and the existing uses it could affect. Include the proposed change, its effect on meaning, rationale, any examples needed to distinguish the proposed meaning or required by the agreement, affected modules and known consequences for their users. Route the proposal to whoever is authorized to decide it. Keep an unresolved disagreement explicit and where permitted, offer a local extension or alternative module to the users it can serve.
6. **Prepare the release for its consumers.** Identify material semantic changes and use SIE.11 for affected reliance. Provide the edition, access, dependency conditions, and migration or deprecation information needed by those users. Distinguish a clarification from a changed meaning; preserve a way to identify the earlier meaning when consumers still rely on it.
7. **Notify and maintain at the agreed scope.** For each affected user, identify what changes for their work and when they must act, if at all. Tell them which uses and editions are affected and how to check, switch or retain access to the earlier meaning where permitted. Work back from the first affected use or deadline so the notice reaches whoever can act in time to do so. If the notice may not arrive in time, establish what can still work without it. Meet the community’s notification terms. Maintain a responsive contact and a workable path for corrections. If an urgent correction calls for immediate publication and notification, explain what users can rely on and what remains to be checked.
8. **Return the usable arrangement.** Show how the named participants can obtain a module, propose a change, decide and release it, and interpret the effect on their supported uses. For an order to design governance, show how these operations fit together under the proposed terms. Establish adoption from the applicable decision and actual execution from evidence of that release, notice or use when either is claimed. An unresolved decision right or dependency limits the claimed scope. To reduce shared scope, try leaving a contribution local. Can everyone still interpret, change and release their dependent work together? Test each proposed further reduction with the contributions already left local. A failure can call for a different division or for moving several together. To claim the least cost, compare other divisions as well, including their coordination and revision costs.

These responsibilities can fit a small agreement for a small commons. When participation grows, check what changes in the dependencies, decisions and work of supplying and supporting the modules.

#### SIE.12:4.2 - Record the Result

| Arrangement position | Content used by participants |
| --- | --- |
| Shared module and users | Semantic scope, supported uses, and the participants who depend on it. |
| Local relationship | Extensions, maintained correspondences, disagreements, and the commitments claimed across module boundaries. |
| Identification and dependencies | Namespaces or equivalent identifiers, recoverable editions, access, and dependency or compatibility conditions. |
| Decisions and communication | Who may propose changes, decide content, release an edition, resolve disputes and communicate with users, and the scope of each responsibility. |
| Change and continued use | Material-change assessment, notices, correction, migration, deprecation, and maintained access needed by consumers. |

Refer to existing module definitions and working agreements when they supply this content. The account makes the arrangement recoverable; it need not reproduce every module or introduce a separate record for each responsibility.

#### SIE.12:4.3 - What Changes in Practice

A user can identify the meaning and edition its interface consumes and find the decision needed for a proposed change. Maintainers can release a scoped improvement while preserving the commitments they claim to retain. Participants can keep different local meanings through explicit module boundaries and correspondences.

### SIE.12:5 - Archetypal Grounding

#### SIE.12:5.1 - Equipment Classes Shared by Three Organizations

Two manufacturers and a service partner exchange service observations using a shared equipment-classification module. Each manufacturer also has local classes needed for its own products.

| Arrangement | Concrete use |
| --- | --- |
| Shared core | Describes the equipment categories needed to interpret the service observations. |
| Local modules | Retain product-specific distinctions and identify their relation to the shared core. |
| Correspondences | State the qualified relations between local and shared classes; different meanings remain visible. |
| Content decision | The agreed maintainers decide changes to the shared module within its stated scope. |
| Release decision | The participant authorized to release the module publishes an identified edition and its dependency conditions. |
| Contact | A reachable participant receives questions, communicates decisions, and helps route disputes. |
| Source authority | Each manufacturer retains the authority for its product descriptions and issued source claims. |

A participant proposes changing a shared class from “equipment with a replaceable drive” to “equipment serviced through a replaceable drive module.” The second definition changes the classification criterion. Existing service queries can depend on the first meaning.

For this constructed agreement, the maintainers retain the earlier class and introduce a distinct class for the new criterion. The illustrative identifier `equip:DriveReplaceable` continues to mean “equipment with a replaceable drive”; `equip:DriveModuleServiceable` means “equipment serviced through a replaceable drive module.” The second module edition contains both definitions and leaves the earlier edition accessible. It asserts no equivalence between the classes.

The manufacturers' qualified product descriptions supply these discriminating cases:

| Equipment | Earlier class | New class |
| --- | --- | --- |
| X: its drive can be replaced as a separate part; it has no replaceable drive service module. | Included: the drive is replaceable. | Excluded: module replacement is not its service arrangement. |
| Y: its drive can be replaced separately, and the supported service arrangement also provides a replaceable drive module. | Included. | Included under the module-service criterion. |

SIE.11 follows the changed classification need to the queries that use the classification. Two consumer outcomes complete the illustrative transition:

- The service partner changes its receiving question to module-replacement planning. It adopts `equip:DriveModuleServiceable`, updates the relevant correspondence and query, and verifies that Y is included and X excluded. The receiving owner accepts that scoped result; SIE.10 validates its integration premises.
- Manufacturer A retains its spare-drive query against `equip:DriveReplaceable`. Its required meaning and the qualified X/Y results remain unchanged, so it retains matching evidence for that use. Adopting the new class is not a prerequisite for continuing this query.

The participant authorized to release the module publishes the identified edition with those definitions, dependency conditions, and migration information. Contact supplies the notice; the content decision, product-source claims, and receiving decisions keep the separate remits shown above. The two completed consumer results do not establish migration by every other user.
If the two manufacturers require incompatible local criteria, the commons can retain scoped local modules and their qualified correspondences.

What if the partner could install the module-replacement query and run it before the second module edition was available? The earlier edition alone cannot supply the new class. The reverse order works for this dependency because the second edition retains the earlier definition. Publish that edition first. Before enabling the query, check that each installation can actually resolve the new term and use its correspondence. If an installation can miss the release notice, the act of publication alone cannot guide its choice. Keep the earlier query available for the purpose it still serves ([§4.1, step 3](#sie1241---pattern-use-unfolding)).

#### SIE.12:5.2 - A Sufficient Interface Agreement

Two providers agree to expose separately attributed `on hand` and `available to promise` values. They have no additional users maintaining a shared module.

Their agreement identifies the meanings, source owners, interface responsibilities, and change conditions. SIE.3 and SIE.9 can supply the model and interface results. Those results complete the current need. A commons arrangement becomes useful if independently maintained shared modules and their users create a further maintenance problem.

#### SIE.12:5.3 - Urgent Semantic Correction

A shared mapping incorrectly interprets a quantity's unit, and a supported interface can return a wrong answer. The authorized maintainer corrects or withdraws the affected mapping according to the community's rules, identifies the affected edition, and notifies its consumers. The notice explains the correction and the supported continuation.

The completed action is an urgent qualified correction with notification. Earlier users' unresolved reliance remains visible for SIE.11; the action cannot establish that every consumer has already migrated.

### SIE.12:6 - Bias-Annotation

| Lens | Likely drift | Repair |
| --- | --- | --- |
| Governance | A listed contact is treated as the owner of every semantic decision. | State content, release, dispute, communication, and source responsibilities and the remit of each. |
| Architecture | A single large model replaces useful local modules. | Start with the shared uses and retain local distinctions through scoped dependencies and correspondences. |
| Ontology/Epistemology | A stable label conceals a changed classification criterion. | Compare the classification rules. Where their consequences are in doubt, try an item that could change class. Keep both meanings identifiable. |
| Pragmatics | A small interface acquires unnecessary community machinery. | Complete the local agreement when it meets the shared need. |
| Didactics | A version number is read as a guarantee of compatibility. | State the semantic basis and receiving scope of compatibility. |

### SIE.12:7 - Conformance Checklist

- [ ] The users’ reliance on the shared modules justifies the arrangement.
- [ ] The shared scope and local extensions preserve the commitments they claim to use.
- [ ] Each consumer’s available references and permissions suffice to identify the meaning, edition, access and dependencies needed for the use (§4.1, step 3).
- [ ] Proposal, content, release, dispute, contact, and source responsibilities are distinguishable where they matter.
- [ ] A material change has a usable decision and affected-consumer path.
- [ ] Identification, notice, migration, and deprecation follow the chosen rules and the consequences for the uses that depend on the module.
- [ ] A local interface can finish without creating an unnecessary commons.
- [ ] Unresolved rights or reliance limit the corresponding claimed arrangement.

### SIE.12:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | Repair |
| --- | --- |
| Shared repository treated as governance | Establish who can make the decisions and which module dependencies the users need to maintain. |
| Contact metadata treated as decision authority | Identify who may decide content and releases and at what scope. |
| Silent meaning replacement | Expose the changed criterion, identification treatment, and consumer consequences. |
| Mandatory convergence of incompatible meanings | Retain scoped alternatives and the correspondences that have support. |
| Announcement treated as completed migration | Distinguish notification from each affected consumer's result. |

### SIE.12:9 - Consequences

Shared modules can evolve while their users retain identifiable meanings and workable returns. Local development remains possible, and a community can decide changes without claiming authority outside its remit.

The arrangement costs maintenance, communication, and change assessment. Those costs increase with real dependency and participation. Some proposals remain local or unresolved when shared convergence cannot be justified.

### SIE.12:10 - Architectural Rationale

A commons is useful through the semantic commitments its users share and the decisions they have the authority and practical means to make. Module boundaries preserve the scope of those commitments. Identifiable meanings and dependencies let users determine how a change affects their work; assigned rights let the relevant participants act on that result.

### SIE.12:11 - SoTA-Echoing

**Which module editions can users choose separately, and which should they receive together?** Keep the same supported uses and compare how each arrangement preserves their meaning through a change (§4.1, step 3). In §5.1 three independently governed organizations need their service queries to remain interpretable when the shared equipment classification changes. Their choice is a scoped shared core with separately maintained local modules, explicit dependencies, identifiable meanings, and assigned content and release rights. It adapts the [OBO Foundry principles](https://obofoundry.org/principles/fp-000-summary.html) to these users.

A serious alternative for these same users is a jointly qualified release bundle: publish the relevant shared core and local profiles as one identified, compatible combination. This also preserves source authority and can retain older supported editions. It offers one combination to qualify instead of asking every consumer to select compatible module editions; it need not impose a universal ontology.

| Arrangement for the same equipment-class change | Comparable effort and gain | Selection and accepted trade-off |
| --- | --- | --- |
| Shared core with independently maintained local modules | Examine the same changed criterion, equipment counterexamples, mappings, and receiving queries. Qualify the affected module interfaces and state the editions each supported use can combine. An unchanged local module can remain on its supported basis. | **Adapt** §4.1.2–3/5–7 and §5.1. Separate module maintenance preserves the participants' local distinctions and lets a scoped change proceed without constructing another joint bundle. It requires explicit dependency and compatibility evidence; independent version numbers alone are insufficient. |
| One jointly qualified bundle of the relevant core and profiles | Use the same meanings and cases and reuse unchanged component evidence, then qualify and identify the supported combination. Coordinate its release and continued support with the three participants. | Retain this alternative when consumers need a common deployment combination or the participants can qualify it more economically than separate compatibility claims. It simplifies edition selection but adds joint-release coordination, including when only one component changes. |

For §5.1's independently owned local classifications, the modular arrangement is selected to preserve useful local change and scoped reuse. The accepted cost is maintaining compatibility and reliance evidence at the module interfaces. A joint bundle may be better when the shared receiving use requires it; fewer files or a central release number cannot decide the comparison. A pair needing only one interface remains the distinct sufficient-agreement case in §5.2, not the rival used to justify this commons.



| Source and role | Operative move and transfer limit |
| --- | --- |
| OBO Foundry principles supply the selected commons-practice line. | **Adapt** actual users, collaboration, modular reuse, and maintained access in §4.1.1–2/5/8. OBO participation criteria keep their community scope; they do not prescribe the release arrangement of these three organizations. |
| OBO [term stability](https://obofoundry.org/principles/fp-019-term-stability.html) constrains either arrangement. | **Adapt** §4.1.3/6 and §5.1 so a materially changed criterion remains distinguishable from the earlier meaning under the chosen identification rules. **Reject** silent replacement behind a familiar label. |
| OBO [contact responsibility](https://obofoundry.org/principles/fp-011-locus-of-authority.html) supplies a communication contribution. | **Adapt** §4.1.4/7 to a reachable contact and mediation path. Assign content and release rights separately; contact alone establishes neither. |
| OBO [change notice](https://obofoundry.org/principles/fp-013-notification.html) constrains continued reliance. | **Adapt** §4.1.6–7 to actual consumer action and the community agreement. A community-specific notice interval does not settle another commons' timing, and notification does not prove migration. |
| The public [ISO/IEC 21838-1](https://www.iso.org/standard/71954.html) scope supplies a possible common top-level basis. | **Adapt** §4.1.2 only when that basis contributes needed coherence. It decides neither module maintenance nor the release and versioning arrangement compared above. |

**What can change separately?** To rely on a single qualified combination, establish that installations keep its parts together wherever the dependency matters. In §5.1 ask whether an installer could still start the new query with an earlier module, including after recovery. Use the [choices open at each installation](https://fpf.tools/SYSE.53:4.5) to compare controlling the order of changes with supporting both combinations. Even a joint release may need a transition rule.

Reopen the arrangement comparison when one supported use requires a joint edition that separate compatibility claims cannot economically supply, when a mistaken module-dependency claim breaks a receiving query, or when changed participant rights prevent the selected release path. Reconsider the affected module combination and §4.1.3–7. A new local distinction alone does not require replacing the entire commons.

### SIE.12:12 - Relations

- SIE.3 develops or qualifies module content; SIE.4 establishes correspondences between different meanings.
- SIE.5 retains identifier authority and grain when the use depends on identity.
- SIE.9 supplies the receiving interfaces that consume shared modules.
- SIE.11 follows material semantic change to affected results and users; SIE.10 supplies their integration validation.
- Domain authorities retain source meanings and claims. A.3.1.MI contributes Method introduction or revision when the community is changing how it works.

### SIE.12:End


## SIE.13 - Construct a Semantic Integration for a Named Receiving Use

> **Type:** Method pattern
> **Status:** Stable
> **Normativity:** Normative method guidance within SIE; examples are constructed and non-normative.
>
> **Primary working result:** a `SemanticIntegrationPackage@Use` whose required semantic contributions, implementation and evidence support one receiving use together, or a bounded partial result, unresolved question or stop that states what the receiver can now do.

### SIE.13:1 - Problem Frame

**Use this when** a query, decision or operation needs separately governed information to work together, but obtaining the individual meanings, correspondences or mappings still leaves the receiving answer unavailable. A team may already have good source inventories, a model, mapping rules and working endpoints. The remaining question is how to connect those results, obtain the missing contributions and make an answer usable under their joint conditions.

The working object is one semantic integration for a named receiving use. Its whole result is the connected package described in [SIE.Reference:4](#siereference4---the-first-whole-result): a use contract, source premises, warranted semantic relations and claim composition, mapping behavior, realization and interface, with validation of the claimed use. Identity premises and model development enter where the answer depends on them. The package can reference existing results; it need not be one document, database or graph.

Start with what the receiver needs to establish or do. What information could change the answer, its grounds or the action? Compare the available contributions with what that answer requires. This comparison helps you choose the next contribution and recognize when the connected result is sufficient. For a design serving a class of transactions, establish which source definitions, arrangements of parts or work, and receiving rules may vary. A rule established for the whole class can justify the proposed design. To identify what happened in one transaction, trace that transaction to evidence of the applicable operation and result.

**Ordinary non-use.** Use the individual Method when its result finishes the question: SIE.4 can settle one correspondence, SIE.8 can reject a prohibited realization, and SIE.10 can identify a decisive defect in a supplied interface. An already adequate package can be used without reconstructing it. SIE.13 is needed when those local results still have to be made usable together. It does not select product configuration, establish master-data authority, operate a pipeline, authorize a purchase or accept a physical inspection result.

### SIE.13:2 - Problem

Local correctness does not compose automatically. A relation may be true but too lossy for the intended substitution. A mapping may preserve a meaning while consuming an identity disposition for another configuration. Two sources may be individually fresh yet concern different periods. Separately feasible retrievals may compete for one request allowance. A correct response can still be read as the wrong kind of claim.

The opposite failure is to treat the complete repertoire as a mandatory lifecycle. A practitioner repeats qualified source work, builds an ontology that already exists, or develops an excluded realization before answering a small question. This spends effort without supplying the missing connection.

Neither a list of completed tasks nor a collection of approved descriptions establishes a usable integration. Someone must determine which contributions the receiving answer depends on, whether their conditions match, what remains to obtain, and how the supplied result reaches the receiver.

### SIE.13:3 - Forces

| Force | Working consequence |
| --- | --- |
| Sufficient answer and wider reuse | The present contract bounds construction; a useful local answer need not anticipate every future consumer. |
| Source autonomy and combined meaning | Preserve source meanings and authority while establishing the relations the receiving use needs. |
| Reuse and changed conditions | Reuse a qualified result where its premises still match; a familiar result under a different interval or permission can need reopening. |
| Local feasibility and joint performance | Include shared limits and dependencies that no component can settle alone. |
| Useful partial result and misleading omission | Narrow only under the receiving contract, keeping excluded or unresolved branches interpretable. |
| Assurance and acquisition cost | Obtain evidence that can settle the current claim; a decisive rejection can finish without completing unrelated positive checks. |

### SIE.13:4 - Solution

*Try giving the answer on the records the recipient can use in time. Change a plausible match or date and see which conclusion, citation or action would fail. That tells you what to settle or supply (§§4.1–4.4). For each shared resource, compare what the operations together would use with what is available when they need it. Allow for work they can share. Check what the receiver can actually obtain within those limits. When the evidence changes, follow it back to the uses that depended on it (§§4.5–4.7).*

Work back from the answer, then forward through the contributions. At each connection, establish what one result permits the next operation to do and under which conditions. Bring a new or repaired contribution back into the combination. Test the claimed use. When a premise changes, revisit the connections that depend on it.

Several contributions may already be available. One result can expose a different question. Stop when you can justify the answer or show what prevents it under the governing terms.

#### SIE.13:4.1 - Establish what would let the receiver continue

Name the receiver's question, the material or finding due and any action or judgement it must support. Recover the required answer claims and the circumstances in which a partial, conflicting or unavailable answer is still useful. If these are unsettled, use [SIE.1:4](#sie14---solution) to obtain the receiving-use contract. Otherwise use the supplied contract and reopen only a condition that no longer fits.

Which premises must the integration supply? Which judgements remain with the receiving decision owner? Identify the authority needed to turn a supported claim into a decision. [Who can release the product?](#sie1351---connect-configured-product-meaning-to-inspection-evidence)

Compare the available result with that continuation. If it already suffices, return it with its applicable limits. If only one correspondence or one failed conversion matters, obtain that result from its Method and finish the bounded question. When the receiver still lacks a usable combination, retain the whole receiving need while identifying a smaller next contribution.

#### SIE.13:4.2 - Derive the required contributions from the answer

Take each required claim, supporting record or representation and ask how to obtain it. Follow it to the source meanings, represented claims, relations and transformations it relies on. Recover why the selected records belong together, how each participant interprets the values and uses the statements, which rule produces the output and how it represents an unavailable or incompatible input.

Choose how far to trace a dependency by varying the constituent, its enclosing assembly or the applicable time interval. For an account of work, vary which operations were actually performed. For a method, vary which sources or transformations may provide the required outputs. For an engineering decision, vary the parts and arrangement of the subject. Which changes would require a different answer, action or explanation while the facts already established stay true? Follow the dependency that distinguishes those cases. Once a consistent binding exists, a coarser account suffices wherever its remaining possibilities support the required answer, action and grounds. Different receiving questions may need different resolutions of the same subject. If the available claims admit no consistent binding, return the conflict.

Find each needed contribution in the table.

| The receiving answer depends on… | Contribution to obtain or reuse | What returns to the construction |
| --- | --- | --- |
| A source's meaning, applicability or authority | [SIE.2:4](#sie24---solution) | Qualified source-local premises and the gaps that limit their use. |
| A distinction the available model may not express | [SIE.3:4](#sie34---solution) | Sufficient model reuse, an extension or a different model, qualified for the required questions. |
| A relation between source meanings | [SIE.4:4](#sie44---solution) | A warranted relation, difference or incompatibility, with its permitted operations and loss. |
| Which entries refer to the same subject or event | [SIE.5:4](#sie54---solution) and [§4.1.1](#sie5411---what-can-the-records-establish-together) | The links warranted at the required grain and time, the source identifiers and authority, and what follows across the remaining matches. |
| Several source claims contributing to an answer | [SIE.6:4](#sie64---solution) | A qualified composition, conflict, non-comparability or unresolved branch. |
| Executable extraction or transformation | [SIE.7:4](#sie74---solution) | Rules tied to those premises, including selection, conversion, absence, errors, loss and trace. |
| Obtaining and presenting the result in practice | [SIE.8:4](#sie84---solution), [SIE.9:4](#sie94---solution) and the implementation supplier | A feasible realization choice, the implementation obtained from its supplier, and a receiving interface with defined interpretations. |

Use a row only when the answer depends on its contribution. Keep separately attributed claims separate unless the receiving use requires a connection. Check whether a qualified model or mapping already supplies a needed distinction or correspondence, including the source references on which it depends.

For each required contribution, determine whether it is available under the needed conditions, unavailable, or not yet qualified. An inaccessible definition, a missing distinction, a false correspondence, a missing implementation and an incompatible access condition are different obstacles. State which dependent answer each obstacle prevents and what would remove it.

Keep the account in the working material the participants can use. A short annotated query or mapping specification can be sufficient. A larger integration may need linked descriptions. Preserve any required form as well as the dependencies and unresolved questions.

##### SIE.13:4.2.1 - Who can act if the answer is clear but the match is uncertain?

Several ways of matching the records can give the same answer. Before trying to settle the match, find out what the recipient has to say, show or do, and by when. Which facts have to concern the same party, object and event? Check the time and configuration to which each applies. Which rules applied then? Which source and rule versions could have produced each report?

**Whose evidence?** Start with what the person or service making this judgement can use. An engineer may see the original records, a sender only a selection and the recipient a converted value. For each possible history follow what the sources would report through selection, conversion and delivery. Keep the histories consistent with what that participant received and everything else they could tell at the time. Include silence or a late reply where possible. To promise the use in advance, repeat for every result the participant could receive. [What could be lost on the way to the desk?](#sie1354---which-receipt-can-we-cite)

**Can we give the answer?** Start with one [way of matching the records that fits the evidence](#sie5411---what-can-the-records-establish-together). Keep the grounds that suffice for the answer in that account of events. Which other accounts do those grounds cover? Try to find one left out. Derive the answer there on its own grounds. Continue until you have covered all admissible accounts, found a different answer or reached a gap in the evidence. One argument about a whole class can settle it. With a finite list you can cross off at least one account at each successful step. If no account fits, resolve the conflict. If coverage remains open, say where the answer holds.

**What must we show?** Different arguments can cover all the cases even if we cannot tell which argument applies in fact. Who needs which grounds before deciding? Check what they can obtain in time, what may be disclosed and what form of evidence they can accept.

To cite one record for a particular event, start with the qualifying records in one account. Strike out each that fails in any other. For a definite citation, establish that the record qualifies throughout. An incomplete search can still leave a doubtful link. Resolve the reference under the reader’s edition and permissions. Check that it reaches that record and cannot identify a different one there. If direct evidence of the link is due, a deduction by elimination alone will leave work outstanding. Would an attestation from someone who can establish it serve?

If each account has a qualifying record but none qualifies throughout, which accounts must we distinguish? For a finite group, drop an account whenever the rest still share no record. Stop when no further removal works. Even when each pair shares a record, the entire group can defeat every choice. Suppose an enquiry changes only what we know. It leaves the set of qualifying records in each account unchanged. To guarantee a citation from this enquiry, every possible outcome, including silence, must rule out at least one account in this group. If the enquiry can add a qualifying record or change what the reader may cite, [test what each reply permits](#sie941---pattern-use-unfolding). [Find a source or combination of sources](https://fpf.tools/KCAE.COMPOSE:4.2) and try the choice again on every possible reply. One reply can resolve this conflict and leave another. If an account has no qualifying record at all, identifying that account cannot supply one. [Try choosing one receipt](#sie1354---which-receipt-can-we-cite).

**Which records must go together?** Suppose we have to choose one list of particular records now. Take all accounts that fit what the sender can tell. If we may instead send a request that picks out different records at the destination, test that instruction as a handover below. For a fixed list, resolve the identifiers under the applicable assignments and compare records across those accounts. Include every entry that is individually mandatory in at least one of them. Omitting it would fail that account. Each must be available and the sender must have permission to include it as part of the proposed list in **every** account. What establishes that permission? If we cannot settle whether the grant applies, we cannot promise delivery on that basis. If an account both requires and forbids an entry, identifying the account more precisely cannot help. If one requires what another forbids, how could the sender tell them apart in time?

If those requirements and permissions apply entry by entry, we can send just the combined set of required entries once we know they all pass. Every account gets what it requires and permits everything it gets. If the limit counts distinct entries and the combined list exceeds it, no addition will help. To supply all and only the qualifying records, we need the same set in every account left open.

**Could adding something make the list acceptable?** The terms may require a choice among several records or make one entry a condition of sending another. Even when no entry is individually mandatory, an empty list can fail. For a finite pool of records, start with all required entries. For each remaining entry try both including and omitting it. Apply every condition to each completed list in every account still possible for the sender. This covers every way to extend the required set. Where order or form matters, include the permitted variants. Drop a partial proposal only on grounds that exclude every way to finish it. [What if we must include an explanation?](#sie1352---a-permitted-incomplete-provider-answer-under-a-shared-limit)

Check availability, authority and the limit for the whole list. If the terms also protect what a reader could infer, compare [what each observer could learn, including by combining replies](https://fpf.tools/D.7:4.5). What could a better informed [source supply in time](https://fpf.tools/KCAE.COMPOSE:4.2)? Check the [reporting options together](https://fpf.tools/A.6.RO:4.2) before offering the sender a choice.

**Who may act and who must?** Apply the [governing terms](https://fpf.tools/A.6.B:4.5) within each account before comparing answers. Which rule applies? What would bring the permission or duty into effect, for whom, for which act and for how long? Check the required grants or qualifying facts, any conditions for admission and the evidence of actual performance separately. At a handover, [trace each open duty](https://fpf.tools/A.2.8:4.3) to its bearer. Does it continue? Does the incoming party acquire one too? Work out what remains due and when. If the same party must owe the action and be authorized to perform it, find who meets **both** conditions in the same account. A claim of [responsibility](https://fpf.tools/A.2.8:4.6) needs its own grounds. To identify one such party now, look for the same party throughout. A shared name need not identify that party. A gap in the evidence leaves the claim open. A known absence of authority under the applicable terms calls for another route or a change by someone entitled to make it.

**Can the work go ahead without that name?** For a guaranteed result from one decision, group the possible courses of events by what the participant can tell at that decision. In each group strike out any move that is forbidden, unavailable or fails to achieve the required effect in even one case. A move left over works throughout the group. If none survives, every choice can fail on the evidence available. A single instruction can have different effects in different situations. Try a referral to an authorized service that can resolve the target when it acts. [Could everyone meet their terms and still leave the recipient unable to choose?](https://fpf.tools/A.6.C:4.3.1)

If only a [target fraction of requests](#sie151---which-service-should-get-the-query) needs to meet a deadline, keep the same choice within each group and assess the resulting rule across requests. An occasional late result may be acceptable. The participants still need permission for every act and must supply every required item of evidence.

For a handover, judge the first move by what the participants can still achieve together. Follow each proposed instruction through all its possible outcomes. Bring the resulting histories back together before grouping them by what the next participant can tell. Even referrals from different senders may look alike. Require one choice per group for **that** participant. Check those choices together, including earlier commitments, shared workload and deadlines (§4.5). If the combined choices fail the agreed test, reconsider the earlier instructions and form the groups again. [How can participants choose separately?](https://fpf.tools/SYSE.53:4.5)

**Where could we recover the difference?** Take the cases that defeat the proposed answer, citation or move. Work back along the exchange. Could the source distinguish them? Look at what the source kept, what the transformation dropped and what the interface let this recipient see. Where a distinction was lost, try preserving it, deriving the required answer there or arranging a permitted lookup. Where it was never observed, [what could reveal it in time](https://fpf.tools/A.3.3.CC:4.3.1)? Compare a different handover or action. Repeat the choice with the revised information and the time and access still available. Even after a successful referral, can we establish who owed the action?

#### SIE.13:4.3 - Make the connections valid for this use

Before consuming a result, compare its subject and conditions with the operation that will use it. Match the relevant meaning, entity grain, configuration and applicable times, source and rule versions, authority, permitted loss and failure behavior. Can the earlier result support this decision? Check that it covers the required subject, property and conditions and that its use is permitted. What work did the order require? Its terms may allow credit for earlier work. To report that work as performed for this order, establish that it formed part of the job. A requirement to perform a new observation still calls for that work. [Is a fresh observation due?](#sie1351---connect-configured-product-meaning-to-inspection-evidence)

Check each connection on three grounds.

1. **What relation or claim is supported?** Identify the subject and the property each claim concerns. Establish agreement about the subject separately from agreement about its properties.
2. **What does that result permit here?** Identify the operation to which the relation applies. Try using the substitute when the source values agree on one property but differ on another. Check whether the recipient could still reach the required answer and present the required evidence. Establish which losses the terms permit.
3. **Can the required contributions hold together?** Trace any subject, event, time or edition used in more than one connection. Where two steps need the same assignment, make the choice once and carry it through both. Where a conversion suffices, establish what it preserves for the next operation. Try to complete the whole construction under those choices. Two local checks can each succeed by giving a shared input a different value.

When a connection fails, identify the premise that would have to change. Obtain a narrower warranted relation, a different mapping, an applicable source edition or an authorized change to the receiving contract. Preserve useful alternatives separately while their conditions differ. Do not combine one alternative's semantics with another's permissions or performance evidence.

Establish which version produced a stored result and which one interprets it now. For each combination, give the engineer choosing the components [the operations that still work and the conditions they require](https://fpf.tools/SYSE.53:4.2). Bring the combinations that can actually occur back to this comparison, including during an upgrade or rollback. [Could separate copies serve](https://fpf.tools/SYSE.53:4.3), or does a later operation need the very same state?

The connected explanation should make a resulting branch understandable. If a claim is non-comparable, show the distinction that prevents comparison. If an input is not retrieved, preserve that absence through the mapping and interface. A missing source becomes neither a zero value nor evidence against that source's claim.

#### SIE.13:4.4 - Choose and obtain the next missing result

Follow the dependencies back from what the recipient still needs to establish, show or do. Start with a known decisive constraint when it can exclude an option without further construction. For an operation that still lacks an input, trace what the recipient could establish or do if that input were available, even if the answer itself would stay the same. Prefer an obtainable result that resolves a consequential uncertainty or enables the next required operation at a justified cost.

Which alternatives does a restriction actually exclude? For each remaining one, identify the missing premise that could make its output unusable. If you cannot settle that premise, determine whether an independently supported part would still serve the receiver under the contract. [What can the buyer still obtain?](#sie1352---a-permitted-incomplete-provider-answer-under-a-shared-limit)

Perform or request the work that obtains the missing result. Show where the next operation would use the result and what it must distinguish or do there. Specify the available inputs. Work back from that use to what would demonstrate that the contribution suffices, and include any checks the order or applicable rule prescribes. Use the relevant SIE Method for semantic work and the practice that supplies the other work. Establish who can settle a definition or access condition and who can implement and test the chosen operation. Connect those results. If a participant is commissioned to develop a correspondence, give that participant the definitions, authority conditions and means needed to make the choice. If the correspondence is supplied and the participant is asked to apply it, judge the application against the supplied rule. When the order asks who made the choice, recover that decision from the work of the participant concerned.

On return, inspect the supplied result and its conditions against the dependent operation. A selected realization is not its implementation, and a specification is not evidence of that implementation's behavior. If the contribution is still absent, retain the precise blocker. If it supplies the needed result, reconnect it and determine what remains for the whole answer. Return the result as final when it settles the commissioned question. A result that enables the next step can be delivered immediately while the remaining promised output is still due.

For every necessary contribution, establish who can perform the work with the required access and means, and how the result will reach its consumer. If no one available can settle one of the required judgements, seek that capability or report exactly which part of the answer remains open.

#### SIE.13:4.5 - Compare the complete arrangement and its permitted branches

Use [SIE.8:4](#sie84---solution) to establish that a proposed realization can supply the accepted mapping behaviour. When a choice or comparative preference remains part of the commission, develop the alternatives needed to support it. Bring the semantic dependencies and the shared conditions into that comparison. Include required trace, failure and recovery behavior in the workload. Query permission, replication permission and disclosure permission remain separate inputs.

Test the combined demand against each applicable limit. When reusing approved information, check that the source editions and interpretations apply together. For a deadline, work forward from when the inputs become available and [back from when the receiver can still use the result](https://fpf.tools/C.27.RTA:4.4). Find a schedule in which each result can reach its user in time. If two windows touch, check which actions can occur at the common instant and in which order. Delivery before reading can work there. A required transfer that takes time needs room in the schedule. Which operations can [run together](https://fpf.tools/KCAE.COMPOSE:4.4)? For storage or access, check what the arrangement retains or makes accessible.

**When must we commit to a request?** Establish what consumes the allowance, in what units and over which window. Which differences will we know before that commitment? Keep the calls, trace, handovers and retries together for each possible course of events. Count each charge when the governing rule incurs it. A request we can cancel may still cost us its full charge.

Suppose a finite nonempty set of orders is still possible. Each order requires a fixed set of calls, all calls are available, each distinct call costs one unit and can serve all its uses. Other calls do no harm and the quota is the only limit. For a commitment to the whole set of calls before we know the order, take the union of the required sets. Omitting any member would defeat at least one order. Committing to the union serves whichever order arrives. If we can learn the order first, one set need cover only that order. Allow for the largest total charge over possible orders. In each case include the cost of learning which it is and count any shared calls once. If the signal reveals only part of the order, apply the union test within each group it leaves open.

When the service can answer an order in several ways, try one sufficient set of calls per order and take their union. Count the distinct calls and compare the total with the quota. To find the least count, establish that every way to serve each order contains at least one of its listed sets. Any adequate commitment then includes one of the unions. For finite lists, compare all the unions and take a smallest one. If an unlisted way could need fewer calls or share more of them, the minimum remains open. Some calls used to identify the order may also serve the answer. For a fixed enquiry, group histories by what the service can tell when choosing the remaining calls. Within each group try the same set of further calls across all its histories. In each history include the cost of the enquiry and account for every alternative, sharing a charge only for calls already paid for whose results can serve again. If the service knows which these are, add only the calls still needed for each union. Otherwise check that the chosen continuation supplies every required contribution in each history and take the largest total charge it can incur there. If no continuation works for the whole group, the enquiry cannot support the guarantee. Otherwise minimize this worst cost over the feasible continuations for the group. The largest of the group minima gives the allowance needed under these assumptions. Each group can occur, and the service can choose its continuation once it recognizes the group. If the enquiry is itself a choice, compare these guarantees before making it.

This calculation covers obtaining the contributions. Check separately what may be sent [before the distinction is known](#sie13421---who-can-act-if-the-answer-is-clear-but-the-match-is-uncertain). If extra calls can harm another use or replies determine the next request, compare complete permitted plans on the information available at each step. [Check when a larger allowance can help](#sie1352---a-permitted-incomplete-provider-answer-under-a-shared-limit).

Keep a common source or derivation visible when several contributions rely on it. Agreement among results that share a premise gives no independent corroboration of that premise. Use pairwise comparisons for a joint requirement when their conjunction establishes it.

**Is there a common time of applicability?** Suppose each of a finite nonempty family of editions applies on a single nonempty closed interval with finite endpoints on the same timeline. Take the latest start and the earliest end. A time belongs to every interval exactly when it lies between these bounds, including both. Pairwise overlap suffices because the interval giving the latest start and the one giving the earliest end must themselves meet. If one interval supplies both bounds, its own validity suffices for that comparison. A required duration must fit in the overlap. For arbitrary sets of permitted versions, establish a jointly allowed combination directly.

If the proposed whole fails, compare the continuations the contract permits. A narrower answer must retain the semantic premises, trace, access and interpretation required for that answer. An authorized contract change or a different realization can reopen the choice. Dropping a required provenance contribution or quietly redefining completeness cannot repair the same promise.

A decisive failure can exclude one way to deliver the requested result. To conclude that the result is impossible under the contract, account for every permitted way. One necessary condition can rule them all out, or different conditions can rule out different ways. A path with a missing assessment remains open unless the available grounds already decide it. Return any independently usable result at the scope its grounds support.

#### SIE.13:4.6 - Supply the interface and establish the bounded use result

For an interface-design order, use [SIE.9:4](#sie94---solution) to specify how the qualified meanings and branches will reach the receiver. Demonstrate how the specification supports the intended uses under its assumptions. Before excluding a different reply, check [what the recipient could do with it](#sie951---when-does-the-desk-need-the-certificate) even if it would tell them nothing new. For delivery of an operating interface, also obtain the implementation required by that design and its realization. Develop their specifications together where their dependencies require it; a changed semantic or service condition returns to the contribution that supplies it. To qualify its operation, establish that actual inputs and outputs follow the rules. Derive the interpretation from the reply, the receiver’s information and the agreed reading rules. If the claim concerns how receivers actually interpret replies, check the available evidence of their work (SIE.10). Depending on the use, the interface can be a query, service, exchange file or a documented human-facing view.

Use [SIE.10:4](#sie104---solution) to validate the claim now being made. For a positive whole-use or contract-permitted subset conclusion, supply matching evidence for every premise needed and for the joint conditions. Reuse evidence whose subjects, versions, use and conditions still fit. One failed necessary condition suffices to exclude a design for the affected use. After its repair, establish the other conditions before claiming success.

Return the answer, its disposition and its consequences for the receiver together. A qualified partial answer states what is covered and what remains unavailable. An unresolved answer states the missing result and the use it prevents. A stop identifies the obligation that failed and the change that could warrant reconsideration. Failure to supply required evidence can decide whether an action is allowed while leaving the property at issue open.

For a design, establish which choices the service may make and which it must leave to others. When reporting on an exchange, establish what the service was authorized to decide and what it actually did. It may supply a premise for a decision, make the decision by applying an agreed policy or transmit a choice made elsewhere. To attribute a choice, find who resolved the alternatives and on what authority. To establish performance, identify the required operation and obtain evidence that it took place. [What did the service contribute to the release decision?](#sie1351---connect-configured-product-meaning-to-inspection-evidence)

#### SIE.13:4.7 - Reopen changed reliance and reconnect the result

Retain the dependencies needed to recognize a change that can alter the answer. Include the source meaning or edition, identity and composition premises, mapping rule, access and resource conditions and receiving interpretation. Preserve them where their consumers can retrieve them.

When a premise changes, use [SIE.11:4](#sie114---solution) to find the affected uses. Which operations could still give the same result on the revised premises? For each one, would that result still mean the same thing to the recipient? Compare the effects of [a change of allowance](#sie1352---a-permitted-incomplete-provider-answer-under-a-shared-limit) and [a change of meaning](#sie1353---an-unchanged-field-with-a-changed-meaning) in the two worked cases. Obtain the contributions that must be revised or revalidated.

Bring each affected result back into the combination and repeat only the comparisons and use checks whose premises changed. Check the new whole's joint conditions. Include old and new versions that may operate together during the change. A local repair can also move demand to a shared limit. Where the set of consumers is unknown, keep that reach unresolved instead of treating the known consumers as exhaustive. Use SIE.12 only when participants that depend on shared modules need common maintenance and decision arrangements.

**The answer is unchanged. What do we have to obtain again?** Ask what the old source *established* and what it *ruled out* for each use. Include the scope of a search that found no exception. Apply the correction [wherever that premise mattered, all at once](https://fpf.tools/A.10.1:4.4). An alternative argument that relied on the same error cannot rescue the first. A correction may also admit matches that neither argument considered.

Try to keep the old answer on the revised evidence. Establish that at least one account fits all the revised premises. For each surviving argument, identify the accounts in which all its premises still hold. Check the remainder, including old accounts that lost their only support and newly admitted ones. A narrower justification can still suffice if other arguments cover the gap. If the correction changes what a recipient can tell, regroup the accounts even when the underlying events are unchanged.

Can a surviving account defeat the identification of a record, a permission or an outstanding duty while leaving the answer intact? [Compare the accounts again](#sie13421---who-can-act-if-the-answer-is-clear-but-the-match-is-uncertain) for each conclusion and choice at risk. If a recipient could still use an obsolete answer, identify who can correct or suspend it in time.

**What if an earlier attempt might still take effect?** Establish what the evidence tells you about the work already done and its effects. Keep every history that still fits. Could an earlier instruction still be in transit? In each history apply the terms in force at the relevant times. What has been discharged, what remains due and what would happen if the participant waited, tried again or took another permitted action? Follow the effects for every possible order of arrival, including simultaneous arrivals where they matter. Use the delivery, expiry and acceptance rules to find when each outstanding instruction could still take effect. At a cutoff, check which event takes precedence if the instruction arrives just as it expires or a withdrawal takes effect. Could a repeat go unrecognized or a withdrawn instruction take effect at any of those times? If no bound is known, a short quiet period alone cannot exclude later execution.

For a guarantee, group the histories by what the participant can tell in time. For each group [find one permitted move](#sie13421---who-can-act-if-the-answer-is-clear-but-the-match-is-uncertain) that works throughout the group, allowing for what earlier attempts may still do. Different groups may allow different moves. Repeat the test at each later choice using what the participant can tell then. Check that the resulting plan delivers the promised result and meets the outstanding obligations for this order. Include the [cost and time of the continuation](#sie1345---compare-the-complete-arrangement-and-its-permitted-branches). If no such move exists, find what would distinguish the cases in time or change the arrangement. A common move can settle how to proceed while leaving the past open.

If a correction affects a [target fraction](#sie1041---pattern-use-unfolding), recover the unit of the count. When the promise concerns orders, a second attempt on the same order gives no additional order. Recheck how many orders meet the terms and what anyone still owes for individual orders.

Whatever the target, if someone owes an account of what happened, obtain evidence of the actual performance and effect for that purpose. [Follow a withdrawn assertion](#sie1354---which-receipt-can-we-cite).

**Can we revise a list without reopening the source?** Check what the service undertook to supply and what it actually supplied. Compare the rules for the same population, date and identities. Check the old result against any corrections to the facts. A verified list of all and only the qualifying entries tells us that every omitted member failed the old rule. A service asked for just one match could have left out other qualifying entries. [What if several selection conditions changed?](https://fpf.tools/KCAE.CHANGE:4.6)

* Could an entry pass the new rule and fail the old one? If none could, the new list lies within the old complete one. Retest its entries if the available facts suffice. Otherwise seek the missing facts about those entries.
* Could an entry pass the old rule and fail the new one? If none could, every old match still qualifies. One may settle a request for a single match. To promise completeness, account for every possible addition too.
* If both changes are possible, examine both the entries at risk and the candidates previously left out. If identity, population or time has changed, first establish which comparisons still apply.

If permission has changed, separate a new delivery from [reliance on an earlier answer](https://fpf.tools/KCAE.CHANGE:4.5). Can we still supply the supported answer in the agreed form? Two jobs that were independent may now compete for the same record or depend on the same grant. Check what can hold for both together.

For each missing conclusion, try a surviving argument first. Otherwise [find what each alternative argument still needs](https://fpf.tools/B.5.RR:4.3.1). Ask the source that can settle the missing fact or supply the required evidence. The same evidence can support several decisions. Check the subjects, times and terms of joint use. Does anyone still owe a fresh observation or judgement? [Count one performance towards several tasks](https://fpf.tools/A.15.2:4.5) only if the applicable rule allows that combination and its conditions hold. If the rule is unknown, report what the evidence establishes and leave the credit open. Replace the failed explanation wherever an answer or action still relies on it, even if the recommendation stands. If the evidence corrects what we know about an earlier obligation, use the terms that applied then. Establish separately whether anyone has changed those terms and when that change took effect.

#### SIE.13:4.8 - Keep the result inspectable

The result must let the receiver recover the answer and its allowed use, the relied-on semantic contributions, their operative connections, the realization and interface supplied, and the evidence for the returned disposition. Keep material missing contributions and change conditions visible. The [package anatomy](#siereference13---package-anatomy-and-direct-result-relations) locates the supplying results. Reuse it where it already serves the receiver.

Let the user trace a returned result to the terms, transformation and source material and from a changed premise to the outputs it affects. Choose links or maintained specifications and implementation evidence according to what the user must be able to check.

For a design commission, identify which parts and relations the engineer chose and the constraints supplied by the contract or source owners. Show why the chosen construction satisfies the intended uses. One feasible construction can meet an order for a design. A claim that it is preferable requires grounds about the alternatives that could affect that choice. A correct answer obtained through an existing mapping can complete an order for one query. To report an actual delivery, establish that the specified material reached the recipient. Connect it to a particular request when the claim concerns the response to that request.

### SIE.13:5 - Archetypal Grounding

#### SIE.13:5.1 - Connect configured product meaning to inspection evidence

A quality engineer needs the QIF inspection plan and observations concerning AP242 feature `F17` in released configuration `R` at effectivity `E`. The constructed contract in [SIE.1:5](#sie15---archetypal-grounding---ap242qif-configuration-query) permits qualified rows with separately visible unresolved local-extension and unknown-unit branches. It retains the 24-hour observation window and two-second response limit. These are stipulated receiving conditions, not properties guaranteed by either standard.

Suppose the source owners have supplied applicable product and inspection definitions, and an available model can distinguish a configured feature, an inspection characteristic, a plan and an observation. A proposed mapping equates characteristic `C17` with product feature `F17`. Executing that mapping faster would not supply the requested meaning. The next useful contribution is the relation judgement, not another platform trial. Under [§4.4](#sie1344---choose-and-obtain-the-next-missing-result), the domain owner can settle the source definition. A developer who can parse and query both files may still need someone qualified to establish feature identity across configurations.

SIE.4 establishes that `C17` concerns a feature. The characteristic and feature are different things. The proposed connection also relies on a QIF feature description and the AP242 feature description concerning the same feature at `R/E`. SIE.5 supplies that separate identity premise from the applicable source evidence. If this required identity cannot be established, withhold the dependent inspection answer. A similar label or an observation for another configuration cannot fill the gap. A broader link could help a reader find the descriptions. It would still leave the answer about this configuration open ([§4.3](#sie1343---make-the-connections-valid-for-this-use)).

The claim composition can now retain the product-definition and plan-applicability claims with their owners, and attach the qualified observation to the configured feature. SIE.7 specifies the selection by `R/E`, the warranted characteristic relation, unit conversion, trace and error branches. The mapping may expose an observation in a requested unit. It does not thereby decide that the product conforms. The engineer can follow the query row back to the selection, correspondence and source definitions. An earlier inspection can supply evidence if it covers the required feature, property, configuration and time and the use is permitted. It cannot fulfil an order to perform a fresh inspection.

Suppose the implementer supplies a hybrid arrangement chosen for this inspection query using SIE.8. Establish for that implementation how it answers the required query, meets the observation-age and response conditions and handles the required negative branches. An existing, applicable conformance argument or suitable test results may supply those grounds. Obtain a new test where an open question needs it or the contract requires its performance. SIE.9’s receiving view keeps an unknown unit visible even when provenance is missing. SIE.10 checks those behaviours and their semantic premises against the contract. Missing provenance still needs its own disposition (SIE.10). The engineer prepares the evidence return. The release authority decides on release ([§4.1](#sie1341---establish-what-would-let-the-receiver-continue)). If a required record is absent and the policy makes it a condition of release, the authority can withhold release on that ground. Whether the feature conforms may still be unknown ([§4.6](#sie1346---supply-the-interface-and-establish-the-bounded-use-result)).

The complete construction changed two connected operations: it replaced an invalid equality with a warranted relation and required a distinct feature-identity contribution before the join. Check that each accepted observation concerns the requested feature at `R/E` under the applicable assignment. For the receiving test in SIE.10 §5.1, keep the query fixed. Can the engineer submit the matching evidence for `R`? What stops a result from an obsolete revision with the same label and value from counting?

Now let the released configuration change to `R2`. SIE.11 follows the change to the feature identity, plan applicability, selection rule and dependent query evidence. An unchanged unit-conversion rule can retain its qualification. The new configured answer remains unavailable until its affected premises and receiving behavior are supplied. The earlier answer can remain a qualified answer about `R`. Revisit the [dependencies of that decision](#sie1347---reopen-changed-reliance-and-reconnect-the-result).

#### SIE.13:5.2 - A permitted incomplete provider answer under a shared limit

A purchasing receiver needs attributed availability claims from providers A and B. A means “on hand”. B means “available to promise”. The receiving contract permits an explicitly incomplete answer and does not permit treating the quantities as one interchangeable measure. Assume their required meanings, models and composition rules are already qualified. If instead the definitions are still open, ask the source owners what each quantity counts and at what time. Withhold any comparison that depends on an unsettled definition. Which separately attributed claims would remain useful under the contract? Return now to the agreed definitions.

Replication is prohibited, so SIE.8 rejects a copied store without building one. Live retrieval and immediate presentation are permitted. For the constructed arrangement, the platform owner confirms the allowance and the implementer establishes which calls the service must make. A needs four requests, B needs four, and the source and rule trace needs three. All distinct requests consume one gateway allowance of ten in the same window. The trace is required even for a partial answer. No requests are shared or counted twice. The contract accepts neither a copied cache nor deferral to another window.

The full result needs at least `4 + 4 + 3 = 11` requests before retries. Each pair fits, but the combination does not. The semantic premises can remain correct while this realization fails to supply the complete answer. More correspondence checking cannot remove that resource conflict.

An A-only answer requires `4 + 3 = 7` requests before retries. It is a candidate permitted continuation, not yet a positive use conclusion. The implementation must preserve the required trace and the agreed response, freshness and failure behavior. Retries consume the same allowance. The interface must say, for example, `A: 12 on hand at T; B: not retrieved under the request limit`, with the required attribution and trace. It must not say `21 available`, `B: 0`, or “complete provider comparison”.

If matching implementation and use evidence establishes those remaining obligations, SIE.10 can qualify the A-only branch. The receiver then decides what action an incomplete answer permits. If both providers instead become mandatory, the same seven-request branch no longer answers the contract. Return the stop and the needed change. Can the access owner change the allowance? Can the implementer demonstrate a reduction that preserves the meanings and trace? See [§4.5](#sie1345---compare-the-complete-arrangement-and-its-permitted-branches).

**Can we afford to learn which provider matters?** Suppose instead that the buyer needs the claim from the provider named on an order. Either provider may be named. We may supply both claims but must include the one for the named provider. Keep the same request costs. When do we spend the allowance?

* Suppose the service must commit to all retrieval requests before it can tell which provider the order names. Each commitment consumes a request even if the claim goes unused. To cover both possibilities it must commit to both sets of four. With the trace that takes at least eleven requests before retries.
* Suppose the service can connect to both providers at no charge and commit to retrieval after reading the name on the order. A single set of four and the three for the trace now take seven requests before retries. If learning the name itself costs one reliable, permitted request, allow `1 + 4 + 3 = 8`, provided the trace covers that lookup too.
* What if we also have to choose one disclosure before learning the name and cannot disclose both claims together? Each claim is required in one case. No permitted list covers both cases, even with twelve requests. Would the service be allowed to retrieve both claims now and wait for the name before releasing just one?

Could the lookup itself pay for part of the answer? Suppose the name comes on a request that also supplies one of the four required contributions from A, usable under the same terms. If A is named, pay for the lookup, three more calls and the trace. If B is named, pay for the lookup, all four calls for B and the trace. We still need room for eight. To compare with a different way of retrieving A, charge only for what remains to obtain after the lookup ([§4.5](#sie1345---compare-the-complete-arrangement-and-its-permitted-branches)).

Now vary the terms of disclosure at twelve requests. Return to separate calls for each contribution. The only entries are the two separate claims and a fixed note explaining why the quantities measure different things and cannot be added. Each takes one place. Both claims may go together exactly when the note accompanies them. Either claim may go alone if it covers the order. The sender still has to choose the list before learning the name. Without the note, neither singleton covers both orders and the pair is forbidden. Suppose the note is already available, requires no extra request and may accompany the pair under either order. With space for three entries we can send all three. With space for two no list can meet both orders. Every such list would have to contain both claims and therefore the note too ([§4.2.1](#sie13421---who-can-act-if-the-answer-is-clear-but-the-match-is-uncertain)).

**What if the buyer changes the question?** Return to the allowance of ten requests and the seven used for A and the trace. The buyer might now ask only whether A had at least eight free at T under the stock rule in SIE.6:5. With twelve on hand, it suffices to establish whether at most four of those twelve units were reserved at T. Can the service obtain that answer, keep the readings consistent at T and cover any extra trace and retries within the three remaining requests? Determine the cost from the permitted operations. A yes or no answer can take several requests. Even a successful check for A would leave B's quantity missing from the original comparison.

For the original two-provider question, if the allowance changes from ten to twelve, the full arrangement becomes possible on the stated minimum request count, but its retry and other service conditions still need comparison. Reuse unchanged semantic premises. Reopen the affected realization and receiving-use evidence. These numbers are construction assumptions, not measured provider performance. Return to [§4.7](#sie1347---reopen-changed-reliance-and-reconnect-the-result).

#### SIE.13:5.3 - An unchanged field with a changed meaning

In this case, B’s `available` field reports a commitment to supply this buyer now. The interface was qualified on that basis. B changes the definition to include quantities it has committed to supply to this buyer at any time within seven days. The JSON field and numeric type stay the same. A parser test can still pass.

SIE.11 traces the relied-on meaning to the composition, mapping and receiving interpretation. The buyer needs to know how many units B has undertaken to supply now. Try two schedules for this buyer. Seven units may be due now, or two now and five later today. Both give seven for the week, even for the day. To establish how many are due now, obtain the quantities and the times agreed for delivery or an equivalent breakdown. If the evidence falls short, mark the figures as non-comparable or give a partial answer where the terms allow. Otherwise withhold the unsupported figure. For planning, check whose deliveries the figure covers, whether its horizon matches the receiver’s question and how the interface conveys both. A seven-day total may settle a question about the full week while leaving the amount due on a particular day open. Source identifiers and unrelated product descriptions need not be reconstructed merely because this claim changed.

Reconnecting the repaired meaning to its uses in [§4.7](#sie1347---reopen-changed-reliance-and-reconnect-the-result) can change the purchasing decision even though the parser and the product descriptions remain usable. An order sent by a service could still convey the buyer’s choice. Find who made that choice before attributing it to the service. If the question is just whether the new field still identifies what B owes this buyer now, the two schedules settle it. That answer needs no change to the interface.

#### SIE.13:5.4 - Which receipt can we cite?

A warehouse desk must tell a buyer how many pallets from an order have a standing report of receipt. It must also cite one such report. Can the desk do both from the same export?

In this constructed case, a packing list assigns two of three pallets to the order. A warehouse register ties each of three receiving reports A, B and C to a different pallet. A separate reconciliation, available to the desk, confirms the one-to-one assignment without revealing which report goes with which pallet. At noon the warehouse export shows all three reports as standing. A report stands for this query if the warehouse has issued it and has yet to declare it erroneous. The export omits the links to the packing list. The warehouse can still read those links. No other evidence at the desk narrows the match. Any two of A, B and C could belong to the order.

The desk can report two. Each possible match gives two standing reports for the order, yet AB leaves out C, AC leaves out B and BC leaves out A. [No single citation works throughout](#sie13421---who-can-act-if-the-answer-is-clear-but-the-match-is-uncertain).

Suppose the warehouse is authorized to answer one question and will give the desk a reliable yes or no before the deadline. The buyer accepts a citation that the desk can justify by elimination. Try asking whether A concerns this order. [Check that the desk can cite a report whichever answer arrives](https://fpf.tools/KCAE.COMPOSE:5.1). A yes lets the desk cite A but leaves the other report open. A no identifies BC. The warehouse could instead send one qualifying report directly if authorized to select and disclose it. Neither response by itself establishes the buyer’s acceptance of the goods.

**A correction arrives.** Consider the same export before the desk asks its question. In this exchange the warehouse uses [GS1 EPCIS §7.4.1.2](https://ref.gs1.org/standards/epcis/2.0.1/#page=76). At 13:00 it declares A erroneous. The declaration repeats the original event’s non-null identifier and event time. Its `declarationTime` tells us when the warehouse declared the earlier assertions erroneous. The original remains in the repository. Suppose there is no replacement report. The independent pallet assignments still hold.

At 14:00 the desk asks for standing reports again. It can obtain the declaration, which identifies report A, and knows that B and C still stand. A view that keeps the first row per event identifier can still show three receipts. [Check the extraction](#sie741---pattern-use-unfolding) against both histories, with and without the declaration. Retain both entries and apply the declaration when deciding which assertions still stand. A scan for recent event times alone could miss the change. Check that the correction reaches stored views and their users before they rely on them.

With A withdrawn, AB leaves B, AC leaves C and BC leaves both. At least one report still stands for the order. The exact number is open. Asking whether A concerns a pallet on the order can now leave the citation open. A yes leaves B or C. Ask the same question about B instead. A yes permits B and a no forces AC, so cite C. Can we give both the count and a citation? B alone and C alone require different citations. Both together require a different count. These three cases need at least three distinguishable answers, so one yes or no cannot do both jobs. With permission for a second question, ask first whether A concerns the order. A no leaves BC. After a yes, ask whether B concerns the order to distinguish B alone from C alone. [Changing the evidence changes which question to ask](#sie1347---reopen-changed-reliance-and-reconnect-the-result).

**May the buyer repeat the dispatch instruction?** For this decision suppose the desk obtains the missing link. A concerns the first pallet on the order. Its withdrawal leaves open whether that pallet ever arrived. Distinguish dispatch, physical receipt, its recording and acceptance. What does the buyer need now?

Suppose the buyer needs exactly one dispatch for this order line by 15:00 and may repeat the instruction. At 14:00 the supplier may already have shipped or the original instruction may still be in transit. The buyer cannot tell which in time. Either copy can take effect up to 16:00. The buyer has a second channel that will deliver the repeat to the supplier by 14:30.

Both attempts carry the buyer’s request number 47 for that line and quantity. Suppose the supplier recognizes this buyer and request across both channels, ships by 15:00 on the first instruction received by 14:30 and prevents a second dispatch for that request through 16:00. If the supplier has shipped, repeating the instruction adds no dispatch. Otherwise whichever copy arrives first secures the dispatch and the other adds none. The buyer can [repeat the instruction](https://fpf.tools/KCAE.COMPOSE:5). A separate enquiry into which attempt led to shipment still needs evidence.

Now let the supplier forget the request at 15:00 and accept later copies as new. The repeat could secure shipment by 15:00 and the original could arrive at 15:30, causing a second dispatch. Removing duplicate receipts would be too late. Can the supplier extend protection or reject the late original? [What must the parties undertake?](https://fpf.tools/A.6.C:4.3.1)

### SIE.13:6 - Bias-Annotation

A common schema, a merged key, a populated store or a completed query can look like completion while hiding a changed meaning or an unsupported use. Compare the resulting claim with the receiver's question and, where rival interpretations remain plausible, look for a case that would separate them.

Follow the same reply into each recipient’s work. Compare what each can establish or do in time, what evidence each needs and what the combined replies could disclose about others. A reply that serves one recipient can defeat another’s use. Establish who can settle the source meanings, permit disclosure and accept a loss for each use. A contract change can justify a narrower answer only through the applicable agreement; the integrator's preference for an easier result does not change that agreement.

Retain a dependency or distinction because it changes construction, interpretation, reliance or return after change. Reuse adequate explanations and evidence.

### SIE.13:7 - Conformance Checklist

Recognize this problem when the receiver still cannot obtain an answer from otherwise useful local contributions. Check the claimed answer under the conditions of its intended use. A claim about a deployed service or a change in user performance requires evidence of that service or change.

- The receiving continuation and its acceptable answer branches are explicit; an adequate supplied contract is reused.
- Each required answer claim can be followed to its semantic premises and the operations that produce it.
- For each operation, the input results warrant their use in that operation for the subjects and conditions in question. Correspondence, identity and claim composition have distinct roles.
- The grounds cover the accounts still possible for the answer. Where a particular citation, disclosure or action is due, the participant can choose it on the evidence available in time. Where a target success rate applies, performance is assessed across the specified population. Each request is checked separately against the terms that apply to it even if the request does not count as a success. The participants’ choices work together. After a correction, the proposed continuation accounts for effects already incurred and attempts still in flight. If the task also calls for a history of what happened, give the evidence for it or say what remains open.
- The next missing result is chosen for what it lets the recipient establish, show or do, with an obtainable supplier or an explicit blocker.
- To conclude that the complete arrangement can serve its intended use, establish joint feasibility under the relevant shared limits, permissions, trace and failure conditions. For a negative conclusion, show which required use cannot be provided and what that excludes: the proposed arrangement, its guarantee under permitted choices, or every available arrangement. When local or pairwise results supply the answer, establish the conditions that carry them to the whole.
- The supplied interface preserves the qualified meanings, material absence and conflict branches, and the receiver's required interpretation.
- A positive use claim has evidence for every load-bearing premise and joint condition within its scope. A negative conclusion states the obligation it defeats and the reach left unexamined.
- A useful intermediate return identifies the promised work still due. A final partial answer has the agreed scope and retains the premises needed at that scope. A changed premise reopens its dependent contributions and uses while adequate unaffected results remain reusable.
- The result returns to the receiving owner without claiming that semantic integration grants downstream decision authority.

### SIE.13:8 - Common Anti-Patterns and How to Avoid Them

| Anti-pattern | Why it changes the result | Repair |
| --- | --- | --- |
| Twelve completed boxes | Independently completed contributions may use incompatible premises, while some boxes may be unnecessary. | Work from the answer's dependencies and inspect the connections the answer uses. |
| One common field means one common quantity | The carrier hides different source meanings or horizons. | Retain source-qualified meanings and qualify the permitted composition. |
| A design stands in for its supplied result | A decision or specification can exist before the required behavior has been implemented. | Obtain the implementation and matching behavior evidence, or keep that gap explicit. |
| Every pair fits, so the whole fits | Pairs can each fit while the whole exceeds a shared limit or needs conditions that cannot all hold together. | Compare the required contributions together under the same use and resource conditions. |
| Quiet partial success | Omitted sources or provenance make the response look more complete or better supported than it is. | Return only a contract-permitted subset, with its excluded branches and required trace. |
| Start everything again after a change | Unaffected meanings and evidence are discarded while the use that depends on the changed premise may still be overlooked. | Trace changed reliance through SIE.11 and reconnect the affected results. |

### SIE.13:9 - Consequences

The practitioner can explain why the available contributions do or do not supply the receiving answer, choose the next useful work and return a supported branch. Source owners and implementers receive a concrete missing result rather than an undifferentiated request to “finish integration”. A later change can return to the contribution that matters.

The cost is maintaining enough dependency and condition information to support those choices. The Method is excessive when a supplied local result already finishes the question. The work grows with the dependencies that can change the receiving result. It supplies a way to construct and qualify an integration; obtaining inaccessible meanings, rights, implementation capability or authoritative decisions remains contingent on their suppliers.

### SIE.13:10 - Architectural Rationale

The whole is organized around the receiving claim because that claim determines which distinctions and contributions are necessary. A list of source fields cannot determine permissible loss; a storage choice cannot determine identity; and a passed local test cannot determine whether another result may consume the tested premise.

Working backward exposes required contributions. Working forward checks whether those contributions yield the promised answer. Comparing their connections and shared conditions closes the gap between individual adequacy and whole use. Selecting the next missing result keeps that construction practicable when only part of the answer is unsettled.

The distinct local Methods remain useful: SIE.1 bounds the use; SIE.2–SIE.7 supply semantic and executable premises; SIE.8 chooses realization; SIE.9 supplies the interface; SIE.10 qualifies its use; SIE.11 follows change; SIE.12 helps participants decide who may change or release the shared modules they depend on and how to maintain them. Their actions can constitute parts of this construction when needed. None must be performed anew merely because it has a PatternID.

A linear project plan may organize one implementation, but it cannot replace these dependency and qualification judgements. A small integration can make the same connections through a short contract, qualified mapping and receiving test.

### SIE.13:11 - SoTA-Echoing

The selected practice combines the use-led semantic construction developed in SIE.2–SIE.7 with realization, receiver interpretation and affected-use qualification. SIE.3 supplies model reuse or development where a distinction is missing; SIE.13 adds no requirement to develop an ontology or materialize a knowledge graph. The domain sources and their transfer limits remain in those supplying Methods.

One practical alternative is to fix a shared model and source set, complete their mappings and service, then validate the receiving query. This can support reuse across several consumers and provide a workable project plan when the shared meanings, applicability and joint conditions are settled. Compare it with the present construction at the same receiving question and available resources. In §5.1 the model is already adequate, but the correspondence and identity connection is still missing. In §5.2 completing the two-source implementation cannot overcome the ten-request allowance; a permitted partial branch can supply a useful answer. If both sources are mandatory, neither arrangement delivers without another contribution or changed condition.

**Adopt** sufficient shared models, mappings and implementation plans. **Reject** making their complete construction a prerequisite for every local answer. When an already qualified service answers the present question under unchanged conditions, reuse it directly. When its meanings, permissions or receiving branches change, obtain and reconnect the affected contribution.

[W3C Data on the Web Best Practices](https://www.w3.org/TR/dwbp/) guides the choice of formalization (BP16), provenance (BP5), version history (BP8) and API compatibility (BP26). **Adapt** these practices to the receiving use. In §5.4 the interface can keep its format and still lose the effect of a correction. [GS1 EPCIS §7.4.1.2](https://ref.gs1.org/standards/epcis/2.0.1/#page=76) supplies the semantics of the declaration. The warehouse’s coverage, the surviving pallet assignments and the buyer’s terms require separate grounds.

**Wait for confirmation or repeat the request?** If confirmation will settle what remains due in time, waiting can spare a second call. A negative check can miss an instruction still in transit. [*Making retries safe with idempotent APIs* in the Amazon Builders’ Library](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/) treats caller identifiers, late arrivals and changes of intent. Adapt those questions to the effect at stake in §4.7. [HTTP idempotence](https://www.rfc-editor.org/rfc/rfc9110.html#section-9.2.2) concerns the intended effect on the server. In §5.4 check the supplier’s dispatch operation and the delivery deadline as well. Keeping enough history to recognize a repeat incurs a cost and requires permission.

[Bienvenu, Bourgaux and Goasdoué, *Explaining Inconsistency-Tolerant Query Answering over Description Logic Knowledge Bases* (AAAI 2016), definitions 1–2](https://cdn.aaai.org/ojs/10092/10092-13-13620-1-2-20201228.pdf), distinguish an explanation present in every repair of a knowledge base from a family of explanations covering all repairs. See also [Bourgaux, §4.1](https://doi.org/10.4230/OASIcs.RW.2024/2025.5) on asking a query in every repair or on the facts they share. In §4.2.1 we use the distinction between common grounds and coverage by cases. The cases here come from the source meanings, constraints and possible matches. We may need all the records, with no deletion at all. The receiver's terms determine what counts as evidence for the intended action.

**Choose where to resolve the uncertainty.** With stable definitions and repeated exchanges, investing in shared design, matching across versions and validation can save repeated interpretation. [Qiang’s ontology interoperability proposal, §4](https://arxiv.org/html/2507.12311v17) connects those activities. Keep a qualified alignment where it applies. It can settle the meaning of a receiving event and still leave its pallet unknown. For one citation in §5.4 a single enquiry suffices. Repeated demands for the complete list can justify retaining the links instead, where permitted.

**When is it worth waiting?** [Bertsimas and de Ruiter, §2.1](https://doi.org/10.1287/ijoc.2016.0689) distinguish decisions made before uncertainty resolves from those made afterwards. Adapt the timing distinction in §4.5. Here a reply may distinguish only some orders. We derive the request allowance from the calls each order needs and the calls they can share. Compare committing early with paying to learn more before retrieval (§5.2). Neither calculation settles what can be disclosed. Use [A.6.RO §4.2](https://fpf.tools/A.6.RO:4.2) to test the reporting terms and [§4.2.1](#sie13421---who-can-act-if-the-answer-is-clear-but-the-match-is-uncertain) to construct a permitted reply.

Compare a graph or copied-store realization with live or hybrid access at the same receiving claim, semantic obligations, trace and service conditions through SIE.8. A store may support repeated queries; a live arrangement may preserve access to rapidly changing source-owned claims or avoid prohibited copying. **Reject** choosing either by technical preference alone. In §5.2 the permission excludes copying and the joint request demand changes the permitted answer.

The trade-off is explicit connection work where local results do not yet support the receiving answer, in exchange for avoiding both silent composition assumptions and an obligatory full lifecycle. Reopen that choice when an adequate supplied arrangement makes the work redundant, a new dependency defeats the current construction, or actual use shows that its coordination burden exceeds what the receiving question warrants.

### SIE.13:12 - Relations

- [SIE.Reference:4–6](#siereference4---the-first-whole-result) explains the whole result and combined arrangement; [SIE.Reference:13–14](#siereference13---package-anatomy-and-direct-result-relations) locates its supplying results and local entries.
- SIE.1–SIE.7 supply the contract and semantic contributions under the conditions in §4.2. They remain directly usable for their own questions.
- SIE.8 helps select the realization. Use SIE.9 to supply the receiving interface, obtaining the required implementations from their suppliers.
- SIE.10 supplies bounded use validation. SIE.11 supplies affected-use returns after change; use SIE.12 when participants depend on shared modules and need arrangements for maintaining them.
- FPF C.39 supplies general construction of a way to obtain a result; B.1.5 distinguishes Method composition, and B.1.5.EW distinguishes constituent performance in ongoing work. SIE.13 supplies the semantic-integration content of those connections.
- Systems Engineering, Data Engineering, domain and source owners, and receiving decision owners retain the non-SIE results and authorities identified in [SIE.Reference:16](#siereference16---fpf-neighboring-practice-and-authority-boundaries).

### SIE.13:End


# Cross-Pattern Application

The applications below show different uses of the repertoire. [SIE.13](#sie13---construct-a-semantic-integration-for-a-named-receiving-use) supplies the whole-construction Method; its [grounding](#sie135---archetypal-grounding) follows the missing contributions and changed conditions through to a receiving result. Individual Methods remain sufficient for their local questions.



## SIE.Application:1 - APP-SIE-01 - AP242 and QIF product-lifecycle query

A quality engineer asks: “For released product-definition revision and configuration `R`, which QIF inspection plan and result concern feature `F` at effectivity `E`?” The AP242 and QIF sources use different models and identifiers. The integration team connects their qualified claims. For this project the designated configuration authority determines release and effectivity, and the designated quality authority decides inspection acceptance.

The application uses the repertoire as follows:

| Contribution | Constructed application result |
| --- | --- |
| `SIE.1` | The constructed contract in SIE.1:5 names the engineer, workflow, answer columns and effectivity. It supplies the 24-hour QIF observation window and two-second response limit and permits qualified evidence with separately visible unresolved local-extension and unknown-unit branches. Authority, negative cases and stops remain explicit. |
| `SIE.2` | A source inventory records AP242:2025 edition 4 at stage 90.92, “to be revised”, the applicable QIF edition, source models, identifiers, configuration/effectivity meanings, owners, and unresolved local extensions. |
| `SIE.3`, when needed | Check that the model distinguishes what is prescribed for the feature and its inspection, the plan and observations of the configured feature. Can it represent a plan with no inspection yet or an observation of a different configuration without reporting a result for this one? Extend or replace the model if needed. |
| `SIE.4` | Correspondence rows distinguish product feature, inspection characteristic, plan applicability, configuration, and result relations; unsupported equivalence and incompatible-feature rows remain explicit. |
| `SIE.5` | Establish that the QIF feature reference and the AP242 feature description designate the same feature at the required revision, configuration and effectivity. Retain each identifier with its issuer and assignment context. The plan separately assigns the inspection characteristic to that feature. |
| `SIE.6` | AP242 definition/effectivity claims and QIF plan/result claims are composed with source, interval, authority, and conflict branches preserved. |
| `SIE.7` | Executable rules select the released configuration, map accepted endpoint relations, preserve identifiers, reject unsupported joins, and trace every output row to its premises. |
| `SIE.8` | A virtual or hybrid realization is selected against freshness, access, latency, provenance, and recovery. |
| `SIE.9` | The receiving interface returns matched, unmatched, incompatible, stale, and source-error branches with their interpretations and provenance. |
| `SIE.10` | Layered tests cover carrier/schema, source semantics, correspondence, identity/effectivity, composition, transformations, provenance/currentness, quality, and the representative query. SIE.10:5.1 applies the stated freshness, response and partial-answer criteria while keeping excluded branches visible. |

The package returns the qualified rows, identifies unmatched or incompatible results and reports the unresolved local-extension and unknown-unit branches the quality engineer agreed to receive separately. For two identified objects, an incomplete plan can leave their assignment open. If the order needs that assignment, obtain the applicable plan or report the missing answer. Issuing an incomplete set in its place requires the recipient’s agreement. A complete plan can establish that no assignment was made at that revision. Hold a join open when interpretations consistent with the records differ on the required result. When at least one interpretation fits and they all give the same result, return it with its attribution limit. If the governing records contradict one another, resolve the conflict or establish the answer independently. A missing required edition or failed query limits the answer that depends on it. Give the evidence to the party assigned the configuration, release or inspection decision it supports. Apply the relevant systems-engineering method under that party’s mandate. An effective decision already covering the case can be used directly.



## SIE.Application:2 - APP-SIE-02 - Semiconductor identity and traceability

A recall-triage query crosses SEMI device/substrate identifiers, GS1 events, supplier identifiers, and enterprise master data. The package preserves wafer, die, device, package, lot, and event grains. `SIE.5` records same, different, part, version, variant, alternate, or unresolved dispositions with each scheme and issuer. `SIE.6` retains event time, source authority, contradictory events, and absent links. `SIE.10` tests positive, reused-identifier, split/merge, contradictory-event, and missing-link cases.

A packaging event can trace a constituent die to a serialized device and thence to its lot. Preserve the wafer coordinate and the device serial with the relations they record. If both entries designate the very same unit under their source rules, retain both identifiers for that common referent. If the package code was reused, compare the event time with each assignment period. In this case the missing dates leave the exact history open (SIE.5 §5). Establish that at least one history fits the accepted events. If every such history leads to the same lot, the interface can return that lot. Conflicting mandatory records that fit no history establish a conflict. Histories leading to different lots leave the exact lot open. They can still settle whether the device belongs to an affected lot if they all give the same answer to that question. Apply the recipient’s disclosure limits in each return. MDM and domain stewards retain authoritative identity and value decisions; quality, safety, and recall authorities retain action.



## SIE.Application:3 - APP-SIE-03 - End-to-end quality and provenance

A data pipeline is syntactically healthy, yet an analytic may be unsafe because a source version is stale, a unit conversion is wrong, a default hides absence, a mapping omits one category, or derivation is missing. The contract selects only quality dimensions and thresholds that can change this use. The source manifest and mapping specification expose versions, units, defaults, error branches, and provenance. The claim composition keeps governed inputs and contradictions visible. Validation can return a usable subset, an explicit failure, or an unresolved measurement need.

A mapping that returns 1 millimetre for an input of 1 metre fails the required conversion to 1000 millimetres. That probe can finish a bounded failure; unrelated layers remain unexamined. Conversely, an unchanged JSON field can carry a new future-horizon meaning while the receiver still reads “available now”. Its structural pass cannot preserve the earlier use claim.

For a positive whole-use or permitted subset result, SIE.10 covers every load-bearing premise, using matching existing evidence where available. Apply the agreed reading rules to the time covered by the quantity. If they let the receiver count a unit as available now when the source warrants only future availability, the interface fails that use. To establish how the receiver actually read the field, look for evidence from that use. Pipeline defects return to Data Engineering, mapping defects to SIE.7, and source defects to their owners. A quality vocabulary or process certificate cannot supply missing evidence for the receiving claim.



## SIE.Application:4 - APP-SIE-04 - High-change provider availability without a materialized graph

Two providers expose current availability through governed APIs. One field means “on hand”; the other means “available to promise”. Neither permits replication. The contract requires a purchasing comparison with timestamps and explicit incomplete results. `SIE.4` keeps the meanings distinct and accepts only narrower qualified relations. `SIE.6` composes rows where supported and returns non-comparability otherwise. `SIE.8` excludes copying the restricted values. For this order suppose the live sources for both metadata and values can meet the buyer’s deadline, trace and failure conditions. Query-time mapping is then one workable choice. In the variation in SIE.8:5 the live metadata source is unavailable throughout the decision window, and a permitted current copy enables a hybrid. The excluded copying alternative needs no implementation, recovery, or exit design. The interface exposes timeouts, source errors, timestamps, and incompatible rows.

This comparison supplies the buyer with qualified source reports. To name a supplier for an immediate quantity, check its reservation terms and fulfilment horizon. A timely qualifying offer can settle a request for one supplier while the other provider's status is open. A comparison required to cover both keeps the missing provider visible.

SIE.3 can finish by reusing a model that distinguishes the two quantities, their attribution, unit, time, and horizon. If a provider later changes its promise horizon, SIE.11 finds which mappings and receiving interpretations depend on that meaning; unaffected product descriptions can retain their qualification. If the buyer has authorized an automatic response to incomplete or non-comparable results, the purchasing application can carry it out. A choice reserved to the buyer returns to the buyer with the qualified reports.



## SIE.Application:5 - APP-SIE-05 - A Modular Equipment-Classification Commons

Two manufacturers and a service partner share equipment classes to interpret service observations. Local modules retain product-specific distinctions; qualified correspondences state how they relate to the shared core. SIE.12 identifies the participants using the shared classes, module scope, dependencies, content and release rights, and contact.

A proposal changes a shared class's criterion from equipment with a replaceable drive to equipment serviced through a replaceable drive module. Examples show which equipment changes classification. The authorized maintainers decide the shared content; the community's identification rules keep the earlier and replacement meanings recoverable. In the worked disposition, the earlier `equip:DriveReplaceable` class keeps its meaning and the new `equip:DriveModuleServiceable` class receives a distinct identifier. SIE.11 follows the change to affected service queries and local correspondences. The service partner's module-planning query adopts the new class: equipment X with only a separately replaceable drive is excluded, while equipment Y with the supported drive-module service arrangement is included. Manufacturer A retains its spare-drive query and matching evidence under the earlier class. The identified release keeps both meanings recoverable and supplies the migration and notice those users need; these two results do not establish every user's migration.

The contact communicates and routes questions. Source owners retain their product descriptions; consumers decide whether a module edition supports their use. Incompatible local criteria can remain in scoped modules with supported correspondences. A pair that needs only one availability interface can finish its model and interface agreement without creating this commons.

## SIE.Application:End


# Semantic Integration Engineering Principles Framework Sources and Edition Notes

## SIE.Sources:1 - Source use and currentness

Each pattern explains which action a source informs, the qualifications on that use and the limits of the source’s authority.

| Source family | Contribution used here | Qualification and reopen |
| --- | --- | --- |
| Current FPF | source-local meaning, episteme identity, direct Bridge truth, bounded representation use, claim/provenance reliance, representation transition, currentness and affected-use distinctions | FPF retains the generic concepts and assurance law. A changed relied-on result reopens only its SIE consumer. |
| Current Core Method-development patterns | situational criteria and the separate repertoire, variant, introduction, and revision Methods in `C.39.RP`, `A.3.1.MV`, `A.3.1.MI` and `C.36.MC` | SIE supplies domain content; it does not duplicate Method identity or lifecycle decisions. |
| Current Systems Engineering | engineering-description, configuration/effectivity, change, release, integration, and assurance results | SIE supplies methods for qualifying the semantic premises. SYSE supplies engineering methods for the project participants who hold the corresponding decisions. |
| [ISO 704:2022](https://www.iso.org/standard/79077.html) and [ISO/IEC 11179-3:2023](https://www.iso.org/standard/78915.html) | distinguish objects, concepts, definitions, designations, registry items, versions, and mapping metadata | do not establish cross-source identity, truth, or receiving-use fitness |
| [LOT](https://doi.org/10.1016/j.engappai.2022.104755), [maintained LOT resources](https://github.com/oeg-upm/LOT-resources), and [LOT4KG](https://lot.linkeddata.es/LOT4KG/) | competency/use questions, domain-participant validation, qualified reuse or development, and dependencies between an ontology and a selected graph realization | reuse can finish the model question; LOT4KG's maintained activities do not establish a final peer-reviewed edition or a measured advantage |
| [OWL 2](https://www.w3.org/TR/owl2-overview/) and the public [ISO/IEC 21838-1:2021](https://www.iso.org/standard/71954.html) description | explicit language semantics and profile choices when formalization is useful; a deliberately selected top-level basis when coherence needs it | formal validity does not supply domain adequacy; no universal ontology or full-standard conformance is required or claimed |
| [OBO Foundry principles](https://obofoundry.org/principles/fp-000-summary.html), including [term stability](https://obofoundry.org/principles/fp-019-term-stability.html), [contact responsibility](https://obofoundry.org/principles/fp-011-locus-of-authority.html), and [notification](https://obofoundry.org/principles/fp-013-notification.html) | actual module users, stable identification, scoped shared content, reachable responsibility, and notice of changes affecting reliance | adapt to the particular commons; contact does not itself assign content or release rights, and an OBO-specific notice interval is not universal |
| [SKOS](https://www.w3.org/TR/skos-reference/), [SSSOM 1.0](https://mapping-commons.github.io/sssom/1.0/spec-model/), and [OAEI 2025](https://oaei.ontologymatching.org/2025/results/) | correspondence kinds, reusable mapping metadata, and task-dependent alignment evidence | a label or similarity score can propose a link. A derivation from supported premises under the relation’s declared semantics can establish the link |
| [ISO 8000-115:2024](https://www.iso.org/standard/88847.html?browse=tc), [PROV-O](https://www.w3.org/TR/prov-o/), [SEMI traceability](https://www.semi.org/en/products-services/standards/traceability), and [GS1 EPCIS 2.0.1](https://ref.gs1.org/standards/epcis/2.0.1/) | identifier-owner/use-restriction inputs, provenance relations, and domain identity/traceability probes | they create no cross-source equivalence, master identity, authoritative value, or receiving action |
| [Choosing between possible links](#sie511---sota-echoing), [choosing fields](#sie911---sota-echoing) and [assembling the answer](#sie1311---sota-echoing) | joint alternatives, explanations by cases and choices before and after a report | Revisit the comparison when the matching restrictions, permissible evidence or information available at a decision change. |
| [R2RML](https://www.w3.org/TR/r2rml/), [OMG QVT 1.3](https://www.omg.org/spec/QVT/), and [Ontop](https://ontop-vkg.org/research/publications.html) | bounded executable mapping and virtual/materialized realization forms | no mandatory RDF, MOF, graph store, or source authority |
| [SHACL](https://www.w3.org/TR/shacl/), [DQV](https://www.w3.org/TR/vocab-dqv/), [Data on the Web Best Practices](https://www.w3.org/TR/dwbp/), [ISO/IEC 25012:2008](https://www.iso.org/standard/35736.html), and [ISO 8000-61:2016](https://www.iso.org/standard/63086.html) | distinct validation, quality, provenance/version, and quality-management questions | no one layer or score proves receiving-use adequacy |
| [ISO 10303-242:2025](https://www.iso.org/standard/84300.html?browse=tc) and [ISO 23952:2020](https://www.iso.org/standard/77461.html) | versioned product-definition/configuration and manufacturing-quality source cases | AP242 edition 4 is at stage 90.92, “to be revised”; a changed relied-on successor reopens the affected source, mapping, interface, and case only |

The foundation source cut was qualified on 4 September 2026. The model, evolution, and commons contributions were qualified on 8 September using LOT, the maintained LOT4KG description, OWL 2, and the selected OBO principles. LOT4KG's site cites an under-review manuscript and contains mixed date metadata; its inspected activities supply method guidance rather than proof of a final peer-reviewed edition or measured advantage. The earlier [2024 joint-methodology proposal](https://2024.eswc-conferences.org/wp-content/uploads/2024/05/77770275.pdf) is historical background; its future-work account does not describe the maintained method's current evolution activities. The public ISO/IEC 21838-1:2021 description and stage 90.20 systematic review since 15 July 2026 delimit its use here; no full-standard conformance is claimed. Reopen only choices affected by changed relied-on content or use conditions.

## SIE.Sources:2 - Edition return

**Semantic Integration Engineering Principles Framework — 22 November 2026** identifies this edition with thirteen pattern bodies, their stated status, and the shared reader account. The publication supplies practitioner guidance and constructed examples. An implemented service, maintained commons, or receiving decision needs the corresponding work and evidence.

The [Architectural Reference](#semantic-integration-engineering-principles-framework-architectural-reference) explains the connected language and the consequences of these sources for its use.

## SIE.Sources:End
