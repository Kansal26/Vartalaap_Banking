# Retrospective Requirements Documentation: User Acceptance Testing (UAT) Scenarios & Change Impact Analysis

> **Document Type:** Retrospective Requirements Documentation  
> **Target System:** Vartalaap Banking Portal  
> **Source Base:** `/Users/adikansal2608/Desktop/Vartalaap Banking`  
> **Artifact Path:** `/docs/requirements/05_uat_and_change_impact.md`  
> **Status:** Phase 6 Deliverable  

---

## 1. User Acceptance Testing (UAT) Scenarios

The following test scenarios are derived directly from the Acceptance Criteria defined in [`02_user_stories.md`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md). In strict adherence to project rules, **no test scenario is marked as executed unless recorded execution evidence exists in the repository**. 

*Execution Status Key:*
* **Executed & Recorded:** Formally logged in repository logs/artifacts (applicable only to `UAT-MGR-02` / `US-034` documented in [`BENCHMARKS.md`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/BENCHMARKS.md) and [`benchmark_run_1.log`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/benchmark_run_1.log)).
* **Awaiting UAT Execution:** Derived from code requirements, but no execution log exists in the repository.

---

### 1.1 Epic 1: Application Submission (Maker / User)

| UAT ID | Scenario Name | Test Steps | Expected Result | Linked Story | Execution Status |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **UAT-SUB-01** | Happy Path APY Application Submission | 1. Log in with Maker credentials (Username, Password).<br/>2. Navigate to `/apy`.<br/>3. Fill mandatory fields: Customer Name, Age, Aadhaar Card Number (12 digits), Pension Tier, Contribution Amount, and Mobile Number (10 digits).<br/>4. Attach valid PDF files for Aadhaar Document, PAN Card Document, and Cancelled Cheque Document.<br/>5. Click "Submit Registration". | Application is created in database `apy_form` with `status="Pending"`, `submissionDate=currentDate`, `submittedBy` set to the Maker's username, and valid file paths in `./uploads/`. User is redirected to `/dashboard` with a success alert. | [`US-001`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md#us-001-standard-apy-application-submission), [`US-003`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md#us-003-apy-supporting-kyc-document-upload) | Awaiting UAT Execution |
| **UAT-SUB-02** | APY Form Client-Side Validation Failure | 1. Navigate to `/apy`.<br/>2. Enter an invalid Aadhaar Card Number (< 12 digits) and leave Customer Name empty.<br/>3. Click "Submit Registration". | HTML5 form validation intercepts submission. Custom modal displays `"Please fill all mandatory fields marked with a red star (*)"`. No HTTP request is dispatched; form data is retained. | [`US-002`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md#us-002-apy-input-validation--malformed-data-handling) | Awaiting UAT Execution |
| **UAT-SUB-03** | PMJJBY Complete Submission with Mandatory Consents | 1. Log in with Maker credentials.<br/>2. Navigate to `/pmjjby`.<br/>3. Fill customer details: Full Name, Age, Aadhaar Card Number (12 digits), Bank Account Number, IFSC Code, PAN Card Number, and Mobile Number (10 digits).<br/>4. Check both consent checkboxes.<br/>5. Upload `consentDoc` and `autoDebitDoc`.<br/>6. Click "Submit Registration". | Application is saved in `pmjjby_form` with `amount="436"`, `status="Pending"`. IFSC and PAN are stored in `additional_data` JSON. Maker is redirected to `/dashboard` with success notification. | [`US-005`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md#us-005-pmjjby-registration-with-mandatory-consent--mandate-proof), [`US-007`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md#us-007-structured-storage-of-pmjjby-ifsc--pan) | Awaiting UAT Execution |
| **UAT-SUB-04** | PMJJBY Missing Mandatory Auto-Debit Mandate | 1. Navigate to `/pmjjby`.<br/>2. Fill all text fields and upload `consentDoc`, but leave `autoDebitDoc` file input empty.<br/>3. Click "Submit Registration". | Browser enforces HTML `required` on `autoDebitDoc` input. Submission is blocked; no database record is created. | [`US-006`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md#us-006-pmjjby-submission-missing-mandatory-consent--mandate) | Awaiting UAT Execution |
| **UAT-SUB-05** | PMSBY Registration and Mobile Input Dropping | 1. Log in with Maker credentials.<br/>2. Navigate to `/pmsby`.<br/>3. Fill form including valid Mobile Number (10 digits).<br/>4. Submit form successfully.<br/>5. Inspect database row in `pmsby_form`. | Application is created with `amount="20"`, `status="Pending"`. *Observation:* Column `mobile_number` does not exist in `pmsby_form`, and input omits `name="mobileNumber"`; mobile number is dropped. | [`US-008`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md#us-008-pmsby-registration-submission), [`US-009`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md#us-009-pmsby-customer-mobile-number-persistence) | Awaiting UAT Execution |
| **UAT-SUB-06** | KVP Minimum Deposit Boundary Check | 1. Log in as Maker.<br/>2. Navigate to `/kvp`.<br/>3. Enter `Deposit Amount="500"`.<br/>4. Attempt submission. | Client-side input attribute `min="1000"` triggers browser validation error, preventing submission of values below ₹1,000. | [`US-011`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md#us-011-kvp-deposit-below-minimum-statutory-limit) | Awaiting UAT Execution |
| **UAT-SUB-07** | Mudra (PMMY) Ingestion with Mandatory Geotagged Photo | 1. Log in as Maker.<br/>2. Navigate to `/pmmy`.<br/>3. Fill enterprise details with category `"Shishu"` and `Loan Amount="45000"`.<br/>4. Attach sample image to `geotaggedPhoto`.<br/>5. Submit form. | Application is created in `pmmy_form` with path `/uploads/<uuid>_image.jpg` stored in `geotaggedPhotoPath`. | [`US-012`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md#us-012-mudra-loan-application-with-mandatory-geotagged-photo) | Awaiting UAT Execution |
| **UAT-SUB-08** | Duplicate Aadhaar Submission Verification | 1. Submit an APY application with a specific Aadhaar Card Number.<br/>2. Submit a second APY application with the identical Aadhaar Card Number. | *Current Defect:* Both applications are saved with distinct primary keys. System lacks unique constraints on Aadhaar numbers. | [`US-004`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md#us-004-duplicate-apy-application-detection) | Awaiting UAT Execution |
| **UAT-SUB-09** | Maker Dashboard Branch Data Isolation | 1. Log in with Maker credentials for Branch A.<br/>2. Navigate to `/dashboard`.<br/>3. Inspect table rows. | Only applications submitted by the logged-in Maker for Branch A are displayed. Applications submitted by Makers from Branch B are strictly excluded. | [`US-016`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md#us-016-branch-submission-data-isolation) | Awaiting UAT Execution |

---

### 1.2 Epic 2: Review and Approval (Checker / Approver)

| UAT ID | Scenario Name | Test Steps | Expected Result | Linked Story | Execution Status |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **UAT-CHK-01** | Multi-Branch Centralized Review Queue | 1. Log in with Approver credentials (Username, Password).<br/>2. Navigate to `/approver_dashboard`. | Queue displays pending applications from all branches with Request ID, Branch Name, Compliance Badge, and Document Presence Badge. | [`US-017`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md#us-017-multi-scheme-approver-queue-access) | Awaiting UAT Execution |
| **UAT-CHK-02** | In-Browser Document Inspection & Dynamic Data Review | 1. On `/approver_dashboard`, click "Review" on an application with dynamic fields and uploaded KYC files. | Review modal opens. Parsed dynamic fields render as structured info-cards. Clickable hyperlinks display for uploaded Aadhaar, PAN, and Cheque files. Missing files display red `"❌ Not Uploaded"` badge. | [`US-018`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md#us-018-in-browser-document--dynamic-data-inspection) | Awaiting UAT Execution |
| **UAT-CHK-03** | Automated Compliance Calculation for PMJJBY Over-Age | 1. Ingest PMJJBY application with `Age=55`.<br/>2. Inspect record on `/approver_dashboard`. | Compliance column displays red badge `"Non-Compliant"` (violates statutory age range 18–50). | [`US-019`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md#us-019-automated-compliance-check-display) | Awaiting UAT Execution |
| **UAT-CHK-04** | APY Intermediate Age False Non-Compliance Check | 1. Ingest APY application with an intermediate eligible age (e.g., Age 22, Pension Tier ₹1,000, Contribution ₹60).<br/>2. Inspect record on `/approver_dashboard`. | *Current Defect:* Compliance column displays `"Non-Compliant"` even though applicant is legally eligible, because lookup table only checks ages 18, 20, 25, 30, 35, 40. | [`US-020`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md#us-020-comprehensive-apy-intermediate-age-compliance-matrix) | Awaiting UAT Execution |
| **UAT-CHK-05** | Application Approval Happy Path | 1. In review modal, enter optional remark `"All documents verified"`.<br/>2. Click "Approve".<br/>3. Confirm dialog. | Application status updates to `"Approved"`. Queue reloads. Row displays green `"Approved"` badge. | [`US-021`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md#us-021-application-approval) | Awaiting UAT Execution |
| **UAT-CHK-06** | Rejection Blocking Without Explanatory Remarks | 1. Open review modal.<br/>2. Leave remark input empty.<br/>3. Click "Reject" or "Investigate". | Submission is blocked. Alert modal displays `"Please enter a remark explaining the rejected status."` Status remains `Pending`. | [`US-022`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md#us-022-mandatory-remark-enforcement-on-rejection--investigation) | Awaiting UAT Execution |
| **UAT-CHK-07** | Rejection Submission with Mandatory Remarks | 1. Open review modal.<br/>2. Enter remark `"Aadhaar document blurred; address illegible"`.<br/>3. Click "Reject" and confirm. | Application status updates to `"Rejected"`. Explanatory remark is persisted and immediately visible on Maker's `/dashboard`. | [`US-022`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md#us-022-mandatory-remark-enforcement-on-rejection--investigation) | Awaiting UAT Execution |
| **UAT-CHK-08** | Decision Immutability UI Lock | 1. On `/approver_dashboard`, click "Review" on an already `"Approved"` or `"Rejected"` record. | Action footer is hidden. Remark input is forced to `readOnly` with placeholder `"Decision already finalized."`. Locked banner displays `"🔒 Final Decision: [status]"`. | [`US-023`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md#us-023-decision-immutability--re-decision-locking) | Awaiting UAT Execution |

---

### 1.3 Epic 3: Form Administration (Admin)

| UAT ID | Scenario Name | Test Steps | Expected Result | Linked Story | Execution Status |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **UAT-ADM-01** | Adding a Branch-Scoped Dynamic Field | 1. Log in with Administrator credentials (Username, Password).<br/>2. Navigate to `/admin` -> "Form Configuration".<br/>3. Select Scheme `"APY"`, Label `"Nominee Relationship"`, Field Name `"nomineeRelation"`, Type `"text"`.<br/>4. Submit form. | Record added to `form_config` with `static_field=false`, `enabled=true`. The new field immediately renders on the APY registration form for that branch. | [`US-024`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md#us-024-adding-a-branch-scoped-dynamic-form-field) | Awaiting UAT Execution |
| **UAT-ADM-02** | Soft Disabling Core Static Form Field | 1. On `/admin` -> "Form Configuration", find static field `"PAN Card Number"` under PMSBY.<br/>2. Click "Remove". | `FormConfig.enabled` updates to `false`. Field status changes to `"● Removed"`. Field disappears from `/pmsby` form without database column deletion. | [`US-027`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md#us-027-soft-disabling-core-static-fields) | Awaiting UAT Execution |
| **UAT-ADM-03** | Re-Enabling Disabled Static Form Field | 1. On `/admin` -> "Form Configuration", find disabled field `"PAN Card Number"`.<br/>2. Click "Re-enable". | `FormConfig.enabled` updates to `true`. Field reappears on `/pmsby` form. | [`US-028`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md#us-028-re-enabling-disabled-core-static-fields) | Awaiting UAT Execution |
| **UAT-ADM-04** | User Creation and Outbox Verification | 1. On `/admin` -> "User Updation", submit valid user creation fields: Username, Email, Role, and Branch.<br/>2. Inspect System Outbox tab. | User created with BCrypt-hashed password. Copyable temporary password displays in UI. System Outbox displays entry with subject `"Welcome to Vartaalap Banking Portal..."` and status `SENT` or `FAILED`. | [`US-029`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md#us-029-user-creation--temporary-password-dispatch), [`US-032`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md#us-032-inspecting-outbound-notifications) | Awaiting UAT Execution |
| **UAT-ADM-05** | Preventing Deletion of Admin Users | 1. On `/admin` user table, attempt to delete user with `role="ADMIN"`. | Deletion is aborted. Flash error displays `"Cannot delete an ADMIN user!"`. Admin account remains intact. | [`US-031`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md#us-031-deleting-user-accounts-with-safeguards) | Awaiting UAT Execution |

---

### 1.4 Epic 4: Reporting and Analytics (Manager)

| UAT ID | Scenario Name | Test Steps | Expected Result | Linked Story | Execution Status |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **UAT-MGR-01** | Executive Performance Charts & Rankings | 1. Log in with Manager credentials (Username, Password).<br/>2. Navigate to `/manager_dashboard`. | Page renders aggregate volume pie chart and bar chart. Table ranks all active branches by `Total Score DESC`, displaying individual counts for APY, PMJJBY, PMSBY, KVP, and PMMY. | [`US-033`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md#us-033-network-wide-scheme-volume-analytics), [`US-034`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md#us-034-real-time-branch-performance-rankings-scorecard) | Awaiting UAT Execution |
| **UAT-MGR-02** | Analytics Query Parity & Benchmark Execution | 1. Execute `mvn test -Dtest=AnalyticsBenchmarkTest`.<br/>2. Execute `mvn test -Dtest=AnalyticsParityTest`. | Tests assert exact count parity across 50,000 synthetic rows. Verified native SQL query reduces execution time from ~54ms to ~0.92ms (~58x speedup) with 0 entity loads. | [`US-034`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md#us-034-real-time-branch-performance-rankings-scorecard) | **Executed & Recorded** ([`BENCHMARKS.md`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/BENCHMARKS.md)) |
| **UAT-MGR-03** | Multi-Scheme Filtered Excel Report Export | 1. On `/manager_dashboard`, select Scheme `"PMJJBY"` and Branch `"Meerut City"`.<br/>2. Click "Download Excel (.xlsx)". | Browser downloads `applications_report_PMJJBY_Meerut_City.xlsx`. Excel workbook contains bold headers and formatted rows with customer name, scheme, status, and remarks. | [`US-035`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md#us-035-filtered-excel-report-export-xlsx) | Awaiting UAT Execution |
| **UAT-MGR-04** | Multi-Scheme Filtered CSV Export | 1. On `/manager_dashboard`, select Scheme `"All"` and Branch `"All"`.<br/>2. Click "Download CSV (.csv)". | Browser downloads `applications_report.csv` as RFC-compliant CSV with commas and quotation marks properly escaped. | [`US-036`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md#us-036-filtered-csv-data-export) | Awaiting UAT Execution |

---

### 1.5 Epic 5: Access Control, Identity & Security (All Roles)

| UAT ID | Scenario Name | Test Steps | Expected Result | Linked Story | Execution Status |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **UAT-SEC-01** | Role-Based Redirection on Authentication | 1. Log in with `ADMIN` credentials $\rightarrow$ redirected to `/admin`.<br/>2. Log in with `USER` credentials $\rightarrow$ redirected to `/dashboard`.<br/>3. Log in with `APPROVER` credentials $\rightarrow$ redirected to `/approver_dashboard`.<br/>4. Log in with `MANAGER` credentials $\rightarrow$ redirected to `/manager_dashboard`. | Each user lands strictly on their designated dashboard via `/role-redirect`. | [`US-037`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md#us-037-secure-form-login--role-redirection) | Awaiting UAT Execution |
| **UAT-SEC-02** | Manager Endpoint Role Authorization Guard | 1. Authenticate as Maker (`ROLE_USER`).<br/>2. Directly navigate to `/manager_dashboard`. | Spring Security intercepts request via `.requestMatchers("/manager_dashboard").hasRole("MANAGER")` and returns HTTP 403 Forbidden. | [`US-039`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md#us-039-enforcing-url-level-role-authorization-guards) | Awaiting UAT Execution |
| **UAT-SEC-03** | Privileged Admin Route Authorization Bypass Check | 1. Authenticate as Maker (`ROLE_USER`).<br/>2. Directly navigate to `/admin`. | *Current Vulnerability:* Maker accesses the Admin portal because `SecurityConfig.java` omits `.hasRole("ADMIN")` on `/admin/**`. | [`US-039`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md#us-039-enforcing-url-level-role-authorization-guards) | Awaiting UAT Execution |
| **UAT-SEC-04** | Self-Service Bank Admin Registration | 1. Navigate to `/register` (or Register tab on `/login`).<br/>2. Enter unique username, email, password, and Bank Name.<br/>3. Submit form. | Account created with `role="ADMIN"`, `branch=bankName`. User redirected to `/login` with confirmation message. | [`US-040`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md#us-040-self-service-branch-administrator-registration) | Awaiting UAT Execution |
| **UAT-SEC-05** | Password Reset OTP Flow & 5-Minute Expiry | 1. Initiate password reset on `/forgot-password` with email and current password.<br/>2. Verify 6-digit OTP received via email.<br/>3. Submit OTP on `/verify-otp`.<br/>4. Enter and confirm new password on `/reset-password`. | Password is reset and re-encoded with BCrypt. Submitting an OTP after 5 minutes returns error `"Invalid or expired OTP!"`. | [`US-042`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md#us-042-otp-generation-for-password-recovery), [`US-043`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md#us-043-otp-verification--expiry-handling) | Awaiting UAT Execution |
| **UAT-SEC-06** | True Forgotten Password Permanent Lockout Verification | 1. User attempts to reset password on `/forgot-password`.<br/>2. User inputs valid email but cannot supply `currentPassword`. | *Current Defect:* Controller enforces `passwordEncoder.matches(currentPassword, ...)`. System blocks recovery, permanently locking out users who forgot their password. | [`US-044`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md#us-044-true-forgotten-password-recovery-without-current-password) | Awaiting UAT Execution |

---

## 2. Worked Change-Request Impact Analysis

### Change Request Specification
* **Change Request ID:** `CR-01`
* **Title:** Mandate Udyam Registration Number (`udyamRegNumber`) and Certificate Upload for Pradhan Mantri Mudra Yojana (PMMY)
* **Business Justification:** In compliance with revised Ministry of Micro, Small and Medium Enterprises (MSME) statutory guidelines, all micro-enterprises seeking Mudra loans (Kishore and Tarun categories) must hold an active Udyam Registration Number (format: `UDYAM-XX-00-0000000`) and upload a digital copy of the Udyam Certificate to qualify for interest subvention and government credit guarantees.
* **Architecture Strategy Comparison:**
  * **Strategy A (Dynamic Form Engine):** Admin adds `udyamRegNumber` as a dynamic field via `/admin/add-field`.
    * *Limitation:* Dynamic fields cannot enforce scheme-specific statutory compliance logic (e.g., mandatory for Kishore/Tarun, optional for Shishu), cannot add new `MultipartFile` document uploads, and cannot be added as columns to the native SQL ranking or POI export queries.
  * **Strategy B (Core Schema & Pipeline Enhancement - Recommended):** Extend core entity, form template, service compliance engine, and export pipeline.

---

### Comprehensive Impact Assessment

```mermaid
graph TD
    CR["CR-01: Mandatory Udyam Registration on PMMY"]
    
    subgraph UI["UI & Templates Layer"]
        T1["pmmy.html<br/>(Add Udyam Input & Doc Upload)"]
        T2["approver_dashboard.html<br/>(Add Udyam Doc Preview & Info Card)"]
    end
    
    subgraph Model["Entity & DTO Layer"]
        M1["pmmyForm.java<br/>(+udyamRegNumber, +udyamDocPath)"]
        M2["PmmyDTO.java<br/>(+udyamRegNumber, +udyamDocPath)"]
    end
    
    subgraph Logic["Service & Controller Layer"]
        C1["AuthController.java#submitPmmy<br/>(Bind @RequestParam udyamDoc)"]
        S1["PmmyService.java#checkCompliance<br/>(Validate Udyam format & tier rule)"]
        S2["ExportService.java<br/>(Add Udyam column to POI & CSV)"]
    end
    
    subgraph DB["Database Layer"]
        D1["pmmy_form table<br/>(ALTER TABLE ADD udyam_reg_number, udyam_doc_path)"]
    end
    
    subgraph Tests["Verification Layer"]
        Test1["New Unit & Integration Tests<br/>(Udyam compliance & upload verification)"]
    end

    CR --> UI
    CR --> Model
    CR --> Logic
    CR --> DB
    CR --> Tests
```

#### 2.1 Affected Business & Functional Requirements
* **Business Requirement:** Updates [**`BR-01`**](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md#epic-1-application-submission-maker--user) (Statutory Intake) to include MSME Udyam registration compliance.
* **Functional Requirements:**
  * Updates [**`FR-1.5`**](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md#functional-requirement-fr-15-pradhan-mantri-mudra-yojana-pmmy-intake) (PMMY Registration Intake): Requires input of 19-character Udyam number and PDF certificate attachment.
  * Updates [**`FR-2.2`**](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md#functional-requirement-fr-22-automated-scheme-compliance-engine) (Automated Compliance Engine): Mandates Udyam validation logic inside `PmmyService.java`.
  * Updates [**`FR-4.2`**](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md#functional-requirement-fr-42-consolidated-report-export-engine) (Consolidated Report Export Engine): Mandates Udyam audit columns in Excel and CSV reports.

#### 2.2 Affected User Stories & Acceptance Criteria
* [**`US-012`**](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md#us-012-mudra-loan-application-with-mandatory-geotagged-photo) (Mudra Application Ingestion):
  * *New Acceptance Criteria `US-012.AC-2`:* If loan category is `Kishore` or `Tarun`, `udyamRegNumber` is mandatory and must match regex pattern `^UDYAM-[A-Z]{2}-\d{2}-\d{7}$`.
  * *New Acceptance Criteria `US-012.AC-3`:* If loan category is `Kishore` or `Tarun`, `udyamCertificateDoc` upload is mandatory.
* [**`US-013`**](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md#us-013-mudra-tier-amount-limit-mismatch) (Mudra Compliance Validation):
  * *New Acceptance Criteria `US-013.AC-2`:* If category is `Kishore` or `Tarun` and Udyam number is missing or invalid, compliance evaluates to `"Non-Compliant (Missing Udyam Registration)"`.
* [**`US-018`**](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md#us-018-in-browser-document--dynamic-data-inspection) (In-Browser Document Inspection):
  * *New Acceptance Criteria `US-018.AC-2`:* Approver modal must display an active preview hyperlink to `/uploads/<uuid>_udyam.pdf`.
* [**`US-035`**](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md#us-035-filtered-excel-report-export-xlsx) & [**`US-036`**](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md#us-036-filtered-csv-data-export) (Excel / CSV Export):
  * *New Acceptance Criteria:* Output spreadsheets must include column `Udyam Registration Number`.

#### 2.3 Affected UI Templates & Frontend Logic
1. **[`src/main/resources/templates/pmmy.html`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/pmmy.html):**
   * Add text input:
     ```html
     <div class="form-group" id="udyamGroup">
       <label>Udyam Registration Number <span class="required-star">*</span></label>
       <input type="text" th:field="*{udyamRegNumber}" placeholder="UDYAM-XX-00-0000000"
              pattern="^UDYAM-[A-Z]{2}-\d{2}-\d{7}$" title="Format: UDYAM-XX-00-0000000" />
     </div>
     ```
   * Add file upload field:
     ```html
     <div class="form-group">
       <label>Udyam Registration Certificate</label>
       <input type="file" id="udyamDoc" name="udyamDoc" hidden />
     </div>
     ```
   * Add dynamic toggle JavaScript: If category `Shishu` is selected, `udyamRegNumber` and `udyamDoc` become optional; if `Kishore` or `Tarun` is selected, they become mandatory.
2. **[`src/main/resources/templates/approver_dashboard.html`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/approver_dashboard.html):**
   * Update review modal to include `data-udyamdoc` attribute and `setupDocCard("udyamDocLink", "udyamDocStatus", ...)` preview logic.

#### 2.4 Affected Backend Model Entities & DTOs
1. **[`pmmyForm.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/model/pmmyForm.java):**
   * Add fields:
     ```java
     private String udyamRegNumber;
     private String udyamDocPath;
     ```
   * Add corresponding getters and setters.
2. **[`PmmyDTO.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/dto/PmmyDTO.java):**
   * Update constructor and add `udyamRegNumber`, `udyamDocPath` fields.

#### 2.5 Affected Controller & Service Logic
1. **[`AuthController.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AuthController.java#L303):**
   * Update `handlePmmySubmit()` signature to accept `@RequestParam(value = "udyamDoc", required = false) MultipartFile udyamDoc`.
   * Save uploaded file:
     ```java
     if (udyamDoc != null && !udyamDoc.isEmpty()) {
         form.setUdyamDocPath(saveFile(udyamDoc));
     }
     ```
2. **[`PmmyService.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/service/PmmyService.java#L53):**
   * Update `checkCompliance()`:
     ```java
     String category = form.getBusinessType() != null ? form.getBusinessType().toLowerCase() : "";
     if (category.equals("kishore") || category.equals("tarun")) {
         if (form.getUdyamRegNumber() == null || !form.getUdyamRegNumber().matches("^UDYAM-[A-Z]{2}-\\d{2}-\\d{7}$")) {
             return "Non-Compliant (Invalid/Missing Udyam Registration)";
         }
         if (form.getUdyamDocPath() == null || form.getUdyamDocPath().isEmpty()) {
             return "Non-Compliant (Missing Udyam Certificate Document)";
         }
     }
     ```
3. **[`ExportService.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/service/ExportService.java):**
   * Update `generateExcel()` and `generateCsv()` to output `Udyam Registration Number` column.

#### 2.6 Database & Downstream Operational Impact
1. **Schema Migration:**
   * In PostgreSQL production (`ddl-auto=update` or Flyway migration):
     ```sql
     ALTER TABLE pmmy_form ADD COLUMN udyam_reg_number VARCHAR(50);
     ALTER TABLE pmmy_form ADD COLUMN udyam_doc_path VARCHAR(255);
     ```
2. **Historical Data Compatibility:**
   * Existing PMMY applications created prior to CR-01 will contain `NULL` in `udyam_reg_number` and `udyam_doc_path`.
   * The compliance engine must check `submissionDate`; applications submitted before the statutory effective date should NOT be penalized as non-compliant.
3. **Analytics & Performance Impact:**
   * The high-performance query `UserRepository.getBranchRankings()` executes `SELECT submitted_by, 'pmmy' as scheme FROM pmmy_form`. Because it counts scheme rows without filtering by column values, **its sub-millisecond execution time (~0.92ms) is unaffected**.
4. **Role Workflow Changes:**
   * **Maker:** Must collect Udyam registration certificates from Kishore/Tarun loan applicants before submission.
   * **Checker:** Must verify the validity of the Udyam number against the attached certificate in the review modal before approval.

#### 2.7 Required Test Suite Additions
Because the existing repository has zero tests for PMMY, CR-01 requires creating new test cases:
1. `PmmyComplianceTest.testShishuCategoryBypassesUdyam()`: Asserts Shishu category evaluates to `Compliant` without Udyam number.
2. `PmmyComplianceTest.testKishoreCategoryRequiresValidUdyam()`: Asserts Kishore category with malformed Udyam format evaluates to `Non-Compliant`.
3. `PmmyComplianceTest.testKishoreCategoryMissingDocFails()`: Asserts valid number without uploaded certificate fails compliance.
4. `PmmyControllerTest.testSubmitPmmyPersistsUdyamDoc()`: Asserts multipart file upload writes to `./uploads/` and persists path.
