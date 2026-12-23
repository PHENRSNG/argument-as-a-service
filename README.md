# Argument-as-a-Service (AaaS)

**An open framework for argument intelligence, structured disagreement and digital conflict resolution**  
**Founder and founding author:** Michael Oscar Eneji  
**Founding institutional affiliation:** PHEN  
**Framework version:** 1.0  
**Founding documentation date:** 23 December 2026

> Argument-as-a-Service (AaaS) is an on-demand digital service model that enables consenting parties to initiate, structure, analyze and facilitate disagreements, with the option of reaching a voluntary resolution or referring the matter to an appropriate human professional.

AaaS describes a **service category and reusable framework**, not a commercial product, a single application, or a claim that AI can judge disputes. Its effectiveness and commercial viability remain hypotheses to be tested. This is a conceptual framework, not a peer-reviewed or validated intervention.

## Founding publication

The authoritative founding source is Michael Oscar Eneji's *Argument-as-a-Service (AaaS): An Open Framework for Argument Intelligence, Structured Disagreement and Digital Conflict Resolution*, version 1.0.

- DOI: [10.5281/zenodo.25583517](https://doi.org/10.5281/zenodo.25583517)
- Permanent publication URL: <https://doi.org/10.5281/zenodo.25583517>
- Zenodo record: <https://zenodo.org/records/25583517>
- Suggested citation and machine-readable metadata: [`CITATION.cff`](CITATION.cff)

The founding white paper PDF is intended to be preserved in this repository as `WHITEPAPER.pdf`. The exact attached PDF binary was not accessible to the repository publishing tools during initial setup, so it has **not** been recreated or substituted from extracted text. The Zenodo record is the publication reference in the meantime. The original PDF must be added unchanged before the repository's v1.0.0 release is published.

## Purpose and scope

AaaS proposes that the process of handling disagreement can itself be delivered as an on-demand service. It gives participants a structured way to express positions, identify interests, consider evidence and uncertainties, explore options, and decide voluntarily whether to continue, agree, withdraw, or seek human assistance.

The unit of service is a **case**: a bounded disagreement involving identified participants, a defined scope and a record of procedural state. A conforming implementation should provide an explicit case workflow; informed, revocable consent; structured representation of competing positions; participant-controlled disclosure; reviewable facilitation; and defined closure. A generic one-person advice chatbot is not by itself an implementation of this framework.

AaaS does not confer adjudicative authority, automatically establish factual truth, guarantee an enforceable agreement, or require settlement. It is not a substitute for legal, clinical, emergency, or other professional services.

## Foundational principles

- **Voluntary participation:** participants understand the process and may decline or withdraw. Participation consent is distinct from disclosure consent and agreement to a proposal.
- **Procedural fairness:** each participant can express, correct and challenge representations of their position. Fairness does not mean treating unsupported claims as verified or assuming equal bargaining power.
- **Transparency and privacy:** disclose AI involvement, limitations, fees and information-sharing rules. Private submissions do not become shared merely because a model considers them useful.
- **Non-coercion and safety:** no penalty for rejecting a proposal; unsuitable cases have exit and referral paths. Outputs should be reviewable, correctable and reportable.

These are design requirements, not a certification of safety.

## Case lifecycle

1. **Initiation:** define the issue and invite participants without exposing private allegations.
2. **Consent and screening:** establish voluntary participation and assess case suitability.
3. **Independent submissions:** collect each account and desired outcome under explicit disclosure permissions.
4. **Structuring:** separate claims, evidence, interests and uncertainties; participants review and correct representations.
5. **Facilitation:** enable authorized exchanges and clarification.
6. **Option generation:** explore alternatives, including the status quo, partial agreement or human assistance.
7. **Closure:** record agreement, partial agreement, impasse, withdrawal or referral. Settlement requires every relevant participant to affirmatively accept the same terms.
8. **Optional follow-up:** proceed only with consent.

Withdrawal and safety escalation can interrupt any stage.

## Reference architecture and evaluation

The conceptual architecture covers identity and consent management, case orchestration, segregated submission storage, argument representation, AI facilitation, safety and escalation, and outcome records. Orchestration enforces permitted state transitions; a model may propose language and analysis but does not authorize disclosure or settlement. Private and shared data require explicit access rules, and only authorized information may enter shared model context.

The paper describes illustrative interface operations, not a released API standard. Implementations should test cross-case isolation, unauthorized disclosure, prompt injection, deletion and recovery. Suggested evaluation measures include summary fidelity, participant autonomy, perceived fairness, comprehension, unauthorized disclosure, escalation quality, durability of voluntary outcomes, adverse outcomes and subgroup differences. Settlement rate alone is insufficient.

## Applications and limits

Potential settings described by the paper include low-risk interpersonal disagreements, routine commercial complaints, team deliberation, and community or educational discussion where agreement is not required. These are proposed applications, not validated deployments. Initial pilots should exclude credible threats, coercion, significant legal consequences and cases beyond the service's competence. Workplace and family disputes may involve power imbalances that make ordinary automated facilitation inappropriate. Implementers should define eligible users, exclusions, referral partners and jurisdictional constraints before launch.

## Research context and acknowledgments

The founding paper situates AaaS alongside existing work in online dispute resolution, computational argumentation and language-model-assisted dispute resolution. It acknowledges the researchers and developers listed in the paper's references. Citation does not imply endorsement, collaboration, or use of third-party software. This bounded review does not establish worldwide priority, trademark availability, patent clearance, or demonstrated technical novelty.

## Licensing and attribution

The original founding documentation in this repository is made available under the [Creative Commons Attribution 4.0 International license (CC BY 4.0)](LICENSE), subject to the rights the author controls. You may share and adapt licensed material, including commercially, under the license terms. Provide appropriate credit to **Michael Oscar Eneji (PHEN)**, identify the version and source, link the [CC BY 4.0 license](https://creativecommons.org/licenses/by/4.0/), and indicate changes. Do not imply endorsement. See the license for the complete terms.

Suggested attribution: “Based on *Argument-as-a-Service (AaaS): An Open Framework for Argument Intelligence, Structured Disagreement and Digital Conflict Resolution*, by Michael Oscar Eneji (PHEN), version 1.0, CC BY 4.0. DOI: <https://doi.org/10.5281/zenodo.25583517>. Changes: [describe changes].”

Third-party material remains subject to its own rights and licenses; attribution in this paper does not transfer rights in cited works. No software implementation is released here. Future original software may be licensed separately, potentially under Apache License 2.0; that prospective software license does not apply to this founding documentation.

## Contributing

Researchers, developers and community contributors are welcome to offer evidence-based critique, corrections, accessibility improvements and clearly scoped proposals. Read [`CONTRIBUTING.md`](CONTRIBUTING.md) before proposing changes. Do not silently redefine the founding terminology, definition, principles or lifecycle; explain proposed changes and their compatibility implications. Preserve historical releases and founding attribution.

## Repository status

This public repository establishes the founding framework documentation. The repository's requested `v1.0.0` release is **not yet published**: it is held until the original white paper PDF can be added unchanged and the source publication links can be checked from an accessible network. The framework's own version remains 1.0 as stated in the founding paper.

## References

1. Trescak, Tomas, Carles Sierra, Simeon Simoff, and Ramon Lopez de Mantaras. 2014. “Dispute Resolution Using Argumentation-Based Mediation.” arXiv:1409.4164. <https://arxiv.org/abs/1409.4164>
2. Westermann, Hannes, Jaromir Savelka, and Karim Benyekhlef. 2023. “LLMediator: GPT-4 Assisted Online Dispute Resolution.” arXiv:2307.16732. <https://arxiv.org/abs/2307.16732>
3. “ArgServices: A Microservice-Based Architecture for Argumentation Machines.” 2024. <https://doi.org/10.1007/978-3-031-63536-6_21>
4. Tan, Jinzhe, et al. 2024. “Robots in the Middle: Evaluating LLMs in Dispute Resolution.” <https://doi.org/10.3233/FAIA241243>

See the [Zenodo founding record](https://zenodo.org/records/25583517) for the published source and full document.
