# Payroll

## Section: Pay Profiles & Earnings Setup

### `Payees, Bank Accounts & Base Rates V1`

```mermaid
erDiagram
  PAY_GROUP {
    uuid id PK
    string name
    string pay_frequency "weekly, biweekly, semi_monthly, monthly"
    string currency_code
    boolean is_active
  }

  PAYEE_PROFILE {
    uuid id PK
    uuid pay_group_id FK
    string payee_code UK
    string worker_type "w2_employee, contractor_1099, international"
    string pay_basis "salaried, hourly"
    decimal base_rate
    string payment_method "direct_deposit, check, wire"
    string status "active, suspended, terminated"
  }

  PAYMENT_ACCOUNT {
    uuid id PK
    uuid payee_id FK
    string bank_name
    string account_type "checking, savings"
    string routing_number_masked
    string account_number_last4
    string split_type "remainder, percentage, fixed_amount"
    decimal split_value
    int priority_order
  }

  PAY_GROUP ||--o{ PAYEE_PROFILE : groups
  PAYEE_PROFILE ||--o{ PAYMENT_ACCOUNT : deposits_into

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    USERS["USERS (id)"]
    ORGANIZATIONS["ORGANIZATIONS (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    LOCALES["CURRENCIES_LOCALES (code)"]
    DATA_POLICIES["DATA_GOVERNANCE_POLICIES (id)"]
  end

  subgraph Payroll ["Pay Profiles V1"]
    PAYEE_USER["PAYEE_PROFILE.user_id"]
    GROUP_ORG["PAY_GROUP.organization_id"]
    GROUP_CURR["PAY_GROUP.currency_code"]
    ACCT_GOV["PAYMENT_ACCOUNT.pci_governance_policy_id"]
  end

  PAYEE_USER -->|FK -> PK| USERS
  GROUP_ORG -->|FK -> PK| ORGANIZATIONS
  GROUP_CURR -->|FK -> PK| LOCALES
  ACCT_GOV -->|FK -> PK| DATA_POLICIES

```

### `Pay Components, Allowances & Recurring Deductions V2`

```mermaid
erDiagram
  PAY_COMPONENT {
    uuid id PK
    string code UK
    string name
    string component_type "earning, pre_tax_deduction, post_tax_deduction, employer_contribution"
    string calculation_method "fixed, percentage_of_gross, hourly_multiplier"
    decimal default_multiplier
    boolean is_taxable
  }

  PAYEE_RECURRING_ITEM {
    uuid id PK
    uuid payee_id FK
    uuid component_id FK
    decimal amount_or_rate
    decimal annual_cap
    date effective_from
    date effective_to
  }

  PAYEE_PROFILE ||--o{ PAYEE_RECURRING_ITEM : assigned
  PAY_COMPONENT ||--o{ PAYEE_RECURRING_ITEM : configures

```

```mermaid
flowchart TD
  subgraph Utils ["Standard Utilities (Utils)"]
    TAXONOMY_TERMS["TAXONOMY_TERMS (id)"]
  end

  subgraph Payroll ["Pay Components V2"]
    COMP_CAT["PAY_COMPONENT.category_term_id"]
  end

  COMP_CAT -->|FK -> PK| TAXONOMY_TERMS

```

## Section: Pay Runs & Calculation Engine

### `Pay Schedules, Pay Runs & Pay Stubs V1`

```mermaid
erDiagram
  PAY_PERIOD {
    uuid id PK
    uuid pay_group_id FK
    date period_start
    date period_end
    date pay_date
    string status "upcoming, open, locked, closed"
  }

  PAY_RUN {
    uuid id PK
    uuid pay_period_id FK
    string run_type "regular, off_cycle, bonus, final_settlement"
    string status "draft, calculating, pending_approval, approved, disbursed, voided"
    decimal total_gross_pay
    decimal total_employee_taxes
    decimal total_deductions
    decimal total_net_pay
    decimal total_employer_cost
    timestamp approved_at
  }

  PAY_STUB {
    uuid id PK
    uuid pay_run_id FK
    uuid payee_id FK
    decimal gross_pay
    decimal taxable_gross
    decimal total_taxes
    decimal total_deductions
    decimal net_pay
  }

  PAY_STUB_LINE {
    uuid id PK
    uuid pay_stub_id FK
    uuid component_id FK
    string line_category "earning, tax, deduction, employer_liability"
    decimal hours_or_units
    decimal rate
    decimal amount
  }

  PAY_GROUP ||--o{ PAY_PERIOD : schedules
  PAY_PERIOD ||--o{ PAY_RUN : executes
  PAY_RUN ||--o{ PAY_STUB : produces
  PAYEE_PROFILE ||--o{ PAY_STUB : receives
  PAY_STUB ||--o{ PAY_STUB_LINE : itemizes
  PAY_COMPONENT ||--o{ PAY_STUB_LINE : classifies

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    USERS["USERS (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    FILES["FILES (id)"]
    NOTIFICATIONS["NOTIFICATIONS (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    AUDIT_LOGS["AUDIT_LOGS (id)"]
  end

  subgraph Payroll ["Pay Runs V1"]
    RUN_APPROVER["PAY_RUN.approved_by"]
    RUN_AUDIT["PAY_RUN.approval_audit_id"]
    STUB_PDF["PAY_STUB.pdf_file_id"]
    STUB_NOTIF["PAY_STUB.issued_notification_id"]
  end

  RUN_APPROVER -->|FK -> PK| USERS
  RUN_AUDIT -->|FK -> PK| AUDIT_LOGS
  STUB_PDF -->|FK -> PK| FILES
  STUB_NOTIF -->|FK -> PK| NOTIFICATIONS

```

### `Variable Time Inputs & Retroactive Adjustments V2`

```mermaid
erDiagram
  PAY_INPUT_BATCH {
    uuid id PK
    uuid pay_run_id FK
    string source_system "timesheet_sync, csv_import, manual"
    string status "staged, validated, applied, error"
    timestamp imported_at
  }

  PAY_VARIABLE_INPUT {
    uuid id PK
    uuid batch_id FK
    uuid payee_id FK
    uuid component_id FK
    decimal quantity
    decimal override_rate
    date work_date
  }

  RETRO_ADJUSTMENT {
    uuid id PK
    uuid pay_stub_id FK
    uuid origin_pay_period_id FK
    text reason
    decimal adjustment_amount
  }

  PAY_RUN ||--o{ PAY_INPUT_BATCH : ingests
  PAY_INPUT_BATCH ||--o{ PAY_VARIABLE_INPUT : contains
  PAYEE_PROFILE ||--o{ PAY_VARIABLE_INPUT : logs_for
  PAY_COMPONENT ||--o{ PAY_VARIABLE_INPUT : maps_to
  PAY_STUB ||--o{ RETRO_ADJUSTMENT : includes
  PAY_PERIOD ||--o{ RETRO_ADJUSTMENT : adjusts_from

```

```mermaid
flowchart TD
  subgraph Ops ["Operational Tracking (Ops)"]
    SYSTEM_LOGS["SYSTEM_LOGS (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    INTEGRATIONS["EXTERNAL_INTEGRATIONS (id)"]
  end

  subgraph Payroll ["Variable Inputs V2"]
    BATCH_INT["PAY_INPUT_BATCH.integration_id"]
    BATCH_ERR["PAY_INPUT_BATCH.error_log_id"]
  end

  BATCH_INT -->|FK -> PK| INTEGRATIONS
  BATCH_ERR -->|FK -> PK| SYSTEM_LOGS

```

## Section: Statutory Compliance & Garnishments

### `Tax Jurisdictions, Withholding Profiles & Filings V1`

```mermaid
erDiagram
  TAX_JURISDICTION {
    uuid id PK
    string country_code
    string state_or_province
    string locality_code
    string tax_authority_name
  }

  TAX_CODE {
    uuid id PK
    uuid jurisdiction_id FK
    string code UK
    string name
    string payer_type "employee, employer"
    decimal statutory_rate
    decimal wage_base_cap
  }

  PAYEE_TAX_PROFILE {
    uuid id PK
    uuid payee_id FK
    uuid jurisdiction_id FK
    string filing_status "single, married_joint, head_of_household"
    int allowances_claimed
    decimal extra_withholding
    boolean is_exempt
  }

  TAX_FILING_RECORD {
    uuid id PK
    uuid jurisdiction_id FK
    date period_start
    date period_end
    string form_code "941, W2, 1099_NEC, P60"
    decimal total_tax_liability
    string status "draft, filed, accepted, remitted"
    timestamp filed_at
  }

  TAX_JURISDICTION ||--o{ TAX_CODE : levies
  PAYEE_PROFILE ||--o{ PAYEE_TAX_PROFILE : declares
  TAX_JURISDICTION ||--o{ PAYEE_TAX_PROFILE : governs
  TAX_JURISDICTION ||--o{ TAX_FILING_RECORD : requires

```

```mermaid
flowchart TD
  subgraph Utils ["Standard Utilities (Utils)"]
    CONFIGS["SYSTEM_CONFIGS (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    MONITORING_ALERTS["MONITORING_ALERTS (id)"]
  end

  subgraph Payroll ["Tax Compliance V1"]
    TAX_TABLE["TAX_CODE.tax_bracket_config_id"]
    FILING_ALERT["TAX_FILING_RECORD.deadline_alert_id"]
  end

  TAX_TABLE -->|FK -> PK| CONFIGS
  FILING_ALERT -->|FK -> PK| MONITORING_ALERTS

```

### `Court-Ordered Garnishments & Levy Priority V2`

```mermaid
erDiagram
  GARNISHMENT_ORDER {
    uuid id PK
    uuid payee_id FK
    string case_number UK
    string garnishment_type "child_support, tax_levy, student_loan, creditor"
    string issuing_agency
    decimal deduction_pct
    decimal fixed_deduction
    decimal max_disposable_income_pct
    decimal total_owed_amount
    decimal total_collected_amount
    int priority_rank
    string status "active, satisfied, suspended"
  }

  GARNISHMENT_REMITTANCE {
    uuid id PK
    uuid garnishment_order_id FK
    uuid pay_stub_id FK
    decimal amount_withheld
    string disbursement_reference
    timestamp remitted_at
  }

  PAYEE_PROFILE ||--o{ GARNISHMENT_ORDER : subject_to
  GARNISHMENT_ORDER ||--o{ GARNISHMENT_REMITTANCE : fulfilled_by
  PAY_STUB ||--o{ GARNISHMENT_REMITTANCE : deducted_on

```

```mermaid
flowchart TD
  subgraph Utils ["Standard Utilities (Utils)"]
    FILES["FILES (id)"]
  end

  subgraph Payroll ["Garnishments V2"]
    GARN_DOC["GARNISHMENT_ORDER.court_order_file_id"]
  end

  GARN_DOC -->|FK -> PK| FILES

```

## Section: Disbursements & General Ledger

### `ACH/Wire Payout Batches & Reconciliation V1`

```mermaid
erDiagram
  DISBURSEMENT_BATCH {
    uuid id PK
    uuid pay_run_id FK
    string batch_reference UK
    string rail_type "ach_nacha, sepa, wire, check_print"
    decimal total_amount
    string status "generated, transmitted, settled, partial_failure"
    timestamp transmitted_at
  }

  PAYOUT_TRANSACTION {
    uuid id PK
    uuid batch_id FK
    uuid pay_stub_id FK
    uuid payment_account_id FK
    decimal amount
    string trace_number
    string status "pending, settled, returned, reversed"
    string failure_reason
  }

  PAY_RUN ||--o{ DISBURSEMENT_BATCH : settles_via
  DISBURSEMENT_BATCH ||--o{ PAYOUT_TRANSACTION : contains
  PAY_STUB ||--o{ PAYOUT_TRANSACTION : pays
  PAYMENT_ACCOUNT ||--o{ PAYOUT_TRANSACTION : receives

```

```mermaid
flowchart TD
  subgraph Utils ["Standard Utilities (Utils)"]
    BILLING_DISB["BILLING_DISBURSEMENTS (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    INTEGRATIONS["EXTERNAL_INTEGRATIONS (id)"]
  end

  subgraph Payroll ["Disbursements V1"]
    BATCH_BILL["DISBURSEMENT_BATCH.billing_disbursement_id"]
    BATCH_BANK["DISBURSEMENT_BATCH.banking_integration_id"]
  end

  BATCH_BILL -->|FK -> PK| BILLING_DISB
  BATCH_BANK -->|FK -> PK| INTEGRATIONS

```

### `General Ledger (GL) Mapping & Journal Entries V2`

```mermaid
erDiagram
  GL_ACCOUNT {
    uuid id PK
    string account_code UK
    string account_name
    string account_type "asset, liability, expense"
  }

  COMPONENT_GL_MAPPING {
    uuid id PK
    uuid component_id FK
    uuid debit_gl_account_id FK
    uuid credit_gl_account_id FK
    string cost_center_code
  }

  PAYROLL_JOURNAL_ENTRY {
    uuid id PK
    uuid pay_run_id FK
    uuid gl_account_id FK
    string cost_center_code
    decimal debit_amount
    decimal credit_amount
    date posting_date
    boolean is_exported
  }

  PAY_COMPONENT ||--o{ COMPONENT_GL_MAPPING : maps
  GL_ACCOUNT ||--o{ COMPONENT_GL_MAPPING : debits
  GL_ACCOUNT ||--o{ COMPONENT_GL_MAPPING : credits
  PAY_RUN ||--o{ PAYROLL_JOURNAL_ENTRY : posts
  GL_ACCOUNT ||--o{ PAYROLL_JOURNAL_ENTRY : records

```

```mermaid
flowchart TD
  subgraph Ext ["Optional Extensions (Ext)"]
    INTEGRATIONS["EXTERNAL_INTEGRATIONS (id)"]
    SCHEDULES["SCHEDULES (id)"]
  end

  subgraph Payroll ["GL Integration V2"]
    GL_ERP["PAYROLL_JOURNAL_ENTRY.erp_integration_id"]
    GL_SCHED["PAYROLL_JOURNAL_ENTRY.export_schedule_id"]
  end

  GL_ERP -->|FK -> PK| INTEGRATIONS
  GL_SCHED -->|FK -> PK| SCHEDULES

```

## Section: Table Classification Summary

### `Base/Entity Tables V1`

```mermaid
flowchart TD
  subgraph Base_Entity ["Base / Entity Tables"]
    PAY_GROUP
    PAYEE_PROFILE
    PAYMENT_ACCOUNT
    PAY_COMPONENT
    PAYEE_RECURRING_ITEM
    PAY_PERIOD
    PAY_RUN
    PAY_STUB
    PAY_STUB_LINE
    PAY_INPUT_BATCH
    PAY_VARIABLE_INPUT
    RETRO_ADJUSTMENT
    TAX_JURISDICTION
    TAX_CODE
    PAYEE_TAX_PROFILE
    TAX_FILING_RECORD
    GARNISHMENT_ORDER
    GARNISHMENT_REMITTANCE
    DISBURSEMENT_BATCH
    PAYOUT_TRANSACTION
    GL_ACCOUNT
    PAYROLL_JOURNAL_ENTRY
  end

```

### `Lookup Tables V1`

```mermaid
flowchart TD
  subgraph Lookup ["Lookup Tables"]
    PAY_FREQUENCY["PAY_GROUP.pay_frequency (enum)"]
    WORKER_TYPE["PAYEE_PROFILE.worker_type (enum)"]
    PAYMENT_METHOD["PAYEE_PROFILE.payment_method (enum)"]
    COMPONENT_TYPE["PAY_COMPONENT.component_type (enum)"]
    RUN_TYPE["PAY_RUN.run_type (enum)"]
    RUN_STATUS["PAY_RUN.status (enum)"]
    FILING_STATUS["PAYEE_TAX_PROFILE.filing_status (enum)"]
    GARNISHMENT_TYPE["GARNISHMENT_ORDER.garnishment_type (enum)"]
    RAIL_TYPE["DISBURSEMENT_BATCH.rail_type (enum)"]
    GL_ACCOUNT_TYPE["GL_ACCOUNT.account_type (enum)"]
  end

```

### `Junction Tables V1`

```mermaid
flowchart TD
  subgraph Junction ["Junction / Association Tables"]
    PAYEE_RECURRING_ITEM
    PAYEE_TAX_PROFILE
    GARNISHMENT_REMITTANCE
    PAYOUT_TRANSACTION
    COMPONENT_GL_MAPPING
  end

```

## Section: Final

### `Final V1`

```mermaid
erDiagram
  PAY_GROUP ||--o{ PAYEE_PROFILE : groups
  PAYEE_PROFILE ||--o{ PAYMENT_ACCOUNT : deposits_into
  PAYEE_PROFILE ||--o{ PAYEE_RECURRING_ITEM : assigned
  PAY_COMPONENT ||--o{ PAYEE_RECURRING_ITEM : configures

  PAY_GROUP ||--o{ PAY_PERIOD : schedules
  PAY_PERIOD ||--o{ PAY_RUN : executes
  PAY_RUN ||--o{ PAY_STUB : produces
  PAYEE_PROFILE ||--o{ PAY_STUB : receives
  PAY_STUB ||--o{ PAY_STUB_LINE : itemizes
  PAY_COMPONENT ||--o{ PAY_STUB_LINE : classifies
  PAY_RUN ||--o{ PAY_INPUT_BATCH : ingests
  PAY_INPUT_BATCH ||--o{ PAY_VARIABLE_INPUT : contains
  PAY_STUB ||--o{ RETRO_ADJUSTMENT : includes

  TAX_JURISDICTION ||--o{ TAX_CODE : levies
  PAYEE_PROFILE ||--o{ PAYEE_TAX_PROFILE : declares
  TAX_JURISDICTION ||--o{ PAYEE_TAX_PROFILE : governs
  TAX_JURISDICTION ||--o{ TAX_FILING_RECORD : requires
  PAYEE_PROFILE ||--o{ GARNISHMENT_ORDER : subject_to
  GARNISHMENT_ORDER ||--o{ GARNISHMENT_REMITTANCE : fulfilled_by
  PAY_STUB ||--o{ GARNISHMENT_REMITTANCE : deducted_on

  PAY_RUN ||--o{ DISBURSEMENT_BATCH : settles_via
  DISBURSEMENT_BATCH ||--o{ PAYOUT_TRANSACTION : contains
  PAY_STUB ||--o{ PAYOUT_TRANSACTION : pays
  PAYMENT_ACCOUNT ||--o{ PAYOUT_TRANSACTION : receives
  PAY_COMPONENT ||--o{ COMPONENT_GL_MAPPING : maps
  GL_ACCOUNT ||--o{ COMPONENT_GL_MAPPING : links
  PAY_RUN ||--o{ PAYROLL_JOURNAL_ENTRY : posts
  GL_ACCOUNT ||--o{ PAYROLL_JOURNAL_ENTRY : records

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
    BILLING_DISB["BILLING_DISBURSEMENTS (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    AUDIT_LOGS["AUDIT_LOGS (id)"]
    SYSTEM_LOGS["SYSTEM_LOGS (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    SCHEDULES["SCHEDULES (id)"]
    INTEGRATIONS["EXTERNAL_INTEGRATIONS (id)"]
    LOCALES["CURRENCIES_LOCALES (code)"]
    MONITORING_ALERTS["MONITORING_ALERTS (id)"]
    DATA_POLICIES["DATA_GOVERNANCE_POLICIES (id)"]
  end

  subgraph Payroll_Core ["Payroll Domain Foreign Keys"]
    PR_USERS["PAYEE_PROFILE.user_id / PAY_RUN.approved_by"]
    PR_ORGS["PAY_GROUP.organization_id"]
    PR_CFG["TAX_CODE.tax_bracket_config_id"]
    PR_FILES["PAY_STUB.pdf_file_id / GARNISHMENT_ORDER.court_order_file_id"]
    PR_NOTIF["PAY_STUB.issued_notification_id"]
    PR_TAX["PAY_COMPONENT.category_term_id"]
    PR_BILL["DISBURSEMENT_BATCH.billing_disbursement_id"]
    PR_AUDIT["PAY_RUN.approval_audit_id"]
    PR_LOGS["PAY_INPUT_BATCH.error_log_id"]
    PR_SCHED["PAYROLL_JOURNAL_ENTRY.export_schedule_id"]
    PR_INT["PAY_INPUT_BATCH.integration_id / DISBURSEMENT_BATCH.banking_integration_id / PAYROLL_JOURNAL_ENTRY.erp_integration_id"]
    PR_LOC["PAY_GROUP.currency_code"]
    PR_MON["TAX_FILING_RECORD.deadline_alert_id"]
    PR_GOV["PAYMENT_ACCOUNT.pci_governance_policy_id"]
  end

  PR_USERS -->|FK -> PK| USERS
  PR_ORGS -->|FK -> PK| ORGANIZATIONS
  PR_CFG -->|FK -> PK| CONFIGS
  PR_FILES -->|FK -> PK| FILES
  PR_NOTIF -->|FK -> PK| NOTIFICATIONS
  PR_TAX -->|FK -> PK| TAXONOMY_TERMS
  PR_BILL -->|FK -> PK| BILLING_DISB
  PR_AUDIT -->|FK -> PK| AUDIT_LOGS
  PR_LOGS -->|FK -> PK| SYSTEM_LOGS
  PR_SCHED -->|FK -> PK| SCHEDULES
  PR_INT -->|FK -> PK| INTEGRATIONS
  PR_LOC -->|FK -> PK| LOCALES
  PR_MON -->|FK -> PK| MONITORING_ALERTS
  PR_GOV -->|FK -> PK| DATA_POLICIES

```
