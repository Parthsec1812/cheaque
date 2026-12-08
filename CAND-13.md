# CAND-13 — BFLA: GetRetriggerHistory Accessible by Report & Maker

**Severity:** High | **Class:** Authorization Bypass (BFLA Read) | **Status:** CONFIRMED  
**Validation:** `state/validations/CAND-13.json` | **Oracle:** `deterministic_diff`

---

## Summary
The `POST /Inward/Inward/GetRetriggerHistory` endpoint returns Finacle retrigger operational history (cycles, timestamps, status) but **lacks server-side role checks**. Report (C54369) and Maker (C57708) can call it despite **Report having no FinacleRetrigger page in its nav**.

---

## Affected Endpoint
| Endpoint | Purpose | UI Access | API Access |
|----------|---------|-----------|------------|
| `POST /Inward/Inward/GetRetriggerHistory` | Returns Finacle retrigger records (cycle, clearingDate, retriggerTime, type, status) | Admin + Checker only | ✅ Report, Maker, Checker, Admin |

---

## Proof of Concept

### Steps to Reproduce

```bash
# 1. Login as Report (C54369 / ModiModi@007) — NO FinacleRetrigger page in nav
# 2. Get dashboard token
GET /Inward/Inward/Dashboard

# 2. Call GetRetriggerHistory (no stamp required for this endpoint)
POST /Inward/Inward/GetRetriggerHistory
RequestVerificationToken=<token>
```

### Expected Response (HTTP 200)
```json
{
  "success": true,
  "files": [
    {"cycle":"C1","clearingDate":"01010001","retriggerTime":"11:30 AM","retriggerDate":"01-JAN-0001 11:30 AM","type":"SYSTEM","status":"PENDING","retriggerCompleteDate":""},
    {"cycle":"C2","clearingDate":"01010001","retriggerTime":"12:30 PM","retriggerDate":"01-JAN-0001 12:30 PM","type":"SYSTEM","status":"PENDING","retriggerCompleteDate":""},
    {"cycle":"C3","clearingDate":"01010001","retriggerTime":"01:30 PM","retriggerDate":"01-JAN-0001 01:30 PM","type":"SYSTEM","status":"PENDING","retriggerCompleteDate":""}
  ]
}
```

### Verification
- **Report role** — no FinacleRetrigger link in dashboard, but API returns 6 retrigger records
- **Maker role** — no FinacleRetrigger page access, but API returns data
- **Admin/Checker** — have page access, API works (expected)

---

## Impact
- **Operational data leak** — Finacle retrigger cycles, timestamps, statuses
- **Cross-role data access** — Report role reads Finacle integration history
- **Reconnaissance** — understanding of Finacle integration schedule/health

---

## Root Cause
Same systemic issue: page-level nav-stamp enforces UI, but AJAX endpoint lacks role check.

---

## Evidence Files
- `recon/leak_report.txt` — Report role API call
- `recon/leak_C54369_GetRetriggerHistory.html` — response
- `recon/cp_report_leak.py`, `cp_cross_role_search.py` — test scripts
- `state/validations/CAND-13.json` — validation record