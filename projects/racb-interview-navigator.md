# RACB Interview Navigator

> **A tested prototype for retrieving interview evidence and drafting short answers with references to their sources.**

| Attribute | Verified status |
|---|---|
| Evidence level | **Verified Implementation + Synthetic and Offline Evaluation + Bounded Model Smoke Test** |
| Maturity | **Tested Prototype** |
| Implementation repository | Private |
| Primary capability | AI & Agentic Systems |
| Availability observation | 2026-12-13 (local route check) |

## Overview

RACB Interview Navigator helps an operator locate supporting material during an interview and review a concise answer alongside the relevant source passages. The original repository checkpoint documents a knowledge-card retrieval tool. A later local development checkpoint extends this with session documents, contextual composition, and a tablet-oriented browser interface.

## Architecture and interaction

| Area | Implemented capability |
|---|---|
| Evidence retrieval | Parse session documents, retrieve relevant passages locally, and select evidence for the question or its distinct parts. |
| Contextual assistance | Use the current question and a bounded set of relevant excerpts. Return source wording or indicate insufficient evidence when supported composition is unavailable. |
| Referenced answers | Present concise answer text with references to session passages. The interface lets the operator expand the passages for review. |
| Operator interface | Provide a tablet-oriented browser view, typed questions, and an implemented microphone and transcription path. |

## Validation evidence

- **2026-10-09 — Real-model smoke test with fictional material.** A five-scenario run exercised direct support, missing evidence, contradictory notes, multipart questions, and numeric claims. The offline review replayed recorded outputs and documented validator behavior. Human scoring of answer quality remained pending in the review record.
- **October 2026 — Offline development evaluation.** The local prototype records synthetic fixtures and controlled responses for passage selection, multipart answers, and rejection of unsupported claims. These checks cover the tested behaviors. Broader answer quality, latency, and end-to-end device acceptance remain unverified.
- **2026-12-13 — Availability observation.** The infrastructure audit recorded HTTP 502 on the local Navigator route. Current service availability and production operation remain unverified.

## Evidence provenance and disclosure

Evidence comes from the private retrieval checkpoint, the later local architecture and evaluation notes, and the dated infrastructure observation. The model test used fictional inputs. This case contains no interview recordings, transcripts, personal material, or private endpoints.

---

**Rene Canete / RACBCONSULTING**\
Technical Evidence Center
