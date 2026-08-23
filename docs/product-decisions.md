# Selected product and design decisions

## 1. Model connectivity as visible product state

**Constraint:** A user may begin or complete work without a dependable connection.

**Decision:** Treat local draft, queued, syncing, confirmed and needs-review as visible states. A successful local action is not misrepresented as a confirmed server action.

**Why it matters:** This reduces silent data loss and lets field users understand whether they can safely move on.

## 2. Organise advice around the user's decision

**Constraint:** Raw weather, crop or model output can increase cognitive load without improving action.

**Decision:** Present advice through the task, reason, evidence and relevant caution. Generated text is one component inside a designed decision experience.

**Why it matters:** Product value comes from making the decision clearer, not merely exposing more information.

## 3. Separate generation from publication

**Constraint:** A plausible generated answer may still be unsupported, unsafe or inappropriate for the user's context.

**Decision:** Use explicit trust states between evidence retrieval, generation, deterministic checks, agronomist review and release.

**Why it matters:** It prevents model fluency from being confused with publishing authority.

## 4. Make safety failures actionable

**Constraint:** A generic “unsafe” error does not tell an agronomist or administrator what to fix.

**Decision:** Surface the control that blocked content and keep a traceable route back to evidence or policy.

**Why it matters:** Safety becomes an operable workflow rather than an invisible filter.

## 5. Maintain localisation parity structurally

**Constraint:** Ad-hoc translation creates incomplete or inconsistent bilingual journeys.

**Decision:** Use a shared key structure and measure parity between English and Hausa resources.

**Why it matters:** Localisation becomes testable product infrastructure rather than a finishing task.

## 6. Design administration for real operations

**Constraint:** Product teams often optimise the customer interface while leaving review and administration as fragmented internal tools.

**Decision:** Treat content, review, notification, reporting and compliance workflows as first-class product experiences with roles and state transitions.

**Why it matters:** A dependable farmer experience requires dependable work behind it.

## 7. Keep activation distinct from implementation

**Constraint:** Technically complete functionality may depend on field validation, catalogues, partners or external services.

**Decision:** Gate those capabilities and describe their status precisely.

**Why it matters:** This prevents roadmap or engineering completion from being presented as deployment or impact.

