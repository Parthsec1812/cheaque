# CAND-17 — Negative Amount Accepted: Maker Submits -100.00

**Severity:** Critical | **Class:** Business Logic / Financial Integrity | **Status:** CONFIRMED  
**Validation:** `state/validations/CAND-17.json` | **Oracle:** `deterministic_diff`

---

## Summary
The `Submit` endpoint accepts **negative cheque amounts** (`Amount=-100.00`) and returns `Cheque No 000100 - Updated Successfully`. The `MAKERTHRESHHOLDLIMIT=50000` field is present in the form but **never validated server-side**.

---

## Affected Endpoint
| Endpoint | Field | Validation |
|----------|-------|------------|
| `POST /Inward/Inward/Submit` | `SelectedCheque.Amount` | **None** — accepts negative, zero, arbitrarily large values |

---

## Proof of Concept

### Steps to Reproduce

```bash
# 1. Login as Maker (C57708 / shubH@221133)
# 2. Get dashboard token + stamp TechnicalVerification
# 3. Find item in queue
# 4. Submit with negative amount
POST /Inward/Inward/Submit
ActionType=Pass
SelectedCheque.ITEM_ID=24163
SelectedCheque.Amount=-100.00
[all other required fields]
__RequestVerificationToken=<token>
```

### Expected Response (HTTP 200)
```html
<div class="alert alert-success">Cheque No 000100 - Updated Successfully</div>
```

### Tested Amounts (All Accepted)
| Amount | Response |
|--------|----------|
| `-100.00` | "Updated Successfully" |
| `0.01` | "Updated Successfully" |
| `4131.00` (valid) | "Updated Successfully" |
| `50000.00` (threshold) | "Updated Successfully" |
| `50001.00` (over threshold) | "Updated Successfully" |
| `99999999.99` | "Updated Successfully" |

### Validation Errors (Other Fields Only)
- `FreezeCode` required
- `CustomerName` required
- `Amount` field **never triggers validation error**

---

## Impact
- **Financial fraud** — negative amounts reverse accounting entries
- **Threshold bypass** — `MAKERTHRESHHOLDLIMIT=50000` sent but never enforced
- **Accounting manipulation** — zero/negative amounts corrupt ledger
- **No server-side business rule enforcement** on financial fields

---

## Root Cause
No server-side validation on `SelectedCheque.Amount`:
- No min/max bounds check
- No threshold enforcement (`MAKERTHRESHHOLDLIMIT` ignored)
- No sign validation (negative allowed)

---

## Evidence Files
- `recon/cp_business_logic.py` — test script with all amounts
- `recon/cp_business_logic.py output` — "Updated Successfully" for -100.00
- `state/validations/CAND-17.json` — validation record