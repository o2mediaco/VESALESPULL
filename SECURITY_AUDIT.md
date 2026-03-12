# Security Audit — VESALESPULL

**Date:** March 12, 2026
**Reviewed by:** o2mediaco

> **Recommendation:** Make this repository **private** until the critical issues below are resolved.

---

## Summary

| Severity | Count |
|----------|-------|
| Critical | 4 |
| High | 5 |
| Medium | 6 |
| Low | 4 |

---

## Critical Findings

### 1. Supabase Anon Key Embedded in Share URLs / Invite Codes (Base64)
- **File:** `js/app.js` (~lines 5697, 6018)
- Share tokens and invite codes encode the Supabase URL + anon key using `btoa()`, which is trivially reversible. Anyone who receives a link gets full Supabase API access.
- **Fix:** Tokens should contain only the `shareId` or `groupId`. Credentials should not travel in links.

### 2. Supabase Anon Key Stored in localStorage in Plaintext
- **File:** `js/database.js` (~line 1153)
- Credentials are persisted in `localStorage`, readable by any script on the same origin.
- **Fix:** Keep in session memory only, or document the risk.

### 3. Express API Server Has Zero Authentication
- **File:** `UpdateAccountsFlow/server.js` (~lines 138–213)
- All endpoints are public, including `/api/scrape/start` and `/api/refresh` which trigger authenticated browser sessions against third-party portals. Server binds to `0.0.0.0` by default — accessible on the local network.
- **Fix:** Bind to `127.0.0.1`, add auth tokens to sensitive endpoints, add rate limiting.

### 4. Internal Error Messages Exposed to API Clients
- **File:** `UpdateAccountsFlow/server.js` (~lines 189, 211)
- `err.message` returned verbatim in 500 responses, potentially leaking file paths and internal state.
- **Fix:** Return generic error messages; log details server-side only.

---

## High Findings

### 5. Customer Financial PII Served Without Access Control
- `/api/sales` and `/api/cache` return customer names and financial data with no auth required.

### 6. Playwright Session Cookies Stored Unencrypted on Disk
- `playwright-state/` contains saved browser sessions for third-party portals, persisting indefinitely.

### 7. Anon Key Distributed to All Group Members via Invite
- Every invited user receives the Supabase key. It can never be rotated without breaking all existing sessions.

### 8. No Input Validation on Date Query Parameters
- `fromDate`/`toDate` passed directly to Playwright without format validation.

### 9. No Rate Limiting on Browser Automation Endpoints
- `/api/refresh` and `/api/scrape/start` can be called repeatedly, potentially triggering account lockout on the third-party portal.

---

## Medium Findings

### 10. Missing Security Headers on Express Server
- No `helmet`, no CSP, no `X-Frame-Options`.

### 11. No Schema Validation on `PUT /api/product-groups`
- Accepts arbitrary JSON arrays and writes directly to disk.

### 12. `playwright-state/` Not in Root `.gitignore`
- Session cookies could be accidentally committed if git commands are run from repo root.

### 13. Supabase Anon Key Displayed in Plaintext Input Field
- `<input type="text">` shows the key on screen — should be `type="password"`.

### 14. Inconsistent `innerHTML` Escaping in UI
- Some user-controlled data passes through `escapeHtml()`, some doesn't.

### 15. Weak ID Generation Using `Math.random()`
- Company and temp IDs use non-cryptographic randomness.

---

## Low Findings

### 16. Outdated Playwright Dependency (^1.40.0)
### 17. Unusual Express Version Specifier (^4.22.1)
### 18. PII Cache Files Unencrypted on Disk (`.tmp/`)
### 19. No Content-Security-Policy in `index.html`
