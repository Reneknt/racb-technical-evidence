# RACB Postmaker

> **Self-hosted editorial automation with explicit approval, scheduled publishing, and a controlled LinkedIn integration.**

| Attribute | Verified status |
|---|---|
| Evidence level | **Verified Implementation + Bounded Live Validation + Independent Offline Re-audit** |
| Maturity | **Phase 3A Closed — Personal-Profile Text Publishing Validated** |
| Implementation repository | Private |
| Primary capability | Automation & Integration |
| Verification dates | 2026-09-26 (live publication) and 2026-09-29 (offline re-audit closure) |

## Overview

RACB Postmaker organizes LinkedIn editorial work from draft preparation through approval, scheduling, and publication. Its web interface manages editorial series, topics, schedules, approval modes, and dry runs. [RACB Content Platform](racb-content-platform.md) is a separate n8n-based project on standby.

## Architecture and publishing controls

| Area | Implemented capability |
|---|---|
| Application | Python and FastAPI with a server-rendered web interface, deployed through Docker Compose |
| Operational state | PostgreSQL with SQLAlchemy and Alembic for editorial settings, connection state, drafts, and publication history |
| Editorial workflow | Series and topics, draft generation and review, manual and automatic approval modes, scheduling, and dry runs |
| LinkedIn integration | Official APIs for OAuth, OpenID Connect identity, connection validation, and text publication through the Posts API |
| Publication authority | Manual publication requires single-use confirmation for the selected draft and destination. Scheduled publication requires explicit opt-in and a validated connection. |
| Concurrency and recovery | A publication lease prevents connection changes during a send. Ambiguous outcomes are recorded for reconciliation. |

## Validation evidence

- **2026-09-26 — Bounded live validation.** The Phase 3A validation record documents one operator-run text publication to a personal profile through the official LinkedIn API. OAuth and connection validation succeeded in the deployed application. The application recorded the publication and its remote identifier. The operator opened the post on LinkedIn and confirmed the result.
- **2026-09-29 — Independent offline re-audit.** The closure re-audit passed and Phase 3A closed. Offline checks covered confirmation, connection status, authorization scope and expiry, and publication concurrency. The re-audit exercised the software controls using test environments. The September 26 operator record is the evidence for the live publication.

## Deliberate boundaries

The live check covers one text-only personal-profile publication. Live organization publishing, images, documents, carousels, recurring unattended operation, and real AI-provider validation remain outside the Phase 3A evidence.

## Evidence provenance and disclosure

The private Phase 3A working record supports the live validation and closure. The implementation README and package metadata support the architecture and capabilities. The public case summarizes those records and omits account details, publication content, credentials, and remote identifiers.

---

**Rene Canete / RACBCONSULTING**\
Technical Evidence Center
