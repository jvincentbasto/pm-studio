# Inventory

## Section: Item Catalog & Warehouse Topology

### `SKU Catalog, Variants & Units of Measure V1`

```mermaid
erDiagram
  UNIT_OF_MEASURE {
    uuid id PK
    string code UK
    string name
    string category "count, weight, volume, length"
  }

  ITEM {
    uuid id PK
    string sku UK
    string barcode
    string name
    text description
    uuid base_uom_id FK
    string tracking_mode "none, lot_batch, serial_number"
    decimal unit_cost
    boolean is_active
    timestamp created_at
  }

  UOM_CONVERSION {
    uuid id PK
    uuid item_id FK
    uuid from_uom_id FK
    uuid to_uom_id FK
    decimal conversion_factor
  }

  UNIT_OF_MEASURE ||--o{ ITEM : measures
  ITEM ||--o{ UOM_CONVERSION : defines
  UNIT_OF_MEASURE ||--o{ UOM_CONVERSION : converts_from
  UNIT_OF_MEASURE ||--o{ UOM_CONVERSION : converts_to

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    ORGANIZATIONS["ORGANIZATIONS (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    TAXONOMY_TERMS["TAXONOMY_TERMS (id)"]
    FILES["FILES (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    SEARCH_INDEX["SEARCH_DOCUMENTS (id)"]
  end

  subgraph Inventory ["SKU Catalog V1"]
    ITEM_ORG["ITEM.organization_id"]
    ITEM_CAT["ITEM.category_term_id"]
    ITEM_IMG["ITEM.primary_image_file_id"]
    ITEM_SEARCH["ITEM.search_document_id"]
  end

  ITEM_ORG -->|FK -> PK| ORGANIZATIONS
  ITEM_CAT -->|FK -> PK| TAXONOMY_TERMS
  ITEM_IMG -->|FK -> PK| FILES
  ITEM_SEARCH -->|FK -> PK| SEARCH_INDEX

```

### `Warehouses, Zones & Storage Bins V2`

```mermaid
erDiagram
  WAREHOUSE {
    uuid id PK
    string code UK
    string name
    string address
    string timezone
    boolean is_active
  }

  WAREHOUSE_ZONE {
    uuid id PK
    uuid warehouse_id FK
    string code
    string zone_type "receiving, bulk_storage, picking, cold_chain, quarantine, shipping"
  }

  STORAGE_BIN {
    uuid id PK
    uuid zone_id FK
    string bin_code UK
    string aisle
    string rack
    string shelf
    decimal max_weight_kg
    boolean is_pickable
  }

  WAREHOUSE ||--o{ WAREHOUSE_ZONE : divides_into
  WAREHOUSE_ZONE ||--o{ STORAGE_BIN : contains

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    USERS["USERS (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    INTEGRATIONS["EXTERNAL_INTEGRATIONS (id)"]
  end

  subgraph Inventory ["Warehouse Topology V2"]
    WH_MGR["WAREHOUSE.manager_user_id"]
    WH_WMS["WAREHOUSE.wms_integration_id"]
  end

  WH_MGR -->|FK -> PK| USERS
  WH_WMS -->|FK -> PK| INTEGRATIONS

```

## Section: Stock Balances & Traceability

### `On-Hand Stock, Reservations & Ledger V1`

```mermaid
erDiagram
  INVENTORY_BALANCE {
    uuid id PK
    uuid item_id FK
    uuid warehouse_id FK
    uuid bin_id FK
    decimal qty_on_hand
    decimal qty_reserved
    decimal qty_available
    timestamp updated_at
  }

  STOCK_RESERVATION {
    uuid id PK
    uuid item_id FK
    uuid warehouse_id FK
    string reference_type "sales_order, transfer_order, production_order"
    uuid reference_id
    decimal qty_reserved
    string status "active, fulfilled, released, expired"
    timestamp expires_at
  }

  STOCK_LEDGER_ENTRY {
    uuid id PK
    uuid item_id FK
    uuid warehouse_id FK
    uuid bin_id FK
    string movement_type "receipt, shipment, transfer_in, transfer_out, adjustment, return"
    decimal qty_delta
    decimal balance_after
    string reference_type
    uuid reference_id
    timestamp occurred_at
  }

  ITEM ||--o{ INVENTORY_BALANCE : stocked_as
  WAREHOUSE ||--o{ INVENTORY_BALANCE : holds
  STORAGE_BIN ||--o{ INVENTORY_BALANCE : stores
  ITEM ||--o{ STOCK_RESERVATION : allocated_via
  WAREHOUSE ||--o{ STOCK_RESERVATION : reserves_in
  ITEM ||--o{ STOCK_LEDGER_ENTRY : audited_in
  WAREHOUSE ||--o{ STOCK_LEDGER_ENTRY : records

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    USERS["USERS (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    AUDIT_LOGS["AUDIT_LOGS (id)"]
  end

  subgraph Inventory ["Stock Balances V1"]
    LEDGER_USER["STOCK_LEDGER_ENTRY.performed_by"]
    LEDGER_AUDIT["STOCK_LEDGER_ENTRY.audit_log_id"]
  end

  LEDGER_USER -->|FK -> PK| USERS
  LEDGER_AUDIT -->|FK -> PK| AUDIT_LOGS

```

### `Lot/Batch Tracking & Serial Numbers V2`

```mermaid
erDiagram
  INVENTORY_LOT {
    uuid id PK
    uuid item_id FK
    string lot_number UK
    date manufactured_date
    date expiration_date
    string quality_status "released, quarantine, recalled, expired"
  }

  SERIAL_UNIT {
    uuid id PK
    uuid item_id FK
    uuid lot_id FK
    uuid current_bin_id FK
    string serial_number UK
    string status "in_stock, reserved, shipped, returned, damaged"
  }

  ITEM ||--o{ INVENTORY_LOT : batched_into
  ITEM ||--o{ SERIAL_UNIT : serialized_as
  INVENTORY_LOT ||--o{ SERIAL_UNIT : groups
  STORAGE_BIN ||--o{ SERIAL_UNIT : locates

```

```mermaid
flowchart TD
  subgraph Ext ["Optional Extensions (Ext)"]
    MONITORING_ALERTS["MONITORING_ALERTS (id)"]
    DATA_POLICIES["DATA_GOVERNANCE_POLICIES (id)"]
  end

  subgraph Inventory ["Traceability V2"]
    LOT_EXP_ALERT["INVENTORY_LOT.expiry_alert_id"]
    SERIAL_RET["SERIAL_UNIT.governance_policy_id"]
  end

  LOT_EXP_ALERT -->|FK -> PK| MONITORING_ALERTS
  SERIAL_RET -->|FK -> PK| DATA_POLICIES

```

## Section: Replenishment & Warehouse Operations

### `Suppliers, Reorder Rules & Purchase Orders V1`

```mermaid
erDiagram
  SUPPLIER {
    uuid id PK
    string code UK
    string name
    string contact_email
    int default_lead_time_days
    boolean is_active
  }

  REORDER_RULE {
    uuid id PK
    uuid item_id FK
    uuid warehouse_id FK
    uuid preferred_supplier_id FK
    decimal min_stock_level
    decimal reorder_qty
    decimal max_stock_level
    boolean auto_generate_po
  }

  PURCHASE_ORDER {
    uuid id PK
    uuid supplier_id FK
    uuid destination_warehouse_id FK
    string po_number UK
    string status "draft, submitted, partially_received, received, closed, canceled"
    decimal total_amount
    string currency_code
    date expected_delivery_date
  }

  PURCHASE_ORDER_LINE {
    uuid id PK
    uuid purchase_order_id FK
    uuid item_id FK
    decimal qty_ordered
    decimal qty_received
    decimal unit_cost
  }

  ITEM ||--o{ REORDER_RULE : configured_for
  WAREHOUSE ||--o{ REORDER_RULE : enforces
  SUPPLIER ||--o{ REORDER_RULE : supplies
  SUPPLIER ||--o{ PURCHASE_ORDER : fulfills
  WAREHOUSE ||--o{ PURCHASE_ORDER : receives_at
  PURCHASE_ORDER ||--o{ PURCHASE_ORDER_LINE : itemizes
  ITEM ||--o{ PURCHASE_ORDER_LINE : ordered_in

```

```mermaid
flowchart TD
  subgraph Utils ["Standard Utilities (Utils)"]
    BILLING_BILLS["BILLING_PAYABLES (id)"]
    NOTIFICATIONS["NOTIFICATIONS (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    LOCALES["CURRENCIES_LOCALES (code)"]
  end

  subgraph Inventory ["Replenishment V1"]
    PO_BILL["PURCHASE_ORDER.billing_payable_id"]
    RULE_NOTIF["REORDER_RULE.low_stock_notification_id"]
    PO_CURR["PURCHASE_ORDER.currency_code"]
  end

  PO_BILL -->|FK -> PK| BILLING_BILLS
  RULE_NOTIF -->|FK -> PK| NOTIFICATIONS
  PO_CURR -->|FK -> PK| LOCALES

```

### `Inter-Warehouse Transfers & Cycle Counts V2`

```mermaid
erDiagram
  TRANSFER_ORDER {
    uuid id PK
    uuid source_warehouse_id FK
    uuid destination_warehouse_id FK
    string transfer_number UK
    string status "draft, approved, in_transit, received, canceled"
    timestamp shipped_at
    timestamp received_at
  }

  TRANSFER_ORDER_LINE {
    uuid id PK
    uuid transfer_order_id FK
    uuid item_id FK
    uuid lot_id FK
    decimal qty_requested
    decimal qty_shipped
    decimal qty_received
  }

  CYCLE_COUNT {
    uuid id PK
    uuid warehouse_id FK
    string count_number UK
    string status "scheduled, in_progress, pending_reconciliation, completed"
    date scheduled_date
  }

  CYCLE_COUNT_LINE {
    uuid id PK
    uuid cycle_count_id FK
    uuid bin_id FK
    uuid item_id FK
    decimal system_qty
    decimal counted_qty
    decimal variance_qty
  }

  WAREHOUSE ||--o{ TRANSFER_ORDER : ships_from
  WAREHOUSE ||--o{ TRANSFER_ORDER : ships_to
  TRANSFER_ORDER ||--o{ TRANSFER_ORDER_LINE : moves
  ITEM ||--o{ TRANSFER_ORDER_LINE : transferred
  WAREHOUSE ||--o{ CYCLE_COUNT : audits
  CYCLE_COUNT ||--o{ CYCLE_COUNT_LINE : verifies
  STORAGE_BIN ||--o{ CYCLE_COUNT_LINE : counted_in
  ITEM ||--o{ CYCLE_COUNT_LINE : reconciled

```

```mermaid
flowchart TD
  subgraph Ext ["Optional Extensions (Ext)"]
    SCHEDULES["SCHEDULES (id)"]
  end

  subgraph Inventory ["Transfers & Counts V2"]
    COUNT_SCHED["CYCLE_COUNT.schedule_id"]
  end

  COUNT_SCHED -->|FK -> PK| SCHEDULES

```

## Section: Table Classification Summary

### `Base/Entity Tables V1`

```mermaid
flowchart TD
  subgraph Base_Entity ["Base / Entity Tables"]
    UNIT_OF_MEASURE
    ITEM
    UOM_CONVERSION
    WAREHOUSE
    WAREHOUSE_ZONE
    STORAGE_BIN
    INVENTORY_BALANCE
    STOCK_RESERVATION
    STOCK_LEDGER_ENTRY
    INVENTORY_LOT
    SERIAL_UNIT
    SUPPLIER
    REORDER_RULE
    PURCHASE_ORDER
    PURCHASE_ORDER_LINE
    TRANSFER_ORDER
    TRANSFER_ORDER_LINE
    CYCLE_COUNT
    CYCLE_COUNT_LINE
  end

```

### `Lookup Tables V1`

```mermaid
flowchart TD
  subgraph Lookup ["Lookup Tables"]
    UOM_CATEGORY["UNIT_OF_MEASURE.category (enum)"]
    TRACKING_MODE["ITEM.tracking_mode (enum)"]
    ZONE_TYPE["WAREHOUSE_ZONE.zone_type (enum)"]
    RESERVATION_STATUS["STOCK_RESERVATION.status (enum)"]
    MOVEMENT_TYPE["STOCK_LEDGER_ENTRY.movement_type (enum)"]
    QUALITY_STATUS["INVENTORY_LOT.quality_status (enum)"]
    SERIAL_STATUS["SERIAL_UNIT.status (enum)"]
    PO_STATUS["PURCHASE_ORDER.status (enum)"]
    TRANSFER_STATUS["TRANSFER_ORDER.status (enum)"]
    COUNT_STATUS["CYCLE_COUNT.status (enum)"]
  end

```

### `Junction Tables V1`

```mermaid
flowchart TD
  subgraph Junction ["Junction / Association Tables"]
    UOM_CONVERSION
    INVENTORY_BALANCE
    REORDER_RULE
    PURCHASE_ORDER_LINE
    TRANSFER_ORDER_LINE
    CYCLE_COUNT_LINE
  end

```

## Section: Final

### `Final V1`

```mermaid
erDiagram
  UNIT_OF_MEASURE ||--o{ ITEM : measures
  ITEM ||--o{ UOM_CONVERSION : defines
  WAREHOUSE ||--o{ WAREHOUSE_ZONE : divides_into
  WAREHOUSE_ZONE ||--o{ STORAGE_BIN : contains

  ITEM ||--o{ INVENTORY_BALANCE : stocked_as
  WAREHOUSE ||--o{ INVENTORY_BALANCE : holds
  STORAGE_BIN ||--o{ INVENTORY_BALANCE : stores
  ITEM ||--o{ STOCK_RESERVATION : allocated_via
  WAREHOUSE ||--o{ STOCK_RESERVATION : reserves_in
  ITEM ||--o{ STOCK_LEDGER_ENTRY : audited_in
  WAREHOUSE ||--o{ STOCK_LEDGER_ENTRY : records
  ITEM ||--o{ INVENTORY_LOT : batched_into
  ITEM ||--o{ SERIAL_UNIT : serialized_as
  INVENTORY_LOT ||--o{ SERIAL_UNIT : groups
  STORAGE_BIN ||--o{ SERIAL_UNIT : locates

  ITEM ||--o{ REORDER_RULE : configured_for
  WAREHOUSE ||--o{ REORDER_RULE : enforces
  SUPPLIER ||--o{ REORDER_RULE : supplies
  SUPPLIER ||--o{ PURCHASE_ORDER : fulfills
  WAREHOUSE ||--o{ PURCHASE_ORDER : receives_at
  PURCHASE_ORDER ||--o{ PURCHASE_ORDER_LINE : itemizes
  ITEM ||--o{ PURCHASE_ORDER_LINE : ordered_in

  WAREHOUSE ||--o{ TRANSFER_ORDER : ships_from
  WAREHOUSE ||--o{ TRANSFER_ORDER : ships_to
  TRANSFER_ORDER ||--o{ TRANSFER_ORDER_LINE : moves
  ITEM ||--o{ TRANSFER_ORDER_LINE : transferred
  WAREHOUSE ||--o{ CYCLE_COUNT : audits
  CYCLE_COUNT ||--o{ CYCLE_COUNT_LINE : verifies
  STORAGE_BIN ||--o{ CYCLE_COUNT_LINE : counted_in
  ITEM ||--o{ CYCLE_COUNT_LINE : reconciled

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    USERS["USERS (id)"]
    ORGANIZATIONS["ORGANIZATIONS (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    FILES["FILES (id)"]
    NOTIFICATIONS["NOTIFICATIONS (id)"]
    TAXONOMY_TERMS["TAXONOMY_TERMS (id)"]
    BILLING_BILLS["BILLING_PAYABLES (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    AUDIT_LOGS["AUDIT_LOGS (id)"]
    SEARCH_INDEX["SEARCH_DOCUMENTS (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    SCHEDULES["SCHEDULES (id)"]
    INTEGRATIONS["EXTERNAL_INTEGRATIONS (id)"]
    LOCALES["CURRENCIES_LOCALES (code)"]
    MONITORING_ALERTS["MONITORING_ALERTS (id)"]
    DATA_POLICIES["DATA_GOVERNANCE_POLICIES (id)"]
  end

  subgraph Inventory_Core ["Inventory Domain Foreign Keys"]
    INV_USERS["WAREHOUSE.manager_user_id / STOCK_LEDGER_ENTRY.performed_by"]
    INV_ORGS["ITEM.organization_id"]
    INV_FILES["ITEM.primary_image_file_id"]
    INV_NOTIF["REORDER_RULE.low_stock_notification_id"]
    INV_TAX["ITEM.category_term_id"]
    INV_BILL["PURCHASE_ORDER.billing_payable_id"]
    INV_AUDIT["STOCK_LEDGER_ENTRY.audit_log_id"]
    INV_SEARCH["ITEM.search_document_id"]
    INV_SCHED["CYCLE_COUNT.schedule_id"]
    INV_INT["WAREHOUSE.wms_integration_id"]
    INV_LOC["PURCHASE_ORDER.currency_code"]
    INV_MON["INVENTORY_LOT.expiry_alert_id"]
    INV_GOV["SERIAL_UNIT.governance_policy_id"]
  end

  INV_USERS -->|FK -> PK| USERS
  INV_ORGS -->|FK -> PK| ORGANIZATIONS
  INV_FILES -->|FK -> PK| FILES
  INV_NOTIF -->|FK -> PK| NOTIFICATIONS
  INV_TAX -->|FK -> PK| TAXONOMY_TERMS
  INV_BILL -->|FK -> PK| BILLING_BILLS
  INV_AUDIT -->|FK -> PK| AUDIT_LOGS
  INV_SEARCH -->|FK -> PK| SEARCH_INDEX
  INV_SCHED -->|FK -> PK| SCHEDULES
  INV_INT -->|FK -> PK| INTEGRATIONS
  INV_LOC -->|FK -> PK| LOCALES
  INV_MON -->|FK -> PK| MONITORING_ALERTS
  INV_GOV -->|FK -> PK| DATA_POLICIES

```
