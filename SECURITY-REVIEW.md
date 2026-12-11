# Security Code Review: Login Route

## Scope

- **Files reviewed:** `routes/login.ts`, `models/user.ts`, and password verification call sites
- **Language/framework:** TypeScript, Express, Sequelize
- **Review type:** Targeted authentication review

## Findings

### CWE-89 — Improper Neutralization of Special Elements Used in an SQL Command

- **Severity:** Critical
- **Evidence:** The login route previously interpolated the submitted email and MD5 password hash into a raw SQL statement. Crafted input could change the query predicate and authenticate without a valid password.
- **Remediation:** Replaced the raw SQL with a Sequelize `findOne` lookup by email, then independently verifies the submitted password. Injection attempts now receive the standard invalid-credentials response.
- **Status:** Fixed

### CWE-916 — Use of Password Hash With Insufficient Computational Effort

- **Severity:** Medium
- **Evidence:** Passwords were stored using the unsalted, fast MD5 `security.hash()` helper. The helper is also used for non-password identifiers, so changing it globally would alter unrelated behavior.
- **Remediation:** Added a dedicated salted scrypt password hash and verification path. New and changed passwords use scrypt; successful logins transparently upgrade legacy MD5 hashes. Login, password changes, and 2FA password checks use the password verifier. The generic hash remains unchanged for unrelated uses.
- **Status:** Fixed

## Positive Observations

- Existing invalid-credential responses and post-authentication token and 2FA flows are preserved.
- Password comparisons use constant-time comparison for both current and legacy hashes.

## Validation

- VS Code reported no diagnostics in the changed TypeScript files.
- Automated tests and the server build could not be run because Node.js, npm, and project dependencies are unavailable in this environment.

## Summary

| Severity | Count |
|----------|-------|
| CRITICAL | 1 |
| HIGH | 0 |
| MEDIUM | 1 |
| LOW | 0 |
| INFO | 0 |
