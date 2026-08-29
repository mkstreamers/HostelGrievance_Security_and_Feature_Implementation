# HostelGrievance Threat Model & Risk Analysis

This document provides a comprehensive threat model and security risk analysis of the HostelGrievance application, reflecting its final hardened state.

---

## 1. System Overview
HostelGrievance is a multi-tenant university hostel administration platform designed with a decoupled architecture:
*   **Frontend**: A SvelteKit + Vite application compiling to fully static/SSR web views communicating via fetch client API requests.
*   **Backend**: A Node.js runtime hosting a Hono-based REST service. It connects to a single `better-sqlite3` local database and manages binary attachments on the local filesystem.

---

## 2. Assets
1.  **User Credentials**: Password hashes storing student and warden authorization codes (`users` table).
2.  **Authentication Sessions**: Active session state tokens and validity timers (`sessions` table & HTTP response cookies).
3.  **Grievance Records**: Multi-tenant grievance titles, body summaries, and category metadata (`grievances` table).
4.  **Discussion Records**: Student/warden chronological feedback updates (`comments` table).
5.  **Uploaded Attachments**: User-submitted binary files representing claims evidence stored under `/uploads`.
6.  **Audit Evidence logs**: Verification data traces stored inside `data/security.log`.

---

## 3. Actors
*   **Student (Authenticated)**: Restricted user capability to create grievances, view own entries, write comments on self-owned threads, upload images, and trigger account logouts.
*   **Warden (Authenticated)**: High-privilege administrator authorized to view all grievances, manage/transition ticket statuses, post comments, download attachments, and review updates.
*   **Unauthenticated Attacker (Remote)**: Anonymous internet actor attempting endpoint probes, session hijacking, or cross-site query injections.

---

## 4. Trust Boundaries

```mermaid
graph TD
    subgraph Web Browser Boundary
        UI[SvelteKit UI]
        Storage[localStorage/State]
    end

    subgraph Network Boundary [CORS Filtered Transport]
        API_Req[HTTP API Calls]
    end

    subgraph Server Process Boundaries [Hono Middleware]
        SessionCheck[Session Verification]
        AuthZ[Authorization Check]
        Logger[logger.ts]
    end

    subgraph Storage Boundary
        DB[(SQLite hostel.db)]
        FS[Filesystem /uploads]
    end

    UI -->|API Requests| API_Req
    API_Req -->|Validated Origin| SessionCheck
    SessionCheck -->|Authorize Role/User| AuthZ
    AuthZ -->|Read/Write Parametrized| DB
    AuthZ -->|Safe Names / Magic Check| FS
    SessionCheck -->|Audit Logging| Logger
```

*   **Browser/Client vs API Endpoint**: All user-controlled information is considered untrusted until validated on the server.
*   **Session-Cookie vs JS Runtime**: Session storage is protected via `httpOnly` flags to prevent JavaScript reading.
*   **REST API vs SQLite Engine**: System isolates SQL queries from user variables using parametrized SQLite API calls.
*   **Uploads Directory vs Host System**: Attachments are confined in folder silos to prevent host server code execution.
*   **Production env Boundary**: Fails closed if default system credentials are found at startup.

---

## 5. Attack Surface
*   **Authentication Endpoints**: `/api/login`, `/api/logout`, `/api/me`.
*   **Grievance Management Endpoints**: `/api/grievances`, `/api/grievances/:id/comments`, `/api/grievances/:id/attachments`.
*   **Storage Access Downloader**: `/api/attachments/:id`.
*   **System Filesystem Paths**: Environment parameters controlling the database location and upload folders.

---

## 6. Important Attack Paths

### Attack Path 1: Cross-Tenant Data Access (BOLA/IDOR) on Grievances page
*   **Attacker Capability**: Authenticated student account.
*   **Vulnerable Boundary**: API endpoint parameter parsing.
*   **Potential Impact**: Unauthorized read/write modifications of sibling tenants' tickets, comments, or images.
*   **Mitigation**: Implemented server-side ownership validator (`assertCanViewGrievance`) in grievance API queries.
*   **Remaining Impact**: None. The server actively denies access with `403 Forbidden` and registers a log event.

### Attack Path 2: Directory Escape via path traversal
*   **Attacker Capability**: Authenticated user uploading files or invoking download links.
*   **Vulnerable Boundary**: File retrieval path builder.
*   **Potential Impact**: Overwriting system files or downloading sensitive settings (e.g., config keys).
*   **Mitigation**: Replaced user filename values with random UUIDs for disk storage and added containment path verification constraints.
*   **Remaining Impact**: None. Attempts to traverse directories throw exceptions and do not access the filesystem.

### Attack Path 3: Malicious Document upload (MIME/Magic Tag Spoofing)
*   **Attacker Capability**: Authenticated student/attacker uploading payloads.
*   **Vulnerable Boundary**: File upload processor.
*   **Potential Impact**: Remote shell executions (uploading `.html` or `.php` shell scripts).
*   **Mitigation**: Enforced file signature byte check filters. Mismatching headers, extensions, or content types trigger rejection.
*   **Remaining Impact**: None. Upload parser verifies image structures prior to disk commitment.

### Attack Path 4: Session hijacking/tampering (Cookies, localStorage)
*   **Attacker Capability**: Man-in-the-middle network snooping or cross-site scripting attack.
*   **Vulnerable Boundary**: Session cookie structure.
*   **Potential Impact**: Session takeover and user impersonation.
*   **Mitigation**: Set session cookies to use `httpOnly`, `sameSite: 'Lax'`, and `secure: true` in production. Expired tokens are rejected by the server database check.
*   **Remaining Impact**: Attacker can only hijack via a compromised physical machine where they can dump local browser memory.

### Attack Path 5: Application defaults exploitations
*   **Attacker Capability**: Unauthenticated attacker accessing freshly spawned production ports.
*   **Vulnerable Boundary**: Database provisioning engine.
*   **Potential Impact**: Infiltration of database using default passwords.
*   **Mitigation**: Implemented production startup checks. If production database boots with default hashes, initialization aborts.
*   **Remaining Impact**: Low. The operator must securely supply custom warden variables on empty startups.

---

## 7. Authorization Model
*   **Student Bound**: Checked at server database queries level. The database restricts mutations to grievances whose `student_id === user.id`. Students are blocked from altering the status field of all tickets.
*   **Warden Bound**: Full authorization rights configuration mappings. Has status management and global ticket view approvals.

---

## 8. Attachment Security Model
*   **Storage Confine**: Saved under unique server-generated random names. Original filenames are preserved strictly for visual client presentation.
*   **Signature Lock**: Scans magic headers validation sequence. Accepts only valid image bytes.
*   **Download Defense**: Forces `Content-Disposition: attachment` headers matching explicit mime mappings to prevent parsing contents as executable HTML.

---

## 9. Authentication & Session Model
*   **Password Integrity**: Uses `scrypt` hashing with robust factors and individual random salts. Upgrades historical SHA-256 hashes to `scrypt` on subsequent successful logins.
*   **Revocation Flow**: Clears the session cookie on logout and executes database DELETE operations to destroy session state records server-side.
*   **State Authenticity**: Validates requests against session database records. Spoofing user roles in browser local storage is ineffective as rights are checked server-side.

---

## 10. Blast-Radius Analysis
*   If a student account is compromised, the blast radius is confined to that specific student's self-generated grievances and comment threads. They cannot access other student profiles, download other attachments, or modify overall system configurations.
*   If a warden account is compromised, the attacker gains full visibility and status-transition rights over all grievances. However, system files, code execution, and host configurations remain protected by filesystem containment.

---

## 11. Security Controls
*   **Authentication**: `scryptSync` salted hashing, secure cookies management, and session database table index sweeps.
*   **Access Control**: Parametrized queries, server role authentication checks, database-locked ownership scopes.
*   **Input Defense**: Signature validations, strict size restrictions (2MB), random file naming conventions.
*   **Environment Safety**: Local interface hostname binds, production credential checks, hidden source maps, and static directory collision checks.
*   **Audit**: Structured JSON logs written to `data/security.log`.

---

## 12. Residual Risks and Assumptions
*   **Reverse Proxy configuration**: It is assumed that production infrastructure terminates TLS and handles request body limits to mitigate memory exhaustion from oversized payloads.
*   **Log Storage limits**: In high-load deployments, log space exhaustion may occur unless log rotation (e.g., Logrotate) is configured on the host.
*   **Client device safety**: Keyloggers or memory inspection tools on a compromised client device can capture credentials or active session cookies, bypassing application-layer transport protections.
