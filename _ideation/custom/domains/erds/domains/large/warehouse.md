# Warehouse

## Section: Facility Layout & Handling Units

### `Docks, Staging Lanes & Bin Locations V1`

```mermaid
erDiagram
  FACILITY {
    uuid id PK
    string code UK
    string name
    string facility_type "fulfillment_center, distribution_hub, cross_dock, cold_storage"
    string timezone
    boolean is_active
  }

  DOCK_DOOR {
    uuid id PK
    uuid facility_id FK
    string door_number
    string direction "inbound, outbound, bidirectional"
    string status "available, occupied, maintenance"
  }

  LOCATION {
    uuid id PK
    uuid facility_id FK
    string barcode UK
    string location_type "receiving_dock, staging_lane, bulk_rack, pick_face, pack_station, shipping_dock"
    string pick_sequence_code
    decimal max_volume_cbm
    decimal max_weight_kg
    boolean is_locked
  }

  FACILITY ||--o{ DOCK_DOOR : operates
  FACILITY ||--o{ LOCATION : maps

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    ORGANIZATIONS["ORGANIZATIONS (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    CONFIGS["SYSTEM_CONFIGS (id)"]
  end

  subgraph Warehouse ["Facility Layout V1"]
    FAC_ORG["FACILITY.organization_id"]
    LOC_CFG["LOCATION.putaway_rule_config_id"]
  end

  FAC_ORG -->|FK -> PK| ORGANIZATIONS
  LOC_CFG -->|FK -> PK| CONFIGS

```

### `License Plate Numbers (LPNs) & Handling Units V2`

```mermaid
erDiagram
  HANDLING_UNIT {
    uuid id PK
    uuid facility_id FK
    uuid current_location_id FK
    uuid parent_lpn_id FK
    string lpn_barcode UK
    string unit_type "pallet, tote, carton, cage"
    string status "empty, receiving, stored, picking, packed, shipped"
    decimal gross_weight_kg
  }

  HANDLING_UNIT_CONTENT {
    uuid id PK
    uuid handling_unit_id FK
    string sku_code
    string lot_number
    decimal quantity
  }

  FACILITY ||--o{ HANDLING_UNIT : tracks
  LOCATION ||--o{ HANDLING_UNIT : houses
  HANDLING_UNIT ||--o{ HANDLING_UNIT : nests_inside
  HANDLING_UNIT ||--o{ HANDLING_UNIT_CONTENT : holds

```

```mermaid
flowchart TD
  subgraph Ops ["Operational Tracking (Ops)"]
    SEARCH_INDEX["SEARCH_DOCUMENTS (id)"]
  end

  subgraph Warehouse ["Handling Units V2"]
    LPN_SEARCH["HANDLING_UNIT.search_document_id"]
  end

  LPN_SEARCH -->|FK -> PK| SEARCH_INDEX

```

## Section: Inbound Receiving & Putaway

### `Advance Shipping Notices (ASN) & Unloading V1`

```mermaid
erDiagram
  INBOUND_ASN {
    uuid id PK
    uuid facility_id FK
    uuid dock_door_id FK
    string asn_number UK
    string purchase_order_ref
    string carrier_name
    string trailer_number
    string status "scheduled, arrived, unloading, verified, closed"
    timestamp expected_at
    timestamp arrived_at
  }

  ASN_LINE {
    uuid id PK
    uuid asn_id FK
    string sku_code
    decimal expected_qty
    decimal received_qty
    decimal damaged_qty
  }

  FACILITY ||--o{ INBOUND_ASN : expects
  DOCK_DOOR ||--o{ INBOUND_ASN : assigns
  INBOUND_ASN ||--o{ ASN_LINE : declares

```

```mermaid
flowchart TD
  subgraph Utils ["Standard Utilities (Utils)"]
    FILES["FILES (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    INTEGRATIONS["EXTERNAL_INTEGRATIONS (id)"]
  end

  subgraph Warehouse ["Inbound ASN V1"]
    ASN_BOL["INBOUND_ASN.bill_of_lading_file_id"]
    ASN_EDI["INBOUND_ASN.edi_integration_id"]
  end

  ASN_BOL -->|FK -> PK| FILES
  ASN_EDI -->|FK -> PK| INTEGRATIONS

```

### `Directed Putaway & Replenishment Tasks V2`

```mermaid
erDiagram
  WAREHOUSE_TASK {
    uuid id PK
    uuid facility_id FK
    uuid handling_unit_id FK
    uuid source_location_id FK
    uuid target_location_id FK
    string task_type "putaway, bin_replenishment, cycle_count, move"
    string sku_code
    decimal quantity
    int priority
    string status "queued, assigned, in_progress, completed, canceled"
    timestamp completed_at
  }

  FACILITY ||--o{ WAREHOUSE_TASK : dispatches
  HANDLING_UNIT ||--o{ WAREHOUSE_TASK : moves
  LOCATION ||--o{ WAREHOUSE_TASK : from_loc
  LOCATION ||--o{ WAREHOUSE_TASK : to_loc

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    USERS["USERS (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    AUDIT_LOGS["AUDIT_LOGS (id)"]
  end

  subgraph Warehouse ["Putaway Tasks V2"]
    TASK_WORKER["WAREHOUSE_TASK.assigned_worker_id"]
    TASK_AUDIT["WAREHOUSE_TASK.audit_log_id"]
  end

  TASK_WORKER -->|FK -> PK| USERS
  TASK_AUDIT -->|FK -> PK| AUDIT_LOGS

```

## Section: Outbound Fulfillment (Pick, Pack & Ship)

### `Pick Waves & Directed Picking V1`

```mermaid
erDiagram
  PICK_WAVE {
    uuid id PK
    uuid facility_id FK
    string wave_number UK
    string wave_strategy "single_order, batch_pick, zone_pick, cluster_pick"
    string status "planned, released, picking, completed, canceled"
    timestamp released_at
  }

  OUTBOUND_ORDER {
    uuid id PK
    uuid facility_id FK
    uuid pick_wave_id FK
    string order_number UK
    string shipping_priority "standard, expedited, same_day"
    string status "pending, waved, picking, packed, manifested, shipped"
    timestamp sla_cutoff_at
  }

  PICK_TASK {
    uuid id PK
    uuid pick_wave_id FK
    uuid outbound_order_id FK
    uuid source_location_id FK
    uuid target_tote_id FK
    string sku_code
    decimal qty_to_pick
    decimal qty_picked
    string status "open, in_progress, short_picked, completed"
  }

  FACILITY ||--o{ PICK_WAVE : batches
  FACILITY ||--o{ OUTBOUND_ORDER : fulfills
  PICK_WAVE ||--o{ OUTBOUND_ORDER : groups
  PICK_WAVE ||--o{ PICK_TASK : generates
  OUTBOUND_ORDER ||--o{ PICK_TASK : allocates
  LOCATION ||--o{ PICK_TASK : picks_from
  HANDLING_UNIT ||--o{ PICK_TASK : drops_into

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    USERS["USERS (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    MONITORING_ALERTS["MONITORING_ALERTS (id)"]
  end

  subgraph Warehouse ["Wave Picking V1"]
    PICK_USER["PICK_TASK.picker_user_id"]
    ORD_SLA["OUTBOUND_ORDER.cutoff_alert_id"]
  end

  PICK_USER -->|FK -> PK| USERS
  ORD_SLA -->|FK -> PK| MONITORING_ALERTS

```

### `Packing Stations, Parcels & Carrier Manifests V2`

```mermaid
erDiagram
  PACK_STATION {
    uuid id PK
    uuid facility_id FK
    uuid location_id FK
    string station_code UK
    boolean is_active
  }

  SHIPPING_PARCEL {
    uuid id PK
    uuid outbound_order_id FK
    uuid pack_station_id FK
    string tracking_number UK
    string carrier_code
    string service_level
    decimal weight_kg
    string dimensions_cm
    string status "packed, labeled, loaded, handed_over"
  }

  CARRIER_MANIFEST {
    uuid id PK
    uuid facility_id FK
    uuid dock_door_id FK
    string manifest_number UK
    string carrier_code
    string status "open, closed, dispatched"
    timestamp dispatched_at
  }

  MANIFEST_PARCEL {
    uuid manifest_id PK, FK
    uuid parcel_id PK, FK
    timestamp scanned_at
  }

  FACILITY ||--o{ PACK_STATION : equips
  LOCATION ||--|| PACK_STATION : located_at
  OUTBOUND_ORDER ||--o{ SHIPPING_PARCEL : boxed_into
  PACK_STATION ||--o{ SHIPPING_PARCEL : packed_at
  FACILITY ||--o{ CARRIER_MANIFEST : dispatches
  DOCK_DOOR ||--o{ CARRIER_MANIFEST : loads_at
  CARRIER_MANIFEST ||--o{ MANIFEST_PARCEL : consolidates
  SHIPPING_PARCEL ||--o{ MANIFEST_PARCEL : included_in

```

```mermaid
flowchart TD
  subgraph Utils ["Standard Utilities (Utils)"]
    FILES["FILES (id)"]
    NOTIFICATIONS["NOTIFICATIONS (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    INTEGRATIONS["EXTERNAL_INTEGRATIONS (id)"]
  end

  subgraph Warehouse ["Packing & Manifests V2"]
    PARCEL_LABEL["SHIPPING_PARCEL.label_file_id"]
    ORD_SHIP_NOTIF["OUTBOUND_ORDER.shipped_notification_id"]
    CARRIER_API["SHIPPING_PARCEL.carrier_integration_id"]
  end

  PARCEL_LABEL -->|FK -> PK| FILES
  ORD_SHIP_NOTIF -->|FK -> PK| NOTIFICATIONS
  CARRIER_API -->|FK -> PK| INTEGRATIONS

```

## Section: Yard & Labor Management

### `Yard Appointments & Trailer Tracking V1`

```mermaid
erDiagram
  YARD_SLOT {
    uuid id PK
    uuid facility_id FK
    string slot_code UK
    string status "empty, occupied, reserved"
  }

  YARD_APPOINTMENT {
    uuid id PK
    uuid facility_id FK
    uuid dock_door_id FK
    uuid yard_slot_id FK
    string carrier_name
    string trailer_number
    string appointment_type "drop_trailer, live_unload, live_load"
    string status "scheduled, checked_in, at_dock, departed"
    timestamp scheduled_start
    timestamp checked_in_at
  }

  FACILITY ||--o{ YARD_SLOT : manages
  FACILITY ||--o{ YARD_APPOINTMENT : schedules
  DOCK_DOOR ||--o{ YARD_APPOINTMENT : assigns_door
  YARD_SLOT ||--o{ YARD_APPOINTMENT : parks_at

```

```mermaid
flowchart TD
  subgraph Ext ["Optional Extensions (Ext)"]
    SCHEDULES["SCHEDULES (id)"]
  end

  subgraph Warehouse ["Yard Management V1"]
    YARD_SCHED["YARD_APPOINTMENT.schedule_id"]
  end

  YARD_SCHED -->|FK -> PK| SCHEDULES

```

## Section: Table Classification Summary

### `Base/Entity Tables V1`

```mermaid
flowchart TD
  subgraph Base_Entity ["Base / Entity Tables"]
    FACILITY
    DOCK_DOOR
    LOCATION
    HANDLING_UNIT
    HANDLING_UNIT_CONTENT
    INBOUND_ASN
    ASN_LINE
    WAREHOUSE_TASK
    PICK_WAVE
    OUTBOUND_ORDER
    PICK_TASK
    PACK_STATION
    SHIPPING_PARCEL
    CARRIER_MANIFEST
    YARD_SLOT
    YARD_APPOINTMENT
  end

```

### `Lookup Tables V1`

```mermaid
flowchart TD
  subgraph Lookup ["Lookup Tables"]
    FACILITY_TYPE["FACILITY.facility_type (enum)"]
    DOCK_DIRECTION["DOCK_DOOR.direction (enum)"]
    LOCATION_TYPE["LOCATION.location_type (enum)"]
    UNIT_TYPE["HANDLING_UNIT.unit_type (enum)"]
    ASN_STATUS["INBOUND_ASN.status (enum)"]
    TASK_TYPE["WAREHOUSE_TASK.task_type (enum)"]
    WAVE_STRATEGY["PICK_WAVE.wave_strategy (enum)"]
    ORDER_STATUS["OUTBOUND_ORDER.status (enum)"]
    APPOINTMENT_TYPE["YARD_APPOINTMENT.appointment_type (enum)"]
  end

```

### `Junction Tables V1`

```mermaid
flowchart TD
  subgraph Junction ["Junction / Association Tables"]
    HANDLING_UNIT_CONTENT
    MANIFEST_PARCEL
  end

```

## Section: Final

### `Final V1`

```mermaid
erDiagram
  FACILITY ||--o{ DOCK_DOOR : operates
  FACILITY ||--o{ LOCATION : maps
  FACILITY ||--o{ HANDLING_UNIT : tracks
  LOCATION ||--o{ HANDLING_UNIT : houses
  HANDLING_UNIT ||--o{ HANDLING_UNIT : nests_inside
  HANDLING_UNIT ||--o{ HANDLING_UNIT_CONTENT : holds

  FACILITY ||--o{ INBOUND_ASN : expects
  DOCK_DOOR ||--o{ INBOUND_ASN : assigns
  INBOUND_ASN ||--o{ ASN_LINE : declares
  FACILITY ||--o{ WAREHOUSE_TASK : dispatches
  HANDLING_UNIT ||--o{ WAREHOUSE_TASK : moves
  LOCATION ||--o{ WAREHOUSE_TASK : routes

  FACILITY ||--o{ PICK_WAVE : batches
  FACILITY ||--o{ OUTBOUND_ORDER : fulfills
  PICK_WAVE ||--o{ OUTBOUND_ORDER : groups
  PICK_WAVE ||--o{ PICK_TASK : generates
  OUTBOUND_ORDER ||--o{ PICK_TASK : allocates
  LOCATION ||--o{ PICK_TASK : picks_from
  HANDLING_UNIT ||--o{ PICK_TASK : drops_into

  FACILITY ||--o{ PACK_STATION : equips
  LOCATION ||--|| PACK_STATION : located_at
  OUTBOUND_ORDER ||--o{ SHIPPING_PARCEL : boxed_into
  PACK_STATION ||--o{ SHIPPING_PARCEL : packed_at
  FACILITY ||--o{ CARRIER_MANIFEST : dispatches
  DOCK_DOOR ||--o{ CARRIER_MANIFEST : loads_at
  CARRIER_MANIFEST ||--o{ MANIFEST_PARCEL : consolidates
  SHIPPING_PARCEL ||--o{ MANIFEST_PARCEL : included_in

  FACILITY ||--o{ YARD_SLOT : manages
  FACILITY ||--o{ YARD_APPOINTMENT : schedules
  DOCK_DOOR ||--o{ YARD_APPOINTMENT : assigns_door
  YARD_SLOT ||--o{ YARD_APPOINTMENT : parks_at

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
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    AUDIT_LOGS["AUDIT_LOGS (id)"]
    SEARCH_INDEX["SEARCH_DOCUMENTS (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    SCHEDULES["SCHEDULES (id)"]
    INTEGRATIONS["EXTERNAL_INTEGRATIONS (id)"]
    MONITORING_ALERTS["MONITORING_ALERTS (id)"]
  end

  subgraph Warehouse_Core ["Warehouse Domain Foreign Keys"]
    WMS_USERS["WAREHOUSE_TASK.assigned_worker_id / PICK_TASK.picker_user_id"]
    WMS_ORGS["FACILITY.organization_id"]
    WMS_CFG["LOCATION.putaway_rule_config_id"]
    WMS_FILES["INBOUND_ASN.bill_of_lading_file_id / SHIPPING_PARCEL.label_file_id"]
    WMS_NOTIF["OUTBOUND_ORDER.shipped_notification_id"]
    WMS_AUDIT["WAREHOUSE_TASK.audit_log_id"]
    WMS_SEARCH["HANDLING_UNIT.search_document_id"]
    WMS_SCHED["YARD_APPOINTMENT.schedule_id"]
    WMS_INT["INBOUND_ASN.edi_integration_id / SHIPPING_PARCEL.carrier_integration_id"]
    WMS_MON["OUTBOUND_ORDER.cutoff_alert_id"]
  end

  WMS_USERS -->|FK -> PK| USERS
  WMS_ORGS -->|FK -> PK| ORGANIZATIONS
  WMS_CFG -->|FK -> PK| CONFIGS
  WMS_FILES -->|FK -> PK| FILES
  WMS_NOTIF -->|FK -> PK| NOTIFICATIONS
  WMS_AUDIT -->|FK -> PK| AUDIT_LOGS
  WMS_SEARCH -->|FK -> PK| SEARCH_INDEX
  WMS_SCHED -->|FK -> PK| SCHEDULES
  WMS_INT -->|FK -> PK| INTEGRATIONS
  WMS_MON -->|FK -> PK| MONITORING_ALERTS

```
