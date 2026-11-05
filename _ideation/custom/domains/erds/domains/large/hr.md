# Humar Resource (HR)

## Section: Employee Core & Org Structure

### `Employee Directory & Reporting Lines V1`

```mermaid
erDiagram
  DEPARTMENT {
    uuid id PK
    uuid parent_department_id FK
    string code UK
    string name
  }

  JOB_POSITION {
    uuid id PK
    uuid department_id FK
    string title
    string job_level "ic1, ic2, senior, manager, director, vp"
    boolean is_active
  }

  EMPLOYEE {
    uuid id PK
    uuid department_id FK
    uuid position_id FK
    uuid manager_id FK
    string employee_number UK
    string first_name
    string last_name
    string work_email UK
    string employment_type "full_time, part_time, contractor, intern"
    string status "active, on_leave, suspended, terminated"
    date hire_date
    date termination_date
  }

  DEPARTMENT ||--o{ DEPARTMENT : subdivides
  DEPARTMENT ||--o{ JOB_POSITION : defines
  DEPARTMENT ||--o{ EMPLOYEE : staffs
  JOB_POSITION ||--o{ EMPLOYEE : fills
  EMPLOYEE ||--o{ EMPLOYEE : manages

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    USERS["USERS (id)"]
    ORGANIZATIONS["ORGANIZATIONS (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    DATA_POLICIES["DATA_GOVERNANCE_POLICIES (id)"]
  end

  subgraph HR ["Employee Core V1"]
    EMP_USER["EMPLOYEE.user_id"]
    DEPT_ORG["DEPARTMENT.organization_id"]
    EMP_PII["EMPLOYEE.pii_governance_policy_id"]
  end

  EMP_USER -->|FK -> PK| USERS
  DEPT_ORG -->|FK -> PK| ORGANIZATIONS
  EMP_PII -->|FK -> PK| DATA_POLICIES

```

### `Work Locations, Employment History & Compliance Docs V2`

```mermaid
erDiagram
  WORK_LOCATION {
    uuid id PK
    string name
    string country_code
    string city
    string timezone
    boolean is_remote
  }

  EMPLOYMENT_HISTORY {
    uuid id PK
    uuid employee_id FK
    uuid department_id FK
    uuid position_id FK
    uuid work_location_id FK
    string change_reason "hire, promotion, transfer, reorg, termination"
    date effective_date
    date end_date
  }

  EMPLOYEE_DOCUMENT {
    uuid id PK
    uuid employee_id FK
    string doc_type "contract, nda, tax_form, id_verification"
    date expires_at
    boolean is_verified
  }

  EMPLOYEE ||--o{ EMPLOYMENT_HISTORY : records
  DEPARTMENT ||--o{ EMPLOYMENT_HISTORY : historical_dept
  JOB_POSITION ||--o{ EMPLOYMENT_HISTORY : historical_role
  WORK_LOCATION ||--o{ EMPLOYMENT_HISTORY : assigns_site
  EMPLOYEE ||--o{ EMPLOYEE_DOCUMENT : stores

```

```mermaid
flowchart TD
  subgraph Utils ["Standard Utilities (Utils)"]
    FILES["FILES (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    AUDIT_LOGS["AUDIT_LOGS (id)"]
  end

  subgraph HR ["Employment History V2"]
    DOC_FILE["EMPLOYEE_DOCUMENT.file_id"]
    HIST_AUDIT["EMPLOYMENT_HISTORY.audit_log_id"]
  end

  DOC_FILE -->|FK -> PK| FILES
  HIST_AUDIT -->|FK -> PK| AUDIT_LOGS

```

## Section: Time, Attendance & Leave Management

### `Leave Policies & Time-Off Requests V1`

```mermaid
erDiagram
  LEAVE_TYPE {
    uuid id PK
    string code UK
    string name
    boolean is_paid
    boolean requires_approval
  }

  LEAVE_BALANCE {
    uuid id PK
    uuid employee_id FK
    uuid leave_type_id FK
    int policy_year
    decimal accrued_hours
    decimal used_hours
    decimal pending_hours
  }

  LEAVE_REQUEST {
    uuid id PK
    uuid employee_id FK
    uuid leave_type_id FK
    uuid approver_id FK
    date start_date
    date end_date
    decimal total_hours
    string status "pending, approved, rejected, canceled"
    text reason
    timestamp reviewed_at
  }

  EMPLOYEE ||--o{ LEAVE_BALANCE : holds
  LEAVE_TYPE ||--o{ LEAVE_BALANCE : tracks
  EMPLOYEE ||--o{ LEAVE_REQUEST : submits
  LEAVE_TYPE ||--o{ LEAVE_REQUEST : categorizes
  EMPLOYEE ||--o{ LEAVE_REQUEST : approves

```

```mermaid
flowchart TD
  subgraph Utils ["Standard Utilities (Utils)"]
    NOTIFICATIONS["NOTIFICATIONS (id)"]
  end

  subgraph HR ["Leave Management V1"]
    REQ_NOTIF["LEAVE_REQUEST.approval_notification_id"]
  end

  REQ_NOTIF -->|FK -> PK| NOTIFICATIONS

```

### `Shift Scheduling & Timesheet Logs V2`

```mermaid
erDiagram
  SHIFT_TEMPLATE {
    uuid id PK
    string name
    time start_time
    time end_time
    int break_minutes
  }

  EMPLOYEE_SHIFT {
    uuid id PK
    uuid employee_id FK
    uuid shift_template_id FK
    date shift_date
  }

  TIME_ENTRY {
    uuid id PK
    uuid employee_id FK
    uuid shift_id FK
    timestamp clock_in_at
    timestamp clock_out_at
    decimal regular_hours
    decimal overtime_hours
    string status "draft, submitted, approved"
  }

  EMPLOYEE ||--o{ EMPLOYEE_SHIFT : scheduled_for
  SHIFT_TEMPLATE ||--o{ EMPLOYEE_SHIFT : instantiates
  EMPLOYEE ||--o{ TIME_ENTRY : logs
  EMPLOYEE_SHIFT ||--o| TIME_ENTRY : reconciles

```

```mermaid
flowchart TD
  subgraph Ext ["Optional Extensions (Ext)"]
    SCHEDULES["SCHEDULES (id)"]
    INTEGRATIONS["EXTERNAL_INTEGRATIONS (id)"]
  end

  subgraph HR ["Shift & Timesheets V2"]
    SHIFT_SCHED["EMPLOYEE_SHIFT.schedule_id"]
    CLOCK_INT["TIME_ENTRY.biometric_integration_id"]
  end

  SHIFT_SCHED -->|FK -> PK| SCHEDULES
  CLOCK_INT -->|FK -> PK| INTEGRATIONS

```

## Section: Compensation, Benefits & Payroll

### `Compensation Packages & Salary History V1`

```mermaid
erDiagram
  COMPENSATION {
    uuid id PK
    uuid employee_id FK
    string pay_type "salary, hourly"
    decimal base_amount
    string currency_code
    string pay_frequency "weekly, biweekly, semi_monthly, monthly"
    date effective_date
    date end_date
  }

  BONUS_GRANT {
    uuid id PK
    uuid employee_id FK
    string bonus_type "signing, annual, spot, commission"
    decimal amount
    string currency_code
    date payout_date
    string status "scheduled, approved, paid"
  }

  EMPLOYEE ||--o{ COMPENSATION : earns
  EMPLOYEE ||--o{ BONUS_GRANT : receives

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    ROLES["ROLES (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    LOCALES["CURRENCIES_LOCALES (code)"]
  end

  subgraph HR ["Compensation V1"]
    COMP_CURR["COMPENSATION.currency_code"]
    COMP_ACCESS["COMPENSATION.restricted_role_id"]
  end

  COMP_CURR -->|FK -> PK| LOCALES
  COMP_ACCESS -->|FK -> PK| ROLES

```

### `Benefits Enrollment & Payroll Runs V2`

```mermaid
erDiagram
  BENEFIT_PLAN {
    uuid id PK
    string name
    string category "health, dental, vision, retirement, life"
    decimal employer_contribution
    decimal employee_contribution
    boolean is_active
  }

  EMPLOYEE_BENEFIT {
    uuid id PK
    uuid employee_id FK
    uuid benefit_plan_id FK
    string coverage_tier "individual, couple, family"
    date enrolled_at
    date terminated_at
  }

  PAYROLL_RUN {
    uuid id PK
    date period_start
    date period_end
    date pay_date
    string status "draft, processing, approved, disbursed"
    decimal total_gross
    decimal total_net
  }

  PAYSLIP {
    uuid id PK
    uuid payroll_run_id FK
    uuid employee_id FK
    decimal gross_pay
    decimal tax_deductions
    decimal benefit_deductions
    decimal net_pay
  }

  EMPLOYEE ||--o{ EMPLOYEE_BENEFIT : elects
  BENEFIT_PLAN ||--o{ EMPLOYEE_BENEFIT : covers
  PAYROLL_RUN ||--o{ PAYSLIP : generates
  EMPLOYEE ||--o{ PAYSLIP : receives

```

```mermaid
flowchart TD
  subgraph Utils ["Standard Utilities (Utils)"]
    BILLING_PAYOUTS["BILLING_DISBURSEMENTS (id)"]
    FILES["FILES (id)"]
  end

  subgraph HR ["Benefits & Payroll V2"]
    RUN_DISB["PAYROLL_RUN.disbursement_batch_id"]
    SLIP_PDF["PAYSLIP.pdf_file_id"]
  end

  RUN_DISB -->|FK -> PK| BILLING_PAYOUTS
  SLIP_PDF -->|FK -> PK| FILES

```

## Section: Talent Acquisition & Performance

### `Applicant Tracking & Hiring Pipeline V1`

```mermaid
erDiagram
  JOB_REQUISITION {
    uuid id PK
    uuid position_id FK
    uuid hiring_manager_id FK
    int headcount_target
    string status "draft, open, on_hold, filled, closed"
    timestamp opened_at
  }

  CANDIDATE {
    uuid id PK
    string first_name
    string last_name
    string email UK
    string phone
    string source "job_board, referral, career_site, agency"
  }

  JOB_APPLICATION {
    uuid id PK
    uuid requisition_id FK
    uuid candidate_id FK
    string stage "applied, screening, interview, offer, hired, rejected"
    timestamp applied_at
  }

  INTERVIEW {
    uuid id PK
    uuid application_id FK
    uuid interviewer_id FK
    string interview_type "phone_screen, technical, behavioral, panel"
    int rating_score
    text feedback_notes
    timestamp scheduled_at
  }

  JOB_POSITION ||--o{ JOB_REQUISITION : opens
  EMPLOYEE ||--o{ JOB_REQUISITION : manages_hiring
  JOB_REQUISITION ||--o{ JOB_APPLICATION : receives
  CANDIDATE ||--o{ JOB_APPLICATION : submits
  JOB_APPLICATION ||--o{ INTERVIEW : evaluated_via
  EMPLOYEE ||--o{ INTERVIEW : conducts

```

```mermaid
flowchart TD
  subgraph Utils ["Standard Utilities (Utils)"]
    FILES["FILES (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    SEARCH_INDEX["SEARCH_DOCUMENTS (id)"]
  end

  subgraph HR ["Recruitment V1"]
    CAND_RESUME["CANDIDATE.resume_file_id"]
    CAND_SEARCH["CANDIDATE.search_document_id"]
  end

  CAND_RESUME -->|FK -> PK| FILES
  CAND_SEARCH -->|FK -> PK| SEARCH_INDEX

```

### `Performance Review Cycles & Goals (OKRs) V2`

```mermaid
erDiagram
  REVIEW_CYCLE {
    uuid id PK
    string name
    date period_start
    date period_end
    string status "draft, active, calibration, completed"
  }

  PERFORMANCE_REVIEW {
    uuid id PK
    uuid review_cycle_id FK
    uuid reviewee_id FK
    uuid reviewer_id FK
    string review_type "self, manager, peer"
    decimal overall_rating
    text summary_comments
    timestamp submitted_at
  }

  EMPLOYEE_GOAL {
    uuid id PK
    uuid employee_id FK
    uuid review_cycle_id FK
    string title
    decimal progress_pct
    string status "on_track, at_risk, behind, achieved"
  }

  REVIEW_CYCLE ||--o{ PERFORMANCE_REVIEW : runs
  EMPLOYEE ||--o{ PERFORMANCE_REVIEW : evaluated_in
  EMPLOYEE ||--o{ PERFORMANCE_REVIEW : reviews
  EMPLOYEE ||--o{ EMPLOYEE_GOAL : owns
  REVIEW_CYCLE ||--o{ EMPLOYEE_GOAL : aligns

```

```mermaid
flowchart TD
  subgraph Ops ["Operational Tracking (Ops)"]
    ENGAGEMENT_EVENTS["ENGAGEMENT_EVENTS (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    MONITORING_ALERTS["MONITORING_ALERTS (id)"]
  end

  subgraph HR ["Performance V2"]
    REV_ENG["PERFORMANCE_REVIEW.completion_event_id"]
    CYCLE_ALERT["REVIEW_CYCLE.deadline_alert_id"]
  end

  REV_ENG -->|FK -> PK| ENGAGEMENT_EVENTS
  CYCLE_ALERT -->|FK -> PK| MONITORING_ALERTS

```

## Section: Table Classification Summary

### `Base/Entity Tables V1`

```mermaid
flowchart TD
  subgraph Base_Entity ["Base / Entity Tables"]
    DEPARTMENT
    JOB_POSITION
    EMPLOYEE
    WORK_LOCATION
    EMPLOYMENT_HISTORY
    EMPLOYEE_DOCUMENT
    LEAVE_TYPE
    LEAVE_BALANCE
    LEAVE_REQUEST
    SHIFT_TEMPLATE
    EMPLOYEE_SHIFT
    TIME_ENTRY
    COMPENSATION
    BONUS_GRANT
    BENEFIT_PLAN
    EMPLOYEE_BENEFIT
    PAYROLL_RUN
    PAYSLIP
    JOB_REQUISITION
    CANDIDATE
    JOB_APPLICATION
    INTERVIEW
    REVIEW_CYCLE
    PERFORMANCE_REVIEW
    EMPLOYEE_GOAL
  end

```

### `Lookup Tables V1`

```mermaid
flowchart TD
  subgraph Lookup ["Lookup Tables"]
    JOB_LEVEL["JOB_POSITION.job_level (enum)"]
    EMPLOYMENT_TYPE["EMPLOYEE.employment_type (enum)"]
    EMPLOYEE_STATUS["EMPLOYEE.status (enum)"]
    CHANGE_REASON["EMPLOYMENT_HISTORY.change_reason (enum)"]
    DOC_TYPE["EMPLOYEE_DOCUMENT.doc_type (enum)"]
    LEAVE_STATUS["LEAVE_REQUEST.status (enum)"]
    PAY_FREQUENCY["COMPENSATION.pay_frequency (enum)"]
    BENEFIT_CATEGORY["BENEFIT_PLAN.category (enum)"]
    PAYROLL_STATUS["PAYROLL_RUN.status (enum)"]
    APPLICATION_STAGE["JOB_APPLICATION.stage (enum)"]
    REVIEW_TYPE["PERFORMANCE_REVIEW.review_type (enum)"]
  end

```

### `Junction Tables V1`

```mermaid
flowchart TD
  subgraph Junction ["Junction / Association Tables"]
    EMPLOYMENT_HISTORY
    LEAVE_BALANCE
    EMPLOYEE_SHIFT
    EMPLOYEE_BENEFIT
    PAYSLIP
    JOB_APPLICATION
    PERFORMANCE_REVIEW
  end

```

## Section: Final

### `Final V1`

```mermaid
erDiagram
  DEPARTMENT ||--o{ DEPARTMENT : subdivides
  DEPARTMENT ||--o{ JOB_POSITION : defines
  DEPARTMENT ||--o{ EMPLOYEE : staffs
  JOB_POSITION ||--o{ EMPLOYEE : fills
  EMPLOYEE ||--o{ EMPLOYEE : manages
  EMPLOYEE ||--o{ EMPLOYMENT_HISTORY : records
  WORK_LOCATION ||--o{ EMPLOYMENT_HISTORY : assigns_site
  EMPLOYEE ||--o{ EMPLOYEE_DOCUMENT : stores

  EMPLOYEE ||--o{ LEAVE_BALANCE : holds
  LEAVE_TYPE ||--o{ LEAVE_BALANCE : tracks
  EMPLOYEE ||--o{ LEAVE_REQUEST : submits
  LEAVE_TYPE ||--o{ LEAVE_REQUEST : categorizes
  EMPLOYEE ||--o{ EMPLOYEE_SHIFT : scheduled_for
  SHIFT_TEMPLATE ||--o{ EMPLOYEE_SHIFT : instantiates
  EMPLOYEE ||--o{ TIME_ENTRY : logs
  EMPLOYEE_SHIFT ||--o| TIME_ENTRY : reconciles

  EMPLOYEE ||--o{ COMPENSATION : earns
  EMPLOYEE ||--o{ BONUS_GRANT : receives
  EMPLOYEE ||--o{ EMPLOYEE_BENEFIT : elects
  BENEFIT_PLAN ||--o{ EMPLOYEE_BENEFIT : covers
  PAYROLL_RUN ||--o{ PAYSLIP : generates
  EMPLOYEE ||--o{ PAYSLIP : receives

  JOB_POSITION ||--o{ JOB_REQUISITION : opens
  JOB_REQUISITION ||--o{ JOB_APPLICATION : receives
  CANDIDATE ||--o{ JOB_APPLICATION : submits
  JOB_APPLICATION ||--o{ INTERVIEW : evaluated_via
  REVIEW_CYCLE ||--o{ PERFORMANCE_REVIEW : runs
  EMPLOYEE ||--o{ PERFORMANCE_REVIEW : evaluated_in
  EMPLOYEE ||--o{ EMPLOYEE_GOAL : owns
  REVIEW_CYCLE ||--o{ EMPLOYEE_GOAL : aligns

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    USERS["USERS (id)"]
    ORGANIZATIONS["ORGANIZATIONS (id)"]
    ROLES["ROLES (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    FILES["FILES (id)"]
    NOTIFICATIONS["NOTIFICATIONS (id)"]
    BILLING_PAYOUTS["BILLING_DISBURSEMENTS (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    AUDIT_LOGS["AUDIT_LOGS (id)"]
    SEARCH_INDEX["SEARCH_DOCUMENTS (id)"]
    ENGAGEMENT_EVENTS["ENGAGEMENT_EVENTS (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    SCHEDULES["SCHEDULES (id)"]
    INTEGRATIONS["EXTERNAL_INTEGRATIONS (id)"]
    LOCALES["CURRENCIES_LOCALES (code)"]
    MONITORING_ALERTS["MONITORING_ALERTS (id)"]
    DATA_POLICIES["DATA_GOVERNANCE_POLICIES (id)"]
  end

  subgraph HR_Core ["HR Domain Foreign Keys"]
    HR_USERS["EMPLOYEE.user_id"]
    HR_ORGS["DEPARTMENT.organization_id"]
    HR_ROLES["COMPENSATION.restricted_role_id"]
    HR_FILES["EMPLOYEE_DOCUMENT.file_id / PAYSLIP.pdf_file_id / CANDIDATE.resume_file_id"]
    HR_NOTIF["LEAVE_REQUEST.approval_notification_id"]
    HR_BILL["PAYROLL_RUN.disbursement_batch_id"]
    HR_AUDIT["EMPLOYMENT_HISTORY.audit_log_id"]
    HR_SEARCH["CANDIDATE.search_document_id"]
    HR_ENG["PERFORMANCE_REVIEW.completion_event_id"]
    HR_SCHED["EMPLOYEE_SHIFT.schedule_id"]
    HR_INT["TIME_ENTRY.biometric_integration_id"]
    HR_LOC["COMPENSATION.currency_code"]
    HR_MON["REVIEW_CYCLE.deadline_alert_id"]
    HR_GOV["EMPLOYEE.pii_governance_policy_id"]
  end

  HR_USERS -->|FK -> PK| USERS
  HR_ORGS -->|FK -> PK| ORGANIZATIONS
  HR_ROLES -->|FK -> PK| ROLES
  HR_FILES -->|FK -> PK| FILES
  HR_NOTIF -->|FK -> PK| NOTIFICATIONS
  HR_BILL -->|FK -> PK| BILLING_PAYOUTS
  HR_AUDIT -->|FK -> PK| AUDIT_LOGS
  HR_SEARCH -->|FK -> PK| SEARCH_INDEX
  HR_ENG -->|FK -> PK| ENGAGEMENT_EVENTS
  HR_SCHED -->|FK -> PK| SCHEDULES
  HR_INT -->|FK -> PK| INTEGRATIONS
  HR_LOC -->|FK -> PK| LOCALES
  HR_MON -->|FK -> PK| MONITORING_ALERTS
  HR_GOV -->|FK -> PK| DATA_POLICIES

```
