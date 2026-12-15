# Architecture Evidence

The architectural explanations and diagrams are maintained alongside each project case study so that design choices can be read together with their implementation and validation boundaries.

## Architecture by system

| System | Architecture focus |
| --- | --- |
| [Agent Factory](../projects/racb-agent-factory.md#system-architecture) | Governed multi-agent delivery, review separation, deterministic Git gates and durable state |
| [n8n Workflow Factory](../projects/racb-n8n-workflow-factory.md) | Workflow artifact validation, compatibility and controlled automation |
| [OperatorOS](../projects/racb-operatoros.md) | Human-controlled operations cockpit with simulated dispatch at the validated checkpoint |
| [Homelab](../projects/homelab.md) | Four independent physical hosts, central services, local inference, and planned migrations |
| [Production VPS](../projects/racb-production-vps.md) | Production hosting, hardening and recovery validation |
| [RACBCONSULTING MVP](../projects/racbconsulting-mvp.md) | Assessment application, authorization and proposal workflow |
| [RACB Connect](../projects/racb-connect.md) | Static-first conversion gateway and handoff |
| [Turno](../projects/turno.md) | Multi-tenant scheduling and service boundaries |
| [RACB Voice Platform](../projects/racb-voice-platform.md) | Telephony ingress, realtime voice and deterministic authority |
| [RACB Content Platform](../projects/racb-content-platform.md) | Content workflows and publishing validation boundaries |
| [AgentConfig Auditor](../projects/agentconfig-auditor.md#extensible-architecture) | Deterministic preflight rule engine |
| [RACB Postmaker](../projects/racb-postmaker.md#architecture-and-publishing-controls) | Editorial workflow, publication state, and authorization controls |
| [RACB Logistics Operations Automation](../projects/racb-logistics-operations-automation.md#component-architecture-and-evidence) | Document intake, reconciliation, auditing, and bounded command dispatch |
| [RACB Interview Navigator](../projects/racb-interview-navigator.md#architecture-and-interaction) | Local evidence retrieval, contextual composition, and referenced answers |
| [RACB Operations Control Center (REOS)](../projects/racb-operations-control-center.md#architecture-and-controls) | Engineering governance, sprint state, event dispatch, and notifications |

The diagrams are explanatory representations, not exports of private production topology. They do not imply that all depicted components are deployed or production-validated. See each case for its specific maturity and evidence classification.

Sensitive host details, credentials, customer information and proprietary implementation remain outside this public repository.
