# Manufacturing

## Section: Bills of Materials (BOM) & Raw Materials

### `BOM Trees, Routings & Raw Material Lots V1`

```mermaid
erDiagram
  MATERIAL_ITEM {
    uuid id PK
    uuid organization_id FK "Ref: Fnd.ORGANIZATION"
    varchar sku_code UK
    varchar item_name
    varchar item_type "RAW_MATERIAL, SUB_ASSEMBLY, FINISHED_GOOD, PACKAGING"
    varchar unit_of_measure "KG, EA, LITER, METER, ROLL"
    decimal standard_unit_cost
    decimal safety_stock_qty
    boolean is_lot_tracked
    boolean is_active
  }

  BILL_OF_MATERIALS {
    uuid id PK
    uuid parent_item_id FK "Ref: MATERIAL_ITEM"
    uuid component_item_id FK "Ref: MATERIAL_ITEM"
    varchar bom_version "v1.0, v1.1"
    decimal quantity_per_parent
    decimal scrap_factor_pct
    date effective_from
    date effective_to
    boolean is_active
  }

  MATERIAL_LOT {
    uuid id PK
    uuid material_item_id FK
    uuid supplier_org_id FK "Ref: Fnd.ORGANIZATION"
    varchar lot_number UK
    decimal initial_quantity
    decimal remaining_quantity
    date manufactured_date
    date expiry_date
    varchar quarantine_status "RELEASED, QUARANTINE, REJECTED"
  }

  MATERIAL_ITEM ||--o{ BILL_OF_MATERIALS : "assembles_into"
  MATERIAL_ITEM ||--o{ BILL_OF_MATERIALS : "consumes_component"
  MATERIAL_ITEM ||--o{ MATERIAL_LOT : "stocked_as"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_ORG["ORGANIZATION (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_TAX["ITEM_CATEGORY_TAG (id)"]
  end

  subgraph BOM_V1 ["BOM & Materials V1"]
    MATERIAL_ITEM["MATERIAL_ITEM (organization_id)"]
    MATERIAL_LOT["MATERIAL_LOT (supplier_org_id)"]
  end

  MATERIAL_ITEM -->|organization_id -> id| Fnd_ORG
  MATERIAL_ITEM -.->|product group taxonomy| Utils_TAX
  MATERIAL_LOT -->|supplier_org_id -> id| Fnd_ORG

```

### `Supplier Purchase Orders & Goods Receipt V2`

```mermaid
erDiagram
  MATERIAL_LOT {
    uuid id PK
    varchar lot_number UK
    decimal remaining_quantity
    varchar quarantine_status
  }

  SUPPLIER_PURCHASE_ORDER {
    uuid id PK
    uuid buyer_org_id FK "Ref: Fnd.ORGANIZATION"
    uuid vendor_org_id FK "Ref: Fnd.ORGANIZATION"
    varchar po_number UK
    date order_date
    date expected_delivery_date
    char currency_code
    decimal total_po_amount
    varchar status "DRAFT, ISSUED, PARTIALLY_RECEIVED, RECEIVED, CLOSED, CANCELLED"
  }

  PO_LINE_ITEM {
    uuid id PK
    uuid purchase_order_id FK
    uuid material_item_id FK "Ref: MATERIAL_ITEM"
    decimal ordered_qty
    decimal received_qty
    decimal unit_price
  }

  GOODS_RECEIPT_NOTE {
    uuid id PK
    uuid purchase_order_id FK
    uuid received_by_user_id FK "Ref: Fnd.USER"
    uuid assigned_lot_id FK
    varchar grn_number UK
    decimal received_qty
    timestamptz received_at
  }

  SUPPLIER_PURCHASE_ORDER ||--|{ PO_LINE_ITEM : "itemizes"
  SUPPLIER_PURCHASE_ORDER ||--o{ GOODS_RECEIPT_NOTE : "fulfilled_by"
  MATERIAL_LOT ||--o{ GOODS_RECEIPT_NOTE : "receives_batch"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER (id)"]
    Fnd_ORG["ORGANIZATION (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_BILLING["VENDOR_AP_INVOICE (id)"]
  end

  subgraph BOM_V2 ["Procurement V2"]
    SUPPLIER_PURCHASE_ORDER["SUPPLIER_PURCHASE_ORDER (buyer_org_id, vendor_org_id)"]
    GOODS_RECEIPT_NOTE["GOODS_RECEIPT_NOTE (received_by_user_id)"]
  end

  SUPPLIER_PURCHASE_ORDER -->|buyer_org_id -> id| Fnd_ORG
  SUPPLIER_PURCHASE_ORDER -->|vendor_org_id -> id| Fnd_ORG
  SUPPLIER_PURCHASE_ORDER -.->|reconciles supplier bill| Utils_BILLING
  GOODS_RECEIPT_NOTE -->|received_by_user_id -> id| Fnd_USER

```

## Section: Production Planning & Shop-Floor Execution (MES)

### `Work Orders, Lines & Material Consumption V1`

```mermaid
erDiagram
  PRODUCTION_LINE {
    uuid id PK
    uuid plant_org_id FK "Ref: Fnd.ORGANIZATION"
    varchar line_code UK "LINE-A1, SMT-02, PACK-04"
    varchar line_name
    decimal nominal_units_per_hour
    varchar operational_status "RUNNING, IDLE, DOWN_MAINTENANCE, CHANGEOVER"
  }

  WORK_ORDER {
    uuid id PK
    uuid finished_item_id FK "Ref: MATERIAL_ITEM"
    uuid production_line_id FK
    uuid supervisor_user_id FK "Ref: Fnd.USER"
    varchar work_order_number UK
    decimal planned_quantity
    decimal completed_quantity
    decimal scrapped_quantity
    timestamptz scheduled_start
    timestamptz scheduled_end
    varchar status "PLANNED, RELEASED, IN_PROGRESS, COMPLETED, ON_HOLD"
  }

  MATERIAL_CONSUMPTION {
    uuid id PK
    uuid work_order_id FK
    uuid material_lot_id FK "Ref: MATERIAL_LOT"
    decimal consumed_qty
    decimal scrap_qty
    timestamptz consumed_at
  }

  PRODUCTION_LINE ||--o{ WORK_ORDER : "executes"
  WORK_ORDER ||--o{ MATERIAL_CONSUMPTION : "backflushes"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER (id)"]
    Fnd_ORG["ORGANIZATION (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    Ops_AUDIT["LOT_GENEALOGY_AUDIT (id)"]
  end

  subgraph MES_V1 ["Shop-Floor MES V1"]
    PRODUCTION_LINE["PRODUCTION_LINE (plant_org_id)"]
    WORK_ORDER["WORK_ORDER (supervisor_user_id)"]
    MATERIAL_CONSUMPTION["MATERIAL_CONSUMPTION (id)"]
  end

  PRODUCTION_LINE -->|plant_org_id -> id| Fnd_ORG
  WORK_ORDER -->|supervisor_user_id -> id| Fnd_USER
  MATERIAL_CONSUMPTION -.->|traces raw-to-finished lot| Ops_AUDIT

```

## Section: Quality Assurance (QA/QC) & Non-Conformance

### `Inspection Checklists, Defects & NCR V1`

```mermaid
erDiagram
  QUALITY_INSPECTION {
    uuid id PK
    uuid work_order_id FK "Ref: WORK_ORDER"
    uuid material_lot_id FK "Ref: MATERIAL_LOT"
    uuid inspector_user_id FK "Ref: Fnd.USER"
    varchar inspection_stage "INCOMING_IQC, IN_PROCESS_IPQC, FINAL_FQC"
    int sample_size
    int defects_found
    varchar disposition "PASS, CONDITIONAL_RELEASE, HOLD, REJECT"
    timestamptz inspected_at
  }

  NON_CONFORMANCE_REPORT {
    uuid id PK
    uuid inspection_id FK
    uuid work_order_id FK "Ref: WORK_ORDER"
    varchar ncr_number UK
    varchar defect_category "DIMENSIONAL, COSMETIC, ELECTRICAL, CONTAMINATION"
    varchar severity "MINOR, MAJOR, CRITICAL"
    text root_cause_analysis
    text corrective_preventive_action
    varchar status "OPEN, CONTAINED, CAPA_IN_PROGRESS, CLOSED"
  }

  QUALITY_INSPECTION ||--o{ NON_CONFORMANCE_REPORT : "escalates_to"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_FILE["DEFECT_PHOTO_COA_DOC (id)"]
    Utils_NOTIF["QA_HOLD_ALERT (id)"]
  end

  subgraph QA_V1 ["Quality Assurance V1"]
    QUALITY_INSPECTION["QUALITY_INSPECTION (inspector_user_id)"]
    NON_CONFORMANCE_REPORT["NON_CONFORMANCE_REPORT (id)"]
  end

  QUALITY_INSPECTION -->|inspector_user_id -> id| Fnd_USER
  QUALITY_INSPECTION -.->|attaches test specs/photos| Utils_FILE
  NON_CONFORMANCE_REPORT -.->|notifies QA/production leads| Utils_NOTIF

```

## Section: Equipment Maintenance (CMMS) & Downtime

### `Machinery Assets, Downtime Logs & PM Schedules V1`

```mermaid
erDiagram
  MANUFACTURING_EQUIPMENT {
    uuid id PK
    uuid production_line_id FK "Ref: PRODUCTION_LINE"
    varchar asset_tag UK "CNC-01, INJECT-MOLD-07, BOILER-02"
    varchar equipment_name
    varchar manufacturer
    varchar model_number
    date commissioned_date
    varchar status "OPERATIONAL, DEGRADED, DOWN, DECOMMISSIONED"
  }

  EQUIPMENT_MAINTENANCE_LOG {
    uuid id PK
    uuid equipment_id FK
    uuid technician_user_id FK "Ref: Fnd.USER"
    varchar maintenance_type "PREVENTIVE_PM, CORRECTIVE_BREAKDOWN, CALIBRATION"
    int downtime_minutes
    decimal parts_cost
    text work_performed_notes
    timestamptz started_at
    timestamptz completed_at
  }

  MANUFACTURING_EQUIPMENT ||--o{ EQUIPMENT_MAINTENANCE_LOG : "records"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    Ext_SCHED["PM_INTERVAL_SCHEDULER (id)"]
    Ext_MON["PLC_SCADA_TELEMETRY (id)"]
  end

  subgraph CMMS_V1 ["Equipment CMMS V1"]
    MANUFACTURING_EQUIPMENT["MANUFACTURING_EQUIPMENT (id)"]
    EQUIPMENT_MAINTENANCE_LOG["EQUIPMENT_MAINTENANCE_LOG (technician_user_id)"]
  end

  MANUFACTURING_EQUIPMENT -.->|streams OEE & vibration data| Ext_MON
  MANUFACTURING_EQUIPMENT -.->|schedules recurring PM| Ext_SCHED
  EQUIPMENT_MAINTENANCE_LOG -->|technician_user_id -> id| Fnd_USER

```

## Section: Table Classification Summary

### `Base/Entity Tables V1`

```mermaid
flowchart TD
  subgraph Base_Entity ["Base / Entity Tables"]
    MATERIAL_ITEM["MATERIAL_ITEM"]
    MATERIAL_LOT["MATERIAL_LOT"]
    SUPPLIER_PURCHASE_ORDER["SUPPLIER_PURCHASE_ORDER"]
    PO_LINE_ITEM["PO_LINE_ITEM"]
    GOODS_RECEIPT_NOTE["GOODS_RECEIPT_NOTE"]
    PRODUCTION_LINE["PRODUCTION_LINE"]
    WORK_ORDER["WORK_ORDER"]
    MATERIAL_CONSUMPTION["MATERIAL_CONSUMPTION"]
    QUALITY_INSPECTION["QUALITY_INSPECTION"]
    NON_CONFORMANCE_REPORT["NON_CONFORMANCE_REPORT"]
    MANUFACTURING_EQUIPMENT["MANUFACTURING_EQUIPMENT"]
    EQUIPMENT_MAINTENANCE_LOG["EQUIPMENT_MAINTENANCE_LOG"]
  end

```

### `Lookup Tables V1`

```mermaid
flowchart TD
  subgraph Lookup ["Lookup Tables"]

  end

```

### `Junction Tables V1`

```mermaid
flowchart TD
  subgraph Junction ["Junction / Association Tables"]
    BOM_JUNC["BILL_OF_MATERIALS (parent MATERIAL_ITEM <-> component MATERIAL_ITEM)"]
    PO_LINE_JUNC["PO_LINE_ITEM (SUPPLIER_PURCHASE_ORDER <-> MATERIAL_ITEM)"]
    CONSUMPTION_JUNC["MATERIAL_CONSUMPTION (WORK_ORDER <-> MATERIAL_LOT)"]
  end

```

## Section: Final

### `Final V1`

```mermaid
erDiagram
  MATERIAL_ITEM ||--o{ BILL_OF_MATERIALS : "parent_of"
  MATERIAL_ITEM ||--o{ BILL_OF_MATERIALS : "component_in"
  MATERIAL_ITEM ||--o{ MATERIAL_LOT : "lot_tracked_as"
  MATERIAL_ITEM ||--o{ PO_LINE_ITEM : "ordered_via"
  SUPPLIER_PURCHASE_ORDER ||--|{ PO_LINE_ITEM : "itemizes"
  SUPPLIER_PURCHASE_ORDER ||--o{ GOODS_RECEIPT_NOTE : "received_via"
  MATERIAL_LOT ||--o{ GOODS_RECEIPT_NOTE : "stocked_in"
  MATERIAL_ITEM ||--o{ WORK_ORDER : "manufactured_by"
  PRODUCTION_LINE ||--o{ WORK_ORDER : "runs"
  WORK_ORDER ||--o{ MATERIAL_CONSUMPTION : "consumes"
  MATERIAL_LOT ||--o{ MATERIAL_CONSUMPTION : "drawn_from"
  WORK_ORDER ||--o{ QUALITY_INSPECTION : "inspected_by"
  MATERIAL_LOT ||--o{ QUALITY_INSPECTION : "audited_by"
  QUALITY_INSPECTION ||--o{ NON_CONFORMANCE_REPORT : "triggers"
  WORK_ORDER ||--o{ NON_CONFORMANCE_REPORT : "impacted_by"
  PRODUCTION_LINE ||--o{ MANUFACTURING_EQUIPMENT : "houses"
  MANUFACTURING_EQUIPMENT ||--o{ EQUIPMENT_MAINTENANCE_LOG : "serviced_by"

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
    Utils_TAX["ITEM_CATEGORY_TAG"]
    Utils_BILLING["VENDOR_AP_INVOICE"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    Ops_AUDIT["LOT_GENEALOGY_AUDIT"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    Ext_SCHED["PM_INTERVAL_SCHEDULER"]
    Ext_MON["PLC_SCADA_TELEMETRY"]
  end

  subgraph Manufacturing_Core ["Manufacturing Domain Core"]
    MATERIAL_ITEM["MATERIAL_ITEM"]
    MATERIAL_LOT["MATERIAL_LOT"]
    SUPPLIER_PURCHASE_ORDER["SUPPLIER_PURCHASE_ORDER"]
    GOODS_RECEIPT_NOTE["GOODS_RECEIPT_NOTE"]
    PRODUCTION_LINE["PRODUCTION_LINE"]
    WORK_ORDER["WORK_ORDER"]
    MATERIAL_CONSUMPTION["MATERIAL_CONSUMPTION"]
    QUALITY_INSPECTION["QUALITY_INSPECTION"]
    NON_CONFORMANCE_REPORT["NON_CONFORMANCE_REPORT"]
    MANUFACTURING_EQUIPMENT["MANUFACTURING_EQUIPMENT"]
    EQUIPMENT_MAINTENANCE_LOG["EQUIPMENT_MAINTENANCE_LOG"]
  end

  MATERIAL_ITEM -->|organization_id| Fnd_ORG
  MATERIAL_ITEM -.-> Utils_TAX
  MATERIAL_LOT -->|supplier_org_id| Fnd_ORG
  SUPPLIER_PURCHASE_ORDER -->|buyer_org_id, vendor_org_id| Fnd_ORG
  SUPPLIER_PURCHASE_ORDER -.-> Utils_BILLING
  GOODS_RECEIPT_NOTE -->|received_by_user_id| Fnd_USER
  PRODUCTION_LINE -->|plant_org_id| Fnd_ORG
  WORK_ORDER -->|supervisor_user_id| Fnd_USER
  MATERIAL_CONSUMPTION -.-> Ops_AUDIT
  QUALITY_INSPECTION -->|inspector_user_id| Fnd_USER
  QUALITY_INSPECTION -.-> Utils_FILE
  NON_CONFORMANCE_REPORT -.-> Utils_NOTIF
  MANUFACTURING_EQUIPMENT -.-> Ext_MON
  MANUFACTURING_EQUIPMENT -.-> Ext_SCHED
  EQUIPMENT_MAINTENANCE_LOG -->|technician_user_id| Fnd_USER

```
