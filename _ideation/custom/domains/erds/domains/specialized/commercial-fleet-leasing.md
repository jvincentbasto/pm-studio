# Commercial Fleet Leasing & Subscription Rentals

## Section: Fleet Pool, Hubs & Subscription/Lease Plans

### `Fleet Vehicles, Depots & Rate Tiers V1`

```mermaid
erDiagram
  FLEET_DEPOT_HUB {
    uuid id PK
    uuid operator_org_id FK "Ref: Fnd.ORGANIZATION"
    varchar hub_code UK "MNL-HUB-01, CEB-DEPOT-02"
    varchar hub_name
    varchar address
    decimal latitude
    decimal longitude
    int parking_capacity
    boolean is_active
  }

  SUBSCRIPTION_LEASE_TIER {
    uuid id PK
    varchar tier_code UK "B2C_FLEX_MONTHLY, B2B_CORP_36M, EV_VAN_SUB"
    varchar tier_name
    varchar contract_category "B2C_SUBSCRIPTION, B2B_OPERATING_LEASE, B2B_FINANCE_LEASE"
    varchar vehicle_class "COMPACT_SEDAN, EXECUTIVE_SUV, CARGO_VAN, REFRIGERATED_TRUCK"
    int min_commitment_months
    decimal monthly_base_fee
    decimal security_deposit_amount
    int included_km_per_month
    decimal excess_km_rate
    boolean includes_insurance_and_pms
    boolean is_active
  }

  FLEET_VEHICLE_ASSET {
    uuid id PK
    uuid current_hub_id FK
    uuid assigned_tier_id FK
    varchar vin UK
    varchar plate_number UK
    varchar make_model_year
    varchar vehicle_class
    varchar fuel_type "GASOLINE, DIESEL, HYBRID, BEV_ELECTRIC"
    int current_odometer_km
    varchar availability_status "READY_FOR_DISPATCH, ON_SUBSCRIPTION, ON_LEASE, IN_MAINTENANCE, TURN_IN_INSPECTION, RETIRED"
    date registration_expiry_date
    date insurance_expiry_date
  }

  FLEET_DEPOT_HUB ||--o{ FLEET_VEHICLE_ASSET : "stations"
  SUBSCRIPTION_LEASE_TIER ||--o{ FLEET_VEHICLE_ASSET : "categorizes"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_ORG["ORGANIZATION (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_FILE["ORCR_INSURANCE_DOC (id)"]
    Utils_TAX["VEHICLE_CLASS_FEATURE_TAG (id)"]
  end

  subgraph FleetPool_V1 ["Fleet Pool & Tiers V1"]
    FLEET_DEPOT_HUB["FLEET_DEPOT_HUB (operator_org_id)"]
    SUBSCRIPTION_LEASE_TIER["SUBSCRIPTION_LEASE_TIER (id)"]
    FLEET_VEHICLE_ASSET["FLEET_VEHICLE_ASSET (id)"]
  end

  FLEET_DEPOT_HUB -->|operator_org_id -> id| Fnd_ORG
  SUBSCRIPTION_LEASE_TIER -.->|EV, cold-chain, 7-seater tags| Utils_TAX
  FLEET_VEHICLE_ASSET -.->|stores LTO registration & comprehensive policy| Utils_FILE

```

## Section: B2B Master Leases & B2C Vehicle Subscriptions

### `Contracts, Active Assignments & Vehicle Swaps V1`

```mermaid
erDiagram
  MASTER_LEASE_OR_SUBSCRIPTION {
    uuid id PK
    uuid subscriber_user_id FK "Ref: Fnd.USER (B2C Individual)"
    uuid client_company_org_id FK "Ref: Fnd.ORGANIZATION (B2B Corporate)"
    uuid tier_id FK "Ref: SUBSCRIPTION_LEASE_TIER"
    varchar contract_number UK
    varchar contract_type "B2C_FLEX_SUB, B2B_MASTER_FLEET_LEASE"
    date start_date
    date end_date "Nullable for open-ended B2C subscription"
    int contracted_vehicle_count
    decimal agreed_monthly_rate_per_unit
    char currency_code
    boolean auto_renew_monthly
    varchar status "PENDING_KYC, ACTIVE, PAUSED, PAST_DUE, TERMINATED, COMPLETED"
    timestamptz activated_at
  }

  VEHICLE_CONTRACT_ASSIGNMENT {
    uuid id PK
    uuid contract_id FK
    uuid vehicle_id FK "Ref: FLEET_VEHICLE_ASSET"
    uuid designated_driver_user_id FK "Ref: Fnd.USER"
    int handover_odometer_km
    int return_odometer_km "Nullable while active"
    timestamptz assigned_at
    timestamptz unassigned_at
    varchar assignment_reason "INITIAL_DELIVERY, TIER_UPGRADE_SWAP, MAINTENANCE_LOANER, FINAL_RETURN"
  }

  MASTER_LEASE_OR_SUBSCRIPTION ||--|{ VEHICLE_CONTRACT_ASSIGNMENT : "allocates"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER (id)"]
    Fnd_ORG["ORGANIZATION (id)"]
    Fnd_SEC["DRIVER_LICENSE_KYC_VAULT (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_FILE["SIGNED_MASTER_AGREEMENT_PDF (id)"]
  end

  subgraph Contracts_V1 ["Leases & Subscriptions V1"]
    MASTER_LEASE_OR_SUBSCRIPTION["MASTER_LEASE_OR_SUBSCRIPTION (subscriber_user_id, client_company_org_id)"]
    VEHICLE_CONTRACT_ASSIGNMENT["VEHICLE_CONTRACT_ASSIGNMENT (designated_driver_user_id)"]
  end

  MASTER_LEASE_OR_SUBSCRIPTION -->|subscriber_user_id -> id| Fnd_USER
  MASTER_LEASE_OR_SUBSCRIPTION -->|client_company_org_id -> id| Fnd_ORG
  MASTER_LEASE_OR_SUBSCRIPTION -.->|verifies driver license & corporate docs| Fnd_SEC
  MASTER_LEASE_OR_SUBSCRIPTION -.->|stores e-signed lease/subscription| Utils_FILE
  VEHICLE_CONTRACT_ASSIGNMENT -->|designated_driver_user_id -> id| Fnd_USER

```

## Section: Usage Billing, Excess Mileage & Toll/Violation Pass-Throughs

### `Monthly Billing Cycles, Odometer Logs & Incidentals V1`

```mermaid
erDiagram
  FLEET_BILLING_CYCLE {
    uuid id PK
    uuid contract_id FK "Ref: MASTER_LEASE_OR_SUBSCRIPTION"
    varchar invoice_number UK
    date period_start
    date period_end
    date due_date
    decimal base_subscription_or_lease_fee
    int total_km_driven
    int excess_km_billable
    decimal excess_mileage_charge
    decimal tolls_and_violations_passthrough
    decimal taxes_and_fees
    decimal total_amount_due
    varchar payment_status "DRAFT, ISSUED, PAID, OVERDUE"
  }

  PASS_THROUGH_INCIDENTAL {
    uuid id PK
    uuid vehicle_id FK "Ref: FLEET_VEHICLE_ASSET"
    uuid contract_id FK "Ref: MASTER_LEASE_OR_SUBSCRIPTION"
    uuid billing_cycle_id FK "Nullable until invoiced"
    varchar incidental_type "RFID_TOLL_RFID, TRAFFIC_CITATION_NCAP, PARKING_FINE, FUEL_CARD_CHARGE"
    varchar external_reference_no
    decimal amount
    timestamptz occurred_at
    varchar status "UNBILLED, ATTACHED_TO_INVOICE, DISPUTED, WAIVED"
  }

  FLEET_BILLING_CYCLE ||--o{ PASS_THROUGH_INCIDENTAL : "consolidates"

```

```mermaid
flowchart TD
  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_BILLING["RECURRING_SUBSCRIPTION_BILLING (id)"]
    Utils_NOTIF["STATEMENT_OVERDUE_ALERT (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    Ext_SCHED["MONTHLY_CYCLE_RATING_CRON (id)"]
    Ext_INTG["RFID_TOLL_AND_GPS_ODOMETER_API (id)"]
  end

  subgraph Billing_V1 ["Fleet Billing & Pass-Throughs V1"]
    FLEET_BILLING_CYCLE["FLEET_BILLING_CYCLE (id)"]
    PASS_THROUGH_INCIDENTAL["PASS_THROUGH_INCIDENTAL (id)"]
  end

  FLEET_BILLING_CYCLE -.->|charges card or corporate ACH| Utils_BILLING
  FLEET_BILLING_CYCLE -.->|sends monthly statement| Utils_NOTIF
  FLEET_BILLING_CYCLE -.->|computes excess km at cycle close| Ext_SCHED
  PASS_THROUGH_INCIDENTAL -.->|ingests Autosweep/Easydrive & GPS mileage| Ext_INTG

```

## Section: Handover Inspections, Maintenance & Turn-In

### `Digital Condition Checklists & Wear-and-Tear Assessments V1`

```mermaid
erDiagram
  VEHICLE_CONDITION_INSPECTION {
    uuid id PK
    uuid assignment_id FK "Ref: VEHICLE_CONTRACT_ASSIGNMENT"
    uuid vehicle_id FK "Ref: FLEET_VEHICLE_ASSET"
    uuid inspector_user_id FK "Ref: Fnd.USER"
    varchar inspection_stage "DELIVERY_HANDOVER, SWAP_OUT, SWAP_IN, FINAL_TURN_IN"
    int recorded_odometer_km
    int fuel_or_battery_pct
    varchar exterior_condition_grade "CLEAN, MINOR_SCUFFS, DAMAGE_ASSESSED"
    varchar interior_condition_grade "CLEAN, STAINED_ODOR, DAMAGED"
    decimal assessed_damage_charge
    text inspector_notes
    timestamptz inspected_at
  }

  FLEET_SERVICE_EVENT {
    uuid id PK
    uuid vehicle_id FK "Ref: FLEET_VEHICLE_ASSET"
    uuid loaner_vehicle_id FK "Ref: FLEET_VEHICLE_ASSET (Nullable)"
    varchar service_type "SCHEDULED_PMS, TIRE_REPLACEMENT, ACCIDENT_REPAIR, REGISTRATION_RENEWAL"
    int service_odometer_km
    decimal cost_amount
    boolean is_covered_by_plan
    timestamptz scheduled_at
    timestamptz completed_at
    varchar status "SCHEDULED, IN_SHOP, COMPLETED"
  }

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_FILE["360_WALKAROUND_PHOTOS_SIG (id)"]
    Utils_NOTIF["PMS_ODOMETER_DUE_REMINDER (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    Ops_AUDIT["VEHICLE_CUSTODY_AUDIT_LOG (id)"]
  end

  subgraph Inspection_V1 ["Inspections & Fleet Care V1"]
    VEHICLE_CONDITION_INSPECTION["VEHICLE_CONDITION_INSPECTION (inspector_user_id)"]
    FLEET_SERVICE_EVENT["FLEET_SERVICE_EVENT (id)"]
  end

  VEHICLE_CONDITION_INSPECTION -->|inspector_user_id -> id| Fnd_USER
  VEHICLE_CONDITION_INSPECTION -.->|stores handover/turn-in photos & customer sign-off| Utils_FILE
  VEHICLE_CONDITION_INSPECTION -.->|immutable custody & damage record| Ops_AUDIT
  FLEET_SERVICE_EVENT -.->|alerts subscriber at 5,000/10,000 km interval| Utils_NOTIF

```

## Section: Table Classification Summary

### `Base/Entity Tables V1`

```mermaid
flowchart TD
  subgraph Base_Entity ["Base / Entity Tables"]
    FLEET_DEPOT_HUB["FLEET_DEPOT_HUB"]
    FLEET_VEHICLE_ASSET["FLEET_VEHICLE_ASSET"]
    MASTER_LEASE_OR_SUBSCRIPTION["MASTER_LEASE_OR_SUBSCRIPTION"]
    VEHICLE_CONTRACT_ASSIGNMENT["VEHICLE_CONTRACT_ASSIGNMENT"]
    FLEET_BILLING_CYCLE["FLEET_BILLING_CYCLE"]
    PASS_THROUGH_INCIDENTAL["PASS_THROUGH_INCIDENTAL"]
    VEHICLE_CONDITION_INSPECTION["VEHICLE_CONDITION_INSPECTION"]
    FLEET_SERVICE_EVENT["FLEET_SERVICE_EVENT"]
  end

```

### `Lookup Tables V1`

```mermaid
flowchart TD
  subgraph Lookup ["Lookup Tables"]
    SUBSCRIPTION_LEASE_TIER["SUBSCRIPTION_LEASE_TIER"]
  end

```

### `Junction Tables V1`

```mermaid
flowchart TD
  subgraph Junction ["Junction / Association Tables"]
    VEH_ASSIGN_JUNC["VEHICLE_CONTRACT_ASSIGNMENT (MASTER_LEASE_OR_SUBSCRIPTION <-> FLEET_VEHICLE_ASSET)"]
  end

```

## Section: Final

### `Final V1`

```mermaid
erDiagram
  FLEET_DEPOT_HUB ||--o{ FLEET_VEHICLE_ASSET : "stations"
  SUBSCRIPTION_LEASE_TIER ||--o{ FLEET_VEHICLE_ASSET : "categorizes"
  SUBSCRIPTION_LEASE_TIER ||--o{ MASTER_LEASE_OR_SUBSCRIPTION : "governs"
  MASTER_LEASE_OR_SUBSCRIPTION ||--|{ VEHICLE_CONTRACT_ASSIGNMENT : "allocates"
  FLEET_VEHICLE_ASSET ||--o{ VEHICLE_CONTRACT_ASSIGNMENT : "assigned_via"
  MASTER_LEASE_OR_SUBSCRIPTION ||--|{ FLEET_BILLING_CYCLE : "billed_via"
  FLEET_BILLING_CYCLE ||--o{ PASS_THROUGH_INCIDENTAL : "consolidates"
  FLEET_VEHICLE_ASSET ||--o{ PASS_THROUGH_INCIDENTAL : "incurs"
  VEHICLE_CONTRACT_ASSIGNMENT ||--|{ VEHICLE_CONDITION_INSPECTION : "verified_by"
  FLEET_VEHICLE_ASSET ||--o{ VEHICLE_CONDITION_INSPECTION : "inspected_at"
  FLEET_VEHICLE_ASSET ||--o{ FLEET_SERVICE_EVENT : "maintained_via"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER"]
    Fnd_ORG["ORGANIZATION"]
    Fnd_SEC["DRIVER_LICENSE_KYC_VAULT"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_FILE["DOCUMENT_FILE"]
    Utils_NOTIF["NOTIFICATION_TEMPLATE"]
    Utils_TAX["VEHICLE_CLASS_FEATURE_TAG"]
    Utils_BILLING["RECURRING_SUBSCRIPTION_BILLING"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    Ops_AUDIT["VEHICLE_CUSTODY_AUDIT_LOG"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    Ext_SCHED["MONTHLY_CYCLE_RATING_CRON"]
    Ext_INTG["RFID_TOLL_AND_GPS_ODOMETER_API"]
  end

  subgraph FleetSub_Core ["Commercial Fleet Leasing & Subscription Core"]
    FLEET_DEPOT_HUB["FLEET_DEPOT_HUB"]
    SUBSCRIPTION_LEASE_TIER["SUBSCRIPTION_LEASE_TIER"]
    FLEET_VEHICLE_ASSET["FLEET_VEHICLE_ASSET"]
    MASTER_LEASE_OR_SUBSCRIPTION["MASTER_LEASE_OR_SUBSCRIPTION"]
    VEHICLE_CONTRACT_ASSIGNMENT["VEHICLE_CONTRACT_ASSIGNMENT"]
    FLEET_BILLING_CYCLE["FLEET_BILLING_CYCLE"]
    PASS_THROUGH_INCIDENTAL["PASS_THROUGH_INCIDENTAL"]
    VEHICLE_CONDITION_INSPECTION["VEHICLE_CONDITION_INSPECTION"]
    FLEET_SERVICE_EVENT["FLEET_SERVICE_EVENT"]
  end

  FLEET_DEPOT_HUB -->|operator_org_id| Fnd_ORG
  SUBSCRIPTION_LEASE_TIER -.-> Utils_TAX
  FLEET_VEHICLE_ASSET -.-> Utils_FILE
  MASTER_LEASE_OR_SUBSCRIPTION -->|subscriber_user_id| Fnd_USER
  MASTER_LEASE_OR_SUBSCRIPTION -->|client_company_org_id| Fnd_ORG
  MASTER_LEASE_OR_SUBSCRIPTION -.-> Fnd_SEC
  MASTER_LEASE_OR_SUBSCRIPTION -.-> Utils_FILE
  VEHICLE_CONTRACT_ASSIGNMENT -->|designated_driver_user_id| Fnd_USER
  FLEET_BILLING_CYCLE -.-> Utils_BILLING
  FLEET_BILLING_CYCLE -.-> Utils_NOTIF
  FLEET_BILLING_CYCLE -.-> Ext_SCHED
  PASS_THROUGH_INCIDENTAL -.-> Ext_INTG
  VEHICLE_CONDITION_INSPECTION -->|inspector_user_id| Fnd_USER
  VEHICLE_CONDITION_INSPECTION -.-> Utils_FILE
  VEHICLE_CONDITION_INSPECTION -.-> Ops_AUDIT
  FLEET_SERVICE_EVENT -.-> Utils_NOTIF

```
