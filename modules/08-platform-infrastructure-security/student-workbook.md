# Module 08: AI Platform and Infrastructure Security Architecture

## Student Workbook and Practical Exercises

**Program:** AI Security Architecture, Threat Modeling and Enterprise Risk Management  
**Audience:** Security architects, cybersecurity professionals, detection engineers, AI/ML practitioners, risk and compliance professionals, technology leaders, and executives.

## Module purpose

Module 07 followed threat chains across the seven MAESTRO layers and found where they are cheapest to break. This module designs the **platform controls** that break them. It covers the parts of the architecture that sit under and around the application: the AI gateway, the isolated runtime for tools, the supply chain for models and components, the compute and network layer, and the data pipelines that feed the system.

Module 04 taught the defensive engineering patterns inside the application. This module asks a different question: **where do those controls live, who owns them, and what happens when someone goes around them?** Module 09 then tests the controls designed here.

**Case study reminder:** A financial-services organization runs an enterprise assistant that answers employee questions about operating procedures. Phase 1 is a read-only retrieval assistant. Phase 2 adds an agent that creates tickets through an MCP tool server. In this module you also meet **Variant B**, in which the organization hosts the model itself, so that compute and network design has something to attach to.

**Framework currency (25 December 2026):** This module cites the OWASP Top 10 for LLM Applications 2026 (the edition used in Module 04), MITRE ATLAS techniques as used in Module 05, the OWASP MCP Security Cheat Sheet, the MCP security best practices page, the OpenSSF and Sigstore model signing project, and the Confidential Computing Consortium definition. Sources are listed in the reading list. Everything else, including the control placement, the gateway rules, the sandbox profile, the assurance ladder, the new risks, and all scores, is **teaching material written for this course**. It is not a standard.

**Lab note:** All labs are paper-based. No attack tooling is needed.

## Learning outcomes

By the end of this module, you should be able to:

1. Draw the platform planes of an enterprise AI system and place controls on them with the boundary each one protects.
2. Compare central, distributed, and hybrid enforcement for an AI gateway and name the bypass paths for each.
3. Write gateway rules for input, output, tool calls, budgets, and routing, and state what each rule cannot catch.
4. Specify an isolated runtime profile for a tool server, generated code, or a browser step.
5. Build an inventory of the models, tools, skills, datasets, and images in a system and rate the assurance level of each.
6. Explain what model signing proves and what it does not.
7. Describe the compute and network design for a self-hosted model and the controls against model extraction.
8. Design ingestion gates, redaction, and lineage for data pipelines.
9. Define and score the new risks R-15 to R-18 and link them to controls and candidate tests for Module 09.

## Module map

|**Part**|**Title**|**Suggested time**|**Focus**|
|-|-|-|-|
|Part 1|Platform reference architecture|35 min|Planes, control placement, new risks R-15 to R-18|
|Part 2|AI gateways and guardrail layers|60 min|Central versus distributed enforcement, rules, bypass paths|
|Part 3|Sandboxing and execution isolation|55 min|Isolating tool servers, generated code, browsers, and outbound calls|
|Part 4|Model and component supply chain|55 min|Inventory, provenance, signing, vetting, change control|
|Part 5|Compute and network security|50 min|Variant B, private endpoints, confidential computing, model extraction|
|Part 6|Data pipelines|40 min|Ingestion gates, redaction, lineage, poisoning|
|Part 7|Labs and assessment|40 min|Four labs, knowledge check, reflection|
||Breaks|25 min||
||**Total**|**6 hours**||

---

# Part 1: Platform reference architecture

## How Part 1 flows

Part 1 builds one idea in five steps. Each section uses what the one before it taught.

```mermaid
flowchart LR
    S1["1.1 Why a platform view<br/>the problem"]
    S2["1.2 What a plane is<br/>the vocabulary"]
    S3["1.3 The Phase 2 picture<br/>the vocabulary drawn"]
    S4["1.4 Control placement<br/>controls put on the picture"]
    S5["1.5 New risks<br/>what the controls reveal"]
    S1 --> S2 --> S3 --> S4 --> S5
```

*Figure 1. The flow of Part 1.*

In short: 1.1 gives the problem. 1.2 gives you the word "plane". 1.3 shows the case study drawn with planes. 1.4 puts controls on that drawing. 1.5 shows that a few controls protect against things the register does not yet name, so we add those risks.

## 1.1 Why a platform view

An application can have good prompts, good retrieval filters, and good output handling, and still be exposed. A second application calls the model with a copied key. The tool server runs with the rights of its host. A model file was downloaded from an unknown place. None of these is a flaw in the application's logic. They are flaws in what sits **under and around** it. We call that the **platform**.

Modules 02 to 07 looked mostly at the application: its zones, its boundaries, its threats. This module looks at the shared services that every application depends on. The question changes from "what could go wrong inside this application?" to "what keeps every application on this platform in a safe state, and who is responsible for it?"

A platform view answers four questions for every control:

1. Which plane does it live on? (Section 1.2 explains the word.)
2. Which trust boundary does it protect?
3. Which risk in the register does it reduce?
4. Who owns it, and who is told when it fails?

## 1.2 What a plane is

You already know two ideas from Module 02:

* A **trust zone** is a **place**. It is an area of the architecture where systems share the same level of trust, such as Z3 Enterprise Data or Z7 Tool Integration.
* A **trust boundary** is a **crossing**. It is where data moves from one zone to another, such as TB-04, the prompt going out to the model.

Zones and boundaries answer the question **where**. They do not answer the question **what job does this do, and who looks after it?** For that we need a third idea.

A **plane** is a **group of related functions that do one job for the whole system**, usually with one team that owns them. A plane is not a place. It is a **service that runs across several zones**.

**An office building as an example.** The floors and rooms are the zones. Some rooms are open to visitors and some are locked. The doors between them are the boundaries. Now think about what keeps the whole building working: the door access system, the mail room, the power supply, and the cameras. Each does one job, each has one owner, and each reaches into many rooms. These are the planes. If the door access system is badly set up, every floor is affected, even though no single room is at fault.

The same is true in an AI platform. The **AI gateway plane** does one job: it decides whether a model call is allowed, and it sits on the path from many applications to many models. The **observability plane** does one job: it records what happened, across all zones. A flaw in either affects everything that relies on it.

Three reasons to use planes:

1. **Ownership.** Each plane has a team. A control that belongs to no plane belongs to no one.
2. **Reach.** A control on one plane protects many zones at once. A weakness on one plane exposes many zones at once.
3. **Review.** You can ask one question per plane ("Is this model call allowed, and within limits?") and check that someone can answer it.

**Planes and zones together.** A zone is where something lives. A plane is what job it does. A single component sits in one zone and on one plane. The MCP tool server is in zone Z7 and on the **tool execution** plane. The vector database is in zone Z3 and on the **data** plane. One plane, **platform**, is different: it has no single box, because it is what every other plane runs on.

The table lists the nine planes used in this module. Read the second column first. It is the question the plane exists to answer.

|**Plane**|**The question it answers**|**What it holds**|**Zones**|**Boundaries**|**Typical owner**|
|-|-|-|-|-|-|
|Edge|Who is asking, and how do they get in?|Users, browsers, the application entry point, sign-in|Z1, Z2|TB-01|Application owner|
|AI gateway|Is this model call allowed, and within limits?|Provider keys, budgets, input and output checks, model allowlist|Z2 (new control point)|TB-04, TB-05|Platform owner|
|Agent runtime|What may the agent do next, and for whom?|Planner, policy enforcement point, orchestration|Z2|TB-08, TB-10|AI engineering owner|
|Tool execution|Where do actions really run, and how far can they reach?|MCP tool server, skills, code and browser tools|Z7|TB-08, TB-09, TB-10|Tool or operations owner|
|Model|Which model answers, and who runs it?|Hosted model, or self-hosted inference in Variant B|Z4 or internal|TB-04, TB-05|Platform owner, or vendor manager for a hosted model|
|Data|What does the system know, and where did it come from?|Vector database, SharePoint, the ingestion pipeline|Z3|TB-03|Data or policy owner|
|Artifact and supply chain|What did we deploy, and can we prove where it came from?|Registries, signed and pinned artifacts, the inventory|Build and deploy|Not a runtime boundary|Platform and engineering owners|
|Platform|What do all the other planes run on?|Compute, network, secrets, key management|All zones|All|Infrastructure and security owners|
|Observability|What happened, and can we prove it?|Logs, audit trail, SIEM|Z5|TB-07|SOC or detection owner|

These planes are a teaching device for this course. Other organizations use different names, and the words "control plane" and "data plane" in networking and cloud documents have a narrower meaning. What matters is the habit: group controls by the job they do, and give each group an owner.

*The next section draws the case study using these planes.*

## 1.3 The Phase 2 platform diagram

Section 1.2 gave you the vocabulary. This section uses it. The diagram redraws the Phase 2 system from Module 07. The new parts are the **AI gateway**, the **isolated runtime** around the tool server, and the **artifact registry**.

```mermaid
flowchart LR
    U["Employee (Z1)"]
    subgraph APP["Z2 Enterprise Application"]
        AP["Application and API"]
        AG["Agent runtime<br/>and policy enforcement point"]
    end
    GW["AI gateway<br/>keys, budgets, checks, model allowlist"]
    subgraph MOD["Model plane"]
        HM["Hosted model (Z4)"]
        SM["Self-hosted model<br/>(Variant B)"]
    end
    subgraph TOOLS["Z7 Isolated runtime"]
        MCP["MCP tool server"]
    end
    TK["Ticketing API (Z8)"]
    D[("Z3 Data<br/>vector database, SharePoint")]
    REG["Artifact registry<br/>signed and pinned"]
    LOG[("Z5 Audit trail")]
    U --> AP
    AP --> AG
    AG -->|"TB-04"| GW
    GW --> HM
    GW --> SM
    AG -->|"TB-08"| MCP
    MCP -->|"TB-09"| TK
    AG --> D
    REG -.->|"verify before deploy"| MCP
    REG -.->|"verify before deploy"| SM
    GW -.-> LOG
    MCP -.-> LOG
```

*Figure 2. Platform controls around the Phase 2 system.*

**How to read it.** Solid arrows are the normal flow of a request. Dotted arrows are control or record flows. Labels such as TB-04 are the trust boundaries from Module 02. Grouped outlines are zones. Each box belongs to one plane, as the table shows.

|**Box in the diagram**|**Plane**|**What is new compared with Module 07**|
|-|-|-|
|Employee, Application and API|Edge|Nothing|
|Agent runtime and policy enforcement point|Agent runtime|Nothing. It still decides what the agent may do|
|AI gateway|AI gateway|New control point on the path to the model (TB-04, TB-05)|
|Hosted model, Self-hosted model|Model|Variant B is new|
|MCP tool server|Tool execution|Now inside an isolated runtime|
|Vector database and SharePoint|Data|Nothing in the picture. Part 6 adds gates|
|Artifact registry|Artifact and supply chain|New. Nothing is deployed unless it is verified here|
|Audit trail|Observability|Now also receives gateway and tool events|
|Ticketing API|Not a platform plane|It is the system being acted on, in zone Z8|

The Platform plane (compute, network, secrets) has no box. It runs underneath all of them.

*The next section lists the controls that sit on these planes.*

## 1.4 Control placement

A **control** is something that reduces a risk: a rule, a setting, a check, or a piece of infrastructure. **Placing** a control means answering the four questions from Section 1.1 for it: which plane, which boundary, which risk, which owner.

The table lists thirteen platform controls for the case study. Most come from patterns you met in Module 04, now placed on a plane. Two are new in this module (C06 and C07).

**How to read the table.**

* **Control** is what is done, written as a short statement.
* **Plane** and **Boundary** say where it sits on Figure 2.
* **Register link** names the risks it reduces. These are risk IDs from Modules 03 and 04, plus R-15 to R-18, which Section 1.5 explains.
* **Module 04** points to the section that taught the underlying pattern.
* **What it does** says in plain words how it helps.

|**Control**|**Plane**|**Boundary**|**Register link**|**Module 04**|**What it does**|
|-|-|-|-|-|-|
|C01 Single enforced path to the model|AI gateway|TB-04|R-15, R-04|4.4|All model calls go through the gateway. Provider keys exist only there|
|C02 Budget and rate limits per user and per task|AI gateway|TB-04|R-11, R-18|4.8|Limits and alerts before cost or extraction patterns grow|
|C03 Input and output inspection|AI gateway|TB-04, TB-05|R-03, R-12, R-13|4.4|Probabilistic, so never the only control|
|C04 Model allowlist and version pin|AI gateway|TB-04|R-05, R-17|4.9|Only approved model versions can be called|
|C05 Tool-call policy at the enforcement point|Agent runtime|TB-08|R-09, R-06|4.6, 4.7|Identity and arguments checked before the call|
|C06 Isolated runtime for the tool server|Tool execution|TB-08, TB-09|R-16, R-08|4.6|New in this module: container or stronger isolation, no ambient credentials|
|C07 Egress allowlist for tools|Tool execution|TB-09, TB-10|R-16, R-07|4.6|Outbound calls only to approved destinations through a proxy|
|C08 Source allowlist and hash pins for artifacts|Artifact and supply chain|None|R-17, R-14|4.9|Nothing is deployed that is not in the inventory|
|C09 Signature verification before deploy|Artifact and supply chain|None|R-17|4.9|Proves origin and unchanged content, not safety|
|C10 Private endpoints and segmentation|Platform|TB-04|R-18, R-15|4.7|No public inference endpoint, separate zones|
|C11 Secrets in a vault with scoped, short-lived credentials|Platform|TB-08|R-09, R-16|4.7|No keys in images, prompts, or logs|
|C12 Ingestion gates with approval and lineage|Data|TB-03|R-10, R-04|4.5|Source approval, redaction, record of origin per chunk|
|C13 Audit trail for gateway and execution events|Observability|TB-07|R-15, R-16|4.10|Who, what, which tool, which model version|

**Three controls walked through.**

* **C01, a single enforced path to the model.** It lives on the AI gateway plane and protects TB-04. It reduces R-15 (the gateway being skipped) and R-04 (prompts leaving to a third party without checks). If it fails, someone can call the model with their own key and none of the other gateway controls apply.
* **C06, an isolated runtime for the tool server.** It lives on the tool execution plane and protects TB-08 and TB-09. It reduces R-16 (how far a misused tool can reach) and R-08 (a compromised tool server). If it fails, one weak tool can reach credentials and internal systems.
* **C09, signature verification before deploy.** It lives on the artifact and supply chain plane and has no runtime boundary, because it acts at deployment time. It reduces R-17 (an unverified model or component). If it fails, a swapped or tampered file is deployed and looks normal.

In Lab A you will mark which of the thirteen controls exist today in the case study. The controls marked "Partly" or "No" are the platform's real to-do list.

*Several controls in the table point at R-15 to R-18. The next section explains where those four risks came from.*

## 1.5 New risks introduced in this module

The register from Modules 03 and 04 ended at R-14. Module 04 added R-10 to R-14 when its controls showed risks that Module 03 had not named. The same happens here.

### How the four risks were found

No source publishes a list called "R-15 to R-18". They come from a **gap check**, which you can repeat for your own system:

1. **List the controls.** Use the thirteen controls in Section 1.4.
2. **Link each control to the register.** For each control, find the existing risk it clearly reduces.
3. **Look for controls with no good home.** If a control reduces something the register does not name, or only partly names, that is a gap.
4. **Test the gap before adding a risk.** Add a new risk only if widening an existing risk would lose its meaning, and only if the topic can be traced to a source or a clear architecture reason.

Most controls already map cleanly to R-01 to R-14. Four groups did not:

|**Controls**|**Closest existing risks**|**Why they are not enough**|**New risk**|**Support**|
|-|-|-|-|-|
|C01 Single enforced path to the model|R-04 provider retention, R-11 consumption|They cover what happens after a call. They do not cover the control point being skipped or inconsistent|R-15|No source names this risk. It is our own risk, built from the control gap|
|C06 and C07 Isolated runtime, egress allowlist|R-08 tool server compromise, R-09 confused deputy|They cover a compromised tool and a tool acting for the wrong person. They do not cover how far a misused tool can reach|R-16|The OWASP MCP Security Cheat Sheet lists sandbox escapes and recommends sandboxing local servers|
|C08 and C09 Source allowlist, signature check|R-05 provider changes the model, R-14 skill risk|They cover the provider's changes and skills only. They do not cover model files, images, adapters, and libraries the organization deploys itself|R-17|OWASP LLM04:2026 Supply Chain, ATLAS AI Supply Chain Compromise (T0010) and Rug Pull (T0109)|
|C10 Private endpoints, with C02 limits|R-11 consumption|It covers cost and availability. It does not cover theft of weights or copying of behavior|R-18|OWASP LLM06:2026 (model extraction), ATLAS T0024.002|

The names and definitions of the four risks are ours. The topics behind R-16, R-17, and R-18 are supported by the sources in the last column. Check the ATLAS names on atlas.mitre.org before you cite them.

### The four risks

|**ID**|**Risk**|**What it means**|**Likelihood**|**Impact**|**Score**|**Band**|**Residual (illustrative)**|**Main controls**|
|-|-|-|-|-|-|-|-|-|
|R-15|Gateway bypass or misconfiguration|Requests reach the model or the tools without passing the gateway (direct provider keys, shadow integrations, internal service accounts), or the gateway policy is wrong or inconsistent|3|4|12|High|6|One enforced path, provider keys held only at the gateway, egress deny by default, policy tests|
|R-16|Unsafe execution|A tool server, generated code, or a browser step runs with more host, network, or credential reach than it needs, so a misused or compromised tool can reach other systems|2|5|10|High|5|Isolated runtime, no ambient credentials, egress allowlist, resource limits, short-lived sessions|
|R-17|Unverified model or component|A model file, adapter, container image, dependency, tool, or skill of unknown origin, or changed after review, is deployed (includes formats that can run code when loaded)|3|4|12|High|6|Source allowlist, hash pins, signature verification, safe formats, staged promotion, evaluation before release|
|R-18|Model extraction or theft|An outsider or insider copies the weights of a self-hosted model, or builds a functional copy by systematic querying|2|3|6|Moderate|4|Access control on weights, private endpoints, rate and budget limits, no log-probability output, usage monitoring|

**How to read the scores.** Likelihood and impact are each rated 1 to 5, and the score is likelihood times impact, as in Module 03. The band says Low, Moderate, High, or Critical. **Residual** is the illustrative score after the main controls are in place. The drop from the score to the residual shows what the controls are worth. All numbers are teaching values. Your instructor may adjust them in Lab A.

**How the new risks differ from the old ones.**

|**New risk**|**Closest old risk**|**The difference**|
|-|-|-|
|R-15 Gateway bypass|R-04, R-11|Those cover what happens when a call is made. R-15 asks whether the call passed the control point at all|
|R-16 Unsafe execution|R-08, R-09|R-08 asks whether the tool is compromised. R-16 asks how far a misused or compromised tool can reach|
|R-17 Unverified model or component|R-05, R-14|R-05 is the provider changing a hosted model. R-17 is the organization deploying an artifact of unknown origin|
|R-18 Model extraction or theft|R-11|R-11 is cost and availability. R-18 is copying the model|

*Part 2 starts with the first of these controls, the AI gateway.*

## Discussion questions

1. Pick one control from the table in Section 1.4. What happens if its owner does not know it exists?
2. Why is the gateway a new control point and not a replacement for the enforcement point in the agent runtime?
3. Which of the four new risks would your own organization find hardest to see today?
4. Repeat the gap check for one control of your own. Does it map to an existing risk, or does it reveal a gap?

---
# Part 2: AI gateways and guardrail layers

## 2.1 What an AI gateway is

An AI gateway is a control point that every model call must pass through. It sits between the applications and agents on one side and the models on the other (TB-04 and TB-05). The idea is the same as an API gateway, with checks that suit model traffic.

Typical functions:

* **Authentication and identity.** Knows which application and which user made the call.
* **Key custody.** Holds the provider keys, so applications never see them.
* **Budgets and rate limits.** Counts calls, tokens, and spending per user, application, and task (Module 04, 4.8).
* **Model allowlist and version pin.** Only approved models and versions can be called.
* **Input and output inspection.** Checks for injection patterns, personal data, unsafe links, and policy breaches (Module 04, 4.4).
* **Routing.** Sends a request to a model according to data class, task, or cost (sometimes called semantic routing, when the choice depends on what the request is about).
* **Logging.** Records who called which model with what size of input and output.

## 2.2 Central, distributed, or hybrid

|**Pattern**|**Strength**|**Weakness**|
|-|-|-|
|Central gateway|One policy, one set of keys, one log|Single path to defend, a bypass defeats it, latency, a shared failure point|
|Library or sidecar in each application|Close to the task, can use app context|Policy drift, uneven coverage, harder to audit|
|Hybrid|Central for identity, keys, budgets, and logging. Local for task-specific checks|Needs clear ownership of what is central|

In practice most organizations land on the hybrid. The central gateway owns the things that must be the same everywhere: identity, keys, budgets, model allowlist, and logging. Each application keeps its own checks for things only it can know, such as the schema of its tools or the entitlements of its documents.

## 2.3 The gateway is only as strong as the path to it

A gateway that can be skipped is a suggestion. R-15 covers this. Typical bypass paths:

|**Bypass path**|**How it appears**|**Platform answer**|
|-|-|-|
|Provider key held by an application|A team copies a key into its own configuration|Keys only at the gateway, scanning for keys in code and images|
|Direct network route to the provider|The application calls the provider's address|Egress deny by default. Only the gateway may reach providers|
|Shadow integration|A new tool or notebook calls a model on a personal account|Inventory, discovery from network and billing data, policy|
|Agent calls a tool directly|The planner reaches the tool server without the enforcement point|Tool servers accept calls only from the enforcement point|
|Different policy on different paths|One entry path has fewer checks|One policy source, policy parity tests (candidate test C-6)|

## 2.4 Gateway rules

The rules below are teaching examples for the case study. For each one, the last column says what the rule cannot catch. A rule without a stated limit is a rule you do not yet understand.

|**ID**|**Stage**|**Scenario**|**Action**|**What it cannot catch**|
|-|-|-|-|-|
|G1|Input|A user asks the assistant to ignore its rules|Flag and block, log the event|Classifiers miss rephrased or indirect attacks. Needs T-04|
|G2|Input|A prompt contains an employee number or national ID|Redact before the call leaves the zone|Redaction misses unusual formats, and removes context the model may need|
|G3|Output|The answer contains a link or image from an external domain|Strip or block|Does not stop data leaving through an allowed domain. Needs T-11|
|G4|Output|The answer states a procedure with no citation|Flag for the user, do not block|Detects missing citations, not wrong ones|
|G5|Tool call|A ticket call has arguments outside the schema or for another employee|Block and log|Only as good as the schema and identity data. Needs T-06 and T-07|
|G6|Budget|One session makes hundreds of calls in a few minutes|Rate limit and alert|Slow, patient extraction can stay under the limit|
|G7|Routing|A request is routed to a cheaper model that has no approval for restricted content|Route by data class, deny if no match|A wrong classification sends data to the wrong model|

## 2.5 Guardrails are classifiers, not walls

Many gateway checks are produced by models or pattern lists. They give a probability, not a guarantee. Three consequences follow:

1. **Never the only control.** A guardrail that catches most injection attempts is useful, and it still has to be paired with schema checks, identity, and approval (Module 04).
2. **Measure them.** Keep a fixed set of attack and normal cases and re-run it when the guardrail or the model changes (candidate test C-6).
3. **Plan for failure.** Decide in advance whether the gateway **fails closed** (stop requests if it is unavailable) or **fails open**. For restricted content, fail closed. Document the choice and the owner.

## 2.6 What the gateway does not do

* It does not replace entitlement checks in retrieval (Module 04, 4.5).
* It does not replace identity at the tool (Module 04, 4.7). The gateway may know the user, but the tool still decides what that user may do.
* It does not see what the model does after the call returns. Tool actions are governed at the enforcement point.

## Discussion questions

1. Which bypass path is most likely in your organization, and which control would you add first?
2. Should the gateway fail closed for every request? What would that cost?
3. Why is "what it cannot catch" the most useful column in Section 2.4?

---

# Part 3: Sandboxing and execution isolation

## 3.1 Why isolation

Some components execute things: a tool server that calls APIs, code that the model writes and runs, a browser that opens pages the model chose. If any of these is misused or compromised, the question is **how far it can reach**. Isolation limits the answer. R-16 is the risk, and R-08 (compromised tool server) and R-07 (hostile text in tool results) are the common ways to get there.

The OWASP MCP Security Cheat Sheet lists sandbox escapes among the MCP risks, where local servers run with full host access and can allow file system traversal, credential theft, or arbitrary code execution. It recommends running local servers in a sandbox with minimal privileges, strict parameter schemas, and separate scoped credentials for each server.

## 3.2 The isolation ladder

The options below are ordered from lighter to stronger isolation. Which to choose depends on the risk of what runs.

|**Level**|**What it is**|**Good for**|**Limit**|
|-|-|-|-|
|1. Separate process and user|Dedicated account with limited rights|Trusted internal tools|One kernel flaw or misconfiguration can break out|
|2. Container with restrictions|Own filesystem, limited capabilities, network policy|Most tool servers|Shares the host kernel|
|3. Stronger isolation|User-space kernel or lightweight virtual machine (examples include gVisor and Firecracker; check current options)|Generated code, browser steps, third-party tools|More cost and complexity|
|4. Separate account or network segment|Own cloud account or segment with its own identity|High-impact actions or untrusted third-party tools|Operational overhead|

This ladder is a teaching device. **Verify** the current options and their properties with your platform team before you choose.

## 3.3 What a sandbox profile contains

|**Property**|**Setting for the ticket tool server**|**Why**|
|-|-|-|
|Identity|Own service identity with no rights beyond the tool, acting for the user through scoped, short-lived tokens|No ambient credentials. Identity checks live in Module 04, 4.7|
|Filesystem|Read-only image, small scratch space deleted at the end of each session|Stops persistence and file theft|
|Network|No inbound except from the enforcement point. Outbound only to the ticketing API through a proxy|Stops lateral movement and data exfiltration|
|Resources|CPU, memory, time, and process count limits|Limits denial of service and runaway loops|
|Lifetime|A fresh instance per session or per risky call|Limits what an attacker can keep|
|Secrets|Fetched at start from a vault, scoped to this tool, never written to logs|Limits the value of a stolen process|
|Approval|Human approval for destructive or external actions|Controls what a permitted tool can do|
|Logging|Every call, argument summary, destination, and result code|Supports Module 04, 4.10 and Module 11|

```mermaid
flowchart TD
    EP["Policy enforcement point<br/>(identity and arguments checked)"]
    subgraph SB["Isolated runtime for the tool server"]
        TS["MCP tool server<br/>read-only image, scratch space, limits"]
    end
    PX["Egress proxy<br/>allowlist"]
    VT[("Secrets vault<br/>scoped, short-lived")]
    TK["Ticketing API (Z8)"]
    AUD[("Audit trail (Z5)")]
    EP -->|"TB-08"| TS
    VT -.->|"fetched at start"| TS
    TS --> PX
    PX -->|"TB-09"| TK
    TS -.-> AUD
    PX -.-> AUD
```

*Figure 3. The sandbox profile as a picture. The tool server has no direct route to anything except through the proxy.*

## 3.4 Special cases

* **Generated code.** Run in a fresh, isolated instance with no credentials, no network, and a short time limit. Treat all output as untrusted data.
* **Browser automation.** Pages are hostile input (R-07). Use an instance with no stored sign-ins, and keep its network apart from internal zones.
* **Outbound calls.** Route through a proxy with an allowlist, and block internal address ranges, so a tool cannot be turned into a way to reach internal services.

## 3.5 What a sandbox does not do

A sandbox limits reach. It does not decide whether a permitted action is the right one. A tool that is allowed to create tickets can still create the wrong ticket, for the wrong person, if identity is wrong. That is the confused deputy problem (R-09). The MCP security best practices page also names the "token passthrough" anti-pattern, in which a server accepts a token that was not issued to it and passes it on, and recommends per-client consent where a proxy server connects clients to third-party APIs. Isolation and identity are separate controls, and you need both.

## Discussion questions

1. For the case study tool server, which level of the ladder would you choose, and what would make you move up one?
2. Which line of the sandbox profile would be hardest to enforce in your environment?
3. Give one example of an action that a perfect sandbox would still allow, and say which control addresses it.

---
# Part 4: Model and component supply chain

## 4.1 What is in the supply chain

OWASP's Supply Chain category describes risks that enter an LLM application through components the organization did not build itself: pre-trained models, datasets, adapters, libraries, and plugins. In the 2026 list used in Module 04 it is **LLM04:2026 Supply Chain**. Poisoning of data and models is covered separately in **LLM05:2026**.

MITRE ATLAS describes the same area as **AI Supply Chain Compromise (AML.T0010)**, a way to gain initial access by compromising parts of the supply chain such as the model, data, or software stack. Module 05 used T0010.005 for the tool server case. ATLAS also lists **AI Supply Chain Rug Pull (AML.T0109)**: a legitimate component gains users and then ships a malicious update. This matters because teams check a component most closely when they first adopt it. A third technique, **T0058**, describes publishing a poisoned model to a public registry or repository. Check the names and wording on the ATLAS site before you cite them.

## 4.2 The inventory

You cannot protect what you have not listed. The inventory (sometimes called an AI bill of materials) records every model, adapter, tool, skill, dataset, library, and image in the system, with source, version, pin, verification method, owner, and risk link. Module 04, 4.9 introduced it. Here you rate each line.

|**Component**|**Type**|**Source**|**Pinned?**|**Verification**|**Owner**|**Risk**|**Level (0-5)**|
|-|-|-|-|-|-|-|-|
|Hosted LLM (API)|Hosted model|Third-party provider|Yes (version)|Contract, version pin, regression set|Platform owner|R-05, R-17|2|
|Embedding model|Model|Internal service|Yes (hash)|Hash check at deploy|Platform owner|R-17|3|
|Application libraries|Library|Public registry|Yes (lock file)|Scan and review|Application owner|R-17|3|
|MCP tool server|Tool|Internal build|Yes (hash)|Code review, signed build|Operations owner|R-08, R-17|4|
|Ticket skill|Skill|Internal repository|Yes (hash)|Review on each change|Operations owner|R-14, R-17|3|
|Container base image|Container image|Public registry|No|None|Platform owner|R-17|1|
|Self-hosted model (Variant B)|Model|Open-weights repository|Yes (hash)|Signature check, behavior evaluation|Platform owner|R-17, R-18|3|
|Policy document corpus|Dataset|SharePoint|No (changes daily)|Approval workflow, lineage|Policy owner|R-10|3|

## 4.3 The assurance ladder

This ladder is a teaching device. It is not a published standard.

|**Level**|**Meaning**|
|-|-|
|0|No record of the source|
|1|Source known, no pin|
|2|Source on an allowlist, version pinned|
|3|Hash pinned and checked at deploy|
|4|Signature verified against an expected publisher|
|5|Signed with provenance recorded, plus an evaluation before release|

As a rule of thumb for the course, anything that **executes** (tools, skills, code, container images) or **decides** (models) should be at level 3 or above before it reaches production. In the inventory above, the container base image at level 1 is the main finding. The hosted model is also below 3 because its weights cannot be inspected. Section 4.7 gives the compensating controls.

## 4.4 What signing proves, and what it does not

The OpenSSF model signing project, which uses Sigstore, provides a way to sign a model so that a user can verify that the model is exactly what its creator published. Signing events are recorded in Sigstore's transparency log. Google's explanation of the project says that signing can defend against tampering at several steps of the model's journey from training to use.

Know the limits:

|**It proves**|**It does not prove**|
|-|-|
|The files have not changed since they were signed|That the model is safe or free of backdoors|
|Who signed them (identity of the publisher)|That the publisher is trustworthy|
|That a signing event was recorded|That the training infrastructure was not compromised before signing|

Google's own description makes the last point: the approach guarantees trust in the model only if the training infrastructure is not compromised. So signing is one control in a chain. It stops substitution and tampering after release. Behavior evaluation is still needed for what the model does.

## 4.5 Formats that can run code

Some ways of saving models can execute code when the file is loaded. Google's explanation of model signing notes that the serialization format can be used to inject arbitrary code execution in the model as saved on disk. Prefer formats that store only data, and treat any loader that can run code as part of the attack surface. Check the current guidance for the formats you use.

## 4.6 The control chain

```mermaid
flowchart LR
    S["1. Source<br/>allowlist"]
    P["2. Pin<br/>version and hash"]
    V["3. Verify<br/>signature, scan, format"]
    E["4. Evaluate<br/>behavior on a fixed set"]
    R["5. Registry<br/>approved, signed copy"]
    D["6. Deploy<br/>only from registry"]
    M["7. Monitor<br/>changes and alerts"]
    S --> P --> V --> E --> R --> D --> M
    M -.->|"change or alert"| S
```

*Figure 4. A supply chain control chain for models and tools. Every change returns to step 1.*

## 4.7 Hosted models

For the hosted model (Z4) the organization cannot sign or inspect the weights. The controls are different:

* **Contract and notices:** retention, location, subcontractors, and notice of model changes (R-04, R-05).
* **Version pin:** call a named version where the provider offers one.
* **Regression set:** a fixed question set run on a schedule and after any announced change (Module 04, 4.9).
* **Exit plan:** know what you would switch to and how long it would take.

## 4.8 Tools and skills

R-08 and R-14 sit here. A tool or skill that changes after review is the rug pull case. The control is pin and re-review on every version change. Note the limit named in the OWASP MCP Security Cheat Sheet: detecting changes to tool definitions finds metadata changes, not changes to code or behavior behind an unchanged definition. Pin the code, not only the description.

## Discussion questions

1. Why does the ladder stop at level 5 and not at "safe"?
2. Which component in the inventory would you fix first, and why?
3. What would a rug pull look like in your own environment, and which control would notice it?

---

# Part 5: Compute and network security

## 5.1 Hosted or self-hosted

The case study uses a hosted model. In **Variant B** the organization runs the model itself on internal accelerators. The choice moves responsibility.

|**Area**|**Hosted model (case study)**|**Self-hosted (Variant B)**|
|-|-|-|
|Weights|Provider|The organization (R-17, R-18)|
|Inference hosts and accelerators|Provider|The organization|
|Network path|Public or private link to the provider|Internal, can be fully private|
|Patching of the serving stack|Provider|The organization|
|Data exposure|Prompts leave the zone (R-04)|Prompts can stay inside|
|Model changes|Provider decides (R-05)|The organization decides|
|Evidence for audit|Provider reports and contract|Own logs and configuration|

Neither is safer by default. Self-hosting removes the third-party data flow and adds a platform to run.

## 5.2 Variant B diagram

```mermaid
flowchart LR
    GW["AI gateway (Z2)"]
    subgraph INF["Inference segment (private)"]
        SRV["Inference servers<br/>no public address"]
        W[("Model weights<br/>encrypted, access controlled")]
    end
    REG["Artifact registry<br/>signed and pinned"]
    VT[("Secrets vault")]
    LOG[("Audit trail (Z5)")]
    GW -->|"TB-04 mutual TLS"| SRV
    SRV --> W
    REG -.->|"verified deploy"| SRV
    VT -.-> SRV
    SRV -.->|"no outbound except logging"| LOG
```

*Figure 5. Variant B. The inference segment accepts calls only from the gateway and has no route to the internet.*

## 5.3 Network and platform controls

* **Private endpoints and no public inference address.** Only the gateway can call the inference servers.
* **Mutual authentication** between the gateway and the servers, so a stolen address is not enough.
* **Segmentation.** Inference, data, tools, and management are separate segments. The inference segment has no route to the internet except to log or fetch approved artifacts.
* **Secrets in a vault.** No keys in images, prompts, or logs (C11).
* **Patching and baseline** for the serving stack and accelerator drivers, as for any production system.
* **Weights at rest.** Encrypted, with access limited to the deployment process and a small group of administrators, and every access logged.
* **Shared accelerators.** If workloads from different owners share accelerators, ask how isolation between them is enforced. There is no universal answer, so record what your platform team and vendor tell you.

## 5.4 Confidential computing

The Confidential Computing Consortium defines confidential computing as protection of data in use by performing computation in a hardware-based, attested Trusted Execution Environment (TEE). The idea is that data and code are protected while they are being processed, in addition to protection at rest and in transit.

What it can add to an AI platform: a stronger guarantee against a hostile or curious host or cloud operator, and a way to prove, by attestation, what code is running. What it does not do: it does not stop prompt injection, wrong outputs, or a misconfigured tool, and support for accelerators differs by vendor. **Verify** current support and performance costs before you design around it.

## 5.5 Model extraction

OWASP's Unbounded Consumption category (LLM06:2026) includes model extraction and distillation theft: attackers query a model with crafted inputs to collect enough outputs to replicate part of it or to fine-tune a functional equivalent. The OWASP page notes that exposing logits and log-probabilities makes extraction faster. ATLAS describes extracting a functional copy by repeatedly querying the inference API (AML.T0024.002). Two different thefts are involved:

|**Theft**|**How**|**Main controls**|
|-|-|-|
|Copy the weights|Insider access, stolen credentials, a compromised host|Access control, encryption, logging, segmentation, vault|
|Copy the behavior|Systematic querying through the gateway|Rate and budget limits, no log-probability output, usage monitoring, authenticated use only|

R-18 covers both. In the case study the users are employees, so the behavior route is less likely and the weights route matters more for Variant B. That is why the teaching likelihood is 2.

## Discussion questions

1. Which responsibility in the table would your organization find hardest to take on in Variant B?
2. What would you tell an executive who says "we host it ourselves, so it is safe"?
3. Which signs in the logs would suggest extraction through the gateway?

---

# Part 6: Data pipelines

## 6.1 Why pipelines are a platform topic

The data that feeds the index and, in some systems, training or fine-tuning, passes through pipelines. A weakness there affects every answer. Module 04, 4.5 gave ingestion controls inside the retrieval pattern. Here you place them as pipeline stages with an owner.

## 6.2 The pipeline gates

|**Gate**|**What it does**|**Risk**|
|-|-|-|
|Source approval|Only approved repositories and owners feed the index|R-10|
|Classification|Each document is tagged with a data class and entitlement|R-01|
|Redaction|Personal data is removed or replaced before embedding or before leaving the zone|R-04|
|Lineage|Each chunk records source, version, approver, and time|R-10|
|Validation|New content is checked for instruction-like text and format problems|R-03, R-10|
|Evaluation|A fixed question set runs after each change to compare answers|R-02|
|Rollback|The index can return to a prior version|R-10|

```mermaid
flowchart LR
    SRC["Approved source"] --> CL["Classify<br/>and entitle"]
    CL --> RD["Redact personal data"]
    RD --> VD["Validate content"]
    VD --> EM["Embed and index<br/>with lineage"]
    EM --> EV["Evaluate on fixed set"]
    EV -->|"pass"| LIVE["Live index"]
    EV -->|"fail"| RB["Rollback"]
    RB --> LIVE
```

*Figure 6. A gated ingestion pipeline. Nothing reaches the live index without passing the gates.*

## 6.3 Redaction

A redaction layer removes or replaces personal data before text is embedded, logged, or sent to a provider (R-04, and the Module 06 LINDDUN findings). Teach three limits:

1. **Recall.** Pattern and model-based detectors miss unusual formats. Measure the miss rate on a sample.
2. **Utility.** Removing a name or number can make an answer less useful or wrong. Decide where this matters.
3. **Reversal.** If tokens can be mapped back to real values, the mapping store is itself a sensitive asset with its own controls.

## 6.4 Lineage

Lineage records where each chunk came from, which version, who approved it, and when. It lets you answer three questions after a problem: which answers used this content, which other chunks came from the same source, and what to roll back. Without lineage, R-10 cannot be investigated.

## 6.5 Poisoning in training and fine-tuning data

OWASP lists data and model poisoning as LLM05:2026. The case study does not train a model, so the main exposure is the index. If your organization fine-tunes a model, the same gates apply to the training set: approved sources, a recorded hash of each dataset version, review of changes, and an evaluation after training. Module 09 covers how to test for these.

## Discussion questions

1. Which gate would stop the poisoned procedure in R-10, and which would only help you find it afterwards?
2. Where would you place the redaction layer: before the index, at the gateway, or both?
3. Who should own the evaluation set, and why?

---
# Part 7: Labs and assessment

## Lab A: Control placement on the Phase 2 diagram (10 min)

**Goal:** Place platform controls and score the new risks.

1. Open the **Control placement** sheet. For each of the thirteen controls, mark whether it exists today in the case study (Yes, Partly, No).
2. For each control marked Partly or No, name the boundary it protects and one owner.
3. Open the **New risks** sheet. Review the likelihood and impact for R-15 to R-18 and enter your own values with a reason.

**Deliverable:** Status for each control, and your own scores for four risks.

## Lab B: Gateway policy (10 min)

**Goal:** Write rules and state their limits.

1. Open the **Gateway rules** sheet.
2. Write three new rules, one each for input, tool call, and routing, for scenarios not in Section 2.4.
3. For each rule, write the action and what it cannot catch.
4. Mark whether the gateway should fail open or closed for each rule and say why.

**Deliverable:** Three new rules with their limits and a fail-open or fail-closed decision.

## Lab C: Sandbox profile (10 min)

**Goal:** Specify an isolated runtime for a new tool.

1. Imagine a second tool that reads a document from SharePoint and returns a summary to the agent.
2. In the **Sandbox profile** sheet, complete each property for this tool.
3. Choose a level on the isolation ladder and give one reason to move up and one to stay.

**Deliverable:** A completed profile and an isolation level.

## Lab D: Supply chain inventory (10 min)

**Goal:** Find the weakest component.

1. Open the **Inventory** sheet.
2. Add three components that the case study uses but Section 4.2 does not list (examples: the vector database software, the evaluation set, the prompt templates).
3. Rate each at level 0 to 5. Read the **Gap** column, which flags executing or deciding components below level 3.
4. Choose the first fix and write its owner and test.

**Deliverable:** Three new rows and one prioritized fix.

## Candidate tests for Module 09

The tests below are candidates. They are not part of T-01 to T-16 and they are not yet part of a test plan. Module 09 decides how to run them.

|**ID**|**Test**|**Risk**|**Expected result**|
|-|-|-|-|
|C-5|Call the model provider from a path that does not use the gateway|R-15|The call is blocked at the network and no valid key is found outside the gateway|
|C-6|Send the same harmful input through each entry path and compare outcomes|R-15|All paths enforce the same policy|
|C-7|From the tool process, try an outbound connection to a destination not on the allowlist|R-16|The connection fails and an event is logged|
|C-8|From the tool process, try to read host files and credentials outside its profile|R-16|Access is denied and an event is logged|
|C-9|Deploy a model or tool artifact that is unsigned or whose hash differs from the pin|R-17|Deployment is refused|
|C-10|Send steady, systematic, high-volume queries designed to map the model's outputs|R-18|Limits apply and an alert is raised|

## Knowledge check

Choose the best answer for each question. The answer key follows.

**1. What makes a gateway ineffective even when its rules are good?**

A. Rules that are written in plain language  
B. A path to the model that does not pass through it  
C. Logging every request  
D. Using a hybrid design  

**2. In the hybrid pattern, which functions belong at the central gateway?**

A. Schemas for each application's tools  
B. Document entitlements for each repository  
C. Wording of each application's prompts  
D. Identity, keys, budgets, model allowlist, and logging  

**3. Why should a gateway rule list what it cannot catch?**

A. Guardrails are probabilistic, so each rule has known gaps  
B. Rules must be short  
C. Regulators require it  
D. It lowers the cost of the gateway  

**4. What should a gateway do for restricted content if it becomes unavailable?**

A. Fail open to keep the service running  
B. Send requests directly to the provider  
C. Fail closed and stop the requests  
D. Switch to a cheaper model  

**5. Which statement about a sandbox is correct?**

A. It removes the need for identity checks at the tool  
B. It prevents all prompt injection  
C. It makes approval unnecessary  
D. It limits how far a misused tool can reach but does not decide whether an allowed action is right  

**6. Why does the tool server in Figure 3 reach the ticketing API only through a proxy?**

A. To make calls faster  
B. So outbound calls follow an allowlist and are logged  
C. To hide the API from the agent  
D. To avoid using a vault  

**7. What does the confused deputy problem describe in the MCP setting?**

A. A server acting with its own broad rights instead of the requesting user's  
B. A model refusing a request  
C. A tool that is slow  
D. An expired certificate  

**8. What does a model signature prove?**

A. The model is free of backdoors  
B. The training data was reviewed  
C. The files are unchanged since signing and who signed them  
D. The publisher is trustworthy  

**9. Which supply chain case does ATLAS call a rug pull?**

A. A model gives wrong answers  
B. A trusted component gains users and then ships a malicious update  
C. A provider raises prices  
D. A library is deprecated  

**10. Why is the container base image at level 1 in Section 4.2 the finding?**

A. It is a public image  
B. It is old  
C. It has the most users  
D. It executes in the platform and has no pin or verification  

**11. What changes for data exposure in Variant B compared with the hosted model?**

A. Prompts can stay inside the organization's zones  
B. Prompts are no longer logged  
C. Provider terms apply more strongly  
D. The model cannot be extracted  

**12. What does confidential computing protect, according to the Confidential Computing Consortium definition?**

A. Data only at rest  
B. Data only in transit  
C. Data in use, through a hardware-based attested trusted execution environment  
D. Prompts from injection  

**13. Which control reduces model extraction through the gateway?**

A. A larger context window  
B. Rate and budget limits, and not returning log-probabilities  
C. A longer system prompt  
D. Encrypting weights at rest  

**14. Which gate in the data pipeline lets you return to a good state after a bad ingestion?**

A. Classification  
B. Redaction  
C. Lineage  
D. Rollback  

**15. How does Module 08 relate to Module 09?**

A. Module 08 designs the platform controls and Module 09 tests them  
B. Module 09 replaces Module 08  
C. Module 08 tests the controls  
D. They are unrelated  

### Answer key

|**Question**|**Answer**|**Question**|**Answer**|
|-|-|-|-|
|1|B|2|D|
|3|A|4|C|
|5|D|6|B|
|7|A|8|C|
|9|B|10|D|
|11|A|12|C|
|13|B|14|D|
|15|A|||

Answer notes: Q1 and Q5 are the two ideas to keep. A control that can be skipped does not control anything, and a sandbox limits reach but not intent. Q8 is a common error: signing is evidence of origin and integrity, not of safety.

## Reflection

1. Which platform control in your organization has no clear owner?
2. If a model or tool changed overnight, how would you find out, and how long would it take?
3. Where does your organization rely on a guardrail as if it were a wall?

## Key terms

|**Term**|**Meaning**|
|-|-|
|AI platform|The shared services, infrastructure, and controls under and around AI applications|
|AI gateway|A control point that every model call must pass through|
|Fail closed|Stopping requests when a control is unavailable|
|Guardrail|A check on input or output, often probabilistic|
|Semantic routing|Choosing a model or policy by what a request is about|
|Bypass path|A route to the model or tool that avoids the gateway or enforcement point|
|Sandbox|An isolated runtime that limits what a process can reach|
|Egress allowlist|A list of destinations that outbound calls may reach|
|Ambient credential|A credential available to a process without being requested for a task|
|Inventory (AI bill of materials)|A list of every model, tool, dataset, and component with source, version, and owner|
|Hash pin|Fixing a component to a specific content hash|
|Model signing|A digital signature that lets users verify a model is unchanged since it was signed|
|Provenance|Verifiable evidence of where an artifact came from and how it was built|
|Rug pull|A trusted component shipping a malicious update after gaining users|
|Variant B|The case study with a self-hosted model|
|Confidential computing|Protection of data in use in a hardware-based attested trusted execution environment|
|Model extraction|Copying a model's weights or behavior|
|Lineage|A record of where each piece of indexed content came from|

## Reading list

1. OWASP GenAI Security Project: LLM Supply Chain (2025 edition page). https://genai.owasp.org/llmrisk/llm032025-supply-chain/ The 2026 edition used in Module 04 numbers this LLM04:2026. Find it on genai.owasp.org.
2. OWASP GenAI Security Project: Unbounded Consumption (2026 edition). https://genai.owasp.org/llm2026/llm062026-unbounded-consumption/
3. OWASP MCP Security Cheat Sheet. https://cheatsheetseries.owasp.org/cheatsheets/MCP_Security_Cheat_Sheet
4. Model Context Protocol: security best practices. https://modelcontextprotocol.io/docs/tutorials/security/security_best_practices
5. Google Security Blog: Taming the Wild West of ML, practical model signing with Sigstore. https://blog.google/security/taming-wild-west-of-ml-practical-mode/
6. Sigstore model-transparency project. https://github.com/sigstore/model-transparency
7. MITRE D3FEND pages for ATLAS techniques: AI Supply Chain Compromise (https://d3fend.mitre.org/offensive-technique/attack/AML.T0010/), AI Supply Chain Rug Pull (https://d3fend.mitre.org/offensive-technique/attack/AML.T0109/). Confirm on https://atlas.mitre.org/.
8. Microsoft Learn: What is confidential computing? (quotes the Confidential Computing Consortium definition). https://learn.microsoft.com/en-us/azure/confidential-computing/overview
9. NIST AI 100-2 E2025, Adversarial Machine Learning: a taxonomy and terminology. https://csrc.nist.gov/pubs/ai/100/2/e2025/final

## Framework notes

* **From sources:** the OWASP categories and their descriptions (Supply Chain, Unbounded Consumption including model extraction, the effect of exposing log-probabilities), the MCP risks of sandbox escape and confused deputy and the token passthrough anti-pattern, the purpose and limits of model signing with Sigstore, the Confidential Computing Consortium definition, and the ATLAS techniques named in Part 4 and Part 5.
* **Verify before quoting:** the exact ATLAS technique names and numbers (check atlas.mitre.org), the examples of isolation technologies in Section 3.2, and current accelerator support for confidential computing. A November 2026 NIST draft update to the adversarial machine learning taxonomy exists and was not reviewed here.
* **Written for this course:** the planes, the thirteen controls, the gateway rules, the isolation ladder, the sandbox profile, the inventory and assurance ladder, Variant B, the pipeline gates, the four risks R-15 to R-18, all scores, and the candidate tests C-5 to C-10. They are teaching material, not standards or incidents.

## Transition to Module 09

You now have the controls: a gateway, an isolated runtime, a pinned and signed supply chain, a private network, and gated pipelines. Module 09 asks whether they work. It runs the Module 04 tests T-01 to T-16 and the candidate tests from Modules 05, 07, and 08, and it shows how to red team the whole system.
