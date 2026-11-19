# Retrospective Requirements Documentation: Portal Documentation Suite

> **Document Type:** Retrospective Requirements Documentation  
> **Target System:** Vartalaap Banking Portal (Java 17, Spring Boot 3.2.3, Thymeleaf, Spring Data JPA, Spring Security)  
> **Source Base:** `/Users/adikansal2608/Desktop/Vartalaap Banking`  
> **Artifact Path:** `/docs/requirements/README.md`  
> **Status:** Phase 7 Final Index & Synthesis Artifact  

> [!IMPORTANT]
> **Methodology Note (Retrospective Documentation):**  
> This documentation suite is **retrospective requirements documentation**. All business requirements, functional requirements, user stories, acceptance criteria, process workflows, traceability mappings, and UAT test scenarios were reverse-engineered directly from the implemented source code, HTML templates, configuration files, and verified repository facts. In strict conformance with professional Business Analysis governance, no clients, external stakeholders, user interview transcripts, executive sign-offs, or artificial metrics were fabricated.

---

## 1. Executive Summary

The **Vartalaap Banking Portal** requirements documentation suite provides an end-to-end retrospective business analysis of a multi-tier statutory scheme intake, verification, and analytics platform built for commercial and public-sector banking institutions. The portal digitizes manual branch counter operations across five central government welfare and investment initiatives—Atal Pension Yojana (APY), Pradhan Mantri Jeevan Jyoti Bima Yojana (PMJJBY), Pradhan Mantri Suraksha Bima Yojana (PMSBY), Kisan Vikas Patra (KVP), and Pradhan Mantri Mudra Yojana (PMMY)—enforcing strict Maker-Checker segregation of duties, zero-downtime dynamic form customization, and sub-millisecond cross-branch executive performance rankings. Through exhaustive code discovery, 44 structured user stories across 5 epics, 4 Mermaid process diagrams, an end-to-end Requirements Traceability Matrix, 26 concrete UAT scenarios, and a worked MSME statutory change request impact analysis, this suite bridges the gap between raw codebase reality and enterprise business architecture while exposing critical implementation gaps (including a 97.7% automated test void, URL-level administrative authorization vulnerabilities, and scheme-specific data-loss defects).

---

## 2. Documentation Index

The requirements directory is structured logically into the following interconnected deliverables:

| Document ID | File Path | Focus Area | Core Contents & Key Takeaways |
| :--- | :--- | :--- | :--- |
| **00** | [`00_discovery.md`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/00_discovery.md) | **System Discovery & Code Analysis** | Reverse-engineered breakdown of all 5 schemes, role permissions matrix (`USER`, `APPROVER`, `MANAGER`, `ADMIN`), 4-stage application lifecycle, dynamic form JSON engine, security architecture, existing test inventory, 10 code inconsistencies, and 10 unanswered business questions. |
| **02** | [`02_user_stories.md`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md) | **User Stories & Acceptance Criteria** | 44 user stories (`US-001` through `US-044`) spanning 5 Epics, linked to Business Requirements (`BR-01`–`BR-05`) and Functional Requirements (`FR-1.1`–`FR-5.3`) with concrete Given/When/Then acceptance criteria covering positive, negative, and unhandled edge cases. |
| **03** | [`03_process_flows.md`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/03_process_flows.md) | **Business Process Flows & State Transitions** | 4 Mermaid diagrams: manual paper-based baseline flow, multi-actor future-state swimlane flow, application state machine (`Pending` $\rightarrow$ `Approved` / `Rejected` / `Investigate`), exception handling flows, and comparative pain-point resolution tables. |
| **04** | [`04_traceability_matrix.md`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/04_traceability_matrix.md)<br/>[`04_traceability_matrix.csv`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/04_traceability_matrix.csv) | **Traceability Matrix & Gap Analysis** | End-to-end matrix mapping `BR -> FR -> US -> AC -> Implementing File -> Test -> Verification Status`. Includes a blunt Gap Analysis detailing the 97.7% test void, orphaned components, and 5 functional code defects. |
| **05** | [`05_uat_and_change_impact.md`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/05_uat_and_change_impact.md) | **UAT Scenarios & Change Request Analysis** | 26 test scenarios with step-by-step test instructions, realistic data inputs, expected results, and strict execution tracking (`Awaiting UAT Execution` vs. `Executed & Recorded`). Contains a full worked Change Request (`CR-01`: Mandating Udyam Registration on PMMY). |

---

## 3. High-Level System Architecture & Scope

```mermaid
graph LR
    subgraph Schemes["Statutory Schemes (BR-01)"]
        APY["APY (Pension)"]
        PMJJBY["PMJJBY (Life Ins.)"]
        PMSBY["PMSBY (Accident Ins.)"]
        KVP["KVP (Postal Cert.)"]
        PMMY["PMMY (Mudra Loan)"]
    end

    subgraph Actors["System Actors & Roles (BR-02, BR-05)"]
        Maker["Branch Maker<br/>ROLE_USER"]
        Checker["Approving Officer<br/>ROLE_APPROVER"]
        Admin["System Admin<br/>ROLE_ADMIN"]
        Mgr["Regional Manager<br/>ROLE_MANAGER"]
    end

    subgraph CoreEngine["Platform Capabilities (BR-03, BR-04)"]
        DF["Dynamic Form Engine<br/>(form_config + JSON)"]
        Comp["Automated Compliance Engine<br/>(ApyService, etc.)"]
        Ranks["High-Speed Analytics<br/>(Native SQL ~0.92ms)"]
        DocUp["Multipart KYC Storage<br/>(./uploads/)"]
    end

    Maker -->|Submits Applications| Schemes
    Schemes -->|Persists with 'Pending'| CoreEngine
    CoreEngine -->|Pre-screens Compliance| Checker
    Checker -->|Approve / Reject / Investigate| CoreEngine
    Admin -->|Tunes Dynamic & Static Fields| DF
    Mgr -->|Inspects Scorecards & Exports POI| Ranks
```

### 3.1 Actors & Functional Boundaries
1. **Maker (`ROLE_USER` / Branch Staff):** Authenticates via `/login`, initiates applications across all 5 schemes, uploads KYC documents, and tracks branch-isolated applications and approver remarks on `/dashboard`.
2. **Checker (`ROLE_APPROVER` / Regional Officer):** Reviews multi-branch queues on `/approver_dashboard`, inspects KYC documents in-browser, evaluates automated statutory compliance indicators, and submits binding decisions (`Approved`, `Rejected`, `Investigate`) with mandatory audit remarks.
3. **Administrator (`ROLE_ADMIN` / Branch Admin):** Configures branch-scoped dynamic fields (`text`, `number`, `date`), toggles core static fields, provisions user accounts with temporary passwords, and audits dispatched credentials in the System Outbox.
4. **Manager (`ROLE_MANAGER` / Regional Executive):** Monitors executive Doughnut and Bar charts on `/manager_dashboard`, evaluates branch performance scorecards generated via sub-millisecond native SQL queries, and streams filtered Excel (`.xlsx`) and CSV exports.

---

## 4. Key Business Rules & Compliance Logic

| Scheme | Statutory Limits / Criteria | Implemented Code Logic | Code Reference |
| :--- | :--- | :--- | :--- |
| **APY** | Age 18–40; Pension tiers ₹1k–₹5k/mo; statutory monthly contribution based on entry age. | Checks discrete ages (18, 20, 25, 30, 35, 40) against lookup table; flags intermediate ages as `"Non-Compliant"`. | [`ApyService.java#L19-L54`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/service/ApyService.java#L19-L54) |
| **PMJJBY** | Age 18–50; ₹436 annual premium; mandatory customer consent and auto-debit bank mandate. | Validates `age <= 50`; enforces HTML `required` on consent and auto-debit document uploads. | [`PmjjbyService.java#L52`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/service/PmjjbyService.java#L52), [`pmjjby.html#L435-L462`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/pmjjby.html#L435-L462) |
| **PMSBY** | Age 18–70; ₹20 annual premium; bank auto-debit mandate. | Validates `age <= 70`; auto-assigns `amount = "20"`; input mobile number is dropped due to missing HTML `name`. | [`PmsbyService.java#L52`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/service/PmsbyService.java#L52), [`pmsby.html#L375`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/pmsby.html#L375) |
| **KVP** | Minimum investment ₹1,000 in multiples of ₹1,000; no maximum deposit; age $\ge 18$. | Enforces client `min="1000"`; flags deposits below ₹1,000 as `"Non-Compliant (Min ₹1000)"`. | [`KvpService.java#L61`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/service/KvpService.java#L61), [`kvp.html#L356`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/resources/templates/kvp.html#L356) |
| **PMMY** | Shishu (up to ₹50k), Kishore (₹50,001–₹500k), Tarun (₹500,001–₹1,000k); geotagged photo. | Flags loan amount mismatches (e.g. Shishu > ₹50,000) on Approver screen; persists geotagged image path. | [`PmmyService.java#L65`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/service/PmmyService.java#L65), [`AuthController.java#L318`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/src/main/java/com/example/demo/controller/AuthController.java#L318) |

---

## 5. Summary of Identified Defects & Technical Debt

A primary objective of this retrospective business analysis is providing an honest audit of production readiness:

1. **Automated Test Void (97.7% Untested):** Only [`US-034`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md#us-034-real-time-branch-performance-rankings-scorecard) (`AnalyticsService.getBranchRankings()`) has automated tests (`AnalyticsBenchmarkTest` and `AnalyticsParityTest`). All 43 other user stories have 0% automated test coverage.
2. **Privileged Route Security Gap ([`US-039`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md#us-039-enforcing-url-level-role-authorization-guards)):** `SecurityConfig.java#L37-L43` restricts `/manager_dashboard` to `MANAGER`, but leaves `/admin`, `/admin/**`, and `/decision` open to ANY authenticated user without `.hasRole()` checks.
3. **Forgotten Password Permanent Lockout ([`US-044`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md#us-044-true-forgotten-password-recovery-without-current-password)):** `PasswordResetController.java#L49` strictly verifies `currentPassword` before sending a reset OTP, locking out any employee who cannot recall their password.
4. **Silent Data Loss on PMSBY ([`US-009`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md#us-009-pmsby-customer-mobile-number-persistence)):** `pmsby.html#L375` has `id="mobileNumber"` but lacks `name="mobileNumber"`, and entity `pmsbyForm.java` lacks a mobile column, permanently discarding applicant phone numbers.
5. **Intermediate APY Age Compliance Defect ([`US-020`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md#us-020-comprehensive-apy-intermediate-age-compliance-matrix)):** `ApyService.java` lookup table only includes discrete ages 18, 20, 25, 30, 35, 40. Eligible applicants aged 19, 21–24, 26–29, 31–34, and 36–39 are incorrectly marked `"Non-Compliant"`.
6. **Backend Decision Immutability Gap ([`US-023`](file:///Users/adikansal2608/Desktop/Vartalaap%20Banking/docs/requirements/02_user_stories.md#us-023-decision-immutability--re-decision-locking)):** Final decision immutability is implemented strictly in JavaScript on the frontend. The backend endpoint `POST /decision` does not validate existing status and will overwrite finalized records if targeted directly.
