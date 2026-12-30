# AI Security Architecture, Threat Modeling and Enterprise Risk Management

A free, self-paced training program in 12 modules. It teaches you how to secure enterprise AI systems, from a read-only RAG assistant to AI agents that take actions, and ends with a capstone design that you defend to a panel.

**Author:** Olatunji Osunji | Theffrentials Advisory  
**Repository:** https://github.com/TheffrentialAdvisory/  
**License:** [CC BY-NC 4.0](LICENSE). See [NOTICE.md](NOTICE.md) for what it covers.

## Who it is for

Security architects, AI and ML practitioners, risk and compliance professionals, and technology leaders. The labs are paper-based, so you need no AI infrastructure to do them.

## What you will learn

- How enterprise AI systems are built, and where their trust boundaries are.
- How to use NIST AI RMF, the OWASP GenAI and Agentic risks, MITRE ATLAS, and MAESTRO to find and rank threats.
- How to design controls that still hold when the model is fooled.
- How to test, govern, and operate an AI system, including the regulatory side.
- How to design a two-agent system end to end, and defend the design.

The central ideas are **"The model generates. The application governs."** and **"Design for a model that will sometimes fail."**

## The modules

|#|Module|
|-|-|
|01|[Generative AI, LLM and Agentic AI Foundations](modules/01-genai-llm-agentic-foundations/)|
|02|[AI Security Architecture and Attack Surface Analysis](modules/02-security-architecture-attack-surface/)|
|03|[NIST AI RMF and Enterprise AI Governance](modules/03-nist-ai-rmf-governance/)|
|04|[OWASP GenAI Security Risks and Defensive Engineering](modules/04-owasp-defensive-engineering/)|
|05|[MITRE ATLAS and Adversarial AI Threat Intelligence](modules/05-mitre-atlas/)|
|06|[Threat Modeling Foundations for AI Security Architects](modules/06-threat-modeling-foundations/)|
|07|[MAESTRO and Advanced AI Threat Modeling](modules/07-maestro-threat-modeling/)|
|08|[AI Platform and Infrastructure Security Architecture](modules/08-platform-infrastructure-security/)|
|09|[AI Security Testing, Penetration Testing and Red Teaming](modules/09-security-testing-red-teaming/)|
|10|[Enterprise AI Risk Management and Regulatory Alignment](modules/10-risk-management-regulation/)|
|11|[Enterprise AI Security Operationalization and AI-SOC](modules/11-operations-ai-soc/)|
|12|[Enterprise AI Security Architecture Capstone](modules/12-capstone/)|

Each module folder has the same three files: a `README.md`, the `student-workbook.md` text, and the `student-workbook.xlsx` exercises.

## How to use this repository

1. Start with Module 01 and go in order. Each module builds on the one before.
2. Read the workbook text on GitHub, and download the Excel file to do the exercises.
3. Use the same case study throughout. See [resources/case-study.md](resources/case-study.md).
4. Finish with Module 12, the capstone.

Module videos are coming soon, one for each module.

## Repository layout

```
ai-security-training/
├── README.md
├── LICENSE
├── NOTICE.md
├── CHANGELOG.md
├── modules/
│   ├── 01-genai-llm-agentic-foundations/
│   │   ├── README.md
│   │   ├── student-workbook.md
│   │   └── student-workbook.xlsx
│   └── ... (modules 02 to 12 have the same layout)
└── resources/
    └── case-study.md
```

## License

This work is licensed under the [Creative Commons Attribution-NonCommercial 4.0 International License](https://creativecommons.org/licenses/by-nc/4.0/) (CC BY-NC 4.0). You may share and adapt it, with credit to the author, for non-commercial purposes. Read [NOTICE.md](NOTICE.md) for the attribution line, the use of the material for training your own staff, third-party frameworks, and the name and logo.
