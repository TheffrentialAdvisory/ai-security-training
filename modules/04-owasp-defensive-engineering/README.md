# Module 04: OWASP GenAI Security Risks and Defensive Engineering

Part of [AI Security Architecture, Threat Modeling and Enterprise Risk Management](../../README.md).

## What this module covers

Module 02 gave you the architecture of the AI system: components, data flows, trust zones, and trust boundaries. Module 03 gave you the governance structure: inventory, risk register, tiers, and approval gates. Module 04 answers the next question: **what can go wrong inside the application layer, and which engineering controls prevent, detect, and contain it?**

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

## Files

|File|What it is|
|-|-|
|[student-workbook.md](student-workbook.md)|The module text: concepts, worked examples, exercises, and key terms. Read this first|
|[student-workbook.xlsx](student-workbook.xlsx)|The Excel workbook for the exercises. Fill in the yellow cells. Grey cells are formulas|

## How to work through it

1. Read the workbook (`.md`) from the top. GitHub shows the diagrams in the page.
2. Open the Excel file and complete the exercises as you reach them.
3. The program is self-paced, so take the time you need.

## Before and after

- **Before:** [Module 03: NIST AI RMF and Enterprise AI Governance](../03-nist-ai-rmf-governance/)
- **Next:** [Module 05: MITRE ATLAS and Adversarial AI Threat Intelligence](../05-mitre-atlas/)

## Video

The video for this module is coming soon.

## License

This module is licensed under CC BY-NC 4.0. See the [license and notices](../../NOTICE.md).
