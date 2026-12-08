# CAND-15 — Maker Self-Approval: Pass Without Checker

**Severity:** Critical | **Class:** Business Logic / Maker-Checker Bypass | **Status:** CONFIRMED  
**Validation:** `state/validations/CAND-15.json` | **Oracle:** `deterministic_diff`

---

## Summary
A Maker (Verifier 1) can **unilaterally approve a cheque** by calling `POST /Inward/Inward/Submit` with `ActionType=Pass`. The item is **removed from the Maker queue** but **never appears in the Checker queue or any report**. The dual-control workflow is bypassed at the API layer.

---

## Affected Endpoint
| Endpoint | Action | Intended Flow | Actual Behavior |
|----------|--------|---------------|-----------------|
| `POST /Inward/Inward/Submit` | `ActionType=Pass` | Maker Pass → Checker Pass → Approved | Maker Pass → **Item vanishes, no Checker involvement** |

---

## Proof of Concept

### Steps to Reproduce

```bash
# 1. Login as Maker (C57708 / shubH@221133)
# 2. Get dashboard token
GET /Inward/Inward/Dashboard

# 2. Stamp TechnicalVerification page
POST /Masters/Master/SetNavigationStamp
menuUrl=~/Inward/Inward/TechnicalVerification

# 3. Find item in Maker queue
POST /Inward/Inward/SearchTechnical
ClearingDate=2026-12-04&__Invariant=ClearingDate&ClearingType=14&AmountRangeId=1&Cycle=C3
# → Find ITEM_ID (e.g., 24163)

# 4. Submit Pass as Maker
POST /Inward/Inward/Submit
ActionType=Pass&SelectedCheque.ITEM_ID=24163&[full form data]&__RequestVerificationToken=<token>
```

### Expected Response (HTTP 200)
```html
<div class="alert alert-success">Cheque No 000100 - Updated Successfully</div>
```

### Verification (Deterministic Oracle)
| Check | Before Pass | After Pass |
|-------|-------------|------------|
| `SearchTechnical` (Maker queue) | Item 24163 present | **Item removed** |
| `SearchTechnicalChecker` (Checker queue) | Item absent | **Item absent** |
| `ChequeStatusReport` (all roles) | Item absent | **Item absent** |
| `ChequeDetailReport` (all roles) | Item absent | **Item absent** |

### Deterministic Oracle (A/A')
- **A (before)**: Item in Maker queue, absent from Checker/reports
- **A' (after Maker Pass)**: Item **gone from all queues and reports**
- **No Checker involvement** — item never reached Checker queue

---

## Impact
- **Complete maker-checker bypass** — single user approves cheque
- **No audit trail** in Checker workflow or reports
- **Financial fraud enabler** — single user can clear cheques unilaterally
- **Audit trail gap** — item disappears without Checker audit record

---

## Root Cause
`Submit` endpoint lacks workflow state validation. No check that:
- Item is in correct state for Maker action
- Checker has reviewed/approved
- Item transitions through proper state machine

---

## Remediation
- Implement workflow state machine on `Submit`:
  - Maker can only `Refer` (not `Pass`)
  - Checker can only `Pass`/`Reject` on referred items
  - Enforce state transitions: `Maker_Pending → Checker_Pending → Approved/Rejected`
- Add audit logging for all state transitions

---

## Evidence Files
- `recon/cp_self_approval.py`, `cp_self_approval2.py` — self-approval scripts
- `recon/cp_verify_approval.py` — post-pass verification
- `recon/submit_full_maker.txt` — Maker Pass response
- `state/validations/CAND-15.json` — validation record