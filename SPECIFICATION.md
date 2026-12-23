# Argument-as-a-Service (AaaS) — Framework Specification v1.0

**Founding author:** Michael Oscar Eneji (PHEN)  
**Founding documentation date:** 23 December 2026  
**Source:** [Founding Zenodo publication, DOI 10.5281/zenodo.25583517](https://doi.org/10.5281/zenodo.25583517)

This specification is a concise technical rendering of the founding white paper. The paper is authoritative where this summary is incomplete. AaaS is a proposed service category and framework; this document does not define a released API, certify an implementation, or claim validated effectiveness.

## 1. Definition and scope

**Argument-as-a-Service (AaaS) is an on-demand digital service model that enables consenting parties to initiate, structure, analyze and facilitate disagreements, with the option of reaching a voluntary resolution or referring the matter to an appropriate human professional.**

The service unit is a **case**: a bounded disagreement involving identified participants, a defined scope and a record of procedural state. A conforming implementation should provide:

- An explicit case workflow.
- Informed, revocable consent.
- Structured representation of competing positions.
- Participant-controlled disclosure.
- Reviewable facilitation.
- A defined closure mechanism.

A generic one-person advice chatbot is not by itself an AaaS implementation. Delivery may use a web application, API or hybrid professional service. AaaS supports deliberation without settlement; it does not confer adjudicative authority, establish factual truth automatically, or guarantee enforceability of an agreement.

## 2. Normative principles

- **Voluntary participation:** participants understand the process and may decline or withdraw. Consent to participate is distinct from consent to disclose information or accept a proposal.
- **Procedural fairness:** participants have meaningful opportunities to express, correct and challenge representations. This does not require treating unsupported claims as verified facts or assuming equal bargaining power.
- **Transparency and privacy:** disclose AI involvement, limitations, fees and information-sharing rules. Private submissions must not become shared because a model considers them useful. Explain lawful exceptions before collecting information.
- **Non-coercion and safety:** rejecting a proposal must not penalize a participant. Recognize unsuitable cases and provide appropriate exit or referral paths. Outputs should be reviewable and correctable, with an incident-reporting route.

These principles are proposed design requirements, not a safety certification or a claim of demonstrated effectiveness.

## 3. Case lifecycle

1. **Initiation:** define the issue and invite participants without exposing private allegations.
2. **Consent and screening:** establish voluntary participation and assess whether the case is suitable.
3. **Independent submissions:** collect each account and desired outcome under explicit disclosure permissions.
4. **Structuring:** distinguish claims, evidence, interests and uncertainties; let participants review and correct their representations.
5. **Facilitation:** enable authorized exchanges and clarification.
6. **Option generation:** explore alternatives, including maintaining the status quo, partial agreement or human assistance.
7. **Closure:** record agreement, partial agreement, impasse, withdrawal or referral. A case is settled only when all relevant participants affirmatively accept the same terms.
8. **Optional follow-up:** conduct only with consent.

Withdrawal and safety escalation may interrupt any stage. Unresolved disagreement and referral are legitimate outcomes.

## 4. Conceptual reference architecture

The white paper identifies these components:

- Identity and consent management.
- Case orchestration and permitted state transitions.
- Segregated submission storage.
- Argument representation.
- AI facilitation.
- Safety and escalation.
- Outcome records.

A case record should contain a unique identifier, participant roles, consent states, issues, claims, evidence references, uncertainty markers, disclosure permissions, proposals and closure status. Keep private and shared data separate under explicit access rules. Only authorized information may enter shared model context. Check model outputs against disclosure permissions before delivery. The orchestration layer, not the model, authorizes state transitions, disclosure or settlement.

Illustrative operations include creating a case, inviting a participant, recording consent, submitting a private statement, approving a shared summary, proposing an option, and recording acceptance or withdrawal. These are conceptual operations, **not a released API standard**. Operations should be authenticated, auditable and resistant to replay or duplicate submission.

## 5. Argument intelligence

Argument intelligence represents disagreement in a form participants can understand and review. Representations may distinguish claims, supporting material, objections, underlying interests and unresolved questions. Retain provenance: who supplied an element, whether it was shared, and whether it was corrected.

Distinguish reported events from independently verified evidence. Do not infer deception from emotional expression, accent or rhetorical fluency. Preserve disputed facts as disputed rather than presenting a model's synthesis as objective truth. Assess fidelity, useful clarification and calibrated uncertainty separately from settlement rate.

## 6. Human and AI roles

AI may assist with summarization, translation, question generation and option exploration. Clearly label generated suggestions and make them editable before treating them as participant statements. A model must not impersonate a participant, silently change their meaning, authorize disclosure, or present a generated compromise as a binding ruling.

Participants retain authority over consent, disclosure and agreement. A qualified human may review difficult cases, correct errors or stop the process. Disclose human involvement, access, qualifications, conflicts and role boundaries; provide ways to challenge summaries or request assistance. AaaS is not a substitute for legal, clinical or emergency services.

## 7. Safety, privacy and exclusions

Screen for threats, coercion and unsuitable power imbalances, recognizing screening is fallible. Provide a private exit; do not disclose sensitive safety reports to another participant without a justified and disclosed basis. Do not frame abuse as a mutual communication problem. Collect only necessary information and explain retention, deletion, access and model-provider processing. Do not use private cases for training without separate informed permission. Enforce authorization outside the model.

Initial pilots should exclude credible threats, coercion, significant legal consequences and conditions beyond the service's competence. Workplace grievances and family disputes may involve power imbalances requiring specialist review. Define eligible users, case types, exclusions, referral partners and jurisdictional constraints before deployment.

Test cross-case isolation, unauthorized disclosure, prompt injection, deletion and recovery, data leakage, fabricated evidence, biased summaries and manipulative proposals. Select providers according to case sensitivity. Maintain incident response, and define evaluation eligibility, consent, measures and stopping criteria before a pilot.

## 8. Evaluation agenda

The paper proposes measuring summary fidelity, participant autonomy, perceived fairness, comprehension, unauthorized disclosure, escalation quality, durability of voluntary outcomes, adverse outcomes and subgroup differences. Compare with ordinary messaging and suitable human-assisted baselines. Settlement rate alone is insufficient; serious safety incidents should trigger review before expansion. No clinical, legal or mediation effectiveness is established by this conceptual paper.

## 9. Applications and delivery hypotheses

Proposed application contexts include low-risk interpersonal disagreements, routine commercial complaints, team decisions, and constructive community or educational deliberation where agreement is not necessary. Potential delivery models and pricing described in the paper are commercial hypotheses, not validated findings. Fees should be disclosed before participation; monetization must not pressure settlement or exploit private dispute content.

## 10. Intellectual context and status

The framework draws context from online dispute resolution and computational argumentation research and acknowledges the works cited below. Citation does not imply endorsement, collaboration or incorporation of third-party software. The prior-art review is bounded; this specification establishes no worldwide priority, trademark availability, patent clearance or demonstrated technical novelty.

1. Trescak, Tomas, Carles Sierra, Simeon Simoff, and Ramon Lopez de Mantaras. 2014. “Dispute Resolution Using Argumentation-Based Mediation.” arXiv:1409.4164. <https://arxiv.org/abs/1409.4164>
2. Westermann, Hannes, Jaromir Savelka, and Karim Benyekhlef. 2023. “LLMediator: GPT-4 Assisted Online Dispute Resolution.” arXiv:2307.16732. <https://arxiv.org/abs/2307.16732>
3. “ArgServices: A Microservice-Based Architecture for Argumentation Machines.” 2024. <https://doi.org/10.1007/978-3-031-63536-6_21>
4. Tan, Jinzhe, et al. 2024. “Robots in the Middle: Evaluating LLMs in Dispute Resolution.” <https://doi.org/10.3233/FAIA241243>

This specification preserves the founding terminology, definition, principles and lifecycle. Future revisions should identify authorship, scope, rationale and compatibility implications, and must not be represented as part of the founding framework without approval.
