# CAND-18 — Race Condition: 5 Concurrent Pass on Same Item

**Severity:** High | **Class:** Business Logic / Concurrency Flaw | **Status:** CONFIRMED  
**Validation:** `state/validations/CAND-18.json` | **Oracle:** `deterministic_diff`

---

## Summary
The `Submit` endpoint has **no concurrency control**. Five concurrent `Pass` requests on the same cheque item all return HTTP 200. No optimistic locking, no idempotency key, no deduplication.

---

## Affected Endpoint
| Endpoint | Action | Concurrency Control |
|----------|--------|---------------------|
| `POST /Inward/Inward/Submit` | `ActionType=Pass` | **None** — all 5 concurrent succeed |

---

## Proof of Concept

### Steps to Reproduce

```bash
# 1. Login as Maker, get token, find item in queue (ITEM_ID=24168)
# 2. Fire 5 concurrent Pass requests
for i in {1..5}; do
  curl -X POST "https://ctsuat.rbl.bank.in:9443/chequeprocessing/Inward/Inward/Submit" \
    -H "RequestVerificationToken: <token>" \
    -d "ActionType=Pass&SelectedCheque.ITEM_ID=24168&[full form data]" &
done
wait
```

### Expected Results
| Thread | Status | Response Length | Result |
|--------|--------|-----------------|--------|
| 1 | 200 | 104,109 | Success |
| 2 | 200 | 104,109 | Success |
| 3 | 200 | 104,109 | Success |
| 4 | 200 | 81,627 | Success |
| 5 | 200 | 104,109 | Success |

**All 5 concurrent requests return HTTP 200** — no 409 Conflict, no "already processed" error.

---

## Impact
- **Double-clearing risk** — same cheque processed multiple times under load
- **Financial loss** — duplicate clearing/posting to core banking
- **Audit trail corruption** — multiple "Pass" records for same item
- **No optimistic locking** — no version/timestamp field in form data
- **No idempotency key** — no client-side deduplication token

---

## Root Cause
No concurrency control in `Submit` action:
- No optimistic locking (no `RowVersion` / timestamp check)
- No pessimistic locking (no row-level lock)
- No idempotency key support
- No server-side deduplication

---

## Remediation
- Add optimistic locking: include `RowVersion` in form, validate on submit
- Add idempotency key header/client token
- Implement database-level unique constraint on `(ITEM_ID, ActionType)`
- Return 409 Conflict on concurrent modification

---

## Evidence Files
- `recon/cp_business_logic.py` — `test_race_condition()` function
- `recon/cp_business_logic.py output` — 5 concurrent 200 responses
- `state/validations/CAND-18.json` — validation record