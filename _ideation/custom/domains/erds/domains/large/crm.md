# Customer Relationship Management(CRM)

## Section: Account & Contact Management

### `Contact & Company Directory V1`

```mermaid
erDiagram
  ACCOUNT {
    uuid id PK
    string name
    string domain
    string industry
    string account_type "prospect, customer, partner, vendor"
    decimal annual_revenue
    int employee_count
    timestamp created_at
  }

  CONTACT {
    uuid id PK
    uuid account_id FK
    string first_name
    string last_name
    string email UK
    string phone
    string job_title
    string lifecycle_stage "subscriber, lead, mql, sql, customer"
    timestamp created_at
  }

  ACCOUNT ||--o{ CONTACT : employs

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    USERS["USERS (id)"]
    ORGANIZATIONS["ORGANIZATIONS (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    TAXONOMY_TERMS["TAXONOMY_TERMS (id)"]
  end

  subgraph CRM ["Account & Contact V1"]
    ACC_ORG["ACCOUNT.organization_id"]
    ACC_OWNER["ACCOUNT.owner_id"]
    CONT_OWNER["CONTACT.owner_id"]
    ACC_TAG["ACCOUNT_TAG.term_id"]
  end

  ACC_ORG -->|FK -> PK| ORGANIZATIONS
  ACC_OWNER -->|FK -> PK| USERS
  CONT_OWNER -->|FK -> PK| USERS
  ACC_TAG -->|FK -> PK| TAXONOMY_TERMS

```

### `Account Hierarchies & Stakeholder Roles V2`

```mermaid
erDiagram
  ACCOUNT_HIERARCHY {
    uuid parent_account_id PK, FK
    uuid child_account_id PK, FK
    string relationship_type "subsidiary, division, franchise"
  }

  ACCOUNT_CONTACT_ROLE {
    uuid account_id PK, FK
    uuid contact_id PK, FK
    string role "decision_maker, champion, billing, technical_evaluator"
    boolean is_primary
  }

  ACCOUNT ||--o{ ACCOUNT_HIERARCHY : parent_of
  ACCOUNT_HIERARCHY }o--|| ACCOUNT : child_of
  ACCOUNT ||--o{ ACCOUNT_CONTACT_ROLE : associates
  CONTACT ||--o{ ACCOUNT_CONTACT_ROLE : acts_as

```

```mermaid
flowchart TD
  subgraph Ops ["Operational Tracking (Ops)"]
    SEARCH_INDEX["SEARCH_DOCUMENTS (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    DATA_POLICIES["DATA_GOVERNANCE_POLICIES (id)"]
  end

  subgraph CRM ["Account Hierarchies V2"]
    ACC_SEARCH["ACCOUNT.search_document_id"]
    CONT_GDPR["CONTACT.governance_policy_id"]
  end

  ACC_SEARCH -->|FK -> PK| SEARCH_INDEX
  CONT_GDPR -->|FK -> PK| DATA_POLICIES

```

## Section: Lead Capture & Routing

### `Lead Intake & Conversion V1`

```mermaid
erDiagram
  LEAD {
    uuid id PK
    string first_name
    string last_name
    string email
    string company_name
    string source "web_form, referral, event, outbound"
    string status "new, working, qualified, unqualified, converted"
    int lead_score
    uuid converted_account_id FK
    uuid converted_contact_id FK
    timestamp converted_at
  }

  LEAD }o--o| ACCOUNT : converts_into
  LEAD }o--o| CONTACT : converts_into

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    USERS["USERS (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    ENGAGEMENT_EVENTS["ENGAGEMENT_EVENTS (id)"]
  end

  subgraph CRM ["Lead Intake V1"]
    LEAD_OWNER["LEAD.owner_id"]
    LEAD_SOURCE_EVENT["LEAD.attribution_event_id"]
  end

  LEAD_OWNER -->|FK -> PK| USERS
  LEAD_SOURCE_EVENT -->|FK -> PK| ENGAGEMENT_EVENTS

```

### `Territory Management & Assignment Rules V2`

```mermaid
erDiagram
  TERRITORY {
    uuid id PK
    uuid parent_territory_id FK
    string name
    string region_code
    jsonb criteria_rules
  }

  TERRITORY_ASSIGNMENT {
    uuid territory_id PK, FK
    uuid user_id PK, FK
    string role "account_executive, sdr, sales_engineer"
  }

  ACCOUNT_TERRITORY {
    uuid account_id PK, FK
    uuid territory_id PK, FK
    timestamp assigned_at
  }

  TERRITORY ||--o{ TERRITORY : subdivides
  TERRITORY ||--o{ TERRITORY_ASSIGNMENT : staffed_by
  ACCOUNT ||--o{ ACCOUNT_TERRITORY : mapped_to
  TERRITORY ||--o{ ACCOUNT_TERRITORY : covers

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    USERS["USERS (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    CONFIGS["SYSTEM_CONFIGS (id)"]
  end

  subgraph CRM ["Territory Routing V2"]
    TERR_USER["TERRITORY_ASSIGNMENT.user_id"]
    ROUTING_CFG["TERRITORY.routing_config_id"]
  end

  TERR_USER -->|FK -> PK| USERS
  ROUTING_CFG -->|FK -> PK| CONFIGS

```

## Section: Sales Pipeline & Deals

### `Pipelines, Stages & Opportunities V1`

```mermaid
erDiagram
  PIPELINE {
    uuid id PK
    string name
    boolean is_default
  }

  PIPELINE_STAGE {
    uuid id PK
    uuid pipeline_id FK
    string name
    int sort_order
    decimal default_probability_pct
    string stage_category "open, closed_won, closed_lost"
  }

  OPPORTUNITY {
    uuid id PK
    uuid account_id FK
    uuid pipeline_id FK
    uuid stage_id FK
    string name
    decimal amount
    string currency_code
    decimal win_probability_pct
    date expected_close_date
    string loss_reason
    timestamp closed_at
  }

  OPPORTUNITY_CONTACT {
    uuid opportunity_id PK, FK
    uuid contact_id PK, FK
    string buying_role "economic_buyer, influencer, blocker"
  }

  PIPELINE ||--o{ PIPELINE_STAGE : defines
  ACCOUNT ||--o{ OPPORTUNITY : generates
  PIPELINE ||--o{ OPPORTUNITY : tracks
  PIPELINE_STAGE ||--o{ OPPORTUNITY : categorizes
  OPPORTUNITY ||--o{ OPPORTUNITY_CONTACT : involves
  CONTACT ||--o{ OPPORTUNITY_CONTACT : participates

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    USERS["USERS (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    AUDIT_LOGS["AUDIT_LOGS (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    LOCALES["CURRENCIES_LOCALES (code)"]
  end

  subgraph CRM ["Sales Pipeline V1"]
    OPP_OWNER["OPPORTUNITY.owner_id"]
    OPP_AUDIT["OPPORTUNITY.last_stage_audit_id"]
    OPP_CURR["OPPORTUNITY.currency_code"]
  end

  OPP_OWNER -->|FK -> PK| USERS
  OPP_AUDIT -->|FK -> PK| AUDIT_LOGS
  OPP_CURR -->|FK -> PK| LOCALES

```

### `Product Catalog, Quotes & Line Items (CPQ) V2`

```mermaid
erDiagram
  PRODUCT {
    uuid id PK
    string sku UK
    string name
    string billing_frequency "one_time, monthly, annual"
    decimal unit_price
    boolean is_active
  }

  QUOTE {
    uuid id PK
    uuid opportunity_id FK
    string quote_number UK
    string status "draft, pending_approval, sent, accepted, rejected"
    decimal subtotal_amount
    decimal discount_amount
    decimal total_amount
    date valid_until
  }

  QUOTE_LINE_ITEM {
    uuid id PK
    uuid quote_id FK
    uuid product_id FK
    int quantity
    decimal unit_price
    decimal discount_pct
    decimal line_total
  }

  OPPORTUNITY ||--o{ QUOTE : proposes
  QUOTE ||--o{ QUOTE_LINE_ITEM : itemizes
  PRODUCT ||--o{ QUOTE_LINE_ITEM : priced_in

```

```mermaid
flowchart TD
  subgraph Utils ["Standard Utilities (Utils)"]
    FILES["FILES (id)"]
    BILLING_INVOICES["BILLING_INVOICES (id)"]
  end

  subgraph CRM ["Quotes & CPQ V2"]
    QUOTE_PDF["QUOTE.signed_document_file_id"]
    QUOTE_INV["QUOTE.generated_invoice_id"]
  end

  QUOTE_PDF -->|FK -> PK| FILES
  QUOTE_INV -->|FK -> PK| BILLING_INVOICES

```

### `Sales Quotas & Revenue Forecasting V3`

```mermaid
erDiagram
  SALES_QUOTA {
    uuid id PK
    uuid territory_id FK
    string period_type "monthly, quarterly, annual"
    date period_start
    date period_end
    decimal target_amount
  }

  FORECAST_SNAPSHOT {
    uuid id PK
    uuid quota_id FK
    string forecast_category "pipeline, best_case, commit, closed"
    decimal projected_amount
    timestamp captured_at
  }

  TERRITORY ||--o{ SALES_QUOTA : measured_by
  SALES_QUOTA ||--o{ FORECAST_SNAPSHOT : snapshots

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    USERS["USERS (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    SCHEDULES["SCHEDULES (id)"]
  end

  subgraph CRM ["Forecasting V3"]
    QUOTA_REP["SALES_QUOTA.user_id"]
    SNAP_SCHED["FORECAST_SNAPSHOT.schedule_id"]
  end

  QUOTA_REP -->|FK -> PK| USERS
  SNAP_SCHED -->|FK -> PK| SCHEDULES

```

## Section: Engagement, Activities & Support

### `Activities, Notes & Interaction Timeline V1`

```mermaid
erDiagram
  ACTIVITY {
    uuid id PK
    uuid account_id FK
    uuid contact_id FK
    uuid opportunity_id FK
    string activity_type "call, email, meeting, task, note"
    string subject
    text body
    string status "scheduled, completed, canceled"
    timestamp due_at
    timestamp completed_at
  }

  ACCOUNT ||--o{ ACTIVITY : logs
  CONTACT ||--o{ ACTIVITY : participates_in
  OPPORTUNITY ||--o{ ACTIVITY : advances

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    USERS["USERS (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    NOTIFICATIONS["NOTIFICATIONS (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    INTEGRATIONS["EXTERNAL_INTEGRATIONS (id)"]
  end

  subgraph CRM ["Activities V1"]
    ACT_OWNER["ACTIVITY.assigned_to"]
    ACT_REMIND["ACTIVITY.reminder_notification_id"]
    ACT_SYNC["ACTIVITY.calendar_integration_id"]
  end

  ACT_OWNER -->|FK -> PK| USERS
  ACT_REMIND -->|FK -> PK| NOTIFICATIONS
  ACT_SYNC -->|FK -> PK| INTEGRATIONS

```

### `Customer Support Cases & SLAs V2`

```mermaid
erDiagram
  SLA_POLICY {
    uuid id PK
    string name
    int first_response_minutes
    int resolution_minutes
  }

  SUPPORT_CASE {
    uuid id PK
    uuid account_id FK
    uuid contact_id FK
    uuid sla_policy_id FK
    string case_number UK
    string subject
    string priority "low, medium, high, critical"
    string status "new, open, pending, escalated, resolved, closed"
    timestamp sla_due_at
    timestamp resolved_at
  }

  ACCOUNT ||--o{ SUPPORT_CASE : raises
  CONTACT ||--o{ SUPPORT_CASE : submits
  SLA_POLICY ||--o{ SUPPORT_CASE : governs

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    USERS["USERS (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    SYSTEM_LOGS["SYSTEM_LOGS (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    MONITORING_ALERTS["MONITORING_ALERTS (id)"]
  end

  subgraph CRM ["Support Cases V2"]
    CASE_AGENT["SUPPORT_CASE.assigned_agent_id"]
    CASE_LOG["SUPPORT_CASE.error_log_id"]
    CASE_BREACH["SUPPORT_CASE.sla_breach_alert_id"]
  end

  CASE_AGENT -->|FK -> PK| USERS
  CASE_LOG -->|FK -> PK| SYSTEM_LOGS
  CASE_BREACH -->|FK -> PK| MONITORING_ALERTS

```

## Section: Table Classification Summary

### `Base/Entity Tables V1`

```mermaid
flowchart TD
  subgraph Base_Entity ["Base / Entity Tables"]
    ACCOUNT
    CONTACT
    LEAD
    TERRITORY
    PIPELINE
    PIPELINE_STAGE
    OPPORTUNITY
    PRODUCT
    QUOTE
    QUOTE_LINE_ITEM
    SALES_QUOTA
    FORECAST_SNAPSHOT
    ACTIVITY
    SLA_POLICY
    SUPPORT_CASE
  end

```

### `Lookup Tables V1`

```mermaid
flowchart TD
  subgraph Lookup ["Lookup Tables"]
    ACCOUNT_TYPE["ACCOUNT.account_type (enum)"]
    LIFECYCLE_STAGE["CONTACT.lifecycle_stage (enum)"]
    LEAD_STATUS["LEAD.status (enum)"]
    STAGE_CATEGORY["PIPELINE_STAGE.stage_category (enum)"]
    QUOTE_STATUS["QUOTE.status (enum)"]
    ACTIVITY_TYPE["ACTIVITY.activity_type (enum)"]
    CASE_PRIORITY["SUPPORT_CASE.priority (enum)"]
    CASE_STATUS["SUPPORT_CASE.status (enum)"]
  end

```

### `Junction Tables V1`

```mermaid
flowchart TD
  subgraph Junction ["Junction / Association Tables"]
    ACCOUNT_HIERARCHY
    ACCOUNT_CONTACT_ROLE
    TERRITORY_ASSIGNMENT
    ACCOUNT_TERRITORY
    OPPORTUNITY_CONTACT
  end

```

## Section: Final

### `Final V1`

```mermaid
erDiagram
  ACCOUNT ||--o{ CONTACT : employs
  ACCOUNT ||--o{ ACCOUNT_HIERARCHY : parent_of
  ACCOUNT_HIERARCHY }o--|| ACCOUNT : child_of
  ACCOUNT ||--o{ ACCOUNT_CONTACT_ROLE : associates
  CONTACT ||--o{ ACCOUNT_CONTACT_ROLE : acts_as

  LEAD }o--o| ACCOUNT : converts_into
  LEAD }o--o| CONTACT : converts_into
  TERRITORY ||--o{ TERRITORY : subdivides
  TERRITORY ||--o{ TERRITORY_ASSIGNMENT : staffed_by
  ACCOUNT ||--o{ ACCOUNT_TERRITORY : mapped_to
  TERRITORY ||--o{ ACCOUNT_TERRITORY : covers

  PIPELINE ||--o{ PIPELINE_STAGE : defines
  ACCOUNT ||--o{ OPPORTUNITY : generates
  PIPELINE ||--o{ OPPORTUNITY : tracks
  PIPELINE_STAGE ||--o{ OPPORTUNITY : categorizes
  OPPORTUNITY ||--o{ OPPORTUNITY_CONTACT : involves
  CONTACT ||--o{ OPPORTUNITY_CONTACT : participates

  OPPORTUNITY ||--o{ QUOTE : proposes
  QUOTE ||--o{ QUOTE_LINE_ITEM : itemizes
  PRODUCT ||--o{ QUOTE_LINE_ITEM : priced_in
  TERRITORY ||--o{ SALES_QUOTA : measured_by
  SALES_QUOTA ||--o{ FORECAST_SNAPSHOT : snapshots

  ACCOUNT ||--o{ ACTIVITY : logs
  CONTACT ||--o{ ACTIVITY : participates_in
  OPPORTUNITY ||--o{ ACTIVITY : advances
  ACCOUNT ||--o{ SUPPORT_CASE : raises
  CONTACT ||--o{ SUPPORT_CASE : submits
  SLA_POLICY ||--o{ SUPPORT_CASE : governs

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    USERS["USERS (id)"]
    ORGANIZATIONS["ORGANIZATIONS (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    CONFIGS["SYSTEM_CONFIGS (id)"]
    FILES["FILES (id)"]
    NOTIFICATIONS["NOTIFICATIONS (id)"]
    TAXONOMY_TERMS["TAXONOMY_TERMS (id)"]
    BILLING_INVOICES["BILLING_INVOICES (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    AUDIT_LOGS["AUDIT_LOGS (id)"]
    SYSTEM_LOGS["SYSTEM_LOGS (id)"]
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

  subgraph CRM_Core ["CRM Domain Foreign Keys"]
    CRM_USERS["ACCOUNT.owner_id / CONTACT.owner_id / LEAD.owner_id / TERRITORY_ASSIGNMENT.user_id / OPPORTUNITY.owner_id / SALES_QUOTA.user_id / ACTIVITY.assigned_to / SUPPORT_CASE.assigned_agent_id"]
    CRM_ORGS["ACCOUNT.organization_id"]
    CRM_CFG["TERRITORY.routing_config_id"]
    CRM_FILES["QUOTE.signed_document_file_id"]
    CRM_NOTIF["ACTIVITY.reminder_notification_id"]
    CRM_TAX["ACCOUNT_TAG.term_id"]
    CRM_BILL["QUOTE.generated_invoice_id"]
    CRM_AUDIT["OPPORTUNITY.last_stage_audit_id"]
    CRM_LOGS["SUPPORT_CASE.error_log_id"]
    CRM_SEARCH["ACCOUNT.search_document_id"]
    CRM_ENG["LEAD.attribution_event_id"]
    CRM_SCHED["FORECAST_SNAPSHOT.schedule_id"]
    CRM_INT["ACTIVITY.calendar_integration_id"]
    CRM_LOC["OPPORTUNITY.currency_code"]
    CRM_MON["SUPPORT_CASE.sla_breach_alert_id"]
    CRM_GOV["CONTACT.governance_policy_id"]
  end

  CRM_USERS -->|FK -> PK| USERS
  CRM_ORGS -->|FK -> PK| ORGANIZATIONS
  CRM_CFG -->|FK -> PK| CONFIGS
  CRM_FILES -->|FK -> PK| FILES
  CRM_NOTIF -->|FK -> PK| NOTIFICATIONS
  CRM_TAX -->|FK -> PK| TAXONOMY_TERMS
  CRM_BILL -->|FK -> PK| BILLING_INVOICES
  CRM_AUDIT -->|FK -> PK| AUDIT_LOGS
  CRM_LOGS -->|FK -> PK| SYSTEM_LOGS
  CRM_SEARCH -->|FK -> PK| SEARCH_INDEX
  CRM_ENG -->|FK -> PK| ENGAGEMENT_EVENTS
  CRM_SCHED -->|FK -> PK| SCHEDULES
  CRM_INT -->|FK -> PK| INTEGRATIONS
  CRM_LOC -->|FK -> PK| LOCALES
  CRM_MON -->|FK -> PK| MONITORING_ALERTS
  CRM_GOV -->|FK -> PK| DATA_POLICIES

```
