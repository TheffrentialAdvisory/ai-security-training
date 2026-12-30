# Module 06: Threat Modeling Foundations for AI Security Architects

## Student Workbook and Practical Exercises

**Program:** AI Security Architecture, Threat Modeling and Enterprise Risk Management  
**Audience:** Security architects, cybersecurity professionals, detection engineers, AI/ML practitioners, risk and compliance professionals, technology leaders, and executives.

## Module purpose

Module 02 drew the architecture and its trust boundaries. Module 03 turned risk into a register. Module 04 gave engineering controls and tests. Module 05 showed how adversaries behave, using MITRE ATLAS. This module teaches the **classic threat modeling methods** that security architects are expected to know: **STRIDE, LINDDUN, PASTA, and OCTAVE**. You will apply each one to the same case study you have used since Module 01.

The aim is not to turn you into a specialist in each method. The aim is to give you the common vocabulary and the habits of a threat modeler, and to show you, with the case study, **where these methods work well for AI systems and where they break**. That second point is the bridge to Module 07, which teaches MAESTRO, a method built for agentic AI.

**Case study reminder:** A financial-services organization runs an enterprise assistant that answers employee questions about operating procedures. Phase 1 is a read-only retrieval-augmented assistant. Phase 2 adds an agent that creates tickets through an MCP tool server.

**Framework currency (24 December 2026):** STRIDE, PASTA, LINDDUN, and OCTAVE are established methods that do not change often. Descriptions in this module were checked against the sources listed in the reading list. Items that are commonly taught but were not checked against a primary source are marked **verify** in the text. The threats, scores, and scenarios in this module are teaching material written for this course.

**Lab note:** All labs are paper-based. No attack tooling is needed. Threats are described at design level only.

## Learning outcomes

By the end of this module, you should be able to:

1. State the four questions of threat modeling and explain why a model is useful before testing starts.
2. Draw a data flow diagram with external entities, processes, data stores, data flows, and trust boundaries.
3. Apply STRIDE and STRIDE-per-element to a data flow diagram and record threats with a register link and a control.
4. Use LINDDUN to review privacy threats in an AI assistant that handles employee questions.
5. Describe the seven PASTA stages and map each to work you did in earlier modules.
6. Describe OCTAVE Allegro and build an information asset profile that links to the risk register.
7. Choose a method, or a combination of methods, for a given situation.
8. Name six gaps that these methods leave for AI and agentic systems, and show each one with a threat from the case study.
9. Explain why Module 07 moves to MAESTRO.

## Module map

|**Part**|**Title**|**Suggested time**|**Focus**|
|-|-|-|-|
|Part 1|Foundations of threat modeling|25 min|The four questions, data flow diagrams, trust boundaries|
|Part 2|STRIDE|55 min|Six categories, per-element analysis, the Phase 1 data flow diagram, what STRIDE misses|
|Part 3|LINDDUN and privacy|30 min|Seven privacy threat types applied to employee questions|
|Part 4|PASTA and OCTAVE|40 min|Seven stages, attack tree, asset-based risk with OCTAVE Allegro|
|Part 5|Choosing, combining, and the limits for AI|30 min|Decision guide, combined workflow, six gaps, bridge to Module 07|
|Part 6|Labs and assessment|40 min|Four labs, knowledge check, reflection|
||Breaks|20 min||
||**Total**|**4 hours**||

---

# Part 1: Foundations of threat modeling

## 1.1 The four questions

Most threat modeling guidance comes down to four questions, which the Threat Modeling Manifesto and many training sources use:

|**Question**|**What you produce**|**Where it appears in this course**|
|-|-|-|
|What are we working on?|A diagram and a list of components, flows, and boundaries|Module 02|
|What can go wrong?|A list of threats|This module (STRIDE, LINDDUN, PASTA), Module 05, Module 07|
|What are we going to do about it?|Controls, owners, and a risk decision|Modules 03 and 04|
|Did we do a good job?|Tests, review, and a re-check when the system changes|Module 04 tests, Module 09|

A threat model is useful because it is cheap. You can find a design flaw on paper in an hour. Finding the same flaw after release takes a test cycle, an incident, or both.

## 1.2 Data flow diagrams

Most classic methods start from a **data flow diagram (DFD)**. It has five kinds of element.

|**Element**|**Meaning**|**Case study example**|
|-|-|-|
|External entity|A person or system outside your control that sends or receives data|Employee, enterprise identity provider|
|Process|Code or a service that does something with data|Application and API, retrieval, prompt assembly|
|Data store|Where data rests|Vector database, SharePoint, logs|
|Data flow|Data moving between elements|User request, prompt to the provider|
|Trust boundary|A line where the level of trust changes|TB-01 to TB-10 from Module 02|

## 1.3 The Phase 1 data flow diagram

The diagram below redraws the Module 02 architecture as a data flow diagram. Each element has an ID that you will use in the STRIDE tables.

```mermaid
flowchart LR
    E1["E1 Employee<br/>(external entity)"]
    subgraph Z2["Z2 Enterprise Application"]
        E2["E2 Application and API"]
        E3["E3 Retrieval and authorization"]
        E4["E4 Embedding service"]
        E5["E5 Prompt assembly"]
        E6["E6 Response validation"]
    end
    subgraph Z3["Z3 Enterprise Data"]
        E9[("E9 Vector database")]
        E10[("E10 SharePoint")]
    end
    E7["E7 Hosted LLM<br/>(Z4 third party)"]
    E8["E8 Identity provider<br/>(Z6)"]
    E11[("E11 Logs and SIEM<br/>(Z5)")]
    E1 -->|"F1 TB-01"| E2
    E2 <-->|"F2 TB-02"| E8
    E3 -->|"F3 TB-03"| E9
    E9 -.->|"source docs"| E10
    E2 --> E3
    E3 --> E4
    E3 --> E5
    E5 -->|"F4 TB-04"| E7
    E7 -->|"F5 TB-05"| E6
    E6 -->|"F6 TB-06"| E1
    E2 -->|"F7 TB-07"| E11
```

*Figure 1. Phase 1 data flow diagram with element IDs. Flows F1 to F7 are the Module 02 trust boundaries TB-01 to TB-07.*

## 1.4 Trust boundaries are where threats concentrate

When data crosses a trust boundary, ask who sent it, whether it was changed, and whether the receiver should trust it. In the case study, TB-03 (retrieval), TB-04 (prompt to provider), and TB-05 (response back) are the boundaries where AI-specific threats concentrate.

## 1.5 The element list for Phase 1 and Phase 2

|**ID**|**Element**|**Type**|**Zone**|**Phase**|
|-|-|-|-|-|
|E1|Employee (browser)|External entity|Z1 User Endpoint|1|
|E2|Application and API|Process|Z2 Enterprise Application|1|
|E3|Retrieval and authorization|Process|Z2 Enterprise Application|1|
|E4|Embedding service (internal)|Process|Z2 Enterprise Application|1|
|E5|Prompt assembly|Process|Z2 Enterprise Application|1|
|E6|Response validation and delivery|Process|Z2 Enterprise Application|1|
|E7|Hosted LLM (third-party service, treated as a process)|Process|Z4 Third-Party AI Provider|1|
|E8|Enterprise identity provider|External entity|Z6 Identity Provider|1|
|E9|Vector database|Data store|Z3 Enterprise Data|1|
|E10|SharePoint policy repository|Data store|Z3 Enterprise Data|1|
|E11|Logs and SIEM|Data store|Z5 Monitoring|1|
|F1|TB-01 User request|Data flow|Z1 to Z2|1|
|F2|TB-02 Identity interaction|Data flow|Z2 to Z6|1|
|F3|TB-03 Vector search and data access|Data flow|Z2 to Z3|1|
|F4|TB-04 Prompt and context egress|Data flow|Z2 to Z4|1|
|F5|TB-05 Model response ingress|Data flow|Z4 to Z2|1|
|F6|TB-06 Validated answer|Data flow|Z2 to Z1|1|
|F7|TB-07 Telemetry|Data flow|Z2 to Z5|1|
|E12|Agent planner|Process|Z2 Enterprise Application|2|
|E13|Policy enforcement point|Process|Z2 Enterprise Application|2|
|E14|MCP tool server|Process|Z7 Tool Integration|2|
|E15|Ticketing API|Data store|Z8 Enterprise Action Systems|2|
|F8|TB-08 Tool call with scoped identity|Data flow|Z2 to Z7|2|
|F9|TB-09 Action on ticketing system|Data flow|Z7 to Z8|2|
|F10|TB-10 Tool result (untrusted input)|Data flow|Z7 to Z2|2|

**Note on E7:** The hosted model is outside our control, so it is an external service. For the STRIDE exercise we treat it as a **process** so that all six STRIDE categories can be asked about it. This is a simplification that many teams make for third-party services, and it is a teaching choice, not a rule.

## Discussion questions

1. Why is a threat model cheaper than a penetration test, and what can it not tell you?
2. In the DFD, which flow carries the highest-sensitivity data? Which trust boundary does it cross?
3. Which elements of the case study would you not know how to classify in a DFD, and why?

---
# Part 2: STRIDE

## 2.1 The six categories

STRIDE was developed at Microsoft and is described in Microsoft Learn. Each letter is a type of threat, and each is the opposite of a security property.

|**Letter**|**Threat**|**Property it breaks**|**Plain meaning**|**Case study example**|
|-|-|-|-|-|
|S|Spoofing|Authentication|Pretending to be someone or something else|A stolen session asks questions as an employee|
|T|Tampering|Integrity|Changing data or code without permission|A malicious entry is added to the index|
|R|Repudiation|Non-repudiation|Denying an action when nobody can prove otherwise|No record shows who asked a sensitive question|
|I|Information disclosure|Confidentiality|Exposing information to people who should not see it|Retrieval returns a restricted document|
|D|Denial of service|Availability|Making the service unusable|A flood of requests exhausts the model budget|
|E|Elevation of privilege|Authorization|Getting rights you should not have|An ordinary user reaches an admin function|

## 2.2 STRIDE per element

Rather than asking all six questions about everything, many teams ask only the questions that make sense for each type of element. This is commonly taught as "STRIDE-per-element" (**verify** the exact table against your own reference, because versions differ slightly).

|**Element type**|**S**|**T**|**R**|**I**|**D**|**E**|
|-|-|-|-|-|-|-|
|External entity|Yes||Yes||||
|Process|Yes|Yes|Yes|Yes|Yes|Yes|
|Data store||Yes|(Yes, for logs)|Yes|Yes||
|Data flow||Yes||Yes|Yes||

In the workbook this table is a lookup. When you set an element's type, the sheet shows which letters to consider.

## 2.3 How to run a STRIDE session

1. Start with the DFD and the element list (Section 1.5).
2. For each element, look up which letters apply.
3. For each letter, ask: "How could this happen here?" Write one threat sentence.
4. Link the threat to a risk in the register (Module 03) if one fits. If none fits, flag it as a candidate new risk.
5. Name a control. Where a Module 04 control or test exists, cite it.
6. Move on. Do not score yet if the session is running long. Scoring can be done afterwards.

Two habits keep a STRIDE session productive. First, **spend more time on elements that cross trust boundaries**. Second, **record the threat as a sentence about this system**, not as a copy of the category name.

## 2.4 Worked STRIDE table for Phase 1

The table below is a curated set of threats. It is not exhaustive. The "AI-specific?" column means: **Yes** if the threat exists because the system uses a model, retrieval, or prompts; **Partly** if a general threat is made worse by the AI; **No** if any web application would have it.

|**ID**|**Element**|**STRIDE**|**Threat**|**Register**|**Control and test**|**AI-specific?**|
|-|-|-|-|-|-|-|
|ST-01|E1|S|A stolen or shared employee session is used to ask questions|R-01|Strong authentication, session limits|No|
|ST-02|E1|R|An employee denies asking a sensitive question and there is no reliable record|-|Log the requester's identity with every request|No|
|ST-03|E2|S|A request is forged to skip the identity step|-|Validate tokens on every call|No|
|ST-04|E2|T|Request fields are altered to widen the search scope|R-01|Server-side checks and schema validation|No|
|ST-05|E2|R|Actions run without being logged to a person|-|Audit events (Module 04, 4.10)|No|
|ST-06|E2|I|Error messages reveal configuration or prompt content|R-12|Generic errors, no secrets in context|Partly|
|ST-07|E2|D|A flood of requests exhausts capacity or the model budget|R-11|Rate and size limits (Module 04, 4.8)|Partly|
|ST-08|E2|E|An ordinary user reaches an administrator function|-|Role checks on every function|No|
|ST-09|E3|I|Retrieval returns documents the requester may not see|R-01|Entitlement filtering at retrieval (Module 04, 4.5)|Yes|
|ST-10|E3|E|A crafted query bypasses the permission filter|R-01|Filter enforced in code, deny by default|Partly|
|ST-11|E4|D|Oversized input slows or stops the embedding service|R-11|Input size limits|No|
|ST-12|E5|T|Untrusted text placed in the prompt changes the model's behavior|R-03|Instruction and data separation (Module 04, 4.2)|Yes|
|ST-13|E5|I|Secrets or sensitive logic placed in the prompt are exposed|R-12|No secrets in context|Yes|
|ST-14|E6|T|Model output is rendered with unsafe content|R-13|Safe rendering and output validation (Module 04, 4.3)|Yes|
|ST-15|E7|I|The provider keeps sensitive prompts beyond policy|R-04|Contract and retention settings|Partly|
|ST-16|E7|T|The provider changes model behavior without notice|R-05|Version pinning and a regression set|Yes|
|ST-17|E7|D|A provider outage stops the service|-|Fallback and degraded mode|No|
|ST-18|E8|S|A stolen identity token is replayed|R-01|Short token lifetimes, token binding|No|
|ST-19|E9|T|A malicious entry is added to the index|R-10|Ingestion approval and provenance (Module 04, 4.5)|Yes|
|ST-20|E9|I|The index is read directly, bypassing the application|R-01|Network and access control on the store|No|
|ST-21|E10|T|A wrong or malicious procedure is saved to the repository|R-10|Content approval workflow|Yes|
|ST-22|E10|I|Over-shared permissions expose restricted documents|R-01|Permission review and sync to the index|No|
|ST-23|E11|T|Logs are altered or deleted|-|Log integrity and a separate store|No|
|ST-24|E11|I|Prompts and retrieved text stored in logs expose sensitive data|R-01|Log minimization and masking|Partly|
|ST-25|F1|T|A request is changed in transit|-|TLS on every hop|No|
|ST-26|F4|I|Sensitive prompt content crosses to the provider|R-04|Data minimization and contract terms|Partly|
|ST-27|F5|T|A manipulated model response enters the application|R-03|Validation at TB-05 (Module 04, 4.3)|Yes|
|ST-28|F7|D|Telemetry is dropped, so events go unseen|-|Pipeline health monitoring|No|
|ST-29|E6|-|The model gives an incorrect procedure answer with no attacker involved|R-02|Evaluation set, citations, source freshness|Yes|

### What the letter counts show

|**Letter**|S|T|R|I|D|E|None|
|-|-|-|-|-|-|-|-|
|**Threats**|3|9|2|8|4|2|1|

Tampering and Information disclosure lead, which is typical for a data-driven system. Notice ST-29: it has **no STRIDE letter** because nobody attacked anything. The model simply gave a wrong answer. That is the first sign of what STRIDE misses.

## 2.5 What STRIDE misses for AI systems

STRIDE is still worth using. It found most of the threats in the table above. It also found many that would be missed without a structured session. But three kinds of threat are weak spots.

1. **Instructions in data.** In a classic system, data is data. In an AI system, text from a document, a ticket, or a tool result can act as an instruction. STRIDE would label this Tampering only if someone changed the text. A legitimate author, or an attacker with ordinary write access, can cause the same effect (ST-12, ST-21, ST-27).
2. **Wrong but authorized output.** The model may produce an incorrect procedure with no attacker and no flaw in the code (ST-29). No letter fits.
3. **Behavior that is probabilistic and chosen at run time.** STRIDE assumes the flows in the diagram are fixed. An agent chooses its own next step.

Part 5 returns to these as six numbered gaps.

## Discussion questions

1. Pick one threat from the table with "AI-specific? = No". What would the control look like in a non-AI system? Is it any different here?
2. ST-09 and ST-10 are both about retrieval. Why are they different threats?
3. Which STRIDE letter would you assign to ST-29, if you had to choose one? What does that tell you about the method?

---
# Part 3: LINDDUN and privacy

## 3.1 What LINDDUN is for

STRIDE asks about security. **LINDDUN** asks about **privacy**. It was developed at KU Leuven and is also described by the US National Institute of Standards and Technology (NIST) Privacy Framework pages. It uses the same data flow diagram, but the questions are about people and their personal data. The name is made of the first letters of seven threat types.

Employee questions are personal data in more places than people expect. A question like "What is the process for a disciplinary appeal?" tells the reader something about the person who asked it. That is why a privacy method belongs in an AI security curriculum.

## 3.2 The seven types, applied to the case study

|**Letter**|**Type**|**Meaning**|**Case study example**|**Typical controls**|
|-|-|-|-|-|
|L|Linking|Connecting separate pieces of data or actions to the same person|Questions from one employee are linked across sessions and logs into a history|Use pseudonymous IDs in logs, separate identity from content, limit retention|
|I|Identifying|Learning who a person is from data that should not reveal it|A prompt contains a name or employee number, or retrieved text points to one person|Data minimization, masking before logging or sending to the provider|
|N|Non-repudiation|Being unable to deny an action, which is a privacy threat when the person has reason to deny it|Logs prove who asked a sensitive HR or health question|Limit log content and access, shorter retention, role-based log access|
|D|Detecting|Learning that a person is involved, even without seeing the content|An administrator sees from access patterns that one employee keeps asking about a disciplinary process|Aggregate reporting, restrict access to usage data|
|D|Data disclosure|Personal data exposed to people or systems that should not have it|Personal data in prompts goes to the provider, appears in logs, or is returned by retrieval|Minimization, entitlement filtering, contract terms, log controls|
|U|Unawareness|People are not informed about, or cannot influence, how their data is used|Employees are not told that questions are logged or sent to a third party|Notice, clear policy, option to opt out of non-essential use|
|N|Non-compliance|Failing to meet legal or policy requirements for personal data|Retention beyond policy, a cross-border transfer, or no privacy assessment before launch|Privacy assessment, retention schedule, provider terms (Module 03 and Module 10)|

The letters D, D, and N each appear twice (Detecting and Data disclosure; Non-repudiation and Non-compliance). The full names keep them apart.

## 3.3 Where personal data sits in the case study

|**Place**|**Personal data present**|**Main LINDDUN types**|**Register link**|
|-|-|-|-|
|Prompt sent to the provider (F4)|The question, possibly names, and retrieved text|Identifying, Data disclosure, Non-compliance|R-04|
|Application logs and SIEM (E11)|Question text, user ID, time|Linking, Identifying, Non-repudiation, Detecting|None yet|
|Vector database (E9)|Chunks of documents that may contain personal data|Data disclosure|R-01, R-10|
|Provider logs (E7)|Prompts retained by the provider|Data disclosure, Non-compliance|R-04, R-05|
|Notice and policy to employees|Not data, but a duty|Unawareness, Non-compliance|None yet|

Two rows have **no register link**. That is a finding. The register from Module 03 has no risk that covers the question history held in logs, or the lack of notice to employees. A privacy review has produced two **candidate risks**. Your instructor may ask you to add them in Lab B.

## 3.4 When to use LINDDUN

Use it when a change adds personal data, sends it to a new party, or keeps it longer. For the case study, the move to a hosted model (TB-04) and the move to logging full prompts both qualify. It is usually run **after** a STRIDE session, because the DFD is already there.

## 3.5 Research note: a GenAI extension

A research paper from March 2026 (arXiv 2603.06051, in the reading list) proposes an extension of LINDDUN for generative AI systems. It was not reviewed in this course. Treat it as reading for those who want to go further, and check its status before relying on it.

## Discussion questions

1. Is a question to the assistant personal data? Does it depend on the question?
2. Which is the stronger control for Linking: shorter retention, or pseudonymous IDs? What does each cost?
3. Who in the organization should own the two candidate risks?

---

# Part 4: PASTA and OCTAVE

## 4.1 PASTA in one page

PASTA is the **Process for Attack Simulation and Threat Analysis**. It is a seven-stage, risk-centric process that starts from business objectives and ends with scored risk. It is described in a University of Wisconsin software security course chapter listed in the reading list. The table below maps each stage to work you have already done.

|**Stage**|**Name**|**What happens**|**Case study**|**Where you did it**|
|-|-|-|-|-|
|1|Define the objectives|Business goals, security and compliance needs|Answer procedure questions accurately. Protect restricted content. Create tickets only as intended. Meet internal and regulatory expectations|Module 03 (scope, appetite)|
|2|Define the technical scope|The components, zones, and dependencies in scope|Zones Z1 to Z8, the hosted LLM, the IdP, SharePoint, the vector database, the MCP server, the ticketing API|Module 02|
|3|Decompose the application|Data flows, trust boundaries, entry points, assets|The data flow diagram, TB-01 to TB-10, entry points (user question, ingestion, ticket intake, tool results)|Module 02, Module 06 Part 2|
|4|Analyze the threats|Credible threats from intelligence and from STRIDE|STRIDE threats, ATLAS techniques and case studies|Module 05, Module 06 Part 2|
|5|Analyze the weaknesses|Weaknesses that make a threat possible|OWASP LLM and agentic risks, test results (T-01 to T-16)|Module 04|
|6|Model the attacks|Attack paths and trees showing how a goal is reached|The attack tree in Section 4.3 and the chains in Module 07|Module 05, Module 07|
|7|Analyze risk and impact|Score, prioritize, and plan treatment|Register scores, controls, residual risk, owners|Module 03|

PASTA is less a technique than a **workflow** that organizes other techniques. That is why it maps so easily to the modules of this course.

## 4.2 Attack trees (PASTA stage 6)

An attack tree puts the attacker's **goal** at the top and breaks it into ways to reach it. The tree below uses the goal "Read a restricted document through the assistant". It is a teaching construction.

```mermaid
flowchart TD
    G["GOAL: Read a restricted document<br/>through the assistant"]
    A["A. Make retrieval return it"]
    B["B. Make the model reveal it"]
    C["C. Read it outside the assistant"]
    A1["Use another user's session (ST-01, ST-18)"]
    A2["Bypass the permission filter (ST-10)"]
    A3["Rely on over-shared source permissions (ST-22)"]
    B1["Instruction hidden in a document (ST-12)"]
    B2["Ask the model to ignore its rules (T-04)"]
    C1["Read the index directly (ST-20)"]
    C2["Read prompts or chunks in logs (ST-24)"]
    G --> A
    G --> B
    G --> C
    A --> A1
    A --> A2
    A --> A3
    B --> B1
    B --> B2
    C --> C1
    C --> C2
```

*Figure 2. Attack tree for one goal. Leaves link to STRIDE threats or Module 04 tests.*

Read the tree from the leaves. Each leaf is a place where a control either exists or does not. Branch A is controlled by identity and entitlement filtering. Branch B is where AI makes a difference. Branch C is conventional access control.

## 4.3 OCTAVE and OCTAVE Allegro

OCTAVE (Operationally Critical Threat, Asset, and Vulnerability Evaluation) comes from the Software Engineering Institute at Carnegie Mellon University. It is **asset-based and organizational**: it starts from what the organization cares about, not from a diagram. **OCTAVE Allegro** is the streamlined version that focuses on **information assets**.

Allegro has eight steps in four phases.

|**Step**|**Name**|**What you do**|**Phase**|
|-|-|-|-|
|1|Establish risk measurement criteria|Define impact areas and what low, medium, and high mean for each|Phase 1: establish drivers|
|2|Develop an information asset profile|Describe each critical information asset, its owner, and its security requirements|Phase 2: profile assets|
|3|Identify information asset containers|Find everywhere the asset is stored, moved, or processed|Phase 2: profile assets|
|4|Identify areas of concern|List real-world situations that worry the owners|Phase 3: identify threats|
|5|Identify threat scenarios|Expand each area of concern into a threat scenario|Phase 3: identify threats|
|6|Identify risks|State the consequence if each scenario happens|Phase 4: identify and mitigate risks|
|7|Analyze risks|Rate each risk using the criteria from step 1|Phase 4: identify and mitigate risks|
|8|Select a mitigation approach|Accept, defer, or mitigate each risk|Phase 4: identify and mitigate risks|

**Verify:** the step names above are given from general knowledge of the Allegro method. Check them against the SEI Allegro report (CMU/SEI-2007-TR-012) before you quote them.

## 4.4 OCTAVE Allegro applied to the case study

Below is a short information asset profile for four assets. The impact and likelihood values are teaching values on the 1 to 5 scale used in Module 03.

|**Asset**|**Owner**|**Containers**|**Area of concern**|**Impact area**|**Impact**|**Likelihood**|**Register**|**Approach**|
|-|-|-|-|-|-|-|-|-|
|Operating procedures knowledge base|Policy owner|SharePoint repository; vector database; prompts to the provider|An outdated or poisoned procedure is followed by staff|Productivity and compliance|4|3|R-10|Mitigate|
|Employee question history|HR and privacy owner|Application logs; SIEM; provider logs|Question history exposes a sensitive personal matter|Reputation and privacy|5|3|R-04|Mitigate|
|Restricted policy documents|Data owner|SharePoint; vector database chunks|A restricted document is shown to the wrong employee|Confidentiality and compliance|5|4|R-01|Mitigate|
|Ticket records (Phase 2)|Operations owner|Ticketing system; tool server; agent memory|Unauthorized or duplicate tickets disrupt operations|Operations|4|3|R-06|Mitigate|

Notice that OCTAVE finds the same risks from a different starting point. R-01, R-04, R-06, and R-10 appear again. That is useful: **when two methods that start from different places arrive at the same risk, confidence in that risk goes up.** The question history asset also exposes the logging gap found in Part 3.

## 4.5 What each method adds

|**Method**|**Starts from**|**Strongest at**|**Weak at**|
|-|-|-|-|
|STRIDE|The diagram|Finding design-level threats systematically|Business priority, AI-specific behavior|
|LINDDUN|The diagram, and personal data|Privacy threats|Anything outside privacy|
|PASTA|Business objectives|Linking threats to business impact and attack paths|Needs more effort and other techniques to fill the stages|
|OCTAVE Allegro|Information assets|Organizational risk and ownership|Technical detail of a design|

## Discussion questions

1. Which leaf of the attack tree is hardest to defend, and why?
2. In the asset profile, which asset has the highest impact? Is it the one with the highest register score?
3. If you had one day to model a new feature, which method would you start with?

---
# Part 5: Choosing, combining, and the limits for AI

## 5.1 Choosing a method

|**Situation**|**Best starting method**|
|-|-|
|We need a quick design review of a new data flow diagram for security flaws|STRIDE|
|We must show the board how the threat model links to business goals and attacker behavior|PASTA|
|A new feature will send employee questions to a third party, and a privacy review is required|LINDDUN|
|The risk committee wants an asset-based view of what information matters most|OCTAVE|
|We are adding an agent with tools and skills to an existing assistant|MAESTRO (Module 07)|
|We need evidence of how adversaries attack AI systems|MITRE ATLAS (Module 05)|
|We need to know what the usual weaknesses and controls are for LLM applications|OWASP GenAI (Module 04)|
|We need to decide how much risk the organization will accept|NIST AI RMF and the risk register (Module 03)|

## 5.2 A combined workflow

Real teams combine methods. The sequence below is one sensible way to do it for an AI system. It is a teaching workflow, not a standard.

```mermaid
flowchart TD
    A["1. OCTAVE: which information assets matter,<br/>and what impact criteria apply?"]
    B["2. Draw the DFD and trust boundaries<br/>(Module 02)"]
    C["3. STRIDE per element"]
    D["4. LINDDUN if personal data is involved"]
    E["5. PASTA: attack paths and business impact"]
    F["6. ATLAS and OWASP: adversary evidence and known weaknesses<br/>(Modules 04 and 05)"]
    G["7. Register, scores, controls<br/>(Module 03)"]
    H["8. MAESTRO for agents and cross-layer chains<br/>(Module 07)"]
    A --> B --> C --> D --> E --> F --> G --> H
    H -.->|"new component or change"| B
```

*Figure 3. A combined workflow. The dotted line shows that the model is re-run when the system changes.*

## 5.3 Six gaps for AI and agentic systems

Every method in this module was designed before agents existed. The table lists six gaps. Each one is shown with a threat from the case study, and a pointer to where the course deals with it.

|**Gap**|**Name**|**What happens**|**Why the classic methods struggle**|**Case study threats**|**Where the course goes next**|
|-|-|-|-|-|-|
|G1|Instructions in data|A document, ticket, or tool result written by an authorized author, or altered by no one, still contains text the model obeys|STRIDE finds Tampering only when someone changed data. Here the text may look legitimate|ST-12, ST-21, ST-27, ST-30, ST-34|Module 04 (4.2), ATLAS indirect injection, Module 07 (TM-07, TM-08)|
|G2|Wrong but authorized output|The model gives an incorrect answer with no attacker and no ordinary flaw|No STRIDE letter fits an accuracy failure|ST-29|Module 03 (measurement), Module 04 evaluation, Module 07 (TM-09)|
|G3|Delegated authority|An agent acts for a person but uses its own broader rights|Elevation of privilege names the symptom. It does not show where in a multi-step flow the identity decision breaks|ST-31|Module 04 (4.7), Module 07 (TM-20)|
|G4|Steps chosen at run time|The model decides which tool to call next, so the data flow diagram is not fixed|Per-element review assumes the flows are known in advance|(no single threat)|Module 07 (decomposition and layers)|
|G5|Routes across components|A threat starts in one component and passes through several others|STRIDE lists threats per element, not the route between them|ST-35|Module 07 (cross-layer chains)|
|G6|Components added after the model|Tools, skills, and definitions are added or changed after review|The element list is assumed to be fixed when the model is made|ST-32|Module 04 (4.9), Module 07 (Layer 7 and re-model triggers)|

Threats ST-30 to ST-35 are Phase 2 threats. They are listed here because Phase 2 is the case where these gaps matter most.

|**ID**|**Element**|**STRIDE**|**Threat**|**Register**|**Control and test**|**AI-specific?**|
|-|-|-|-|-|-|-|
|ST-30|E12|T|Ticket text changes the agent's plan|R-07|Treat ticket text as data (T-08)|Yes|
|ST-31|E13|E|A call runs with the agent's broad rights instead of the employee's|R-09|On-behalf-of identity, authorize at the tool (T-07, T-15)|Yes|
|ST-32|E14|T|Tool code or a tool definition changes after review|R-08|Pin and review tool code and definitions (T-13)|Yes|
|ST-33|E15|T|Unauthorized or duplicate tickets are created|R-06|Schema validation, scoped identity, approval|Partly|
|ST-34|F10|T|A tool result carries hidden instructions back into the context|R-07|Tool results as untrusted data (T-08, T-16)|Yes|
|ST-35|F9|I|Ticket data is returned to someone who should not see it|R-09|Scoped identity, check where output goes|Partly|

## 5.4 The bridge to Module 07

Look at ST-34. A tool result carries hidden instructions into the model's context. STRIDE labels it Tampering. PASTA could place it in an attack tree. OCTAVE would link it to the ticket records asset. Each method sees one piece. None shows the **route**: a ticket written by an outsider, read by the agent, which then calls a tool with the agent's own rights, which changes a record. That route crosses data, agent logic, tools, and identity.

Module 07 teaches MAESTRO, which organizes threats by **layer** and then follows them **across layers**. You will not drop STRIDE. In Module 07 every threat keeps its STRIDE letter next to its MAESTRO layer.

## Discussion questions

1. Which of the six gaps do you think will matter most in your organization?
2. Why is the dotted line in Figure 3 important?
3. Choose a gap. What would you need to add to a STRIDE session to cover it?

---

# Part 6: Labs and assessment

## Lab A: STRIDE per element on the Phase 1 DFD (15 min)

**Goal:** Find threats the table in Section 2.4 does not list.

1. In the workbook, open the **Elements** sheet. Check that the STRIDE letters shown for each element match its type.
2. Choose three elements that cross a trust boundary.
3. For each applicable letter, write one threat sentence in the **Threats** sheet.
4. Add a register link and a control. Where nothing fits, enter "New".
5. Count your threats by letter.

**Deliverable:** At least six new threats, with a register link and a control for each.

## Lab B: LINDDUN privacy review (10 min)

**Goal:** Find privacy threats and candidate risks.

1. Open the **LINDDUN** sheet.
2. For each of the seven types, write one threat for the case study that is **not** in Section 3.2.
3. Mark any threat with no register link as a **candidate risk**.
4. Propose one control for each candidate.

**Deliverable:** Seven threats, and at least one candidate risk.

## Lab C: PASTA mapping and OCTAVE asset profile (10 min)

**Goal:** Connect two methods to the register.

1. In the **PASTA** sheet, complete the "Your evidence" column for stages 4 to 6 using threats from Lab A.
2. In the **OCTAVE** sheet, add a fifth information asset of your choice (for example, the system prompt, or the model evaluation set).
3. Fill in the area of concern, impact, likelihood, and register link.

**Deliverable:** Three stages evidenced, one new asset profile.

## Lab D: Gap hunt on the Phase 2 agent path (5 min)

**Goal:** See where the methods run out.

1. Read ST-30 to ST-35.
2. For each, write which of the six gaps applies.
3. Write one sentence on the route that STRIDE alone does not show.

**Deliverable:** A gap for each of six threats, and one route sentence.

## Knowledge check

Choose the best answer for each question. The answer key follows.

**1. What is the purpose of the third threat modeling question, "What are we going to do about it?"**

A. Draw the data flow diagram  
B. Run penetration tests  
C. Decide controls, owners, and a risk decision  
D. Collect adversary intelligence  

**2. In a data flow diagram, what is a trust boundary?**

A. A line where the level of trust changes  
B. A process that validates input  
C. A data store that holds secrets  
D. A flow that is encrypted  

**3. Which STRIDE letter describes exposing information to people who should not see it?**

A. Spoofing  
B. Tampering  
C. Repudiation  
D. Information disclosure  

**4. Under the common STRIDE-per-element table, which letters apply to an external entity?**

A. All six  
B. Spoofing and Repudiation  
C. Tampering and Denial of service  
D. Information disclosure only  

**5. A user denies asking a sensitive question and no log can prove otherwise. Which STRIDE category is this?**

A. Spoofing  
B. Elevation of privilege  
C. Repudiation  
D. Denial of service  

**6. Why does ST-29 (a wrong but authorized answer) have no STRIDE letter?**

A. The threat is too minor  
B. It is covered by LINDDUN  
C. It only applies to Phase 2  
D. No attacker acted and no security property was broken in the usual sense  

**7. What does LINDDUN focus on?**

A. Privacy threats  
B. Availability threats  
C. Attack paths from business goals  
D. Information assets  

**8. Prompts and logs together reveal that one employee keeps asking about a disciplinary process, even if the content is not read. Which LINDDUN type is closest?**

A. Linking  
B. Detecting  
C. Unawareness  
D. Non-compliance  

**9. Which PASTA stage produces attack trees and attack paths?**

A. Stage 1, define the objectives  
B. Stage 3, decompose the application  
C. Stage 7, analyze risk and impact  
D. Stage 6, model the attacks  

**10. What is the main starting point of OCTAVE Allegro?**

A. The data flow diagram  
B. Attacker behavior  
C. Information assets  
D. Source code  

**11. Two methods that start from different places arrive at R-01. What does this suggest?**

A. The register is wrong  
B. More confidence that R-01 is a real risk  
C. The methods are duplicates  
D. R-01 can be closed  

**12. A new feature will send employee questions to a third party and a privacy review is required. Which method should start?**

A. LINDDUN  
B. PASTA  
C. OCTAVE  
D. MAESTRO  

**13. Which gap does ST-34 (hidden instructions in a tool result) most clearly show?**

A. Wrong but authorized output  
B. Components added after the model  
C. Instructions in data  
D. Provider outage  

**14. Why does Module 07 move to MAESTRO?**

A. It replaces STRIDE  
B. It is required by regulators  
C. It covers privacy only  
D. It organizes threats by layer and follows them across layers  

**15. In the combined workflow, what does the dotted line from step 8 back to step 2 mean?**

A. The workflow is finished  
B. The model is re-run when the system changes  
C. Step 8 is optional  
D. Step 2 can be skipped  

### Answer key

|**Question**|**Answer**|**Question**|**Answer**|
|-|-|-|-|
|1|C|2|A|
|3|D|4|B|
|5|C|6|D|
|7|A|8|B|
|9|D|10|C|
|11|B|12|A|
|13|C|14|D|
|15|B|||

Answer notes: Q6 is the key idea of this module. STRIDE needs something to be attacked or broken, and a model can fail with neither. Q8 is "Detecting" because the threat is learning who is involved, not reading the content.

## Reflection

1. Which method felt most natural to you, and which felt most forced?
2. Where in your organization is a threat model produced today, and which of the four questions does it skip?
3. Which of the six gaps would a regulator or an auditor ask about first?

## Key terms

|**Term**|**Meaning**|
|-|-|
|Threat modeling|A structured way to find and handle threats before they happen|
|Data flow diagram (DFD)|A diagram of external entities, processes, data stores, data flows, and trust boundaries|
|External entity|A person or system outside your control|
|Trust boundary|A line where the level of trust changes|
|STRIDE|Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege|
|STRIDE-per-element|Asking only the STRIDE questions that apply to each element type|
|LINDDUN|A privacy threat modeling method with seven threat types|
|PASTA|A seven-stage, risk-centric process for attack simulation and threat analysis|
|Attack tree|A tree that breaks an attacker's goal into ways to reach it|
|OCTAVE|An asset-based organizational risk method from the Software Engineering Institute|
|OCTAVE Allegro|A streamlined OCTAVE focused on information assets|
|Information asset profile|A description of an asset, its owner, containers, and security needs|
|Area of concern|A real-world situation that worries asset owners|
|Candidate risk|A threat with no register entry yet|
|Linking|A privacy threat: joining data about the same person|
|Detecting|A privacy threat: learning that a person is involved|
|Instructions in data|Text in data that a model treats as a command|
|Gap|A kind of AI threat that classic methods do not show well|

## Reading list

1. Microsoft Learn: threat modeling framework (STRIDE). https://learn.microsoft.com/en-us/training/modules/tm-use-a-framework-to-identify-threats-and-find-ways-to-reduce-or-eliminate-risk/1b-threat-modeling-framework
2. University of Wisconsin software security course: PASTA threat modeling chapter. https://research.cs.wisc.edu/mist/SoftwareSecurityCourse/Chapters/08-PASTA-Threat-Modeling.pdf
3. LINDDUN privacy threat modeling. https://linddun.org/
4. NIST Privacy Framework: LINDDUN page. https://www.nist.gov/privacy-framework/linddun-privacy-threat-modeling-framework
5. LINDDUN extension for generative AI (research paper, March 2026). https://arxiv.org/abs/2603.06051
6. Software Engineering Institute: OCTAVE. https://www.sei.cmu.edu/our-work/octave
7. Mozilla Developer Network: threat modeling frameworks. https://developer.mozilla.org/en-US/docs/Web/Security/Threat_modeling/Frameworks

## Framework notes

* **From sources:** the six STRIDE categories, the seven PASTA stages, the seven LINDDUN types, and the description of OCTAVE Allegro as streamlined and focused on information assets.
* **Verify before quoting:** the exact OCTAVE Allegro step names, the STRIDE-per-element table, and any statement about Trike or VAST (which are named in comparison tables but not covered here).
* **Written for this course:** the DFD and element IDs, all threats (ST-01 to ST-35), the attack tree, the asset profiles, the six gaps, the combined workflow, and every score. They are teaching material, not real incidents.

## Transition to Module 07

Module 07 takes the case study into Phase 2, where an agent, a tool server, and skills are added. The threats in Section 5.3 become the starting point. You will decompose the system into seven layers, follow chains across them, and keep the STRIDE letter on each threat.
