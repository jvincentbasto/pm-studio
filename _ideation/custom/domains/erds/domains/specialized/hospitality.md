# Hospitality

## Section: Property Inventory & Dynamic Rate Management

### `Hotels, Room Types & Physical Keys V1`

```mermaid
erDiagram
  HOTEL_PROPERTY {
    uuid id PK
    uuid operator_org_id FK "Ref: Fnd.ORGANIZATION"
    varchar property_code UK "MNL-HTL-01, BOR-RES-02"
    varchar property_name
    varchar property_category "HOTEL, RESORT, BOUTIQUE, SERVICED_APARTMENT"
    varchar address_line
    varchar city
    varchar timezone
    time standard_check_in_time "14:00:00"
    time standard_check_out_time "12:00:00"
    boolean is_active
  }

  ROOM_TYPE {
    uuid id PK
    uuid property_id FK
    varchar code UK "STD_KING, DLX_TWIN, EXEC_SUITE"
    varchar name
    int max_adults
    int max_children
    decimal floor_area_sqm
    decimal base_rack_rate
    char currency_code
  }

  ROOM_UNIT {
    uuid id PK
    uuid property_id FK
    uuid room_type_id FK
    varchar room_number "101, 1408, VILLA-03"
    int floor_number
    varchar housekeeping_status "CLEAN, DIRTY, INSPECTED, OUT_OF_ORDER"
    varchar occupancy_status "VACANT, OCCUPIED, DUE_OUT"
  }

  HOTEL_PROPERTY ||--|{ ROOM_TYPE : "defines"
  HOTEL_PROPERTY ||--|{ ROOM_UNIT : "contains"
  ROOM_TYPE ||--o{ ROOM_UNIT : "categorizes"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_ORG["ORGANIZATION (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_TAX["AMENITY_TAG (id)"]
    Utils_FILE["ROOM_GALLERY_MEDIA (id)"]
  end

  subgraph Property_V1 ["Property Inventory V1"]
    HOTEL_PROPERTY["HOTEL_PROPERTY (operator_org_id)"]
    ROOM_TYPE["ROOM_TYPE (id)"]
  end

  HOTEL_PROPERTY -->|operator_org_id -> id| Fnd_ORG
  ROOM_TYPE -.->|ocean view, balcony, non-smoking| Utils_TAX
  ROOM_TYPE -.->|photos & floorplans| Utils_FILE

```

### `Rate Plans, Seasons & Daily Yield Inventory V2`

```mermaid
erDiagram
  ROOM_TYPE {
    uuid id PK
    varchar code UK
    decimal base_rack_rate
  }

  RATE_PLAN {
    uuid id PK
    uuid property_id FK "Ref: HOTEL_PROPERTY"
    varchar plan_code UK "BAR_FLEX, EARLY_BIRD_NR, B&B_PKG, CORP_GOV"
    varchar plan_name
    varchar meal_plan "ROOM_ONLY, BREAKFAST_INCLUDED, HALF_BOARD, ALL_INCLUSIVE"
    boolean is_refundable
    int free_cancellation_hours
    boolean is_active
  }

  DAILY_RATE_INVENTORY {
    uuid id PK
    uuid room_type_id FK
    uuid rate_plan_id FK
    date stay_date
    decimal nightly_rate
    int total_allotment
    int rooms_sold
    int min_length_of_stay
    boolean stop_sell_flag
  }

  ROOM_TYPE ||--|{ DAILY_RATE_INVENTORY : "priced_for"
  RATE_PLAN ||--|{ DAILY_RATE_INVENTORY : "governs"

```

```mermaid
flowchart TD
  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_CFG["SEASONAL_YIELD_RULE (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    Ext_INTG["OTA_CHANNEL_MANAGER (id)"]
  end

  subgraph Property_V2 ["Rate Management V2"]
    DAILY_RATE_INVENTORY["DAILY_RATE_INVENTORY (id)"]
  end

  DAILY_RATE_INVENTORY -.->|applies occupancy surge rules| Utils_CFG
  DAILY_RATE_INVENTORY -.->|pushes ARI to Agoda/Booking/Expedia| Ext_INTG

```

## Section: Reservations & Front-Desk Operations (PMS)

### `Bookings, Room Stays & Registered Guests V1`

```mermaid
erDiagram
  GUEST_PROFILE {
    uuid id PK
    uuid user_id FK "Ref: Fnd.USER (Nullable for walk-in)"
    varchar first_name
    varchar last_name
    varchar email
    varchar phone
    varchar nationality_code
    varchar id_passport_number_encrypted
    varchar vip_tier "STANDARD, SILVER, GOLD, PLATINUM"
    text dietary_and_room_preferences
  }

  RESERVATION {
    uuid id PK
    uuid property_id FK "Ref: HOTEL_PROPERTY"
    uuid primary_guest_id FK
    uuid booking_agency_org_id FK "Ref: Fnd.ORGANIZATION (OTA/Corp)"
    varchar confirmation_code UK
    varchar booking_source "DIRECT_WEB, WALK_IN, OTA_BOOKING, CORPORATE_PORTAL"
    date check_in_date
    date check_out_date
    int adults_count
    int children_count
    decimal total_quoted_amount
    char currency_code
    varchar status "CONFIRMED, CHECKED_IN, CHECKED_OUT, CANCELLED, NO_SHOW"
    timestamptz booked_at
  }

  RESERVATION_ROOM_STAY {
    uuid id PK
    uuid reservation_id FK
    uuid room_type_id FK "Ref: ROOM_TYPE"
    uuid assigned_room_id FK "Ref: ROOM_UNIT (Nullable until check-in)"
    uuid rate_plan_id FK "Ref: RATE_PLAN"
    date arrival_date
    date departure_date
    decimal agreed_nightly_rate
    timestamptz actual_checked_in_at
    timestamptz actual_checked_out_at
  }

  RESERVATION_OCCUPANT {
    uuid id PK
    uuid room_stay_id FK
    uuid guest_id FK
    boolean is_primary_occupant
  }

  GUEST_PROFILE ||--o{ RESERVATION : "books"
  RESERVATION ||--|{ RESERVATION_ROOM_STAY : "reserves"
  RESERVATION_ROOM_STAY ||--|{ RESERVATION_OCCUPANT : "houses"
  GUEST_PROFILE ||--o{ RESERVATION_OCCUPANT : "registered_in"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER (id)"]
    Fnd_ORG["ORGANIZATION (id)"]
    Fnd_SEC["PII_VAULT_POLICY (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_NOTIF["BOOKING_CONFIRMATION_EMAIL (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    Ext_INTG["SMART_KEYCARD_ENCODER (id)"]
  end

  subgraph PMS_V1 ["Reservations & Front-Desk V1"]
    GUEST_PROFILE["GUEST_PROFILE (user_id)"]
    RESERVATION["RESERVATION (booking_agency_org_id)"]
    RESERVATION_ROOM_STAY["RESERVATION_ROOM_STAY (id)"]
  end

  GUEST_PROFILE -->|user_id -> id| Fnd_USER
  GUEST_PROFILE -.->|encrypts passport/ID| Fnd_SEC
  RESERVATION -->|booking_agency_org_id -> id| Fnd_ORG
  RESERVATION -.->|sends pre-arrival email| Utils_NOTIF
  RESERVATION_ROOM_STAY -.->|issues BLE/RFID room key| Ext_INTG

```

## Section: Guest Folios, POS & Night Audit

### `Master Folios, Incidentals & F&B Room Charges V1`

```mermaid
erDiagram
  GUEST_FOLIO {
    uuid id PK
    uuid reservation_id FK "Ref: RESERVATION"
    varchar folio_number UK
    varchar folio_type "GUEST_PERSONAL, CORPORATE_MASTER, GROUP_EVENT"
    decimal total_charges
    decimal total_payments
    decimal balance_due
    char currency_code
    varchar status "OPEN, SETTLED, DISPUTED, WRITTEN_OFF"
    timestamptz closed_at
  }

  FOLIO_LINE_ITEM {
    uuid id PK
    uuid folio_id FK
    uuid posted_by_user_id FK "Ref: Fnd.USER"
    varchar charge_category "ROOM_TARIFF, FNB_RESTAURANT, SPA_WELLNESS, MINIBAR, CITY_TAX, DEPOSIT_PAYMENT"
    varchar description
    decimal unit_amount
    int quantity
    decimal tax_amount
    decimal net_amount
    varchar pos_check_reference "Nullable"
    date business_audit_date
    timestamptz posted_at
  }

  GUEST_FOLIO ||--|{ FOLIO_LINE_ITEM : "itemizes"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_BILLING["CARD_TERMINAL_PAYMENT (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    Ops_AUDIT["NIGHT_AUDIT_LEDGER_LOG (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    Ext_SCHED["NIGHT_AUDIT_CRON (id)"]
    Ext_INTG["RESTAURANT_SPA_POS_API (id)"]
  end

  subgraph Folio_V1 ["Guest Folios V1"]
    GUEST_FOLIO["GUEST_FOLIO (id)"]
    FOLIO_LINE_ITEM["FOLIO_LINE_ITEM (posted_by_user_id)"]
  end

  GUEST_FOLIO -.->|processes checkout card payment| Utils_BILLING
  FOLIO_LINE_ITEM -->|posted_by_user_id -> id| Fnd_USER
  FOLIO_LINE_ITEM -.->|posts nightly room & tax| Ext_SCHED
  FOLIO_LINE_ITEM -.->|ingests restaurant/bar tabs| Ext_INTG
  FOLIO_LINE_ITEM -.->|immutable financial trail| Ops_AUDIT

```

## Section: Housekeeping & Facility Engineering

### `Turnover Tasks, Linen & Room Maintenance V1`

```mermaid
erDiagram
  HOUSEKEEPING_TASK {
    uuid id PK
    uuid room_id FK "Ref: ROOM_UNIT"
    uuid assigned_attendant_id FK "Ref: Fnd.USER"
    uuid inspected_by_supervisor_id FK "Ref: Fnd.USER"
    varchar task_type "CHECKOUT_TURNOVER, STAYOVER_REFRESH, DEEP_CLEAN, TURNDOWN"
    varchar priority "NORMAL, RUSH_VIP_ARRIVAL"
    varchar status "PENDING, IN_PROGRESS, COMPLETED, INSPECTED"
    date scheduled_date
    timestamptz completed_at
  }

  ROOM_MAINTENANCE_TICKET {
    uuid id PK
    uuid room_id FK "Ref: ROOM_UNIT"
    uuid reported_by_user_id FK "Ref: Fnd.USER"
    varchar issue_category "HVAC, PLUMBING, TV_WIFI, FURNITURE, LOCK"
    text description
    boolean requires_out_of_order_block
    varchar status "OPEN, ASSIGNED, RESOLVED"
    timestamptz reported_at
  }

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_NOTIF["STAFF_MOBILE_PUSH (id)"]
  end

  subgraph Housekeeping_V1 ["Housekeeping V1"]
    HOUSEKEEPING_TASK["HOUSEKEEPING_TASK (assigned_attendant_id, inspected_by_supervisor_id)"]
    ROOM_MAINTENANCE_TICKET["ROOM_MAINTENANCE_TICKET (reported_by_user_id)"]
  end

  HOUSEKEEPING_TASK -->|assigned_attendant_id -> id| Fnd_USER
  HOUSEKEEPING_TASK -->|inspected_by_supervisor_id -> id| Fnd_USER
  HOUSEKEEPING_TASK -.->|alerts attendant on early checkout| Utils_NOTIF
  ROOM_MAINTENANCE_TICKET -->|reported_by_user_id -> id| Fnd_USER

```

## Section: Table Classification Summary

### `Base/Entity Tables V1`

```mermaid
flowchart TD
  subgraph Base_Entity ["Base / Entity Tables"]
    HOTEL_PROPERTY["HOTEL_PROPERTY"]
    ROOM_TYPE["ROOM_TYPE"]
    ROOM_UNIT["ROOM_UNIT"]
    RATE_PLAN["RATE_PLAN"]
    DAILY_RATE_INVENTORY["DAILY_RATE_INVENTORY"]
    GUEST_PROFILE["GUEST_PROFILE"]
    RESERVATION["RESERVATION"]
    RESERVATION_ROOM_STAY["RESERVATION_ROOM_STAY"]
    RESERVATION_OCCUPANT["RESERVATION_OCCUPANT"]
    GUEST_FOLIO["GUEST_FOLIO"]
    FOLIO_LINE_ITEM["FOLIO_LINE_ITEM"]
    HOUSEKEEPING_TASK["HOUSEKEEPING_TASK"]
    ROOM_MAINTENANCE_TICKET["ROOM_MAINTENANCE_TICKET"]
  end

```

### `Lookup Tables V1`

```mermaid
flowchart TD
  subgraph Lookup ["Lookup Tables"]
    ROOM_TYPE_LKP["ROOM_TYPE"]
    RATE_PLAN_LKP["RATE_PLAN"]
  end

```

### `Junction Tables V1`

```mermaid
flowchart TD
  subgraph Junction ["Junction / Association Tables"]
    DAILY_INV_JUNC["DAILY_RATE_INVENTORY (ROOM_TYPE <-> RATE_PLAN)"]
    RES_OCCUPANT_JUNC["RESERVATION_OCCUPANT (RESERVATION_ROOM_STAY <-> GUEST_PROFILE)"]
  end

```

## Section: Final

### `Final V1`

```mermaid
erDiagram
  HOTEL_PROPERTY ||--|{ ROOM_TYPE : "defines"
  HOTEL_PROPERTY ||--|{ ROOM_UNIT : "contains"
  ROOM_TYPE ||--o{ ROOM_UNIT : "categorizes"
  HOTEL_PROPERTY ||--|{ RATE_PLAN : "offers"
  ROOM_TYPE ||--|{ DAILY_RATE_INVENTORY : "priced_for"
  RATE_PLAN ||--|{ DAILY_RATE_INVENTORY : "governs"
  GUEST_PROFILE ||--o{ RESERVATION : "books"
  HOTEL_PROPERTY ||--o{ RESERVATION : "hosts"
  RESERVATION ||--|{ RESERVATION_ROOM_STAY : "reserves"
  ROOM_TYPE ||--o{ RESERVATION_ROOM_STAY : "booked_as"
  ROOM_UNIT ||--o{ RESERVATION_ROOM_STAY : "assigned_to"
  RATE_PLAN ||--o{ RESERVATION_ROOM_STAY : "priced_under"
  RESERVATION_ROOM_STAY ||--|{ RESERVATION_OCCUPANT : "houses"
  GUEST_PROFILE ||--o{ RESERVATION_OCCUPANT : "registered_in"
  RESERVATION ||--|{ GUEST_FOLIO : "billed_via"
  GUEST_FOLIO ||--|{ FOLIO_LINE_ITEM : "itemizes"
  ROOM_UNIT ||--o{ HOUSEKEEPING_TASK : "cleaned_by"
  ROOM_UNIT ||--o{ ROOM_MAINTENANCE_TICKET : "repaired_via"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER"]
    Fnd_ORG["ORGANIZATION"]
    Fnd_SEC["PII_VAULT_POLICY"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_FILE["DOCUMENT_FILE"]
    Utils_NOTIF["NOTIFICATION_TEMPLATE"]
    Utils_TAX["TAXONOMY_TAG"]
    Utils_CFG["SEASONAL_YIELD_RULE"]
    Utils_BILLING["CARD_TERMINAL_PAYMENT"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    Ops_AUDIT["NIGHT_AUDIT_LEDGER_LOG"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    Ext_SCHED["NIGHT_AUDIT_CRON"]
    Ext_INTG["OTA_POS_KEYCARD_GATEWAY"]
  end

  subgraph Hospitality_Core ["Hospitality Domain Core"]
    HOTEL_PROPERTY["HOTEL_PROPERTY"]
    ROOM_TYPE["ROOM_TYPE"]
    DAILY_RATE_INVENTORY["DAILY_RATE_INVENTORY"]
    GUEST_PROFILE["GUEST_PROFILE"]
    RESERVATION["RESERVATION"]
    RESERVATION_ROOM_STAY["RESERVATION_ROOM_STAY"]
    GUEST_FOLIO["GUEST_FOLIO"]
    FOLIO_LINE_ITEM["FOLIO_LINE_ITEM"]
    HOUSEKEEPING_TASK["HOUSEKEEPING_TASK"]
    ROOM_MAINTENANCE_TICKET["ROOM_MAINTENANCE_TICKET"]
  end

  HOTEL_PROPERTY -->|operator_org_id| Fnd_ORG
  ROOM_TYPE -.-> Utils_TAX
  ROOM_TYPE -.-> Utils_FILE
  DAILY_RATE_INVENTORY -.-> Utils_CFG
  DAILY_RATE_INVENTORY -.-> Ext_INTG
  GUEST_PROFILE -->|user_id| Fnd_USER
  GUEST_PROFILE -.-> Fnd_SEC
  RESERVATION -->|booking_agency_org_id| Fnd_ORG
  RESERVATION -.-> Utils_NOTIF
  RESERVATION_ROOM_STAY -.-> Ext_INTG
  GUEST_FOLIO -.-> Utils_BILLING
  FOLIO_LINE_ITEM -->|posted_by_user_id| Fnd_USER
  FOLIO_LINE_ITEM -.-> Ext_SCHED
  FOLIO_LINE_ITEM -.-> Ext_INTG
  FOLIO_LINE_ITEM -.-> Ops_AUDIT
  HOUSEKEEPING_TASK -->|attendant_id, supervisor_id| Fnd_USER
  HOUSEKEEPING_TASK -.-> Utils_NOTIF
  ROOM_MAINTENANCE_TICKET -->|reported_by_user_id| Fnd_USER

```
