# BAI ONE — Enterprise Super App Blueprint

**Repository:** `NatasAngin/SCM-AUTOMATION`  
**Target branch:** `cloudflare-migration`  
**Deployment boundary:** Cloudflare Preview only; Production and `main` remain untouched until explicitly approved.  
**Product scope:** All PT BAI departments, with hybrid department workspaces and cross-department access according to authorization.  
**Platform direction:** Responsive web for desktop and mobile; PWA/mobile-app packaging can be considered later.

## 1. Product vision

**BAI ONE — One Platform. Connected Operations. Smarter Decisions.**

BAI ONE is the unified enterprise workspace for procurement, sourcing, contract management, approvals, business documents, and AI-powered operational intelligence. It should connect the workflows and information that belong to this product scope without becoming a replacement for every corporate system.

The experience should feel like one application: one sign-in, consistent navigation, shared notifications, common search, role-aware dashboards, and connected records across modules.

## 2. Confirmed scope

The product is intended for use across PT BAI departments. Access is hybrid:
- Each department can have its own workspace and relevant operational views.
- Authorized roles can access cross-department workflows and reporting.
- Cross-department visibility must be enforced by server-side authorization, not merely hidden in the UI.

### Included modules

| Module | Scope |
|---|---|
| Dashboard & Workspace | Role-aware overview, assigned tasks, pending approvals, deadlines, alerts, and key metrics |
| Procurement & Sourcing | Sourcing requests, procurement pipeline, RFQ/quotation records where supported, evaluation workflow, and KAK |
| Contract Management | Contract drafts, review, lifecycle status, key dates, obligations, change orders/addenda, and SLA-related tracking |
| Vendor Management (existing vendors only) | Vendor directory/reference data, vendor-related sourcing and contract links, and vendor performance records; no vendor self-registration or registration workflow |
| Approval & Workflow | Configurable approval stages, task assignment, authorized delegation, status tracking, reminders, and audit trail |
| Document Center | KAK, contract and procurement documents, templates, document metadata, version/reference tracking, and authorized archive access |
| AI Intelligence | Natural-language search and analysis over authorized application records, summaries, evidence-linked insights, risk indicators, and draft assistance |

### Explicitly excluded

These are not part of the BAI ONE delivery scope unless the product owner explicitly changes the decision:
- Vendor registration / vendor onboarding.
- IT Operations, IT Service Desk, incident management, and IT service requests.
- Asset Management and inventory/maintenance management.
- Finance integration.
- HR integration.

Vendor Management is limited to working with existing vendor records and related performance information. It does not include a registration portal or onboarding workflow.

## 3. Shared platform capabilities

These are platform foundations rather than separate business modules:
- Single sign-on/session experience within this application.
- Role-based access control (RBAC) and department-aware authorization.
- Hybrid workspace navigation.
- Global search over records the current user is allowed to access.
- Shared notifications and task inbox.
- Consistent audit events for sensitive actions and workflow transitions.
- Responsive layouts for desktop, tablet, and mobile browsers.
- Common UI patterns, status vocabulary, and record history.

## 4. Roles and access model

Implement authorization as a combination of role, department, record ownership, and explicitly granted cross-department scope.

Proposed access principles:
1. A user sees only records permitted by their role and department scope.
2. Record ownership restrictions remain in force wherever the existing business rules require them.
3. Department heads and other authorized approvers may see records within their assigned approval or oversight scope.
4. Enterprise-wide dashboards and cross-department analytics require an explicit permission.
5. Vendor reference data may be shared where needed by procurement/contract workflows, but sensitive performance details remain permission-controlled.
6. Every API endpoint enforces access on the server before returning or changing data.
7. The UI must not be treated as a security boundary.

Final role names, approval limits, and department mappings must be aligned with PT BAI's approved organization structure before production release.

## 5. Information architecture

Suggested primary navigation:
1. Home
2. Procurement & Sourcing
3. KAK
4. Contracts
5. Vendors
6. Approvals
7. Documents
8. AI Intelligence
9. Reports & Insights
10. Administration (authorized administrators only)

Navigation items should be filtered by permission. Avoid displaying excluded modules as empty or disabled menu items.

## 6. Connected business flows

### Procurement to contract
Sourcing request → procurement review → KAK preparation → evaluation/approval → contract draft → contract review/approval → active contract.

### Contract obligations
Active contract → obligations and key dates → reminders/escalations → completion evidence/status → contract history.

### Vendor performance
Existing vendor reference → linked sourcing/contract activity → recorded performance evidence → authorized performance summary.

### Approval
Business record submitted → workflow stage assigned → approver decision/comment → next stage or returned revision → final status and audit history.

### AI-assisted insight
User question → authentication and permission check → intent classification → allow-listed read-only data retrieval → evidence validation → response with source references and Fact/Inference/Recommendation separation.

## 7. AI Intelligence principles

AI is an assistant for analysis and drafting, not an autonomous decision-maker.

Initial capabilities:
- Ask questions about sourcing, KAK, contracts, obligations, approvals, and existing vendor performance.
- Summarize a selected record or authorized group of records.
- Identify missing fields, upcoming deadlines, overdue obligations, and approval bottlenecks.
- Highlight potential contract/procurement risks with the evidence and method stated.
- Draft summaries, report text, and proposed KAK/contract content for human review.

Mandatory controls:
- Retrieve only records the current user is authorized to access.
- Use fixed, allow-listed, parameterized data tools; never allow model-generated arbitrary SQL.
- Show record references and distinguish Fact, Inference, and Recommendation.
- State when source data is incomplete or unavailable.
- Do not let AI approve procurement, select winning vendors, sign contracts, or change official records autonomously.
- Require explicit user confirmation and normal authorization for any future write action.
- Use Cloudflare Workers AI initially. External providers require company approval before confidential company data is sent to them.

## 8. Technical direction

Retain the current isolated Cloudflare migration architecture:
- Frontend: responsive web application.
- Backend: Cloudflare Worker API (TypeScript).
- Structured operational data: Cloudflare D1.
- Static application assets: Worker Assets.
- AI: provider adapter, starting with Workers AI.
- Authentication and authorization: server-side session validation, RBAC, department scope, and record ownership.
- No Cloudflare R2 dependency. Do not introduce binary document storage or large-scale vector indexing without a separately approved storage design.

The existing PHP/XAMPP application in the parent `scm/` directory must remain intact. Cloudflare implementation remains under `scm/cloudflare/`.

## 9. Delivery roadmap

### Stage 0 — Product and security foundation
- Confirm organization/department mapping and role matrix.
- Inspect and document current frontend/API/database behavior.
- Establish shared navigation, responsive shell, dashboard, notifications, audit conventions, and authorization helpers.
- Define migration and regression-test strategy.

**Exit gate:** existing SCM functions remain stable; server-side access tests pass.

### Stage 1 — Core SCM workspace
- Procurement & Sourcing.
- KAK workflow.
- Existing Vendor Management records.
- Contract Management and obligations.
- Approval & Workflow.
- Document Center metadata and authorized access.

**Exit gate:** connected end-to-end procurement-to-contract workflows work with correct permissions.

### Stage 2 — AI Intelligence
- Provider abstraction and Workers AI adapter.
- Read-only D1 tools for approved SCM data.
- Evidence-linked answers and summaries.
- Contract/KAK completeness and risk review.
- Audit, rate limits, and cross-user/department isolation tests.

**Exit gate:** AI answers are grounded in authorized records, cite evidence, and do not perform autonomous approvals or writes.

### Stage 3 — Enterprise workspace refinement
- Department-specific dashboards and workspaces.
- Cross-department oversight views for explicitly authorized roles.
- Global search, task inbox, notifications, and reporting improvements.
- Mobile-responsive refinement and accessibility.

**Exit gate:** user acceptance across representative departments and roles.

### Stage 4 — Controlled rollout
- Preview acceptance testing.
- Data migration/reconciliation plan where required.
- User training and operating procedures.
- Security review and production-readiness sign-off.

**Exit gate:** explicit business and technical approval before any production deployment or merge to `main`.

## 10. Non-goals and release boundaries

- No vendor registration or onboarding.
- No IT Operations / Service Desk.
- No Asset Management.
- No Finance or HR integrations.
- No R2 requirement.
- No production deployment or changes to `main` as part of this blueprint.
- No claims of completion until implementation, tests, and Preview behavior are verified.

## 11. Immediate next implementation actions

1. Compare this blueprint with the current Worker, frontend, and D1 migrations on `cloudflare-migration`.
2. Produce a gap list separating existing capabilities, incomplete capabilities, and new work.
3. Confirm the department/role matrix with the product owner.
4. Implement the shared responsive workspace and module navigation without removing existing working SCM functions.
5. Harden and test authorization before enabling cross-department views or AI retrieval.
6. Implement in small commits on `cloudflare-migration`; validate locally/CI and deploy Preview only after explicit confirmation.

**Decision record:** The exclusions in Section 2 are confirmed product-scope decisions and must be respected in subsequent design and implementation unless explicitly revised by the product owner.
