# SmartNoma: Product, Design and AI Safety Case Study

> A sanitised case study of a private agricultural technology product. Production source code, private schemas, prompts, credentials, partner information and user data are not included.

SmartNoma is an offline-first agricultural advisory platform designed for farmers, extension workers, agronomists and programme administrators operating in real-world connectivity and trust constraints.

I serve as CTO and co-founder, with hands-on responsibility across product strategy, interaction design, system architecture and implementation.

## Important distinction

SmartNoma is a private product. It is **not** the public [`noma-ai`](https://github.com/Chimdi-joe/noma-ai) repository. That repository is a separate 2024 exploratory prototype and does not contain SmartNoma production source.

## Executive snapshot

| Dimension | Verified implementation evidence |
|---|---|
| Product role | CTO and co-founder; product, design, architecture and implementation ownership |
| Build window measured | 5 April–16 August 2026 |
| Product shape | Four-service platform with mobile and administrative experiences |
| Interface footprint | 67 mobile screens and 35 administrative pages |
| Service footprint | 24 API domains and 108 database migrations |
| Localisation | 1,116 English keys with Hausa parity at measurement time |
| Quality system | Approximately 2,000 automated tests across API, advisory and interface layers |
| Deployment boundary | Some advanced capabilities are built but gated pending field, partner, catalogue or external-service activation |

These are engineering and product-delivery measurements, not farmer-adoption or realised-impact claims.

## The product problem

Agricultural advice only becomes useful when it fits the decision a person needs to make, the evidence available for that decision and the conditions in which the product is used.

The core design challenge combined several constraints:

- Users may work with intermittent or unavailable connectivity.
- Advice can affect crops, income, chemical exposure and food security.
- English-only interfaces exclude important users and field contexts.
- Administrators and agronomists need traceability, review states and operational control.
- A technically generated answer is not automatically safe, grounded or ready for release.

## Product principles

1. **Design around decisions, not model output.** The interface should help a user understand what to do, why and what uncertainty remains.
2. **Treat offline behaviour as a product state.** Queued, syncing, conflicted and confirmed actions need clear interaction patterns.
3. **Keep advice inside an evidence boundary.** Generated content must remain connected to approved sources and deterministic safety rules.
4. **Use human review where consequences demand it.** Agronomist review is part of the product, not an exception outside it.
5. **Build administration as an operational product.** Content, review, notification, measurement and compliance workflows require deliberate UX.
6. **Make localisation structural.** English and Hausa parity is maintained through shared keys rather than ad-hoc translation.

## Sanitised product system

![Sanitised SmartNoma product system](assets/product-system.svg)

The diagram shows product responsibilities and trust boundaries, not the private deployment topology.

## Key user journeys

### Farmer experience

- Capture farm and activity context through mobile-first flows.
- Receive advisory content organised around decisions rather than raw model responses.
- Continue core journeys during poor connectivity and understand synchronisation state.
- Access learning, notifications and measurement experiences in English or Hausa.

### Extension-worker experience

- Support farmer onboarding and field workflows.
- Record observations and work across multiple farms or participants.
- Carry out offline-capable tasks and reconcile them when connectivity returns.

### Agronomist review

- Inspect evidence, generated content and deterministic safety findings.
- Move advice through explicit review states.
- Apply four-eyes review before high-consequence content becomes publishable.

### Programme administration

- Manage content, users, advisory operations, notifications and reporting.
- Use role-aware controls rather than exposing unrestricted agent or administrative actions.
- Review operational state, exceptions and audit evidence.

## Offline-first interaction model

Offline-first is not equivalent to caching a finished web page. The product must communicate what has happened locally, what still needs the network and what requires attention.

```mermaid
stateDiagram-v2
  [*] --> LocalDraft
  LocalDraft --> Queued: user commits action
  Queued --> Syncing: connection available
  Syncing --> Confirmed: accepted by service
  Syncing --> NeedsReview: conflict or validation issue
  NeedsReview --> Queued: user resolves issue
  Confirmed --> [*]
```

Design implications include visible sync state, replay-safe writes, conflict handling, local validation and recovery paths that do not silently discard work.

## AI trust and safety boundary

![Simplified SmartNoma trust pipeline](assets/trust-pipeline.svg)

The production design combines:

- Source-grounded advisory generation
- Deterministic content-boundary enforcement
- Blocking of WHO Class Ia/Ib pesticide recommendations
- Explicit review states and four-eyes agronomist approval
- Per-tool authorisation for administrative agents
- Cross-tenant and prompt-injection red-team tests in CI
- Traceability across generation, review and release decisions

See [Trust and safety](docs/trust-and-safety.md) for the threat-and-control view.

## Product and design decisions

The project required product judgement across information architecture, interaction states, safety controls, localisation, administrator tooling and design-to-code execution. Selected decisions are documented in [Product decisions](docs/product-decisions.md).

## What the implementation demonstrates

- End-to-end technical product ownership across strategy, design and engineering
- Mobile and administrative UX designed as one operating system
- Offline-first journeys built for unreliable connectivity
- Bilingual product architecture with measurable parity
- Safety controls expressed as product states and executable rules
- Substantial automated testing across service and interface layers
- Honest separation between implemented capability, activation status and realised impact

## Evidence and claim boundaries

This repository deliberately separates what the implementation proves from what would require deployment or third-party evidence. See [Evidence boundaries](docs/evidence-boundaries.md).

## What is intentionally excluded

- Production or client source code
- Private prompts, schemas, infrastructure topology and security configuration
- Credentials, user data or partner information
- Unapproved third-party names or confidential commercial details
- Claims of farmer adoption, pilot completion or realised field impact
- Internal identifiers that would make the public diagrams operational blueprints

## Status

The private product contains a substantial implemented platform. Several advanced capabilities remain gated pending external activation or field conditions. This case study describes verified product and engineering work without presenting gated capability as active adoption.

## Author

[Chimdinma Kalu](https://github.com/Chimdi-joe) — CTO and co-founder, technical product, design and AI systems leader.

## Rights

© 2026 Chimdinma Kalu. See [LICENSE.md](LICENSE.md).

