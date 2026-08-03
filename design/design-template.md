# Saga and Outbox Design — [Your Name]

## Scenario Reference
Fireline P1 workflow: IncidentService → ResponderService → PagingService → StatusService

---

## Section 1 — Saga Flow

**Orchestration or Choreography? Justify your choice:**
>

| Step | Service | Local state change | Input event/command | Success event | Idempotency key |
|---|---|---|---|---|---|
| 1 | IncidentService | | | | |
| 2 | ResponderService | | | | |
| 3 | PagingService | | | | |
| 4 | StatusService | | | | |

---

## Section 2 — Failure and Compensation

| Failed step | Already completed | Immediate behaviour | Compensation / partial recovery | User-visible state |
|---|---|---|---|---|
| Responder reservation | Incident created | | | |
| Paging | Incident + responder reserved | | | |
| Status update | Steps 1–3 done | | | |

Which action(s) are irreversible? How do you handle them?
>

---

## Section 3 — Outbox Boundary

For **IncidentService** and **ResponderService**, write the transaction boundary:

```
BEGIN TRANSACTION
  -- business state write

  -- outbox event write with stable eventId

COMMIT

-- relay reads committed outbox row
-- relay publishes to broker
-- relay marks row as published only after broker confirms
```

Why is a direct queue publish not inside the transaction?
>

---

## Section 4 — Duplicate and Delivery Policy

**Stable event identity:**
>

**Consumer deduplication storage:**
>

**Atomic dedup + business effect:**
>

**What happens if relay crashes after broker publish but before marking outbox row as published?**
>

**Failed relay row alert/requeue path:**
>

**Exact delivery guarantee claimed (be precise — no "end-to-end exactly-once"):**
>

---

## Section 5 — Verification Scenarios

| Scenario | How you would verify |
|---|---|
| Second saga step fails mid-workflow | |
| Response/event acknowledgement is lost | |
| Same event delivered twice | |
| Relay stops after repeated failure | |
| Compensation itself retries | |

---

## Diagram

*See `diagrams/saga-template.drawio` — open in draw.io, complete it, and export into your final PDF.*

---

*Submit as a single PDF. Page 1 must be the draw.io diagram. Max 4 pages.*
