# Logistics

## Section: Shipments, Parcels & Rate Cards

### `Waybills & Parcel Manifests V1`

```mermaid
erDiagram
  SERVICE_TIER {
    uuid id PK
    varchar code UK "SAME_DAY, NEXT_DAY_AIR, STANDARD_GROUND, LTL_FREIGHT"
    varchar name
    int estimated_transit_hours
    decimal base_rate
    decimal per_kg_rate
  }

  SHIPMENT {
    uuid id PK
    uuid shipper_org_id FK "Ref: Fnd.ORGANIZATION"
    uuid created_by_user_id FK "Ref: Fnd.USER"
    uuid service_tier_id FK
    varchar tracking_number UK
    varchar origin_address
    varchar destination_address
    varchar recipient_name
    varchar recipient_phone
    decimal declared_value
    char currency_code
    varchar status "CREATED, PICKED_UP, IN_TRANSIT, OUT_FOR_DELIVERY, DELIVERED, RETURNED"
    timestamptz created_at
  }

  PARCEL {
    uuid id PK
    uuid shipment_id FK
    varchar barcode_sku UK
    decimal weight_kg
    decimal length_cm
    decimal width_cm
    decimal height_cm
    decimal volumetric_weight_kg
    boolean is_fragile
    boolean is_hazmat
  }

  SERVICE_TIER ||--o{ SHIPMENT : "defines_sla"
  SHIPMENT ||--|{ PARCEL : "contains"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER (id)"]
    Fnd_ORG["ORGANIZATION (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_BILLING["SHIPPING_CHARGE (id)"]
    Utils_NOTIF["TRACKING_SMS_EMAIL (id)"]
  end

  subgraph Shipment_V1 ["Shipments V1"]
    SHIPMENT["SHIPMENT (shipper_org_id, created_by_user_id)"]
  end

  SHIPMENT -->|shipper_org_id -> id| Fnd_ORG
  SHIPMENT -->|created_by_user_id -> id| Fnd_USER
  SHIPMENT -.->|generates freight bill| Utils_BILLING
  SHIPMENT -.->|triggers status alerts| Utils_NOTIF

```

### `Tracking Checkpoints & Exceptions V2`

```mermaid
erDiagram
  SHIPMENT {
    uuid id PK
    varchar tracking_number UK
    varchar status
  }

  TRACKING_EVENT {
    uuid id PK
    uuid shipment_id FK
    uuid parcel_id FK "Nullable"
    uuid facility_id FK "Ref: WAREHOUSE_HUB"
    varchar event_code "SCAN_ORIGIN, LINEHAUL_DEPART, HUB_ARRIVAL, EXCEPTION_DELAY"
    varchar location_label
    decimal latitude
    decimal longitude
    text remarks
    timestamptz scanned_at
  }

  DELIVERY_EXCEPTION {
    uuid id PK
    uuid shipment_id FK
    varchar exception_type "BAD_ADDRESS, RECIPIENT_UNAVAILABLE, DAMAGED, WEATHER_HOLD"
    varchar resolution_action "REATTEMPT, RETURN_TO_SENDER, HOLD_AT_HUB"
    boolean is_resolved
    timestamptz raised_at
  }

  SHIPMENT ||--|{ TRACKING_EVENT : "logs_journey"
  SHIPMENT ||--o{ DELIVERY_EXCEPTION : "flags"

```

```mermaid
flowchart TD
  subgraph Ops ["Operational Tracking (Ops)"]
    Ops_LOG["EVENT_STREAM_LOG (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    Ext_INTG["CARRIER_EDI_WEBHOOK (id)"]
  end

  subgraph Shipment_V2 ["Shipments V2"]
    TRACKING_EVENT["TRACKING_EVENT (id)"]
  end

  TRACKING_EVENT -.->|ingests partner scans| Ext_INTG
  TRACKING_EVENT -.->|indexes timeline| Ops_LOG

```

## Section: Warehouse Management (WMS) & Inventory

### `Fulfillment Hubs, Bins & Stock V1`

```mermaid
erDiagram
  WAREHOUSE_HUB {
    uuid id PK
    uuid operator_org_id FK "Ref: Fnd.ORGANIZATION"
    varchar hub_code UK "MNL-HUB-01, LAX-FC-02"
    varchar hub_name
    varchar hub_type "FULFILLMENT_CENTER, SORTATION_HUB, CROSS_DOCK"
    varchar address
    decimal latitude
    decimal longitude
    boolean is_active
  }

  STORAGE_BIN {
    uuid id PK
    uuid warehouse_id FK
    varchar bin_code UK "AISLE-A-RACK-04-SHELF-2"
    varchar zone_type "AMBIENT, COLD_CHAIN, HIGH_VALUE_CAGE"
    decimal max_weight_kg
    boolean is_occupied
  }

  INVENTORY_ITEM {
    uuid id PK
    uuid merchant_org_id FK "Ref: Fnd.ORGANIZATION"
    uuid warehouse_id FK
    uuid bin_id FK
    varchar merchant_sku
    varchar item_name
    int quantity_on_hand
    int quantity_reserved
    varchar lot_batch_number
    date expiry_date
  }

  WAREHOUSE_HUB ||--|{ STORAGE_BIN : "subdivides_into"
  WAREHOUSE_HUB ||--o{ INVENTORY_ITEM : "houses"
  STORAGE_BIN ||--o{ INVENTORY_ITEM : "stores"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_ORG["ORGANIZATION (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_TAX["PRODUCT_CATEGORY (id)"]
  end

  subgraph WMS_V1 ["Warehouse V1"]
    WAREHOUSE_HUB["WAREHOUSE_HUB (operator_org_id)"]
    INVENTORY_ITEM["INVENTORY_ITEM (merchant_org_id)"]
  end

  WAREHOUSE_HUB -->|operator_org_id -> id| Fnd_ORG
  INVENTORY_ITEM -->|merchant_org_id -> id| Fnd_ORG
  INVENTORY_ITEM -.->|classifies goods| Utils_TAX

```

### `Pick, Pack & Dispatch Waves V2`

```mermaid
erDiagram
  FULFILLMENT_ORDER {
    uuid id PK
    uuid shipment_id FK "Ref: SHIPMENT"
    uuid warehouse_id FK "Ref: WAREHOUSE_HUB"
    uuid assigned_picker_id FK "Ref: Fnd.USER"
    varchar order_number UK
    varchar fulfillment_status "PENDING_PICK, PICKING, PACKED, HANDED_TO_CARRIER"
    timestamptz sla_cutoff_at
  }

  FULFILLMENT_LINE_ITEM {
    uuid id PK
    uuid fulfillment_order_id FK
    uuid inventory_item_id FK "Ref: INVENTORY_ITEM"
    int quantity_requested
    int quantity_picked
    boolean is_verified_scanned
  }

  FULFILLMENT_ORDER ||--|{ FULFILLMENT_LINE_ITEM : "allocates"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    Ops_AUDIT["STOCK_MOVEMENT_AUDIT (id)"]
  end

  subgraph WMS_V2 ["Warehouse V2"]
    FULFILLMENT_ORDER["FULFILLMENT_ORDER (assigned_picker_id)"]
    FULFILLMENT_LINE_ITEM["FULFILLMENT_LINE_ITEM (id)"]
  end

  FULFILLMENT_ORDER -->|assigned_picker_id -> id| Fnd_USER
  FULFILLMENT_LINE_ITEM -.->|deducts stock audit| Ops_AUDIT

```

## Section: Fleet Management, Routing & Last-Mile POD

### `Vehicles, Drivers & Route Manifests V1`

```mermaid
erDiagram
  FLEET_VEHICLE {
    uuid id PK
    uuid carrier_org_id FK "Ref: Fnd.ORGANIZATION"
    varchar plate_number UK
    varchar vin UK
    varchar vehicle_type "MOTORCYCLE, CARGO_VAN, BOX_TRUCK, SEMI_TRAILER"
    decimal max_payload_kg
    decimal max_volume_cbm
    varchar status "AVAILABLE, ON_ROUTE, MAINTENANCE, RETIRED"
  }

  DRIVER_PROFILE {
    uuid id PK
    uuid user_id FK "Ref: Fnd.USER"
    varchar license_number UK
    varchar license_class
    date license_expiry
    varchar duty_status "OFF_DUTY, AVAILABLE, DRIVING"
  }

  DELIVERY_ROUTE {
    uuid id PK
    uuid origin_hub_id FK "Ref: WAREHOUSE_HUB"
    uuid vehicle_id FK
    uuid driver_id FK
    date route_date
    decimal planned_distance_km
    int estimated_duration_mins
    varchar route_status "PLANNED, DISPATCHED, IN_PROGRESS, COMPLETED"
  }

  ROUTE_STOP {
    uuid id PK
    uuid route_id FK
    uuid shipment_id FK "Ref: SHIPMENT"
    int stop_sequence
    varchar stop_type "PICKUP, DROPOFF, HUB_TRANSFER"
    timestamptz eta_window_start
    timestamptz eta_window_end
    timestamptz actual_arrival_at
    varchar stop_status "PENDING, ARRIVED, COMPLETED, SKIPPED"
  }

  FLEET_VEHICLE ||--o{ DELIVERY_ROUTE : "assigned_to"
  DRIVER_PROFILE ||--o{ DELIVERY_ROUTE : "operates"
  DELIVERY_ROUTE ||--|{ ROUTE_STOP : "sequences"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER (id)"]
    Fnd_ORG["ORGANIZATION (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    Ext_SCHED["ROUTE_OPTIMIZER_JOB (id)"]
    Ext_MON["GPS_TELEMETRY_STREAM (id)"]
  end

  subgraph Fleet_V1 ["Fleet & Routing V1"]
    FLEET_VEHICLE["FLEET_VEHICLE (carrier_org_id)"]
    DRIVER_PROFILE["DRIVER_PROFILE (user_id)"]
    DELIVERY_ROUTE["DELIVERY_ROUTE (id)"]
  end

  FLEET_VEHICLE -->|carrier_org_id -> id| Fnd_ORG
  DRIVER_PROFILE -->|user_id -> id| Fnd_USER
  DELIVERY_ROUTE -.->|VRP solver| Ext_SCHED
  FLEET_VEHICLE -.->|live location ping| Ext_MON

```

### `Electronic Proof of Delivery (ePOD) & COD V2`

```mermaid
erDiagram
  ROUTE_STOP {
    uuid id PK
    int stop_sequence
    varchar stop_status
  }

  PROOF_OF_DELIVERY {
    uuid id PK
    uuid route_stop_id FK
    uuid shipment_id FK "Ref: SHIPMENT"
    varchar receiver_name
    varchar receiver_relationship "SELF, GUARD, RECEPTION, NEIGHBOR"
    varchar signature_image_url
    varchar photo_proof_url
    decimal dropoff_latitude
    decimal dropoff_longitude
    decimal cod_amount_collected
    varchar cod_payment_mode "NONE, CASH, QR_INSTANT"
    timestamptz delivered_at
  }

  ROUTE_STOP ||--o| PROOF_OF_DELIVERY : "confirmed_by"

```

```mermaid
flowchart TD
  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_FILE["POD_PHOTO_SIGNATURE (id)"]
    Utils_BILLING["COD_REMITTANCE_LEDGER (id)"]
  end

  subgraph Fleet_V2 ["Fleet & Routing V2"]
    PROOF_OF_DELIVERY["PROOF_OF_DELIVERY (id)"]
  end

  PROOF_OF_DELIVERY -.->|stores photo/sig| Utils_FILE
  PROOF_OF_DELIVERY -.->|reconciles cash collected| Utils_BILLING

```

## Section: Cross-Border Freight & Customs Brokerage

### `Commercial Invoices & Customs Declarations V1`

```mermaid
erDiagram
  CUSTOMS_DECLARATION {
    uuid id PK
    uuid shipment_id FK "Ref: SHIPMENT"
    varchar declaration_number UK
    varchar incoterm "DDP, DAP, FOB, CIF, EXW"
    char origin_country_code "ISO 3166-1"
    char destination_country_code
    decimal total_customs_value
    decimal assessed_duties_amount
    decimal assessed_vat_gst_amount
    varchar clearance_status "SUBMITTED, HELD_FOR_INSPECTION, CLEARED, REJECTED"
    timestamptz cleared_at
  }

  CUSTOMS_LINE_ITEM {
    uuid id PK
    uuid declaration_id FK
    varchar hs_tariff_code "Harmonized System 6-10 digit"
    varchar item_description
    int quantity
    decimal unit_value
    decimal net_weight_kg
    char country_of_manufacture
  }

  CUSTOMS_DECLARATION ||--|{ CUSTOMS_LINE_ITEM : "declares"

```

```mermaid
flowchart TD
  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_FILE["BILL_OF_LADING_DOC (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    Ext_INTG["CUSTOMS_EDI_PORTAL (id)"]
  end

  subgraph Customs_V1 ["Cross-Border V1"]
    CUSTOMS_DECLARATION["CUSTOMS_DECLARATION (id)"]
  end

  CUSTOMS_DECLARATION -.->|attaches AWB / B/L| Utils_FILE
  CUSTOMS_DECLARATION -.->|submits manifest| Ext_INTG

```

## Section: Table Classification Summary

### `Base/Entity Tables V1`

```mermaid
flowchart TD
  subgraph Base_Entity ["Base / Entity Tables"]
    SHIPMENT["SHIPMENT"]
    PARCEL["PARCEL"]
    TRACKING_EVENT["TRACKING_EVENT"]
    DELIVERY_EXCEPTION["DELIVERY_EXCEPTION"]
    WAREHOUSE_HUB["WAREHOUSE_HUB"]
    STORAGE_BIN["STORAGE_BIN"]
    INVENTORY_ITEM["INVENTORY_ITEM"]
    FULFILLMENT_ORDER["FULFILLMENT_ORDER"]
    FULFILLMENT_LINE_ITEM["FULFILLMENT_LINE_ITEM"]
    FLEET_VEHICLE["FLEET_VEHICLE"]
    DRIVER_PROFILE["DRIVER_PROFILE"]
    DELIVERY_ROUTE["DELIVERY_ROUTE"]
    ROUTE_STOP["ROUTE_STOP"]
    PROOF_OF_DELIVERY["PROOF_OF_DELIVERY"]
    CUSTOMS_DECLARATION["CUSTOMS_DECLARATION"]
    CUSTOMS_LINE_ITEM["CUSTOMS_LINE_ITEM"]
  end

```

### `Lookup Tables V1`

```mermaid
flowchart TD
  subgraph Lookup ["Lookup Tables"]
    SERVICE_TIER["SERVICE_TIER"]
  end

```

### `Junction Tables V1`

```mermaid
flowchart TD
  subgraph Junction ["Junction / Association Tables"]
    FULFILLMENT_LINE_JUNC["FULFILLMENT_LINE_ITEM (FULFILLMENT_ORDER <-> INVENTORY_ITEM)"]
    ROUTE_STOP_JUNC["ROUTE_STOP (DELIVERY_ROUTE <-> SHIPMENT)"]
  end

```

## Section: Final

### `Final V1`

```mermaid
erDiagram
  SERVICE_TIER ||--o{ SHIPMENT : "defines_sla"
  SHIPMENT ||--|{ PARCEL : "contains"
  SHIPMENT ||--|{ TRACKING_EVENT : "logs_journey"
  SHIPMENT ||--o{ DELIVERY_EXCEPTION : "flags"
  WAREHOUSE_HUB ||--o{ TRACKING_EVENT : "scans_at"
  WAREHOUSE_HUB ||--|{ STORAGE_BIN : "subdivides"
  WAREHOUSE_HUB ||--o{ INVENTORY_ITEM : "houses"
  STORAGE_BIN ||--o{ INVENTORY_ITEM : "stores"
  SHIPMENT ||--o| FULFILLMENT_ORDER : "fulfilled_by"
  WAREHOUSE_HUB ||--o{ FULFILLMENT_ORDER : "processes"
  FULFILLMENT_ORDER ||--|{ FULFILLMENT_LINE_ITEM : "allocates"
  INVENTORY_ITEM ||--o{ FULFILLMENT_LINE_ITEM : "picked_from"
  WAREHOUSE_HUB ||--o{ DELIVERY_ROUTE : "dispatches"
  FLEET_VEHICLE ||--o{ DELIVERY_ROUTE : "assigned_to"
  DRIVER_PROFILE ||--o{ DELIVERY_ROUTE : "operates"
  DELIVERY_ROUTE ||--|{ ROUTE_STOP : "sequences"
  SHIPMENT ||--o{ ROUTE_STOP : "scheduled_on"
  ROUTE_STOP ||--o| PROOF_OF_DELIVERY : "confirmed_by"
  SHIPMENT ||--o| PROOF_OF_DELIVERY : "completed_by"
  SHIPMENT ||--o| CUSTOMS_DECLARATION : "cleared_via"
  CUSTOMS_DECLARATION ||--|{ CUSTOMS_LINE_ITEM : "declares"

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
    Utils_BILLING["FREIGHT_COD_BILLING"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    Ops_AUDIT["AUDIT_LOG"]
    Ops_LOG["EVENT_STREAM_LOG"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    Ext_SCHED["ROUTE_OPTIMIZER_JOB"]
    Ext_INTG["CARRIER_CUSTOMS_EDI"]
    Ext_MON["GPS_TELEMETRY_STREAM"]
  end

  subgraph Logistics_Core ["Logistics Domain Core"]
    SHIPMENT["SHIPMENT"]
    TRACKING_EVENT["TRACKING_EVENT"]
    WAREHOUSE_HUB["WAREHOUSE_HUB"]
    INVENTORY_ITEM["INVENTORY_ITEM"]
    FULFILLMENT_ORDER["FULFILLMENT_ORDER"]
    FLEET_VEHICLE["FLEET_VEHICLE"]
    DRIVER_PROFILE["DRIVER_PROFILE"]
    DELIVERY_ROUTE["DELIVERY_ROUTE"]
    PROOF_OF_DELIVERY["PROOF_OF_DELIVERY"]
    CUSTOMS_DECLARATION["CUSTOMS_DECLARATION"]
  end

  SHIPMENT -->|shipper_org_id| Fnd_ORG
  SHIPMENT -->|created_by_user_id| Fnd_USER
  SHIPMENT -.-> Utils_BILLING
  SHIPMENT -.-> Utils_NOTIF
  TRACKING_EVENT -.-> Ext_INTG
  TRACKING_EVENT -.-> Ops_LOG
  WAREHOUSE_HUB -->|operator_org_id| Fnd_ORG
  INVENTORY_ITEM -->|merchant_org_id| Fnd_ORG
  INVENTORY_ITEM -.-> Utils_TAX
  FULFILLMENT_ORDER -->|assigned_picker_id| Fnd_USER
  FULFILLMENT_ORDER -.-> Ops_AUDIT
  FLEET_VEHICLE -->|carrier_org_id| Fnd_ORG
  FLEET_VEHICLE -.-> Ext_MON
  DRIVER_PROFILE -->|user_id| Fnd_USER
  DELIVERY_ROUTE -.-> Ext_SCHED
  PROOF_OF_DELIVERY -.-> Utils_FILE
  PROOF_OF_DELIVERY -.-> Utils_BILLING
  CUSTOMS_DECLARATION -.-> Utils_FILE
  CUSTOMS_DECLARATION -.-> Ext_INTG

```
