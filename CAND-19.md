# CAND-19 — Double Submit: Sequential Pass on Same Item Succeeds

**Severity:** High | **Class:** Business Logic / Missing Deduplication | **Status:** CONFIRMED  
**Validation:** `state/validations/CAND-19.json` | **Oracle:** `deterministic_diff`

---

## Summary
A Maker can submit `Pass` on the **same cheque item twice sequentially** — both requests return HTTP 200 with "Updated Successfully". No deduplication or state check prevents re-processing.

---

## Affected Endpoint
| Endpoint | Action | Deduplication |
|----------|--------|---------------|
| `POST /Inward/Inward/Submit` | `ActionType=Pass` | **None** — second Pass on consumed item succeeds |

---

## Proof of Concept

### Steps to Reproduce

```bash
# 1. Login as Maker, find item in queue (ITEM_ID=24168)
# 2. First Pass
POST /Inward/Inward/Submit
ActionType=Pass&SelectedCheque.ITEM_ID=24168&[form data]
# → HTTP 200 "Cheque No 000100 - Updated Successfully"
# Item removed from Maker queue

# 3. Second Pass (same ITEM_ID, now stale)
POST /Inward/Inward/Submit
ActionType=Pass&SelectedCheque.ITEM_ID=24168&[same form data]
# → HTTP 200 "Cheque No 000100 - Updated Successfully"
# Second Pass ALSO succeeds
```

### Verification
- First Pass: item removed from `SearchTechnical` queue
- Second Pass: **no "item not found" or "already processed" error** — returns success
- No server-side check for item state / prior processing

---

## Impact
- **Double-processing** — same cheque cleared twice
- **Financial loss** — duplicate posting to core banking
- **Audit trail corruption** — multiple approval records
- **No idempotency** — safe retry impossible

---

## Root Cause
No server-side state validation in `Submit`:
- No check for item current state (Pending/Passed/Rejected)
- No deduplication on `(ITEM_ID, ActionType)`
- No optimistic locking

---

## Remediation
- Validate item state before processing: reject if not in expected state
- Add unique constraint on `(ITEM_ID, ActionType, ProcessedAt)`
- Return 409 Conflict for duplicate/replay attempts

---

## Evidence Files
- `recon/cp_business_logic.py` — `test_double_submit()` function
- `recon/cp_business_logic.py output` — sequential 200 responses
- `state/validations/CAND-19.json` — validation record