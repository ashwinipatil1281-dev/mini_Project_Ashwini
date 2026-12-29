# Gate 2 Evidence — Engine 3: Interface & Access
Project: GiveTrack – Community Donation Ledger with Allocation Tracking (Theme 3)
Repo: https://github.com/ashwinipatil1281-dev/mini_Project_Ashwini
Owner: Ashwini Ishwaragouda Patil (01FE24BCA287) — Engine 3 (Interface & Access)

## A1. System Architecture & Boundaries
- UI: `GiveTrack-Frontend/index.html`, `GiveTrack-Frontend/dashboard.html`, `GiveTrack-Frontend/css/style.css`, `GiveTrack-Frontend/js/app.js`, `GiveTrack-Frontend/js/auth.js`
- Access & Filters: `src/main/java/com/givetrack/filter/EncodingFilter.java`, `src/main/java/com/givetrack/filter/SecurityFilter.java`
- Controllers: `LoginServlet`, `DashboardServlet`, `DonorServlet`, `DonationServlet`, `BeneficiaryServlet`, `AllocationServlet`, `AuditLogServlet`, `ReportServlet`
- Adjacent layers: `src/main/java/com/givetrack/service/`, `src/main/java/com/givetrack/dao/`, MySQL `givetrack_db` (`database/schema.sql`)

## A2. Data Model / ER Reference
- Tables: `admin`, `app_user`, `donor`, `beneficiary`, `donation`, `allocation`, `audit_log` (PK/FK, unique email, positive amounts, `PENDING`/`ALLOCATED`/`FULFILLED`/`CANCELLED`).

## A3. Interface Contract (Engine 3)
- Transport: HTTP + Fetch API + JSON via `JsonUtil.java` and DTOs (`ApiResponse.java`, `DashboardStatsDTO.java`, `LoginRequestDTO.java`).
- Access errors: `SecurityFilter` enforces session & RBAC (`ADMIN`, `DONATION_MANAGER`, `ALLOCATION_MANAGER`, `VIEWER`) with 401/403 responses.

## A4. Workflow & Complexity Note
- Flow: `index.html`/`auth.js` -> `LoginServlet` -> session -> `EncodingFilter`/`SecurityFilter` -> Servlet -> Service/DAO -> JSON -> `dashboard.html`/`app.js`.
- Concurrency note: `SELECT ... FOR UPDATE` sits in the allocation/DAO boundary; Engine 3 renders validation/conflict feedback.

## A5. Integration Map v2
- Auth: `GiveTrack-Frontend/js/auth.js` -> `LoginServlet`, `SecurityFilter`
- Ledger/Dashboard: `GiveTrack-Frontend/js/app.js` -> `DashboardServlet`, `DonorServlet`, `DonationServlet`, `BeneficiaryServlet`, `AllocationServlet`, `AuditLogServlet`, `ReportServlet`

## B1. Derived Balance Reference
- Remaining balance is derived from recorded donations minus non-cancelled allocations (no manual balance column).

## B2. Transaction Boundary Reference
- Allocation creation and balance checks run in one transaction (`autoCommit` off, commit on success, rollback on failure); UI surfaces success or error message.
