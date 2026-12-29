# Gate 3 Evidence - Engine 3: Interface & Access
Project: GiveTrack - Community Donation Ledger with Allocation Tracking (Theme 3)
Repo: https://github.com/ashwinipatil1281-dev/mini_Project_Ashwini
Owner: Ashwini Ishwaragouda Patil (01FE24BCA287) - Engine 3 (Interface & Access)

## A3. Engine 3 Implementation & UI/Access Checks
- Frontend workspace: GiveTrack-Frontend/index.html, GiveTrack-Frontend/dashboard.html, GiveTrack-Frontend/css/style.css, GiveTrack-Frontend/js/auth.js, GiveTrack-Frontend/js/app.js
- Access & encoding filters: src/main/java/com/givetrack/filter/EncodingFilter.java, src/main/java/com/givetrack/filter/SecurityFilter.java
- Servlet endpoints: LoginServlet, DashboardServlet, DonorServlet, DonationServlet, BeneficiaryServlet, AllocationServlet, AuditLogServlet, ReportServlet
- Manual/UI checks: valid/invalid login session handling, 401/403 route protection, CRUD forms, status badges (PENDING, ALLOCATED, FULFILLED, CANCELLED), printable report view.

## A4. Interface / Contract Check (Engine 3 <-> Backend)
- Request/response payloads use JSON via JsonUtil.java and DTOs (ApiResponse.java, DashboardStatsDTO.java, LoginRequestDTO.java).
- Verified UI displays server validation/conflict messages on over-allocation and missing/unauthorized fields.

## A5. Version Control Evidence
- Commit history in mini_Project_Ashwini (main), including Gate 2 (0eca4ae) and Gate 3 evidence commits.

## A6. KPI / Responsiveness Notes (Engine 3)
- Recorded dashboard load and JSON rendering checks on local Tomcat 9 (GiveTrack.war) against givetrack_db sample data.

## Cross-Engine Pointers (Context Only - Owned by Engines 1 & 2)
- A1/A2 (Engine 1): database/schema.sql, src/main/java/com/givetrack/dao/
- B1/B2 (Engine 1/2): AllocationService.java, AllocationDAO.java transaction rollback and SELECT ... FOR UPDATE concurrency guard; Engine 3 renders rollback/conflict error text.
