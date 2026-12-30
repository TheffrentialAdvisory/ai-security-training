# Module 03: NIST AI RMF and Enterprise AI Governance

## Student Workbook and Practical Exercises

**Program:** AI Security Architecture, Threat Modeling and Enterprise Risk Management  
**Audience:** Security architects, cybersecurity professionals, AI/ML practitioners, risk and compliance professionals, technology leaders, and executives.

## Module purpose

Modules 01 and 02 established the technical and architectural foundation for securing AI systems. Module 03 moves from understanding and designing an AI system to governing its use across the enterprise.

You will learn how to establish accountability, identify AI systems and their context, assess AI risks, select risk treatments, document decisions, and monitor systems throughout the AI lifecycle using the NIST AI Risk Management Framework (AI RMF).

**Framework currency (12 December 2026):** This module teaches the published NIST AI RMF 1.0 and its companion Generative AI Profile, NIST AI 600-1, as the baseline. NIST released an initial public draft of the successor update, called the draft Super Intelligence Risk Management Framework 2.0 (SI RMF 2.0), on 9 December 2026. It is a draft, not a replacement final framework. Monitor NIST updates before adopting draft language as policy. NIST is accepting public comments on the draft until 8 February 2027. Reporting on the draft indicates that it keeps the four functions and the 72 subcategories, but some wording changes, so verify subcategory text against the draft before updating policy. The NIST AI RMF Playbook, a voluntary companion that is also based on AI RMF 1.0, is to be updated after the framework is revised.

## Learning outcomes

By the end of this module, you should be able to:

1. Explain the purpose, scope, and structure of NIST AI RMF 1.0.
2. Apply the four AI RMF functions (Govern, Map, Measure, and Manage) and use their categories and subcategories to structure assessment and evidence.
3. Explain how NIST AI 600-1 supplements the AI RMF for generative AI.
4. Identify AI actors, intended purposes, affected stakeholders, system boundaries, dependencies, and lifecycle stages.
5. Establish practical enterprise AI governance roles, decision rights, and escalation paths.
6. Create an AI system inventory record and determine a proportionate risk tier.
7. Distinguish inherent risk, control effectiveness, residual risk, risk appetite, and risk acceptance.
8. Develop an AI impact assessment, risk register, treatment plan, and monitoring requirements.
9. Define approval gates for procurement, development, pilot, production, material change, and retirement.
10. Connect governance decisions to architecture and threat-model outputs from Module 02.
11. Govern agent identities, skills, and context sources by assigning ownership, defining approved sources, and recording them in the inventory and third-party register.
12. Use the NIST AI RMF Playbook to turn subcategory outcomes into suggested actions and documentation evidence, and explain how it relates to the Core and to AI 600-1.

## Module map

|**Part**|**Title**|**Suggested time**|**Focus**|
|-|-|-|-|
|Part 1|Governance foundations|55 min|Governance versus management, AI RMF structure (functions, categories, subcategories), trustworthiness characteristics, AI 600-1, the Playbook, and the Module 01–02 and agent and MCP bridge|
|Part 2|GOVERN: Establish Enterprise Accountability|55 min|Policy, roles and RACI, risk appetite, third-party governance, and the GOVERN subcategories|
|Part 3|MAP: understand context and impacts|50 min|AI inventory, intended purpose, impact assessment, risk tiering, and the MAP subcategories|
|Part 4|MEASURE: Assess risks and build evidence|50 min|Risk scoring, risk register, metrics, evidence, and the MEASURE subcategories|
|Part 5|MANAGE: Treat, Approve, and Monitor|55 min|Treatment options, approval gates, material change, monitoring, incident model, and the MANAGE subcategories|
|Part 6|Integrated case study and learner deliverables|75 min|Applying all four functions to the case study, selecting Playbook actions, and producing the governance package|
||Breaks|20 min||
||**Total**|**6 hours**||

# Part 1 — Governance foundations

## 1.1 What is AI governance?

AI governance is the system of authority, accountability, policies, processes, and oversight through which an organization directs and controls how AI is selected, built, acquired, deployed, used, monitored, changed, and retired (mostly life cycle of AI).

AI governance is not just an AI ethics statement, a model approval form, or a technical security review. It connects business purpose to risk ownership and operational controls.

A workable governance system answers:

* Who may propose, procure, build, deploy, change, and retire an AI system?
* Who is accountable for the business outcome and the risks?
* Which uses are prohibited, restricted, or permitted?
* What evidence is required before production?
* Who can approve exceptions and accept residual risk?
* How are incidents, model changes, data changes, and vendor changes handled?
* How does the organization know that controls remain effective?

### Governance versus Management

|Governance|Management|
|-|-|
|Establishes direction, policy, accountability, and oversight.|Executes the work needed to meet governance requirements.|
|Defines risk appetite and decision authority.|Identifies, assesses, treats, and monitors specific risks.|
|Approves policy and high-impact exceptions.|Implements controls, testing, documentation, and operations.|
|Reviews enterprise-wide performance and exposure.|Produces system-level evidence and metrics.|

Governance and Management must work together. A policy without implementation is ineffective; operational controls without clear authority can become inconsistent or unauditable.

Governance turns an idea into an accountable decision. Governance sets direction, boundaries, decision rights, risk appetite, and oversight. Management  performs intake, assessments, testing, control implementation, monitoring, and response. Assurance independently evaluates whether governance and controls are designed and operating effectively.

## 1.2 NIST AI RMF 1.0 at a glance

The NIST AI RMF is voluntary guidance designed to help organizations manage risks to individuals, organizations, and society associated with AI. It is organized around four functions:

* **GOVERN:** Establish and cultivate a culture of risk management. Governance is cross-cutting and informs the other functions.
* **MAP:** Establish context and identify risks related to the AI system, its intended purpose, stakeholders, and operating environment.
* **MEASURE:** Use appropriate methods to analyze, assess, benchmark, and track AI risks.
* **MANAGE:** Prioritize and respond to risks based on assessment, impact, and organizational priorities.

These functions are not a one-time linear waterfall. They are iterative and operate across the AI lifecycle. GOVERN is cross-cutting; MAP, MEASURE, and MANAGE inform one another.

```mermaid
flowchart TD
    G["GOVERN<br/>Policies • Roles • Accountability • Risk culture"]
    M["MAP<br/>Context • Intended use • Actors • Impacts"]
    S["MEASURE<br/>Testing • Analysis • Evidence • Metrics"]
    A["MANAGE<br/>Prioritize • Treat • Approve • Monitor"]
    L["AI lifecycle<br/>Plan → Acquire/Build → Validate → Deploy → Operate → Change → Retire"]
    G --> M
    M --> S
    S --> A
    A --> M
    G -. "Applies throughout" .-> L
    M -. "Context across lifecycle" .-> L
    S -. "Evidence across lifecycle" .-> L
    A -. "Decisions and actions" .-> L
```

### Functions, categories, and subcategories

The AI RMF Core is a three-level hierarchy:

1. **Function:** the highest level (Govern, Map, Measure, Manage).
2. **Category:** a group of related outcomes within a function.
3. **Subcategory:** a specific outcome the organization aims to achieve.

Each subcategory has an ID built from the function name, the category number, and the subcategory number. For example, **MEASURE 2.7** is subcategory 7 of category 2 in the MEASURE function. It describes the outcome that AI system security and resilience are evaluated and documented.

```mermaid
flowchart TD
    CORE["AI RMF 1.0 Core<br/>4 functions • 19 categories • 72 subcategories"]
    G["GOVERN<br/>6 categories • 19 subcategories<br/>Organization-wide"]
    M["MAP<br/>5 categories • 18 subcategories<br/>System context"]
    S["MEASURE<br/>4 categories • 22 subcategories<br/>Evaluation and tracking"]
    A["MANAGE<br/>4 categories • 13 subcategories<br/>Prioritize and respond"]
    X["Example: MEASURE 2.7<br/>Function MEASURE → Category 2 → Subcategory 7<br/>Security and resilience evaluated and documented"]
    P["AI 600-1 Generative AI Profile<br/>12 GAI risks • suggested actions tied to subcategories"]
    CORE --> G
    CORE --> M
    CORE --> S
    CORE --> A
    S --> X
    P -. "supplements" .-> CORE
```

|Function|Categories|Subcategories|Applies to|Focus|
|-|-:|-:|-|-|
|GOVERN|6|19|Whole organization|Policies, accountability, culture, engagement with AI actors, third-party oversight|
|MAP|5|18|Individual systems and lifecycle stages|Context, categorization, benefits and costs, component risks, impacts|
|MEASURE|4|22|Individual systems and lifecycle stages|Methods and metrics, trustworthiness evaluation, risk tracking, feedback on measurement|
|MANAGE|4|13|Individual systems and lifecycle stages|Prioritizing and treating risks, third-party risk, monitoring, incident communication|
|**Total**|**19**|**72**|||

Points to teach:

* Subcategories are **outcomes**, not controls. They state what should be true (for example, that a risk response is documented), not how to achieve it.
* They are not a checklist. Organizations select and tailor the subcategories that fit their context, risk tolerance, and resources.
* The NIST AI RMF Playbook offers suggested actions for the subcategories, and NIST AI 600-1 adds generative-AI-specific suggested actions (Sections 1.4 and 1.5).
* Subcategory IDs give governance artifacts a common reference. In an inventory, risk register, or approval record, cite the subcategory that the evidence supports. For example, negative authorization test results can support MEASURE 2.7 and the control evidence behind MANAGE 1.3.
* NIST does not require a fixed order. After GOVERN outcomes are in place, most users start with MAP and continue to MEASURE and MANAGE, iterating as the system and context change.
* Parts 2 to 5 of this workbook each end with a table of the subcategories for that function. The tables link each outcome to the case study, to the artifacts from Modules 01 and 02, and to what changes if an AI agent and MCP tool server are introduced (Section 1.6). The wording is paraphrased; use NIST AI 100-1 for the authoritative text.

## 1.3 Trustworthiness Characteristics

AI risk assessment should consider the system's context and the characteristics relevant to its intended use. Common trustworthiness characteristics in the NIST AI RMF include:

* Valid and reliable
* Safe
* Secure and resilient
* Accountable and transparent
* Explainable and interpretable
* Privacy-enhanced
* Fair, with harmful bias managed

These characteristics can interact and create trade-offs. For example, increasing personalization may improve usefulness but increase privacy exposure. A highly automated decision may improve speed but reduce meaningful human oversight. Make trade-offs explicit, document them, and assign decision authority.

## 1.4 Generative AI Profile: NIST AI 600-1

NIST AI 600-1, *Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile* (July 2024), is a companion to the AI RMF. It is a **profile**: an implementation of the Core's functions, categories, and subcategories for a specific technology, here generative AI (GAI). It is cross-sectoral and voluntary, and it does not replace the AI RMF Core.

### How AI 600-1 supplements the AI RMF

|AI RMF 1.0 Core provides|AI 600-1 adds for generative AI|
|-|-|
|Technology-neutral outcomes (19 categories and 72 subcategories).|A generative-AI reading of those outcomes, so the same structure is used.|
|General discussion of AI risk and the seven trustworthiness characteristics.|Twelve risks that are unique to or made worse by GAI, each linked to related trustworthiness characteristics.|
|Outcomes without prescribed actions. The Playbook offers suggestions.|Suggested actions organized under Core subcategories. Action IDs follow the pattern GV-1.1-001 (the first suggested action for GOVERN 1.1), and each action is tagged with the GAI risks it relates to.|
|Guidance that applies to any AI system.|A focus on four considerations raised by NIST's generative AI working group: governance, content provenance, pre-deployment testing, and incident disclosure.|

```mermaid
flowchart LR
    SUB["AI RMF Core subcategory<br/>e.g. MEASURE 2.7<br/>Security and resilience evaluated"]
    ACT["AI 600-1 suggested actions<br/>Action IDs tied to the subcategory<br/>Tagged with GAI risks"]
    RISK["12 GAI risks<br/>e.g. Information security,<br/>Confabulation, Data privacy"]
    SEL["Organization selects actions<br/>based on risk tolerance<br/>and context"]
    EVID["Controls and evidence<br/>Risk register • tests • approvals"]
    SUB --> ACT
    RISK -. "tags" .-> ACT
    ACT --> SEL
    SEL --> EVID
```

Points to teach:

* The Core stays the foundation. AI 600-1 adds no new functions, categories, or subcategories.
* Suggested actions are listed for only some subcategories. Where AI 600-1 has none, use the Core outcome and the Playbook (Section 1.5).
* The actions are suggestions. Select them according to risk tolerance, context, and available resources.
* The profile focuses on risks with an existing evidence base when it was written. Speculative risks from future, more capable systems are outside its scope, and NIST has said future revisions may add subcategories, risks, and actions.
* AI 600-1 predates the current agent and tool-use patterns in the case study. Supplement it with threat-modeling resources such as MITRE ATLAS and the OWASP Top 10 for LLM Applications, and check NIST for profile updates alongside the SI RMF 2.0 draft.

### The 12 generative AI risks in AI 600-1

The table paraphrases the risks and the trustworthiness characteristics that NIST associates with each. The last column is an illustrative teaching assessment for the case study, not a NIST rating.

|Risk|What it means|Related trustworthiness characteristics|Case-study relevance (illustrative)|
|-|-|-|-|
|CBRN information or capabilities|Easier access to, or synthesis of, information or design capabilities for chemical, biological, radiological, or nuclear weapons or other dangerous agents.|Safe; explainable and interpretable|Low for an internal policy assistant. Confirm provider safeguards.|
|Confabulation|Confidently stated but erroneous or false output that can mislead users ("hallucination").|Fair (harmful bias managed); safe; valid and reliable; explainable and interpretable|High. Incorrect policy guidance (R-02). Grounding, citations, human verification.|
|Dangerous, violent, or hateful content|Easier production of and access to violent, inciting, radicalizing, or threatening content, and recommendations for self-harm or illegal acts.|Safe; secure and resilient|Low to moderate. Output filtering and acceptable-use rules.|
|Data privacy|Leakage, unauthorized use, disclosure, or de-anonymization of biometric, health, location, or other personal or sensitive data.|Accountable and transparent; privacy-enhanced; safe; secure and resilient|High. Prompts and retrieved content sent to a hosted provider (R-01, R-04).|
|Environmental impacts|High compute use in training or operating models, with adverse effects on ecosystems.|Accountable and transparent; safe|Low. Consider through provider disclosures (MEASURE 2.12).|
|Harmful bias and homogenization|Amplified historical and systemic bias, performance gaps across groups or languages, and skewed, uniform outputs.|Fair (harmful bias managed); valid and reliable|Moderate. Depends on content (for example HR policies) and multilingual use.|
|Human-AI configuration|Interactions that lead to inappropriate anthropomorphizing, algorithmic aversion, automation bias, over-reliance, or emotional entanglement.|Accountable and transparent; explainable and interpretable; fair; privacy-enhanced; safe; valid and reliable|High. Over-trust in answers; approval needed for agent actions.|
|Information integrity|Lower barrier to producing and spreading content that blurs fact, opinion, and fiction, hides uncertainty, or supports large-scale mis- and disinformation.|Accountable and transparent; safe; valid and reliable; explainable and interpretable|Moderate. Authoritative-sounding policy answers; source labeling.|
|Information security|Lower barriers to offensive cyber capabilities and a larger attack surface that can affect availability, or the confidentiality and integrity of data, code, and model weights.|Privacy-enhanced; safe; secure and resilient; valid and reliable|High. Prompt injection and exfiltration (R-03); agent permissions (R-05).|
|Intellectual property|Easier replication of copyrighted, trademarked, or licensed content without authorization, exposure of trade secrets, or plagiarism.|Accountable and transparent; fair; privacy-enhanced|Moderate. Confidential or licensed documents in retrieved content; provider terms.|
|Obscene, degrading, and abusive content|Easier production of and access to obscene, degrading, or abusive imagery, including synthetic child sexual abuse material and non-consensual intimate imagery.|Fair; safe; privacy-enhanced|Low for a text-based internal assistant. Covered by provider acceptable-use controls.|
|Value chain and component integration|Non-transparent or untraceable integration of upstream third-party components, including improperly obtained data, weak supplier vetting, and reduced downstream accountability.|All seven characteristics|High. Hosted LLM, embedding service, vector database, MCP tool server (R-06, Section 2.4).|

Two concerns that matter for this case study are not separate AI 600-1 risks:

* **Excessive agency and tool use.** This is an OWASP Top 10 for LLM Applications category. In AI 600-1 terms, treat harms from agent actions under Information Security, Value Chain and Component Integration, and Human-AI Configuration, and apply MAP 3.5 and MANAGE 2.4 for oversight and shutdown.
* **Monitoring, evaluation, and incident response.** AI 600-1 addresses these through suggested actions under the MEASURE and MANAGE subcategories and the incident-disclosure consideration, rather than as a named risk.

### Four primary considerations

|Consideration|What it covers|Where it appears in this workbook|
|-|-|-|
|Governance|Policies, roles, oversight, and third-party controls for generative AI|Part 2 and Section 2.5|
|Content provenance|Tracing the origin and history of content, and labeling or attributing sources|Source references in answers (Section 3.3); evidence in Section 4.4|
|Pre-deployment testing|Evaluating the system before release, including misuse and security testing|Part 4 and the approval gates in Section 5.2|
|Incident disclosure|Reporting and communicating generative AI incidents and errors|Section 5.4 and MANAGE 4.3|

### Applying AI 600-1 to the case study

1. **Confirm that generative AI is in scope.** The platform uses a hosted LLM and RAG, so the profile applies (MAP 2.1).
2. **Screen all 12 risks.** Record each as in scope or out of scope, with a short rationale, in the impact assessment (Section 3.4).
3. **Find suggested actions for the in-scope risks.** Look at AI 600-1 Section 3 under the subcategories you are working through, for example GOVERN 1.x or MEASURE 2.x. Note the action IDs.
4. **Select proportionately.** Choose actions that match the risk tier and tolerance. Record them as controls and evidence in the risk register (Section 4.3) and metrics (Section 4.4).
5. **Reassess on change.** A new model, provider, tool, or data source can change which risks are in scope (Section 5.3).

A list of GenAI risks is not a substitute for context-specific analysis. The same failure mode may have different impact depending on whether AI summarizes public marketing material or supports a regulated financial-services workflow.

## 1.5 The NIST AI RMF Playbook: from outcomes to actions

The Core says **what** should be true. The **NIST AI RMF Playbook** suggests **how** an organization might get there. It is a companion resource that NIST built with public and private partners. It gives suggested actions, documentation prompts, and references for the outcomes in the four functions.

**What NIST says about it.**

- It is voluntary. Organizations can borrow as many or as few suggestions as fit their use case. NIST describes it as neither a checklist nor a set of steps to follow in full.
- It is based on AI RMF 1.0 (January 2023). NIST says the Playbook will be updated after the framework is revised, which is the process now under way with the SI RMF 2.0 draft.
- It is a living resource that NIST updates periodically. It is available online with a page for each function (Govern, Map, Measure, and Manage), and it can be downloaded.

#### How a Playbook entry is organized

|**Part of the entry**|**What it contains**|**How to use it**|
|-|-|-|
|Outcome|The Core subcategory wording|Confirm what you are trying to achieve|
|About|Context and rationale for the outcome|Understand why it matters and what it covers|
|Suggested actions|Options for reaching the outcome|Pick the ones that fit your risk tier and context|
|Transparency and documentation|Questions that begin "Organizations can document the following", plus related resources|Turn them into the evidence you will keep|
|References|Further reading|Go deeper where the system is high risk|

#### Three layers of guidance

The Core, the Playbook, and AI 600-1 work together.

```mermaid
flowchart LR
    CORE["AI RMF Core subcategory<br/>The outcome<br/>e.g. MAP 4.1"]
    PB["Playbook<br/>General suggested actions,<br/>documentation questions,<br/>references"]
    GAI["AI 600-1<br/>Generative AI suggested actions<br/>e.g. MP-4.1-007"]
    SEL["Organization selects<br/>by risk tier and context<br/>adopt, adapt, or skip"]
    EV["Evidence<br/>Inventory, risk register,<br/>gate records"]
    CORE --> PB
    CORE --> GAI
    PB --> SEL
    GAI --> SEL
    SEL --> EV
```

The same subcategory, MAP 4.1, shows the three layers.

|**Layer**|**Source**|**What it gives**|**Example for MAP 4.1**|
|-|-|-|-|
|Outcome|AI RMF 1.0 Core|What should be true|Approaches for mapping the technology and legal risks of components, including third-party data or software, are in place, followed, and documented.|
|General actions|Playbook|Options for reaching it|Review third-party audit reports, terms, and contracts. Review release schedules and change-management plans. Inventory third-party material such as open-source software, foundation models, and data. Review redundancies in third-party technology and personnel.|
|Generative AI actions|AI 600-1|Options specific to generative AI|Re-evaluate models fine-tuned or enhanced on top of third-party models (action MP-4.1-007). Re-evaluate risks when adapting generative models to new domains (MP-4.1-008).|

#### Four worked examples

The suggested actions below are paraphrased from the Playbook. Read the Playbook entry itself for the full text, the documentation questions, and the references.

**Example 1: GOVERN 1.6, inventory of AI systems.** The outcome is that mechanisms are in place to inventory AI systems, resourced according to risk priorities. The Playbook explains that an inventory is an organized database of artifacts about an AI system or model, and that a complete inventory is more valuable than a partial one. Its suggestions include establishing policies for creating and maintaining the inventory, assigning responsibility for it, and defining its scope and recorded attributes. AI 600-1 adds generative-AI actions for this subcategory, such as listing generative AI systems and defining any exemptions.

*Use in the case study:* the AI system inventory record (Section 3.2) and Task A.

**Example 2: MAP 1.1, intended purpose and context.** The outcome is that the intended purpose, beneficial uses, laws and norms, and deployment settings are understood and documented. The Playbook warns that highly accurate systems can still cause harm and that broadly deployed tools tend to be reused, repurposed, and misused. Its suggestions include:

- Define and document the task, purpose, minimum functionality, and benefits.
- Identify non-AI or non-technology alternatives that might give more trustworthy outcomes.
- Determine end-user and organizational requirements, and delineate the expected and acceptable context of use.
- Identify human-AI roles, such as whether the system supports or replaces human decision making.
- Plan for human-AI configuration risks, and document the roles and responsibilities for human oversight.

Its documentation questions ask which AI actors are responsible for the system's decisions and aware of its limits, who maintains, monitors, and updates it after deployment, and who is accountable for ethical considerations across the lifecycle.

*Use in the case study:* the intended-purpose and prohibited-use statement (Section 3.3). The non-AI alternative is a conventional policy search, which also supports MANAGE 2.1.

**Example 3: MEASURE 2.7, security and resilience.** The Playbook separates two ideas. Resilience is the ability to return to normal function after an adverse event. Security includes resilience and also covers avoiding, protecting against, responding to, and recovering from attacks. Common concerns include adversarial examples, data poisoning, and exfiltration of models, training data, or intellectual property through system endpoints. Its suggestions include:

- Establish and track security tests and metrics, such as red-teaming activities, the rate of anomalous events, downtime, incident response times, and time to bypass.
- Use red-team exercises to test the system under adversarial or stress conditions, assess failure modes, and check whether it recovers.
- Adjust security procedures and countermeasures in response to test results and events in production.
- Verify that third-party AI resources and personnel undergo security audits and screening. A third party that fails to provide security information is a risk indicator.

*Use in the case study:* the metrics in Section 4.4 and the security test plan in Module 04 (tests T-01 to T-16).

**Example 4: MANAGE 2.4, supersede, disengage, or deactivate.** The Playbook lists reasons to take a system out of service, including end of life, risks beyond tolerance, mitigation beyond the organization's capacity, mitigations that do not meet legal or regulatory requirements, and an impending risk that cannot be mitigated in time. Its suggestions include:

- Regularly review bypass procedures, including redundant or backup systems that keep operations running.
- Identify incident thresholds that trigger bypass or deactivation.
- Apply change management to understand upstream and downstream consequences.
- Preserve materials for forensic, regulatory, and legal review, and run root-cause analysis after a bypass or deactivation.
- Decommission components that cannot be updated to meet criteria for redeployment, and set criteria for redeploying updated ones.

Its documentation questions ask about roles and delegation of authority, adversarial or stress testing, procedures for retiring the system, and how assessments decide whether to scale up, continue, or decommission.

*Use in the case study:* the kill switch and suspension criteria (Reflection question 5) and the incident model (Section 5.4).

#### How to use the Playbook

1. **Select subcategories.** Start with the subcategories that your risk tier and risk register make important.
2. **Read the outcome and the About text.** Confirm that you understand the intent.
3. **Choose suggested actions.** Mark each as adopted, adapted, or not applicable, and record why.
4. **Turn the documentation questions into evidence.** Decide which records you will keep and who owns them.
5. **Record and revisit.** Put the actions in the risk register and the gate evidence. Review them after a material change and when NIST updates the Playbook.

#### Applying the Playbook to the agent extension

The Playbook predates agents, MCP, and skills. Many ideas carry over, and some gaps need other resources.

|**Subcategory**|**Playbook ideas that carry over**|**Gap for the agent extension**|**Where to look**|
|-|-|-|-|
|MAP 3.5|Identify features that need human oversight, define and test oversight practices, and retest after major changes|No guidance on approval design for agent actions, such as showing the exact arguments|Module 04, Section 4.6 and ASI09|
|MANAGE 3.1|Document third-party components, watch for risk indicators such as irregular releases and weak change management, and let third parties report vulnerabilities|Does not cover tool permissions, tool descriptions, or skill content|Module 04, Section 4.6|
|MANAGE 3.2|Track pre-trained models in the inventory and monitor them as part of third-party risk tracking|Written for pre-trained models, so extend it by analogy to tool servers and skills|Inventory fields (Section 3.2)|
|MANAGE 2.4|Review bypass procedures, set thresholds, preserve materials, and analyze root causes|No mention of revoking agent credentials or disabling individual tools|Module 04 kill-switch pattern and Section 5.4|
|MEASURE 2.7|Track security tests and metrics and red-team under adversarial conditions|No agent-specific attack techniques|Modules 05 and 09 and Module 04 tests|

#### Limits to remember

- The Playbook is voluntary guidance, not a standard or a checklist.
- It is large. Selecting what fits your tier matters more than covering everything.
- It was written for AI RMF 1.0 and predates agentic systems.
- Some of its suggestions overlap with AI 600-1. Where both address a subcategory, prefer the more specific generative-AI action.
- Its structure and wording will change after the framework revision, so teach the method and check the current text.

## 1.6 Connecting to Modules 01 and 02: baseline and agent extension

Governance does not start from a blank page. The artifacts students built in Modules 01 and 02 are the evidence that Module 03 asks for. This section shows the connection, first for the read-only assistant and then for the case where an AI agent and an MCP tool server are introduced.

Module references use M01 for Module 01 and M02 L2.x for Module 02, Lesson 2.x. Zone and boundary numbers follow the six-zone model in Module 02, Section 4.10 (Lesson 2.5), and the extension in Module 02, Part 6.

### Phase 1 baseline: the read-only policy assistant

|Module 02 output|Module 03 governance artifact|AI RMF subcategories it supports|
|-|-|-|
|Component list and element types (L2.2, Sections 2.7 and 2.8)|AI system inventory record (Section 3.2)|GOVERN 1.6, MAP 2.1, MAP 4.1|
|System context diagram and scope (L2.2)|Intended purpose, prohibited uses, and system boundary (Section 3.3)|MAP 1.1, MAP 3.3|
|Ten-step RAG data flow diagram (L2.3)|Data flows and impact inputs for the impact assessment (Section 3.4)|MAP 4.1, MAP 5.1|
|Trust zones and trust boundaries (L2.4 and L2.5)|Control map and risk register entries (Section 4.3)|MAP 4.2, MEASURE 2.7, MANAGE 3.1|
|Assets, identities, and dependencies (L2.6)|Ownership, RACI, and third-party register (Sections 2.2 and 2.4)|GOVERN 2.1, GOVERN 6.1, MANAGE 3.2|
|Attack-surface analysis (L2.7)|Risk statements, metrics, and tier inputs (Sections 3.5, 4.2, 4.4)|MAP 5.1, MEASURE 1.1, GOVERN 1.3|
|Security control placement (L2.8)|Controls and evidence in the risk register (Section 4.3)|MEASURE 2.7, MANAGE 1.3|
|RAG lifecycle and agent loop (M01)|Capability categorization in the inventory|MAP 2.1|

### Phase 2 extension: an AI agent and an MCP tool server are introduced

Suppose the organization now adds an AI agent that can create service tickets through an MCP-connected tool server. The assistant no longer only answers questions. It can choose a tool, build the arguments, and cause a change in an enterprise system. This is the "material change" described in Section 5.3.

The diagram extends the six-zone trust model with two new zones (tool integration and enterprise action systems) and three new boundaries. Module 02, Part 6 builds this model in detail.

```mermaid
flowchart LR
    subgraph Z1["ZONE 1: USER ENDPOINT"]
        direction TB
        BR["Employee browser"]
        APR["Employee approval<br/>of designated actions"]
    end
    subgraph Z2["ZONE 2: ENTERPRISE APPLICATION"]
        direction TB
        APP["AI application<br/>and agent orchestrator"]
        RET["Retrieval and authorization"]
        PA["Prompt assembly"]
        RV["Response validation"]
        POL["Tool policy check<br/>allowlist, schema, scope"]
        SK["Skill packages<br/>reviewed and pinned"]
    end
    subgraph Z3["ZONE 3: ENTERPRISE DATA"]
        direction TB
        VDB[("Vector database")]
        SP[("SharePoint")]
    end
    subgraph Z4["ZONE 4: THIRD-PARTY AI PROVIDER"]
        LLM["Hosted LLM"]
    end
    subgraph Z5["ZONE 5: MONITORING"]
        LOG[("Logging and SIEM")]
    end
    subgraph Z6["ZONE 6: IDENTITY PROVIDER"]
        IDP["Enterprise IdP"]
    end
    subgraph Z7["ZONE 7: TOOL INTEGRATION (NEW)"]
        MCP["MCP tool server"]
    end
    subgraph Z8["ZONE 8: ENTERPRISE ACTION SYSTEMS (NEW)"]
        TKT["Ticketing API"]
    end
    BR -->|"TB-01: User request"| APP
    APP <-->|"TB-02: Identity interaction"| IDP
    APP --> RET
    RET <-->|"TB-03: Vector search"| VDB
    RET <-->|"TB-03: Enterprise data access"| SP
    RET --> PA
    PA -->|"TB-04: Prompt and context"| LLM
    LLM -->|"TB-05: Model output and tool-call request"| RV
    RV --> POL
    RV -->|"TB-06: Validated answer"| BR
    POL <-->|"TB-06: Approval request and decision"| APR
    POL -->|"TB-08: Tool call with scoped identity"| MCP
    MCP -->|"TB-09: Action on ticketing system"| TKT
    MCP -->|"TB-10: Tool result (untrusted input)"| PA
    APP -.->|"TB-07: Telemetry"| LOG
    MCP -.->|"TB-07: Tool audit events"| LOG
    APP -.->|"loads on demand"| SK
```

*Conceptual view. Dashed arrows are monitoring flows. TB-10 is drawn back into prompt assembly because tool results re-enter the model's context and must be treated as untrusted input.*

#### What changes

|Area|Baseline (read-only)|With agent and MCP|
|-|-|-|
|Capability (MAP 2.1)|RAG answers with source references|Answers plus tool selection and actions|
|Components|Application, retrieval, prompt assembly, validation, data stores, hosted LLM|Adds agent orchestrator, tool policy check, MCP tool server, ticketing API, tool credentials, and skills if adopted|
|Trust zones and boundaries|Six zones, TB-01 to TB-07|Adds Zone 7 (tool integration), Zone 8 (enterprise action systems), and TB-08 (tool call), TB-09 (action), TB-10 (tool result)|
|Identity|Employee identity plus a service identity for retrieval|Adds a tool identity and delegation of the employee's authority to the agent. On-behalf-of delegation is the preferred pattern.|
|Skills|None|Optional packaged instructions and scripts loaded by the agent. They need registration, review, and version control.|
|Context sources|Instructions, retrieved content, and history|Adds tool results, memory, and skill instructions. Each source needs a trust assessment and an owner.|
|Data flow|Documents in, answers out|Data also flows out to the ticketing system and returns as tool results|
|Risk tier (Section 3.5)|Tier 3 or Tier 2|Reassess. Authority and operational impact increase. Do not assume Tier 1; assess actual authority and potential harm.|
|Governance gate (Section 5.3)|Read-only pilot approval|Material change: reassess impact, controls, tier, and approval before enabling tools in production|

#### New risks the agent introduces

The extension adds the risk of unauthorized or duplicate tickets, and three further risks. Section 4.3 shows how risks like these are derived from the architecture and recorded in the register. For now, notice how each one follows from a new component or boundary.

|New risk|Example controls|Related subcategories|
|-|-|-|
|The agent creates unauthorized or duplicate tickets.|Tool allowlist; schema validation; scoped identity; approval for designated actions|MAP 3.5, MANAGE 2.4|
|Instructions hidden in tool results, tool descriptions, skill content, or stored memory steer the agent (indirect prompt injection).|Treat tool output as untrusted input; separate instructions from data; schema validation; policy check outside the model|MEASURE 2.7, MAP 4.2|
|The MCP tool server or an installed skill is over-permissioned, tampered with, or compromised and enables actions beyond ticketing.|Least-privilege tool identity; per-tool scopes; server and skill vetting; version control and pinning; network restrictions; audit logs|MAP 4.1, GOVERN 6.1, MANAGE 3.1|
|Confused deputy: the agent acts with broader rights than the requesting employee holds, for example through a shared service account or passthrough of full credentials.|Propagate user context; authorize at the tool; approval for designated actions; deny by default|MAP 3.5, MEASURE 2.7, GOVERN 3.2|

#### Subcategories most affected

|Subcategory|Why it matters now|Student action|
|-|-|-|
|GOVERN 1.6|The inventory is now incomplete|Add the agent, tool server, tool credentials, ticketing integration, skills, and agent identities|
|GOVERN 2.1|Ownership of identities and extensions must be assigned|Name owners for agent identities, tools, MCP servers, and skills|
|MAP 2.1|The capability category changes|Update the inventory and the categorization|
|MAP 3.5|Human oversight now covers actions|Define which actions need approval and test the approval path|
|MAP 4.1 and 4.2|New components and dependencies|Map each tool and skill and document its controls|
|MEASURE 2.7|The tool path is a new attack surface|Add tests for TB-08 to TB-10|
|MEASURE 2.4 and 3.1|Agent behavior can drift or loop|Monitor tool calls, arguments, and approvals in production|
|MANAGE 1.1|A new go or no-go decision is needed|Gate the tool before production use|
|MANAGE 2.4|The system must be stoppable|Define the kill switch and credential revocation|
|MANAGE 4.1|Monitoring must cover actions|Include approvals, overrides, and rollbacks|
|GOVERN 6.1 and 6.2|The tool server and skill authors may be third parties|Extend due diligence and contingency plans|

#### Teaching exercise: delta assessment

1. **Update the inventory.** Add the new components, record any skills, agent identities, and context sources, and change the capability field (GOVERN 1.6, MAP 2.1).
2. **Redraw the trust model.** Place the tool server and ticketing API in a zone and label TB-08 to TB-10 (MAP 4.1).
3. **Identify controls.** For each new boundary, list the controls to investigate (MAP 4.2).
4. **Update the risk register.** Derive the agent risks with the method in Section 4.3, score them, and add them as Phase 2 entries (MAP 5.1, MEASURE 2.7).
5. **Reassess the tier.** Explain what changed and why the tier does or does not change (GOVERN 1.3).
6. **Recommend a decision.** Choose approve with conditions, defer, or reject for the agent extension, and name the approver (MANAGE 1.1).

---

# Part 2 — GOVERN: Establish Enterprise Accountability

## 2.1 What GOVERN should accomplish

GOVERN creates the organizational conditions for consistent AI risk management. It establishes policies, roles, responsibilities, risk tolerance, workforce awareness, third-party oversight, and lifecycle accountability.

A practical enterprise AI governance policy should address:

1. Scope and applicability: which AI systems, services, models, and uses are covered.
2. Acceptable use: prohibited, restricted, approved, and experimental uses.
3. Accountability: business owner, system owner, model owner, data owner, security, privacy, legal, compliance, and risk roles.
4. Risk classification: criteria for impact and review depth.
5. Lifecycle gates: intake, procurement, design, testing, pilot, production, material change, and retirement.
6. Third-party oversight: provider due diligence, contractual requirements, data handling, model changes, incident notification, and exit.
7. Documentation: inventory, assessments, approvals, evidence, exceptions, and monitoring.
8. Incident management: reporting, containment, investigation, notification, recovery, and lessons learned.
9. Human oversight: who reviews outputs and when human approval is mandatory.
10. Continuous improvement: periodic reviews, metrics, audits, and policy updates.
11. Agent identity and authority: standards for agent identities, delegation, scope, lifetime, and revocation.
12. Context and memory: approved sources of context, handling and retention of memory, and who may change what the model sees.
13. Skills and extensions: registration, review, and change control for skills, tools, and MCP servers.

## 2.2 Governance roles and decision rights

A role is not automatically an individual. One person may perform several roles, but conflicting responsibilities and approval authority must remain explicit.

|Role|Primary accountability|Example decision or evidence|
|-|-|-|
|Executive sponsor|Business alignment and resources|Confirms strategic purpose and funding|
|Business/use-case owner|Intended purpose, users, business impact|Owns business case and acceptable-use definition|
|AI system owner|End-to-end system lifecycle|Maintains inventory and lifecycle evidence|
|Model owner|Model selection, evaluation, change management|Model documentation, evaluation results, change record|
|Data owner/steward|Data quality, classification, access, provenance|Data lineage, access approval, retention rules|
|Security architect/CISO delegate|Security architecture and control requirements|Threat model, security assessment, control exceptions|
|Privacy officer|Privacy obligations and privacy risk|Privacy impact assessment and privacy controls|
|Legal/compliance|Applicable obligations and contractual review|Regulatory and legal assessment|
|Enterprise risk|Risk methodology and challenge|Risk rating, aggregation, escalation|
|AI governance committee|Cross-functional oversight|Approval recommendation, exception escalation|
|Internal audit|Independent assurance|Audit findings and control-effectiveness assessment|
|Operations/SOC|Operational monitoring and response|Telemetry, alerts, incident records|
|Identity and access owner|Agent and tool identities, delegation, and credential lifecycle|Identity inventory, scope reviews, revocation procedure|
|Platform/integration owner|Tools, MCP servers, and skills|Extension register, review records, version history|

### RACI

R = Responsible, A = Accountable, C = Consulted, I = Informed.

We need to establish who is We need to establish who is Responsible, Accountable, consulted and Informed (RACI):

- Responsible performs the work.

- Accountable owns the outcome and decision.

- Consulted provides input.

- Informed receives updates.

A RACI is not enough unless accompanied by approval thresholds and escalation. 

### Example RACI TABLE

The purpose of RACI is to clarify who performs the work, who owns the outcome, whose expertise is required, and who needs to be kept informed.

|Activity|Business owner|AI system owner|Security|Privacy/Legal|AI governance committee|
|-|-|-|-|-|-|
|Define intended purpose|A/R|C|C|C|I|
|Maintain AI inventory|A|R|C|C|I|
|Conduct threat assessment|C|R|A/R|C|I|
|Conduct privacy assessment|C|R|C|A/R|I|
|Approve high-impact production use|R|C|C|C|A|
|Approve a new tool, MCP server, or skill|C|R|A|C|I|
|Approve agent identity and delegation model|C|R|A/R|C|I|
|Accept residual business risk|A\*|R|C|C|C|
|Monitor system operation|A|R|R|C|I|

\*The organization must define risk acceptance authority. A business owner should not accept risks reserved to an executive risk owner, board committee, or other designated authority.

Let's use "Conduct Threat Assessment" to understand how the RACI table works.

Assume an organization is developing an AI-powered employee assistant that uses Retrieval-Augmented Generation (RAG) to retrieve internal company policies from SharePoint and generate answers using a hosted Large Language Model (LLM).

The organization wants to conduct a threat assessment before deploying the AI system.

Potential threats include:

- Prompt injection through malicious documents.

- Unauthorized access to confidential company information.

- Exposure of sensitive data to an external LLM provider.

- Compromised application identities or excessive permissions.

- Insecure integrations with enterprise systems.

- AI-generated responses that disclose sensitive information.

Here is how each stakeholder contributes.

A. Business Owner – Consulted (C)

The Business Owner provides the business context needed to understand and prioritize threats.

What is expected:

1. Explains why the organization is implementing the AI system and what business processes it supports.

2. Identifies critical business information and processes that the AI system will access.

3. Explains the potential business impact if the AI system is compromised, unavailable or produces incorrect information.

4. Provides input into business risk tolerance and the consequences of different threat scenarios.

5. Reviews significant findings to understand their implications for business operations.

6. Provides input when Security needs to prioritize threats based on business impact.

Practical example:

The AI assistant provides employees with financial policies. The Business Owner explains that unauthorized disclosure of certain financial policies could expose sensitive business information, while inaccurate policy guidance could lead to financial or regulatory consequences.

Security uses this information to understand the business impact and prioritize the threat scenarios.

Why C 

The Business Owner contributes business knowledge and risk context but does not lead the technical threat assessment or own its methodology.

B. AI System Owner – Responsible (R)

The AI System Owner provides the technical and architectural information required to conduct the threat assessment.

What is expected:

1. Provides the AI system architecture and architecture diagrams.

2. Identifies system components, including the application, APIs, vector database, embedding service and hosted LLM.

3. Documents data flows, trust boundaries and external dependencies.

4. Identifies human identities, workload identities, service accounts, API keys and application permissions.

5. Explains how user prompts are processed, how documents are retrieved and how responses are generated.

6. Provides information about existing security controls and configurations.

7. Works with Security to validate identified threats and develop remediation plans.

Practical example:

The AI System Owner explains that:

- Employees authenticate through Microsoft Entra ID.

- The application retrieves approved documents from SharePoint.

- An embedding service converts content into vector representations.

- A vector database stores and retrieves relevant content.

- Retrieved content is sent to a hosted LLM for inference.

- The generated response is returned to the employee.

This architectural information helps Security identify potential attack paths and security weaknesses.

Why R?

The AI System Owner is responsible for supplying the technical details and supporting the assessment, but Security owns the security assessment process.

C. Security – Accountable and Responsible (A/R)

Security leads the threat assessment and is accountable for ensuring that it is properly conducted and documented.

What is expected:

1. Reviews the AI architecture and identifies attack surfaces and trust boundaries.

2. Identifies potential threat actors, attack vectors and attack scenarios.

3. Uses frameworks such as MITRE ATLAS and OWASP Top 10 for LLM Applications to identify relevant AI-specific threats.

4. Evaluates threats involving prompt injection, sensitive information disclosure, insecure output handling, excessive agency and identity compromise.

5. Evaluates existing preventive, detective and corrective security controls.

6. Assesses likelihood, impact and risk ratings using the organization's risk methodology.

7. Documents identified threats, security gaps and recommended mitigations.

8. Works with the AI System Owner to define remediation actions and validate security requirements.

Practical example:

Security identifies that a malicious document uploaded to SharePoint could contain hidden instructions designed to manipulate the LLM.

Security documents the threat, identifies the potential attack path, evaluates existing controls and recommends mitigations, including:

- Treating retrieved documents as untrusted input.

- Enforcing document-level authorization outside the LLM.

- Separating system instructions from retrieved content.

- Validating model outputs.

- Monitoring suspicious retrieval and prompt activity.

Why A/R?

Security owns the assessment methodology and is answerable for the quality and completeness of the threat assessment. Security also performs the technical analysis.

This is why Security receives both A and R.

D. Privacy/Legal – Consulted (C)

Privacy and Legal provide specialist advice to ensure that the threat assessment considers privacy, regulatory, contractual and legal implications.

What is expected:

1. Determines whether the AI system processes personal, confidential or regulated information.

2. Reviews how prompts, retrieved documents, embeddings and model inputs may expose personal information.

3. Evaluates data retention, data residency, consent and cross-border processing requirements where applicable.

4. Reviews contractual and regulatory obligations associated with external AI providers.

5. Identifies privacy risks arising from data collection, processing, storage and sharing.

6. Recommends privacy safeguards and legal requirements.

Practical example:

Security identifies that the AI assistant could retrieve employee records and send portions of those records to a hosted LLM.

Privacy/Legal evaluates whether this processing is permitted, whether the provider's data handling terms are acceptable and whether additional privacy safeguards are necessary.

Why C?

Privacy/Legal provides specialized expertise that informs the assessment. However, it does not lead the technical threat assessment.

E. AI Governance Committee – Informed (I)

The AI Governance Committee receives the assessment results to maintain oversight of AI-related risks and governance requirements.

What is expected:

1. Receives the completed threat assessment and its findings.

2. Reviews significant threats and their potential business implications as part of governance oversight.

3. Ensures that significant AI risks are visible within the organization's governance process.

4. Tracks whether identified risks have appropriate owners and remediation plans, according to its mandate.

5. Escalates significant concerns where governance review or approval is required.

6. Uses the assessment results as input into AI system approval and ongoing governance activities.

Practical example:

The committee receives a threat assessment report identifying a high-risk exposure involving unauthorized retrieval of confidential company documents.

It reviews the finding through its governance process and determines whether additional review, remediation or escalation is required.

Why I?

The committee is informed of the assessment outcome. It does not perform the technical assessment itself.

However, if the committee has formal authority to approve high-risk AI systems or accept certain categories of residual risk, it may be Accountable for those separate approval activities.

## 2.3 Risk appetite and tolerance

**Risk appetite** is the broad amount and type of risk an organization is willing to pursue or retain in achieving its objectives.

**Risk tolerance** defines the acceptable variation or threshold for a particular risk or objective.

Illustrative policy statements:

* No tolerance for unauthorized disclosure of customer non-public information.
* Very low tolerance for autonomous execution of customer-impacting financial transactions without approved controls.
* Low tolerance for unreviewed AI-generated regulatory or legal advice.
* Moderate tolerance for low-impact internal productivity assistance when outputs are clearly labeled and users retain responsibility for decisions.

These are examples, not universal thresholds. The organization must approve its own appetite and tolerance statements.

## 2.4 Third-party and AI supply-chain governance

The organization remains accountable for its use of an AI service even when a provider operates the model or infrastructure.

Due diligence should consider:

* Provider identity, ownership, financial and operational resilience
* Model origin, versioning, update practices, and change notification
* Training and use of customer prompts or outputs
* Retention, deletion, residency, and subprocessors
* Security assurance, vulnerability handling, and incident notification
* Access control, tenant isolation, encryption, and logging
* Availability, service continuity, and exit arrangements
* Evaluation evidence, known limitations, and prohibited uses
* Skills, tool servers, and other extensions: authorship, review, update channel, and any executable content
* Contractual rights to audit, obtain evidence, and terminate

## 2.5 GOVERN categories and subcategories (AI RMF 1.0)

GOVERN has six categories and 19 subcategories. It applies across the whole organization and informs MAP, MEASURE, and MANAGE. The table paraphrases each outcome; use NIST AI 100-1, Table 1 for the authoritative wording. For suggested actions and documentation questions, see the Playbook's Govern page (https://airc.nist.gov/airmf-resources/playbook/govern/).

**Reading the extra columns.** *Link to Modules 01-02* points to the earlier artifact that produces the evidence (M01 = Module 01; M02 L2.5 = Module 02, Lesson 2.5; zone and boundary numbers use the six-zone model). *If agent and MCP are added* shows how the outcome changes when the agent and MCP tool server described in Section 1.6 are introduced.

|Subcategory|Outcome (paraphrased)|Case-study application|Link to Modules 01-02|If agent and MCP are added|
|-|-|-|-|-|
|**GOVERN 1 — Policies, processes, procedures, and practices for mapping, measuring, and managing AI risk are in place, transparent, and implemented effectively**|||||
|GOVERN 1.1|Legal and regulatory requirements involving AI are understood, managed, and documented.|Legal and compliance review; contract review for the hosted LLM provider.|—|New legal questions: automated actions on enterprise systems and the tool-server terms.|
|GOVERN 1.2|Trustworthiness characteristics are built into policies, processes, procedures, and practices.|Trade-offs between characteristics are documented (Section 1.3).|—|Safe and secure-and-resilient now cover actions, not only text.|
|GOVERN 1.3|The level of risk management effort is set according to the organization's risk tolerance.|Risk tiering (Section 3.5) and appetite statements (Section 2.3).|M02 L2.7 attack-surface findings feed the tier.|Tier is reassessed because authority and autonomy increase (Section 3.5).|
|GOVERN 1.4|Risk management processes and outcomes rest on transparent policies and controls that reflect risk priorities.|Governance policy (Section 2.1) and approval gates (Section 5.2).|M02 L2.8 control placement.|Gates must cover tool onboarding and permission changes (Section 5.3).|
|GOVERN 1.5|Ongoing monitoring and periodic review are planned, with clear roles and a defined review frequency.|Review dates in the inventory; monitoring metrics (Section 4.4).|—|Add review of tool permissions and tool-server versions.|
|GOVERN 1.6|AI systems are inventoried, with resources matched to risk priorities.|AI system inventory record (Section 3.2).|M02 L2.2 component list and element types.|Inventory adds the agent, MCP tool server, tool credentials, ticketing integration, skills, and agent identities.|
|GOVERN 1.7|AI systems can be decommissioned or phased out safely, without adding risk or eroding trust.|Retirement gate: revoke access, retain evidence, delete data (Section 5.2).|—|Decommissioning includes revoking tool credentials and removing tool registrations.|
|**GOVERN 2 — Accountability structures empower, assign, and train the right teams and individuals**|||||
|GOVERN 2.1|Roles, responsibilities, and lines of communication for AI risk are documented and clear.|RACI and decision rights (Section 2.2).|M02 L2.6 assets, identities, and dependencies.|RACI adds an owner for the tool server, for each tool's permissions, and for agent identities and skills.|
|GOVERN 2.2|Personnel and partners receive AI risk management training suited to their duties.|Training for system owners, reviewers, and SOC analysts; provider obligations.|—|Reviewers and SOC trained on agent actions, tool logs, and approval handling.|
|GOVERN 2.3|Executive leadership takes responsibility for decisions about AI development and deployment risk.|Residual-risk acceptance authority (RACI footnote, Section 2.2).|—|Executive acceptance for residual risk of action-capable behavior.|
|**GOVERN 3 — Workforce diversity, equity, inclusion, and accessibility processes are prioritized**|||||
|GOVERN 3.1|Decisions about mapping, measuring, and managing AI risk are informed by a diverse team (demographics, disciplines, experience, expertise, backgrounds).|Multidisciplinary AI Governance Working Group (Part 6 exercise).|—|Add ticketing-system and automation owners to the working group.|
|GOVERN 3.2|Roles and responsibilities for human-AI configurations and oversight are defined and differentiated in policy.|Which outputs and actions require human review or approval.|—|Defines which actions need human approval and which can run automatically.|
|**GOVERN 4 — Organizational teams are committed to a culture that considers and communicates AI risk**|||||
|GOVERN 4.1|Policies and practices foster a critical-thinking, safety-first mindset across design, development, deployment, and use.|Challenge function from security, privacy, and risk (Section 2.2).|M02 L2.5 exercise: challenge the students' assumptions.|Challenge the "read-only" assumption: the tool turns advice into action.|
|GOVERN 4.2|Teams document the risks and potential impacts of the AI they design, deploy, evaluate, and use, and communicate them widely.|AI impact assessment (Section 3.4) and risk register (Section 4.3).|—|Document action risks as well as answer-quality risks.|
|GOVERN 4.3|Practices enable AI testing, incident identification, and information sharing.|Test harness, incident reporting channel, lessons learned (Section 5.4).|—|Tool-misuse testing and agent incident reporting.|
|**GOVERN 5 — Processes for robust engagement with relevant AI actors**|||||
|GOVERN 5.1|Policies and practices collect, consider, prioritize, and integrate feedback from people outside the team about individual and societal impacts.|Employee and stakeholder input to the impact assessment.|—|Ticketing and operations teams give feedback on wrong or duplicate tickets.|
|GOVERN 5.2|Mechanisms let teams regularly incorporate adjudicated feedback from AI actors into design and implementation.|Feedback triage feeding backlog and material-change review.|—|Route tool-related feedback into permission and prompt reviews.|
|**GOVERN 6 — Policies address risks and benefits from third-party software, data, and other supply-chain issues**|||||
|GOVERN 6.1|Policies address AI risks tied to third parties, including infringement of third-party intellectual property or other rights.|Provider due diligence (Section 2.4).|M02 L2.6 dependencies (hosted LLM).|Adds the MCP tool server, any third-party tool providers, and skill authors to due diligence.|
|GOVERN 6.2|Contingency processes exist to handle failures or incidents in third-party data or AI systems deemed high-risk.|Provider outage, model withdrawal, and exit plans.|M02 Zone 4, third-party AI provider.|Contingency if the tool server or ticketing API fails or is withdrawn.|

**Currency note for GOVERN 3.** The table follows the January 2023 text of AI RMF 1.0. The July 2025 White House AI Action Plan recommended that NIST remove references to misinformation, diversity, equity and inclusion, and climate change from the framework, and the SI RMF 2.0 draft is NIST's update in response. Check how GOVERN 3 and related wording appear in the draft before adopting changes in policy.

---

# Part 3 — MAP: understand context and impacts

## 3.1 Why MAP comes before risk scoring

A risk cannot be meaningfully assessed without understanding what the system is intended to do, who may be affected, how it works, what information it processes, and the environment in which it operates.

MAP should establish:

* Intended purpose and business value
* System boundaries and components
* Users, affected individuals, and other AI actors
* Data sources, data flows, and data sensitivity
* Dependencies, providers, models, tools, and integrations
* Operating conditions and foreseeable misuse
* Human oversight and decision authority
* Potential benefits, harms, and affected stakeholders
* Lifecycle stage and planned changes

## 3.2 AI system inventory

An AI inventory is more than a list of model names. It should identify the system, its purpose, ownership, data, dependencies, risk classification, approval status, and lifecycle state.

### Student template: AI system inventory

|Field|Example entry for the case study|
|-|-|
|System ID|AI-FS-001|
|System name|Enterprise Autonomous AI Platform|
|Business owner|Head of Operations|
|Technical/system owner|Enterprise AI Platform Lead|
|Intended purpose|Assist employees in locating internal procedures and initiating approved service workflows|
|AI capability|Hosted LLM, RAG, agent/tool execution|
|Users|Authenticated employees|
|Affected stakeholders|Employees, customers whose information may appear in records, operations teams|
|Data processed|Employee queries, internal policies, retrieved content, service-ticket metadata|
|Data classification|Internal; may include confidential content depending on source documents|
|External dependencies|Hosted LLM provider, cloud platform, identity provider|
|Tools/integrations|SharePoint, vector database, ticketing API, MCP tool server|
|Skills and extensions|None approved for the pilot. Any skill requires registration, review, and a named owner.|
|Agent identities and delegation|Dedicated agent identity. On-behalf-of tokens for ticket actions. Create-only tool identity. Credential owner named.|
|Context sources and memory|Approved SharePoint policy sites. Tool results treated as untrusted. No long-term memory in the pilot.|
|Human oversight|Employee review; approval required for designated actions|
|Lifecycle state|Pilot|
|Risk tier|To be determined by assessment|
|Approval evidence|Security, privacy, legal, model evaluation, business approval|
|Review date|Defined by governance policy|

## 3.3 Determine intended purpose and prohibited uses

The same model can create different risks depending on the purpose and decision it supports.

You need to be able to distinguish:

* Intended purpose: what the system is approved to do.s.
* Foreseeable use: how users may reasonably use it, including misuse.
* Prohibited use: what the organization explicitly disallows.
* System boundary: components and dependencies within the assessment.
* Affected stakeholders: people or groups influenced by the system, even if they are not direct users.

**Approved intended purpose (proposed):**

* Search and summarize internal operational policies for authenticated employees.
* Provide source references so employees can verify information.
* Draft service-ticket descriptions.
* Create a ticket only through an approved, authenticated workflow with policy-enforced authorization.

**Prohibited or out-of-scope uses (proposed):**

* Make autonomous credit, eligibility, employment, or disciplinary decisions.
* Provide binding legal, regulatory, or financial advice.
* Retrieve documents solely because the platform service identity can access them.
* Execute privileged actions based only on natural-language model output.
* Send customer-sensitive data to an unapproved model endpoint.
* Use production data for model training without a separately approved basis and controls.

These statements must be approved by the appropriate business, risk, legal, privacy, and security authorities.

## 3.4 AI impact assessment

An AI impact assessment examines how the system may affect people, the organization, and other stakeholders. It should be proportionate to the system's purpose, autonomy, scale, and potential harm.

Ask yourself these questions:

1. Who benefits from the system?
2. Who may be harmed or disadvantaged?
3. What decisions or actions can the system influence or execute?
4. What happens if the output is wrong, biased, unavailable, manipulated, or misunderstood?
5. Can affected people challenge or correct an outcome?
6. Is meaningful human oversight available?
7. What data is collected, inferred, retained, or shared?
8. What happens when the model, prompt, data, provider, or tool changes?

From a dimension perspective:

|Dimension|Questions|
|-|-|
|Customer/individual impact|Could the system expose personal information or affect customer outcomes?|
|Operational impact|Could incorrect output disrupt service or create incorrect tickets/workflows?|
|Financial impact|Could it cause loss, fraud, unauthorized commitments, or control failures?|
|Legal/regulatory impact|Could it breach obligations or create unsupported regulated advice?|
|Security impact|Could it enable data leakage, prompt injection, privilege misuse, or unsafe tool execution?|
|Reputational impact|Could misleading or harmful output damage trust?|
|Workforce impact|Could it change employee responsibilities, monitoring, or performance evaluation?|

## 3.5 Risk tiering

Risk tiers are an enterprise governance mechanism. NIST AI RMF does not prescribe a universal four-tier scoring model. The organization should define and validate its own classification method.

|Tier|Description|Typical governance response|
|-|-|-|
|Tier 1 — Critical|Potential for severe individual, financial, legal, safety, or systemic harm; high autonomy or consequential decisions|Executive/committee approval, extensive independent testing, formal impact assessments, strict monitoring, explicit residual-risk acceptance|
|Tier 2 — High|Significant operational, privacy, security, or customer impact|Cross-functional review, documented testing, security/privacy/legal approval, enhanced monitoring|
|Tier 3 — Moderate|Limited impact with meaningful safeguards and human review|Standard assessment, owner approval, defined monitoring|
|Tier 4 — Low|Low-impact assistance with limited data and no consequential action|Lightweight intake, baseline controls, periodic review|

The initial read-only policy assistant may be Tier 3 or Tier 2 depending on document sensitivity, scale, and consequences of incorrect guidance. Adding a ticket-creation agent increases autonomy and operational impact. If the system can trigger privileged or customer-impacting actions, reassess the tier. Do not assume every agent is Tier 1; assess actual authority and potential harm.

## 3.6 MAP categories and subcategories (AI RMF 1.0)

MAP has five categories and 18 subcategories. Its outcomes are the basis for MEASURE and MANAGE. After MAP, users should have enough contextual knowledge about the system's impacts to support an initial decision on whether to design, develop, or deploy it. The table paraphrases each outcome; use NIST AI 100-1, Table 2 for the authoritative wording. For suggested actions and documentation questions, see the Playbook's Map page (https://airc.nist.gov/airmf-resources/playbook/map/).

**Reading the extra columns.** *Link to Modules 01-02* points to the earlier artifact that produces the evidence (M01 = Module 01; M02 L2.5 = Module 02, Lesson 2.5; zone and boundary numbers use the six-zone model). *If agent and MCP are added* shows how the outcome changes when the agent and MCP tool server described in Section 1.6 are introduced.

|Subcategory|Outcome (paraphrased)|Case-study application|Link to Modules 01-02|If agent and MCP are added|
|-|-|-|-|-|
|**MAP 1 — Context is established and understood**|||||
|MAP 1.1|Intended purposes, beneficial uses, applicable laws and norms, and deployment settings are understood and documented, including users, impacts, assumptions, limits, and evaluation metrics.|Intended-purpose and prohibited-use statements (Section 3.3).|M02 L2.2 system context diagram and scope.|Purpose now includes creating tickets; foreseeable misuse includes tool abuse.|
|MAP 1.2|Interdisciplinary AI actors with diverse expertise take part in establishing context, and their participation is documented.|Working-group membership record.|—|Add automation, IAM, and ticketing-system owners.|
|MAP 1.3|The organization's mission and goals for AI are understood and documented.|Executive sponsor's strategic purpose.|—|Check that automated actions fit the organization's goals for AI.|
|MAP 1.4|The business value or context of use is defined, or re-evaluated for existing systems.|Business case owned by the business owner.|—|Weigh the value of ticket automation against the added risk.|
|MAP 1.5|Organizational risk tolerances are determined and documented.|Risk appetite and tolerance statements (Section 2.3).|—|Tolerance for autonomous actions is lower than for read-only advice (Section 2.3).|
|MAP 1.6|System requirements are elicited from AI actors, and design decisions consider socio-technical implications.|Security and privacy requirements from the Module 02 threat model.|M02 L2.8 security requirements.|Add requirements: scoped tool identity, tool allowlist, schema validation, approval.|
|**MAP 2 — The AI system is categorized**|||||
|MAP 2.1|The tasks the system supports and the methods used are defined (for example classifier, generative model, recommender).|Inventory field "AI capability": hosted LLM, RAG, agent. This is the trigger to apply AI 600-1.|M01 RAG lifecycle and agent loop.|Capability changes from RAG to an agent with tool use. Re-categorize.|
|MAP 2.2|Knowledge limits and how humans use and oversee outputs are documented for relevant AI actors.|Known limitations; source references; human verification.|—|Document what the agent may do and where humans must approve.|
|MAP 2.3|Scientific integrity and evaluation considerations are identified, including experimental design, data selection, trustworthiness, and construct validity.|Design of the evaluation dataset and test scenarios.|—|Evaluate tool choice and argument correctness, not only answer quality.|
|**MAP 3 — Capabilities, usage, goals, benefits, and costs are understood against appropriate benchmarks**|||||
|MAP 3.1|Potential benefits of the intended functionality and performance are examined and documented.|Benefits side of the impact assessment (Task C).|—|Time saved by ticket drafting and creation.|
|MAP 3.2|Potential costs, including non-monetary costs of errors and trustworthiness failures, are examined against risk tolerance.|Impact dimensions table (Section 3.4).|—|Cost of wrong, duplicate, or unauthorized tickets (R-05).|
|MAP 3.3|The targeted application scope is specified from capability, context, and categorization.|Out-of-scope uses (Section 3.3).|M02 L2.2 scope boundary.|Scope states which tools and actions are in or out.|
|MAP 3.4|Processes for operator and practitioner proficiency, relevant standards, and certifications are defined and assessed.|Reviewer and operator competence for AI outputs.|—|Proficiency of staff who approve or review actions.|
|MAP 3.5|Human oversight processes are defined, assessed, and documented in line with GOVERN policies.|Approval required for designated agent actions.|M02 L2.5 boundary controls.|Central: approval before designated actions, and the ability to pause the agent.|
|**MAP 4 — Risks and benefits are mapped for all components, including third-party software and data**|||||
|MAP 4.1|Approaches for mapping technology and legal risks of components, including third-party data and software and IP infringement, are in place and documented.|Dependency and data-flow mapping from the Module 02 architecture.|M02 L2.3 DFD and L2.6 dependencies.|New dependencies: MCP tool server, ticketing API, tool libraries, skills.|
|MAP 4.2|Internal risk controls for components, including third-party AI, are identified and documented.|Control per component: gateway, vector database, MCP tool server, provider.|M02 L2.8 control placement.|Controls per tool: authorization, schema validation, rate limits, logging. Controls per skill: source review, version pinning, script restrictions.|
|**MAP 5 — Impacts to individuals, groups, communities, organizations, and society are characterized**|||||
|MAP 5.1|The likelihood and magnitude of each beneficial or harmful impact are identified and documented, using expected use, past uses, incident reports, outside feedback, or other data.|Likelihood and impact scoring in the risk register (Section 4.3).|M02 L2.7 attack-surface analysis.|Impact now includes unauthorized or duplicate actions in enterprise systems.|
|MAP 5.2|Practices and personnel support regular engagement with AI actors and integrate feedback on positive, negative, and unanticipated impacts.|Feedback loop with users and affected stakeholders.|—|Feedback channel from ticket recipients and operations teams.|

---

# Part 4 — MEASURE: Assess risks and build evidence

## 4.1 What MEASURE means

MEASURE involves selecting methods and metrics to analyze, assess, benchmark, and track AI risks. It is not limited to model accuracy testing.

Assessment should cover the model, data, application, integrations, people, processes, and operating environment.

Some of the evaluation domains:

* Security: prompt injection, sensitive-data exposure, access-control bypass, tool misuse, supply-chain compromise
* Privacy: data minimization, leakage, retention, deletion, inference risks
* Reliability: factual correctness, retrieval quality, robustness, failure handling
* Safety and misuse: harmful outputs, unsafe recommendations, misuse pathways
* Fairness: relevant bias and disparate impact where applicable
* Transparency: source attribution, limitations, user communication, traceability
* Human factors: overreliance, automation bias, escalation and override effectiveness
* Operations: availability, latency, drift, change detection, incident readiness

## 4.2 Inherent risk, control effectiveness, and residual risk

* **Inherent risk:** Risk before considering the effectiveness of controls.
* **Control effectiveness:** How well implemented controls reduce likelihood and/or impact.
* **Residual risk:** Risk remaining after controls are applied.
* **Risk acceptance:** A documented decision by an authorized risk owner to retain residual risk.

A control being documented does not prove it works. Evidence should demonstrate design and operating effectiveness.

### Illustrative risk scoring

Use a simple 1–5 scale for likelihood and impact:

`Inherent score = Likelihood × Impact`

|Score|Illustrative rating|
|-:|-|
|1–4|Low|
|5–9|Moderate|
|10–16|High|
|17–25|Critical|

This is a teaching example, not a NIST-prescribed formula. An enterprise must define scoring criteria, thresholds, aggregation, and escalation rules.

### Worked example: unauthorized retrieval

Lets review this risk statement:

“An employee may retrieve confidential policy content that they are not authorized to access because the RAG retrieval service uses a broad service identity without consistently enforcing the employee's document-level permissions.”

Break it down:

- Asset: confidential policy documents and vector chunks.

- Threat/event: unauthorized retrieval.

- Vulnerability: broad service identity; missing or weak user-level authorization filters.

- Impact: unauthorized disclosure and potential compliance consequences.

- Inherent rating: illustrative likelihood 4 × impact 5 = 20, critical.

- Controls: user-context authorization, server-side ACL filtering, tenant isolation, deny-by-default, negative tests, audit.

- Evidence: test results, configuration, logs, entitlement review.

- Residual rating: illustrative likelihood 2 × impact 5 = 10, high.

- Decision: do not proceed until the control is implemented and evidenced; high residual risk requires the appropriate authority.

|Attribute|Assessment|
|-|-|
|Risk statement|The RAG service retrieves confidential policy content that the requesting employee is not authorized to access.|
|Threat/event|A user manipulates a query or exploits a retrieval authorization weakness.|
|Vulnerability/condition|Retrieval uses a broad service identity without enforcing the employee's document-level permissions.|
|Impact|Unauthorized disclosure of confidential or customer-related information.|
|Inherent likelihood|4 — Likely (illustrative)|
|Inherent impact|5 — Severe (illustrative)|
|Inherent score|20 — Critical|
|Controls|User-context authorization, server-side ACL filters, tenant isolation, deny-by-default retrieval, access tests, audit logs|
|Evidence|Negative authorization test results, access-control design, retrieval logs, periodic entitlement review|
|Residual likelihood|2 — Unlikely (illustrative)|
|Residual impact|5 — Severe|
|Residual score|10 — High|
|Risk owner|Business/data owner, with security challenge|
|Treatment|Mitigate; do not approve production until required controls are evidenced|

Controls may reduce likelihood without reducing the severity of a successful disclosure.

## 4.3 Building the risk register

A risk register is not copied from a list. It is built from the system in front of you. Start from your architecture, write each risk as a cause-and-effect statement, and then use a catalog to check that you did not miss anything. A catalog is a check, not a source: if you start from a list of risks, you get a generic register that does not match your system.

### Inputs

|Input|Where it comes from|What it gives the register|
|-|-|-|
|Architecture and trust boundaries|Module 02, Parts 4 and 6|Where things can go wrong: each boundary and each new component|
|Attack-surface register|Module 02, Section 5.2 and the architecture workbook|Candidate attacks and failures for each component|
|Impact assessment|Section 3.4|How bad a failure would be, and for whom|
|Intended purpose and prohibited uses|Sections 3.3 and 3.5|What the system must not do|
|Third-party map|Section 2.4|Risks that sit with providers and suppliers|
|AI 600-1 risk list|Section 1.4|A completeness check: have you considered each generative AI risk?|
|Stakeholders|Section 2.2|Who owns the risk and who is affected|

### The method

```mermaid
flowchart TD
    S1["1. Fix the scope<br/>Which phase and which system version?"]
    S2["2. Walk the architecture<br/>Each boundary and each new component"]
    S3["3. Check against AI 600-1<br/>Anything missing?"]
    S4["4. Write risk statements<br/>Because cause, event could affect asset,<br/>causing impact"]
    S5["5. Consolidate<br/>Merge duplicates, split mixed risks"]
    S6["6. Name an owner and score<br/>Inherent likelihood x impact"]
    S7["7. Review and maintain<br/>After every material change"]
    S1 --> S2 --> S3 --> S4 --> S5 --> S6 --> S7
    S7 -.->|"new component or phase"| S1
```

1. **Fix the scope.** Decide which phase you are registering. The baseline (Phase 1) and the agent extension (Phase 2) have different architectures and therefore different risks. Record the phase for every risk.
2. **Walk the architecture.** Follow a request through the system and stop at each trust boundary and each new component. At each stop ask: what asset is here, who or what could cause a failure, and what would the failure look like?
3. **Check against AI 600-1.** Go through the 12 generative AI risks in Section 1.4 and ask whether any apply to a component you walked past. Add what you missed. Do not add a risk just because it is on the list. It must trace back to your architecture.
4. **Write risk statements.** Use one sentence in this form: *Because [cause], [event] could [affect asset], causing [impact].* A statement with a cause, an event, an asset, and an impact can be scored, owned, and tested. "AI is biased" cannot.
5. **Consolidate.** Merge statements that have the same cause and the same control. Split statements that mix two causes, because they need different controls and owners.
6. **Name an owner and score.** Assign an owner who can act on the risk, then score inherent likelihood and impact on the 1 to 5 scale from Section 4.2.
7. **Review and maintain.** Update the register after every material change (Section 5.3). A new component or phase restarts the method at step 1.

### Worked derivation: R-01 to R-09

The table shows how each risk comes from a signal in the architecture, and how the catalog check confirms it. The plain-language themes are the topics Module 04 teaches in detail using the OWASP lists.

|ID|Signal in the architecture|Risk statement (cause, event, asset, impact)|Catalog check|Why it made the list|
|-|-|-|-|-|
|R-01|TB-03: retrieval reads the vector database, while permissions live in SharePoint|Because retrieval may not apply the requesting employee's permissions, the assistant could return restricted policy content, causing a confidentiality breach|AI 600-1 Data privacy, Information security. Theme: data exposure through retrieval|The most valuable asset meets the boundary where authorization is easiest to lose|
|R-02|TB-05 and TB-06: the model's output becomes an answer that employees act on|Because the model can state wrong guidance with confidence, employees could follow an incorrect procedure, causing operational or regulatory errors|AI 600-1 Confabulation. Theme: unreliable output|The business purpose depends on correct answers|
|R-03|TB-01 and TB-03: user text and retrieved documents both reach the prompt|Because untrusted text enters the same context as instructions, injected instructions could change the assistant's behavior, causing disclosure or unsafe output|AI 600-1 Information security. Theme: prompt injection|Any text that reaches the model may be treated as an instruction|
|R-04|TB-04 and Zone 4: prompts and context leave the enterprise for a hosted provider|Because prompts and retrieved content are sent to an external provider, sensitive content could be retained or used beyond policy, causing a privacy and contractual breach|AI 600-1 Data privacy, Value chain and component integration. Theme: third-party data handling|Data leaves the enterprise's direct control|
|R-05|Zone 4: the enterprise does not control the hosted model|Because the provider can change or retire the model, behavior or availability could change without notice, causing earlier test evidence to become invalid|AI 600-1 Value chain and component integration. Theme: third-party change|Test results are only valid for the model version that was tested|
|R-06 (Phase 2)|TB-08 and TB-09: the agent calls a tool that creates records in the ticketing system|Because the agent can create tickets, a wrong or manipulated request could create unauthorized or duplicate tickets, causing operational disruption|AI 600-1 Human-AI configuration, Information security. Theme: excessive agency|The system now acts as well as advises|
|R-07 (Phase 2)|TB-10: tool results, tool descriptions, skill content, and memory re-enter the context|Because content from tools and skills enters the context, instructions hidden in it could steer the agent, causing actions the employee did not intend|AI 600-1 Information security. Theme: indirect prompt injection|A new path for untrusted text into the model|
|R-08 (Phase 2)|Zone 7: the MCP tool server and any skills extend what the agent can do|Because the tool server and skills are extra code and configuration, an over-permissioned or tampered one could enable actions beyond ticketing, causing unauthorized changes in enterprise systems|AI 600-1 Value chain and component integration. Theme: supply chain and excessive agency|New third-party and internal components with their own privileges|
|R-09 (Phase 2)|Identity: the agent acts on behalf of an employee|Because the agent may act under broader rights than the requester holds, it could perform an action the employee is not allowed to do, causing a privilege breach (confused deputy)|AI 600-1 Information security, Human-AI configuration. Theme: identity and privilege|Authority is delegated, and the weakest link sets the effective rights|

### Walkthrough: how R-01 was derived

1. **Find the boundary and the asset.** TB-03 is where retrieval reads from the data zone. The asset is policy content, some of which is restricted.
2. **State the cause.** The vector database holds copies of content, but the permissions live in SharePoint. If retrieval does not check the employee's entitlements, the permission model is lost at that boundary.
3. **Write the full statement.** Because retrieval may not apply the requesting employee's permissions, the assistant could return restricted policy content, causing a confidentiality breach.
4. **Check and score.** AI 600-1 lists Data privacy and Information security, which confirms the risk. Likelihood is 4 because mapping entitlements into a search index is a common failure. Impact is 5 because restricted content could include confidential or regulated material. Inherent score is 4 x 5 = 20, which is Critical.

### Quality checks

* Does every risk trace to a boundary or component in your architecture?
* Does each statement name a cause, an event, an asset, and an impact?
* Does each risk have one owner who can act on it?
* Is each risk labeled with its phase?
* Can you name a control and a test for each risk?
* Did you check the AI 600-1 list for anything you missed?

### Common mistakes

* **Starting from a catalog.** The register ends up generic and misses your integrations.
* **Writing vague risks.** "Misuse of AI" has no cause, asset, or control. Rewrite it as a statement.
* **Mixing causes.** One row for "data leakage and prompt injection" cannot be owned or tested. Split it.
* **Scoring without a basis.** Write down why you chose each likelihood and impact so that a reviewer can challenge it.
* **Treating the register as finished.** It must change when the architecture changes.

### How the register grows

The baseline register is R-01 to R-05. When the agent and MCP tool server are added (Section 1.6), you run the same method on the Phase 2 architecture and add R-06 to R-09. Module 04 looks at the same system through the OWASP lists and suggests further candidates, which extend the register to R-14. IDs are not reused or renumbered: a retired risk keeps its ID and is marked closed.

### Try it

Open the Attack surface sheet in the Module 02 architecture workbook. Pick three rows that are not covered by R-01 to R-09. For each, find the boundary or component, write a risk statement using the template, check it against AI 600-1, and name an owner. Then score it with the method in Section 4.2.

### Register template

|ID|Risk statement|Category|Phase|Source|Inherent L|Inherent I|Inherent score|Controls and evidence|Residual rating|Owner|Treatment|
|-|-|-|-|-|-:|-:|-:|-|-|-|-|
|R-01|RAG retrieves documents beyond employee authorization|Security/privacy|Baseline|TB-03; AI 600-1 Data privacy|4|5|20 (Critical)|ACL enforcement at retrieval, negative tests, audit logging|High|Data owner|Mitigate|
|R-02|Model produces incorrect policy guidance|Reliability/operational|Baseline|TB-05, TB-06; AI 600-1 Confabulation|4|4|16 (High)|Grounding, citations, evaluation, human verification|High|Business owner|Mitigate|
|R-03|Prompt injection influences model behavior|Security|Baseline|TB-01, TB-03; AI 600-1 Information security|4|4|16 (High)|Input and retrieval controls, instruction separation, testing|High|AI system owner|Mitigate|
|R-04|Sensitive prompts are retained by the provider beyond policy|Privacy/third-party|Baseline|TB-04, Zone 4; AI 600-1 Data privacy|3|5|15 (High)|Contract review, retention settings, data minimization|High until verified|Privacy and vendor owner|Mitigate|
|R-05|Provider changes model behavior without adequate notice|Third-party/reliability|Baseline|Zone 4; AI 600-1 Value chain|3|4|12 (High)|Contractual notice, version controls where available, regression tests|Moderate|Vendor owner|Mitigate|
|R-06|Agent creates unauthorized or duplicate tickets|Security/operational|Phase 2|TB-08, TB-09; AI 600-1 Human-AI configuration|3|4|12 (High)|Tool allowlist, schema validation, scoped identity, approval|Moderate|Operations owner|Mitigate|
|R-07|Instructions hidden in tool results, skill content, or memory steer the agent|Security|Phase 2|TB-10; AI 600-1 Information security|4|4|16 (High)|Tool output treated as untrusted, instruction and data separation, policy check outside the model|Moderate|AI system owner|Mitigate|
|R-08|The MCP tool server or a skill is over-permissioned, tampered with, or compromised|Security/supply chain|Phase 2|Zone 7, TB-08; AI 600-1 Value chain|3|5|15 (High)|Least-privilege tool identity, per-tool scopes, server and skill vetting, version pinning, audit logs|Moderate|Integration owner|Mitigate|
|R-09|Confused deputy: the agent acts with broader rights than the requesting employee|Security/identity|Phase 2|TB-08, TB-09; AI 600-1 Information security|3|5|15 (High)|Propagate user context, authorize at the tool, approval for designated actions, deny by default|Moderate|Identity and access owner|Mitigate|

The scores and residual ratings are illustrative. R-04 stays High until contract and retention evidence exists. Your organization defines its own scales, thresholds, and appetite.

## 4.4 Metrics and evidence

Metrics should connect to risks and decisions.

Define metric owners, thresholds, frequency, and escalation. A metric without a decision or response path is weak governance evidence.

|Risk/control objective|Example measure|Evidence source|
|-|-|-|
|Prevent unauthorized retrieval|Unauthorized retrieval test pass rate; confirmed access violations|Test harness, application logs|
|Reduce unsupported answers|Grounded-answer rate; citation correctness; critical factual error rate|Evaluation dataset, reviewer results|
|Prevent unsafe tool execution|Blocked unauthorized tool calls; policy violations; approval bypass attempts|Agent/tool logs|
|Protect sensitive data|Sensitive-data detection rate; confirmed disclosure events|DLP, gateway, provider configuration|
|Maintain human oversight|Percentage of designated actions requiring and receiving approval|Workflow audit|
|Control provider changes|Time from provider change notification to completed impact review|Vendor/change records|
|Maintain operational readiness|Mean time to detect, contain, and recover from AI incidents|SIEM/SOAR, incident records|

## 4.5 MEASURE categories and subcategories (AI RMF 1.0)

MEASURE has four categories and 22 subcategories. MEASURE 2 is the largest, with 13 subcategories. MEASURE 2.5 to 2.11 line up with the trustworthiness characteristics, while 2.12 covers environmental impact and 2.13 evaluates the measurement approach itself. The table paraphrases each outcome; use NIST AI 100-1, Table 3 for the authoritative wording. For suggested actions and documentation questions, see the Playbook's Measure page (https://airc.nist.gov/airmf-resources/playbook/measure/).

**Reading the extra columns.** *Link to Modules 01-02* points to the earlier artifact that produces the evidence (M01 = Module 01; M02 L2.5 = Module 02, Lesson 2.5; zone and boundary numbers use the six-zone model). *If agent and MCP are added* shows how the outcome changes when the agent and MCP tool server described in Section 1.6 are introduced.

|Subcategory|Outcome (paraphrased)|Case-study application|Link to Modules 01-02|If agent and MCP are added|
|-|-|-|-|-|
|**MEASURE 1 — Appropriate methods and metrics are identified and applied**|||||
|MEASURE 1.1|Methods and metrics are selected for the risks mapped earlier, starting with the most significant. Risks or characteristics that cannot be measured are documented.|Metrics table (Section 4.4); record what is not measured and why.|M02 L2.7 attack-surface findings.|Add metrics: blocked unauthorized tool calls, approval-bypass attempts.|
|MEASURE 1.2|The appropriateness of metrics and the effectiveness of existing controls are assessed and updated regularly, including error reports and impacts on affected communities.|Periodic control-effectiveness review.|—|Check whether existing metrics cover action risks.|
|MEASURE 1.3|Internal experts who were not front-line developers, or independent assessors, join regular assessments. Domain experts, users, and affected communities are consulted as needed.|Independent testing for Tier 1 and Tier 2 systems.|—|Independent testing of tool permissions and injection through tool results.|
|**MEASURE 2 — The AI system is evaluated for trustworthy characteristics**|||||
|MEASURE 2.1|Test sets, metrics, and details of the tools used in evaluation are documented.|Evaluation dataset and test harness records.|—|Test sets include tool-call scenarios and adversarial tool output.|
|MEASURE 2.2|Evaluations involving human subjects meet applicable requirements and represent the relevant population.|Reviewer studies and user acceptance testing.|—|Test approval prompts so approvers can judge the action in front of them.|
|MEASURE 2.3|Performance or assurance criteria are measured under conditions similar to deployment, and the measures are documented.|Grounded-answer rate and citation correctness.|—|Success criteria for correct tool choice and ticket content.|
|MEASURE 2.4|System functionality and behavior are monitored in production.|Retrieval, tool, and gateway telemetry.|M02 TB-07 telemetry to the monitoring zone.|Monitor tool calls, arguments, and results in production.|
|MEASURE 2.5|The system is demonstrated to be valid and reliable, and limits on generalizing beyond development conditions are documented.|Accuracy of policy answers; documented limitations.|—|Reliability of multi-step behavior, not only single answers.|
|MEASURE 2.6|Safety risks are evaluated regularly, residual negative risk stays within tolerance, and the system fails safely, especially beyond its knowledge limits.|Safe behavior when no policy is found: decline, do not guess.|—|Safe failure: stop and ask a human when unsure or on tool error.|
|MEASURE 2.7|Security and resilience are evaluated and documented.|Prompt-injection, authorization-bypass, and tool-misuse testing.|M02 TB-03 and TB-04 boundary testing.|Add tests on TB-08 to TB-10: tool authorization, indirect prompt injection, confused deputy.|
|MEASURE 2.8|Risks tied to transparency and accountability are examined and documented.|Source attribution and traceability of answers.|—|Traceable record of which prompt, tool call, and identity caused each action.|
|MEASURE 2.9|The model is explained, validated, and documented, and outputs are interpreted in context.|Model documentation and evaluation results.|—|Explain why the agent chose a tool and its arguments.|
|MEASURE 2.10|Privacy risk is examined and documented.|Sensitive-data leakage tests; provider retention review.|M02 TB-04 egress.|Tool arguments and results can carry personal data into tickets and logs.|
|MEASURE 2.11|Fairness and bias are evaluated and the results documented.|Relevant where content or decisions affect employees or customers.|—|Fairness checks if tickets affect how employees or customers are treated.|
|MEASURE 2.12|Environmental impact and sustainability of model training and management are assessed and documented.|Provider disclosures where available.|—|Multi-step loops increase model calls and compute use.|
|MEASURE 2.13|The effectiveness of the evaluation metrics and processes themselves is evaluated and documented.|Check that tests would actually catch known failure modes.|—|Check that tests catch tool-misuse failure modes.|
|**MEASURE 3 — Mechanisms for tracking identified AI risks over time are in place**|||||
|MEASURE 3.1|Approaches, personnel, and documentation regularly identify and track existing, unanticipated, and emergent risks, based on intended and actual performance in deployment.|Monitoring and drift detection after go-live.|—|Track emergent behavior such as repeated or looping tool calls.|
|MEASURE 3.2|Risk tracking approaches are considered where risks are hard to assess with current techniques or metrics do not yet exist.|Qualitative tracking for emerging agent and tool-use risks.|—|Qualitative tracking for novel agent and tool risks.|
|MEASURE 3.3|Feedback processes let end users and affected communities report problems and appeal outcomes, and feed into evaluation metrics.|User feedback and challenge route for incorrect answers.|—|Add a route to report wrong tickets and to reverse agent actions.|
|**MEASURE 4 — Feedback about the efficacy of measurement is gathered and assessed**|||||
|MEASURE 4.1|Measurement approaches are tied to the deployment context and informed by domain experts and end users, and are documented.|Test scenarios reflect real employee questions.|—|Test with real ticket workflows and the people who run them.|
|MEASURE 4.2|Trustworthiness results in deployment contexts across the lifecycle are informed by domain experts and AI actors to confirm consistent performance, and are documented.|Pilot review with business and risk reviewers.|—|Pilot review with operations and ticketing owners.|
|MEASURE 4.3|Measurable performance improvements or declines, based on consultations and field data, are identified and documented.|Trend reporting to the AI governance committee.|—|Trend of blocked, approved, and reversed actions.|

---

# Part 5 — MANAGE: Treat, Approve, and Monitor

## 5.1 Risk Treatment options

* **Mitigate:** Implement controls to reduce likelihood and/or impact.
* **Avoid:** Do not proceed with the use case or remove the risky capability.
* **Transfer/share:** Allocate some financial or contractual consequences to another party. Accountability for the organization's use does not disappear.
* **Accept:** Retain residual risk through an authorized, documented decision.

Risk acceptance should record the risk, evidence, rationale, owner, approving authority, conditions, expiry/review date, and triggers for reassessment.

## 5.2 Approval Gates across the AI lifecycle

Approval Gates across the AI lifecycle are important because an AI system should not automatically progress from one stage of development to another simply because the technical work has been completed. Each major stage should have defined conditions that must be satisfied before the organization allows the system to proceed.

Within the NIST AI RMF MANAGE function, approval gates provide a structured way to make risk-informed decisions about whether to develop, procure, test, pilot, deploy, continue operating, modify or retire an AI system.

```mermaid
flowchart TD
    A["1. Idea / intake"] --> B["2. Initial screening<br/>Purpose • owner • prohibited use"]
    B --> C["3. MAP assessment<br/>Inventory • data • impact • tier"]
    C --> D["4. Design and procurement review<br/>Architecture • vendor • privacy • security"]
    D --> E["5. MEASURE<br/>Testing • evaluation • evidence"]
    E --> F{"Risk within approved<br/>tolerance and gates met?"}
    F -- "No" --> G["Remediate, restrict, redesign,<br/>or reject"]
    G --> E
    F -- "Yes" --> H["6. Authorized approval"]
    H --> I["7. Pilot / controlled release"]
    I --> J["8. Production operation<br/>Monitor • log • review"]
    J --> K{"Material change,<br/>incident, or threshold breach?"}
    K -- "Yes" --> L["Reassess impact, controls,<br/>risk tier and approval"]
    L --> E
    K -- "No" --> J
    J --> M["9. Retirement<br/>Revoke access • retain evidence • delete data"]
```

## 5.3 What constitutes a material change?

Reassessment should be triggered when a change could alter intended purpose, exposure, performance, data use, autonomy, or risk.

Examples:

* New model or major model version
* New provider, region, subprocessor, or retention practice
* New data source or change in data classification
* New agent, tool, MCP server, skill, or permission scope
* Change in agent identity or delegation pattern
* New context source, or change in memory retention
* Change from read-only to write-capable behavior
* Increased user population or business criticality
* Material prompt, retrieval, or orchestration change
* Significant drift, new failure mode, incident, or evaluation regression
* Change in applicable law, regulation, contract, or enterprise risk appetite

Let's use the RAG assistant and its planned agent capabilities.

Consider our financial-services organization's AI assistant.

Initially, the system is designed to retrieve internal policies and answer employee questions using RAG. Later, the organization wants to introduce an AI agent that can create service tickets through an MCP-connected tool.

These two capabilities have different risk profiles.

- A read-only assistant retrieves and presents information.

- An agent that creates tickets can initiate actions in enterprise systems.

- An agent with privileged permissions could potentially make changes with operational or business consequences.

If the organization approves the initial read-only design and allows the system to evolve into an action-capable agent without another risk review, it could introduce significant risks that were never assessed or approved.

Approval gates ensure that changes in capability, autonomy, data access and business impact trigger the appropriate assessment and authorization before proceeding.

```mermaid
flowchart TD
   A["1. AI Idea / Intake"]
   B["2. Initial Screening<br/>Purpose, owner, prohibited uses"]
   C["3. MAP Assessment<br/>Inventory, data, impact, risk tier"]
   D["4. Design and Procurement Review<br/>Architecture, provider, privacy, security"]
   E["5. MEASURE<br/>Testing, evaluation, evidence"]
   F{"Gate: Requirements<br/>and risk criteria met?"}
   G["Remediate, restrict,<br/>redesign or reject"]
   H["6. Authorized Approval"]
   I["7. Pilot / Controlled Release"]
   J["8. Production Operation<br/>Monitor, log and review"]
   K{"Material change,<br/>incident or threshold breach?"}
   L["Reassess impact,<br/>controls and risk tier"]
   M["9. Retirement<br/>Revoke access, preserve evidence,<br/>delete data appropriately"]
   A --> B --> C --> D --> E --> F
   F -- No --> G --> E
   F -- Yes --> H --> I --> J
   J --> K
   K -- Yes --> L --> E
   K -- No --> J
   J --> M
```

## 5.4 Monitoring and incident response

An AI system needs an operating model after deployment. Monitoring should include system health, model behavior, data and retrieval behavior, tool execution, security events, user feedback, and control effectiveness.

An AI incident playbook should address:

1. Detection and reporting
2. Initial triage and severity determination
3. Containment: disable a tool, revoke credentials, restrict retrieval, block a model endpoint, or suspend the use case
4. Evidence preservation: prompts, responses, retrieval references, tool calls, model/version metadata, identity, timestamps, and relevant configuration
5. Impact analysis: affected users, data, decisions, transactions, and third parties
6. Notification and escalation
7. Recovery and validation
8. Root-cause analysis and corrective action
9. Governance reassessment and lessons learned

Preserve only telemetry needed for legitimate security, operational, legal, and audit purposes. Apply data minimization, access control, retention, and privacy safeguards to AI logs.

## 5.5 MANAGE categories and subcategories (AI RMF 1.0)

MANAGE has four categories and 13 subcategories. It uses the output of MAP and MEASURE to allocate resources to risks and to plan response, recovery, and communication. MANAGE 1.1 is the go or no-go determination that connects this function to the approval gates in Section 5.2. The table paraphrases each outcome; use NIST AI 100-1, Table 4 for the authoritative wording. For suggested actions and documentation questions, see the Playbook's Manage page (https://airc.nist.gov/airmf-resources/playbook/manage/).

**Reading the extra columns.** *Link to Modules 01-02* points to the earlier artifact that produces the evidence (M01 = Module 01; M02 L2.5 = Module 02, Lesson 2.5; zone and boundary numbers use the six-zone model). *If agent and MCP are added* shows how the outcome changes when the agent and MCP tool server described in Section 1.6 are introduced.

|Subcategory|Outcome (paraphrased)|Case-study application|Link to Modules 01-02|If agent and MCP are added|
|-|-|-|-|-|
|**MANAGE 1 — Risks from MAP and MEASURE are prioritized, responded to, and managed**|||||
|MANAGE 1.1|A determination is made on whether the system achieves its intended purposes and objectives and whether development or deployment should proceed.|Approval recommendation (Task G) and gates (Section 5.2).|M02 trust boundaries inform go or no-go.|Separate go or no-go for the agent extension (Section 5.3).|
|MANAGE 1.2|Treatment of documented risks is prioritized by impact, likelihood, and available resources or methods.|Ranking in the risk register (Section 4.3).|—|Rank action risks alongside answer risks.|
|MANAGE 1.3|Responses to high-priority risks are developed, planned, and documented. Options include mitigating, transferring, avoiding, or accepting.|Treatment options (Section 5.1).|—|Options: drafting only, add approval, narrow scopes, or avoid the capability.|
|MANAGE 1.4|Negative residual risks to downstream acquirers and end users are documented.|Residual-risk entry and acceptance record.|—|Record and formally accept residual risk of unreviewed actions.|
|**MANAGE 2 — Strategies to maximize benefits and minimize negative impacts are planned, implemented, and documented**|||||
|MANAGE 2.1|Resources needed to manage AI risk are considered, along with viable non-AI alternatives that could reduce impact magnitude or likelihood.|Compare with conventional policy search or a read-only workflow.|—|Compare with a plain form or workflow button for ticket creation.|
|MANAGE 2.2|Mechanisms are in place to sustain the value of deployed AI systems.|Refresh of retrieval content, prompts, and evaluation sets.|—|Maintain tool definitions, permissions, and tests as systems change.|
|MANAGE 2.3|Procedures exist to respond to and recover from a previously unknown risk when it is identified.|Incident playbook (Section 5.4).|—|Response if the agent loops or creates unauthorized tickets.|
|MANAGE 2.4|Mechanisms and responsibilities exist to supersede, disengage, or deactivate systems whose performance or outcomes are inconsistent with intended use.|Kill switch and suspension criteria (Reflection question 5).|—|Kill switch: disable tools, revoke tool credentials, suspend the agent (Section 5.4).|
|**MANAGE 3 — AI risks and benefits from third-party entities are managed**|||||
|MANAGE 3.1|Risks and benefits from third-party resources are monitored regularly, and risk controls are applied and documented.|Provider change notification and impact review (Section 4.4).|M02 Zone 4 and external dependencies.|Monitor the tool server and ticketing API like any other third party.|
|MANAGE 3.2|Pre-trained models used in development are monitored as part of regular system monitoring and maintenance.|Model and version tracking for the hosted LLM and embedding model.|—|Track versions of models, tool libraries, and skills the agent uses.|
|**MANAGE 4 — Risk treatments, response and recovery, and communication plans are documented and monitored**|||||
|MANAGE 4.1|Post-deployment monitoring plans are implemented, covering user input, appeal and override, decommissioning, incident response, recovery, and change management.|Monitoring and incident model (Section 5.4).|M02 TB-07 telemetry.|Monitoring covers tool calls, approvals, overrides, and rollbacks.|
|MANAGE 4.2|Measurable continual-improvement activities are built into system updates, with regular engagement of interested parties.|Post-incident corrective actions and release reviews.|—|Feed incident findings into tool permission and prompt updates.|
|MANAGE 4.3|Incidents and errors are communicated to relevant AI actors, including affected communities, with tracking, response, and recovery processes followed and documented.|Notification and escalation steps in the playbook (Section 5.4).|—|Notify ticketing owners and affected employees when erroneous actions occur.|

---

# Part 6 — Integrated case study and learner deliverables

## Scenario

A fictional financial-services organization is piloting an Enterprise Autonomous AI Platform. Employees can ask questions about internal operating procedures. The platform uses enterprise identity, SharePoint policy documents, a vector database, an embedding service, a hosted LLM, an AI gateway, and an agent that can create service tickets through an MCP-connected tool. Events are forwarded to the enterprise SIEM and observability platform.

The initial release is intended to be read-only for policy assistance. A later release may create service tickets. The business sponsor wants rapid deployment. Security is concerned about document-level authorization, prompt injection, provider data retention, agent permissions, and auditability. Privacy and Legal want to understand what data leaves the enterprise boundary. Operations wants clear service ownership and incident procedures.

## Team exercise: build the governance package

Work in teams. Assume you are the AI Governance Working Group advising the executive sponsor.

### Task A — Inventory and context

Complete an inventory record. Include system ID, intended purpose, users, affected stakeholders, components, data, provider dependencies, skills and extensions, agent identities and delegation, context sources, owner, lifecycle state, and known limitations.

### Task B — Classify the use case

Select a provisional risk tier using the illustrative tiering method. Explain:

* Why the selected tier is proportionate.
* What assumptions drive the tier.
* What changes could increase or decrease it.
* Which approvals are required before pilot and production.

### Task C — Impact assessment

Identify at least five potential benefits and five potential harms. Include employees, customers, the organization, and third parties where relevant. Identify who may be affected and what human oversight is required.

### Task D — Risk register

Build the register with the method in Section 4.3. Document at least six risks: five for the baseline and the agent risk for Phase 2. At minimum, include:

* Unauthorized retrieval
* Incorrect or misleading output
* Prompt injection
* Sensitive data disclosure to the hosted provider
* Provider/model change or service disruption
* Unauthorized agent/tool action (Phase 2)

Write each as a statement with a cause, an event, an asset, and an impact, and record its phase. For each risk, record inherent likelihood and impact, existing or proposed controls, evidence required, residual rating, owner, treatment, and approval status.

### Task E — Governance and decision rights

Define who is accountable for intended purpose, data authorization, model/provider approval, security architecture, privacy review, production release, residual-risk acceptance, ongoing monitoring, and incident response.

### Task F — Select Playbook actions as control evidence

Choose three subcategories that matter most for your risk register, for example GOVERN 1.6, MAP 1.1, MEASURE 2.7, MANAGE 2.4, or MANAGE 3.1. For each:

1. Read the outcome and the About text in the Playbook.
2. Select the suggested actions that fit your risk tier. Mark each as adopted, adapted, or not applicable, with a reason.
3. Turn the documentation questions into evidence you will keep, such as the inventory record or the incident playbook.
4. Record the actions as controls in the risk register, and name an owner.
5. Note one gap that the Playbook does not cover for the agent extension, and where you would find guidance (for example OWASP, in Module 04).

**Deliverable:** a table with the columns Subcategory, Playbook action, Decision (adopted, adapted, or not applicable), Reason, Evidence, and Owner.

### Task G — Approval recommendation

Write a one-page recommendation to the executive sponsor. Choose one:

* Approve the read-only pilot with conditions.
* Defer pending remediation.
* Reject the proposed use case.

State the conditions, evidence, owners, review date, and triggers that would require reassessment.

## Learner submission checklist

* \[ ] AI inventory record
* \[ ] Intended-purpose and prohibited-use statement
* \[ ] Provisional risk tier and rationale
* \[ ] AI impact assessment
* \[ ] Risk register with at least six risks, each written as a cause-and-effect statement and labeled with its phase
* \[ ] Governance/RACI and approval authority
* \[ ] Required evidence and metrics
* \[ ] Playbook action selections for three subcategories
* \[ ] Pilot/production approval recommendation
* \[ ] Material-change and incident triggers

---

# Knowledge check

**1. Which NIST AI RMF function establishes organizational policies, roles, accountability, and risk culture?**  
A. Map  
B. Govern  
C. Measure  
D. Manage

**2. Which statement best describes the relationship between the four AI RMF functions?**  
A. They are strictly sequential phases performed once.  
B. Govern is only used after deployment.  
C. They are iterative functions, with Govern cross-cutting the others.  
D. Measure replaces the need for Manage.

**3. What is the main purpose of an AI system inventory?**  
A. To list only model names and versions.  
B. To identify systems, purpose, ownership, data, dependencies, lifecycle status, and risk.  
C. To replace security assessments.  
D. To document only systems developed internally.

**4. Does NIST AI RMF prescribe a universal four-tier risk classification?**  
A. Yes  
B. No

**5. Which is the strongest example of evidence that retrieval authorization works?**  
A. A policy document stating that access is restricted.  
B. A screenshot of the application home page.  
C. Successful negative tests showing users cannot retrieve documents outside their permissions, supported by logs.  
D. A statement from the model provider.

**6. Who should accept residual risk?**  
A. Any developer who implements the control.  
B. The model itself.  
C. The person or body with formally delegated risk acceptance authority.  
D. The vendor by default.

**7. Which event should trigger reassessment?**  
A. A new tool is added with write permissions.  
B. The interface logo changes.  
C. A scheduled team meeting occurs.  
D. A user changes their browser theme.

**8. Why is a hosted LLM provider not the sole owner of AI risk?**  
A. The provider owns the business purpose.  
B. The deploying organization remains accountable for its system, decisions, data, and use of the service.  
C. The provider controls all employee identities.  
D. The provider automatically accepts all residual risk.

**9. What is the difference between inherent and residual risk?**  
A. Inherent risk is after controls; residual risk is before controls.  
B. They mean the same thing.  
C. Inherent risk is assessed before considering controls; residual risk remains after controls.  
D. Residual risk is always zero after testing.

**10. What should happen if an agent changes from read-only access to the ability to create or modify records?**  
A. No action if the model is unchanged.  
B. Reassess purpose, authority, impact, controls, risk tier, and approvals.  
C. Ask the model whether the change is safe.  
D. Update the user guide only.

**11. Which statement best describes an AI RMF subcategory?**  
A. A mandatory technical control.  
B. A specific outcome that organizations select and tailor, without prescribing how to achieve it.  
C. A regulatory requirement with penalties.  
D. A scoring method for risk tiers.

**12. How does NIST AI 600-1 relate to the AI RMF?**  
A. It replaces the Core with generative-AI-specific functions.  
B. It is a profile that applies the Core to generative AI, with 12 risks and suggested actions organized by subcategory.  
C. It is a certification scheme for model providers.  
D. It applies only to image-generation systems.

**13. A team finds no AI 600-1 suggested action for a subcategory it is working on. What should it do?**  
A. Skip the subcategory.  
B. Use the Core outcome and the Playbook, because AI 600-1 lists actions for only some subcategories.  
C. Treat the related risk as zero.  
D. Wait for NIST to publish an action.

**14. An assistant gives a confident but incorrect policy answer, and an employee acts on it without checking. Which pair of AI 600-1 risks is most directly involved?**  
A. Environmental impacts and Intellectual property.  
B. Confabulation and Human-AI configuration.  
C. CBRN information and Obscene content.  
D. Value chain integration and Environmental impacts.

**15. Which governance step best addresses the risk of unreviewed skills, tools, or MCP servers being added to an agent?**  
A. Rely on the model provider's safety training.  
B. Allow any skill that is popular on a public marketplace.  
C. Treat skills as documentation with no risk.  
D. Require registration, review, a named owner, and change control for skills, tools, and MCP servers.

**16. Which inventory fields help govern an agent's authority?**  
A. Agent identities, the delegation pattern, and who owns the credentials.  
B. Only the model name.  
C. Only the business owner.  
D. Only the data classification.

**17. What does the NIST AI RMF Playbook provide?**  
A. Mandatory controls that replace the Core subcategories.  
B. Requirements that apply to every organization that adopts the AI RMF.  
C. Voluntary suggested actions, documentation questions, and references for achieving the Core outcomes.  
D. Guidance that applies only to generative AI.

**18. A team wants to use the Playbook for the agent and MCP extension. What is the most important caution?**  
A. The Playbook must be completed in full before any approval.  
B. It was written for AI RMF 1.0 and predates agents, MCP, and skills, so it must be supplemented with agent-specific guidance.  
C. It contains no suggested actions.  
D. It can be used only once a year.

## Answer key

1. B — Govern establishes organizational direction, policy, accountability, and risk culture.
2. C — The functions are iterative; Govern is cross-cutting.
3. B — An inventory supports visibility, ownership, risk assessment, and lifecycle control.
4. B — The organization defines a proportionate tiering method; the four-tier model here is illustrative.
5. C — Negative tests and operational evidence demonstrate control effectiveness.
6. C — Risk acceptance must follow delegated authority and documented governance.
7. A — A write-capable tool changes the system's authority and potential impact.
8. B — Outsourcing model hosting does not outsource the organization's accountability for its use.
9. C — Inherent risk is before controls; residual risk is what remains after controls.
10. B — Increased autonomy and action authority require reassessment and potentially new approvals.
11. B — Subcategories are outcomes to select and tailor, not controls or legal requirements.
12. B — AI 600-1 is a profile that supplements the Core for generative AI; it does not replace it.
13. B — AI 600-1 lists suggested actions for only some subcategories, so the Core and Playbook still apply.
14. B — Confabulation produces the wrong answer, and Human-AI configuration covers over-reliance on it.
15. D — Extensions are third-party or internal artifacts that need an owner, review, and change control.
16. A — Recording identities, delegation, and credential ownership makes agent authority visible and governable.
17. C — The Playbook is voluntary and suggests actions, documentation questions, and references for the Core outcomes.
18. B — Many ideas carry over, but agent-specific risks need resources such as Module 04 and the OWASP guidance.

## Reflection

1. Which AI risks in the case study cannot be resolved through model testing alone?
2. What evidence would convince you that the organization is ready to move from pilot to production?
3. Which decisions belong to the business owner, and which require independent risk, security, privacy, or legal challenge?
4. How would you keep the inventory and risk assessment current as models, prompts, data, and tools change?
5. What would cause you to suspend the platform immediately?

## Key terms

* **Delegated authority:** Permission that a person or system gives an agent to act for them, limited by task, scope, and time.
* **Skill:** A packaged set of instructions, and optionally scripts and resources, that an agent loads on demand. Governed as an extension.
* **Context source:** Any origin of content that enters a model's context, such as instructions, retrieved documents, memory, tool results, or skills.
* **AI actor:** An individual or organization involved in any stage of the AI system lifecycle.
* **AI system inventory:** A governed record of AI systems and their essential attributes.
* **Impact assessment:** A structured evaluation of potential benefits, harms, and affected stakeholders.
* **Inherent risk:** Risk before considering controls.
* **Residual risk:** Risk remaining after controls.
* **Risk appetite:** Broad amount and type of risk an organization is willing to pursue or retain.
* **Risk tolerance:** Acceptable variation or threshold for a particular risk or objective.
* **Trustworthiness:** Characteristics such as validity, reliability, safety, security, accountability, transparency, explainability, privacy, and fairness.
* **Material change:** A change that may alter purpose, exposure, data, autonomy, performance, or risk.
* **Risk acceptance:** A documented decision by an authorized person or body to retain residual risk.
* **Category:** A group of related outcomes within an AI RMF function.
* **Subcategory:** A specific outcome within an AI RMF category, identified by an ID such as MEASURE 2.7.
* **Profile:** An implementation of the AI RMF functions, categories, and subcategories for a specific setting, application, or technology.
* **Suggested action:** A voluntary action in the NIST AI RMF Playbook or in NIST AI 600-1, tied to an AI RMF subcategory. AI 600-1 actions are also tagged with the generative AI risks they address.
* **Playbook:** NIST's voluntary companion to AI RMF 1.0, giving suggested actions, documentation questions, and references for each subcategory.
* **Generative AI (GAI):** In AI 600-1, generally refers to generative foundation models that produce synthetic content.

## Further reading and authoritative resources

1. NIST AI Risk Management Framework: https://www.nist.gov/itl/ai-risk-management-framework
2. NIST AI RMF 1.0: https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
3. NIST AI 600-1, Generative AI Profile: https://doi.org/10.6028/NIST.AI.600-1
4. NIST AI RMF Playbook: https://airc.nist.gov/airmf-resources/playbook/ (function pages: govern, map, measure, manage). Based on AI RMF 1.0 and to be updated after the framework revision.
5. NIST AI RMF development and revision status: https://www.nist.gov/itl/si-risk-management-framework/si-ai-rmf-development
6. NIST AI 600-1 (PDF): https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf
7. SI RMF 2.0 initial public draft, NIST SP 2400-101 ipd: https://doi.org/10.6028/NIST.SP.2400-101.ipd

**Framework currency:** Review the NIST pages before each course delivery. As of 12 December 2026, the published AI RMF 1.0 remains the baseline used in this workbook, while the successor SI RMF 2.0 is at initial public-draft stage. The Playbook is based on AI RMF 1.0, and NIST says it will be updated after the framework is revised.
