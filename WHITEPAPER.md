# Argument-as-a-Service (AaaS)

**An Open Framework for Argument Intelligence, Structured Disagreement and Digital Conflict Resolution**

**Michael Oscar Eneji**  
Founder and founding author | PHEN

**Founding documentation:** 23 December 2026  
**Publication date:** 23 December 2026  
**Version:** 1.0  
**Author review before public release**

**Intended license:** Creative Commons Attribution 4.0 International (CC BY 4.0).  
**Status:** Conceptual framework; not a peer-reviewed or validated intervention.

**Keywords:** structured disagreement, argument intelligence, online dispute resolution, AI mediation, open frameworks.

## Publication metadata

- **Founding publication:** Zenodo
- **DOI:** [10.5281/zenodo.25583517](https://doi.org/10.5281/zenodo.25583517)
- **Permanent publication URL:** https://doi.org/10.5281/zenodo.25583517
- **Publication record:** https://zenodo.org/records/25583517
- **Documentation license:** CC BY 4.0

The published Zenodo PDF is the canonical original document. This Markdown file is an accessible transcription of the supplied complete founding white paper text. It does not replace the published PDF.

## Contents

01. Abstract
02. Origin and founding philosophy
03. The problem of unstructured disagreement
04. Definition and scope
05. Existing service models and related research
06. Foundational principles
07. Argument lifecycle
08. Technical reference architecture
09. Argument intelligence
10. Human and AI collaboration
11. Industry applications
12. Business and economic models
13. Ethics, privacy and safety
14. Open licensing and attribution
15. Governance and future development
16. References and founding declaration

## 01 Abstract

Argument-as-a-Service (AaaS) proposes an on-demand service category for managing disagreement through structured communication, argument analysis and voluntary resolution. The framework combines digital workflows, artificial intelligence and human oversight to help consenting parties articulate positions, identify interests, examine evidence and explore acceptable outcomes. It defines a reusable capability rather than a single application or brand.

The specification establishes principles, a case lifecycle, a reference architecture and an evaluation agenda. Its intended applications include low-risk interpersonal disagreements, routine commercial complaints and constructive deliberation. It recognizes withdrawal, referral and unresolved disagreement as legitimate outcomes. The central proposition is that the process of handling disagreement can itself be delivered as a service.

Existing work in online dispute resolution and computational argumentation provides important foundations. This paper does not claim invention of those disciplines or establish worldwide priority for the term. It presents an independently conceived framework attributed to Michael Oscar Eneji, affiliated with PHEN. Its effectiveness and commercial viability remain hypotheses to be tested.

## 02 Origin and founding philosophy

The original concept arose from a practical question: could two people access a neutral digital facilitator when an argument becomes difficult to manage? The proposed service would collect separate accounts, help identify the disagreement and facilitate a voluntary path forward. AaaS extends this idea into an open service abstraction applicable across different implementations.

Arguments are inevitable; destructive conflict need not be. Disagreement can reveal competing priorities, expose errors and support learning. The aim is not universal agreement but a better process for engaging with difference. Participants should retain the right to disagree and decide whether to continue.

Michael Oscar Eneji is the founder and originator of this documented AaaS framework, with PHEN as its founding institutional affiliation. Founding documentation began on 23 December 2026. The founding claim concerns independent conception and authorship of this framework, not exclusive rights over mediation or other creators' work. AaaS is a category designation; individual implementations may have distinct brands.

## 03 The problem of unstructured disagreement

Messaging tools make communication possible but do not necessarily help participants separate allegations from evidence, distinguish interests from demands or identify the specific issue requiring a decision. A conversation may become repetitive when participants respond to different interpretations of the same event. A structured process can make those differences explicit.

Consider a routine disagreement about a shared expense. One participant may dispute the amount while the other disputes the timing of payment. A useful facilitator would separate those questions rather than presume that either participant is unreasonable. It could identify what information is missing and invite both participants to review a shared summary.

This is a design hypothesis, not a claim that software can resolve every dispute. Unequal bargaining power, threats, abuse and urgent legal or safety concerns may make joint facilitation inappropriate. Professional services remain necessary where the situation exceeds the competence of an automated system. AaaS should reduce procedural friction without creating pressure to settle.

## 04 Definition and scope

Argument-as-a-Service (AaaS) is an on-demand digital service model that enables consenting parties to initiate, structure, analyze and facilitate disagreements, with the option of reaching a voluntary resolution or referring the matter to an appropriate human professional.

A conforming implementation should provide an explicit case workflow, informed and revocable consent, structured representation of competing positions, participant-controlled disclosure, reviewable facilitation and a defined closure mechanism. A generic one-person advice chatbot is not by itself an implementation of this framework. AaaS may be delivered through a web application, API or hybrid professional service.

The unit of service is a case: a bounded disagreement involving identified participants, a defined scope and a record of its procedural state. The service can support deliberation without settlement. It does not confer adjudicative authority, establish factual truth automatically or guarantee enforceability of an agreement. These boundaries distinguish the proposed framework from a claim that AI can act as a universal judge.

## 05 Existing service models and related research

Software-as-a-Service describes how software is delivered; AaaS describes the capability being delivered. A SaaS application can implement AaaS, as can an API or a human-assisted workflow. The category is proposed as a reusable abstraction rather than a replacement for existing disciplines.

Trescak and colleagues describe automated argumentation-based mediation [1]. Westermann and colleagues present LLMediator, an experimental language-model-assisted dispute resolution platform [2]. ArgServices demonstrates a reusable architecture for computational argumentation tasks [3]. Tan and colleagues evaluate language-model interventions in constructed dispute scenarios [4]. These works establish important precedents for both mediation and reusable argument services. They do not establish the effectiveness of AaaS itself.

The distinctive contribution proposed here is a documented service boundary, lifecycle, safeguards and architecture for disagreement as an on-demand capability. This combination is a framework proposal, not a demonstrated technical novelty. The prior-art review was bounded; worldwide priority, trademark availability and patent clearance are not established. References acknowledge intellectual foundations without implying endorsement or incorporation of third-party software.

## 06 Foundational principles

**Voluntary participation:** each participant must understand the process and may decline or withdraw. Consent to participate is distinct from consent to disclose information or accept a proposal.

**Procedural fairness:** participants should have meaningful opportunities to express, correct and challenge representations of their positions. Fairness does not require treating unsupported claims as verified facts or assuming equal bargaining power.

**Transparency and privacy:** disclose AI involvement, limitations, fees and information-sharing rules. Private submissions must not become shared merely because a model considers them useful. Explain any lawful exceptions before collecting information.

**Non-coercion and safety:** no participant should be penalized for rejecting a proposal. A system should recognize unsuitable cases and offer appropriate exit or referral paths. Accountability requires reviewable outputs, correction mechanisms and a way to report incidents. These are design requirements, not a certification of safety.

## 07 Argument lifecycle

The lifecycle begins with initiation: define the issue and invite participants without exposing private allegations. Consent and screening establish whether participation is voluntary and the case is suitable. Independent submissions collect each account and desired outcome under explicit disclosure permissions.

Structuring separates claims, evidence, interests and uncertainties. Participants review and correct their representations. Facilitation then enables authorized exchanges and clarification. Option generation explores alternatives, including maintaining the status quo, partial agreement or seeking human assistance.

Closure records agreement, partial agreement, impasse, withdrawal or referral. A case is settled only when all relevant participants affirmatively accept the same terms. Follow-up is optional and consent-based. Withdrawal and safety escalation may interrupt any stage.

**Example:** two collaborators disagree about a deadline. The system records their distinct expectations, asks each to approve a shared summary, and proposes revised milestones. If one declines, the system records an unresolved case rather than inventing agreement. The example illustrates the process, not a tested outcome.

## 08 Technical reference architecture

The reference architecture includes identity and consent management, case orchestration, segregated submission storage, argument representation, AI facilitation, safety and escalation, and outcome records. The orchestration layer enforces permitted state transitions; the model proposes language and analysis but does not authorize disclosure or settlement.

A case record should contain a unique identifier, participant roles, consent states, issues, claims, evidence references, uncertainty markers, disclosure permissions, proposals and closure status. Private and shared data should be separated by explicit access rules. Only authorized information should enter shared model context. Model outputs should be checked against those permissions before delivery.

Illustrative interface operations include creating a case, inviting a participant, recording consent, submitting a private statement, approving a shared summary, proposing an option and recording acceptance or withdrawal. Operations should be authenticated, auditable and resistant to replay or duplicate submission. These are conceptual interfaces, not a released API standard.

Implementers should test cross-case isolation, unauthorized disclosure, prompt injection, deletion and recovery. Model providers and storage services should be selected according to the sensitivity of the case. The architecture does not grant rights to third-party patents or code.

## 09 Argument intelligence

Argument intelligence is the capability to represent disagreement in a form that participants can understand and review. A representation may distinguish a claim, its supporting material, an objection, an underlying interest and an unresolved question. Each element should retain provenance: who supplied it, whether it was shared, and whether it was corrected.

A model must distinguish a reported event from independently verified evidence. It should not infer deception from emotional expression, accent or rhetorical fluency. Where facts are disputed, a summary should preserve the disagreement rather than collapse it into an apparently objective conclusion.

**For example:** a participant states that a delivery arrived late; the other states that the agreed date changed. The representation should identify the disputed date and any supporting records, not label one participant dishonest. The next useful question may be whether both parties have the same order confirmation.

The quality of argument intelligence depends on faithful representation, useful clarification and calibrated uncertainty. It should be evaluated separately from settlement rate.

## 10 Human and AI collaboration

AI can assist with summarization, translation, question generation and option exploration. Human participants retain authority over consent, disclosure and agreement. A qualified human facilitator may review difficult cases, correct model errors or decide that a process should stop.

The service should disclose whether a human is involved and what that person can see. Human review must not be presented as proof of neutrality: qualifications, conflicts of interest and role boundaries matter. Participants should have a meaningful way to challenge a summary or request assistance.

Automated suggestions should be clearly labeled and editable before they are treated as participant statements. A system must not impersonate a party, silently alter their meaning or present an AI-generated compromise as a binding ruling. Legal, clinical and emergency matters require appropriate professional or emergency channels. AaaS is a facilitation framework, not a substitute for those services.

## 11 Industry applications

Personal applications may include low-risk disagreements over schedules, household responsibilities and shared plans. Commercial applications may include routine customer complaints, service remedies and clarification of expectations. Co-founders and teams may use structured discussion to identify unresolved decisions.

Communities and educational institutions may use the same capability for constructive deliberation where agreement is not required. Enterprise integration could connect case intake and closure records to existing support systems, subject to participant consent and applicable privacy rules.

Initial pilots should exclude cases involving credible threats, coercion, significant legal consequences or other conditions beyond the service's competence. Workplace grievances and family disputes may involve power imbalances that make ordinary automated facilitation inappropriate. Expansion into sensitive contexts should follow specialist review and evidence, not simply demand.

Each implementation should define its eligible users, case types, exclusions, escalation partners and jurisdictional constraints before launch.

## 12 Business and economic models

Possible delivery models include subscriptions, per-case charges, enterprise licensing, API usage and hybrid human-assisted services. Pricing is a commercial hypothesis and should be tested with prospective users. The original concept of low-cost on-demand access is compatible with several models.

Fees should be disclosed before participation. Charging only for settlement may create incentives to pressure participants; charging for a defined service process can better align incentives with autonomy, provided withdrawal and refunds are handled fairly. Providers should not prolong cases unnecessarily or monetize private dispute content without informed permission.

Unit economics should include model usage, storage, security, support, human escalation, compliance and customer acquisition. Contribution per case is revenue minus variable delivery costs; fixed costs and retention determine broader sustainability. No revenue projections are presented as validated results.

Commercial pilots should assess willingness to pay, repeat usage and support burden alongside participant fairness and safety. A commercially successful system is not necessarily an ethically acceptable one.

## 13 Ethics, privacy and safety

Screen for threats, coercion and unsuitable power imbalances. Screening is fallible; provide a private exit and avoid disclosing sensitive safety reports to the other party without a justified and disclosed basis. Do not frame abuse as a mutual communication problem. Referral options should be appropriate to the deployment context.

Collect only necessary information and explain retention, deletion, access and model-provider processing. Do not use private cases for training without separate informed permission. Enforce authorization outside the model and test for data leakage, fabricated evidence, biased summaries and manipulative proposals. Maintain incident reporting and response procedures.

Evaluation should measure summary fidelity, participant autonomy, perceived fairness, comprehension, unauthorized disclosure, escalation quality and durability of voluntary outcomes. Compare against ordinary messaging and suitable human-assisted baselines. Record adverse outcomes and subgroup differences. Settlement rate alone is insufficient.

A pilot should predefine eligibility, consent, measures and stopping criteria. Serious safety incidents should trigger review before expansion. No clinical, legal or mediation effectiveness is established by this conceptual paper.

## 14 Open licensing and attribution

The intended license for this founding documentation is Creative Commons Attribution 4.0 International (CC BY 4.0), subject to the author's approval before public release. It permits sharing and adaptation of licensed material, including commercial reuse, subject to its terms.

License text: https://creativecommons.org/licenses/by/4.0/

Suggested attribution: Based on Argument-as-a-Service (AaaS), by Michael Oscar Eneji (PHEN), version 1.0, CC BY 4.0. Include the source and license link and identify modifications where required. A DOI may be added to the citation after publication.

Future original software may use Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0). No software is released by this paper. Third-party material retains its own licensing terms; the author can license only rights they control. Copyright attribution obligations do not automatically extend to independently implemented abstract ideas. The framework encourages scholarly credit beyond the minimum legal requirements, without claiming exclusive control of the field.

## 15 Governance and future development

PHEN is the founding institutional affiliation. The proposed governance approach preserves dated releases, documents changes, invites critique and distinguishes founding authorship from subsequent contributions. No formal standards body or independent certification authority is claimed to exist.

Future revisions should identify their authors, scope, rationale and compatibility implications. Contributions should disclose applicable licenses and conflicts of interest. Safety defects should have a documented reporting and review process. Historical releases should remain accessible so citations refer to stable versions.

The research agenda includes low-risk pilot evaluation, interoperable case representations, privacy-preserving workflows and assessment of human escalation. Progress should be judged by evidence rather than the number of implementations. The framework is intentionally open to correction.

The founding record establishes authorship of this document and its stated proposal. Public deposit will provide a dated, citable record; it will not independently establish patent novelty or ownership of all related ideas.

## 16 References and founding declaration

[1] Trescak, Tomas, Carles Sierra, Simeon Simoff, and Ramon Lopez de Mantaras. 2014. Dispute Resolution Using Argumentation-Based Mediation. arXiv:1409.4164. https://arxiv.org/abs/1409.4164

[2] Westermann, Hannes, Jaromir Savelka, and Karim Benyekhlef. 2023. LLMediator: GPT-4 Assisted Online Dispute Resolution. arXiv:2307.16732. https://arxiv.org/abs/2307.16732

[3] ArgServices: A Microservice-Based Architecture for Argumentation Machines. 2024. https://doi.org/10.1007/978-3-031-63536-6_21

[4] Tan, Jinzhe, et al. 2024. Robots in the Middle: Evaluating LLMs in Dispute Resolution. https://doi.org/10.3233/FAIA241243

**Acknowledgments.** The founding author recognizes the researchers and developers whose work provides context and foundations for this proposal. Citation does not imply endorsement, collaboration or use of their software.

**Founding declaration (for author approval).** I, Michael Oscar Eneji, propose Argument-as-a-Service as an open framework for making disagreement more constructive, accessible and accountable. I invite researchers, developers, entrepreneurs and institutions to examine, criticize and build upon this work with appropriate attribution. I recognize the contributions of earlier researchers and the rights of independent creators.

**Suggested citation:** Eneji, M. O. (2026). Argument-as-a-Service (AaaS): An Open Framework for Argument Intelligence, Structured Disagreement and Digital Conflict Resolution (v1.0). PHEN. DOI: https://doi.org/10.5281/zenodo.25583517. Publication date: 23 December 2026. AI assistance was used in drafting.
