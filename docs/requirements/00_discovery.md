# Retrospective Requirements Documentation: Discovery Analysis

> **Document Type:** Retrospective Requirements Documentation  
> **Target System:** Vartalaap Banking Portal (Java 17, Spring Boot 3.2.3, Thymeleaf, Spring Security, Spring Data JPA)  
> **Source Base:** `/Users/adikansal2608/Desktop/Vartalaap Banking`  
> **Status:** Phase 1 Discovery Artifact  

---

## 1. Implemented Schemes & Form Data Collection

The system implements five central government social security and credit/investment schemes. Application intake is handled through dedicated Thymeleaf forms submitted by authenticated Makers (`USER` role) and persisted to individual relational database entities.

### 1.1 Atal Pension Yojana (APY)
* **Code Traceability:**
  * Endpoint Mappings: `GET /apy`, `POST /submitApy` in [`AuthController.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AuthController.java#L141-L175)
  * Data Model Entity: [`apyForm.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/model/apyForm.java)
  * Data Transfer Object: [`ApyDTO.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/dto/ApyDTO.java)
  * Form Template: [`apy.html`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/apy.html#L320-L403)
  * Seeded Static Fields: [`UserDataSeeder.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/dataseed/UserDataSeeder.java#L60-L67)
* **Collected Data Fields:**
  1. `fullName`: Applicant's full name (Input type: `text`, mandatory `required`, maps to `apyForm.fullName`).
  2. `age`: Applicant's age (Input type: `text`, mandatory `required`, maps to `apyForm.age` as `int`).
  3. `aadharCard`: 12-digit Aadhaar number (Input type: `text`, pattern `^\d{12}$`, min/max length 12, mandatory `required`, maps to `apyForm.aadharCard`).
  4. `pensionTier`: Target monthly pension tier (Input type: `select` dropdown with values `1000`, `2000`, `3000`, `4000`, `5000`, mandatory `required`, maps to `apyForm.pensionTier`).
  5. `contriAmount`: Monthly contribution amount (Input type: `text`, label "Contribution Amount", mandatory `required`, maps to `apyForm.contriAmount`).
  6. `mobileNumber`: 10-digit phone number (Input type: `text`, pattern `^\d{10}$`, min/max length 10, mandatory `required`, passed as request parameter). *Traceability note: Captured in HTTP parameters, but not stored in dedicated column in `apyForm.java`.*
  7. Dynamic Fields: Any admin-defined fields for APY (types `text`, `number`, or `date`), serialized into `apyForm.additionalData` JSON.
* **Document Attachments Collected:**
  * `aadharDoc`: Multipart file upload for Aadhaar card copy (saved to `/uploads/`, path stored in `apyForm.aadharDocPath`).
  * `panDoc`: Multipart file upload for PAN card copy (path stored in `apyForm.panDocPath`).
  * `cancelledChequeDoc`: Multipart file upload for Cancelled Cheque (path stored in `apyForm.cancelledChequeDocPath`).
* **System-Populated Fields (`apyForm.onCreate()`):**
  * `schemeName`: Fixed string `"Atal Pension Yojana"`.
  * `status`: Initialized to `"Pending"`.
  * `submissionDate`: Set to `LocalDate.now()`.
  * `submittedBy`: Set to `Authentication.getName()` of current user.

---

### 1.2 Pradhan Mantri Jeevan Jyoti Bima Yojana (PMJJBY)
* **Code Traceability:**
  * Endpoint Mappings: `GET /pmjjby`, `POST /submitPmjjby` in [`AuthController.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AuthController.java#L177-L215)
  * Data Model Entity: [`pmjjbyForm.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/model/pmjjbyForm.java)
  * Data Transfer Object: [`PmjjbyDTO.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/dto/PmjjbyDTO.java)
  * Form Template: [`pmjjby.html`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/pmjjby.html#L386-L492)
  * Seeded Static Fields: [`UserDataSeeder.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/dataseed/UserDataSeeder.java#L42-L50)
* **Collected Data Fields:**
  1. `fullName`: Customer full name (Input type: `text`, mandatory `required`, maps to `pmjjbyForm.fullName`).
  2. `age`: Customer age (Input type: `text`, mandatory `required`, maps to `pmjjbyForm.age`).
  3. `aadharCard`: 12-digit Aadhaar number (Input type: `text`, pattern `^\d{12}$`, min/max length 12, mandatory `required`, maps to `pmjjbyForm.aadharCard`).
  4. `bankAcc`: Savings bank account number (Input type: `text`, mandatory `required`, maps to `pmjjbyForm.bankAcc`).
  5. `ifscCode`: Bank branch IFSC code (Input type: `text`, mandatory `required`). *Traceability note: `pmjjbyForm.java` entity does NOT have an `ifscCode` column; captured via `allParams` dynamic fields map into `additionalData` JSON.*
  6. `panCard`: PAN card number (Input type: `text`, optional). *Traceability note: `pmjjbyForm.java` entity does NOT have a `panCard` column; captured via `allParams` dynamic fields map into `additionalData` JSON.*
  7. `mobileNumber`: 10-digit mobile number (Input type: `text`, pattern `^\d{10}$`, min/max length 10, mandatory `required`, maps to `pmjjbyForm.mobileNumber`).
  8. Consent Confirmation: Checkbox "I confirm the availability of consent" (mandatory `required` in HTML).
  9. Auto-Debit Authorization: Checkbox "I authorize auto-debit for premium payment" (mandatory `required` in HTML).
  10. Dynamic Fields: Admin-defined dynamic fields serialized to `pmjjbyForm.additionalData` JSON.
* **Document Attachments Collected:**
  * `consentDoc`: Mandatory consent form upload (`required` in HTML and controller, path stored in `pmjjbyForm.consentDocPath`).
  * `autoDebitDoc`: Mandatory auto-debit mandate document upload (`required` in HTML and controller, path stored in `pmjjbyForm.autoDebitDocPath`).
  * `aadharDoc`: Optional Aadhaar copy upload (path stored in `pmjjbyForm.aadharDocPath`).
  * `panDoc`: Optional PAN card upload (path stored in `pmjjbyForm.panDocPath`).
  * `cancelledChequeDoc`: Optional Cancelled Cheque upload (path stored in `pmjjbyForm.cancelledChequeDocPath`).
* **System-Populated Fields (`pmjjbyForm.onCreate()`):**
  * `schemeName`: `"Pradhan Mantri Jeevan Jyoti Bima Yojana"`.
  * `amount`: Fixed string `"436"` (representing the statutory annual premium of ₹436).
  * `status`: `"Pending"`.
  * `submissionDate`: `LocalDate.now()`.
  * `submittedBy`: `Authentication.getName()`.

---

### 1.3 Pradhan Mantri Suraksha Bima Yojana (PMSBY)
* **Code Traceability:**
  * Endpoint Mappings: `GET /pmsby`, `POST /submitPmsby` in [`AuthController.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AuthController.java#L217-L255)
  * Data Model Entity: [`pmsbyForm.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/model/pmsbyForm.java)
  * Data Transfer Object: [`PmsbyDTO.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/dto/PmsbyDTO.java)
  * Form Template: [`pmsby.html`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/pmsby.html#L345-L450)
  * Seeded Static Fields: [`UserDataSeeder.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/dataseed/UserDataSeeder.java#L51-L59)
* **Collected Data Fields:**
  1. `fullName`: Customer full name (Input type: `text`, mandatory `required`, maps to `pmsbyForm.fullName`).
  2. `age`: Customer age (Input type: `text`, mandatory `required`, maps to `pmsbyForm.age`).
  3. `aadharCard`: 12-digit Aadhaar number (Input type: `text`, pattern `\d{12}$`, min/max length 12, mandatory `required`, maps to `pmsbyForm.aadharCard`).
  4. `bankAcc`: Savings bank account number (Input type: `text`, mandatory `required`, maps to `pmsbyForm.bankAcc`).
  5. `ifscCode`: Bank IFSC code (Input type: `text`, mandatory `required`). *Traceability note: `pmsbyForm.java` entity does NOT have an `ifscCode` column; captured via dynamic fields map.*
  6. `panCard`: PAN card number (Input type: `text`, mandatory `required`, maps to `pmsbyForm.panCard`).
  7. `mobileNumber`: Mobile number input (Input type: `text`, pattern `^\d{10}$`, min/max length 10). *Traceability note: In `pmsby.html#L375`, this input has `id="mobileNumber"` but is missing `name="mobileNumber"`, and `pmsbyForm.java` has no `mobileNumber` attribute. Field is discarded on submission.*
  8. Consent Confirmation: Checkbox "I confirm the availability of consent" (mandatory `required` in HTML).
  9. Auto-Debit Authorization: Checkbox "I authorize auto-debit for premium payment" (mandatory `required` in HTML).
  10. Dynamic Fields: Admin-defined dynamic fields serialized to `pmsbyForm.additionalData` JSON.
* **Document Attachments Collected:**
  * `consentDoc`: Mandatory consent document (`required` in HTML, path stored in `pmsbyForm.consentDocPath`).
  * `autoDebitDoc`: Mandatory auto-debit mandate document (`required` in HTML, path stored in `pmsbyForm.autoDebitDocPath`).
  * `aadharDoc`: Optional Aadhaar copy upload (path stored in `pmsbyForm.aadharDocPath`).
  * `panDoc`: Optional PAN card upload (path stored in `pmsbyForm.panDocPath`).
  * `cancelledChequeDoc`: Optional Cancelled Cheque upload (path stored in `pmsbyForm.cancelledChequeDocPath`).
* **System-Populated Fields (`pmsbyForm.onCreate()`):**
  * `schemeName`: `"Pradhan Mantri Suraksha Bima Yojana"`.
  * `amount`: Fixed string `"20"` (representing the statutory annual premium of ₹20).
  * `status`: `"Pending"`.
  * `submissionDate`: `LocalDate.now()`.
  * `submittedBy`: `Authentication.getName()`.

---

### 1.4 Kisan Vikas Patra (KVP)
* **Code Traceability:**
  * Endpoint Mappings: `GET /kvp`, `POST /submitKvp` in [`AuthController.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AuthController.java#L257-L288)
  * Data Model Entity: [`kvpForm.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/model/kvpForm.java)
  * Data Transfer Object: [`KvpDTO.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/dto/KvpDTO.java)
  * Form Template: [`kvp.html`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/kvp.html#L331-L415)
  * Seeded Static Fields: [`UserDataSeeder.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/dataseed/UserDataSeeder.java#L68-L76)
* **Collected Data Fields:**
  1. `fullName`: Customer full name (Input type: `text`, mandatory `required`, maps to `kvpForm.fullName`).
  2. `age`: Customer age (Input type: `number`, mandatory `required`, maps to `kvpForm.age`).
  3. `aadharCard`: 12-digit Aadhaar number (Input type: `text`, pattern `^\d{12}$`, min/max length 12, mandatory `required`, maps to `kvpForm.aadharCard`).
  4. `bankAcc`: Savings bank account number (Input type: `text`, mandatory `required`, maps to `kvpForm.bankAcc`).
  5. `depositAmount`: Investment deposit amount (Input type: `number`, min=1000, mandatory `required`, maps to `kvpForm.depositAmount`).
  6. `nomineeName`: Beneficiary / nominee name (Input type: `text`, mandatory `required`, maps to `kvpForm.nomineeName`).
  7. `mobileNumber`: 10-digit mobile number (Input type: `text`, pattern `^\d{10}$`, min/max length 10, mandatory `required`, maps to `kvpForm.mobileNumber`).
  8. Details Confirmation: Checkbox "I confirm the details provided are correct" (mandatory `required` in HTML).
  9. Dynamic Fields: Admin-defined dynamic fields serialized to `kvpForm.additionalData` JSON.
* **Document Attachments Collected:**
  * `aadharDoc`: Optional Aadhaar copy upload (path stored in `kvpForm.aadharDocPath`).
  * `panDoc`: Optional PAN card upload (path stored in `kvpForm.panDocPath`).
  * `cancelledChequeDoc`: Optional Cancelled Cheque upload (path stored in `kvpForm.cancelledChequeDocPath`).
* **System-Populated Fields (`kvpForm.onCreate()`):**
  * `schemeName`: `"Kisan Vikas Patra"`.
  * `status`: `"Pending"`.
  * `submissionDate`: `LocalDate.now()`.
  * `submittedBy`: `Authentication.getName()`.

---

### 1.5 Pradhan Mantri Mudra Yojana (PMMY)
* **Code Traceability:**
  * Endpoint Mappings: `GET /pmmy`, `POST /submitPmmy` in [`AuthController.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AuthController.java#L290-L323)
  * Data Model Entity: [`pmmyForm.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/model/pmmyForm.java)
  * Data Transfer Object: [`PmmyDTO.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/dto/PmmyDTO.java)
  * Form Template: [`pmmy.html`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/pmmy.html#L330-L426)
  * Seeded Static Fields: [`UserDataSeeder.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/dataseed/UserDataSeeder.java#L77-L85)
* **Collected Data Fields:**
  1. `fullName`: Applicant name (Input type: `text`, mandatory `required`, maps to `pmmyForm.fullName`).
  2. `aadharCard`: 12-digit Aadhaar number (Input type: `text`, pattern `^\d{12}$`, min/max length 12, mandatory `required`, maps to `pmmyForm.aadharCard`).
  3. `bankAcc`: Savings bank account number (Input type: `text`, mandatory `required`, maps to `pmmyForm.bankAcc`).
  4. `businessType`: Mudra business category (Input type: `select` dropdown with options `Shishu`, `Kishore`, `Tarun`, mandatory `required`, maps to `pmmyForm.businessType`).
  5. `loanAmount`: Requested loan amount in INR (Input type: `number`, mandatory `required`, maps to `pmmyForm.loanAmount`).
  6. `businessAddress`: Physical address of business enterprise (Input type: `text`, mandatory `required`, maps to `pmmyForm.businessAddress`).
  7. `mobileNumber`: 10-digit mobile number (Input type: `text`, pattern `^\d{10}$`, min/max length 10, mandatory `required`, maps to `pmmyForm.mobileNumber`).
  8. Eligibility Confirmation: Checkbox "I confirm my eligibility for Mudra Loan" (mandatory `required` in HTML).
  9. Dynamic Fields: Admin-defined dynamic fields serialized to `pmmyForm.additionalData` JSON.
* **Document Attachments Collected:**
  * `aadharDoc`: Optional Aadhaar copy upload (path stored in `pmmyForm.aadharDocPath`).
  * `panDoc`: Optional PAN card copy upload (path stored in `pmmyForm.panDocPath`).
  * `cancelledChequeDoc`: Optional Cancelled Cheque upload (path stored in `pmmyForm.cancelledChequeDocPath`).
  * `geotaggedPhoto`: Geotagged photo of business location (`required` in HTML template line 415, path stored in `pmmyForm.geotaggedPhotoPath`).
* **System-Populated Fields (`pmmyForm.onCreate()`):**
  * `schemeName`: `"Pradhan Mantri Mudra Yojana"`.
  * `status`: `"Pending"`.
  * `submissionDate`: `LocalDate.now()`.
  * `submittedBy`: `Authentication.getName()`.

---

## 2. User Roles and Authorization Matrix

The application defines four functional roles stored in the `users.role` database column (`src/main/java/com/example/demo/model/User.java`). Roles are loaded as granted authorities with the prefix `ROLE_` via [`UserService.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/service/UserService.java#L26).

```mermaid
graph LR
    Anonymous[Anonymous / Public] -->|Authenticate| RoleRedirect["/role-redirect"]
    RoleRedirect -->|ROLE_USER / ROLE_MAKER| MakerDash["Maker Dashboard (/dashboard)"]
    RoleRedirect -->|ROLE_APPROVER| ApproverDash["Approver Dashboard (/approver_dashboard)"]
    RoleRedirect -->|ROLE_MANAGER| ManagerDash["Manager Dashboard (/manager_dashboard)"]
    RoleRedirect -->|ROLE_ADMIN| AdminDash["Admin Portal (/admin)"]
```

### Detailed Functional Permissions per Role

| Capability | Anonymous | `USER` / `MAKER` | `APPROVER` (Checker) | `MANAGER` | `ADMIN` | Code Traceability |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| View Landing Page & System Stats | Yes | Yes | Yes | Yes | Yes | [`AuthController.java#L91-100`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AuthController.java#L91-L100) |
| Self-Register New Bank Admin Account | Yes | Yes | Yes | Yes | Yes | [`AuthController.java#L114-139`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AuthController.java#L114-L139) |
| Self-Service Password Reset via OTP | Yes | Yes | Yes | Yes | Yes | [`PasswordResetController.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/PasswordResetController.java) |
| Access Maker Dashboard (`/dashboard`) | No | **Yes** | No UI link* | No UI link* | No UI link* | [`AuthController.java#L363-402`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AuthController.java#L363-L402) |
| Submit Scheme Forms (APY, PMJJBY, PMSBY, KVP, PMMY) | No | **Yes** | No UI link* | No UI link* | No UI link* | [`AuthController.java#L141-323`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AuthController.java#L141-L323) |
| View Own Branch Applications & Remarks | No | **Yes** | No (Views All) | No (Views Aggregates) | No | [`AuthController.java#L373-379`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AuthController.java#L373-L379) |
| Access Approver Review Dashboard | No | No UI link* | **Yes** | No UI link* | No UI link* | [`AuthController.java#L430-465`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AuthController.java#L430-L465) |
| View System Compliance Check Status | No | Yes (own rows) | **Yes** (all rows) | No | No | `*Service.java#getAll*Transactions` |
| View KYC Documents In-Browser | No | No | **Yes** | No | No | [`approver_dashboard.html#L1306-1346`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/approver_dashboard.html#L1306-L1346) |
| Make Decision (`Approved`/`Rejected`/`Investigate`) | No | No UI link* | **Yes** | No | No | [`AuthController.java#L467-504`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AuthController.java#L467-L504) |
| Access Manager Dashboard | No | **Forbidden** (403) | **Forbidden** (403) | **Yes** | **Forbidden** (403)** | [`SecurityConfig.java#L42`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/config/SecurityConfig.java#L42) |
| View Branch Performance Rankings Table | No | No | No | **Yes** | No | [`ManagerController.java#L40-43`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/ManagerController.java#L40-L43) |
| View Cross-Branch Volume Charts | No | No | No | **Yes** | No | [`manager_dashboard.html#L386-396`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/manager_dashboard.html#L386-L396) |
| Export Reports to Excel (`.xlsx`) & CSV | No | No | No | **Yes** | No | [`ManagerController.java#L69-101`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/ManagerController.java#L69-L101) |
| Access Admin Dashboard (`/admin`) | No | No UI link* | No UI link* | No UI link* | **Yes** | [`AdminController.java#L38-68`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AdminController.java#L38-L68) |
| Create New System User & Generate Temp PW | No | No | No | No | **Yes** | [`AdminController.java#L70-114`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AdminController.java#L70-L114) |
| Modify Existing User Role | No | No | No | No | **Yes** | [`AdminController.java#L116-132`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AdminController.java#L116-L132) |
| Delete User (Non-Admin only) | No | No | No | No | **Yes** | [`AdminController.java#L135-157`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AdminController.java#L135-L157) |
| Add / Delete Dynamic Form Fields | No | No | No | No | **Yes** | [`AdminController.java#L159-204`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AdminController.java#L159-L204) |
| Enable / Disable Core Static Form Fields | No | No | No | No | **Yes** | [`AdminController.java#L184-217`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AdminController.java#L184-L217) |
| Inspect System Notification Outbox Log | No | No | No | No | **Yes** | [`AdminController.java#L65`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AdminController.java#L65) |
| Update Personal Profile | No | Yes | Yes | No UI link | Yes | [`AuthController.java#L404-428`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AuthController.java#L404-L428) |
| Change Password (`/account-settings`) | No | Yes | Yes | Yes | Yes | [`AuthController.java#L524-564`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AuthController.java#L524-L564) |

*\*Security Observation:* In [`SecurityConfig.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/config/SecurityConfig.java#L37-L43), only `/manager_dashboard` and `/manager/**` are guarded by role (`hasRole("MANAGER")`). Endpoints like `/admin`, `/approver_dashboard`, and `/decision` do not have URL-level role guards in `SecurityConfig`; access is guided primarily by UI navigation and `/role-redirect`.

---

## 3. Application Status Lifecycle

Applications across all five schemes move through a four-state lifecycle governed by Maker submissions and Checker review actions.

```mermaid
stateDiagram-v2
    [*] --> Pending: Maker Submits Form (onCreate)
    
    Pending --> Approved: Checker Clicks 'Approve' (POST /decision)
    Pending --> Rejected: Checker Clicks 'Reject' with Mandatory Remark (POST /decision)
    Pending --> Investigate: Checker Clicks 'Investigate' with Mandatory Remark (POST /decision)
    
    Approved --> [*]: Final State (UI Action Locked)
    Rejected --> [*]: Final State (UI Action Locked)
    Investigate --> [*]: Final State in Current Code (UI Action Locked)
```

### State Definitions & Transitions
1. **`Pending`**:
   * *Trigger:* Initiated automatically when a Maker submits any scheme registration form (`form.onCreate()` in [`apyForm.java#L45`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/model/apyForm.java#L45), [`pmjjbyForm.java#L47`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/model/pmjjbyForm.java#L47), [`pmsbyForm.java#L47`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/model/pmsbyForm.java#L47), [`kvpForm.java#L40`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/model/kvpForm.java#L40), [`pmmyForm.java#L41`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/model/pmmyForm.java#L41)).
   * *Meaning:* Application is queued in the Approver review pool. No decision has been made.
2. **`Approved`**:
   * *Trigger:* Checker selects "Approve" inside the modal on [`approver_dashboard.html`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/approver_dashboard.html#L1375), triggering `POST /decision` (`action="Approved"`). Remark is optional.
   * *Target State Update:* Service updates entity status to `"Approved"` and writes remark (if any) via `updateStatusAndRemark`.
3. **`Rejected`**:
   * *Trigger:* Checker selects "Reject" on [`approver_dashboard.html`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/approver_dashboard.html#L1379), triggering `POST /decision` (`action="Rejected"`).
   * *Rule:* A non-empty remark is strictly enforced by client-side validation (`approver_dashboard.html#L1379-1382`).
   * *Target State Update:* Entity status set to `"Rejected"`.
4. **`Investigate`**:
   * *Trigger:* Checker selects "Investigate" on [`approver_dashboard.html`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/approver_dashboard.html#L1379), triggering `POST /decision` (`action="Investigate"`).
   * *Rule:* A non-empty remark is strictly enforced by client-side validation (`approver_dashboard.html#L1379-1382`).
   * *Target State Update:* Entity status set to `"Investigate"`.

### Decision Immutability
* Once an application moves away from `Pending` (i.e. status becomes `Approved`, `Rejected`, or `Investigate`), the Checker dashboard locks the review UI (`approver_dashboard.html#L1241-1279`):
  * The decision modal hides the action footer (`footer.style.display = "none"`).
  * The remark input becomes `readOnly = true` with placeholder `"Decision already finalized."`.
  * A banner is displayed: `"🔒 Final Decision: [status]"`.
  * *Code Gap:* The backend endpoints in [`ApyService.java#L114`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/service/ApyService.java#L114), [`PmjjbyService.java#L66`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/service/PmjjbyService.java#L66), [`PmsbyService.java#L66`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/service/PmsbyService.java#L66), [`KvpService.java#L66`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/service/KvpService.java#L66), and [`PmmyService.java#L66`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/service/PmmyService.java#L66) do not enforce immutability at the service level; immutability is solely UI-enforced.

---

## 4. Implemented Validation & Compliance Rules (Per Scheme)

In addition to HTML form validations (e.g. regex patterns), each scheme service implements an algorithmic compliance engine that tags applications as `"Compliant"` or `"Non-Compliant"` for the Approver's review.

### 4.1 APY Compliance Engine
* **Source:** [`ApyService.java#L19-L54`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/service/ApyService.java#L19-L54) and [`checkCompliance(form)`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/service/ApyService.java#L95-L111)
* **Static Matrix (Age vs Pension Tier vs Required Minimum Monthly Contribution):**

| Entry Age | Monthly Pension ₹1,000 | Monthly Pension ₹2,000 | Monthly Pension ₹3,000 | Monthly Pension ₹4,000 | Monthly Pension ₹5,000 |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **18** | ₹42.00 | ₹84.00 | ₹126.00 | ₹168.00 | ₹210.00 |
| **20** | ₹50.00 | ₹100.00 | ₹150.00 | ₹198.00 | ₹248.00 |
| **25** | ₹76.00 | ₹151.00 | ₹226.00 | ₹301.00 | ₹376.00 |
| **30** | ₹116.00 | ₹231.00 | ₹347.00 | ₹462.00 | ₹577.00 |
| **35** | ₹181.00 | ₹362.00 | ₹543.00 | ₹722.00 | ₹902.00 |
| **40** | ₹291.00 | ₹582.00 | ₹873.00 | ₹1,154.00 | ₹1,454.00 |

* **Execution Logic:**
  1. Parses `pensionTier` into an integer and `contriAmount` into a double. If either is unparseable or null, evaluates to `"Non-Compliant"`.
  2. Matches applicant's exact `age` and `pensionTier` against the matrix.
  3. Evaluates to `"Compliant"` IF AND ONLY IF `contriAmount >= rule.requiredContribution`.
  4. If applicant's age is not explicitly in the chart (e.g. 19, 21–24, 26–29, 31–34, 36–39, or outside 18–40), evaluates to `"Non-Compliant"`.
* **Document Status Check:** Evaluates to `"All Present"` if `aadharDocPath`, `panDocPath`, and `cancelledChequeDocPath` are all non-null and non-empty; otherwise `"Missing"`.

---

### 4.2 PMJJBY Compliance Engine
* **Source:** [`PmjjbyService.java#L55-L63`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/service/PmjjbyService.java#L55-L63)
* **Rules:**
  1. **Age Boundary Rule:** Evaluates `age >= 18 && age <= 50`. If age is under 18 or over 50, evaluates to `"Non-Compliant"`.
  2. **Aadhaar Requirement:** `aadharCard` must not be null or empty string.
  3. **Bank Account Requirement:** `bankAcc` must not be null or empty string.
  4. Evaluates to `"Compliant"` if all three pass; otherwise `"Non-Compliant"`.
* **Document Status Check (`PmjjbyService.java#L23-28`):** Evaluates to `"All Present"` only if all five document paths (`consentDocPath`, `autoDebitDocPath`, `aadharDocPath`, `panDocPath`, `cancelledChequeDocPath`) are present; otherwise `"Missing"`.

---

### 4.3 PMSBY Compliance Engine
* **Source:** [`PmsbyService.java#L56-L64`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/service/PmsbyService.java#L56-L64)
* **Rules:**
  1. **Age Boundary Rule:** Evaluates `age >= 18 && age <= 70`. If under 18 or over 70, evaluates to `"Non-Compliant"`.
  2. **PAN Card Requirement:** `panCard` must not be null or empty string.
  3. **Aadhaar Requirement:** `aadharCard` must not be null or empty string.
  4. Evaluates to `"Compliant"` if all three pass; otherwise `"Non-Compliant"`.
* **Document Status Check (`PmsbyService.java#L23-28`):** Evaluates to `"All Present"` only if all five document paths (`consentDocPath`, `autoDebitDocPath`, `aadharDocPath`, `panDocPath`, `cancelledChequeDocPath`) are present; otherwise `"Missing"`.

---

### 4.4 KVP Compliance Engine
* **Source:** [`KvpService.java#L51-L66`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/service/KvpService.java#L51-L66)
* **Rules (Evaluated sequentially with descriptive non-compliance strings):**
  1. **Age Rule:** If `age < 18`, evaluates to `"Non-Compliant (Minor)"`.
  2. **Aadhaar Format Rule:** If `aadharCard == null || aadharCard.length() != 12`, evaluates to `"Non-Compliant (Invalid Aadhaar)"`.
  3. **Deposit Presence:** If `depositAmount == null || depositAmount.trim().isEmpty()`, evaluates to `"Non-Compliant (Missing Amount)"`.
  4. **Minimum Deposit Amount:** Parses `depositAmount` digits. If `amt < 1000`, evaluates to `"Non-Compliant (Min ₹1000)"`.
  5. If parsing fails, evaluates to `"Non-Compliant (Invalid Amount)"`.
  6. Evaluates to `"Compliant"` if all checks pass.
* **Document Status Check (`KvpService.java#L22-25`):** Evaluates to `"All Present"` if `aadharDocPath`, `panDocPath`, and `cancelledChequeDocPath` are all present; otherwise `"Missing"`.

---

### 4.5 PMMY (Mudra) Compliance Engine
* **Source:** [`PmmyService.java#L53-L72`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/service/PmmyService.java#L53-L72)
* **Rules (Evaluated sequentially with descriptive non-compliance strings):**
  1. **Aadhaar Format Rule:** If `aadharCard == null || aadharCard.length() != 12`, evaluates to `"Non-Compliant (Invalid Aadhaar)"`.
  2. **Data Completeness:** If `loanAmount` is blank or `businessType` is null, evaluates to `"Non-Compliant (Missing Data)"`.
  3. **Tier Ceiling and Floor Validation:**
     * Category **`Shishu`**: Loan amount cannot exceed ₹50,000. If `amt > 50000`, evaluates to `"Non-Compliant (Shishu max ₹50,000)"`.
     * Category **`Kishore`**: Loan amount must be strictly greater than ₹50,000 and at most ₹500,000. If `amt <= 50000 || amt > 500000`, evaluates to `"Non-Compliant (Kishore ₹50k - ₹5L)"`.
     * Category **`Tarun`**: Loan amount must be strictly greater than ₹500,000 and at most ₹1,000,000. If `amt <= 500000 || amt > 1000000`, evaluates to `"Non-Compliant (Tarun ₹5L - ₹10L)"`.
  4. Evaluates to `"Compliant"` if all conditions match.
* **Document Status Check (`PmmyService.java#L22-26`):** Evaluates to `"All Present"` only if `aadharDocPath`, `panDocPath`, `cancelledChequeDocPath`, and `geotaggedPhotoPath` are all present; otherwise `"Missing"`.

---

## 5. Dynamic Form Engine

The dynamic form engine allows branch administrators to alter registration forms at runtime without requiring schema migrations (`ALTER TABLE`) or application redeployment.

```mermaid
flowchart TD
    Admin[Admin on /admin] -->|Add Dynamic Field| AddField["POST /admin/add-field"]
    Admin -->|Disable Core Field| DeleteField["POST /admin/delete-field (static=true)"]
    Admin -->|Re-enable Core Field| EnableField["POST /admin/enable-field"]
    
    AddField --> FormConfig[(form_config Table)]
    DeleteField -->|enabled=false| FormConfig
    EnableField -->|enabled=true| FormConfig
    
    FormConfig -->|Fetch Enabled Static Fields| RenderForm[Thymeleaf Scheme Form]
    FormConfig -->|Fetch Dynamic Fields by Branch| RenderForm
    
    RenderForm -->|Submit Form| PostSubmit[POST /submit*]
    PostSubmit -->|processDynamicFields()| Serialize[Jackson JSON Serializer]
    Serialize -->|Stored as JSON in additional_data column| AppDB[(Application Table)]
    
    AppDB -->|Read additional_data| Checker[Approver Modal Review]
    Checker -->|JSON.parse()| KeyValueUI[Render Dynamic Key-Value Cards]
```

### 5.1 Configuration Data Model
* **Entity:** [`FormConfig.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/model/FormConfig.java)
* **Fields:**
  * `id`: Auto-generated Long primary key.
  * `schemeName`: Target scheme (`"APY"`, `"PMJJBY"`, `"PMSBY"`, `"KVP"`, `"PMMY"`).
  * `fieldName`: CamelCase property identifier used as the HTML `name` attribute.
  * `fieldLabel`: Human-readable label displayed on the UI.
  * `fieldType`: Input type, restricted to `"text"`, `"number"`, or `"date"`.
  * `staticField`: Boolean flag. `true` indicates a core seeded field; `false` indicates an admin-created dynamic field.
  * `enabled`: Boolean flag. Controls whether a static core field is rendered on the form.
  * `branch`: String identifying the branch that owns the configuration. For static fields, this is `null` (global).

### 5.2 Admin Operations on Form Configurations
* **Source:** [`AdminController.java#L159-L217`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AdminController.java#L159-L217) and [`admin_dashboard.html#L650-L870`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/admin_dashboard.html#L650-L870)
1. **Adding a Dynamic Field (`POST /admin/add-field`):**
   * Administrator submits `schemeName`, `fieldName`, `fieldLabel`, and `fieldType`.
   * The controller instantiates `FormConfig`, sets `staticField = false`, `enabled = true`, and binds `branch = currentUser.getBranch()`.
   * Persisted via `FormConfigRepository.save()`.
2. **Disabling a Static Core Field (`POST /admin/delete-field` on static field):**
   * When an admin removes a core field, the record is NOT deleted.
   * `config.setEnabled(false)` is applied, hiding the field from the applicant form while preserving auditability.
3. **Re-enabling a Static Core Field (`POST /admin/enable-field`):**
   * Sets `config.setEnabled(true)`, restoring visibility on the scheme registration form.
4. **Deleting a Dynamic Field (`POST /admin/delete-field` on non-static field):**
   * Executes permanent removal via `formConfigRepository.deleteById(fieldId)`.

### 5.3 Runtime Serialization and Deserialization Pipeline
1. **Form Rendering (`AuthController.java` scheme endpoints):**
   * Static fields: Queries `findBySchemeNameAndStaticFieldAndEnabled(scheme, true, true)` and extracts names into a `Set<String> enabledFields`. In Thymeleaf, core fields are conditionally displayed via `th:if="${enabledFields.contains('fieldName')}"`.
   * Dynamic fields: Queries `findBySchemeNameAndStaticFieldAndBranch(scheme, false, userBranch)` and renders inputs via `th:each="config : ${formConfigs}"`.
2. **Submission Ingestion (`AuthController.java#L325-L345`):**
   * `processDynamicFields(schemeName, allParams, form)` scans all submitted parameters against known `FormConfig` entries for that scheme.
   * Matches are packed into a `Map<String, String>` mapping `fieldLabel -> submittedValue`.
   * Jackson `ObjectMapper` converts the map to a JSON string, which is saved in the entity's `additionalData` column (`VARCHAR(5000)`).
3. **Approver Review (`approver_dashboard.html#L1281-L1304`):**
   * The JSON string is injected into the review modal via `data-additionaldata`.
   * Client-side JavaScript parses the JSON and renders key-value cards dynamically inside `#dynamicDataSection`.

---

## 6. System Features & Technical Implementations

### 6.1 Document Upload Pipeline
* **Traceability:** [`AuthController.java#L347-L361`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AuthController.java#L347-L361) (`saveFile`)
* **Storage Location:** Local filesystem folder `./uploads/` relative to the application execution root.
* **Naming Scheme:** Sanitized with a random UUID prefix: `UUID.randomUUID().toString() + "_" + file.getOriginalFilename()`.
* **Path Resolution:** Stored in database as a web-accessible relative URI: `"/uploads/" + fileName`.
* **Static Resource Serving:** Configured via [`WebConfig.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/config/WebConfig.java) mapping `/uploads/**` to filesystem location `file:uploads/`.
* **Configured Size Constraints:** [`application.properties#L19-L20`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/application.properties#L19-L20) sets `spring.servlet.multipart.max-file-size=5MB` and `spring.servlet.multipart.max-request-size=5MB`.

### 6.2 Password Reset & OTP Engine
* **Traceability:** [`PasswordResetController.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/PasswordResetController.java), [`OtpService.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/service/OtpService.java), [`EmailService.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/service/EmailService.java)
* **Lifecycle Flow:**
  1. `/forgot-password`: User enters registered email and current security password. Validates current password against stored hash using `passwordEncoder.matches()`.
  2. `OtpService.generateOtp(email)` generates a random 6-digit numeric string (`String.format("%06d", random.nextInt(1000000))`).
  3. Token is stored in a thread-safe in-memory `ConcurrentHashMap<String, OtpData>` with an absolute expiration time of 5 minutes (`TimeUnit.MINUTES.toMillis(5)`).
  4. Dispatched via `EmailService.sendOtp(email, otp)`.
  5. `/verify-otp`: Validates user-submitted OTP against memory store. If expired or invalid, rejects; if valid, immediately removes token from memory store to prevent replay.
  6. `/reset-password`: User enters and confirms new password. Server verifies `password.equals(confirmPassword)` and ensures new password does not match current password hash. Encodes new password via `BCryptPasswordEncoder` and persists to `users` table.
* **SMS Gateway Status:**
  * No SMS integration is implemented in Java code.
  * Property key `# fast2sms.api.key=...` is commented out in [`application.properties#L31`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/application.properties#L31).

### 6.3 Manager Dashboard & Native Query Analytics
* **Traceability:** [`ManagerController.java#L35-L67`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/ManagerController.java#L35-L67), [`AnalyticsService.java#L43-L54`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/service/AnalyticsService.java#L43-L54), [`UserRepository.java#L23-L66`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/repository/UserRepository.java#L23-L66)
* **Native Query Performance Engine:**
  * Rather than hydrating entities in memory, `UserRepository.getBranchRankings()` executes a single native SQL `UNION ALL` across all 5 scheme tables (`apy_form`, `pmjjby_form`, `pmsby_form`, `kvp_form`, `pmmy_form`) inner-joined with a deduplicated subquery on `users` (`WHERE id IN (SELECT MIN(id) FROM users GROUP BY username)`).
  * Returns counts aggregated by branch for APY, PMJJBY, PMSBY, KVP, and PMMY along with total score in a single query execution.
  * Results are mapped into [`BranchPerformanceProjection.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/repository/BranchPerformanceProjection.java) interface and sorted descending by `totalCount`, then ascending by `branchName`.
* **Visual Dashboards:** Aggregated totals across all branches are calculated and supplied to Chart.js pie and bar charts (`manager_dashboard.html#L386-396`).

### 6.4 Reporting & Export Engine (Excel & CSV)
* **Traceability:** [`ExportService.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/service/ExportService.java), [`ManagerController.java#L69-L101`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/ManagerController.java#L69-L101)
* **Filter Capabilities:** Allows filtering by scheme name (`All`, `APY`, `PMJJBY`, `PMSBY`, `KVP`, `PMMY`) and branch name (`All` or distinct branch name).
* **Excel Export (`/manager/export/excel`):**
  * Built using Apache POI (`XSSFWorkbook`).
  * Creates sheet `"Applications"` with bold headers: `Scheme Name`, `Customer Name`, `Branch Name`, `Status`, `Approver Remark`, `Submission Date`.
  * Auto-sizes columns and streams output as `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet`.
* **CSV Export (`/manager/export/csv`):**
  * Hand-crafted StringBuilder output formatted with RFC-compliant CSV escaping (quotes and commas wrapped and escaped).
  * Streams as `text/plain`.

### 6.5 Audited System Outbox
* **Traceability:** [`SystemNotification.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/model/SystemNotification.java), [`EmailService.java#L55-L93`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/service/EmailService.java#L55-L93), [`AdminController.java#L65`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AdminController.java#L65)
* Every dispatched credential email or reset OTP is stored in the `system_notification` table with attributes: `recipient`, `subject`, `body` (`TEXT`), `sentAt`, and delivery `status` (`PENDING`, `SENT`, `FAILED`).
* Dispatches asynchronously (`@Async`). If SMTP is unreachable, status updates to `FAILED`, and the Admin can view credentials directly in the System Outbox tab on `/admin`.

---

## 7. Security: Authentication, Password Hashing & Access Control

* **Security Framework:** Spring Security 6 with `@EnableWebSecurity` in [`SecurityConfig.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/config/SecurityConfig.java).
* **Password Hashing:** `BCryptPasswordEncoder` configured as a singleton bean (`SecurityConfig.java#L21`). Applied consistently across registration, user creation, password changes, and password resets.
* **Authentication Provider:** Custom `DaoAuthenticationProvider` utilizing [`UserService.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/service/UserService.java) to load user credentials and map `user.role` to `ROLE_<ROLE>`.
* **Role-Based Redirection:** Form login redirects to `/role-redirect`, dynamically dispatching users to their role-specific landing page:
  * `ROLE_ADMIN` -> `/admin`
  * `ROLE_USER` / `ROLE_MAKER` -> `/dashboard`
  * `ROLE_APPROVER` -> `/approver_dashboard`
  * `ROLE_MANAGER` -> `/manager_dashboard`
* **HTTP Security Rules:**
  * Public endpoints: `/`, `/index`, `/login`, `/register`, `/css/**`, `/js/**`, `/h2-console/**`, `/images/**`, `/forgot-password`, `/verify-otp`, `/reset-password`, `/api/health`.
  * Role-restricted endpoints: `/manager_dashboard`, `/manager/**` requires `ROLE_MANAGER`.
  * Catch-all: All other requests require authentication (`.anyRequest().authenticated()`).
* **CSRF & Frame Security:**
  * CSRF enabled across all endpoints except `/h2-console/**` (which is excluded to allow H2 web console access).
  * Frame options configured to `sameOrigin()` to permit H2 console while protecting against cross-origin clickjacking.
* **Cache Hardening:**
  * Explicit response headers applied via custom header writer (`SecurityConfig.java#L56-L62`):
    * `Pragma: no-cache`
    * `Expires: 0`
    * `Cache-Control: no-cache, no-store, must-revalidate, max-age=0`
  * Prevents sensitive banking data from remaining in browser caches or being accessible via the browser "Back" button after logout.

---

## 8. Existing Tests & Test Groupings

The repository contains exactly two test classes located in `src/test/java/com/example/demo/`.

```mermaid
graph TD
    subgraph Tests["Existing Test Suite"]
        T1["AnalyticsBenchmarkTest.java<br/>(Profile: benchmark)"]
        T2["AnalyticsParityTest.java<br/>(H2 In-Memory)"]
    end
    
    subgraph ScopeT1["Benchmark Coverage"]
        T1 --> B1["Parity on 50,000 Synthetic Seeded Forms"]
        T1 --> B2["Execution Time Comparison (Min, Median, Mean, p95)"]
        T1 --> B3["Hibernate Query Count (6 vs 1)"]
        T1 --> B4["Entity Hydration Count (50,050 vs 0)"]
    end
    
    subgraph ScopeT2["Parity Edge Cases"]
        T2 --> P1["Duplicate Username: Lower ID Attribution"]
        T2 --> P2["Duplicate Username: Null Branch Filter Attribution"]
        T2 --> P3["Null / Unmatched submitted_by Ignored"]
        T2 --> P4["Tie-Breaker: Secondary Alphabetical Branch Ordering"]
    end
```

### 8.1 Test Suites Breakdown
1. **Analytics Benchmark & Seeded Parity Suite:**
   * **File:** [`AnalyticsBenchmarkTest.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/test/java/com/example/demo/AnalyticsBenchmarkTest.java)
   * **Group:** Performance Benchmarking & High-Volume Data Parity.
   * **Verification Focus:**
     * Verifies that the legacy Java loop aggregation method (`getBranchRankingsLegacy()`) and the optimized SQL `GROUP BY` query (`getBranchRankings()`) produce identical counts and scores across 50,000 synthetic rows across 41 branches.
     * Evaluates Hibernate statistics: Legacy makes 6 queries and loads 50,050 entity instances into heap memory; optimized makes 1 native query and loads 0 entity instances.
     * Includes a safety guard asserting that test runs strictly against in-memory H2 database (`jdbc:h2:mem:`).
2. **Analytics Edge-Case Parity Suite:**
   * **File:** [`AnalyticsParityTest.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/test/java/com/example/demo/AnalyticsParityTest.java)
   * **Group:** Database Projection Logic & Edge Case Attribution.
   * **Verification Focus:**
     * `testDuplicateUsernameLowerIdWins`: Validates that if multiple users have identical usernames, the record with the lowest primary key (`MIN(id)`) determines branch ownership.
     * `testDuplicateUsernameNullBranchWins`: Validates that users with null branches are bypassed in favor of users with valid branches during deduplication.
     * `testNullOrUnmatchedSubmittedByIgnored`: Ensures orphan form submissions (null or non-existent usernames) are omitted from branch scoring without causing null pointer exceptions.
     * `testEqualTotalsOrderedByBranchNameAsc`: Verifies deterministic secondary sorting by `branchName ASC` when branches have identical total application volumes.

### 8.2 Testing Coverage Gaps
* There are **zero unit or integration tests** for:
  * Controllers (`AuthController`, `AdminController`, `ManagerController`, `PasswordResetController`, `HealthController`).
  * Dynamic form engine operations (creating, disabling, re-enabling, deleting fields).
  * Application submission endpoints and KYC document persistence.
  * Compliance check logic across the five schemes (APY table checks, PMJJBY age limits, PMSBY rules, KVP deposit thresholds, Mudra loan ceilings).
  * User management operations (user registration, role change, user deletion).
  * Password reset, OTP generation, and token expiration logic.
  * Excel and CSV export generation.
  * Role authorization guards and HTTP security enforcement.

---

## 9. Codebase Inconsistencies, Half-Built & Undocumented Items

1. **PMSBY Mobile Number Attribute Drop:**
   * In [`pmsby.html#L375`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/pmsby.html#L375), the mobile number input is declared as `<input type="text" id="mobileNumber" ...>`. It is missing the `name="mobileNumber"` attribute.
   * Furthermore, [`pmsbyForm.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/model/pmsbyForm.java) does not define a `mobileNumber` field. As a result, customer phone numbers entered on PMSBY applications are completely lost and never stored.
2. **Missing Scheme Columns for PMJJBY & PMSBY Core Fields:**
   * Core fields `ifscCode` and `panCard` are seeded as static fields in `UserDataSeeder.java` and rendered on `pmjjby.html`. However, [`pmjjbyForm.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/model/pmjjbyForm.java) does not define columns for `ifscCode` or `panCard`.
   * Similarly, [`pmsbyForm.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/model/pmsbyForm.java) lacks an `ifscCode` column.
   * Because of this entity-schema mismatch, these fields are dumped into the `additionalData` JSON blob rather than being stored in structured columns.
3. **"Forgot Password" Flow Requires Knowledge of Current Password:**
   * In [`PasswordResetController.java#L34-L53`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/PasswordResetController.java#L34-L53) and [`forgot_password.html#L56-L60`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/forgot_password.html#L56-L60), initiating a password reset requires both `email` AND `currentPassword`.
   * If a user has actually forgotten their password, they cannot pass validation and are permanently locked out of self-service recovery.
4. **Missing Role Guards on Sensitive Endpoints:**
   * [`SecurityConfig.java#L42`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/config/SecurityConfig.java#L42) only restricts `/manager_dashboard` and `/manager/**` to `ROLE_MANAGER`.
   * The administrative endpoint `/admin` has no `.hasRole("ADMIN")` rule in `SecurityConfig`.
   * The decision endpoint `/decision` has no `.hasRole("APPROVER")` rule. Any authenticated user (including `ROLE_USER`) could theoretically issue POST requests to approve, reject, or modify applications or access administrative user management by navigating directly to those URLs.
5. **Orphaned Employee Transfer Feature:**
   * Entity [`TransferRequest.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/model/TransferRequest.java) and service [`TransferService.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/service/TransferService.java) exist in the source tree.
   * However, all controller endpoints in [`AdminController.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AdminController.java#L27) have been commented out with notes (`// TransferService removed as per user request`).
   * [`AdminController.java#L151-L153`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AdminController.java#L151-L153) still references transfer requests when catching foreign-key delete errors.
6. **Redundant Standalone Template `register.html`:**
   * [`register.html`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/register.html) is maintained in `templates/`, but [`AuthController.java#L109-L112`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AuthController.java#L109-L112) maps `GET /register` to return `"login"`. `login.html` contains an embedded JavaScript slider tab for registration. `register.html` is dead code.
7. **Truncated APY Compliance Lookup Table:**
   * Statutory APY allows joining between ages 18 and 40. However, [`ApyService.java#L19-L54`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/service/ApyService.java#L19-L54) defines rules only for 6 discrete benchmark ages: 18, 20, 25, 30, 35, 40.
   * Any applicant of intermediate age (e.g. 19, 21–24, 26–29, 31–34, 36–39) is automatically marked `"Non-Compliant"`.
8. **Synthetic Display IDs on Dashboards:**
   * On the user dashboard ([`dashboard.html#L629`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/dashboard.html#L629)), the table displays `Request ID` as `'REQ00' + iterStat.count`, completely decoupling displayed IDs from actual database primary keys.
   * On [`approver_dashboard.html#L868`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/approver_dashboard.html#L868), PMJJBY passes `data-id="${txn.requestID}"` (using a getter alias on `PmjjbyDTO`), while other schemes use `data-id="${txn.id}"`.
9. **In-Memory OTP Store in Clustered / Restart Scenarios:**
   * [`OtpService.java`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/service/OtpService.java#L13) stores OTPs in an in-memory `ConcurrentHashMap`. Any container restart or multi-instance cloud deployment will invalidate all active OTPs.
10. **Unchecked Document Upload Security:**
    * In [`AuthController.java#L347-L361`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AuthController.java#L347-L361), `saveFile` writes uploaded files directly to local disk without validating file extensions or MIME types, permitting arbitrary file types to be uploaded up to 5MB.

---

## 10. Top 10 Questions Unanswered by Code Alone

1. **Business Rationale for Forgot Password Credentials:**
   * *Question:* Why does the "Forgot Password" process require the user's `currentPassword` in addition to their email? Was this feature intended as an authenticated "Step-up Password Reset" (2FA password change), or was the current password validation accidentally carried over from the account settings change-password feature?
2. **Core Banking System (CBS) Settlement & Execution:**
   * *Question:* Once an application status is marked `Approved` by an Approver, how is premium deduction or loan disbursement triggered in the bank's core banking system (CBS)? Is there an automated end-of-day batch settlement file, an API integration, or is it handled by manual branch register re-entry?
3. **Pre-Existing Manual Baseline & Maker-Checker Workflow:**
   * *Question:* What was the physical branch operating procedure prior to this portal? What paper forms, branch registers, physical stamps, or ledger audits were used, and what operational problem prompted the transition to a digital Maker-Checker workflow?
4. **APY Statutory Eligibility Formula vs. Discrete Age Matrix:**
   * *Question:* Government APY guidelines permit enrollment for all individual ages from 18 to 40. Why does `ApyService` implement only 6 benchmark age milestones (18, 20, 25, 30, 35, 40)? Was this a prototype shortcut, or was there an offline compounding formula intended for intermediate ages?
5. **Maker-Checker Segregation of Duties within Branches:**
   * *Question:* Are Approvers assigned strictly at Regional/Head Office levels to review applications across multiple branches, or can a branch officer act as both Maker and Checker for different accounts within the same physical branch?
6. **Remediation Workflow for "Investigate" and "Rejected" Applications:**
   * *Question:* When an application is flagged as `Investigate` or `Rejected` with approver remarks, what is the expected business procedure? Does the Maker edit and resubmit the existing application, or must a brand-new application be generated from scratch?
7. **Aadhaar Data Governance & UIDAI Masking Mandates:**
   * *Question:* Plaintext 12-digit Aadhaar numbers and unmasked document copies are currently stored directly in database columns and local storage folders. What compliance or regulatory constraints (such as RBI Aadhaar Vault guidelines or UIDAI masking rules) apply to this portal in production?
8. **Operational Intent of Branch-Scoped Dynamic Fields:**
   * *Question:* Why are dynamic fields in `FormConfig` scoped to specific branches rather than being bank-wide or scheme-wide? Do individual bank branches offer localized scheme variations, or was this intended for branch-specific internal audit markers?
9. **Decommissioning of Employee Transfer Requests:**
   * *Question:* What was the functional role of the `TransferRequest` system before it was disabled in `AdminController`, and why was it decommissioned (e.g., was staff transfer responsibility transferred to an external enterprise HRMS)?
10. **Checker SLA Targets & Branch Performance Weighting:**
    * *Question:* What are the operational SLAs for an Approver to act on an application before it is flagged as stale or delayed, and are all five schemes weighted equally (1 point per application) in official branch efficiency reviews, or do credit schemes like Mudra (PMMY) carry higher performance targets than insurance schemes (PMSBY/PMJJBY)?
