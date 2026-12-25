# TAXI CLUB OG Admin Panel — VPS Migration Audit

Branch: `vps-migration-admin-audit`
Reviewed sources: `index.html` and `simple-panel/index.html`.

## Current implementation verified from source

- The full Admin Panel is a large single-page web app with driver management, driver approval/status views, duty management, all duties, history, and wallet-related UI.
- It imports Firebase Firestore functions including document reads/writes, collection queries, updates, and realtime snapshots.
- The simpler Duty Panel is a separate lightweight page. Its visible notice explicitly limits it to duty details and duty rates; it excludes payment, wallet, penalty, registration, and driver approval.
- The lightweight panel reads the `duties` and `drivers` collections in realtime and creates duties in `duties`.
- The current browser login in both pages is client-side credential comparison plus localStorage state. This is not server-side authentication and must not be treated as a security boundary.
- The lightweight panel contains hard-coded login credentials in client code. These must be rotated and removed from the browser bundle before production use. Credentials are intentionally not repeated in this audit.

## VPS migration requirements

1. Move admin authentication and authorization to the VPS. Never validate an admin password solely in browser JavaScript.
2. Use server-side role checks for admin-only actions.
3. Preserve driver records, existing driver IDs, registration/payment status, documents, and approval state.
4. Preserve driver management, approval/status controls, wallet add/deduct with audit trail, driver activity, duty creation, duty history, and operator management/activation.
5. Keep the lightweight duty-only panel restricted to duty creation and viewing; do not expose wallet, penalty, registration, or approval controls there.
6. Add audit logging for wallet changes, driver status changes, operator activation, and other privileged operations.
7. Ensure all API calls use authenticated HTTPS, validate inputs server-side, and do not expose secrets in browser source.
8. Keep operator permissions separate from admin permissions.

## Backend compatibility not yet verified

The VPS backend implementation is not present in this repository. The reported deployed routes and database state have not been independently inspected from the VPS. Endpoint methods, request/response schemas, password hashing, session handling, and full feature parity therefore remain unverified.

## Release gate

Do not connect this production Admin Panel to the VPS or remove Firebase dependencies until every admin workflow has been tested against the deployed API and the existing Firebase records have been backed up and reconciled. Never delete or overwrite the existing Firebase project or its data as part of this migration.
