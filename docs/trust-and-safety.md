# Trust and safety

SmartNoma treats agricultural advisory as a high-consequence product surface. The language model is not the final authority.

## Simplified trust pipeline

1. Capture user and farm context.
2. Retrieve approved supporting sources.
3. Generate a bounded draft.
4. Apply deterministic content and pesticide controls.
5. Route through agronomist review and four-eyes approval where required.
6. Release approved content with traceability.

The labels are simplified for public explanation and do not expose private internal identifiers.

## Threat-and-control view

| Threat | Product or engineering control |
|---|---|
| Unsupported advice appears authoritative | Source-grounding boundary and evidence trace |
| Prohibited high-hazard pesticide recommendation | Deterministic blocking for WHO Class Ia/Ib pesticides |
| Prompt injection attempts to change agent authority | Per-tool authorisation and content-boundary enforcement |
| One reviewer publishes high-consequence content alone | Four-eyes agronomist review |
| One tenant accesses another tenant's context | Cross-tenant tests and scoped administrative tools |
| Unsafe content bypasses ordinary UI flow | Shared release-state rules rather than UI-only checks |
| Model output is mistaken for deployed impact | Explicit implementation, activation and evidence boundaries |

## Product implications

- Blocked content needs a clear operational reason and a recovery path.
- Reviewers need source and policy context, not only generated prose.
- Publication authority must be separate from generation capability.
- Safety events should be observable and auditable.
- Administrative agents require narrower capabilities than human administrators.

## Limits of this public account

This case study does not expose production policies, rule identifiers, prompts, infrastructure configuration or test payloads. It describes the control design at a level suitable for product and engineering review without weakening the private system.

