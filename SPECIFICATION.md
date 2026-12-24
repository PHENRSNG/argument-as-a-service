# Argument-as-a-Service (AaaS) — Framework Specification v1.0

**Founding author:** Michael Oscar Eneji (PHEN)  
**Founding documentation date:** 23 December 2026  
**Canonical original:** [Zenodo PDF, DOI 10.5281/zenodo.25583517](https://doi.org/10.5281/zenodo.25583517)  
**Accessible transcription:** [`WHITEPAPER.md`](WHITEPAPER.md)

This specification derives directly from the supplied founding white paper. The Zenodo PDF and chapter text in `WHITEPAPER.md` are authoritative. AaaS is a proposed service category and framework; this document does not define a released API or certify an implementation.

## 1. Definition and scope

Argument-as-a-Service (AaaS) is an on-demand digital service model that enables consenting parties to initiate, structure, analyze and facilitate disagreements, with the option of reaching a voluntary resolution or referring the matter to an appropriate human professional.

A conforming implementation should provide:

- An explicit case workflow.
- Informed and revocable consent.
- Structured representation of competing positions.
- Participant-controlled disclosure.
- Reviewable facilitation.
- A defined closure mechanism.

A generic one-person advice chatbot is not by itself an implementation. AaaS may be delivered through a web application, API or hybrid professional service. The unit of service is a **case**: a bounded disagreement involving identified participants, a defined scope and a record of procedural state.

AaaS supports deliberation without settlement. It does not confer adjudicative authority, establish factual truth automatically or guarantee enforceability of an agreement.

## 2. Foundational principles

- **Voluntary participation:** each participant understands the process and may decline or withdraw. Consent to participate is distinct from consent to disclose information or accept a proposal.
- **Procedural fairness:** participants have meaningful opportunities to express, correct and challenge representations. Unsupported claims are not to be treated as verified facts; equal bargaining power must not be assumed.
- **Transparency and privacy:** disclose AI involvement, limitations, fees and information-sharing rules. Private submissions must not become shared merely because a model considers them useful. Explain lawful exceptions before collecting information.
- **Non-coercion and safety:** no participant is penalized for rejecting a proposal. The system recognizes unsuitable cases and offers exit or referral. Accountability requires reviewable outputs, correction mechanisms and incident reporting.

These principles are design requirements, not a certification of safety.

## 3. Argument lifecycle

1. **Initiation:** define the issue and invite participants without exposing private allegations.
2. **Consent and screening:** establish whether participation is voluntary and whether the case is suitable.
3. **Independent submissions:** collect each account and desired outcome under explicit disclosure permissions.
4. **Structuring:** separate claims, evidence, interests and uncertainties. Participants review and correct representations.
5. **Facilitation:** enable authorized exchanges and clarification.
6. **Option generation:** explore maintaining the status quo, partial agreement or human assistance.
7. **Closure:** record agreement, partial agreement, impasse, withdrawal or referral. Settlement requires all relevant participants to affirmatively accept the same terms.
8. **Optional follow-up:** proceed only with consent.

Withdrawal and safety escalation may interrupt any stage. Withdrawal and unresolved disagreement are legitimate outcomes.

## 4. Reference architecture

The reference architecture includes:

- Identity and consent management.
- Case orchestration.
- Segregated submission storage.
- Argument representation.
- AI facilitation.
- Safety and escalation.
- Outcome records.

The orchestration layer enforces permitted state transitions. The model proposes language and analysis but does not authorize disclosure or settlement.

A case record should contain a unique identifier, participant roles, consent states, issues, claims, evidence references, uncertainty markers, disclosure permissions, proposals and closure status. Private and shared data should be separated by explicit access rules. Only authorized information should enter shared model context. Model outputs should be checked against permissions before delivery.

Illustrative operations include creating a case, inviting a participant, recording consent, submitting a private statement, approving a shared summary, proposing an option and recording acceptance or withdrawal. Operations should be authenticated, auditable and resistant to replay or duplicate submission. These are conceptual interfaces, not a released API standard.

Implementers should test cross-case isolation, unauthorized disclosure, prompt injection, deletion and recovery. Model providers and storage services should be selected according to case sensitivity. The architecture grants no rights to third-party patents or code.

## 5. Argument intelligence

Argument intelligence represents disagreement in a form participants can understand and review. A representation may distinguish a claim, supporting material, an objection, an underlying interest and an unresolved question. Each element retains provenance: who supplied it, whether it was shared and whether it was corrected.

A model distinguishes reported events from independently verified evidence. It does not infer deception from emotional expression, accent or rhetorical fluency. Where facts are disputed, a summary preserves the disagreement rather than collapsing it into an apparently objective conclusion.

The quality of argument intelligence depends on faithful representation, useful clarification and calibrated uncertainty. It is evaluated separately from settlement rate.

## 6. Human and AI collaboration

AI may assist with summarization, translation, question generation and option exploration. Human participants retain authority over consent, disclosure and agreement. A qualified human facilitator may review difficult cases, correct model errors or stop the process.

The service must disclose human involvement and access boundaries. Human review is not presented as proof of neutrality. Automated suggestions are clearly labeled and editable before they are treated as participant statements. A system must not impersonate a party, silently alter meaning or present an AI-generated compromise as a binding ruling.

Legal, clinical and emergency matters require appropriate professional or emergency channels. AaaS is a facilitation framework, not a substitute for those services.

## 7. Safety, privacy and evaluation

Screen for threats, coercion and unsuitable power imbalances. Screening is fallible. Provide a private exit and avoid disclosing sensitive safety reports without a justified and disclosed basis. Do not frame abuse as a mutual communication problem.

Collect only necessary information and explain retention, deletion, access and model-provider processing. Do not use private cases for training without separate informed permission. Enforce authorization outside the model and test for data leakage, fabricated evidence, biased summaries and manipulative proposals.

Evaluation should measure summary fidelity, participant autonomy, perceived fairness, comprehension, unauthorized disclosure, escalation quality and durability of voluntary outcomes. Compare against ordinary messaging and suitable human-assisted baselines. Record adverse outcomes and subgroup differences. Settlement rate alone is insufficient.

A pilot should predefine eligibility, consent, measures and stopping criteria. Serious safety incidents should trigger review before expansion. No clinical, legal or mediation effectiveness is established by the conceptual paper.

## 8. Applications and delivery hypotheses

Potential applications include low-risk interpersonal disagreements, routine commercial complaints, constructive team or institutional deliberation and educational contexts where agreement is not required. Initial pilots should exclude credible threats, coercion, significant legal consequences and cases beyond competence. Workplace grievances and family disputes may involve power imbalances that require specialist review.

Possible delivery models include subscriptions, per-case charges, enterprise licensing, API usage and hybrid human-assisted services. Pricing and willingness to pay remain hypotheses. Fees should be disclosed before participation. A commercially successful system is not necessarily ethically acceptable.

## 9. Licensing and attribution

The founding documentation is intended to be available under CC BY 4.0, subject to the author's approval before public release. Future original software may use Apache License 2.0, but no software is released here and Apache licensing would not apply to the founding documentation.

Third-party material retains its own rights and licenses. The paper does not establish worldwide priority, patent protection or exclusive ownership of abstract ideas.

## 10. References

1. Trescak, Tomas, Carles Sierra, Simeon Simoff, and Ramon Lopez de Mantaras. 2014. *Dispute Resolution Using Argumentation-Based Mediation.* arXiv:1409.4164. https://arxiv.org/abs/1409.4164
2. Westermann, Hannes, Jaromir Savelka, and Karim Benyekhlef. 2023. *LLMediator: GPT-4 Assisted Online Dispute Resolution.* arXiv:2307.16732. https://arxiv.org/abs/2307.16732
3. *ArgServices: A Microservice-Based Architecture for Argumentation Machines.* 2024. https://doi.org/10.1007/978-3-031-63536-6_21
4. Tan, Jinzhe, et al. 2024. *Robots in the Middle: Evaluating LLMs in Dispute Resolution.* https://doi.org/10.3233/FAIA241243

Citation acknowledges the intellectual context of these works without implying endorsement, collaboration or use of third-party software.
