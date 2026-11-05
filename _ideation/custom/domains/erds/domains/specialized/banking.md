# Banking

## Section: Retail Core & Deposits

### `Deposit Accounts & Cards V1`

```mermaid
erDiagram
  ACCOUNT_TYPE {
    uuid id PK
    varchar code UK "CHECKING, SAVINGS, CD"
    varchar name
    decimal min_opening_deposit
    decimal interest_rate_apy
  }

  BANK_ACCOUNT {
    uuid id PK
    uuid user_id FK "Ref: Fnd.USER"
    uuid organization_id FK "Ref: Fnd.ORGANIZATION"
    uuid account_type_id FK
    varchar account_number UK
    varchar routing_number
    char currency_code "ISO 4217"
    decimal current_balance
    decimal available_balance
    varchar status "ACTIVE, FROZEN, CLOSED"
    timestamptz opened_at
  }

  CARD {
    uuid id PK
    uuid bank_account_id FK
    varchar card_number_hash UK
    char last_four
    varchar card_type "DEBIT, VIRTUAL"
    varchar network "VISA, MASTERCARD"
    date expiry_date
    varchar status "ACTIVE, LOCKED, EXPIRED"
  }

  ACCOUNT_TYPE ||--o{ BANK_ACCOUNT : "classifies"
  BANK_ACCOUNT ||--o{ CARD : "issues"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER (id)"]
    Fnd_ORG["ORGANIZATION (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_NOTIF["NOTIFICATION_TEMPLATE (id)"]
  end

  subgraph Banking_V1 ["Retail Core V1"]
    BANK_ACCOUNT["BANK_ACCOUNT (user_id, organization_id)"]
    CARD["CARD (bank_account_id)"]
  end

  BANK_ACCOUNT -->|user_id -> id| Fnd_USER
  BANK_ACCOUNT -->|organization_id -> id| Fnd_ORG
  CARD -.->|triggers alerts| Utils_NOTIF

```

### `Joint Ownership & Beneficiaries V2`

```mermaid
erDiagram
  BANK_ACCOUNT {
    uuid id PK
    varchar account_number UK
    decimal current_balance
    varchar status
  }

  ACCOUNT_HOLDER {
    uuid id PK
    uuid bank_account_id FK
    uuid user_id FK "Ref: Fnd.USER"
    varchar ownership_role "PRIMARY, JOINT_OWNER, AUTHORIZED_USER"
    decimal ownership_percentage
    timestamptz added_at
  }

  BENEFICIARY {
    uuid id PK
    uuid bank_account_id FK
    varchar full_name
    varchar relationship
    varchar tax_id_encrypted
    decimal allocation_percentage
  }

  BANK_ACCOUNT ||--o{ ACCOUNT_HOLDER : "owned_by"
  BANK_ACCOUNT ||--o{ BENEFICIARY : "designates"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER (id)"]
    Fnd_AUTHZ["ROLE_PERMISSION (id)"]
  end

  subgraph Banking_V2 ["Retail Core V2"]
    ACCOUNT_HOLDER["ACCOUNT_HOLDER (user_id)"]
  end

  ACCOUNT_HOLDER -->|user_id -> id| Fnd_USER
  ACCOUNT_HOLDER -.->|enforces access| Fnd_AUTHZ

```

## Section: Double-Entry Ledger & Payments

### `Immutable General Ledger V1`

```mermaid
erDiagram
  LEDGER_TRANSACTION {
    uuid id PK
    varchar reference_code UK
    varchar transaction_type "TRANSFER, ACH, WIRE, FEE, INTEREST"
    varchar description
    varchar status "PENDING, POSTED, FAILED, REVERSED"
    timestamptz initiated_at
    timestamptz posted_at
  }

  LEDGER_ENTRY {
    uuid id PK
    uuid transaction_id FK
    uuid bank_account_id FK "Ref: BANK_ACCOUNT"
    varchar direction "DEBIT, CREDIT"
    decimal amount
    decimal running_balance
    timestamptz created_at
  }

  LEDGER_TRANSACTION ||--|{ LEDGER_ENTRY : "balances_via"

```

```mermaid
flowchart TD
  subgraph Ops ["Operational Tracking (Ops)"]
    Ops_AUDIT["AUDIT_LOG (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_BILLING["FEE_SCHEDULE (id)"]
  end

  subgraph Ledger_V1 ["Ledger V1"]
    LEDGER_TRANSACTION["LEDGER_TRANSACTION (id)"]
    LEDGER_ENTRY["LEDGER_ENTRY (transaction_id)"]
  end

  LEDGER_TRANSACTION -.->|immutable trail| Ops_AUDIT
  LEDGER_TRANSACTION -.->|applies fees| Utils_BILLING

```

### `Payment Rails & Clearing V2`

```mermaid
erDiagram
  EXTERNAL_COUNTERPARTY {
    uuid id PK
    uuid user_id FK "Ref: Fnd.USER"
    varchar beneficiary_name
    varchar routing_number
    varchar account_number_encrypted
    varchar rail_type "ACH, FEDWIRE, SWIFT, SEPA"
    varchar swift_bic
  }

  PAYMENT_ORDER {
    uuid id PK
    uuid source_account_id FK "Ref: BANK_ACCOUNT"
    uuid counterparty_id FK
    uuid ledger_transaction_id FK "Ref: LEDGER_TRANSACTION"
    decimal amount
    char currency_code
    varchar rail_type
    varchar clearing_network_ref
    varchar settlement_status "QUEUED, CLEARING, SETTLED, RETURNED"
    timestamptz scheduled_for
  }

  EXTERNAL_COUNTERPARTY ||--o{ PAYMENT_ORDER : "receives"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    Ext_SCHED["SCHEDULED_JOB (id)"]
    Ext_INTG["INTEGRATION_WEBHOOK (id)"]
  end

  subgraph Payments_V2 ["Payments V2"]
    EXTERNAL_COUNTERPARTY["EXTERNAL_COUNTERPARTY (user_id)"]
    PAYMENT_ORDER["PAYMENT_ORDER (scheduled_for)"]
  end

  EXTERNAL_COUNTERPARTY -->|user_id -> id| Fnd_USER
  PAYMENT_ORDER -.->|executes via| Ext_SCHED
  PAYMENT_ORDER -.->|gateway sync| Ext_INTG

```

## Section: Lending & Credit Underwriting

### `Loan Origination & Amortization V1`

```mermaid
erDiagram
  LOAN_PRODUCT {
    uuid id PK
    varchar code UK "PERSONAL, AUTO, MORTGAGE, HELOC"
    varchar name
    decimal base_interest_rate
    int max_term_months
  }

  LOAN_APPLICATION {
    uuid id PK
    uuid applicant_user_id FK "Ref: Fnd.USER"
    uuid loan_product_id FK
    decimal requested_amount
    int requested_term_months
    int credit_score_snapshot
    decimal debt_to_income_ratio
    varchar decision_status "DRAFT, UNDERWRITING, APPROVED, REJECTED"
    timestamptz submitted_at
  }

  LOAN_ACCOUNT {
    uuid id PK
    uuid application_id FK
    uuid disbursement_account_id FK "Ref: BANK_ACCOUNT"
    decimal principal_amount
    decimal interest_rate
    decimal remaining_principal
    int term_months
    date maturity_date
    varchar status "ACTIVE, DELINQUENT, PAID_OFF, DEFAULT"
  }

  AMORTIZATION_SCHEDULE {
    uuid id PK
    uuid loan_account_id FK
    int installment_number
    date due_date
    decimal principal_due
    decimal interest_due
    decimal total_payment_due
    varchar payment_status "UPCOMING, PAID, LATE"
  }

  LOAN_PRODUCT ||--o{ LOAN_APPLICATION : "defines"
  LOAN_APPLICATION ||--o| LOAN_ACCOUNT : "originates"
  LOAN_ACCOUNT ||--|{ AMORTIZATION_SCHEDULE : "structured_by"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_FILE["DOCUMENT_FILE (id)"]
  end

  subgraph Lending_V1 ["Lending V1"]
    LOAN_APPLICATION["LOAN_APPLICATION (applicant_user_id)"]
  end

  LOAN_APPLICATION -->|applicant_user_id -> id| Fnd_USER
  LOAN_APPLICATION -.->|attaches income proof| Utils_FILE

```

### `Collateral & Escrow Management V2`

```mermaid
erDiagram
  LOAN_ACCOUNT {
    uuid id PK
    decimal principal_amount
    varchar status
  }

  COLLATERAL_ASSET {
    uuid id PK
    uuid loan_account_id FK
    varchar asset_type "REAL_ESTATE, VEHICLE, SECURITIES"
    varchar valuation_identifier
    decimal appraised_value
    date appraisal_date
    varchar lien_position "FIRST, SECOND"
  }

  ESCROW_ACCOUNT {
    uuid id PK
    uuid loan_account_id FK
    decimal current_escrow_balance
    decimal monthly_tax_allocation
    decimal monthly_insurance_allocation
  }

  LOAN_ACCOUNT ||--o{ COLLATERAL_ASSET : "secured_by"
  LOAN_ACCOUNT ||--o| ESCROW_ACCOUNT : "maintains"

```

```mermaid
flowchart TD
  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_FILE["DOCUMENT_FILE (id)"]
    Utils_TAX["TAXONOMY_TAG (id)"]
  end

  subgraph Lending_V2 ["Lending V2"]
    COLLATERAL_ASSET["COLLATERAL_ASSET (id)"]
  end

  COLLATERAL_ASSET -.->|deed / title docs| Utils_FILE
  COLLATERAL_ASSET -.->|asset classification| Utils_TAX

```

## Section: Regulatory Compliance & Risk (AML/KYC)

### `KYC Verification & Sanctions Screening V1`

```mermaid
erDiagram
  KYC_PROFILE {
    uuid id PK
    uuid user_id FK "Ref: Fnd.USER"
    varchar verification_tier "TIER_1_BASIC, TIER_2_ENHANCED"
    varchar tax_id_type "SSN, EIN, TIN"
    varchar tax_id_hash
    varchar risk_rating "LOW, MEDIUM, HIGH"
    varchar kyc_status "PENDING, VERIFIED, EXPIRED, REJECTED"
    timestamptz verified_at
  }

  SANCTIONS_SCREENING_HIT {
    uuid id PK
    uuid kyc_profile_id FK
    varchar watchlist_source "OFAC, EU_SANCTIONS, PEP"
    decimal match_confidence_score
    varchar resolution_status "OPEN, FALSE_POSITIVE, CONFIRMED_MATCH"
    uuid reviewed_by_user_id FK "Ref: Fnd.USER"
    timestamptz screened_at
  }

  KYC_PROFILE ||--o{ SANCTIONS_SCREENING_HIT : "flags"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER (id)"]
    Fnd_SEC["SECURITY_POLICY (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    Ext_GOV["DATA_RETENTION_POLICY (id)"]
  end

  subgraph Compliance_V1 ["Compliance V1"]
    KYC_PROFILE["KYC_PROFILE (user_id)"]
    SANCTIONS_SCREENING_HIT["SANCTIONS_SCREENING_HIT (reviewed_by_user_id)"]
  end

  KYC_PROFILE -->|user_id -> id| Fnd_USER
  SANCTIONS_SCREENING_HIT -->|reviewed_by_user_id -> id| Fnd_USER
  KYC_PROFILE -.->|PII encryption| Fnd_SEC
  KYC_PROFILE -.->|7-yr retention| Ext_GOV

```

### `Transaction Monitoring & SAR Reporting V2`

```mermaid
erDiagram
  AML_ALERT {
    uuid id PK
    uuid bank_account_id FK "Ref: BANK_ACCOUNT"
    uuid ledger_transaction_id FK "Ref: LEDGER_TRANSACTION"
    varchar rule_triggered "STRUCTURING, VELOCITY_SPIKE, HIGH_RISK_GEO"
    varchar severity "LOW, MEDIUM, HIGH, CRITICAL"
    varchar status "NEW, INVESTIGATING, DISMISSED, ESCALATED"
    timestamptz triggered_at
  }

  SUSPICIOUS_ACTIVITY_REPORT {
    uuid id PK
    uuid aml_alert_id FK
    uuid compliance_officer_id FK "Ref: Fnd.USER"
    varchar fincen_bsa_id
    text narrative_summary
    varchar filing_status "DRAFT, FILED, ACKNOWLEDGED"
    timestamptz filed_at
  }

  AML_ALERT ||--o| SUSPICIOUS_ACTIVITY_REPORT : "escalates_to"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    Ops_AUDIT["AUDIT_LOG (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    Ext_MON["SYSTEM_ALERT (id)"]
  end

  subgraph Compliance_V2 ["Compliance V2"]
    SUSPICIOUS_ACTIVITY_REPORT["SUSPICIOUS_ACTIVITY_REPORT (compliance_officer_id)"]
    AML_ALERT["AML_ALERT (id)"]
  end

  SUSPICIOUS_ACTIVITY_REPORT -->|compliance_officer_id -> id| Fnd_USER
  AML_ALERT -.->|real-time ops feed| Ext_MON
  SUSPICIOUS_ACTIVITY_REPORT -.->|immutable log| Ops_AUDIT

```

## Section: Treasury & Multi-Currency FX

### `FX Rates & Currency Conversion V1`

```mermaid
erDiagram
  FX_RATE_QUOTE {
    uuid id PK
    char base_currency "USD"
    char quote_currency "EUR"
    decimal mid_market_rate
    decimal buy_spread_rate
    decimal sell_spread_rate
    timestamptz valid_from
    timestamptz valid_until
  }

  FX_CONVERSION_ORDER {
    uuid id PK
    uuid source_account_id FK "Ref: BANK_ACCOUNT"
    uuid target_account_id FK "Ref: BANK_ACCOUNT"
    uuid fx_rate_quote_id FK
    decimal source_amount
    decimal target_amount
    decimal executed_rate
    timestamptz executed_at
  }

  FX_RATE_QUOTE ||--o{ FX_CONVERSION_ORDER : "prices"

```

```mermaid
flowchart TD
  subgraph Ext ["Optional Extensions (Ext)"]
    Ext_INTG["FX_FEED_PROVIDER (id)"]
  end

  subgraph Treasury_V1 ["Treasury V1"]
    FX_RATE_QUOTE["FX_RATE_QUOTE (id)"]
  end

  FX_RATE_QUOTE -.->|ingests rates| Ext_INTG

```

## Section: Table Classification Summary

### `Base/Entity Tables V1`

```mermaid
flowchart TD
  subgraph Base_Entity ["Base / Entity Tables"]
    BANK_ACCOUNT["BANK_ACCOUNT"]
    CARD["CARD"]
    BENEFICIARY["BENEFICIARY"]
    LEDGER_TRANSACTION["LEDGER_TRANSACTION"]
    LEDGER_ENTRY["LEDGER_ENTRY"]
    EXTERNAL_COUNTERPARTY["EXTERNAL_COUNTERPARTY"]
    PAYMENT_ORDER["PAYMENT_ORDER"]
    LOAN_APPLICATION["LOAN_APPLICATION"]
    LOAN_ACCOUNT["LOAN_ACCOUNT"]
    AMORTIZATION_SCHEDULE["AMORTIZATION_SCHEDULE"]
    COLLATERAL_ASSET["COLLATERAL_ASSET"]
    ESCROW_ACCOUNT["ESCROW_ACCOUNT"]
    KYC_PROFILE["KYC_PROFILE"]
    SANCTIONS_SCREENING_HIT["SANCTIONS_SCREENING_HIT"]
    AML_ALERT["AML_ALERT"]
    SUSPICIOUS_ACTIVITY_REPORT["SUSPICIOUS_ACTIVITY_REPORT"]
    FX_CONVERSION_ORDER["FX_CONVERSION_ORDER"]
  end

```

### `Lookup Tables V1`

```mermaid
flowchart TD
  subgraph Lookup ["Lookup Tables"]
    ACCOUNT_TYPE["ACCOUNT_TYPE"]
    LOAN_PRODUCT["LOAN_PRODUCT"]
    FX_RATE_QUOTE["FX_RATE_QUOTE"]
  end

```

### `Junction Tables V1`

```mermaid
flowchart TD
  subgraph Junction ["Junction / Association Tables"]
    ACCOUNT_HOLDER["ACCOUNT_HOLDER (BANK_ACCOUNT <-> Fnd.USER)"]
  end

```

## Section: Final

### `Final V1`

```mermaid
erDiagram
  ACCOUNT_TYPE ||--o{ BANK_ACCOUNT : "classifies"
  BANK_ACCOUNT ||--o{ CARD : "issues"
  BANK_ACCOUNT ||--o{ ACCOUNT_HOLDER : "owned_by"
  BANK_ACCOUNT ||--o{ BENEFICIARY : "designates"
  BANK_ACCOUNT ||--o{ LEDGER_ENTRY : "records"
  LEDGER_TRANSACTION ||--|{ LEDGER_ENTRY : "balances_via"
  BANK_ACCOUNT ||--o{ PAYMENT_ORDER : "funds"
  EXTERNAL_COUNTERPARTY ||--o{ PAYMENT_ORDER : "receives"
  LEDGER_TRANSACTION ||--o| PAYMENT_ORDER : "settles"
  LOAN_PRODUCT ||--o{ LOAN_APPLICATION : "defines"
  LOAN_APPLICATION ||--o| LOAN_ACCOUNT : "originates"
  BANK_ACCOUNT ||--o{ LOAN_ACCOUNT : "disburses_to"
  LOAN_ACCOUNT ||--|{ AMORTIZATION_SCHEDULE : "structured_by"
  LOAN_ACCOUNT ||--o{ COLLATERAL_ASSET : "secured_by"
  LOAN_ACCOUNT ||--o| ESCROW_ACCOUNT : "maintains"
  KYC_PROFILE ||--o{ SANCTIONS_SCREENING_HIT : "flags"
  BANK_ACCOUNT ||--o{ AML_ALERT : "monitored_for"
  LEDGER_TRANSACTION ||--o{ AML_ALERT : "triggers"
  AML_ALERT ||--o| SUSPICIOUS_ACTIVITY_REPORT : "escalates_to"
  BANK_ACCOUNT ||--o{ FX_CONVERSION_ORDER : "converts_from_to"
  FX_RATE_QUOTE ||--o{ FX_CONVERSION_ORDER : "prices"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER"]
    Fnd_ORG["ORGANIZATION"]
    Fnd_AUTHZ["ROLE_PERMISSION"]
    Fnd_SEC["SECURITY_POLICY"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_FILE["DOCUMENT_FILE"]
    Utils_NOTIF["NOTIFICATION_TEMPLATE"]
    Utils_TAX["TAXONOMY_TAG"]
    Utils_BILLING["FEE_SCHEDULE"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    Ops_AUDIT["AUDIT_LOG"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    Ext_SCHED["SCHEDULED_JOB"]
    Ext_INTG["INTEGRATION_WEBHOOK"]
    Ext_MON["SYSTEM_ALERT"]
    Ext_GOV["DATA_RETENTION_POLICY"]
  end

  subgraph Banking_Core ["Banking Domain Core"]
    BANK_ACCOUNT["BANK_ACCOUNT"]
    ACCOUNT_HOLDER["ACCOUNT_HOLDER"]
    LEDGER_TRANSACTION["LEDGER_TRANSACTION"]
    PAYMENT_ORDER["PAYMENT_ORDER"]
    LOAN_APPLICATION["LOAN_APPLICATION"]
    COLLATERAL_ASSET["COLLATERAL_ASSET"]
    KYC_PROFILE["KYC_PROFILE"]
    AML_ALERT["AML_ALERT"]
    SAR["SUSPICIOUS_ACTIVITY_REPORT"]
  end

  BANK_ACCOUNT -->|user_id, organization_id| Fnd_USER
  BANK_ACCOUNT -->|organization_id| Fnd_ORG
  ACCOUNT_HOLDER -->|user_id| Fnd_USER
  ACCOUNT_HOLDER -.-> Fnd_AUTHZ
  KYC_PROFILE -->|user_id| Fnd_USER
  KYC_PROFILE -.-> Fnd_SEC
  KYC_PROFILE -.-> Ext_GOV
  LOAN_APPLICATION -->|applicant_user_id| Fnd_USER
  LOAN_APPLICATION -.-> Utils_FILE
  COLLATERAL_ASSET -.-> Utils_FILE
  COLLATERAL_ASSET -.-> Utils_TAX
  LEDGER_TRANSACTION -.-> Ops_AUDIT
  LEDGER_TRANSACTION -.-> Utils_BILLING
  PAYMENT_ORDER -.-> Ext_SCHED
  PAYMENT_ORDER -.-> Ext_INTG
  AML_ALERT -.-> Ext_MON
  SAR -.-> Ops_AUDIT

```
