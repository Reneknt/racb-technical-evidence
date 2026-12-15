# RACB Homelab

> **A version-controlled infrastructure platform for containerized services, secure service publication, host observability, and governed AI execution tooling.**

| Attribute | Verified status |
|---|---|
| Evidence level | **Verified Implementation + Runtime Correlation + Documentation Governance** |
| Historical evidence snapshot | **Closed — 2026-10-10** |
| Infrastructure audit cutoff | **2026-12-13** (private inventory updated 2026-12-14) |
| Implementation repository | Private |
| Historical audited checkpoint | `7234544` |
| Maturity | **Validated Infrastructure Platform** |
| Portfolio role | Strong Supporting Project |
| Primary capability | Infrastructure & Operations |
| Secondary capability | AI Operations & Governance |
| Physical estate | Four independent hosts |
| Primary node at the December cutoff | RAEN-01 |
| Infrastructure model | Docker Compose + selected governed native host tooling |

## Overview

RACB Homelab is the foundational RACBCONSULTING infrastructure platform used to develop, validate, operate, and document infrastructure for internal systems, automation workloads, AI tooling, and technical experiments.

At the December cutoff, **RAEN-01** still hosted central infrastructure, production workloads, agent tooling, and observability. The operator confirmed that all four physical hosts were operational. The audit directly inspected the primary host and the intended production host.

The project is managed as a version-controlled infrastructure system rather than as an undocumented server build. Docker Compose definitions, architecture decisions, operational runbooks, host-level tooling configuration, security policy sources, and recovery guidance are maintained in Git alongside the platform documentation.

The implementation repository remains private. This page publishes sanitized architectural and runtime evidence while intentionally excluding credentials, private addressing, internal routing details, usernames, filesystem paths, tunnel identifiers, and other operationally sensitive information.

### Runtime infrastructure evidence

![RACB Homelab container runtime](../evidence/homelab/Infrastructure%20-%20Containers.png)

*Historical Portainer evidence from the October snapshot showing infrastructure services and co-located RACB workloads on the primary node.*

## The problem

A homelab can become difficult to trust when the running machine becomes the only source of truth.

Typical failure modes include:

- services configured manually with no recoverable definition;
- undocumented network exposure;
- runtime data mixed with source configuration;
- infrastructure drift between documentation and the live host;
- operational tools installed outside governance;
- weak evidence of what is actually running;
- security or hardening claims that are assumed rather than verified;
- historical validation being confused with current runtime state.

RACB Homelab was designed around a different operating principle:

**Infrastructure state, architectural intent, operational evidence, and documentation must remain distinguishable and traceable.**

## Platform architecture

The four hosts run independently. The diagram uses functional roles and shows the December inventory, including the roles that were still planned.

```mermaid
flowchart TD
    O[Authorized Operator] --> P[Primary Infrastructure Host]
    P --> C[Core Container Services]
    P --> W[Co-located Production Workloads]
    P --> M[Netdata and Uptime Kuma]
    P --> A[Native Agent Tooling]
    A --> T[Claude Code, Codex CLI and Paseo]
    A --> H[Hermes Gateway]
    G[Version-Controlled Infrastructure] --> P
    G --> D[ADRs, Runbooks and Service Definitions]
    L[Local Inference Host] --> I[Ollama CPU Setup Observed December 1]
    R[Linux Host] -.-> F[Planned Production Migration]
    S[Fourth Physical Host] -.-> N[Planned Central Observability]
```

| Host role | Evidence at the December cutoff |
|---|---|
| Primary infrastructure | Directly inspected. Central services, co-located production workloads, agent tooling, and existing observability remained here. |
| Local inference | December 1 terminal evidence records a CPU-backed Ollama setup, persistent storage, and a successful local API check. The operator confirmed initial testing. Current runtime, models, and performance remained unverified on December 13. |
| Intended production host | Direct inspection confirmed an operational Linux host. Docker was not detected and the production migration remained pending. |
| Intended observability host | The operator confirmed the host was operational. Direct inspection and implementation of central observability remained pending. |

Storage upgrades for the primary and local inference hosts were acquired and remained pending installation.

## Infrastructure-as-code operating model

The private repository represents the platform through several complementary artifact types:

- Docker Compose definitions for implemented containerized services;
- Architecture Decision Records for significant architectural choices;
- operational runbooks and infrastructure standards;
- version-controlled `systemd` definitions for selected native tooling;
- AppArmor policy source associated with host-level sandboxing work;
- documentation for installation, validation, recovery, and known limitations.

The runtime-data ADR calls for keeping persistent data physically separate from source configuration. The audit found that the n8n data mount sits inside the working tree in a Git-ignored location, with no tracked files observed there. That layout differs from the ADR and remains pending review.

This structure supports a practical rule:

**Git records the intended infrastructure state; runtime observation verifies whether the host actually matches that intent.**

### Remote infrastructure administration

![RACB Homelab remote infrastructure workspace](../evidence/homelab/VS%20Code%20conectado%20a%20RAEN-01.png)

*Historical VS Code Remote SSH evidence from the October snapshot showing the version-controlled workspace, architecture decisions, Compose definitions, documentation, and host tooling definitions.*

## Implemented infrastructure surface

The audited repository contains real definitions for the core platform services below:

| Infrastructure area | Verified implementation evidence |
|---|---|
| Container runtime | Docker Engine / Docker Compose |
| Reverse proxy | Traefik |
| Secure external publication | Cloudflare Tunnel |
| Identity and access | Authentik |
| DNS | Technitium DNS |
| Container operations | Portainer |
| Availability monitoring | Uptime Kuma |
| Workflow automation | n8n |
| Host observability | Netdata |
| Host AI execution tooling | Claude Code, Codex CLI, Paseo |

The repository also contains placeholder directories for future infrastructure components. Those placeholders are not presented here as implemented services.

## Secure service publication

The documented external publication design uses a cloud tunnel and reverse proxy. The December audit confirmed that the tunnel container was running and exercised selected routes through the local proxy. External tunnel connectivity and access controls were outside those checks.

```mermaid
flowchart LR
    I[External Client] -.-> CF[Configured Cloud Access Layer]
    CF -.-> CT[Cloud Tunnel]
    CT -.-> TR[Local Reverse Proxy]
    L[Local Audit Checks] --> TR
    TR --> S[Selected Service Interfaces]
```

![RACB Homelab secure application publication](../evidence/homelab/Cloudflare%20Tunnel.png)

*Historical Cloudflare Tunnel evidence from the October snapshot showing the documented publication pattern.*

In December, the RACB Agent Factory control interface responded locally and through the local proxy. The RACB Connect container was healthy and answered a direct local HTTP request. Voice and Content database containers were healthy. The local Voice and Navigator routes returned HTTP `502` at the cutoff. Each result applies to the component and access path checked.

The audit also recorded project-specific container networks, selected direct host bindings, and DNS results that differed from the documented inventory. These observations remain pending review. External reachability and effective firewall rules were outside the verification scope.

## Host observability

At the December cutoff, native Netdata and containerized Uptime Kuma were running on the primary host and responded through local checks. Central observability remained planned for the fourth host.

![RACB Homelab host observability](../evidence/homelab/Host%20Observability.png)

*Historical Netdata evidence from the October snapshot showing host CPU, memory, load, thermal, process-state, and disk I/O telemetry.*

The verified architecture uses host-native observability because host health cannot be inferred reliably only from inside application containers or restricted agent sandboxes.

Netdata responded directly and through the local proxy. The runbook records a startup timing issue affecting one listener. Recovery after a controlled host reboot or Docker restart remained pending.

This distinction is operationally important:

**An agent's view of the host is evidence from that execution context, not automatically authoritative host-health telemetry.**

## Governed native AI execution tooling

RACB Homelab intentionally allows selected native host-level AI tooling where native execution is technically justified.

| Tool | December 13 observation |
|---|---|
| Claude Code and Codex CLI | Installed. Functional checks and integration through Paseo for the installed versions remained pending. |
| Paseo `0.16.2` | Local daemon managed by an active, enabled user service. The installed unit matched the version-controlled baseline. |
| [Hermes Gateway](https://github.com/NousResearch/hermes-agent) | Nous Research gateway installed, active, and enabled. Its sandbox container was stopped. General agent execution and formal adoption remained pending. |

Native tooling is covered by the same architecture decision and documentation process as containerized infrastructure. The canonical Paseo unit and the separate hardening candidate remain versioned.

### Current service-management boundary

The operator reported recovery of remote access on 2026-12-12 after a Paseo startup repair. The December 13 audit directly checked the local service and listener. Remote access, conversation history, and recovery after a full host reboot remained pending direct verification.

## Historical validation versus current runtime

The repository retains the August 2026 Paseo installation and upgrade from `0.2.5` to `0.3.0`, with the earlier mobile, remote-client, terminal-renderer, clipboard, and voice/dictation tests. Direct checks on 2026-09-12 confirmed daemon reachability and Claude/Codex availability through Paseo `0.7.2`. Those results apply to their original versions and test conditions. The October snapshot also records that the active daemon ran outside the installed user unit before the December repair.

## Documentation governance evidence

The historical reconciliation preserved in the October snapshot followed a Builder / independent Reviewer workflow:

```mermaid
flowchart LR
    B[Builder: documentation reconciliation] --> R1[Independent Reviewer]
    R1 -->|FAIL| C1[Correct recovery/version guidance]
    C1 --> R2[Independent Reviewer]
    R2 -->|FAIL| C2[Correct service-state claims]
    C2 --> R3[Independent Reviewer]
    R3 -->|PASS| G[Commit + Push]
```

The review sequence identified and corrected, among other issues:

- an unreproducible `@latest` recovery command;
- an invalid Bash placeholder in recovery guidance;
- wording that could imply the inactive `systemd --user` unit currently manages the live daemon;
- insufficient separation between current runtime observations and historical validation.

The final reviewed change passed `git diff --check`, remained documentation-only except for comment changes in a non-active candidate unit, and was committed after independent `PASS`.

The December documentation update recorded the four-host inventory, reconciled the overview and runbooks with the audit observations, and retained dated historical records. It distinguishes direct inspection, operator-confirmed observations, documented architectural deviations, and planned work.

## Architecture decision discipline

The repository contains a substantive ADR history covering platform decisions, including the controlled use of native host-level agent tooling.

The ADR model helps separate:

- what the platform currently does;
- why an architectural exception exists;
- what remains experimental or candidate-only;
- what must still be validated before being treated as operational truth.

A preserved hardened Paseo unit exists as a candidate artifact only. It is not presented as the active production configuration.

## Security-oriented design boundaries

The documented platform uses the following design practices:

- credentials and runtime secrets are excluded from Git;
- runtime-data separation is the documented standard, with the observed n8n exception tracked for review;
- the configured external publication path uses a tunnel and reverse proxy;
- host-level tooling requires explicit documentation and architectural justification;
- an AppArmor policy source exists for Codex sandbox-related work;
- security and sandbox validation gaps remain documented rather than converted into unsupported claims.

Effective AppArmor enforcement and full Codex sandbox validation remain pending.

## Repository governance evidence

A previous experimental orchestration branch was deliberately quarantined rather than merged after review identified blocking defects involving tool compatibility, a self-failing secret gate, and lifecycle behavior that did not match the intended contract.

That history demonstrates an important infrastructure-governance behavior:

**A substantial implementation is not accepted merely because it exists or has tests; failed architectural or operational review can keep it out of the mainline.**

The quarantined work is not presented as part of the active RACB Homelab platform.

## Verified technology profile

| Area | Implementation evidence |
|---|---|
| Host platform | Linux |
| Container platform | Docker Engine + Docker Compose |
| Reverse proxy | Traefik |
| Secure publication | Cloudflare Tunnel / access layer |
| Identity | Authentik |
| DNS | Technitium DNS |
| Operations | Portainer |
| Availability monitoring | Uptime Kuma |
| Host observability | Netdata |
| Automation | n8n |
| Agent tooling | Claude Code, Codex CLI, Paseo, Hermes Gateway |
| Local inference | Ollama |
| Native service management | systemd user/service definitions |
| Host policy source | AppArmor |
| Infrastructure source of truth | Git |
| Architecture governance | ADRs + runbooks + standards |

## Capabilities demonstrated

This project provides evidence of capability in:

- Linux infrastructure administration;
- Docker and Docker Compose platform engineering;
- reverse-proxy architecture;
- secure tunnel-based service publication;
- identity-aware infrastructure design;
- DNS and internal service architecture;
- host and service observability;
- infrastructure-as-code discipline;
- architecture decision records and operational runbooks;
- runtime-versus-documentation reconciliation;
- controlled integration of native AI tooling;
- technical evidence and validation governance;
- maintaining explicit boundaries between verified, historical, candidate, and unvalidated states.

## Deliberate boundaries

- The four independent hosts have no validated high-availability or disaster-recovery capability.
- Production migration, centralized observability, and storage upgrades remain planned.
- Full host-reboot recovery, sustained agent workloads, and concurrent execution remain unverified.
- Local service checks establish point-in-time observations. External access and end-to-end application flows require separate validation.
- Several future Compose directories remain placeholders. Co-located project services retain their own deployment and validation boundaries.

## Evidence classification

**VERIFIED IMPLEMENTATION** — repository structure, real Compose definitions, ADRs, runbooks, standards, systemd definitions, policy source, and infrastructure documentation are represented in the private repository.

**RUNTIME OBSERVATION** — direct checks on 2026-12-13 covered the primary infrastructure host and the intended production host. The remaining hosts are described from operator confirmation and, for local inference, earlier terminal evidence.

**DOCUMENTATION GOVERNANCE** — the October snapshot retains the independent review record. The December update records architecture, observed runtime, deviations, and pending work in the version-controlled inventory and supporting documentation.

**HISTORICAL VALIDATION** — the October checkpoint, original screenshots, and earlier tool validations retain their dates and version context.

**PLANNED CAPABILITY** — production migration, centralized observability, and storage upgrades remain pending.

## Disclosure boundary

The implementation repository is intentionally private. This Technical Evidence Center does not publish credentials, private IP addresses, internal DNS maps, usernames, local filesystem paths, tunnel/session identifiers, complete routing rules, private topology details, or sensitive runtime artifacts.

Architecture presented here is reconstructed and sanitized from verified repository and runtime evidence.

## Interested in this architecture?

RACB Homelab is an internal RACBCONSULTING infrastructure platform, not a public infrastructure template or open-source distribution.

Organizations working through infrastructure standardization, Docker-based internal platforms, secure service publication, AI development environments, observability, or infrastructure governance may contact RACBCONSULTING to discuss architecture, implementation, operational review, or modernization.

---

**Rene Canete / RACBCONSULTING**  
Technical Evidence Center
