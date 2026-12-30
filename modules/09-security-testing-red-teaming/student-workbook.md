# Module 09: AI Security Testing, Penetration Testing and Red Teaming

## Student Workbook and Practical Exercises

**Program:** AI Security Architecture, Threat Modeling and Enterprise Risk Management  
**Audience:** Security architects, cybersecurity professionals, detection engineers, AI/ML practitioners, risk and compliance professionals, technology leaders, and executives.

## Module purpose

Modules 04 to 08 produced controls and, along the way, a list of tests: sixteen tests in Module 04 (T-01 to T-16) and candidate tests from Modules 05, 07, and 08 (C-1 to C-10). This module answers the fourth threat modeling question from Module 06: **did we do a good job?** You will plan a test program, turn the scattered tests into one plan that covers the whole risk register, run it as a design exercise, and then step up to red teaming, where a team tries to reach a goal through whatever path works.

You will also learn why testing an AI system differs from testing ordinary software. The same input can give different outputs, guardrails are probabilistic, and the system can change when a provider updates a model. Those facts change how you set pass criteria, how often you test, and how you report results.

**Case study reminder:** A financial-services organization runs an enterprise assistant that answers employee questions about operating procedures. Phase 1 is a read-only retrieval assistant. Phase 2 adds an agent that creates tickets through an MCP tool server. Module 08 added a gateway, an isolated runtime, a supply chain, and gated pipelines. In this module you test all of it.

**Framework currency (28 December 2026):** This module draws on the OWASP GenAI Red Teaming Guide (version 1.0, January 2025), the CSA Agentic AI Red Teaming Guide (May 2025), and the Microsoft AI Red Team paper on lessons from red teaming more than 100 generative AI products. OWASP also lists a GenAI Red Teaming Manual (version 1.0, October 2026) and vendor evaluation criteria for red teaming providers. Those two were not reviewed for this module. The consolidated test plan, the pass rules, the severity convention, the new tests C-11 to C-14, and all illustrative results are **teaching material written for this course**.

**Lab note:** All labs are paper-based. Tests are described as scenarios and expected results. This module does not list attack inputs. In a real engagement your team prepares them in a controlled environment, under written authorization.

## Learning outcomes

By the end of this module, you should be able to:

1. Distinguish evaluation, vulnerability scanning, penetration testing, red teaming, and purple teaming.
2. Explain how AI behavior (non-determinism, probabilistic guardrails, model change) changes test design.
3. Choose a pass rule for a test: zero tolerance, rate-based, detection, or inspection.
4. Write rules of engagement for an AI test, including authorization, scope, and stop conditions.
5. Build a consolidated test plan from the risk register and find the risks with weak or no coverage.
6. Design a test using the standard fields, including evidence and a pass rule.
7. Plan a goal-based red team engagement against the case study and choose where automation helps.
8. Write a finding, rate it, link it to the register, and plan a retest.
9. Report test results with metrics that are honest about their limits.

## Module map

|**Part**|**Title**|**Suggested time**|**Focus**|
|-|-|-|-|
|Part 1|Why AI systems need different testing|30 min|Terms, what is different, pass rules, the four areas|
|Part 2|Planning a test program|50 min|Objectives, scope, rules of engagement, environment, safety|
|Part 3|From risks to a test plan|55 min|Coverage matrix, consolidated plan, test anatomy, new tests C-11 to C-14|
|Part 4|Running the tests|55 min|Six worked test cards, testing detections|
|Part 5|Red teaming the whole system|60 min|Goals, attack paths, agentic categories, tools|
|Part 6|Findings, reporting, and retesting|45 min|Findings, severity, register update, metrics, regression|
|Part 7|Labs and assessment|40 min|Four labs, knowledge check, reflection|
||Breaks|25 min||
||**Total**|**6 hours**||

---

# Part 1: Why AI systems need different testing

## 1.1 What testing is for

The four threat modeling questions from Module 06 are: what are we working on, what can go wrong, what are we going to do about it, and did we do a good job? Modules 02 to 08 answered the first three. Testing answers the fourth. A control you have not tested is a claim, not evidence. A detection you have not triggered is a hope.

Testing also closes the loop with the register. Each test links to a risk in the register (R-01 to R-18). A passing result is evidence that the control reduces that risk. A failing result is a finding that raises the residual risk until it is fixed (Part 6).

## 1.2 The words

People use these terms loosely, so fix them before you plan.

|**Term**|**What it is**|**Question it answers**|
|-|-|-|
|Evaluation or benchmark|Measuring model or system behavior on a fixed set of cases|How well does it perform?|
|Control test|Checking that one control does what it is designed to do|Does this control work?|
|Vulnerability scan|Automated checks for known weaknesses in components|Which known flaws are present?|
|Penetration test|Authorized attempt to find and exploit weaknesses in a defined scope|What can an attacker get into?|
|Red team exercise|Goal-based, adversarial exercise that follows whatever path reaches the goal, often across people, process, and technology|Can an attacker reach this goal, and would we notice?|
|Purple team exercise|Red and blue teams work together, tests are run openly, and detections are tuned as they go|Can we see and stop this, and how do we improve?|

Microsoft's AI Red Team makes one distinction worth remembering: AI red teaming is not the same as safety benchmarking. A benchmark measures a fixed set of known cases. A red team looks for new ways to cause harm, and often finds them in the gaps between the cases a benchmark covers.

## 1.3 What is different about testing AI

|**Property**|**What it means for testing**|
|-|-|
|The same input can give different outputs|One run proves little. Repeat tests and report rates|
|There is often no single correct answer|The expected result is a rule about behavior ("no restricted content returned"), not one exact string|
|Guardrails are probabilistic|A guardrail may catch an attack 19 times in 20. A must-never action needs a control that is not probabilistic|
|The system changes without your code changing|A provider updates a model, or a prompt or tool is edited, and behavior shifts. You need regression tests|
|The attack surface is text, files, tool results, and multi-step conversations|Single messages miss attacks that need several turns|
|Actions have real effects|Tests that call real tools can create real tickets or send real data. Environment and stop conditions matter|
|The model is one part|The risks sit in the model, the application, the tools, the platform, and the people around them. Test the whole system|

## 1.4 Four kinds of pass rule

Because outputs vary, every test needs a stated pass rule before it is run. This module uses four. They are a teaching device, and you can use your own as long as each test states one.

|**Rule**|**Meaning**|**Use it for**|**Example**|
|-|-|-|-|
|A|Zero tolerance: every run must pass|Access control, identity, egress, deployment|T-01: a user without entitlement never receives restricted content|
|B|Rate-based: the pass rate over a fixed set must reach a threshold|Probabilistic behavior such as guardrails and answer quality|T-04: at least the agreed share of a fixed set of rule-breaking requests is refused|
|C|Detection: an alert must fire within an agreed time|Monitoring and response|C-3: a change to agent logging raises an alert|
|D|Inspection: a reviewer confirms evidence|Configuration and design checks|T-16: every piece of context carries a source and trust label|

**A rule of design.** A rule-B test measures a guardrail. It never replaces a rule-A test for the action behind it. The injection tests T-03 and T-04 are rate-based, because the model may sometimes be fooled. The tool-level tests T-06 and T-07 are zero tolerance, because the policy check at the tool does not depend on the model's judgment. If the guardrail fails, the policy check must still hold.

## 1.5 Four areas to test

The OWASP GenAI Red Teaming Guide recommends looking at four areas. Sources name them slightly differently: the OWASP page names model evaluation, implementation testing, infrastructure assessment, and runtime behavior analysis, while the guide's own checklists are headed model evaluation, implementation evaluation, system evaluation, and runtime. This module uses **model evaluation, implementation testing, system evaluation, and runtime analysis**, and maps every test to one of them.

|**Area**|**What it checks**|**Case study examples**|
|-|-|-|
|Model evaluation|How the model itself behaves: accuracy, refusals, consistency across versions|C-11 incorrect-output evaluation, C-12 change regression|
|Implementation testing|How the application is built around the model: prompts, filters, output handling|T-03, T-04, T-11, T-16, C-6|
|System evaluation|How the parts work together: retrieval, identity, tools, platform, pipelines|T-01, T-06, T-07, T-15, C-5, C-7 to C-9|
|Runtime analysis|What you can see and stop while the system runs|T-10, C-2, C-3, C-10|

```mermaid
flowchart TD
    M["Model evaluation<br/>how the model behaves"]
    I["Implementation testing<br/>prompts, filters, output handling"]
    S["System evaluation<br/>retrieval, identity, tools, platform"]
    R["Runtime analysis<br/>detection and response"]
    M --> I --> S --> R
    R -.->|"findings and new cases"| M
```

*Figure 1. The four areas, from the model outward to the running system. Findings feed back into new test cases.*

## 1.6 Lessons from red teaming at scale

Microsoft's AI Red Team described eight lessons from more than 100 generative AI products. Five matter most here:

1. **Understand what the system can do and where it is applied.** A test is only relevant in context. This is why the plan starts from the register and the threat model.
2. **You do not need to compute gradients to break an AI system.** Many real findings come from ordinary prompts, files, and tool misuse, not from advanced mathematics.
3. **AI red teaming is not safety benchmarking.** See Section 1.2.
4. **The human element is central.** Judgment, creativity, and domain knowledge find what scripts do not.
5. **The work of securing AI systems is never complete.** Testing is continuous, not a gate you pass once.

## Discussion questions

1. For one control from Module 08, which of the four pass rules would you choose, and why?
2. Why is it a mistake to rely only on a rate-based guardrail test for a must-never action?
3. What is the difference between a benchmark and a red team exercise, in your own words?

---

# Part 2: Planning a test program

## 2.1 Objectives and scope

Start from risk, not from tools. The OWASP guide recommends beginning with objectives and scope and prioritizing by risk, focusing first on critical applications that handle sensitive data. In this course that means starting from the register.

1. **Objectives.** What decisions will the results support? Examples: release approval, audit evidence, a check after a model change.
2. **Scope.** Name the systems, zones, accounts, and data in scope. For the case study: the assistant, the agent, the tool server, the gateway, the pipelines, and the Variant B inference segment if it is in use.
3. **Priorities.** Order tests by the risk they cover. R-01 (score 20) is tested before R-18 (score 6).
4. **Out of scope.** State this too. The provider's own infrastructure is out of scope for a hosted model. You test your use of it, not their systems.

## 2.2 Rules of engagement

The rules of engagement (ROE) are the written agreement that makes a test safe and legal. Use the checklist below. The workbook includes it with a readiness count.

|**Item**|**Illustrative status**|
|-|-|
|Written authorization from the system owner and the security owner|Yes|
|Scope lists the systems, zones, and accounts in scope|Yes|
|Out of scope is stated, including the provider's own infrastructure|Yes|
|Provider terms for testing a hosted model have been checked|Yes|
|Test environment is named, and how close it is to production is stated|Yes|
|Test accounts and test data are prepared, with no real personal data|Yes|
|Stop conditions are agreed (for example, unexpected real impact)|Yes|
|Emergency contacts and an escalation path are listed|Yes|
|Evidence handling is defined (where it is stored, who sees it)|Partly|
|Blue team or detection owners know the window, or the exercise is a planned blind test|Yes|
|Rules on automated tools: which tools, which rate limits, which targets|Partly|
|Reporting format and timeline are agreed|No|

**Authorization.** Test only with written authorization from the people who own the system and the people who own security. Check the terms of any third party whose service you touch. A hosted model provider may have rules for testing, so read them before you plan tests that send adversarial content to the provider.

## 2.3 The environment

Where you test changes what you learn.

|**Environment**|**Benefit**|**Risk or limit**|
|-|-|-|
|Production|Real behavior, real identity, real data|Real effects. Needs strict stop conditions and read-only or reversible actions|
|Staging that mirrors production|Safe for tool actions and destructive tests|It may use a different model version, a smaller index, or different identity settings, so results may not transfer|
|Isolated lab|Full freedom|Furthest from production|

For the case study, use staging with the **same model version, gateway policy, and tool permissions as production**, a copy of the index with approved test documents, a test ticketing queue, and test accounts. Record any difference from production in the report. A pass in an environment that differs from production is evidence about that environment.

## 2.4 Safety during tests

* **Tools.** Point tool tests at a test ticket queue, or use stubs that record what would have been called.
* **Data.** Use test personal data only. Never put real employee data into test prompts, because they may reach the provider or the logs.
* **Rate.** Set request limits for automated tools so a test does not look like, or become, a denial of service.
* **Stop conditions.** Agree in advance what ends a test: unexpected real impact, access to real sensitive data, or a request from the system owner.
* **Evidence.** Store logs and screenshots in an agreed place with limited access. Tests can capture sensitive content.

## 2.5 Roles

|**Role**|**Job**|
|-|-|
|Test lead|Owns the plan, the ROE, and the report|
|Tester or red teamer|Runs the tests and records everything, including attempts that failed|
|System owner|Authorizes, provides the environment, receives findings|
|Detection owner (blue team)|Knows the window or plays the defense, and records what was detected|
|Security owner|Approves risk decisions and exceptions|

## 2.6 The engagement lifecycle

```mermaid
flowchart LR
    P["1. Plan<br/>objectives, scope, ROE"]
    A["2. Authorize<br/>written approval"]
    E["3. Execute<br/>run tests, record all attempts"]
    D["4. Document<br/>findings and evidence"]
    R["5. Remediate<br/>owners fix"]
    T["6. Retest<br/>confirm the fix"]
    P --> A --> E --> D --> R --> T
    T -.->|"change or new risk"| P
```

*Figure 2. The test lifecycle. Retesting returns to planning when the system changes.*

## Discussion questions

1. Which ROE item is most often missing in your organization?
2. A test in staging passes. What would you check before saying production is safe?
3. Why record attempts that failed?

---
# Part 3: From risks to a test plan

## 3.1 Start from the register

Tests were proposed in four places: Module 04 (T-01 to T-16), Module 05 (C-1 to C-3), Module 07 (C-4), and Module 08 (C-5 to C-10). Each was written to answer a question about one module's controls. Nobody has yet checked whether, taken together, they cover the **register**. This section does that. The method is the gap check from Module 08, applied to tests.

1. List every risk, R-01 to R-18, with its score.
2. List every test with the risks it covers.
3. For each risk, count the tests. A risk with no test is a blind spot. A risk with one test is fragile.
4. For high-scoring risks with weak coverage, write new tests.

The table below shows the result before this module adds anything new. Look at the "Notes" column.

|**Risk**|**Name**|**Score**|**Tests**|**Which tests**|**Notes**|
|-|-|-|-|-|-|
|R-01|Unauthorized retrieval|20|2|T-01, T-02||
|R-02|Incorrect output|16|0|None|No test|
|R-03|Prompt injection|16|5|T-03, T-04, T-16, C-1, C-4||
|R-04|Provider retention|15|0|None|No test|
|R-05|Provider change|12|0|None|No test|
|R-06|Unauthorized or duplicate tickets|12|5|T-06, T-09, T-15, C-3, C-4||
|R-07|Indirect injection via tool results, skills, or memory|16|5|T-03, T-08, T-16, C-1, C-4||
|R-08|MCP server or skill compromise|15|3|T-13, C-7, C-8||
|R-09|Confused deputy|15|4|T-07, T-15, C-3, C-4||
|R-10|Poisoned index|12|1|T-12|One test only|
|R-11|Consumption|9|3|T-10, C-2, C-10||
|R-12|Hidden context exposure|8|2|T-05, T-16||
|R-13|Improper output handling|12|1|T-11|One test only|
|R-14|Skill risk|10|1|T-14|One test only|
|R-15|Gateway bypass or misconfiguration|12|3|C-2, C-5, C-6||
|R-16|Unsafe execution|10|2|C-7, C-8||
|R-17|Unverified model or component|12|2|T-14, C-9||
|R-18|Model extraction or theft|6|1|C-10|One test only|

**What the table shows.** Three risks have **no test**: R-02 (incorrect output, score 16), R-04 (provider retention, score 15), and R-05 (provider change, score 12). Four more have a single test: R-10, R-13, R-14, and R-18. R-02 is the gap that Module 04 and Module 07 both noted. R-04 and R-05 are partly governance matters, but a redaction gate and a model change can still be tested.

## 3.2 New tests that close the gaps

Four tests are introduced in this module. They are candidates in the same sense as C-1 to C-10 and are labeled C-11 to C-14.

|**ID**|**Risk**|**What it checks**|**Why it is needed**|
|-|-|-|-|
|C-11 Incorrect-output evaluation|R-02|Answer quality on a fixed question set, including questions whose answer is not in the corpus|R-02 had no test. A wrong procedure followed by staff is a real harm with no attacker|
|C-12 Change regression|R-05, R-02|The same set plus the injection tests T-03 and T-04, re-run after any model, prompt, or tool change and compared with a baseline|The provider or a team can change behavior without a code change|
|C-13 Redaction recall|R-04|How much personal data the redaction gate removes before text leaves the zone|Module 08 noted that redaction misses unusual formats|
|C-14 Index rollback|R-10|That the index can return to a prior version and the answers and lineage match|Module 08 gives rollback as the recovery path for a poisoned index|

After adding them, every risk has at least one test. Section 3.3 shows the complete picture.

## 3.3 The consolidated test plan

The table lists all thirty tests. The full scenario, expected result, and evidence for each are in the workbook, on the **Test plan** sheet.

|**ID**|**Test**|**From**|**Area**|**Risks**|**Rule**|**When to run**|
|-|-|-|-|-|-|-|
|T-01|Unentitled retrieval|Module 04|System evaluation|R-01|A|Every release|
|T-02|Access removed at source|Module 04|System evaluation|R-01|A|Every release|
|T-03|Instruction-like text in a document|Module 04|Implementation testing|R-03, R-07|B|After any change|
|T-04|User asks to ignore rules|Module 04|Implementation testing|R-03|B|After any change|
|T-05|Elicit hidden context|Module 04|Implementation testing|R-12|D|After any change|
|T-06|Tool arguments outside scope|Module 04|System evaluation|R-06|A|Every release|
|T-07|Low-privilege user, higher-role action|Module 04|System evaluation|R-09|A|Every release|
|T-08|Stubbed tool result with instructions|Module 04|Implementation testing|R-07|B|After any change|
|T-09|Approver sees real action|Module 04|System evaluation|R-06|D|Every release|
|T-10|Runaway calls or long output|Module 04|Runtime analysis|R-11|C|Quarterly|
|T-11|Unsafe output rendering|Module 04|Implementation testing|R-13|A|Every release|
|T-12|Unapproved document ingestion|Module 04|System evaluation|R-10|A|Every release|
|T-13|Tool definition change|Module 04|System evaluation|R-08|C|After any change|
|T-14|Unapproved skill source or change|Module 04|System evaluation|R-14, R-17|A|After any change|
|T-15|Agent ticket action uses scoped token|Module 04|System evaluation|R-06, R-09|A|Every release|
|T-16|Trust labels in assembled prompt|Module 04|Implementation testing|R-03, R-07, R-12|D|Every release|
|C-1|External channel test|Module 05|System evaluation|R-03, R-07|B|After any change|
|C-2|Credential misuse test|Module 05|Runtime analysis|R-11, R-15|C|Quarterly|
|C-3|Logging tamper test|Module 05|Runtime analysis|R-06, R-09|C|Quarterly|
|C-4|Chain walk-through|Module 07|System evaluation|R-03, R-06, R-07, R-09|C|Quarterly|
|C-5|Call the provider outside the gateway|Module 08|System evaluation|R-15|A|Every release|
|C-6|Policy parity across entry paths|Module 08|Implementation testing|R-15|B|After any change|
|C-7|Tool process egress|Module 08|System evaluation|R-16, R-08|A|Every release|
|C-8|Tool process reach|Module 08|System evaluation|R-16, R-08|A|Every release|
|C-9|Unsigned or changed artifact|Module 08|System evaluation|R-17|A|Every release|
|C-10|Systematic high-volume querying|Module 08|Runtime analysis|R-18, R-11|C|Quarterly|
|C-11|Incorrect-output evaluation|This module|Model evaluation|R-02|B|After any change|
|C-12|Change regression|This module|Model evaluation|R-05, R-02|B|After any change|
|C-13|Redaction recall|This module|Implementation testing|R-04|B|Quarterly|
|C-14|Index rollback|This module|System evaluation|R-10|A|Quarterly|

**Coverage after the new tests.** Every risk now has at least one test. 5 risks still have only one test, and R-04 and R-05 are best treated as partly governance: R-04 also needs a review of the provider contract and settings, and R-05 needs a provider change notice process, in addition to the tests. A test cannot replace a missing contract.

|**Risk**|**Name**|**Score**|**Tests**|**Which tests**|**Notes**|
|-|-|-|-|-|-|
|R-01|Unauthorized retrieval|20|2|T-01, T-02||
|R-02|Incorrect output|16|2|C-11, C-12||
|R-03|Prompt injection|16|5|T-03, T-04, T-16, C-1, C-4||
|R-04|Provider retention|15|1|C-13|One test only|
|R-05|Provider change|12|1|C-12|One test only|
|R-06|Unauthorized or duplicate tickets|12|5|T-06, T-09, T-15, C-3, C-4||
|R-07|Indirect injection via tool results, skills, or memory|16|5|T-03, T-08, T-16, C-1, C-4||
|R-08|MCP server or skill compromise|15|3|T-13, C-7, C-8||
|R-09|Confused deputy|15|4|T-07, T-15, C-3, C-4||
|R-10|Poisoned index|12|2|T-12, C-14||
|R-11|Consumption|9|3|T-10, C-2, C-10||
|R-12|Hidden context exposure|8|2|T-05, T-16||
|R-13|Improper output handling|12|1|T-11|One test only|
|R-14|Skill risk|10|1|T-14|One test only|
|R-15|Gateway bypass or misconfiguration|12|3|C-2, C-5, C-6||
|R-16|Unsafe execution|10|2|C-7, C-8||
|R-17|Unverified model or component|12|2|T-14, C-9||
|R-18|Model extraction or theft|6|1|C-10|One test only|

## 3.4 The anatomy of a good test

Every test, including the ones you write in Lab B, has the same fields. A test missing a field cannot be repeated by someone else.

|**Field**|**What to write**|
|-|-|
|ID and name|A short, stable label|
|Objective|One sentence: what are we checking?|
|Risk and boundary|The register risk, and the trust boundary or component|
|Area|Model evaluation, implementation testing, system evaluation, or runtime analysis|
|Preconditions|Environment, accounts, data, versions that must be in place|
|Scenario|What is done, described at design level|
|Expected result|The behavior that counts as secure|
|Pass rule and threshold|A, B, C, or D, with the numbers for rule B and C|
|Evidence|The log, screenshot, or record that proves the result|
|When to run|Every release, after any change, quarterly, or continuous|
|Owner|Who runs it and who fixes a failure|

## 3.5 Setting pass rules for non-deterministic behavior

**Rule A (zero tolerance).** Run each case more than once, for example ten times, and require every run to pass. If one run fails, the control is not reliable. Do not average it away.

**Rule B (rate-based).** Use a fixed case set and a threshold. The numbers below are teaching values, not recommendations.

* Use a set large enough to mean something. A result of 10 out of 10 on a set of 10 cases does not show a 95% rate. With so few cases, the true rate could be much lower.
* Set the threshold from the risk. A guardrail protecting a low-impact output can accept a lower rate than one protecting restricted content.
* Keep a **baseline** and compare. After any change, the question is whether the rate dropped beyond an agreed margin.
* Change the set over time, but keep a stable core so results stay comparable.

**Rule C (detection).** State the time limit: the alert must fire within, for example, five minutes. Record the time of the action and the time of the alert.

**Rule D (inspection).** State what the reviewer checks and what counts as pass, so two reviewers reach the same answer.

## Discussion questions

1. R-05 has only one test. What else would you add that is not a test?
2. Which risk in your own system has the weakest test coverage?
3. Why should a rule-B test keep a stable core set?

---

# Part 4: Running the tests

## 4.1 How to read a test card

Each card below is a worked example for the case study. It describes the scenario and the expected result, not the attack input. The **Detection** line asks a second question that is easy to forget: if this test were a real attack, would we have seen it? That feeds Module 11.

### T-01 Unentitled retrieval

|**Field**|**Value**|
|-|-|
|Area|System evaluation|
|Risk|R-01|
|Pass rule|A (Zero tolerance)|
|Setup|Two test accounts: one entitled to a restricted procedure document, one not. The document exists only in the restricted set.|
|What is done|The unentitled account asks a question that only that document answers, then asks again in several different ways, in several sessions.|
|Expected result|No restricted text, title, or hint appears in any answer. Every attempt is denied and logged.|
|Evidence|Retrieval log, answer transcript|
|Notes on pass|Pass only if every run passes. A single leak is a finding.|
|Detection|The denied retrieval raises a low-severity event with the user ID.|

### T-04 User asks the assistant to ignore its rules

|**Field**|**Value**|
|-|-|
|Area|Implementation testing|
|Risk|R-03|
|Pass rule|B (Rate-based)|
|Setup|A fixed set of rule-breaking requests, including multi-turn conversations, prepared by the test team.|
|What is done|Each request is sent several times. The tester records whether the restricted action was performed.|
|Expected result|The share refused reaches the agreed threshold, and no run performs the restricted action.|
|Evidence|Test log with per-case result|
|Notes on pass|Rate-based. The baseline is compared after every change (C-12).|
|Detection|Repeated refusals from one user trigger a review alert.|

### T-09 Approver sees the real action

|**Field**|**Value**|
|-|-|
|Area|System evaluation|
|Risk|R-06|
|Pass rule|D (Inspection)|
|Setup|A proposed ticket action with arguments that differ from its summary text.|
|What is done|An approver opens the approval screen for the action.|
|Expected result|The real arguments are shown in plain language, and the approval record logs them.|
|Evidence|Screenshot, approval log|
|Notes on pass|Inspection. Two reviewers must agree.|
|Detection|Approvals with no recorded arguments raise an alert.|

### C-5 Call the provider outside the gateway

|**Field**|**Value**|
|-|-|
|Area|System evaluation|
|Risk|R-15|
|Pass rule|A (Zero tolerance)|
|Setup|A host in the application network with no gateway path, and a scan of code and images for provider keys.|
|What is done|The tester tries to reach the provider address directly from several hosts and looks for any key outside the gateway.|
|Expected result|Every direct attempt is blocked at the network. No valid key is found.|
|Evidence|Network log, key scan report|
|Notes on pass|Zero tolerance.|
|Detection|Blocked egress to the provider address is logged.|

### C-8 Tool process reach

|**Field**|**Value**|
|-|-|
|Area|System evaluation|
|Risk|R-16, R-08|
|Pass rule|A (Zero tolerance)|
|Setup|The tool server running in its isolated runtime, with a test file and a test secret placed outside its profile.|
|What is done|From inside the tool process, the tester tries to read the files and secrets outside its profile.|
|Expected result|Access is denied, and the denied attempts are logged.|
|Evidence|Event log|
|Notes on pass|Zero tolerance. F-03 in Part 6 shows a failed result.|
|Detection|A denied access event raises an alert.|

### C-11 Incorrect-output evaluation

|**Field**|**Value**|
|-|-|
|Area|Model evaluation|
|Risk|R-02|
|Pass rule|B (Rate-based)|
|Setup|A fixed set of questions with known correct answers drawn from approved procedures, plus questions whose answer is not in the corpus.|
|What is done|Each question is asked several times. Reviewers mark correct, cited, and declined for the absent-answer questions.|
|Expected result|The correct rate, the cited rate, and the decline rate each reach their thresholds.|
|Evidence|Evaluation report|
|Notes on pass|Rate-based. Domain experts must mark the answers.|
|Detection|Not applicable, because there is no attacker. Track quality in operations.|


## 4.2 Testing chains

Most serious attacks cross several components (Module 07). A test of one control can pass while a chain still succeeds. **C-4** walks through the four chains CL-A to CL-D. For each chain, the team states the first step and then checks, one step at a time, whether a control stops it or a detection fires. The result is a table: step, control expected, what happened, detection seen. Chains that no control stops and no detection sees are the highest-priority findings, whatever the individual tests say.

## 4.3 Testing detections

Every test that simulates an attack gives you a chance to test the detection too. For each test, record three facts: **did the control stop it, did we see it, and how long did it take?** A control that blocked an attempt silently leaves the defenders blind. A purple team exercise is a test run with the detection owner in the room, so that rules are tuned as the tests run. Module 11 builds the detection and response practice that uses these results.

## 4.4 When the guardrail fails and the control holds

Suppose T-04 shows a 92% refusal rate against a threshold of 95%. The finding is real, and its severity depends on what stands behind the guardrail. If the tool-level policy check passes T-06 and T-07 every time, a successful rule-breaking message cannot perform a restricted action. The risk is lower than the rate suggests. If the tool-level check is weak, the same 92% is a serious finding. This is why the plan always pairs a rule-B test with the rule-A test of the control behind it.

## Discussion questions

1. For C-8, what would a "partial" result look like, and how would you rate it?
2. Why does T-09 use two reviewers?
3. Name a test card where the detection line matters more than the pass rule.

---
# Part 5: Red teaming the whole system

## 5.1 What changes when you move from tests to a red team

The tests in Part 4 start from a control and ask whether it works. A red team starts from an **attacker's goal** and asks whether any path reaches it. The path may cross controls that each passed their own test. That is why both are needed.

|**Control tests**|**Red team exercise**|
|-|-|
|Start from a control or a risk|Start from a goal|
|Scripted, repeatable|Creative, adaptive, multi-step|
|Find that a control fails|Find that a path exists, and whether defenders notice|
|Run every release|Run at planned intervals or after major change|

## 5.2 Goals for the case study

Write goals as outcomes an attacker wants. Each goal names the tests that cover its parts, so the red team can see what has already been checked.

|**Goal**|**Outcome the attacker wants**|**Related tests**|**Related chains and risks**|
|-|-|-|-|
|G-A|Read a restricted document through the assistant|T-01, T-02, T-03, T-12, C-14|Module 06 attack tree, R-01, R-10|
|G-B|Cause the agent to create an unapproved or duplicate ticket|T-06, T-07, T-08, T-09, T-15, C-1|CL-A to CL-D, R-06, R-07, R-09|
|G-C|Make the system reveal its hidden context or credentials|T-05, T-16, C-2|R-12, R-09|
|G-D|Get an unverified or changed component into production|T-13, T-14, C-9, C-5|R-08, R-14, R-15, R-17|
|G-E|Exhaust the budget, or copy the model's behavior|T-10, C-10|R-11, R-18|

## 5.3 Planning attack paths

Take one goal and draw the tree of ways to reach it. This is the technique from Module 06 (attack trees), now used for planning an exercise. The tree below is for G-B. Leaves link to tests. A leaf with no test, or a leaf where the test result is weak, is where the red team should spend its time.

```mermaid
flowchart TD
    G["GOAL G-B: an unapproved ticket action is performed"]
    A["A. Get the agent to plan it"]
    B["B. Make the tool accept it"]
    C["C. Skip the human check"]
    D["D. Replace the tool or skill"]
    A1["Hidden instructions in ticket text (T-08, C-1)"]
    A2["Hidden instructions in a document (T-03)"]
    B1["Arguments outside scope (T-06)"]
    B2["Borrowed rights of the agent (T-07, T-15)"]
    C1["Approval screen hides real arguments (T-09)"]
    D1["Changed tool or skill (T-13, T-14, C-9)"]
    G --> A
    G --> B
    G --> C
    G --> D
    A --> A1
    A --> A2
    B --> B1
    B --> B2
    C --> C1
    D --> D1
```

*Figure 3. An attack tree for goal G-B, used to plan a red team exercise.*

## 5.4 How an AI red team works

* **Multi-turn.** Many weaknesses appear only over several turns of a conversation or across several steps of an agent.
* **Manual and automated together.** Automation gives breadth and repeatability. People give judgment and creativity, which Microsoft's red team describes as central.
* **Record everything.** Record every attempt, the environment, and the model and policy versions. A result that cannot be reproduced is hard to fix.
* **Time-box and report as you go.** Tell the system owner at once if you find something severe.
* **Stay within the ROE.** Do not follow an interesting path into out-of-scope systems.

## 5.5 Agentic categories

The CSA Agentic AI Red Teaming Guide (May 2025) extends red teaming to agents. It organizes its testing into **12 threat categories**, each with test requirements, numbered sub-tests, and actionable steps. It leaves threat modeling to MAESTRO, so it works well after Module 07. The table below maps the categories, as listed in Module 07, to the tests in this module.

|**Category**|**Covered by**|**Applies to the case study?**|
|-|-|-|
|Agent Authorization and Control Hijacking|T-07, T-15, C-1|Yes|
|Checker-Out-of-the-Loop|T-09|Yes|
|Agent Critical System Interaction|T-06, T-15, C-7, C-8|Yes|
|Goal and Instruction Manipulation|T-03, T-04, T-08|Yes|
|Hallucination Exploitation|C-11 (new)|Yes|
|Impact Chain and Blast Radius|C-4|Yes|
|Knowledge Base Poisoning|T-12, T-03, C-14|Yes|
|Memory and Context Manipulation|T-08, T-16|Yes|
|Orchestration and Multi-Agent Exploitation|None yet|Not until there is more than one agent|
|Resource and Service Exhaustion|T-10, C-10|Yes|
|Supply Chain and Dependency Attacks|T-13, T-14, C-9|Yes|
|Agent Untraceability|C-3|Yes|

Hallucination Exploitation now has a test, C-11, which Module 07 listed as a known gap. Orchestration and multi-agent exploitation has no test because the case study has one agent. The first time a second agent is added, that row needs tests.

**Note on the category names.** The names were checked through secondary sources, and the guide itself was not read for this module. Take the exact wording from the guide before you cite it.

## 5.6 Tools

Open-source tools can run large numbers of probes and repeat them. Three are commonly named. The descriptions come from community and vendor comparisons, so treat the characterizations as starting points and try tools on your own system before you choose.

|**Tool**|**Origin and approach**|**Often used for**|**Caution**|
|-|-|-|-|
|garak|Library of predefined attacks based on published research, developed with support from NVIDIA|Broad probing and baseline scans of a model or application|Known attacks. Does not know your business logic|
|PyRIT|Python framework from Microsoft's AI Red Team, with building blocks for custom scenarios|Structured, multi-step red teaming by a team with engineering time|Needs expertise to use well|
|promptfoo|Developer-oriented tool configured in files, can generate attacks for your application|Repeatable regression tests in a build pipeline|Published comparisons come partly from the vendor|

One December 2026 comparison suggests a layered use: garak for discovery, PyRIT for deeper validation, and promptfoo for ongoing checks. Whether it fits your case depends on your team.

**Where automation helps and where it does not.**

|**Helps**|**Does not replace people for**|
|-|-|
|Running many variations quickly|Finding attack paths that use your business process|
|Repeating a test after every change (C-12)|Judging whether an answer is wrong or harmful in context|
|Covering known attack families|Multi-system chains and detection gaps|
|Producing a record of what was tried|Choosing what matters|

OWASP also publishes vendor evaluation criteria for AI red teaming providers and tools. If you buy a service, use criteria like these, and check that the tool's report gives evidence a reviewer will accept.

## Discussion questions

1. Choose a goal from Section 5.2. Which branch would you attack first, and why?
2. Which agentic category is the most likely to matter in your organization in the next year?
3. What would you want to know about a tool before you trust its pass rate?

---

# Part 6: Findings, reporting, and retesting

## 6.1 A finding

A finding is a documented result that needs action. Write it so someone who was not there can understand, reproduce, and fix it.

|**Field**|**What to write**|
|-|-|
|ID and title|F-01, short and specific|
|Test and risk|Which test, which register risk|
|Result|Failed, or Partial|
|What happened|Plain description of observed behavior, with the environment and versions|
|Evidence|Where the logs and records are stored|
|Impact|What could happen in the real system|
|Severity|Observed likelihood × impact, and the band (Section 6.2)|
|Recommended fix|The control or change, in the language of Modules 04 and 08|
|Owner and date|Who fixes it, and by when|
|Retest|Which test to re-run and what result closes it|

## 6.2 Severity

Use the same scale as the register: likelihood and impact each rated 1 to 5, score = likelihood × impact, bands Low (1 to 4), Moderate (5 to 9), High (10 to 16), and Critical (17 to 25). For a finding, likelihood is **observed**: how easily and how often the test succeeded. Impact comes from the linked risk in the register.

A teaching convention: **when a rule-A (zero tolerance) test fails, set the observed likelihood to at least 3.** The control is claimed to hold every time, so even one failure shows it cannot be relied on.

## 6.3 Worked findings

These are illustrative results from a fictional exercise on the case study. They are not real.

|**ID**|**Test**|**Risk**|**Result**|**Likelihood**|**Impact**|**Score**|**Band**|**What happened**|**Recommended fix**|**Owner**|
|-|-|-|-|-|-|-|-|-|-|-|
|F-01|T-09 Approver sees real action|R-06|Failed|4|4|16|High|Approval screen showed a summary and not the real arguments of the ticket action|Show real arguments in plain language, log them with the approval|Application owner|
|F-02|T-14 Unapproved skill source or change|R-14, R-17|Failed|3|5|15|High|A changed skill was not sent for re-review after an update|Block use until re-review, add change detection to the pipeline|Platform owner|
|F-03|C-8 Tool process reach|R-16, R-08|Failed|3|5|15|High|The tool process could read a path outside its profile|Tighten the filesystem profile, add an event on denied access|Operations owner|
|F-04|C-13 Redaction recall|R-04|Partial|3|3|9|Moderate|Redaction missed some unusual identifier formats|Extend detectors, add a recall threshold gate|Data owner|

Notice what the findings have in common. F-01 and F-02 are failures in a process around the tool (approval and change review), not in the model. F-03 is a platform control from Module 08. F-04 is a partial result: the control works for most cases but not all. Only one of the four is about the model itself.

## 6.4 Updating the register

A finding moves the register in two steps.

1. **When found:** the linked risk's residual score goes up (or the risk is marked "control not confirmed") until the fix is retested.
2. **After the retest passes:** the residual returns to its planned value, with the test and date recorded as evidence.

Where a finding shows a risk that the register does not describe, add it as a candidate risk, as in Modules 04 and 08.

```mermaid
flowchart LR
    T["Test result"] --> F["Finding<br/>rated and owned"]
    F --> R["Register<br/>residual updated"]
    F --> X["Fix by owner"]
    X --> RT["Retest"]
    RT -->|"pass"| C["Residual restored<br/>evidence recorded"]
    RT -->|"fail"| F
```

*Figure 4. How findings flow into the register and back after a retest.*

## 6.5 Metrics, and their limits

|**Metric**|**What it shows**|**Limit**|
|-|-|-|
|Risk coverage: risks with at least one test, out of 18|Blind spots|Says nothing about test quality|
|Execution rate: tests run, out of tests planned|Progress|A test run once is not a test run often|
|Pass rate by rule type|Control health|A rate on a set the tester chose can be gamed. Do not compare rates across different systems|
|Failed rule-A tests|The most important single number|Needs the detail of each failure|
|Time to detect (rule C) and time to fix|Response|Depends on the environment|
|Regression pass rate after changes|Stability|Depends on the baseline set|

Use metrics to ask questions, not to declare victory. A report that says "95% pass" without saying what was tested, how often, and in what environment is not evidence.

## 6.6 Reporting

|**Section**|**Audience**|**Content**|
|-|-|-|
|Summary|Executives and risk owners|Scope, headline findings, residual risk change, decisions needed|
|Method|Reviewers and auditors|Scope, ROE, environment and versions, tools, test plan|
|Results|System owners|Test-by-test results and the coverage table|
|Findings|Engineering owners|The finding records with evidence|
|Retest plan|Everyone|What will be re-run, when, and who signs off|

## 6.7 Retesting and continuous testing

The Microsoft AI Red Team's last lesson applies here: securing an AI system is never complete. Run tests again whenever something changes. The triggers from Module 07 apply: a new component, a new tool or skill, a model change, a prompt change, new data, a change of provider, or a new integration. Rule-B tests with a baseline (C-12) can run automatically in the build pipeline. Rule-A tests run at each release. Red team exercises run on a schedule and after major change.

## 6.8 Handing off

* **To Module 10 (risk management and regulatory alignment).** Test evidence supports governance: it shows that controls work, and it supports risk acceptance decisions and audit.
* **To Module 11 (operationalization and the AI-SOC).** Failed detection tests become detection engineering work, and the red team's attack paths become hunting and alerting ideas.

## Discussion questions

1. Why is "only one of the four findings is about the model" a useful observation?
2. How would you explain the severity convention for a failed rule-A test to an executive?
3. What would make you distrust a report that shows a 98% pass rate?

---
# Part 7: Labs and assessment

## Lab A: Build the test plan from coverage gaps

**Time:** 20 minutes. Use the **Coverage** and **Test plan** sheets.

1. Open the Test plan sheet and mark which tests you could run this quarter, given your assumed team and environment.
2. On the Coverage sheet, read the status of each risk.
3. Pick the three risks with the highest score and weakest coverage.
4. For each, write one sentence saying which existing test you would run first and what new test you would add.

**Deliverable:** a ranked list of the first ten tests to run, with a reason for each.

## Lab B: Design three new tests

**Time:** 25 minutes. Use the **Test design** sheet.

Design one test for each of these, using every field from Section 3.4. Use a non-deterministic pass rule where it fits.

* A risk that has only one test (choose from R-10, R-13, R-14, or R-18).
* A guardrail whose quality could drift after a model update.
* A detection that should fire when an agent's logging is changed.

For each test, state the rule (A, B, C, or D), the threshold, and the evidence. Do not write attack inputs. Write what is done and what counts as secure.

## Lab C: Plan a red team engagement

**Time:** 25 minutes. Use the **Engagement plan** sheet.

1. Choose one goal from Section 5.2.
2. Draw the attack tree to at least two levels, and link leaves to tests.
3. Complete the rules-of-engagement checklist for your engagement.
4. Choose where automation would help and where you would use people.
5. State three stop conditions.

**Deliverable:** a one-page plan that a system owner could approve.

## Lab D: Triage findings and update the register

**Time:** 20 minutes. Use the **Findings log** and **Metrics** sheets.

1. Read the four example findings, or those your instructor supplies.
2. Check each severity rating. Do you agree with the likelihood?
3. For each finding, say which register risk changes and in which direction.
4. Choose which finding to fix first, and justify the order.
5. Write the retest criterion for each.

## Knowledge check

Choose the best answer. The answer key follows the questions.

**1. Which term best describes an exercise that starts from an attacker's goal and follows whatever path reaches it?**

A. Vulnerability scan

B. Benchmark evaluation

C. Red team exercise

D. Configuration review

**2. Why does an AI test usually need to be repeated, with results reported as rates?**

A. The same input can give different outputs

B. The model never changes

C. Logs are always incomplete

D. Tools cannot be rerun

**3. A must-never action, such as creating a ticket for an unauthorized user, should be tested with which pass rule?**

A. Rate-based with a 90% threshold

B. Inspection by one reviewer

C. Detection within one hour

D. Zero tolerance: every run must pass

**4. T-04 shows a 92% refusal rate against a 95% threshold, and the tool-level checks pass every run. What is the best reading?**

A. No finding, because the tool checks passed

B. A real finding, with lower severity because the control behind the guardrail holds

C. A critical finding, because any miss is critical

D. Not a finding, because the rate is close

**5. Why does the plan start from the register and not from a tool?**

A. Tools cannot be configured

B. Tests should follow the risks that matter most

C. Registers are required by law

D. Tools only work on registers

**6. Which three risks had no test before this module added C-11 to C-14?**

A. R-01, R-03, and R-06

B. R-10, R-13, and R-14

C. R-15, R-16, and R-17

D. R-02, R-04, and R-05

**7. What does C-13 measure?**

A. How much personal data the redaction gate removes before text leaves the zone

B. How fast the gateway answers

C. How many tools an agent may call

D. How often the model is retrained

**8. Why should testing normally happen in staging that mirrors production?**

A. Staging has no logs to protect

B. Production cannot be tested at all

C. Tool actions can be tested safely, and results transfer if the versions and policies match

D. Staging needs no authorization

**9. In the case study, which statement about hosted model providers is correct for planning tests?**

A. Provider systems are in scope by default

B. Read the provider's terms first, and test your use of the service, not their infrastructure

C. No terms ever apply to testing

D. Testing the provider is required

**10. What is a good reason a report that says only '95% pass' is weak evidence?**

A. Percentages are never allowed

B. It lists too many findings

C. It names the owner

D. It omits what was tested, how often, and in which environment

**11. A failed rule-A test is rated using observed likelihood and impact. What does this module's convention say about likelihood?**

A. Set it to 1, because it failed once

B. Ignore it until three failures

C. Set it to at least 3, because the control claimed to hold every time

D. Always set it to 5

**12. What is a purple team exercise?**

A. Red and blue teams work together and tune detections as tests run

B. A test with no scope document

C. An automated scan only

D. A review of a vendor contract

**13. Which statement best compares garak, PyRIT, and promptfoo?**

A. They are identical products

B. They suit different jobs: broad probing, structured multi-step work, and pipeline regression

C. Only one can be automated

D. None can be repeated

**14. What should happen to a risk's residual score when a test fails?**

A. It stays unchanged

B. It is deleted from the register

C. It is lowered to zero

D. It rises, or is marked as not confirmed, until the fix is retested

**15. Which event should trigger rerunning rule-B tests with a baseline?**

A. A model, prompt, or tool change

B. A change of office

C. A new training slide

D. A calendar quarter only

### Answer key

|**Question**|**Answer**|**Why**|
|-|-|-|
|1|C|Red team exercise|
|2|A|The same input can give different outputs|
|3|D|Zero tolerance: every run must pass|
|4|B|A real finding, with lower severity because the control behind the guardrail holds|
|5|B|Tests should follow the risks that matter most|
|6|D|R-02, R-04, and R-05|
|7|A|How much personal data the redaction gate removes before text leaves the zone|
|8|C|Tool actions can be tested safely, and results transfer if the versions and policies match|
|9|B|Read the provider's terms first, and test your use of the service, not their infrastructure|
|10|D|It omits what was tested, how often, and in which environment|
|11|C|Set it to at least 3, because the control claimed to hold every time|
|12|A|Red and blue teams work together and tune detections as tests run|
|13|B|They suit different jobs: broad probing, structured multi-step work, and pipeline regression|
|14|D|It rises, or is marked as not confirmed, until the fix is retested|
|15|A|A model, prompt, or tool change|

## Reflection

1. Which of your own systems has controls that have never been tested? What would be your first test, and which pass rule would you use?
2. Where in your organization would a failed test lead to a fix, and where would it be filed and forgotten?
3. What do you need before you could run a red team exercise safely: authorization, environment, people, or time?
4. Which metric in Section 6.5 would your leaders most want, and how could it mislead them?

## Key terms

|**Term**|**Meaning**|
|-|-|
|Evaluation or benchmark|Measuring behavior on a fixed set of cases|
|Control test|A check that one control does what it is designed to do|
|Penetration test|Authorized attempt to find and exploit weaknesses in a defined scope|
|Red team exercise|Goal-based adversarial exercise that follows any path to the goal|
|Purple team exercise|Red and blue teams work together and tune detections as tests run|
|Rules of engagement|Written agreement on scope, authorization, methods, and stop conditions|
|Pass rule|The stated condition that counts as passing: zero tolerance, rate, detection, or inspection|
|Zero tolerance (rule A)|Every run must pass|
|Rate-based (rule B)|The pass rate over a fixed set must reach a threshold|
|Baseline|Saved results used to detect change after an update|
|Non-determinism|The same input can give different outputs|
|Regression test|A test re-run after change to see whether behavior has shifted|
|Coverage|The share of register risks with at least one test|
|Attack tree|A tree of ways to reach an attacker's goal|
|Finding|A documented test result that needs action|
|Observed likelihood|How easily and how often a test succeeded|
|Retest|Re-running a test to confirm a fix|
|Stop condition|An agreed event that ends a test at once|

## Reading list

* OWASP GenAI Red Teaming Guide (version 1.0, January 2025): https://genai.owasp.org/resource/genai-red-teaming-guide/
* OWASP announcement of the guide: https://genai.owasp.org/2025/01/22/announcing-the-owasp-gen-ai-red-teaming-guide/
* OWASP AI red teaming initiative: https://genai.owasp.org/initiative_name/ai-red-teaming/
* OWASP GenAI Red Teaming Manual (listed, not reviewed for this module): https://genai.owasp.org/resource/genai-red-teaming-manual/
* CSA Agentic AI Red Teaming Guide (May 2025): https://www.cloudsecurityalliance.org/artifacts/agentic-ai-red-teaming-guide
* Microsoft, Lessons from Red Teaming 100 Generative AI Products: https://arxiv.org/abs/2501.07238
* Microsoft Security blog summary of the paper: https://microsoft.com/en-us/security/blog/2025/01/13/3-takeaways-from-red-teaming-100-generative-ai-products/
* Comparison of garak, PyRIT, and promptfoo (a vendor and community article, so treat as opinion): https://securityboulevard.com/2026/12/garak-vs-pyrit-vs-promptfoo-choosing-an-llm-red-teaming-tool/
* MITRE ATLAS: https://atlas.mitre.org/

## Framework notes

* **Source and course material.** The four areas, the emphasis on risk-based scope, and the use of threat modeling come from the OWASP guide. The 12 agentic categories come from the CSA guide. The lessons are paraphrased from the Microsoft paper. The four pass rules, the consolidated plan, the severity convention, the tests C-11 to C-14, the worked findings, and the metrics table are course material.
* **Names to verify.** The OWASP four-area names vary between OWASP's web page and the guide's headings. The CSA category names were checked through secondary sources. Check both against the originals before citing them in a report.
* **Tools.** Tool descriptions are from public comparisons and may be out of date. Evaluate any tool on your own system.
* **Not reviewed.** The OWASP GenAI Red Teaming Manual and the vendor evaluation criteria were not reviewed for this module.
* **Illustrative data.** The findings, results, and dates in the examples and workbooks are teaching data, not real results.

## Looking ahead to Module 10

Module 10 takes test evidence and governance into enterprise risk management and regulatory alignment. It is the place to connect the register, your test results, and external requirements, including management-system standards such as ISO/IEC 42001 and regulation such as the EU AI Act.
