# Telecom

## Section: Plans, Tariff Catalog & Number/SIM Inventory

### `Tariff Plans, Add-Ons & SIM/eSIM Pool V1`

```mermaid
erDiagram
  TARIFF_PLAN {
    uuid id PK
    varchar plan_code UK "POSTPAID_UNLI_5G, PREPAID_DATA_30D, FIBER_500M"
    varchar plan_name
    varchar service_type "MOBILE_PREPAID, MOBILE_POSTPAID, BROADBAND_FIBER, ENTERPRISE_LEASED"
    decimal monthly_recurring_fee
    char currency_code
    bigint included_data_mb
    int included_voice_minutes
    int included_sms_count
    int speed_cap_mbps
    boolean is_active
  }

  ADDON_OFFER {
    uuid id PK
    varchar addon_code UK "ROAM_ASIA_7D, SOCIAL_PASS_15D, STATIC_IP_ADDON"
    varchar addon_name
    varchar addon_type "DATA_PACK, VOICE_SMS_PACK, INTERNATIONAL_ROAMING, VAS_FEATURE"
    decimal price_amount
    int validity_days
    bigint bonus_data_mb
    boolean is_recurring
  }

  SIM_INVENTORY {
    uuid id PK
    varchar iccid UK
    varchar imsi UK
    varchar eid_e_sim "Nullable for physical SIM"
    varchar sim_format "NANO_SIM, ESIM_PROFILE"
    varchar status "IN_STOCK, ALLOCATED, ACTIVE, SUSPENDED, RETIRED"
    timestamptz provisioned_at
  }

  MSISDN_NUMBER_POOL {
    uuid id PK
    varchar msisdn UK "E.164 format e.g. +639171234567"
    varchar number_category "STANDARD, VANITY_GOLD, PLATINUM, TOLL_FREE"
    varchar status "AVAILABLE, RESERVED, ASSIGNED, QUARANTINED"
    decimal reservation_fee
  }

```

```mermaid
flowchart TD
  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_TAX["REGION_MARKET_TAG (id)"]
    Utils_CFG["TAX_SURCHARGE_RULE (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    Ext_INTG["ESIM_SMDP_SERVER (id)"]
    Ext_GOV["MNP_NUMBER_PORTABILITY_HUB (id)"]
  end

  subgraph Catalog_V1 ["Plans & Inventory V1"]
    TARIFF_PLAN["TARIFF_PLAN (id)"]
    SIM_INVENTORY["SIM_INVENTORY (id)"]
    MSISDN_NUMBER_POOL["MSISDN_NUMBER_POOL (id)"]
  end

  TARIFF_PLAN -.->|market availability| Utils_TAX
  TARIFF_PLAN -.->|telco excise/VAT rules| Utils_CFG
  SIM_INVENTORY -.->|downloads eSIM profile| Ext_INTG
  MSISDN_NUMBER_POOL -.->|ports number across carriers| Ext_GOV

```

## Section: Subscriber Lines, Provisioning & Entitlements

### `Subscriber Accounts, Active Lines & Add-On Subscriptions V1`

```mermaid
erDiagram
  SUBSCRIBER_ACCOUNT {
    uuid id PK
    uuid user_id FK "Ref: Fnd.USER (Individual)"
    uuid organization_id FK "Ref: Fnd.ORGANIZATION (Enterprise)"
    varchar account_number UK
    varchar account_type "INDIVIDUAL, CORPORATE_B2B"
    varchar billing_cycle_type "PREPAID_WALLET, POSTPAID_MONTHLY"
    varchar kyc_status "PENDING, VERIFIED, REJECTED"
    varchar account_status "ACTIVE, SUSPENDED_NONPAY, CLOSED"
    timestamptz created_at
  }

  SUBSCRIBER_LINE {
    uuid id PK
    uuid account_id FK
    uuid tariff_plan_id FK "Ref: TARIFF_PLAN"
    uuid sim_id FK "Ref: SIM_INVENTORY"
    uuid msisdn_id FK "Ref: MSISDN_NUMBER_POOL"
    varchar line_status "PROVISIONING, ACTIVE, BARRED_OUTGOING, SUSPENDED, TERMINATED"
    date contract_start_date
    date contract_end_date
    timestamptz activated_at
  }

  LINE_ADDON_SUBSCRIPTION {
    uuid id PK
    uuid line_id FK
    uuid addon_id FK "Ref: ADDON_OFFER"
    bigint remaining_data_mb
    int remaining_voice_minutes
    int remaining_sms_count
    timestamptz activated_at
    timestamptz expires_at
    varchar status "ACTIVE, EXHAUSTED, EXPIRED, CANCELLED"
  }

  SUBSCRIBER_ACCOUNT ||--|{ SUBSCRIBER_LINE : "owns"
  TARIFF_PLAN ||--o{ SUBSCRIBER_LINE : "governs"
  SIM_INVENTORY ||--o| SUBSCRIBER_LINE : "binds_sim"
  MSISDN_NUMBER_POOL ||--o| SUBSCRIBER_LINE : "assigns_number"
  SUBSCRIBER_LINE ||--o{ LINE_ADDON_SUBSCRIPTION : "activates"
  ADDON_OFFER ||--o{ LINE_ADDON_SUBSCRIPTION : "grants"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER (id)"]
    Fnd_ORG["ORGANIZATION (id)"]
    Fnd_SEC["KYC_ID_VAULT (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    Ext_INTG["HLR_HSS_PROVISIONING_GW (id)"]
  end

  subgraph Subscriber_V1 ["Subscriber Lines V1"]
    SUBSCRIBER_ACCOUNT["SUBSCRIBER_ACCOUNT (user_id, organization_id)"]
    SUBSCRIBER_LINE["SUBSCRIBER_LINE (id)"]
  end

  SUBSCRIBER_ACCOUNT -->|user_id -> id| Fnd_USER
  SUBSCRIBER_ACCOUNT -->|organization_id -> id| Fnd_ORG
  SUBSCRIBER_ACCOUNT -.->|verifies government ID| Fnd_SEC
  SUBSCRIBER_LINE -.->|pushes service profile to core network| Ext_INTG

```

## Section: Usage Metering, Rating & Billing Ledgers

### `Call/Data/SMS Detail Records (CDRs) & Invoices V1`

```mermaid
erDiagram
  USAGE_CDR_RECORD {
    uuid id PK
    uuid line_id FK "Ref: SUBSCRIBER_LINE"
    varchar cdr_reference UK
    varchar usage_type "MOBILE_DATA, VOICE_CALL, SMS, ROAMING_DATA, BROADBAND_USAGE"
    bigint data_volume_mb
    int duration_seconds
    int message_units
    varchar counterparty_number "Nullable"
    decimal rated_charge_amount
    boolean is_within_allowance
    timestamptz session_started_at
  }

  PREPAID_BALANCE_LEDGER {
    uuid id PK
    uuid line_id FK "Ref: SUBSCRIBER_LINE"
    varchar entry_type "TOPUP_RELOAD, PROMO_BONUS, PLAN_PURCHASE, USAGE_DEDUCTION, REFUND"
    decimal amount_delta
    decimal balance_after
    varchar reference_code
    timestamptz recorded_at
  }

  POSTPAID_INVOICE {
    uuid id PK
    uuid account_id FK "Ref: SUBSCRIBER_ACCOUNT"
    varchar invoice_number UK
    date billing_period_start
    date billing_period_end
    date due_date
    decimal recurring_plan_charges
    decimal addon_and_overage_charges
    decimal taxes_and_fees
    decimal total_amount_due
    varchar payment_status "DRAFT, ISSUED, PAID, PARTIALLY_PAID, OVERDUE"
  }

  SUBSCRIBER_LINE ||--o{ USAGE_CDR_RECORD : "generates"
  SUBSCRIBER_LINE ||--o{ PREPAID_BALANCE_LEDGER : "tracks_wallet"
  SUBSCRIBER_ACCOUNT ||--o{ POSTPAID_INVOICE : "billed_via"

```

```mermaid
flowchart TD
  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_BILLING["PAYMENT_GATEWAY_TXN (id)"]
    Utils_NOTIF["BILL_ALERT_USAGE_WARN (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    Ops_LOG["CDR_MEDIATION_STREAM (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    Ext_SCHED["MONTHLY_BILL_RUN_CRON (id)"]
    Ext_INTG["ONLINE_CHARGING_OCS (id)"]
  end

  subgraph Billing_V1 ["Usage & Billing V1"]
    USAGE_CDR_RECORD["USAGE_CDR_RECORD (id)"]
    PREPAID_BALANCE_LEDGER["PREPAID_BALANCE_LEDGER (id)"]
    POSTPAID_INVOICE["POSTPAID_INVOICE (id)"]
  end

  USAGE_CDR_RECORD -.->|real-time quota check| Ext_INTG
  USAGE_CDR_RECORD -.->|high-volume ingestion| Ops_LOG
  PREPAID_BALANCE_LEDGER -.->|80%/100% cap alerts| Utils_NOTIF
  POSTPAID_INVOICE -.->|collects online/auto-debit payment| Utils_BILLING
  POSTPAID_INVOICE -.->|generates cycle statements| Ext_SCHED

```

## Section: Network Operations, Faults & Field Service

### `Cell/Fiber Nodes, Trouble Tickets & Field Dispatch V1`

```mermaid
erDiagram
  NETWORK_NODE {
    uuid id PK
    varchar node_code UK "SITE-MNL-5G-019, FIBER-NAP-104"
    varchar node_name
    varchar node_type "CELL_TOWER_5G, RAN_BASE_STATION, FIBER_OLT, FIBER_NAP, CORE_ROUTER"
    varchar region_or_zone
    decimal latitude
    decimal longitude
    varchar operational_status "ONLINE, DEGRADED, OUTAGE, MAINTENANCE"
  }

  NETWORK_TROUBLE_TICKET {
    uuid id PK
    uuid line_id FK "Ref: SUBSCRIBER_LINE (Nullable)"
    uuid network_node_id FK "Ref: NETWORK_NODE (Nullable)"
    uuid reported_by_user_id FK "Ref: Fnd.USER"
    uuid assigned_engineer_id FK "Ref: Fnd.USER"
    varchar ticket_number UK
    varchar issue_category "NO_SIGNAL, SLOW_DATA, FIBER_CUT, BILLING_DISPUTE, SIM_SWAP"
    varchar severity "LOW, MEDIUM, HIGH, CRITICAL_OUTAGE"
    text issue_summary
    varchar status "OPEN, INVESTIGATING, FIELD_DISPATCHED, RESOLVED, CLOSED"
    timestamptz opened_at
    timestamptz resolved_at
  }

  FIELD_SERVICE_DISPATCH {
    uuid id PK
    uuid ticket_id FK
    uuid technician_user_id FK "Ref: Fnd.USER"
    varchar dispatch_number UK
    varchar dispatch_type "SITE_VISIT, FIBER_SPLICE, CPE_INSTALL_REPAIR"
    timestamptz scheduled_arrival_at
    timestamptz completed_at
    text resolution_notes
    varchar status "SCHEDULED, EN_ROUTE, ON_SITE, COMPLETED, CANCELLED"
  }

  NETWORK_NODE ||--o{ NETWORK_TROUBLE_TICKET : "impacts"
  NETWORK_TROUBLE_TICKET ||--o{ FIELD_SERVICE_DISPATCH : "escalates_to"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_FILE["SITE_PHOTO_WORK_REPORT (id)"]
    Utils_NOTIF["OUTAGE_SMS_PUSH_ALERT (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    Ext_MON["SNMP_OSS_ALARM_FEED (id)"]
  end

  subgraph NetOps_V1 ["Network & Field Ops V1"]
    NETWORK_NODE["NETWORK_NODE (id)"]
    NETWORK_TROUBLE_TICKET["NETWORK_TROUBLE_TICKET (reported_by_user_id, assigned_engineer_id)"]
    FIELD_SERVICE_DISPATCH["FIELD_SERVICE_DISPATCH (technician_user_id)"]
  end

  NETWORK_NODE -.->|ingests cell/fiber alarms| Ext_MON
  NETWORK_TROUBLE_TICKET -->|reported_by_user_id -> id| Fnd_USER
  NETWORK_TROUBLE_TICKET -->|assigned_engineer_id -> id| Fnd_USER
  NETWORK_TROUBLE_TICKET -.->|notifies affected subscribers| Utils_NOTIF
  FIELD_SERVICE_DISPATCH -->|technician_user_id -> id| Fnd_USER
  FIELD_SERVICE_DISPATCH -.->|attaches splice/CPE photos| Utils_FILE

```

## Section: Table Classification Summary

### `Base/Entity Tables V1`

```mermaid
flowchart TD
  subgraph Base_Entity ["Base / Entity Tables"]
    SIM_INVENTORY["SIM_INVENTORY"]
    MSISDN_NUMBER_POOL["MSISDN_NUMBER_POOL"]
    SUBSCRIBER_ACCOUNT["SUBSCRIBER_ACCOUNT"]
    SUBSCRIBER_LINE["SUBSCRIBER_LINE"]
    LINE_ADDON_SUBSCRIPTION["LINE_ADDON_SUBSCRIPTION"]
    USAGE_CDR_RECORD["USAGE_CDR_RECORD"]
    PREPAID_BALANCE_LEDGER["PREPAID_BALANCE_LEDGER"]
    POSTPAID_INVOICE["POSTPAID_INVOICE"]
    NETWORK_NODE["NETWORK_NODE"]
    NETWORK_TROUBLE_TICKET["NETWORK_TROUBLE_TICKET"]
    FIELD_SERVICE_DISPATCH["FIELD_SERVICE_DISPATCH"]
  end

```

### `Lookup Tables V1`

```mermaid
flowchart TD
  subgraph Lookup ["Lookup Tables"]
    TARIFF_PLAN["TARIFF_PLAN"]
    ADDON_OFFER["ADDON_OFFER"]
  end

```

### `Junction Tables V1`

```mermaid
flowchart TD
  subgraph Junction ["Junction / Association Tables"]
    LINE_ADDON_JUNC["LINE_ADDON_SUBSCRIPTION (SUBSCRIBER_LINE <-> ADDON_OFFER)"]
  end

```

## Section: Final

### `Final V1`

```mermaid
erDiagram
  TARIFF_PLAN ||--o{ SUBSCRIBER_LINE : "governs"
  SIM_INVENTORY ||--o| SUBSCRIBER_LINE : "binds_sim"
  MSISDN_NUMBER_POOL ||--o| SUBSCRIBER_LINE : "assigns_number"
  SUBSCRIBER_ACCOUNT ||--|{ SUBSCRIBER_LINE : "owns"
  SUBSCRIBER_LINE ||--o{ LINE_ADDON_SUBSCRIPTION : "activates"
  ADDON_OFFER ||--o{ LINE_ADDON_SUBSCRIPTION : "grants"
  SUBSCRIBER_LINE ||--o{ USAGE_CDR_RECORD : "generates"
  SUBSCRIBER_LINE ||--o{ PREPAID_BALANCE_LEDGER : "tracks_wallet"
  SUBSCRIBER_ACCOUNT ||--o{ POSTPAID_INVOICE : "billed_via"
  SUBSCRIBER_LINE ||--o{ NETWORK_TROUBLE_TICKET : "reports_issue"
  NETWORK_NODE ||--o{ NETWORK_TROUBLE_TICKET : "impacts"
  NETWORK_TROUBLE_TICKET ||--o{ FIELD_SERVICE_DISPATCH : "escalates_to"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER"]
    Fnd_ORG["ORGANIZATION"]
    Fnd_SEC["KYC_ID_VAULT"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_FILE["DOCUMENT_FILE"]
    Utils_NOTIF["NOTIFICATION_TEMPLATE"]
    Utils_TAX["TAXONOMY_TAG"]
    Utils_CFG["TAX_SURCHARGE_RULE"]
    Utils_BILLING["PAYMENT_GATEWAY_TXN"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    Ops_LOG["CDR_MEDIATION_STREAM"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    Ext_SCHED["MONTHLY_BILL_RUN_CRON"]
    Ext_INTG["ESIM_HLR_OCS_GATEWAY"]
    Ext_GOV["MNP_PORTABILITY_HUB"]
    Ext_MON["SNMP_OSS_ALARM_FEED"]
  end

  subgraph Telecom_Core ["Telecom Domain Core"]
    TARIFF_PLAN["TARIFF_PLAN"]
    SIM_INVENTORY["SIM_INVENTORY"]
    MSISDN_NUMBER_POOL["MSISDN_NUMBER_POOL"]
    SUBSCRIBER_ACCOUNT["SUBSCRIBER_ACCOUNT"]
    SUBSCRIBER_LINE["SUBSCRIBER_LINE"]
    LINE_ADDON_SUBSCRIPTION["LINE_ADDON_SUBSCRIPTION"]
    USAGE_CDR_RECORD["USAGE_CDR_RECORD"]
    PREPAID_BALANCE_LEDGER["PREPAID_BALANCE_LEDGER"]
    POSTPAID_INVOICE["POSTPAID_INVOICE"]
    NETWORK_NODE["NETWORK_NODE"]
    NETWORK_TROUBLE_TICKET["NETWORK_TROUBLE_TICKET"]
    FIELD_SERVICE_DISPATCH["FIELD_SERVICE_DISPATCH"]
  end

  TARIFF_PLAN -.-> Utils_TAX
  TARIFF_PLAN -.-> Utils_CFG
  SIM_INVENTORY -.-> Ext_INTG
  MSISDN_NUMBER_POOL -.-> Ext_GOV
  SUBSCRIBER_ACCOUNT -->|user_id, organization_id| Fnd_USER
  SUBSCRIBER_ACCOUNT -->|organization_id| Fnd_ORG
  SUBSCRIBER_ACCOUNT -.-> Fnd_SEC
  SUBSCRIBER_LINE -.-> Ext_INTG
  USAGE_CDR_RECORD -.-> Ext_INTG
  USAGE_CDR_RECORD -.-> Ops_LOG
  PREPAID_BALANCE_LEDGER -.-> Utils_NOTIF
  POSTPAID_INVOICE -.-> Utils_BILLING
  POSTPAID_INVOICE -.-> Ext_SCHED
  NETWORK_NODE -.-> Ext_MON
  NETWORK_TROUBLE_TICKET -->|reported_by_id, engineer_id| Fnd_USER
  NETWORK_TROUBLE_TICKET -.-> Utils_NOTIF
  FIELD_SERVICE_DISPATCH -->|technician_user_id| Fnd_USER
  FIELD_SERVICE_DISPATCH -.-> Utils_FILE

```
