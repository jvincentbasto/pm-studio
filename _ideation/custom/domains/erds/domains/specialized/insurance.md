# Insurance

## Section: Products, Quoting & Underwriting

### `Insurance Products & Rate Cards V1`

```mermaid
erDiagram
  INSURANCE_PRODUCT {
    uuid id PK
    varchar product_code UK "AUTO_COMP, TERM_LIFE_20, PROP_HOME"
    varchar line_of_business "PROPERTY_CASUALTY, LIFE, HEALTH, COMMERCIAL"
    varchar product_name
    text coverage_summary
    boolean is_active
  }

  COVERAGE_OPTION {
    uuid id PK
    uuid product_id FK
    varchar coverage_code "COLLISION, LIABILITY, DEATH_BENEFIT"
    varchar coverage_name
    decimal min_limit_amount
    decimal max_limit_amount
    decimal default_deductible
    boolean is_mandatory
  }

  INSURANCE_PRODUCT ||--|{ COVERAGE_OPTION : "offers"

```

```mermaid
flowchart TD
  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_TAX["TAXONOMY_TAG (id)"]
    Utils_CFG["RATE_TABLE_CONFIG (id)"]
  end

  subgraph Product_V1 ["Products V1"]
    INSURANCE_PRODUCT["INSURANCE_PRODUCT (id)"]
    COVERAGE_OPTION["COVERAGE_OPTION (id)"]
  end

  INSURANCE_PRODUCT -.->|categorized by LOB| Utils_TAX
  COVERAGE_OPTION -.->|actuarial pricing rules| Utils_CFG

```

### `Applications, Risk Scoring & Quotes V2`

```mermaid
erDiagram
  INSURANCE_PRODUCT {
    uuid id PK
    varchar product_code UK
  }

  UNDERWRITING_APPLICATION {
    uuid id PK
    uuid applicant_user_id FK "Ref: Fnd.USER"
    uuid organization_id FK "Ref: Fnd.ORGANIZATION"
    uuid product_id FK
    uuid assigned_underwriter_id FK "Ref: Fnd.USER"
    jsonb risk_questionnaire_answers
    int actuarial_risk_score
    varchar underwriting_decision "AUTO_APPROVED, MANUAL_REVIEW, DECLINED"
    timestamptz submitted_at
  }

  INSURED_RISK_ITEM {
    uuid id PK
    uuid application_id FK
    varchar risk_type "VEHICLE, PROPERTY, INSURED_PERSON, BUSINESS_ASSET"
    varchar identifier_value "VIN, Property Title, National ID"
    decimal declared_valuation
    jsonb risk_attributes
  }

  POLICY_QUOTE {
    uuid id PK
    uuid application_id FK
    varchar quote_number UK
    decimal calculated_annual_premium
    decimal tax_and_fees_amount
    decimal total_quote_amount
    char currency_code
    varchar status "DRAFT, ISSUED, ACCEPTED, EXPIRED"
    timestamptz valid_until
  }

  INSURANCE_PRODUCT ||--o{ UNDERWRITING_APPLICATION : "receives"
  UNDERWRITING_APPLICATION ||--|{ INSURED_RISK_ITEM : "evaluates"
  UNDERWRITING_APPLICATION ||--o{ POLICY_QUOTE : "generates"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER (id)"]
    Fnd_ORG["ORGANIZATION (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_FILE["DOCUMENT_FILE (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    Ext_INTG["ACTUARIAL_SCORING_API (id)"]
  end

  subgraph Underwriting_V2 ["Underwriting V2"]
    UNDERWRITING_APPLICATION["UNDERWRITING_APPLICATION (applicant_user_id, assigned_underwriter_id)"]
    INSURED_RISK_ITEM["INSURED_RISK_ITEM (id)"]
  end

  UNDERWRITING_APPLICATION -->|applicant_user_id -> id| Fnd_USER
  UNDERWRITING_APPLICATION -->|assigned_underwriter_id -> id| Fnd_USER
  UNDERWRITING_APPLICATION -->|organization_id -> id| Fnd_ORG
  UNDERWRITING_APPLICATION -.->|external credit/MVR check| Ext_INTG
  INSURED_RISK_ITEM -.->|inspection photos/deeds| Utils_FILE

```

## Section: Policy Administration & Endorsements

### `Active Policies & Scheduled Coverages V1`

```mermaid
erDiagram
  INSURANCE_POLICY {
    uuid id PK
    uuid quote_id FK "Ref: POLICY_QUOTE"
    uuid policyholder_user_id FK "Ref: Fnd.USER"
    uuid broker_agent_id FK "Ref: Fnd.USER"
    varchar policy_number UK
    date effective_date
    date expiration_date
    decimal annual_premium
    varchar billing_frequency "MONTHLY, QUARTERLY, SEMI_ANNUAL, ANNUAL"
    varchar status "ACTIVE, GRACE_PERIOD, LAPSED, CANCELLED, EXPIRED"
    timestamptz issued_at
  }

  POLICY_COVERAGE_SCHEDULE {
    uuid id PK
    uuid policy_id FK
    uuid coverage_option_id FK "Ref: COVERAGE_OPTION"
    decimal limit_amount
    decimal deductible_amount
    decimal allocated_premium
  }

  POLICY_BENEFICIARY {
    uuid id PK
    uuid policy_id FK
    varchar beneficiary_name
    varchar relationship
    varchar beneficiary_type "PRIMARY, CONTINGENT"
    decimal share_percentage
  }

  INSURANCE_POLICY ||--|{ POLICY_COVERAGE_SCHEDULE : "binds"
  INSURANCE_POLICY ||--o{ POLICY_BENEFICIARY : "designates"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_FILE["POLICY_CERTIFICATE_PDF (id)"]
    Utils_NOTIF["NOTIFICATION_TEMPLATE (id)"]
  end

  subgraph Policy_V1 ["Policy Admin V1"]
    INSURANCE_POLICY["INSURANCE_POLICY (policyholder_user_id, broker_agent_id)"]
  end

  INSURANCE_POLICY -->|policyholder_user_id -> id| Fnd_USER
  INSURANCE_POLICY -->|broker_agent_id -> id| Fnd_USER
  INSURANCE_POLICY -.->|generates policy jacket| Utils_FILE
  INSURANCE_POLICY -.->|renewal reminders| Utils_NOTIF

```

### `Policy Endorsements & Renewals V2`

```mermaid
erDiagram
  INSURANCE_POLICY {
    uuid id PK
    varchar policy_number UK
    decimal annual_premium
    varchar status
  }

  POLICY_ENDORSEMENT {
    uuid id PK
    uuid policy_id FK
    varchar endorsement_number UK
    varchar change_type "ADD_COVERAGE, UPDATE_RISK_ITEM, CHANGE_DEDUCTIBLE, CANCEL"
    text change_description
    decimal prorated_premium_delta
    date effective_date
    varchar status "PENDING, APPROVED, APPLIED"
  }

  INSURANCE_POLICY ||--o{ POLICY_ENDORSEMENT : "amended_by"

```

```mermaid
flowchart TD
  subgraph Ops ["Operational Tracking (Ops)"]
    Ops_AUDIT["AUDIT_LOG (id)"]
  end

  subgraph Policy_V2 ["Policy Admin V2"]
    POLICY_ENDORSEMENT["POLICY_ENDORSEMENT (id)"]
  end

  POLICY_ENDORSEMENT -.->|immutable amendment trail| Ops_AUDIT

```

## Section: Premium Billing & Agent Commissions

### `Installment Invoices & Broker Payouts V1`

```mermaid
erDiagram
  POLICY_BILLING_SCHEDULE {
    uuid id PK
    uuid policy_id FK "Ref: INSURANCE_POLICY"
    int installment_number
    date due_date
    decimal premium_due
    decimal fees_due
    decimal total_due
    varchar payment_status "SCHEDULED, INVOICED, PAID, OVERDUE"
  }

  AGENT_COMMISSION {
    uuid id PK
    uuid policy_id FK "Ref: INSURANCE_POLICY"
    uuid broker_agent_id FK "Ref: Fnd.USER"
    decimal commission_rate_pct
    decimal commission_amount
    varchar payout_status "ACCRUED, APPROVED, DISBURSED, CLAWED_BACK"
    timestamptz settled_at
  }

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_BILLING["INVOICE_PAYMENT (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    Ext_SCHED["BILLING_CRON_JOB (id)"]
  end

  subgraph Billing_V1 ["Premium Billing V1"]
    POLICY_BILLING_SCHEDULE["POLICY_BILLING_SCHEDULE (id)"]
    AGENT_COMMISSION["AGENT_COMMISSION (broker_agent_id)"]
  end

  POLICY_BILLING_SCHEDULE -.->|triggers invoice| Utils_BILLING
  POLICY_BILLING_SCHEDULE -.->|auto-debit run| Ext_SCHED
  AGENT_COMMISSION -->|broker_agent_id -> id| Fnd_USER

```

## Section: Claims Processing (FNOL & Adjudication)

### `First Notice of Loss (FNOL) & Reserves V1`

```mermaid
erDiagram
  INSURANCE_CLAIM_FNOL {
    uuid id PK
    uuid policy_id FK "Ref: INSURANCE_POLICY"
    uuid claimant_user_id FK "Ref: Fnd.USER"
    uuid assigned_adjuster_id FK "Ref: Fnd.USER"
    varchar claim_number UK
    timestamptz loss_occurred_at
    timestamptz reported_at
    varchar loss_location
    text incident_description
    decimal initial_reserve_amount
    decimal total_approved_payout
    varchar claim_status "FNOL_OPEN, INVESTIGATING, APPROVED, SETTLED, DENIED, FRAUD_FLAGGED"
  }

  CLAIM_ASSESSMENT {
    uuid id PK
    uuid claim_id FK
    uuid coverage_schedule_id FK "Ref: POLICY_COVERAGE_SCHEDULE"
    decimal claimed_amount
    decimal deductible_applied
    decimal depreciation_deducted
    decimal net_payable_amount
    text adjuster_findings
    timestamptz assessed_at
  }

  CLAIM_SETTLEMENT_PAYOUT {
    uuid id PK
    uuid claim_id FK
    varchar payee_name
    varchar payment_method "ACH, WIRE, CHECK, DIRECT_REPAIR_VENDOR"
    decimal disbursement_amount
    varchar transaction_reference
    varchar status "QUEUED, DISBURSED, CLEARED"
    timestamptz paid_at
  }

  INSURANCE_CLAIM_FNOL ||--|{ CLAIM_ASSESSMENT : "evaluated_by"
  INSURANCE_CLAIM_FNOL ||--o{ CLAIM_SETTLEMENT_PAYOUT : "disburses"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_FILE["EVIDENCE_MEDIA_FILE (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    Ops_AUDIT["AUDIT_LOG (id)"]
  end

  subgraph Claims_V1 ["Claims V1"]
    INSURANCE_CLAIM_FNOL["INSURANCE_CLAIM_FNOL (claimant_user_id, assigned_adjuster_id)"]
    CLAIM_ASSESSMENT["CLAIM_ASSESSMENT (id)"]
  end

  INSURANCE_CLAIM_FNOL -->|claimant_user_id -> id| Fnd_USER
  INSURANCE_CLAIM_FNOL -->|assigned_adjuster_id -> id| Fnd_USER
  INSURANCE_CLAIM_FNOL -.->|police reports & photos| Utils_FILE
  CLAIM_ASSESSMENT -.->|adjuster reserve audit| Ops_AUDIT

```

## Section: Reinsurance & Risk Cession

### `Treaty & Facultative Reinsurance V1`

```mermaid
erDiagram
  REINSURANCE_TREATY {
    uuid id PK
    varchar treaty_code UK
    varchar reinsurer_name "Munich Re, Swiss Re"
    varchar treaty_type "QUOTA_SHARE, EXCESS_OF_LOSS, FACULTATIVE"
    decimal retention_limit_amount
    decimal cession_percentage
    date treaty_start_date
    date treaty_end_date
  }

  POLICY_RISK_CESSION {
    uuid id PK
    uuid policy_id FK "Ref: INSURANCE_POLICY"
    uuid treaty_id FK
    decimal ceded_sum_insured
    decimal ceded_premium_amount
    decimal recoverable_claim_share_pct
  }

  REINSURANCE_TREATY ||--o{ POLICY_RISK_CESSION : "absorbs_risk"

```

```mermaid
flowchart TD
  subgraph Ext ["Optional Extensions (Ext)"]
    Ext_GOV["REGULATORY_SOLVENCY_REPORT (id)"]
  end

  subgraph Reinsurance_V1 ["Reinsurance V1"]
    POLICY_RISK_CESSION["POLICY_RISK_CESSION (id)"]
  end

  POLICY_RISK_CESSION -.->|feeds solvency margin| Ext_GOV

```

## Section: Table Classification Summary

### `Base/Entity Tables V1`

```mermaid
flowchart TD
  subgraph Base_Entity ["Base / Entity Tables"]
    UNDERWRITING_APPLICATION["UNDERWRITING_APPLICATION"]
    INSURED_RISK_ITEM["INSURED_RISK_ITEM"]
    POLICY_QUOTE["POLICY_QUOTE"]
    INSURANCE_POLICY["INSURANCE_POLICY"]
    POLICY_COVERAGE_SCHEDULE["POLICY_COVERAGE_SCHEDULE"]
    POLICY_BENEFICIARY["POLICY_BENEFICIARY"]
    POLICY_ENDORSEMENT["POLICY_ENDORSEMENT"]
    POLICY_BILLING_SCHEDULE["POLICY_BILLING_SCHEDULE"]
    AGENT_COMMISSION["AGENT_COMMISSION"]
    INSURANCE_CLAIM_FNOL["INSURANCE_CLAIM_FNOL"]
    CLAIM_ASSESSMENT["CLAIM_ASSESSMENT"]
    CLAIM_SETTLEMENT_PAYOUT["CLAIM_SETTLEMENT_PAYOUT"]
    POLICY_RISK_CESSION["POLICY_RISK_CESSION"]
  end

```

### `Lookup Tables V1`

```mermaid
flowchart TD
  subgraph Lookup ["Lookup Tables"]
    INSURANCE_PRODUCT["INSURANCE_PRODUCT"]
    COVERAGE_OPTION["COVERAGE_OPTION"]
    REINSURANCE_TREATY["REINSURANCE_TREATY"]
  end

```

### `Junction Tables V1`

```mermaid
flowchart TD
  subgraph Junction ["Junction / Association Tables"]
    POLICY_COV_JUNC["POLICY_COVERAGE_SCHEDULE (INSURANCE_POLICY <-> COVERAGE_OPTION)"]
    POLICY_CESSION_JUNC["POLICY_RISK_CESSION (INSURANCE_POLICY <-> REINSURANCE_TREATY)"]
  end

```

## Section: Final

### `Final V1`

```mermaid
erDiagram
  INSURANCE_PRODUCT ||--|{ COVERAGE_OPTION : "offers"
  INSURANCE_PRODUCT ||--o{ UNDERWRITING_APPLICATION : "receives"
  UNDERWRITING_APPLICATION ||--|{ INSURED_RISK_ITEM : "evaluates"
  UNDERWRITING_APPLICATION ||--o{ POLICY_QUOTE : "generates"
  POLICY_QUOTE ||--o| INSURANCE_POLICY : "binds_into"
  INSURANCE_POLICY ||--|{ POLICY_COVERAGE_SCHEDULE : "schedules"
  COVERAGE_OPTION ||--o{ POLICY_COVERAGE_SCHEDULE : "defines"
  INSURANCE_POLICY ||--o{ POLICY_BENEFICIARY : "designates"
  INSURANCE_POLICY ||--o{ POLICY_ENDORSEMENT : "amended_by"
  INSURANCE_POLICY ||--|{ POLICY_BILLING_SCHEDULE : "billed_via"
  INSURANCE_POLICY ||--o{ AGENT_COMMISSION : "earns"
  INSURANCE_POLICY ||--o{ INSURANCE_CLAIM_FNOL : "covers"
  INSURANCE_CLAIM_FNOL ||--|{ CLAIM_ASSESSMENT : "assessed_by"
  POLICY_COVERAGE_SCHEDULE ||--o{ CLAIM_ASSESSMENT : "governs"
  INSURANCE_CLAIM_FNOL ||--o{ CLAIM_SETTLEMENT_PAYOUT : "pays_out"
  INSURANCE_POLICY ||--o{ POLICY_RISK_CESSION : "cedes_risk"
  REINSURANCE_TREATY ||--o{ POLICY_RISK_CESSION : "underwrites"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER"]
    Fnd_ORG["ORGANIZATION"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_FILE["DOCUMENT_FILE"]
    Utils_NOTIF["NOTIFICATION_TEMPLATE"]
    Utils_TAX["TAXONOMY_TAG"]
    Utils_CFG["RATE_TABLE_CONFIG"]
    Utils_BILLING["INVOICE_PAYMENT"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    Ops_AUDIT["AUDIT_LOG"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    Ext_SCHED["BILLING_CRON_JOB"]
    Ext_INTG["ACTUARIAL_SCORING_API"]
    Ext_GOV["REGULATORY_SOLVENCY_REPORT"]
  end

  subgraph Insurance_Core ["Insurance Domain Core"]
    INSURANCE_PRODUCT["INSURANCE_PRODUCT"]
    UNDERWRITING_APPLICATION["UNDERWRITING_APPLICATION"]
    INSURED_RISK_ITEM["INSURED_RISK_ITEM"]
    INSURANCE_POLICY["INSURANCE_POLICY"]
    POLICY_ENDORSEMENT["POLICY_ENDORSEMENT"]
    POLICY_BILLING_SCHEDULE["POLICY_BILLING_SCHEDULE"]
    AGENT_COMMISSION["AGENT_COMMISSION"]
    INSURANCE_CLAIM_FNOL["INSURANCE_CLAIM_FNOL"]
    CLAIM_ASSESSMENT["CLAIM_ASSESSMENT"]
    POLICY_RISK_CESSION["POLICY_RISK_CESSION"]
  end

  INSURANCE_PRODUCT -.-> Utils_TAX
  INSURANCE_PRODUCT -.-> Utils_CFG
  UNDERWRITING_APPLICATION -->|applicant_user_id, underwriter_id| Fnd_USER
  UNDERWRITING_APPLICATION -->|organization_id| Fnd_ORG
  UNDERWRITING_APPLICATION -.-> Ext_INTG
  INSURED_RISK_ITEM -.-> Utils_FILE
  INSURANCE_POLICY -->|policyholder_id, broker_id| Fnd_USER
  INSURANCE_POLICY -.-> Utils_FILE
  INSURANCE_POLICY -.-> Utils_NOTIF
  POLICY_ENDORSEMENT -.-> Ops_AUDIT
  POLICY_BILLING_SCHEDULE -.-> Utils_BILLING
  POLICY_BILLING_SCHEDULE -.-> Ext_SCHED
  AGENT_COMMISSION -->|broker_agent_id| Fnd_USER
  INSURANCE_CLAIM_FNOL -->|claimant_id, adjuster_id| Fnd_USER
  INSURANCE_CLAIM_FNOL -.-> Utils_FILE
  CLAIM_ASSESSMENT -.-> Ops_AUDIT
  POLICY_RISK_CESSION -.-> Ext_GOV

```
