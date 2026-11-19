# Retrospective Requirements Documentation: User Stories & Acceptance Criteria

> **Document Type:** Retrospective Requirements Documentation  
> **Target System:** Vartalaap Banking Portal  
> **Source Base:** `/Users/adikansal2608/Desktop/Vartalaap Banking`  
> **Artifact Path:** `/docs/requirements/02_user_stories.md`  
> **Coverage:** Epics 1 through 5, User Stories `US-001` through `US-044` linked to Business (BR) and Functional (FR) Requirements  

---

## Traceability & Status Key

* **Epics:**
  1. [**Epic 1:** Application Submission (Maker / User)](#epic-1-application-submission-maker--user)
  2. [**Epic 2:** Review and Approval (Checker / Approver)](#epic-2-review-and-approval-checker--approver)
  3. [**Epic 3:** Form Administration (Admin)](#epic-3-form-administration-admin)
  4. [**Epic 4:** Reporting and Analytics (Manager)](#epic-4-reporting-and-analytics-manager)
  5. [**Epic 5:** Access Control, Identity & Session Security (All Roles)](#epic-5-access-control-identity--session-security-all-roles)
* **Implementation Status:**
  * **Done:** Implemented in codebase and functional according to reverse-engineered code.
  * **Partial:** Implemented with behavioral inconsistencies, edge-case flaws, or incomplete scope.
  * **Not built:** Identified requirement or critical edge case omitted from current implementation.

---

## Epic 1: Application Submission (Maker / User)

### Business Requirement
* **BR-01:** Branches must digitally ingest statutory social security and credit scheme applications with applicant data, mandatory regulatory consents, and uploaded KYC verification documents.

---

### Functional Requirement FR-1.1: Atal Pension Yojana (APY) Intake

#### US-001: Standard APY Application Submission
* **Role & Need:** As a **Branch Maker (`USER`)**, I want to submit an applicant's APY registration details with chosen pension tier and calculated contribution, so that the citizen is enrolled into the pension scheme queue.
* **Traceability:** Linked to [**BR-01**](#epic-1-application-submission-maker--user), [**FR-1.1**](#functional-requirement-fr-11-atal-pension-yojana-apy-intake) | [`AuthController.java#L141-L175`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AuthController.java#L141-L175), [`apy.html`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/apy.html#L320-L403), [`apyForm.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/model/apyForm.java)
* **Status:** **Done**
* **Acceptance Criteria (Given / When / Then):**
  * **Scenario 1 [US-001.AC-1] (Valid Submission):**
    * **Given** an authenticated Maker is on the APY registration page (`/apy`),
    * **When** they fill all mandatory fields: Full Name, Age, 12-digit Aadhaar Number, Pension Tier, Contribution Amount, and 10-digit Mobile Number, and click "Submit Registration",
    * **Then** the application is saved to `apy_form` with status `"Pending"`, `submissionDate` set to current date, `submittedBy` set to Maker's username, and the browser redirects to `/dashboard` with a success alert banner.

#### US-002: APY Input Validation & Malformed Data Handling
* **Role & Need:** As a **Branch Maker (`USER`)**, I want clear field-level validation on the APY form, so that invalid Aadhaar formats or missing mandatory values are caught before submission.
* **Traceability:** Linked to [**BR-01**](#epic-1-application-submission-maker--user), [**FR-1.1**](#functional-requirement-fr-11-atal-pension-yojana-apy-intake) | [`apy.html#L333-L336`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/apy.html#L333-L336), [`apy.html#L466-L472`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/apy.html#L466-L472)
* **Status:** **Done**
* **Acceptance Criteria:**
  * **Scenario 1 [US-002.AC-1] (Invalid Aadhaar Number Format - Negative):**
    * **Given** a Maker inputs an invalid Aadhaar Number (containing non-numeric characters or fewer than 12 digits),
    * **When** the Maker submits the form,
    * **Then** HTML5 pattern validation (`^\d{12}$`) blocks submission, triggers the custom modal stating `"Please fill all mandatory fields marked with a red star (*)"`, and prevents the HTTP request.
  * **Scenario 2 [US-002.AC-2] (Missing Mandatory Fields - Negative):**
    * **Given** a Maker leaves Full Name or Pension Tier unselected,
    * **When** they click "Submit Registration",
    * **Then** `checkValidity()` evaluates to false, submission is aborted, and focus remains on the form.

#### US-003: APY Supporting KYC Document Upload
* **Role & Need:** As a **Branch Maker (`USER`)**, I want to attach digital copies of the applicant's Aadhaar card, PAN card, and cancelled cheque, so that the Checker can verify KYC authenticity.
* **Traceability:** Linked to [**BR-01**](#epic-1-application-submission-maker--user), [**FR-1.1**](#functional-requirement-fr-11-atal-pension-yojana-apy-intake) | [`AuthController.java#L168-L171`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AuthController.java#L168-L171), [`AuthController.java#L347-L361`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AuthController.java#L347-L361)
* **Status:** **Done**
* **Acceptance Criteria:**
  * **Scenario 1 [US-003.AC-1] (Files Attached):**
    * **Given** a Maker selects valid files for `aadharDoc`, `panDoc`, and `cancelledChequeDoc`,
    * **When** the form is submitted,
    * **Then** each file is saved to the local `./uploads/` directory with a unique UUID prefix, and the database stores relative URLs (`/uploads/<uuid>_<filename>`) in `aadharDocPath`, `panDocPath`, and `cancelledChequeDocPath`.
  * **Scenario 2 [US-003.AC-2] (Missing Optional Attachments):**
    * **Given** a Maker submits the form without attaching documents,
    * **When** the POST request is processed,
    * **Then** the record is created with null document paths without throwing exceptions, but the system marks supporting document status as `"Missing"`.

#### US-004: Duplicate APY Application Detection
* **Role & Need:** As a **Branch Maker (`USER`)**, I want the portal to alert me if an APY application already exists for an Aadhaar number, so that duplicate pension accounts are prevented.
* **Traceability:** Linked to [**BR-01**](#epic-1-application-submission-maker--user), [**FR-1.1**](#functional-requirement-fr-11-atal-pension-yojana-apy-intake) | [`AuthController.java#L156-L175`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AuthController.java#L156-L175), [`apyForm.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/model/apyForm.java)
* **Status:** **Not built**
* **Acceptance Criteria:**
  * **Scenario 1 [US-004.AC-1] (Duplicate Aadhaar Submission - Unhandled Edge Case):**
    * **Given** an existing APY application with a specific Aadhaar Number exists in `apy_form`,
    * **When** a Maker submits a second APY application with the identical Aadhaar Number,
    * **Then** *Expected:* The portal rejects the duplicate with an error message; *Actual Behavior:* The system saves the duplicate record with a new primary key because no database unique constraint or service-level deduplication check exists.

---

### Functional Requirement FR-1.2: PMJJBY Insurance Intake

#### US-005: PMJJBY Registration with Mandatory Consent & Mandate Proof
* **Role & Need:** As a **Branch Maker (`USER`)**, I want to capture PMJJBY enrollments with mandatory consent and auto-debit files, so that the bank satisfies statutory insurance audit guidelines.
* **Traceability:** Linked to [**BR-01**](#epic-1-application-submission-maker--user), [**FR-1.2**](#functional-requirement-fr-12-pmjjby-insurance-intake) | [`AuthController.java#L192-L215`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AuthController.java#L192-L215), [`pmjjby.html#L435-L462`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/pmjjby.html#L435-L462), [`pmjjbyForm.java#L45-L50`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/model/pmjjbyForm.java#L45-L50)
* **Status:** **Done**
* **Acceptance Criteria:**
  * **Scenario 1 [US-005.AC-1] (Complete Submission):**
    * **Given** a Maker fills customer details, checks both consent and auto-debit checkboxes, and uploads files for `consentDoc` and `autoDebitDoc`,
    * **When** they submit `/submitPmjjby`,
    * **Then** `pmjjby_form` saves the application with `amount = "436"`, status `"Pending"`, and paths to both mandatory documents.

#### US-006: PMJJBY Submission Missing Mandatory Consent / Mandate
* **Role & Need:** As a **System Auditor**, I want submissions lacking consent proof to be blocked immediately, so that unauthorized insurance debits are eliminated.
* **Traceability:** Linked to [**BR-01**](#epic-1-application-submission-maker--user), [**FR-1.2**](#functional-requirement-fr-12-pmjjby-insurance-intake) | [`pmjjby.html#L444, L458`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/pmjjby.html#L444)
* **Status:** **Done**
* **Acceptance Criteria:**
  * **Scenario 1 [US-006.AC-1] (Missing Consent File - Negative):**
    * **Given** a Maker fills customer details but omits `consentDoc` or unchecks the consent box,
    * **When** they click "Submit Registration",
    * **Then** client validation displays an alert, blocks form dispatch, and requires both consent verification and file upload.

#### US-007: Structured Storage of PMJJBY IFSC & PAN
* **Role & Need:** As a **Developer / Database Administrator**, I want PMJJBY IFSC and PAN inputs stored in structured columns, so that they can be indexed and queried directly.
* **Traceability:** Linked to [**BR-01**](#epic-1-application-submission-maker--user), [**FR-1.2**](#functional-requirement-fr-12-pmjjby-insurance-intake) | [`pmjjbyForm.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/model/pmjjbyForm.java), [`AuthController.java#L325-L345`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AuthController.java#L325-L345)
* **Status:** **Partial**
* **Acceptance Criteria:**
  * **Scenario 1 [US-007.AC-1] (Storage Architecture Inconsistency):**
    * **Given** a Maker inputs valid IFSC Code and PAN Card Number on `/pmjjby`,
    * **When** the application is saved,
    * **Then** *Expected:* Saved in dedicated SQL columns `ifsc_code` and `pan_card`; *Actual Behavior:* Values are serialized into the `additional_data` JSON string because `pmjjbyForm.java` entity does not define these column fields.

---

### Functional Requirement FR-1.3: PMSBY Accidental Insurance Intake

#### US-008: PMSBY Registration Submission
* **Role & Need:** As a **Branch Maker (`USER`)**, I want to submit PMSBY accidental insurance applications with customer details and auto-debit consent, so that the applicant is covered under the ₹20 annual scheme.
* **Traceability:** Linked to [**BR-01**](#epic-1-application-submission-maker--user), [**FR-1.3**](#functional-requirement-fr-13-pmsby-accidental-insurance-intake) | [`AuthController.java#L232-L255`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AuthController.java#L232-L255), [`pmsby.html`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/pmsby.html), [`pmsbyForm.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/model/pmsbyForm.java)
* **Status:** **Done**
* **Acceptance Criteria:**
  * **Scenario 1 [US-008.AC-1] (Valid Submission):**
    * **Given** an applicant aged 18–70 with valid Aadhaar, PAN, and bank account,
    * **When** the Maker submits the form with consent and mandate documents,
    * **Then** a row in `pmsby_form` is created with `amount = "20"` and status `"Pending"`.

#### US-009: PMSBY Customer Mobile Number Persistence
* **Role & Need:** As a **Branch Maker (`USER`)**, I want the applicant's 10-digit mobile number saved with their PMSBY policy, so that claim updates can be communicated.
* **Traceability:** Linked to [**BR-01**](#epic-1-application-submission-maker--user), [**FR-1.3**](#functional-requirement-fr-13-pmsby-accidental-insurance-intake) | [`pmsby.html#L375`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/pmsby.html#L375), [`pmsbyForm.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/model/pmsbyForm.java)
* **Status:** **Not built**
* **Acceptance Criteria:**
  * **Scenario 1 [US-009.AC-1] (Missing Attribute Defect):**
    * **Given** a Maker inputs a 10-digit phone number in the Mobile Number input on `pmsby.html`,
    * **When** the form submits,
    * **Then** *Expected:* The submitted Mobile Number is persisted; *Actual Behavior:* The input has `id="mobileNumber"` but omits `name="mobileNumber"`, and `pmsbyForm.java` has no `mobileNumber` property, resulting in silent data loss.

---

### Functional Requirement FR-1.4: Kisan Vikas Patra (KVP) Intake

#### US-010: KVP Certificate Application Submission
* **Role & Need:** As a **Branch Maker (`USER`)**, I want to ingest KVP investment applications specifying deposit amount and nominee name, so that certificates can be issued.
* **Traceability:** Linked to [**BR-01**](#epic-1-application-submission-maker--user), [**FR-1.4**](#functional-requirement-fr-14-kisan-vikas-patra-kvp-intake) | [`AuthController.java#L269-L288`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AuthController.java#L269-L288), [`kvp.html#L331-L367`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/kvp.html#L331-L367), [`kvpForm.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/model/kvpForm.java)
* **Status:** **Done**
* **Acceptance Criteria:**
  * **Scenario 1 [US-010.AC-1] (Valid KVP Deposit):**
    * **Given** applicant age $\ge 18$, deposit amount $\ge ₹1,000$, and a valid nominee name,
    * **When** submitted,
    * **Then** record is persisted in `kvp_form` with status `"Pending"` and scheme `"Kisan Vikas Patra"`.

#### US-011: KVP Deposit Below Minimum Statutory Limit
* **Role & Need:** As a **Compliance Officer**, I want deposit amounts below ₹1,000 blocked or flagged, so that statutory postal certificate rules are enforced.
* **Traceability:** Linked to [**BR-01**](#epic-1-application-submission-maker--user), [**FR-1.4**](#functional-requirement-fr-14-kisan-vikas-patra-kvp-intake) | [`kvp.html#L356`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/kvp.html#L356), [`KvpService.java#L61`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/service/KvpService.java#L61)
* **Status:** **Done**
* **Acceptance Criteria:**
  * **Scenario 1 [US-011.AC-1] (Client-Side Minimum Constraint):**
    * **Given** a Maker inputs deposit amount `"500"`,
    * **When** they attempt submission,
    * **Then** HTML5 `min="1000"` blocks the form from submitting.
  * **Scenario 2 [US-011.AC-2] (Service Layer Compliance Check):**
    * **Given** a KVP record enters the system with deposit `"500"`,
    * **When** evaluated by `KvpService.checkCompliance()`,
    * **Then** the service returns compliance status `"Non-Compliant (Min ₹1000)"`.

---

### Functional Requirement FR-1.5: Pradhan Mantri Mudra Yojana (PMMY) Intake

#### US-012: Mudra Loan Application with Mandatory Geotagged Photo
* **Role & Need:** As a **Branch Maker (`USER`)**, I want to submit Mudra loan applications with enterprise details and a geotagged photo of the business site, so that physical existence is verifiable.
* **Traceability:** Linked to [**BR-01**](#epic-1-application-submission-maker--user), [**FR-1.5**](#functional-requirement-fr-15-pradhan-mantri-mudra-yojana-pmmy-intake) | [`AuthController.java#L303-L323`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AuthController.java#L303-L323), [`pmmy.html#L412-L418`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/pmmy.html#L412-L418), [`pmmyForm.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/model/pmmyForm.java)
* **Status:** **Done**
* **Acceptance Criteria:**
  * **Scenario 1 [US-012.AC-1] (Valid Mudra Application):**
    * **Given** an applicant selects category `"Shishu"`, enters loan amount `"45000"`, attaches a geotagged photo, and confirms eligibility,
    * **When** submitted,
    * **Then** record is saved to `pmmy_form` with photo stored in `/uploads/` and mapped to `pmmyForm.geotaggedPhotoPath`.

#### US-013: Mudra Tier Amount Limit Mismatch
* **Role & Need:** As a **Credit Officer**, I want loan amounts exceeding category limits flagged, so that misclassified credit applications are intercepted before sanction.
* **Traceability:** Linked to [**BR-01**](#epic-1-application-submission-maker--user), [**FR-1.5**](#functional-requirement-fr-15-pradhan-mantri-mudra-yojana-pmmy-intake) | [`PmmyService.java#L65-L67`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/service/PmmyService.java#L65-L67)
* **Status:** **Partial**
* **Acceptance Criteria:**
  * **Scenario 1 [US-013.AC-1] (Shishu Category with ₹60,000 Requested):**
    * **Given** applicant category is `"Shishu"` and requested loan is `"60000"`,
    * **When** submitted and evaluated by `PmmyService`,
    * **Then** the application is accepted into the database, but its compliance status is flagged as `"Non-Compliant (Shishu max ₹50,000)"` on the Approver review screen.

---

### Functional Requirement FR-1.6: Maker Dashboard & Audit Tracking

#### US-014: Maker Application Status & Date Filtering
* **Role & Need:** As a **Branch Maker (`USER`)**, I want to view all applications submitted by my branch filtered by status, month, and year, so that I can monitor application velocity.
* **Traceability:** Linked to [**BR-01**](#epic-1-application-submission-maker--user), [**FR-1.6**](#functional-requirement-fr-16-maker-dashboard--audit-tracking) | [`AuthController.java#L363-L402`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AuthController.java#L363-L402), [`dashboard.html#L569-L609`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/dashboard.html#L569-L609)
* **Status:** **Done**
* **Acceptance Criteria:**
  * **Scenario 1 [US-014.AC-1] (Status Filter):**
    * **Given** a Maker navigates to `/dashboard?status=Rejected`,
    * **When** the page renders,
    * **Then** all 5 scheme tables show only transactions where `status` equals `"Rejected"`.
  * **Scenario 2 [US-014.AC-2] (Date Filters):**
    * **Given** a Maker selects month `"March"` and year `"2025"`,
    * **When** the dropdown selection changes,
    * **Then** client JavaScript filters table rows in real time based on the `submissionDate` column.

#### US-015: Maker View Approver Remarks
* **Role & Need:** As a **Branch Maker (`USER`)**, I want to read the Checker's remarks for rejected or investigated applications, so that I can resolve the deficiency.
* **Traceability:** Linked to [**BR-01**](#epic-1-application-submission-maker--user), [**FR-1.6**](#functional-requirement-fr-16-maker-dashboard--audit-tracking) | [`dashboard.html#L640, L676`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/dashboard.html#L640)
* **Status:** **Done**
* **Acceptance Criteria:**
  * **Scenario 1 [US-015.AC-1] (Displaying Approver Remarks):**
    * **Given** an application was marked `Rejected` or `Investigate` with remark `"Aadhaar photo blurred"`,
    * **When** the Maker views the scheme table on `/dashboard`,
    * **Then** column "Approver Remark" displays `"Aadhaar photo blurred"`.

#### US-016: Branch Submission Data Isolation
* **Role & Need:** As a **Branch Manager / Auditor**, I want Makers to see only their branch's submitted records, so that customer privacy across branches is maintained.
* **Traceability:** Linked to [**BR-01**](#epic-1-application-submission-maker--user), [**FR-1.6**](#functional-requirement-fr-16-maker-dashboard--audit-tracking) | [`AuthController.java#L373-L379`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AuthController.java#L373-L379)
* **Status:** **Done**
* **Acceptance Criteria:**
  * **Scenario 1 [US-016.AC-1] (Isolation Enforcement):**
    * **Given** an authenticated Maker from Branch A logs into `/dashboard`,
    * **When** scheme lists are fetched,
    * **Then** `AuthController.dashboard()` executes `removeIf(!txn.getSubmittedBy().equals(currentMakerUsername))`, ensuring transactions submitted by Makers of Branch B are completely excluded.

---

## Epic 2: Review and Approval (Checker / Approver)

### Business Requirement
* **BR-02:** Establish an auditable Maker-Checker verification pipeline where authorized Approvers inspect documents in-browser, verify statutory compliance, and record binding decisions.

---

### Functional Requirement FR-2.1: Centralized Review Queue & Modal Inspection

#### US-017: Multi-Scheme Approver Queue Access
* **Role & Need:** As a **Checker (`APPROVER`)**, I want a centralized queue of all scheme submissions across all branches, so that I can audit and process pending applications.
* **Traceability:** Linked to [**BR-02**](#epic-2-review-and-approval-checker--approver), [**FR-2.1**](#functional-requirement-fr-21-centralized-review-queue--modal-inspection) | [`AuthController.java#L430-L465`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AuthController.java#L430-L465), [`approver_dashboard.html`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/approver_dashboard.html)
* **Status:** **Done**
* **Acceptance Criteria:**
  * **Scenario 1 [US-017.AC-1] (Queue Retrieval):**
    * **Given** an authenticated user with `ROLE_APPROVER` accesses `/approver_dashboard`,
    * **When** the dashboard renders,
    * **Then** transactions across APY, PMJJBY, PMSBY, KVP, and PMMY from ALL branches are listed with Request ID, applicant details, submission date, branch name, document presence badge, compliance badge, and "Review" action button.

#### US-018: In-Browser Document & Dynamic Data Inspection
* **Role & Need:** As a **Checker (`APPROVER`)**, I want to click document links to preview uploads and view custom dynamic field values in a review modal, so that I do not need to download files locally.
* **Traceability:** Linked to [**BR-02**](#epic-2-review-and-approval-checker--approver), [**FR-2.1**](#functional-requirement-fr-21-centralized-review-queue--modal-inspection) | [`approver_dashboard.html#L1281-L1346`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/approver_dashboard.html#L1281-L1346)
* **Status:** **Done**
* **Acceptance Criteria:**
  * **Scenario 1 [US-018.AC-1] (Document Links & Dynamic Cards):**
    * **Given** an application has dynamic fields `{"Land Holding": "2 Acres"}` and an uploaded Aadhaar document,
    * **When** the Checker clicks "Review",
    * **Then** the modal opens, parses the JSON to render an info-card for `"Land Holding: 2 Acres"`, and displays an active clickable hyperlink to `/uploads/<uuid>_aadhaar.pdf` while missing documents are highlighted with a red `"❌ Not Uploaded"` badge.

---

### Functional Requirement FR-2.2: Automated Scheme Compliance Engine

#### US-019: Automated Compliance Check Display
* **Role & Need:** As a **Checker (`APPROVER`)**, I want immediate visual indicators of statutory compliance and document completeness, so that potential defects are flagged before decisioning.
* **Traceability:** Linked to [**BR-02**](#epic-2-review-and-approval-checker--approver), [**FR-2.2**](#functional-requirement-fr-22-automated-scheme-compliance-engine) | `*Service.java#checkCompliance`, [`approver_dashboard.html#L808-L813`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/approver_dashboard.html#L808-L813)
* **Status:** **Done**
* **Acceptance Criteria:**
  * **Scenario 1 [US-019.AC-1] (Compliant Application):**
    * **Given** an applicant passes all statutory age, deposit, and tier criteria,
    * **When** displayed on `/approver_dashboard`,
    * **Then** the compliance badge renders in green text with label `"Compliant"`.
  * **Scenario 2 [US-019.AC-2] (Non-Compliant Application):**
    * **Given** a PMJJBY applicant aged 55 (exceeding statutory ceiling of age 50),
    * **When** displayed,
    * **Then** the compliance badge renders in red with label `"Non-Compliant"`.

#### US-020: Comprehensive APY Intermediate Age Compliance Matrix
* **Role & Need:** As a **Checker (`APPROVER`)**, I want the APY compliance engine to correctly validate applicants of any eligible entry age (18 to 40), so that valid applications are not falsely flagged as non-compliant.
* **Traceability:** Linked to [**BR-02**](#epic-2-review-and-approval-checker--approver), [**FR-2.2**](#functional-requirement-fr-22-automated-scheme-compliance-engine) | [`ApyService.java#L19-L54`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/service/ApyService.java#L19-L54)
* **Status:** **Partial**
* **Acceptance Criteria:**
  * **Scenario 1 [US-020.AC-1] (Intermediate Age Evaluation Flaw):**
    * **Given** an applicant aged 22 applies for APY with statutory monthly contribution (e.g., ₹60 for ₹1,000 tier or ₹292 for ₹5,000 tier),
    * **When** evaluated by `ApyService.checkCompliance()`,
    * **Then** *Expected:* Evaluates to `"Compliant"`; *Actual Behavior:* Evaluates to `"Non-Compliant"` because the hardcoded lookup table only defines entries for discrete ages 18, 20, 25, 30, 35, and 40.

---

### Functional Requirement FR-2.3: Maker-Checker Decisioning Pipeline

#### US-021: Application Approval
* **Role & Need:** As a **Checker (`APPROVER`)**, I want to record an `Approved` decision with optional remarks, so that compliant applications can proceed to bank onboarding.
* **Traceability:** Linked to [**BR-02**](#epic-2-review-and-approval-checker--approver), [**FR-2.3**](#functional-requirement-fr-23-maker-checker-decisioning-pipeline) | [`AuthController.java#L467-L504`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AuthController.java#L467-L504), [`approver_dashboard.html#L1375-L1406`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/approver_dashboard.html#L1375-L1406)
* **Status:** **Done**
* **Acceptance Criteria:**
  * **Scenario 1 [US-021.AC-1] (Approval Submission):**
    * **Given** an application in `"Pending"` status,
    * **When** the Checker clicks "Approve" and confirms the modal dialog,
    * **Then** `POST /decision` executes with `action="Approved"`, the entity status updates to `"Approved"`, and the browser returns to `/approver_dashboard`.

#### US-022: Mandatory Remark Enforcement on Rejection / Investigation
* **Role & Need:** As a **Compliance Auditor**, I want Checker rejections and investigation flags to strictly require an explanatory remark, so that arbitrary rejections are prevented and Makers receive clear remediation guidance.
* **Traceability:** Linked to [**BR-02**](#epic-2-review-and-approval-checker--approver), [**FR-2.3**](#functional-requirement-fr-23-maker-checker-decisioning-pipeline) | [`approver_dashboard.html#L1375-L1383`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/approver_dashboard.html#L1375-L1383)
* **Status:** **Done**
* **Acceptance Criteria:**
  * **Scenario 1 [US-022.AC-1] (Rejecting Without Remark - Negative):**
    * **Given** the remark textarea is empty or whitespace,
    * **When** the Checker clicks "Reject" or "Investigate",
    * **Then** submission is blocked, and an alert modal appears: `"Please enter a remark explaining the rejected status."`
  * **Scenario 2 [US-022.AC-2] (Rejecting With Valid Remark):**
    * **Given** the Checker inputs `"PAN card signature mismatch"`,
    * **When** they click "Reject" and confirm,
    * **Then** the application status updates to `"Rejected"` and `approverRemark` is saved as `"PAN card signature mismatch"`.

#### US-023: Decision Immutability & Re-Decision Locking
* **Role & Need:** As a **Risk Officer**, I want finalized decisions locked against further modification, so that decisions cannot be tampered with once recorded.
* **Traceability:** Linked to [**BR-02**](#epic-2-review-and-approval-checker--approver), [**FR-2.3**](#functional-requirement-fr-23-maker-checker-decisioning-pipeline) | [`approver_dashboard.html#L1241-L1279`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/approver_dashboard.html#L1241-L1279), [`AuthController.java#L484-L504`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AuthController.java#L484-L504)
* **Status:** **Partial**
* **Acceptance Criteria:**
  * **Scenario 1 [US-023.AC-1] (UI Decision Lock):**
    * **Given** an application status is `"Approved"`, `"Rejected"`, or `"Investigate"`,
    * **When** a Checker opens the review modal,
    * **Then** action buttons are hidden, remark is read-only, and a `"🔒 Final Decision: [Status]"` badge is displayed.
  * **Scenario 2 [US-023.AC-2] (Backend State Machine Bypass - Security Gap):**
    * **Given** an application is already `"Approved"`,
    * **When** a client sends a direct HTTP `POST /decision` with `action="Rejected"`,
    * **Then** *Expected:* The server returns 400 Bad Request; *Actual Behavior:* The server updates the record because `updateStatusAndRemark` does not check current status before updating.

---

## Epic 3: Form Administration (Admin)

### Business Requirement
* **BR-03:** Provide zero-downtime form customization and user account management capabilities for administrators without modifying source code or database schemas.

---

### Functional Requirement FR-3.1: Zero-Downtime Dynamic Field Engine

#### US-024: Adding a Branch-Scoped Dynamic Form Field
* **Role & Need:** As an **Administrator (`ADMIN`)**, I want to add new dynamic fields (`text`, `number`, `date`) to any scheme form for my branch, so that new regional or regulatory data can be collected immediately.
* **Traceability:** Linked to [**BR-03**](#epic-3-form-administration-admin), [**FR-3.1**](#functional-requirement-fr-31-zero-downtime-dynamic-field-engine) | [`AdminController.java#L159-L182`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AdminController.java#L159-L182), [`admin_dashboard.html#L657-L700`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/admin_dashboard.html#L657-L700), [`FormConfig.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/model/FormConfig.java)
* **Status:** **Done**
* **Acceptance Criteria:**
  * **Scenario 1 [US-024.AC-1] (Field Creation):**
    * **Given** an Admin on `/admin` selects Scheme `"KVP"`, Label `"Land Area"`, Field Name `"landArea"`, Type `"number"`,
    * **When** they click "Add Field",
    * **Then** a `FormConfig` record is created with `staticField = false`, `enabled = true`, and `branch = currentAdmin.branch`. The new field renders immediately when Makers at that branch access the KVP form.

#### US-025: Permanent Deletion of Dynamic Fields
* **Role & Need:** As an **Administrator (`ADMIN`)**, I want to permanently delete custom dynamic fields that are no longer required, so that forms remain clean.
* **Traceability:** Linked to [**BR-03**](#epic-3-form-administration-admin), [**FR-3.1**](#functional-requirement-fr-31-zero-downtime-dynamic-field-engine) | [`AdminController.java#L198-L202`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AdminController.java#L198-L202)
* **Status:** **Done**
* **Acceptance Criteria:**
  * **Scenario 1 [US-025.AC-1] (Deleting Dynamic Field):**
    * **Given** an admin views a dynamic field in the configuration table,
    * **When** they click "Delete" and confirm,
    * **Then** `formConfigRepository.deleteById(fieldId)` is executed, the row is permanently removed from `form_config`, and the field disappears from maker forms.

#### US-026: Mid-Flight Dynamic Form Modification Handling
* **Role & Need:** As a **System Architect**, I want submissions occurring during a form configuration change to fail gracefully or preserve data, so that database corruption does not occur.
* **Traceability:** Linked to [**BR-03**](#epic-3-form-administration-admin), [**FR-3.1**](#functional-requirement-fr-31-zero-downtime-dynamic-field-engine) | [`AuthController.java#L325-L345`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AuthController.java#L325-L345)
* **Status:** **Partial**
* **Acceptance Criteria:**
  * **Scenario 1 [US-026.AC-1] (Field Deleted Mid-Flight):**
    * **Given** a Maker loaded a form containing field `"nomineeRelation"`,
    * **When** an Admin deletes `"nomineeRelation"` before the Maker clicks Submit,
    * **Then** `processDynamicFields()` queries `formConfigRepository.findBySchemeName()` on submit; because the field is absent from config, the submitted value is omitted from JSON serialization without triggering a 500 error.

---

### Functional Requirement FR-3.2: Static Field Lifecycle Control

#### US-027: Soft Disabling Core Static Fields
* **Role & Need:** As an **Administrator (`ADMIN`)**, I want to hide non-mandatory core static fields from scheme forms without deleting database columns, so that simplified intake forms can be presented.
* **Traceability:** Linked to [**BR-03**](#epic-3-form-administration-admin), [**FR-3.2**](#functional-requirement-fr-32-static-field-lifecycle-control) | [`AdminController.java#L184-L197`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AdminController.java#L184-L197), [`admin_dashboard.html#L755-L762`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/admin_dashboard.html#L755-L762)
* **Status:** **Done**
* **Acceptance Criteria:**
  * **Scenario 1 [US-027.AC-1] (Disabling Static Field):**
    * **Given** a seeded static field (e.g., `panCard` in PMJJBY) with `staticField = true`,
    * **When** an Admin clicks "Remove" on the Form Configuration screen,
    * **Then** `config.setEnabled(false)` is saved, and `enabledFields.contains("panCard")` evaluates to false on `pmjjby.html`, hiding the field from applicants.

#### US-028: Re-enabling Disabled Core Static Fields
* **Role & Need:** As an **Administrator (`ADMIN`)**, I want to restore visibility of previously disabled core fields, so that requirements can be reinstated at will.
* **Traceability:** Linked to [**BR-03**](#epic-3-form-administration-admin), [**FR-3.2**](#functional-requirement-fr-32-static-field-lifecycle-control) | [`AdminController.java#L206-L217`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AdminController.java#L206-L217)
* **Status:** **Done**
* **Acceptance Criteria:**
  * **Scenario 1 [US-028.AC-1] (Re-enabling Static Field):**
    * **Given** a static field currently marked `Removed` (`enabled = false`),
    * **When** an Admin clicks "Re-enable" (`POST /admin/enable-field`),
    * **Then** `config.setEnabled(true)` is saved, and the field reappears on the applicant form immediately.

---

### Functional Requirement FR-3.3: User Provisioning & Account Administration

#### US-029: User Creation & Temporary Password Dispatch
* **Role & Need:** As an **Administrator (`ADMIN`)**, I want to register new staff accounts with assigned roles and branches, so that personnel can authenticate to the system.
* **Traceability:** Linked to [**BR-03**](#epic-3-form-administration-admin), [**FR-3.3**](#functional-requirement-fr-33-user-provisioning--account-administration) | [`AdminController.java#L70-L114`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AdminController.java#L70-L114), [`EmailService.java#L17-L38`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/service/EmailService.java#L17-L38)
* **Status:** **Done**
* **Acceptance Criteria:**
  * **Scenario 1 [US-029.AC-1] (Successful User Creation):**
    * **Given** an Admin submits unique `username`, `email`, role (`USER`, `APPROVER`, `MANAGER`, or `ADMIN`), and `branch`,
    * **When** `POST /admin/create-user` runs,
    * **Then** a random 8-character password (`UUID.randomUUID().toString().substring(0, 8)`) is generated and BCrypt-encoded, the user is saved, credentials are sent via `EmailService.sendTemporaryPassword()`, and fallback credentials display in a copyable alert banner.
  * **Scenario 2 [US-029.AC-2] (Duplicate Username / Email - Negative):**
    * **Given** a submission with an existing username or email,
    * **When** submitted,
    * **Then** user creation is rejected, and a flash error `"Login ID (Username) already exists!"` or `"Email already exists!"` is returned.

#### US-030: Updating User Access Roles
* **Role & Need:** As an **Administrator (`ADMIN`)**, I want to update an employee's role, so that changes in job assignment (e.g., Maker promoted to Checker) take effect immediately.
* **Traceability:** Linked to [**BR-03**](#epic-3-form-administration-admin), [**FR-3.3**](#functional-requirement-fr-33-user-provisioning--account-administration) | [`AdminController.java#L116-L132`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AdminController.java#L116-L132)
* **Status:** **Done**
* **Acceptance Criteria:**
  * **Scenario 1 [US-030.AC-1] (Role Modification):**
    * **Given** an existing user with role `USER`,
    * **When** an Admin selects `APPROVER` and clicks "Update",
    * **Then** `user.setRole("APPROVER")` is persisted in the database, and on their next login `/role-redirect` dispatches them to `/approver_dashboard`.

#### US-031: Deleting User Accounts with Safeguards
* **Role & Need:** As an **Administrator (`ADMIN`)**, I want to delete deboarded staff accounts while preventing the accidental deletion of Administrator accounts, so that administrative lockouts are avoided.
* **Traceability:** Linked to [**BR-03**](#epic-3-form-administration-admin), [**FR-3.3**](#functional-requirement-fr-33-user-provisioning--account-administration) | [`AdminController.java#L135-L157`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AdminController.java#L135-L157)
* **Status:** **Done**
* **Acceptance Criteria:**
  * **Scenario 1 [US-031.AC-1] (Deleting Admin User - Negative):**
    * **Given** a target user has `role = "ADMIN"`,
    * **When** an Admin attempts deletion via `POST /admin/delete-user`,
    * **Then** deletion is aborted, and flash error `"Cannot delete an ADMIN user!"` is displayed.
  * **Scenario 2 [US-031.AC-2] (Deleting User with Foreign-Key Constraints - Negative):**
    * **Given** a user has associated records in `TransferRequest`,
    * **When** deletion triggers a `DataIntegrityViolationException`,
    * **Then** the exception is caught, and an informative warning advises using role deactivation instead.

---

### Functional Requirement FR-3.4: System Notification Outbox

#### US-032: Inspecting Outbound Notifications
* **Role & Need:** As an **Administrator (`ADMIN`)**, I want to view all outgoing credential and OTP messages in a System Outbox log, so that I can provide credentials manually if external email fails.
* **Traceability:** Linked to [**BR-03**](#epic-3-form-administration-admin), [**FR-3.4**](#functional-requirement-fr-34-system-notification-outbox) | [`AdminController.java#L65`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AdminController.java#L65), [`SystemNotification.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/model/SystemNotification.java), [`admin_dashboard.html#L905-L950`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/admin_dashboard.html#L905-L950)
* **Status:** **Done**
* **Acceptance Criteria:**
  * **Scenario 1 [US-032.AC-1] (Outbox Audit Log):**
    * **Given** any temporary password or OTP email is dispatched,
    * **When** an Admin opens the "System Outbox" tab on `/admin`,
    * **Then** a table lists Recipient, Subject, Body preview, Timestamp, and Delivery Status (`SENT`, `FAILED`, or `PENDING`) ordered descending by sent date.

---

## Epic 4: Reporting and Analytics (Manager)

### Business Requirement
* **BR-04:** Provide executive oversight through high-performance cross-branch performance rankings, volume distribution visualizations, and consolidated multi-format data exports.

---

### Functional Requirement FR-4.1: Cross-Branch Real-Time Performance Analytics

#### US-033: Network-Wide Scheme Volume Analytics
* **Role & Need:** As a **Regional Manager (`MANAGER`)**, I want to see scheme application distribution across all branches in interactive pie and bar charts, so that high-volume schemes can be monitored.
* **Traceability:** Linked to [**BR-04**](#epic-4-reporting-and-analytics-manager), [**FR-4.1**](#functional-requirement-fr-41-cross-branch-real-time-performance-analytics) | [`ManagerController.java#L49-L60`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/ManagerController.java#L49-L60), [`manager_dashboard.html#L386-L396`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/manager_dashboard.html#L386-L396)
* **Status:** **Done**
* **Acceptance Criteria:**
  * **Scenario 1 [US-033.AC-1] (Viewing Real-Time Performance Charts):**
    * **Given** an authenticated user with `ROLE_MANAGER` accesses `/manager_dashboard`,
    * **When** the page loads,
    * **Then** Chart.js renders a Volume Distribution Doughnut Chart and an Application Status Bar Chart reflecting exact network totals.

#### US-034: Real-Time Branch Performance Rankings Scorecard
* **Role & Need:** As a **Regional Manager (`MANAGER`)**, I want an executive scorecard ranking every branch by application volume calculated via a high-performance query, so that branch efficiency can be assessed without server delays.
* **Traceability:** Linked to [**BR-04**](#epic-4-reporting-and-analytics-manager), [**FR-4.1**](#functional-requirement-fr-41-cross-branch-real-time-performance-analytics) | [`ManagerController.java#L40-L43`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/ManagerController.java#L40-L43), [`AnalyticsService.java#L43-L54`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/service/AnalyticsService.java#L43-L54), [`UserRepository.java#L23-L66`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/repository/UserRepository.java#L23-L66)
* **Status:** **Done**
* **Acceptance Criteria:**
  * **Scenario 1 [US-034.AC-1] (Real-Time Branch Ranking Scorecard):**
    * **Given** 50,000 application records exist across 5 scheme tables,
    * **When** `AnalyticsService.getBranchRankings()` executes,
    * **Then** the native SQL query completes in $< 2\text{ms}$ (~0.92ms benchmarked), loads zero entity objects into memory, and returns rows ordered by `Total Score DESC` with tie-breaks ordered by `branchName ASC`.

---

### Functional Requirement FR-4.2: Consolidated Report Export Engine

#### US-035: Filtered Excel Report Export (`.xlsx`)
* **Role & Need:** As a **Regional Manager (`MANAGER`)**, I want to download application records as a formatted Excel workbook filtered by branch and scheme, so that I can perform offline compliance audits.
* **Traceability:** Linked to [**BR-04**](#epic-4-reporting-and-analytics-manager), [**FR-4.2**](#functional-requirement-fr-42-consolidated-report-export-engine) | [`ManagerController.java#L69-L84`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/ManagerController.java#L69-L84), [`ExportService.java#L82-L119`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/service/ExportService.java#L82-L119)
* **Status:** **Done**
* **Acceptance Criteria:**
  * **Scenario 1 [US-035.AC-1] (Excel Download with Applied Filters):**
    * **Given** a Manager selects Scheme `"APY"` and Branch `"Meerut City"` on `/manager_dashboard`,
    * **When** they click "Download Excel (.xlsx)",
    * **Then** the server streams file `applications_report_APY_Meerut_City.xlsx` containing bold header cells and populated rows matching the selected filters.

#### US-036: Filtered CSV Data Export
* **Role & Need:** As a **Data Analyst / Auditor**, I want to export scheme data into RFC-compliant CSV format with proper character escaping, so that data can be loaded into external BI tools.
* **Traceability:** Linked to [**BR-04**](#epic-4-reporting-and-analytics-manager), [**FR-4.2**](#functional-requirement-fr-42-consolidated-report-export-engine) | [`ManagerController.java#L86-L101`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/ManagerController.java#L86-L101), [`ExportService.java#L121-L142`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/service/ExportService.java#L121-L142)
* **Status:** **Done**
* **Acceptance Criteria:**
  * **Scenario 1 [US-036.AC-1] (CSV Output & Escaping):**
    * **Given** application remarks contain commas or quotation marks,
    * **When** the Manager exports to CSV via `/manager/export/csv`,
    * **Then** the output contains standard headers, escapes internal quotation marks by doubling them (`""`) and encloses comma-delimited text in quotes pursuant to RFC 4180, and streams with HTTP header `Content-Disposition: attachment; filename=applications_report.csv`.

---

## Epic 5: Access Control, Identity & Session Security (All Roles)

### Business Requirement
* **BR-05:** Guarantee secure authentication, role-based boundary separation, password hashing, and anti-caching protection across all portal interactions.

---

### Functional Requirement FR-5.1: Authentication & Role Authorization Guards

#### US-037: Secure Form Login & Role Redirection
* **Role & Need:** As an **Authenticated Employee**, I want to log in with my username and password and land directly on my designated dashboard, so that I can start work without manual navigation.
* **Traceability:** Linked to [**BR-05**](#epic-5-access-control-identity--session-security-all-roles), [**FR-5.1**](#functional-requirement-fr-51-authentication--role-authorization-guards) | [`SecurityConfig.java#L44-L47`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/config/SecurityConfig.java#L44-L47), [`AuthController.java#L507-L522`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AuthController.java#L507-L522)
* **Status:** **Done**
* **Acceptance Criteria:**
  * **Scenario 1 [US-037.AC-1] (Role-Based Landing Page Dispatch):**
    * **Given** valid credentials,
    * **When** authenticated, `/role-redirect` routes:
      * `ROLE_ADMIN` $\rightarrow$ `/admin`
      * `ROLE_USER` or `ROLE_MAKER` $\rightarrow$ `/dashboard`
      * `ROLE_APPROVER` $\rightarrow$ `/approver_dashboard`
      * `ROLE_MANAGER` $\rightarrow$ `/manager_dashboard`

#### US-038: Invalid Login Credential Handling
* **Role & Need:** As an **Unauthorized User**, I want invalid credentials rejected with generic error feedback, so that account enumeration is mitigated.
* **Traceability:** Linked to [**BR-05**](#epic-5-access-control-identity--session-security-all-roles), [**FR-5.1**](#functional-requirement-fr-51-authentication--role-authorization-guards) | [`login.html#L85-L87`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/login.html#L85-L87)
* **Status:** **Done**
* **Acceptance Criteria:**
  * **Scenario 1 [US-038.AC-1] (Invalid Credentials Rejection):**
    * **Given** invalid password submitted for a user,
    * **When** Spring Security processes authentication,
    * **Then** authentication fails, the user is redirected to `/login?error`, and an alert banner states: `"Invalid Employee ID or Password."`

#### US-039: Enforcing URL-Level Role Authorization Guards
* **Role & Need:** As a **Security Officer**, I want all privileged endpoints strictly guarded by role at the filter chain level, so that unauthorized roles cannot reach admin or approver functions.
* **Traceability:** Linked to [**BR-05**](#epic-5-access-control-identity--session-security-all-roles), [**FR-5.1**](#functional-requirement-fr-51-authentication--role-authorization-guards) | [`SecurityConfig.java#L37-L43`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/config/SecurityConfig.java#L37-L43)
* **Status:** **Partial**
* **Acceptance Criteria:**
  * **Scenario 1 [US-039.AC-1] (Manager Endpoint Access Restriction):**
    * **Given** a user with `ROLE_USER` attempts to access `/manager_dashboard`,
    * **When** the filter chain evaluates `.requestMatchers("/manager_dashboard", "/manager/**").hasRole("MANAGER")`,
    * **Then** HTTP 403 Forbidden is returned.
  * **Scenario 2 [US-039.AC-2] (Admin Dashboard Authorization Flaw):**
    * **Given** a user with `ROLE_USER` directly requests `GET /admin` or `POST /decision`,
    * **When** evaluated against `SecurityConfig.java`,
    * **Then** *Expected:* 403 Forbidden; *Actual Behavior:* Request is permitted because `/admin` and `/decision` lack explicit `.hasRole()` guards and only require generic `.anyRequest().authenticated()`.

---

### Functional Requirement FR-5.2: Self-Service Administration & Credential Maintenance

#### US-040: Self-Service Branch Administrator Registration
* **Role & Need:** As a **New Bank Branch Representative**, I want to register our bank branch on the public portal, so that we can establish administrative credentials and begin onboarding staff.
* **Traceability:** Linked to [**BR-05**](#epic-5-access-control-identity--session-security-all-roles), [**FR-5.2**](#functional-requirement-fr-52-self-service-administration--credential-maintenance) | [`AuthController.java#L114-L139`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AuthController.java#L114-L139), [`login.html#L127-L160`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/login.html#L127-L160)
* **Status:** **Done**
* **Acceptance Criteria:**
  * **Scenario 1 [US-040.AC-1] (Self-Service Branch Admin Registration):**
    * **Given** an unauthenticated visitor fills `username`, `email`, `password`, and `bankName` on `/register`,
    * **When** submitted,
    * **Then** a new user is created with BCrypt password, assigned `role = "ADMIN"`, bound to `branch = bankName`, and redirected to `/login` with success details.

#### US-041: Authenticated Password Change
* **Role & Need:** As an **Authenticated Employee**, I want to update my security password from Account Settings, so that my account credentials remain secure.
* **Traceability:** Linked to [**BR-05**](#epic-5-access-control-identity--session-security-all-roles), [**FR-5.2**](#functional-requirement-fr-52-self-service-administration--credential-maintenance) | [`AuthController.java#L534-L564`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AuthController.java#L534-L564), [`account_settings.html`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/account_settings.html)
* **Status:** **Done**
* **Acceptance Criteria:**
  * **Scenario 1 [US-041.AC-1] (Successful Authenticated Password Change):**
    * **Given** an authenticated user enters correct `currentPassword` and matching `newPassword` / `confirmPassword`,
    * **When** submitted,
    * **Then** the new password is hashed with BCrypt, saved to `users`, and a success alert confirms the change.
  * **Scenario 2 [US-041.AC-2] (Invalid Current Password Rejection):**
    * **Given** the user enters an incorrect current password,
    * **When** submitted,
    * **Then** the request is rejected with flash error: `"Current password is incorrect."`

---

### Functional Requirement FR-5.3: Password Recovery via One-Time Passwords (OTP)

#### US-042: OTP Generation for Password Recovery
* **Role & Need:** As an **Employee**, I want to initiate a password recovery request and receive an OTP via email, so that my identity is verified before resetting my password.
* **Traceability:** Linked to [**BR-05**](#epic-5-access-control-identity--session-security-all-roles), [**FR-5.3**](#functional-requirement-fr-53-password-recovery-via-one-time-passwords-otp) | [`PasswordResetController.java#L34-L60`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/PasswordResetController.java#L34-L60), [`OtpService.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/service/OtpService.java)
* **Status:** **Done**
* **Acceptance Criteria:**
  * **Scenario 1 [US-042.AC-1] (OTP Dispatch for Password Reset):**
    * **Given** an employee inputs registered email and matching current password on `/forgot-password`,
    * **When** submitted,
    * **Then** `OtpService` generates a 6-digit passcode valid for 5 minutes, dispatches it via email, logs the message in `SystemNotification`, and redirects the user to `/verify-otp`.

#### US-043: OTP Verification & Expiry Handling
* **Role & Need:** As an **Employee**, I want to enter my received OTP, so that I am authenticated to configure a new password.
* **Traceability:** Linked to [**BR-05**](#epic-5-access-control-identity--session-security-all-roles), [**FR-5.3**](#functional-requirement-fr-53-password-recovery-via-one-time-passwords-otp) | [`PasswordResetController.java#L71-L82`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/PasswordResetController.java#L71-L82), [`OtpService.java#L22-L37`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/service/OtpService.java#L22-L37)
* **Status:** **Done**
* **Acceptance Criteria:**
  * **Scenario 1 [US-043.AC-1] (Successful OTP Verification and Password Reset):**
    * **Given** the user enters the exact 6-digit OTP within 5 minutes,
    * **When** submitted,
    * **Then** `validateOtp()` returns true, removes the OTP from memory to prevent reuse, and advances to `/reset-password`.
  * **Scenario 2 [US-043.AC-2] (Expired or Tampered OTP Submission):**
    * **Given** the OTP has expired (> 5 minutes) or is incorrect,
    * **When** submitted,
    * **Then** the request is rejected with error: `"Invalid or expired OTP!"`, and the user remains on `/verify-otp`.

#### US-044: True Forgotten Password Recovery (Without Current Password)
* **Role & Need:** As an **Employee who has forgotten their password**, I want to reset my password using only my verified email and an OTP, so that I can regain access if my password is completely forgotten.
* **Traceability:** Linked to [**BR-05**](#epic-5-access-control-identity--session-security-all-roles), [**FR-5.3**](#functional-requirement-fr-53-password-recovery-via-one-time-passwords-otp) | [`PasswordResetController.java#L48-L52`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/PasswordResetController.java#L48-L52)
* **Status:** **Not built**
* **Acceptance Criteria:**
  * **Scenario 1 [US-044.AC-1] (Permanent Lockout on True Forgotten Password):**
    * **Given** a user has genuinely forgotten their password and knows only their email,
    * **When** they attempt password recovery on `/forgot-password`,
    * **Then** *Expected:* System allows recovery via email OTP without entering current password; *Actual Behavior:* Controller strictly executes `passwordEncoder.matches(currentPassword, user.getPassword())`, causing permanent lockout for any user who cannot supply their existing password.
