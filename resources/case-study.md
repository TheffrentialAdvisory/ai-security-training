# The case study

Modules 02 to 11 use one running case study. Module 12 uses a different scenario, so that you can apply the methods to a new system.

## The system

A financial-services organization runs an **enterprise assistant** that answers employee questions about operating procedures.

- **Phase 1:** a read-only assistant that uses retrieval-augmented generation (RAG). It retrieves procedure documents and answers from them. It takes no actions.
- **Phase 2:** an **agent** that can create service tickets in the organization's ticketing system (ServiceNow in the scenario). It calls an MCP tool server, which calls the ticketing API. Approval by a human is required for designated actions.

Risk IDs such as R-01 to R-18 and the trust zones come from this case study, starting in Module 02 and Module 03. They are teaching material written for this course.

## The capstone scenario

Module 12 uses a **payment dispute assistant** for the same organization. Two agents handle each case: an intake agent that reads what the customer sends, and a resolution agent that can propose outcomes, including a provisional credit. The handoff between the agents is the focus. Module 12 starts with a short multi-agent primer.
