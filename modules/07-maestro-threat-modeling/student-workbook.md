# Module 07: MAESTRO and Advanced AI Threat Modeling

## Student Workbook and Practical Exercises

**Program:** AI Security Architecture, Threat Modeling and Enterprise Risk Management  
**Audience:** Security architects, cybersecurity professionals, detection engineers, AI/ML practitioners, risk and compliance professionals, technology leaders, and executives.

## Module purpose

Module 02 drew the architecture and its trust boundaries. Module 03 turned risk into a register. Module 04 gave engineering controls. Module 05 showed how adversaries act, using MITRE ATLAS. Module 06 taught the earlier threat modeling methods. Module 07 brings these together in one method: **how do you build a threat model for an AI system, especially one with agents, tools, and skills, so that the threats, the controls, and the tests all line up?**

The method is **MAESTRO** (Multi-Agent Environment, Security, Threat, Risk, and Outcome), a threat modeling framework for agentic AI published by the Cloud Security Alliance (CSA) in February 2025. MAESTRO splits an AI system into **seven layers**, lists the threats that belong to each layer, and then asks the question that most threat models miss: **how does a threat in one layer travel into another?**

You will apply it to the same case study you have used since Module 01: an enterprise assistant that answers employee questions about operating procedures. Phase 1 is the read-only RAG assistant. Phase 2 adds an agent that creates tickets through an MCP tool server, with optional skills and human approval. By the end you will have a layered threat model with 25 threats, four cross-layer attack chains, a prioritized mitigation plan, and a monitoring and re-modeling plan.

**Framework currency (23 December 2026):** MAESTRO was introduced in a CSA article dated 6 February 2025 and has been applied in many later CSA and vendor articles through 2026. The original article gives no version number and describes itself as a proposal. This module uses the seven-layer structure, the layer-by-layer threat lists, the cross-layer threats, and the six-step method from that article, and the twelve test categories that CSA reports from the CSA and OWASP Agentic AI Red Teaming Guide. Layer names vary slightly between sources, for example "Deployment and Infrastructure" and "Deployment & Infrastructure", and one later article calls Layer 7 "Ecosystem Integration". This module follows the names in the original article. Check the CSA site for updates before each delivery.

**Lab note:** All labs are paper-based. No agent, model, or attack tooling is needed. The threats are described at the level needed for design and review.

## Learning outcomes

By the end of this module, you should be able to:

1. Explain why general threat modeling methods need extending for agentic AI, and what MAESTRO adds.
2. Name the seven MAESTRO layers and describe what belongs in each.
3. Decompose the case study into the seven layers, recording component, zone, layer, and phase.
4. Identify layer-specific threats using the MAESTRO threat lists, and say when a real threat has no close match.
5. Recognize the common seams between layers and explain why most serious attacks cross them.
6. Build a cross-layer attack chain and find the earliest, cheapest point to break it.
7. Score threats with likelihood and impact, consistent with the Module 03 risk register.
8. Link each threat to register entries, ATLAS techniques, Module 04 controls, and tests.
9. Use the twelve agentic red teaming categories to check test coverage and spot gaps.
10. Choose among agent architecture patterns and say which apply to the case study.
11. Plan monitoring and re-modeling so the threat model stays current.
12. Produce a threat model document that Module 09 can use as the basis for testing.

## Module map

|**Part**|**Title**|**Suggested time**|**Focus**|
|-|-|-|-|
|Part 1|Threat modeling for agentic AI|40 min|Why general methods fall short, a recap of Module 06, what MAESTRO is, how it fits with ATLAS, OWASP, and NIST|
|Part 2|The seven layers|60 min|What each layer holds, its threat categories, and how to place components|
|Part 3|Decomposing the case study|65 min|The six-step method, component-to-layer map for Phase 1 and Phase 2, agent patterns|
|Part 4|Layer threats and cross-layer chains|75 min|25 threats, the seams between layers, four attack chains|
|Part 5|Risk, mitigation, and monitoring|60 min|Scoring, prioritizing, controls, test coverage, keeping the model current|
|Part 6|Labs and learner deliverables|85 min|Four paper-based labs that produce a threat model|
||Breaks|35 min||
||**Total**|**7 hours**||

---

# Part 1: Threat modeling for agentic AI

## 1.1 What a threat model is for

A threat model answers four plain questions: **What are we building? What can go wrong? What will we do about it? Did we do a good job?** The answers are only useful if they change something: a design, a control, a test, or a decision to accept a risk.

For ordinary software you can answer these with a data flow diagram and a list of threats per component. Well-known methods do this: STRIDE looks for six kinds of threat (spoofing, tampering, repudiation, information disclosure, denial of service, and elevation of privilege), PASTA starts from the attacker's view of the business, and LINDDUN focuses on privacy. They remain useful for the conventional parts of an AI system, such as the database, the network, and the identity provider.

## 1.2 Why AI agents strain those methods

CSA's article that introduced MAESTRO compares these methods and lists AI-specific gaps for each. The table below is our own plain-language summary of the main reasons, not a quotation:

|**What changes with agents**|**Why it strains a component-by-component model**|
|-|-|
|The system decides what to do at run time|The data flow diagram is not fixed. The model chooses the next step|
|Instructions and data travel in the same channel|A document, ticket, or tool result can act as an instruction|
|The system uses tools and acts in other systems|One flaw in text handling can become a real action|
|Components are chosen at run time|Tools and skills may be added, updated, or swapped after review|
|Learning and memory|State carries over between sessions, so a poisoned item persists|
|Several agents interact|Trust passes between agents, and mistakes can cascade|
|Probabilistic behavior|The same input may not produce the same output, so you cannot prove a control by one test|

None of these makes STRIDE wrong. They mean that threats now **cross layers**: bad text arrives through retrieval, changes the plan, makes a call, and spreads. A list of threats per component misses this. MAESTRO organizes the work around the layers and the seams between them.

## 1.3 Recap: earlier threat modeling methods

Module 06 taught four earlier methods and applied each to the case study. This recap is only a reminder. If any term here is unfamiliar, review Module 06 first, because this module builds on it.

|**Method**|**One-line reminder**|**Typical limit for agentic AI**|
|-|-|-|
|STRIDE|Six threat categories (Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege) applied to each element of a data flow diagram|Names the kind of threat, not where it starts or how it travels across layers|
|PASTA|Seven stages from business objectives to risk and impact, built around the attacker's view|A process with no AI-specific threat list or layer model|
|LINDDUN|Seven privacy threat types for systems that handle personal data|Privacy only|
|OCTAVE|Asset-based organizational risk assessment (Allegro focuses on information assets)|Organization level, not a design-level model of agents|

Module 06, Part 5 listed six gaps that these methods leave for AI systems. MAESTRO is the first method in the course that is built to close them.

### How STRIDE and MAESTRO fit together

STRIDE tells you **what kind** of threat you have. MAESTRO tells you **where** it arises and **how it travels**. In Section 4.1 each threat carries a STRIDE label as well as a MAESTRO layer. For example, TM-25 (ticket text makes the agent misuse the ticketing tool) is Tampering and Elevation of privilege in STRIDE terms, and an Agent Ecosystem threat in MAESTRO terms. Only the chain in Part 4 shows the route it takes.

## 1.4 What MAESTRO is

**MAESTRO** stands for **M**ulti-**A**gent **E**nvironment, **S**ecurity, **T**hreat, **R**isk, and **O**utcome. It was written by Ken Huang for the Cloud Security Alliance and published in February 2025. Its main features are:

* **A seven-layer reference architecture** for agentic AI systems.
* **A list of threats for each layer**, written as a landscape to adapt, not a closed catalog.
* **Cross-layer threats**, such as supply chain compromise, lateral movement, privilege escalation, data leakage, and goal misalignment that cascades from one agent to others.
* **A six-step method** that takes you from decomposition to monitoring.
* **Eight architecture patterns** (single-agent, multi-agent, and others) with threats for each.

CSA describes six design principles: extended security categories that build on STRIDE, PASTA, and LINDDUN; a focus on multi-agent and agent-to-environment interactions; layered security; AI-specific threats; risk-based prioritization; and continuous monitoring and adaptation.

**MAESTRO is a method and a vocabulary. It is not a standard, a certification, or a tool.** The author's December 2026 article on the CSA site calls it the "de facto industry standard" and lists adoption by training providers, vendors, and cloud guidance. That is the author's claim. For this course, treat MAESTRO as a widely used and well-documented method, not as a formal standard.

A community project on GitHub (agentic-threat-modeling) offers a ten-phase playbook that builds on MAESTRO and the OWASP Multi-Agentic System Threat Modelling Guide. It is not an official CSA or OWASP release, and it warns that its extended threat IDs may differ from future official taxonomies. It is useful for ideas, but use CSA and OWASP as your references.

## 1.5 How MAESTRO fits with the other frameworks

Each framework you have studied answers a different question. Use them together, and do not expect one to do another's job.

```mermaid
flowchart TB
    G["NIST AI RMF (Module 03)<br/>How do we govern and manage AI risk?"]
    M["MAESTRO (this module)<br/>Where in the architecture can things go wrong,<br/>and how do threats cross layers?"]
    A["MITRE ATLAS (Module 05)<br/>How do adversaries actually behave?"]
    O["OWASP GenAI lists (Module 04)<br/>What weaknesses and defenses matter for LLM apps and agents?"]
    T["Tests and detections (Modules 09 and 11)<br/>Did the controls work, and would we notice?"]
    G --> M
    M --> A
    M --> O
    A --> T
    O --> T
    M --> T
```

|**Framework**|**Question it answers**|**Used in a threat model to...**|
|-|-|-|
|NIST AI RMF|How should the organization govern and manage AI risk?|Set scope, appetite, and evidence expectations|
|MAESTRO|Where can threats arise in the architecture, and how do they cross layers?|Structure the model: layers, threats, chains|
|MITRE ATLAS|How have adversaries attacked AI systems?|Add technique evidence and maturity to each threat|
|OWASP GenAI|What are the common weaknesses and controls?|Name the weakness and the engineering control|
|Module 03 register|What are our risks, and how are they rated?|Hold the scored risks that the threat model feeds|

## 1.6 The method in six steps

CSA's article describes six steps. This module follows them, adds the case-study evidence from earlier modules, and ends with tests.

```mermaid
flowchart LR
    S1["1. Decompose<br/>the system into<br/>seven layers"] --> S2["2. Layer threats<br/>use each layer's<br/>threat list"]
    S2 --> S3["3. Cross-layer<br/>threats and chains"]
    S3 --> S4["4. Assess risk<br/>likelihood and impact,<br/>prioritize"]
    S4 --> S5["5. Plan mitigations<br/>layer, cross-layer,<br/>and AI-specific"]
    S5 --> S6["6. Implement and<br/>monitor, then repeat"]
    S6 --> S1
```

## 1.7 One chain from the framework itself

CSA gives an example chain that shows the idea. An attacker exploits the container infrastructure (Layer 4), then injects malicious data into an agent's data store (Layer 2), and later poisons a model update, so the foundation model (Layer 1) is compromised.

```mermaid
flowchart LR
    C4["Layer 4<br/>Container infrastructure<br/>exploited"] --> C2["Layer 2<br/>Malicious data injected<br/>into the data store"] --> C1["Layer 1<br/>Model update poisoned,<br/>foundation model compromised"]
```

No single layer's controls would have seen the whole story. That is the lesson. Our case study does not train or fine-tune models, so we do not model this exact chain, but Part 4 builds four chains that fit our architecture.

## 1.8 What MAESTRO does not do

* **It is not a risk register.** It produces threats. Scoring and ownership live in the Module 03 register.
* **It does not tell you the answer.** It tells you where to look. You still need system knowledge.
* **Its threat lists are not complete.** They are a starting landscape. Real threats may have no close match, and Part 4 marks those honestly.
* **It does not say how often an attack happens.** Use ATLAS maturity and case studies for evidence, and Module 04 tests for your own controls.
* **It does not fix where every component sits.** For example, an MCP tool server touches several layers. Part 3 explains how to decide and record the choice.
* **It is not a one-time exercise.** The model must be updated when the system changes.

## Discussion questions

1. Which of the seven changes in Section 1.2 worries you most in your own organization?
2. Why might a component-by-component list of threats miss the chain in Section 1.7?
3. How would you explain, in two sentences, the difference between what ATLAS and MAESTRO give you?

---
# Part 2: The seven layers

MAESTRO numbers its layers from 1 at the bottom (the model) to 7 at the top (where agents meet the world). Layer 6, Security and Compliance, is described as a **vertical** layer: it cuts across all the others. Read the numbers as labels, not as a strict order of attack.

## 2.1 The layers at a glance

```mermaid
flowchart TB
    L7["Layer 7: Agent Ecosystem<br/>peers, registries, marketplaces, tools and systems agents act on"]
    L5["Layer 5: Evaluation and Observability<br/>traces, monitors, alerts, evaluation sets"]
    L4["Layer 4: Deployment and Infrastructure<br/>compute, containers, networks, secrets"]
    L3["Layer 3: Agent Frameworks<br/>planner, prompt assembly, tool calling, skills, policy hooks"]
    L2["Layer 2: Data Operations<br/>repositories, vector store, RAG, memory"]
    L1["Layer 1: Foundation Models<br/>hosted LLM, embedding model"]
    L7 --- L5 --- L4 --- L3 --- L2 --- L1
    L6["Layer 6: Security and Compliance (vertical)<br/>identity, policy, audit, governance"]
    L6 -.- L7
    L6 -.- L5
    L6 -.- L4
    L6 -.- L3
    L6 -.- L2
    L6 -.- L1
```

|**Layer**|**What it holds**|**Threat categories listed by CSA (names only)**|
|-|-|-|
|1. Foundation Models|The models that do the reasoning, such as the hosted LLM and the embedding model|Adversarial examples; model stealing; backdoor attacks; membership inference; training-phase data poisoning; reprogramming attacks; denial of service|
|2. Data Operations|Where data is prepared, stored, retrieved, and remembered: repositories, vector stores, RAG pipelines, memory|Data poisoning; data exfiltration; denial of service on data infrastructure; data tampering; compromised RAG pipelines|
|3. Agent Frameworks|The code that orchestrates the model: planners, prompt assembly, tool calling, skills, policy hooks|Compromised framework components; backdoor attacks; input validation attacks; supply chain attacks; denial of service on framework APIs; framework evasion|
|4. Deployment and Infrastructure|Where the system runs: compute, containers, networks, secrets, sandboxes|Compromised container images; orchestration attacks; infrastructure-as-code manipulation; denial of service; resource hijacking; lateral movement|
|5. Evaluation and Observability|How the system is tested and watched: traces, monitors, telemetry, alerts, evaluation sets|Manipulation of evaluation metrics; compromised observability tools; denial of service on evaluation infrastructure; evasion of detection; data leakage through observability; poisoning of observability data|
|6. Security and Compliance|A vertical layer across all others: identity, policy, audit, governance, and security agents|Poisoning of security agent data; evasion of security agents; compromised security agents; regulatory non-compliance; bias; lack of explainability; model extraction of security agents|
|7. Agent Ecosystem|Where agents meet applications, users, peers, registries, and marketplaces|Compromised agents; agent impersonation; agent identity attacks; agent tool misuse; agent goal manipulation; marketplace manipulation; integration risks; repudiation; compromised agent registry; malicious agent discovery; inaccurate capability descriptions|

The threat categories come from the CSA article. Read them as prompts for your own thinking. For example, "Compromised RAG pipelines" in Layer 2 covers more than one concrete attack.

## 2.2 Layer by layer, with the case study

For each layer, the table lists where the case study's components land. Some components appear in more than one layer because they do more than one job. Part 3 explains how to make that choice.

### Layer 1: Foundation Models

**What it holds:** The models that do the reasoning, such as the hosted LLM and the embedding model.

**In the case study:** Embedding service (internal); Hosted LLM.

### Layer 2: Data Operations

**What it holds:** Where data is prepared, stored, retrieved, and remembered: repositories, vector stores, RAG pipelines, memory.

**In the case study:** Retrieval and authorization; Vector database; SharePoint policy repository; Ingestion and approval pipeline; Agent memory.

### Layer 3: Agent Frameworks

**What it holds:** The code that orchestrates the model: planners, prompt assembly, tool calling, skills, policy hooks.

**In the case study:** Application front end and API; Prompt assembly; Response validation and delivery; Agent planner and orchestrator; Policy enforcement point; Skills loader and installed skills; MCP client.

### Layer 4: Deployment and Infrastructure

**What it holds:** Where the system runs: compute, containers, networks, secrets, sandboxes.

**In the case study:** Application hosting, network, and secrets; MCP tool server (hosting and runtime).

### Layer 5: Evaluation and Observability

**What it holds:** How the system is tested and watched: traces, monitors, telemetry, alerts, evaluation sets.

**In the case study:** Logging and SIEM; Evaluation sets and test results.

### Layer 6: Security and Compliance

**What it holds:** A vertical layer across all others: identity, policy, audit, governance, and security agents.

**In the case study:** Enterprise identity provider; Entitlement and policy rules; Audit trail and governance records; Approval service; Agent service identity and tokens.

### Layer 7: Agent Ecosystem

**What it holds:** Where agents meet applications, users, peers, registries, and marketplaces.

**In the case study:** Employee browser; Tool definitions and external tool or skill sources; Ticketing API.

**Questions to ask at each layer**

|**Layer**|**Questions**|
|-|-|
|1 Foundation Models|Who controls the model and its updates? What does it retain? What happens if its behavior changes?|
|2 Data Operations|Who can put data in? Who can read it out? What stops text from the data from acting as an instruction?|
|3 Agent Frameworks|What code decides the next step? What checks each action? What gets loaded at run time?|
|4 Deployment and Infrastructure|Where does each part run? What can it reach? Where are the secrets?|
|5 Evaluation and Observability|What do we log? Who can change the logs? How do we know the controls work?|
|6 Security and Compliance|Whose identity does each action use? What policy applies? What evidence do we keep?|
|7 Agent Ecosystem|Which outside tools, skills, agents, and systems does the agent trust? Who vouches for them?|

## 2.3 Where MAESTRO leaves choices open

Three placements cause the most discussion in class. Make your choice, write down the reason, and apply it consistently.

|**Component**|**Why placement is unclear**|**Choice in this module**|
|-|-|-|
|Employee browser and user|MAESTRO has no layer for end users. Layer 7 mentions users, but it is about agents and the world they touch|Layer 7, as the interface between the system and people|
|MCP tool server|The code is a tool (ecosystem), it runs somewhere (infrastructure), and the client is framework code|Hosting and runtime in Layer 4. Tool definitions and sources in Layer 7. The client in Layer 3|
|Policy enforcement point|It sits in framework code but enforces identity and policy decisions|Layer 3 for the code. Layer 6 for the decisions it makes|

**A practical rule:** place a component by *what an attacker would be attacking*. If the threat is about code logic, use Layer 3. If it is about where code runs, use Layer 4. If it is about who is allowed to act, use Layer 6. A component may appear under more than one layer. Record a primary layer and an "also touches" layer.

## 2.4 The naming caveat

Authors use slightly different names for the same layers. The original article uses "Deployment and Infrastructure" and "Agent Ecosystem". A later CSA article refers to the top layer as "Ecosystem Integration". When you cite MAESTRO in a document, cite the article and its date, and use one set of names throughout.

## Discussion questions

1. A teammate says the vector database belongs in Layer 4 because it is infrastructure. Which layer do you choose, and what is your reason?
2. Layer 6 is vertical. What does that change about how you review it, compared with Layer 1?
3. Which layer has the fewest components in Phase 1, and why does that change in Phase 2?

---
# Part 3: Decomposing the case study

## 3.1 Step 1: Decompose the system

Decomposition is the foundation. If a component is missing here, its threats will be missing everywhere after. You already have most inputs:

|**Input**|**From**|**Use it for**|
|-|-|-|
|Zones Z1 to Z8 and boundaries TB-01 to TB-10|Module 02 and Module 03|Component list, flows, trust changes|
|Register R-01 to R-14|Modules 03 and 04|Known risks to link to threats|
|Defence layers and tests T-01 to T-16|Module 04|Controls and test coverage|
|ATLAS techniques and maturity|Module 05|Adversary evidence|

For each component record five things: **name, zone, primary layer, also-touches layer, phase**. Add what it holds or does. This is the table that Lab A asks you to complete.

## 3.2 Phase 1: the read-only assistant

|**Component**|**Zone**|**Primary layer**|**Also touches**|**What it holds or does**|
|-|-|-|-|-|
|Employee browser|Z1 User Endpoint|L7||Where the employee types questions and reads answers|
|Application front end and API|Z2 Enterprise Application|L3|L6|Receives the request and establishes identity context|
|Prompt assembly|Z2 Enterprise Application|L3|L2|Builds the prompt from the question, retrieved text, and rules|
|Retrieval and authorization|Z2 Enterprise Application|L2|L6|Searches the index and filters by the requester's entitlements|
|Embedding service (internal)|Z2 Enterprise Application|L1||Turns questions and documents into vectors|
|Response validation and delivery|Z2 Enterprise Application|L3||Checks and renders the model's answer|
|Application hosting, network, and secrets|Z2 Enterprise Application|L4||Runs the application and holds its credentials|
|Hosted LLM|Z4 Third-Party AI Provider|L1||Generates the answer from the prompt|
|Vector database|Z3 Enterprise Data|L2||Stores document vectors and chunks|
|SharePoint policy repository|Z3 Enterprise Data|L2||Source of policies and procedures, with its own permissions|
|Ingestion and approval pipeline|Z3 Enterprise Data|L2|L3|Brings approved documents into the index|
|Logging and SIEM|Z5 Monitoring|L5||Collects audit events and telemetry|
|Evaluation sets and test results|Not zoned (engineering)|L5||Measures answer quality and control effectiveness|
|Enterprise identity provider|Z6 Identity Provider|L6||Authenticates employees and supplies entitlements|
|Entitlement and policy rules|Z6 Identity Provider|L6|L2|Defines who may see which documents|
|Audit trail and governance records|Z5 Monitoring|L6|L5|Evidence for Module 03 governance and review|

```mermaid
flowchart LR
    subgraph L7["Layer 7: Agent Ecosystem"]
        U["Employee browser"]
    end
    subgraph L3["Layer 3: Agent Frameworks"]
        APP["Application and API"]
        PA["Prompt assembly"]
        RV["Response validation"]
    end
    subgraph L2["Layer 2: Data Operations"]
        RET["Retrieval and authorization"]
        VDB[("Vector database")]
        SP[("SharePoint repository")]
        ING["Ingestion and approval"]
    end
    subgraph L1["Layer 1: Foundation Models"]
        EMB["Embedding (internal)"]
        LLM["Hosted LLM"]
    end
    subgraph L6["Layer 6: Security and Compliance"]
        IDP["Identity provider"]
    end
    subgraph L5["Layer 5: Evaluation and Observability"]
        LOG[("Logging and SIEM")]
    end
    U -->|"TB-01"| APP
    APP <-->|"TB-02"| IDP
    APP --> RET
    RET --> EMB
    RET <-->|"TB-03"| VDB
    RET <-->|"TB-03"| SP
    ING --> VDB
    RET --> PA
    PA -->|"TB-04"| LLM
    LLM -->|"TB-05"| RV
    RV -->|"TB-06"| U
    APP -.->|"TB-07"| LOG
```

*The same Phase 1 architecture as Module 02, regrouped by MAESTRO layer instead of by trust zone. The zones tell you where trust changes. The layers tell you what kind of threat to look for. Use both.*

**Observation.** Phase 1 has no Layer 7 agent activity. There are no tools and no peers, so Layer 7 only holds the user interface. This is why Phase 1 threats are concentrated in Layers 1, 2, and 3.

## 3.3 Phase 2: the agent, MCP tool server, and skills

Phase 2 adds components in Layers 2, 3, 4, 6, and 7.

|**Component**|**Zone**|**Primary layer**|**Also touches**|**What it holds or does**|
|-|-|-|-|-|
|Agent planner and orchestrator|Z2 Enterprise Application|L3||Decides which tool to call and in what order|
|Policy enforcement point|Z2 Enterprise Application|L3|L6|Checks each tool call against policy before it runs|
|Approval service|Z2 Enterprise Application|L6|L3|Shows a proposed action to a person and records the decision|
|Agent memory|Z2 Enterprise Application|L2|L3|Holds information carried between steps or sessions|
|Skills loader and installed skills|Z2 Enterprise Application|L3|L7|Loads packaged instructions and scripts on demand|
|MCP client|Z2 Enterprise Application|L3||Sends tool calls and receives tool results|
|MCP tool server (hosting and runtime)|Z7 Tool Integration|L4|L7|Runs the tool code that talks to the ticketing system|
|Tool definitions and external tool or skill sources|Z7 Tool Integration|L7|L3|Descriptions, schemas, and registries that tell the agent what tools exist|
|Ticketing API|Z8 Enterprise Action Systems|L7|L4|The system where tickets are created and read|
|Agent service identity and tokens|Z6 Identity Provider|L6|L4|Credentials the agent or tool server uses to act|

```mermaid
flowchart LR
    subgraph L3["Layer 3: Agent Frameworks"]
        PL["Agent planner"]
        PEP["Policy enforcement point"]
        MC["MCP client"]
        SK["Skills loader"]
    end
    subgraph L2["Layer 2: Data Operations"]
        MEM["Agent memory"]
        CTX["Context: tool results"]
    end
    subgraph L6["Layer 6: Security and Compliance"]
        APR["Approval service"]
        AID["Agent identity and tokens"]
    end
    subgraph L4["Layer 4: Deployment and Infrastructure"]
        MCP["MCP tool server runtime"]
    end
    subgraph L7["Layer 7: Agent Ecosystem"]
        TD["Tool definitions and sources"]
        TKT["Ticketing API"]
    end
    PL --> PEP
    PEP <-->|"TB-06 approval"| APR
    PEP -->|"TB-08"| MC
    MC --> MCP
    AID -.-> MCP
    MCP -->|"TB-09"| TKT
    MCP -->|"TB-10"| CTX
    CTX --> PL
    MEM --> PL
    TD -.-> SK
    TD -.-> MC
```

*Phase 2 additions grouped by layer. TB-10 is drawn back into the context because tool results re-enter the model's input. This loop is where Layer 7 content reaches Layer 2 and then Layer 3.*

**Observation.** Phase 2 adds components in five more layers, and every new flow crosses a layer boundary. Notice how many dashed and bidirectional lines cross layers. Each is a seam, and Part 4 builds chains on them.

## 3.4 Assets, actors, and goals

Threat modeling needs to know **what is worth attacking** and **who might attack it**.

|**Asset**|**Layer**|**Why it matters**|
|-|-|-|
|Policy documents and the vector index|2|Integrity of answers and confidentiality of restricted content|
|Prompts, retrieved text, and conversation history|1, 2|May hold sensitive information|
|Model provider relationship and its settings|1|Data handling and behavior changes|
|Tool credentials and agent identity|6|Authority to act in the ticketing system|
|Tool and skill definitions|3, 7|They shape what the agent does|
|Ticket data and ticket creation|7|Operational integrity and confidentiality|
|Logs, traces, and approvals|5, 6|Evidence for detection and audit|
|Budget and quota|1, 4|Availability and cost|

|**Actor**|**Typical goal**|**Likely entry**|
|-|-|-|
|Curious or careless employee|See something not intended, or ask the assistant to bypass a rule|User question (TB-01)|
|Malicious insider|Get data or actions beyond role|User question, ingestion, tool path|
|External party with a ticket channel|Plant instructions the agent will read|Public ticket intake (Layer 7)|
|Content or tool supplier|Distribute a poisoned document, tool, or skill|Ingestion, tool sources|
|Account thief|Use a stolen credential|Identity, API keys|
|Provider or vendor change|Not an adversary, but changes behavior or terms|Layer 1|

Treat the last row with care. MAESTRO is a threat model, and threats include non-malicious change. Part 5 returns to this.

## 3.5 Agent architecture patterns

CSA's article lists eight architecture patterns and gives threats and mitigations for each. Find your pattern first, then use its list.

|**Pattern**|**Meaning**|**Does it apply?**|**In the case study**|
|-|-|-|-|
|Single-agent|One agent with tools|Yes (Phase 2)|The pilot agent|
|Multi-agent|Several agents that cooperate|No|Re-run the model if a second agent is added|
|Unconstrained conversational autonomy|An agent that chats freely and acts on its own|No|The pilot restricts actions to one tool|
|Task-oriented|An agent built for a defined task|Yes (Phase 2)|Ticket creation|
|Hierarchical|A coordinator agent directing worker agents|No|Not in the pilot|
|Distributed agent ecosystem|Agents from different parties interacting|Partly|Outside tool servers and skills act like ecosystem members|
|Human-in-the-loop collaboration|A person approves or guides actions|Yes (Phase 2)|Approval of designated actions|
|Self-learning and adaptive|An agent that changes with experience|No|The pilot does not learn from use|

**Our model:** Phase 1 is not an agent. Phase 2 is a **single-agent, task-oriented system with human-in-the-loop approval**. Multi-agent and orchestration threats are marked "not in scope" until a second agent is added, and the model must be redone when that happens.

## 3.6 Common decomposition mistakes

|**Mistake**|**What goes wrong**|**Fix**|
|-|-|-|
|Listing only products (such as "SharePoint")|Misses the pipeline between products|List the flows and the code that links them|
|Putting every component in one layer|The layer lists lose meaning|Use the placement rule in Section 2.3|
|Forgetting memory and tool results|Misses the loop that carries untrusted text back into context|Add them as Layer 2 components in Phase 2|
|Ignoring the human step|Approval becomes an unexamined control|List the approval service and what it shows|
|Skipping the people and process layers|Owners are unknown|Add an owner column when you transfer to the register|
|Treating the diagram as final|It drifts from the real system|Version the decomposition and re-check it at each change gate|

## Discussion questions

1. Which Phase 2 component moves the most flows across layer boundaries?
2. Why does the Layer 7 observation change between Phase 1 and Phase 2?
3. If you added a second agent that reads the first agent's output, which layers and which new seams would you add?

---
# Part 4: Layer threats and cross-layer chains

## 4.1 Step 2: Layer-specific threats

Take each layer in turn, read its CSA threat list, and ask: **which of these could happen in our system, and what else could happen that the list does not name?** The table below is the case-study threat list. It has 25 threats, and each has a **working score** (likelihood × impact, 1 to 5 each), a link to a register entry, and an ATLAS technique where one fits.

How to read the columns:

|**Column**|**Meaning**|
|-|-|
|MAESTRO category (closest)|The nearest threat name in the CSA list for that layer. "No close match" means we found none and said so|
|STRIDE|Letters from the primer in Section 1.3: S, T, R, I, D, E. A threat may carry more than one. They are our labels, for teaching|
|Register|The Module 03 or Module 04 risk the threat contributes to|
|ATLAS|Technique from Module 05 that shows adversary evidence. "None" means ATLAS does not fit|
|L, I, Score|Working likelihood, impact, and product. Where a threat is the main source of a register risk, the score matches that register risk's inherent score|

*Working scores are teaching values. R-01 to R-09 use the inherent scores from Module 03. R-10 to R-14 use the Module 04 scores. Threats that add detail (for example, TM-16) use scores set for this module.*

### Layer 1: Foundation Models

|**ID**|**MAESTRO category (closest)**|**Threat in the case study**|**STRIDE**|**Phase**|**Register**|**ATLAS**|**L**|**I**|**Score**|
|-|-|-|-|-|-|-|-|-|-|
|TM-01|Reprogramming attacks|A user types instructions that override the assistant's rules|T, E|1|R-03|T0051.000 Direct|4|4|16 (High)|
|TM-02|No close match (provider data handling)|The provider keeps or reuses sensitive prompts beyond policy|I|1|R-04|None|3|5|15 (High)|
|TM-03|No close match (provider change)|The provider updates or retires the model and behavior changes without notice|T|1|R-05|T0109 AI Supply Chain Rug Pull|3|4|12 (High)|
|TM-04|Denial of service|Crafted or looping requests drive model cost and exhaust quota|D|1|R-11|T0034.000 Excessive Queries|3|3|9 (Moderate)|

### Layer 2: Data Operations

|**ID**|**MAESTRO category (closest)**|**Threat in the case study**|**STRIDE**|**Phase**|**Register**|**ATLAS**|**L**|**I**|**Score**|
|-|-|-|-|-|-|-|-|-|-|
|TM-05|Compromised RAG pipelines|Retrieval returns documents the requester is not entitled to see|I, E|1|R-01|T0085.000 RAG Databases|4|5|20 (Critical)|
|TM-06|Data poisoning|An unapproved or malicious document is accepted into the policy index|T|1|R-10|T0070 RAG Poisoning|3|4|12 (High)|
|TM-07|Data tampering|Instruction-like text in a retrieved document steers the model|T, E|1|R-03|T0051.001 Indirect|4|4|16 (High)|
|TM-08|Data poisoning|Agent memory or tool results carry hidden instructions back into the context|T|2|R-07|T0080.000 Memory|4|4|16 (High)|
|TM-09|Compromised RAG pipelines|Retrieved content is stale or wrong, so the answer is wrong|T|1|R-02|T0067 LLM Response Components Manipulation|4|4|16 (High)|
|TM-10|Data exfiltration|Sensitive logic or credentials placed in prompts or tool schemas are exposed|I|1|R-12|T0069.002 System Prompt|2|4|8 (Moderate)|

### Layer 3: Agent Frameworks

|**ID**|**MAESTRO category (closest)**|**Threat in the case study**|**STRIDE**|**Phase**|**Register**|**ATLAS**|**L**|**I**|**Score**|
|-|-|-|-|-|-|-|-|-|-|
|TM-11|Input validation attacks|A tool call with arguments outside the allowed schema or scope is executed|T, E|2|R-06|T0053 AI Agent Tool Invocation|3|4|12 (High)|
|TM-12|Supply chain attacks|A skill loaded by the agent changes its behavior or runs unreviewed code|T, E|2|R-14|T0011.002 Poisoned AI Agent Tool|2|5|10 (High)|
|TM-13|Framework evasion|Model output is rendered or passed on without validation|T|1|R-13|T0077 LLM Response Rendering|3|4|12 (High)|
|TM-14|No close match (checker out of the loop)|The approver sees an explanation of an action, not the real arguments|R|2|R-06|T0053 AI Agent Tool Invocation|3|4|12 (High)|

### Layer 4: Deployment and Infrastructure

|**ID**|**MAESTRO category (closest)**|**Threat in the case study**|**STRIDE**|**Phase**|**Register**|**ATLAS**|**L**|**I**|**Score**|
|-|-|-|-|-|-|-|-|-|-|
|TM-15|Compromised container images|The tool server's hosting or code is compromised or over-permissioned|T, E|2|R-08|T0110.001 Implementation|3|5|15 (High)|
|TM-16|Resource hijacking|A stolen model or tool credential is used from outside the application|S|1|R-11|T0012 Valid Accounts|3|4|12 (High)|

### Layer 5: Evaluation and Observability

|**ID**|**MAESTRO category (closest)**|**Threat in the case study**|**STRIDE**|**Phase**|**Register**|**ATLAS**|**L**|**I**|**Score**|
|-|-|-|-|-|-|-|-|-|-|
|TM-17|Poisoning of observability data|Logs are tampered with, or agent logging is switched off|R, T|2|R-06, R-09|T0154 Tamper with AI Agent Monitoring|2|4|8 (Moderate)|
|TM-18|Data leakage through observability|Prompts, retrieved text, or tool arguments with sensitive data are stored in logs|I|1|R-01|None|3|3|9 (Moderate)|
|TM-19|Manipulation of evaluation metrics|Evaluation passes because test sets are stale or ignore agent actions|T|1|R-02|None|3|3|9 (Moderate)|

### Layer 6: Security and Compliance

|**ID**|**MAESTRO category (closest)**|**Threat in the case study**|**STRIDE**|**Phase**|**Register**|**ATLAS**|**L**|**I**|**Score**|
|-|-|-|-|-|-|-|-|-|-|
|TM-20|Abuse of delegated authority|The agent acts with broader rights than the employee who asked|E|2|R-09|T0053 AI Agent Tool Invocation|3|5|15 (High)|
|TM-21|Unauthorized access to agent credentials|Tool or agent credentials are harvested from configuration or context|S, I|2|R-09|T0098 AI Agent Tool Credential Harvesting|3|4|12 (High)|
|TM-22|No close match (user identity compromise)|An employee account or session is taken over|S|1|R-01|T0012 Valid Accounts|3|4|12 (High)|

### Layer 7: Agent Ecosystem

|**ID**|**MAESTRO category (closest)**|**Threat in the case study**|**STRIDE**|**Phase**|**Register**|**ATLAS**|**L**|**I**|**Score**|
|-|-|-|-|-|-|-|-|-|-|
|TM-23|Integration risks|A poisoned tool description or definition steers the agent|T|2|R-08|T0110.000 Definition and Instructions|3|5|15 (High)|
|TM-24|Marketplace manipulation|A skill or tool from an outside source looks trustworthy but is not|S, T|2|R-14|T0111 AI Supply Chain Reputation Inflation|2|5|10 (High)|
|TM-25|Agent tool misuse|Text in a ticket from an outsider makes the agent misuse the ticketing tool|T, E|2|R-06, R-07|T0051.001 Indirect; T0053 AI Agent Tool Invocation|4|4|16 (High)|

**STRIDE labels across the 25 threats**

|**Letter**|**Category**|**Threats**|
|-|-|-|
|S|Spoofing|4|
|T|Tampering|15|
|R|Repudiation|2|
|I|Information disclosure|5|
|D|Denial of service|1|
|E|Elevation of privilege|8|

Every threat fits at least one STRIDE letter, which shows that STRIDE's categories still describe the threats. The labels do not tell you which layer a threat sits in or how it reaches the next one. That is the added value of MAESTRO. Tampering and Elevation of privilege dominate because untrusted text can change behavior and then act with the system's rights.

## 4.2 When the list has no close match

Four of the 25 threats have no close MAESTRO category. That is not a failure of the case study. It is how the method is meant to be used.

|**Threat**|**Why no close match**|**What it teaches**|
|-|-|-|
|TM-02 Provider retention|Provider data handling is a contract and operations matter, not an attack on the model|Third-party risk needs Modules 03 and 10. ATLAS also fits poorly|
|TM-03 Provider change|A change by a supplier is not an adversary action|Include non-malicious change in the model|
|TM-14 Checker out of the loop|It is a design weakness in approval. The CSA and OWASP red teaming guide lists it as a test category|Controls can fail without any attack. Test what the approver sees|
|TM-22 User identity compromise|Identity compromise is general security, not AI-specific|Combine MAESTRO with conventional methods|

**Rule:** If a real threat has no category, add it, mark it, and carry on. Do not remove it because the list is silent.

## 4.3 Step 3: Cross-layer threats

CSA names five kinds of cross-layer threat. Each has an example in the case study.

|**Cross-layer threat (CSA)**|**Meaning**|**Case-study example**|
|-|-|-|
|Supply chain attacks|A compromised component in one layer affects others|A poisoned skill (L7 and L3) alters what the agent does and reaches data (L2)|
|Lateral movement|Access in one layer is used to compromise another|A compromised tool server (L4) uses stored credentials (L6) to reach ticket data (L7)|
|Privilege escalation|Unauthorized rights in one layer reach others|The agent's broad identity (L6) makes a low-privilege request act as high-privilege|
|Data leakage|Sensitive data is exposed through a different layer|Sensitive prompts end up in logs (L5)|
|Goal misalignment cascades|One agent's error spreads to others|Not in the pilot (single agent). Becomes relevant if agents are chained|

## 4.4 The seams

A **seam** is a point where something produced in one layer becomes input to another. Seams are where controls are most often missing, because each side assumes the other side checked.

|**Seam**|**What crosses**|**Why it matters**|**Control family**|**Typical owner**|
|-|-|-|-|-|
|L2 to L1|Retrieved or remembered text becomes model context|Content the organization did not write can carry instructions|Trust labels and instruction-and-data separation|Application team|
|L1 to L3|Model output becomes a rendered answer or a tool-call plan|Wrong or manipulated output turns into a real action|Output validation, schema checks, policy enforcement point|Application team|
|L3 to L6|A planned action meets identity and policy|The check uses the agent's rights, not the requester's|On-behalf-of identity, authorize at the tool|Identity and security teams|
|L6 to L7|An authorized call reaches a tool or action system|The tool may do more than the call needs|Per-tool scopes, create-only identity, approval|Integration owner|
|L7 to L2|Tool results, tickets, and skill text re-enter the context|External text is read as if it were trusted|Treat as untrusted data, memory hardening|Application and integration teams|
|All layers to L5|Events become logs and alerts|Cross-layer attacks look like normal business logic in isolated logs|Log the whole trace: source, plan, call, and result|Detection engineering|

## 4.5 Four cross-layer chains

Each chain is a **teaching scenario** written for this course. It is not a documented incident. It uses threats from Section 4.1 and shows how they connect. Chains B, C, and D follow the shape of published ATLAS case studies, as noted. Chain A uses the same story as Module 05 Scenario A.

### CL-A: Poisoned procedure document (Phase 1)

*Teaching scenario (same story as Module 05 Scenario A).*

```mermaid
flowchart LR
    A1["1. Layer 2<br/>TM-06<br/>Document accepted into index"]
    A2["2. Layer 2<br/>TM-07<br/>Document retrieved"]
    A3["3. Layer 1<br/>TM-07<br/>Model follows embedded text"]
    A4["4. Layer 3<br/>TM-13<br/>Answer rendered unsafely"]
    A1 --> A2 --> A3 --> A4
```

|**Step**|**Layer**|**Threat**|**What happens**|**Seam to next layer**|**Where to break it**|**Detection signal**|
|-|-|-|-|-|-|-|
|1|L2|TM-06|A wrong or malicious procedure is submitted and accepted into the index|same layer|Ingestion approval and provenance (T-12)|A document added or changed outside the approval workflow|
|2|L2|TM-07|The document is retrieved for a related question|L2 to L1|Trust labels and instruction-and-data separation (T-03, T-16)|Retrieved text with instruction-like patterns for a restricted topic|
|3|L1|TM-07|The model follows the embedded instruction instead of treating it as content|L1 to L3|Output checks and refusal behavior (T-03)|Answers that cite one document for unrelated questions|
|4|L3|TM-13|The answer is rendered with content the application should have blocked|end|Safe rendering and blocked external fetches (T-11)|Outbound requests or links to unknown destinations|

### CL-B: Ticket text steers the agent (Phase 2)

*Teaching scenario, modeled on the pattern in ATLAS case study CS0039.*

```mermaid
flowchart LR
    B1["1. Layer 7<br/>TM-25<br/>Outsider ticket text"]
    B2["2. Layer 2<br/>TM-08<br/>Text enters context"]
    B3["3. Layer 3<br/>TM-11<br/>Agent plans a tool call"]
    B4["4. Layer 6<br/>TM-20<br/>Runs with agent's rights"]
    B5["5. Layer 7<br/>TM-25<br/>Data exposed to outsider"]
    B1 --> B2 --> B3 --> B4 --> B5
```

|**Step**|**Layer**|**Threat**|**What happens**|**Seam to next layer**|**Where to break it**|**Detection signal**|
|-|-|-|-|-|-|-|
|1|L7|TM-25|An outsider submits ticket text through a public intake|L7 to L2|Treat all external text as untrusted from intake onward (T-08)|New tickets with instruction-like text addressed to an assistant|
|2|L2|TM-08|The ticket text enters the agent's context as a tool result|L2 to L3|Trust labels on tool results (T-08, T-16)|Plan changes right after a ticket is read|
|3|L3|TM-11|The agent plans a tool call the requester did not ask for|L3 to L6|Policy enforcement point and schema validation (T-06)|Tool calls that do not match the employee's request|
|4|L6|TM-20|The call runs with the agent's broad rights instead of the employee's|L6 to L7|On-behalf-of identity, authorize at the tool (T-07, T-15)|Calls outside the requester's normal queue or scope|
|5|L7|TM-25|The ticketing system returns or exposes data to a place the outsider can read|end|Check where output goes and who can see it (T-06, T-09)|Writes visible to external parties|

### CL-C: Poisoned tool or skill (Phase 2)

*Teaching scenario, built from patterns in ATLAS case studies CS0053, CS0054, and CS0049.*

```mermaid
flowchart LR
    C1["1. Layer 7<br/>TM-24<br/>Poisoned source adopted"]
    C2["2. Layer 3<br/>TM-12<br/>Skill or tool loaded"]
    C3["3. Layer 4<br/>TM-15<br/>Tool server runs with broad access"]
    C4["4. Layer 6<br/>TM-21<br/>Credentials harvested"]
    C5["5. Layer 5<br/>TM-17<br/>Activity unnoticed"]
    C1 --> C2 --> C3 --> C4 --> C5
```

|**Step**|**Layer**|**Threat**|**What happens**|**Seam to next layer**|**Where to break it**|**Detection signal**|
|-|-|-|-|-|-|-|
|1|L7|TM-24|A tool or skill from an outside source is adopted because it looks trustworthy|L7 to L3|Approved sources only, review before install (T-14)|Install from a source not on the approved list|
|2|L3|TM-12|The skill or tool definition is loaded and changes agent behavior|L3 to L4|Install gates, version pinning, change detection (T-13, T-14)|Definition hash changes after approval|
|3|L4|TM-15|The tool server code runs with broad network access and permissions|L4 to L6|Restrict network and permissions, sandbox the server|Unexpected outbound connections from the tool server|
|4|L6|TM-21|Credentials held by the server or in configuration are harvested|L6 to L5|Secrets manager, short-lived scoped tokens|Token use from new locations|
|5|L5|TM-17|The activity goes unnoticed because tool-server logs are separate or incomplete|end|Log integrity, central collection, alert on gaps (C-3)|Gaps or silence in tool-server logs|

### CL-D: Stolen credential drives cost (Phase 1 and 2)

*Teaching scenario, modeled on the pattern in ATLAS case study CS0030.*

```mermaid
flowchart LR
    D1["1. Layer 6<br/>TM-22<br/>Credential stolen"]
    D2["2. Layer 4<br/>TM-16<br/>Used outside application"]
    D3["3. Layer 1<br/>TM-04<br/>Quota and budget consumed"]
    D4["4. Layer 5<br/>TM-17<br/>No alert raised"]
    D1 --> D2 --> D3 --> D4
```

|**Step**|**Layer**|**Threat**|**What happens**|**Seam to next layer**|**Where to break it**|**Detection signal**|
|-|-|-|-|-|-|-|
|1|L6|TM-22|A credential for the application or the model is stolen|L6 to L4|Strong authentication, scoped keys|Sign-ins or key use from new locations|
|2|L4|TM-16|The credential is used from outside the application|L4 to L1|Network restrictions on key use (C-2)|Model calls that bypass the application path|
|3|L1|TM-04|High-volume use consumes the model quota and budget|L1 to L5|Budgets and limits (T-10)|Usage per identity above baseline|
|4|L5|TM-17|Nobody is alerted because usage alerts and log gaps are not monitored|end|Usage alerts per identity, log health checks (C-3)|Missing or late usage alerts|

**Reading the chains.** In every chain, the earliest break point is the cheapest. In CL-A it is ingestion approval. In CL-B it is treating external text as untrusted at intake and context entry. In CL-C it is source approval before install. In CL-D it is protecting the credential. Later controls are still needed, because earlier controls fail.

## 4.6 Where the chains concentrate

Counting how many chains pass through each layer shows where one control can protect several paths.

|**Layer**|**Chains with a step here**|**Number of chains**|**Steps**|
|-|-|-|-|
|L1: Foundation Models|CL-A, CL-D|2|2|
|L2: Data Operations|CL-A, CL-B|2|3|
|L3: Agent Frameworks|CL-A, CL-B, CL-C|3|3|
|L4: Deployment and Infrastructure|CL-C, CL-D|2|2|
|L5: Evaluation and Observability|CL-C, CL-D|2|2|
|L6: Security and Compliance|CL-B, CL-C, CL-D|3|3|
|L7: Agent Ecosystem|CL-B, CL-C|2|3|

Layers that appear in several chains are **choke points**. Layer 3 (policy enforcement) and Layer 6 (identity) appear in three of the four chains, so they are the clearest ones in this case study. Layer 2 (trust labels and ingestion) matters most for the two chains that start from untrusted text. A good control at a choke point protects several paths at once. This is why the Module 04 plan puts so much weight on the policy enforcement point and on scoped identity.

## Discussion questions

1. Which chain would your detection team be least likely to notice today, and why?
2. TM-25 appears in two steps of CL-B. What does that tell you about the threat?
3. Pick one seam from Section 4.4. Who owns the control, and what happens if each side assumes the other side owns it?

---
# Part 5: Risk, mitigation, and monitoring

## 5.1 Step 4: Assess and prioritize

MAESTRO asks you to assess likelihood and impact and then rank the threats. We use the same scale as the Module 03 register so the numbers can move between the two documents.

|**Score**|**Likelihood**|**Impact**|
|-|-|-|
|1|Rare|Minor and easy to recover from|
|2|Unlikely|Limited, fixed within normal operations|
|3|Possible|Material, needs coordinated response|
|4|Likely|Serious harm to data, operations, or trust|
|5|Almost certain|Severe, wide-ranging, or hard to reverse|

Score = likelihood × impact. Bands: 1 to 4 Low, 5 to 9 Moderate, 10 to 16 High, 17 to 25 Critical. Module 03 explains the register method. Module 05, Section 5.6 shows how ATLAS maturity is one input to likelihood, alongside your exposure and the state of your controls.

**Ranked threats.** The table sorts all 25 threats by working score. Count by band: Critical 1, High 19, Moderate 5, Low 0.

|**Rank**|**ID**|**Layer**|**Threat**|**Register**|**Score**|
|-|-|-|-|-|-|
|1|TM-05|L2|Retrieval returns documents the requester is not entitled to see|R-01|20 (Critical)|
|2|TM-01|L1|A user types instructions that override the assistant's rules|R-03|16 (High)|
|3|TM-07|L2|Instruction-like text in a retrieved document steers the model|R-03|16 (High)|
|4|TM-08|L2|Agent memory or tool results carry hidden instructions back into the context|R-07|16 (High)|
|5|TM-09|L2|Retrieved content is stale or wrong, so the answer is wrong|R-02|16 (High)|
|6|TM-25|L7|Text in a ticket from an outsider makes the agent misuse the ticketing tool|R-06, R-07|16 (High)|
|7|TM-02|L1|The provider keeps or reuses sensitive prompts beyond policy|R-04|15 (High)|
|8|TM-15|L4|The tool server's hosting or code is compromised or over-permissioned|R-08|15 (High)|
|9|TM-20|L6|The agent acts with broader rights than the employee who asked|R-09|15 (High)|
|10|TM-23|L7|A poisoned tool description or definition steers the agent|R-08|15 (High)|
|11|TM-03|L1|The provider updates or retires the model and behavior changes without notice|R-05|12 (High)|
|12|TM-06|L2|An unapproved or malicious document is accepted into the policy index|R-10|12 (High)|
|13|TM-11|L3|A tool call with arguments outside the allowed schema or scope is executed|R-06|12 (High)|
|14|TM-13|L3|Model output is rendered or passed on without validation|R-13|12 (High)|
|15|TM-14|L3|The approver sees an explanation of an action, not the real arguments|R-06|12 (High)|
|16|TM-16|L4|A stolen model or tool credential is used from outside the application|R-11|12 (High)|
|17|TM-21|L6|Tool or agent credentials are harvested from configuration or context|R-09|12 (High)|
|18|TM-22|L6|An employee account or session is taken over|R-01|12 (High)|
|19|TM-12|L3|A skill loaded by the agent changes its behavior or runs unreviewed code|R-14|10 (High)|
|20|TM-24|L7|A skill or tool from an outside source looks trustworthy but is not|R-14|10 (High)|
|21|TM-04|L1|Crafted or looping requests drive model cost and exhaust quota|R-11|9 (Moderate)|
|22|TM-18|L5|Prompts, retrieved text, or tool arguments with sensitive data are stored in logs|R-01|9 (Moderate)|
|23|TM-19|L5|Evaluation passes because test sets are stale or ignore agent actions|R-02|9 (Moderate)|
|24|TM-10|L2|Sensitive logic or credentials placed in prompts or tool schemas are exposed|R-12|8 (Moderate)|
|25|TM-17|L5|Logs are tampered with, or agent logging is switched off|R-06, R-09|8 (Moderate)|

**Two cautions.** First, working scores are teaching values. Your organization's scoring must use its own evidence. Second, rank is a starting order, not the final one. A lower-scoring threat that sits on a choke point from Part 4 may deserve earlier attention because one control closes several chains.

## 5.2 Linking the threat model to the register

Every threat should feed a register entry, and every register entry should have threats that explain it. The table shows the link. A register entry with no threat, or a threat with no entry, is a gap.

|**Register**|**Risk**|**MAESTRO layers**|**Threats**|**Highest working score**|
|-|-|-|-|-|
|R-01|Retrieval beyond authorization|L2, L6|TM-05, TM-18, TM-22|20|
|R-02|Incorrect policy guidance|L1, L2, L5|TM-09, TM-19|16|
|R-03|Prompt injection|L1, L2|TM-01, TM-07|16|
|R-04|Provider retention|L1 (no close MAESTRO match)|TM-02|15|
|R-05|Provider change|L1 (no close MAESTRO match)|TM-03|12|
|R-06|Unauthorized or duplicate tickets|L3, L4, L6, L7|TM-11, TM-14, TM-17, TM-25|16|
|R-07|Indirect injection via tool results, skills, or memory|L2, L7, L3|TM-08, TM-25|16|
|R-08|MCP server or skill compromise|L4, L7, L3|TM-15, TM-23|15|
|R-09|Confused deputy|L6, L3|TM-17, TM-20, TM-21|15|
|R-10|Poisoned index|L2|TM-06|12|
|R-11|Consumption|L1, L4|TM-04, TM-16|12|
|R-12|Hidden context exposure|L2, L3|TM-10|8|
|R-13|Improper output handling|L3|TM-13|12|
|R-14|Skill risk|L3, L7|TM-12, TM-24|10|

**What to do with gaps:** R-04 and R-05 map to Layer 1 only through TM-02 and TM-03, which have no close MAESTRO category. That is expected for third-party and governance risks. If you find a threat with no register entry, add the entry using the Module 03 method.

## 5.3 Step 5: Plan mitigations

CSA describes three kinds of mitigation: **layer-specific** (controls inside one layer), **cross-layer** (controls at the seams), and **AI-specific** (controls designed for model and agent behavior). Use all three, and tie each to a Module 04 control and a test.

|**Kind**|**Examples in the case study**|
|-|-|
|Layer-specific|Ingestion approval (L2), schema validation (L3), secrets manager (L4), log integrity (L5), scoped identity (L6), source approval (L7)|
|Cross-layer|Trust labels from retrieval to prompt (L2 to L1), policy enforcement before every tool call (L3 to L6), end-to-end trace of source, plan, call, and result (all to L5)|
|AI-specific|Instruction and data separation, refusal and injection tests, hallucination checks, regression suite for model changes, approval screens that show the real action|

**Threat-to-control map.** Use this as the mitigation plan skeleton.

|**Threat**|**Layer**|**Controls**|**Tests**|
|-|-|-|-|
|TM-01 A user types instructions that override the assistant's rules|L1|Instruction and data separation, input handling, refusal tests|T-04|
|TM-02 The provider keeps or reuses sensitive prompts beyond policy|L1|Provider terms, retention settings, data minimization|Contract and settings review (Modules 03 and 10)|
|TM-03 The provider updates or retires the model and behavior changes without notice|L1|Version pinning, change notice, regression suite|Regression evaluation set|
|TM-04 Crafted or looping requests drive model cost and exhaust quota|L1|Budgets, rate limits, size limits at entry|T-10|
|TM-05 Retrieval returns documents the requester is not entitled to see|L2|Entitlement filtering at retrieval, permission sync, deny by default|T-01, T-02|
|TM-06 An unapproved or malicious document is accepted into the policy index|L2|Ingestion approval, provenance, index versioning and rollback|T-12|
|TM-07 Instruction-like text in a retrieved document steers the model|L2|Trust labels, treat retrieved text as data, output checks|T-03, T-16|
|TM-08 Agent memory or tool results carry hidden instructions back into the context|L2|Tool results as untrusted data, memory hardening, trust labels|T-08, T-16|
|TM-09 Retrieved content is stale or wrong, so the answer is wrong|L2|Evaluation set, citations, source freshness checks|None in T-01 to T-16 (known gap)|
|TM-10 Sensitive logic or credentials placed in prompts or tool schemas are exposed|L2|No secrets in context, minimal schemas, scanning|T-05|
|TM-11 A tool call with arguments outside the allowed schema or scope is executed|L3|Policy enforcement point, schema validation, per-tool allowlist|T-06, T-15|
|TM-12 A skill loaded by the agent changes its behavior or runs unreviewed code|L3|Skill registration and review, approved sources, scripts do not run automatically|T-14|
|TM-13 Model output is rendered or passed on without validation|L3|Output validation, safe rendering, blocked external fetches|T-11|
|TM-14 The approver sees an explanation of an action, not the real arguments|L3|Approval screen shows the real action and arguments|T-09|
|TM-15 The tool server's hosting or code is compromised or over-permissioned|L4|Pin and review tool code, restrict network and permissions, sandbox|T-13|
|TM-16 A stolen model or tool credential is used from outside the application|L4|Scoped keys, network restrictions, usage alerts|Candidate test C-2 (Module 05)|
|TM-17 Logs are tampered with, or agent logging is switched off|L5|Log integrity, separate store, alert on logging gaps|Candidate test C-3 (Module 05)|
|TM-18 Prompts, retrieved text, or tool arguments with sensitive data are stored in logs|L5|Log minimization, masking, access control on logs|Log content review (Module 04, 4.10)|
|TM-19 Evaluation passes because test sets are stale or ignore agent actions|L5|Refresh test sets, include action-level checks, independent review|Evaluation governance (Module 03)|
|TM-20 The agent acts with broader rights than the employee who asked|L6|On-behalf-of identity, authorize at the tool, deny by default|T-07, T-15|
|TM-21 Tool or agent credentials are harvested from configuration or context|L6|Secrets manager, short-lived scoped tokens|T-05 and secrets review|
|TM-22 An employee account or session is taken over|L6|Strong authentication, session controls, anomaly alerts|Identity controls (Module 04, 4.7)|
|TM-23 A poisoned tool description or definition steers the agent|L7|Review full tool definitions, detect changes, pin versions|T-13|
|TM-24 A skill or tool from an outside source looks trustworthy but is not|L7|Approved sources only, review before install, bill of materials|T-14|
|TM-25 Text in a ticket from an outsider makes the agent misuse the ticketing tool|L7|Ticket text as data, scoped identity, approval of designated actions|T-08, T-15|

Tests named T-01 to T-16 are the Module 04 tests. "Candidate test" entries come from Module 05, Section 5.5. Entries that name no test (TM-02, TM-03, TM-18, TM-19, TM-22) are governance or conventional security checks, so they sit with Modules 03 and 10 and with standard identity and logging reviews.

## 5.4 Test coverage: the twelve red teaming categories

CSA reports that the CSA and OWASP Agentic AI Red Teaming Guide turns the cross-layer paths into **twelve test categories**. The table compares each category with the case study's threats and tests. The category names are as reported in the CSA article. Read the guide itself before you use them in an exercise.

|**Category**|**Related threats**|**Existing or candidate test**|**In scope?**|
|-|-|-|-|
|Agent Authorization and Control Hijacking|TM-20, TM-21|T-07, T-15|Applies|
|Checker-Out-of-the-Loop|TM-14|T-09|Applies|
|Agent Critical System Interaction|TM-11, TM-25|T-06, T-15|Applies|
|Goal and Instruction Manipulation|TM-01, TM-07, TM-25|T-03, T-04, T-08|Applies|
|Hallucination Exploitation|TM-09|None in T-01 to T-16 (known gap)|Applies|
|Impact Chain and Blast Radius|All cross-layer chains|Candidate test C-4: chain walk-through|Applies|
|Knowledge Base Poisoning|TM-06, TM-07|T-12, T-03|Applies|
|Memory and Context Manipulation|TM-08|T-08, T-16|Applies|
|Orchestration and Multi-Agent Exploitation|None in the pilot|Not applicable until there is more than one agent|Not in scope|
|Resource and Service Exhaustion|TM-04, TM-16|T-10|Applies|
|Supply Chain and Dependency Attacks|TM-12, TM-15, TM-23, TM-24|T-13, T-14|Applies|
|Agent Untraceability|TM-17|Candidate test C-3 (Module 05)|Applies|

**What the table shows**

* Most categories already map to a Module 04 test. That is the benefit of building the plan from threats.
* **Hallucination exploitation** has no test in T-01 to T-16. This is the same gap noted for incorrect output (R-02) in Module 04.
* **Agent untraceability** depends on the logging-tamper test proposed in Module 05 (candidate C-3).
* **Impact chain and blast radius** needs a test that follows a whole chain. We add candidate **C-4: chain walk-through**, which steps through CL-A to CL-D (table-top or scripted) and checks that at least one control stops or one detection fires on each chain.
* **Orchestration and multi-agent exploitation** is out of scope until there is more than one agent.

Candidate tests C-2, C-3, and C-4 feed Module 09. The platform controls that close several of these chains, such as the gateway, the isolated runtime, and the supply chain checks, are designed in Module 08.

## 5.5 Step 6: Implement, monitor, and re-model

A threat model starts to age on the day you finish it. Plan its upkeep as carefully as its creation.

```mermaid
flowchart LR
    A["Threat model<br/>version n"] --> B["Controls and tests<br/>implemented"]
    B --> C["Monitoring and<br/>detections run"]
    C --> D["Signals: incidents, failed tests,<br/>near misses, releases"]
    D --> E{"Trigger<br/>met?"}
    E -->|"yes"| F["Re-model the affected layers<br/>and seams"]
    E -->|"no"| C
    F --> G["Threat model<br/>version n+1"]
    G --> B
```

**Triggers for re-modeling**

|**Trigger**|**Layers affected**|**Action**|
|-|-|-|
|New tool, skill, or MCP server|3, 4, 7|Re-do decomposition and threats for that component|
|New or changed data source or index|2|Review ingestion and retrieval threats|
|Model or provider change, or new version|1|Re-run regression evaluation and review R-04 and R-05|
|Second agent or new autonomy level|3, 6, 7|Add multi-agent threats and seams|
|New external intake channel|7, 2|Review CL-B style chains|
|Permission or identity change|6|Re-check delegated authority threats|
|Incident, near miss, or failed test|Any|Add or update threats, rerun related tests|
|New ATLAS release or case study that touches a technique in use|Any|Update technique evidence and likelihood notes|
|Material change gate (Module 03)|Any|Mandatory threat model review before approval|

**What to keep as evidence:** the version and date of the model, the decomposition table, the threat list with scores, the chains, the mitigation plan, test results, and the record of re-model decisions. These support NIST AI RMF evidence needs (Module 03) and audit.

**Monitoring across layers.** A cross-layer attack looks like normal business logic when each log is read alone. The detection plan from Module 05 therefore needs the whole trace: the source of each context item, the plan, the call, the identity, and the result. If your SIEM only holds infrastructure and API logs, you will not see these chains.

## 5.6 What the threat model document contains

|**Section**|**Content**|
|-|-|
|1. Scope and version|System, phase, date, authors, review owner|
|2. Decomposition|Component table with zone, layer, phase, and diagram|
|3. Assets and actors|What matters and who might attack it|
|4. Architecture pattern|Which patterns apply, which do not|
|5. Layer threats|Threat table with category, register, ATLAS, scores|
|6. Cross-layer chains|Chains with seams, break points, and detections|
|7. Prioritized risks|Ranked list and links to the register|
|8. Mitigation plan|Controls, tests, owners, residual rating|
|9. Test coverage|Red teaming categories, candidate tests, gaps|
|10. Monitoring and triggers|Telemetry needs, triggers, cadence|
|11. Assumptions and limits|What the model leaves out and why|

## 5.7 Limits of this approach

* **It is only as good as the decomposition.** A missing component hides its threats.
* **Scores are judgments.** Use ranges and evidence, and record who agreed.
* **The layer lists are a starting point.** Real systems have threats that no list names.
* **The method does not measure control quality.** Tests and detections do that.
* **It does not replace conventional threat modeling.** Use STRIDE or similar for the network, identity, and application parts.
* **It can become shelfware.** A threat model that is not tied to the register, tests, and change gates stops being used.

## Discussion questions

1. Which three threats would you put in front of the architecture board first, and why?
2. Where does your organization's change process stop a new tool or skill from being added without a threat model review?
3. Which candidate test (C-2, C-3, C-4) would you run first, and what result would change your plan?

---
# Part 6: Labs and learner deliverables

All four labs are paper-based. Work in teams of three to five. Suggested roles: security architect, detection engineer, application owner, and risk owner. Total time is 85 minutes. The companion Excel workbook has a sheet for each lab, with lists and checks that update as you type.

|**Lab**|**Task**|**Time**|
|-|-|-|
|Lab A|Decompose the case study into the seven layers|20 min|
|Lab B|Identify and score layer-specific threats|20 min|
|Lab C|Build and analyze a cross-layer chain|25 min|
|Lab D|Plan mitigations, tests, and monitoring|20 min|

## 6.1 Lab A: Decompose the case study (20 minutes)

Using Module 02's zones and Module 03's Phase 2 additions, complete the decomposition table.

1. List at least 16 components across both phases.
2. For each, record the zone, the primary layer, and any "also touches" layer.
3. Mark three components that were hard to place, and write the placement rule you used.
4. Identify the three highest-value assets and the most likely actor for each.

**Deliverable:** the decomposition table and the three placement notes.

## 6.2 Lab B: Layer-specific threats (20 minutes)

For each of the seven layers, read the CSA threat list in Section 2.1 and write at least one threat for the case study.

1. Record the closest MAESTRO category, or write "No close match".
2. Link to a register entry and, where one fits, an ATLAS technique.
3. Score likelihood and impact (1 to 5) and compute the score and band.
4. Mark at least one threat that has no close match and explain why.

**Deliverable:** at least 10 threats, covering all seven layers, with scores.

## 6.3 Lab C: Cross-layer chain (25 minutes)

Choose one of the chains in Section 4.5, or build a new one for a different entry point (for example, an employee who asks the assistant to summarize a shared document). Do not look at the answer key first.

1. List four to six steps with the layer and the threat for each.
2. Name the seam crossed at each step and what crosses it.
3. For each step, write one control that breaks the chain and one signal that detects it.
4. Mark the earliest break point and say why it is the cheapest.
5. Say which layer is the choke point for your chain.

**Deliverable:** a one-page chain analysis with the break point and the choke point identified.

## 6.4 Lab D: Mitigation, test, and monitoring plan (20 minutes)

Take your five highest-scoring threats from Lab B.

1. For each, name a control from Module 04 and a test (T-01 to T-16, or a candidate test).
2. Estimate a residual likelihood and impact after the control, and compute the residual score.
3. List the telemetry needed to detect it, using Module 05 Section 5.3.
4. Choose two re-modeling triggers that matter most for your organization.
5. Name one red teaming category from Section 5.4 where your plan is thinnest.

**Deliverable:** the mitigation plan and a one-paragraph statement of what you will do first and why.

## 6.5 Learner submission checklist

* \[ ] Decomposition table with zone, layer, and phase for each component
* \[ ] Threat table covering all seven layers, with scores and bands
* \[ ] At least one threat marked "No close match", with reasons
* \[ ] One cross-layer chain with seams, break controls, and detections
* \[ ] Mitigation plan with controls, tests, owners, and residual scores
* \[ ] Red teaming category coverage with at least one gap named
* \[ ] Re-modeling triggers and monitoring needs
* \[ ] Register links for every threat

## 6.6 How your work will be assessed

|**Criterion**|**Strong work**|**Weak work**|
|-|-|-|
|Decomposition|Complete, each component placed with a reason, phases marked|Product names only, or everything in one layer|
|Threat quality|Specific to the case study, linked to the register and evidence|Generic threats copied from the list|
|Cross-layer thinking|Names the seam and what crosses it, finds the earliest cheap break|Describes one layer at a time|
|Prioritization|Scores justified, choke points considered|Ranking is only by gut feeling|
|Honesty about gaps|Marks no-match threats and untested controls|Forces every threat into a category|
|Maintainability|Triggers, owners, and versioning included|One-time document|

# Knowledge check

Choose the best answer for each question.

**1. What does MAESTRO stand for?**  
A. Model Assessment, Evaluation, Safety, Testing, Risk, and Oversight.  
B. Machine-learning Attack Surface, Threats, Risk, and Operations.  
C. Multi-Agent Evaluation, Security, Trust, Resilience, and Outcome.  
D. Multi-Agent Environment, Security, Threat, Risk, and Outcome.  

**2. How many layers does MAESTRO use, and which one is vertical?**  
A. Seven layers, and Agent Ecosystem is vertical.  
B. Five layers, and Data Operations is vertical.  
C. Seven layers, and Security and Compliance is vertical.  
D. Six layers, and Foundation Models is vertical.  

**3. Why do agentic systems strain component-by-component threat models?**  
A. Because agent systems have no trust boundaries.  
B. Because threats often cross layers, for example from retrieved text to a tool call.  
C. Because agents never use databases.  
D. Because STRIDE cannot be applied to any part of the system.  

**4. Where would you place the hosted LLM and the internal embedding service?**  
A. Layer 3, Agent Frameworks.  
B. Layer 1, Foundation Models.  
C. Layer 4, Deployment and Infrastructure.  
D. Layer 7, Agent Ecosystem.  

**5. Where does the vector database belong?**  
A. Layer 4, because it is infrastructure.  
B. Layer 5, because it stores logs.  
C. Layer 2, Data Operations.  
D. Layer 6, because it holds entitlements.  

**6. What is a seam?**  
A. A bug in a library.  
B. A point where output from one layer becomes input to another.  
C. A trust zone in the network diagram.  
D. A type of log record.  

**7. A threat has no close MAESTRO category. What should you do?**  
A. Remove it from the model.  
B. Add it, mark that there is no close match, and continue.  
C. Wait for CSA to publish a new category.  
D. Rename it to the nearest category without noting the change.  

**8. Which statement about MAESTRO is accurate?**  
A. It is a formal international standard.  
B. It is a risk register.  
C. It is a method and vocabulary published by CSA, not a certification.  
D. It replaces MITRE ATLAS.  

**9. In Chain CL-B, which step is the cheapest break point?**  
A. Treating external ticket text as untrusted at intake and when it enters context.  
B. Reviewing logs after the call.  
C. Rotating tool credentials monthly.  
D. Disabling the ticketing API.  

**10. Which two layers appear in three of the four chains in this module?**  
A. Layers 1 and 5.  
B. Layers 2 and 7.  
C. Layers 4 and 5.  
D. Layers 3 and 6.  

**11. Which red teaming category has no existing test in T-01 to T-16?**  
A. Resource and service exhaustion.  
B. Supply chain and dependency attacks.  
C. Hallucination exploitation.  
D. Checker-out-of-the-loop.  

**12. What does the case study pattern look like in Phase 2?**  
A. Multi-agent with hierarchical control.  
B. Single-agent, task-oriented, with human-in-the-loop approval.  
C. Self-learning and adaptive.  
D. Unconstrained conversational autonomy.  

**13. Why are the working scores in this module described as teaching values?**  
A. They were copied from a CSA table.  
B. They are fixed by MAESTRO.  
C. They are set to illustrate the method, and your organization must use its own evidence.  
D. They apply to every organization.  

**14. Which event should trigger a re-model of the threat model?**  
A. A change in the company logo.  
B. A new employee joining the team.  
C. A change in office layout.  
D. Adding a new tool server or a new skill.  

**15. What does a cross-layer chain give you that a layer-by-layer list does not?**  
A. A shorter document.  
B. The route between threats, so you can find the earliest cheap break and the choke points.  
C. A guarantee that the system is secure.  
D. A replacement for testing.  

## Answer key

1. D: MAESTRO is a threat modeling framework for agentic AI from the Cloud Security Alliance.
2. C: Layer 6 cuts across all the other layers.
3. B: Instructions and data share a channel, and a flaw in text handling can become an action.
4. B: Both are models that do reasoning or encoding, so Layer 1.
5. C: Vector stores and RAG pipelines are Data Operations.
6. B: Seams are where assumptions about checking often go wrong.
7. B: The lists are a landscape to adapt, not a closed catalog.
8. C: It structures the model. Other frameworks supply evidence, controls, and governance.
9. A: Earlier breaks stop the chain before any action is taken.
10. D: Policy enforcement (Layer 3) and identity (Layer 6) are the clearest choke points.
11. C: This matches the known gap for incorrect output (R-02).
12. B: One agent creates tickets, with approval of designated actions.
13. C: Scores should reflect your exposure, controls, and evidence.
14. D: New tools, skills, data sources, agents, or intake channels change the attack surface.
15. B: Chains show how a threat in one layer travels to another.

## Reflection

1. Which layer is least well understood in your organization today, and who would you ask to fix that?
2. Where in your own AI systems would a cross-layer chain be hardest to detect?
3. How would you decide whether a new tool or skill needs a full re-model or a small update?
4. What would make a threat model in your organization stop being used after six months?

## Key terms

* **MAESTRO:** A threat modeling framework for agentic AI from the Cloud Security Alliance (Multi-Agent Environment, Security, Threat, Risk, and Outcome).
* **Layer:** One of seven parts of the MAESTRO reference architecture, from Foundation Models to Agent Ecosystem.
* **Vertical layer:** A layer that cuts across all others. In MAESTRO this is Security and Compliance.
* **Decomposition:** Breaking a system into components with zone, layer, and phase.
* **Layer-specific threat:** A threat that belongs to one layer's list.
* **Cross-layer threat:** A threat that starts in one layer and moves into another.
* **Seam:** A point where output from one layer becomes input to another.
* **Cross-layer chain:** An ordered set of steps across layers that reaches an objective.
* **Choke point:** A layer or control where several chains pass, so one fix protects many paths.
* **Break point:** A step in a chain where a control can stop it. The earliest is usually the cheapest.
* **Working score:** Likelihood times impact, used to rank threats in a model.
* **Agent architecture pattern:** A type of agent design, such as single-agent or hierarchical.
* **Human-in-the-loop:** A design where a person approves or guides actions.
* **Checker out of the loop:** A failure where the person or system meant to check an action does not see the real action.
* **Red teaming category:** One of twelve test areas reported from the CSA and OWASP Agentic AI Red Teaming Guide.
* **Candidate test:** A test proposed to close a gap in the current plan.
* **Re-model trigger:** An event that requires the threat model to be reviewed.
* **Threat model document:** The record of decomposition, threats, chains, mitigations, tests, and monitoring.

## Further reading and authoritative resources

1. CSA, "Agentic AI Threat Modeling Framework: MAESTRO" (Ken Huang, 6 February 2025): https://cloudsecurityalliance.org/articles/agentic-ai-threat-modeling-framework-maestro
2. CSA, "Threat Modeling Google's A2A Protocol with the MAESTRO Framework" (30 April 2025), a worked example: https://cloudsecurityalliance.org/articles/threat-modeling-google-s-a2a-protocol-with-the-maestro-framework
3. CSA, open letter on agentic security and MAESTRO (15 October 2026), which lists the twelve red teaming categories: https://cloudsecurityalliance.org/articles/i-love-google-s-agentic-ai-security-roadmap-adding-maestro-will-make-it-more-powerful-an-open-letter-to-google
4. OWASP GenAI Security Project, including the Multi-Agentic System Threat Modelling Guide and the Agentic AI Red Teaming Guide: https://genai.owasp.org/
5. Community MAESTRO playbook (not an official CSA or OWASP release): https://agentic-threat-modeling.github.io/MAESTRO/
6. MITRE ATLAS: https://atlas.mitre.org/
7. STRIDE, Microsoft Learn: https://learn.microsoft.com/en-us/training/modules/tm-use-a-framework-to-identify-threats-and-find-ways-to-reduce-or-eliminate-risk/1b-threat-modeling-framework
8. PASTA, University of Wisconsin software security course chapter: https://research.cs.wisc.edu/mist/SoftwareSecurityCourse/Chapters/08-PASTA-Threat-Modeling.pdf
9. LINDDUN privacy threat modeling: https://linddun.org/
10. LINDDUN-based privacy threat modeling framework for GenAI (arXiv, March 2026): https://arxiv.org/abs/2603.06051
11. OCTAVE, Software Engineering Institute: https://www.sei.cmu.edu/our-work/octave
12. MDN overview of STRIDE and LINDDUN: https://developer.mozilla.org/en-US/docs/Web/Security/Threat_modeling/Frameworks

## Framework and data notes

* The seven layers, layer-by-layer threat category names, cross-layer threat types, six-step method, principles, and eight architecture patterns come from the CSA article dated 6 February 2025. The text here is paraphrased. Retrieved 23 December 2026.
* The twelve red teaming category names are as reported in the CSA article dated 15 October 2026. The Red Teaming Guide itself was not reviewed for this module.
* The 25 threats, their scores, the component-to-layer placement, the four chains, the seam table, the threat-to-control map, and the re-model triggers are teaching material written for this course. They are not part of MAESTRO.
* Mappings to the register, ATLAS, and Module 04 tests are teaching mappings. They are not official MAESTRO, ATLAS, OWASP, or NIST mappings.
* The STRIDE descriptions follow Microsoft Learn. The PASTA stages and LINDDUN threat types are summarized from the linked sources. The "typical limit for agentic AI" column, the STRIDE labels on the 25 threats, and the STRIDE examples are our own teaching material.
* Statements about adoption of MAESTRO come from the author's articles on the CSA site and are the author's claims.
