# Energy & Utilities

## Section: Grid Infrastructure & Service Connection Points

### `Substations, Feeders & Premise Connections V1`

```mermaid
erDiagram
  GRID_SUBSTATION {
    uuid id PK
    uuid utility_org_id FK "Ref: Fnd.ORGANIZATION"
    varchar substation_code UK "SUB-NV-01, SUB-MNL-04"
    varchar substation_name
    varchar voltage_level "230KV, 69KV, 13.8KV"
    decimal latitude
    decimal longitude
    varchar operational_status "ENERGIZED, DE_ENERGIZED, MAINTENANCE"
  }

  DISTRIBUTION_FEEDER {
    uuid id PK
    uuid substation_id FK
    varchar feeder_code UK "FDR-101, FDR-204"
    varchar circuit_name
    decimal rated_capacity_mva
    varchar status "ONLINE, TRIPPED, ISOLATED"
  }

  SERVICE_CONNECTION_POINT {
    uuid id PK
    uuid feeder_id FK
    varchar service_point_id UK "NMI / Pod ID"
    varchar utility_type "ELECTRICITY, WATER, NATURAL_GAS"
    varchar premise_address
    varchar phase_type "SINGLE_PHASE, THREE_PHASE"
    decimal contracted_demand_kw
    varchar connection_status "ACTIVE, DISCONNECTED, PENDING_ENERGIZATION"
  }

  GRID_SUBSTATION ||--|{ DISTRIBUTION_FEEDER : "steps_down_to"
  DISTRIBUTION_FEEDER ||--o{ SERVICE_CONNECTION_POINT : "supplies"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_ORG["ORGANIZATION (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_TAX["FRANCHISE_ZONE_TAG (id)"]
  end

  subgraph Grid_V1 ["Grid Infrastructure V1"]
    GRID_SUBSTATION["GRID_SUBSTATION (utility_org_id)"]
    SERVICE_CONNECTION_POINT["SERVICE_CONNECTION_POINT (id)"]
  end

  GRID_SUBSTATION -->|utility_org_id -> id| Fnd_ORG
  SERVICE_CONNECTION_POINT -.->|service territory / barangay zone| Utils_TAX

```

### `Consumer Accounts & Smart Meters (AMI) V2`

```mermaid
erDiagram
  SERVICE_CONNECTION_POINT {
    uuid id PK
    varchar service_point_id UK
    varchar utility_type
  }

  UTILITY_CUSTOMER_ACCOUNT {
    uuid id PK
    uuid user_id FK "Ref: Fnd.USER"
    uuid organization_id FK "Ref: Fnd.ORGANIZATION"
    uuid service_point_id FK
    varchar account_number UK
    varchar customer_class "RESIDENTIAL, COMMERCIAL, INDUSTRIAL, LIFELINE"
    boolean is_net_metering_enrolled
    varchar status "ACTIVE, DELINQUENT, DISCONNECTED, CLOSED"
    timestamptz activated_at
  }

  UTILITY_METER {
    uuid id PK
    uuid service_point_id FK
    varchar meter_serial_number UK
    varchar meter_type "SMART_AMI_2WAY, DIGITAL_1WAY, ANALOG_MANUAL"
    decimal multiplier_factor "CT/PT ratio"
    date installed_date
    date last_calibrated_date
    varchar status "ACTIVE, TAMPER_ALERT, FAULTY, RETIRED"
  }

  SERVICE_CONNECTION_POINT ||--o{ UTILITY_CUSTOMER_ACCOUNT : "billed_under"
  SERVICE_CONNECTION_POINT ||--o{ UTILITY_METER : "metered_by"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER (id)"]
    Fnd_ORG["ORGANIZATION (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    Ext_INTG["AMI_HEAD_END_SYSTEM (id)"]
  end

  subgraph Grid_V2 ["Customer & Meters V2"]
    UTILITY_CUSTOMER_ACCOUNT["UTILITY_CUSTOMER_ACCOUNT (user_id, organization_id)"]
    UTILITY_METER["UTILITY_METER (id)"]
  end

  UTILITY_CUSTOMER_ACCOUNT -->|user_id -> id| Fnd_USER
  UTILITY_CUSTOMER_ACCOUNT -->|organization_id -> id| Fnd_ORG
  UTILITY_METER -.->|remote connect/disconnect command| Ext_INTG

```

## Section: Smart Meter Telemetry & Consumption Reads

### `Interval Telemetry & Manual Meter Reads V1`

```mermaid
erDiagram
  METER_READING {
    uuid id PK
    uuid meter_id FK "Ref: UTILITY_METER"
    uuid read_by_user_id FK "Ref: Fnd.USER (Nullable for AMI)"
    varchar read_source "SMART_AMI_INTERVAL, FIELD_READER_OCR, CUSTOMER_SELF_SUBMIT"
    decimal import_kwh_or_volume "Grid consumption"
    decimal export_kwh_solar "Solar feed-in to grid"
    decimal peak_demand_kw
    decimal power_factor
    timestamptz interval_start_at
    timestamptz interval_end_at
    boolean is_estimated
  }

  METER_TAMPER_OR_EVENT {
    uuid id PK
    uuid meter_id FK "Ref: UTILITY_METER"
    varchar event_type "POWER_RESTORE, LAST_GASP_OUTAGE, REVERSE_FLOW, COVER_OPEN_TAMPER"
    varchar severity "INFO, WARNING, CRITICAL"
    timestamptz detected_at
  }

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_FILE["METER_OCR_PHOTO (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    Ops_LOG["AMI_TIMESERIES_STREAM (id)"]
  end

  subgraph Telemetry_V1 ["Meter Telemetry V1"]
    METER_READING["METER_READING (read_by_user_id)"]
    METER_TAMPER_OR_EVENT["METER_TAMPER_OR_EVENT (id)"]
  end

  METER_READING -->|read_by_user_id -> id| Fnd_USER
  METER_READING -.->|attaches meter dial photo| Utils_FILE
  METER_READING -.->|ingests 15-min interval stream| Ops_LOG
  METER_TAMPER_OR_EVENT -.->|ingests smart meter last-gasp| Ops_LOG

```

## Section: Tariff Schedules, Net Metering & Billing

### `Time-of-Use (TOU) Tariffs & Unbundled Utility Bills V1`

```mermaid
erDiagram
  UTILITY_TARIFF_SCHEDULE {
    uuid id PK
    varchar tariff_code UK "RES_TIERED, IND_TOU_HV, NET_METER_SOLAR"
    varchar tariff_name
    varchar customer_class
    varchar pricing_structure "FLAT_RATE, INCLINING_BLOCK_TIER, TIME_OF_USE"
    decimal fixed_monthly_service_charge
    decimal generation_rate_per_kwh
    decimal transmission_dist_rate_per_kwh
    decimal solar_export_credit_rate
    date effective_from
    boolean is_active
  }

  TARIFF_TOU_PERIOD {
    uuid id PK
    uuid tariff_id FK
    varchar period_label "PEAK, MID_PEAK, OFF_PEAK"
    time window_start_time
    time window_end_time
    decimal rate_multiplier
  }

  UTILITY_BILL_STATEMENT {
    uuid id PK
    uuid account_id FK "Ref: UTILITY_CUSTOMER_ACCOUNT"
    uuid tariff_id FK
    varchar bill_number UK
    date billing_period_start
    date billing_period_end
    date due_date
    decimal total_import_units
    decimal total_export_units
    decimal net_billable_units
    decimal energy_supply_charges
    decimal grid_transmission_charges
    decimal system_loss_and_vat_taxes
    decimal net_metering_credit_applied
    decimal total_amount_due
    varchar payment_status "DRAFT, ISSUED, PAID, PARTIALLY_PAID, OVERDUE"
  }

  UTILITY_TARIFF_SCHEDULE ||--o{ TARIFF_TOU_PERIOD : "defines_windows"
  UTILITY_TARIFF_SCHEDULE ||--o{ UTILITY_BILL_STATEMENT : "rates"

```

```mermaid
flowchart TD
  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_BILLING["PAYMENT_COLLECTION_RECEIPT (id)"]
    Utils_NOTIF["EBILL_DISCONNECTION_NOTICE (id)"]
    Utils_CFG["REGULATORY_PASS_THROUGH_RATE (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    Ext_SCHED["BILLING_CYCLE_BATCH_JOB (id)"]
  end

  subgraph Billing_V1 ["Tariff & Billing V1"]
    UTILITY_TARIFF_SCHEDULE["UTILITY_TARIFF_SCHEDULE (id)"]
    UTILITY_BILL_STATEMENT["UTILITY_BILL_STATEMENT (id)"]
  end

  UTILITY_TARIFF_SCHEDULE -.->|monthly fuel/generation pass-through| Utils_CFG
  UTILITY_BILL_STATEMENT -.->|processes OTC/online bill pay| Utils_BILLING
  UTILITY_BILL_STATEMENT -.->|sends e-SOA & past-due warnings| Utils_NOTIF
  UTILITY_BILL_STATEMENT -.->|runs cycle rating batch| Ext_SCHED

```

## Section: Outage Management (OMS) & Field Crew Dispatch

### `Grid Outages, Restoration & Lineman Dispatch V1`

```mermaid
erDiagram
  GRID_OUTAGE_INCIDENT {
    uuid id PK
    uuid feeder_id FK "Ref: DISTRIBUTION_FEEDER"
    varchar incident_number UK
    varchar outage_type "UNPLANNED_FAULT, SCHEDULED_MAINTENANCE, WEATHER_STORM, LOAD_SHEDDING"
    varchar root_cause "TRANSFORMER_BLOWN, VEGETATION_CONTACT, CABLE_DIG_IN, SUBSTATION_TRIP"
    int estimated_customers_affected
    timestamptz started_at
    timestamptz estimated_restoration_at
    timestamptz restored_at
    varchar status "DETECTED, CREW_ASSIGNED, ISOLATING_FAULT, RESTORED"
  }

  FIELD_CREW_DISPATCH {
    uuid id PK
    uuid outage_incident_id FK "Nullable"
    uuid service_point_id FK "Ref: SERVICE_CONNECTION_POINT (Nullable)"
    uuid lead_lineman_user_id FK "Ref: Fnd.USER"
    varchar work_order_number UK
    varchar job_type "OUTAGE_RESTORATION, NEW_METER_INSTALL, DISCONNECTION, RECONNECTION"
    timestamptz dispatched_at
    timestamptz completed_at
    text field_completion_notes
    varchar status "QUEUED, EN_ROUTE, ON_SITE, COMPLETED, CANCELLED"
  }

  GRID_OUTAGE_INCIDENT ||--o{ FIELD_CREW_DISPATCH : "dispatches"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_NOTIF["OUTAGE_ADVISORY_SMS (id)"]
    Utils_FILE["FIELD_REPAIR_PHOTO (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    Ext_MON["SCADA_OMS_TELEMETRY (id)"]
  end

  subgraph OMS_V1 ["Outage & Field Ops V1"]
    GRID_OUTAGE_INCIDENT["GRID_OUTAGE_INCIDENT (id)"]
    FIELD_CREW_DISPATCH["FIELD_CREW_DISPATCH (lead_lineman_user_id)"]
  end

  GRID_OUTAGE_INCIDENT -.->|ingests SCADA breaker trips| Ext_MON
  GRID_OUTAGE_INCIDENT -.->|broadcasts restoration ETA| Utils_NOTIF
  FIELD_CREW_DISPATCH -->|lead_lineman_user_id -> id| Fnd_USER
  FIELD_CREW_DISPATCH -.->|uploads pole/meter seal photos| Utils_FILE

```

## Section: Table Classification Summary

### `Base/Entity Tables V1`

```mermaid
flowchart TD
  subgraph Base_Entity ["Base / Entity Tables"]
    GRID_SUBSTATION["GRID_SUBSTATION"]
    DISTRIBUTION_FEEDER["DISTRIBUTION_FEEDER"]
    SERVICE_CONNECTION_POINT["SERVICE_CONNECTION_POINT"]
    UTILITY_CUSTOMER_ACCOUNT["UTILITY_CUSTOMER_ACCOUNT"]
    UTILITY_METER["UTILITY_METER"]
    METER_READING["METER_READING"]
    METER_TAMPER_OR_EVENT["METER_TAMPER_OR_EVENT"]
    TARIFF_TOU_PERIOD["TARIFF_TOU_PERIOD"]
    UTILITY_BILL_STATEMENT["UTILITY_BILL_STATEMENT"]
    GRID_OUTAGE_INCIDENT["GRID_OUTAGE_INCIDENT"]
    FIELD_CREW_DISPATCH["FIELD_CREW_DISPATCH"]
  end

```

### `Lookup Tables V1`

```mermaid
flowchart TD
  subgraph Lookup ["Lookup Tables"]
    UTILITY_TARIFF_SCHEDULE["UTILITY_TARIFF_SCHEDULE"]
  end

```

### `Junction Tables V1`

```mermaid
flowchart TD
  subgraph Junction ["Junction / Association Tables"]
    ACCOUNT_CONN_JUNC["UTILITY_CUSTOMER_ACCOUNT (Fnd.USER / Fnd.ORG <-> SERVICE_CONNECTION_POINT)"]
  end

```

## Section: Final

### `Final V1`

```mermaid
erDiagram
  GRID_SUBSTATION ||--|{ DISTRIBUTION_FEEDER : "steps_down_to"
  DISTRIBUTION_FEEDER ||--o{ SERVICE_CONNECTION_POINT : "supplies"
  SERVICE_CONNECTION_POINT ||--o{ UTILITY_CUSTOMER_ACCOUNT : "billed_under"
  SERVICE_CONNECTION_POINT ||--o{ UTILITY_METER : "metered_by"
  UTILITY_METER ||--o{ METER_READING : "records"
  UTILITY_METER ||--o{ METER_TAMPER_OR_EVENT : "emits"
  UTILITY_TARIFF_SCHEDULE ||--o{ TARIFF_TOU_PERIOD : "defines_windows"
  UTILITY_TARIFF_SCHEDULE ||--o{ UTILITY_BILL_STATEMENT : "rates"
  UTILITY_CUSTOMER_ACCOUNT ||--|{ UTILITY_BILL_STATEMENT : "receives"
  DISTRIBUTION_FEEDER ||--o{ GRID_OUTAGE_INCIDENT : "experiences"
  GRID_OUTAGE_INCIDENT ||--o{ FIELD_CREW_DISPATCH : "dispatches"
  SERVICE_CONNECTION_POINT ||--o{ FIELD_CREW_DISPATCH : "serviced_at"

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
    Utils_TAX["FRANCHISE_ZONE_TAG"]
    Utils_CFG["REGULATORY_PASS_THROUGH_RATE"]
    Utils_BILLING["PAYMENT_COLLECTION_RECEIPT"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    Ops_LOG["AMI_TIMESERIES_STREAM"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    Ext_SCHED["BILLING_CYCLE_BATCH_JOB"]
    Ext_INTG["AMI_HEAD_END_SYSTEM"]
    Ext_MON["SCADA_OMS_TELEMETRY"]
  end

  subgraph Energy_Core ["Energy & Utilities Domain Core"]
    GRID_SUBSTATION["GRID_SUBSTATION"]
    SERVICE_CONNECTION_POINT["SERVICE_CONNECTION_POINT"]
    UTILITY_CUSTOMER_ACCOUNT["UTILITY_CUSTOMER_ACCOUNT"]
    UTILITY_METER["UTILITY_METER"]
    METER_READING["METER_READING"]
    METER_TAMPER_OR_EVENT["METER_TAMPER_OR_EVENT"]
    UTILITY_TARIFF_SCHEDULE["UTILITY_TARIFF_SCHEDULE"]
    UTILITY_BILL_STATEMENT["UTILITY_BILL_STATEMENT"]
    GRID_OUTAGE_INCIDENT["GRID_OUTAGE_INCIDENT"]
    FIELD_CREW_DISPATCH["FIELD_CREW_DISPATCH"]
  end

  GRID_SUBSTATION -->|utility_org_id| Fnd_ORG
  SERVICE_CONNECTION_POINT -.-> Utils_TAX
  UTILITY_CUSTOMER_ACCOUNT -->|user_id, organization_id| Fnd_USER
  UTILITY_CUSTOMER_ACCOUNT -->|organization_id| Fnd_ORG
  UTILITY_METER -.-> Ext_INTG
  METER_READING -->|read_by_user_id| Fnd_USER
  METER_READING -.-> Utils_FILE
  METER_READING -.-> Ops_LOG
  METER_TAMPER_OR_EVENT -.-> Ops_LOG
  UTILITY_TARIFF_SCHEDULE -.-> Utils_CFG
  UTILITY_BILL_STATEMENT -.-> Utils_BILLING
  UTILITY_BILL_STATEMENT -.-> Utils_NOTIF
  UTILITY_BILL_STATEMENT -.-> Ext_SCHED
  GRID_OUTAGE_INCIDENT -.-> Ext_MON
  GRID_OUTAGE_INCIDENT -.-> Utils_NOTIF
  FIELD_CREW_DISPATCH -->|lead_lineman_user_id| Fnd_USER
  FIELD_CREW_DISPATCH -.-> Utils_FILE

```
