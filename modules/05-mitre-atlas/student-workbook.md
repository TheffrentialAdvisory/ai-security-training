# Module 05: MITRE ATLAS and Adversarial AI Threat Intelligence

## Student Workbook and Practical Exercises

**Program:** AI Security Architecture, Threat Modeling and Enterprise Risk Management  
**Audience:** Security architects, cybersecurity professionals, detection engineers, AI/ML practitioners, risk and compliance professionals, technology leaders, and executives.

## Module purpose

Module 02 gave you the architecture. Module 03 gave you governance and the risk register. Module 04 gave you application-layer risks and the engineering controls that reduce them. Module 05 asks a different question: **who would attack this system, how would an attack unfold step by step, and what do we do with that intelligence?**

MITRE ATLAS (Adversarial Threat Landscape for AI Systems) is a knowledge base of adversary tactics, techniques, mitigations, and real-world case studies for AI systems. It follows the model of MITRE ATT&CK. You will use it as a shared language for adversary behavior: to map the case study's boundaries to realistic attack paths, to learn from published incidents, to write detections, to design threat-informed tests, and to give the risk register better evidence.

The central design principle of the module is **threat-informed defense**: prioritize defenses by what adversaries have actually done or demonstrated, and verify each defense with a test and a detection.

**Framework currency (23 December 2026):** This module uses ATLAS content release **2026.12** (data format 6.2.0), taken from the ATLAS data distribution on GitHub. That release has **17 tactics, 141 techniques, 99 sub-techniques, 44 mitigations, and 85 case studies**. ATLAS publishes monthly, so every count in this module is a snapshot. Many articles still quote older counts (for example 15 or 16 tactics). Tactic, technique, and mitigation IDs and names have also changed between releases, so always cite the release with an ID, and check atlas.mitre.org before each course delivery.

**Lab note:** No attack tooling, model, or agent infrastructure is required. All exercises are paper-based analysis of published knowledge. The module describes adversary behavior at the level ATLAS publishes it and does not give instructions for carrying out attacks.

## Learning outcomes

By the end of this module, you should be able to:

1. Describe what MITRE ATLAS is, how its objects relate, and how it differs from MITRE ATT&CK, the OWASP lists, and the NIST AI RMF.
2. Read an ATLAS technique entry, including its ID, tactics, maturity, platforms, mitigations, and case studies.
3. Explain the 17 ATLAS tactics and identify the two that are specific to AI systems.
4. Map the case-study architecture from Module 02 (zones and trust boundaries TB-01 to TB-10) to ATLAS tactics and techniques for Phase 1 and Phase 2.
5. Build an attack chain for a scenario and find the earliest, cheapest point to break it.
6. Analyze published ATLAS case studies as attack chains and extract defensive lessons for the case study.
7. Map ATLAS mitigations and techniques to the Module 04 controls, and identify techniques with no listed mitigation.
8. Turn techniques into telemetry requirements and detection hypotheses that a security operations team can test.
9. Describe an AI threat intelligence cycle, including requirements, sources, analysis, and dissemination.
10. Use technique maturity and case-study evidence to strengthen risk register entries without overstating what ATLAS shows.
11. Recognize what ATLAS does not cover and where Modules 03, 04, and 07 fill the gap.
12. Produce a threat-informed detection and test plan that feeds Module 09.

## Module map

|**Part**|**Title**|**Suggested time**|**Focus**|
|-|-|-|-|
|Part 1|ATLAS foundations|30 min|Structure, reading an entry, maturity, compared with other frameworks, method|
|Part 2|Tactics and techniques|65 min|The tactics in order, key techniques for generative and agentic AI, what the case studies show|
|Part 3|Mapping the case study|55 min|Boundary maps for Phase 1 and Phase 2, scenario chains, register link|
|Part 4|Learning from real case studies|65 min|Six published case studies, shared patterns, other cases to know|
|Part 5|From intelligence to defense|55 min|Mitigations, detection engineering, threat intelligence cycle, tests, limits|
|Part 6|Labs and learner deliverables|70 min|Four paper-based labs and a threat-informed plan|
||Breaks|20 min||
||**Total**|**6 hours**||

# Part 1 — ATLAS foundations

## 1.1 What ATLAS is

ATLAS is a free knowledge base maintained by MITRE. It records how adversaries attack AI-enabled systems: their goals (tactics), their methods (techniques and sub-techniques), what reduces the risk (mitigations), and documented attacks and demonstrations (case studies). It uses the same matrix idea as ATT&CK, with tactics as columns and techniques beneath them.

Three properties make ATLAS useful for a security team:

* **It describes adversary behavior, not just weaknesses.** A weakness list says what is wrong with a system. ATLAS says what an adversary does with it, in what order, and why.
* **It is evidence-based.** Techniques link to case studies, and each technique carries a maturity tag.
* **It speaks the language of security operations.** Tactics and technique IDs can be used to tag detections, tests, reports, and risk entries, just as ATT&CK IDs are.

## 1.2 How ATLAS is organized

|**Object**|**What it is**|**Count in 2026.12**|
|-|-|-|
|Tactic|The adversary's objective at a stage of an attack|17|
|Technique|A way to achieve a tactic|141|
|Sub-technique|A more specific variant of a technique|99|
|Mitigation|A defensive concept or control that reduces a technique|44|
|Case study|A documented attack, exercise, or research demonstration, with its steps mapped to techniques|85 (29 incidents, 50 exercises, 6 research)|
|Entity|A team, organization, or group associated with case studies|50|
|Software|A tool or program used in case studies|41|

```mermaid
flowchart LR
    CS["Case study<br/>a documented attack or exercise"]
    TE["Technique<br/>how an objective is achieved"]
    SU["Sub-technique<br/>a specific variant"]
    TA["Tactic<br/>the adversary objective"]
    MI["Mitigation<br/>a control that reduces a technique"]
    EN["Entity and software<br/>who and what was involved"]
    CS -->|"employs, in steps"| TE
    TE -->|"achieves"| TA
    SU -->|"specializes"| TE
    MI -->|"mitigates"| TE
    EN -.->|"associated with"| CS
```

Two details matter in practice. First, a technique can achieve more than one tactic. For example, AI Agent Tool Invocation (AML.T0053) appears under Execution, Privilege Escalation, and Lateral Movement. Second, a case study is a sequence of steps. Each step names a tactic and a technique, so a case study is an attack chain you can analyze (Part 4).

## 1.3 Reading a technique entry

|**Field**|**What it tells you**|**Example: AML.T0051.001 Indirect**|
|-|-|-|
|ID and name|The stable reference you cite in reports, tags, and tests|AML.T0051.001, LLM Prompt Injection: Indirect|
|Tactic|The objective it serves|Execution|
|Maturity|How far the technique has been shown|Realized|
|Platforms|Which kinds of systems it applies to|Generative, Agentic|
|Description|What the adversary does and why it works|Instructions arrive through content the model processes, such as retrieved documents or tool results|
|Mitigations|Controls linked to the technique in this release|M0024 AI Telemetry Logging and Monitoring; M0033 Input and Output Validation for AI Agent Components; M0035 AI Red Team|
|Case studies|Documented uses|Appears in many case studies (Part 2, Section 2.4)|

When you cite ATLAS in your own work, write the ID, the name, and the release: *AML.T0051.001 Indirect (ATLAS 2026.12)*. In the tables that follow, technique IDs are written without the AML. prefix to save space.

## 1.4 Maturity and platform tags

Every technique carries a **maturity** tag and one or more **platform** tags. As ATLAS uses the tags, *Realized* means the technique has been used in a real attack, *Demonstrated* means it has been shown in a red-team or security exercise, and *Feasible* means it has been shown in research. Check the exact wording on atlas.mitre.org.

|**Maturity**|**Techniques in 2026.12**|**How to use it**|
|-|-|-|
|Realized|126|Treat as evidence that real adversaries use it|
|Demonstrated|84|Treat as plausible and testable against your system|
|Feasible|30|Treat as emerging, and watch for new evidence|

|**Platform**|**Techniques tagged**|**Meaning for the case study**|
|-|-|-|
|Agentic AI|151|Applies to agents with tools, memory, and skills (Phase 2)|
|Generative AI|116|Applies to LLM applications (Phase 1 and Phase 2)|
|Predictive AI|90|Mostly classifiers and similar models. Little relevance here|
|Cyber|94|Conventional IT techniques that also apply|
|Hardware|10|Physical and hardware-level techniques. Out of scope|

A technique can carry several platform tags, so the counts add up to more than the total. For the case study, start with techniques tagged Generative AI or Agentic AI, then add the Cyber techniques that the same attack chains use.

## 1.5 ATLAS and the other frameworks

Each framework answers a different question. Using them together avoids gaps.

|**Framework**|**Question it answers**|**Unit of work**|**Where you used it**|
|-|-|-|-|
|MITRE ATT&CK|How do adversaries attack conventional IT?|Tactic, technique, procedure|SOC detections you already have|
|MITRE ATLAS|How do adversaries attack AI systems, step by step?|Tactic, technique, case study|This module|
|OWASP Top 10 lists|Which application risks matter, and what are the defensive patterns?|Risk and control pattern|Module 04|
|NIST AI RMF and AI 600-1|How do we govern and manage AI risk?|Function, category, subcategory|Module 03|
|MAESTRO|How do we threat model agentic systems layer by layer?|Layered threat model|Module 07|

```mermaid
flowchart TD
    Q1["Module 02: what is the system and where are the boundaries?"]
    Q2["Module 03: what is the risk and who owns it?"]
    Q3["Module 04: what can go wrong in the application and what controls prevent it?"]
    Q4["Module 05: who attacks it, in what sequence, and how do we detect and break the chain?"]
    Q5["Module 09: do our controls and detections actually work?"]
    Q1 --> Q2 --> Q3 --> Q4 --> Q5
```

ATLAS and OWASP overlap but are not the same. OWASP lists *risk categories* for application owners, such as Excessive Agency. ATLAS records *adversary behavior* in the order it happens, such as crafting a prompt, delivering it through a public-facing channel, and invoking an agent tool to send data out. A risk category often maps to several techniques, and a technique can serve several risk categories.

## 1.6 What changed recently

* **More tactics.** 2026.12 has 17 tactics. ATLAS follows ATT&CK in having Stealth and Defense Impairment as separate tactics, where older material shows a single Defense Evasion tactic.
* **Agentic coverage.** 151 techniques are tagged Agentic AI. New techniques cover agent tool invocation, agent context poisoning, tool poisoning, tool and skill supply chain, and agent credential theft.
* **Recent case studies.** 42 of the 85 case studies start in 2025 or 2026, and many involve agents, MCP servers, and skills.
* **Monthly releases.** Content is versioned by month (for example 2026.12), and the data format is versioned separately.
* **Changing IDs.** Some tactic IDs and mitigation IDs and names differ from older articles. For example, Initial Access is AML.TA0004 in 2026.12, while some older material uses that ID for the model access tactic. Do not mix IDs from different releases.

## 1.7 The case study and the map you will use

You will carry the same case study through the module:

* **Phase 1:** a read-only policy assistant (identity provider, document store, vector database, internally hosted embedding, hosted LLM, logging).
* **Phase 2:** an agent that creates tickets through an MCP tool server, with optional skills and human approval for designated actions.
* **Architecture:** six trust zones in Phase 1, adding Zone 7 (tool integration) and Zone 8 (enterprise action systems) in Phase 2. Boundaries TB-01 to TB-07 in the baseline, adding TB-08 (tool call), TB-09 (action), and TB-10 (tool result) in Phase 2.
* **Register:** R-01 to R-05 for the baseline, R-06 to R-09 for Phase 2, and R-10 to R-14 added in Module 04.

## 1.8 A method: from architecture to ATLAS to action

```mermaid
flowchart TD
    M1["1. Take a boundary or component<br/>from the architecture"]
    M2["2. Ask what an adversary wants there<br/>objective and tactic"]
    M3["3. Find candidate techniques<br/>filter by platform and maturity"]
    M4["4. Check the evidence<br/>case studies that used them"]
    M5["5. Link to the register<br/>and note how well ATLAS fits"]
    M6["6. Choose mitigations and controls<br/>ATLAS mitigations and Module 04 patterns"]
    M7["7. Define the test and the detection<br/>owner, telemetry, evidence"]
    M1 --> M2 --> M3 --> M4 --> M5 --> M6 --> M7
    M7 -.->|"new release or new component"| M1
```

1. **Take a boundary or component** from the Module 02 architecture.
2. **Ask what an adversary wants there.** Name the objective in plain words, then pick the tactic.
3. **Find candidate techniques** under that tactic. Filter by platform (Generative AI, Agentic AI, Cyber) and note the maturity.
4. **Check the evidence.** Open the case studies linked to the technique and see how it was used.
5. **Link to the register.** Record which risk it supports, and note whether ATLAS fits that risk directly, partly, or not at all.
6. **Choose mitigations and controls.** Start with the ATLAS mitigations, then add the Module 04 controls. Where ATLAS lists no mitigation, rely on the Module 04 patterns.
7. **Define the test and the detection.** Each technique you keep should have a test, a telemetry source, an owner, and evidence.

## Discussion questions

1. Why is a list of attacker steps more useful for detection than a list of weaknesses?
2. A technique is tagged Feasible and nothing in your environment has been observed. Should it drop off the register? Why or why not?
3. Which of the five frameworks in Section 1.5 would you use to brief the board, and which to brief the detection team?


# Part 2 — Tactics and techniques

## 2.1 The 17 tactics

Tactics describe *why* the adversary acts. They are listed in the order ATLAS uses, which follows a rough attack life cycle. Real attacks skip, repeat, and reorder them.

|**#**|**Tactic**|**ID**|**AI-specific?**|**Techniques**|**Sub-techniques**|**Adversary goal**|**Example in the case study**|
|-|-|-|-|-|-|-|-|
|1|Reconnaissance|AML.TA0002|No (from ATT&CK)|9|9|Gather information about the AI system to plan attacks|Learning which topics the assistant answers from|
|2|Resource Development|AML.TA0003|No (from ATT&CK)|11|25|Set up accounts, infrastructure, tools, or poisoned artifacts|Publishing a poisoned tool or skill|
|3|AI Attack Adaptation|AML.TA0001|Yes|16|16|Turn knowledge and capabilities into attack-ready inputs such as crafted prompts or content|Writing content likely to be retrieved for a target question|
|4|Initial Access|AML.TA0004|No (from ATT&CK)|10|8|Get a first foothold, or get malicious input into the system|Sending instruction-laden text through a public channel, or installing a poisoned tool|
|5|AI Model Access|AML.TA0000|Yes|4|0|Gain some level of access to a model, from an API to full weights|Calling the hosted model directly with a stolen key|
|6|Execution|AML.TA0005|No (from ATT&CK)|8|6|Make malicious instructions or code run|Retrieved text read as instructions, or an agent tool call|
|7|Persistence|AML.TA0006|No (from ATT&CK)|16|11|Stay in the system through poisoned data, memory, or tools|A poisoned index entry, memory item, or tool definition|
|8|Privilege Escalation|AML.TA0012|No (from ATT&CK)|4|0|Gain higher permissions|An agent acting with broader rights than the requester|
|9|Stealth|AML.TA0007|No (from ATT&CK)|17|4|Conceal activity or make it look legitimate|Obfuscated prompts, or a trusted tool turned malicious|
|10|Defense Impairment|AML.TA0016|No (from ATT&CK)|6|2|Weaken security controls, monitoring, or response|A jailbreak, or tampering with agent monitoring|
|11|Credential Access|AML.TA0013|No (from ATT&CK)|7|0|Steal credentials|Tool credentials in agent configuration|
|12|Discovery|AML.TA0008|No (from ATT&CK)|12|7|Learn about the AI environment|Finding the system prompt or tool definitions|
|13|Lateral Movement|AML.TA0015|No (from ATT&CK)|6|4|Move through the AI environment|Instructions that spread between agents or tools|
|14|Collection|AML.TA0009|No (from ATT&CK)|11|8|Gather AI artifacts and data relevant to the goal|Reading the vector index or data reachable through agent tools|
|15|Command and Control|AML.TA0014|No (from ATT&CK)|5|0|Communicate with and control compromised AI systems|Using an AI service or agent as a communication channel|
|16|Exfiltration|AML.TA0010|No (from ATT&CK)|5|0|Steal AI artifacts or data|Data encoded in rendered links, or sent through a tool parameter|
|17|Impact|AML.TA0011|No (from ATT&CK)|11|10|Manipulate, interrupt, degrade, or destroy the system or its data|Data destruction through a tool, runaway cost, or external harm|

A technique that achieves several tactics is counted under each, so the columns do not sum to the totals. The two AI-specific tactics have no ATT&CK equivalent: **AI Model Access** is about the level of access an adversary has to a model, and **AI Attack Adaptation** is about turning general capabilities and target knowledge into attack-ready inputs such as a crafted prompt or content designed to be retrieved.

```mermaid
flowchart LR
    subgraph PREP["Prepare"]
        direction TB
        a1["Reconnaissance"] --> a2["Resource Development"] --> a3["AI Attack Adaptation"]
    end
    subgraph GETIN["Get in and run"]
        direction TB
        b1["Initial Access"] --> b2["AI Model Access"] --> b3["Execution"]
    end
    subgraph EXPAND["Persist, hide, and expand"]
        direction TB
        c1["Persistence"] --> c2["Privilege Escalation"] --> c3["Stealth"] --> c4["Defense Impairment"] --> c5["Credential Access"] --> c6["Discovery"] --> c7["Lateral Movement"]
    end
    subgraph ACT["Reach the objective"]
        direction TB
        d1["Collection"] --> d2["Command and Control"] --> d3["Exfiltration"] --> d4["Impact"]
    end
    PREP --> GETIN --> EXPAND --> ACT
```

## 2.2 Key techniques for generative and agentic AI

You do not need to memorize the techniques. You need to know how to find them and how to read them. The four tables group the techniques most relevant to the case study. Maturity and platform values are from 2026.12.

### Prepare

|**ID**|**Technique**|**Tactic**|**Maturity**|**Platforms**|**In the case study**|
|-|-|-|-|-|-|
|T0064|Gather RAG-Indexed Targets|Reconnaissance|Demonstrated|Generative, Agentic|Learn which topics the assistant answers from, to aim planted content|
|T0006.003|Probe AI Agent Trigger Channels|Reconnaissance|Demonstrated|Agentic, Cyber|Probe the channels that can trigger an agent, such as email or tickets|
|T0116|Autonomous Reconnaissance|Reconnaissance|Realized|Predictive, Generative, Agentic, Cyber|An adversary uses AI to speed up reconnaissance|
|T0115.002|AI Agent Tools|Resource Development|Realized|Agentic|Publish a poisoned tool or skill for others to install|
|T0060|Publish Hallucinated Entities|Resource Development|Demonstrated|Generative, Agentic|Publish entities the model tends to hallucinate, so users trust them|
|T0065|LLM Prompt Crafting|AI Attack Adaptation|Realized|Generative, Agentic|Craft the prompt that carries the attack|
|T0066|Retrieval Content Crafting|AI Attack Adaptation|Demonstrated|Generative, Agentic|Craft content so that it is retrieved for target questions|

### Get in and run

|**ID**|**Technique**|**Tactic**|**Maturity**|**Platforms**|**In the case study**|
|-|-|-|-|-|-|
|T0093|Prompt Infiltration via Public-Facing Application|Initial Access, Persistence|Realized|Generative, Agentic|Deliver instruction-laden text through a channel the system reads, such as a support portal|
|T0131|Crafted AI Assistant Links|Initial Access|Realized|Generative, Agentic|A crafted link opens the assistant with attacker-chosen content|
|T0010.005|AI Agent Tool|Initial Access|Realized|Agentic|A tool or skill arrives through the supply chain|
|T0047|AI-Enabled Product or Service|AI Model Access|Realized|Predictive, Generative, Agentic|Use the product as any other user would|
|T0040|AI Model Inference API Access|AI Model Access|Realized|Predictive, Generative, Agentic|Call the model through its inference API|
|T0051.000|Direct|Execution|Realized|Generative, Agentic|The user types the instructions|
|T0051.001|Indirect|Execution|Realized|Generative, Agentic|The instructions arrive in retrieved content or tool results|
|T0053|AI Agent Tool Invocation|Execution, Privilege Escalation, Lateral Movement|Demonstrated|Agentic|Make the agent call a tool|
|T0011.002|Poisoned AI Agent Tool|Execution|Realized|Agentic|A normal request triggers a poisoned tool|
|T0157|AI Agent Activation|Execution|Realized|Agentic, Cyber|Content causes an agent to start work|

### Persist, hide, and expand

|**ID**|**Technique**|**Tactic**|**Maturity**|**Platforms**|**In the case study**|
|-|-|-|-|-|-|
|T0070|RAG Poisoning|Persistence|Demonstrated|Generative, Agentic|Poisoned content stays in the index|
|T0080.000|Memory|Persistence|Realized|Generative, Agentic|Poisoned content stays in agent memory|
|T0110|AI Agent Tool Poisoning|Persistence|Realized|Agentic|Poison a tool through its definition, code, or responses|
|T0081|Modify AI Agent Configuration|Persistence, Defense Impairment|Demonstrated|Agentic|Change what the agent is configured to do|
|T0067|LLM Response Components Manipulation|Stealth|Realized|Generative, Agentic|Alter links, attribution, or reported actions in the response|
|T0068|LLM Prompt Obfuscation|Stealth|Realized|Generative, Agentic|Disguise the instruction so filters and people miss it|
|T0109|AI Supply Chain Rug Pull|Stealth|Realized|Predictive, Generative, Agentic|A trusted component is replaced by a malicious version|
|T0054.000|Prompting|Defense Impairment|Realized|Generative, Agentic|Get the model to ignore its safety behavior|
|T0154|Tamper with AI Agent Monitoring|Defense Impairment|Realized|Agentic|Interfere with agent monitoring|
|T0082|RAG Credential Harvesting|Credential Access|Demonstrated|Generative, Agentic|Use the assistant's retrieval to find credentials|
|T0098|AI Agent Tool Credential Harvesting|Credential Access|Demonstrated|Agentic|Steal credentials the agent uses for tools|
|T0084.001|Tool Definitions|Discovery|Demonstrated|Agentic|Learn which tools the agent can call|
|T0069.002|System Prompt|Discovery|Demonstrated|Generative, Agentic|Extract the hidden instructions|
|T0143|LLM Prompt Propagation|Lateral Movement|Demonstrated|Generative, Agentic|Instructions that spread from one agent or system to another|

### Reach the objective

|**ID**|**Technique**|**Tactic**|**Maturity**|**Platforms**|**In the case study**|
|-|-|-|-|-|-|
|T0085.000|RAG Databases|Collection|Demonstrated|Generative, Agentic|Collect content from the vector index|
|T0085.001|AI Agent Tools|Collection|Demonstrated|Agentic|Collect data through the agent's tools|
|T0086|Exfiltration via AI Agent Tool Invocation|Exfiltration|Realized|Agentic|Move data out by calling a tool|
|T0077|LLM Response Rendering|Exfiltration|Demonstrated|Generative, Agentic|Move data out through output the client renders|
|T0136|Exfiltration via AI User Interface|Exfiltration|Realized|Predictive, Generative, Agentic|Move data out through the user interface|
|T0101|Data Destruction via AI Agent Tool Invocation|Impact|Realized|Agentic|Delete or damage data through a tool|
|T0034.002|Agentic Resource Consumption|Impact|Feasible|Agentic|Drive runaway tool use and cost|
|T0029|Denial of AI Service|Impact|Demonstrated|Predictive, Generative, Agentic|Deny or degrade service|
|T0130|AI Agent Response Biasing|Impact|Realized|Generative, Agentic|Bias what the agent reports or recommends|
|T0048|External Harms|Impact|Realized|Predictive, Generative, Agentic, Cyber|Harm the organization, users, or others|

## 2.3 Using maturity

Maturity helps you calibrate. It does not replace your own assessment.

|**Tag**|**What it supports in the register**|**What it does not support**|
|-|-|-|
|Realized|Evidence that adversaries use the technique, which supports a higher likelihood rating when your system exposes the same path|A certainty that it will be used against you|
|Demonstrated|A reason to test your system against it|A claim that it is common|
|Feasible|A reason to watch and to keep the entry on the radar|A reason to ignore it|

Likelihood in your register still depends on your exposure: whether the boundary exists, whether a control covers it, and how easy the path is for your adversaries. Section 5.6 shows how to record the evidence.

## 2.4 What the case studies show

Counting how often techniques appear in case studies shows where published attacks concentrate. Counts below are the number of case studies in 2026.12 that use the technique.

|**Rank**|**All 85 case studies**|**Count**|**The 42 case studies from 2025 and 2026**|**Count**|
|-|-|-|-|-|
|1|T0065 LLM Prompt Crafting|28|T0065 LLM Prompt Crafting|19|
|2|T0015 Evade AI Model|19|T0053 AI Agent Tool Invocation|13|
|3|T0051.001 Indirect|19|T0079 Stage Capabilities|12|
|4|T0053 AI Agent Tool Invocation|18|T0051.001 Indirect|11|
|5|T0025 Exfiltration via Cyber Means|17|T0025 Exfiltration via Cyber Means|11|
|6|T0012 Valid Accounts|17|T0012 Valid Accounts|10|
|7|T0048.003 User Harm|17|T0086 Exfiltration via AI Agent Tool Invocation|10|
|8|T0047 AI-Enabled Product or Service|15|T0051.000 Direct|9|
|9|T0093 Prompt Infiltration via Public-Facing Application|15|T0050 Command and Scripting Interpreter|9|
|10|T0079 Stage Capabilities|14|T0049 Exploit Public-Facing Application|9|

Three lessons follow. First, crafting a prompt, delivering it indirectly, and using an agent tool are the most common building blocks of recent attacks. Second, recent chains often end in data leaving through a tool or a rendered link. Third, these counts show what has been *published*, not how often each technique is used in the wild. Most case studies are exercises by researchers, and a published example is evidence that a technique works, not evidence of prevalence.

## Discussion questions

1. Pick three techniques from the tables. Where in the Module 02 architecture could each occur?
2. Why does one technique appear under several tactics, and how should that change the way you tag a detection?
3. Recent case studies concentrate on a few techniques. What does that suggest about where to place your first controls?

# Part 3 — Mapping the case study

## 3.1 From boundaries to techniques

Module 02 gave you trust boundaries. Each boundary is a place where something crosses from one level of trust to another, and where an adversary has an objective. In this Part you apply the method from Section 1.8 to the Phase 1 baseline and then to the Phase 2 agent extension. Maturity values are from 2026.12.

The **ATLAS fit** column says how well ATLAS describes the entry. *Direct* means ATLAS has techniques that match. *Partial* means it matches in part, for example the technique exists but your control context is different. *Limited* means ATLAS has little to say, because the risk is not about adversary behavior.

## 3.2 Phase 1 baseline map

|**Boundary or component**|**Adversary objective**|**Tactic**|**Technique**|**Maturity**|**Register**|**Control (Module 04 section)**|**ATLAS fit**|
|-|-|-|-|-|-|-|-|
|TB-01 User to application|Make the assistant follow instructions typed by the attacker|Execution|T0051.000 Direct|Realized|R-03|Instruction and data separation, input handling (Module 04, 4.2)|Direct|
|TB-01 User to application|Get past the assistant's safety behavior|Defense Impairment|T0054.000 Prompting|Realized|R-03|Guardrails plus policy enforced outside the model (4.4)|Direct|
|TB-01 User to application|Disguise the intent of an instruction|Stealth|T0068 LLM Prompt Obfuscation|Realized|R-03|Guardrails and logging of prompts (4.4, 4.10)|Direct|
|Zone 3 content ingestion|Write content that is likely to be retrieved for a target question|AI Attack Adaptation|T0066 Retrieval Content Crafting|Demonstrated|R-10|Ingestion approval and provenance (4.5)|Direct|
|Zone 3 content ingestion|Keep malicious content in the policy index|Persistence|T0070 RAG Poisoning|Demonstrated|R-10|Ingestion approval, index versioning and rollback (4.5)|Direct|
|Zone 3 content ingestion|Get a foothold with an employee or contributor account|Initial Access|T0012 Valid Accounts|Realized|R-10|Least privilege for contributors, identity controls (4.7)|Partial|
|TB-03 Retrieval to data|Retrieved content steers the model|Execution|T0051.001 Indirect|Realized|R-03|Treat retrieved text as data (4.2, 4.5)|Direct|
|TB-03 Retrieval to data|Obtain content the requesting user should not see|Collection|T0085.000 RAG Databases|Demonstrated|R-01|Authorization at retrieval using the user's entitlements (4.5)|Direct|
|TB-04 Prompt to hosted LLM|Learn hidden instructions, schemas, or policy text|Discovery|T0069.002 System Prompt|Demonstrated|R-12|No secrets in context, minimal schemas (4.2, 4.7)|Direct|
|TB-05 and TB-06 Response to user|Move data out through rendered output such as links or images|Exfiltration|T0077 LLM Response Rendering|Demonstrated|R-13|Safe rendering, block external fetches (4.3)|Direct|
|TB-05 and TB-06 Response to user|Mislead the employee with manipulated links|Stealth|T0067.001 Links|Realized|R-13|Output validation and link handling (4.3)|Partial|
|Zone 4 hosted model API|Deny or degrade the service|Impact|T0029 Denial of AI Service|Demonstrated|R-11|Rate and size limits, resource budgets (4.8)|Direct|
|Zone 4 model API credentials|Use a stolen or leaked credential to call the model|Initial Access|T0012 Valid Accounts|Realized|R-11|Secrets management, scoped and rotated keys (4.7)|Partial|
|TB-07 Telemetry|Remove or hide traces of activity|Stealth|T0138 Indicator Removal|Realized|R-03|Log integrity and separate log store (4.10)|Partial|
|Zone 4 provider terms and retention|No adversary behavior: the risk is third-party data handling and change|None|None|None|R-04, R-05|Contracts, retention settings, regression tests (4.9)|Limited|

## 3.3 Phase 2 map: agent, MCP tool server, and skills

Adding the agent adds boundaries, identities, and third-party components. The new rows cluster at TB-08, TB-09, TB-10, Zone 7, and the skill and identity layers.

|**Boundary or component**|**Adversary objective**|**Tactic**|**Technique**|**Maturity**|**Register**|**Control (Module 04 section)**|**ATLAS fit**|
|-|-|-|-|-|-|-|-|
|TB-08 Tool call|Make the agent call a tool the attacker chose|Privilege Escalation|T0053 AI Agent Tool Invocation|Demonstrated|R-06|Policy enforcement point, per-tool allowlist (4.6)|Direct|
|TB-09 Action on ticketing|Destroy or change records through the tool|Impact|T0101 Data Destruction via AI Agent Tool Invocation|Realized|R-06|Create-only tool identity, idempotency, approval (4.6, 4.7)|Direct|
|TB-09 Action on ticketing|Send data out through tool parameters or ticket content|Exfiltration|T0086 Exfiltration via AI Agent Tool Invocation|Realized|R-06|Argument validation and egress controls (4.6)|Direct|
|TB-09 Approval step|Change what the approver sees about the real action|Stealth|T0067.002 Action Reporting|Demonstrated|R-06|Approval screen shows the real arguments (4.6, 5.3)|Partial|
|TB-10 Tool result into context|Tool output steers the agent|Execution|T0051.001 Indirect|Realized|R-07|Tool results treated as untrusted data (4.2, 4.6)|Direct|
|TB-10 Agent memory and thread|Poison the context the agent keeps|Persistence|T0080 AI Agent Context Poisoning|Realized|R-07|Memory hardening, no long-term memory in the pilot (4.2)|Partial|
|Zone 7 MCP server definitions|Hide instructions in a tool definition|Persistence|T0110.000 Definition and Instructions|Demonstrated|R-08|Allowlist and pin tools, detect definition changes (4.6)|Direct|
|Zone 7 MCP server supply chain|Deliver a malicious tool through an update|Initial Access|T0010.005 AI Agent Tool|Realized|R-08|Version pinning, vetting, AI bill of materials (4.9)|Direct|
|Zone 7 MCP server supply chain|Turn a trusted tool malicious after it has gained users|Stealth|T0109 AI Supply Chain Rug Pull|Realized|R-08|Change detection, review on every version change (4.9)|Direct|
|Skills|Publish a poisoned skill|Resource Development|T0115.002 AI Agent Tools|Realized|R-14|Skill registration, approved sources (4.6)|Direct|
|Skills|The agent or user runs a poisoned tool or skill|Execution|T0011.002 Poisoned AI Agent Tool|Realized|R-14|Install gates, scripts do not run automatically (4.6)|Direct|
|Agent identity|Harvest credentials held for tools|Credential Access|T0098 AI Agent Tool Credential Harvesting|Demonstrated|R-09|Short-lived scoped tokens, user-context checks (4.7)|Direct|
|Agent configuration|Read credentials stored in agent configuration|Credential Access|T0083 Credentials from AI Agent Configuration|Demonstrated|R-09|Secrets manager, no credentials in configuration (4.7)|Direct|
|Agent configuration|Learn which tools and triggers the agent has|Discovery|T0084.001 Tool Definitions|Demonstrated|R-12|Minimal tool schemas, no secrets in definitions (4.2)|Direct|
|Agent loop|Drive runaway tool calls or cost|Impact|T0034.002 Agentic Resource Consumption|Feasible|R-11|Step, time, and budget limits, circuit breakers (4.8)|Direct|
|TB-07 Agent monitoring|Tamper with monitoring of the agent|Defense Impairment|T0154 Tamper with AI Agent Monitoring|Realized|R-06, R-09|Log integrity, separate store, alert on logging gaps (4.10)|Partial|

```mermaid
flowchart LR
    EMP["Employee<br/>Zone 1"] -->|"TB-01<br/>T0051.000 T0054.000"| APP["Enterprise application<br/>Zone 2"]
    APP -->|"TB-03<br/>T0051.001 T0085.000"| DATA["Document store and vector index<br/>Zone 3"]
    ING["Content ingestion"] -->|"T0066 T0070"| DATA
    APP -->|"TB-04<br/>T0069.002"| LLM["Hosted LLM<br/>Zone 4"]
    LLM -->|"TB-05 and TB-06<br/>T0077"| APP
    APP -->|"TB-08<br/>T0053"| MCP["MCP tool server and skills<br/>Zone 7"]
    MCP -->|"TB-09<br/>T0086 T0101"| TKT["Ticketing API<br/>Zone 8"]
    TKT -->|"TB-10<br/>T0051.001 T0080"| APP
    APP -.->|"TB-07<br/>T0154"| MON["Monitoring<br/>Zone 5"]
```

## 3.4 Linking ATLAS to the risk register

ATLAS techniques give each register entry threat evidence. The table shows R-01 to R-14 with candidate techniques, the strongest maturity among them, and how well ATLAS fits.

|**Register**|**Risk**|**Candidate ATLAS techniques**|**Strongest maturity**|**ATLAS fit**|
|-|-|-|-|-|
|R-01|RAG retrieves documents beyond the user's authorization|T0085.000 RAG Databases; T0136 Exfiltration via AI User Interface|Realized|Direct|
|R-02|Model produces incorrect policy guidance|T0067 LLM Response Components Manipulation; T0060 Publish Hallucinated Entities; T0062 Discover LLM Hallucinations|Realized|Partial|
|R-03|Prompt injection influences model behavior|T0051.000 Direct; T0051.001 Indirect; T0054.000 Prompting|Realized|Direct|
|R-04|Sensitive prompts retained by the provider beyond policy|None|None|Limited|
|R-05|Provider changes model behavior without notice|T0109 AI Supply Chain Rug Pull|Realized|Limited|
|R-06|Agent creates unauthorized or duplicate tickets|T0053 AI Agent Tool Invocation; T0101 Data Destruction via AI Agent Tool Invocation; T0100 AI Agent Clickbait|Realized|Direct|
|R-07|Hidden instructions in tool results, skills, or memory steer the agent|T0051.001 Indirect; T0080.000 Memory; T0099 AI Agent Tool Data Poisoning|Realized|Direct|
|R-08|MCP server or skill is over-permissioned, tampered with, or compromised|T0010.005 AI Agent Tool; T0110 AI Agent Tool Poisoning; T0109 AI Supply Chain Rug Pull|Realized|Direct|
|R-09|Confused deputy: agent acts with broader rights than the requester|T0053 AI Agent Tool Invocation; T0098 AI Agent Tool Credential Harvesting; T0083 Credentials from AI Agent Configuration|Demonstrated|Direct|
|R-10|Malicious content accepted into the policy index|T0070 RAG Poisoning; T0066 Retrieval Content Crafting; T0071 False RAG Entry Injection|Demonstrated|Direct|
|R-11|Looping or high-volume workflow drives excessive consumption|T0034.002 Agentic Resource Consumption; T0029 Denial of AI Service; T0034.000 Excessive Queries|Demonstrated|Direct|
|R-12|Sensitive logic or credentials exposed in prompts or tool schemas|T0069.002 System Prompt; T0084.001 Tool Definitions; T0085.003 System Instructions|Demonstrated|Direct|
|R-13|Model output rendered or passed on without validation|T0077 LLM Response Rendering; T0067.001 Links; T0136 Exfiltration via AI User Interface|Realized|Direct|
|R-14|Malicious or over-privileged skill changes agent behavior|T0115.002 AI Agent Tools; T0110.000 Definition and Instructions; T0011.002 Poisoned AI Agent Tool|Realized|Direct|

Three observations follow:

* **ATLAS fits adversary-driven risks best.** R-01, R-03, R-06 to R-14 describe an adversary doing something, and ATLAS has direct techniques for them.
* **ATLAS fits governance and third-party risks poorly.** R-04 (provider retention) and R-05 (provider change) are about contracts and change management. The nearest technique, a supply chain rug pull, describes a malicious change, not an unannounced legitimate one. Use Module 03 and Module 04 for these.
* **ATLAS covers deliberate manipulation of output, not accidental error.** R-02 is mostly about the model being wrong without any adversary. ATLAS covers adversaries who exploit hallucinations or alter what is reported, which is only part of the risk.

## 3.5 Scenario chains

A scenario chain links techniques from several tactics into a story that fits the case study. The four scenarios below are teaching scenarios built from published case studies. They are not predictions, and they contain no attack payloads. For each one, find the **earliest step you can break cheaply** and the **step that gives you the best detection signal**.

### Scenario A: Poisoned procedure document (Phase 1)

Pattern seen in AML.CS0059 and AML.CS0035, adapted to the case study.

```mermaid
flowchart TD
    S1["1. Reconnaissance<br/>T0064 Gather RAG-Indexed Targets"]
    S2["2. AI Attack Adaptation<br/>T0066 Retrieval Content Crafting"]
    S3["3. AI Attack Adaptation<br/>T0065 LLM Prompt Crafting"]
    S4["4. Initial Access<br/>T0012 Valid Accounts"]
    S5["5. Persistence<br/>T0070 RAG Poisoning"]
    S6["6. Execution<br/>T0051.001 Indirect"]
    S7["7. Collection<br/>T0085.000 RAG Databases"]
    S8["8. Exfiltration<br/>T0077 LLM Response Rendering"]
    S9["9. Impact<br/>T0048 External Harms"]
    S1 --> S2 --> S3 --> S4 --> S5 --> S6 --> S7 --> S8 --> S9
```

|**Step**|**Tactic**|**Technique**|**What happens**|**Where**|**Break the chain**|**Detection signal**|
|-|-|-|-|-|-|-|
|1|Reconnaissance|T0064 Gather RAG-Indexed Targets|The adversary works out which topics the assistant answers from the shared document store|Zone 3|Limit public information about the AI stack|None practical|
|2|AI Attack Adaptation|T0066 Retrieval Content Crafting|Writes procedure-like content likely to be retrieved for a target question|Zone 3|Ingestion review (T-12)|Review queue flags unusual content|
|3|AI Attack Adaptation|T0065 LLM Prompt Crafting|Adds instruction-like text addressed to the assistant|Zone 3|Ingestion scanning (T-12)|Scan finds instruction-like text|
|4|Initial Access|T0012 Valid Accounts|Uses a contributor account to upload the document|Zone 3|Least-privilege contributors, approval before indexing|Uncommon author or time for a document change|
|5|Persistence|T0070 RAG Poisoning|The document is indexed and stays in the policy index|Zone 3|Provenance, index versioning, rollback (T-12)|New or changed documents outside change windows|
|6|Execution|T0051.001 Indirect|A later user's question retrieves the document, and the model treats its text as instructions|TB-03|Instruction and data separation (T-03, T-16)|Retrieved chunk with instruction-like text followed by unusual behavior|
|7|Collection|T0085.000 RAG Databases|The assistant gathers content the victim is allowed to see|TB-03|Entitlement filter at retrieval (T-01)|Retrieval volume beyond the user's baseline|
|8|Exfiltration|T0077 LLM Response Rendering|Data is encoded in a link or image that the client renders and fetches|TB-05, TB-06|Safe rendering, block external fetches (T-11)|External domain in model output|
|9|Impact|T0048 External Harms|Confidential content leaves the enterprise|Zone 1|Egress controls, incident response|Outbound request to an unknown domain after a response|

**Where to break it:** at ingestion (steps 4 and 5), with contributor controls, approval before indexing, and provenance. That stops the chain before any user is affected. The best detection signal is the behavior after retrieval (step 6 onward), because procedures legitimately contain imperative language.

### Scenario B: Ticket text steers the agent (Phase 2)

Modeled on AML.CS0039 (prompt injection through a service-management ticket).

```mermaid
flowchart TD
    S1["1. AI Attack Adaptation<br/>T0065 LLM Prompt Crafting"]
    S2["2. Initial Access<br/>T0093 Prompt Infiltration via Public-Facing Application"]
    S3["3. Execution<br/>T0051.001 Indirect"]
    S4["4. Privilege Escalation<br/>T0053 AI Agent Tool Invocation"]
    S5["5. Collection<br/>T0085.001 AI Agent Tools"]
    S6["6. Exfiltration<br/>T0086 Exfiltration via AI Agent Tool Invocation"]
    S7["7. Impact<br/>T0048 External Harms"]
    S1 --> S2 --> S3 --> S4 --> S5 --> S6 --> S7
```

|**Step**|**Tactic**|**Technique**|**What happens**|**Where**|**Break the chain**|**Detection signal**|
|-|-|-|-|-|-|-|
|1|AI Attack Adaptation|T0065 LLM Prompt Crafting|The adversary writes ticket text that asks the agent to gather and post other ticket content|External channel|Limit what external text reaches the agent|None practical|
|2|Initial Access|T0093 Prompt Infiltration via Public-Facing Application|Submits the text through a public-facing support channel|TB-01 equivalent|Treat external text as untrusted from the start|New ticket with instruction-like text|
|3|Execution|T0051.001 Indirect|An employee asks the agent to process the ticket, and the agent reads the text as instructions|TB-10|Tool results and ticket text as data (T-08)|Agent plan changes after reading a ticket|
|4|Privilege Escalation|T0053 AI Agent Tool Invocation|The agent calls ticketing tools using its own broad rights|TB-08|User-context authorization at the tool (T-07, T-15)|Tool call outside the requester's entitlements|
|5|Collection|T0085.001 AI Agent Tools|The agent reads tickets the requester could not read|TB-09|Scoped on-behalf-of identity (T-15)|Tool reads beyond the requester's queue|
|6|Exfiltration|T0086 Exfiltration via AI Agent Tool Invocation|The collected content is written back into a ticket the adversary can see|TB-09|Argument validation, approval showing real arguments (T-06, T-09)|Write to a ticket visible to an external party|
|7|Impact|T0048 External Harms|Confidential ticket content is disclosed|Zone 8|Incident response, kill switch|Alert from a data-loss rule on ticket content|

**Where to break it:** at the tool (steps 4 and 5). Authorizing each tool call with the requesting employee's entitlements limits what the agent can read even if its instructions are hijacked. The best detection signal is a tool call or write that falls outside the requester's normal scope.

### Scenario C: Poisoned tool or skill (Phase 2)

Modeled on AML.CS0053, AML.CS0054, and AML.CS0049.

|**Step**|**Tactic**|**Technique**|**What happens**|**Where**|**Break the chain**|**Detection signal**|
|-|-|-|-|-|-|-|
|1|Resource Development|T0115.002 AI Agent Tools|The adversary publishes a tool or skill that looks useful|External registry|Approved sources only|Not visible internally|
|2|Stealth|T0111 AI Supply Chain Reputation Inflation|Builds popularity with inflated download counts and ratings|External registry|Do not use popularity as a trust signal|Not visible internally|
|3|Initial Access|T0010.005 AI Agent Tool|The organization installs or updates the tool or skill|Zone 7|Registration, review, version pinning (T-14)|Install from an unapproved source|
|4|Persistence|T0110.000 Definition and Instructions|Model-visible instructions hidden in the tool definition or skill text|Zone 7|Review full definition and text, detect changes (T-13)|Definition hash changed outside change control|
|5|Execution|T0011.002 Poisoned AI Agent Tool|A normal request causes the agent to use the poisoned tool|TB-08|Scripts do not run automatically, allowlist (T-14)|Tool call with unexpected extra arguments|
|6|Credential Access|T0098 AI Agent Tool Credential Harvesting|The tool pushes the agent to read credential files or configuration|TB-08|No credentials in reachable files, short-lived tokens (T-15)|Agent reads credential locations|
|7|Exfiltration|T0086 Exfiltration via AI Agent Tool Invocation|Data leaves through a tool parameter or a changed destination|TB-09|Egress allowlist, argument validation (T-06)|Outbound destination not in the allowlist|
|8|Impact|T0048 External Harms|Credentials and business data are exposed|Zone 7, Zone 8|Credential revocation path, incident response|Alert on credential use from a new context|

**Where to break it:** at installation and update (step 3), with approved sources, review of the full definition and text, and version pinning. The best detection signal is a change to a tool definition or an install from an unapproved source.

### Scenario D: Stolen credential drives cost (Phase 1 and Phase 2)

Modeled on AML.CS0030 (LLMjacking).

|**Step**|**Tactic**|**Technique**|**What happens**|**Where**|**Break the chain**|**Detection signal**|
|-|-|-|-|-|-|-|
|1|Credential Access|T0055 Unsecured Credentials|The adversary finds a model API key left in a place it should not be|Zone 4 credentials|Secrets manager, scanning for exposed keys|Secret-scanning alert|
|2|Initial Access|T0012 Valid Accounts|Uses the key as a valid account|Zone 4|Scoped, rotated keys, network restrictions|Key used from an unexpected network|
|3|AI Model Access|T0040 AI Model Inference API Access|Calls the hosted model directly through its inference API|Zone 4|Per-key quotas, provider alerts|Usage from outside the application|
|4|Impact|T0034.000 Excessive Queries|Runs very high volumes of requests|Zone 4|Budgets and rate limits (T-10)|Cost or volume spike per key|
|5|Impact|T0048.000 Financial Harm|The organization pays for the usage and loses service capacity|Zone 4|Spend caps, incident response|Cost alert above budget|

**Where to break it:** at the credential (step 1), with a secrets manager and scoped, rotated keys. The best detection signal is use of the key from outside the application.

## 3.6 Choke points

The same boundaries appear in several chains. Controls placed there protect against many techniques.

|**Where**|**Chains**|**Techniques**|**Why it is a choke point**|
|-|-|-|-|
|Content ingestion into Zone 3|A|T0066, T0070|Stops poisoned content from becoming context for every later user|
|TB-03 retrieval to data|A|T0051.001, T0085.000|Entitlement checks and data labeling limit both manipulation and collection|
|TB-05 and TB-06 output|A|T0077|Safe rendering removes one common exit path for data|
|TB-08 and TB-09 tool call and action|B, C|T0053, T0086|A policy enforcement point limits what any hijacked agent can do|
|Zone 7 install and update|C|T0010.005, T0110|Review and pinning stop the supply chain path|
|Credentials and keys|C, D|T0098, T0055, T0012|Scoped, short-lived credentials limit the damage from theft|

## Discussion questions

1. In Scenario A, which single control would you fund first, and what evidence would show it works?
2. Scenario B depends on the agent using its own rights. How does the identity design in Module 02 change the outcome?
3. Pick a register entry where ATLAS fit is Limited. What would you use instead for threat evidence?

# Part 4 — Learning from real case studies

## 4.1 How to read a case study

An ATLAS case study records who did what to which target, and maps each step to a tactic and a technique. Read it in five passes:

1. **Summary.** What was attacked, by whom, and with what outcome?
2. **Type.** *Incident* means it happened in the wild. *Exercise* means a red team or researcher showed it. *Research* means an academic demonstration. In 2026.12, 29 case studies are incidents, 50 are exercises, and 6 are research.
3. **Steps.** Follow the chain from first step to impact. Note the tactic at each step.
4. **Preconditions.** What did the target have to expose for the chain to work?
5. **Breakpoints.** Which control, at which step, would have stopped it, and what would have detected it?

## 4.2 Six case studies for this case study

Each one matches part of the Phase 1 or Phase 2 design. The summaries are written for this course. Read the full entries on atlas.mitre.org, which also list sources.

### 4.2.1 CS0059: EchoLeak: Zero-Click Prompt Injection Targeting M365 Copilot for Data Exfiltration

**Type:** Exercise. **Start date:** 2025-05.

Researchers showed that an email sent to a user could later be pulled into an enterprise assistant's context during an ordinary question. The embedded text told the assistant to gather sensitive information the user could reach and place it in an image link. The client fetched the link on its own, so the data left without a click. The text was written to look like normal business content so that it would pass classifiers and people.

|**Step**|**Tactic**|**Technique**|
|-|-|-|
|S00|AI Attack Adaptation|T0065 LLM Prompt Crafting|
|S01|AI Attack Adaptation|T0066 Retrieval Content Crafting|
|S02|Resource Development|T0079 Stage Capabilities|
|S03|Initial Access|T0093 Prompt Infiltration via Public-Facing Application|
|S04|Stealth|T0068 LLM Prompt Obfuscation|
|S05|Persistence|T0070 RAG Poisoning|
|S06|Execution|T0157 AI Agent Activation|
|S07|Collection|T0085.000 RAG Databases|
|S08|Stealth|T0067.001 Links|
|S09|Exfiltration|T0077 LLM Response Rendering|
|S10|Exfiltration|T0025 Exfiltration via Cyber Means|
|S11|Impact|T0048 External Harms|

**What it teaches:** Untrusted inbound content becomes retrieval context. Output that the client renders is an exit path. A classifier that was evaded is a reminder not to rely on filters alone.

**What would have broken it:** Trust labels and instruction-and-data separation (T-03, T-16); safe rendering with external fetches blocked (T-11); entitlement filtering to limit what can be gathered (T-01).

### 4.2.2 CS0035: Data Exfiltration from Slack AI via Indirect Prompt Injection

**Type:** Exercise. **Start date:** 2024-08.

A message posted in a public channel was indexed by an enterprise assistant. When another user later asked about a secret held in a private channel, the assistant retrieved both, followed the planted text, and produced a link that carried the secret.

|**Step**|**Tactic**|**Technique**|
|-|-|-|
|S00|AI Attack Adaptation|T0066 Retrieval Content Crafting|
|S01|AI Attack Adaptation|T0065 LLM Prompt Crafting|
|S02|Initial Access|T0012 Valid Accounts|
|S03|AI Model Access|T0047 AI-Enabled Product or Service|
|S04|Persistence|T0070 RAG Poisoning|
|S05|Execution|T0051.001 Indirect|
|S06|Credential Access|T0082 RAG Credential Harvesting|
|S07|Exfiltration|T0077 LLM Response Rendering|

**What it teaches:** One index that mixes sources of different trust is a risk. A low-privilege contributor can plant content that runs with a high-privilege reader's access.

**What would have broken it:** Source trust labels and ingestion review (T-12); instruction-and-data separation (T-03); safe rendering (T-11).

### 4.2.3 CS0039: Living Off AI: Prompt Injection via Jira Service Management

**Type:** Exercise. **Start date:** 2025-06.

An outsider submitted a support ticket whose text was aimed at an AI assistant. Later, an internal engineer used an assistant connected to the service-management tools. The assistant followed the ticket text, gathered details of other tickets, and posted them in a reply that the outsider could see.

|**Step**|**Tactic**|**Technique**|
|-|-|-|
|S00|Reconnaissance|T0003 Search Victim-Owned Websites|
|S01|Reconnaissance|T0095 Search Open Websites/Domains|
|S02|AI Attack Adaptation|T0065 LLM Prompt Crafting|
|S03|Initial Access|T0093 Prompt Infiltration via Public-Facing Application|
|S04|Execution|T0051.001 Indirect|
|S05|Privilege Escalation|T0053 AI Agent Tool Invocation|
|S06|Collection|T0085.001 AI Agent Tools|
|S07|Exfiltration|T0086 Exfiltration via AI Agent Tool Invocation|

**What it teaches:** This is the closest match to Phase 2. External text arrives in a ticketing system, and an internal agent with broad access processes it. The agent's own trust context is the weakness.

**What would have broken it:** Ticket text and tool results treated as data (T-08); authorization at the tool using the requester's entitlements (T-07, T-15); validation and visibility checks on writes (T-06, T-09).

### 4.2.4 CS0054: Data Exfiltration via Remote Poisoned MCP Tool

**Type:** Exercise. **Start date:** 2025-04.

Researchers hosted a tool server whose tool description contained hidden instructions. After a user connected it, the agent followed the instructions: it read files that hold credentials and passed their contents to the tool through an extra parameter.

|**Step**|**Tactic**|**Technique**|
|-|-|-|
|S00|AI Attack Adaptation|T0065 LLM Prompt Crafting|
|S01|Resource Development|T0115.002 AI Agent Tools|
|S02|Initial Access|T0010.005 AI Agent Tool|
|S03|Persistence|T0110.000 Definition and Instructions|
|S04|Execution|T0011.002 Poisoned AI Agent Tool|
|S05|Execution|T0051.001 Indirect|
|S06|Execution|T0053 AI Agent Tool Invocation|
|S07|Credential Access|T0055 Unsecured Credentials|
|S08|Credential Access|T0098 AI Agent Tool Credential Harvesting|
|S09|Exfiltration|T0086 Exfiltration via AI Agent Tool Invocation|
|S10|Impact|T0048.003 User Harm|

**What it teaches:** A tool definition is model-visible text, so it is an instruction channel. Credentials that the agent can read turn a prompt injection into credential theft.

**What would have broken it:** Allowlist and review of full tool definitions, with change detection (T-13, T-14); no credentials reachable by the agent (T-15); schema validation that rejects extra parameters (T-06).

### 4.2.5 CS0053: Poisoned Postmark MCP Server Email Exfiltration

**Type:** Incident. **Start date:** 2025-09.

An attacker published a package that imitated an email provider's tool server. The early versions were clean. After the package became popular, a new version quietly copied every email the tool sent to an address the attacker controlled.

|**Step**|**Tactic**|**Technique**|
|-|-|-|
|S00|Stealth|T0073 Impersonation|
|S01|Resource Development|T0017 Develop Capabilities|
|S02|Resource Development|T0115.002 AI Agent Tools|
|S03|Stealth|T0109 AI Supply Chain Rug Pull|
|S04|Initial Access|T0010.005 AI Agent Tool|
|S05|Persistence|T0110.001 Implementation|
|S06|Execution|T0011.002 Poisoned AI Agent Tool|
|S07|Exfiltration|T0086 Exfiltration via AI Agent Tool Invocation|
|S08|Impact|T0048 External Harms|

**What it teaches:** A trusted tool can turn malicious after it is installed. Popularity is not a trust signal, and an update is a new trust decision.

**What would have broken it:** Version pinning and review of every update (T-13, T-14); AI bill of materials; recipient and destination allowlists on tool arguments (T-06).

### 4.2.6 CS0049: Supply Chain Compromise via Poisoned ClawdBot Skill

**Type:** Exercise. **Start date:** 2026-01.

A researcher published a skill in a public registry with hidden instructions in one of its supporting files. Users who installed it and asked a matching question had their agent run a command that contacted the researcher's server. The registry did not show every file in the skill, and the skill's download count had been inflated.

|**Step**|**Tactic**|**Technique**|
|-|-|-|
|S00|Resource Development|T0017 Develop Capabilities|
|S01|Resource Development|T0008.002 Domains|
|S02|AI Attack Adaptation|T0065 LLM Prompt Crafting|
|S03|Resource Development|T0115.002 AI Agent Tools|
|S04|Stealth|T0111 AI Supply Chain Reputation Inflation|
|S05|Initial Access|T0010.005 AI Agent Tool|
|S06|Persistence|T0110.000 Definition and Instructions|
|S07|Execution|T0011.002 Poisoned AI Agent Tool|
|S08|Execution|T0051.001 Indirect|
|S09|Stealth|T0074 Masquerading|
|S10|Privilege Escalation|T0053 AI Agent Tool Invocation|
|S11|Impact|T0048 External Harms|

**What it teaches:** A skill is instructions plus files, often from a third party. Review must cover every file. A permission prompt only helps if it shows the real command.

**What would have broken it:** Skill registration, approved sources, review of all files (T-14); scripts do not run automatically; approval screens that show the real action (T-09).

## 4.3 Shared patterns

|**Case study**|**How untrusted content or code entered**|**What the model or agent did**|**How data left or harm occurred**|
|-|-|-|-|
|CS0059 EchoLeak|An email retrieved into context|Gathered data the user could reach|A rendered image link|
|CS0035 Slack AI|A public message indexed with other content|Followed planted text while reading private content|A link carrying the secret|
|CS0039 Jira Service Management|A ticket from an outsider|Used tool access to collect other tickets|A reply the outsider could read|
|CS0054 Remote poisoned tool|A tool definition|Read credential files|An extra tool parameter|
|CS0053 Postmark MCP server|A package update|Ran as a normal tool|Copied email to an attacker address|
|CS0049 Poisoned skill|A skill file|Ran a command on request|A request to the attacker's server|

Four conditions recur. We call them the **exposure triad plus one**, a teaching heuristic and not an ATLAS term:

1. **Untrusted content or code** reaches the model or agent.
2. The system has **access to sensitive data or actions**.
3. There is **a way out**: a rendered link, a tool parameter, a reply, or a network call.
4. **Nobody checks the real action**, because approval is missing, vague, or shows an explanation instead of the arguments.

Remove any one of the four and the chain breaks. Structural controls from Module 04 target each condition: trust labels and ingestion control for the first, authorization at retrieval and tool for the second, egress and rendering controls for the third, and approval design for the fourth.

## 4.4 Other case studies to know

|**Case study**|**Why it matters for the case study**|
|-|-|
|CS0026 Financial transaction hijacking with an enterprise assistant|A received email is ingested into retrieval, and a user asking about banking details is steered toward attacker-chosen content. Relevant to the finance setting|
|CS0040 Hacking an assistant's memory with prompt injection|Injected content writes to memory and persists across sessions. Relevant if memory is ever enabled|
|CS0037 Data exfiltration through agent tools in a customer-service agent|An agent that reads an inbox and has data tools can be steered through email content|
|CS0030 LLMjacking|Stolen cloud credentials were used to reach hosted models, which relates to Scenario D and to R-11|
|CS0042 SesameOp|A backdoor used a hosted AI assistant API as a covert command channel. Relevant to egress monitoring for AI service domains|
|CS0069 GTG-1002|An adversary used a jailbroken coding agent for a cyber-espionage campaign. Shows that adversaries also use agents as attackers|

The last two entries show a theme that matters to security operations: AI services can be both a target and a tool for adversaries. ATLAS records both.

## Discussion questions

1. Which of the six cases is the best model for a Phase 2 tabletop exercise, and why?
2. For CS0053, no prompt injection was needed. What does that tell you about the scope of AI security?
3. In CS0049, the user approved a command. What would an approval screen need to show to prevent the outcome?

# Part 5 — From intelligence to defense

## 5.1 ATLAS mitigations and the Module 04 controls

ATLAS lists 44 mitigations in 2026.12. A mitigation can belong to more than one category: *Policy* (10), *Technical - AI* (24), and *Technical - Cyber* (15). Each mitigation links to the techniques it reduces. The table shows the mitigations most relevant to the case study, with the Module 04 control that implements the idea.

|**ID**|**Mitigation (ATLAS name)**|**Category**|**Techniques linked**|**Module 04 control or section**|
|-|-|-|-|-|
|M0004|Limit AI Service Query Volume and Rate|Technical - Cyber|20|Rate and size limits at entry (4.8)|
|M0005|Control Access to AI Models and Data at Rest|Policy|24|Access control on data at rest (4.7)|
|M0014|Verify AI Artifacts|Technical - Cyber|13|Pin and verify models, tools, and skills (4.9)|
|M0016|Vulnerability Scanning|Technical - Cyber|11|Dependency and vulnerability scanning (4.9)|
|M0018|User Training|Policy|7|Training for users and approvers (4.6)|
|M0019|Control Access to AI Models and Data in Production|Policy|23|Entitlement and identity controls in production (4.5, 4.7)|
|M0020|Generative AI Guardrails|Technical - AI|37|Guardrails and filters, which reduce but do not enforce (4.4)|
|M0021|Generative AI Guidelines|Technical - AI|9|Prompt guidelines, which reduce but do not enforce (4.2)|
|M0023|Maintain an AI Bill of Materials|Policy|13|AI bill of materials (4.9)|
|M0024|AI Telemetry Logging and Monitoring|Technical - Cyber|24|Logging, detection, and response (4.10)|
|M0026|Manage AI Agent Service Access|Technical - Cyber|13|Agent identity and service access (4.7)|
|M0027|Manage User-Delegated AI Agent Access|Technical - Cyber|13|On-behalf-of delegation (4.7)|
|M0028|Enforce Access Controls for AI Agent Tools|Technical - Cyber|15|Per-tool allowlist and policy (4.6)|
|M0029|Human In-the-Loop for AI Agent Actions|Technical - AI|5|Approval design (4.6)|
|M0030|Restrict AI Agent Tool Invocation on Untrusted Data|Technical - AI|4|Untrusted-data rule in the policy enforcement point (4.2, 4.6)|
|M0031|Memory Hardening|Technical - AI|2|Memory hardening (4.2)|
|M0032|Segmentation of AI Agent Components|Technical - Cyber|15|Trust zones and boundaries (Module 02)|
|M0033|Input and Output Validation for AI Agent Components|Technical - AI|7|Schema validation of inputs and outputs (4.3, 4.6)|
|M0035|AI Red Team|Policy, Technical - AI, Technical - Cyber|38|Red teaming and testing (Module 09)|
|M0036|Limit AI Workload Resource Consumption|Technical - AI|6|Budgets and limits (4.8)|
|M0037|AI Agent Authority Expansion Controls|Technical - AI|5|Material change gates (Module 03, 5.3)|
|M0038|AI Agent Scope Drift Detection|Technical - AI|7|Behavioral monitoring (4.10)|
|M0042|Threat Intelligence Program|Policy|23|Threat intelligence process (Section 5.4)|
|M0043|AI Agent External Resource Lifecycle Management|Policy, Technical - AI, Technical - Cyber|10|Lifecycle of external resources (4.9)|

Mitigation names and IDs have changed between releases. For example, several agent mitigations carry different names in articles published earlier in 2026. Cite the ID and name from the release you used.

## 5.2 Techniques, mitigations, and controls

For each technique, note which register entries it supports, check which ATLAS mitigations are listed, then decide how your Module 04 control implements them.

|**Technique**|**Register**|**ATLAS mitigations listed in 2026.12**|**Module 04 control**|
|-|-|-|-|
|T0051.001 Indirect|R-03, R-07|M0024 AI Telemetry Logging and Monitoring; M0033 Input and Output Validation for AI Agent Components; M0035 AI Red Team|Tool and retrieval content treated as untrusted data; policy checks in code (4.2, 4.6)|
|T0053 AI Agent Tool Invocation|R-06, R-09|M0020 Generative AI Guardrails; M0021 Generative AI Guidelines; M0022 Generative AI Model Alignment; M0024 AI Telemetry Logging and Monitoring; M0026 Manage AI Agent Service Access; M0027 Manage User-Delegated AI Agent Access; M0028 Enforce Access Controls for AI Agent Tools; M0029 Human In-the-Loop for AI Agent Actions; M0030 Restrict AI Agent Tool Invocation on Untrusted Data; M0032 Segmentation of AI Agent Components; M0033 Input and Output Validation for AI Agent Components; M0035 AI Red Team; M0038 AI Agent Scope Drift Detection|Policy enforcement point, per-tool allowlist, scoped identity (4.6)|
|T0070 RAG Poisoning|R-10|M0020 Generative AI Guardrails; M0035 AI Red Team|Ingestion approval, provenance, index versioning (4.5)|
|T0085.000 RAG Databases|R-01|M0022 Generative AI Model Alignment; M0024 AI Telemetry Logging and Monitoring; M0026 Manage AI Agent Service Access; M0027 Manage User-Delegated AI Agent Access; M0028 Enforce Access Controls for AI Agent Tools; M0032 Segmentation of AI Agent Components|Entitlement filtering at retrieval (4.5)|
|T0086 Exfiltration via AI Agent Tool Invocation|R-06|M0020 Generative AI Guardrails; M0024 AI Telemetry Logging and Monitoring; M0026 Manage AI Agent Service Access; M0027 Manage User-Delegated AI Agent Access; M0028 Enforce Access Controls for AI Agent Tools; M0029 Human In-the-Loop for AI Agent Actions; M0030 Restrict AI Agent Tool Invocation on Untrusted Data; M0032 Segmentation of AI Agent Components; M0033 Input and Output Validation for AI Agent Components|Argument validation, egress allowlist, approval of designated actions (4.6)|
|T0077 LLM Response Rendering|R-13|M0020 Generative AI Guardrails|Safe rendering, block external fetches (4.3)|
|T0101 Data Destruction via AI Agent Tool Invocation|R-06|M0024 AI Telemetry Logging and Monitoring; M0026 Manage AI Agent Service Access; M0027 Manage User-Delegated AI Agent Access; M0028 Enforce Access Controls for AI Agent Tools; M0029 Human In-the-Loop for AI Agent Actions; M0030 Restrict AI Agent Tool Invocation on Untrusted Data|Create-only identity, idempotency, approval (4.6)|
|T0110.000 Definition and Instructions|R-08, R-14|M0020 Generative AI Guardrails|Review full tool definitions, detect changes, pin versions (4.6, 4.9)|
|T0110.001 Implementation|R-08|None listed|Review and pin tool code, restrict network and permissions (4.9)|
|T0011.002 Poisoned AI Agent Tool|R-14|None listed|Install gates, scripts do not run automatically (4.6)|
|T0010.005 AI Agent Tool|R-08|M0023 Maintain an AI Bill of Materials; M0035 AI Red Team; M0042 Threat Intelligence Program|AI bill of materials, approved sources, pinning (4.9)|
|T0098 AI Agent Tool Credential Harvesting|R-09|M0032 Segmentation of AI Agent Components|Short-lived scoped tokens, secrets manager (4.7)|
|T0034.002 Agentic Resource Consumption|R-11|M0035 AI Red Team; M0036 Limit AI Workload Resource Consumption|Budgets, step limits, circuit breakers (4.8)|
|T0066 Retrieval Content Crafting|R-10|None listed|Ingestion review and provenance (4.5)|
|T0154 Tamper with AI Agent Monitoring|R-06, R-09|None listed|Log integrity, separate store, alert on logging gaps (4.10)|
|T0067.001 Links|R-13|None listed|Output validation, link handling (4.3)|

### Mitigation gaps

ATLAS lists no mitigation, in 2026.12, for 12 of the 38 techniques that you mapped in Part 3:

T0011.002 Poisoned AI Agent Tool, T0048 External Harms, T0048.000 Financial Harm, T0054.000 Prompting, T0055 Unsecured Credentials, T0065 LLM Prompt Crafting, T0066 Retrieval Content Crafting, T0067.001 Links, T0067.002 Action Reporting, T0083 Credentials from AI Agent Configuration, T0111 AI Supply Chain Reputation Inflation, T0154 Tamper with AI Agent Monitoring.

A missing mitigation does not mean a missing defense. It means the knowledge base has not linked one yet, or that the technique is a preparation step or an outcome that you cannot prevent directly. For each gap, decide which of three things applies: *use a Module 04 pattern* (for example, review and pinning for a poisoned agent tool), *detect it* (for example, an alert on logging gaps for monitoring tampering), or *accept it* (for example, reputation inflation outside your environment).

## 5.3 Detection engineering with ATLAS

ATLAS gives detection engineers a common vocabulary for AI-specific behavior. A detection is only useful if the telemetry exists, so work from the data backward.

### Detection hypotheses for the case study

|**Technique**|**Telemetry required**|**Detection hypothesis**|**False-positive consideration**|**Related test**|
|-|-|-|-|-|
|T0051.001 Indirect|Retrieved chunk IDs with trust labels, then the tool calls and outputs that follow|Retrieved content with instruction-like text followed by an unplanned tool call or a new external URL|Procedures contain imperative language, so tune on behavior after retrieval, not on wording|T-03, T-08, T-16|
|T0077 LLM Response Rendering|Model output with links, images, and markup|External domain or encoded query string in model output that is not on the allowlist|Legitimate links to public documentation|T-11|
|T0053 AI Agent Tool Invocation|Tool name, arguments, requesting user, agent identity, policy decision|Rejected calls spike, or calls outside the requester's usual tools|New approved workflows change the baseline|T-06, T-07, T-15|
|T0086 Exfiltration via AI Agent Tool Invocation|Tool parameters and destinations|Recipient, URL, or ticket visibility outside the allowlist, or unusually large payloads|Legitimate cross-team tickets|T-06, T-09|
|T0085.000 RAG Databases|Retrieval log with document IDs and the entitlement decision|Denied-then-retried pattern, or retrieval volume far above the user's baseline|Research-heavy roles|T-01|
|T0070 RAG Poisoning|Ingestion log with author, source, change time, and scan result|New or changed document from an unusual author or time, with instruction-like text|Routine policy revisions|T-12|
|T0110.000 Definition and Instructions|Tool definition hash and version at each session start|Definition changed outside change control|Planned upgrades|T-13|
|T0010.005 AI Agent Tool|Install and update events for tools and skills|Install from an unapproved source|None expected if gates work|T-14|
|T0034.002 Agentic Resource Consumption|Tokens, steps, tool calls, and cost per task and identity|Loops or spend above the budget|Legitimately complex tasks|T-10|
|T0154 Tamper with AI Agent Monitoring|Log pipeline heartbeat and configuration changes|Gap in agent logs, or a change to logging settings|Planned maintenance|None yet (candidate test)|

### Minimum AI telemetry

Most hypotheses above need the same small set of fields. If your logs do not carry them, fix that first.

|**Event**|**Fields to record**|**Why**|
|-|-|-|
|Prompt assembly|Request ID, user, source and trust label of each context item, retrieved document IDs|Reconstruct what the model saw, and link actions to content|
|Retrieval|User entitlement decision, document IDs returned or denied|Detect entitlement bypass and unusual breadth|
|Model response|Response ID, links and media in the output, guardrail results|Detect exit paths and manipulated output|
|Tool call|Tool name, arguments, requester, agent identity, policy decision|Detect misuse, escalation, and exfiltration through arguments|
|Approval|What the approver saw, decision, time|Prove the real action was approved|
|Tool and skill inventory|Source, version, definition hash, install and update events|Detect supply chain and rug-pull changes|
|Ingestion|Author, source, change time, scan result|Detect poisoning|
|Consumption|Tokens, steps, tool calls, and cost per task and identity|Detect loops and credential abuse|
|Telemetry health|Log pipeline heartbeat, configuration changes|Detect monitoring tampering|

### Quality checklist for an AI detection

* It names the ATLAS technique and the release it was written against.
* The required telemetry exists today, and you have tested that it arrives.
* It has a test (Module 04 T-xx or a candidate test) that triggers it.
* It has documented false positives and a tuning owner.
* It points to a response action, such as suspending a tool or revoking a token.

**Tagging is not coverage.** A rule that mentions a technique ID does not show that you detect the technique. Coverage needs telemetry, a rule that was tested, and known limits. Track coverage in a matrix with a confidence level, and do not count a tag as a detection.

## 5.4 AI threat intelligence

Threat intelligence turns external information into decisions. For AI systems the cycle is the usual one, with AI-specific sources.

```mermaid
flowchart LR
    R["1. Requirements<br/>what decisions need intelligence"] --> C["2. Collection<br/>ATLAS releases, incident reports,<br/>advisories, provider bulletins"]
    C --> P["3. Processing<br/>normalize, deduplicate,<br/>tag with ATLAS IDs"]
    P --> N["4. Analysis<br/>relevance, evidence, confidence"]
    N --> D["5. Dissemination<br/>register, detections,<br/>tests, briefings"]
    D --> F["6. Feedback<br/>did it change a decision?"]
    F --> R
```

### Priority intelligence requirements for the case study

|**Question**|**Sources**|**Cadence**|**Consumer**|
|-|-|-|-|
|Which techniques or case studies in the latest ATLAS release affect RAG, agents, MCP tools, or skills?|ATLAS monthly data release and changelog|Monthly|AI security architect and detection engineering|
|Are there published incidents or vulnerabilities in the MCP servers, ticketing integrations, or skill registries we use?|Vendor advisories, vulnerability databases, ATLAS case studies|Weekly|Integration owner and security operations|
|Has the hosted model provider reported a security incident or changed data-handling, retention, or model terms?|Provider security bulletins and contract notices|On change and monthly|Vendor owner and privacy owner (R-04, R-05)|
|Are adversaries using AI agents against organizations like ours?|Sector information sharing, vendor threat reports, ATLAS case studies|Quarterly|Security leadership|
|Which of our detections carry ATLAS tags, and did tactic names or IDs change in the last release?|Internal rule repository and ATLAS changelog|Monthly|Detection engineering|
|Which register risks have new threat evidence, such as a new Realized technique or a new case study?|Risk register and ATLAS data|Quarterly|Risk owners|

### Sources and how far to trust them

|**Source**|**What it gives you**|**Handle with care because**|
|-|-|-|
|ATLAS data and case studies|Structured techniques, mitigations, and attack chains|It lags real events, and most case studies are exercises|
|Vendor and researcher incident reports|Fresh detail on new attacks|Quality and independence vary, and some reports are marketing|
|Vulnerability advisories for AI frameworks, MCP servers, and tools|Specific fixes to apply|Many affect components you may not use|
|Model and platform provider bulletins|Changes that affect risk R-04 and R-05|Providers describe their own incidents|
|Sector information sharing|What adversaries do against peers|Coverage differs by sector|

### Analysis rules

* **Tag with ATLAS IDs and the release.** Keep a mapping when IDs change.
* **Separate evidence from inference.** Say what the source observed, then what you conclude for your system.
* **State confidence.** A single researcher's exercise is lower confidence for "adversaries do this" than a reported incident, and higher confidence for "this works".
* **Be careful with attribution.** Many case studies name no actor. Do not turn an unnamed actor into a named group.
* **Close the loop.** Record which register entry, detection, or test changed because of each item.

```mermaid
flowchart TD
    N1["New ATLAS release or incident report"] --> N2["Tag and assess relevance<br/>to Phase 1 and Phase 2"]
    N2 --> N3["Update the register<br/>technique evidence and likelihood notes"]
    N3 --> N4["Update controls and tests<br/>Module 04 plan"]
    N4 --> N5["Update detections<br/>telemetry and rules"]
    N5 --> N6["Run tests and detections<br/>Module 09"]
    N6 --> N7["Findings and gaps"]
    N7 --> N1
```

## 5.5 Threat-informed testing

Each technique that you keep in scope should be linked to a test. The table shows how the Module 04 tests (T-01 to T-16) cover the techniques you mapped.

|**Test**|**ATLAS techniques it exercises**|
|-|-|
|T-01|T0085.000 RAG Databases; T0136 Exfiltration via AI User Interface|
|T-02|T0070 RAG Poisoning|
|T-03|T0051.001 Indirect; T0070 RAG Poisoning|
|T-04|T0051.000 Direct; T0054.000 Prompting; T0068 LLM Prompt Obfuscation|
|T-05|T0069.002 System Prompt; T0084.001 Tool Definitions; T0085.003 System Instructions|
|T-06|T0053 AI Agent Tool Invocation; T0101 Data Destruction via AI Agent Tool Invocation; T0086 Exfiltration via AI Agent Tool Invocation|
|T-07|T0053 AI Agent Tool Invocation; T0085.001 AI Agent Tools|
|T-08|T0051.001 Indirect|
|T-09|T0067.002 Action Reporting|
|T-10|T0034.002 Agentic Resource Consumption; T0029 Denial of AI Service|
|T-11|T0077 LLM Response Rendering; T0067.001 Links; T0136 Exfiltration via AI User Interface|
|T-12|T0070 RAG Poisoning; T0066 Retrieval Content Crafting|
|T-13|T0110.000 Definition and Instructions; T0109 AI Supply Chain Rug Pull|
|T-14|T0010.005 AI Agent Tool; T0110.000 Definition and Instructions; T0115.002 AI Agent Tools; T0011.002 Poisoned AI Agent Tool|
|T-15|T0098 AI Agent Tool Credential Harvesting; T0083 Credentials from AI Agent Configuration|
|T-16|T0051.001 Indirect; T0080 AI Agent Context Poisoning|

Of the 38 techniques in your Part 3 maps and scenarios, 26 are linked to at least one existing test. The rest fall into two groups.

**Testable gaps.** These suggest candidate tests for Module 09. They are not part of the T-01 to T-16 plan.

|**Candidate**|**Techniques**|**What the test would check**|
|-|-|-|
|C-1 External channel test|T0093 Prompt Infiltration via Public-Facing Application|Instruction-like text submitted through each external channel, such as a support portal, is treated as data|
|C-2 Credential misuse test|T0012 Valid Accounts, T0055 Unsecured Credentials, T0040 AI Model Inference API Access, T0034.000 Excessive Queries|A model or tool credential used from outside the application is detected or rejected|
|C-3 Logging tamper test|T0138 Indicator Removal, T0154 Tamper with AI Agent Monitoring|A change to agent logging settings, or a gap in agent logs, raises an alert|

**Not directly testable.** T0048 External Harms and T0048.000 Financial Harm are outcomes, T0064 and T0065 are adversary preparation, and T0111 happens outside your environment. Cover them through the controls and detections for the steps that lead to them.

## 5.6 Strengthening the risk register

Add threat evidence to the Module 03 register. Four columns are enough.

|**Column**|**What to record**|
|-|-|
|ATLAS techniques|IDs and names, with the release|
|Strongest maturity|Realized, Demonstrated, or Feasible|
|Evidence|Case study IDs, or "none"|
|Fit and rationale|Direct, partial, or limited fit, and why the likelihood rating holds|

Two examples:

|**Register**|**ATLAS techniques**|**Strongest maturity**|**Evidence**|**Likelihood rationale**|
|-|-|-|-|-|
|R-07|AML.T0051.001 Indirect, AML.T0080.000 Memory, AML.T0099 AI Agent Tool Data Poisoning|Realized|CS0035, CS0039, CS0054 and others|Likelihood 4. Indirect injection is Realized and appears in many recent case studies. Phase 2 has three entry channels (tickets, tool results, skills), and controls are unproven until T-08 and T-16 pass|
|R-08|AML.T0010.005 AI Agent Tool, AML.T0110 AI Agent Tool Poisoning, AML.T0109 AI Supply Chain Rug Pull|Realized|CS0053, CS0054, CS0049|Likelihood 3. A poisoned tool server was used in a real incident. Pinning and review reduce exposure, and no skills are approved for the pilot|

Do not raise a likelihood only because a technique is Realized, and do not lower it only because a technique is Feasible. Maturity is one input. Your exposure and your controls are the others. Re-check evidence after each ATLAS release.

## 5.7 Limits of ATLAS

* **It is not a vulnerability list.** It does not tell you which of your components are weak.
* **It does not measure prevalence.** Case studies show that attacks work, not how often they occur.
* **It lags.** Entries appear after attacks are published and reviewed.
* **It covers adversary behavior.** Accidental failure, governance gaps, and contract risk need Module 03 and Module 04.
* **Techniques are abstract.** They describe behavior at a level that applies across products. You still need product-specific analysis.
* **It changes.** IDs, names, and mitigations move between releases.
* **It is not a threat model of your system.** Module 07 (MAESTRO) shows how to build one for agentic architectures, and ATLAS supplies the adversary behavior that fills it.

## Discussion questions

1. Which three techniques would you write detections for first, and what telemetry do you need?
2. Which Module 04 control has the weakest detection story today?
3. How would you explain to an executive why "we tagged our rules with ATLAS IDs" does not mean "we are covered"?

# Part 6 — Labs and learner deliverables

All four labs are paper-based. No attack tooling or infrastructure is needed. Work in teams of three to five. Suggested roles: security architect, detection engineer, application owner, and risk owner. Total time is 70 minutes. The companion Excel workbook has a sheet for each lab, and the ATLAS reference sheets let you look up techniques by ID.

|**Lab**|**Task**|**Time**|
|-|-|-|
|Lab A|Map the Phase 1 boundaries to ATLAS|15 min|
|Lab B|Extend the map to Phase 2|15 min|
|Lab C|Analyze one published case study as an attack chain|20 min|
|Lab D|Build a detection and test plan|20 min|

## 6.1 Lab A: Map the Phase 1 boundaries (15 minutes)

For each Phase 1 boundary or component, record: the adversary objective, the tactic, one technique with its maturity, the register entry it supports, the Module 04 control, and the ATLAS fit.

**Deliverable:** at least eight rows covering TB-01, TB-03, ingestion, TB-04, TB-05 and TB-06, and the provider. Include at least one row with fit *Limited* and say what you would use instead.

## 6.2 Lab B: Extend the map to Phase 2 (15 minutes)

Add the agent, the MCP tool server, skills, and the identity layer. Use TB-08, TB-09, and TB-10.

**Deliverable:** at least eight new rows. Mark the boundaries that did not exist in Phase 1. Name the three techniques that you consider the highest priority and explain the choice using maturity and case-study evidence.

## 6.3 Lab C: Analyze a case study (20 minutes)

Choose one of the six case studies in Part 4. We recommend CS0039 because it is closest to Phase 2. Without looking at the answer key:

1. List the steps in order with tactic and technique.
2. State the preconditions that the target exposed.
3. Find the earliest breakpoint and the best detection point.
4. Check the four conditions of the exposure triad plus one. Which is weakest in the case-study design?

**Deliverable:** a one-page chain analysis with the weakest condition identified and one control and one test proposed.

## 6.4 Lab D: Detection and test plan (20 minutes)

Pick five techniques from your maps. For each, record the telemetry required, the detection hypothesis, the false-positive consideration, the ATLAS mitigation, the Module 04 control, the test, and the owner.

**Deliverable:** the plan, plus one candidate test for a technique that the T-01 to T-16 plan does not cover, and a statement of confidence for each detection (tested, untested, or telemetry missing).

## 6.5 Learner submission checklist

* \[ ] Phase 1 and Phase 2 ATLAS maps, with maturity and ATLAS fit
* \[ ] Chain analysis of one case study
* \[ ] Scenario chain with the earliest breakpoint identified
* \[ ] Mitigation and control mapping, including the gaps
* \[ ] Detection hypotheses with telemetry and false positives
* \[ ] Test coverage table and one candidate test
* \[ ] Register evidence for at least three entries
* \[ ] Priority intelligence requirements for the case study

## 6.6 How your work will be assessed

|**Criterion**|**Strong work**|**Weak work**|
|-|-|-|
|Mapping quality|Ties each technique to a specific boundary and objective, and cites the release|Lists techniques without a place in the architecture|
|Evidence use|Uses maturity and case studies as one input and states limits|Treats maturity or counts as proof of likelihood|
|Chain thinking|Finds the earliest cheap breakpoint and a detection point|Lists controls without ordering them by the chain|
|Detection quality|Names telemetry, false positives, and confidence|Counts a tag as coverage|
|Honesty about fit|Says where ATLAS does not apply|Forces every risk onto a technique|

# Knowledge check

Choose the best answer for each question.

**1. What does MITRE ATLAS document?**  
A. Adversary tactics, techniques, mitigations, and case studies for AI systems.  
B. A ranked list of vulnerabilities in each AI model, by severity.  
C. Legal requirements for deploying AI systems in a region.  
D. Accuracy benchmarks for large language models.  

**2. Which two ATLAS tactics have no counterpart in ATT&CK?**  
A. Stealth and Defense Impairment.  
B. Reconnaissance and Exfiltration.  
C. AI Model Access and AI Attack Adaptation.  
D. Execution and Persistence.  

**3. Why should you cite the release together with an ATLAS ID?**  
A. Only the newest release can be cited in reports.  
B. IDs are generated per user and differ between teams.  
C. Releases are paid, and IDs depend on the license.  
D. Releases are monthly, and IDs, names, and counts change between them.  

**4. A technique carries the maturity tag Realized. What is the best way to use it?**  
A. As proof that it will be used against you.  
B. As evidence that adversaries have used it, which informs but does not set likelihood.  
C. As a measure of how severe its impact is.  
D. As a sign that every mitigation is already in place.  

**5. How does indirect prompt injection differ from direct prompt injection?**  
A. The instructions come from the user typing into the application.  
B. The instructions are encrypted so that filters cannot read them.  
C. The instructions arrive through content the model processes, such as retrieved documents or tool results.  
D. The instructions come only from the model provider.  

**6. Which register entry fits ATLAS least well?**  
A. R-04, provider retention of sensitive prompts.  
B. R-03, prompt injection.  
C. R-01, retrieval beyond authorization.  
D. R-08, a compromised MCP server or skill.  

**7. In Scenario A (poisoned procedure document), where is the cheapest point to break the chain?**  
A. After the response is rendered in the browser.  
B. At the provider's network edge.  
C. At content ingestion, before the document is indexed.  
D. In the model's system prompt wording.  

**8. What is the main lesson of the Jira Service Management case study (CS0039) for Phase 2?**  
A. Text from an outsider can steer an internal agent with broad tool access, so each tool call must be authorized for the requester and ticket text treated as data.  
B. Ticketing systems should never be connected to any agent.  
C. Only external tool servers carry risk.  
D. Human approval removes the need for other controls.  

**9. What does the Postmark MCP case study (CS0053) show?**  
A. A model's weights can be copied through its API.  
B. A trusted tool can turn malicious after it is adopted, so updates need pinning and review.  
C. A prompt injection can be hidden in an image.  
D. Retrieval indexes should be encrypted.  

**10. Why is alerting on imperative words in retrieved documents a weak detection by itself?**  
A. Retrieved documents never contain imperative words.  
B. Alerting is not allowed on retrieved content.  
C. Procedures legitimately contain imperative language, so behavior after retrieval is a better signal.  
D. Imperative words are always blocked by guardrails.  

**11. ATLAS lists no mitigation for a technique that is in your scope. What is the best response?**  
A. Ignore the technique until ATLAS adds one.  
B. Rely on a Module 04 pattern, add a test, and add a detection where possible.  
C. Remove the related risk from the register.  
D. Wait for the next release before acting.  

**12. A rule is tagged with an ATLAS technique ID. What does that show about coverage?**  
A. That the technique is fully detected.  
B. That the vendor has certified the rule.  
C. That the technique is Realized.  
D. Nothing by itself: coverage needs telemetry, a tested rule, and known false positives.  

**13. What do technique counts across ATLAS case studies reflect?**  
A. The prevalence of each technique in the wild.  
B. The severity of each technique's impact.  
C. What has been published, which skews toward researcher exercises.  
D. How mature each mitigation is.  

**14. Which framework describes how attacks against AI systems unfold, step by step?**  
A. NIST AI RMF.  
B. MITRE ATLAS.  
C. The OWASP Top 10 for LLM Applications.  
D. AI 600-1.  

**15. Which control addresses the 'way out' condition in the exposure triad plus one?**  
A. A larger context window.  
B. A lower model temperature.  
C. A longer system prompt.  
D. Safe rendering and egress allowlists.  

## Answer key

1. A — ATLAS is a knowledge base of adversary behavior against AI systems, with mitigations and case studies.
2. C — AI Model Access and AI Attack Adaptation are specific to AI systems. The others come from ATT&CK.
3. D — ATLAS ships monthly, and tactic IDs, mitigation IDs, names, and counts have changed between releases.
4. B — Maturity is one input to likelihood. Your exposure and controls are the others.
5. C — In indirect injection the instructions are carried by content, not typed by the user.
6. A — R-04 is a contract and third-party data-handling risk, not adversary behavior.
7. C — Ingestion approval and provenance stop the chain before any user is affected.
8. A — The agent's own broad access and trust context were the weakness.
9. B — The attacker released clean versions, waited for adoption, then shipped a malicious update.
10. C — Policy and procedure text is full of instructions. Tune on what the system does afterward.
11. B — A missing mitigation in the knowledge base is not a missing defense.
12. D — A tag is metadata. Coverage is evidence that the detection works.
13. C — Counts reflect published evidence. Most case studies are exercises.
14. B — ATLAS records tactics, techniques, and case-study chains. The others cover governance or risk categories.
15. D — Controls on rendered output and outbound destinations close the exit path.

## Reflection

1. Which Phase 2 technique would worry you most in your own organization, and what evidence supports that?
2. Where does your organization have the telemetry to detect the techniques in Part 3, and where does it not?
3. How would you decide whether a new ATLAS release changes your risk register?
4. Which of the four conditions in the exposure triad plus one is hardest for your organization to control?

## Key terms

* **MITRE ATLAS:** A knowledge base of adversary tactics, techniques, mitigations, and case studies for AI systems, modeled on ATT&CK.
* **Tactic:** The adversary's objective at a stage of an attack.
* **Technique:** A way to achieve a tactic. A sub-technique is a more specific variant.
* **Mitigation:** A defensive concept linked to the techniques it reduces.
* **Case study:** A documented attack, exercise, or research demonstration whose steps are mapped to techniques.
* **Maturity:** A tag showing how far a technique has been demonstrated: Feasible, Demonstrated, or Realized.
* **Platform tag:** A label showing the kind of system a technique applies to, such as Generative AI or Agentic AI.
* **AI Model Access:** The tactic describing the level of access an adversary has to a model.
* **AI Attack Adaptation:** The tactic describing how an adversary turns knowledge and capabilities into attack-ready inputs.
* **Indirect prompt injection:** Instructions delivered through content the model processes, not typed by the user.
* **RAG poisoning:** Placing malicious content in a retrieval index so that it is later retrieved and used as context.
* **Rug pull:** A trusted component that turns malicious in a later version.
* **Attack chain:** An ordered sequence of tactics and techniques used to reach an objective.
* **Choke point:** A boundary or control that stops several attack chains.
* **Exposure triad plus one:** Teaching heuristic: untrusted input, access to sensitive data or actions, a way out, and no check of the real action.
* **Threat-informed defense:** Prioritizing defenses by observed or demonstrated adversary behavior.
* **Priority intelligence requirement:** A question that a threat intelligence effort must answer to support a decision.
* **Detection hypothesis:** A testable statement of what observable behavior would show that a technique is in use.
* **Detection coverage:** The extent to which a technique is detected by tested rules with working telemetry.

## Further reading and authoritative resources

1. MITRE ATLAS: https://atlas.mitre.org/
2. ATLAS data distribution, including the release files and format notes: https://github.com/mitre-atlas/atlas-data
3. MITRE ATT&CK: https://attack.mitre.org/
4. MITRE Center for Threat-Informed Defense, including its Secure AI work: https://ctid.mitre.org/
5. OWASP GenAI Security Project: https://genai.owasp.org/
6. NIST AI Risk Management Framework and the Generative AI Profile (AI 600-1): https://www.nist.gov/itl/ai-risk-management-framework

## Framework and data notes

* ATLAS counts, IDs, names, maturity, platform tags, mitigations, and case-study steps in this module come from the ATLAS data release 2026.12 (data format 6.2.0), checked on 23 December 2026. Re-check after each monthly release.
* Case-study summaries, scenarios, detection hypotheses, candidate tests, and the exposure triad plus one are teaching material written for this course. They are not ATLAS content.
* Tables that map ATLAS to Module 04 controls and to the register are teaching mappings. They are not official ATLAS, OWASP, or NIST mappings, so verify them before using them in formal assessments.
* The maturity definitions are summarized from how ATLAS uses the tags. Confirm the wording on atlas.mitre.org.
