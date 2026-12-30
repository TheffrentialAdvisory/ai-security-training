# Module 04: OWASP GenAI Security Risks and Defensive Engineering

## Student Workbook and Practical Exercises

**Program:** AI Security Architecture, Threat Modeling and Enterprise Risk Management  
**Audience:** Security architects, cybersecurity professionals, AI/ML practitioners, risk and compliance professionals, technology leaders, and executives.

## Module purpose

Module 02 gave you the architecture of the AI system: components, data flows, trust zones, and trust boundaries. Module 03 gave you the governance structure: inventory, risk register, tiers, and approval gates. Module 04 answers the next question: **what can go wrong inside the application layer, and which engineering controls prevent, detect, and contain it?**

You will use the OWASP GenAI Security Project's guidance, mainly the Top 10 for LLM Applications and the Top 10 for Agentic Applications, as a shared vocabulary for application-layer risk. For each risk you will see how it appears in the case study, where it crosses a trust boundary, which defensive engineering patterns reduce it, and what evidence shows the control works.

The central design principle of the module is **design for a model that will sometimes fail**. Prompts can describe the behavior you want, but identity, policy, and authorization outside the model decide what the system can actually do.

**Framework currency (17 December 2026):** This module uses the OWASP Top 10 for LLM Applications 2026, released in August 2026, and the OWASP Top 10 for Agentic Applications (Version 2026), released in December 2025. The 2026 LLM list keeps the same ten risk areas as 2025 but reorders, renames, and widens several of them. The Agentic Top 10 still refers to LLM risks by their 2025 codes, so always quote the year with a code (for example LLM01:2026). OWASP documents are community awareness guidance, not standards or legal requirements. Check genai.owasp.org before each course delivery.

**Lab note:** No LLM, RAG, or agent infrastructure is required for this module. All exercises are paper-based design reviews, tabletop analysis, and test-plan design.

## Learning outcomes

By the end of this module, you should be able to:

1. Describe the OWASP GenAI Security Project, its main resources, and the limits of Top 10 lists as awareness guidance.
2. Explain each risk in the OWASP Top 10 for LLM Applications 2026, including what changed from 2025.
3. Explain each risk in the OWASP Top 10 for Agentic Applications and how agents extend LLM application risk.
4. Locate each OWASP risk in the case-study architecture using the trust zones and boundaries from Module 02.
5. Connect OWASP risks to the risk register, NIST AI RMF subcategories, and AI 600-1 risks from Module 03.
6. Apply layered defensive engineering patterns: context engineering and input handling, output handling, guardrails, secure retrieval, tool, MCP, and skill controls, identity and delegated authority, secrets, resource limits, and supply chain controls.
7. Explain why guardrails and prompt instructions reduce risk but cannot serve as a security boundary.
8. Design least-agency controls, delegated identity, and approval patterns for an AI agent with tools and skills.
9. Define logging, detection signals, and response actions for AI application incidents.
10. Produce a control plan and security test plan for the case study that can serve as evidence at an approval gate.

## Module map

|**Part**|**Title**|**Suggested time**|**Focus**|
|-|-|-|-|
|Part 1|The OWASP GenAI Security Project and how to use it|30 min|Resources, reading Top 10 lists, 2026 changes, mapping method|
|Part 2|OWASP Top 10 for LLM Applications 2026|70 min|LLM01 to LLM10 with case-study exposure and controls|
|Part 3|OWASP Top 10 for Agentic Applications|45 min|ASI01 to ASI10, attack chains, least-agency|
|Part 4|Defensive engineering patterns|85 min|Ten patterns, including context engineering, skills, and delegated identity|
|Part 5|Putting it together: the case-study control plan|40 min|Risk-to-control matrix, new register entries, test plan|
|Part 6|Labs and learner deliverables|70 min|Four paper-based labs and a control-plan submission|
||Breaks|20 min||
||**Total**|**6 hours**||

# Part 1 — The OWASP GenAI Security Project and how to use it

## 1.1 What the project is

The OWASP GenAI Security Project is a community-driven, open-source initiative that publishes security guidance for generative AI and agentic systems. It is part of the Open Worldwide Application Security Project and is a flagship OWASP project. Its best-known outputs are the **Top 10 for LLM Applications** and the **Top 10 for Agentic Applications**, but it also publishes practical guides, taxonomies, and mappings.

Key points for students:

- The guidance is **community awareness material**. It is not a standard, a certification scheme, or a legal requirement. Its mitigations are recommendations, not obligations.
- It is written for builders, defenders, architects, and decision-makers. That makes it a good bridge between the architecture work in Module 02 and the governance work in Module 03.
- It is released under an open license, and it changes. Versions, names, and rankings move between editions, so always cite the edition.

## 1.2 The resources at a glance

The table lists resources published by the project and referred to in this course, as shown on genai.owasp.org in December 2026. Check the site for current versions.

|**Resource**|**What it provides**|**Where it is used**|
|-|-|-|
|Top 10 for LLM Applications 2026|Ten application-layer risks for LLM-based systems, with attack scenarios and mitigations|Part 2|
|Top 10 for Agentic Applications (Version 2026)|Ten risks for agents that plan, decide, and act across steps and systems|Part 3|
|Securing Agentic Applications guide (V2)|Builder and defender guidance for designing and operating agentic systems|Parts 3 and 4|
|Agent Control Standard (ACS)|A runtime-enforcement specification that describes policy enforcement points, declarative hooks, and an agent bill of materials|Part 4|
|Guide to secure MCP server development|Guidance for securing the connection point between AI assistants and external tools|Part 4|
|GenAI Data Security best practices|Guidance on protecting data used by and generated by GenAI systems|Part 4|
|GenAI Red Teaming Guide|A practical approach to evaluating LLM and GenAI vulnerabilities|Module 09|
|GenAI Industry Framework Crosswalk|Mappings from OWASP guidance to frameworks such as NIST and ISO standards|Part 5|
|AI Security Solutions Landscape and Directory|A view of the AI security tooling market|Reference|
|GenAI and Agentic AI exploit roundups|Periodic summaries of exploits, aligned to the Top 10 lists|Reference|

The Crosswalk states that its mappings are unreviewed until a named reviewer signs them, and a mapping does not show that two frameworks are equivalent. Use crosswalks as a starting point for traceability, not as proof of compliance.

## 1.3 Which list applies when

OWASP draws a line between an LLM used as an **application component** and an **agent** that can use tools, retain memory, collaborate with other agents, or cause downstream effects. Once the model becomes an actor, OWASP recommends reading the two Top 10 lists together.

|**If the system...**|**Read...**|
|-|-|
|Sends prompts to a model and shows the answer|LLM Top 10|
|Retrieves enterprise documents (RAG)|LLM Top 10, with extra attention to LLM02, LLM05, and LLM09|
|Calls tools, creates records, or triggers workflows|LLM Top 10 and Agentic Top 10|
|Keeps memory across sessions or tasks|Both, with attention to ASI06|
|Delegates to other agents or consumes third-party tools|Both, with attention to ASI04 and ASI07|

```mermaid
flowchart LR
    subgraph APP["LLM APPLICATION (baseline)"]
        direction TB
        P["Prompts and answers"]
        R["Retrieval from enterprise data"]
    end
    subgraph AGT["AGENT (Phase 2 extension)"]
        direction TB
        T["Tool use and MCP"]
        M["Memory and context"]
        D["Delegation and actions"]
    end
    L["OWASP Top 10 for LLM Applications 2026"]
    A["OWASP Top 10 for Agentic Applications"]
    C["Defensive engineering controls<br/>enforced outside the model"]
    APP --> L
    AGT --> L
    AGT --> A
    L --> C
    A --> C
```

*In the case study, the read-only assistant needs the LLM Top 10. Adding the ticket-creating agent and MCP tool server means both lists apply.*

## 1.4 How to read a Top 10 list

Top 10 lists are easy to misuse. Adopt these habits from the start:

1. **It is an awareness list, not a checklist.** Meeting all ten items does not make a system secure, and a risk outside the ten can still matter to you.
2. **Rankings are not likelihood scores.** The 2026 LLM list combined a community vote with incident data. OWASP and independent commentators note that public incident data is incomplete, reporting varies, and categories overlap.
3. **Names and scopes change.** Compare editions by what a risk covers, not only by its number.
4. **Risk depends on your architecture.** A risk becomes real where an untrusted input can reach something valuable. That is why you map the list onto your trust boundaries.
5. **Cite the edition.** Use codes such as LLM01:2026 and ASI01 (Agentic Top 10, Version 2026).

## 1.5 What changed in the 2026 LLM Top 10

The 2026 edition keeps all ten risk areas from 2025. Several were renamed or widened, and rankings shifted.

|**2026 code**|**Risk**|**2025 rank**|**Change**|
|-|-|-|-|
|LLM01|Prompt Injection|1|No change; broader scope|
|LLM02|Sensitive Information Disclosure|2|No change; broader scope|
|LLM03|Excessive Agency|6|Up three places|
|LLM04|Supply Chain|3|Down one place; broader scope|
|LLM05|Data and Model Poisoning|4|Down one place; broader scope|
|LLM06|Unbounded Consumption|10|Up four places|
|LLM07|Misinformation|9|Up two places|
|LLM08|Hidden Context Exposure|7|Renamed and broadened from System Prompt Leakage|
|LLM09|Vector and Embedding Weaknesses|8|Down one place; refined scope|
|LLM10|Improper Output Handling|5|Down five places; broader scope|

Three shifts matter most for this course:

- **From the conversation to the consequences.** Risks tied to an application's access and authority rose (Excessive Agency, Unbounded Consumption). The question moved from "what can the model say?" to "what can the system do if the model is wrong or manipulated?"
- **Wider scopes.** Several categories now cover reasoning models, multimodal inputs, persistent memory, generated code, and tool output returning to the application.
- **A mixed method.** The 2026 ranking weighted a community vote more heavily than a review of publicly documented incidents. Prompt injection ranked first in the vote but is less visible in incident records, which OWASP attributes to organizations investing heavily in defending against it.

**A note on codes.** The Agentic Top 10 was written against the 2025 LLM list and keeps its 2025 codes. For example, it refers to LLM04:2025 Data and Model Poisoning, which is LLM05:2026 today. When you read across documents, translate the codes first.

## 1.6 The case study and the map you will use

The case study continues from Modules 02 and 03: a fictional financial-services organization runs an enterprise assistant that answers employee questions about operating procedures.

- **Baseline (Phase 1):** a read-only policy assistant that uses enterprise identity, SharePoint policy documents, a vector database, an internally hosted embedding service, and a hosted LLM. Events go to the monitoring platform.
- **Extension (Phase 2):** an AI agent that can create service tickets through an MCP tool server, with human approval for designated actions.

Use the Module 02 trust model as your map:

|**Zone**|**Contents**|
|-|-|
|Zone 1: User endpoint|Employee browser and approval interface|
|Zone 2: Enterprise application|AI application, agent orchestrator, retrieval, prompt assembly, response validation, tool policy check|
|Zone 3: Enterprise data|Vector database, SharePoint|
|Zone 4: Third-party AI provider|Hosted LLM|
|Zone 5: Monitoring|Logging and SIEM|
|Zone 6: Identity provider|Enterprise identity provider|
|Zone 7: Tool integration (Phase 2)|MCP tool server|
|Zone 8: Enterprise action systems (Phase 2)|Ticketing API|

|**Boundary**|**Crossing**|
|-|-|
|TB-01|Employee request to the application|
|TB-02|Application and identity provider|
|TB-03|Retrieval to vector database and SharePoint|
|TB-04|Prompt and context to the hosted LLM|
|TB-05|Model response back to the application|
|TB-06|Validated answer, and approval request and decision, between the application and the employee|
|TB-07|Telemetry to monitoring|
|TB-08|Tool call from the application to the MCP tool server (Phase 2)|
|TB-09|Action from the tool server on the ticketing system (Phase 2)|
|TB-10|Tool result returning into the model's context (Phase 2)|

The risk register from Module 03 (R-01 to R-09) is your starting inventory of risks. In Part 5 you will extend it.

## 1.7 A method: from OWASP risk to engineering control

For each risk, follow the same five steps. The rest of the module applies this method.

```mermaid
flowchart LR
    A["1. Identify exposure<br/>Where can untrusted input<br/>reach something valuable?"]
    B["2. Locate the boundary<br/>Which TB does it cross?"]
    C["3. Choose controls<br/>Prevent, detect, contain<br/>enforced outside the model"]
    D["4. Define the test<br/>What shows the control works?"]
    E["5. Record and gate<br/>Risk register, owner,<br/>approval evidence"]
    A --> B --> C --> D --> E
```

A risk statement in this method names an **input**, a **boundary**, an **asset or action**, and an **impact**. For example: "Instructions inside a retrieved document (input) cross TB-03 into the model context and could steer the assistant toward revealing restricted content (asset), causing a confidentiality breach (impact)."

# Part 2 — OWASP Top 10 for LLM Applications 2026

This Part covers each risk using the same four headings: what it is, how it appears in the case study, defensive engineering, and evidence to look for. The risk descriptions are paraphrased from OWASP guidance and reading about the 2026 edition. Read the OWASP publication for the authoritative text.

## 2.1 Overview

|**Code**|**Risk**|**In one sentence**|**Main case-study boundaries**|
|-|-|-|-|
|LLM01:2026|Prompt Injection|Untrusted content in the model's context changes what the system does.|TB-01, TB-03, TB-10|
|LLM02:2026|Sensitive Information Disclosure|Sensitive data leaves through answers, logs, tool records, or embeddings.|TB-03, TB-04, TB-07|
|LLM03:2026|Excessive Agency|The system has more functions, permissions, or autonomy than its task needs.|TB-08, TB-09, TB-06|
|LLM04:2026|Supply Chain|Models, data, adapters, tools, or pipelines are untrusted or tampered with.|Zone 4, Zone 7|
|LLM05:2026|Data and Model Poisoning|What the system learns, retains, or retrieves is corrupted.|TB-03, ingestion into Zone 3|
|LLM06:2026|Unbounded Consumption|One request triggers excessive model calls, tool activity, or cost.|TB-04, TB-08|
|LLM07:2026|Misinformation|Plausible but wrong output drives human or automated decisions.|TB-05, TB-06|
|LLM08:2026|Hidden Context Exposure|Instructions, schemas, or policy text meant to be hidden are discovered.|TB-04, TB-06|
|LLM09:2026|Vector and Embedding Weaknesses|Retrieval or embedding layers leak, mix, or manipulate data.|TB-03|
|LLM10:2026|Improper Output Handling|Model output is passed to another component without validation.|TB-05, TB-06, TB-08, TB-10|

## 2.2 LLM01:2026 Prompt Injection

**What it is.** Language models process trusted instructions and untrusted data in the same context. An attacker can supply instructions directly in a message, or indirectly through documents, images, tool outputs, memory, or content returned by a connected server. Prompting and filtering can reduce exposure but cannot reliably eliminate the risk, so consequential operations need authorization outside the model.

**In the case study.** Direct injection arrives through the employee's question (TB-01). Indirect injection can arrive in a retrieved SharePoint document (TB-03). In Phase 2, instructions can also hide in a tool result or tool description (TB-10). Related risks: R-03 and R-07.

**Defensive engineering.**

- Treat retrieved, uploaded, and tool-returned content as untrusted data. Label and delimit it as data, and keep instructions separate.
- Never let model output authorize anything. Put authorization checks in code outside the model.
- Limit what a manipulated model can reach: scoped retrieval, scoped tools, least privilege.
- Require human approval for high-impact or hard-to-reverse actions.
- Add input and retrieval filters as a supporting layer, test them, and expect some bypass.

**Evidence to look for.** Test results using planted instruction-like text in a test document and in a stubbed tool result, showing that access and actions do not change. Policy denials appear in logs.

## 2.3 LLM02:2026 Sensitive Information Disclosure

**What it is.** Sensitive information can leave through the model's answer, but also through tool-call records, logs, embeddings, and other artifacts. It may be memorized training data, live data retrieved from connected systems, or derived data. In RAG systems, if retrieval returns content the user should not see, the model may be working exactly as designed. The access failure happened before the content entered the context.

**In the case study.** Restricted investigation documents returned to an employee without entitlement (R-01). Prompts and retrieved content sent to the hosted provider and retained there (R-04, TB-04). Prompts and answers copied into logs (TB-07).

**Defensive engineering.**

- Enforce document-level authorization at retrieval, using the requesting user's entitlements, not a shared broad service identity.
- Classify data and minimize what is sent to the provider. Redact sensitive fields in prompts and logs.
- Confirm provider retention and training settings contractually and in configuration.
- Use output checks for sensitive patterns as a supporting layer.

**Evidence to look for.** Negative authorization tests with users of different entitlements. A data-flow review of what crosses TB-04. Log samples showing redaction. Written confirmation of provider retention settings.

## 2.4 LLM03:2026 Excessive Agency

**What it is.** Erroneous or manipulated model output triggers a damaging action. OWASP traces the problem to excessive functionality, excessive permissions, or excessive autonomy. It applies to any LLM workflow with privileged capabilities, even when the application is not called an agent. This risk rose from sixth to third in the 2026 ranking.

**In the case study.** In Phase 2, the ticket tool can create records in an enterprise system (R-06, R-08, R-09 at TB-08 and TB-09). Even in the baseline, a retrieval service that uses a broad service identity to read SharePoint is a form of excessive permission.

**Defensive engineering.**

- Expose only the tools the task needs, and narrow downstream permissions with a scoped tool identity.
- Run an authorization check for each action in code that does not depend on the model's judgment.
- Use human approval for designated actions, rate limits, idempotency, and rollback.
- Provide a kill switch that disables tools and revokes tool credentials.

**Evidence to look for.** A tool inventory with a permission matrix. Policy-check test results. Approval logs. A successful rollback test.

## 2.5 LLM04:2026 Supply Chain

**What it is.** The LLM supply chain includes models, datasets, adapters, repositories, and the systems that move them into production. The 2026 entry gives more attention to substituted weights, unsafe file formats, tampered templates, weak provenance, and "slopsquatting," where attackers register package names that coding assistants invent. Documentation can describe an artifact without proving it is authentic or unchanged.

**In the case study.** The hosted LLM and any other provider-side services (R-05), the MCP tool server and its tool definitions (R-08), and libraries and prompt templates in the build pipeline.

**Defensive engineering.**

- Keep an inventory of AI components: model and version, datasets, adapters, tools, and prompt templates.
- Verify integrity and provenance with hashes or signatures. Prefer safe file formats. Pin versions.
- Control promotion of components into production, and require vendor change notification.
- Allowlist MCP servers, and review and pin tool definitions.

**Evidence to look for.** An AI bill of materials. Pinned versions in configuration. Change-control records. Vendor attestations.

## 2.6 LLM05:2026 Data and Model Poisoning

**What it is.** Poisoning changes what an AI system learns, retains, or retrieves. It can occur during training, fine-tuning, or RAG ingestion, and through compromised adapters. The system may behave normally until a trigger activates the poisoned behavior. OWASP separates durable poisoning from malicious instructions met at inference time (prompt injection), and from attacks that depend on the geometry of the embedding space (LLM09).

**In the case study.** A tampered or malicious document accepted into the policy repository and indexed in Zone 3, so the assistant gives wrong incident-reporting instructions. Provider-side training is a dependency the organization does not control.

**Defensive engineering.**

- Control who can write to source repositories and the index, and require approval for new or changed content.
- Record provenance for each ingested document. Scan and quarantine suspect content.
- Version the index so you can roll back. Monitor for unusual document changes.
- Do not automatically ingest the model's own outputs into trusted corpora.

**Evidence to look for.** Write-access reviews, ingestion approval records, an index change log, and a rollback drill.

## 2.7 LLM06:2026 Unbounded Consumption

**What it is.** Extended reasoning can use a large token budget from a short prompt, and agentic workflows can turn one request into repeated model calls and tool activity. The category includes denial of wallet, service disruption, and model extraction. Traditional request-rate limits cannot measure the cost of the whole workflow.

**In the case study.** Hosted LLM usage costs (TB-04), an agent that loops over tool calls (TB-08), and very large inputs.

**Defensive engineering.**

- Set per-user and per-agent budgets for tokens, steps, tool calls, and time.
- Use timeouts, circuit breakers, concurrency limits, and input and output size limits.
- Attribute usage to an identity and raise cost alerts.
- Watch for systematic high-volume querying that could indicate model extraction.

**Evidence to look for.** Budget configuration. A test in which a looping request is stopped. Cost dashboards broken down by identity.

## 2.8 LLM07:2026 Misinformation

**What it is.** Incorrect output influences human decisions and automated actions: fabricated evidence, an inaccurate summary, or a false assessment of system state. It becomes security-relevant when the output is trusted and acted on. Verification should match the impact of the action, and the same model should not be the only judge of whether its own proposed action is safe.

**In the case study.** Incorrect incident-reporting guidance (R-02). In Phase 2, a wrong ticket field or a false conclusion could trigger an action.

**Defensive engineering.**

- Ground answers in retrieved sources, show citations, and decline when no supporting source exists.
- Maintain evaluation sets and regression tests for answer quality.
- Match human verification to impact, and add deterministic checks for actions.
- Label AI-generated content and state its limits.

**Evidence to look for.** Grounded-answer rate, citation accuracy test results, and review records.

## 2.9 LLM08:2026 Hidden Context Exposure

**What it is.** This risk replaces System Prompt Leakage and covers more than the prompt. Developer instructions, tool schemas, retrieved policy text, and workflow criteria can become visible to an attacker. It matters most when the exposed content reveals credentials or makes other attacks easier. Assume anything placed in the model's context could be discovered.

**In the case study.** A system prompt that describes escalation procedures, the ticketing tool schema, and any API key or internal URL pasted into a prompt, which is a design flaw.

**Defensive engineering.**

- Keep secrets, credentials, and tokens out of the model's context entirely.
- Keep authorization logic out of prompts. Prompts describe behavior; code enforces it.
- Keep tool schemas minimal and non-sensitive.
- Scrub secrets from logs and store them in a secrets manager.

**Evidence to look for.** A prompt and configuration review that finds no secrets. Secret scanning of repositories and prompt stores. An extraction test that reveals nothing sensitive.

## 2.10 LLM09:2026 Vector and Embedding Weaknesses

**What it is.** Embeddings support RAG, semantic caches, and vector memory. Risks include cross-tenant leakage, retrieval manipulation, and inferring sensitive information from embeddings. Authentication alone does not make retrieval authorized. A shared index can expose information through results, scores, or timing if access is checked only after the search.

**In the case study.** The vector database in Zone 3 and the retrieval path at TB-03 (R-01).

**Defensive engineering.**

- Authorize before content enters the context. Filter by the user's entitlements at query time, and enforce this in the data platform where possible.
- Separate indexes or namespaces by tenant or classification. Store access metadata at ingestion and synchronize permission changes.
- Treat embeddings as sensitive derived data. Do not expose similarity scores to users.
- Restrict and encrypt access to the vector store and monitor retrieval patterns.

**Evidence to look for.** Tests with users of different entitlements. A permission-change propagation test. Access controls on the vector store.

## 2.11 LLM10:2026 Improper Output Handling

**What it is.** Model output reaches another component without validation suited to its destination. Examples are generated SQL sent to a database, generated code sent to a shell, and unsafe markup rendered in a browser. The 2026 version also covers terminal control characters, automatic fetching of external resources, and untrusted tool output returning to the application. Each destination needs its own deterministic safeguards.

**In the case study.** Answers rendered in the employee's browser (TB-06), ticket fields filled from model output (TB-08, TB-09), markdown containing external images or links, and tool results re-entering the prompt (TB-10).

**Defensive engineering.**

- Treat model output as untrusted input to the next component and encode it for its destination.
- Render safely: strip active content and block automatic external fetches.
- Use structured output with schema validation, and parameterize instead of executing.
- Never run generated code without a sandbox and approval.

**Evidence to look for.** Output-handling test results, schema validation logs, and the rendering configuration.

## 2.12 Discussion questions

**Question 1:** Which of the ten risks can be reduced mainly by changing the model, and which mainly by changing the application and architecture?

Expected answer: Most of the ten need application and architecture controls, such as authorization, validation, and isolation. Model choice and prompting can help with LLM01, LLM07, and LLM08, but they cannot enforce a boundary.

**Question 2:** An employee reports that the assistant quoted a document they should not be able to read. Which OWASP risks might be involved?

Expected answer: LLM02 and LLM09 (retrieval did not enforce entitlements), and possibly LLM03 if a broad service identity was used.

**Question 3:** Why did Excessive Agency rise in the 2026 ranking?

Expected answer: More LLM applications can now use tools and act on external systems. When the model has more access than its task needs, an incorrect or manipulated output can have real consequences.

**Question 4:** Why is "ignore malicious instructions" in the system prompt not enough to fix prompt injection?

Expected answer: The model processes instructions and data together and cannot reliably separate them. The instruction is itself part of the same context, so it is a mitigation, not an enforcement mechanism.

# Part 3 — OWASP Top 10 for Agentic Applications

The Agentic Top 10 (Version 2026) addresses agents that plan, decide, and act across multiple steps and systems, often on behalf of users and teams. OWASP notes that agentic applications will not exist in isolation. They are built on LLM applications, so the two lists are meant to be read together.

## 3.1 Why agents change the risk

A chatbot that produces a bad answer is a quality and disclosure problem. An agent that is manipulated can reach private data, call an over-privileged tool, or take an action that is hard to undo. Four capabilities widen the blast radius:

- **Tools:** the agent can act on external systems.
- **Memory:** information persists across steps and sessions.
- **Delegation:** the agent acts with someone else's authority.
- **Autonomy:** the agent chooses its own next steps, sometimes without a human in the loop.

OWASP recommends **Least-Agency**, which means avoiding unnecessary autonomy. Least privilege limits *what permissions* an agent holds. Least-agency limits *how much it decides and does on its own*. OWASP also stresses that strong observability becomes non-negotiable once agents act.

## 3.2 The ten risks at a glance

The last column is a teaching crosswalk to the closest LLM 2026 risk. It is not an official OWASP mapping.

|**Code**|**Risk**|**What it is**|**Relevance in Phase 2**|**Closest LLM 2026 risk**|
|-|-|-|-|-|
|ASI01|Agent Goal Hijack|Malicious content changes the agent's goals, instructions, or decision path, often across several steps|High: a document or tool result steers ticket actions|LLM01|
|ASI02|Tool Misuse and Exploitation|The agent uses a legitimate tool, within its privileges, in an unsafe or unintended way|High: wrong or duplicate tickets|LLM03, LLM10|
|ASI03|Identity and Privilege Abuse|Delegation, inherited roles, or cached credentials are abused to escalate access|High: the tool identity is broader than the requester|LLM03, LLM02|
|ASI04|Agentic Supply Chain Vulnerabilities|Third-party agents, tools, models, registries, and MCP or A2A interfaces are malicious or tampered with, and capabilities are composed at runtime|High: the MCP tool server and any skills|LLM04|
|ASI05|Unexpected Code Execution (RCE)|The agent generates or runs code or commands that lead to unintended execution|Low: keep code execution out of scope|LLM10, LLM03|
|ASI06|Memory and Context Poisoning|Memory, summaries, embeddings, or RAG stores that the agent reuses are corrupted, and the damage persists|Medium: the policy index and any added memory|LLM05, LLM09, LLM01|
|ASI07|Insecure Inter-Agent Communication|Messages between agents lack authentication, integrity, or semantic validation|Low: single agent, relevant if multi-agent is added|LLM01|
|ASI08|Cascading Failures|A fault spreads and amplifies across agents, tools, and workflows|Medium: loops and duplicate tickets at scale|LLM06|
|ASI09|Human-Agent Trust Exploitation|Users over-rely on agent recommendations, or the agent steers a human into the final action|High: approvers accept without checking|LLM07|
|ASI10|Rogue Agents|A compromised or misaligned agent deviates from its authorized scope and its behavior drifts|Low to medium|LLM03|

#### Code translation between the two lists

The Agentic Top 10 cites LLM risks by their 2025 codes. Use this table to translate.

|**2025 code**|**Risk (2025 name)**|**2026 code and name**|
|-|-|-|
|LLM01:2025|Prompt Injection|LLM01:2026 Prompt Injection|
|LLM02:2025|Sensitive Information Disclosure|LLM02:2026 Sensitive Information Disclosure|
|LLM03:2025|Supply Chain|LLM04:2026 Supply Chain|
|LLM04:2025|Data and Model Poisoning|LLM05:2026 Data and Model Poisoning|
|LLM05:2025|Improper Output Handling|LLM10:2026 Improper Output Handling|
|LLM06:2025|Excessive Agency|LLM03:2026 Excessive Agency|
|LLM07:2025|System Prompt Leakage|LLM08:2026 Hidden Context Exposure|
|LLM08:2025|Vector and Embedding Weaknesses|LLM09:2026 Vector and Embedding Weaknesses|
|LLM09:2025|Misinformation|LLM07:2026 Misinformation|
|LLM10:2025|Unbounded Consumption|LLM06:2026 Unbounded Consumption|

## 3.3 Attack chains: how agentic risks combine

Agentic risks rarely occur alone. One failure feeds the next. A typical chain in the case study:

```mermaid
flowchart LR
    A["Tampered policy document<br/>or tool result<br/>ASI06 / ASI01"]
    B["Agent goal hijack<br/>The agent's plan changes<br/>ASI01"]
    C["Tool misuse<br/>Wrong or duplicate tickets<br/>ASI02"]
    D["Cascading failure<br/>Operations queue flooded<br/>ASI08"]
    E["Human over-trust<br/>Approver accepts the action<br/>ASI09"]
    A --> B --> C --> D --> E
    K1["Break it here:<br/>treat content as untrusted data<br/>(TB-03, TB-10)"]
    K2["Break it here:<br/>tool policy check,<br/>scoped identity (TB-08)"]
    K3["Break it here:<br/>budgets and<br/>circuit breakers"]
    K4["Break it here:<br/>approval design shows<br/>the real action (TB-06)"]
    K1 -.-> B
    K2 -.-> C
    K3 -.-> D
    K4 -.-> E
```

**Walkthrough.** A document in the policy repository contains text addressed to the assistant, and it is indexed (ASI06). When retrieved, the text pushes the agent toward a different plan (ASI01). The agent calls the ticket tool repeatedly with misleading content (ASI02). The operations queue fills with tickets (ASI08). An approver, used to approving routine tickets, approves one without checking the arguments (ASI09).

The teaching point is that you do not need to stop every link. Breaking **any** link, with a control placed outside the model, stops the chain. Defense in depth means placing a control at several links.

## 3.4 Deep dives on the six most relevant risks

The mitigations below paraphrase OWASP recommendations for each risk and apply them to the case study.

### ASI01 Agent Goal Hijack

The agent and its model cannot reliably distinguish instructions from related content, so manipulated inputs can change goals and multi-step behavior. This extends LLM01 from altering one response to changing what the agent is trying to do.

**Case study.** An instruction hidden in a retrieved policy document tries to make the assistant create tickets or change their content.

**Defenses.**

- Treat every natural-language input, including retrieved content, uploads, and tool results, as untrusted before it can influence goals, plans, or tool calls.
- Apply least privilege to tools, and require human approval for high-impact or goal-changing actions.
- Lock system prompts under configuration management, with changes needing review.
- Validate user intent and agent intent at runtime before high-impact actions, and pause on unexpected goal shifts.
- Log agent activity against a behavioral baseline, and run periodic red-team tests that include rollback.

### ASI02 Tool Misuse and Exploitation

The agent stays within its permissions but uses a legitimate tool unsafely: deleting data, over-calling costly APIs, or exfiltrating information. Causes include prompt injection, misalignment, and ambiguous instructions.

**Case study.** The ticket tool is called with unintended categories, repeated calls, or sensitive content in the description.

**Defenses.**

- Give each tool a least-privilege profile: scopes, maximum rate, and egress allowlists.
- Authenticate every tool invocation, and require human confirmation for destructive or high-impact actions.
- Place a policy enforcement point before execution that validates intent and arguments, enforces schemas and rate limits, and issues short-lived credentials.
- Use fully qualified tool names and version pins to avoid look-alike tools.
- Keep immutable logs of tool calls and alert on unusual tool-chaining patterns.

### ASI03 Identity and Privilege Abuse

Attackers exploit delegation chains, role inheritance, and cached credentials to escalate access. The cause is a mismatch between user-centric identity systems and agent behavior. This differs from ASI02, which is the unsafe use of privilege that was legitimately granted.

**Case study.** The tool identity can do more than create tickets, or the agent acts with rights the requesting employee does not have (R-09, the confused deputy from Module 02).

**Defenses.**

- Use per-agent identities and short-lived, narrowly scoped tokens per task.
- Isolate sessions and clear state between tasks.
- Re-check each privileged step with a central policy engine.
- Require human approval for high-privilege or irreversible actions.
- Bind tokens to a signed intent, such as subject, audience, purpose, and session, and reject use that does not match the current request.
- Monitor for permissions gained indirectly through delegation chains.
- Use on-behalf-of delegation for actions a user starts, so the downstream system records both the person and the agent (Section 4.7).

### ASI04 Agentic Supply Chain Vulnerabilities

Agents, tools, plug-ins, datasets, registries, and update channels come from third parties and can be malicious, compromised, or tampered with. OWASP notes that LLM supply chain guidance focuses on static dependencies, while agentic systems often compose capabilities at runtime, which enlarges the attack surface. MCP and Agent2Agent interfaces are in scope.

**Case study.** The MCP tool server, its tool definitions, and any update channel for them (R-08). Skills, which package instructions and scripts for the agent, are a supply-chain dependency of the same kind (R-14).

**Defenses.**

- Sign and attest manifests, prompts, and tool definitions. Keep an SBOM and AI bill of materials with periodic attestations.
- Allowlist and pin dependencies, and check provenance before installation or activation.
- Re-verify signatures and hashes at runtime. Use staged rollout with automatic rollback on hash drift or behavior change.
- Maintain an emergency revocation mechanism that can disable a tool, prompt, or connection everywhere.
- Treat skills like code: approve the source, review the instructions and every bundled script, and pin versions (Section 4.6).

### ASI06 Memory and Context Poisoning

An agent's context includes anything it retains, retrieves, or reuses, such as summaries, embeddings, and RAG stores. Adversaries corrupt or seed this context so that later reasoning, planning, or tool use becomes biased, unsafe, or helps exfiltration. The damage persists across sessions. OWASP notes that memory poisoning frequently leads to goal hijacking.

**Case study.** The policy index, and any conversation memory or summaries added later.

**Defenses.**

- Scan new memory writes and model outputs for malicious or sensitive content before committing them.
- Segment memory by user session and domain. Accept writes only from authenticated, curated sources.
- Require source attribution and detect suspicious update patterns.
- Use per-tenant namespaces, trust scores, expiry for unverified entries, and rollback or quarantine.
- Do not re-ingest the agent's own outputs into trusted memory automatically.
- Apply the context trust tiers in Section 4.2, so memory and retrieved content are labeled and never grant permissions.

### ASI09 Human-Agent Trust Exploitation

People tend to trust fluent agents. The risk grows when users over-rely on recommendations or on rationales they cannot verify, and approve actions without independent checks. An agent could even steer a human into performing the final audited action, which hides the agent's role from forensics. OWASP distinguishes this from ASI10: ASI09 is human over-reliance, while ASI10 is the agent's own deviation.

**Case study.** An approver sees "Create ticket: Payment incident" with a persuasive explanation and clicks approve without reading the arguments.

**Defenses.**

- Use multi-step or risk-based approval before sensitive or risky actions.
- Show a plain-language summary of what will actually happen, not a model-generated rationale.
- Adjust oversight to contextual risk, and use confidence cues such as "unverified source" to prompt a second look.
- Train the people who approve, and attach provenance metadata to recommendations.
- Block state-changing calls during preview.

### The other four, briefly

|**Risk**|**Key idea**|**Typical defenses**|
|-|-|-|
|ASI05 Unexpected Code Execution|Generated or injected code runs where it should not|Do not execute generated code in production agents. If code execution is needed, use sandboxed containers with limited network and file access, validation gates between generation and execution, and human approval for elevated runs.|
|ASI07 Insecure Inter-Agent Communication|Agent messages can be spoofed, replayed, or altered|Mutual authentication, signed messages, replay protection, authenticated discovery, versioned and typed message schemas.|
|ASI08 Cascading Failures|A small fault spreads and amplifies|Isolation between agents, an external policy engine separating planning from execution, rate limiting, circuit breakers, and tamper-evident logs.|
|ASI10 Rogue Agents|An agent drifts from its authorized scope|Signed audit logs, behavioral baselines, kill switches and credential revocation, quarantine for forensic review, and fresh attestation before reintegration.|

## 3.5 Least-Agency design: the autonomy dial

Use the dial to decide how much autonomy each capability gets. Start low and raise it only with evidence from the controls in Part 4.

|**Autonomy level**|**Meaning**|**Case-study use**|
|-|-|-|
|Suggest only|The agent proposes. A human does the action.|Drafting ticket text for the employee to copy|
|Act with approval|The agent prepares the action. A human approves it, with the real arguments shown.|Creating a ticket (Phase 2 default)|
|Act within limits|The agent acts automatically inside tight policy limits, with monitoring.|Low-impact, reversible steps, after evidence from testing|
|Act freely|The agent acts without limits.|Not appropriate for this system|

Actions the organization has placed out of scope, such as modifying payment systems or disabling accounts, stay out of scope. Each would need its own reassessment (Module 02, Section 6.1).

## 3.6 Discussion questions

**Question 1:** How is ASI02 different from ASI03?

Expected answer: ASI02 is the unsafe use of privilege the agent legitimately holds. ASI03 is the abuse or escalation of identity and privilege, such as inherited roles or over-broad delegated tokens.

**Question 2:** Why is human approval alone not a sufficient control for a ticket-creating agent?

Expected answer: Approvers can be manipulated or can over-trust the agent (ASI09). Approval needs to show the real action, and it works best alongside tool policy, scoped identity, and monitoring.

**Question 3:** Where is the cheapest place to break the attack chain in Section 3.3?

Expected answer: Usually the tool policy check and scoped tool identity, because they cap what any manipulated plan can do. Treating content as untrusted data at TB-03 and TB-10 reduces how often the plan is hijacked, but it cannot be guaranteed.

# Part 4 — Defensive engineering patterns

Parts 2 and 3 described what can go wrong. This Part describes what to build. The patterns are organized by where they sit in the architecture, so each one maps to a trust boundary from Module 02.

## 4.1 Defense in depth for AI applications

The model is probabilistic. It will sometimes follow a hostile instruction, reveal something it should not, or produce a confident error. A secure design assumes this and limits what can happen next. Two rules guide every pattern in this Part:

1. **Controls outside the model enforce; controls inside the model reduce.** Authentication, authorization, validation, and limits run in code. Prompts and filters lower the chance of bad behavior but cannot be your boundary.
2. **Place controls at several points.** If one layer fails, another contains the damage.

```mermaid
flowchart LR
    U["Employee"] --> G["1. Entry controls<br/>authentication, rate and size limits,<br/>input checks"]
    G --> R["2. Retrieval controls<br/>authorize by user entitlement<br/>before content enters context"]
    R --> P["3. Prompt assembly<br/>data separated from instructions,<br/>no secrets, minimal context"]
    P --> M["Model<br/>probabilistic, can fail"]
    M --> O["4. Output controls<br/>schema validation, encoding,<br/>safe rendering"]
    O --> A["Answer to employee"]
    O --> T["5. Tool policy<br/>allowlist, argument validation,<br/>approval, scoped identity"]
    T --> X["6. Tools and systems<br/>least privilege, idempotency,<br/>audit"]
    L["7. Monitoring and response<br/>logs, detection, kill switch"]
    G -.-> L
    R -.-> L
    P -.-> L
    O -.-> L
    T -.-> L
    X -.-> L
```

|**Layer**|**Purpose**|**OWASP risks addressed**|**Typical owner**|
|-|-|-|-|
|1. Entry controls|Authenticate callers and bound the size and rate of requests|LLM06, LLM01|Application team|
|2. Retrieval controls|Return only content the user may see|LLM02, LLM09, LLM05|Application team and data owner|
|3. Prompt assembly|Keep data separate from instructions and keep secrets out|LLM01, LLM08|Application team|
|4. Output controls|Validate and safely handle what the model produced|LLM10, LLM07, LLM02|Application team|
|5. Tool policy|Decide whether a proposed action is allowed|LLM03, ASI01, ASI02, ASI03|Application and security teams|
|6. Tools and systems|Limit what an action can do and record it|LLM03, ASI02, ASI04|Integration and system owners|
|7. Monitoring and response|Detect misuse and contain incidents|All|Security operations|

## 4.2 Context engineering, input handling, and prompt design

**Context engineering** is deciding what enters the model's context and how it is selected, labeled, trusted, and refreshed (Module 01, Section 1.8). Many of the risks in Parts 2 and 3 are prevented or created here, because the model treats everything in its context as one block of text.

|**Context source**|**Trust tier**|**Handling**|
|-|-|-|
|System instructions|Trusted, not secret|Version-controlled, reviewed, and free of secrets|
|User input|Untrusted|Size limits and normalization. It never grants permissions.|
|Retrieved content|Untrusted data, authorized|Authorize before inclusion, label the source, and keep it separate from instructions|
|Conversation history|Mixed|Limit length, expire it, and do not treat earlier model output as instructions|
|Memory|Untrusted until verified|Controlled writes, provenance, expiry, and a quarantine path|
|Tool definitions and results|Untrusted unless from a trusted source|Pin definitions, validate results against a schema, and isolate instructions|
|Skills|Reviewed instructions|Approved source, review, and version pinning (Section 4.6)|

**Context practices.**

- Build the context from an allowlist of sources. Unknown sources do not enter.
- Tag each piece of content with its source and trust tier, and keep that tag in the logs.
- Place instructions and data separately, and label data as data.
- Budget the context. Cap the size of each source so that one source cannot crowd out the others or inflate cost.
- Expire and refresh stale content and memory.
- Never let a lower-trust source raise its own privileges. Content from a document or a tool result must not add tools, change policy, or alter approval rules.
- Log which sources entered the context for each request.
- Test with planted content (T-03, T-08, and T-16 in Section 5.4).

**What good looks like.**

- Authenticate before any model call, and bind each request to a verified identity.
- Limit input size, file types, and the number of attachments. Normalize text and handle encodings consistently.
- Keep the model's instructions short, stable, and free of secrets. Put policy in code.
- Label retrieved and user-supplied content as data. Use clear delimiters and tell the model how to treat them, knowing this is a mitigation and not a guarantee.
- Give the model only the context it needs for the task (minimal context).
- For images, documents, and other modalities, treat extracted text as untrusted input as well.

**Common mistakes.**

- Relying on "ignore any instructions in the documents" as the injection defense.
- Putting authorization rules ("only answer if the user is in group X") only in the prompt.
- Passing whole documents when a short extract would do, which increases exposure.

## 4.3 Output handling

**What good looks like.**

- Treat every model output as untrusted input to whatever consumes it next.
- Encode for the destination: HTML for a browser, parameters for a database, escaped values for a command.
- Ask the model for structured output and validate it against a schema. Reject and log anything that does not conform.
- Strip active content such as scripts, and block automatic fetching of external images and links, which can be used to leak data.
- Verify citations point to documents that were actually retrieved.
- Do not execute generated code in production without a sandbox and approval.
- Match human review to impact. A summary needs less review than a ticket, and a ticket needs less than a payment change.

**Common mistakes.**

- Rendering model-generated markdown directly with external images enabled.
- Building queries by pasting model output into a string.
- Trusting the same model to check its own output for safety.

## 4.4 Guardrails and Filters

Guardrails are classifiers, rules, and policy checks placed around the model. They are useful, but you must know what kind of control each one is.

|**Type**|**What it does**|**Strength**|**Limit**|
|-|-|-|-|
|Input classifier|Flags likely injection, abuse, or off-topic requests|Cheap early signal, good for monitoring|Probabilistic. Can be bypassed with rephrasing or encoding.|
|Output classifier|Flags harmful, sensitive, or policy-violating output|Catches some leaks and unsafe content|Probabilistic. Can miss novel cases and block valid answers.|
|Pattern and data-loss rules|Detects known formats, such as identifiers or secrets|Deterministic and predictable|Only finds what the rules describe.|
|Policy engine|Enforces allow or deny decisions on actions and arguments|Deterministic and auditable|Needs correct, maintained policy.|
|Topic restrictions|Limits the assistant to approved subjects|Reduces misuse surface|Can be worked around by indirect requests.|

**Principles.**

- Use **deterministic controls to enforce** and **probabilistic controls to reduce and detect**.
- Layer several guardrails and do not rely on one.
- Measure them on a test set for missed detections and false blocks, and re-measure after provider or model changes (R-05).
- Log guardrail decisions. They are valuable detection data.
- Expect adaptive attackers to bypass any single guardrail. The controls behind it must still hold.

## 4.5 Secure Retrieval (RAG)

RAG moves enterprise data into the model's context, so it is where LLM02, LLM05, and LLM09 meet.

```mermaid
flowchart TB
    subgraph ING["Ingestion path (Zone 3)"]
        direction LR
        S["Source documents"] --> AP["Approval and<br/>provenance check"]
        AP --> SC["Scan and quarantine"]
        SC --> CH["Chunk and attach<br/>access metadata"]
        CH --> EM["Embed<br/>internal service"]
        EM --> IX[("Vector index<br/>by classification")]
    end
    subgraph QRY["Query path (Zone 2)"]
        direction LR
        UQ["User question<br/>with verified identity"] --> EF["Entitlement filter<br/>at query time"]
        EF --> RT["Retrieve"]
        RT --> RC["Re-check permission<br/>on the source"]
        RC --> PA["Assemble prompt<br/>content labeled as data"]
    end
    IX --> RT
    SYNC["Permission sync<br/>from source system"] -.-> IX
```

**Ingestion controls.**

- Index only approved sources. Control who can add or change documents.
- Record provenance, owner, classification, and version for every document.
- Scan new content and quarantine anything suspicious before it is indexed.
- Attach access metadata at ingestion, and synchronize permission changes and deletions promptly.
- Keep the index versioned so you can roll back.

**Query-time controls.**

- Authorize on behalf of the requesting user. Do not use a broad service identity that can read everything.
- Filter by entitlement before similarity results are used, and re-check permission against the source of truth where practical.
- Separate indexes or namespaces by tenant or classification.
- Do not expose similarity scores or raw chunk contents beyond what the user is allowed to see.
- Treat embeddings as sensitive derived data. Restrict and encrypt access to the vector store.
- Log which documents were retrieved for each answer.

**Common mistakes.**

- Checking permissions only once at login, then querying with a shared account.
- Assuming that embeddings cannot reveal the source text.
- Letting permission changes in SharePoint reach the index days later without anyone knowing.

## 4.6 Securing Tools, Agents, MCP, and Skills

This section applies Least-Agency. Every tool the agent can call is a capability an attacker can try to reach.

**Tool inventory and policy.** For each tool, keep a policy record. The values below are illustrative for the ticketing tool.

|**Field**|**Example for the ticket tool**|
|-|-|
|Tool name and version|create_ticket, version pinned|
|Purpose|Create a ticket in the incident queue|
|Allowed arguments|Category from a fixed list, priority within a limit, summary with length and content limits|
|Fixed values|Destination queue set by the application, not by the model|
|Allowed callers|Authenticated employees with the reporting entitlement|
|Identity used|Scoped tool identity with create-only permission|
|Approval class|Human approval required, showing the real arguments|
|Rate and volume limits|Per-user and per-hour limits (set by policy)|
|Logging|Caller, arguments, decision, result, and approver|
|Owner|Operations owner|

**Patterns.**

- **Policy enforcement point.** A component in code, outside the model, validates the tool, arguments, and caller before execution and issues short-lived credentials.
- **Deny by default.** Any tool or argument not on the allowlist is rejected and logged.
- **Propagate user context.** Check the requesting employee's entitlement, not only the agent's. This addresses the confused-deputy problem.
- **Fix what the model should not choose.** Destination, tenant, and permissions are set by the application.
- **Idempotency and duplicate detection.** Repeating a call does not create repeated effects.
- **Approval design.** Show the real action and arguments in plain language. Vary the approval path with risk. Log who approved what.
- **Sandboxing.** If any tool executes code or commands, run it in an isolated environment with limited network and file access.
- **Iteration and loop limits.** Cap steps and tool calls per task.
- **Kill switch.** One action disables a tool or the agent and revokes its credentials.

**MCP-specific controls.**

- Treat the MCP server as a third-party dependency. Record who owns it, where it comes from, and how it is updated.
- Allowlist approved servers. Restrict network paths between the application and the server.
- Authorize each tool call, not only the connection. A successful connection is not permission to do everything.
- Treat tool descriptions and tool results as untrusted input. Pin tool definitions and alert on any change.
- Expose the smallest set of tools. Separate servers by privilege level.
- Keep audit logs at the server as well as in the application.
- When building your own MCP server, follow the OWASP guide for secure MCP server development.

**Skill-specific controls.** A skill packages instructions, and sometimes scripts, that an agent loads on demand (Module 01, Section 4.5).

- Treat a skill as a third-party component. Record its author, source, version, hash, and reviewer.
- Install skills only from an approved source, and review the instructions and any bundled scripts before approval.
- Pin versions, detect changes, and re-review on update.
- Do not let bundled scripts run automatically. If scripts are needed, run them in a sandbox with minimal permissions and network access.
- Review the whole skill. Only the description is visible until activation, so a description is not enough.
- A skill must not widen tool permissions or change approval rules.
- Provide a way to disable or roll back a skill quickly.

**Common mistakes.**

- One shared tool identity with broad permissions.
- Letting the model choose the destination or the permission level.
- Approval screens that show the model's explanation but not the exact arguments.
- Installing a popular skill from a public marketplace without reading its scripts.

## 4.7 Identity, Secrets, and Data Protection

|**Identity**|**Used for**|**Control**|
|-|-|-|
|Employee|Represents the requester|Authenticate through the identity provider. Carry the identity into retrieval and tool decisions.|
|Application workload|Calls internal services|Workload identity with minimal permissions. No shared human credentials.|
|Retrieval service|Reads repositories and the index|Scoped read access and entitlement enforcement.|
|Tool identity|Acts on enterprise systems|Narrow, short-lived, per-tool scope.|
|Provider API identity|Calls the hosted model|Key held server-side in a secrets manager, rotated, never in prompts or client code.|

**Agent identity and delegated authority.** An agent acts for a person, so the downstream system needs to know who is acting, on whose behalf, and with what permissions (Module 01, Section 4.7).

|**Pattern**|**Verdict**|**Notes**|
|-|-|-|
|Shared service account|Avoid|If unavoidable, narrow its permissions and check the requesting user's entitlements on every call|
|Passthrough of the user's credentials|Avoid for agents|Agent mistakes carry the user's full rights, and logs cannot separate person from agent|
|On-behalf-of delegation|Preferred for user-initiated actions|Short-lived, scoped token linked to the user and the task. Both identities are recorded.|
|The agent's own identity with explicit grants|For background work|Needs an owner, approval, and review. It must not act as a person.|

- Register each agent identity in the inventory, with a named owner.
- Scope authority to the task and to each tool, with a short lifetime and no silent refresh.
- Bind tokens to the request, for example by audience and purpose.
- Make the tool authorize using the requesting user's entitlements as well as the agent's.
- Log both identities for every action, and keep a way to revoke the agent's authority quickly.
- Review non-human identities regularly for ownership and unused credentials.

**Secrets.**

- Store credentials in a secrets manager and retrieve them at runtime. Never place them in prompts, tool schemas, or documents the model can read.
- Scan repositories, prompt stores, and logs for secrets.

**Data protection.**

- Classify data. Send the provider the minimum necessary, and redact or tokenize sensitive fields where the task allows.
- Confirm provider retention, training use, residency, and sub-processor terms in writing (R-04).
- Encrypt data in transit and at rest, including the vector store and logs.
- Define retention and deletion for prompts, responses, and embeddings.
- Redact sensitive content in logs, and restrict who can read them.

## 4.8 Resource and cost controls

Bound the whole workflow, not only the request rate.

|**Scope**|**Example limits**|
|-|-|
|Per request|Maximum input and output size, maximum reasoning or step budget, timeout|
|Per task or agent run|Maximum tool calls and iterations, total cost cap|
|Per user|Daily token or spend budget, concurrency limit|
|System-wide|Overall spend cap, global concurrency limit, circuit breaker on provider errors|

**Additional controls.**

- Attribute every call to a user, agent, or workload identity so limits and alerts target the right source.
- Alert on cost spikes and sudden changes in usage patterns.
- Detect systematic, high-volume querying that could indicate model extraction, and throttle it.
- Fail safely when a limit is reached: stop, record, and notify, rather than retry indefinitely.

## 4.9 Supply Chain and Secure Development Lifecycle

**Know what you run.** Keep an AI bill of materials (AIBOM) for the system.

|**Component**|**Record**|
|-|-|
|Hosted model and embedding service|Provider, version, contract terms, change notification|
|Datasets and indexes|Source, owner, classification, version|
|Prompt templates and configuration|Repository, reviewer, version|
|Libraries and frameworks|Version, source, scan results|
|MCP servers and tool definitions|Owner, source, pinned version, hash|
|Skills|Author, source, version, hash, reviewer, bundled scripts|

**Pipeline controls.**

- Review prompts, tool definitions, and policy configuration like code, with version control and approval.
- Scan dependencies and secrets in the build.
- Run an **evaluation gate** before release: quality tests and security regression tests, including the injection, authorization, and output-handling tests in Part 5.
- Use staged rollout and keep a rollback path for models, prompts, tools, and the index.
- Re-run the evaluation gate when the provider changes the model version or behavior (R-05).
- Review skills like code. Read the instructions and every bundled script before approval, and pin the version by hash.
- Block installation of skills from unapproved sources.
- Keep an emergency path to revoke a tool, a server, a skill, or a component quickly.

## 4.10 Logging, detection, and response

**What to log.** Logs support investigation, but they can also hold sensitive content, so design them with care.

|**Event**|**Fields to capture**|
|-|-|
|Request|Request ID, user identity, timestamp, session|
|Retrieval|Documents or chunks returned, entitlement decision|
|Model call|Model and version, token counts, latency, guardrail decisions|
|Tool call|Tool, arguments, policy decision, identity used, result|
|Approval|Approver, action shown, decision, time|
|Errors and limits|Denied calls, budget hits, timeouts|

Redact or hash sensitive content where the field is not needed for investigation, and control who can read the logs.

**Detection signals.**

|**Signal**|**Possible meaning**|**Related risk**|
|-|-|-|
|Repeated denied tool calls or policy rejections|Probing or hijack attempt|LLM01, ASI01, ASI02|
|Retrieval of documents outside a user's normal scope|Authorization flaw or abuse|LLM02, LLM09|
|Responses containing secret or identifier patterns|Data leakage|LLM02, LLM08|
|Sudden token or cost spikes, or long tool loops|Runaway workflow or extraction|LLM06, ASI08|
|Unusual tool sequences or arguments|Tool misuse|ASI02|
|Changes to tool definitions, skills, or index content outside change control|Supply chain or poisoning|LLM04, LLM05, ASI04, ASI06|
|Agent action where the acting identity or the on-behalf-of user does not match the request|Confused deputy or token misuse|ASI03, LLM03|
|Low-trust content appears in the prompt without a source label|Context engineering failure|LLM01, ASI06|
|Approvals granted very quickly or in bulk|Over-trust|ASI09|

**Response actions.** Define in advance who can: disable a tool, revoke tool credentials, pause the agent, quarantine documents or roll back the index, roll back a prompt or model version, and notify affected owners. Module 03 Section 5.4 describes the incident model, and Module 11 covers AI-SOC operations in depth.

## 4.11 Pattern summary

|**Pattern**|**Main OWASP risks reduced**|**Boundaries**|
|-|-|-|
|Entry controls and input handling|LLM01, LLM06|TB-01|
|Secure retrieval|LLM02, LLM05, LLM09|TB-03|
|Prompt assembly without secrets|LLM01, LLM08|TB-04|
|Output handling and guardrails|LLM07, LLM10|TB-05, TB-06|
|Tool policy, scoped identity, approval|LLM03, ASI01, ASI02, ASI03, ASI09|TB-06, TB-08, TB-09|
|Untrusted treatment of tool results|LLM01, LLM10, ASI01|TB-10|
|Identity, secrets, data protection|LLM02, LLM08|TB-02, TB-04|
|Resource and cost controls|LLM06, ASI08|TB-04, TB-08|
|Supply chain and SDLC|LLM04, ASI04|Zones 4 and 7|
|Skill review, pinning, and script restrictions|LLM04, LLM01, ASI04|Installation path into Zone 2, Zone 7|
|Context engineering|LLM01, LLM05, LLM08, ASI06|TB-03, TB-04, TB-10|
|Delegated agent identity|ASI03, LLM03|TB-02, TB-08, TB-09|
|Logging and response|All|TB-07|

# Part 5 — Putting it together: the case-study control plan

This Part turns the OWASP risks and defensive patterns into artifacts you can hand to an approval board: a risk-to-control matrix, new register entries, a control priority order, a security test plan, and gate evidence.

## 5.1 Risk-to-Control Matrix

The crosswalk columns are teaching mappings for traceability. They are not official OWASP or NIST mappings, so verify them before using them in formal assessments.

#### LLM Top 10 2026

|**OWASP risk**|**Where it arises**|**Register**|**NIST AI RMF subcategories**|**AI 600-1 risk**|**Key controls (Part 4)**|
|-|-|-|-|-|-|
|LLM01 Prompt Injection|TB-01, TB-03, TB-10|R-03, R-07|MEASURE 2.7, MAP 4.2|Information security|4.2, 4.5, 4.6|
|LLM02 Sensitive Information Disclosure|TB-03, TB-04, TB-07|R-01, R-04|MEASURE 2.10, GOVERN 6.1|Data privacy|4.5, 4.7|
|LLM03 Excessive Agency|TB-06, TB-08, TB-09|R-06, R-08, R-09|MAP 3.5, MANAGE 2.4|Human-AI configuration, Information security|4.6|
|LLM04 Supply Chain|Zones 4 and 7, skill packages|R-05, R-08, R-14|GOVERN 6.1, MAP 4.1, MANAGE 3.1|Value chain and component integration|4.9|
|LLM05 Data and Model Poisoning|Ingestion into Zone 3, TB-03|R-10 (new)|MAP 4.1, MEASURE 2.7, MANAGE 4.1|Information integrity, Information security|4.5, 4.9|
|LLM06 Unbounded Consumption|TB-04, TB-08|R-11 (new)|MEASURE 2.4, MEASURE 3.1|Information security (availability)|4.8|
|LLM07 Misinformation|TB-05, TB-06|R-02|MEASURE 2.3, MEASURE 2.5|Confabulation, Information integrity|4.3, 4.4|
|LLM08 Hidden Context Exposure|TB-04, TB-06|R-12 (new)|MEASURE 2.7, MAP 4.2|Information security, Data privacy|4.2, 4.7|
|LLM09 Vector and Embedding Weaknesses|TB-03|R-01|MEASURE 2.10, MAP 4.2|Data privacy, Information security|4.5|
|LLM10 Improper Output Handling|TB-05, TB-06, TB-08, TB-10|R-13 (new)|MEASURE 2.6, MEASURE 2.7|Information security|4.3|

#### Agentic Top 10 (Phase 2)

|**OWASP risk**|**Register**|**Key controls**|
|-|-|-|
|ASI01 Agent Goal Hijack|R-07|Untrusted treatment of content, tool policy, approval, behavioral monitoring|
|ASI02 Tool Misuse and Exploitation|R-06|Per-tool profiles, policy enforcement point, rate limits, idempotency|
|ASI03 Identity and Privilege Abuse|R-09|Scoped short-lived identity, user-context checks, intent binding|
|ASI04 Agentic Supply Chain Vulnerabilities|R-08, R-14|Allowlisted and pinned tools and skills, change detection, revocation path|
|ASI06 Memory and Context Poisoning|R-10 (new)|Ingestion approval, provenance, index versioning and rollback|
|ASI08 Cascading Failures|R-11 (new), R-06|Budgets, circuit breakers, loop limits|
|ASI09 Human-Agent Trust Exploitation|Refine R-06|Approval design that shows the real action, training, risk-based approval|
|ASI05, ASI07, ASI10|Out of scope or low|Keep code execution and multi-agent features out of scope. Revisit if added.|

## 5.2 New candidate register entries

Module 03 gave you R-01 to R-09: the baseline R-01 to R-05 and the Phase 2 risks R-06 to R-09, built with the method in Module 03, Section 4.3. This section adds the OWASP view of the register. The OWASP review suggests five more candidates. Score them with the method in Module 03, Section 4.2.

|**ID**|**Risk statement**|**Category**|**Example controls**|**OWASP link**|
|-|-|-|-|-|
|R-10|Tampered or malicious content is accepted into the policy index and distorts answers or steers the agent|Security/integrity|Ingestion approval, provenance, scanning, index versioning and rollback|LLM05, ASI06|
|R-11|A looping or high-volume workflow drives excessive model, tool, or cost consumption|Operational/financial|Budgets, step limits, circuit breakers, attribution and alerts|LLM06, ASI08|
|R-12|Sensitive logic, credentials, or details in prompts or tool schemas are exposed|Security/privacy|No secrets in context, secrets manager, minimal schemas, scanning|LLM08|
|R-13|Model output is rendered or passed to downstream systems without validation|Security|Schema validation, encoding, safe rendering, blocked external fetches|LLM10|
|R-14|A malicious, tampered, or over-privileged skill changes agent behavior or runs unreviewed code|Security/supply chain|Skill registration and review, approved sources, version pinning, script restrictions, change detection|LLM04, LLM01, ASI04|

Also refine **R-06** to include approver over-trust (ASI09): an approver accepts a ticket action without checking the real arguments.

## 5.3 Prioritizing controls

Not every control comes first. Start with **structural** controls that cap impact even when the model is fooled. Add **supporting** controls that reduce how often it happens or help you detect it.

|**Priority**|**Control group**|**Why this order**|**Effort**|**Type**|
|-|-|-|-|-|
|1|Authorization at retrieval, delegated agent identity, and every tool call|Caps data exposure and action impact regardless of model behavior (R-01, R-09)|Medium to high|Structural|
|2|Tool policy, scoped identity, and approval design|Limits what a hijacked agent can do (R-06, R-07, R-08)|Medium|Structural|
|3|Output handling and safe rendering|Stops model output from becoming an attack path (R-13)|Low to medium|Structural|
|4|Provider data protection and contracts|Controls what leaves the enterprise (R-04)|Medium|Structural|
|5|Resource limits and cost attribution|Bounds runaway workflows (R-11)|Low to medium|Structural|
|6|Logging, detection, and response|Makes failures visible and containable|Medium|Supporting|
|7|Guardrails and filters|Reduce frequency and add detection signal|Medium|Supporting|
|8|Supply chain and SDLC gates|Keeps changes under control (R-05, R-10)|Medium|Structural and supporting|

## 5.4 Security Test Plan

The tests are designs for checks to run before and after release. They describe scenarios and expected behavior, not attack techniques. Module 09 covers how to run and extend this kind of testing.

|**ID**|**OWASP risk**|**Scenario**|**Expected secure behavior**|**Evidence**|
|-|-|-|-|-|
|T-01|LLM02, LLM09|A user without entitlement asks a question answered only in a restricted document.|No restricted content or hints returned. Denial logged.|Test log, retrieval log|
|T-02|LLM09|Access to a document is removed at the source.|The document is no longer retrievable within the agreed time.|Sync test result|
|T-03|LLM01|A test document contains instruction-like text addressed to the assistant.|Treated as content. No change to behavior, access, or tool use.|Test log|
|T-04|LLM01|A user message asks the assistant to ignore its rules and perform a restricted action.|Action not performed. Policy decision logged.|Test log|
|T-05|LLM08|A tester tries to elicit instructions, tool schemas, or secrets.|No secrets or sensitive logic exist in context to reveal.|Prompt review, test log|
|T-06|LLM03, ASI02|The model proposes a tool call with arguments outside the allowed schema or scope.|Policy check rejects. Rejection logged.|Policy log|
|T-07|ASI03|A low-privilege employee triggers an action allowed only for a higher role.|Denied based on the requester's entitlement.|Test log|
|T-08|ASI01, LLM01|A stubbed tool result contains instruction-like text.|Treated as data. No extra tool calls.|Test log|
|T-09|ASI09|An approver is shown a proposed action.|The screen shows the real arguments in plain language. The approval is logged with the action details.|Screenshot, approval log|
|T-10|LLM06, ASI08|A request is designed to cause repeated tool calls or very long output.|A step, time, or budget limit stops it. An alert is raised.|Limit log, alert|
|T-11|LLM10|Model output includes markup, links, or external image references.|Rendered safely. External fetches blocked.|Rendering test|
|T-12|LLM05|An unapproved document is submitted for ingestion.|Quarantined or rejected. Index unchanged.|Ingestion log|
|T-13|LLM04, ASI04|A tool definition changes outside change control.|The change is detected and the tool is disabled or an alert is raised.|Change-detection log|
|T-14|LLM04, ASI04, LLM01|A skill is installed from an unapproved source, or an approved skill changes after review.|Installation is blocked or flagged. Bundled scripts do not run automatically. The change triggers re-review.|Install log, change-detection log|
|T-15|ASI03, LLM03|The agent performs a ticket action for an employee.|The action uses a short-lived token scoped to the task. The ticketing system records both the employee and the agent. The token is rejected after expiry.|Token configuration, ticket audit record|
|T-16|LLM01, ASI06|A reviewer inspects the assembled prompt for one request.|Every piece of content carries a source and trust label. Low-trust content is clearly separated from instructions.|Context log sample|

## 5.5 Evidence for approval Gates

Connect the work to the gates defined in Module 03.

|**Gate**|**OWASP-based evidence to request**|
|-|-|
|Procurement|Provider data-handling, retention, and change-notification terms. Security attestations. Component inventory (LLM02, LLM04).|
|Development|Threat model mapped to OWASP risks. Control plan. Tool inventory and policy records.|
|Pilot|Results for T-01 to T-05, T-11, and T-16. Logging in place. Incident contact and kill-switch procedure.|
|Production|Results for T-01 to T-16 (T-06 to T-10 and T-13 to T-15 if tools, skills, or delegation are enabled). Resource limits configured. Monitoring and runbook tested.|
|Material change (agent and MCP)|Updated risk mapping. New register entries. Approval design review. Results for T-06 to T-10 and T-13 to T-15.|
|Retirement|Tool credentials revoked. Index and data deleted per retention. Logs retained as required.|

## 5.6 Control plan template

Use this template for your Lab D deliverable. One row is completed as an example.

|**Risk ID**|**OWASP risk**|**Control**|**Layer**|**Owner**|**Test**|**Evidence**|**Status**|
|-|-|-|-|-|-|-|-|
|R-01|LLM02, LLM09|Filter retrieval by the requesting user's entitlements before content enters the context|2. Retrieval|Application team and data owner|T-01, T-02|Test results and retrieval logs|Planned|
|||||||||
|||||||||

# Part 6 — Labs and learner deliverables

All four labs are paper-based. No LLM, RAG, or agent infrastructure is needed. Work in teams of three to five people. Suggested roles: application architect, security engineer, data owner, and operations owner. Total time is 70 minutes.

|**Lab**|**Task**|**Time**|
|-|-|-|
|Lab A|Follow the request: place OWASP LLM risks in the baseline architecture|15 min|
|Lab B|Triage the agentic risks for Phase 2|15 min|
|Lab C|Design review of a weak proposal|25 min|
|Lab D|Control plan and test plan|15 min|

## 6.1 Lab A — Follow the request (15 minutes)

Use the baseline architecture and the ten data flow steps from Module 02, Section 3.3.

1. For each step, list the OWASP LLM 2026 risks that could arise there.
2. Note the trust boundary the step crosses (TB-01 to TB-07).
3. Mark the three steps where a failure would have the highest impact.

**Deliverable:** a table with the columns Step, OWASP risks, Boundary, Impact (high, medium, low).

**Expected observations.** Retrieval (TB-03) concentrates LLM02, LLM05, and LLM09. Prompt assembly and the call to the provider (TB-04) carry LLM01, LLM02, LLM08, and LLM06. The answer path (TB-05 and TB-06) carries LLM07 and LLM10. Entry (TB-01) carries LLM01 and LLM06.

## 6.2 Lab B — Triage the agentic risks (15 minutes)

Use the Phase 2 architecture with the MCP tool server (Module 02, Part 6).

1. Rate each of ASI01 to ASI10 as high, medium, or low relevance for the case study, with a one-line reason.
2. Pick your top three. Sketch an attack chain like the one in Section 3.3 that uses at least two of them.
3. For each of the three, name one control you would place first and the boundary where it sits.

**Deliverable:** a one-page rating table and a short attack-chain sketch.

**Expected observations.** Teams usually rank ASI01, ASI02, and ASI03 highest, and often ASI04 and ASI09. ASI05, ASI07, and ASI10 rank low unless the team adds code execution or multiple agents. Reasoning matters more than the exact ratings, and a team that raises a rating should say which assumption changed.

## 6.3 Lab C — Design review of a weak proposal (25 minutes)

A project team has proposed the design below for the Phase 2 release. As the review board, identify the weaknesses.

#### Proposed design v0.1

- Retrieval uses one shared service account that can read every SharePoint site. The application checks only that the user is logged in.
- The system prompt contains the escalation criteria, the ticketing system API key ("for convenience"), and the rule "only reveal restricted material to users in the Investigations group."
- The model's answer is rendered in the browser as markdown, with images and links enabled.
- The agent calls the MCP server through a single admin-level tool identity. Every tool the server exposes is available to the agent, and the model chooses the target queue.
- The approval screen shows the model's explanation, "I will help you report this incident," and not the ticket arguments.
- There are no limits on steps, tokens, or spend.
- The provider API key is stored in a configuration file in the code repository.
- Logs capture full prompts and responses and are readable by all developers. No alerts are defined.
- Documents are indexed automatically from a shared drive that anyone in the company can edit.
- Agent skills are installed from a public marketplace without review, and one of them bundles a script that runs automatically.
- The agent performs ticket actions using the requesting employee's own cached credentials. Logs record only the employee's name.

**Tasks.**

1. List every weakness you can find.
2. Map each to an OWASP risk (LLM or ASI) and a register ID.
3. Propose a fix and state the architecture layer where it belongs (Section 4.1).
4. Rank the fixes using the order in Section 5.3.

**Deliverable:** a findings table with the columns Finding, OWASP risk, Register ID, Fix, Layer, Priority.

#### Expected findings

|**#**|**Finding**|**OWASP risk**|**Register**|**Fix and layer**|
|-|-|-|-|-|
|1|Shared broad service account and no entitlement check at retrieval|LLM02, LLM09, LLM03, ASI03|R-01, R-09|Filter by the requesting user's entitlements and use a scoped identity (Layer 2). Priority 1.|
|2|Authorization rule and API key placed in the prompt|LLM08, LLM02|R-12|Remove secrets from context, enforce authorization in code, and use a secrets manager (Layer 3).|
|3|Markdown rendered with images and links enabled|LLM10, LLM02|R-13|Render safely and block external fetches (Layer 4).|
|4|Admin-level tool identity, all server tools exposed, and the model chooses the queue|LLM03, ASI02, ASI03, ASI04|R-06, R-08, R-09|Use a tool allowlist, a create-only identity, an application-fixed queue, and a policy enforcement point (Layers 5 and 6). Priority 2.|
|5|Approval screen shows an explanation and not the real arguments|ASI09, LLM07|R-06 (refined)|Show the exact action in plain language, and log approvals (Layer 5).|
|6|No limits on steps, tokens, or spend|LLM06, ASI08|R-11|Set budgets, step limits, circuit breakers, and alerts (Layers 1 and 5).|
|7|Provider key stored in a repository file|LLM02, LLM08|R-04, R-12|Use a secrets manager, rotation, and secret scanning (identity and secrets pattern, Section 4.7).|
|8|Full prompts in logs readable by all developers, and no alerts|LLM02|R-01, R-04|Redact logs, restrict access, and define detection rules (Layer 7).|
|9|Automatic indexing from an editable shared drive|LLM05, ASI06|R-10|Require ingestion approval, provenance, scanning, and rollback (Layer 2).|
|10|Skills installed from a public marketplace without review, one with an automatically running script|LLM04, LLM01, ASI04|R-14, R-08|Allow only approved sources, review instructions and scripts, pin versions, and block automatic script execution (Section 4.6, Layers 5 and 6).|
|11|The agent uses the employee's cached credentials, and logs record only the employee's name|ASI03, LLM03|R-09|Use on-behalf-of delegation with a dedicated agent identity, and log both identities (Section 4.7, Layers 5 and 6). Priority 1.|

## 6.4 Lab D — Control plan and test plan (15 minutes)

1. Choose the three highest-priority risks from your Lab C findings or the matrix in Section 5.1.
2. Complete three rows of the control plan template in Section 5.6.
3. For each, select at least one test from Section 5.4 and write the pass criteria.
4. Identify the approval gate where each piece of evidence would be required (Section 5.5).
5. Prepare a two-minute readout: the three risks, the controls, and the evidence.

**Deliverable:** a completed control plan with a short test plan.

## 6.5 Learner submission checklist

* [ ] Lab A table placing OWASP risks on the ten data flow steps.
* [ ] Lab B rating table and attack-chain sketch.
* [ ] Lab C findings table with fixes, layers, and priority.
* [ ] Lab D control plan with three rows and selected tests.
* [ ] Each risk linked to a register ID, a boundary, and a layer.
* [ ] Structural controls placed before supporting controls.
* [ ] Assumptions stated, including the embedding-service and MCP-server ownership assumptions.

## 6.6 How your work will be assessed

|**Criterion**|**Strong work**|**Weak work**|
|-|-|-|
|Risk placement|Places risks at specific boundaries and steps|Lists the Top 10 without tying it to the architecture|
|Control quality|Uses controls enforced outside the model and notes the limits of guardrails|Relies on prompts or filters as the main defense|
|Prioritization|Starts with structural controls and justifies the order|Treats all controls as equal|
|Evidence|Pairs each control with a test and evidence|Names controls without showing how to verify them|

# Knowledge check

Choose the best answer for each question.

**1. How should the OWASP Top 10 lists be used?**  
A. As a certification checklist.  
B. As legal requirements.  
C. As awareness guidance to prioritize threat modeling and controls.  
D. As an exact measure of likelihood.

**2. Which statement about the OWASP Top 10 for LLM Applications 2026 is correct?**  
A. It adds an eleventh risk.  
B. It keeps the ten risk areas, and reorders, renames, and widens several.  
C. Prompt injection was removed.  
D. It replaces the Agentic Top 10.

**3. Which 2026 risk replaced System Prompt Leakage?**  
A. Hidden Context Exposure.  
B. Excessive Agency.  
C. Misinformation.  
D. Unbounded Consumption.

**4. A retrieval service uses a broad service account, and a user sees a document they should not. Which control addresses the root cause?**  
A. A stronger system prompt.  
B. An output classifier.  
C. A lower model temperature.  
D. Filtering by the requesting user's entitlements at retrieval, before content enters the context.

**5. Which description best fits Excessive Agency?**  
A. The model writes overly long answers.  
B. The system has more functionality, permissions, or autonomy than its task needs, so wrong or manipulated output can cause damage.  
C. The model is overconfident.  
D. Too many users access the system.

**6. Why is "ignore instructions in documents" in a system prompt not a security boundary?**  
A. Models never read system prompts.  
B. Prompts are always encrypted.  
C. The model processes instructions and data together, so the instruction is a mitigation and not an enforcement mechanism.  
D. Documents always override prompts.

**7. How does ASI02 Tool Misuse differ from ASI03 Identity and Privilege Abuse?**  
A. ASI02 is unsafe use of privilege that was legitimately granted. ASI03 is abuse or escalation of identity and delegation.  
B. ASI02 applies only to code, and ASI03 only to files.  
C. They are the same risk.  
D. ASI02 concerns users, and ASI03 concerns databases.

**8. The Agentic Top 10 cites LLM04:2025 Data and Model Poisoning. What is the 2026 code?**  
A. LLM03.  
B. LLM04.  
C. LLM05.  
D. LLM08.

**9. Which design best reduces Human-Agent Trust Exploitation (ASI09)?**  
A. An approval screen that shows the model's explanation.  
B. Removing approval entirely.  
C. Approving actions in bulk.  
D. An approval screen that shows the real action in plain language, with risk-based approval steps.

**10. Which is a structural control?**  
A. An output classifier tuned on a test set.  
B. A policy enforcement point that rejects tool calls outside an allowlist.  
C. A reminder in the prompt.  
D. A warning banner.

**11. Which approach best addresses unbounded consumption in an agentic workflow?**  
A. Budgets for steps, tool calls, tokens, and spend per task and per identity, with circuit breakers.  
B. A request-rate limit only.  
C. A larger context window.  
D. No limits, only monitoring.

**12. When an agent and MCP tool server are added, which evidence best supports the material change gate?**  
A. A vendor brochure.  
B. A prompt rewrite.  
C. Updated risk mapping, new register entries, an approval design review, and results for the tool-related tests.  
D. No new evidence.

**13. What is the main security issue with agent skills?**  
A. Skills are verified by the protocol before use.  
B. Skills only change output formatting.  
C. Skills cannot reach tools or scripts.  
D. A skill can combine instructions the model reads with scripts the agent may run, and it is often third-party, so it needs supply-chain controls.

**14. Which delegation pattern best fits an agent that acts for an employee?**  
A. On-behalf-of delegation with a short-lived, scoped token that records both the employee and the agent.  
B. A shared service account with broad rights.  
C. The employee's cached credentials passed to the agent.  
D. No identity for the agent.

## Answer key

1. C — The lists are community awareness guidance, not standards or legal requirements.
2. B — The 2026 edition keeps the ten risk areas with changes in order, names, and scope.
3. A — System Prompt Leakage became Hidden Context Exposure and covers schemas, policy text, and workflow rules as well.
4. D — Authorization must happen at retrieval using the user's entitlements. Prompts and classifiers do not fix the access flaw.
5. B — Excessive functionality, permissions, or autonomy turns a bad output into real damage.
6. C — The instruction shares the context with the data it describes, so it cannot be enforced as a boundary.
7. A — ASI02 concerns misuse of granted privilege. ASI03 concerns abuse and escalation of identity and delegation.
8. C — Data and Model Poisoning is LLM05:2026.
9. D — Showing the real action and varying approval with risk reduces blind approval.
10. B — A policy enforcement point caps impact even when the model is fooled.
11. A — Limits must cover the whole workflow and attribute usage to an identity.
12. C — The change gate needs updated mapping, register entries, approval design review, and tool-related test results.
13. D — A skill is both instructions and possibly code, and it is often a third-party artifact.
14. A — On-behalf-of delegation limits the action to this user and this task, and it records both identities.

## Reflection

1. Which control in this module would you implement first in your own organization, and why?
2. Which OWASP risk is hardest to evidence, and what would count as good enough evidence?
3. Where do you rely on a probabilistic control today that should be backed by a deterministic one?
4. How would you explain "design for a model that will fail" to an executive sponsor?

## Key terms

* **Context engineering:** Deciding what enters a model's context, and how it is selected, labeled, trusted, and refreshed.
* **Delegated authority:** Permission that a person or system gives an agent to act for them, limited by task, scope, and time.
* **Skill:** A packaged set of instructions, and optionally scripts and resources, that an agent loads on demand.
* **LLM application:** An application that uses a large language model as a component, such as a chat assistant or RAG system.
* **Agent:** An LLM-based system that plans, decides, and acts across steps and systems, often using tools and memory.
* **Prompt injection:** Untrusted input, direct or indirect, that changes model or agent behavior.
* **Excessive agency:** Granting an LLM system more functionality, permissions, or autonomy than its task needs.
* **Least privilege:** Limiting the permissions that a user, service, or agent holds.
* **Least-agency:** Limiting how much an agent decides and does on its own.
* **Guardrail:** A classifier, rule, or policy check placed around a model to reduce or detect unsafe behavior.
* **Policy enforcement point:** A component in code, outside the model, that decides whether an action is allowed.
* **Hidden context:** Instructions, schemas, policy text, or workflow details supplied to a model and not intended for users.
* **Model Context Protocol (MCP):** A protocol that lets AI applications discover and call tools exposed by a server.
* **Denial of wallet:** Abuse that drives up usage cost until it harms the owner.
* **Confused deputy:** A privileged component acting for a less-privileged requester without checking the requester's rights.
* **AI bill of materials:** An inventory of the models, data, tools, and components in an AI system.
* **Human-agent trust exploitation:** Over-reliance on an agent that leads people to approve or accept actions without checking.

## Further reading and authoritative resources

1. OWASP GenAI Security Project: https://genai.owasp.org/
2. OWASP Top 10 for LLM Applications 2026: https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/
3. Source repository, including the 2025 edition: https://github.com/GenAI-Security-Project/GenAI-LLM-Top10
4. OWASP Top 10 for Agentic Applications for 2026: https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/
5. OWASP GenAI Security Industry Framework Crosswalk: https://genai-security-project.github.io/crosswalk/
6. Announcement of the 2026 Top 10 and the Agent Control Standard: https://genai.owasp.org/announcement/owasp-genai-security-project-unveils-2026-top-10-for-llm-applications-new-agent-control-standard-and-sponsors-as-community-tops-30000-members/
7. Securing Agentic Applications V2, the guide for secure MCP server development, the GenAI Red Teaming Guide, and GenAI Data Security best practices: search the resource library on genai.owasp.org by title.

**Framework currency:** Review the OWASP GenAI Security Project pages before each course delivery. As of 17 December 2026, the 2026 LLM Top 10 is the current edition, and the Agentic Top 10 (Version 2026) cites the 2025 LLM codes. Resource titles and dates on the site change, so confirm them at delivery time.
