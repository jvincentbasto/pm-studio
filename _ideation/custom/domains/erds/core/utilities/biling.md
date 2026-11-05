# Billing

## Section: System Reference Lookups

### `System Reference Lookups V1`

```mermaid
erDiagram
  currencies {
    char code PK
    varchar name
    varchar symbol
    int minor_unit_digits
  }
  billing_intervals {
    uuid id PK
    varchar code UK
    varchar name
    int months_count
  }
  subscription_statuses {
    uuid id PK
    varchar code UK
    varchar name
  }
  invoice_statuses {
    uuid id PK
    varchar code UK
    varchar name
  }
  payment_statuses {
    uuid id PK
    varchar code UK
    varchar name
  }

```

```mermaid
flowchart TD
  subgraph Billing ["Utils: Billing"]
    BIL_CUR["currencies.code"]
  end
  subgraph Localization ["Ext: Localization"]
    LOC_CUR["currencies.code"]
  end
  BIL_CUR --> LOC_CUR

```

## Section: Product Catalog, Plans & Entitlements

### `Product Catalog & Plans V1`

Basic Flat-Rate Tiers

```mermaid
erDiagram
  products ||--o{ plans : offers
  plans ||--o{ plan_prices : priced_in
  currencies ||--o{ plan_prices : currency
  billing_intervals ||--o{ plan_prices : interval
  products {
    uuid id PK
    varchar code UK
    varchar name
    boolean is_active
  }
  plans {
    uuid id PK
    uuid product_id FK
    varchar code UK
    varchar name
    int trial_days
    boolean is_public
  }
  plan_prices {
    uuid id PK
    uuid plan_id FK
    char currency_code FK
    uuid interval_id FK
    bigint unit_amount_minor
    varchar pricing_model
  }

```

### `Plan Entitlements & Add-Ons V2`

Feature Quotas & Modular Upsells

```mermaid
erDiagram
  plans ||--o{ plan_entitlements : grants
  products ||--o{ addons : extends_with
  currencies ||--o{ addons : priced_in
  billing_intervals ||--o{ addons : billed_every
  plan_entitlements {
    uuid id PK
    uuid plan_id FK
    varchar feature_key FK
    varchar limit_type
    bigint limit_value
  }
  addons {
    uuid id PK
    uuid product_id FK
    char currency_code FK
    uuid interval_id FK
    varchar code UK
    varchar name
    bigint unit_amount_minor
  }

```

### `Tiered & Volume Pricing Brackets V3`

Graduated Seat & Usage Tiers

```mermaid
erDiagram
  plan_prices ||--o{ plan_price_tiers : tiered_by
  plan_price_tiers {
    uuid id PK
    uuid plan_price_id FK
    int tier_order
    bigint up_to_quantity
    bigint unit_amount_minor
    bigint flat_amount_minor
  }

```

```mermaid
flowchart TD
  subgraph Billing ["Utils: Billing"]
    ENT_FEAT["plan_entitlements.feature_key"]
  end
  subgraph Configuration ["Utils: Configuration"]
    CFG_FEAT["features.key"]
  end
  ENT_FEAT --> CFG_FEAT

```

## Section: Organization Subscriptions & Seats

### `Organization Subscriptions & Seats V1`

Core Tenant Billing & Seat Assignment

```mermaid
erDiagram
  organization_billing_accounts ||--o{ organization_subscriptions : holds
  plan_prices ||--o{ organization_subscriptions : subscribed_to
  subscription_statuses ||--o{ organization_subscriptions : status
  organization_subscriptions ||--o{ organization_seat_allocations : assigns
  organization_billing_accounts {
    uuid id PK
    uuid organization_id FK
    varchar billing_email
    varchar tax_id
    jsonb billing_address
    varchar external_customer_id
  }
  organization_subscriptions {
    uuid id PK
    uuid billing_account_id FK
    uuid plan_price_id FK
    uuid status_id FK
    int purchased_seats
    timestamp current_period_start
    timestamp current_period_end
    boolean cancel_at_period_end
  }
  organization_seat_allocations {
    uuid id PK
    uuid subscription_id FK
    uuid user_id FK
    timestamp assigned_at
    timestamp revoked_at
  }

```

### `Subscription Items & Discounts V2`

Multi-Item & Promo Support

```mermaid
erDiagram
  organization_subscriptions ||--o{ subscription_items : includes
  addons ||--o{ subscription_items : adds
  organization_subscriptions ||--o{ subscription_discounts : discounted_by
  coupons ||--o{ subscription_discounts : applied_via
  subscription_items {
    uuid id PK
    uuid subscription_id FK
    uuid addon_id FK
    int quantity
    bigint unit_amount_minor
  }
  coupons {
    uuid id PK
    varchar code UK
    varchar discount_type
    decimal discount_value
    int duration_months
    int max_redemptions
    timestamp expires_at
  }
  subscription_discounts {
    uuid id PK
    uuid subscription_id FK
    uuid coupon_id FK
    timestamp applied_at
    timestamp ends_at
  }

```

```mermaid
flowchart TD
  subgraph Billing ["Utils: Billing"]
    ACC_ORG["organization_billing_accounts.organization_id"]
    SEAT_USR["organization_seat_allocations.user_id"]
  end
  subgraph Foundation ["Fnd: Core Foundation"]
    ORGS["organizations.id"]
    USERS["users.id"]
  end
  ACC_ORG --> ORGS
  SEAT_USR --> USERS

```

## Section: Usage Metering & Credit Ledgers

### `Usage Metering V1`

API Calls, Storage & Compute Overage

```mermaid
erDiagram
  usage_meters ||--o{ usage_records : tracks
  usage_meters ||--o{ plan_prices : rated_by
  organization_subscriptions ||--o{ usage_records : billed_to
  usage_meters {
    uuid id PK
    varchar metric_key UK
    varchar name
    varchar aggregation_type
    varchar unit_label
  }
  usage_records {
    uuid id PK
    uuid meter_id FK
    uuid subscription_id FK
    decimal quantity
    varchar idempotency_key UK
    timestamp recorded_at
  }

```

### `Prepaid Credit Wallets V2`

Drawdown Balances & Promotional Credits

```mermaid
erDiagram
  organization_billing_accounts ||--o{ billing_credit_wallets : holds
  currencies ||--o{ billing_credit_wallets : denominated_in
  billing_credit_wallets ||--o{ billing_credit_transactions : logs
  billing_credit_wallets {
    uuid id PK
    uuid billing_account_id FK
    char currency_code FK
    bigint balance_minor
    timestamp updated_at
  }
  billing_credit_transactions {
    uuid id PK
    uuid wallet_id FK
    uuid invoice_id FK
    varchar transaction_type
    bigint amount_minor
    text description
    timestamp expires_at
    timestamp created_at
  }

```

## Section: Invoicing & Tax

### `Invoicing & Tax V1`

Auditable Statements & Credit Notes

```mermaid
erDiagram
  organization_billing_accounts ||--o{ invoices : billed
  organization_subscriptions ||--o{ invoices : generates
  invoice_statuses ||--o{ invoices : status
  currencies ||--o{ invoices : currency
  invoices ||--o{ invoice_line_items : details
  tax_rates ||--o{ invoice_line_items : taxed_by
  invoices ||--o{ credit_notes : credited_by
  tax_rates {
    uuid id PK
    varchar country_code FK
    varchar region_code
    varchar tax_name
    decimal percentage
    boolean is_inclusive
  }
  invoices {
    uuid id PK
    uuid billing_account_id FK
    uuid subscription_id FK
    uuid status_id FK
    uuid pdf_file_id FK
    varchar invoice_number UK
    char currency_code FK
    bigint subtotal_minor
    bigint tax_minor
    bigint total_minor
    timestamp due_at
  }
  invoice_line_items {
    uuid id PK
    uuid invoice_id FK
    uuid tax_rate_id FK
    varchar description
    decimal quantity
    bigint unit_amount_minor
    bigint total_minor
  }
  credit_notes {
    uuid id PK
    uuid invoice_id FK
    varchar credit_number UK
    bigint amount_minor
    text reason
    timestamp issued_at
  }

```

```mermaid
flowchart TD
  subgraph Billing ["Utils: Billing"]
    INV_PDF["invoices.pdf_file_id"]
    TAX_CTRY["tax_rates.country_code"]
  end
  subgraph File_Management ["Utils: File Management"]
    FILES["files.id"]
  end
  subgraph Localization ["Ext: Localization"]
    COUNTRIES["countries.code"]
  end
  INV_PDF --> FILES
  TAX_CTRY --> COUNTRIES

```

## Section: Payments & Gateway Webhooks

### `Payments & Webhooks V1`

Tokenized Methods, Charges & Idempotency

```mermaid
erDiagram
  organization_billing_accounts ||--o{ payment_methods : owns
  invoices ||--o{ payments : paid_by
  payment_methods ||--o{ payments : charged_via
  payment_statuses ||--o{ payments : status
  currencies ||--o{ payments : currency
  payment_methods {
    uuid id PK
    uuid billing_account_id FK
    varchar gateway_name
    varchar external_method_id
    varchar method_type
    varchar last4
    boolean is_default
  }
  payments {
    uuid id PK
    uuid invoice_id FK
    uuid payment_method_id FK
    uuid status_id FK
    bigint amount_minor
    char currency_code FK
    varchar external_transaction_id
    timestamp paid_at
  }
  billing_webhook_events {
    uuid id PK
    varchar gateway_name
    varchar external_event_id UK
    varchar event_type
    jsonb raw_payload
    boolean is_processed
    timestamp received_at
  }

```

### `Refunds & Dunning Retries V2`

Chargebacks, Partial Refunds & Automated Recovery

```mermaid
erDiagram
  payments ||--o{ refunds : refunded_via
  credit_notes ||--o{ refunds : settles
  payment_statuses ||--o{ refunds : refund_state
  invoices ||--o{ dunning_attempts : retried_by
  payment_methods ||--o{ dunning_attempts : attempted_on
  refunds {
    uuid id PK
    uuid payment_id FK
    uuid credit_note_id FK
    uuid status_id FK
    bigint amount_minor
    varchar external_refund_id
    text reason
    timestamp refunded_at
  }
  dunning_attempts {
    uuid id PK
    uuid invoice_id FK
    uuid payment_method_id FK
    int attempt_number
    varchar failure_code
    text failure_message
    timestamp next_retry_at
    timestamp attempted_at
  }

```

## Section: Table Classification Summary

### `Base/Entity Tables V1`

```mermaid
flowchart TD
  subgraph Base_Entity ["Base / Entity Tables"]
    products
    plans
    plan_prices
    plan_price_tiers
    plan_entitlements
    addons
    organization_billing_accounts
    organization_subscriptions
    coupons
    usage_meters
    usage_records
    billing_credit_wallets
    billing_credit_transactions
    tax_rates
    invoices
    invoice_line_items
    credit_notes
    payment_methods
    payments
    refunds
    dunning_attempts
    billing_webhook_events
  end

```

### `Lookup Tables V1`

```mermaid
flowchart TD
  subgraph Lookup ["Lookup Tables"]
    currencies
    billing_intervals
    subscription_statuses
    invoice_statuses
    payment_statuses
  end

```

### `Junction Tables V1`

```mermaid
flowchart TD
  subgraph Junction ["Junction / Association Tables"]
    organization_seat_allocations
    subscription_items
    subscription_discounts
  end

```

## Section: Final

Complete Enterprise Authentication ERD

### `Final V1`

```mermaid
erDiagram
  currencies ||--o{ plan_prices : prices
  currencies ||--o{ addons : addons
  currencies ||--o{ billing_credit_wallets : wallets
  currencies ||--o{ invoices : invoices
  currencies ||--o{ payments : payments

  billing_intervals ||--o{ plan_prices : interval
  billing_intervals ||--o{ addons : interval
  subscription_statuses ||--o{ organization_subscriptions : status
  invoice_statuses ||--o{ invoices : status
  payment_statuses ||--o{ payments : status
  payment_statuses ||--o{ refunds : status

  products ||--o{ plans : plans
  products ||--o{ addons : addons
  plans ||--o{ plan_prices : prices
  plans ||--o{ plan_entitlements : entitlements
  plan_prices ||--o{ plan_price_tiers : tiers
  usage_meters ||--o{ plan_prices : rates

  plan_prices ||--o{ organization_subscriptions : subscribed
  organization_billing_accounts ||--o{ organization_subscriptions : subscriptions
  organization_billing_accounts ||--o{ billing_credit_wallets : wallets
  organization_billing_accounts ||--o{ invoices : invoices
  organization_billing_accounts ||--o{ payment_methods : methods

  organization_subscriptions ||--o{ organization_seat_allocations : seats
  organization_subscriptions ||--o{ subscription_items : items
  organization_subscriptions ||--o{ subscription_discounts : discounts
  organization_subscriptions ||--o{ usage_records : usage
  organization_subscriptions ||--o{ invoices : billed

  addons ||--o{ subscription_items : addon
  coupons ||--o{ subscription_discounts : coupon
  usage_meters ||--o{ usage_records : meter
  billing_credit_wallets ||--o{ billing_credit_transactions : transactions

  invoices ||--o{ invoice_line_items : lines
  invoices ||--o{ credit_notes : credits
  invoices ||--o{ payments : payments
  invoices ||--o{ dunning_attempts : dunning
  invoices ||--o{ billing_credit_transactions : applied_to
  tax_rates ||--o{ invoice_line_items : tax
  payment_methods ||--o{ payments : method
  payment_methods ||--o{ dunning_attempts : retried_with
  payments ||--o{ refunds : refunds
  credit_notes ||--o{ refunds : settles

  currencies { char code PK }
  billing_intervals { uuid id PK }
  subscription_statuses { uuid id PK }
  invoice_statuses { uuid id PK }
  payment_statuses { uuid id PK }
  products { uuid id PK }
  plans { uuid id PK }
  plan_prices { uuid id PK }
  plan_price_tiers { uuid id PK }
  plan_entitlements { uuid id PK }
  addons { uuid id PK }
  organization_billing_accounts { uuid id PK }
  organization_subscriptions { uuid id PK }
  organization_seat_allocations { uuid id PK }
  subscription_items { uuid id PK }
  coupons { uuid id PK }
  subscription_discounts { uuid id PK }
  usage_meters { uuid id PK }
  usage_records { uuid id PK }
  billing_credit_wallets { uuid id PK }
  billing_credit_transactions { uuid id PK }
  tax_rates { uuid id PK }
  invoices { uuid id PK }
  invoice_line_items { uuid id PK }
  credit_notes { uuid id PK }
  payment_methods { uuid id PK }
  payments { uuid id PK }
  refunds { uuid id PK }
  dunning_attempts { uuid id PK }
  billing_webhook_events { uuid id PK }

```

```mermaid
flowchart TD
  subgraph Billing ["Utils: Billing"]
    ACC_ORG["organization_billing_accounts.organization_id"]
    SEAT_USR["organization_seat_allocations.user_id"]
    ENT_FEAT["plan_entitlements.feature_key"]
    INV_PDF["invoices.pdf_file_id"]
    BIL_CUR["currencies.code"]
    TAX_CTRY["tax_rates.country_code"]
  end
  subgraph Foundation ["Fnd: Core Foundation"]
    ORGS["organizations.id"]
    USERS["users.id"]
  end
  subgraph Configuration ["Utils: Configuration"]
    CFG_FEAT["features.key"]
  end
  subgraph File_Management ["Utils: File Management"]
    FILES["files.id"]
  end
  subgraph Localization ["Ext: Localization"]
    LOC_CUR["currencies.code"]
    COUNTRIES["countries.code"]
  end
  ACC_ORG --> ORGS
  SEAT_USR --> USERS
  ENT_FEAT --> CFG_FEAT
  INV_PDF --> FILES
  BIL_CUR --> LOC_CUR
  TAX_CTRY --> COUNTRIES

```
