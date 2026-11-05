# Automotive

## Section: Vehicle Catalog, Trims & VIN Inventory

### `Models, Trims & Dealership VIN Units V1`

```mermaid
erDiagram
  VEHICLE_MODEL_TRIM {
    uuid id PK
    varchar model_code UK "SEDAN-2026-HYB, SUV-4X4-LTD, EV-LR-AWD"
    varchar make_brand
    varchar model_name
    int model_year
    varchar trim_level "BASE, SPORT, TOURING, LIMITED"
    varchar powertrain_type "ICE_GASOLINE, DIESEL, HYBRID_HEV, PHEV, BEV_ELECTRIC"
    varchar transmission_type "AUTOMATIC, CVT, DCT, MANUAL, SINGLE_SPEED_EV"
    decimal base_msrp
    char currency_code
  }

  VEHICLE_UNIT {
    uuid id PK
    uuid model_trim_id FK
    uuid owner_user_id FK "Ref: Fnd.USER (Nullable while in dealer stock)"
    uuid holding_dealer_org_id FK "Ref: Fnd.ORGANIZATION"
    varchar vin UK "17-char ISO 3779 VIN"
    varchar engine_or_motor_serial UK
    varchar plate_number "Nullable before LTO/DMV registration"
    varchar exterior_color
    varchar interior_trim_color
    int odometer_km
    varchar lifecycle_status "IN_TRANSIT, DEALER_STOCK, RESERVED, SOLD_ACTIVE, SALVAGE"
    date warranty_start_date
    date warranty_end_date
  }

  VEHICLE_MODEL_TRIM ||--o{ VEHICLE_UNIT : "instantiates"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER (id)"]
    Fnd_ORG["ORGANIZATION (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_TAX["BODY_STYLE_TAG (id)"]
    Utils_FILE["BROCHURE_SPEC_SHEET (id)"]
  end

  subgraph Catalog_V1 ["Vehicle Catalog V1"]
    VEHICLE_MODEL_TRIM["VEHICLE_MODEL_TRIM (id)"]
    VEHICLE_UNIT["VEHICLE_UNIT (owner_user_id, holding_dealer_org_id)"]
  end

  VEHICLE_MODEL_TRIM -.->|SUV, Sedan, Pickup, EV tags| Utils_TAX
  VEHICLE_MODEL_TRIM -.->|spec sheets & 360 renders| Utils_FILE
  VEHICLE_UNIT -->|owner_user_id -> id| Fnd_USER
  VEHICLE_UNIT -->|holding_dealer_org_id -> id| Fnd_ORG

```

## Section: Dealership Retail, Test Drives & Vehicle Sales

### `Test Drive Bookings, Sales Orders & Trade-Ins V1`

```mermaid
erDiagram
  TEST_DRIVE_APPOINTMENT {
    uuid id PK
    uuid vehicle_unit_id FK "Ref: VEHICLE_UNIT"
    uuid prospect_user_id FK "Ref: Fnd.USER"
    uuid sales_consultant_id FK "Ref: Fnd.USER"
    uuid dealer_org_id FK "Ref: Fnd.ORGANIZATION"
    timestamptz scheduled_at
    varchar driver_license_verified_ref
    varchar status "BOOKED, COMPLETED, NO_SHOW, CANCELLED"
    text prospect_feedback
  }

  VEHICLE_SALES_ORDER {
    uuid id PK
    uuid vehicle_unit_id FK "Ref: VEHICLE_UNIT"
    uuid buyer_user_id FK "Ref: Fnd.USER"
    uuid dealer_org_id FK "Ref: Fnd.ORGANIZATION"
    uuid sales_consultant_id FK "Ref: Fnd.USER"
    varchar order_number UK
    decimal agreed_vehicle_price
    decimal trade_in_allowance
    decimal registration_and_taxes
    decimal net_payable_amount
    varchar payment_mode "CASH, IN_HOUSE_FINANCING, BANK_AUTO_LOAN"
    varchar status "QUOTE, DEPOSIT_PAID, FINANCING_APPROVED, DELIVERED, CANCELLED"
    timestamptz delivered_at
  }

  TRADE_IN_APPRAISAL {
    uuid id PK
    uuid sales_order_id FK
    varchar trade_in_vin
    varchar make_model_year
    int appraised_odometer_km
    varchar condition_grade "EXCELLENT, GOOD, FAIR, ROUGH"
    decimal offered_trade_in_value
  }

  VEHICLE_SALES_ORDER ||--o| TRADE_IN_APPRAISAL : "offsets_with"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER (id)"]
    Fnd_ORG["ORGANIZATION (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_BILLING["RESERVATION_DEPOSIT_INVOICE (id)"]
    Utils_FILE["SALES_INVOICE_ORCR_DOC (id)"]
  end

  subgraph Sales_V1 ["Dealership Sales V1"]
    TEST_DRIVE_APPOINTMENT["TEST_DRIVE_APPOINTMENT (prospect_user_id, sales_consultant_id, dealer_org_id)"]
    VEHICLE_SALES_ORDER["VEHICLE_SALES_ORDER (buyer_user_id, dealer_org_id, sales_consultant_id)"]
  end

  TEST_DRIVE_APPOINTMENT -->|prospect_user_id, sales_consultant_id -> id| Fnd_USER
  TEST_DRIVE_APPOINTMENT -->|dealer_org_id -> id| Fnd_ORG
  VEHICLE_SALES_ORDER -->|buyer_user_id, sales_consultant_id -> id| Fnd_USER
  VEHICLE_SALES_ORDER -->|dealer_org_id -> id| Fnd_ORG
  VEHICLE_SALES_ORDER -.->|collects downpayment| Utils_BILLING
  VEHICLE_SALES_ORDER -.->|stores deed of sale & registration| Utils_FILE

```

## Section: Aftersales Service, Repair Orders & Parts

### `Service Bays, Repair Orders (RO) & Spare Parts V1`

```mermaid
erDiagram
  SERVICE_BAY {
    uuid id PK
    uuid service_center_org_id FK "Ref: Fnd.ORGANIZATION"
    varchar bay_code UK "BAY-01, ALIGN-02, EV-HIGHVOLT-01"
    varchar bay_specialty "EXPRESS_PMS, GENERAL_REPAIR, BODY_PAINT, EV_DIAGNOSTICS"
    varchar status "AVAILABLE, OCCUPIED, OUT_OF_SERVICE"
  }

  REPAIR_ORDER {
    uuid id PK
    uuid vehicle_unit_id FK "Ref: VEHICLE_UNIT"
    uuid customer_user_id FK "Ref: Fnd.USER"
    uuid service_advisor_id FK "Ref: Fnd.USER"
    uuid assigned_bay_id FK
    varchar ro_number UK
    int intake_odometer_km
    varchar service_type "PREVENTIVE_PMS, WARRANTY_REPAIR, COLLISION_BODY, RECALL_CAMPAIGN"
    text customer_concern_notes
    decimal total_labor_charge
    decimal total_parts_charge
    varchar status "APPOINTMENT, CHECKED_IN, DIAGNOSING, IN_REPAIR, QC_ROADTEST, READY_FOR_PICKUP, CLOSED"
    timestamptz checked_in_at
    timestamptz completed_at
  }

  SPARE_PART_CATALOG {
    uuid id PK
    varchar oem_part_number UK
    varchar part_name
    varchar category "FILTERS, BRAKES, SUSPENSION, EV_BATTERY_MODULE, BODY_PANEL"
    decimal unit_retail_price
    int stock_on_hand
  }

  REPAIR_ORDER_LINE_ITEM {
    uuid id PK
    uuid repair_order_id FK
    uuid spare_part_id FK "Nullable for labor-only line"
    varchar line_type "LABOR_OP, SPARE_PART, SUBLET_WORK"
    varchar description
    decimal quantity_or_hours
    decimal unit_price
    boolean is_covered_by_warranty
  }

  SERVICE_BAY ||--o{ REPAIR_ORDER : "hosts"
  REPAIR_ORDER ||--|{ REPAIR_ORDER_LINE_ITEM : "itemizes"
  SPARE_PART_CATALOG ||--o{ REPAIR_ORDER_LINE_ITEM : "consumed_in"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER (id)"]
    Fnd_ORG["ORGANIZATION (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_NOTIF["SERVICE_READY_SMS_ALERT (id)"]
    Utils_BILLING["SERVICE_RO_INVOICE (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    Ops_AUDIT["DIGITAL_SERVICE_BOOK_AUDIT (id)"]
  end

  subgraph Aftersales_V1 ["Aftersales Service V1"]
    SERVICE_BAY["SERVICE_BAY (service_center_org_id)"]
    REPAIR_ORDER["REPAIR_ORDER (customer_user_id, service_advisor_id)"]
  end

  SERVICE_BAY -->|service_center_org_id -> id| Fnd_ORG
  REPAIR_ORDER -->|customer_user_id, service_advisor_id -> id| Fnd_USER
  REPAIR_ORDER -.->|notifies owner when ready| Utils_NOTIF
  REPAIR_ORDER -.->|bills non-warranty charges| Utils_BILLING
  REPAIR_ORDER -.->|logs permanent VIN service history| Ops_AUDIT

```

## Section: Connected Car Telematics, Recalls & OTA Updates

### `Vehicle Telemetry, DTC Faults & OTA Firmware Campaigns V1`

```mermaid
erDiagram
  VEHICLE_TELEMETRY_SNAPSHOT {
    uuid id PK
    uuid vehicle_unit_id FK "Ref: VEHICLE_UNIT"
    decimal latitude
    decimal longitude
    int speed_kph
    int odometer_km
    decimal fuel_or_soc_battery_pct
    decimal battery_voltage_12v
    varchar active_dtc_codes "JSON array e.g. P0300, U0100"
    timestamptz recorded_at
  }

  RECALL_OR_OTA_CAMPAIGN {
    uuid id PK
    varchar campaign_code UK "OTA-INFOTAIN-4.2, RECALL-AIRBAG-26A"
    varchar campaign_type "OTA_SOFTWARE_UPDATE, SAFETY_RECALL"
    varchar target_model_code
    varchar title
    text release_notes_or_remedy
    boolean is_mandatory_safety
    date issued_date
  }

  VEHICLE_CAMPAIGN_STATUS {
    uuid id PK
    uuid vehicle_unit_id FK "Ref: VEHICLE_UNIT"
    uuid campaign_id FK
    varchar execution_status "PENDING, NOTIFIED, DOWNLOADING, INSTALLED_OR_REMEDIED, FAILED"
    timestamptz updated_at
  }

  RECALL_OR_OTA_CAMPAIGN ||--o{ VEHICLE_CAMPAIGN_STATUS : "targets"

```

```mermaid
flowchart TD
  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_NOTIF["RECALL_OWNER_NOTICE (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    Ops_LOG["CANBUS_TELEMETRY_STREAM (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    Ext_INTG["CONNECTED_TCU_OTA_GATEWAY (id)"]
  end

  subgraph Connected_V1 ["Connected Car & OTA V1"]
    VEHICLE_TELEMETRY_SNAPSHOT["VEHICLE_TELEMETRY_SNAPSHOT (id)"]
    VEHICLE_CAMPAIGN_STATUS["VEHICLE_CAMPAIGN_STATUS (id)"]
  end

  VEHICLE_TELEMETRY_SNAPSHOT -.->|ingests TCU MQTT packets| Ops_LOG
  VEHICLE_CAMPAIGN_STATUS -.->|pushes firmware binary to head-unit| Ext_INTG
  VEHICLE_CAMPAIGN_STATUS -.->|sends safety recall notices| Utils_NOTIF

```

## Section: Table Classification Summary

### `Base/Entity Tables V1`

```mermaid
flowchart TD
  subgraph Base_Entity ["Base / Entity Tables"]
    VEHICLE_UNIT["VEHICLE_UNIT"]
    TEST_DRIVE_APPOINTMENT["TEST_DRIVE_APPOINTMENT"]
    VEHICLE_SALES_ORDER["VEHICLE_SALES_ORDER"]
    TRADE_IN_APPRAISAL["TRADE_IN_APPRAISAL"]
    SERVICE_BAY["SERVICE_BAY"]
    REPAIR_ORDER["REPAIR_ORDER"]
    REPAIR_ORDER_LINE_ITEM["REPAIR_ORDER_LINE_ITEM"]
    VEHICLE_TELEMETRY_SNAPSHOT["VEHICLE_TELEMETRY_SNAPSHOT"]
    VEHICLE_CAMPAIGN_STATUS["VEHICLE_CAMPAIGN_STATUS"]
  end

```

### `Lookup Tables V1`

```mermaid
flowchart TD
  subgraph Lookup ["Lookup Tables"]
    VEHICLE_MODEL_TRIM["VEHICLE_MODEL_TRIM"]
    SPARE_PART_CATALOG["SPARE_PART_CATALOG"]
    RECALL_OR_OTA_CAMPAIGN["RECALL_OR_OTA_CAMPAIGN"]
  end

```

### `Junction Tables V1`

```mermaid
flowchart TD
  subgraph Junction ["Junction / Association Tables"]
    VEHICLE_CAMPAIGN_JUNC["VEHICLE_CAMPAIGN_STATUS (VEHICLE_UNIT <-> RECALL_OR_OTA_CAMPAIGN)"]
  end

```

## Section: Final

### `Final V1`

```mermaid
erDiagram
  VEHICLE_MODEL_TRIM ||--o{ VEHICLE_UNIT : "instantiates"
  VEHICLE_UNIT ||--o{ TEST_DRIVE_APPOINTMENT : "booked_for"
  VEHICLE_UNIT ||--o{ VEHICLE_SALES_ORDER : "sold_via"
  VEHICLE_SALES_ORDER ||--o| TRADE_IN_APPRAISAL : "offsets_with"
  VEHICLE_UNIT ||--o{ REPAIR_ORDER : "serviced_via"
  SERVICE_BAY ||--o{ REPAIR_ORDER : "hosts"
  REPAIR_ORDER ||--|{ REPAIR_ORDER_LINE_ITEM : "itemizes"
  SPARE_PART_CATALOG ||--o{ REPAIR_ORDER_LINE_ITEM : "consumed_in"
  VEHICLE_UNIT ||--o{ VEHICLE_TELEMETRY_SNAPSHOT : "emits"
  VEHICLE_UNIT ||--o{ VEHICLE_CAMPAIGN_STATUS : "enrolled_in"
  RECALL_OR_OTA_CAMPAIGN ||--o{ VEHICLE_CAMPAIGN_STATUS : "targets"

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
    Utils_TAX["BODY_STYLE_TAG"]
    Utils_BILLING["DEALER_SERVICE_INVOICE"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    Ops_AUDIT["DIGITAL_SERVICE_BOOK_AUDIT"]
    Ops_LOG["CANBUS_TELEMETRY_STREAM"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    Ext_INTG["CONNECTED_TCU_OTA_GATEWAY"]
  end

  subgraph Automotive_Core ["Automotive Domain Core"]
    VEHICLE_MODEL_TRIM["VEHICLE_MODEL_TRIM"]
    VEHICLE_UNIT["VEHICLE_UNIT"]
    TEST_DRIVE_APPOINTMENT["TEST_DRIVE_APPOINTMENT"]
    VEHICLE_SALES_ORDER["VEHICLE_SALES_ORDER"]
    SERVICE_BAY["SERVICE_BAY"]
    REPAIR_ORDER["REPAIR_ORDER"]
    VEHICLE_TELEMETRY_SNAPSHOT["VEHICLE_TELEMETRY_SNAPSHOT"]
    VEHICLE_CAMPAIGN_STATUS["VEHICLE_CAMPAIGN_STATUS"]
  end

  VEHICLE_MODEL_TRIM -.-> Utils_TAX
  VEHICLE_MODEL_TRIM -.-> Utils_FILE
  VEHICLE_UNIT -->|owner_user_id| Fnd_USER
  VEHICLE_UNIT -->|holding_dealer_org_id| Fnd_ORG
  TEST_DRIVE_APPOINTMENT -->|prospect_id, consultant_id| Fnd_USER
  TEST_DRIVE_APPOINTMENT -->|dealer_org_id| Fnd_ORG
  VEHICLE_SALES_ORDER -->|buyer_id, consultant_id| Fnd_USER
  VEHICLE_SALES_ORDER -->|dealer_org_id| Fnd_ORG
  VEHICLE_SALES_ORDER -.-> Utils_BILLING
  VEHICLE_SALES_ORDER -.-> Utils_FILE
  SERVICE_BAY -->|service_center_org_id| Fnd_ORG
  REPAIR_ORDER -->|customer_id, advisor_id| Fnd_USER
  REPAIR_ORDER -.-> Utils_NOTIF
  REPAIR_ORDER -.-> Utils_BILLING
  REPAIR_ORDER -.-> Ops_AUDIT
  VEHICLE_TELEMETRY_SNAPSHOT -.-> Ops_LOG
  VEHICLE_CAMPAIGN_STATUS -.-> Ext_INTG
  VEHICLE_CAMPAIGN_STATUS -.-> Utils_NOTIF

```
