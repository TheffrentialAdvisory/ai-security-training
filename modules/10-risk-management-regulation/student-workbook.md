# Module 10: Enterprise AI Risk Management and Regulatory Alignment

## Student Workbook and Practical Exercises

**Program:** AI Security Architecture, Threat Modeling and Enterprise Risk Management  
**Audience:** Security architects, cybersecurity professionals, detection engineers, AI/ML practitioners, risk and compliance professionals, technology leaders, and executives.

## Module purpose

Modules 02 to 09 produced a technical picture: a risk register (R-01 to R-18), controls, and test results. Leaders, auditors, and regulators do not read a technical register. They ask different questions. Which AI risks can the organization accept? Who decides? Which laws apply to this system? Can you show evidence that the controls work? This module turns the technical work into enterprise risk management and into evidence for standards and regulation.

You will connect the register to risk appetite and acceptance authority, learn the structure of ISO/IEC 42001, classify the case study under the EU AI Act, map one set of controls and tests to several frameworks, and review a third-party model provider. The module does not make you a lawyer. It teaches you what to ask, what evidence to keep, and when to involve legal and compliance staff.

**Case study reminder:** A financial-services organization runs an enterprise assistant that answers employee questions about operating procedures. Phase 1 is a read-only retrieval assistant. Phase 2 adds an agent that creates tickets through an MCP tool server. Module 08 added a gateway and an isolated runtime. Module 09 produced 30 tests and four example findings (F-01 to F-04).

**Framework currency (28 December 2026):** The EU AI Act was amended by the Digital Omnibus on AI, Regulation (EU) 2026/1744, published on 24 July 2026 and in force from 27 July 2026. It moved the high-risk obligations to 2 December 2027 for stand-alone (Annex III) systems and 2 August 2028 for AI in regulated products (Annex I). ISO/IEC 42001:2023 is the current edition as far as secondary sources report. ISO/IEC 42005:2025 (AI system impact assessment) was published in May 2025. Laws change often. Check current text before you rely on anything in this module. The control mapping, the appetite scores, the acceptance authorities, the checklists, and all example results are **teaching material written for this course**.

**Not legal advice.** This module explains concepts. Decisions about legal duties belong to qualified legal counsel.

## Learning outcomes

By the end of this module, you should be able to:

1. Explain how technical AI risks become enterprise risks, and who owns each decision (three lines).
2. Write a risk statement and set an appetite threshold per risk category.
3. Describe the structure of ISO/IEC 42001, including clauses 4 to 10, Annex A, and the Statement of Applicability.
4. Explain how ISO/IEC 42001 and the NIST AI RMF differ and how they work together.
5. Classify an AI system under the EU AI Act, identify the organization's role, and state the key dates.
6. Map one control and test set to ISO/IEC 42001, the NIST AI RMF, and the EU AI Act, and find evidence gaps.
7. Decide how to treat a risk that is outside appetite, and record an acceptance or exception correctly.
8. Review a third-party model provider and decide which risks stay with the organization.
9. Report AI risk to executives with indicators that are honest about their limits.

## Module map

|**Part**|**Title**|**Suggested time**|**Focus**|
|-|-|-|-|
|Part 1|From technical register to enterprise risk|35 min|Three lines, risk statements, categories, appetite, authority|
|Part 2|ISO/IEC 42001 and the AI management system|45 min|Clauses, Annex A, Statement of Applicability, certification|
|Part 3|The EU AI Act and other obligations|55 min|Tiers, roles, dates, classification, what to do now|
|Part 4|One control set, many frameworks|50 min|Crosswalk, evidence pack, gap analysis|
|Part 5|Risk decisions, exceptions, and reporting|50 min|Treatment, acceptance, indicators, management review|
|Part 6|Third-party and provider risk|50 min|Shared responsibility, due diligence, ongoing assurance|
|Part 7|Labs and assessment|50 min|Four labs, knowledge check, reflection|
||Breaks|25 min||
||**Total**|**6 hours**||

---

# Part 1: From technical register to enterprise risk

## 1.1 Why the technical register is not enough

The register from Module 03 and its extensions (R-01 to R-18) answers an engineering question: what can go wrong with this system, and how bad would it be? An enterprise asks other questions. How does this compare with our other risks? Is it inside what the board is willing to accept? Who is allowed to accept it? What do we tell the regulator?

Enterprise risk management (ERM) is how an organization answers those questions in a consistent way for every kind of risk. AI risk must fit into it. If it does not, one of two things happens: AI risk is managed in a separate silo that nobody senior reads, or it is hidden inside general IT risk where its special features (non-determinism, provider change, agents acting on their own) disappear.

## 1.2 Three lines

Large organizations, and financial-services organizations in particular, split risk work into three lines. The names vary, but the idea is the same.

|**Line**|**Who**|**Job in the case study**|
|-|-|-|
|First line|The people who own and run the system: product, engineering, platform, data owners|Own the risks, run the controls, run the tests (Module 09)|
|Second line|Risk, compliance, security, privacy functions|Set the rules, challenge the first line, review the register, advise on acceptance|
|Third line|Internal audit|Independently checks that the first two lines work, and reports to the board|

Two consequences matter for AI. First, **the test team and the control owners are first line**, so their results need second-line challenge before they are reported as assurance. Second, **a risk owner is a business role, not a security role**. The security architect advises. The owner of the assistant accepts or treats the risk.

## 1.3 Writing a risk statement

A register line such as "R-06 Unauthorized or duplicate tickets" is a label. A risk statement says what could happen, why, and what follows. A good statement has three parts: **cause, event, consequence**.

> Because the agent can act on instructions found in ticket text (cause), it could create or change a ticket that no one approved (event), leading to wrong work being done on a financial operation and loss of trust in the assistant (consequence).

Writing it this way makes the owner and the controls clearer. The cause points to controls (Modules 04 and 08), the event points to tests (Module 09), and the consequence points to impact and category.

## 1.4 Categories

Enterprises group risks into categories so that appetite and reporting are consistent. This module uses five, chosen to fit the case study. Use your organization's own taxonomy in practice.

|**Category**|**What it covers**|**Example register risks**|
|-|-|-|
|Security|Attacks and misuse that harm confidentiality, integrity, or availability|R-03, R-07, R-08, R-09, R-10, R-13, R-15, R-16|
|Data protection|Exposure or misuse of personal or restricted data|R-01, R-04, R-12|
|Model quality|Wrong, misleading, or unreliable output without an attacker|R-02|
|Operational|Harm to processes, cost, or the model asset|R-06, R-11, R-18|
|Third-party|Dependence on providers, suppliers, and components|R-05, R-14, R-17|

**A point about R-02.** Incorrect output has no attacker. It belongs in its own category because a security-only view would miss it. Module 09 added the first test for it (C-11).

## 1.5 Appetite, tolerance, and authority

**Risk appetite** is the amount and type of risk an organization is willing to accept in pursuit of its goals. **Risk tolerance** is the limit around that appetite for a specific risk or objective. Boards usually set appetite in words, and management turns it into thresholds. For teaching, this module turns appetite into a **score threshold per category** on the register scale (Module 03): a risk whose current residual score is above the threshold for its category is **outside appetite** and needs a decision.

|**Category**|**Teaching threshold (residual score)**|**Reason in the case study**|
|-|-|-|
|Security|8|Lower, because a breach affects regulated data and actions|
|Data protection|8|Lower, because of privacy law and customer trust|
|Model quality|9|Higher, because answers are advisory and cited|
|Operational|9|Higher, because tickets can be reversed|
|Third-party|9|Higher, because some provider risk is shared by design|

These thresholds are **teaching values**. Real thresholds come from the board and risk function.

Acceptance authority rises with the risk band, because the worse the risk, the more senior the person who may accept it.

|**Band**|**Who may accept the risk**|
|-|-|
|Low (1 to 4)|System owner|
|Moderate (5 to 9)|Risk owner|
|High (10 to 16)|CISO or chief risk officer|
|Critical (17 to 25)|Executive risk committee|

Only a risk owner with the right authority can accept a risk. A security architect who says "this is fine" has given an opinion, not an acceptance. The acceptance must be recorded with the owner, the date, the reason, any conditions, and an end date (Part 5).

## 1.6 The flow from technical to enterprise

```mermaid
flowchart LR
    T["Technical register<br/>R-01 to R-18<br/>Modules 03 to 08"]
    V["Test evidence<br/>Module 09"]
    E["Enterprise risk view<br/>category, current residual,<br/>appetite"]
    D["Decisions<br/>treat, accept, avoid, transfer"]
    R["Reporting<br/>indicators, board, regulator"]
    T --> E
    V --> E
    E --> D --> R
    R -.->|"new requirements and appetite changes"| T
```

*Figure 1. From the technical register to enterprise decisions and reporting. Test evidence changes the current residual score.*

## Discussion questions

1. Who is the first-line owner of the assistant in your organization, and who would challenge them?
2. Rewrite R-01 as a cause, event, consequence statement.
3. Why might the threshold for Security be lower than the threshold for Operational?

---

# Part 2: ISO/IEC 42001 and the AI management system

## 2.1 What the standard is

ISO/IEC 42001:2023, published in December 2023, specifies requirements for an **artificial intelligence management system (AIMS)**. A management system is not a technical control. It is the set of policies, roles, processes, and records that make sure controls are chosen, run, checked, and improved on a regular basis. The standard follows the common ISO structure used by ISO/IEC 27001 and ISO 9001, so an organization that already runs an information security management system will recognize it.

ISO/IEC 42001 is **certifiable**: an external certification body can audit an organization against it. It is organization-level. It does not say how to defend a particular system, so it sits above the technical modules, not in place of them.

## 2.2 The clauses

Clauses 1 to 3 (scope, references, terms) hold no requirements. Clauses 4 to 10 hold the requirements.

|**Clause**|**Title**|**What it asks for**|**Where it shows up in this course**|
|-|-|-|-|
|4|Context of the organization|Understand the organization, interested parties, and the scope of the AIMS|Module 03 scope and stakeholders|
|5|Leadership|Top management commitment, an AI policy (5.2), roles and authority|Module 03 governance, Part 1 here|
|6|Planning|AI risk assessment (6.1.2), risk treatment and the Statement of Applicability (6.1.3), AI system impact assessment (6.1.4), objectives|Modules 03 to 09 and Part 2 here|
|7|Support|Resources, competence, awareness, communication, documented information|Training, documentation|
|8|Operation|Operational planning and control; running risk assessment and treatment (8.2, 8.3); impact assessment results (8.4)|Modules 04, 08, 11|
|9|Performance evaluation|Monitoring and measurement, internal audit (9.2), management review (9.3)|Module 09 and Part 5 here|
|10|Improvement|Nonconformity, corrective action, continual improvement|Part 5 here|

## 2.3 Annex A: the control areas

Annex A lists 38 reference controls in nine areas. Annex B gives implementation guidance for each control. Annex C lists AI-related risk sources and objectives, and Annex D covers use of the system across domains or sectors. You do not have to apply every Annex A control. You choose controls through your risk assessment, and you must **justify every inclusion and exclusion in a Statement of Applicability (SoA)**.

|**Area**|**Title**|**Controls**|**Case study link**|
|-|-|-|-|
|A.2|Policies related to AI|3|AI policy|
|A.3|Internal organization|2|Roles and accountability|
|A.4|Resources for AI systems|5|Inventory of models, data, tools, people|
|A.5|Assessing impacts of AI systems|4|Impact assessment (ISO/IEC 42005 helps)|
|A.6|AI system life cycle|9|Design, build, verify, release, monitor (Modules 04, 08, 09)|
|A.7|Data for AI systems|5|Retrieval corpus and index (Modules 04, 08)|
|A.8|Information for interested parties|4|Disclosure and reporting channels|
|A.9|Use of AI systems|3|Approved use, human approval|
|A.10|Third-party and customer relationships|3|Hosted model provider, tool vendors (Part 6)|

The control counts add up to 38. The area names and counts come from secondary summaries of the standard. Check them against the licensed text.

## 2.4 The Statement of Applicability

The SoA is a document with one line per control (or, in this module's workbook, per control area). Each line says whether the control applies, why, whether it is implemented, and where the evidence is. A control left out needs a reason. The SoA is the first thing an auditor reads, because it shows how your risk assessment led to your controls.

The workbook's **SoA** sheet works at the level of the nine areas. A full SoA works at the level of the 38 controls.

## 2.5 Certification and alignment are different

|**Claim**|**What it means**|**What it needs**|
|-|-|-|
|Aligned with ISO/IEC 42001|The organization uses the standard as a guide|Self-assessment. No external check|
|Certified to ISO/IEC 42001|An accredited external body audited the AIMS and issued a certificate|Documented AIMS, internal audit, management review, and an external audit|

Do not describe an organization as "compliant" or "certified" when it has only aligned. Procurement teams, customers, and regulators read those words closely. A provider's certificate is also a claim with a **scope**: it may cover one service or one site and not the product you use (Part 6).

## 2.6 Related standards

* **ISO/IEC 42005:2025** gives guidance on AI system impact assessments, covering effects on individuals, groups, and society, across the lifecycle. It is guidance and not certifiable. It supports clause 6.1.4 and Annex A.5. An impact assessment does not replace the risk assessment. Its results feed into it.
* **ISO/IEC 23894** gives guidance on AI risk management.
* **ISO/IEC 38507** gives guidance on governance of AI by organizations.
* **ISO/IEC 27001** is the information security management system standard. Many organizations extend an existing ISMS to cover AI.

## 2.7 ISO/IEC 42001 and the NIST AI RMF

Module 03 taught the NIST AI RMF, with its functions Govern, Map, Measure, and Manage. The two are complementary.

|**Question**|**ISO/IEC 42001**|**NIST AI RMF**|
|-|-|-|
|Type|International standard with requirements|Voluntary framework with outcomes|
|Certifiable|Yes|No|
|Structure|Clauses 4 to 10, Annex A controls|Four functions with categories and subcategories|
|Strength|Management system discipline, audit, and records|Practical risk outcomes and shared language|
|Typical use|Show customers and regulators a managed program|Guide risk work and test whether outcomes are met|
|Together|Use the AIMS as the management wrapper, and the AI RMF to shape the risk work inside it||

## 2.8 The AIMS cycle

```mermaid
flowchart LR
    P["Plan<br/>context, policy,<br/>risk assessment, SoA<br/>(clauses 4 to 6)"]
    D["Do<br/>controls and operation<br/>(clauses 7 and 8)"]
    C["Check<br/>monitoring, tests,<br/>internal audit, review<br/>(clause 9)"]
    A["Act<br/>corrective action,<br/>improvement<br/>(clause 10)"]
    P --> D --> C --> A
    A --> P
```

*Figure 2. The plan, do, check, act cycle of an AI management system. Module 09 tests are part of Check.*

## Discussion questions

1. Which Annex A area would the auditor find weakest in the case study today?
2. A supplier says it is "ISO 42001 aligned". What would you ask next?
3. Why is the SoA a useful bridge between the risk assessment and the controls?

---
# Part 3: The EU AI Act and other obligations

## 3.1 What it is

The EU Artificial Intelligence Act (Regulation (EU) 2024/1689) is a regulation that sets rules for AI systems placed on the EU market or whose output is used in the EU, with a **risk-based structure**. The more risk a use creates, the stronger the duties. It entered into force on 1 August 2024, and its duties apply in stages. It can apply to an organization outside the EU, so a financial-services organization with EU customers, staff, or operations should check.

|**Tier**|**What it covers**|**Main duty**|
|-|-|-|
|Prohibited (Article 5)|Practices judged unacceptable|Must not be placed on the market or used. The Omnibus adds a ban on AI systems that generate non-consensual intimate imagery and child sexual abuse material|
|High-risk (Article 6, Annexes I and III)|AI in listed areas, such as employment, education, access to essential services including credit scoring, and AI that is a safety component of regulated products|Full set of requirements: risk management, data governance, documentation, logging, transparency, human oversight, accuracy, robustness, cybersecurity|
|Transparency (Article 50)|Systems that interact with people, generate synthetic content, or detect emotions or categorize people biometrically|Tell people they are dealing with AI, and label synthetic content|
|Minimal risk|Everything else|No specific duties. Voluntary good practice|
|General-purpose AI models (Articles 51 to 56)|Foundation models, with extra duties for those with systemic risk|Duties on the **model provider**, such as documentation and copyright policy|

## 3.2 Roles

The duties depend on the role. The most common are:

* **Provider:** develops an AI system, or has one developed, and places it on the market or puts it into service under its own name.
* **Deployer:** uses an AI system under its own authority in a professional setting.
* **Importer and distributor:** bring or supply systems in the EU market.
* **General-purpose AI model provider:** the company that supplies the foundation model.

**In the case study** the roles are layered. The hosted model provider is a general-purpose AI model provider. The organization builds the assistant around the model and puts it into service under its own name, so it is likely a **provider of an AI system** as well as a **deployer** of it. Counsel should confirm. A single organization can hold several roles, and each role carries different duties.

## 3.3 Key dates

The Digital Omnibus on AI (Regulation (EU) 2026/1744) changed the timetable. The dates below are from public legal summaries of the final text.

|**Date**|**What applies**|**Applies to**|
|-|-|-|
|2024-08-01|AI Act enters into force|General|
|2025-02-02|Prohibited practices apply; AI literacy duty begins (Article 4, since softened by the Omnibus)|Prohibited practices|
|2025-08-02|Obligations for general-purpose AI models apply|GPAI providers|
|2026-08-02|Most remaining provisions apply, including Article 50 transparency (largely unchanged by the Omnibus)|Transparency|
|2026-12-02|Article 50(2) grace period ends for systems already on the market; new prohibitions on non-consensual intimate imagery and child sexual abuse material apply|Transparency, prohibited|
|2027-12-02|High-risk obligations for stand-alone Annex III systems|High-risk|
|2028-08-02|High-risk obligations for AI in products under Annex I|High-risk|

Two cautions. First, a high-risk **delay** is not a **removal**: the architecture of the Act is intact, and organizations that build high-risk systems still need time to prepare. Second, the Article 4 AI literacy duty was softened by the Omnibus, and the exact current wording should be read in the text.

## 3.4 Classifying a system

Classification is a short series of questions, asked in order. Stop at the first match.

```mermaid
flowchart TD
    Q0["Is it an AI system under the Act?"]
    Q1["Is it a prohibited practice?"]
    Q2["Is it in an Annex III area,<br/>or a safety component under Annex I?"]
    Q3["Does it interact with people,<br/>or generate synthetic content?"]
    X["Not in scope as AI<br/>(check other law)"]
    P["Prohibited<br/>do not build or use"]
    H["High-risk<br/>full requirements<br/>(check Article 6 exceptions)"]
    T["Transparency duties<br/>Article 50"]
    M["Minimal risk<br/>voluntary good practice"]
    Q0 -->|"no"| X
    Q0 -->|"yes"| Q1
    Q1 -->|"yes"| P
    Q1 -->|"no"| Q2
    Q2 -->|"yes"| H
    Q2 -->|"no"| Q3
    Q3 -->|"yes"| T
    Q3 -->|"no"| M
```

*Figure 3. A simplified classification path. A system can have transparency duties and general-purpose model duties in addition to its tier. The workbook has this as a sheet.*

## 3.5 Classifying the case study

|**Scenario**|**Likely tier**|**Reasoning**|**What follows**|
|-|-|-|-|
|Phase 1: read-only assistant for staff procedures|Transparency (limited risk)|Not in an Annex III area. It interacts with natural persons, so disclosure under Article 50(1) applies unless it is obvious|Tell users they are talking to an AI system. Keep voluntary good practice|
|Phase 2: agent that creates tickets|Transparency, with careful scoping|The tickets are operational, not decisions about people in Annex III areas|Keep the scope narrow. Re-classify if ticket outcomes begin to decide matters about people|
|Variant: the assistant ranks staff for performance or promotion|High-risk (employment area of Annex III)|Employment, worker management, and evaluation are listed areas|Full high-risk requirements apply from the high-risk date. Check the Article 6 exceptions with counsel|

This is a teaching classification. The real answer depends on the exact use and the final text, so counsel decides. What matters for the student is the habit: **classification is tied to the use, not to the technology**. The same assistant can be limited-risk in one use and high-risk in another. That is why the AI inventory (Module 03) must record the use.

## 3.6 What to do now, in any tier

* **Inventory and classify** every AI system, and record its use and its roles.
* **Disclose.** If people interact with the assistant, tell them, as Article 50(1) requires.
* **Train people.** The Article 4 AI literacy duty has been softened, but staff who use or oversee AI still need training, and ISO/IEC 42001 asks for competence and awareness under clause 7.
* **Keep logs and records** you would need to show what happened (Module 08 logging).
* **Ask the model provider** for the documentation it owes as a general-purpose AI model provider.
* **Treat high-risk requirements as a design reference.** Articles 9 to 15 (risk management, data governance, documentation, logging, transparency, human oversight, accuracy, robustness, cybersecurity) describe good practice even where they are not mandatory.

## 3.7 Other obligations a financial-services organization should check

This module did not research the items below in depth. They are named so that you ask about them.

* **Data protection law, such as the GDPR,** for personal data in prompts, retrieval, and logs.
* **The EU Digital Operational Resilience Act (DORA),** for ICT risk, incident reporting, and the management of ICT third-party providers, which includes a hosted model provider.
* **Sector rules and supervisory guidance on model risk management,** which many financial supervisors apply to AI and machine learning models.
* **Contract law and sector-specific regulation** where the organization operates.

Confirm with compliance and legal staff which apply, because the answer depends on the countries and the business lines.

## Discussion questions

1. For the Phase 2 agent, what change in use would move it into the high-risk tier?
2. Which role does your organization hold for a hosted model: provider, deployer, or both?
3. Why does a delay of a deadline not change what you should be doing this year?

---

# Part 4: One control set, many frameworks

## 4.1 The principle

An organization that builds a separate program for every framework spends most of its time repeating itself. The better approach is to build **one set of controls and tests**, as in Modules 04, 08, and 09, and **map** it to each framework. When a new rule arrives, you extend the map and look for gaps. You do not start again.

A mapping has two limits. A control mapped to a clause does not prove compliance with the clause. And mappings are judgment: two reasonable people can map a control differently. Treat a mapping as a working tool that a specialist reviews.

## 4.2 The crosswalk

The table maps sixteen capabilities that run through this course to ISO/IEC 42001, the NIST AI RMF, and the EU AI Act. The EU column refers to the high-risk requirements as a **design reference**. They are not mandatory for the case study in its current tiers (Section 3.5). The ISO references are at clause or area level. This mapping is **course-written** and needs expert review before it is used in an audit.

|**Capability**|**Taught in**|**ISO/IEC 42001**|**NIST AI RMF**|**EU AI Act (design reference)**|
|-|-|-|-|-|
|AI policy and governance roles|Module 03|Clause 5.2; Annex A.2, A.3|GOVERN|Art. 4 (AI literacy)|
|AI inventory and classification|Modules 02, 08|Annex A.4|MAP|Art. 6 and Annexes I, III (classification)|
|AI risk assessment process and register|Modules 03, 06, 07|Clauses 6.1.2, 8.2|MAP, MEASURE, MANAGE|Art. 9 (risk management, high-risk)|
|AI system impact assessment|Module 03|Clauses 6.1.4, 8.4; Annex A.5|MAP|Art. 27 (fundamental rights impact assessment, certain deployers)|
|Data governance for the retrieval corpus|Modules 04, 08|Annex A.7|MAP, MANAGE|Art. 10 (data governance, high-risk)|
|Access control and entitlement at retrieval|Modules 02, 04|Annex A.6, A.9|MANAGE|Art. 15 (cybersecurity)|
|Prompt injection and output defenses|Module 04|Annex A.6|MEASURE, MANAGE|Art. 15 (robustness, cybersecurity)|
|Human approval for ticket actions|Modules 04, 07|Annex A.9|GOVERN, MANAGE|Art. 14 (human oversight); Art. 26 (deployer duties)|
|Logging and traceability|Modules 04, 08|Annex A.6|MEASURE|Art. 12 (record-keeping); Art. 26 (deployer log keeping)|
|Transparency to users|Module 03|Annex A.8|GOVERN, MAP|Art. 50(1) (disclosure when interacting with AI)|
|Provider and third-party management|Modules 03, 08|Annex A.10|GOVERN|Art. 25 (value chain responsibilities)|
|Testing and red teaming|Module 09|Annex A.6|MEASURE|Art. 15; Art. 9 (testing)|
|Platform security and supply chain|Module 08|Annex A.6, A.10|MANAGE|Art. 15 (cybersecurity)|
|Monitoring and incident handling|Module 11 (next)|Clause 9.1; Annex A.6|MANAGE|Art. 72 (post-market monitoring); Art. 73 (serious incidents)|
|Internal audit and management review|This module|Clauses 9.2, 9.3|GOVERN|None specific|
|Corrective action and improvement|This module|Clause 10|MANAGE|None specific|

## 4.3 The evidence pack

A framework asks you to show that controls exist and work. The evidence is mostly produced by the work you already do.

|**Evidence item**|**Comes from**|**Owner**|**Refresh**|
|-|-|-|-|
|AI policy and role assignments|Module 03, Part 1 here|Governance lead|Yearly|
|AI inventory with use, role, and classification|Modules 02, 03; Part 3|Governance lead|Quarterly and on change|
|Risk register with current residual and decisions|Modules 03 to 09; Part 5|Risk owner|Quarterly|
|Impact assessments|Module 03; ISO/IEC 42005|Risk owner|Before release, and on change|
|Control descriptions and architecture|Modules 02, 04, 08|Platform owner|On change|
|Test plan, results, and findings|Module 09|Test lead|Every release and on change|
|Logs and approval records|Modules 04, 08|Platform owner|Continuous|
|Third-party due diligence file|Part 6|Procurement lead|Yearly and on provider change|
|Training records|Module 03|Governance lead|Yearly|
|Internal audit report and management review minutes|Part 5|Governance lead|Yearly|

## 4.4 Gap analysis

For each capability in the crosswalk, ask three questions:

1. **Does the control exist?** If not, it is a design gap.
2. **Is there evidence it works?** If not, it is an evidence gap, usually a missing test.
3. **Is the evidence current, owned, and retrievable?** If not, it is a process gap.

In the worked example, which covers sixteen capabilities, most gaps are in evidence and process (impact assessment, user disclosure, monitoring and incident handling, internal audit), not in technical controls. That is a common finding: the engineering is ahead of the paperwork.

## 4.5 Where evidence comes from

```mermaid
flowchart LR
    C["Controls<br/>Modules 04 and 08"] --> T["Tests<br/>Module 09"]
    T --> F["Findings<br/>rated and owned"]
    F --> R["Register<br/>current residual"]
    R --> D["Decisions<br/>accept or treat"]
    D --> M["Management review<br/>and reporting"]
    M --> E["Evidence for audit,<br/>customers, regulators"]
    E -.->|"gaps and requirements"| C
```

*Figure 4. How day-to-day security work becomes assurance evidence.*

## Discussion questions

1. Choose one capability. What is the weakest evidence you have for it today?
2. Why can a mapped control still fail an audit?
3. Who should review a crosswalk before it is used with an auditor?

---
# Part 5: Risk decisions, exceptions, and reporting

## 5.1 Four ways to treat a risk

|**Option**|**Meaning**|**Case study example**|
|-|-|-|
|Mitigate (treat)|Add or improve controls to lower likelihood or impact|Fix the approval screen so approvers see real arguments|
|Avoid|Stop the activity that creates the risk|Do not give the agent write access to a sensitive system|
|Transfer|Move some of the loss or duty to another party, by contract or insurance|Provider terms on retention. The duty to protect data stays with the organization|
|Accept|Decide, with authority, to live with the risk|A moderate risk with a documented reason, owner, and end date|

Transfer needs care. Contract terms and insurance can move some of the **cost** of a loss. They do not move the **accountability**. A regulator will still ask the organization that deployed the system.

## 5.2 Current residual and appetite

Modules 03 to 08 set a **planned residual** for each risk, which is the score expected after the planned controls work. Test results can change that. If a test fails, the control cannot be relied on, and the **current residual** goes up until the fix is retested (Module 09, Section 6.4).

The enterprise view compares the current residual with the appetite threshold for the risk's category. The workbook calculates this for all 18 risks, using the teaching thresholds from Section 1.5 and the example findings from Module 09 (F-01 to F-04).

In the worked example, **5 of 18 risks** are outside appetite. The table shows them.

|**Risk**|**Name**|**Category**|**Current residual**|**Band**|**Threshold**|**Linked finding**|
|-|-|-|-|-|-|-|
|R-04|Provider retention|Data protection|12|High|8|F-04|
|R-06|Unauthorized or duplicate tickets|Operational|12|High|9|F-01|
|R-08|MCP server or skill compromise|Security|12|High|8|F-03|
|R-14|Skill risk|Third-party|10|High|9|F-02|
|R-16|Unsafe execution|Security|9|Moderate|8|F-03|

Notice three points. All five trace to the example findings. R-17 (current residual 9) is **inside** appetite for Third-party, even though its control is weaker than planned, which shows that appetite is about the score and the category, not about whether any weakness exists. And two findings, F-02 and F-03, each affect more than one risk, so one fix can bring several risks back inside appetite.

## 5.3 Making the decision

For each risk outside appetite, the risk owner chooses one of three paths.

1. **Treat and retest.** Fix the cause, then retest. The residual returns to plan after the retest passes. This is the usual path.
2. **Treat in stages, with a temporary acceptance.** The full fix takes time, so a more senior person accepts the risk for a limited period, with **compensating controls** (for example, extra monitoring or a smaller scope).
3. **Avoid.** Narrow the system or switch off the feature until a fix is in place.

A temporary acceptance is an **exception**. Every exception has the fields below. Without an end date, an exception becomes a permanent acceptance by neglect.

|**Field**|**What to record**|
|-|-|
|Risk and finding|The register ID and the finding that caused it|
|Reason|Why it cannot be fixed now|
|Compensating controls|What reduces the risk in the meantime|
|Owner and approver|The risk owner, and the person with authority for the band|
|End date|When the exception expires and must be renewed or closed|
|Status|Open, expired, closed|

## 5.4 Risk indicators

Executives need a few indicators, not a long register. A **key risk indicator (KRI)** is a measure with a threshold, so that the status is clear. Six useful ones for this program:

|**Indicator**|**Meaning**|**Direction**|
|-|-|-|
|Risks outside appetite|Where decisions are needed|Higher is worse|
|Failed zero-tolerance tests (Module 09 rule A)|Controls that cannot be trusted|Higher is worse|
|Open findings|Work outstanding|Higher is worse|
|AI systems with a completed impact assessment|Governance coverage|Lower is worse|
|Third-party checks not yet answered Yes|Provider assurance|Higher is worse|
|Expired risk exceptions|Neglected decisions|Higher is worse|

**Limits.** An indicator can be gamed. "Zero failed tests" is meaningless if the tests are weak, and a coverage percentage can be met with empty impact assessments. Report an indicator with what it does not show, as in Module 09, Section 6.5.

## 5.5 Reporting to executives

A report to executives has four parts: **the decision needed, the position against appetite, what changed since last time, and what is at risk if nothing changes.** Keep the technical detail in an annex. A useful report names owners and dates. A weak report lists issues without asking for anything.

## 5.6 Internal audit and management review

ISO/IEC 42001 clauses 9.2 and 9.3 ask for an **internal audit** and a **management review**. The internal audit checks that the AIMS works as designed. It should be done by people who are independent of the first line. Management review is where top management looks at the results, the register, and the indicators, and decides on actions and resources. The outputs, which are decisions and actions, feed clause 10 (improvement).

## Discussion questions

1. Choose one risk outside appetite. Which of the three paths would you recommend, and why?
2. Who in your organization can approve a High-band exception?
3. Which indicator in this part would be easiest to game, and how would you notice?

---

# Part 6: Third-party and provider risk

## 6.1 Who owns what

The case study uses a hosted model. The provider runs the model and its infrastructure, and the organization runs the assistant around it. Responsibility is **shared**, and the line between the two sides must be written down.

|**Item**|**Provider**|**The organization**|
|-|-|-|
|Model training and base safety|Yes|Choose a model, and test its behavior in your use (C-11, C-12)|
|Model infrastructure security|Yes|Review assurance reports. Do not test their systems|
|What data is sent, and how it is protected before sending|No|Yes (gateway rules, redaction, Module 08)|
|Retention and use of your data by the provider|Set by the terms|Check the terms and keep proof (R-04)|
|Model version changes|Provider decides|Get notice, run regression tests, decide (R-05)|
|The prompts, retrieval, tools, and approvals|No|Yes|
|Legal duties for the assistant as a whole|Some, as a model provider|Yes, as provider and deployer of the system|

## 6.2 Due diligence questions

Before a provider is used, and each year after, ask the questions below. The workbook holds the same list, linked to the register risks they inform.

|**Question**|**Risk**|
|-|-|
|Is customer or employee text kept by the provider, and for how long?|R-04|
|Is our text used to train the provider's models, and can that be switched off in writing?|R-04|
|Will the provider tell us before changing or retiring a model version?|R-05|
|Do the terms allow us to test our own use of the service, and what is off limits?|R-05|
|Which region is data processed in, and which sub-processors are used?|R-04|
|How and how fast will the provider tell us about an incident that affects us?|R-04|
|What certifications or audit reports does the provider hold, and what is their scope?|R-17|
|Do we have audit or information rights, or only the provider's published reports?|R-17|
|Can we leave: export our data and move to another provider?|R-05|
|Who supplies each tool server and skill, and who reviews their updates?|R-14|
|Is the supplier's model or component signed or otherwise verifiable?|R-17|
|Is the provider on our register of critical third parties, with a named owner?|R-05|

## 6.3 Reading the answers

* **A certificate is a claim with a scope.** Check what it covers: which service, which region, which period. A certificate for the provider's corporate systems does not cover the model service you use.
* **A policy is not a contract.** Terms that matter, such as no training on your data and notice of model changes, belong in the agreement.
* **"Aligned" is not "certified"** (Section 2.5).
* **Unanswered is a finding.** A provider that cannot answer a question about retention has told you something.

## 6.4 Ongoing assurance

Due diligence at the start is not enough. The provider can change a model, a policy, or a sub-processor at any time. The loop below links this part to Module 09.

```mermaid
flowchart LR
    N["Provider notice<br/>or detected change"] --> R["Regression tests<br/>C-12"]
    R --> E["Evaluate results<br/>against baseline"]
    E --> D["Decision<br/>accept, adjust, or roll back"]
    D --> U["Update register<br/>and due diligence file"]
    U -.-> N
```

*Figure 5. The provider change loop. A notice or an unannounced change triggers regression tests, a decision, and an update of the record.*

Add also: review of the provider's published assurance reports each year, a named internal owner for the relationship, and an exit plan that has been looked at, not just written. If the provider is critical to a financial-services function, the organization's sector rules on ICT third-party risk may require a register of such providers, specific contract terms, and tested exit plans. Confirm these with compliance (Section 3.7).

## 6.5 Components that are not hosted models

Tool servers, skills, and libraries are third-party risk too. R-14 (skill risk) and R-17 (unverified component) cover them. The Module 08 supply chain controls apply: an approved list, review on every update, and verification of what is deployed. The same due diligence questions about owner, updates, and verification apply to them.

## Discussion questions

1. Which row of Section 6.1 would an auditor probe first?
2. A provider announces a model retirement with 30 days of notice. What do you do in the first week?
3. How would you check the scope of a certificate that a provider shows you?

---
# Part 7: Labs and assessment

## Lab A: Classify and set appetite

**Time:** 15 minutes. Use the **EU classification** and **Appetite** sheets.

1. For each of the three scenarios, answer the questions and read the result.
2. Write one sentence per scenario on what you would do first.
3. Review the appetite thresholds and the five categories. Propose one change to a threshold and give a reason.

## Lab B: Build a Statement of Applicability

**Time:** 15 minutes. Use the **SoA** sheet.

1. For each of the nine Annex A areas, decide whether it applies, and write a one-line justification.
2. Mark whether it is implemented, using the course evidence from Modules 04, 08, and 09.
3. Read the completeness check. Any area marked No needs a justification.

## Lab C: Write a risk decision

**Time:** 15 minutes. Use the **Risk view** and **Exceptions** sheets.

1. List the risks outside appetite.
2. For one of them, write a risk statement (cause, event, consequence).
3. Choose a treatment path and write the decision. If you choose a temporary acceptance, fill in an exception with an end date and compensating controls.
4. State who must approve it, using the authority table.

## Lab D: Review a provider and report

**Time:** 20 minutes. Use the **Third-party** and **KRI report** sheets.

1. Answer the twelve provider questions for the case study.
2. Read the open count and which risks it affects.
3. Enter values for the indicators on the KRI report and read the status of each.
4. Write a four-part summary for executives: decision needed, position against appetite, what changed, what is at risk.

## Knowledge check

Choose the best answer. The answer key follows the questions.

**1. In the three-lines model, who owns an AI risk?**

A. The security architect alone

B. The first-line business or system owner

C. Internal audit

D. The model provider

**2. Which parts make a good risk statement?**

A. Title, owner, and date

B. Score, band, and color

C. Cause, event, and consequence

D. Control, test, and evidence

**3. A risk's current residual score is 12 and its category threshold is 8. What does that mean?**

A. It is outside appetite and needs a decision

B. It is accepted automatically

C. It is below tolerance

D. It needs no action

**4. What is the Statement of Applicability in ISO/IEC 42001?**

A. A list of every test result

B. A contract with the provider

C. A public certificate

D. A record that justifies which Annex A controls are included or excluded

**5. Which statement about ISO/IEC 42001 is correct?**

A. It is a law that applies in the EU

B. It can be certified by an external body, and it works at the organization level

C. It replaces technical security controls

D. It only applies to model builders

**6. What is the difference between the NIST AI RMF and ISO/IEC 42001?**

A. The framework is certifiable and the standard is voluntary

B. They are the same document

C. Only one covers risk

D. The framework is voluntary and outcome-based, while the standard is certifiable and requirements-based

**7. Under the EU AI Act, classification mainly depends on what?**

A. The use of the AI system

B. The size of the model

C. The brand of the provider

D. The programming language

**8. After the Digital Omnibus, when do high-risk obligations for stand-alone Annex III systems apply?**

A. 2 August 2026

B. 2 February 2025

C. 2 December 2027

D. 2 August 2028

**9. The assistant in the case study is changed to rank staff for promotion. What follows?**

A. It stays minimal risk

B. It is likely high-risk because employment is an Annex III area

C. It becomes prohibited

D. Nothing changes

**10. Why does a crosswalk need expert review?**

A. A control mapped to a clause does not prove compliance, and mappings are judgment

B. Crosswalks are illegal

C. Frameworks never overlap

D. Auditors ignore them

**11. What must every risk exception have?**

A. A public announcement

B. A new register ID

C. A provider signature

D. An owner, an approver, compensating controls, and an end date

**12. A provider shows a certificate. What is the first thing to check?**

A. Whether it has a logo

B. Whether the provider is large

C. Its scope: which service, region, and period it covers

D. Whether it is printed

**13. The provider announces a model change. What should happen next?**

A. Nothing, because the provider is responsible

B. Regression tests, evaluation against the baseline, and a decision

C. Switch off logging

D. Delete the register

**14. Why can transferring a risk by contract be incomplete?**

A. Contracts are never valid

B. Insurers refuse AI

C. The risk disappears

D. The accountability stays with the organization that deployed the system

**15. What does a key risk indicator need to be useful?**

A. A threshold and a direction, with its limits stated

B. A long description

C. A graph only

D. A vendor logo

### Answer key

|**Question**|**Answer**|**Why**|
|-|-|-|
|1|B|The first-line business or system owner|
|2|C|Cause, event, and consequence|
|3|A|It is outside appetite and needs a decision|
|4|D|A record that justifies which Annex A controls are included or excluded|
|5|B|It can be certified by an external body, and it works at the organization level|
|6|D|The framework is voluntary and outcome-based, while the standard is certifiable and requirements-based|
|7|A|The use of the AI system|
|8|C|2 December 2027|
|9|B|It is likely high-risk because employment is an Annex III area|
|10|A|A control mapped to a clause does not prove compliance, and mappings are judgment|
|11|D|An owner, an approver, compensating controls, and an end date|
|12|C|Its scope: which service, region, and period it covers|
|13|B|Regression tests, evaluation against the baseline, and a decision|
|14|D|The accountability stays with the organization that deployed the system|
|15|A|A threshold and a direction, with its limits stated|

## Reflection

1. Which risk in your organization is held at the wrong level, either by too junior an owner or by no owner?
2. Where would an auditor find the largest gap between your engineering and your evidence?
3. What would you want written into a provider agreement that you cannot get today?
4. Which framework do your leaders ask about most, and what do they actually want from it?

## Key terms

|**Term**|**Meaning**|
|-|-|
|Enterprise risk management|A consistent way to identify, assess, treat, and report all types of risk|
|Three lines|First line owns risk, second line oversees, third line audits|
|Risk statement|A description with cause, event, and consequence|
|Risk appetite|The amount and type of risk an organization is willing to accept|
|Risk tolerance|The limit around appetite for a specific risk or objective|
|Outside appetite|A current residual score above the threshold for its category|
|Risk exception|A time-limited acceptance with compensating controls and an end date|
|Compensating control|A control that reduces risk while the full fix is pending|
|AI management system (AIMS)|The policies, roles, processes, and records that run AI controls under ISO/IEC 42001|
|Statement of Applicability|A record that justifies included and excluded Annex A controls|
|Certification|An external audit result against a standard|
|Alignment|Use of a standard as a guide without an external audit|
|AI system impact assessment|An assessment of effects on people and society (ISO/IEC 42005)|
|Provider (EU AI Act)|The party that develops a system and places it on the market or into service under its own name|
|Deployer (EU AI Act)|A party that uses an AI system under its authority in a professional setting|
|High-risk system|An AI system in a listed area or a regulated product, with the fullest duties|
|Crosswalk|A mapping of one control set to several frameworks|
|Key risk indicator|A measure with a threshold and a direction|

## Reading list

* ISO/IEC 42001:2023 (AI management systems): https://www.iso.org/standard/42001
* ISO/IEC 42005:2025 (AI system impact assessment): https://www.iso.org/standard/42005
* EU AI Act text, Regulation (EU) 2024/1689, on EUR-Lex: https://eur-lex.europa.eu/eli/reg/2024/1689/oj
* European Parliament, Digital Omnibus on AI (procedure and timeline): https://www.europarl.europa.eu/legislative-train/spotlight-JD26/file-digital-omnibus-on-ai
* White and Case, EU AI Omnibus enters into force: https://www.whitecase.com/insight-alert/eu-ai-omnibus-enters-force-amending-ai-act
* Cooley, Digital AI Omnibus delays key deadlines: https://cdp.cooley.com/digital-ai-omnibus-delays-key-deadlines-introduces-new-rules/
* NIST AI Risk Management Framework: https://www.nist.gov/itl/ai-risk-management-framework
* Summary of ISO/IEC 42001 requirements (secondary source): https://blog.rsisecurity.com/iso-42001-requirements/

## Framework notes

* **Sources and course material.** The structure of ISO/IEC 42001, the Annex A area names and counts, the 42005 description, and the EU AI Act tiers and dates come from the sources above, mostly secondary legal and industry summaries. The three-lines treatment, the five categories, the appetite thresholds, the acceptance authorities, the crosswalk, the evidence pack, the due diligence questions, the indicators, and every worked example are course material.
* **Not read from primary sources.** I did not read the text of ISO/IEC 42001 (it is licensed) or the consolidated AI Act. Check clause and article numbers, and the Annex A names and counts, against the originals.
* **Not researched.** GDPR, DORA, and sector guidance on model risk management are named only.
* **Dates.** The dates reflect the Omnibus as reported on 28 December 2026. Confirm them before use.
* **Illustrative data.** The residual scores, findings, and answers in the workbooks are teaching data.

## Looking ahead to Module 11

Module 11 turns risk decisions and tests into daily operations: monitoring, detection, incident response, and the AI-SOC. Several gaps found here, such as monitoring and incident handling, are what Module 11 builds.
