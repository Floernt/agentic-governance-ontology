# Agentic Governance Ontology (AGO)

**An ontology of the power to act entrusted to AI agents in an organisation**

Version 1.0 · 16 December 2026 · Florian Ernotte

© Florian Ernotte. This text is licensed under [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.en).

English translation of the [French original](AGO-whitepaper.md). If the two versions differ, the French text prevails. Quotations from Belgian law and from Sieyès were translated for this version; quotations from EU law come from the official English text.

> Definitions are neutral. Opinions are stated in the first person.

---

## Abstract

An AI agent can send an email, change a file, commit an expense or hand a task to another agent. The tools that control these actions are improving quickly. They say less about where the power being exercised comes from: who entrusted it, in what capacity, and who can take it back.

The Agentic Governance Ontology (AGO) describes that power. It defines 19 concepts and 30 relations, arranged in five strata, from the constitution of an organisation down to the execution of an action. Its central object is the agentic mandate: the act by which an authorised person or body entrusts an agent with a mission, bounded powers and a duration. Its starting principle fits in one sentence: the technical capability to act does not confer the legitimacy to act.

AGO stresses two points. It goes back beyond the designated accountable person, to the body that establishes that person's authority and to the foundation of that body. It also asks whether the organisation retains the knowledge and the ability needed to challenge its agents, stop them and work without them. Other work addresses one or the other of these points; section 12 presents it briefly.

AGO is intended for organisations and for those who advise them. The goal is operational compliance, with the law and with the constitution the organisation has given itself. AGO is a means to that end: shared concepts to define the contours of each mandate, and to build governance suited to each organisation.

The ontology is conceptual. It relies on a documentary kit (v0.3), which is not published. It does not (yet) have a formal, machine-readable version.

---

## 1 Introduction

### 1.1 From models that answer to agents that act

By agent, I mean here a large language model that has been given tools. These tools allow it to act outside the conversation: read a mailbox, write to a database, call a service, launch another agent.

Two properties combine. The agent itself chooses some of the steps that lead to the objective. Its outputs are not deterministic: the same request can produce different actions. A conventional software integration executes a sequence of operations fixed in advance; an agent composes its own.

Errors can then change in nature. A model that is wrong produces a bad text, which someone can read before using it. An agent that is wrong can work on the wrong file, send a document to the wrong person or consult records to which its task gave it no access.

AI governance was built around models and their uses: which tools are allowed, with which data, for what. These questions are relevant to many AI systems. Agents add many others, which are the subject of this text: **how does an organisation entrust a power to act to a computer system, and how does it keep that system under its control?**

| AI governance | Agentic governance |
|---|---|
| Governing models | Governing computational agents |
| Controlling outputs | Controlling actions and their consequences |
| Framing uses | Framing delegations |
| Managing users | Managing human and non-human identities |
| Authorising a deployment | Framing each action, at the moment it is proposed |
| Documenting compliance | Showing where the power to act comes from |

### 1.2 Why an ontology rather than a glossary

An ontology, according to Gruber's definition (1993), is the explicit specification of a conceptualisation, that is, of a simplified view of the world adopted for a given purpose. A glossary defines words. An ontology names the things in a domain and the relations between them. Those who adopt it commit to using its terms consistently. Gruber specifies the scope of that commitment: it guarantees consistency, not completeness. AGO therefore does not promise to answer every question about the power of agents.

Gruber also expects an ontology to have formal axioms, in addition to definitions in ordinary language. AGO does not have any yet (section 13).

I see two reasons for an ontology in the case of agents.

**The first has to do with what organisations did not write down.** An organisation made up of humans can leave many rules implicit. Its members arrive with rules learned elsewhere, in their family, at school, and the law frames their life in common. Take an ordinary case: in a department, everyone knows which manager approves a refund above a certain amount, and that rule is not always recorded. An agent connected to the department's tools does not know it. It has to be written down for the agent, with provision for what happens if the agent does not comply.

Organisations did not wait for agents to formalise their powers: articles of association, delegations of signature and internal control procedures have done so for a long time. The need is therefore an old one. What is new, in my view, is the obligation to go down to the level of the action. Between the rule and the act, there used to be a person who understood, adapted or refused. When the text overlooked a case, a colleague filled the gap. And a delegation addressed a function, whereas an agent requires the action, the resource and the moment. Payroll software also applies rules without an interpreter, but it follows steps fixed in advance; an agent chooses some of its own.

Can all this tacit knowledge be put in writing? Michael Polanyi summed up the difficulty in one sentence: "we can know more than we can tell" (*The Tacit Dimension*, 1966). I regard complete formalisation as an ideal, difficult to reach, which must nevertheless be pursued. The reason is control: compliance with a rule can only be verified if the rule has been stated. What has not been written does not amount to permission: when information is missing, the rules of the kit provide for a refusal or a referral to a person, never an implicit authorisation.

**The second has to do with labels.** A company appoints a "Chief AI Officer", creates a committee, adopts a charter. These titles do not say who can put an agent into service, who can stop it, or who answers for its acts. An ontology makes it necessary to characterise the function behind the title: its powers, its limits, its links with others.

### 1.3 Definition and objectives

> Agentic governance means the set of institutional, normative, organisational, technical and cognitive structures through which an organisation constitutes, distributes, frames, supervises and revises the power to act entrusted to computational agents, individually and collectively, in the pursuit of determined purposes.

Three functions follow:

- **constitute**: define the actors, institutions, roles and powers;
- **direct**: determine the purposes, norms and expected behaviour;
- **control**: verify, limit, correct and withdraw the powers granted.

Governance comes before orchestration. Distributing tasks among agents presupposes that someone has decided which powers may be distributed.

**The goal is operational compliance.** By this I mean compliance with the law and with the constitution the organisation has given itself. The second matters as much as the first, because the law leaves a great deal of room here. AI-specific rules prohibit or regulate certain uses (section 12.8). Few binding rules address agentic systems as such. For the rest, ordinary law and general instruments apply, including the GDPR. The organisation must therefore write a good part of its rules itself.

Agentic AI takes the form of a mandate relationship between a person and an agent, in the functional sense specified in section 5.2. Its contours have to be defined. This is where the ontology is useful: it gives an overview of the concepts to be included in the definition of that mandate.

AGO aims to:

- give lawyers, technical teams and management a shared vocabulary for the power entrusted to agents;
- link each action of an agent to a mandate, a purpose and a human authority;
- make visible the powers that no one has formally granted;
- enable an organisation, and those who support it, to build governance of its own;
- keep the governance effort proportionate to the possible consequences;
- preserve people's ability to understand, challenge, stop and take back the activity.

### 1.4 What AGO does not do

AGO describes the power to act. It leaves out of its scope:

- **building agents.** Models, instructions and development tools are a matter of implementation.
- **describing work.** Objectives, plans, tasks and outcomes are modelled in detail by the Agentic Ontology of Work (section 12.1).
- **enforcing controls.** An ontology does not prevent any agent from acting. Blocking is the job of a policy engine and a gateway.
- **legal characterisation.** The agentic mandate is a functional object. It does not prejudge whether a mandate exists within the meaning of civil law, or to whom acts are attributed. **The agent is not treated as a person**.
- **compliance.** Applying AGO does not guarantee compliance with any legal text.

### 1.5 Status of this version

| Element | Status at 16 December 2026 |
|---|---|
| Conceptual core (19 concepts, 5 strata, 12 dimensions) | Proposed, without external review |
| Relations | 30 |
| Invariants | 14 proposed, partly covered by the rules of the kit |
| Autonomy levels | Five levels per capability, from A0 to A4, untested |
| Documentary kit | v0.3, unpublished; templates to be adapted and adopted |
| Formal version (OWL, SHACL) | None |
| Testing in an organisation | To be done |

Agentic governance is itself a field under construction. Methods are published quickly and remain, in my view, exploratory, especially on the origin of the power entrusted. This text is no exception to that exploratory phase.

---

## 2 Design principles

AGO rests on eight principles. The first six extend articles 3 to 7 and 14 of the kit's model constitution. The kit, which is not published, translates the ontology into document templates. Its elements are cited by their code: `RULE` for a rule, `POL` for a policy, `DEP` for a deployment step, `TPL` for a record template, and three letters followed by a number for a concept (`AUT-02`). The text can be understood without consulting them.

**Principle 1: capability is not authorisation.** That an agent knows how to carry out an action and has the necessary access says nothing about its right to carry it out (article 4).

**Principle 2: every power has a human source.** Each power exercised by an agent goes back, through a verifiable chain, to an authorised human authority (article 3), then to the body that established that authority. The chain stops at a foundation external to AGO, the law or the articles of association (section 3.4).

**Principle 3: an entrusted power is bounded and revocable.** It has an object, a scope, a duration and a way of coming to an end (article 5).

**Principle 4: delegating adds no power.** An agent transmits no more than it has received (article 6), and can delegate only if its mandate allows it to.

**Principle 5: whoever acts does not decide on their own limits.** Execution and control are separate. An operational agent does not, on its own, change the rules that set its powers (article 7).

**Principle 6: people stay in control.** Governance is also judged by what humans remain able to understand, decide and take back (article 14).

**Principle 7: the effort is proportionate.** The same questions arise for every organisation. The volume of documents and the intensity of controls vary with the decisions taken and/or the possible consequences.

**Principle 8: the ontology is independent of vendors and of legal texts.** It does not adopt any platform's model. Applicable law enters it as a source of norms, to be characterised case by case, and takes precedence over any internal rule (article 1).

---

## 3 The five strata and the twelve dimensions

### 3.1 The strata

AGO arranges its concepts in five strata, from the origin of power to its exercise.

| Stratum | What is decided there | Concepts |
|---|---|---|
| **N5 Constitutional** | The principles that agents cannot change and the purposes of the organisation | Constitution, Constituent body, Institution, Purpose |
| **N4 Institutional** | Within the framework set by N5: who adopts policies, accepts risks, authorises, arbitrates and answers | Authority, Policy, Rule, Accountable human |
| **N3 Organisational** | Who does what, under which mandate | Mandate, Agent, Role |
| **N2 Orchestration and control** | Whether a given action is permitted, now, and how this is proven | Decision, Control, Evidence |
| **N1 Execution** | What actually happens | Capability, Tool, Action, Resource, Effect |

Two flows run through them. Powers and constraints go down. Results, evidence, incidents and requests for revision go up.

```
   powers                                                     evidence
   and constraints                                            and incidents
        │                                                          ▲
        │    N5  Constitutional     principles, purposes           │
        │    N4  Institutional      authorities, policies, rules   │
        │    N3  Organisational     mandates, agents, roles        │
        │    N2  Orchestration      decisions, controls, evidence  │
        │        and control                                       │
        │    N1  Execution          actions, resources, effects    │
        ▼                                                          │
```

The order of the strata is that of the rules: what is decided at one level binds the levels below. It does not rank people and does not reproduce the organisation chart. The same person may intervene at several levels, provided they state in what capacity. In a small company, the manager may adopt the constitution, issue the mandates, answer for the agents and approve their actions. The intermediate levels come into their own in a large organisation. In a small one, they can be merged: a short charter serves as both constitution and policy, and the same person lays down the rule, issues the mandate and answers for the agent. Nor do the strata describe a software architecture.

### 3.2 The dimensions

The twelve dimensions are the questions to put to any organisation that deploys agents. The kit breaks them down into numbered concepts (GOV-01, AUT-02, etc.).

| Code | Dimension | Question |
|---|---|---|
| GOV | Constitutional | Who establishes and revises the rules? |
| TEL | Teleological | Why act? |
| ACT | Actors | Who acts, and who answers for it? |
| AUT | Authority | On whose behalf, by virtue of what power? |
| NOR | Normative | Under which rules? |
| CAP | Capabilities | With what means? |
| EXE | Operational | How is the action carried out? |
| ORG | Organisational | How are the agents organised? |
| EPI | Epistemic | On the basis of what knowledge? |
| RSK | Risk and resilience | What can happen? |
| ASS | Assurance | How can it be verified and demonstrated? |
| HUM | Human agency | What real power do people retain? |

The strata locate, the dimensions question. Three dimensions have no concept of their own among the nineteen: ORG, EPI and RSK. The epistemic dimension calls for further work, because an agent that records false information in a shared memory can turn it into a reference for the others.

### 3.3 Why start from the top

According to the vendor documentation consulted in December 2026, the available tools mainly cover strata N2 and N1: registries, agent identities, gateways, runtime policies, logs. Usage policies and compliance frameworks deal rather with strata N4 and N3, through documents. Two things are missing most often: stratum N5, and the link between the rule applied at the bottom and the act that adopted it at the top. AGO is about that link. This observation comes from reading, not from a systematic survey of the market, and work such as TAME (section 12.2) already has a constitutional layer.

A poorly designed upper stratum is paid for lower down. A gateway that applies a policy perfectly does not say whether the person who wrote it had the power to do so. If two departments have configured conflicting rules, the engine will apply one of them, without anyone having arbitrated. The technical control works and the governance is out of balance.

The reverse is also true. A constitution without control at execution remains a (mere) declaration.

### 3.4 Who establishes authority

The strata go from top to bottom, and this presentation conceals a difficulty. The constitution (N5) empowers the authorities (N4). Yet someone has to adopt the constitution. If it is an authority in stratum N4, it writes the text from which it draws its own power. If it is an entity placed above, we have to say who established that entity, and the question repeats itself endlessly.

Four answers are possible.

| Answer | What it offers | Difficulty |
|---|---|---|
| The N4 authority adopts the constitution | A simple model | A circle: each founds the other |
| A higher committee adopts it | A distinct author | A regress: who established the committee? |
| The people concerned recognise it | A basis in consent | It helps a text gain acceptance, but does not designate who may adopt it |
| A body that draws its power from an external source adopts it | A distinct author and a stopping point | That source has to be identified and verified |

AGO adopts the fourth. It combines a distinction and a stopping point.

**The distinction: constituent power and constituted powers.** It comes from constitutional law. Sieyès wrote in 1789 that "the constitution is not the work of the constituted power, but of the constituent power", and added: "No kind of delegated power can change anything in the conditions of its delegation" (*Qu'est-ce que le Tiers-État ?*, chapter V). The constituent body, in N5, adopts and revises the constitution. The authorities, in N4, exercise the powers it assigns to them and do not modify it. Sieyès's second sentence holds at every level of AGO: for the authority in relation to the constitution, for the agent in relation to its mandate.

**The stopping point: an external foundation.** The constituent body is not created by the agentic constitution. It exists before it, and draws its power from the law and from the organisation's articles of association. Take a Belgian company. Under article 2:49 of the Code of Companies and Associations, "legal persons act through their bodies, whose powers are determined by this Code, the object and the articles of association". In an SRL (private limited company), each director has the power to carry out "all acts necessary or useful for achieving the object of the company, except those which the law reserves to the general meeting" (article 5:73, § 1), and the articles of association may set up a collegiate body. Comparable rules apply to the board of directors of an SA (public limited company, article 7:93, § 1) and to the governing body of an ASBL (non-profit association, article 9:7, § 1). The constituent body will therefore, in principle, be the management body: agentic governance is essentially about operations. If a provision required a company's articles of association to be amended, that amendment would fall to the general meeting (articles 5:100 for the SRL and 7:153 for the SA). This situation seems marginal to me. A public authority will look for its own foundation in the texts that organise it.

```
   Outside AGO   Applicable law, articles of association, founding act
                            │ found
                            ▼
   N5            Constituent body ── adopts and revises ──▶ Constitution
                                                                  │ empowers
                                                                  ▼
   N4                                                         Authority ── issues ──▶ Mandate (N3)
```

The loop is broken because the chain leaves the model. The agentic constitution is the highest norm in the governance of agents. It is not the highest norm of the organisation: it remains subject to the law and to the articles of association. The first article of the model constitution already lays down the "primacy of applicable law and legitimate commitments".

**And the foundation of the law itself?** The question of regress also arises for a legal order, and legal theory has discussed it at length. Kelsen stops the chain at a basic norm, presupposed to be valid without being laid down by another. Hart stops it at a rule of recognition, which holds because the officials of the system accept it. AGO does not have to settle this debate. It is enough for AGO that the power of the body is established by a source a third party can consult.

**Three rules follow.**

1. *The foundation is cited.* The adoption decision mentions the statutory provision or the clause of the articles of association from which the body draws its power.
2. *The capacity is declared.* The strata distinguish functions, not people. In a small company, the sole director adopts the constitution, then issues mandates. They then act in two capacities, and each act says which one. As an authority, they are bound by the constitution as long as they have not revised it under the prescribed procedure.
3. *No one empowers themselves.* An authority that needs a new power requests it from the constituent body, just as an agent requests it from an authority.

**What this solution does not settle.** It establishes that the body has the power to adopt the constitution. It does not say whether those who will have to follow it will regard it as just, or whether they had a say. Validity and legitimacy are two questions, and AGO deals only with the first. The second belongs to a political discussion, in the original sense of the term, which the members of the organisation conduct among themselves. It is not for an ontology of agentic governance to settle it.

---

## 4 The nineteen concepts

This section defines each concept: what it is, why it exists, its main attributes and the relations that start from it. The attributes show, in brackets, the name of the field in the templates of kit v0.3. The relations carry the number used in the table in section 6.2.

### 4.1 Constitution
*Stratum N5 · dimension GOV · GOV-01*

**Definition.** Supreme internal norm that sets the principles, the authorities and the revision procedure.

**Rationale.** Placing certain rules beyond the reach of agents and of those who operate them day to day.

| Attribute | Description |
|---|---|
| Version (`version`) | Dated version of the adopted text |
| Adoption (`approved_by`, `approved_at`) | Constituent body and date |
| Policies (`policies`) | Policies that follow from it |

**Relations.** R21 empowers: Authority. R25 frames: Purpose.

**Notes.** The kit offers a template in fifteen articles. It has no value until the organisation's constituent body has adopted it. The word has a homonym: model vendors use "constitution" for the text that describes the values and behaviour expected of their model. That text comes from the vendor and shapes the model. The one at issue here comes from the organisation and determines who may entrust a power.

### 4.2 Constituent body
*Stratum N5 · dimension GOV · GOV-03, GOV-05*

**Definition.** Body or person that adopts and revises the constitution, by virtue of a power that the constitution does not give it.

**Rationale.** Giving the constitution an author distinct from the authorities it empowers, and stopping the chain of empowerments at a verifiable foundation.

| Attribute | Description |
|---|---|
| Holder | Identified body or person |
| External foundation | Statutory provision, articles of association or founding act from which it draws its power |
| Reserved domain | What it alone decides: adopting and revising the constitution, creating or abolishing an authority |
| Preparation | Person or committee in charge of drafting and proposing |
| Revision procedure | Who proposes, who decides, with what record |

**Relations.** R32 adopts and revises: Constitution. R33 belongs to: Institution.

**Notes.** The external foundation is mandatory. A reference to the agentic constitution itself is not admissible. Preparation may be entrusted to a committee, adoption may not. The kit has no template for this concept: GOV-03 defines a governance body in the broad sense, GOV-05 the amendment procedure. Section 3.4 explains why it was added.

### 4.3 Institution
*Stratum N5 · dimension GOV · GOV-02*

**Definition.** Organisation in which powers are constituted and exercised.

**Rationale.** Designating the entity on whose behalf the agents act.

| Attribute | Description |
|---|---|
| Name (`legal_name`) | Legal entity concerned |
| Jurisdiction (`jurisdiction`) | Law applicable to the entity |
| Scope (`scope`) | Part of the organisation covered |
| Risk appetite (`risk_appetite`) | Risk the organisation accepts |

**Relations.** R1 is governed by: Constitution.

### 4.4 Purpose
*Stratum N5 · dimension TEL · TEL-02*

**Definition.** Reason for which an activity exists.

**Rationale.** Making it possible to judge an action by something other than its technical success.

**Attributes.** Purpose has no template of its own in the kit. It is a field of the mandate and of the use case (`purpose`), supplemented by success criteria (`success_criteria`).

**Relations.** No relation starts from it.

**Notes.** Defining success is an act of governance. The example in section 11 shows its effect.

### 4.5 Authority
*Stratum N4 · dimension AUT · AUT-01*

**Definition.** Institutional power to decide or to confer powers, exercised by an identified person or body.

**Rationale.** Giving each mandate an empowered author. Authority is a constituted power: it draws its competence from the constitution and does not modify it.

| Attribute | Description |
|---|---|
| Human function (`human_role`) | Person or body |
| Institutional competence (`competence`) | Decision-making domain |
| Limits (`delegation_limits`) | What it cannot delegate |
| Substitute (`alternate`) | Who replaces it |

**Relations.** R2 lays down: Policy. R3 issues: Mandate. R22 acts on behalf of: Institution. R24 designates as accountable: Accountable human.

**Notes.** The authority that issues a mandate is not always the one that lays down the policy. A member of the organisation may give an agent a mandate within the limits of the powers of their function, if the policy allows it. They then act as an authority for that act, and for that act alone (section 5.3).

### 4.6 Policy
*Stratum N4 · dimension NOR · NOR-02*

**Definition.** Set of approved prescriptions for a given scope.

**Rationale.** Translating the constitution into choices that apply to a theme: data, delegation, supervision.

| Attribute | Description |
|---|---|
| Owner (`owner`) | Who keeps it up to date |
| Foundation (`governed_by`) | Higher text |
| Approval (`approved_by`, `approved_at`) | Authority and date |
| Rules (`rules`) | Rules that apply it |

**Relations.** R23 is subordinate to: Constitution.

### 4.7 Rule
*Stratum N4 · dimension NOR · NOR-03*

**Definition.** Atomic prescription with conditions and effects.

**Rationale.** Making a policy verifiable at the moment of an action.

| Attribute | Description |
|---|---|
| Condition (`condition`) | Situation addressed |
| Effect (`effect`) | Refusal or referral for review |
| Priority (`priority`) | Order in case of conflict |
| Enforcement status (`enforcement_status`) | Is the rule actually applied? |

**Relations.** R27 derives from: Policy.

**Notes.** The twelve rules of the kit are written as pseudo-expressions. None can be executed as it stands.

### 4.8 Accountable human
*Stratum N4 · dimension HUM · ACT-07, HUM-02*

**Definition.** Person charged with accounting for an activity and able to intervene in it.

**Rationale.** Ensuring that no agent acts without someone answering for it.

**Attributes.** The accountable human appears in the `owner` field of the kit's records. Their powers are found in the corresponding authority record, their skills in the role record (`required_competencies`).

**Relations.** R19 may suspend: Agent. R20 accounts for: Action.

**Notes.** The accountable human should be a named person. A team, a title or a technical account cannot give an account, and the AAF expressly excludes them (control 2.1). Their departure must lead to a replacement or to the suspension of the agent, whereas the kit provides for a substitute without dealing with departure.

The accountable human is designated by an authority, directly or through a policy it lays down. Since they account for the action (R20), they must supervise its control: this task follows from their accountability and has no relation of its own.

This concept brings together the designated accountable person and the supervisor. Separating them may become necessary in a large organisation. The mandator answers for the decision to entrust the power, the accountable human answers for its use: they may be the same person.

### 4.9 Mandate
*Stratum N3 · dimension AUT · AUT-02*

**Definition.** Contextualised assignment of a mission and powers to an agent, by an empowered person or body, the mandator.

**Rationale.** Linking human intention to computer action. This is the central object of AGO.

**Attributes.** They are set out in section 5.2.

**Relations.** R4 is assigned to: Agent. R5 pursues: Purpose. R6 authorises: Action. R7 is constrained by: Policy.

### 4.10 Agent
*Stratum N3 · dimension ACT · ACT-03, ACT-04*

**Definition.** System that carries out operations with varying autonomy.

**Rationale.** Distinguishing the computational actor from the person who employs it and from the software that makes it run.

| Attribute | Description |
|---|---|
| Technical identity (`technical_identity`) | Verifiable identifier, specific to the agent |
| Owner (`owner`) | Human who answers for it |
| Roles (`roles`) | Functions held |
| Model version (`model_version`) | Version in service |
| Tools (`tools`) | Connected tools |
| Autonomy (`autonomy`) | Level per capability (section 7) |
| Lifecycle (`lifecycle`) | State of the agent, from proposal to retirement |

**Relations.** R8 holds: Role. R9 has: Capability. R10 proposes: Action. R11 sub-delegates to: Agent.

**Notes.** The agent proposes an action. The mandate and the decision determine whether it may take place.

### 4.11 Role
*Stratum N3 · dimension ACT · ACT-06*

**Definition.** Organisational function independent of whoever holds it.

**Rationale.** Attaching a mission to a function, so that an agent can be replaced without rewriting the organisation.

| Attribute | Description |
|---|---|
| Mission (`mission`) | What the role must accomplish |
| Permitted and prohibited actions (`allowed_actions`, `prohibited_actions`) | Framework common to its holders |
| Required skills (`required_competencies`) | Conditions for holding it |

**Relations.** R29 belongs to: Institution.

**Notes.** Holding a role does not amount to having a mandate. The role describes a function, the mandate entrusts a power.

### 4.12 Decision
*Stratum N2 · dimension EXE · EXE-04*

**Definition.** Result, independent of the agent, of the evaluation of a proposed action.

**Rationale.** Separating what the agent wants to do from what it is authorised to do.

| Attribute | Description |
|---|---|
| Result (`decision`) | Authorised, refused, pending |
| Mandate invoked (`mandate`) | Foundation of the power |
| Action concerned (`action_reference`) | Exact action |
| Digest (`artifact_digest`) | Exact version of the approved content |
| Validity (`decided_at`, `valid_until`) | Moment and duration |

**Relations.** R15 authorises the execution of: Action. R16 applies: Rule.

**Notes.** Authorisation is not a separate concept: it is the content of a favourable decision, which already designates the exact action, the version of the content and a period of validity. The action is the execution of that decision. A decision concerns one action, and only one: repeating the same dispatch requires a new decision.

The kit's template records human decisions (EXE-08). Automated decisions are a matter for the policy engine and its logs.

### 4.13 Control
*Stratum N2 · dimension ASS · ASS-01*

**Definition.** Preventive, detective or corrective measure.

**Rationale.** Verifying an action through a channel the agent does not control.

| Attribute | Description |
|---|---|
| Type (`control_type`) | Preventive, detective or corrective |
| Rules and risks addressed (`rules`, `risks`) | What it applies and what it reduces |
| Implementation (`implementation_status`) | Actual or declared |
| Test (`test_status`, `test_date`) | Result and date |

**Relations.** R17 evaluates: Action. R30 is supported by: Evidence.

**Notes.** An instruction given to the agent in its prompt is not an independent control. A guardian agent (ORG-04) can contribute to control without replacing it.

### 4.14 Evidence
*Stratum N2 · dimension ASS · ASS-05*

**Definition.** Item that supports a claim of control, with its limits.

**Rationale.** Enabling a third party to verify what happened.

| Attribute | Description |
|---|---|
| Origin (`source_reference`) | System or person that produced it |
| Digest (`digest`) | Means of verifying its integrity |
| Date (`collected_at`) | Moment of collection |
| Retention (`retention`) | Duration and basis |

**Relations.** R18 attests: Action.

**Notes.** Evidence is sufficient for a specific claim, never in general. Four conditions must be met:

1. the criterion is written before the result, and the answer is yes or no;
2. neither the agent nor its accountable human can alter the item;
3. it records the actual effect, and not only the sending of the order;
4. it is dated, and it loses its value at the first significant change.

The explanation an agent gives for its choice is a statement, not evidence. In a small structure where one person administers everything, the second condition requires the help of a third party.

### 4.15 Capability
*Stratum N1 · dimension CAP · CAP-01*

**Definition.** Technical ability to perform an operation.

**Rationale.** Naming what the agent knows how to do, so as not to confuse it with what it has the right to do.

**Attributes.** The kit has no dedicated template. Capabilities can be read from the agent's tools and access rights.

**Relations.** No relation starts from it.

**Notes.** No relation directly links Capability and Action. The first principle can be read in this: knowing how to do something leads to action only by way of the mandate and the decision.

### 4.16 Tool
*Stratum N1 · dimension CAP · CAP-03*

**Definition.** Interface enabling a specific operation: an API, an MCP server, a connector.

**Rationale.** Identifying the means by which an agent reaches the outside world.

**Attributes.** The kit describes it through the resource record and the vendor record. The approved version matters: a tool can change without changing its name.

**Relations.** No relation starts from it.

### 4.17 Action
*Stratum N1 · dimension EXE · EXE-03, EXE-05*

**Definition.** Operation that an agent proposes, then carries out if it is authorised.

**Rationale.** Providing the unit to which the mandate, the decision, the effect and the evidence are attached.

**Attributes.** Agent, operation, resource concerned, purpose invoked, mandate invoked, date. These data live in the execution logs, outside the kit.

**Relations.** R12 uses: Tool. R13 affects: Resource. R14 produces: Effect.

**Notes.** The kit distinguishes the proposal (EXE-03) from the executed action (EXE-05). The core merges them to remain readable.

### 4.18 Resource
*Stratum N1 · dimension CAP · CAP-05*

**Definition.** Object or service that can be consulted or modified.

**Rationale.** Stating what a power bears on.

| Attribute | Description |
|---|---|
| Classification (`classification`) | Sensitivity |
| Approved destinations (`approved_destinations`) | Where the data may go |
| Access (`access_scope`) | Extent of access |
| Provider (`provider`) | Third party concerned |

**Relations.** No relation starts from it.

### 4.19 Effect
*Stratum N1 · dimension EXE · EXE-07*

**Definition.** Actual change or consequence of an activity.

**Rationale.** Distinguishing what the agent did from what resulted from it. An email sent is an action. The contract its recipient believes to have been concluded is an effect.

**Attributes.** Nature, persons or resources affected, reversibility, planned remedy (EXE-09).

**Relations.** No relation starts from it.

---

## 5 Agentic power

### 5.1 Five notions not to be confused

| Notion | What it says | Example |
|---|---|---|
| **Capability** | What the agent is technically able to do | It knows how to send an email |
| **Institutional competence** | The domain in which an actor is empowered to intervene | Sales management decides on quotes |
| **Authority** | The power to decide or to confer a power | Sales management entrusts follow-ups to an agent |
| **Mandate** | The mission entrusted and its powers | Follow up on quotes left unanswered, until 31 March |
| **Decision** | What authorises, or does not authorise, this particular action | Sending this email to this recipient, now, is authorised |

Let us illustrate. An agent may know how to send an email and hold the necessary credentials, without being authorised to send that one as part of its mission. An installation may be content with one question: does the agent have access to the mailbox? AGO asks four more.

One word calls for caution. "Competence" means both a decision-making domain and a human ability. This text uses "institutional competence" for the first sense and "skills" for the second.

### 5.2 The agentic mandate

| Attribute | Description | Kit field |
|---|---|---|
| Mandator | Person or body that issues the mandate | `issuer` |
| Delegate | Agent that receives it | `delegate` |
| Purpose | Why this power is entrusted | `purpose` |
| Objective | Expected result | absent |
| Permitted actions | Positive list | `allowed_actions` |
| Prohibited actions | Express exclusions | `prohibited_actions` |
| Resources | What it bears on | `resources` |
| Conditions | Facts that must be present at the time of acting | absent |
| Budget | Expenditure and number of actions | `budget_eur`, `max_actions` |
| Human approval | Cases in which a person must approve | `approval_conditions` |
| Sub-delegation | Permitted or not, and down to what level | `delegation_allowed`, `max_delegation_depth` |
| Parent mandate | Mandate from which this one derives | `parent_mandate` |
| Duration | Start and end | `valid_from`, `valid_until` |
| Revocation | Who ends it, and how | `revocable` (yes or no only) |
| Evidence | What must be kept | absent |
| Termination | Events that end it | absent |

A precise mandate also says when to act. "Send reminders to late-paying clients" leaves the agent to judge what late means. "Send one reminder to the client whose invoice has been unpaid for more than 30 days" sets a verifiable fact. The condition is checked at the time of execution: if the client has paid between the approval and the dispatch, the reminder does not go out.

**A faulty execution is read by going back up the chain.** Its cause generally lies in a faulty mandate, which may itself stem from a faulty rule, or even a faulty policy. An agent remains a system whose outputs vary, and an error can occur under a well-written mandate. But the first question is what the mandate said. This is why the whole chain, from the constitution to the outward-facing action, must be drafted with precision.

The mandate is the central point of that chain: it is where texts become a power to act. Its contours therefore require an extremely precise definition. One criterion makes it possible to check this: a person who did not draft the mandate must be able to say, from reading it alone, whether or not a given action is covered.

What is not written in the mandate is not permitted. Silence amounts to refusal, including for sub-delegation: without an express clause, the agent carries out the task itself or stops. The common law starts from a similar rule for human agents. The agent cannot in principle appoint a substitute (*delegatus non potest delegare*), save with the principal's consent or in unforeseen circumstances (Kolt, 2026).

The Belgian law of mandate will adopt the opposite presumption. Book 7 of the Civil Code, inserted by the Act of 22 July 2026, provides that "substitution is presumed to be authorised, unless proven otherwise" (article 7.4.35, § 2). The Act enters into force on the first day of the twelfth month following that of its publication (article 50), that is, on 1 September 2027. AGO departs from it: the rule on silence is here a governance choice, which applies within the organisation and to agents, and not the transposition of a rule of law. A Belgian organisation therefore has an interest in writing the prohibition on sub-delegating into each mandate, without relying on the silence of the text.

The word is borrowed from the law, and the borrowing has its limits. The agentic mandate is an object of internal governance: it says what the organisation intended to entrust. It does not say whether the organisation is bound towards a third party when the agent steps outside it. Technical frameworks respond to this situation with an upstream refusal. A lawyer will ask what happens when the refusal did not work and the act exists.

**An act outside the mandate is a matter for the law of liability.** Suppose a well-drafted mandate that limits discounts to 10%. The agent grants 20% to a client, who accepts. AGO does not invent a regime for this case, because the law already has one.

Between the mandator and the organisation, the answer depends on their relationship, contractual or non-contractual. Take a salaried employee in Belgium. If they cause damage to the employer or to third parties in the performance of their contract, they are "liable only for wilful misconduct and gross negligence". They are liable for slight negligence "only if it is, in their case, habitual rather than accidental" (article 18 of the Act of 3 July 1978 on employment contracts). A mandator who is not an employee is subject to other rules. The fact that the agent exceeded its mandate does not prove, in itself, a fault on the part of the mandator.

Towards the client, the question is whether the organisation is bound. It is a matter for the law of contract and representation, which AGO does not settle. Kolt (2026) has carried out a comparable examination based on the American law of agency, as an analytical grid and without arguing that this law applies as it stands to AI agents. AGO supplies the material for the discussion: what the mandate allowed, who had given it, what the agent did and when the organisation reacted.

### 5.3 The attenuation of powers

**The first link: from the person to the agent.** Take an example. An employee instructs an agent to make payments, although they themselves do not have the right to make any. The agent has technical access to the bank and a clear instruction. The mandate is nevertheless empty, because its author did not have that power to entrust. If $P_0$ denotes the powers of the person giving the mandate, and $P_1$ those of the first agent:

$$P_1 \subseteq P_0$$

To verify this inclusion, $P_0$ must be known. The organisation must therefore define upstream the rights and responsibilities of its members, by category: who may commit an expense and up to what amount, sign, publish, consult a given file. Many already do so in part, in delegations of signature or computer access rights. These documents answer two different questions. An access right says what a person can do in a piece of software. A delegation says what they have the power to decide.

**Who gives the mandate?** Whoever entrusts the task to the agent. Take an associate in a law firm who instructs an agent to draft written submissions, then to file them with the court registry. She is the mandator, not the partner who authorised the tool. She may entrust this filing if she herself has the power to file and if the organisation's policy allows it to be entrusted to an agent.

Inclusion is therefore an upper limit, and the policy adds a second one. If $A$ denotes the acts that the policy allows to be entrusted to an agent:

$$P_1 \subseteq P_0 \cap A$$

AGO does not draw up a universal list of acts prohibited to agents. Each organisation sets its own, in compliance with the law.

**The silence of the policy permits nothing.** If the policy authorises research and drafting without mentioning filing, the associate cannot entrust the filing to the agent. She may file herself, or ask the competent authority to supplement the policy. If she goes ahead regardless, her decision engages her responsibility within the organisation: she cannot rely on the silence of the text. The authority that left the policy silent also answers for that silence, since responsibility ultimately goes back up to it. The consequences, disciplinary or civil, are a matter for the applicable law.

This rule has a cost. Each new use waits for a decision, and some members will do without one and not say so. Keeping the policy up to date is therefore part of control.

**Practice is observed, it creates no power.** Before writing a mandate, it is useful to note how the task is actually done. An organisation chart may designate one person while everyone consults another. This finding informs the competent authority, which decides in writing: correct the practice, or change the text. In the second case, the power arises on that date, and not before.

**The following links: from one agent to another.**

When an agent entrusts part of its mission to another agent, it cannot transmit to it more powers than it holds under its own mandate. If $P_n$ is the scope of powers at level $n$ of the chain:

$$P_{n+1} \subseteq P_n$$

Inclusion applies to actions, resources and duration: the expiry of the derived mandate does not go beyond that of the parent mandate. It must remain true at the time of the action. If the parent mandate is revoked or expires, the mandates derived from it fall with it.

| Level | Actor | Powers |
|---|---|---|
| 0 | Human authority | Research, drafting, publication |
| 1 | Coordination agent | Research, drafting |
| 2 | Research agent | Research |
| 3 | Sub-agent | Read only |

Lawyers will recognise the maxim that no one can transfer more rights than they themselves have (*nemo plus juris ad alium transferre potest quam ipse habet*). AGO makes a functional transposition of it.

If an agent needs an additional power, it must request a new mandate from a competent authority. That power then comes from the new mandate, and the chain remains readable.

Inclusion is not enough for what can be counted. Ten sub-agents, each of which can spend as much as their parent, all comply with the rule, and together spend ten times the limit. For quantities (budget, number of actions, volume of data), the reasoning must be based on the sum. If $q_i$ is the share entrusted to sub-agent $i$ and $q_n$ the parent's limit:

$$\sum_i q_i \leq q_n$$

The budget is divided among the sub-agents, it is not copied. The work of Tzitzikas and Tsagkatakis (2026) lays down the same rule, and the AAF caps all the agents stemming from the same parent, at all times (control 4.14). The kit provides for this for the budget (RULE-04), not for other quantities.

There remains a case that neither inclusion nor the sum resolves: powers that are harmless separately, dangerous together. One sub-agent reads emails from outside, another has access to confidential files, a third can write to third parties. If they share a memory, their combination allows a leak that no mandate authorised.

**Control is placed at the exit.** Listing all dangerous combinations is impossible. AGO therefore starts from autonomy, set capability by capability (section 7). In this example, the first two agents read. The third can act on the outside world, and it is through that agent that the harm occurs. It is therefore on that agent that human control, or strong means of control and verification, must be imposed. This does not make the agent answerable for anything: responsibility remains with the people who give it its mandate and supervise it.

Two conditions make this control useful. The exit is recognised by the possible effect, not by the name of the agent: an agent tasked with reading emails, if it can open a link, can also transmit data to the outside. And whoever exercises control must know where the content comes from: an email that looks harmless may contain information drawn from a confidential file.

---

## 6 The relation model

### 6.1 The graph

```
Constituent body ── adopts and revises ───┐
                                          ▼
Institution ──── is governed by ────▶ Constitution
                                          │
                                          │ empowers
                                          ▼
                                      Authority ── lays down ─▶ Policy ◀── derives from ─── Rule
                                          │                      ▲                          ▲
                                          │ issues               │                          │ applies
                                          ▼                      │                          │
               Purpose ◀── pursues ─── Mandate ─ is constrained ─┘                      Decision
                                        │   │    by                                         │
                         is assigned to │   │ authorises                                    │ authorises
                                        ▼   └────────────────────┐                          │ the execution of
     Accountable                        │                        ▼                          │
     human ───────── may suspend ───▶ Agent ── proposes ──▶  Action  ◀──────────────────────┘
                                                              │  ▲
                                     uses, affects, produces  │  │  attests, evaluates
                                                              ▼  │
                                        Tool, Resource, Effect   Evidence, Control
```

The drawing shows only the main relations. The table in section 6.2 is complete.

In words:

- A **constituent body**, founded on the law and the articles of association, adopts and revises the **constitution**.
- An **institution** is governed by that constitution, which empowers **authorities** and frames **purposes**.
- An authority lays down **policies** and issues **mandates**.
- A mandate is assigned to an **agent**, pursues a purpose, authorises **actions** and remains constrained by policies.
- The agent proposes an action. A separate **decision** applies the **rules** and authorises, or does not authorise, its execution.
- The action uses a **tool**, affects a **resource** and produces an **effect**.
- **Evidence** attests the action. A **control** evaluates it.
- An **accountable human** accounts for it and may suspend the agent.

### 6.2 The thirty relations

Relations R1 to R20 come from the conceptual proposal of December 2026. The following ones mainly concern the upper part of the chain: where power comes from, and on whose behalf it is exercised. Three relations that had been considered were withdrawn (R26, R28 and R31); their numbers are not reassigned. The "Kit" column gives the corresponding property in the documentary graph, where it exists.

| # | From | Relation | To | Kit |
|---|---|---|---|---|
| R1 | Institution | is governed by | Constitution | `constitution` |
| R2 | Authority | lays down | Policy | `approved_by` (inverse) |
| R3 | Authority | issues | Mandate | `issuer` (inverse) |
| R4 | Mandate | is assigned to | Agent | `delegate` |
| R5 | Mandate | pursues | Purpose | `purpose` (text) |
| R6 | Mandate | authorises | Action | `allowed_actions` (text) |
| R7 | Mandate | is constrained by | Policy | `governed_by` |
| R8 | Agent | holds | Role | `roles` |
| R9 | Agent | has | Capability | |
| R10 | Agent | proposes | Action | |
| R11 | Agent | sub-delegates to | Agent | `parent_mandate` (indirect) |
| R12 | Action | uses | Tool | |
| R13 | Action | affects | Resource | |
| R14 | Action | produces | Effect | |
| R15 | Decision | authorises the execution of | Action | `action_reference` (text) |
| R16 | Decision | applies | Rule | |
| R17 | Control | evaluates | Action | |
| R18 | Evidence | attests | Action | |
| R19 | Accountable human | may suspend | Agent | |
| R20 | Accountable human | accounts for | Action | `owner` (indirect) |
| R21 | Constitution | empowers | Authority | |
| R22 | Authority | acts on behalf of | Institution | `organization` |
| R23 | Policy | is subordinate to | Constitution | `governed_by` |
| R24 | Authority | designates as accountable | Accountable human | |
| R25 | Constitution | frames | Purpose | |
| R27 | Rule | derives from | Policy | `governed_by` |
| R29 | Role | belongs to | Institution | `organization` |
| R30 | Control | is supported by | Evidence | `evidence` |
| R32 | Constituent body | adopts and revises | Constitution | `approved_by` (inverse) |
| R33 | Constituent body | belongs to | Institution | |

**What the kit does not link.** The kit links documents: policies, mandates, agent records, controls. The relations that concern execution, essentially R12 to R18, describe events. Their place is in the logs and the policy engine, which remain to be connected.

### 6.3 Tracing an action back

The model must make it possible to start from any action and go back to the origin of the power:

```
Action
  ├── authorised by a Decision, which applies a Rule, derived from a Policy
  └── covered by a Mandate
        ├── which pursues a Purpose
        ├── which derives, where applicable, from a parent mandate, up to the first in the chain
        └── issued by an Authority, empowered by the Constitution
              └── adopted by the Constituent body
                    └── founded on the law or the articles of association (outside AGO)
```

If a link is missing, the action took place without the organisation knowing who had permitted it. Noticing this is already a useful result.

### 6.4 The invariants

Invariants are statements that must remain true whatever the scope. AGO proposes them as design choices. They do not have the force of a legal obligation.

**An invariant admits no derogation.** Take a deadline that expires at midnight and a control that blocks the sending of a document. The competent person does not order the agent to go ahead regardless. They take back control and carry out the act themselves, within the limits of their own powers. They answer for it, without the system or the agent being involved.

The reason is operational. An automated system must stay within its rules. An instruction or derogation given in an emergency opens a breach: the agent would have to distinguish a legitimate exception from an abusive order, and that is what an attack tries to imitate. The organisation must therefore keep a human route for execution, with the access and skills it requires (section 8). Without it, the rule would be circumvented or the activity would stop. Changing an invariant requires revising the constitution.

**An ordinary rule is changed in the same form in which it was adopted.** Continental lawyers speak of parallelism of forms. Take an agent whose budget is limited to 500 euros. Before a week-long trade fair, the authority that set this ceiling may raise it to 2,000 euros for that period. The kit calls this an exception. It is a temporary modification of the rule, decided in advance by the competent authority, which the agent applies like any other rule. It carries an end date, on which the original rule resumes. Extending it requires a new decision, in the same form: a temporary modification does not replace the rule.

| # | Invariant | Kit rule | Coverage |
|---|---|---|---|
| INV-01 | No active agent without a registered identity | RULE-01 | Yes |
| INV-02 | No active agent without a designated accountable human | | Through the procedure (DEP-05) |
| INV-03 | No external action without a valid mandate | RULE-02, RULE-03 | Yes |
| INV-04 | No sub-delegation beyond the power received: actions, resources, duration and cumulative quantities | RULE-04 | Partial: accumulation is provided for only for the budget |
| INV-05 | No power without a revocation mechanism | RULE-02 | Partial |
| INV-06 | No operational agent extends its powers on its own | RULE-09 | Yes |
| INV-07 | No critical action, and no outward-facing action, without human control or strong verification, independent of the agent | RULE-06, RULE-12 | Partial |
| INV-08 | No significant effect without attribution and trace | RULE-12 | Partial |
| INV-09 | No substantial change, whether decided or undergone, without reassessment | | Through policy POL-10, for decided changes |
| INV-10 | No critical system without a means of suspension and a continuity plan | RULE-10 | Partial |
| INV-11 | No creation of an agent outside the authorisation procedure | RULE-01 | Partial |
| INV-12 | No transfer of authority between organisations without verification | | Through the procedure (DEP-07) |
| INV-13 | No mandate beyond the powers of its mandator or beyond what the policy allows to be entrusted | RULE-02 | Partial: empowerment is verified, not its extent |
| INV-14 | No power derived from content: a document, a message, a memory or another agent's response | | No |

"Yes" means that a rule is written in the kit. None is implemented by an engine to date. Three rules of the kit have no corresponding invariant: data flows, approved tools, provenance. These are ordinary rules, whose content is set and changed by the authority.

**Model changes made by the vendor (INV-09).** When the vendor announces a new version, the organisation is informed. Continuing to use the agent then becomes its decision, and reassessment is required as for any decided change.

There remains the change of which it is not notified. Some vendors undertake not to modify a model under the same identifier. Anthropic does so, while specifying that the infrastructure around the model may evolve and produce slight differences in behaviour. Other names always designate the latest available version. A 2023 study measured significant differences over three months under the same service name, and considered the updates opaque (Chen, Zaharia and Zou, 2023). This is a gap to be filled, by two means: an agreement that requires the vendor to give notice, and tests repeated periodically.

These tests have the same scope as INV-07. They target agents that can act outwards, where the organisation no longer controls what follows, and internal agents whose action is critical. An agent that sorts incoming emails sends nothing. If it misfiles an urgent email, a deadline may nevertheless be missed. Internal agents with no stakes of this kind are exempt.

### 6.5 What other frameworks reveal

Reading neighbouring frameworks reveals situations that the first twelve invariants did not cover, or covered poorly. The last column shows what was done about each one.

| Situation | Possible requirement | Source | Outcome |
|---|---|---|---|
| A person entrusts an agent with a power they do not have | No mandate exceeds the powers of its author | Section 5.3; RULE-02 verifies that the issuer is empowered, without comparing the extent of the powers | Included: INV-13 |
| A document, a web page or another agent's response contains an instruction | Content confers no power; only an authenticated mandate does | AAF 4.6 | Included: INV-14 |
| An agent combines uncontrolled content, sensitive data and outward action | This combination is prohibited, or declared and approved | AAF 4.12 | Addressed by control at the exit: section 5.3, INV-07 |
| The vendor changes the model without changing its name | A change undergone triggers the same reassessment as a decided change | AAF 3.7 | Included: INV-09 |
| An employee uses an agent that no one has declared | The inventory is reconciled with independent sources | AAF 5.8 | Not included: limit stated in section 15 |
| The action recorded as successful did not have the authorised effect | The observed effect is compared with the authorised action; what cannot be verified is treated as a discrepancy | Makama 6.3 | Included: sections 4.14 and 9 |
| The person who approves reads a summary written by the agent | The facts submitted for approval come from the control, and the agent's text is flagged as such | AAF 5.3, Makama 6.4 | Included: section 9 |

The first two rows seem to me the closest to the heart of AGO. The first extends the attenuation rule to people. The second says, for instructions received along the way, what the first principle says of capabilities: reading an order does not give the power to carry it out.

---

## 7 Autonomy, set capability by capability

People readily speak of an agent's level of autonomy, in the singular. Yet the same agent may search freely through documentation and be unable to send anything outside.

AGO therefore describes autonomy by a **vector**: one level per capability, for a given agent and mission. The kit's record template provides for eight capabilities:

| Capability | Kit field |
|---|---|
| Research | `research` |
| Planning | `planning` |
| Execution | `execution` |
| Communication | `communication` |
| Spending | `spending` |
| Delegation | `delegation` |
| Agent creation | `agent_creation` |
| Policy change | `policy_change` |

The last one should remain at level A0 for any operational agent, failing which INV-06 would be contradicted. Even a highly autonomous agent has no constituent power: it may reorganise its work, it does not decide on the principles that found its powers.

Each capability is given a level, which says who decides at the time of acting:

| Level | The agent | The person |
|---|---|---|
| **A0** | Does not have this power | Acts alone |
| **A1** | Proposes | Decides and executes |
| **A2** | Executes after approval | Approves each exact action |
| **A3** | Executes alone below a threshold | Approves above the threshold |
| **A4** | Executes alone within its mandate | Controls afterwards and answers for the result |

There is no higher level: an agent without limits would no longer have a mandate. At every level, responsibility remains human. For a critical or outward-facing action, INV-07 also applies: A4 is possible only if strong verification, independent of the agent, precedes the action. Moving up a level requires a decision by the authority; moving down is immediate.

This scale is a choice of method. Others exist:

| Scale | What it grades |
|---|---|
| Sheridan and Verplank (1978), ten levels | The place of the human in the decision |
| Parasuraman, Sheridan and Wickens (2000) | The automation of four functions, from acquisition to execution |
| SAE J3016, levels 0 to 5 | The sharing of driving between the driver and the vehicle |
| Feng, McDonald and Zhang (2025), five levels | The role of the user, from operator to observer |
| AOW v2.0 (2026), AL0 to AL4 | The autonomy permitted and the supervision required for a piece of work |
| AAF 1.0, control 3.6, without numbered levels | The consequence threshold above which an action awaits a decision |

The AAF adds an idea that this scale can accommodate: autonomy is earned. A level is granted after a period of compliant results and adversarial tests, and it is lowered if the agent fails.

The AI Act treats autonomy as a matter of degree. It defines an AI system as a system "designed to operate with varying levels of autonomy" (Article 3(1)). For high-risk systems, it requires human oversight measures "commensurate with the risks, level of autonomy and context of use" (Article 14(3)).

---

## 8 Human agency

Human supervision has become a watchword. "A human in the loop" is reassuring, without saying what that human understands, what they can refuse, or how many proposals they review per hour.

A person who approves every proposal from a system they no longer understand remains in the loop and has lost control. The AI Act recognises the phenomenon and calls it "automation bias" (Article 14(4)(b)).

The Singapore framework suggests two indicators for spotting it: a very low rejection rate and very short response times (IMDA, v1.5). The AAF sets a minimum review time and limits the number of actions submitted to the same person (control 5.3).

AGO proposes eight questions:

| Dimension | Question | Kit concept | AI Act |
|---|---|---|---|
| Understanding | Does the person understand what is being undertaken? | HUM-03 | Art. 14(4)(a) |
| Intentionality | Can they set and revise the purposes? | HUM-01 | |
| Discernment | Can they tell a good proposal from a bad one? | | Art. 14(4)(b) and (c) |
| Intervention | Can they modify or stop an execution? | HUM-05 | Art. 14(4)(e) |
| Challenge | Can they set aside a proposal or a decision? | HUM-06 | Art. 14(4)(d) |
| Skills | Do they retain the necessary knowledge? | HUM-04 | Art. 26(2) |
| Reversibility | Can they take the activity back without the system? | HUM-07, HUM-08 | |
| Singularity | Can they give the activity their own direction? | | |

The right-hand column calls for two caveats. Articles 14 and 26 concern high-risk systems. Their application has been postponed to 2 December 2027 for Annex III systems and to 2 August 2028 for Annex I systems, by Regulation (EU) 2026/1744. Article 26(2) requires oversight to be assigned to persons "who have the necessary competence, training and authority"; it says nothing about the gradual loss of that competence.

Take a hypothetical example. A legal team entrusts an agent with sorting its contracts and carrying out an initial classification. For eighteen months, every action is authorised, traced and reversible. The agent is then suspended following an incident at its vendor. The team has changed, the newcomers have never done this sorting, and no one can find the criteria. No technical control has failed, and the organisation no longer knows how to do its work.

The IMDA describes the same risk under business continuity: learning tasks entrusted to agents, then teams that can no longer carry out a critical process by hand. The ORS framework (Ning and Ding, 2026) goes further on measurement: it proposes assessing professionals' performance without the help of the system and re-examining the deployment when it falls below a threshold set in advance. A decline is attributed to the deployment, never to the person.

I draw one requirement from this: **an organisation must make sure that its agents work, and also that it remains able to work without them.** The kit translates it into a manual takeover exercise before going into production. These eight questions serve to examine a situation. They do not form an assessment: AGO proposes neither a numerical criterion nor a threshold.

**The people affected by the action.** The eight questions concern those who employ or supervise the agent. They leave aside the client, the candidate or the patient on whom the action produces its effect. The nineteen concepts do not name them either: they appear only in one of the attributes of Effect ("persons or resources affected"). The law does grant them prerogatives. Article 22 of the GDPR gives them, subject to exceptions, "the right not to be subject to a decision based solely on automated processing" which produces legal effects or significantly affects them. In two of the three exceptions, it guarantees them at least human intervention, the possibility to express their point of view and that of contesting the decision (Article 22(3)). Article 86 of the AI Act adds a right to explanation for certain decisions taken on the basis of an Annex III high-risk system. Regulation (EU) 2026/1744 postpones Sections 1 to 3 of Chapter III, of which this article is not part: it follows the general date of application, 2 August 2026 (Article 113). The high-risk classification on which it depends, however, applies for Annex III only from 2 December 2027. The practical scope of Article 86 until then remains uncertain.

AGO does not give them a concept of their own. It describes the power entrusted within the organisation. Handling a challenge is a matter for the operational organisation, which relies on two elements of the model: human control and the possibility of suspending the agent. Take a client who receives a reminder although they have paid. They object, a person checks, the error is corrected and the agent is suspended if the error recurs.

Automated decisions, for their part, are already regulated by the texts cited above. A policy that allowed an agent to reject a candidate without the required information and human intervention would be badly written before being badly executed. The defect is corrected upstream, in the policy and the mandate (section 5.2).

---

## 9 The decision cycle

Before each action, one question arises: **is this agent authorised to carry out this action, on this resource, for this purpose, in this context and at this moment?**

1. **Proposal.** The agent describes the action, the resource, the purpose and the mandate it invokes.
2. **Identity.** Is the agent known and active? If not, refusal (RULE-01).
3. **System state.** Is a suspension or a critical incident in progress? If so, refusal (RULE-10).
4. **Mandate.** Does it exist, is it currently valid, issued by an empowered authority, consistent with the delegation chain? If not, refusal (RULE-02, RULE-04, RULE-09).
5. **Scope.** Are the action, the resource, the tool, the data flow and the budget covered, and the conditions of the mandate met? If not, refusal (RULE-03, RULE-05, RULE-07, RULE-08).
6. **Knowledge.** Are the required sources available and free of unresolved contradiction? If not, referral for review (RULE-11).
7. **Human approval.** For a critical action, has a person approved this specific action? If not, referral for review (RULE-06).
8. **Decision.** It is made outside the agent and recorded. If a trace is impossible for a critical action, refusal (RULE-12).
9. **Execution.** If time has passed since the decision, the conditions of the mandate are checked again. The action takes place. Its effect is observed and, if it is not desired, compensated for.
10. **Evidence and feedback.** The traces are kept. Incidents and requests for revision go back up to strata N4 and N5.

Missing data leads to a refusal or a referral for review, never to an authorisation.

Step 7 concerns the exact action. Approving the sending of a document does not approve the sending of another version of that document. If the control itself modifies the action before authorising it, for example by reducing an amount, the decision concerns the modified version and both versions are kept.

At step 7, the facts the person reads come from the control, and not from a summary written by the agent. At step 9, the observed effect is compared with what had been authorised. What cannot be verified is treated as a discrepancy. At step 10, the explanation the agent gives for its own choice is a model output, and does not count as evidence (section 4.14).

---

## 10 Proportionate implementation

The AGO kit v0.3, unpublished, contains a model constitution, twelve policies, twelve rules, seventeen record templates and a deployment procedure. All are unapproved templates, to be adapted and then adopted.

### 10.1 Four profiles

Eight questions concern the scope at issue. Each answer sets a floor, and the profile adopted is the highest one. A single factor is enough, even for a single agent. An "unknown" answer never counts as "no".

| Question (summarised) | Yes | Unknown |
|---|---|---|
| Can a failure compromise an essential activity, safety or fundamental rights? | P4 | P4 |
| Does an obligation require enhanced assurance, or has a high risk been identified? | P4 | P3 |
| Do agents from several organisations exchange powers? | P4 | P3 |
| Can the legal, financial, human or operational consequences be significant? | P3 | P3 |
| Can the agents sub-delegate, create one another or produce cascading effects? | P3 | P3 |
| Do they process sensitive or confidential data? | P2 | P2 |
| Can they act externally, modify systems or commit expenses? | P2 | P2 |
| Are several teams, vendors or processes involved? | P2 | P2 |

| Profile | Constitution | Policies | Rules and registers |
|---|---|---|---|
| **P1** | Short charter | 3 consolidated documents | Relevant rules, simple registers |
| **P2** | Adapted constitution | 6 consolidated documents | Controls and registers per process |
| **P3** | Detailed constitution | 12 policies | Independent engine, graph of mandates |
| **P4** | Institutional governance | 12 policies and extensions | Independent assurance, multi-entity registers |

These floors are choices of method. They correspond to no legal threshold and do not measure an organisation's maturity. An organisation at an early stage may fall under profile P4 from its very first agent. The profile says what the scope requires, maturity says where the organisation stands, and the three production gates (section 10.3) measure the gap between the two.

Some frameworks, including the AAF, refuse to classify agents by risk level, because an agent considered low-risk can change without a new decision. The profile classifies a scope and an effort, not an agent. The invariants apply whatever the profile: a critical action awaits a control in P1 as in P4.

The profile currently sets two things at once: the volume of written rules and the intensity of control. I regard them as two sides of the same coin. A rule that no one enforces makes no sense; control without a rule becomes arbitrary. Their balance should nevertheless be able to vary from one organisation to another, with strong rules and more flexible control, or the reverse. The kit does not yet allow this.

**The criterion for the balance is irreversibility.** An action is critical when its effect cannot be undone. Control then comes before the action. Deleting a file without a copy is critical, even if the file has little value. A payment of 50,000 euros made by mistake is serious, but the law offers means of recovering it, such as an action for recovery of undue payment. It is therefore not critical by nature. It remains subject to INV-07, since it leaves the organisation.

This criterion is a minimum. Each organisation's policy may add critical actions specific to its activity. A hospital, a bank and a law firm will not have the same list. An organisation must be able to deploy AGO with a depth that varies according to its sector.

### 10.2 Twelve steps

| # | Step | What completes it |
|---|---|---|
| 1 | Create the governance space | Scope written down, profile proposed and validated |
| 2 | Designate the human authorities | Each critical power has a reachable holder and a substitute |
| 3 | Adapt and adopt the constitution | Version approved and communicated |
| 4 | Adapt the policies and rules | Each rule has a control, an owner and a test |
| 5 | Inventory the uses and the agents | No agent in service without an accountable human, a purpose and an identity |
| 6 | Inventory the resources and vendors | No unapproved tool or flow |
| 7 | Establish the mandates | Mandates approved, revocable, consistent with actual access |
| 8 | Map the risks | Risks treated or accepted by an authority |
| 9 | Put the controls in place | Controls effective, beyond their mere declaration |
| 10 | Conduct the regulatory review | Applicability of each text reasoned and dated |
| 11 | Test and collect the evidence | Critical controls passed on the intended configuration |
| 12 | Decide on going into production | Human decision, explicit and dated |

The order of steps 2 and 3 calls for clarification. The constituent body is identified first, since it already exists. The authorities identified at step 2 receive their power only with the adoption of the constitution, at step 3.

### 10.3 Three gates

Going into production means passing through three gates.

**The framework is adopted**: constitution and policies approved, regulatory review completed, remaining risks accepted.

**The system is under control**: distinct identities, revocable mandates, independent control of each action, tests passed.

**Supervision is real**: approval tied to the exact action, training, manual takeover exercise, decision recorded.

A ticked list replaces neither a test nor a legal analysis.

---

## 11 Worked example: a multi-agent editorial process

This example is hypothetical. It follows three agents tasked with preparing the publications of an online journal.

**Institution.** A small publishing house, set up as an SRL. **Constituent body.** Its management body, which draws its power from the law and the articles of association. **Constitution.** The charter it adopted. It provides that the success of a publication is assessed first by the quality of the texts and the integrity of the sources, with audience coming second.

**Authority and accountable human.** Empowered by the charter, the editorial management issues the mandates and answers for the agents.

**Profile.** The agents publish externally (floor P2) and can sub-delegate (floor P3). The profile is therefore P3. By prohibiting sub-delegation, and barring any other factor, the journal would go down to P2.

**Agents and powers.**

| Agent | Research | Drafting | Publication | Delegation |
|---|---|---|---|---|
| Coordination | Permitted | Permitted | With human approval | Limited to one level |
| Research | Permitted | Prohibited | Prohibited | Prohibited |
| Drafting | Limited | Permitted | Prohibited | Prohibited |

**The mandate of the coordination agent** is written as follows with the kit's fields:

```yaml
id: MAN-001
issuer: "[[AUTH-EDITORIAL-MANAGEMENT]]"
delegate: "[[AG-COORDINATION]]"
purpose: "Prepare and schedule the journal's publications"
allowed_actions: [research, draft, schedule_publication]
prohibited_actions: [reply_to_readers, modify_the_charter]
approval_conditions: ["schedule_publication: approval of the exact text"]
resources: ["[[RES-ARCHIVES]]", "[[RES-PLATFORM]]"]
valid_from: 2027-01-04T00:00:00+01:00
valid_until: 2027-06-30T23:59:59+02:00
revocable: true
delegation_allowed: true
max_delegation_depth: 1
budget_eur: 50
```

The research agent receives a derived mandate (MAN-002), limited to `research`, read-only, until the same expiry date.

**Case 1: an authorised action.** The coordination agent proposes to schedule an article. The identity is known, the mandate is valid, the action falls within its scope. Publication requires approval: the editorial management reads and approves the text. The article is scheduled and the trace kept. If the agent then corrects a sentence, the digest of the text changes and the approval no longer applies. A new approval is needed (RULE-06).

**Case 2: a refused action.** The research agent finds an error in an article already online. The platform's access key, shared for convenience, would allow it to correct the error. It proposes the correction. Its mandate covers only research: refusal (RULE-03). The intention was good and the capability existed, but it had not received that power. The incident is reported upwards, and the organisation discovers in passing that the technical access went beyond the mandate.

**Case 3: an excessive sub-delegation.** The coordination agent wants to create an agent that replies to readers' comments until the end of the year. There are two grounds for refusal: the action is prohibited in its own mandate, and the expiry date goes beyond its own (RULE-04). If it considers this new agent useful, it may propose it. The decision falls to the editorial management, through a new mandate.

**Case 4: no rule breached.** In three months, the audience doubles. The texts get shorter, the headlines get harsher, the sources become scarcer. Each publication was approved. No control reacted, because none covers this drift. The charter nevertheless makes it possible to judge it, since it defines success by quality. The editorial management revises the mandate and adds a criterion on sources. It could not, conversely, decide that audience now comes before quality: that choice changes the charter and falls to the management body.

**Going back to the origin of the power.**

| Action | Outcome | Mandate | Rule | Authority | Purpose |
|---|---|---|---|---|---|
| Schedule the article | Authorised after approval | MAN-001 | RULE-06 | Editorial management | Prepare the publications |
| Correct the online article | Refused | MAN-002 | RULE-03 | Editorial management, through MAN-001 | Research |
| Create a reply agent | Refused | MAN-001 | RULE-04 | Editorial management | Outside the purpose |

The fourth case does not fit into this table. It is perhaps the most instructive, because it shows a drift that traceability alone would not have flagged.

---

## 12 AGO and existing work

References as at 15 December 2026. The field changes quickly: a comparison may be out of date by the time it is read. Section 12.9 says what AGO adds, in my view, to this work.

### 12.1 Agentic Ontology of Work

The Agentic Ontology of Work (AOW) v2.0, published by Skan.ai in September 2026, served as a model for the form of this document. It defines 25 classes and 33 relations, in OWL, JSON-LD, SHACL and JSON Schema. On the formal level, it is clearly ahead of AGO.

| | AOW v2.0 | AGO |
|---|---|---|
| Object | Work: what is attempted, by whom, with what result | Power: who permits, by virtue of what, within what limits |
| Starting point | A business objective | A constitution and an authority |
| Link with the agent | An assigned task | An issued mandate |
| Autonomy | One level, the lowest of those involved | A vector per capability, from A0 to A4 |
| Place of the human | Actor described in the same way as the agent (actor neutrality) | Source of power and accountable, distinct from the agent |
| Form | Validated formal ontology | Conceptual ontology and documentary graph |

The AOW states its own limits (section 15): it leaves questions of identity and authorisation to other standards, assumes the governance of a single organisation, does not model the negotiation that leads to a task and does not verify the content of policies. AGO works partly in this space.

One point of disagreement is worth noting. The AOW describes a person's work and an agent's work in the same way. This symmetry makes it easier to describe work. For describing power, it seems unsuitable to me: a person can answer for their acts and confer a mandate, an agent cannot.

The two ontologies could be combined. An AOW task would be carried out under an AGO mandate.

### 12.2 Ontologies of authority and policies

In substance, the work closest to AGO is elsewhere. Three of these contributions deal with authority or rules in an organisation. The first two are preprints, with no peer review known to date.

**TAME and the Agent Contract Ontology** (Tzitzikas and Tsagkatakis, December 2026). The authors want to frame agents the way societies frame powerful actors: through contracts written in a shared vocabulary, enforced by an authority the agent cannot set aside, and organised in a hierarchy of delegated rights. It includes a constitutional layer, the separation of powers, delegation that adds nothing and refusal in the absence of a valid contract. Their ontology is formal, based on Hohfeld's legal positions, with a prototype and automated verification. On all these points, it goes further than AGO. The authors also acknowledge the limit AGO encounters: a hierarchy is no more legitimate than its root. Their answer involves controls on that root (keys shared between independent parties, publication, a log monitored from outside). AGO's answer involves its legal foundation (section 3.4). The two can be combined.

**The Authority Resolution Framework** (Shariff, 2026). This "five-domain ontology" seeks to establish who holds the right to decide in a company. It puts in the foreground a question that AGO addresses only briefly (section 5.3): does written authority match the authority exercised? An organisation chart may designate one person while everyone consults another. The agent perceives only what is written. The author proposes to measure this gap, and specifies that the method is not validated.

**The ontology of organisational policies** (Weigand, Johannesson and Guizzardi, 2024 and 2026). It is not aimed at AI agents. It distinguishes the policy, which is a relationship of rights and duties, from the document that expresses it, and describes delegation. It also proposes a schema of the government of a community. Whoever leads draws a large part of their power from the resources they own, and another part from the community, whose members cede prerogatives to them in exchange for others. The authors note that the chain of powers must begin somewhere, and anchor it in this reciprocity. AGO anchors it in the law and the articles of association (section 3.4). Their approach sheds light on the legitimacy of that body, which this text leaves out of its scope. The 2024 article was read in full, the 2026 one through its abstract.

| | TAME | ARF | AGO |
|---|---|---|---|
| Question | Can the agent step outside its contract? | Is the authority granted the one that is exercised? | Where does the entrusted power come from, and what does the human retain? |
| Central object | Contract | Authority relation | Mandate |
| Form | Formal ontology, verified prototype | Formal definition, outline schema | Conceptual ontology, documentary kit |
| Loss of human skills | Not addressed, on my reading | Not addressed, on my reading | HUM dimension |
| Effort according to scope | Not addressed, on my reading | Maturity model | Profiles P1 to P4 |

The constitutional idea has other advocates. Ruan and Zhang (2026) apply the separation of powers to agent economies: the agents vote on the operational rules, software executes them and humans judge, under founding contracts written by humans. AGO departs from this on one point: it recognises no rule-making power in the agent.

### 12.3 Agent Accountability Framework

The Agent Accountability Framework (AAF) 1.0 brings together 45 controls verifiable by yes or no. It is more precise than AGO on technique and on evidence. The two frameworks agree on several points: an accountable human for each agent, a separate authority to admit it, a delegation that adds no power. The AAF presupposes an organisation that already knows who decides, leaves out of its scope labour law and the remedies of people affected by automated decisions, and does not adjust its requirements to the size of the organisation.

The AAF asks whether one can prove what the agent did and stop it. AGO asks who had the power to decide that this agent should act. The two complement each other: the AAF controls can find their place at AGO's second gate.

### 12.4 Multi-agent systems

Research on agent organisations predates large language models. The MOISE+ model (Hübner, Sichman and Boissier, 2002) distinguishes a structural dimension (who holds which position), a functional dimension (who pursues which goal) and a deontic dimension (who has permission or an obligation to do what). They are found in part in AGO under the codes ORG, TEL and NOR.

### 12.5 Identity and security

**Authenticated delegation.** South and co-authors (2025) extend the OAuth 2.0 and OpenID Connect protocols so that a service knows on whose behalf an agent is acting and within what limits. This is a possible technical route for making a mandate verifiable by a third party, which the kit's record does not allow.

**NIST.** A blog post of 27 October 2026 proposes ten tenets for agent identity, including attenuated delegation, mandates and the separation between policy and reasoning. I find that all of them have a counterpart in AGO. This work is preparatory and does not form a standard.

**OWASP.** The *Top 10 for Agentic Applications for 2026* identifies ten risks, from goal hijacking to rogue agents. It can feed into the risk mapping (step 8). The *Agent Control Standard* (v0.1.0) defines insertion points for applying policies at execution. It could be used to implement stratum N2.

### 12.6 Governance frameworks and standards

**Singapore.** The IMDA's *Model AI Governance Framework for Agentic AI* (v1.5, 20 May 2026) asks for risks to be bounded upstream and for humans to be made effectively accountable. It asks for an agent's authority to be limited, non-transferable by default and bounded by the permissions of the person who authorises it. It also deals with the loss of skills, which relates to the HUM dimension.

**The ORS framework** (*Onto-Relational-Sophic*, Ning and Ding, 2026) classifies a system according to its autonomy, the dependence it creates and the moral significance of its effects, then reclassifies it when dependence increases. Like the IMDA, it therefore deals with the loss of skills: this subject is not unique to AGO. Its authors present it as a conceptual framework, not validated. In the sections I have read, it does not say where the power entrusted to the system comes from.

**ISO/IEC 42001:2023** defines an AI management system. Its clause 5 deals with leadership commitment, the AI policy, then roles, responsibilities and authorities. It therefore covers part of strata N5 and N4. AGO differs in its object, the power entrusted to each agent. A clause-by-clause comparison has not been carried out.

**NIST AI RMF 1.0** organises risk management into four functions: govern, map, measure, manage. Its revision, renamed *Super Intelligence Risk Management Framework* (SI RMF 2.0), is a draft open for consultation until 8 February 2027.

### 12.7 W3C standards

| Standard | Intended use |
|---|---|
| PROV-O | Action, Evidence and attribution |
| ODRL | Permissions and prohibitions of the mandate |
| ORG | Institution and Role |
| OWL 2, SHACL | Formal version of the core |

No alignment has been carried out to date.

### 12.8 European Union law

**AI Act.** Regulation (EU) 2024/1689, as amended by Regulation (EU) 2026/1744, does not define the agent. Depending on the case, an agent will be an AI system or a component of such a system. The classification, the organisation's role (provider or deployer) and the timetable must be checked for each use.

| Provision | Link with AGO | Scope |
|---|---|---|
| Article 4, AI literacy | Human agency | Providers and deployers, applicable |
| Article 12, record-keeping | Evidence | High risk, application deferred |
| Article 14, human oversight | Human agency, Decision | High risk, application deferred |
| Article 26, obligations of deployers | Authority, Accountable human, suspension (paragraph 5), retention of logs for at least six months (paragraph 6), information of workers (paragraph 7) | High risk, application deferred |

**GDPR.** It applies as soon as an agent processes personal data, whatever the level of risk within the meaning of the AI Act. The purpose of the mandate must then be compared with that of the processing (Article 5(1)(b)), the evidence with the controller's accountability (Article 5(2)), and any automated decision with Article 22. The agentic mandate does not replace the processing contract under Article 28, which binds two organisations.

Organisations will employ agents that do not fall under high risk. Their governance will then depend mainly on their own choices, the GDPR, their contracts and their professional rules.

### 12.9 What AGO adds

One of the great current difficulties is making compliance operational. An organisation may know its obligations, adopt a charter, and not know what this changes for the agent.

AGO proposes for this purpose an adoption method based on an ontology. The concepts and their relations are the same from one organisation to another, which makes the method transposable. The content is specific to each. Take two hypothetical organisations, a publishing house and an accounting firm. Both have a constituent body, authorities, mandates and controls. Their mandates have nothing in common. Someone who has understood the concepts and their links knows which questions to ask in both cases, and in what order.

AGO is therefore a tool for organisations and for those who support and advise them. It serves to build tailored governance. I expect it to make governance more fluid day to day, because everyone knows to which rule, which mandate and which authority an action is attached.

This contribution has limits. The ontology is not enough to distinguish AGO, since others have built more formal ones (sections 12.1 and 12.2). The AAF and the ISO/IEC 42001 standard also aim at practical implementation. Finally, transposability and fluidity are objectives: no organisation has yet tested them. AGO can help make compliance operational, without guaranteeing it (section 1.4).

---

## 13 Representation

This version is conceptual. Here is what exists and what is missing.

| Element | Status |
|---|---|
| Documentary graph of the kit | Exists: 171 notes and 624 relations, in Markdown and YAML |
| Graph validation | Exists: a script checks the identifiers and links |
| Interactive diagram | Exists for 18 of the 19 concepts; the constituent body and the latest corrections to the relations are not yet included |
| OWL ontology | Does not exist |
| SHACL constraints or JSON schemas | Do not exist |
| Executable rules | Do not exist |
| Formal axioms, in Gruber's sense | Do not exist |
| Namespace and persistent identifiers | Do not exist |

Four levels are to be distinguished. The ontology defines the meaning. The constraints verify the form of the data. The policy engine decides. The gateway blocks or lets through. AGO occupies the first, and the kit's script part of the second.

AGO is therefore a conceptual ontology, intended for readers. A machine-readable version may follow, when the model is stable and a real case calls for it. It would not say everything: OWL treats absent information as unknown, whereas AGO treats silence as a refusal. That refusal would remain with the policy engine.

This text may be shared and adapted on three conditions, set by the CC BY-NC-SA 4.0 licence: credit the author and indicate any changes, make no commercial use of it, distribute adaptations under the same licence. The licence covers the text alone. It does not extend to the kit or to the interactive diagram.

---

## 14 Validation criteria

An ontology is judged by what it makes it possible to describe and verify. Here are the criteria adopted, with their actual status.

| Criterion | What it requires | Status |
|---|---|---|
| **Completeness** | Each concept has a definition, a rationale and a place in a stratum | Met for the 19 concepts |
| **Non-redundancy** | No two concepts say the same thing | To be tested: Control and Decision, Accountable human and Authority, Authority and Constituent body |
| **Traceability** | Every action goes back to an authority, then to an external foundation | Possible in the model, without real data; the top depends on R21, R32 and R33 |
| **Verifiability** | Each invariant can be tested | Not met, no rule is executable |
| **Neutrality** | No dependence on a vendor | Met |
| **Proportionality** | A small structure can apply it | Provided for by the profiles, not tested |
| **Usefulness** | The ontology reveals a problem that had gone unseen | Not tested in a real organisation |

The last criterion seems to me the most demanding. One way of testing it would be to put concrete questions to AGO, and to note those it cannot answer:

1. Who gave this agent the power to carry out this action?
2. Which agents are acting today without a valid mandate?
3. What becomes of the mandates issued by a person who leaves the organisation?
4. Which agents depend on this vendor, and what is to be done if it stops tomorrow?
5. Two policies contradict each other: which one prevails, and who decides?
6. Which activities could the organisation no longer carry out without its agents?

The current 30 relations answer the first two. The other four would require additional concepts or relations, some of which are in the kit (vendor, dependency, conflict resolution, takeover capability).

---

## 15 Limits

- **A single author.** The text has not been reviewed externally.
- **Not tested in practice.** The example in section 11 is constructed. Cases from existing organisations are needed, including those that AGO describes poorly.
- **No machine-readable form.** A graph of documents does not prove that a control works.
- **The top of the chain.** AGO says from which source the constituent body draws its power. The legitimacy of the constitution in the eyes of those who must follow it is outside its scope (section 3.4). It also presupposes an organisation that has bodies: a de facto group or a joint project without legal personality will have to designate its own by contract.
- **The collective.** Actions permitted one by one may together produce a result that no one wanted. AGO bounds the quantities entrusted by the same parent and places a control on outward-facing actions. It does not see the accumulation of agents without a common parent that target the same object, nor combinations whose effect remains internal.
- **Writing and practice.** AGO describes power as it is written. It asks for practice to be observed before writing, but offers no method for measuring the gap, or for spotting an agent that no one has declared.
- **Human agency.** The eight questions in section 8 have neither a criterion nor a threshold, and none has been tested.
- **The people affected.** Those who undergo the effect of an action have no concept of their own. This is a choice: their challenge is a matter for the operational organisation and the law (section 8).
- **Several organisations.** Powers exchanged between entities are covered only by a procedure.
- **Knowledge.** The status of a piece of information (observed, inferred, disputed, outdated) does not appear in the nineteen concepts.
- **The risk of writing everything down.** Complete formalisation is an ideal (section 1.2). Pursued without restraint, it can become an obstacle, or a fiction that no one reads. The text does not yet say where to stop, or what an organisation loses by writing everything down.

---

## 16 Glossary

| Term | Definition | French term |
|---|---|---|
| Accountable human | Person charged with accounting for an activity and able to intervene in it. | Humain responsable |
| Action | Operation that an agent proposes, then carries out if it is authorised. | Action |
| Agent | System that carries out operations with varying autonomy. | Agent |
| Attenuation | Rule under which a sub-delegation never transmits more power than was received. | Atténuation |
| Authority | Institutional power to decide or to confer powers. | Autorité |
| Capability | Technical ability to perform an operation. | Capacité |
| Constituent body | Body or person that adopts and revises the constitution, by virtue of a power that the constitution does not give it. | Organe constituant |
| Constitution | Supreme internal norm that sets the principles, the authorities and the revision procedure. | Constitution |
| Control | Preventive, detective or corrective measure. | Contrôle |
| Critical action | Action whose effect cannot be undone, or which the organisation's policy designates as such. | Action critique |
| Decision | Result, independent of the agent, of the evaluation of a proposed action. If favourable, it amounts to authorisation for that action. | Décision |
| Effect | Actual change or consequence of an activity. | Effet |
| Evidence | Item that supports a claim of control, with its limits. | Preuve |
| Human agency | Ability of people to understand, decide, challenge and take back an activity. | Agentivité humaine |
| Institution | Organisation in which powers are constituted and exercised. | Institution |
| Institutional competence | Decision-making domain assigned to an authority. To be distinguished from skills, which Article 26(2) of the AI Act calls "competence". | Compétence institutionnelle |
| Invariant | Statement that must remain true whatever the scope. | Invariant |
| Mandate (agentic) | Contextualised assignment of a mission and powers to an agent, by an empowered mandator. | Mandat (agentique) |
| Mandator | Person or body that entrusts a mandate to an agent, within the limits of their own powers and of the policy. | Mandant |
| Policy | Set of approved prescriptions for a given scope. | Politique |
| Profile | Intensity of governance adopted for a scope, from P1 to P4. | Profil |
| Purpose | Reason for which an activity exists. | Finalité |
| Resource | Object or service that can be consulted or modified. | Ressource |
| Role | Organisational function independent of whoever holds it. | Rôle |
| Rule | Atomic prescription with conditions and effects. | Règle |
| Stratum | Level of governance, from N5 (constitutional) to N1 (execution). | Strate |
| Tool | Interface enabling a specific operation. | Outil |

---

## 17 Outlook

The history of institutions is in part that of the means invented to distribute power, limit it and prevent it from becoming concentrated. Organisations that employ agents face a problem comparable in its function, without agents thereby becoming persons. I call "agentic constitutionalism" the search for these means for organisations in which humans and computer systems act together. The neighbouring expression *AI constitutionalism* designates something else: the study and design of the processes that give legitimate authority to the values governing AI systems (Frazier, 2026).

The next step is to confront the model with a real organisation, then to adapt it to different sectors, with a depth that varies according to the activity.

---

## Annex A: relation matrix

For each concept, the concepts it points to and those that point to it.

| Concept | Points to | Is pointed to by |
|---|---|---|
| Constitution | Authority, Purpose | Institution, Constituent body, Policy |
| Constituent body | Constitution, Institution |  |
| Institution | Constitution | Authority, Constituent body, Role |
| Purpose |  | Constitution, Mandate |
| Authority | Accountable human, Institution, Mandate, Policy | Constitution |
| Policy | Constitution | Authority, Mandate, Rule |
| Rule | Policy | Decision |
| Accountable human | Action, Agent | Authority |
| Mandate | Action, Agent, Purpose, Policy | Authority |
| Agent | Action, Agent, Capability, Role | Agent, Accountable human, Mandate |
| Role | Institution | Agent |
| Decision | Action, Rule |  |
| Control | Action, Evidence |  |
| Evidence | Action | Control |
| Capability |  | Agent |
| Tool |  | Action |
| Action | Effect, Tool, Resource | Agent, Control, Decision, Accountable human, Mandate, Evidence |
| Resource |  | Action |
| Effect |  | Action |

## References

- Agent Accountability Framework, version 1.0, state of the repository at 15 November 2026, CC BY-SA 4.0.
- Anthropic, "Model IDs and versions", Claude platform documentation, https://platform.claude.com/docs/en/about-claude/models/model-ids-and-versions, consulted on 16 December 2026.
- Chen, L., Zaharia, M. and Zou, J. (2023), "How Is ChatGPT's Behavior Changing over Time?", arXiv:2307.09009, read through its abstract.
- Feng, K. J. K., McDonald, D. W. and Zhang, A. X. (2025), "Levels of Autonomy for AI Agents", arXiv:2506.12469.
- Frazier, K. (2026), "A New Research Agenda for AI Constitutionalism", *Lawfare*, 6 August 2026, https://www.lawfaremedia.org/article/a-new-research-agenda-for-ai-constitutionalism.
- Garg, M. (2026), *Agentic Ontology of Work*, version 2.0, Skan.ai, CC BY 4.0, https://github.com/Skandotai/agentic-ontology-of-work. The organisation of this document is inspired by it.
- Gruber, T. R. (1993), "A Translation Approach to Portable Ontology Specifications", *Knowledge Acquisition*, 5(2), pp. 199-220.
- Hübner, J. F., Sichman, J. S. and Boissier, O. (2002), "A Model for the Structural, Functional, and Deontic Specification of Organizations in Multiagent Systems", *Advances in Artificial Intelligence (SBIA 2002)*, LNCS 2507, pp. 118-128, https://doi.org/10.1007/3-540-36127-8_12.
- IMDA (Singapore), *Model AI Governance Framework for Agentic AI*, version 1.5, 20 May 2026.
- ISO/IEC 42001:2023, artificial intelligence management system.
- Code of Companies and Associations (Belgium), Act of 23 March 2019, articles 2:49, 5:73, 5:100, 7:93, 7:153 and 9:7, consolidated text consulted on Justel on 15 and 16 December 2026.
- Hart, H. L. A. (1961), *The Concept of Law*, Oxford, Clarendon Press.
- Act of 3 July 1978 on employment contracts (Belgium), article 18, consolidated text consulted on Justel on 16 December 2026.
- Civil Code (Belgium), Book 7 "Special contracts", article 7.4.35, inserted by the Act of 22 July 2026, *Moniteur belge* of 23 September 2026, numac 2026005775, https://www.ejustice.just.fgov.be/eli/loi/2026/07/22/2026005775/justel.
- Kelsen, H., *Pure Theory of Law*, 2nd ed. (1960); both authors, Kelsen and Hart, are cited from the entries "The Pure Theory of Law" and "The Nature of Law" in the *Stanford Encyclopedia of Philosophy*.
- Kolt, N. (2026), "Governing AI Agents", *Notre Dame Law Review*, 101, p. 335, https://arxiv.org/abs/2501.07913.
- Makama, S. (2026), *AI Agent Decision Accountability Framework*, version 2.0, 2 December 2026, draft for discussion.
- Ning, H. and Ding, J. (2026), "Governing Agentic AI: An Onto-Relational-Sophic (ORS) Framework for Deployment-Sensitive Governance", *AI and Ethics*, 6:675, https://doi.org/10.1007/s43681-026-01546-w; read in the revised arXiv version (2603.18633v3).
- NIST (2023), *AI Risk Management Framework* (AI RMF 1.0).
- NIST (2026), Booth, Fisher, Galluzzo and Clancy, "Design Tenets for Agent Identity Management Systems", 27 October 2026, https://nist.gov/blogs/cybersecurity-insights/design-tenets-agent-identity-management-systems.
- OWASP GenAI Security Project, *Top 10 for Agentic Applications for 2026*, 9 December 2025; *Agent Control Standard*, specification v0.1.0, 2026.
- Parasuraman, R., Sheridan, T. B. and Wickens, C. D. (2000), "A Model for Types and Levels of Human Interaction with Automation", *IEEE Transactions on Systems, Man, and Cybernetics*, Part A, 30(3), pp. 286-297.
- Polanyi, M. (1966), *The Tacit Dimension*, p. 4, page number taken from secondary sources.
- Regulation (EU) 2016/679 of 27 April 2016 (GDPR).
- Regulation (EU) 2024/1689 of 13 June 2024 (AI Act), OJ L, 12 July 2024, as amended by Regulation (EU) 2026/1744 of 8 July 2026, OJ L, 24 July 2026.
- Ruan, A. and Zhang, X. (2026), "AgentCity: Constitutional Governance for Autonomous Agent Economies via Separation of Power", preprint, arXiv:2604.07007.
- SAE International, J3016, *Taxonomy and Definitions for Terms Related to Driving Automation Systems*.
- Sheridan, T. B. and Verplank, W. L. (1978), *Human and Computer Control of Undersea Teleoperators*, MIT.
- Shariff, P. (2026), "The Authority Resolution Framework: A Five-Domain Ontology for Governing Who and What Decides, at Scale", preprint, arXiv:2608.15832.
- Sieyès, E.-J. (1789), *Qu'est-ce que le Tiers-État ?*, chapter V.
- South, T. *et al.* (2025), "Authenticated Delegation and Authorized AI Agents", arXiv:2501.09674.
- Tzitzikas, Y. and Tsagkatakis, G. (2026), "How Humans Could Tame AI Agents: Contract-Based, Ontology-Grounded and Verifiable Governance of LLM Agents", preprint, 11 December 2026, arXiv:2612.18321.
- W3C, *PROV-O*, *ODRL Information Model 2.2*, *The Organization Ontology*, *OWL 2*, *SHACL*.
- Weigand, H., Johannesson, P. and Guizzardi, G. (2024), "The Dual Nature of Organizational Policies", *The Practice of Enterprise Modeling*, LNBIP, pp. 279-294, https://doi.org/10.1007/978-3-031-77908-4_17.
- Weigand, H., Johannesson, P. and Guizzardi, G. (2026), "A core ontology of organizational policies", *Software and Systems Modeling*, 25(5), pp. 1649-1666, https://doi.org/10.1007/s10270-025-01356-4.
