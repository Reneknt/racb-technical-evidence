# RACB Voice Platform (ANA)

> **Governed realtime voice and telephony platform engineering with durable operational state, deterministic authority boundaries and failure-aware release execution foundations.**

| Attribute | Current evidence status |
|---|---|
| Evidence level | **Repository-Documented Implementation + Bounded Slice Validation + Cutover Engineering** |
| Implementation repository | Private |
| Maturity | **Active Development — Cutover Bridge Implemented, Production Cutover Not Established** |
| Primary capability | AI & Agentic Systems |
| Secondary capability | AI Operations & Governance |
| Telephony ingress | Twilio webhooks and bidirectional Media Streams |
| Realtime adapter | OpenAI Realtime |
| Operational store | PostgreSQL |
| Deployment engineering | Immutable packaging, staging/preflight, cutover executor and VPS-local Docker bridge |
| Repository evidence snapshot | 2026-10-25 (no live runtime inspection) |
| Local runtime observation | 2026-12-13 (database health and local route check) |

## Overview

RACB Voice Platform, also known as ANA, is the operational foundation for a governed AI receptionist. It combines inbound telephony, realtime conversation, durable call state and human handoff with explicit controls on what automated components are permitted to do.

This is a **development-stage case study**, not a claim that the reviewed staged release has completed production cutover.

## The problem

A realtime voice agent can converse fluently without possessing the authority, durable state or operational safeguards needed to modify CRM records, schedule appointments or trigger customer-facing actions.

**Conversation capability ≠ authority to perform external business actions.**

## Architecture

```mermaid
flowchart LR
    CALL[Inbound Call] --> TW[Twilio Ingress]
    TW --> RT[Realtime Conversation Runtime]
    RT --> GW[Deterministic Capability Gateway]
    GW --> STATE[(PostgreSQL State / Events)]
    GW --> HANDOFF[Human Escalation / Handoff]
    GW -. Future Adapters .-> EXT[CRM / Scheduling / Notifications]
```

The dashed adapter path is **future integration scope**, not evidence of completed production business side effects.

## Documented implementation

The private repository documents:

- Twilio inbound webhook and authenticated bidirectional Media Streams ingress.
- Call/stream correlation, lifecycle state and aggregate media counters.
- Operational events, explicit state contracts and database-backed idempotency.
- Human escalation queue and handoff packet.
- Minimal authenticated Handoff Console scaffold.
- Provider-neutral realtime conversation runtime and OpenAI Realtime adapter.
- Deterministic capability/authority boundary that rejects unsupported actions.
- Immutable release packaging and runtime release identity.
- Staging/preflight and crash-safe cutover journal/lock foundations.
- Runtime-neutral prepare/mutation executor with release-identity checks, rollback sequencing, protected historical-container checks and fail-closed handling of ambiguous states.
- VPS-local Docker adapter and detached launcher bridge for prepare, execute and status, with dedicated tests and a deployment runbook. The bridge is repository-implemented; no VPS execution or production cutover is established by the reviewed status document.

## Validation evidence

The project README records validation for the operational foundation, telephony ingress and realtime voice slices, including a controlled live PSTN acceptance exercise.

That historical acceptance demonstrates a bounded realtime slice. It does **not** establish that the currently staged target release is production-deployed.

The repository's September 28 commit includes the VPS-local Docker adapter and detached launcher, along with dedicated tests and a runbook. Some committed documentation still refers to this bridge as *uncommitted*, reflecting an earlier working-tree snapshot. Its inclusion in Git does not demonstrate that the bridge was run on the VPS or that a production cutover occurred. No later cutover is asserted without release-specific evidence.

### December runtime observation

On 2026-12-13, the Voice PostgreSQL container was healthy in [Homelab](homelab.md#secure-service-publication). The local proxy returned HTTP `502` for the Voice application route. End-to-end application availability and cutover of the staged release remain unverified.

## Verified technology profile

| Area | Documented implementation |
|---|---|
| Telephony | Twilio inbound webhooks and Media Streams |
| Realtime conversation | Provider-neutral runtime + OpenAI Realtime adapter |
| Operational persistence | PostgreSQL |
| Call lifecycle | Durable state and operational events |
| Safety boundary | Deterministic capability/authority checks |
| Escalation | Human handoff queue and packet |
| Deployment | Release packaging, preflight, cutover executor, Docker adapter and detached launcher (deployment not established) |
| Source control | Git / private GitHub repository |

## Capabilities demonstrated

- Telephony and realtime voice integration engineering.
- State and idempotency design for event-driven systems.
- Separation of conversational inference from business-action authority.
- Human escalation and controlled handoff.
- Release identity, staged deployment, rollback-aware cutover execution design and VPS-local deployment adapter engineering.
- Bounded validation claims and explicit operational limits.

## Deliberate boundaries

This snapshot does **not** establish:

- Production cutover of the documented staged target or a completed end-to-end VPS cutover acceptance.
- Production-ready Twenty CRM, scheduling or n8n adapters.
- Full customer provisioning and deployment automation.
- Production-ready authentication and deployment of the Handoff Console.
- Persistent raw audio or full transcripts as a default behavior.

## Evidence classification

**REPOSITORY-DOCUMENTED IMPLEMENTATION** — the private repository contains the operational foundation, ingress, realtime runtime, deterministic gateway, cutover executor, VPS-local Docker adapter and detached launcher.

**BOUNDED SLICE VALIDATION** — historical records cover foundation, ingress and controlled live realtime telephony acceptance within their documented scope.

**RUNTIME OBSERVATION** — the December Homelab check recorded database container health and a failed local application route at the audit cutoff.

**ACTIVE DEVELOPMENT** — deployment adapter code exists, but production cutover of the staged release, business-system adapters and broader operational rollout are not represented as complete.

## Disclosure boundary

No credentials, private phone numbers, customer records, internal network details or proprietary implementation source are exposed in this public case.

## Interested in this architecture?

ANA is an internal RACBCONSULTING engineering platform under active development, not an open-source application release. The work demonstrates how realtime AI capability can be constrained by deterministic operational authority.

---

**Rene Canete / RACBCONSULTING**  
Technical Evidence Center
