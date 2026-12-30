# Module 08: AI Platform and Infrastructure Security Architecture

Part of [AI Security Architecture, Threat Modeling and Enterprise Risk Management](../../README.md).

## What this module covers

Module 07 followed threat chains across the seven MAESTRO layers and found where they are cheapest to break. This module designs the **platform controls** that break them. It covers the parts of the architecture that sit under and around the application: the AI gateway, the isolated runtime for tools, the supply chain for models and components, the compute and network layer, and the data pipelines that feed the system.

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

- **Before:** [Module 07: MAESTRO and Advanced AI Threat Modeling](../07-maestro-threat-modeling/)
- **Next:** [Module 09: AI Security Testing, Penetration Testing and Red Teaming](../09-security-testing-red-teaming/)

## Video

The video for this module is coming soon.

## License

This module is licensed under CC BY-NC 4.0. See the [license and notices](../../NOTICE.md).
