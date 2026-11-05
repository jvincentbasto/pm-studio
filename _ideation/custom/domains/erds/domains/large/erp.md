# Enterprise Resource Planning (ERP)

acts as the central orchestration backbone through:

- through multi-entity governance
- Order-to-Cash (O2C)
- Procure-to-Pay (P2P)
- Manufacturing/MRP
- and Project Resource Management

which ties your:

- Core Platform (Fnd, Utils, Ops, Ext)
- Business Domains (CRM, HR, Inventory, Warehouse, Accounting, Payroll)

## Section: Enterprise Structure & Master Data Governance

### `Legal Entities, Business Units & Intercompany Rules V1`

```mermaid
erDiagram
  LEGAL_ENTITY {
    uuid id PK
    string entity_code UK
    string legal_name
    string tax_registration_no
    string country_code
    string functional_currency_code
    boolean is_active
  }

  BUSINESS_UNIT {
    uuid id PK
    uuid legal_entity_id FK
    uuid parent_unit_id FK
    string unit_code UK
    string name
    string unit_type "division, subsidiary, plant, branch"
  }

  INTERCOMPANY_AGREEMENT {
    uuid id PK
    uuid seller_entity_id FK
    uuid buyer_entity_id FK
    decimal markup_pct
    string settlement_terms
    boolean auto_eliminate
  }

  LEGAL_ENTITY ||--o{ BUSINESS_UNIT : operates
  BUSINESS_UNIT ||--o{ BUSINESS_UNIT : hierarchy
  LEGAL_ENTITY ||--o{ INTERCOMPANY_AGREEMENT : sells_under
  LEGAL_ENTITY ||--o{ INTERCOMPANY_AGREEMENT : buys_under

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    ORGANIZATIONS["ORGANIZATIONS (id)"]
  end

  subgraph Accounting ["Accounting Domain"]
    LEDGER["LEDGER (id)"]
    COST_CENTER["COST_CENTER (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    LOCALES["CURRENCIES_LOCALES (code)"]
  end

  subgraph ERP ["Enterprise Structure V1"]
    ENT_ORG["LEGAL_ENTITY.organization_id"]
    ENT_LEDGER["LEGAL_ENTITY.primary_ledger_id"]
    BU_CC["BUSINESS_UNIT.cost_center_id"]
    ENT_CURR["LEGAL_ENTITY.functional_currency_code"]
  end

  ENT_ORG -->|FK -> PK| ORGANIZATIONS
  ENT_LEDGER -->|FK -> PK| LEDGER
  BU_CC -->|FK -> PK| COST_CENTER
  ENT_CURR -->|FK -> PK| LOCALES

```

### `Master Data Synchronization & Approval Workflows V2`

```mermaid
erDiagram
  MASTER_DATA_RECORD {
    uuid id PK
    uuid legal_entity_id FK
    string domain_type "item, customer, vendor, employee, gl_account"
    string global_mdm_code UK
    string sync_status "draft, pending_governance, active, deprecated"
    timestamp last_synced_at
  }

  APPROVAL_WORKFLOW {
    uuid id PK
    uuid legal_entity_id FK
    string document_type "sales_order, purchase_requisition, work_order, project_budget"
    decimal threshold_amount
    string status "pending, approved, rejected, escalated"
    timestamp decided_at
  }

  LEGAL_ENTITY ||--o{ MASTER_DATA_RECORD : governs
  LEGAL_ENTITY ||--o{ APPROVAL_WORKFLOW : enforces

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    USERS["USERS (id)"]
    ROLES["ROLES (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    AUDIT_LOGS["AUDIT_LOGS (id)"]
  end

  subgraph ERP ["MDM & Workflows V2"]
    WF_ROLE["APPROVAL_WORKFLOW.approver_role_id"]
    WF_USER["APPROVAL_WORKFLOW.decided_by_user_id"]
    MDM_AUDIT["MASTER_DATA_RECORD.audit_log_id"]
  end

  WF_ROLE -->|FK -> PK| ROLES
  WF_USER -->|FK -> PK| USERS
  MDM_AUDIT -->|FK -> PK| AUDIT_LOGS

```

## Section: Order-to-Cash (O2C) & Procure-to-Pay (P2P) Orchestration

### `Sales Orders & Fulfillment Orchestration (O2C) V1`

```mermaid
erDiagram
  SALES_ORDER {
    uuid id PK
    uuid legal_entity_id FK
    uuid business_unit_id FK
    string so_number UK
    date order_date
    date requested_delivery_date
    decimal subtotal_amount
    decimal tax_amount
    decimal total_amount
    string status "draft, confirmed, allocated, fulfilled, invoiced, closed, canceled"
  }

  SALES_ORDER_LINE {
    uuid id PK
    uuid sales_order_id FK
    int line_number
    decimal qty_ordered
    decimal qty_allocated
    decimal qty_shipped
    decimal unit_price
    decimal line_total
  }

  LEGAL_ENTITY ||--o{ SALES_ORDER : books
  BUSINESS_UNIT ||--o{ SALES_ORDER : originates
  SALES_ORDER ||--o{ SALES_ORDER_LINE : itemizes

```

```mermaid
flowchart TD
  subgraph CRM ["CRM Domain"]
    CRM_ACC["ACCOUNT (id)"]
    CRM_QUOTE["QUOTE (id)"]
  end

  subgraph Inventory ["Inventory Domain"]
    INV_ITEM["ITEM (id)"]
    INV_RES["STOCK_RESERVATION (id)"]
  end

  subgraph Warehouse ["Warehouse Domain"]
    WMS_ORD["OUTBOUND_ORDER (id)"]
  end

  subgraph Accounting ["Accounting Domain"]
    AR_INV["AR_INVOICE (id)"]
  end

  subgraph ERP ["Order-to-Cash V1"]
    SO_CUST["SALES_ORDER.crm_account_id"]
    SO_QUOTE["SALES_ORDER.crm_quote_id"]
    SOL_ITEM["SALES_ORDER_LINE.inventory_item_id"]
    SOL_RES["SALES_ORDER_LINE.stock_reservation_id"]
    SO_WMS["SALES_ORDER.wms_outbound_order_id"]
    SO_AR["SALES_ORDER.ar_invoice_id"]
  end

  SO_CUST -->|FK -> PK| CRM_ACC
  SO_QUOTE -->|FK -> PK| CRM_QUOTE
  SOL_ITEM -->|FK -> PK| INV_ITEM
  SOL_RES -->|FK -> PK| INV_RES
  SO_WMS -->|FK -> PK| WMS_ORD
  SO_AR -->|FK -> PK| AR_INV

```

### `Purchase Requisitions, 3-Way Match & Procurement (P2P) V2`

```mermaid
erDiagram
  PURCHASE_REQUISITION {
    uuid id PK
    uuid legal_entity_id FK
    uuid business_unit_id FK
    string req_number UK
    decimal estimated_total
    string status "draft, submitted, approved, converted_to_po, rejected"
    date needed_by_date
  }

  REQUISITION_LINE {
    uuid id PK
    uuid requisition_id FK
    decimal quantity
    decimal estimated_unit_price
  }

  THREE_WAY_MATCH {
    uuid id PK
    string match_status "matched, qty_variance, price_variance, hold"
    decimal variance_amount
    timestamp matched_at
  }

  LEGAL_ENTITY ||--o{ PURCHASE_REQUISITION : authorizes
  BUSINESS_UNIT ||--o{ PURCHASE_REQUISITION : requests
  PURCHASE_REQUISITION ||--o{ REQUISITION_LINE : details

```

```mermaid
flowchart TD
  subgraph HR ["HR Domain"]
    HR_EMP["EMPLOYEE (id)"]
  end

  subgraph Inventory ["Inventory Domain"]
    INV_ITEM["ITEM (id)"]
    INV_PO["PURCHASE_ORDER (id)"]
  end

  subgraph Warehouse ["Warehouse Domain"]
    WMS_ASN["INBOUND_ASN (id)"]
  end

  subgraph Accounting ["Accounting Domain"]
    AP_BILL["AP_BILL (id)"]
  end

  subgraph ERP ["Procure-to-Pay V2"]
    REQ_EMP["PURCHASE_REQUISITION.requester_employee_id"]
    REQL_ITEM["REQUISITION_LINE.inventory_item_id"]
    MATCH_PO["THREE_WAY_MATCH.purchase_order_id"]
    MATCH_ASN["THREE_WAY_MATCH.inbound_asn_id"]
    MATCH_BILL["THREE_WAY_MATCH.ap_bill_id"]
  end

  REQ_EMP -->|FK -> PK| HR_EMP
  REQL_ITEM -->|FK -> PK| INV_ITEM
  MATCH_PO -->|FK -> PK| INV_PO
  MATCH_ASN -->|FK -> PK| WMS_ASN
  MATCH_BILL -->|FK -> PK| AP_BILL

```

## Section: Manufacturing, MRP & Production Control

### `Bills of Materials (BOM), Routings & Work Orders V1`

```mermaid
erDiagram
  BILL_OF_MATERIALS {
    uuid id PK
    uuid legal_entity_id FK
    string bom_code UK
    string revision
    decimal output_qty
    boolean is_active
  }

  BOM_COMPONENT {
    uuid id PK
    uuid bom_id FK
    decimal qty_required
    decimal scrap_factor_pct
  }

  WORK_CENTER {
    uuid id PK
    uuid business_unit_id FK
    string code UK
    string name
    decimal hourly_machine_rate
    decimal hourly_labor_rate
  }

  PRODUCTION_WORK_ORDER {
    uuid id PK
    uuid business_unit_id FK
    uuid bom_id FK
    uuid work_center_id FK
    string wo_number UK
    decimal planned_qty
    decimal completed_qty
    string status "planned, released, in_progress, completed, closed"
    timestamp scheduled_start
    timestamp scheduled_end
  }

  LEGAL_ENTITY ||--o{ BILL_OF_MATERIALS : defines
  BILL_OF_MATERIALS ||--o{ BOM_COMPONENT : consumes
  BUSINESS_UNIT ||--o{ WORK_CENTER : operates
  BILL_OF_MATERIALS ||--o{ PRODUCTION_WORK_ORDER : manufactures
  WORK_CENTER ||--o{ PRODUCTION_WORK_ORDER : executes

```

```mermaid
flowchart TD
  subgraph Inventory ["Inventory Domain"]
    INV_ITEM["ITEM (id)"]
  end

  subgraph Warehouse ["Warehouse Domain"]
    WMS_LOC["LOCATION (id)"]
  end

  subgraph Accounting ["Accounting Domain"]
    JE["JOURNAL_ENTRY (id)"]
  end

  subgraph ERP ["Manufacturing V1"]
    BOM_FG["BILL_OF_MATERIALS.finished_item_id"]
    BOM_RAW["BOM_COMPONENT.component_item_id"]
    WC_LOC["WORK_CENTER.wms_staging_location_id"]
    WO_WIP["PRODUCTION_WORK_ORDER.wip_journal_entry_id"]
  end

  BOM_FG -->|FK -> PK| INV_ITEM
  BOM_RAW -->|FK -> PK| INV_ITEM
  WC_LOC -->|FK -> PK| WMS_LOC
  WO_WIP -->|FK -> PK| JE

```

### `Material Requirements Planning (MRP) Runs V2`

```mermaid
erDiagram
  MRP_RUN {
    uuid id PK
    uuid legal_entity_id FK
    string run_number UK
    date planning_horizon_end
    string status "running, completed, failed"
    timestamp executed_at
  }

  MRP_PLANNED_ACTION {
    uuid id PK
    uuid mrp_run_id FK
    string action_type "create_po, create_work_order, expedite, reschedule"
    decimal suggested_qty
    date due_date
    boolean is_accepted
  }

  LEGAL_ENTITY ||--o{ MRP_RUN : executes
  MRP_RUN ||--o{ MRP_PLANNED_ACTION : recommends

```

```mermaid
flowchart TD
  subgraph Inventory ["Inventory Domain"]
    INV_ITEM["ITEM (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    SCHEDULES["SCHEDULES (id)"]
  end

  subgraph ERP ["MRP Planning V2"]
    MRP_ITEM["MRP_PLANNED_ACTION.inventory_item_id"]
    MRP_SCHED["MRP_RUN.schedule_id"]
  end

  MRP_ITEM -->|FK -> PK| INV_ITEM
  MRP_SCHED -->|FK -> PK| SCHEDULES

```

## Section: Enterprise Project & Resource Accounting

### `Project Costing, Resource Allocation & Billing V1`

```mermaid
erDiagram
  ERP_PROJECT {
    uuid id PK
    uuid legal_entity_id FK
    uuid business_unit_id FK
    string project_code UK
    string name
    string billing_type "fixed_price, time_and_materials, internal_capex"
    decimal budget_amount
    date start_date
    date end_date
    string status "planning, active, on_hold, completed"
  }

  PROJECT_RESOURCE_ASSIGNMENT {
    uuid id PK
    uuid project_id FK
    string role_name
    decimal allocation_pct
    decimal billable_rate
    date start_date
    date end_date
  }

  PROJECT_COST_LINE {
    uuid id PK
    uuid project_id FK
    string cost_source "labor, material, expense, subcontractor"
    decimal cost_amount
    decimal billable_amount
    boolean is_billed
  }

  LEGAL_ENTITY ||--o{ ERP_PROJECT : sponsors
  BUSINESS_UNIT ||--o{ ERP_PROJECT : delivers
  ERP_PROJECT ||--o{ PROJECT_RESOURCE_ASSIGNMENT : staffs
  ERP_PROJECT ||--o{ PROJECT_COST_LINE : accumulates

```

```mermaid
flowchart TD
  subgraph CRM ["CRM Domain"]
    CRM_OPP["OPPORTUNITY (id)"]
  end

  subgraph HR ["HR Domain"]
    HR_EMP["EMPLOYEE (id)"]
    HR_TIME["TIME_ENTRY (id)"]
  end

  subgraph Payroll ["Payroll Domain"]
    PR_STUB["PAY_STUB_LINE (id)"]
  end

  subgraph Accounting ["Accounting Domain"]
    AR_INV["AR_INVOICE (id)"]
  end

  subgraph ERP ["Project Accounting V1"]
    PRJ_OPP["ERP_PROJECT.crm_opportunity_id"]
    RES_EMP["PROJECT_RESOURCE_ASSIGNMENT.employee_id"]
    COST_TIME["PROJECT_COST_LINE.hr_time_entry_id"]
    COST_PAY["PROJECT_COST_LINE.payroll_stub_line_id"]
    COST_INV["PROJECT_COST_LINE.ar_invoice_id"]
  end

  PRJ_OPP -->|FK -> PK| CRM_OPP
  RES_EMP -->|FK -> PK| HR_EMP
  COST_TIME -->|FK -> PK| HR_TIME
  COST_PAY -->|FK -> PK| PR_STUB
  COST_INV -->|FK -> PK| AR_INV

```

## Section: Table Classification Summary

### `Base/Entity Tables V1`

```mermaid
flowchart TD
  subgraph Base_Entity ["Base / Entity Tables"]
    LEGAL_ENTITY
    BUSINESS_UNIT
    INTERCOMPANY_AGREEMENT
    MASTER_DATA_RECORD
    APPROVAL_WORKFLOW
    SALES_ORDER
    SALES_ORDER_LINE
    PURCHASE_REQUISITION
    REQUISITION_LINE
    THREE_WAY_MATCH
    BILL_OF_MATERIALS
    BOM_COMPONENT
    WORK_CENTER
    PRODUCTION_WORK_ORDER
    MRP_RUN
    MRP_PLANNED_ACTION
    ERP_PROJECT
    PROJECT_RESOURCE_ASSIGNMENT
    PROJECT_COST_LINE
  end

```

### `Lookup Tables V1`

```mermaid
flowchart TD
  subgraph Lookup ["Lookup Tables"]
    UNIT_TYPE["BUSINESS_UNIT.unit_type (enum)"]
    MDM_DOMAIN["MASTER_DATA_RECORD.domain_type (enum)"]
    WF_DOC_TYPE["APPROVAL_WORKFLOW.document_type (enum)"]
    SO_STATUS["SALES_ORDER.status (enum)"]
    REQ_STATUS["PURCHASE_REQUISITION.status (enum)"]
    MATCH_STATUS["THREE_WAY_MATCH.match_status (enum)"]
    WO_STATUS["PRODUCTION_WORK_ORDER.status (enum)"]
    MRP_ACTION["MRP_PLANNED_ACTION.action_type (enum)"]
    BILLING_TYPE["ERP_PROJECT.billing_type (enum)"]
  end

```

### `Junction Tables V1`

```mermaid
flowchart TD
  subgraph Junction ["Junction / Association Tables"]
    INTERCOMPANY_AGREEMENT
    SALES_ORDER_LINE
    REQUISITION_LINE
    THREE_WAY_MATCH
    BOM_COMPONENT
    PROJECT_RESOURCE_ASSIGNMENT
  end

```

## Section: Final

### `Final V1`

```mermaid
erDiagram
  LEGAL_ENTITY ||--o{ BUSINESS_UNIT : operates
  BUSINESS_UNIT ||--o{ BUSINESS_UNIT : hierarchy
  LEGAL_ENTITY ||--o{ INTERCOMPANY_AGREEMENT : intercompany_links
  LEGAL_ENTITY ||--o{ MASTER_DATA_RECORD : governs
  LEGAL_ENTITY ||--o{ APPROVAL_WORKFLOW : enforces

  LEGAL_ENTITY ||--o{ SALES_ORDER : books
  BUSINESS_UNIT ||--o{ SALES_ORDER : originates
  SALES_ORDER ||--o{ SALES_ORDER_LINE : itemizes
  LEGAL_ENTITY ||--o{ PURCHASE_REQUISITION : authorizes
  BUSINESS_UNIT ||--o{ PURCHASE_REQUISITION : requests
  PURCHASE_REQUISITION ||--o{ REQUISITION_LINE : details

  LEGAL_ENTITY ||--o{ BILL_OF_MATERIALS : defines
  BILL_OF_MATERIALS ||--o{ BOM_COMPONENT : consumes
  BUSINESS_UNIT ||--o{ WORK_CENTER : operates
  BILL_OF_MATERIALS ||--o{ PRODUCTION_WORK_ORDER : manufactures
  WORK_CENTER ||--o{ PRODUCTION_WORK_ORDER : executes
  LEGAL_ENTITY ||--o{ MRP_RUN : executes
  MRP_RUN ||--o{ MRP_PLANNED_ACTION : recommends

  LEGAL_ENTITY ||--o{ ERP_PROJECT : sponsors
  BUSINESS_UNIT ||--o{ ERP_PROJECT : delivers
  ERP_PROJECT ||--o{ PROJECT_RESOURCE_ASSIGNMENT : staffs
  ERP_PROJECT ||--o{ PROJECT_COST_LINE : accumulates

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    USERS["USERS (id)"]
    ORGANIZATIONS["ORGANIZATIONS (id)"]
    ROLES["ROLES (id)"]
  end

  subgraph Ops_Ext ["Ops & Extensions (Ops / Ext)"]
    AUDIT_LOGS["AUDIT_LOGS (id)"]
    SCHEDULES["SCHEDULES (id)"]
    LOCALES["CURRENCIES_LOCALES (code)"]
  end

  subgraph CRM ["CRM Domain"]
    CRM_ACC["ACCOUNT (id)"]
    CRM_QUOTE["QUOTE (id)"]
    CRM_OPP["OPPORTUNITY (id)"]
  end

  subgraph HR_Payroll ["HR & Payroll Domains"]
    HR_EMP["EMPLOYEE (id)"]
    HR_TIME["TIME_ENTRY (id)"]
    PR_STUB["PAY_STUB_LINE (id)"]
  end

  subgraph Inv_WMS ["Inventory & Warehouse Domains"]
    INV_ITEM["ITEM (id)"]
    INV_RES["STOCK_RESERVATION (id)"]
    INV_PO["PURCHASE_ORDER (id)"]
    WMS_ORD["OUTBOUND_ORDER (id)"]
    WMS_ASN["INBOUND_ASN (id)"]
    WMS_LOC["LOCATION (id)"]
  end

  subgraph Accounting ["Accounting Domain"]
    LEDGER["LEDGER (id)"]
    COST_CENTER["COST_CENTER (id)"]
    AR_INV["AR_INVOICE (id)"]
    AP_BILL["AP_BILL (id)"]
    JE["JOURNAL_ENTRY (id)"]
  end

  subgraph ERP_Core ["ERP Orchestration Foreign Keys"]
    ERP_FND["LEGAL_ENTITY.organization_id / APPROVAL_WORKFLOW.approver_role_id / decided_by_user_id"]
    ERP_OPS["MASTER_DATA_RECORD.audit_log_id / MRP_RUN.schedule_id / LEGAL_ENTITY.functional_currency_code"]
    ERP_CRM["SALES_ORDER.crm_account_id / crm_quote_id / ERP_PROJECT.crm_opportunity_id"]
    ERP_HR["PURCHASE_REQUISITION.requester_employee_id / PROJECT_RESOURCE_ASSIGNMENT.employee_id / PROJECT_COST_LINE.hr_time_entry_id / payroll_stub_line_id"]
    ERP_INV["SALES_ORDER_LINE.inventory_item_id / stock_reservation_id / REQUISITION_LINE.inventory_item_id / THREE_WAY_MATCH.purchase_order_id / BILL_OF_MATERIALS.finished_item_id / BOM_COMPONENT.component_item_id / MRP_PLANNED_ACTION.inventory_item_id"]
    ERP_WMS["SALES_ORDER.wms_outbound_order_id / THREE_WAY_MATCH.inbound_asn_id / WORK_CENTER.wms_staging_location_id"]
    ERP_ACC["LEGAL_ENTITY.primary_ledger_id / BUSINESS_UNIT.cost_center_id / SALES_ORDER.ar_invoice_id / PROJECT_COST_LINE.ar_invoice_id / THREE_WAY_MATCH.ap_bill_id / PRODUCTION_WORK_ORDER.wip_journal_entry_id"]
  end

  ERP_FND -->|FK -> PK| USERS
  ERP_FND -->|FK -> PK| ORGANIZATIONS
  ERP_FND -->|FK -> PK| ROLES
  ERP_OPS -->|FK -> PK| AUDIT_LOGS
  ERP_OPS -->|FK -> PK| SCHEDULES
  ERP_OPS -->|FK -> PK| LOCALES
  ERP_CRM -->|FK -> PK| CRM_ACC
  ERP_CRM -->|FK -> PK| CRM_QUOTE
  ERP_CRM -->|FK -> PK| CRM_OPP
  ERP_HR -->|FK -> PK| HR_EMP
  ERP_HR -->|FK -> PK| HR_TIME
  ERP_HR -->|FK -> PK| PR_STUB
  ERP_INV -->|FK -> PK| INV_ITEM
  ERP_INV -->|FK -> PK| INV_RES
  ERP_INV -->|FK -> PK| INV_PO
  ERP_WMS -->|FK -> PK| WMS_ORD
  ERP_WMS -->|FK -> PK| WMS_ASN
  ERP_WMS -->|FK -> PK| WMS_LOC
  ERP_ACC -->|FK -> PK| LEDGER
  ERP_ACC -->|FK -> PK| COST_CENTER
  ERP_ACC -->|FK -> PK| AR_INV
  ERP_ACC -->|FK -> PK| AP_BILL
  ERP_ACC -->|FK -> PK| JE

```
