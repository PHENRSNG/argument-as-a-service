# Argument-as-a-Service (AaaS)

**An open framework for argument intelligence, structured disagreement and digital conflict resolution**

**Founder and founding author:** Michael Oscar Eneji  
**Founding organization:** PHEN  
**Founding documentation and publication date:** 23 December 2026  
**Framework version:** 1.0

> Argument-as-a-Service (AaaS) is an on-demand digital service model that enables consenting parties to initiate, structure, analyze and facilitate disagreements, with the option of reaching a voluntary resolution or referring the matter to an appropriate human professional.

AaaS describes a **service category and reusable framework**, not a commercial product, a single application or a claim that AI can judge disputes. Its effectiveness and commercial viability remain hypotheses to be tested. This is a conceptual framework, not a peer-reviewed or validated intervention.

## Founding publication

The authoritative original is the founding PDF published on Zenodo:

- **DOI:** [10.5281/zenodo.25583517](https://doi.org/10.5281/zenodo.25583517)
- **Permanent publication URL:** https://doi.org/10.5281/zenodo.25583517
- **Zenodo publication record:** https://zenodo.org/records/25583517
- **Publication date:** 23 December 2026
- **Accessible Markdown transcription:** [`WHITEPAPER.md`](WHITEPAPER.md)
- **Founding manifesto:** [`MANIFESTO.md`](MANIFESTO.md)
- **Machine-readable citation:** [`CITATION.cff`](CITATION.cff)

The published Zenodo PDF is the canonical original. `WHITEPAPER.md` is an accessible transcription of the supplied complete founding text. If a duplicate PDF is present in this repository, it is preserved unchanged.

## Purpose and scope

AaaS proposes that disagreement handling can itself be delivered as an on-demand service. It gives participants a structured way to express positions, identify interests, consider evidence and uncertainties, explore options, and decide voluntarily whether to continue, agree, withdraw or seek human assistance.

The unit of service is a **case**: a bounded disagreement involving identified participants, a defined scope and a record of procedural state. A conforming implementation should provide an explicit case workflow, informed and revocable consent, structured representation of competing positions, participant-controlled disclosure, reviewable facilitation and a defined closure mechanism. A generic one-person advice chatbot is not by itself an implementation.

AaaS does not confer adjudicative authority, establish factual truth automatically or guarantee an enforceable agreement. It is not a substitute for legal, clinical, emergency or other professional services.

## Foundational principles

- **Voluntary participation:** participants understand the process and may decline or withdraw. Participation consent is distinct from disclosure consent and agreement to a proposal.
- **Procedural fairness:** participants have meaningful opportunities to express, correct and challenge representations. This does not require treating unsupported claims as verified facts or assuming equal bargaining power.
- **Transparency and privacy:** disclose AI involvement, limitations, fees and information-sharing rules. Private submissions do not become shared merely because a model considers them useful.
- **Non-coercion and safety:** no participant should be penalized for rejecting a proposal. Unsuitable cases have exit or referral paths, outputs are reviewable and correctable, and incidents can be reported.

These are design requirements, not a certification of safety.

## Argument lifecycle

1. Initiation: define the issue and invite participants without exposing private allegations.
2. Consent and screening: establish voluntary participation and assess suitability.
3. Independent submissions: collect each account and desired outcome under explicit disclosure permissions.
4. Structuring: separate claims, evidence, interests and uncertainties; participants review and correct representations.
5. Facilitation: enable authorized exchanges and clarification.
6. Option generation: explore alternatives, including the status quo, partial agreement or human assistance.
7. Closure: record agreement, partial agreement, impasse, withdrawal or referral. Settlement requires every relevant participant to affirmatively accept the same terms.
8. Optional follow-up: proceed only with consent.

Withdrawal and safety escalation may interrupt any stage.

## Technical reference architecture

The conceptual architecture covers identity and consent management, case orchestration, segregated submission storage, argument representation, AI facilitation, safety and escalation, and outcome records. The orchestration layer enforces permitted state transitions; a model proposes language and analysis but does not authorize disclosure or settlement.

A case record should contain a unique identifier, participant roles, consent states, issues, claims, evidence references, uncertainty markers, disclosure permissions, proposals and closure status. Private and shared data require explicit access rules, and only authorized information may enter shared model context. Model outputs should be checked against those permissions before delivery.

Illustrative operations include creating a case, inviting a participant, recording consent, submitting a private statement, approving a shared summary, proposing an option and recording acceptance or withdrawal. These are conceptual interfaces, not a released API standard.

## Applications and limits

Potential contexts include low-risk interpersonal disagreements, routine commercial complaints, team decisions, and constructive community or educational deliberation where agreement is not required. These are proposed applications, not validated deployments.

Initial pilots should exclude credible threats, coercion, significant legal consequences and cases beyond the service's competence. Workplace and family disputes may involve power imbalances that make ordinary automated facilitation inappropriate. Expansion into sensitive contexts should follow specialist review and evidence.

## Research context and acknowledgments

The founding paper situates AaaS alongside existing work in online dispute resolution and computational argumentation. It acknowledges Trescak and colleagues, Westermann and colleagues, ArgServices and Tan and colleagues. Citation does not imply endorsement, collaboration or use of third-party software. The prior-art review is bounded; it does not establish worldwide priority, trademark availability or patent clearance.

## Licensing and attribution

The original founding documentation is licensed under the [Creative Commons Attribution 4.0 International license (CC BY 4.0)](LICENSE). Subject to the complete terms, reuse and adaptation—including commercial reuse—requires appropriate credit to **Michael Oscar Eneji (PHEN)**, a link to the source and license, identification of the version and changes, and no implication of endorsement.

No software implementation is released here. Future original software may be licensed separately under Apache License 2.0, but the Apache license would not apply to the founding documentation. Third-party materials remain subject to their own terms.

## Contributing and governance

Read [`CONTRIBUTING.md`](CONTRIBUTING.md) before proposing changes. Preserve the founding terminology, definition, principles and lifecycle; substantial changes require documented rationale and author approval. Future revisions should identify authorship, scope, rationale and compatibility implications and keep historical releases accessible.

## Citation

Eneji, M. O. (2026). *Argument-as-a-Service (AaaS): An Open Framework for Argument Intelligence, Structured Disagreement and Digital Conflict Resolution* (v1.0). PHEN. DOI: https://doi.org/10.5281/zenodo.25583517.

AI assistance was used in drafting the founding paper.
