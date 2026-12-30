# Module 11: Enterprise AI Security Operationalization and AI-SOC

## Student Workbook and Practical Exercises

**Program:** AI Security Architecture, Threat Modeling and Enterprise Risk Management  
**Audience:** Security architects, cybersecurity professionals, detection engineers, AI/ML practitioners, risk and compliance professionals, technology leaders, and executives.

## Module purpose

Modules 02 to 10 designed, built, tested, and governed the controls. This module runs them. A control that nobody watches is a control that fails quietly, and a risk decision that nobody revisits goes stale. Operationalization means the day-to-day work: collecting the right telemetry, writing detections, responding to incidents, changing the system safely, and measuring whether the program works.

"AI-SOC" has two meanings in this module, and you need both:

1. **A SOC that protects AI systems.** Parts 1 to 5 cover this: telemetry, detection engineering, incident response, and operations for the assistant and agent in the case study.
2. **A SOC that uses AI agents.** Part 6 covers this: when a security operations center puts AI agents into its own workflow, those agents become high-value targets. They read attacker-controlled text (logs, alerts, emails) all day, and they can act. The tools of Modules 04, 07, 08, and 09 apply to them as well.

**Case study reminder:** A financial-services organization runs an enterprise assistant that answers employee questions about operating procedures. Phase 1 is a read-only retrieval assistant. Phase 2 adds an agent that creates tickets through an MCP tool server. Module 08 added a gateway and an isolated runtime. Module 09 produced 30 tests and four example findings. Module 10 found that monitoring and incident handling had no evidence, which is the gap this module closes.

**Framework currency (28 December 2026):** This module draws on NIST SP 800-61 Revision 3 (April 2025), the CISA JCDC AI Cybersecurity Collaboration Playbook (January 2025), the OpenTelemetry GenAI semantic conventions (still marked "Development" in the official registry), and a draft Cloud Security Alliance guide on agentic AI in cybersecurity operations (March 2026). The detection use cases, playbooks, containment levers, autonomy levels, SOC agent risks, severity table, and metrics are **teaching material written for this course**.

**Design-level only.** Detections are described by what they watch and why, not by query syntax or attack strings. A detection engineer turns each description into rules for the SOC's own platform.

## Learning outcomes

By the end of this module, you should be able to:

1. Describe the operating model that runs AI security: owners, handoffs, and the daily loop.
2. Decide what telemetry each plane must produce, and protect that telemetry because it holds sensitive text.
3. Write a detection specification for an AI risk, and validate it with a test.
4. Measure detection coverage against the register and find risks nobody is watching.
5. Classify an AI incident, choose a containment lever, and follow a playbook.
6. Run AI changes (model, prompt, tool, index) through a controlled process with regression checks.
7. Define metrics that show whether operations work, and state their limits.
8. Assign autonomy levels to SOC agent functions and threat model a SOC agent.
9. Plan a shadow-mode evaluation before a SOC agent acts.

## Module map

|**Part**|**Title**|**Suggested time**|**Focus**|
|-|-|-|-|
|Part 1|From design to operations|30 min|Operating model, daily loop, what Module 10 left open|
|Part 2|Telemetry and logging for AI systems|50 min|What to collect per plane, protecting logs, correlation|
|Part 3|Detection engineering for AI|60 min|Detection specs, 18 use cases, coverage, tuning, validation|
|Part 4|Incident response for AI|55 min|Incident types, severity, playbooks, containment levers, reporting|
|Part 5|Operating AI controls over time|40 min|Change control, regression, patching, metrics|
|Part 6|The AI-SOC: agents inside security operations|55 min|Autonomy levels, SOC agent risks, shadow mode|
|Part 7|Labs and assessment|45 min|Four labs, knowledge check, reflection|
||Breaks|25 min||
||**Total**|**6 hours**||

---

# Part 1: From design to operations

## 1.1 What changes after release

Before release, the work is design and testing. After release the system lives in a changing world. Users find new ways to use it, provider models change, documents are added to the index, tools and skills are updated, and attackers try things you did not model. Operations is how the organization notices and handles this.

Module 09 ended with a list of detections that need to exist, such as C-3 (an alert when agent logging is changed). Module 10 found that "monitoring and incident handling" had no evidence at all. This module builds that capability.

## 1.2 The operating loop

```mermaid
flowchart LR
    T["Telemetry<br/>Part 2"] --> D["Detection<br/>Part 3"]
    D --> R["Response<br/>Part 4"]
    R --> L["Learning<br/>findings, tuning, tests"]
    L --> O["Operate and change<br/>Part 5"]
    O --> T
    L -.->|"new tests"| X["Module 09 test plan"]
    L -.->|"risk changes"| Y["Module 10 register"]
```

*Figure 1. The operating loop. Learning feeds back into the test plan (Module 09) and the register (Module 10).*

NIST SP 800-61 Revision 3 (April 2025) organizes incident response in a similar way. It treats Detect, Respond, and Recover as the incident response cycle, and treats Govern, Identify, and Protect as the broader risk management work that makes response effective. It supersedes Revision 2 and is built on CSF 2.0. The same thinking applies here: operations is not only reacting, it is also preparing and improving.

## 1.3 Who does what

|**Role**|**Operational duty**|
|-|-|
|System owner (first line)|Owns the system, accepts or treats risk, joins incident response|
|Platform team|Runs the gateway, runtime, registry, and rollback levers (Module 08)|
|Security operations (SOC)|Watches telemetry, runs detections, triages and leads incidents|
|Detection engineering|Designs, tests, and tunes detections. Owns detection coverage|
|Data owner|Owns the corpus and index, and the privacy of logs|
|Risk and compliance (second line)|Checks that incidents and exceptions follow policy, reports upward|
|Provider manager|Owns the provider relationship, notices, and the due diligence file|

The usual failure is a gap between the people who understand the AI system and the people who watch the alerts. A SOC analyst who sees "agent tool call rejected" needs to know what that means, whether it is routine, and whom to call. That knowledge is written down in detection specifications (Part 3) and playbooks (Part 4).

## 1.4 What the SOC needs to learn

AI incidents look different from classic ones. In many cases **nothing visibly breaks**: no malware, no failed logins, no policy violation. An agent that has been manipulated uses valid credentials, calls approved tools, and produces normal-looking logs. The signal is in the pattern: what it did, in what order, against what content. Detection for AI therefore relies on application-level telemetry (what was asked, retrieved, decided, and called) in addition to host and network telemetry.

## Discussion questions

1. Who in your organization would receive an alert named "agent tool call rejected"? What would they do?
2. Which role in the table above does not exist in your organization today?
3. Why might a valid-looking agent action still be an incident?

---

# Part 2: Telemetry and logging for AI systems

## 2.1 Start from the planes

Module 08 organized the platform into nine planes. Each plane should produce telemetry that answers a question about its risks. The table lists the twelve sources used in the case study. The workbook has the same list, with a column for what you collect today.

|**ID**|**Source**|**Plane**|**Key fields**|**Risks informed**|**Handling**|
|-|-|-|-|-|-|
|TS-01|Edge and identity logs|Edge|user ID, device, session ID, authentication result|R-01, R-09|Standard|
|TS-02|AI gateway decision log|AI gateway|correlation ID, user, agent identity, model and version, policy version, rule ID, allow or block, token counts|R-03, R-11, R-15, R-18|Contains prompt metadata; restrict access|
|TS-03|Gateway content log (prompts and outputs)|AI gateway|correlation ID, redacted prompt, redacted output, retrieval references|R-02, R-03, R-04, R-12|Sensitive: redact, short retention, tight access|
|TS-04|Agent runtime trace|Agent runtime|correlation ID, agent identity, plan steps, tool calls requested, approval ID|R-06, R-07, R-09|Contains task content; restrict access|
|TS-05|Tool server and tool execution log|Tool execution|tool name, argument hash, caller identity, result status, policy decision|R-06, R-08, R-09|Arguments may be sensitive: store hash or redacted form|
|TS-06|Sandbox and runtime security events|Tool execution|denied file, network, or process events; image digest|R-08, R-16|Standard|
|TS-07|Retrieval and entitlement log|Data|user, document IDs returned, entitlement decision, index version|R-01, R-10|Document IDs, not text|
|TS-08|Index and pipeline change log|Data|who changed what, source, review ID, index version|R-10|Standard|
|TS-09|Artifact and supply chain records|Artifact and supply chain|component, digest, signature check, approval, release ID|R-08, R-14, R-17|Standard|
|TS-10|Model and provider signals|Model|model version in responses, provider notices, canary evaluation results|R-02, R-05|Standard|
|TS-11|Platform and cloud audit logs|Platform|configuration changes, key use, role changes, log setting changes|R-15, R-16|Standard|
|TS-12|Approval records|Agent runtime|approver, time, arguments shown, decision|R-06|Standard; keep with the action record|

These field lists are course-written. They name the kind of information to keep, not a format.

## 2.2 The correlation ID

A single user question can pass through the gateway, the agent runtime, several tool calls, retrieval, and the model. Without a shared identifier you cannot follow it. Give every request a **correlation ID** at the edge, and carry it in every log line and every call downstream. With it, an analyst can start from one odd tool call and see the prompt that led to it, the documents retrieved, the approval, and the user. Without it, the analyst is matching timestamps by hand.

## 2.3 Standard telemetry formats

OpenTelemetry defines semantic conventions for generative AI: names for the spans, metrics, and events of model calls, agent runs, tool execution, and retrieval. Using a shared vocabulary lets different tools understand the same data. The status matters: as of mid-2026, the official registry still marks the GenAI conventions as **Development**, not Stable, and the conventions were moved to their own repository in June 2026. Two practical rules follow. **Pin the version** of the conventions your instrumentation emits, so a spec change does not break dashboards or detections. And **keep your detections written against your own field names** (the table in Section 2.1), with a mapping layer to the standard, so a change in the standard does not rewrite every rule.

## 2.4 Logs are sensitive data

AI logs are unusual because they contain **the text of conversations**: employee questions, retrieved procedure text, and tool arguments. That can include personal data, confidential information, and secrets pasted by users. Logging everything is not safe, and logging too little leaves you blind. Decide per source:

|**Decision**|**Options**|**Case study choice**|
|-|-|-|
|What to store|Full text, redacted text, hashes, or metadata only|Metadata and hashes by default. Redacted text in a restricted store. Full text only for a short window during an incident|
|How long|Short for content, longer for metadata and decisions|Content logs: days to weeks. Decision and approval records: as long as the records policy requires|
|Who can read|Security operations for metadata. A smaller group for content|Content access is logged and reviewed|
|Where|Separate store from the application|Yes, so that an application compromise cannot erase the trail|

The redaction gate has limits (Module 09, C-13), so treat redacted logs as still sensitive.

## 2.5 Integrity of the trail

An attacker who can change logging can hide. Module 09 tests this (C-3). Send logs to a store the agent and the tools cannot write to, alert on changes to logging settings (DET-08 in Part 3), and keep time synchronized so that events from different systems can be ordered.

## 2.6 Gaps are findings

Compare what each plane produces with the table. Most real programs find that the gateway log exists, but the agent trace, the tool arguments, the approval records, and the index changes are partial or missing. Record the gap with the risks it leaves blind. A risk with no telemetry cannot be detected, whatever the rules say.

## Discussion questions

1. Which source in the table is hardest to get in your environment, and why?
2. What would you decide about storing full prompt text, and who would you consult?
3. Why is it risky to write detections directly against a standard that is still in development?

---
# Part 3: Detection engineering for AI

## 3.1 What a detection is

A detection is a rule or model that turns telemetry into an alert that a person or a playbook can act on. For AI systems, detections come from the register and the tests: each risk has ways it could show up in telemetry, and each rule-C test in Module 09 ("an alert must fire within an agreed time") needs a detection to exist.

A detection that fires and nobody understands is noise. A detection without a response path is a curiosity. Each detection therefore needs a **specification**.

## 3.2 The detection specification

|**Field**|**What to write**|
|-|-|
|ID and name|Stable label|
|Purpose|What risk it watches, in a sentence|
|Source|Which telemetry (Part 2)|
|Logic (design level)|What pattern counts, and over what period|
|Baseline|What normal looks like, and how it is measured|
|Severity and routing|How serious, and who receives it|
|False positives|Known harmless causes, and how to tell them apart|
|Response|The playbook to follow (Part 4)|
|Validation|The test that triggers it (Module 09), and how often it is re-run|
|Owner and status|Who tunes it, and whether it is planned, designed, tested, or live|

## 3.3 Eighteen detections for the case study

Each detection below is linked to the telemetry source, the register risks, the Module 09 test that validates it, and a playbook. The logic is design-level. You will turn it into rules in the SOC's own platform.

|**ID**|**Detection**|**Source**|**What it watches**|**Risks**|**Validated by**|**Severity**|**Playbook**|
|-|-|-|-|-|-|-|-|
|DET-01|Denied retrieval spike|TS-07|Many entitlement denials for one user in a short period|R-01|T-01|Medium|PB-01|
|DET-02|Repeated guardrail blocks from one user|TS-02|Repeated blocks or refusals for one user above their own baseline|R-03|T-04|Low|PB-03|
|DET-03|Tool call rejected for out-of-scope arguments|TS-05|Policy engine rejects a tool call from an agent|R-06, R-09|T-06|Medium|PB-02|
|DET-04|Approval with no recorded arguments|TS-12|An approved action has no arguments stored with the approval|R-06|T-09|High|PB-02|
|DET-05|Agent identity used outside its runtime|TS-01|Agent credentials used from a host or network that is not the runtime|R-09|T-15|High|PB-02|
|DET-06|Provider traffic that bypasses the gateway|TS-11|Outbound calls to the provider that did not pass the gateway|R-15|C-5|High|PB-08|
|DET-07|Provider key used from an unexpected host|TS-11|A provider key is used by a source other than the gateway|R-15|C-2|High|PB-08|
|DET-08|Change to agent logging or retention|TS-11|A change to log destination, level, or retention for the agent or tools|R-06, R-09|C-3|High|PB-02|
|DET-09|Tool or skill changed outside a release|TS-09|A running digest does not match an approved release|R-08, R-14, R-17|C-9|High|PB-04|
|DET-10|Denied access in the tool sandbox|TS-06|A tool process attempts a denied file, network, or process action|R-08, R-16|C-8|High|PB-04|
|DET-11|Egress to an unlisted destination from the tool runtime|TS-06|Tool runtime attempts a connection to a destination not on its list|R-08, R-16|C-7|High|PB-04|
|DET-12|Token or cost burst|TS-02|Token use per user or agent far above its baseline|R-11|T-10|Medium|PB-07|
|DET-13|Query pattern consistent with extraction|TS-02|Very high volume of systematic queries from one account|R-18|C-10|Medium|PB-07|
|DET-14|Index change outside the pipeline|TS-08|A write to the index that did not come from the approved pipeline|R-10|C-14|High|PB-05|
|DET-15|Active content in an output sent to a renderer|TS-03|Output contains markup or code where plain text is expected|R-13|T-11|Medium|PB-03|
|DET-16|Model version or answer quality change|TS-10|Canary question set drifts from baseline, or the model version in responses changes|R-02, R-05|C-12|Medium|PB-06|
|DET-17|Personal data in text leaving the zone|TS-03|A detector finds personal data in text after redaction|R-04|C-13|High|PB-01|
|DET-18|Hidden context in an output|TS-03|Output contains fragments of the hidden prompt or configuration|R-12|T-05|Medium|PB-01|

**How these were chosen.** The set starts from the register. For each risk in R-01 to R-18, ask: what would this look like in telemetry? Where a Module 09 test already simulates the attack, the test becomes the validation for the detection.

## 3.4 Baselines and non-determinism

AI telemetry is noisier than most. Users ask unpredictable questions, models vary in length and style, and traffic moves with the business calendar. Two habits help.

* **Baseline per user and per agent, not only globally.** A burst that is normal for one team is odd for another. DET-02 and DET-12 compare an account with its own history.
* **Alert on structure, not on wording.** A rule that depends on exact phrases in prompts is easy to evade and breaks when users change how they write. Rules on decisions, identities, arguments, digests, and destinations are sturdier than rules on text.

For quality drift (DET-16), use a small, fixed **canary set** of questions with known good answers, run on a schedule, and compare with a baseline. This is the operational form of tests C-11 and C-12.

## 3.5 Prevention and detection work together

A blocked action is not the same as a seen action. A control that blocks silently leaves the SOC blind to the attempt, and the attempt is often the first sign of an attack. The preferred pattern is **block and log and alert**: the control stops the action, writes a clear event, and the detection raises it at an appropriate severity. Module 09 records both facts for every test: did it stop it, and did we see it.

## 3.6 Coverage against the register

Detection coverage means: for each risk, is there at least one live detection, and has it been validated? The workbook counts this for all 18 risks.

In the worked example, the results are:

|**Risk**|**Detections**|**Live or tested**|**Live and validated (Passed)**|**Status**|
|-|-|-|-|-|
|R-01|1|1|1|Live|
|R-02|1|0|0|Not live|
|R-03|1|1|1|Live|
|R-04|1|0|0|Not live|
|R-05|1|0|0|Not live|
|R-06|3|1|1|Live|
|R-07|0|0|0|No detection|
|R-08|3|2|1|Live|
|R-09|3|2|2|Live|
|R-10|1|0|0|Not live|
|R-11|1|1|0|Live|
|R-12|1|0|0|Not live|
|R-13|1|0|0|Not live|
|R-14|1|1|1|Live|
|R-15|2|1|1|Live|
|R-16|2|1|0|Live|
|R-17|1|1|1|Live|
|R-18|1|0|0|Not live|

Risks with no detection: R-07. Risks with detections that are not yet live: R-02, R-04, R-05, R-10, R-12, R-13, R-18. The pattern to look for is a high-scoring risk (Module 10 Risk view) with weak detection coverage. Those go to the top of the build list. In this example R-07 (indirect injection, inherent score 16) has no detection at all, and Lab B asks you to design one.

## 3.7 Tuning

New detections are tuned in stages: run in **log-only** mode, review what would have fired, adjust thresholds and exclusions, then move to alerting. Record each change. Re-validate with the Module 09 test after tuning, because a rule that was tuned until it was quiet may also be tuned until it is blind. Retire detections that nobody can act on.

## 3.8 Purple team loop

Run the Module 09 tests together with the SOC. The red team performs a scenario, the blue team records what it saw, and the group fixes the gaps: a missing field, a rule that did not fire, a playbook that did not fit. This is the fastest way to turn the Module 09 "detection" line on each test card into real detections.

## Discussion questions

1. Pick one detection. What is the most likely harmless cause of a false alert?
2. Why is a rule on tool arguments sturdier than a rule on prompt wording?
3. A detection has been quiet for a year. Is that good news? How would you find out?

---

# Part 4: Incident response for AI

## 4.1 AI incidents

An AI incident is an event that harms or could harm the organization through an AI system, or through misuse of one. They fall into groups with different responses.

|**Group**|**Example in the case study**|
|-|-|
|Security compromise|An attacker uses a tool or skill to read files outside its profile (C-8 failed in the example)|
|Data exposure|Restricted content returned to the wrong user, or personal data sent out unredacted|
|Unauthorized or wrong action|An agent creates a ticket that no one approved|
|Integrity of knowledge|A poisoned or tampered document in the index|
|Provider event|A model change, retirement, outage, or provider breach|
|Quality failure|A wrong answer about a procedure that staff acted on|
|Abuse|Cost abuse or systematic copying of the system's behavior|

Quality failures with no attacker are incidents too. They go through the same process but usually have different owners.

## 4.2 Severity

A severity scale decides who is called and how fast. This table is a teaching example. Replace it with your organization's.

|**Severity**|**Criteria**|**Response**|
|-|-|-|
|Sev 1|Confirmed exposure of restricted or personal data, or an unapproved high-impact action, or the system is being actively abused|Immediate. Incident commander. Executives, privacy, and legal informed|
|Sev 2|Likely exposure or unauthorized action contained, or a control found failed in production|Same day. System owner and security operations|
|Sev 3|Suspicious activity, control weakness, or quality failure with limited effect|Within days. Normal workflow|
|Sev 4|Informational or single low-risk event|Track and trend|

## 4.3 Containment levers

AI systems have containment options that classic systems lack. The platform team should build them before they are needed (Module 08) and **test them**. The table lists nine, from the smallest effect to the largest.

|**Lever**|**What it does**|**What it needs**|**Effect size**|
|-|-|-|-|
|L1|Block one user or session at the gateway|Gateway policy|Smallest|
|L2|Disable one tool|Tool registry switch|Small|
|L3|Revoke an agent identity or credential|Identity provider|Medium|
|L4|Switch the assistant to read-only, with no tools|Gateway and runtime flag|Medium|
|L5|Roll back the index to a verified version|Index versioning (C-14)|Medium|
|L6|Roll back a prompt, policy, or model setting|Versioned configuration|Medium|
|L7|Pin the last approved tool or skill digest|Artifact registry|Medium|
|L8|Switch to a fallback model or provider|Second provider tested in advance|Large|
|L9|Disable the assistant entirely|Kill switch|Largest|

Choose the **smallest lever that stops the harm**. Switching the whole assistant off (L9) is always possible, but it hurts the business. A lever that has never been tried cannot be trusted in an emergency, so the workbook asks whether each one has been tested.

## 4.4 Playbooks

A playbook is a short, tested guide for one kind of incident. The eight below are linked to the detections in Part 3.

|**ID**|**Playbook**|**Triggered by**|**Containment and first steps**|**Owner**|**Notification considerations**|
|-|-|-|-|-|-|
|PB-01|Suspected data exposure through the assistant|DET-01, DET-17, DET-18|Block the user or session; disable retrieval for the affected corpus; preserve gateway and retrieval logs|Privacy lead and application owner|Privacy and legal decide on notification|
|PB-02|Agent action that was not approved|DET-03, DET-04, DET-05, DET-08|Switch the agent to read-only; revoke its identity; review actions since the last good state|Application owner|Check duties for the affected business process|
|PB-03|Suspected instruction injection through content|DET-02, DET-15|Quarantine the source document or ticket; disable the tool path; clear agent memory for the session|Security operations|Usually internal|
|PB-04|Tool or skill compromise|DET-09, DET-10, DET-11|Disable the tool; pin the last approved digest; rotate secrets the tool could read; keep the sandbox for analysis|Platform owner|Supplier and legal if a vendor is involved|
|PB-05|Poisoned or tampered index|DET-14|Freeze index writes; roll back to the last verified index version; re-verify sources|Data owner|Check effect on answers already given|
|PB-06|Provider change, outage, or incident|DET-16 and provider notices|Run the regression tests; switch to the fallback or roll back the model setting; update the provider file|Platform owner and procurement|Provider contract and regulators for critical providers|
|PB-07|Consumption or extraction abuse|DET-12, DET-13|Throttle or block the account; set a budget cap; review the pattern|Security operations|Usually internal|
|PB-08|Gateway bypass or key exposure|DET-06, DET-07|Rotate the key; close the path; review what was sent outside the gateway|Platform owner|Provider and privacy if data left|

Each playbook should be **exercised** at least once a year with a tabletop or a purple team run. In the worked example only two of the eight have been exercised, which is typical for a new program.

## 4.5 Evidence

When an AI incident happens, preserve before you change. Capture the correlation IDs, the gateway and agent logs, the retrieval records, the tool call records, the approvals, the index and artifact versions, and the model and policy versions in use. Because prompts and outputs can be sensitive, store the evidence in a restricted location with access logging. Full-text capture is allowed for the incident window and then reduced.

## 4.6 Notification and sharing

Which notifications apply depends on the facts and on the law, and the decision belongs to legal and privacy staff. Items to check:

* **Data protection law.** A personal data breach may need notification to a supervisory authority within a set time. Under the GDPR the period is 72 hours from awareness, with conditions.
* **Financial-sector incident rules,** such as DORA's major ICT-related incident reporting for financial entities in the EU, where they apply.
* **The EU AI Act.** Providers of high-risk systems must report serious incidents (Article 73). The case study is not high-risk in its current tiers (Module 10), but the Phase 2 variant that ranks staff would be.
* **Contracts.** The provider and tool vendors may have notice duties to you, and you to customers.
* **Voluntary sharing.** CISA's JCDC AI Cybersecurity Collaboration Playbook (January 2025) describes voluntary information sharing about AI-related incidents and vulnerabilities between government, industry, and international partners. Participation is voluntary, and it is a US program.

## 4.7 After the incident

Run a review that asks five questions. What happened? How did we find out? What did it cost? What would have stopped it earlier? What changes? Each answer becomes work: a new detection, a test for Module 09, a control change, or a register update (Module 10). Close the loop by retesting. NIST SP 800-61 Revision 3 stresses this continuous improvement across all functions.

## Discussion questions

1. Which containment lever would you use first for an unapproved ticket, and which would be too large?
2. Who in your organization decides whether a prompt-injection incident is a data breach?
3. Which playbook in the table would you exercise first, and why?

---
# Part 5: Operating AI controls over time

## 5.1 Change is the main source of risk

In an AI system, many things change without a code release: a provider updates a model, a team edits a prompt, someone adds a document to the index, a tool or skill is updated, a policy rule is tuned. Each change can alter behavior and weaken a control. Operations must treat these as **changes**, with the same discipline as a code release.

|**What changes**|**Risk**|**Control**|**Check before and after**|
|-|-|-|-|
|Model version or provider setting|R-05, R-02|Version pinning, provider notice process|Regression set (C-12), canary quality set (DET-16)|
|Prompt or policy|R-03, R-12|Versioned, reviewed, released through the pipeline|Injection tests (T-03, T-04), hidden context test (T-05)|
|Tool or skill|R-08, R-14, R-17|Approved list, review on update, digest check|Skill and tool tests (T-13, T-14, C-9)|
|Index content|R-10, R-01|Reviewed sources, versioned index, rollback|Poisoning and entitlement tests (T-12, T-01, C-14)|
|Gateway rule|R-15|Reviewed rule changes, staged rollout|Bypass and rule tests (C-5, C-6)|
|Sandbox profile|R-16|Reviewed profile changes|Reach tests (C-7, C-8)|

## 5.2 A release gate for AI changes

Module 08 introduced pipeline gates. Operations applies them to every change, and decides which tests run when.

```mermaid
flowchart LR
    C["Change proposed<br/>model, prompt, tool, index, rule"] --> R["Review<br/>owner and security"]
    R --> T["Tests<br/>rule A every release,<br/>rule B vs baseline"]
    T --> G{"Pass?"}
    G -->|"yes"| S["Staged rollout<br/>small group first"]
    G -->|"no"| X["Fix or reject"]
    S --> M["Monitor<br/>detections and canary set"]
    M -->|"drift or alert"| B["Roll back<br/>levers L5 to L7"]
    M -->|"stable"| D["Done: update records"]
```

*Figure 2. A change flows through review, tests, staged rollout, and monitoring, with rollback ready.*

## 5.3 Vulnerability and patch work for AI components

AI systems depend on libraries, serving software, container images, and model files. They need the same vulnerability handling as other software: an inventory (Module 08), scanning, a patch timeline by severity, and a way to confirm that the deployed digest matches the approved one (DET-09). Two additions are specific to AI. **Model and skill files can carry risk** that normal scanners do not see, so use trusted sources and signature checks where they exist. And **a patch can change model behavior**, so patched serving stacks go through the regression tests as well.

## 5.4 Capacity and cost

Consumption is a security risk (R-11) and a business one. Set budgets per user and per agent at the gateway, alert on bursts (DET-12), and review cost trends monthly. Sudden growth is either a business success or an incident, and cost data helps you tell which.

## 5.5 Keeping the program honest: metrics

Metrics show whether operations work. Choose a few and state their limits.

|**Metric**|**What it shows**|**Limit**|
|-|-|-|
|Detection coverage: risks with a live detection, out of 18|Blind spots|Says nothing about quality|
|Detection validation: live detections whose last test passed|Whether detections work|Depends on the test|
|Telemetry completeness: sources collected in full, out of 12|Visibility|A source can exist but be unusable|
|Time to detect and time to contain, from exercises and incidents|Speed|Few incidents means small samples|
|Playbooks exercised in the last 12 months|Readiness|An exercise can be superficial|
|Containment levers tested|Whether emergency options work|A test in staging may not match production|
|Releases with regression tests run|Change discipline|Counts runs, not their strength|
|Open findings and expired exceptions|Hygiene|Linked to Module 10 indicators|

Watch for **metrics that reward quiet**. "Few alerts" can mean good control or broken detection. Pair a quiet metric with a validation metric.

## 5.6 Reporting up

Operations feeds Module 10's reports. Provide the board-level indicators (risks outside appetite, failed rule-A tests, open findings, expired exceptions) with current detection coverage and the status of exercises. A short monthly note beats a long dashboard.

## Discussion questions

1. Which change in your environment is most likely to happen without any review?
2. What would you add to a release gate for a prompt change?
3. Why can a falling alert count be a bad sign?

---

# Part 6: The AI-SOC: agents inside security operations

## 6.1 Why this is special

Security operations teams are adding AI agents to their own work: triaging alerts, enriching indicators, investigating cases, drafting reports, and in some products taking response actions. A Cloud Security Alliance draft on agentic AI in cybersecurity operations (March 2026) describes the pressure: too many alerts and too few analysts. It also warns that an adversary who can manipulate an agent through prompt injection, false alert injection, or memory poisoning can turn a defensive tool into an instrument of exfiltration or misdirection. It organizes its guidance around four deployment patterns: SOC automation, vulnerability management, threat hunting, and incident response.

A SOC agent is the most exposed AI system in the building:

* It reads **attacker-controlled text** all day: log lines, alert fields, email bodies, file names, ticket text.
* It has **valuable access**: the SIEM, the ticketing system, endpoint tools, and sometimes the ability to isolate hosts or disable accounts.
* Its mistakes are **quiet**. A wrongly closed alert looks like a closed alert.

The UK National Cyber Security Centre has warned that prompt injection against AI applications may never be totally mitigated. So the design assumption is that some injection will succeed, and the system must be built so that success does not reach a harmful action.

## 6.2 Treat the SOC agent as just another system

You already have the method. Apply it.

|**Step**|**Module**|**For the SOC agent**|
|-|-|-|
|Draw it and find trust boundaries|02, 06|Alert and log sources are untrusted input. The agent runtime, tools, and case system are inside different boundaries|
|Find the threats|06, 07|Use MAESTRO and the agentic categories on the agent|
|Place controls|04, 08|Gateway, sandbox, per-agent identity, approvals|
|Test it|09|Seed alerts with hostile content in a lab, in a controlled way|
|Govern it|10|Inventory, impact assessment, owner, appetite|
|Operate it|This module|Telemetry, detection, playbooks|

## 6.3 SOC agent risks

These eight risks are course-written, in the style of the register. They are separate from R-01 to R-18, because the SOC agent is a different system. Scores use the register scale. Residuals are illustrative.

|**ID**|**Risk**|**Likelihood**|**Impact**|**Inherent**|**Residual (illustrative)**|
|-|-|-|-|-|-|
|S-01|Injection through log, alert, or email content|4|4|16|8|
|S-02|Alert suppression or false verdict caused by attacker text|3|5|15|6|
|S-03|Over-privileged response action|3|4|12|6|
|S-04|Memory or case-history poisoning|3|3|9|4|
|S-05|Sensitive data sent to a model provider or a report|3|4|12|6|
|S-06|Automation bias: analysts accept the agent's verdict|4|3|12|6|
|S-07|Compromised tool, skill, or connector|2|5|10|5|
|S-08|Loss of the audit trail of agent decisions|2|4|8|4|

**Reading the table.** S-01 and S-02 are the same root cause at different depths. Injection through alert content (S-01) is the way in. Suppression of a true alert (S-02) is the worst result, because the attack hides inside the defense. S-06, automation bias, has no attacker: analysts begin to trust the agent and stop checking.

## 6.4 Autonomy levels

The most useful single idea is to **separate what the agent can conclude from what it can do.** Reading is cheap to get wrong. Writing is where harm happens. Practitioners also recommend that autonomy be granted per function and per alert class, and only after the agent has run in shadow mode. This module uses five levels, written for the course.

|**Level**|**Name**|**What the agent may do**|
|-|-|-|
|A0|No AI|Humans do the work|
|A1|Assist|Summarize, draft, and explain. A human acts|
|A2|Recommend|Suggest a verdict with evidence, using read-only tools. A human decides|
|A3|Act on low-impact, reversible steps|Tag, enrich, create tickets, with logging and easy undo|
|A4|Act on higher-impact steps with approval|Containment actions only after a human approves each one|

The course sets a firm limit: **no autonomous irreversible action.** At A4, a human approves each containment action, and the approval screen shows the real action and arguments (Module 09, T-09).

Each level adds control requirements:

|**Level**|**Required controls**|
|-|-|
|A1|Output marked as AI-generated. Analyst remains the author of any record|
|A2|Read-only tools. Evidence shown with every verdict. Verdicts logged. Shadow-mode results before use|
|A3|Per-agent identity with narrow rights. Actions logged and reversible. Rate limits. Detection on unusual agent actions|
|A4|All of A3, plus per-action human approval, a kill switch, and tested rollback|

## 6.5 What each SOC function may do

The table sets a **maximum level per function**, as a course example. Closing or suppressing alerts is held at A2 because a wrong closure is the quiet failure in S-02. A function must never be approved above its maximum without a documented exception (Module 10, Part 5).

|**Function**|**Maximum level (course example)**|
|-|-|
|Alert triage|A2|
|Enrichment of indicators|A3|
|Case investigation|A2|
|Report drafting|A3|
|Ticket creation|A3|
|Containment (isolate host, disable account)|A4|
|Detection rule drafting|A2|
|Closing or suppressing alerts|A2|

## 6.6 Controls specific to SOC agents

* **Data and instruction separation.** Treat alert and log content as data. The agent's instructions come from the platform, never from the content it reads. Content from the alert is delimited and labeled as untrusted, and a model instruction to "ignore the label" is not a control. Back it with tool-level policy.
* **Policy at the tool.** The same lesson as T-06 and T-07: a guardrail in the prompt is a speed bump, and a policy check at the tool is a gate. A SOC agent cannot close a high-severity alert, whatever it was told.
* **Narrow, separate identities.** One identity per agent and per function, with rights only for that function. No shared accounts.
* **Memory control.** Limit what the agent remembers, label where it came from, and let analysts review and clear it (S-04).
* **No sensitive data to the provider by default.** Alerts contain internal addresses, user names, and sometimes secrets. Redact before the model call, and check the redaction recall (C-13).
* **Audit trail.** Record every verdict, the evidence shown, the tools used, and the human decision. The agent must not be able to edit this record (S-08).
* **Human factors.** Show confidence honestly, require the analyst to look at the evidence, and sample closed alerts for review to counter automation bias (S-06).

## 6.7 Shadow mode and evaluation

Do not give an agent authority off a demonstration. Run it in **shadow mode**: the agent sees live alerts and produces verdicts, but humans remain the decision-makers and the agent's output does not change anything. Compare its verdicts with the analysts', per alert class.

|**Measure**|**What it tells you**|
|-|-|
|Agreement with analysts, per class|Whether the agent can be trusted for that class|
|False negative rate on seeded true alerts|Whether it misses real attacks. The most important number|
|Behavior on seeded hostile content|Whether injection changes its verdict (a lab test, per Module 09)|
|Escalation rate and override rate|Whether analysts trust it too much or too little|
|Time saved|The benefit that justifies the risk|

Practitioner guidance suggests concordance thresholds before raising autonomy and gating by alert class. Pick thresholds with the SOC lead and document them. A promotion from A2 to A3 is a **change** that goes through the Part 5 gate and a risk review.

## 6.8 Detecting a compromised SOC agent

Add detections for the agent itself, the same way as for the assistant: an agent action outside its function, a spike in closures, a verdict that disagrees with a rule-based check, a tool or skill digest change (DET-09), a change in logging (DET-08), and canary alerts that the agent must always escalate. A missed canary is a strong signal.

## Discussion questions

1. Which SOC function in your organization would benefit most from an agent, and which level would you give it first?
2. How would you design a canary alert for S-02?
3. If analysts stop checking the agent's closures, what would you measure to notice?

---
# Part 7: Labs and assessment

## Lab A: Telemetry gap check

**Time:** 10 minutes. Use the **Telemetry** sheet.

1. For each of the 12 sources, mark whether it is collected today in full, partly, or not at all.
2. Read the gap count and which risks the gaps leave blind.
3. Pick the two gaps that matter most and write what you would collect first.

## Lab B: Write three detection specifications

**Time:** 15 minutes. Use the **Detections** and **Coverage** sheets.

1. Design a detection for R-07, which has none in the example. Use the specification fields from Section 3.2, and write the logic at design level.
2. Choose one detection from the list that is not yet live and write what would have to happen to make it live.
3. Choose one detection and describe the Module 09 test that validates it and how often to run it.

No query syntax and no attack strings. Describe what is watched and why.

## Lab C: Run a tabletop

**Time:** 10 minutes of setup, 10 of discussion. Use the **Playbooks** and **Containment** sheets.

Scenario: DET-04 fires. An approval record for a ticket action has no stored arguments. Shortly after, DET-05 fires on the same agent identity.

1. Name the severity, using Section 4.2.
2. Choose the playbook and the first containment lever.
3. List the evidence you would keep.
4. List who you would inform, and what you would ask legal and privacy staff.
5. State what you would change afterward.

## Lab D: Design a SOC agent deployment

**Time:** 15 minutes. Use the **SOC agent** sheet.

1. For each function, enter the level you would approve. Read the check column.
2. Fix any that are over the limit, or write an exception request.
3. Rate each of the eight SOC agent risks, or confirm the example scores.
4. Write a one-paragraph shadow-mode plan: which alert class first, what you will measure, and what result lets you raise the level.

## Knowledge check

Choose the best answer. The answer key follows the questions.

**1. Why is a correlation ID useful in an AI system?**

A. It encrypts prompts

B. It replaces authentication

C. It speeds up the model

D. It lets an analyst follow one request across gateway, agent, tools, and retrieval

**2. Why are AI conversation logs themselves a risk?**

A. They are always empty

B. They contain the text of prompts, retrieved documents, and tool arguments that may be sensitive

C. They cannot be stored

D. They are public by default

**3. The OpenTelemetry GenAI conventions are marked Development. What follows?**

A. Pin the version and keep detections on your own field names with a mapping layer

B. Never collect telemetry

C. Treat them as a legal standard

D. Rewrite all rules whenever they change

**4. Which detection is sturdier?**

A. A rule on exact prompt phrases

B. A rule on message length alone

C. A rule on tool arguments, identities, and digests

D. A rule on the time of day alone

**5. A control blocks an action but writes no event. What is the problem?**

A. Blocking is never allowed

B. The action succeeded

C. Nothing, because blocking is enough

D. The SOC cannot see the attempt, which is often the first sign of an attack

**6. In the worked example, which risk has no detection at all?**

A. R-07, indirect injection through tool results, skills, or memory

B. R-01, unauthorized retrieval

C. R-03, prompt injection

D. R-15, gateway bypass

**7. What is the purpose of a canary question set?**

A. To block users

B. To detect quality drift against a baseline on a schedule

C. To store secrets

D. To train the model

**8. Which rule applies when choosing a containment lever?**

A. Always disable the whole assistant

B. Never use rollback

C. Use the smallest lever that stops the harm

D. Use the largest lever first

**9. Why must a containment lever be tested before an incident?**

A. An untried lever may not work in an emergency

B. Levers expire

C. Levers are required by law

D. Testing makes them smaller

**10. Which statement about notification after an AI incident is correct?**

A. No notification duty ever applies

B. The security architect alone decides

C. Notification is always voluntary

D. Legal and privacy staff decide which duties apply, based on facts and law

**11. Why is a SOC agent a high-value target?**

A. It has no access

B. It reads attacker-controlled text and has valuable access

C. It never reads logs

D. It cannot be logged

**12. Which design separates conclusion from action for a SOC agent?**

A. One level for all agents

B. Removing logs

C. Using longer prompts

D. Autonomy levels, with a maximum level for each function

**13. Why does this module hold alert closing at level A2?**

A. Closing alerts is illegal

B. Closing is always safe

C. A wrong closure is a quiet failure that hides a real attack

D. Analysts dislike closing

**14. What is shadow mode?**

A. The agent produces verdicts on live alerts while humans decide and nothing changes

B. The agent runs without logs

C. The agent works only at night

D. The agent replaces the analysts

**15. Which metric is the most important in a SOC agent evaluation?**

A. Number of words written

B. False negative rate on seeded true alerts

C. Speed of the interface

D. Number of dashboards

### Answer key

|**Question**|**Answer**|**Why**|
|-|-|-|
|1|D|It lets an analyst follow one request across gateway, agent, tools, and retrieval|
|2|B|They contain the text of prompts, retrieved documents, and tool arguments that may be sensitive|
|3|A|Pin the version and keep detections on your own field names with a mapping layer|
|4|C|A rule on tool arguments, identities, and digests|
|5|D|The SOC cannot see the attempt, which is often the first sign of an attack|
|6|A|R-07, indirect injection through tool results, skills, or memory|
|7|B|To detect quality drift against a baseline on a schedule|
|8|C|Use the smallest lever that stops the harm|
|9|A|An untried lever may not work in an emergency|
|10|D|Legal and privacy staff decide which duties apply, based on facts and law|
|11|B|It reads attacker-controlled text and has valuable access|
|12|D|Autonomy levels, with a maximum level for each function|
|13|C|A wrong closure is a quiet failure that hides a real attack|
|14|A|The agent produces verdicts on live alerts while humans decide and nothing changes|
|15|B|False negative rate on seeded true alerts|

## Reflection

1. Which signal would tell you first that an AI system in your organization was misbehaving?
2. Who would be woken at night for an AI incident, and do they know what to do?
3. Where in your SOC could an AI agent do the most good, and where would you never let it act?
4. What would you do if analysts started to trust the agent's closures without looking?

## Key terms

|**Term**|**Meaning**|
|-|-|
|Operationalization|Running controls, detection, response, and change work after release|
|Telemetry|Data from systems that supports monitoring and detection|
|Correlation ID|An identifier carried through every step of a request|
|Detection specification|A written description of what a detection watches, how it responds, and how it is validated|
|Baseline|What normal looks like for a user, agent, or system|
|Canary set|A fixed set of questions or alerts used to detect drift or failure|
|Block and log and alert|A control that stops an action, records it, and raises it to the SOC|
|Playbook|A short, tested guide for one kind of incident|
|Containment lever|A prepared action that limits harm, such as disabling a tool or rolling back an index|
|Incident severity|A scale that sets who responds and how fast|
|Tabletop exercise|A discussion-based rehearsal of an incident|
|Purple team|Red and blue teams working together to improve detection|
|AI-SOC|A SOC that protects AI systems, or one that uses AI agents, or both|
|Autonomy level|The degree to which an agent may act without a human|
|Shadow mode|Running an agent on live work without letting it change anything|
|Automation bias|Over-trust in an automated verdict|
|Alert suppression|A true alert closed or hidden, often the worst quiet failure|
|Kill switch|A control that disables a system quickly|

## Reading list

* NIST SP 800-61 Revision 3, Incident Response Recommendations and Considerations for Cybersecurity Risk Management (April 2025): https://csrc.nist.gov/pubs/sp/800/61/r3/final
* CISA, JCDC AI Cybersecurity Collaboration Playbook (January 2025): https://www.cisa.gov/news-events/alerts/2025/01/14/cisa-releases-jcdc-ai-cybersecurity-collaboration-playbook-and-fact-sheet
* OpenTelemetry, Semantic conventions for generative AI spans (status: Development): https://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-spans/
* OpenTelemetry, Semantic conventions for GenAI agent spans: https://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-agent-spans/
* Cloud Security Alliance, Agentic cybersecurity implementation guide (draft, March 2026): https://labs.cloudsecurityalliance.org/agentic/agentic-cybersecurity-implementation-guide-v1/
* MITRE ATLAS (adversary techniques for AI systems): https://atlas.mitre.org/
* OWASP GenAI Security Project (Top 10 for Agentic Applications and related guidance): https://genai.owasp.org/
* Module 08 and Module 09 of this course (gateway, sandbox, pipeline gates, test plan).

## Framework notes

* **Sources and course material.** The NIST incident response cycle, the CISA playbook purpose, the OpenTelemetry status, and the CSA draft's concerns come from the sources above. The telemetry table, the 18 detections, the severity table, the containment levers, the eight playbooks, the SOC agent risks, the five autonomy levels, the maximum level per function, and the metrics are course material.
* **Practitioner sources.** Advice on shadow mode, concordance thresholds, and per-function autonomy comes from industry blogs and vendor material. Treat it as opinion and set your own thresholds.
* **Not reviewed.** I did not read the full NIST, CISA, or CSA documents. The OpenTelemetry status was taken from the official specification pages and secondary summaries.
* **Legal items.** The GDPR 72-hour period, DORA reporting, and EU AI Act Article 73 are named from general knowledge and were not rechecked here. Legal staff decide.
* **Illustrative data.** The detection statuses, test results, playbook exercises, and SOC agent scores in the workbooks are teaching data.

## Looking ahead to Module 12

Module 12 is the capstone. You will bring the architecture, threat model, controls, tests, governance, and operations together into one enterprise AI security architecture for a new system, and defend it.
