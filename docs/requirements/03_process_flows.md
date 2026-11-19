# Retrospective Requirements Documentation: Business Process Flows & State Transitions

> **Document Type:** Retrospective Requirements Documentation  
> **Target System:** Vartalaap Banking Portal  
> **Source Base:** `/Users/adikansal2608/Desktop/Vartalaap Banking`  
> **Artifact Path:** `/docs/requirements/03_process_flows.md`  
> **Status:** Phase 4 Deliverable  

---

## 1. Current-State Process Flow (Before the Portal)

This process model reconstructs the manual, paper-based workflow previously used by public-sector and commercial bank branches. In accordance with project governance rules, each step is explicitly tagged as either **[From Author / Repo Fact]** (traceable to documented repository facts, such as the overview in `README.md#L14-L21`) or **[Assumed]** (standard operational banking procedure inferred to complete the physical flow).

```mermaid
flowchart TD
    Start(["Citizen Visits Branch"]) --> Step1["Step 1: Citizen requests statutory scheme paper form<br/><b>[From Author / Repo Fact]</b>"]
    Step1 --> Step2["Step 2: Citizen manually fills physical form and attaches paper KYC photocopies<br/><b>[From Author / Repo Fact]</b>"]
    Step2 --> Step3["Step 3: Branch Clerk accepts physical papers and verifies handwriting/documents<br/><b>[Assumed]</b>"]
    
    Step3 --> Step4{"Step 4: Are mandatory documents attached?<br/><b>[Assumed]</b>"}
    Step4 -- "No" --> Step4_Fail["Step 4a: Verbal request to citizen for missing photocopies<br/><b>[Assumed]</b>"]
    Step4_Fail --> Step2
    
    Step4 -- "Yes" --> Step5["Step 5: Clerk manually transcribes applicant data into physical branch register<br/><b>[From Author / Repo Fact]</b>"]
    Step5 --> Step6["Step 6: Physical file stored in branch holding cabinet awaiting verification batch<br/><b>[Assumed]</b>"]
    
    Step6 --> Step7["Step 7: Physical documents batched and transferred to Regional Office via courier/dispatch<br/><b>[Assumed]</b>"]
    Step7 --> Step8["Step 8: Regional Approver manually inspects physical papers against bank ledgers<br/><b>[From Author / Repo Fact]</b>"]
    
    Step8 --> Step9{"Step 9: Regional Approver Decision<br/><b>[From Author / Repo Fact]</b>"}
    Step9 -- "Reject" --> Step9_Rej["Step 9a: Physical file marked rejected or returned without systematic audit trail<br/><b>[From Author / Repo Fact]</b>"]
    Step9 -- "Approve" --> Step9_App["Step 9b: Manual physical stamp/signature applied to application<br/><b>[Assumed]</b>"]
    
    Step9_App --> Step10["Step 10: Approved paper file sent for manual Core Banking System ledger entry<br/><b>[Assumed]</b>"]
    Step9_Rej --> Step11["Step 11: Branch informed informally; citizen lacks written root-cause explanation<br/><b>[From Author / Repo Fact]</b>"]
    
    Step10 --> Step12["Step 12: Monthly branch registers manually compiled into physical reports<br/><b>[From Author / Repo Fact]</b>"]
    Step12 --> End(["Step 13: Management experiences multi-week reporting delays and data loss<br/><b>[From Author / Repo Fact]</b>"])
```

### Current-State Pain Point vs. Portal Resolution

| Step / Current-State Pain Point | Root Cause in Manual Process | How Vartalaap Banking Portal Resolves It | Code Traceability |
| :--- | :--- | :--- | :--- |
| **Data Entry Errors & Transcription Fatigue** (Steps 2, 5) | Branch staff manually copy applicant data from physical forms into handwritten paper registers. | Digital schema forms with HTML5 client-side type constraints, min/max lengths, and regex patterns (`pattern="^\d{12}$"`). | [`apy.html#L333-L336`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/apy.html#L333-L336), [`pmjjby.html#L399`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/pmjjby.html#L399) |
| **Physical Document Loss & Transit Overhead** (Steps 6, 7) | Paper KYC photocopies and mandates sit in physical cabinets and are couriered to regional offices. | In-browser digital file upload pipeline prefixing files with UUIDs and persisting them to `./uploads/` with instant web links. | [`AuthController.java#L347-L361`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AuthController.java#L347-L361) |
| **Lack of Rejection Audit Trails** (Steps 9a, 11) | Rejections happen via verbal feedback, sticky notes, or informal marks with no permanent record or reason given to the applicant. | System-enforced mandatory rejection remarks; decisions recorded with approver username and persisted to database. | [`approver_dashboard.html#L1375-L1383`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/approver_dashboard.html#L1375-L1383), `*Form.java#approverRemark` |
| **Severe Management Reporting Lag** (Steps 12, 13) | Regional management aggregates branch totals by manually consolidating paper ledgers over weeks. | Real-time Manager portal aggregating branch volumes in a single native SQL `GROUP BY` query with one-click Excel/CSV exports. | [`UserRepository.java#L23-L66`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/repository/UserRepository.java#L23-L66), [`ManagerController.java#L69-L101`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/ManagerController.java#L69-L101) |

---

## 2. Future-State Process Flow (With the Portal)

This cross-functional flow maps the end-to-end digital lifecycle across the four implemented system actors: **Maker (`USER`)**, **Checker (`APPROVER`)**, **Administrator (`ADMIN`)**, and **Manager (`MANAGER`)**.

```mermaid
sequenceDiagram
    autonumber
    actor Maker as Branch Staff (Maker)
    actor Checker as Approving Officer (Checker)
    actor Admin as System Administrator
    actor Manager as Regional Manager
    participant Portal as Vartalaap Web Client
    participant Controller as Spring Boot Controllers
    participant Service as Business & Compliance Engine
    participant DB as Relational Database

    %% Administrative Setup
    rect rgb(240, 244, 255)
    note right of Admin: Administrative Setup & Dynamic Form Tuning
    Admin->>Portal: Navigate to /admin (Form Configuration)
    Portal->>Controller: POST /admin/add-field or /delete-field
    Controller->>DB: Save dynamic configuration in form_config table
    end

    %% Application Submission
    rect rgb(240, 255, 240)
    note right of Maker: Application Intake & Document Ingestion
    Maker->>Portal: Open scheme form (e.g. /pmjjby, /apy, /kvp)
    Portal->>Controller: GET /<scheme>
    Controller->>DB: Fetch static active fields & branch dynamic fields
    DB-->>Portal: Render schema inputs & dynamic fields
    Maker->>Portal: Enter applicant details, attach KYC docs, submit
    Portal->>Controller: POST /submit<Scheme> (Multipart request)
    Controller->>Service: saveFile() -> Write file to ./uploads/<uuid>_<name>
    Controller->>Service: processDynamicFields() -> Serialize JSON to additional_data
    Controller->>DB: Insert record with status='Pending', submission_date=NOW()
    Controller-->>Portal: Redirect /dashboard (Filtered by Maker's branch)
    end

    %% Review and Approval
    rect rgb(255, 248, 240)
    note right of Checker: Verification & Maker-Checker Decisioning
    Checker->>Portal: Access /approver_dashboard
    Portal->>Controller: GET /approver_dashboard
    Controller->>Service: getAll<Scheme>Transactions()
    Service->>Service: checkCompliance() & checkSupportingDocuments()
    Service-->>Portal: Render queue with 'Compliant'/'Non-Compliant' badges
    Checker->>Portal: Click 'Review' modal -> Inspect docs & dynamic data
    alt Decision: Approve
        Checker->>Portal: Click 'Approve' (optional remark)
        Portal->>Controller: POST /decision (action='Approved')
        Controller->>DB: Update status='Approved', approver_remark
    else Decision: Reject / Investigate
        Checker->>Portal: Click 'Reject' / 'Investigate'
        Portal->>Portal: Enforce mandatory non-empty remark in modal
        Checker->>Portal: Submit explanatory remark
        Portal->>Controller: POST /decision (action='Rejected'/'Investigate')
        Controller->>DB: Update status, approver_remark
    end
    Controller-->>Portal: Refresh queue; UI locks finalized record from further edit
    end

    %% Executive Governance
    rect rgb(255, 240, 245)
    note right of Manager: Real-time Governance & Analytics
    Manager->>Portal: Access /manager_dashboard
    Portal->>Controller: GET /manager_dashboard
    Controller->>Service: getBranchRankings()
    Service->>DB: Execute native SQL GROUP BY query across 5 scheme tables
    DB-->>Controller: Return branch scorecard & total counts
    Controller-->>Portal: Render Chart.js volume pie charts & performance ranking table
    Manager->>Portal: Filter by scheme/branch -> Click 'Download Excel'
    Portal->>Controller: GET /manager/export/excel?scheme=...&branch=...
    Controller->>Service: ExportService.generateExcel() via Apache POI
    Controller-->>Manager: Stream downloadable .xlsx workbook
    end
```

### Future-State Pain Point vs. Portal Resolution

| Future-State Interaction | Operational Pain Point Addressed | System Mechanism | Code Traceability |
| :--- | :--- | :--- | :--- |
| **Dynamic Form Configuration** | Statutory scheme amendments previously required waiting for IT redeployments or database schema updates. | Zero-downtime dynamic engine; admin defines fields stored as JSON key-value pairs in `additional_data`. | [`FormConfig.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/model/FormConfig.java), [`AdminController.java#L159-L217`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AdminController.java#L159-L217) |
| **Pre-Audit Automated Screening** | Approvers spent hours calculating age brackets, pension contribution tables, and deposit floors manually. | Systematic automated compliance checking runs on form load, pre-tagging records as `Compliant` or `Non-Compliant`. | `ApyService.java#checkCompliance`, `PmjjbyService.java#checkCompliance`, `PmmyService.java#checkCompliance` |
| **Instant Document Previews** | Reviewers previously had to download full zip bundles or wait for physical paper couriers. | In-browser modal inspection with direct hyperlink routing to `./uploads/` files and dynamic data cards. | [`approver_dashboard.html#L1306-L1346`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/approver_dashboard.html#L1306-L1346) |
| **Executive Performance Visibility** | Regional managers had no visibility into branch application velocity or approver turnaround backlogs. | Real-time ranking scorecard executing a single SQL query with zero entity hydration overhead (~58x speedup). | [`UserRepository.java#L23-L66`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/repository/UserRepository.java#L23-L66), [`BENCHMARKS.md`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/BENCHMARKS.md) |

---

## 3. Application Status State Machine

This state machine details every lifecycle state, allowed trigger, and transition implemented in the codebase across all five scheme entities (`apyForm`, `pmjjbyForm`, `pmsbyForm`, `kvpForm`, `pmmyForm`).

```mermaid
stateDiagram-v2
    [*] --> Pending: Form Submission (Maker triggers form.onCreate())
    
    state "Pending" as Pending {
        [*] --> QueuedForReview
        QueuedForReview --> ComplianceEvaluated: Automated checkCompliance() executes
        ComplianceEvaluated --> ModalInspected: Checker clicks 'Review'
    }

    Pending --> Approved: Checker selects 'Approve' (POST /decision, action='Approved')
    Pending --> Rejected: Checker selects 'Reject' with Mandatory Remark (POST /decision, action='Rejected')
    Pending --> Investigate: Checker selects 'Investigate' with Mandatory Remark (POST /decision, action='Investigate')

    state "Approved" as Approved {
        [*] --> ApprovedLocked
        ApprovedLocked --> Exportable: Visible in Manager Analytics & Reports
    }

    state "Rejected" as Rejected {
        [*] --> RejectedLocked
        RejectedLocked --> RemarkVisibleToMaker: Explanatory remark visible on Maker Dashboard
    }

    state "Investigate" as Investigate {
        [*] --> InvestigateLocked
        InvestigateLocked --> UnderAuditReview: Flagged for compliance inspection
    }

    Approved --> [*]: Final State (UI Decision Locked)
    Rejected --> [*]: Final State (UI Decision Locked)
    Investigate --> [*]: Final State (UI Decision Locked)
```

### State Transition Authority Matrix

| Transition | Initial State | Final State | Triggering Actor | HTTP Endpoint & Payload | Database Action | Code Citation |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Initiate Intake** | `[None]` | `Pending` | Maker (`USER`) | `POST /submit<Scheme>` (Form data + Files) | Sets `status = "Pending"`, `submissionDate = NOW()`, `submittedBy = user` via `form.onCreate()` | [`apyForm.java#L42-L46`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/model/apyForm.java#L42-L46), [`AuthController.java#L165`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AuthController.java#L165) |
| **Sanction / Approve** | `Pending` | `Approved` | Checker (`APPROVER`) | `POST /decision` (`action="Approved"`, `remark=<optional>`) | Updates `status = "Approved"`, persists `approverRemark` | [`AuthController.java#L467-L504`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AuthController.java#L467-L504), [`ApyService.java#L114`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/service/ApyService.java#L114) |
| **Reject Defective** | `Pending` | `Rejected` | Checker (`APPROVER`) | `POST /decision` (`action="Rejected"`, `remark=<mandatory>`) | Updates `status = "Rejected"`, persists mandatory `approverRemark` | [`approver_dashboard.html#L1375-L1383`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/approver_dashboard.html#L1375-L1383) |
| **Escalate / Audit** | `Pending` | `Investigate` | Checker (`APPROVER`) | `POST /decision` (`action="Investigate"`, `remark=<mandatory>`) | Updates `status = "Investigate"`, persists mandatory `approverRemark` | [`approver_dashboard.html#L1375-L1383`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/approver_dashboard.html#L1375-L1383) |

### Status Lifecycle Pain Point vs. Portal Resolution

| Lifecycle Step | Manual Process Pain Point | Portal Resolution | Code Citation |
| :--- | :--- | :--- | :--- |
| **Intake Initialization** | Applications remained in unverified piles; date of receipt was often disputed or unrecorded. | Deterministic initialization to `Pending` stamped with server-side `LocalDate.now()` and authenticated `submittedBy` identifier. | [`apyForm.java#L42-L46`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/model/apyForm.java#L42-L46), [`AuthController.java#L165`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AuthController.java#L165) |
| **Status Transparency** | Branches had to call regional checkers to ask whether an application had been approved or lost. | Real-time status badges (`status-pending`, `status-approved`, `status-rejected`, `status-investigate`) visible on Maker dashboard. | [`dashboard.html#L640-L676`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/dashboard.html#L640-L676) |
| **Tampering Post-Approval** | Physical application files could be altered or substituted after manager signoff. | UI-level immutability locking; once status is not `Pending`, decision controls are hidden and remark field is forced to read-only. | [`approver_dashboard.html#L1241-L1279`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/approver_dashboard.html#L1241-L1279) |

---

## 4. Exception & Failure Workflows

The portal handles three distinct operational exception pathways: validation failures at intake, rejection decisioning with mandatory audit remarks, and post-rejection resubmissions.

```mermaid
flowchart TD
    subgraph Exception1["Exception Flow 1: Client & Server Validation Failure"]
        V_Start(["Maker Clicks Submit Registration"]) --> V_HTML{"HTML5 checkValidity() Pass?<br/>(Regex, Required, Min/Max)"}
        V_HTML -- "No" --> V_Modal["Show Custom Modal Alert:<br/>'Please fill all mandatory fields marked with a red star (*)'"]
        V_Modal --> V_Stay["Submission blocked; user remains on form with intact inputs"]
        V_HTML -- "Yes" --> V_Post["HTTP Multipart POST dispatched to Controller"]
        V_Post --> V_ServCheck{"Service Compliance Evaluation<br/>(checkCompliance)"}
        V_ServCheck -- "Failed Checks" --> V_NonComp["Application persisted but flagged 'Non-Compliant' for Approver"]
        V_ServCheck -- "Passed Checks" --> V_Comp["Application persisted and flagged 'Compliant' for Approver"]
    end

    subgraph Exception2["Exception Flow 2: Rejection with Mandatory Remarks"]
        R_Start(["Checker Clicks 'Reject' or 'Investigate'"]) --> R_Check{"Is approverRemark textarea<br/>empty or whitespace?"}
        R_Check -- "Yes (Empty)" --> R_Alert["Trigger Custom Modal Alert:<br/>'Please enter a remark explaining the status.'"]
        R_Alert --> R_Block["Submission blocked; Modal remains open for input"]
        R_Check -- "No (Provided)" --> R_Confirm["Open Confirmation Dialog:<br/>'Are you sure you want to mark this as [Action]?'"]
        R_Confirm --> R_Exec["executeSubmit() triggers POST /decision"]
        R_Exec --> R_DB["Database updates status and stores immutable approverRemark"]
        R_DB --> R_Lock["UI renders locked badge; review buttons disabled"]
    end

    subgraph Exception3["Exception Flow 3: Remediation & Resubmission Pathway"]
        S_Start(["Maker Views Dashboard"]) --> S_View["Maker inspects 'Rejected' or 'Investigate' application"]
        S_View --> S_Read["Maker reads Checker's explanation in 'Approver Remark' column"]
        S_Read --> S_Remediate["Maker obtains corrected data/document from citizen"]
        S_Remediate --> S_Action{"Can Maker edit existing row?<br/>(Codebase Analysis)"}
        S_Action -- "Existing Record Edit" --> S_NoEdit["NOT BUILT: Portal has no edit/update endpoint for scheme forms"]
        S_Action -- "New Submission" --> S_NewApp["Maker navigates to scheme form and submits new application"]
        S_NewApp --> S_NewPend["New row created in database with fresh ID and status='Pending'"]
    end
```

### Exception Workflows Pain Point vs. Portal Resolution

| Exception Workflow | Current-State Manual Defect | Portal Resolution | Code Reference |
| :--- | :--- | :--- | :--- |
| **Validation Failures at Intake** | Illegible or incomplete paper forms submitted to checkers, wasting days before being rejected. | Client-side pattern enforcement (`pattern="^\d{12}$"`, `^\d{10}$"`) intercepts bad data instantly before network submission. | [`apy.html#L335, L359`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/apy.html#L335) |
| **Arbitrary Rejections Without Audit** | Applications rejected without reason, causing citizen friction, regulatory complaints, and zero institutional learning. | Client validation blocks rejection requests unless a detailed explanatory remark is provided in the modal. | [`approver_dashboard.html#L1378-L1382`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/approver_dashboard.html#L1378-L1382) |
| **Resubmission Deficiencies** | Citizens had to restart entire physical paperwork cycles from scratch with no reference to the prior rejection reason. | Maker reads exact defect in the "Approver Remark" column, corrects the specific issue, and initiates a clean enrollment. | [`dashboard.html#L640, L676`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/dashboard.html#L640) |
| **Application Immutability Gap** | In the manual system, physical rejection marks could be erased or overridden informally. | Finalized decisions lock down the review modal controls and display a `"🔒 Final Decision: [status]"` notice. | [`approver_dashboard.html#L1241-L1279`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/approver_dashboard.html#L1241-L1279) |
