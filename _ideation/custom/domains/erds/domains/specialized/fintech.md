# Fintech

## Section: Digital Wallets & P2P Transfers

### `Multi-Currency E-Wallets V1`

```mermaid
erDiagram
  WALLET {
    uuid id PK
    uuid user_id FK "Ref: Fnd.USER"
    uuid organization_id FK "Ref: Fnd.ORGANIZATION"
    varchar wallet_handle UK "@username"
    char currency_code "USD, PHP, EUR, USDC"
    decimal available_balance
    decimal pending_balance
    varchar status "ACTIVE, SUSPENDED, FROZEN"
    timestamptz created_at
  }

  FUNDING_SOURCE {
    uuid id PK
    uuid user_id FK "Ref: Fnd.USER"
    varchar source_type "LINKED_BANK, DEBIT_CARD, APPLE_PAY, E_WALLET"
    varchar provider_token UK
    varchar institution_name
    char last_four
    boolean is_verified
    varchar status "ACTIVE, EXPIRED, REVOKED"
  }

  WALLET_TRANSACTION {
    uuid id PK
    uuid source_wallet_id FK "Nullable"
    uuid destination_wallet_id FK "Nullable"
    uuid funding_source_id FK "Nullable"
    varchar transaction_type "TOP_UP, P2P_SEND, WITHDRAWAL, QR_PAY"
    decimal gross_amount
    decimal fee_amount
    decimal net_amount
    char currency_code
    varchar idempotency_key UK
    varchar status "INITIATED, PROCESSING, COMPLETED, FAILED"
    timestamptz created_at
  }

  WALLET ||--o{ WALLET_TRANSACTION : "sends_or_receives"
  FUNDING_SOURCE ||--o{ WALLET_TRANSACTION : "funds_or_settles"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER (id)"]
    Fnd_ORG["ORGANIZATION (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_NOTIF["NOTIFICATION_TEMPLATE (id)"]
    Utils_BILLING["FEE_SCHEDULE (id)"]
  end

  subgraph Wallet_V1 ["Digital Wallets V1"]
    WALLET["WALLET (user_id, organization_id)"]
    FUNDING_SOURCE["FUNDING_SOURCE (user_id)"]
    WALLET_TRANSACTION["WALLET_TRANSACTION (id)"]
  end

  WALLET -->|user_id -> id| Fnd_USER
  WALLET -->|organization_id -> id| Fnd_ORG
  FUNDING_SOURCE -->|user_id -> id| Fnd_USER
  WALLET_TRANSACTION -.->|calculates fee| Utils_BILLING
  WALLET_TRANSACTION -.->|push receipt| Utils_NOTIF

```

### `Split Bills & Payment Links V2`

```mermaid
erDiagram
  PAYMENT_LINK {
    uuid id PK
    uuid creator_wallet_id FK "Ref: WALLET"
    varchar slug UK
    varchar title
    decimal requested_amount
    char currency_code
    boolean is_reusable
    varchar status "ACTIVE, PAID, EXPIRED"
    timestamptz expires_at
  }

  SPLIT_BILL_GROUP {
    uuid id PK
    uuid host_user_id FK "Ref: Fnd.USER"
    varchar group_name
    decimal total_amount
    char currency_code
    varchar split_method "EQUAL, EXACT_AMOUNTS, PERCENTAGE"
    varchar status "OPEN, PARTIALLY_SETTLED, SETTLED"
  }

  SPLIT_PARTICIPANT {
    uuid id PK
    uuid split_bill_group_id FK
    uuid participant_user_id FK "Ref: Fnd.USER"
    uuid wallet_transaction_id FK "Ref: WALLET_TRANSACTION"
    decimal owed_amount
    varchar settlement_status "PENDING, PAID, DECLINED"
  }

  SPLIT_BILL_GROUP ||--|{ SPLIT_PARTICIPANT : "divides_among"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    Ops_ENG["ENGAGEMENT_EVENT (id)"]
  end

  subgraph Wallet_V2 ["Digital Wallets V2"]
    SPLIT_BILL_GROUP["SPLIT_BILL_GROUP (host_user_id)"]
    SPLIT_PARTICIPANT["SPLIT_PARTICIPANT (participant_user_id)"]
    PAYMENT_LINK["PAYMENT_LINK (id)"]
  end

  SPLIT_BILL_GROUP -->|host_user_id -> id| Fnd_USER
  SPLIT_PARTICIPANT -->|participant_user_id -> id| Fnd_USER
  PAYMENT_LINK -.->|tracks link clicks| Ops_ENG

```

## Section: Banking-as-a-Service (BaaS) & Virtual Accounts

### `Sponsor Bank Ledger & Virtual IBANs V1`

```mermaid
erDiagram
  SPONSOR_BANK_PARTNER {
    uuid id PK
    varchar bank_name
    varchar bic_swift UK
    varchar routing_code
    varchar fbo_master_account_ref
    varchar country_code
    boolean is_active
  }

  VIRTUAL_ACCOUNT {
    uuid id PK
    uuid wallet_id FK "Ref: WALLET"
    uuid sponsor_bank_id FK
    varchar virtual_account_number UK
    varchar virtual_iban UK
    varchar routing_number
    varchar rail_capabilities "ACH, WIRE, SEPA_INSTANT, INSTAPAY"
    varchar status "PROVISIONED, ACTIVE, CLOSED"
  }

  INBOUND_CLEARING_EVENT {
    uuid id PK
    uuid virtual_account_id FK
    varchar network_trace_id UK
    varchar sender_name
    varchar sender_account_masked
    decimal amount
    char currency_code
    varchar clearing_status "RECEIVED, MATCHED, CREDITED, RETURNED"
    timestamptz settled_at
  }

  SPONSOR_BANK_PARTNER ||--o{ VIRTUAL_ACCOUNT : "sponsors"
  VIRTUAL_ACCOUNT ||--o{ INBOUND_CLEARING_EVENT : "receives"

```

```mermaid
flowchart TD
  subgraph Ext ["Optional Extensions (Ext)"]
    Ext_INTG["BAAS_WEBHOOK_ENDPOINT (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    Ops_AUDIT["AUDIT_LOG (id)"]
  end

  subgraph BaaS_V1 ["BaaS V1"]
    VIRTUAL_ACCOUNT["VIRTUAL_ACCOUNT (id)"]
    INBOUND_CLEARING_EVENT["INBOUND_CLEARING_EVENT (id)"]
  end

  VIRTUAL_ACCOUNT -.->|provisions via API| Ext_INTG
  INBOUND_CLEARING_EVENT -.->|reconciliation log| Ops_AUDIT

```

## Section: Programmable Card Issuing & Controls

### `Virtual Cards & JIT Authorization V1`

```mermaid
erDiagram
  ISSUED_CARD {
    uuid id PK
    uuid wallet_id FK "Ref: WALLET"
    uuid cardholder_user_id FK "Ref: Fnd.USER"
    varchar issuer_card_token UK
    char last_four
    varchar form_factor "VIRTUAL, SINGLE_USE, PHYSICAL"
    varchar status "ACTIVE, PAUSED, TERMINATED"
    timestamptz expires_at
  }

  SPEND_CONTROL_RULE {
    uuid id PK
    uuid issued_card_id FK
    decimal spend_limit_amount
    varchar reset_interval "PER_TRANSACTION, DAILY, MONTHLY, LIFETIME"
    varchar allowed_mcc_list "JSON array of Merchant Category Codes"
    varchar blocked_countries "JSON array"
    boolean is_active
  }

  CARD_AUTH_WEBHOOK {
    uuid id PK
    uuid issued_card_id FK
    varchar network_auth_id UK
    varchar merchant_name
    varchar merchant_category_code
    decimal auth_amount
    char billing_currency
    varchar decision "APPROVED, DECLINED"
    varchar decline_reason "INSUFFICIENT_FUNDS, MCC_BLOCKED, LIMIT_EXCEEDED"
    int latency_ms
    timestamptz processed_at
  }

  ISSUED_CARD ||--o{ SPEND_CONTROL_RULE : "governed_by"
  ISSUED_CARD ||--o{ CARD_AUTH_WEBHOOK : "authorizes"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    Ext_MON["LATENCY_METRIC (id)"]
  end

  subgraph Cards_V1 ["Card Issuing V1"]
    ISSUED_CARD["ISSUED_CARD (cardholder_user_id)"]
    CARD_AUTH_WEBHOOK["CARD_AUTH_WEBHOOK (id)"]
  end

  ISSUED_CARD -->|cardholder_user_id -> id| Fnd_USER
  CARD_AUTH_WEBHOOK -.->|tracks sub-100ms SLA| Ext_MON

```

## Section: Open Banking & Account Aggregation

### `Consent Links & Transaction Enrichment V1`

```mermaid
erDiagram
  OPEN_BANKING_CONSENT {
    uuid id PK
    uuid user_id FK "Ref: Fnd.USER"
    varchar aggregator_provider "PLAID, TINK, BRANKAS, TRUELAYER"
    varchar access_token_encrypted
    varchar institution_id
    varchar granted_scopes "ACCOUNTS, TRANSACTIONS, IDENTITY"
    varchar consent_status "ACTIVE, REAUTH_REQUIRED, REVOKED"
    timestamptz expires_at
  }

  AGGREGATED_EXTERNAL_ACCOUNT {
    uuid id PK
    uuid consent_id FK
    varchar external_account_id UK
    varchar account_name
    varchar account_subtype "CHECKING, CREDIT_CARD, BROKERAGE"
    decimal current_balance
    char currency_code
    timestamptz last_synced_at
  }

  ENRICHED_FEED_TRANSACTION {
    uuid id PK
    uuid external_account_id FK
    uuid taxonomy_category_id FK "Ref: Utils.TAXONOMY_TAG"
    varchar raw_merchant_description
    varchar clean_merchant_name
    varchar merchant_logo_url
    decimal amount
    boolean is_recurring_subscription
    date posted_date
  }

  OPEN_BANKING_CONSENT ||--o{ AGGREGATED_EXTERNAL_ACCOUNT : "grants_access_to"
  AGGREGATED_EXTERNAL_ACCOUNT ||--o{ ENRICHED_FEED_TRANSACTION : "streams"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER (id)"]
    Fnd_SEC["SECRET_VAULT (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_TAX["TAXONOMY_TAG (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    Ext_SCHED["SYNC_SCHEDULER (id)"]
  end

  subgraph OpenBanking_V1 ["Open Banking V1"]
    OPEN_BANKING_CONSENT["OPEN_BANKING_CONSENT (user_id)"]
    ENRICHED_FEED_TRANSACTION["ENRICHED_FEED_TRANSACTION (taxonomy_category_id)"]
  end

  OPEN_BANKING_CONSENT -->|user_id -> id| Fnd_USER
  OPEN_BANKING_CONSENT -.->|encrypts token| Fnd_SEC
  OPEN_BANKING_CONSENT -.->|periodic sync| Ext_SCHED
  ENRICHED_FEED_TRANSACTION -->|taxonomy_category_id -> id| Utils_TAX

```

## Section: Automated Wealth & Fractional Investing

### `Robo-Portfolios & Round-Up Rules V1`

```mermaid
erDiagram
  INVESTMENT_PORTFOLIO {
    uuid id PK
    uuid user_id FK "Ref: Fnd.USER"
    varchar risk_profile "CONSERVATIVE, BALANCED, GROWTH, AGGRESSIVE"
    varchar target_allocation_json
    decimal total_invested_principal
    decimal current_market_value
    boolean auto_rebalance_enabled
  }

  MICRO_INVEST_RULE {
    uuid id PK
    uuid portfolio_id FK
    uuid source_wallet_id FK "Ref: WALLET"
    varchar rule_type "SPARE_CHANGE_ROUNDUP, RECURRING_DCA, PAYDAY_SPLIT"
    decimal multiplier_or_amount
    boolean is_active
  }

  FRACTIONAL_ORDER {
    uuid id PK
    uuid portfolio_id FK
    varchar ticker_symbol "VOO, QQQ, BTC, TBILL"
    varchar side "BUY, SELL"
    decimal dollar_amount
    decimal fractional_shares
    decimal execution_price
    varchar status "QUEUED, FILLED, CANCELLED"
    timestamptz executed_at
  }

  INVESTMENT_PORTFOLIO ||--o{ MICRO_INVEST_RULE : "funded_by"
  INVESTMENT_PORTFOLIO ||--o{ FRACTIONAL_ORDER : "executes"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    Ext_INTG["BROKERAGE_API_ADAPTER (id)"]
  end

  subgraph Wealth_V1 ["Wealth V1"]
    INVESTMENT_PORTFOLIO["INVESTMENT_PORTFOLIO (user_id)"]
    FRACTIONAL_ORDER["FRACTIONAL_ORDER (id)"]
  end

  INVESTMENT_PORTFOLIO -->|user_id -> id| Fnd_USER
  FRACTIONAL_ORDER -.->|routes order| Ext_INTG

```

## Section: Table Classification Summary

### `Base/Entity Tables V1`

```mermaid
flowchart TD
  subgraph Base_Entity ["Base / Entity Tables"]
    WALLET["WALLET"]
    FUNDING_SOURCE["FUNDING_SOURCE"]
    WALLET_TRANSACTION["WALLET_TRANSACTION"]
    PAYMENT_LINK["PAYMENT_LINK"]
    SPLIT_BILL_GROUP["SPLIT_BILL_GROUP"]
    VIRTUAL_ACCOUNT["VIRTUAL_ACCOUNT"]
    INBOUND_CLEARING_EVENT["INBOUND_CLEARING_EVENT"]
    ISSUED_CARD["ISSUED_CARD"]
    SPEND_CONTROL_RULE["SPEND_CONTROL_RULE"]
    CARD_AUTH_WEBHOOK["CARD_AUTH_WEBHOOK"]
    OPEN_BANKING_CONSENT["OPEN_BANKING_CONSENT"]
    AGGREGATED_EXTERNAL_ACCOUNT["AGGREGATED_EXTERNAL_ACCOUNT"]
    ENRICHED_FEED_TRANSACTION["ENRICHED_FEED_TRANSACTION"]
    INVESTMENT_PORTFOLIO["INVESTMENT_PORTFOLIO"]
    MICRO_INVEST_RULE["MICRO_INVEST_RULE"]
    FRACTIONAL_ORDER["FRACTIONAL_ORDER"]
  end

```

### `Lookup Tables V1`

```mermaid
flowchart TD
  subgraph Lookup ["Lookup Tables"]
    SPONSOR_BANK_PARTNER["SPONSOR_BANK_PARTNER"]
  end

```

### `Junction Tables V1`

```mermaid
flowchart TD
  subgraph Junction ["Junction / Association Tables"]
    SPLIT_PARTICIPANT["SPLIT_PARTICIPANT (SPLIT_BILL_GROUP <-> Fnd.USER)"]
  end

```

## Section: Final

### `Final V1`

```mermaid
erDiagram
  WALLET ||--o{ WALLET_TRANSACTION : "transacts"
  FUNDING_SOURCE ||--o{ WALLET_TRANSACTION : "funds"
  WALLET ||--o{ PAYMENT_LINK : "creates"
  SPLIT_BILL_GROUP ||--|{ SPLIT_PARTICIPANT : "splits"
  WALLET_TRANSACTION ||--o| SPLIT_PARTICIPANT : "settles"
  WALLET ||--o{ VIRTUAL_ACCOUNT : "backed_by"
  SPONSOR_BANK_PARTNER ||--o{ VIRTUAL_ACCOUNT : "sponsors"
  VIRTUAL_ACCOUNT ||--o{ INBOUND_CLEARING_EVENT : "receives"
  WALLET ||--o{ ISSUED_CARD : "funds"
  ISSUED_CARD ||--o{ SPEND_CONTROL_RULE : "enforces"
  ISSUED_CARD ||--o{ CARD_AUTH_WEBHOOK : "authorizes"
  OPEN_BANKING_CONSENT ||--o{ AGGREGATED_EXTERNAL_ACCOUNT : "links"
  AGGREGATED_EXTERNAL_ACCOUNT ||--o{ ENRICHED_FEED_TRANSACTION : "streams"
  INVESTMENT_PORTFOLIO ||--o{ MICRO_INVEST_RULE : "automates"
  WALLET ||--o{ MICRO_INVEST_RULE : "sources"
  INVESTMENT_PORTFOLIO ||--o{ FRACTIONAL_ORDER : "executes"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER"]
    Fnd_ORG["ORGANIZATION"]
    Fnd_SEC["SECRET_VAULT"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_NOTIF["NOTIFICATION_TEMPLATE"]
    Utils_TAX["TAXONOMY_TAG"]
    Utils_BILLING["FEE_SCHEDULE"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    Ops_AUDIT["AUDIT_LOG"]
    Ops_ENG["ENGAGEMENT_EVENT"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    Ext_SCHED["SYNC_SCHEDULER"]
    Ext_INTG["EXTERNAL_API_ADAPTER"]
    Ext_MON["LATENCY_METRIC"]
  end

  subgraph Fintech_Core ["Fintech Domain Core"]
    WALLET["WALLET"]
    FUNDING_SOURCE["FUNDING_SOURCE"]
    WALLET_TRANSACTION["WALLET_TRANSACTION"]
    SPLIT_BILL_GROUP["SPLIT_BILL_GROUP"]
    VIRTUAL_ACCOUNT["VIRTUAL_ACCOUNT"]
    ISSUED_CARD["ISSUED_CARD"]
    CARD_AUTH_WEBHOOK["CARD_AUTH_WEBHOOK"]
    OPEN_BANKING_CONSENT["OPEN_BANKING_CONSENT"]
    ENRICHED_FEED_TRANSACTION["ENRICHED_FEED_TRANSACTION"]
    INVESTMENT_PORTFOLIO["INVESTMENT_PORTFOLIO"]
  end

  WALLET -->|user_id, organization_id| Fnd_USER
  WALLET -->|organization_id| Fnd_ORG
  FUNDING_SOURCE -->|user_id| Fnd_USER
  WALLET_TRANSACTION -.-> Utils_BILLING
  WALLET_TRANSACTION -.-> Utils_NOTIF
  SPLIT_BILL_GROUP -->|host_user_id| Fnd_USER
  SPLIT_BILL_GROUP -.-> Ops_ENG
  VIRTUAL_ACCOUNT -.-> Ext_INTG
  VIRTUAL_ACCOUNT -.-> Ops_AUDIT
  ISSUED_CARD -->|cardholder_user_id| Fnd_USER
  CARD_AUTH_WEBHOOK -.-> Ext_MON
  OPEN_BANKING_CONSENT -->|user_id| Fnd_USER
  OPEN_BANKING_CONSENT -.-> Fnd_SEC
  OPEN_BANKING_CONSENT -.-> Ext_SCHED
  ENRICHED_FEED_TRANSACTION -->|taxonomy_category_id| Utils_TAX
  INVESTMENT_PORTFOLIO -->|user_id| Fnd_USER

```
