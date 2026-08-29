# Security Architecture & Operations Guide (SECURITY.md)

This document provides a technical security overview of the HostelGrievance application, outlining the implemented server-side defense controls, operational privilege boundaries, and runtime deployment requirements.

---

## 1. Security Posture Summary
HostelGrievance enforces a **zero-trust client boundary** model. All authorization, validation, session tracking, and filesystem isolation controls are strictly performed **server-side**. The frontend client is treated as an untrusted presentation layer. Front-end controls or local storage flags never dictate authorization decisions.

---

## 2. Authentication
*   **Secure Password Hashing**: Upgraded from un-salted SHA-256 to a dedicated password-specific scheme using `scrypt` from `node:crypto`. Implements individual cryptographically random salts on each record.
*   **Automatic legacy Migration**: During successful login attempts, the system automatically checks for sha256 formatted historical records, rehashes the credentials using the newer `scrypt` scheme, and updates the database transparently.

---

## 3. Authorization & Tenant Privilege Boundaries
*   **Student Privilege Boundary**:
    *   Can access, retrieve comments for, and append comments only to **self-owned** grievances.
    *   Can upload and download attachments only for self-owned grievances.
    *   Restricted from modifying grievance status or editing resolved tickets (enforced via DB-level constraints and ownership checks).
*   **Warden Privilege Boundary**:
    *   Holds administrative access across all tickets in the system.
    *   Can view, write comments, download attachments, and transition ticket states.
*   **BOLA / IDOR Protection**: A centralized `assertCanViewGrievance` database check verifies actor identity against the targets' student identifier prior to responding to requests.

---

## 4. Attachment Security
*   **MIME/Content Signature Checks**: Validates actual file structure magic bytes for `JPEG`, `PNG`, `GIF`, and `WebP` uploads. Browser-provided MIME types or filename extensions are treated as untrusted.
*   **Storage Path Confinement**: Uploaded files are renamed using randomly generated base16 UUIDs and locked within dedicated directories (`/uploads`).
*   **Path Traversal Prevention**: Resolves path checks against client parameters in `/api/attachments/:id` downloader endpoints using `path.relative` to ensure containment.
*   **Download Protections**: Forces `Content-Disposition: attachment; filename=...` headers matching verified mime formats to restrict browser execution.

---

## 5. Session Security
*   **Cookie Directives**: Session identifiers utilize `httpOnly: true`, `sameSite: 'Lax'`, and dynamic `secure: isProd` properties.
*   **Database Invalidation**: Logging out destroys the server session state record in the SQLite database, rendering subsequent requests using the old cookie invalid.
*   **Expiration Sweep**: Enforces database-level validity timeouts on session load events.

---

## 6. Browser & API Security
*   **Centralized Security Headers**: Every API response features strict headers, including `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `CSP` sandbox blocks, and `Strict-Transport-Security` (HSTS) in production mode.
*   **Access Control (CORS)**: Origin validation restricts client connections to Explicit frontend domains, returning `undefined` for unauthorized hosts.

---

## 7. Database & Filesystem Protection
*   **Exposure Protection**: Database archives (`hostel.db`) and binary upload directories must reside outside public routing contexts. Setup validators abort startup if assets folders resolve within the web `/static` foldings.
*   **Data Minimization**: Leverages clean serialization mappings (`toPublicNestedUser`) to omit profile fields (`email`/`room`) of comment authors.

---

## 8. Runtime & Deployment Hardening
*   **Production Check Safeguards**: Startup validates active passwords, and immediately aborts startup if development seeded credentials (`student123`/`warden123`) match existing users.
*   **Admin Auto-Provisioning**: Requires configuring `HOSTEL_WARDEN_EMAIL` and `HOSTEL_WARDEN_PASSWORD` variables if production starts with an empty database.
*   **Controlled Source Maps**: Disabled client source maps generation in production compiles to prevent system layouts exposures.

---

## 9. Security Logging
*   **Structured Auditing**: Employs JSON logger objects writing to `data/security.log`.
*   **Monitored Events**: Tracks user logins, login failures, session revocations, path traversal attempts, size rejections, and unauthorized access.
*   **Privacy Filtering**: Logs omit passwords, session keys, headers, or ticket content bodies.

---

## 10. Testing & Verification
System safety is verified through **41 integration tests** (`src/server/app.test.ts`) validating BOLA constraints, path traversals, password migrations, and cookie configurations.

---

## 11. Assumptions & Secure Deployment Requirements
1.  **Transport Security (TLS)**: Production deployments must operate behind a reverse proxy (e.g. Nginx or Cloudflare) configured to terminate HTTPS and enforce strict transport headers.
2.  **Request Body Boundaries**: The upstream reverse proxy must configure maximum client body limits (e.g. `2M`) to prevent server memory issues on large uploads.
3.  **Logs Maintenance**: Ensure OS-level rotation (e.g., Logrotate) is configured for `data/security.log` to prevent disk depletion.

---

## 12. Residual Risks
*   **Unattended Session Exposure**: Compromised physical devices (e.g. keyloggers or local memory dumps) could permit active session extraction, bypassing application-layer verification checks.
*   *Note: While security controls have been significantly hardened, no application can be considered completely vulnerability-free. Continuous scanning is highly recommended.*
