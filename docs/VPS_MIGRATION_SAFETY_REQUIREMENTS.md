# TAXI CLUB OG Admin Panel — VPS Migration Safety Requirements

This document records source-derived risks in the current Admin Panel and the required behavior for a safe VPS migration. It does not claim that the VPS currently implements these controls.

## Verified current-client behavior

- The browser panel performs its login check in client-side JavaScript and stores login state in `localStorage`. This is not a secure authorization boundary.
- The current Admin source contains a `deleteDriver` action. The existing implementation can permanently delete a driver record.
- Wallet changes are represented in `wallet_transactions` and update driver balances. The VPS implementation must retain a durable ledger and must not accept a client-supplied resulting balance as authoritative.
- The Admin ON TRIP view renders `customerOtp` in the browser. This is sensitive authentication data and must not be exposed in general duty-list responses or operator views.
- The Admin UI uses live Firestore listeners today. Replacing those listeners requires server-authorized read APIs and a tested refresh/realtime strategy.

## Non-negotiable migration rules

1. Preserve every existing driver ID, profile, uploaded-document reference, approval/payment state, wallet balance, duty, and history record.
2. Remove permanent driver deletion from routine Admin UI/API. Use reversible deactivation/archival; preserve all duty, trip, wallet, and audit references.
3. Require server-side Admin authentication and role checks on every privileged endpoint. A hidden button or client-side login check is not authorization.
4. Restrict Operator credentials to operator capabilities. Operator must not call driver approval, block/unblock, wallet, penalty, delete/archive, or operator-management endpoints.
5. Never return customer OTPs in broad duty-list responses. Return a narrowly scoped, short-lived verification result only to the authorized workflow that needs it. Do not log OTP values.
6. Record every Admin mutation in an append-only audit log with actor, target, action, reason, timestamp, and before/after values where appropriate.
7. Apply wallet balance changes and ledger writes atomically in a database transaction. Reject duplicate/replayed mutation requests.
8. Use pagination and server-side filtering for driver, duty, and history lists; do not expose the entire database to an Operator client.
9. Enforce HTTPS before production credentials, driver documents, mobile numbers, or trip data are transmitted.
10. Back up and reconcile the existing Firebase dataset before any cutover. Keep rollback possible until acceptance tests pass.

## Required Admin acceptance tests

- Admin can authenticate; invalid or expired tokens cannot access privileged routes.
- Operator token receives 403 from every Admin-only endpoint.
- Driver archive/deactivation does not erase driver identity, documents, wallet ledger, or historical duties.
- Wallet add/deduct and its ledger entry either both commit or both roll back.
- Duplicate mutation requests do not double-credit or double-deduct.
- Duty list and Operator APIs never disclose customer OTP values.
- Admin actions appear in the audit log and cannot be edited/deleted through ordinary API routes.
- Existing drivers and financial totals reconcile before and after migration.
- Backup restore and rollback are demonstrated in a non-production test.

## Release status

These are required controls, not verified deployed features. Live VPS source, database schema, and endpoint behavior still need inspection and end-to-end tests before release.
