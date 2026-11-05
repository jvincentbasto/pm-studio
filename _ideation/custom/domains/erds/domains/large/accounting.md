# Accounting

## Section: General Ledger & Chart of Accounts

### `Chart of Accounts & Double-Entry Journals V1`

```mermaid
erDiagram
  LEDGER {
    uuid id PK
    string code UK
    string name
    string base_currency_code
    string accounting_standard "gaap, ifrs, cash_basis"
    boolean is_primary
  }

  ACCOUNT {
    uuid id PK
    uuid ledger_id FK
    uuid parent_account_id FK
    string account_code UK
    string name
    string account_type "asset, liability, equity, revenue, expense"
    string normal_balance "debit, credit"
    boolean is_postable
    boolean is_active
  }

  JOURNAL_ENTRY {
    uuid id PK
    uuid ledger_id FK
    string entry_number UK
    date posting_date
    string source_module "manual, ar, ap, payroll, fixed_assets"
    text memo
    string status "draft, pending_approval, posted, reversed"
    timestamp posted_at
  }

  JOURNAL_LINE {
    uuid id PK
    uuid journal_entry_id FK
    uuid account_id FK
    decimal debit_amount
    decimal credit_amount
    string currency_code
    decimal fx_rate
    decimal functional_debit
    decimal functional_credit
    string line_description
  }

  LEDGER ||--o{ ACCOUNT : structures
  ACCOUNT ||--o{ ACCOUNT : rolls_up_into
  LEDGER ||--o{ JOURNAL_ENTRY : records
  JOURNAL_ENTRY ||--o{ JOURNAL_LINE : balances
  ACCOUNT ||--o{ JOURNAL_LINE : posts_to

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    USERS["USERS (id)"]
    ORGANIZATIONS["ORGANIZATIONS (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    AUDIT_LOGS["AUDIT_LOGS (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    LOCALES["CURRENCIES_LOCALES (code)"]
  end

  subgraph Accounting ["General Ledger V1"]
    LEDGER_ORG["LEDGER.organization_id"]
    LEDGER_CURR["LEDGER.base_currency_code"]
    JE_POSTER["JOURNAL_ENTRY.posted_by"]
    JE_AUDIT["JOURNAL_ENTRY.audit_log_id"]
  end

  LEDGER_ORG -->|FK -> PK| ORGANIZATIONS
  LEDGER_CURR -->|FK -> PK| LOCALES
  JE_POSTER -->|FK -> PK| USERS
  JE_AUDIT -->|FK -> PK| AUDIT_LOGS

```

### `Fiscal Periods, Cost Centers & Multi-Currency FX V2`

```mermaid
erDiagram
  FISCAL_PERIOD {
    uuid id PK
    uuid ledger_id FK
    string period_name
    int fiscal_year
    int period_number
    date start_date
    date end_date
    string status "future, open, soft_closed, hard_closed"
  }

  COST_CENTER {
    uuid id PK
    uuid parent_cost_center_id FK
    string code UK
    string name
    boolean is_active
  }

  EXCHANGE_RATE {
    uuid id PK
    string from_currency
    string to_currency
    decimal rate
    date effective_date
    string rate_type "spot, average, closing"
  }

  LEDGER ||--o{ FISCAL_PERIOD : partitions
  FISCAL_PERIOD ||--o{ JOURNAL_ENTRY : governs
  COST_CENTER ||--o{ COST_CENTER : subdivides
  COST_CENTER ||--o{ JOURNAL_LINE : tags

```

```mermaid
flowchart TD
  subgraph Utils ["Standard Utilities (Utils)"]
    CONFIGS["SYSTEM_CONFIGS (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    INTEGRATIONS["EXTERNAL_INTEGRATIONS (id)"]
  end

  subgraph Accounting ["Periods & FX V2"]
    PERIOD_RULE["FISCAL_PERIOD.close_checklist_config_id"]
    FX_FEED["EXCHANGE_RATE.fx_provider_integration_id"]
  end

  PERIOD_RULE -->|FK -> PK| CONFIGS
  FX_FEED -->|FK -> PK| INTEGRATIONS

```

## Section: Accounts Receivable (AR) & Payable (AP)

### `Customer Invoicing & Cash Receipts (AR) V1`

```mermaid
erDiagram
  CUSTOMER_ACCOUNT {
    uuid id PK
    string customer_code UK
    string legal_name
    string tax_id
    int payment_terms_days
    decimal credit_limit
    string currency_code
  }

  AR_INVOICE {
    uuid id PK
    uuid customer_id FK
    uuid journal_entry_id FK
    string invoice_number UK
    date issue_date
    date due_date
    decimal subtotal_amount
    decimal tax_amount
    decimal total_amount
    decimal balance_due
    string status "draft, issued, partially_paid, paid, overdue, void"
  }

  AR_INVOICE_LINE {
    uuid id PK
    uuid invoice_id FK
    uuid revenue_account_id FK
    string description
    decimal quantity
    decimal unit_price
    decimal line_amount
  }

  CUSTOMER_PAYMENT {
    uuid id PK
    uuid customer_id FK
    uuid journal_entry_id FK
    string payment_reference UK
    date payment_date
    decimal amount_received
    string payment_method "ach, wire, card, check"
  }

  PAYMENT_APPLICATION {
    uuid payment_id PK, FK
    uuid invoice_id PK, FK
    decimal applied_amount
    timestamp applied_at
  }

  CUSTOMER_ACCOUNT ||--o{ AR_INVOICE : billed_via
  JOURNAL_ENTRY ||--o| AR_INVOICE : books_revenue
  AR_INVOICE ||--o{ AR_INVOICE_LINE : itemizes
  ACCOUNT ||--o{ AR_INVOICE_LINE : credits
  CUSTOMER_ACCOUNT ||--o{ CUSTOMER_PAYMENT : remits
  JOURNAL_ENTRY ||--o| CUSTOMER_PAYMENT : books_cash
  CUSTOMER_PAYMENT ||--o{ PAYMENT_APPLICATION : settles
  AR_INVOICE ||--o{ PAYMENT_APPLICATION : paid_by

```

```mermaid
flowchart TD
  subgraph Utils ["Standard Utilities (Utils)"]
    FILES["FILES (id)"]
    NOTIFICATIONS["NOTIFICATIONS (id)"]
    BILLING_INV["BILLING_INVOICES (id)"]
  end

  subgraph Accounting ["Accounts Receivable V1"]
    INV_PDF["AR_INVOICE.pdf_file_id"]
    INV_REMIND["AR_INVOICE.dunning_notification_id"]
    INV_BILL["AR_INVOICE.billing_invoice_id"]
  end

  INV_PDF -->|FK -> PK| FILES
  INV_REMIND -->|FK -> PK| NOTIFICATIONS
  INV_BILL -->|FK -> PK| BILLING_INV

```

### `Vendor Bills & Disbursement Runs (AP) V2`

```mermaid
erDiagram
  VENDOR_ACCOUNT {
    uuid id PK
    string vendor_code UK
    string legal_name
    string tax_id
    int payment_terms_days
    boolean is_1099_eligible
  }

  AP_BILL {
    uuid id PK
    uuid vendor_id FK
    uuid journal_entry_id FK
    string bill_number
    date bill_date
    date due_date
    decimal total_amount
    decimal balance_due
    string status "draft, pending_approval, approved, scheduled, paid, disputed"
  }

  AP_BILL_LINE {
    uuid id PK
    uuid bill_id FK
    uuid expense_account_id FK
    uuid cost_center_id FK
    string description
    decimal line_amount
  }

  VENDOR_PAYMENT {
    uuid id PK
    uuid vendor_id FK
    uuid journal_entry_id FK
    string disbursement_ref UK
    date payment_date
    decimal amount_paid
    string status "initiated, cleared, failed, voided"
  }

  BILL_PAYMENT_APPLICATION {
    uuid vendor_payment_id PK, FK
    uuid ap_bill_id PK, FK
    decimal applied_amount
  }

  VENDOR_ACCOUNT ||--o{ AP_BILL : issues
  JOURNAL_ENTRY ||--o| AP_BILL : books_expense
  AP_BILL ||--o{ AP_BILL_LINE : itemizes
  ACCOUNT ||--o{ AP_BILL_LINE : debits
  COST_CENTER ||--o{ AP_BILL_LINE : allocates
  VENDOR_ACCOUNT ||--o{ VENDOR_PAYMENT : paid_via
  JOURNAL_ENTRY ||--o| VENDOR_PAYMENT : books_disbursement
  VENDOR_PAYMENT ||--o{ BILL_PAYMENT_APPLICATION : clears
  AP_BILL ||--o{ BILL_PAYMENT_APPLICATION : settled_by

```

```mermaid
flowchart TD
  subgraph Utils ["Standard Utilities (Utils)"]
    FILES["FILES (id)"]
    BILLING_PAY["BILLING_PAYABLES (id)"]
  end

  subgraph Accounting ["Accounts Payable V2"]
    BILL_SCAN["AP_BILL.receipt_file_id"]
    PAY_DISB["VENDOR_PAYMENT.billing_payable_id"]
  end

  BILL_SCAN -->|FK -> PK| FILES
  PAY_DISB -->|FK -> PK| BILLING_PAY

```

## Section: Banking, Tax & Fixed Assets

### `Bank Accounts, Statement Feeds & Reconciliation V1`

```mermaid
erDiagram
  BANK_ACCOUNT {
    uuid id PK
    uuid gl_cash_account_id FK
    string bank_name
    string account_number_masked
    string currency_code
    decimal book_balance
    decimal bank_balance
  }

  BANK_STATEMENT_LINE {
    uuid id PK
    uuid bank_account_id FK
    string external_tx_id UK
    date transaction_date
    decimal amount
    string description
    string reconciliation_status "unmatched, matched, excluded"
  }

  RECONCILIATION_MATCH {
    uuid id PK
    uuid statement_line_id FK
    uuid journal_line_id FK
    string match_type "exact_auto, rule_auto, manual"
    timestamp matched_at
  }

  ACCOUNT ||--o| BANK_ACCOUNT : tracks_cash
  BANK_ACCOUNT ||--o{ BANK_STATEMENT_LINE : imports
  BANK_STATEMENT_LINE ||--o{ RECONCILIATION_MATCH : clears
  JOURNAL_LINE ||--o{ RECONCILIATION_MATCH : reconciles

```

```mermaid
flowchart TD
  subgraph Ext ["Optional Extensions (Ext)"]
    INTEGRATIONS["EXTERNAL_INTEGRATIONS (id)"]
  end

  subgraph Accounting ["Bank Reconciliation V1"]
    BANK_FEED["BANK_ACCOUNT.plaid_bank_integration_id"]
  end

  BANK_FEED -->|FK -> PK| INTEGRATIONS

```

### `Tax Rates, Fixed Assets & Depreciation Schedules V2`

```mermaid
erDiagram
  TAX_RATE {
    uuid id PK
    uuid tax_liability_account_id FK
    string tax_code UK
    string name
    decimal rate_pct
    string tax_type "sales_tax, vat, gst, withholding"
    boolean is_active
  }

  FIXED_ASSET {
    uuid id PK
    uuid asset_account_id FK
    uuid accum_depr_account_id FK
    uuid depr_expense_account_id FK
    string asset_tag UK
    string name
    date acquisition_date
    decimal purchase_cost
    decimal salvage_value
    int useful_life_months
    string depreciation_method "straight_line, declining_balance"
    string status "active, fully_depreciated, disposed"
  }

  DEPRECIATION_ENTRY {
    uuid id PK
    uuid fixed_asset_id FK
    uuid fiscal_period_id FK
    uuid journal_entry_id FK
    decimal depreciation_amount
    decimal net_book_value_after
  }

  ACCOUNT ||--o{ TAX_RATE : accrues_tax
  TAX_RATE ||--o{ AR_INVOICE_LINE : taxes
  ACCOUNT ||--o{ FIXED_ASSET : capitalizes
  FIXED_ASSET ||--o{ DEPRECIATION_ENTRY : depreciates_via
  FISCAL_PERIOD ||--o{ DEPRECIATION_ENTRY : scheduled_in
  JOURNAL_ENTRY ||--o| DEPRECIATION_ENTRY : posts_depr

```

```mermaid
flowchart TD
  subgraph Ext ["Optional Extensions (Ext)"]
    SCHEDULES["SCHEDULES (id)"]
    DATA_POLICIES["DATA_GOVERNANCE_POLICIES (id)"]
  end

  subgraph Accounting ["Tax & Fixed Assets V2"]
    DEPR_SCHED["DEPRECIATION_ENTRY.batch_schedule_id"]
    LEDGER_RET["LEDGER.statutory_retention_policy_id"]
  end

  DEPR_SCHED -->|FK -> PK| SCHEDULES
  LEDGER_RET -->|FK -> PK| DATA_POLICIES

```

## Section: Table Classification Summary

### `Base/Entity Tables V1`

```mermaid
flowchart TD
  subgraph Base_Entity ["Base / Entity Tables"]
    LEDGER
    ACCOUNT
    JOURNAL_ENTRY
    JOURNAL_LINE
    FISCAL_PERIOD
    COST_CENTER
    EXCHANGE_RATE
    CUSTOMER_ACCOUNT
    AR_INVOICE
    AR_INVOICE_LINE
    CUSTOMER_PAYMENT
    VENDOR_ACCOUNT
    AP_BILL
    AP_BILL_LINE
    VENDOR_PAYMENT
    BANK_ACCOUNT
    BANK_STATEMENT_LINE
    TAX_RATE
    FIXED_ASSET
    DEPRECIATION_ENTRY
  end

```

### `Lookup Tables V1`

```mermaid
flowchart TD
  subgraph Lookup ["Lookup Tables"]
    ACCOUNTING_STD["LEDGER.accounting_standard (enum)"]
    ACCOUNT_TYPE["ACCOUNT.account_type (enum)"]
    NORMAL_BALANCE["ACCOUNT.normal_balance (enum)"]
    JE_STATUS["JOURNAL_ENTRY.status (enum)"]
    PERIOD_STATUS["FISCAL_PERIOD.status (enum)"]
    AR_STATUS["AR_INVOICE.status (enum)"]
    AP_STATUS["AP_BILL.status (enum)"]
    RECON_STATUS["BANK_STATEMENT_LINE.reconciliation_status (enum)"]
    TAX_TYPE["TAX_RATE.tax_type (enum)"]
    DEPR_METHOD["FIXED_ASSET.depreciation_method (enum)"]
  end

```

### `Junction Tables V1`

```mermaid
flowchart TD
  subgraph Junction ["Junction / Association Tables"]
    PAYMENT_APPLICATION
    BILL_PAYMENT_APPLICATION
    RECONCILIATION_MATCH
  end

```

## Section: Final

### `Final V1`

```mermaid
erDiagram
  LEDGER ||--o{ ACCOUNT : structures
  ACCOUNT ||--o{ ACCOUNT : rolls_up_into
  LEDGER ||--o{ JOURNAL_ENTRY : records
  JOURNAL_ENTRY ||--o{ JOURNAL_LINE : balances
  ACCOUNT ||--o{ JOURNAL_LINE : posts_to
  LEDGER ||--o{ FISCAL_PERIOD : partitions
  FISCAL_PERIOD ||--o{ JOURNAL_ENTRY : governs
  COST_CENTER ||--o{ JOURNAL_LINE : tags

  CUSTOMER_ACCOUNT ||--o{ AR_INVOICE : billed_via
  JOURNAL_ENTRY ||--o| AR_INVOICE : books_revenue
  AR_INVOICE ||--o{ AR_INVOICE_LINE : itemizes
  CUSTOMER_ACCOUNT ||--o{ CUSTOMER_PAYMENT : remits
  CUSTOMER_PAYMENT ||--o{ PAYMENT_APPLICATION : settles
  AR_INVOICE ||--o{ PAYMENT_APPLICATION : paid_by

  VENDOR_ACCOUNT ||--o{ AP_BILL : issues
  JOURNAL_ENTRY ||--o| AP_BILL : books_expense
  AP_BILL ||--o{ AP_BILL_LINE : itemizes
  VENDOR_ACCOUNT ||--o{ VENDOR_PAYMENT : paid_via
  VENDOR_PAYMENT ||--o{ BILL_PAYMENT_APPLICATION : clears
  AP_BILL ||--o{ BILL_PAYMENT_APPLICATION : settled_by

  ACCOUNT ||--o| BANK_ACCOUNT : tracks_cash
  BANK_ACCOUNT ||--o{ BANK_STATEMENT_LINE : imports
  BANK_STATEMENT_LINE ||--o{ RECONCILIATION_MATCH : clears
  JOURNAL_LINE ||--o{ RECONCILIATION_MATCH : reconciles
  ACCOUNT ||--o{ TAX_RATE : accrues_tax
  TAX_RATE ||--o{ AR_INVOICE_LINE : taxes
  ACCOUNT ||--o{ FIXED_ASSET : capitalizes
  FIXED_ASSET ||--o{ DEPRECIATION_ENTRY : depreciates_via
  FISCAL_PERIOD ||--o{ DEPRECIATION_ENTRY : scheduled_in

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
    BILLING_INV["BILLING_INVOICES (id)"]
    BILLING_PAY["BILLING_PAYABLES (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    AUDIT_LOGS["AUDIT_LOGS (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    SCHEDULES["SCHEDULES (id)"]
    INTEGRATIONS["EXTERNAL_INTEGRATIONS (id)"]
    LOCALES["CURRENCIES_LOCALES (code)"]
    DATA_POLICIES["DATA_GOVERNANCE_POLICIES (id)"]
  end

  subgraph Accounting_Core ["Accounting Domain Foreign Keys"]
    ACC_USERS["JOURNAL_ENTRY.posted_by"]
    ACC_ORGS["LEDGER.organization_id"]
    ACC_CFG["FISCAL_PERIOD.close_checklist_config_id"]
    ACC_FILES["AR_INVOICE.pdf_file_id / AP_BILL.receipt_file_id"]
    ACC_NOTIF["AR_INVOICE.dunning_notification_id"]
    ACC_BINV["AR_INVOICE.billing_invoice_id"]
    ACC_BPAY["VENDOR_PAYMENT.billing_payable_id"]
    ACC_AUDIT["JOURNAL_ENTRY.audit_log_id"]
    ACC_SCHED["DEPRECIATION_ENTRY.batch_schedule_id"]
    ACC_INT["EXCHANGE_RATE.fx_provider_integration_id / BANK_ACCOUNT.plaid_bank_integration_id"]
    ACC_LOC["LEDGER.base_currency_code"]
    ACC_GOV["LEDGER.statutory_retention_policy_id"]
  end

  ACC_USERS -->|FK -> PK| USERS
  ACC_ORGS -->|FK -> PK| ORGANIZATIONS
  ACC_CFG -->|FK -> PK| CONFIGS
  ACC_FILES -->|FK -> PK| FILES
  ACC_NOTIF -->|FK -> PK| NOTIFICATIONS
  ACC_BINV -->|FK -> PK| BILLING_INV
  ACC_BPAY -->|FK -> PK| BILLING_PAY
  ACC_AUDIT -->|FK -> PK| AUDIT_LOGS
  ACC_SCHED -->|FK -> PK| SCHEDULES
  ACC_INT -->|FK -> PK| INTEGRATIONS
  ACC_LOC -->|FK -> PK| LOCALES
  ACC_GOV -->|FK -> PK| DATA_POLICIES

```
