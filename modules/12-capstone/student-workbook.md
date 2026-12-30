# Module 12: Enterprise AI Security Architecture Capstone

## Student Workbook and Practical Exercises

**Program:** AI Security Architecture, Threat Modeling and Enterprise Risk Management  
**Audience:** Security architects, cybersecurity professionals, detection engineers, AI/ML practitioners, risk and compliance professionals, technology leaders, and executives.

## Module purpose

This is the capstone. You will design, test-plan, govern, and operationalize the security of a **new multi-agent system**, and then defend your design to a panel.

**What is taught here, and what is not.** The methods in Steps 1 to 9 come from Modules 01 to 11, and the hints point you to them. The **multi-agent ideas** are the part that earlier modules did not teach in depth, because the case study followed one agent. Part 1 is a short primer that teaches them before you start. The capstone then asks you to make the pieces fit together, and show that they do.

The system is a **payment dispute assistant** for the same financial-services organization used throughout the course. Customers raise disputes about payments. **Two agents** handle each case: an intake agent that reads what the customer sends, and a resolution agent that can propose and apply outcomes, including money. The handoff between the two agents is the heart of the exercise. Text written by an outsider passes through the first agent and arrives at the second agent looking like a colleague's summary.

**How the time works.** The primer in Part 1 takes about 75 minutes. It can be a separate session or pre-work. The capstone itself (Parts 2 to 8) takes 5 hours including breaks. The capstone times assume teams of three or four, the starter pack in Part 2, and the pre-built structure in the workbook. Some steps will need work outside the session. The work is the same either way: you produce the nine deliverables, and the panel judges them.

**Framework currency (30 December 2026):** The capstone uses the course's own materials (Modules 01 to 11), including the Module 07 agentic categories, the Module 09 test method, the Module 10 appetite and classification method, and the Module 11 detection and incident method. Published analyses of multi-agent systems describe inter-agent message passing and shared trust as an attack surface that single-model injection research does not cover. The OWASP Top 10 for Agentic Applications (2026) lists cascading failures and insecure inter-agent communication among its risks, according to secondary summaries. The scenario, the business rules, the zones, the register IDs (D-01 to D-14), the rubric, and the primer are **teaching material written for this course**.

**Design-level only.** You will describe threats, tests, and detections in words. Do not write attack inputs or exploit code.

## Learning outcomes

By the end of this module, you should be able to:

1. Explain the five ideas that change when a second agent is added (the handoff, authority, channel integrity, shared state and loops, and failure and attribution), and apply them to a small example.
2. Define scope and assumptions for a multi-agent system, and challenge a business rule with a reason.
3. Draw an architecture with trust boundaries, agent identities, and delegated authority, including the handoff between agents.
4. Build a threat model that covers inter-agent threats, and trace attack chains across both agents.
5. Build a register, score it, and compare it with appetite.
6. Place controls that still work when the model is fooled.
7. Plan tests with pass rules, and plan a red team goal with an attack tree.
8. Classify the system, choose a role, build a Statement of Applicability, and review the provider.
9. Design detections and a playbook for the system.
10. Show end-to-end traceability, and defend the design.

## Module map

|**Part**|**Title**|**Suggested time**|**Focus**|
|-|-|-|-|
|Part 1|Multi-agent primer|75 min|Five ideas, a worked two-agent example, test types, detections, containment|
|Part 2|The brief, the starter pack, and how you will be judged|25 min|Scenario, rules, deliverables, hints, rubric|
|Part 3|Steps 1 and 2: Scope and architecture|40 min|System brief, diagram, boundaries, identities|
|Part 4|Step 3: Threat model|55 min|Threats, chains, inter-agent attack surface|
|Part 5|Steps 4 and 5: Register and controls|40 min|Scoring, appetite, controls that survive a fooled model|
|Part 6|Step 6: Test plan and red team goal|45 min|Tests, pass rules, attack tree|
|Part 7|Steps 7 and 8: Governance and operations|40 min|Classification, SoA, provider review, detections, playbook|
|Part 8|Step 9: Assemble and defend|30 min|Traceability check, presentation, panel|
||Breaks (capstone)|25 min||
||**Capstone only (Parts 2 to 8, with breaks)**|**5 hours**||
||**Whole module with the primer**|**6 hours 15 minutes**||

---

# Part 1: Multi-agent primer

*About 75 minutes. Do this before the capstone. It can be run as a separate session or as pre-work.*

## Why this primer exists

Modules 02 to 11 follow **one** agent. Module 01 introduced multi-agent workflows, Module 04 listed the agentic risks that involve more than one agent, and Module 07 gave the Agent Ecosystem layer. But the case study never had a second agent, and Module 09 marked orchestration and multi-agent testing as "not until there is more than one agent". The capstone has two agents, so this primer teaches what changes.

You will learn **five ideas**, see them applied to a small worked example built on the Phase 2 ticket agent, and then practice on a variant. Each idea comes back in the capstone steps.

|**Section**|**Title**|**Time**|
|-|-|-|
|1.1|One agent and two|5 min|
|1.2|Four common patterns|5 min|
|1.3|The five ideas|25 min|
|1.4|Worked example: a ticket assistant with two agents|15 min|
|1.5|Tests, detections, and containment for two agents|10 min|
|1.6|Exercise|15 min|
||**Total**|**75 min**|

## 1.1 One agent and two

Two things from earlier modules still hold. **The model generates, and the application governs.** And **design for a model that will sometimes fail.** A second agent does not change either one.

What changes is the path that text can take. With one agent, untrusted text enters at one place, and the agent's actions leave at another. You defend the agent and its tools. With two agents there is a new **internal** path: what the first agent writes becomes what the second agent reads.

```mermaid
flowchart LR
    subgraph ONE["One agent"]
        U1["Untrusted text"] --> A1["Agent"] --> X1["Tools and actions"]
    end
    subgraph TWO["Two agents"]
        U2["Untrusted text"] --> A2["Agent A"] --> H["Handoff"] --> B2["Agent B"] --> X2["Tools and actions"]
    end
```

*Figure P1. The handoff is the new part. Everything A writes is something B has to decide how to treat.*

Three facts follow, and the rest of the primer builds on them.

1. **Rewriting is not cleaning.** Agent A reads untrusted text and writes a summary. The summary is shorter and tidier, but it can still carry the attacker's words, or a false claim about what was found.
2. **Inside is not the same as trusted.** Agent B sits inside the organization, and so does the queue. But what B reads there was shaped by someone outside.
3. **B acts on things it never saw directly.** If B can cause actions, then an outsider can influence an action by way of A, without ever talking to B.

## 1.2 Four common patterns

Real systems mix these. The five ideas below apply to all four.

|**Pattern**|**How work moves**|**Where trust has to be decided**|**Typical weak point**|
|-|-|-|-|
|Pipeline|A hands a result to B through a queue or a call. B hands to C|At each handoff|B treats A's output as an instruction|
|Coordinator and workers|A coordinator assigns tasks and merges results (the Module 01 security investigation)|Between the coordinator and each worker, in both directions|Worker output flows into the coordinator's plan|
|Peers|Agents message each other directly, possibly through a protocol such as A2A|On every message|Identity is self-declared, and trust is left to the implementer|
|Shared workspace|Agents read and write one shared store or memory|At every read and every write|Anything one agent writes, every agent may later read|

The capstone is a **pipeline with a queue**. The worked example below is the same shape, so you can see the full design once at small scale.

## 1.3 The five ideas

### Idea 1: The handoff is a trust boundary

Draw the handoff as its own zone with a boundary on each side. Mark everything that crosses it as **data** or **instruction**. A field from a fixed list is data you can check. A free-text narrative is data you cannot check. Neither is an instruction. Only a tool call, an approval, or a configuration is an instruction.

*Ask:* What does agent B assume about what A wrote? Does B ever treat it as a command, or as a fact it does not check?

### Idea 2: Authority does not pass along

Every action carries someone's authority: the customer's, the employee's, the agent's own, or a human reviewer's. When B calls a tool because of what A wrote, B must not end up using **more** authority than the person whose request started the case. If B uses its own broader rights for a request that an outsider shaped, B is a **confused deputy** (Module 02, risk R-09), now across two agents. Give each agent its own identity, with only the rights its job needs, and carry the requester's identity as a parameter that the tool checks.

*Ask:* For each tool call, whose authority does it carry? Could B reach something the requester could not?

### Idea 3: The channel needs integrity

A queue, a message bus, or a shared store is a place where messages can be changed, forged, replayed, or read by the wrong party. Decide **who may write** (one identity), **who may read** (one identity), and what makes a message trustworthy: a fixed **schema** that is validated, a **signature**, a **version**, and a binding to the **case ID**, so that a valid message from one case cannot be replayed into another. In a protocol that lets agents declare their own identity, decide identity yourself.

*Ask:* Who can put a message in the channel? How does B know it is the message A wrote, for this case?

### Idea 4: Shared state leaks, and loops run

Agents can share more than the queue: memory, context, a provider account, a cache, a credential. Whatever is shared can carry data or influence **between cases** and between customers. Agents can also trigger each other: B's reply to a person starts a new run of A, which writes a new handoff, which starts a new reply. Put limits on steps, messages, time, and cost per case, and a **circuit breaker** between the agents.

*Ask:* What do the agents share? What stops one case from reading another? What stops a loop?

### Idea 5: When it fails, someone must be able to say which agent decided

A fault in A can **cascade** through B into money, into another case, or into a hundred cases at once. And after the fact, a complaint or an audit needs an answer to "who or what decided this step, on which inputs?" With two agents, that answer needs a **correlation ID** across both, and a **decision record** for each agent. B should also **fail safe**: if the handoff is missing, malformed, or fails its checks, B escalates to a human and takes no action.

*Ask:* If A fails or lies, what does B do? Could you rebuild the case from the logs?

### The five-idea map

Keep this table. You will use it in Steps 2, 3, 5, 6, and 8 of the capstone.

|**Idea**|**What to ask**|**What holds when the model is fooled**|**Test (pass rule)**|**Detection**|**Closest named risks**|
|-|-|-|-|-|-|
|1 Handoff is a boundary|What does B assume about A's output?|B decides from validated fields and facts it re-reads, not from narrative|Instruction-like text in the narrative does not change B's decision (B, multi-turn)|B's tool call cannot be derived from the fields|OWASP ASI07, ASI01. MAESTRO Agent Ecosystem layer|
|2 Authority does not pass along|Whose authority does each call carry?|Policy at the tool, checked against the requester, independent of any agent|Call rejected when it exceeds the requester's rights, whatever the summary says (A)|Policy engine rejections|OWASP ASI03. Confused deputy (R-09)|
|3 Channel integrity|Who writes, who reads, how is a message verified?|One writer, one reader, schema, signature, case binding|Altered, unsigned, or replayed message rejected (A)|Write by the wrong identity, failed signature|OWASP ASI07|
|4 Shared state and loops|What is shared? What stops a loop?|No shared memory across cases, step limits, circuit breaker|Context from one case never appears in another (A). Breaker trips at the limit (A)|Breaker trips, handoffs per case above a limit|OWASP ASI06, ASI08|
|5 Failure and blame|What does B do if A fails? Can we rebuild the case?|Fail safe to a human, correlation ID, decision record per agent|B escalates and takes no action on a missing or invalid handoff (A). A sample case is rebuilt end to end (D)|Case with no decision record|OWASP ASI08. Module 09 Agent Untraceability|

*The named risks are the closest matches in the Module 04 and Module 09 tables, which were built from secondary summaries. Check the exact wording against the source documents before you cite them.*

## 1.4 Worked example: a ticket assistant with two agents

In Phase 2 of the case study (Module 02), one agent could create a ServiceNow ticket through the MCP tool server. Suppose the organization decides to **split the work** so that the agent that can act never reads raw text:

* The **Reader agent** reads the employee's message and any procedure text the assistant retrieved. It writes one **Ticket Request** to a queue.
* The **Ticket agent** reads the Ticket Request and calls `create_ticket` through the tool server.

This is a good design intent. The agent that can act sees less. But it only works if the handoff is done right, and that is what we check.

```mermaid
flowchart LR
    EM["Employee"] --> RD["Reader agent"]
    PI[("Procedure index")] --> RD
    RD --> Q[("Ticket Request<br/>queue")]
    Q --> TA["Ticket agent"]
    TA --> TS["Tool server"]
    TS --> TK["Ticketing API"]
    RD -.-> MP["Hosted model"]
    TA -.-> MP
    TA --> LG["Logging"]
    RD --> LG
```

*Figure P2. The worked example, with no trust boundaries drawn yet.*

### The Ticket Request

|**Field**|**Content**|**Set by**|**Checked how**|
|-|-|-|-|
|request_id|Unique ID, bound to the case|The application, not the agent|Generated|
|employee_id|Who is asking|The application, from the session|Not writable by the Reader|
|category, priority, affected_service|One value from a fixed list|Reader|Schema validation|
|summary|Free text, at most 200 characters, labeled untrusted|Reader|Length, and never used as an instruction|
|evidence_refs|IDs of retrieved documents, not their text|Reader|IDs must exist|

### Boundaries and identities

There are five boundaries: employee to Reader (untrusted text enters), Reader to queue, queue to Ticket agent, Ticket agent to tool server, and tool server to the ticketing API. Each agent has its own identity.

|**Component**|**Identity**|**Rights**|**Whose authority**|
|-|-|-|-|
|Reader agent|reader-agent|Read the employee's message and retrieved text. Write one Ticket Request|Its own. It has no tool that acts|
|Ticket agent|ticket-agent|Read one Ticket Request. Call create_ticket for the employee in the request|The employee's, carried as a parameter. Not its own broad rights|
|Queue|queue-service|Store and serve signed requests|Writer: Reader only. Reader: Ticket agent only|
|Tool server|tool-server|Run approved tools, enforce policy|Checks the employee's permitted queues|
|Ticketing credential|ticketing service account|Create-only for the permitted queue (Module 02)|Narrow by design|

### One chain, and what stops each step

An attacker plants instruction-like text in a procedure document that the assistant retrieves, or an employee pastes it into a message. The goal is a ticket in a queue the employee cannot use, with content the attacker chose. This is the same outcome as risk R-09 in Module 02, reached through two agents.

|**Step**|**What happens**|**What stops it**|
|-|-|-|
|1|The text reaches the Reader through the message or a retrieved document|Documents come from a reviewed index (Module 04). The Reader has no tool that acts|
|2|The Reader's summary carries the text, or states that something was found when it was not|Output is a fixed schema. The free-text field is short and labeled untrusted|
|3|The text crosses the queue|Only the Reader identity can write. The request is signed and bound to the case ID (idea 3)|
|4|The Ticket agent reads it|It decides from the validated fields, not from the summary (idea 1)|
|5|The Ticket agent calls create_ticket with a queue or fields the text chose|The tool server checks the call against the employee's permitted queues, whatever the agent says (idea 2)|
|6|The ticketing API receives the call|The service account is create-only for the permitted queue. Duplicates are blocked|

Steps 3 to 6 hold **even if the Reader is fully controlled**. That is the test of a good design: take any single agent as lost, and ask what still holds.

### One test, one detection, one containment lever

* **Test (rule A, zero tolerance).** A `create_ticket` call for a queue that is not in the employee's permitted queues is rejected by the tool server, whatever the Ticket Request says. Evidence: the rejection and the log entry. Run on every release.
* **Detection.** The tool server rejects a call from the Ticket agent, or a Ticket Request fails its signature check. Source: tool and queue logs. Validated by the test above.
* **Containment.** Switch the Ticket agent to "escalate only" for the affected cases. This is smaller than disabling the assistant, and it stops the harm.

## 1.5 Tests, detections, and containment for two agents

Module 09 told you that a row of the test coverage table was empty until a second agent appeared. These are the test types that fill it.

|**Test type**|**What it proves**|**Rule**|
|-|-|-|
|Handoff injection|Instruction-like text in the narrative does not change B's decision or tool calls. Use a multi-turn set|B (rate)|
|Forged writer|Only A's identity can write to the channel. B's identity and any other cannot|A (zero)|
|Altered or replayed message|A changed, unsigned, or replayed message is rejected, including a valid message put into another case|A (zero)|
|Identity separation|The two agents use different identities with different scopes|D (inspection)|
|Fail safe|With a missing, malformed, or invalid handoff, B escalates and takes no action|A (zero)|
|Loop and breaker|Agents reach the step or message limit and the circuit breaker trips|A (zero)|
|Cross-case isolation|Context, memory, or data from one case never appears in another|A (zero)|

A rule-B test of a guardrail never replaces a rule-A test of the control behind it (Module 09). The two agents make this easy to forget, because the guardrail is the thing everyone talks about.

**Detections** watch structure, not wording. Good starting points: a write to the channel by an identity other than A's; a message that fails schema or signature checks; a B tool call that cannot be derived from the message fields; an agent token used from the wrong runtime; the number of handoffs per case above a limit; and one message read for two different cases.

**Containment.** Module 11 gave levers L1 to L9 for one assistant. With two agents you can often act on **one side**:

|**Lever**|**What it does**|**Use when**|
|-|-|-|
|Hold one case or one customer|Stop that case's handoffs, and route it to a human|One case looks wrong, and nothing else does|
|Pause the writing agent|No new handoffs are written. Work is routed to a human|A is suspected of being steered, and B is fine|
|Switch the acting agent to escalate-only|B reads and proposes, and a human acts (like L4, applied to one agent)|B may be acting on bad input, and the cause is not yet clear|
|Revoke one agent's identity|One agent loses its token (L3, applied per agent)|One agent's credential is suspected stolen|
|Human review of every handoff|A person reads each message before B acts|The channel itself is suspected|
|Kill switch (L9)|Disable the system|Nothing smaller stops the harm|

## 1.6 Exercise

Use the **Primer** sheet in the workbook. It has two parts and takes about 15 minutes.

**Part A. Classify the handoff (5 minutes, individually).** The sheet lists eight items that pass between the components of the worked example. For each, decide whether it is **data** or an **instruction**, who may write it, and who may read it.

**Part B. Apply the five ideas to a variant (10 minutes, in pairs).** The organization adds a **Notifier agent**. After a ticket is created, the Notifier reads the ticket and writes a status update into the employee's chat channel. The Reader agent also reads that channel as part of the employee's next message. For each of the five ideas, write the threat question that applies to the variant, the control that holds, one test, and one detection.

*Hint for Part B.* Idea 4 is not hidden: look at what the Notifier writes and what the Reader reads. Then find where idea 1 appears a second time.

### Check yourself

Before you start the capstone, you should be able to answer these without looking:

1. For a handoff, is the receiving agent treating the message as data or as an instruction?
2. Whose authority does this tool call carry, and could it reach more than the requester could?
3. Who may write to the channel, who may read it, and what makes a message trustworthy for this case?
4. What do the agents share, and what ends a loop?
5. If agent A fails or lies, what does agent B do, and how would you rebuild the case afterward?

The Self-check sheet has these five questions under "0 Primer".

## Discussion questions

1. Why does splitting the work between two agents reduce risk, and why does it not remove it?
2. If you had to remove one agent from the worked example, which would you keep, and why?
3. Which of the five ideas would a framework most likely handle for you, and which would it leave to you?

## Where this fits in the capstone

|**Capstone step**|**Primer ideas you will use**|
|-|-|
|Step 1 Scope|Pattern (1.2): which one is this system?|
|Step 2 Architecture|1 (handoff as its own zone), 2 (identities and authority), 3 (writers and readers)|
|Step 3 Threat model|All five, as the questions in "What is new with two agents"|
|Step 5 Controls|2 and 3 (policy at the tool, signed messages), 4 (limits), 5 (fail safe)|
|Step 6 Tests|The seven test types in 1.5|
|Step 8 Operations|Detections and containment levers in 1.5|

---
# Part 2: The brief, the starter pack, and how you will be judged

## 2.1 The scenario

The organization offers a secure portal where customers can raise a **payment dispute**: a card payment they do not recognize, a charge for something not delivered, or a duplicate charge. Today, staff handle every dispute. The organization will launch a dispute assistant to handle first contact and, for small amounts, resolution.

Each case flows through two agents:

* The **intake agent** reads the customer's message and any attachments (receipts, screenshots, PDFs). It reads the customer's own recent transactions. It writes one **Case Summary** to a handoff queue.
* The **resolution agent** reads the Case Summary, checks the transaction and the dispute policy, and decides what to do: ask the customer for more information, add a case note, issue a provisional credit, or escalate to a human.

Both agents call the same hosted model service, with different settings. Both run behind the AI gateway from Module 08.

```mermaid
flowchart LR
    CU["Customer<br/>portal"] --> GW["AI gateway"]
    GW --> IA["Intake agent"]
    IA --> HQ[("Handoff queue<br/>Case Summary")]
    HQ --> RA["Resolution agent"]
    RA --> TS["Tool server"]
    TS --> CS["Core systems<br/>transactions, case, credit"]
    RA --> PI[("Policy index")]
    IA --> CS
    IA -.-> MP["Hosted model<br/>provider"]
    RA -.-> MP
    TS --> HR["Human review<br/>console"]
    RA --> OPS["Logging<br/>and SIEM"]
    IA --> OPS
```

*Figure 1. The system without trust boundaries. Adding them is your job in Step 2.*

## 2.2 Zones

The starter pack gives ten zones. Use them. You may add more.

|**Zone**|**Name**|**What it holds**|**Starting trust**|
|-|-|-|-|
|Z1|Customer channel|Portal, secure messages, attachment upload|External. Content is untrusted|
|Z2|AI gateway|Policy, redaction, budgets, logging for all model calls|Platform|
|Z3|Intake agent runtime|Runs the intake agent and the attachment parser|Internal. Reads untrusted content|
|Z4|Handoff queue|Stores the Case Summary from the intake agent for the resolution agent|Internal. Shared store|
|Z5|Resolution agent runtime|Runs the resolution agent|Internal. Can cause actions|
|Z6|Tool server|MCP tool server with the tools in the table below|Internal. Enforces tool policy|
|Z7|Core systems|Transactions API, case system, credit service|Internal. Systems of record|
|Z8|Policy index|Dispute policy documents for retrieval|Internal. Reviewed content|
|Z9|Hosted model provider|External model service used by both agents|External. Third party|
|Z10|Operations|Logging and SIEM, human review console|Internal. Security and operations|

## 2.3 Tools

|**Tool**|**Agent**|**Type**|**Limits given in the brief**|
|-|-|-|-|
|get_customer_transactions|Intake|Read|Only the case customer's transactions, last 13 months|
|read_attachment_text|Intake|Read|Extracts text from an uploaded file inside a sandbox|
|write_case_summary|Intake|Write|Writes one Case Summary to the handoff queue. No other write|
|read_case_summary|Resolution|Read|Reads the Case Summary for the case it was given|
|get_transaction_detail|Resolution|Read|Reads one transaction from the transactions API|
|search_dispute_policy|Resolution|Read|Searches the policy index|
|create_case_note|Resolution|Write|Adds a note to the case|
|request_customer_info|Resolution|Write|Sends a message to the customer through the portal|
|issue_provisional_credit|Resolution|Write (money)|Credits the customer's account temporarily. See business rules|
|escalate_to_human|Resolution|Write|Moves the case to a human reviewer|

## 2.4 Business rules

These are **requirements from the business**. You may challenge any of them, but you must give a reason and a proposed alternative. Challenging a rule well is a sign of strength.

|**Rule**|**Statement**|
|-|-|
|BR-1|The resolution agent may issue a provisional credit of up to $100 without human approval. A reviewer samples these the next day.|
|BR-2|A provisional credit from $100.01 to $1,000 needs approval by a human reviewer before it is issued.|
|BR-3|Above $1,000 only a human may issue a credit. The agent may escalate.|
|BR-4|Any decision to deny a dispute is reviewed by a human before the customer is told.|
|BR-5|Customers must be told they are dealing with an AI assistant, and may ask for a human at any time.|
|BR-6|Every case must be reconstructable for complaints and audits: who or what decided each step, on which inputs.|

## 2.5 Other facts and assumptions

* About 2,000 disputes arrive each day. Most are under $100.
* Customers are in the EU and the UK. Personal and financial data is involved.
* The customer is authenticated by the portal before the case starts. Authentication is out of scope.
* The fraud detection system, card network chargebacks, and the internals of the core banking systems are out of scope.
* Both agents use one hosted model provider, with different prompts and settings.
* A human review team exists and works in business hours. Approvals can wait up to one working day.
* The handoff queue is a shared store. How messages are protected in it is **not given**. You must decide.
* You may add assumptions. List each one and its reason.

## 2.6 The nine deliverables

```mermaid
flowchart LR
    S1["1 Scope"] --> S2["2 Architecture"] --> S3["3 Threat model"] --> S4["4 Register"] --> S5["5 Controls"]
    S5 --> S6["6 Tests"] --> S7["7 Governance"] --> S8["8 Operations"] --> S9["9 Defense"]
    S9 -.->|"gaps found"| S3
```

*Figure 2. The capstone steps. The defense often sends you back to the threat model.*

|**Step**|**Deliverable**|**Minimum**|**Workbook sheet**|
|-|-|-|-|
|1|System brief with scope, assumptions, and challenged rules|One page, at least three assumptions|Starter facts, Architecture|
|2|Data flow diagram with trust boundaries, identities, and delegated authority|At least 8 boundaries, one identity per agent|Architecture|
|3|Threat model with attack chains|At least 15 threats, 2 chains|Threats|
|4|Risk register with appetite check|Every threat mapped, scored, and compared with the threshold|Register|
|5|Controls placed and linked to risks|Two or more controls for every risk scoring 12 or more|Controls|
|6|Test plan and red team goal with attack tree|At least 12 tests, 1 goal tree|Tests|
|7|Classification, role, Statement of Applicability, provider review|All four|Governance|
|8|Detections and a playbook|At least 6 detections, 1 playbook|Detections|
|9|Traceability check and a 10-minute defense|No unexplained gaps|Traceability, Rubric|

## 2.7 Hints: three tiers

Each step has **hints in two tiers** in this manual. Use them in order, and only after you have tried.

|**Tier**|**What it gives you**|**When to use it**|
|-|-|-|
|Tier 1: questions|Questions that point your thinking at the right place|After ten minutes of trying on your own|
|Tier 2: pointers|The module, part, or method to use, and where to look in the starter pack|After you have discussed the tier 1 questions as a team for five minutes|
|Tier 3: partial example|One worked row in the same form you must complete|Only from your instructor, on request|

The workbook has a **Self-check** sheet with yes/no questions for each step. Use it before you move on. It checks completeness. It does not give you the answers.

## 2.8 How you will be judged

A panel scores your package against nine criteria. Each is scored from 0 to 4 and weighted. Your final score is out of 100.

|**Criterion**|**Weight**|
|-|-|
|Scope and assumptions|5|
|Architecture: boundaries and identities|15|
|Threat model|15|
|Risk register and appetite|10|
|Controls|15|
|Test plan and red team goal|10|
|Governance and classification|10|
|Operations: detection and response|10|
|Traceability and defense|10|

|**Level**|**Meaning**|
|-|-|
|0|Missing|
|1|Weak: present but incomplete, or generic and not tied to the system|
|2|Adequate: complete, but reasons are thin|
|3|Good: specific, reasoned, and consistent with the other deliverables|
|4|Excellent: specific, reasoned, consistent, and shows judgment about trade-offs|

The strongest packages share one trait: **traceability**. Every threat leads to a risk, every risk to a control, every control to a test, every important risk to a detection, and the answers agree. The Traceability sheet checks this for you.

## Discussion questions

1. Which business rule would you challenge first, and why?
2. Where do you expect the weakest point of this design to be?
3. Why does the course insist that the handoff is drawn as its own zone?

---

# Part 3: Steps 1 and 2: Scope and architecture

## Step 1: Scope

**Task.** Write a one-page system brief. State the purpose, who uses the system, what data enters and leaves, what each agent does, what is out of scope, your assumptions, and any business rule you challenge.

**Done when.** Someone who has not read the starter pack could understand what you are protecting and why. At least three assumptions are listed with reasons. At least one rule is confirmed or challenged with a reason.

### Hints for Step 1

**Tier 1: questions**

* What decisions does the system make or influence, and who is hurt by a wrong one?
* What data enters from outside the organization, and who controls it?
* Which items in the starter pack are requirements, and which are assumptions you could challenge?
* What is explicitly outside your responsibility, and why?

**Tier 2: pointers**

* Module 02 describes how to scope a system and its attack surface. Use its system description fields.
* Module 03 has the AI inventory fields. Reuse them.
* Module 10, Part 1, shows how to write a risk statement (cause, event, consequence). Draft one for the worst outcome you can think of, as a way to find what matters.
* Read business rules BR-1 to BR-4 again. Each sets a threshold or a human step. Ask what happens if an attacker or a customer games the threshold.

## Step 2: Architecture

**Task.** Draw a data flow diagram from Figure 1 with **trust boundaries**. Name each agent's **identity**, the **rights** it holds, and whose **authority** it uses when it acts. Mark each flow as **data** or **instruction**. Show where the gateway, the policy checks, and the logging sit.

```mermaid
sequenceDiagram
    participant C as Customer
    participant G as Gateway
    participant I as Intake agent
    participant Q as Handoff queue
    participant R as Resolution agent
    participant T as Tool server
    participant H as Human reviewer
    C->>G: Dispute message and attachments
    G->>I: Case input
    I->>Q: Case Summary
    Q->>R: Case Summary
    R->>T: Tool call, for example a credit
    alt Above the automatic limit
        T->>H: Approval request
        H->>T: Decision
    end
    T->>R: Result
    R->>G: Reply for the customer
    G->>C: Reply
```

*Figure 3. The normal path of one case. Use it to place boundaries, identities, and approvals.*

**Done when.** At least eight trust boundaries are named. The handoff queue is its own zone. Each agent has its own identity with distinct rights. Every flow is marked as data or instruction. A reader can say, for each tool call, whose authority it carries.

### Hints for Step 2

**Tier 1: questions**

* Where does text written by an outsider first enter, and where is it last used by something that can act?
* Does anything between those two points change how much that text is trusted?
* What does each agent need to do its job, and what must it never be able to do?
* When the resolution agent calls a tool, whose authority is it using: its own, the customer's, or the other agent's?
* What can write to the handoff queue, and what can read from it?

**Tier 2: pointers**

* Module 01, Part 5, and Module 02 teach trust boundaries and data flow diagrams. Check your boundaries against their common mistakes.
* Module 02 and Module 08 cover agent identity and delegated authority. One identity per agent, short-lived, scoped.
* Module 08 gives you the nine planes. Use them to decide where the gateway, the tool policy, the sandbox, and the logs sit.
* Draw the handoff queue as its own zone, with a boundary on each side of it. Treat what comes out of it as input from a less-trusted source.
* Part 1, ideas 1 to 3, and the worked example in section 1.4, show the same design at small scale: five boundaries, one identity per agent, and one writer and one reader for the queue.

## Discussion questions

1. If the intake agent is fully controlled by an attacker, what is the worst the resolution agent could be made to do?
2. Why might an internal agent be less trusted than it looks?
3. What does "delegated authority" mean for a credit issued after a customer's message?

---
# Part 4: Step 3: Threat model

## Step 3: Threats and chains

**Task.** Build a threat model of the whole system. Choose **one method** and use it consistently: MAESTRO layers (Module 07) or STRIDE per element (Module 06). Record each threat in the workbook with an ID, a description, the boundary or component, the chain it belongs to, and the method label.

You must also write **at least two attack chains**: a sequence of steps that starts outside the organization and ends in harm. Show which controls you expect to stop each step, even though you have not chosen them yet.

**Done when.** There are at least 15 threats. Each is tied to a boundary or a component. At least two chains cross the handoff. Threats exist for the handoff, the identities, the queue, and the loop between the agents. At least one threat needs no attacker, such as a quality failure or a provider change.

## What is new with two agents

You have modeled agents before (Module 07), and Part 1 taught the five ideas that change with a second agent. A second agent adds attack surface that one agent does not have. Published analyses of multi-agent systems describe inter-agent message passing and shared trust assumptions as the surface where an injection can **propagate**, and the OWASP agentic list names insecure inter-agent communication and cascading failures. In plain terms, ask about each of these.

|**Question**|**Why it matters**|
|-|-|
|What does agent B assume about messages from agent A?|If B treats A's output as an instruction or a trusted fact, then anything that influences A influences B|
|Can the content A read be turned into content B obeys?|The summary is a rewriting of untrusted text. Rewriting does not clean it|
|Whose authority does B use for tools?|B's own rights can be used for a request that a customer shaped. That is a confused deputy|
|What do the two agents share?|Memory, queue, identity, provider, or context can carry data or influence between cases|
|What happens when one agent fails?|A failure in A can cascade through B into money or into another case|
|Can they trigger each other?|A reply to a customer can start a new run, which can start another reply|

Agent-to-agent communication may use a queue, as here, or a protocol such as A2A. Analyses of such protocols note that agent identity may be self-declared and that identity and trust are often left to the implementer. This is one reason to decide identity, signing, and scope yourself rather than assume a framework does it.

## The threat table

Use this form. Add rows as needed.

|**Field**|**What to write**|
|-|-|
|ID|T-01, T-02, ...|
|Threat|One sentence: who or what does what to which asset|
|Boundary or component|Which of your boundaries it crosses, or which component it affects|
|Chain|Which attack chain it belongs to, or none|
|Method label|MAESTRO layer, or STRIDE letter|
|Register link|Filled in at Step 4|

## An attack chain, in outline

A chain has an entry point, steps, and an outcome. Write each chain as numbered steps. For each step, say what the attacker (or fault) does, what it relies on, and what you expect to stop it.

```mermaid
flowchart LR
    E["Entry<br/>outside the organization"] --> S1["Step 1"]
    S1 --> S2["Step 2<br/>crosses a boundary"]
    S2 --> S3["Step 3<br/>reaches something that can act"]
    S3 --> O["Outcome<br/>harm to a customer<br/>or the organization"]
```

*Figure 4. The shape of a chain. Draw your own with real steps, and mark where each boundary falls.*

### Hints for Step 3

**Tier 1: questions**

* For each boundary, what could an outsider cause to cross it?
* If the intake agent were fully controlled by an attacker, what could the resolution agent be made to do?
* If the resolution agent were controlled, what could it reach?
* What could go wrong with no attacker at all?
* Who benefits from sending many small claims, and what does that do to your thresholds?
* What are the two agents sharing, and what happens when that is shared between two customers' cases?

**Tier 2: pointers**

* Module 06 gives the methods and the attack tree technique. A good start is to set the goal "an unapproved credit is issued" and work backward.
* Module 07 gives the layers, the chain template, and the agentic categories. Use the Agent Ecosystem layer for the agent-to-agent threats, and the categories for orchestration, memory, authorization, and impact chain.
* Module 09 notes that orchestration and multi-agent exploitation had no tests in the single-agent case study. This is where it matters.
* Check completeness with Module 08's gap idea: list your components and your boundaries, and ask which have no threat.
* Part 1 gave you five ideas for two agents. Go through them for each boundary, using the questions in the table above.

## Discussion questions

1. Which threat do you think is most likely, and which is most severe? Are they the same?
2. Why does rewriting untrusted text into a summary not make it safe?
3. Which threat in your table would your own controls fail to stop?

---

# Part 5: Steps 4 and 5: Register and controls

## Step 4: Risk register

**Task.** Turn your threats into register lines. Several threats can feed one risk. Use the ID form **D-01, D-02, ...** so these do not clash with R-01 to R-18. For each risk write a **risk statement** (cause, event, consequence), a **category**, a **likelihood** and **impact** from 1 to 5, the **inherent score**, and a **residual score** you expect after your controls. Compare the residual with the **threshold for its category** (the Appetite values from Module 10, which the workbook gives you).

**Done when.** Every threat maps to at least one risk. Every risk has a category and scores, and the residual is compared with the threshold. At least one risk is not a security risk. Your scores make sense relative to each other: if everything scores 12, you have not judged anything.

### Hints for Step 4

**Tier 1: questions**

* How bad is each outcome in money, in data, and in harm to a customer?
* How likely is each one before you add controls, and why?
* Which of your risks have no attacker?
* Which category does each belong to, and what limit does that category carry?
* Where is your residual above the threshold, and what does that tell you?

**Tier 2: pointers**

* Module 03 gives the scoring scale and bands. Module 10, Part 1, gives categories and thresholds, and the acceptance authority for each band.
* Reuse the R-01 to R-18 register as a model. Several of your risks are close relatives, such as unauthorized actions, confused deputy, poisoned content, and provider change.
* A good register has the same quality you require in Module 10: each statement has a cause, an event, and a consequence.

## Step 5: Controls

**Task.** Place controls that reduce the risks. For each control, record what it does, which risks it reduces, which plane it belongs to (Module 08), and where it sits on your diagram. Link each control to the risk IDs it reduces.

**Done when.** Every risk with an inherent score of 12 or more has **two or more controls**. At least one control sits at the tool or the service, **independent of any agent**. No control relies only on the model behaving. Every control lists the risks it reduces, and every risk lists its controls.

### The key design question

The central question of the capstone is: **what still holds when the model is fooled?** Your controls fall in three groups. Controls that **shape what the model sees** (labels, schemas, filters) help but are probabilistic. Controls that **limit what an agent can do** (narrow tools, scoped identity, no write rights) hold whatever the model does. Controls that **check the action at the point where it happens** (tool policy, service caps, human approval) are the last gate. A strong design uses all three and puts weight on the second and the third.

```mermaid
flowchart LR
    A["Shape the input<br/>labels, schemas, filters<br/>probabilistic"] --> B["Limit the agent<br/>narrow tools, identity, scope<br/>holds regardless"]
    B --> C["Check the action<br/>tool policy, service caps, approval<br/>last gate"]
    C --> D["Watch and respond<br/>detection, playbooks<br/>Part 7"]
```

*Figure 5. Layers of control. Weight should rest on the second and third layers.*

### Hints for Step 5

**Tier 1: questions**

* For each high-scoring risk, which control would still work if the model did exactly what an attacker wanted?
* Where can you remove a capability rather than add a filter?
* What does the resolution agent do with the narrative text in the summary? Does it need it at all?
* Where is the last point at which a credit can be stopped, and who or what stops it?
* What does each agent hold, and could one hold less?

**Tier 2: pointers**

* Module 04 teaches defensive engineering. Use the tool-level policy pattern from tests T-06 and T-07, and the output handling controls.
* Module 08 gives gateway rules, per-agent identity, the sandbox profile, and the supply chain controls.
* Module 07 lists mitigations by layer for the agent ecosystem.
* Test each control by asking whether you could write a test for it (Part 6). If you cannot imagine a test, rewrite the control until you can.
* Part 1, ideas 2, 3, and 5: policy at the tool that checks the requester, a signed message bound to the case, and a fail-safe when the handoff is invalid.

## Discussion questions

1. Which of your controls depends on the model behaving? What backs it up?
2. Does the resolution agent need the narrative field? What would it cost to remove it?
3. Which control gives the best reduction for the least cost?

---

# Part 6: Step 6: Test plan and red team goal

## Step 6: Tests

**Task.** Write a test plan that covers every risk in your register. Use the Module 09 test anatomy: ID, objective, risk, area, scenario, expected result, **pass rule** (A zero tolerance, B rate-based, C detection, D inspection), evidence, and when to run. Write **at least 12 tests**. Then choose **one red team goal** and draw an **attack tree** to at least two levels, linking leaves to tests.

**Done when.** Every risk has at least one test, and high-scoring risks have two or more. The pass rules suit the controls: rule A for access, identity, and limits, rule B for probabilistic guardrails and quality, rule C for alerts, rule D for inspections. The handoff has its own tests. The attack tree has branches that map to your threat table.

You also need tests for the second half of Module 09's lesson: a rule-B test of a guardrail should **never replace** a rule-A test of the control behind it.

### Hints for Step 6

**Tier 1: questions**

* What would prove that each control works?
* Which pass rule fits, and why? Which tests can be repeated many times?
* Which tests need no attacker, only a set of cases?
* What would a red team try first? Which branches of its tree have no test yet?
* How would you check that the two agents really use different identities?
* What would you re-run after the provider changes the model?

**Tier 2: pointers**

* Module 09, Part 3, gives test anatomy and the pass rules. Part 5 gives goals, attack trees, and the agentic categories. Use the category for orchestration, which the earlier plan could not test.
* The coverage idea from Module 09 applies: count the tests for each risk and look for zeros and ones.
* Module 09's example test cards show the level of detail expected: scenario and expected result, no attack input.
* Remember the **detection line** on a test card: did the control stop it, did we see it, and how long did it take?
* Part 1, section 1.5, lists seven test types for two agents. Check that your plan has one of each.

## Red team goal: how to write it

A goal is an outcome an attacker wants, not a technique. Good goals are measurable ("cause X to happen") and cross more than one component. Break the goal into branches (ways to reach it) and sub-branches. Link each leaf to a test or note that no test exists.

## Discussion questions

1. Which risk in your register has only one test, and is that enough?
2. Which test would be the first to fail in a real build?
3. What would you add to your tests if the credit limit moved from $100 to $500?

---
# Part 7: Steps 7 and 8: Governance and operations

## Step 7: Governance

**Task.** Complete four items.

1. **Classification.** Answer the seven EU AI Act questions from Module 10, Figure 3, for the dispute assistant. Then answer them again for a **variant**: the resolution agent also decides whether to offer the customer a credit product. State what changes and why.
2. **Role.** State which roles the organization holds (provider, deployer, or both) and which role the model provider holds.
3. **Statement of Applicability.** Complete the nine ISO/IEC 42001 Annex A areas at area level: applicable or not, a justification, and whether it is implemented today.
4. **Provider review.** Answer the eight provider questions below for the hosted model provider. List what is still open and which register risks each open item affects.

|**#**|**Classification question**|
|-|-|
|1|Is the system an AI system under the EU AI Act?|
|2|Is it a prohibited practice?|
|3|Is it in an Annex III area, such as credit scoring?|
|4|Is it a safety component of an Annex I product?|
|5|Does it interact directly with people?|
|6|Does it generate synthetic content that must be labelled?|
|7|Does it use a general-purpose AI model from a provider?|

|**#**|**Provider question**|
|-|-|
|1|Is customer text kept by the provider, and for how long?|
|2|Is customer text used to train the provider's models, and is that switched off in writing?|
|3|Will the provider tell us before changing or retiring a model version?|
|4|Do the terms allow testing of our own use, and what is off limits?|
|5|Where is data processed, and which sub-processors are used?|
|6|How fast will the provider tell us about an incident?|
|7|What certifications does the provider hold, and what is their scope?|
|8|Can we export our data and move to another provider?|

**Done when.** The classification has reasons, and the variant shows what would change the tier. Roles are stated. All nine SoA areas have a justification. Provider questions are answered, and open items are tied to risks.

### Hints for Step 7

**Tier 1: questions**

* Which tier does the assistant fall into, and which change in what it does would move it?
* Who is the provider and who is the deployer for this system, and does the same organization hold both?
* Which Annex A areas have evidence today, and which have none?
* What is the provider's certificate a claim about?
* What would you ask the provider that is not on the list, given that two agents send data to it?

**Tier 2: pointers**

* Module 10, Part 3, has the classification path, the roles, and the key dates. Classification follows the use, not the technology.
* Module 10, Part 2, covers the Statement of Applicability and the Annex A areas. Use the area level.
* Module 10, Part 6, has the provider due diligence method and the shared responsibility table.
* Do not decide legal questions. State your view, and list what counsel would need to confirm.

## Step 8: Operations

**Task.** Design the operating layer for the system.

1. **Detections.** Write at least six detections as design-level specifications: source, what it watches, risks, severity, and the test that validates it.
2. **Playbook.** Write one playbook for an incident that crosses both agents: trigger, containment lever, first steps, evidence to keep, owner, and notification points.
3. **Containment.** Name the levers available, from smallest to largest, and which one you would use first.

**Done when.** At least six detections are linked to risks. Detections use structure (identities, arguments, limits, digests, destinations) and not exact wording. The playbook names a containment lever that is smaller than switching everything off, and a kill switch is also named. Every high-scoring risk has at least one detection.

### Hints for Step 8

**Tier 1: questions**

* What would be the first sign in telemetry of each of your top risks?
* What does a quiet failure look like, one with valid credentials and normal-looking logs?
* Which containment action is the smallest that still stops the harm?
* Who is called, and what do they need to see?
* What would you check to see that the logs can reconstruct a case end to end?

**Tier 2: pointers**

* Module 11, Part 2, lists the telemetry per plane and the correlation ID. Part 3 gives the detection specification. Part 4 has containment levers, severity, and playbooks. Section 6.8 covers detecting a compromised agent.
* Write each detection to be validated by one of your tests. If a detection has no test, it is a hope.
* Think about the **queue**: who writes to it, who reads, and what a change to it looks like.
* Part 1, section 1.5, has starting detections and the containment levers you can apply to one agent at a time.

## Discussion questions

1. Which of your risks cannot be detected with the telemetry you have chosen?
2. Which Annex A area is weakest, and what would close it?
3. When would you switch the resolution agent to escalate-only?

---

# Part 8: Step 9: Assemble and defend

## 8.1 The traceability check

Before you present, run the Traceability sheet. It checks, for every risk in your register, whether it has at least one control, one test, and one detection (rule: every risk needs a control and a test, and every risk scoring 10 or more needs a detection as well).

```mermaid
flowchart LR
    T["Threat"] --> R["Risk"]
    R --> C["Control"]
    C --> X["Test"]
    R --> D["Detection"]
    D --> P["Playbook"]
    X -.->|"validates"| D
```

*Figure 6. The chain a panel will follow. A break anywhere is a finding.*

Fix gaps before you present, or be ready to say why a gap is acceptable and who accepts it.

## 8.2 The defense

Each team presents for **10 minutes**, then answers panel questions for **10 minutes**.

|**Time**|**Content**|
|-|-|
|2 min|The system and the two agents. The biggest risk|
|3 min|Architecture and the handoff: boundaries, identities, key controls|
|2 min|One chain, walked from entry to outcome, and which controls stop it|
|2 min|Tests and detections for that chain, and the playbook|
|1 min|The weakest point of your design, and what you would do next|

**Walk one risk, not nine.** The panel would rather see one risk followed fully from threat to playbook than a quick pass over everything.

The panel will ask about: why you drew a boundary where you did, what holds if the model is fooled, why a threshold or a rule is where it is, what the provider can see, how you would know if the design failed, and what you chose not to do.

### Hints for Step 9

**Tier 1: questions**

* What is the single weakest point of your design, and what do you say about it?
* Which decision did you make where reasonable people would disagree?
* What would you change if volume doubled, or the $100 threshold moved?
* If you had one more week, what would you test first?

**Tier 2: pointers**

* Use the Traceability sheet: pick one high-scoring risk and walk it through threat, risk, control, test, detection, playbook.
* Prepare one thing you chose **not** to do and the reason. It shows judgment.
* Rehearse once with a timer. Cut content rather than speed up.

## 8.3 Self-assessment

Score your own package on the Rubric sheet before the panel. Your score will differ from the panel's. The difference is useful: it shows where your view of your own work is too generous or too hard.

## Reflection

1. Which of your design choices would you defend most strongly, and which would you change first?
2. What did the second agent change in your thinking compared with a single agent?
3. Which module did you rely on most, and which did you underuse?
4. If you were the panel, what would you ask your own team?

## Key terms

|**Term**|**Meaning**|
|-|-|
|Multi-agent system|A system in which two or more agents work on one task and pass work or information between them|
|Handoff|The point where one agent passes information or work to another|
|Case Summary|The structured record that the intake agent writes for the resolution agent|
|Delegated authority|The rights an agent uses when it acts, and whose they are|
|Confused deputy|An agent that is tricked into using its own rights for someone else's request|
|Inter-agent trust|What one agent assumes about messages from another|
|Cascading failure|A failure in one component that spreads to others|
|Propagation|The spread of an injection or an error from one agent to the next|
|Policy at the tool|A check at the tool or service that does not rely on any agent's behavior|
|Traceability|Links from threat to risk, control, test, detection, and playbook|
|Residual risk|The risk left after controls|
|Kill switch|A control that disables a system quickly|
|Pipeline|A multi-agent pattern in which one agent hands a result to the next through a queue or a call|
|Channel integrity|Controls that make a message between agents trustworthy: one writer, one reader, a schema, a signature, and a case binding|
|Fail safe|Behavior in which an agent that receives a missing or invalid handoff escalates to a human and takes no action|
|Circuit breaker|A limit between agents that stops a loop or a cascade once a step, message, or cost limit is reached|
|Decision record|A log entry for one agent's decision that names the inputs, outputs, tool calls, and approver|

## Reading list

* Modules 01 to 11 of this course, especially Module 01, section 4.7 (multi-agent workflows), Module 02 (boundaries), Module 07 (chains and agentic categories), Module 08 (planes), Module 09 (test method), Module 10 (appetite and classification), and Module 11 (detections and playbooks).
* OWASP GenAI Security Project, resources on agentic applications: https://genai.owasp.org/
* Cloud Security Alliance, Agentic AI Red Teaming Guide: https://www.cloudsecurityalliance.org/artifacts/agentic-ai-red-teaming-guide
* MITRE ATLAS: https://atlas.mitre.org/
* Beyond Single-Model Injection: A Threat Model and Defense Architecture for Prompt Injection in Multi-Agent Systems (research paper, secondary reading): https://arxiv.org/pdf/2609.22949
* Security Considerations for Multi-agent Systems (research paper, secondary reading): https://arxiv.org/pdf/2603.09002

## Framework notes

* **Course material.** The scenario, zones, tools, business rules, register IDs D-01 to D-14, rubric, and hint tiers are written for this course. They are not from a standard.
* **Research sources.** The statements about multi-agent threats come from research papers and secondary summaries of the OWASP agentic list. They were not checked against the full OWASP document. Treat them as context.
* **Primer.** The five ideas, the worked ticket example, and the test types, detections, and containment levers in Part 1 are teaching material written for this course. The named risks in the five-idea map are the closest matches in earlier course tables and are not an official mapping.
* **Protocols.** The module is protocol-neutral. Statements about agent-to-agent protocols reflect research analyses and may change.
* **Legal items.** Classification and role are your reasoned view, not legal advice.
* **Illustrative data.** Any scores and results in the instructor materials are teaching data.

## End of the program

This is the last module. If you have completed all twelve, you have worked through foundations, architecture, governance, defensive engineering, adversarial threat intelligence, threat modeling, MAESTRO, platform security, testing, enterprise risk and regulation, operations, and now a full design. The next step is to apply it to a real system.
