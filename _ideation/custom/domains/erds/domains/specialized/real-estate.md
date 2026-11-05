# Real Estate

## Section: Property Portfolio & Unit Inventory

### `Properties, Buildings & Rentable Units V1`

```mermaid
erDiagram
  PROPERTY_TYPE {
    uuid id PK
    varchar code UK "RESIDENTIAL_CONDO, SINGLE_FAMILY, COMMERCIAL_OFFICE, INDUSTRIAL_WAREHOUSE"
    varchar name
    varchar zoning_classification "R1, C2, MIXED_USE"
  }

  PROPERTY_ASSET {
    uuid id PK
    uuid owner_org_id FK "Ref: Fnd.ORGANIZATION"
    uuid property_type_id FK
    varchar property_code UK
    varchar property_name
    varchar address_line
    varchar city
    varchar postal_code
    decimal latitude
    decimal longitude
    decimal total_lot_area_sqm
    int year_built
    varchar status "ACTIVE, UNDER_CONSTRUCTION, SOLD"
  }

  RENTABLE_UNIT {
    uuid id PK
    uuid property_id FK
    varchar unit_number "Tower A - 1204"
    int floor_number
    decimal floor_area_sqm
    int bedrooms_count
    decimal bathrooms_count
    decimal base_monthly_rent
    varchar occupancy_status "VACANT, OCCUPIED, RESERVED, MAINTENANCE_HOLD"
  }

  PROPERTY_TYPE ||--o{ PROPERTY_ASSET : "classifies"
  PROPERTY_ASSET ||--|{ RENTABLE_UNIT : "subdivides_into"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_ORG["ORGANIZATION (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_FILE["FLOORPLAN_TITLE_DOC (id)"]
    Utils_TAX["AMENITY_TAG (id)"]
  end

  subgraph Portfolio_V1 ["Property Portfolio V1"]
    PROPERTY_ASSET["PROPERTY_ASSET (owner_org_id)"]
    RENTABLE_UNIT["RENTABLE_UNIT (id)"]
  end

  PROPERTY_ASSET -->|owner_org_id -> id| Fnd_ORG
  PROPERTY_ASSET -.->|deeds & blueprints| Utils_FILE
  RENTABLE_UNIT -.->|balcony, parking, furnished tags| Utils_TAX

```

### `MLS Listings, Tours & Buyer/Tenant Applications V2`

```mermaid
erDiagram
  RENTABLE_UNIT {
    uuid id PK
    varchar unit_number
    varchar occupancy_status
  }

  MARKET_LISTING {
    uuid id PK
    uuid unit_id FK
    uuid listing_agent_id FK "Ref: Fnd.USER"
    varchar mls_reference UK
    varchar listing_type "FOR_RENT, FOR_SALE, LEASE_TO_OWN"
    decimal asking_price
    char currency_code
    text marketing_description
    varchar status "DRAFT, PUBLISHED, UNDER_OFFER, CLOSED"
    timestamptz published_at
  }

  PROPERTY_SHOWING {
    uuid id PK
    uuid listing_id FK
    uuid prospect_user_id FK "Ref: Fnd.USER"
    uuid agent_id FK "Ref: Fnd.USER"
    timestamptz scheduled_at
    varchar tour_mode "IN_PERSON, VIRTUAL_3D, VIDEO_CALL"
    varchar status "SCHEDULED, COMPLETED, NO_SHOW, CANCELLED"
  }

  TENANCY_OR_OFFER_APPLICATION {
    uuid id PK
    uuid listing_id FK
    uuid applicant_user_id FK "Ref: Fnd.USER"
    decimal offered_amount
    date desired_move_in_date
    int credit_screening_score
    decimal declared_monthly_income
    varchar decision_status "SUBMITTED, SCREENING, APPROVED, REJECTED"
    timestamptz submitted_at
  }

  RENTABLE_UNIT ||--o{ MARKET_LISTING : "advertised_via"
  MARKET_LISTING ||--o{ PROPERTY_SHOWING : "schedules"
  MARKET_LISTING ||--o{ TENANCY_OR_OFFER_APPLICATION : "receives"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    Ops_ENG["LISTING_VIEW_ENGAGEMENT (id)"]
    Ops_SRCH["GEO_SEARCH_INDEX (id)"]
  end

  subgraph Portfolio_V2 ["Property Portfolio V2"]
    MARKET_LISTING["MARKET_LISTING (listing_agent_id)"]
    PROPERTY_SHOWING["PROPERTY_SHOWING (prospect_user_id)"]
    TENANCY_OR_OFFER_APPLICATION["TENANCY_OR_OFFER_APPLICATION (applicant_user_id)"]
  end

  MARKET_LISTING -->|listing_agent_id -> id| Fnd_USER
  MARKET_LISTING -.->|indexed for map search| Ops_SRCH
  MARKET_LISTING -.->|tracks listing views| Ops_ENG
  PROPERTY_SHOWING -->|prospect_user_id -> id| Fnd_USER
  TENANCY_OR_OFFER_APPLICATION -->|applicant_user_id -> id| Fnd_USER

```

## Section: Lease Administration & Sales Escrow

### `Lease Agreements, Co-Tenants & Security Deposits V1`

```mermaid
erDiagram
  LEASE_CONTRACT {
    uuid id PK
    uuid unit_id FK "Ref: RENTABLE_UNIT"
    uuid landlord_org_id FK "Ref: Fnd.ORGANIZATION"
    varchar lease_number UK
    varchar lease_type "FIXED_TERM, MONTH_TO_MONTH, COMMERCIAL_NNN"
    date start_date
    date end_date
    decimal monthly_rent_amount
    decimal annual_escalation_pct
    decimal security_deposit_held
    int payment_due_day_of_month
    varchar status "DRAFT, ACTIVE, EXPIRING_SOON, TERMINATED, RENEWED"
    timestamptz signed_at
  }

  LEASE_TENANT_OCCUPANT {
    uuid id PK
    uuid lease_id FK
    uuid tenant_user_id FK "Ref: Fnd.USER"
    varchar occupant_role "PRIMARY_LESSEE, CO_SIGNER, AUTHORIZED_OCCUPANT"
    decimal rent_share_pct
    boolean is_primary_contact
  }

  SECURITY_DEPOSIT_LEDGER {
    uuid id PK
    uuid lease_id FK
    varchar entry_type "DEPOSIT_RECEIVED, INTEREST_ACCRUED, DAMAGE_DEDUCTION, REFUNDED"
    decimal amount
    text reason_notes
    timestamptz recorded_at
  }

  LEASE_CONTRACT ||--|{ LEASE_TENANT_OCCUPANT : "binds"
  LEASE_CONTRACT ||--o{ SECURITY_DEPOSIT_LEDGER : "tracks_escrow"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER (id)"]
    Fnd_ORG["ORGANIZATION (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_FILE["SIGNED_LEASE_PDF (id)"]
    Utils_NOTIF["RENEWAL_NOTICE_ALERT (id)"]
  end

  subgraph Lease_V1 ["Lease Admin V1"]
    LEASE_CONTRACT["LEASE_CONTRACT (landlord_org_id)"]
    LEASE_TENANT_OCCUPANT["LEASE_TENANT_OCCUPANT (tenant_user_id)"]
  end

  LEASE_CONTRACT -->|landlord_org_id -> id| Fnd_ORG
  LEASE_CONTRACT -.->|stores e-signed contract| Utils_FILE
  LEASE_CONTRACT -.->|90-day expiry alert| Utils_NOTIF
  LEASE_TENANT_OCCUPANT -->|tenant_user_id -> id| Fnd_USER

```

### `Property Sales & Closing Escrow V2`

```mermaid
erDiagram
  PROPERTY_SALE_ESCROW {
    uuid id PK
    uuid unit_id FK "Ref: RENTABLE_UNIT"
    uuid buyer_user_id FK "Ref: Fnd.USER"
    uuid seller_org_id FK "Ref: Fnd.ORGANIZATION"
    varchar escrow_number UK
    decimal purchase_price
    decimal earnest_money_deposit
    date target_closing_date
    date actual_closing_date
    varchar status "OPEN_ESCROW, CONTINGENCY_REVIEW, CLEAR_TO_CLOSE, CLOSED, FALLEN_THROUGH"
  }

  CLOSING_MILESTONE {
    uuid id PK
    uuid escrow_id FK
    varchar milestone_name "INSPECTION, APPRAISAL, TITLE_SEARCH, MORTGAGE_FUNDING, DEED_RECORDING"
    date due_date
    boolean is_completed
    timestamptz completed_at
  }

  PROPERTY_SALE_ESCROW ||--|{ CLOSING_MILESTONE : "tracks"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER (id)"]
    Fnd_ORG["ORGANIZATION (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    Ops_AUDIT["DEED_TRANSFER_AUDIT (id)"]
  end

  subgraph Lease_V2 ["Sales Escrow V2"]
    PROPERTY_SALE_ESCROW["PROPERTY_SALE_ESCROW (buyer_user_id, seller_org_id)"]
  end

  PROPERTY_SALE_ESCROW -->|buyer_user_id -> id| Fnd_USER
  PROPERTY_SALE_ESCROW -->|seller_org_id -> id| Fnd_ORG
  PROPERTY_SALE_ESCROW -.->|records title transfer| Ops_AUDIT

```

## Section: Rent Billing, Utilities & HOA/CAM Charges

### `Recurring Rent Invoices & Utility Sub-Metering V1`

```mermaid
erDiagram
  RENT_INVOICE_SCHEDULE {
    uuid id PK
    uuid lease_id FK "Ref: LEASE_CONTRACT"
    date billing_period_start
    date billing_period_end
    date due_date
    decimal base_rent_charge
    decimal cam_hoa_charge
    decimal utility_submeter_charge
    decimal late_fee_assessed
    decimal total_amount_due
    varchar status "SCHEDULED, ISSUED, PARTIALLY_PAID, PAID, DELINQUENT"
  }

  UTILITY_METER_READING {
    uuid id PK
    uuid unit_id FK "Ref: RENTABLE_UNIT"
    varchar utility_type "ELECTRICITY, WATER, GAS, CHILLED_WATER"
    varchar meter_serial_number
    decimal previous_reading
    decimal current_reading
    decimal consumption_units
    decimal rate_per_unit
    date reading_date
  }

```

```mermaid
flowchart TD
  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_BILLING["PAYMENT_GATEWAY_INVOICE (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    Ext_SCHED["MONTHLY_RENT_CRON (id)"]
    Ext_INTG["SMART_IOT_METER_API (id)"]
  end

  subgraph Billing_V1 ["Rent & Utilities V1"]
    RENT_INVOICE_SCHEDULE["RENT_INVOICE_SCHEDULE (id)"]
    UTILITY_METER_READING["UTILITY_METER_READING (id)"]
  end

  RENT_INVOICE_SCHEDULE -.->|generates payment link| Utils_BILLING
  RENT_INVOICE_SCHEDULE -.->|auto-invoices on 1st| Ext_SCHED
  UTILITY_METER_READING -.->|ingests IoT meter telemetry| Ext_INTG

```

## Section: Facility Maintenance & Vendor Work Orders

### `Tenant Service Tickets & Preventive Maintenance V1`

```mermaid
erDiagram
  MAINTENANCE_REQUEST {
    uuid id PK
    uuid property_id FK "Ref: PROPERTY_ASSET"
    uuid unit_id FK "Ref: RENTABLE_UNIT"
    uuid reported_by_user_id FK "Ref: Fnd.USER"
    varchar ticket_number UK
    varchar category "PLUMBING, HVAC, ELECTRICAL, APPLIANCE, STRUCTURAL"
    varchar priority "LOW, NORMAL, HIGH, EMERGENCY"
    text issue_description
    boolean entry_permission_granted
    varchar status "OPEN, TRIAGED, ASSIGNED, IN_PROGRESS, RESOLVED, CLOSED"
    timestamptz created_at
  }

  VENDOR_WORK_ORDER {
    uuid id PK
    uuid request_id FK
    uuid vendor_org_id FK "Ref: Fnd.ORGANIZATION"
    uuid technician_user_id FK "Ref: Fnd.USER"
    decimal quoted_cost
    decimal actual_cost
    varchar cost_allocation "LANDLORD_EXPENSE, TENANT_CHARGEBACK, CAM_POOL"
    timestamptz scheduled_visit_at
    timestamptz completed_at
    varchar status "DISPATCHED, ON_SITE, COMPLETED, INVOICED"
  }

  MAINTENANCE_REQUEST ||--o{ VENDOR_WORK_ORDER : "dispatches"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER (id)"]
    Fnd_ORG["ORGANIZATION (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_FILE["ISSUE_PHOTO_VIDEO (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    Ext_SCHED["PM_INSPECTION_SCHEDULER (id)"]
  end

  subgraph Maintenance_V1 ["Facility Maintenance V1"]
    MAINTENANCE_REQUEST["MAINTENANCE_REQUEST (reported_by_user_id)"]
    VENDOR_WORK_ORDER["VENDOR_WORK_ORDER (vendor_org_id, technician_user_id)"]
  end

  MAINTENANCE_REQUEST -->|reported_by_user_id -> id| Fnd_USER
  MAINTENANCE_REQUEST -.->|attaches damage photos| Utils_FILE
  MAINTENANCE_REQUEST -.->|triggers recurring HVAC checks| Ext_SCHED
  VENDOR_WORK_ORDER -->|vendor_org_id -> id| Fnd_ORG
  VENDOR_WORK_ORDER -->|technician_user_id -> id| Fnd_USER

```

## Section: Table Classification Summary

### `Base/Entity Tables V1`

```mermaid
flowchart TD
  subgraph Base_Entity ["Base / Entity Tables"]
    PROPERTY_ASSET["PROPERTY_ASSET"]
    RENTABLE_UNIT["RENTABLE_UNIT"]
    MARKET_LISTING["MARKET_LISTING"]
    PROPERTY_SHOWING["PROPERTY_SHOWING"]
    TENANCY_OR_OFFER_APPLICATION["TENANCY_OR_OFFER_APPLICATION"]
    LEASE_CONTRACT["LEASE_CONTRACT"]
    LEASE_TENANT_OCCUPANT["LEASE_TENANT_OCCUPANT"]
    SECURITY_DEPOSIT_LEDGER["SECURITY_DEPOSIT_LEDGER"]
    PROPERTY_SALE_ESCROW["PROPERTY_SALE_ESCROW"]
    CLOSING_MILESTONE["CLOSING_MILESTONE"]
    RENT_INVOICE_SCHEDULE["RENT_INVOICE_SCHEDULE"]
    UTILITY_METER_READING["UTILITY_METER_READING"]
    MAINTENANCE_REQUEST["MAINTENANCE_REQUEST"]
    VENDOR_WORK_ORDER["VENDOR_WORK_ORDER"]
  end

```

### `Lookup Tables V1`

```mermaid
flowchart TD
  subgraph Lookup ["Lookup Tables"]
    PROPERTY_TYPE["PROPERTY_TYPE"]
  end

```

### `Junction Tables V1`

```mermaid
flowchart TD
  subgraph Junction ["Junction / Association Tables"]
    LEASE_TENANT_JUNC["LEASE_TENANT_OCCUPANT (LEASE_CONTRACT <-> Fnd.USER)"]
  end

```

## Section: Final

### `Final V1`

```mermaid
erDiagram
  PROPERTY_TYPE ||--o{ PROPERTY_ASSET : "classifies"
  PROPERTY_ASSET ||--|{ RENTABLE_UNIT : "subdivides_into"
  RENTABLE_UNIT ||--o{ MARKET_LISTING : "advertised_via"
  MARKET_LISTING ||--o{ PROPERTY_SHOWING : "schedules"
  MARKET_LISTING ||--o{ TENANCY_OR_OFFER_APPLICATION : "receives"
  RENTABLE_UNIT ||--o{ LEASE_CONTRACT : "leased_under"
  LEASE_CONTRACT ||--|{ LEASE_TENANT_OCCUPANT : "binds"
  LEASE_CONTRACT ||--o{ SECURITY_DEPOSIT_LEDGER : "tracks_escrow"
  RENTABLE_UNIT ||--o{ PROPERTY_SALE_ESCROW : "sold_via"
  PROPERTY_SALE_ESCROW ||--|{ CLOSING_MILESTONE : "tracks"
  LEASE_CONTRACT ||--|{ RENT_INVOICE_SCHEDULE : "billed_via"
  RENTABLE_UNIT ||--o{ UTILITY_METER_READING : "meters"
  PROPERTY_ASSET ||--o{ MAINTENANCE_REQUEST : "logs_issue"
  RENTABLE_UNIT ||--o{ MAINTENANCE_REQUEST : "scoped_to"
  MAINTENANCE_REQUEST ||--o{ VENDOR_WORK_ORDER : "dispatches"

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
    Utils_BILLING["PAYMENT_GATEWAY_INVOICE"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    Ops_AUDIT["AUDIT_LOG"]
    Ops_ENG["ENGAGEMENT_EVENT"]
    Ops_SRCH["GEO_SEARCH_INDEX"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    Ext_SCHED["CRON_SCHEDULER"]
    Ext_INTG["IOT_METER_API"]
  end

  subgraph RealEstate_Core ["Real Estate Domain Core"]
    PROPERTY_ASSET["PROPERTY_ASSET"]
    RENTABLE_UNIT["RENTABLE_UNIT"]
    MARKET_LISTING["MARKET_LISTING"]
    PROPERTY_SHOWING["PROPERTY_SHOWING"]
    TENANCY_OR_OFFER_APPLICATION["TENANCY_OR_OFFER_APPLICATION"]
    LEASE_CONTRACT["LEASE_CONTRACT"]
    LEASE_TENANT_OCCUPANT["LEASE_TENANT_OCCUPANT"]
    PROPERTY_SALE_ESCROW["PROPERTY_SALE_ESCROW"]
    RENT_INVOICE_SCHEDULE["RENT_INVOICE_SCHEDULE"]
    UTILITY_METER_READING["UTILITY_METER_READING"]
    MAINTENANCE_REQUEST["MAINTENANCE_REQUEST"]
    VENDOR_WORK_ORDER["VENDOR_WORK_ORDER"]
  end

  PROPERTY_ASSET -->|owner_org_id| Fnd_ORG
  PROPERTY_ASSET -.-> Utils_FILE
  RENTABLE_UNIT -.-> Utils_TAX
  MARKET_LISTING -->|listing_agent_id| Fnd_USER
  MARKET_LISTING -.-> Ops_SRCH
  MARKET_LISTING -.-> Ops_ENG
  PROPERTY_SHOWING -->|prospect_user_id| Fnd_USER
  TENANCY_OR_OFFER_APPLICATION -->|applicant_user_id| Fnd_USER
  LEASE_CONTRACT -->|landlord_org_id| Fnd_ORG
  LEASE_CONTRACT -.-> Utils_FILE
  LEASE_CONTRACT -.-> Utils_NOTIF
  LEASE_TENANT_OCCUPANT -->|tenant_user_id| Fnd_USER
  PROPERTY_SALE_ESCROW -->|buyer_user_id| Fnd_USER
  PROPERTY_SALE_ESCROW -->|seller_org_id| Fnd_ORG
  PROPERTY_SALE_ESCROW -.-> Ops_AUDIT
  RENT_INVOICE_SCHEDULE -.-> Utils_BILLING
  RENT_INVOICE_SCHEDULE -.-> Ext_SCHED
  UTILITY_METER_READING -.-> Ext_INTG
  MAINTENANCE_REQUEST -->|reported_by_user_id| Fnd_USER
  MAINTENANCE_REQUEST -.-> Utils_FILE
  VENDOR_WORK_ORDER -->|vendor_org_id| Fnd_ORG
  VENDOR_WORK_ORDER -->|technician_user_id| Fnd_USER

```
