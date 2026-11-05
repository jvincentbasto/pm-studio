# ECommerce

## Section: Product Catalog & Variant Architecture

### `Products, Variants & Attributes V1`

```mermaid
erDiagram
  products {
    uuid id PK
    uuid organization_id FK
    uuid category_taxonomy_id FK
    varchar title
    varchar slug UK
    text description
    varchar product_type "PHYSICAL, DIGITAL, SERVICE, BUNDLE"
    varchar status "DRAFT, ACTIVE, ARCHIVED"
    timestamp created_at
  }

  product_variants {
    uuid id PK
    uuid product_id FK
    varchar sku UK
    varchar barcode
    decimal base_price
    decimal compare_at_price
    decimal cost_price
    decimal weight_grams
    boolean is_taxable
    boolean is_active
  }

  variant_attributes {
    uuid id PK
    uuid variant_id FK
    varchar attribute_key "COLOR, SIZE, MATERIAL"
    varchar attribute_value
  }

  product_media {
    uuid id PK
    uuid product_id FK
    uuid variant_id FK
    uuid file_id FK
    integer sort_order
    boolean is_primary
  }

  products ||--|{ product_variants : "has variations"
  product_variants ||--o{ variant_attributes : "defined by"
  products ||--o{ product_media : "showcases"
  product_variants ||--o{ product_media : "displays"

```

```mermaid
flowchart TD
  %% FK (related) -> PK (unrelated/cross-domain)
  subgraph Fnd ["Core Foundation (Fnd)"]
    organizations["organizations (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    taxonomies["taxonomies (id)"]
    files["files (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    search_indexes["search_indexes (id)"]
  end

  products_org["products.organization_id"] --> organizations
  products_cat["products.category_taxonomy_id"] --> taxonomies
  product_media_file["product_media.file_id"] --> files
  products_search["products.id"] -.-> search_indexes

```

## Section: Inventory & Multi-Warehouse Stock

### `Warehouses, Stock Levels & Reservations V1`

```mermaid
erDiagram
  warehouses {
    uuid id PK
    uuid organization_id FK
    varchar code UK
    varchar name
    varchar country_code
    boolean is_fulfillment_center
    boolean is_active
  }

  inventory_items {
    uuid id PK
    uuid variant_id FK
    uuid warehouse_id FK
    integer quantity_on_hand
    integer quantity_reserved
    integer reorder_threshold
    timestamp updated_at
  }

  inventory_ledger {
    uuid id PK
    uuid inventory_item_id FK
    uuid reference_id
    varchar reference_type "ORDER, RESTOCK, RETURN, ADJUSTMENT"
    integer quantity_delta
    text reason
    timestamp created_at
  }

  warehouses ||--o{ inventory_items : "stores"
  inventory_items ||--o{ inventory_ledger : "tracks movements"

```

```mermaid
flowchart TD
  %% FK (related) -> PK (unrelated/cross-domain)
  subgraph Fnd ["Core Foundation (Fnd)"]
    organizations["organizations (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    audit_logs["audit_logs (id)"]
  end

  warehouses_org["warehouses.organization_id"] --> organizations
  inventory_ledger_audit["inventory_ledger.id"] -.-> audit_logs

```

## Section: Shopping Cart & Checkout Flow

### `Carts & Abandoned Recovery V1`

```mermaid
erDiagram
  shopping_carts {
    uuid id PK
    uuid organization_id FK
    uuid customer_user_id FK
    varchar session_token
    varchar currency_code
    varchar status "ACTIVE, MERGED, CONVERTED, ABANDONED"
    timestamp expires_at
    timestamp updated_at
  }

  cart_items {
    uuid id PK
    uuid cart_id FK
    uuid variant_id FK
    integer quantity
    decimal unit_price_snapshot
    timestamp added_at
  }

  shopping_carts ||--o{ cart_items : "contains"

```

```mermaid
flowchart TD
  %% FK (related) -> PK (unrelated/cross-domain)
  subgraph Fnd ["Core Foundation (Fnd)"]
    organizations["organizations (id)"]
    users["users (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    engagement_events["engagement_events (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    notifications["notifications (id)"]
  end

  shopping_carts_org["shopping_carts.organization_id"] --> organizations
  shopping_carts_user["shopping_carts.customer_user_id"] --> users
  shopping_carts_eng["shopping_carts.id"] -.-> engagement_events
  shopping_carts_notif["shopping_carts.id"] -.-> notifications

```

## Section: Order Management & Financial Settlement

### `Orders, Line Items & Refunds V1`

```mermaid
erDiagram
  orders {
    uuid id PK
    uuid organization_id FK
    uuid customer_user_id FK
    varchar order_number UK
    varchar status "PENDING, PAID, PROCESSING, SHIPPED, DELIVERED, CANCELLED"
    varchar financial_status "UNPAID, AUTHORIZED, PAID, PARTIALLY_REFUNDED, REFUNDED"
    varchar currency_code
    decimal subtotal_amount
    decimal discount_total
    decimal tax_total
    decimal shipping_total
    decimal grand_total
    jsonb shipping_address_snapshot
    jsonb billing_address_snapshot
    timestamp placed_at
  }

  order_items {
    uuid id PK
    uuid order_id FK
    uuid variant_id FK
    varchar sku_snapshot
    varchar title_snapshot
    integer quantity
    decimal unit_price
    decimal tax_amount
    decimal discount_amount
    decimal line_total
  }

  order_refunds {
    uuid id PK
    uuid order_id FK
    uuid processed_by_user_id FK
    decimal refund_amount
    varchar reason_code
    text notes
    timestamp created_at
  }

  orders ||--|{ order_items : "comprises"
  orders ||--o{ order_refunds : "issues"

```

```mermaid
flowchart TD
  %% FK (related) -> PK (unrelated/cross-domain)
  subgraph Fnd ["Core Foundation (Fnd)"]
    organizations["organizations (id)"]
    users["users (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    invoices["invoices (id)"]
    payments["payments (id)"]
    notifications["notifications (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    audit_logs["audit_logs (id)"]
  end

  orders_org["orders.organization_id"] --> organizations
  orders_cust["orders.customer_user_id"] --> users
  order_refunds_user["order_refunds.processed_by_user_id"] --> users
  orders_inv["orders.id"] -.-> invoices
  orders_pay["orders.id"] -.-> payments
  orders_notif["orders.id"] -.-> notifications
  order_refunds_audit["order_refunds.id"] -.-> audit_logs

```

## Section: Fulfillment, Logistics & Returns (RMA)

### `Shipments & Return Merchandise Authorizations V1`

```mermaid
erDiagram
  shipments {
    uuid id PK
    uuid order_id FK
    uuid warehouse_id FK
    varchar carrier_code
    varchar tracking_number
    varchar status "LABEL_CREATED, IN_TRANSIT, OUT_FOR_DELIVERY, DELIVERED, EXCEPTION"
    timestamp shipped_at
    timestamp delivered_at
  }

  shipment_items {
    uuid shipment_id PK, FK
    uuid order_item_id PK, FK
    integer quantity_shipped
  }

  return_requests {
    uuid id PK
    uuid order_id FK
    varchar rma_number UK
    varchar status "REQUESTED, APPROVED, RECEIVED, INSPECTED, REJECTED, COMPLETED"
    varchar resolution_type "REFUND, EXCHANGE, STORE_CREDIT"
    timestamp created_at
  }

  return_items {
    uuid id PK
    uuid return_request_id FK
    uuid order_item_id FK
    integer quantity_returned
    varchar item_condition "UNOPENED, DAMAGED, DEFECTIVE"
    boolean restock_to_inventory
  }

  shipments ||--|{ shipment_items : "dispatches"
  return_requests ||--|{ return_items : "authorizes"

```

```mermaid
flowchart TD
  %% FK (related) -> PK (unrelated/cross-domain)
  subgraph Ext ["Optional Extensions (Ext)"]
    integrations["integrations (id)"]
    monitoring_events["monitoring_events (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    notifications["notifications (id)"]
  end

  shipments_carrier["shipments.carrier_code"] -.-> integrations
  shipments_mon["shipments.status"] -.-> monitoring_events
  return_requests_notif["return_requests.id"] -.-> notifications

```

## Section: Promotions & Dynamic Pricing Engine

### `Discounts, Coupons & Price Lists V1`

```mermaid
erDiagram
  promotions {
    uuid id PK
    uuid organization_id FK
    varchar name
    varchar discount_type "PERCENTAGE, FIXED_AMOUNT, FREE_SHIPPING, BUY_X_GET_Y"
    decimal discount_value
    decimal min_order_amount
    integer max_total_uses
    integer max_uses_per_customer
    timestamp starts_at
    timestamp ends_at
    boolean is_active
  }

  coupon_codes {
    uuid id PK
    uuid promotion_id FK
    varchar code UK
    integer times_used
    boolean is_active
  }

  order_promotions {
    uuid order_id PK, FK
    uuid promotion_id PK, FK
    uuid coupon_code_id FK
    decimal applied_discount_amount
  }

  price_lists {
    uuid id PK
    uuid organization_id FK
    varchar name
    varchar currency_code
    varchar target_segment "RETAIL, WHOLESALE, VIP"
    timestamp valid_from
    timestamp valid_to
  }

  price_list_entries {
    uuid price_list_id PK, FK
    uuid variant_id PK, FK
    integer min_quantity
    decimal override_price
  }

  promotions ||--o{ coupon_codes : "redeemed via"
  promotions ||--o{ order_promotions : "applied to"
  price_lists ||--|{ price_list_entries : "defines tiers"

```

```mermaid
flowchart TD
  %% FK (related) -> PK (unrelated/cross-domain)
  subgraph Fnd ["Core Foundation (Fnd)"]
    organizations["organizations (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    localizations["localizations (currency_code)"]
  end

  promotions_org["promotions.organization_id"] --> organizations
  price_lists_org["price_lists.organization_id"] --> organizations
  price_lists_loc["price_lists.currency_code"] -.-> localizations

```

## Section: Enterprise Marketplace & Vendor Settlement

### `Multi-Vendor Splits & Payouts V1`

```mermaid
erDiagram
  vendor_profiles {
    uuid id PK
    uuid organization_id FK
    uuid vendor_org_id FK
    decimal commission_rate_pct
    varchar payout_schedule "DAILY, WEEKLY, MONTHLY"
    varchar status "PENDING_KYC, ACTIVE, SUSPENDED"
  }

  sub_orders {
    uuid id PK
    uuid parent_order_id FK
    uuid vendor_profile_id FK
    varchar sub_order_number UK
    decimal gross_amount
    decimal platform_fee_amount
    decimal net_vendor_amount
    varchar settlement_status "UNSETTLED, HELD, SCHEDULED, PAID_OUT"
  }

  vendor_profiles ||--o{ sub_orders : "fulfills"

```

```mermaid
flowchart TD
  %% FK (related) -> PK (unrelated/cross-domain)
  subgraph Fnd ["Core Foundation (Fnd)"]
    organizations["organizations (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    billing_accounts["billing_accounts (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    data_governance_policies["data_governance_policies (id)"]
  end

  vendor_profiles_host["vendor_profiles.organization_id"] --> organizations
  vendor_profiles_seller["vendor_profiles.vendor_org_id"] --> organizations
  sub_orders_billing["sub_orders.id"] -.-> billing_accounts
  sub_orders_gov["sub_orders.id"] -.-> data_governance_policies

```

## Section: Table Classification Summary

### `Base/Entity Tables V1`

```mermaid
flowchart TD
  subgraph Base_Entity ["Base / Entity Tables"]
    products
    product_variants
    variant_attributes
    product_media
    warehouses
    inventory_items
    inventory_ledger
    shopping_carts
    cart_items
    orders
    order_items
    order_refunds
    shipments
    return_requests
    return_items
    promotions
    coupon_codes
    price_lists
    vendor_profiles
    sub_orders
  end

```

### `Lookup Tables V1`

```mermaid
flowchart TD
  subgraph Lookup ["Lookup Tables"]
    product_types["(Enum) product_type"]
    order_statuses["(Enum) order_status"]
    financial_statuses["(Enum) financial_status"]
    shipment_statuses["(Enum) shipment_status"]
    discount_types["(Enum) discount_type"]
    rma_resolutions["(Enum) resolution_type"]
  end

```

### `Junction Tables V1`

```mermaid
flowchart TD
  subgraph Junction ["Junction / Association Tables"]
    shipment_items
    order_promotions
    price_list_entries
  end

```

## Section: Final

### `Final V1`

```mermaid
erDiagram
  products {
    uuid id PK
    uuid organization_id FK
    uuid category_taxonomy_id FK
    varchar title
    varchar slug UK
    varchar product_type
    varchar status
    timestamp created_at
  }

  product_variants {
    uuid id PK
    uuid product_id FK
    varchar sku UK
    decimal base_price
    decimal cost_price
    boolean is_taxable
    boolean is_active
  }

  variant_attributes {
    uuid id PK
    uuid variant_id FK
    varchar attribute_key
    varchar attribute_value
  }

  product_media {
    uuid id PK
    uuid product_id FK
    uuid variant_id FK
    uuid file_id FK
    integer sort_order
    boolean is_primary
  }

  warehouses {
    uuid id PK
    uuid organization_id FK
    varchar code UK
    varchar name
    varchar country_code
    boolean is_active
  }

  inventory_items {
    uuid id PK
    uuid variant_id FK
    uuid warehouse_id FK
    integer quantity_on_hand
    integer quantity_reserved
    integer reorder_threshold
  }

  inventory_ledger {
    uuid id PK
    uuid inventory_item_id FK
    uuid reference_id
    varchar reference_type
    integer quantity_delta
    timestamp created_at
  }

  shopping_carts {
    uuid id PK
    uuid organization_id FK
    uuid customer_user_id FK
    varchar currency_code
    varchar status
    timestamp expires_at
  }

  cart_items {
    uuid id PK
    uuid cart_id FK
    uuid variant_id FK
    integer quantity
    decimal unit_price_snapshot
  }

  orders {
    uuid id PK
    uuid organization_id FK
    uuid customer_user_id FK
    varchar order_number UK
    varchar status
    varchar financial_status
    varchar currency_code
    decimal subtotal_amount
    decimal discount_total
    decimal tax_total
    decimal shipping_total
    decimal grand_total
    timestamp placed_at
  }

  order_items {
    uuid id PK
    uuid order_id FK
    uuid variant_id FK
    integer quantity
    decimal unit_price
    decimal line_total
  }

  order_refunds {
    uuid id PK
    uuid order_id FK
    uuid processed_by_user_id FK
    decimal refund_amount
    varchar reason_code
    timestamp created_at
  }

  shipments {
    uuid id PK
    uuid order_id FK
    uuid warehouse_id FK
    varchar carrier_code
    varchar tracking_number
    varchar status
    timestamp shipped_at
  }

  shipment_items {
    uuid shipment_id PK, FK
    uuid order_item_id PK, FK
    integer quantity_shipped
  }

  return_requests {
    uuid id PK
    uuid order_id FK
    varchar rma_number UK
    varchar status
    varchar resolution_type
    timestamp created_at
  }

  return_items {
    uuid id PK
    uuid return_request_id FK
    uuid order_item_id FK
    integer quantity_returned
    varchar item_condition
    boolean restock_to_inventory
  }

  promotions {
    uuid id PK
    uuid organization_id FK
    varchar name
    varchar discount_type
    decimal discount_value
    timestamp starts_at
    timestamp ends_at
  }

  coupon_codes {
    uuid id PK
    uuid promotion_id FK
    varchar code UK
    integer times_used
  }

  order_promotions {
    uuid order_id PK, FK
    uuid promotion_id PK, FK
    uuid coupon_code_id FK
    decimal applied_discount_amount
  }

  price_lists {
    uuid id PK
    uuid organization_id FK
    varchar name
    varchar currency_code
    varchar target_segment
  }

  price_list_entries {
    uuid price_list_id PK, FK
    uuid variant_id PK, FK
    integer min_quantity
    decimal override_price
  }

  vendor_profiles {
    uuid id PK
    uuid organization_id FK
    uuid vendor_org_id FK
    decimal commission_rate_pct
    varchar status
  }

  sub_orders {
    uuid id PK
    uuid parent_order_id FK
    uuid vendor_profile_id FK
    varchar sub_order_number UK
    decimal gross_amount
    decimal platform_fee_amount
    decimal net_vendor_amount
    varchar settlement_status
  }

  products ||--|{ product_variants : "has"
  products ||--o{ product_media : "has"
  product_variants ||--o{ variant_attributes : "has"
  product_variants ||--o{ product_media : "has"
  product_variants ||--o{ inventory_items : "stocked in"
  product_variants ||--o{ cart_items : "added to"
  product_variants ||--o{ order_items : "ordered as"
  product_variants ||--o{ price_list_entries : "priced in"
  warehouses ||--o{ inventory_items : "holds"
  warehouses ||--o{ shipments : "dispatches"
  inventory_items ||--o{ inventory_ledger : "logs"
  shopping_carts ||--|{ cart_items : "contains"
  orders ||--|{ order_items : "contains"
  orders ||--o{ order_refunds : "has"
  orders ||--o{ shipments : "fulfilled by"
  orders ||--o{ return_requests : "has"
  orders ||--o{ order_promotions : "applies"
  orders ||--o{ sub_orders : "splits into"
  order_items ||--o{ shipment_items : "packed in"
  order_items ||--o{ return_items : "returned via"
  shipments ||--|{ shipment_items : "contains"
  return_requests ||--|{ return_items : "contains"
  promotions ||--o{ coupon_codes : "has"
  promotions ||--o{ order_promotions : "used in"
  coupon_codes ||--o{ order_promotions : "redeemed in"
  price_lists ||--|{ price_list_entries : "contains"
  vendor_profiles ||--o{ sub_orders : "owns"

```

```mermaid
flowchart TD
  %% FK (related) -> PK (unrelated/cross-domain)
  subgraph Fnd ["Core Foundation (Fnd)"]
    organizations["organizations (id)"]
    users["users (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    taxonomies["taxonomies (id)"]
    files["files (id)"]
    invoices["invoices (id)"]
    payments["payments (id)"]
    billing_accounts["billing_accounts (id)"]
    notifications["notifications (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    audit_logs["audit_logs (id)"]
    search_indexes["search_indexes (id)"]
    engagement_events["engagement_events (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    integrations["integrations (id)"]
    localizations["localizations (currency_code)"]
    monitoring_events["monitoring_events (id)"]
    data_governance_policies["data_governance_policies (id)"]
  end

  %% Foundation Links
  products_org["products.organization_id"] --> organizations
  warehouses_org["warehouses.organization_id"] --> organizations
  carts_org["shopping_carts.organization_id"] --> organizations
  carts_user["shopping_carts.customer_user_id"] --> users
  orders_org["orders.organization_id"] --> organizations
  orders_user["orders.customer_user_id"] --> users
  refunds_user["order_refunds.processed_by_user_id"] --> users
  promotions_org["promotions.organization_id"] --> organizations
  price_lists_org["price_lists.organization_id"] --> organizations
  vendors_host["vendor_profiles.organization_id"] --> organizations
  vendors_seller["vendor_profiles.vendor_org_id"] --> organizations

  %% Utilities Links
  products_tax["products.category_taxonomy_id"] --> taxonomies
  media_file["product_media.file_id"] --> files
  orders_inv["orders.id"] -.-> invoices
  orders_pay["orders.id"] -.-> payments
  sub_orders_bill["sub_orders.id"] -.-> billing_accounts
  orders_notif["orders.id"] -.-> notifications
  carts_notif["shopping_carts.id"] -.-> notifications

  %% Ops Links
  products_search["products.id"] -.-> search_indexes
  ledger_audit["inventory_ledger.id"] -.-> audit_logs
  refunds_audit["order_refunds.id"] -.-> audit_logs
  carts_eng["shopping_carts.id"] -.-> engagement_events

  %% Extensions Links
  shipments_int["shipments.carrier_code"] -.-> integrations
  price_lists_loc["price_lists.currency_code"] -.-> localizations
  shipments_mon["shipments.status"] -.-> monitoring_events
  sub_orders_gov["sub_orders.id"] -.-> data_governance_policies

```
