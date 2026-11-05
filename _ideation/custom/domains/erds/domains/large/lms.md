# Learning Management System (LMS)

## Section: Course Catalog & Curriculum

### `Course Catalog V1`

```mermaid
erDiagram
  COURSE {
    uuid id PK
    string title
    string slug UK
    text description
    string status "draft, published, archived"
    timestamp created_at
  }

  MODULE {
    uuid id PK
    uuid course_id FK
    string title
    int sort_order
  }

  LESSON {
    uuid id PK
    uuid module_id FK
    string title
    string content_type "video, article, document"
    text body
    int duration_seconds
    int sort_order
  }

  COURSE ||--o{ MODULE : contains
  MODULE ||--o{ LESSON : contains

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    USERS["USERS (id)"]
    ORGANIZATIONS["ORGANIZATIONS (id)"]
  end

  subgraph LMS ["Course Catalog V1"]
    COURSE_ORG["COURSE.organization_id"]
    COURSE_CREATOR["COURSE.created_by"]
  end

  COURSE_ORG -->|FK -> PK| ORGANIZATIONS
  COURSE_CREATOR -->|FK -> PK| USERS

```

### `Structured Curriculum & Prerequisites V2`

```mermaid
erDiagram
  LEARNING_PATH {
    uuid id PK
    string title
    text description
    boolean is_sequential
  }

  LEARNING_PATH_COURSE {
    uuid learning_path_id PK, FK
    uuid course_id PK, FK
    int sort_order
    boolean is_required
  }

  COURSE_PREREQUISITE {
    uuid course_id PK, FK
    uuid prerequisite_course_id PK, FK
  }

  LEARNING_PATH ||--o{ LEARNING_PATH_COURSE : includes
  LEARNING_PATH_COURSE }o--|| COURSE : maps
  COURSE ||--o{ COURSE_PREREQUISITE : requires
  COURSE_PREREQUISITE }o--|| COURSE : depends_on

```

```mermaid
flowchart TD
  subgraph Utils ["Standard Utilities (Utils)"]
    TAXONOMY_TERMS["TAXONOMY_TERMS (id)"]
    FILES["FILES (id)"]
  end

  subgraph LMS ["Structured Curriculum V2"]
    COURSE_TAX["COURSE_TAXONOMY.term_id"]
    LESSON_FILE["LESSON_ATTACHMENT.file_id"]
  end

  COURSE_TAX -->|FK -> PK| TAXONOMY_TERMS
  LESSON_FILE -->|FK -> PK| FILES

```

### `SCORM & Multi-Version Content Packaging V3`

```mermaid
erDiagram
  COURSE_VERSION {
    uuid id PK
    uuid course_id FK
    string version_number
    string changelog
    boolean is_active
    timestamp published_at
  }

  CONTENT_PACKAGE {
    uuid id PK
    uuid lesson_id FK
    string standard "SCORM_1_2, SCORM_2004, xAPI, LTI"
    string launch_url
    jsonb manifest_metadata
  }

  COURSE ||--o{ COURSE_VERSION : versions
  LESSON ||--o| CONTENT_PACKAGE : wraps

```

```mermaid
flowchart TD
  subgraph Ext ["Optional Extensions (Ext)"]
    LOCALES["LOCALES (code)"]
    RETENTION_POLICIES["DATA_RETENTION_POLICIES (id)"]
  end

  subgraph LMS ["Content Packaging V3"]
    COURSE_LOC["COURSE_TRANSLATION.locale_code"]
    COURSE_RET["COURSE.retention_policy_id"]
  end

  COURSE_LOC -->|FK -> PK| LOCALES
  COURSE_RET -->|FK -> PK| RETENTION_POLICIES

```

## Section: Enrollment & Learner Progress

### `Self-Paced Enrollment & Tracking V1`

```mermaid
erDiagram
  ENROLLMENT {
    uuid id PK
    uuid course_id FK
    string status "active, completed, dropped"
    decimal progress_pct
    timestamp enrolled_at
    timestamp completed_at
  }

  LESSON_PROGRESS {
    uuid id PK
    uuid enrollment_id FK
    uuid lesson_id FK
    string status "not_started, in_progress, completed"
    int time_spent_seconds
    timestamp last_accessed_at
  }

  ENROLLMENT ||--o{ LESSON_PROGRESS : tracks
  LESSON ||--o{ LESSON_PROGRESS : measured_in

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    USERS["USERS (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    ENGAGEMENT_EVENTS["ENGAGEMENT_EVENTS (id)"]
  end

  subgraph LMS ["Enrollment V1"]
    ENROLL_USER["ENROLLMENT.user_id"]
    PROG_EVENT["LESSON_PROGRESS.last_event_id"]
  end

  ENROLL_USER -->|FK -> PK| USERS
  PROG_EVENT -->|FK -> PK| ENGAGEMENT_EVENTS

```

### `Cohort & Instructor-Led Sessions V2`

```mermaid
erDiagram
  COHORT {
    uuid id PK
    uuid course_id FK
    string name
    int max_capacity
    date start_date
    date end_date
  }

  COHORT_INSTRUCTOR {
    uuid cohort_id PK, FK
    uuid instructor_id PK, FK
    string role "lead, assistant, grader"
  }

  LIVE_SESSION {
    uuid id PK
    uuid cohort_id FK
    string title
    string meeting_url
    timestamp starts_at
    timestamp ends_at
  }

  ATTENDANCE {
    uuid live_session_id PK, FK
    uuid enrollment_id PK, FK
    string status "present, absent, excused"
    int minutes_attended
  }

  COURSE ||--o{ COHORT : scheduled_as
  COHORT ||--o{ COHORT_INSTRUCTOR : staffed_by
  COHORT ||--o{ LIVE_SESSION : hosts
  LIVE_SESSION ||--o{ ATTENDANCE : logs
  ENROLLMENT ||--o{ ATTENDANCE : records

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    USERS["USERS (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    ORDERS["BILLING_ORDERS (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    SCHEDULES["SCHEDULES (id)"]
    INTEGRATIONS["EXTERNAL_INTEGRATIONS (id)"]
  end

  subgraph LMS ["Cohorts & Sessions V2"]
    INST_USER["COHORT_INSTRUCTOR.instructor_id"]
    ENROLL_ORDER["ENROLLMENT.billing_order_id"]
    SESS_SCHED["LIVE_SESSION.schedule_id"]
    SESS_INT["LIVE_SESSION.integration_id"]
  end

  INST_USER -->|FK -> PK| USERS
  ENROLL_ORDER -->|FK -> PK| ORDERS
  SESS_SCHED -->|FK -> PK| SCHEDULES
  SESS_INT -->|FK -> PK| INTEGRATIONS

```

## Section: Assessments & Grading

### `Quizzes & Question Banks V1`

```mermaid
erDiagram
  ASSESSMENT {
    uuid id PK
    uuid lesson_id FK
    string title
    decimal passing_score_pct
    int time_limit_minutes
    int max_attempts
  }

  QUESTION {
    uuid id PK
    uuid assessment_id FK
    string question_type "mcq, multi_select, true_false, short_answer"
    text prompt
    decimal points
    int sort_order
  }

  QUESTION_OPTION {
    uuid id PK
    uuid question_id FK
    text option_text
    boolean is_correct
    int sort_order
  }

  ASSESSMENT_ATTEMPT {
    uuid id PK
    uuid assessment_id FK
    uuid enrollment_id FK
    int attempt_number
    decimal score_pct
    boolean passed
    timestamp submitted_at
  }

  LESSON ||--o| ASSESSMENT : evaluates
  ASSESSMENT ||--o{ QUESTION : contains
  QUESTION ||--o{ QUESTION_OPTION : offers
  ASSESSMENT ||--o{ ASSESSMENT_ATTEMPT : attempted_via
  ENROLLMENT ||--o{ ASSESSMENT_ATTEMPT : submits

```

```mermaid
flowchart TD
  subgraph Utils ["Standard Utilities (Utils)"]
    NOTIFICATIONS["NOTIFICATIONS (id)"]
  end

  subgraph LMS ["Assessments V1"]
    ATTEMPT_NOTIF["ASSESSMENT_ATTEMPT.result_notification_id"]
  end

  ATTEMPT_NOTIF -->|FK -> PK| NOTIFICATIONS

```

### `Rubric Grading & Peer Review V2`

```mermaid
erDiagram
  RUBRIC {
    uuid id PK
    uuid assessment_id FK
    string title
    decimal max_points
  }

  RUBRIC_CRITERION {
    uuid id PK
    uuid rubric_id FK
    string title
    text description
    decimal weight_pct
  }

  SUBMISSION_GRADE {
    uuid id PK
    uuid attempt_id FK
    uuid rubric_criterion_id FK
    decimal points_awarded
    text feedback
    timestamp graded_at
  }

  ASSESSMENT ||--o| RUBRIC : scored_with
  RUBRIC ||--o{ RUBRIC_CRITERION : defines
  ASSESSMENT_ATTEMPT ||--o{ SUBMISSION_GRADE : receives
  RUBRIC_CRITERION ||--o{ SUBMISSION_GRADE : evaluates

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    USERS["USERS (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    AUDIT_LOGS["AUDIT_LOGS (id)"]
  end

  subgraph LMS ["Rubric Grading V2"]
    GRADE_GRADER["SUBMISSION_GRADE.graded_by"]
    GRADE_AUDIT["SUBMISSION_GRADE.audit_log_id"]
  end

  GRADE_GRADER -->|FK -> PK| USERS
  GRADE_AUDIT -->|FK -> PK| AUDIT_LOGS

```

## Section: Credentials & Compliance

### `Certificates & Continuing Education Credits V1`

```mermaid
erDiagram
  CERTIFICATE_TEMPLATE {
    uuid id PK
    string name
    string layout_url
    int validity_months
  }

  ISSUED_CERTIFICATE {
    uuid id PK
    uuid enrollment_id FK
    uuid template_id FK
    string credential_code UK
    decimal ceu_credits
    timestamp issued_at
    timestamp expires_at
  }

  CERTIFICATE_TEMPLATE ||--o{ ISSUED_CERTIFICATE : formats
  ENROLLMENT ||--o| ISSUED_CERTIFICATE : earns

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    USERS["USERS (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    FILES["FILES (id)"]
  end

  subgraph LMS ["Certificates V1"]
    CERT_USER["ISSUED_CERTIFICATE.user_id"]
    CERT_PDF["ISSUED_CERTIFICATE.rendered_file_id"]
  end

  CERT_USER -->|FK -> PK| USERS
  CERT_PDF -->|FK -> PK| FILES

```

### `Enterprise Competency & Compliance Rules V2`

```mermaid
erDiagram
  COMPETENCY {
    uuid id PK
    string code UK
    string name
    text description
  }

  COURSE_COMPETENCY {
    uuid course_id PK, FK
    uuid competency_id PK, FK
    string proficiency_level "beginner, intermediate, expert"
  }

  COMPLIANCE_ASSIGNMENT {
    uuid id PK
    uuid learning_path_id FK
    int recurrence_days
    int grace_period_days
    boolean is_mandatory
  }

  COURSE ||--o{ COURSE_COMPETENCY : awards
  COMPETENCY ||--o{ COURSE_COMPETENCY : mapped_to
  LEARNING_PATH ||--o{ COMPLIANCE_ASSIGNMENT : enforced_by

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    ROLES["ROLES (id)"]
    ORGANIZATIONS["ORGANIZATIONS (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    MONITORING_ALERTS["MONITORING_ALERTS (id)"]
  end

  subgraph LMS ["Compliance Rules V2"]
    COMP_ROLE["COMPLIANCE_ASSIGNMENT.target_role_id"]
    COMP_ORG["COMPLIANCE_ASSIGNMENT.organization_id"]
    COMP_ALERT["COMPLIANCE_ASSIGNMENT.overdue_alert_id"]
  end

  COMP_ROLE -->|FK -> PK| ROLES
  COMP_ORG -->|FK -> PK| ORGANIZATIONS
  COMP_ALERT -->|FK -> PK| MONITORING_ALERTS

```

## Section: Table Classification Summary

### `Base/Entity Tables V1`

```mermaid
flowchart TD
  subgraph Base_Entity ["Base / Entity Tables"]
    COURSE
    MODULE
    LESSON
    LEARNING_PATH
    COURSE_VERSION
    CONTENT_PACKAGE
    ENROLLMENT
    LESSON_PROGRESS
    COHORT
    LIVE_SESSION
    ASSESSMENT
    QUESTION
    QUESTION_OPTION
    ASSESSMENT_ATTEMPT
    RUBRIC
    RUBRIC_CRITERION
    SUBMISSION_GRADE
    CERTIFICATE_TEMPLATE
    ISSUED_CERTIFICATE
    COMPETENCY
    COMPLIANCE_ASSIGNMENT
  end

```

### `Lookup Tables V1`

```mermaid
flowchart TD
  subgraph Lookup ["Lookup Tables"]
    COURSE_STATUS["COURSE.status (enum)"]
    CONTENT_TYPE["LESSON.content_type (enum)"]
    PACKAGE_STANDARD["CONTENT_PACKAGE.standard (enum)"]
    ENROLLMENT_STATUS["ENROLLMENT.status (enum)"]
    ATTENDANCE_STATUS["ATTENDANCE.status (enum)"]
    QUESTION_TYPE["QUESTION.question_type (enum)"]
    PROFICIENCY_LEVEL["COURSE_COMPETENCY.proficiency_level (enum)"]
  end

```

### `Junction Tables V1`

```mermaid
flowchart TD
  subgraph Junction ["Junction / Association Tables"]
    LEARNING_PATH_COURSE
    COURSE_PREREQUISITE
    COHORT_INSTRUCTOR
    ATTENDANCE
    COURSE_COMPETENCY
  end

```

## Section: Final

### `Final V1`

```mermaid
erDiagram
  COURSE ||--o{ MODULE : contains
  MODULE ||--o{ LESSON : contains
  COURSE ||--o{ COURSE_VERSION : versions
  LESSON ||--o| CONTENT_PACKAGE : wraps
  LEARNING_PATH ||--o{ LEARNING_PATH_COURSE : includes
  LEARNING_PATH_COURSE }o--|| COURSE : maps
  COURSE ||--o{ COURSE_PREREQUISITE : requires
  COURSE_PREREQUISITE }o--|| COURSE : depends_on

  COURSE ||--o{ ENROLLMENT : enrolls
  ENROLLMENT ||--o{ LESSON_PROGRESS : tracks
  LESSON ||--o{ LESSON_PROGRESS : measured_in
  COURSE ||--o{ COHORT : scheduled_as
  COHORT ||--o{ COHORT_INSTRUCTOR : staffed_by
  COHORT ||--o{ LIVE_SESSION : hosts
  LIVE_SESSION ||--o{ ATTENDANCE : logs
  ENROLLMENT ||--o{ ATTENDANCE : records

  LESSON ||--o| ASSESSMENT : evaluates
  ASSESSMENT ||--o{ QUESTION : contains
  QUESTION ||--o{ QUESTION_OPTION : offers
  ASSESSMENT ||--o{ ASSESSMENT_ATTEMPT : attempted_via
  ENROLLMENT ||--o{ ASSESSMENT_ATTEMPT : submits
  ASSESSMENT ||--o| RUBRIC : scored_with
  RUBRIC ||--o{ RUBRIC_CRITERION : defines
  ASSESSMENT_ATTEMPT ||--o{ SUBMISSION_GRADE : receives
  RUBRIC_CRITERION ||--o{ SUBMISSION_GRADE : evaluates

  CERTIFICATE_TEMPLATE ||--o{ ISSUED_CERTIFICATE : formats
  ENROLLMENT ||--o| ISSUED_CERTIFICATE : earns
  COURSE ||--o{ COURSE_COMPETENCY : awards
  COMPETENCY ||--o{ COURSE_COMPETENCY : mapped_to
  LEARNING_PATH ||--o{ COMPLIANCE_ASSIGNMENT : enforced_by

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
    TAXONOMY_TERMS["TAXONOMY_TERMS (id)"]
    ORDERS["BILLING_ORDERS (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    AUDIT_LOGS["AUDIT_LOGS (id)"]
    ENGAGEMENT_EVENTS["ENGAGEMENT_EVENTS (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    SCHEDULES["SCHEDULES (id)"]
    INTEGRATIONS["EXTERNAL_INTEGRATIONS (id)"]
    LOCALES["LOCALES (code)"]
    MONITORING_ALERTS["MONITORING_ALERTS (id)"]
    RETENTION_POLICIES["DATA_RETENTION_POLICIES (id)"]
  end

  subgraph LMS_Core ["LMS Domain Foreign Keys"]
    LMS_USERS["COURSE.created_by / ENROLLMENT.user_id / COHORT_INSTRUCTOR.instructor_id / SUBMISSION_GRADE.graded_by / ISSUED_CERTIFICATE.user_id"]
    LMS_ORGS["COURSE.organization_id / COMPLIANCE_ASSIGNMENT.organization_id"]
    LMS_ROLES["COMPLIANCE_ASSIGNMENT.target_role_id"]
    LMS_FILES["LESSON_ATTACHMENT.file_id / ISSUED_CERTIFICATE.rendered_file_id"]
    LMS_NOTIF["ASSESSMENT_ATTEMPT.result_notification_id"]
    LMS_TAX["COURSE_TAXONOMY.term_id"]
    LMS_BILL["ENROLLMENT.billing_order_id"]
    LMS_AUDIT["SUBMISSION_GRADE.audit_log_id"]
    LMS_ENG["LESSON_PROGRESS.last_event_id"]
    LMS_SCHED["LIVE_SESSION.schedule_id"]
    LMS_INT["LIVE_SESSION.integration_id"]
    LMS_LOC["COURSE_TRANSLATION.locale_code"]
    LMS_MON["COMPLIANCE_ASSIGNMENT.overdue_alert_id"]
    LMS_RET["COURSE.retention_policy_id"]
  end

  LMS_USERS -->|FK -> PK| USERS
  LMS_ORGS -->|FK -> PK| ORGANIZATIONS
  LMS_ROLES -->|FK -> PK| ROLES
  LMS_FILES -->|FK -> PK| FILES
  LMS_NOTIF -->|FK -> PK| NOTIFICATIONS
  LMS_TAX -->|FK -> PK| TAXONOMY_TERMS
  LMS_BILL -->|FK -> PK| ORDERS
  LMS_AUDIT -->|FK -> PK| AUDIT_LOGS
  LMS_ENG -->|FK -> PK| ENGAGEMENT_EVENTS
  LMS_SCHED -->|FK -> PK| SCHEDULES
  LMS_INT -->|FK -> PK| INTEGRATIONS
  LMS_LOC -->|FK -> PK| LOCALES
  LMS_MON -->|FK -> PK| MONITORING_ALERTS
  LMS_RET -->|FK -> PK| RETENTION_POLICIES

```
