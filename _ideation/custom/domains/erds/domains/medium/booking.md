# Booking

## Section: Core Catalog & Availability

### `Bookable Resources & Operating Windows V1`

```mermaid
erDiagram
  bookable_resources {
    uuid id PK
    uuid organization_id FK
    uuid owner_user_id FK
    varchar resource_type "SPACE, ASSET, STAFF, SERVICE"
    varchar name
    integer base_capacity
    boolean is_active
    timestamp created_at
  }

  availability_windows {
    uuid id PK
    uuid resource_id FK
    smallint day_of_week "0-6"
    time start_time
    time end_time
    date effective_from
    date effective_to
  }

  availability_exceptions {
    uuid id PK
    uuid resource_id FK
    timestamp start_at
    timestamp end_at
    varchar exception_type "BLACKOUT, HOLIDAY, MAINTENANCE, OVERRIDE"
    varchar reason
  }

  bookable_resources ||--o{ availability_windows : "defines schedule"
  bookable_resources ||--o{ availability_exceptions : "has overrides"

```

```mermaid
flowchart TD
  %% FK (related) -> PK (unrelated/cross-domain)
  subgraph Fnd ["Core Foundation (Fnd)"]
    organizations["organizations (id)"]
    users["users (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    schedules["schedules (id)"]
  end

  bookable_resources_org["bookable_resources.organization_id"] --> organizations
  bookable_resources_owner["bookable_resources.owner_user_id"] --> users
  availability_windows_ext["availability_windows.id"] -.-> schedules

```

## Section: Reservation Lifecycle & Slot Management

### `Bookings & Participants V1`

```mermaid
erDiagram
  bookings {
    uuid id PK
    uuid organization_id FK
    uuid customer_user_id FK
    varchar reference_code UK
    varchar status "HOLD, PENDING, CONFIRMED, CHECKED_IN, COMPLETED, CANCELLED, NO_SHOW"
    timestamp start_at
    timestamp end_at
    timestamp hold_expires_at
    text internal_notes
    timestamp created_at
  }

  booking_items {
    uuid id PK
    uuid booking_id FK
    uuid resource_id FK
    integer quantity
    timestamp slot_start_at
    timestamp slot_end_at
    decimal unit_price
  }

  booking_participants {
    uuid id PK
    uuid booking_id FK
    uuid user_id FK
    varchar guest_name
    varchar guest_email
    varchar attendance_status "INVITED, CONFIRMED, ATTENDED, NO_SHOW"
  }

  bookings ||--|{ booking_items : "reserves"
  bookings ||--o{ booking_participants : "includes"

```

```mermaid
flowchart TD
  %% FK (related) -> PK (unrelated/cross-domain)
  subgraph Fnd ["Core Foundation (Fnd)"]
    organizations["organizations (id)"]
    users["users (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    notifications["notifications (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    audit_logs["audit_logs (id)"]
  end

  bookings_org["bookings.organization_id"] --> organizations
  bookings_cust["bookings.customer_user_id"] --> users
  booking_participants_user["booking_participants.user_id"] --> users
  bookings_notif["bookings.id"] -.-> notifications
  bookings_audit["bookings.id"] -.-> audit_logs

```

### `Cancellations, Rescheduling & Waitlists V2`

```mermaid
erDiagram
  bookings {
    uuid id PK
    uuid parent_booking_id FK "Points to prior booking if rescheduled"
    varchar cancellation_reason_code
    timestamp cancelled_at
  }

  booking_status_history {
    uuid id PK
    uuid booking_id FK
    uuid changed_by_user_id FK
    varchar previous_status
    varchar new_status
    text comment
    timestamp changed_at
  }

  waitlist_entries {
    uuid id PK
    uuid organization_id FK
    uuid resource_id FK
    uuid customer_user_id FK
    timestamp desired_start_at
    timestamp desired_end_at
    integer requested_quantity
    varchar status "WAITING, OFFERED, CONVERTED, EXPIRED"
    timestamp offer_expires_at
    timestamp created_at
  }

  bookings ||--o| bookings : "rescheduled from"
  bookings ||--o{ booking_status_history : "tracks transitions"

```

```mermaid
flowchart TD
  %% FK (related) -> PK (unrelated/cross-domain)
  subgraph Fnd ["Core Foundation (Fnd)"]
    organizations["organizations (id)"]
    users["users (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    taxonomies["taxonomies (code)"]
    notifications["notifications (id)"]
  end

  bookings_cancel["bookings.cancellation_reason_code"] --> taxonomies
  booking_status_history_user["booking_status_history.changed_by_user_id"] --> users
  waitlist_entries_org["waitlist_entries.organization_id"] --> organizations
  waitlist_entries_user["waitlist_entries.customer_user_id"] --> users
  waitlist_entries_notif["waitlist_entries.id"] -.-> notifications

```

## Section: Capacity Pooling & Resource Dependencies

### `Resource Hierarchies & Shared Pools V1`

```mermaid
erDiagram
  resource_groups {
    uuid id PK
    uuid organization_id FK
    varchar name
    varchar allocation_strategy "ANY_AVAILABLE, ROUND_ROBIN, PRIORITY"
  }

  resource_group_members {
    uuid group_id PK, FK
    uuid resource_id PK, FK
    integer priority_order
  }

  resource_dependencies {
    uuid id PK
    uuid parent_resource_id FK
    uuid required_resource_id FK
    varchar dependency_type "REQUIRES_ALL, REQUIRES_ONE, BLOCKS_SIBLING"
    integer buffer_before_mins
    integer buffer_after_mins
  }

  resource_groups ||--|{ resource_group_members : "pools"

```

```mermaid
flowchart TD
  %% FK (related) -> PK (unrelated/cross-domain)
  subgraph Fnd ["Core Foundation (Fnd)"]
    organizations["organizations (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    configurations["configurations (id)"]
  end

  resource_groups_org["resource_groups.organization_id"] --> organizations
  resource_dependencies_cfg["resource_dependencies.id"] -.-> configurations

```

## Section: Commercial Rules & Pricing Policies

### `Rate Plans, Add-ons & Cancellation Policies V1`

```mermaid
erDiagram
  rate_plans {
    uuid id PK
    uuid resource_id FK
    varchar name
    varchar billing_unit "PER_HOUR, PER_DAY, PER_HEAD, FLAT"
    decimal base_rate
    varchar currency_code
    integer min_duration_mins
    integer max_duration_mins
  }

  booking_addons {
    uuid id PK
    uuid organization_id FK
    varchar name
    decimal unit_price
    boolean is_per_participant
  }

  booking_item_addons {
    uuid booking_item_id PK, FK
    uuid addon_id PK, FK
    integer quantity
    decimal applied_price
  }

  cancellation_policies {
    uuid id PK
    uuid organization_id FK
    varchar name
    integer free_cancel_hours_before
    decimal penalty_percentage
    decimal flat_fee
  }

  booking_item_addons }o--|| booking_addons : "references"

```

```mermaid
flowchart TD
  %% FK (related) -> PK (unrelated/cross-domain)
  subgraph Fnd ["Core Foundation (Fnd)"]
    organizations["organizations (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    invoices["invoices (id)"]
    tax_rates["tax_rates (id)"]
  end

  booking_addons_org["booking_addons.organization_id"] --> organizations
  cancellation_policies_org["cancellation_policies.organization_id"] --> organizations
  rate_plans_billing["rate_plans.id"] -.-> invoices
  rate_plans_tax["rate_plans.id"] -.-> tax_rates

```

## Section: Enterprise Governance & Multi-Region Sync

### `Quota Enforcement & External Calendar Sync V1`

```mermaid
erDiagram
  booking_quotas {
    uuid id PK
    uuid organization_id FK
    uuid target_role_or_tier_id FK
    uuid resource_group_id FK
    integer max_active_bookings
    integer max_hours_per_period
    varchar period_unit "DAY, WEEK, MONTH"
  }

  external_calendar_links {
    uuid id PK
    uuid resource_id FK
    varchar provider "GOOGLE, OUTLOOK, ICAL, CALDAV"
    varchar external_calendar_id
    varchar sync_direction "ONE_WAY_IN, ONE_WAY_OUT, TWO_WAY"
    varchar sync_token
    timestamp last_synced_at
  }

  booking_external_events {
    uuid id PK
    uuid booking_id FK
    uuid calendar_link_id FK
    varchar external_event_uid
    varchar sync_status "SYNCED, CONFLICT, FAILED"
  }

  external_calendar_links ||--o{ booking_external_events : "maps events"

```

```mermaid
flowchart TD
  %% FK (related) -> PK (unrelated/cross-domain)
  subgraph Fnd ["Core Foundation (Fnd)"]
    organizations["organizations (id)"]
    roles["roles (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    integrations["integrations (id)"]
    monitoring_events["monitoring_events (id)"]
    data_retention_policies["data_retention_policies (id)"]
  end

  booking_quotas_org["booking_quotas.organization_id"] --> organizations
  booking_quotas_role["booking_quotas.target_role_or_tier_id"] --> roles
  external_calendar_links_int["external_calendar_links.provider"] -.-> integrations
  booking_external_events_mon["booking_external_events.sync_status"] -.-> monitoring_events
  booking_external_events_gov["booking_external_events.id"] -.-> data_retention_policies

```

## Section: Table Classification Summary

### `Base/Entity Tables V1`

```mermaid
flowchart TD
  subgraph Base_Entity ["Base / Entity Tables"]
    bookable_resources
    availability_windows
    availability_exceptions
    bookings
    booking_items
    booking_participants
    booking_status_history
    waitlist_entries
    resource_groups
    resource_dependencies
    rate_plans
    booking_addons
    cancellation_policies
    booking_quotas
    external_calendar_links
    booking_external_events
  end

```

### `Lookup Tables V1`

```mermaid
flowchart TD
  subgraph Lookup ["Lookup Tables"]
    resource_types["(Enum/Taxonomy) resource_type"]
    booking_statuses["(Enum/Taxonomy) booking_status"]
    cancellation_reasons["(Taxonomy) cancellation_reason_code"]
    billing_units["(Enum) billing_unit"]
    calendar_providers["(Enum) calendar_provider"]
  end

```

### `Junction Tables V1`

```mermaid
flowchart TD
  subgraph Junction ["Junction / Association Tables"]
    resource_group_members
    booking_item_addons
  end

```

## Section: Final

### `Final V1`

```mermaid
erDiagram
  bookable_resources {
    uuid id PK
    uuid organization_id FK
    uuid owner_user_id FK
    uuid cancellation_policy_id FK
    varchar resource_type
    varchar name
    integer base_capacity
    boolean is_active
    timestamp created_at
  }

  availability_windows {
    uuid id PK
    uuid resource_id FK
    smallint day_of_week
    time start_time
    time end_time
    date effective_from
    date effective_to
  }

  availability_exceptions {
    uuid id PK
    uuid resource_id FK
    timestamp start_at
    timestamp end_at
    varchar exception_type
    varchar reason
  }

  resource_groups {
    uuid id PK
    uuid organization_id FK
    varchar name
    varchar allocation_strategy
  }

  resource_group_members {
    uuid group_id PK, FK
    uuid resource_id PK, FK
    integer priority_order
  }

  resource_dependencies {
    uuid id PK
    uuid parent_resource_id FK
    uuid required_resource_id FK
    varchar dependency_type
    integer buffer_before_mins
    integer buffer_after_mins
  }

  rate_plans {
    uuid id PK
    uuid resource_id FK
    varchar name
    varchar billing_unit
    decimal base_rate
    varchar currency_code
    integer min_duration_mins
    integer max_duration_mins
  }

  cancellation_policies {
    uuid id PK
    uuid organization_id FK
    varchar name
    integer free_cancel_hours_before
    decimal penalty_percentage
    decimal flat_fee
  }

  bookings {
    uuid id PK
    uuid organization_id FK
    uuid customer_user_id FK
    uuid parent_booking_id FK
    varchar reference_code UK
    varchar status
    varchar cancellation_reason_code
    timestamp start_at
    timestamp end_at
    timestamp hold_expires_at
    timestamp cancelled_at
    timestamp created_at
  }

  booking_items {
    uuid id PK
    uuid booking_id FK
    uuid resource_id FK
    uuid rate_plan_id FK
    integer quantity
    timestamp slot_start_at
    timestamp slot_end_at
    decimal unit_price
  }

  booking_addons {
    uuid id PK
    uuid organization_id FK
    varchar name
    decimal unit_price
    boolean is_per_participant
  }

  booking_item_addons {
    uuid booking_item_id PK, FK
    uuid addon_id PK, FK
    integer quantity
    decimal applied_price
  }

  booking_participants {
    uuid id PK
    uuid booking_id FK
    uuid user_id FK
    varchar guest_name
    varchar guest_email
    varchar attendance_status
  }

  booking_status_history {
    uuid id PK
    uuid booking_id FK
    uuid changed_by_user_id FK
    varchar previous_status
    varchar new_status
    text comment
    timestamp changed_at
  }

  waitlist_entries {
    uuid id PK
    uuid organization_id FK
    uuid resource_id FK
    uuid customer_user_id FK
    timestamp desired_start_at
    timestamp desired_end_at
    integer requested_quantity
    varchar status
    timestamp offer_expires_at
    timestamp created_at
  }

  booking_quotas {
    uuid id PK
    uuid organization_id FK
    uuid target_role_or_tier_id FK
    uuid resource_group_id FK
    integer max_active_bookings
    integer max_hours_per_period
    varchar period_unit
  }

  external_calendar_links {
    uuid id PK
    uuid resource_id FK
    varchar provider
    varchar external_calendar_id
    varchar sync_direction
    varchar sync_token
    timestamp last_synced_at
  }

  booking_external_events {
    uuid id PK
    uuid booking_id FK
    uuid calendar_link_id FK
    varchar external_event_uid
    varchar sync_status
  }

  bookable_resources ||--o{ availability_windows : "has"
  bookable_resources ||--o{ availability_exceptions : "has"
  bookable_resources ||--o{ rate_plans : "priced by"
  bookable_resources ||--o{ resource_group_members : "belongs to"
  bookable_resources ||--o{ resource_dependencies : "parent"
  bookable_resources ||--o{ resource_dependencies : "required"
  bookable_resources ||--o{ booking_items : "allocated in"
  bookable_resources ||--o{ waitlist_entries : "queued for"
  bookable_resources ||--o{ external_calendar_links : "syncs with"
  cancellation_policies ||--o{ bookable_resources : "governs"
  resource_groups ||--|{ resource_group_members : "contains"
  resource_groups ||--o{ booking_quotas : "restricted by"
  bookings ||--o| bookings : "rescheduled from"
  bookings ||--|{ booking_items : "contains"
  bookings ||--o{ booking_participants : "includes"
  bookings ||--o{ booking_status_history : "logs"
  bookings ||--o{ booking_external_events : "published as"
  rate_plans ||--o{ booking_items : "applied to"
  booking_items ||--o{ booking_item_addons : "includes"
  booking_addons ||--o{ booking_item_addons : "attached to"
  external_calendar_links ||--o{ booking_external_events : "manages"

```

```mermaid
flowchart TD
  %% FK (related) -> PK (unrelated/cross-domain)
  subgraph Fnd ["Core Foundation (Fnd)"]
    organizations["organizations (id)"]
    users["users (id)"]
    roles["roles (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    taxonomies["taxonomies (code)"]
    invoices["invoices (id)"]
    notifications["notifications (id)"]
    configurations["configurations (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    audit_logs["audit_logs (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    schedules["schedules (id)"]
    integrations["integrations (id)"]
    monitoring_events["monitoring_events (id)"]
    data_retention_policies["data_retention_policies (id)"]
  end

  %% Foundation Links
  bookable_resources["bookable_resources.organization_id"] --> organizations
  bookable_resources_owner["bookable_resources.owner_user_id"] --> users
  resource_groups["resource_groups.organization_id"] --> organizations
  cancellation_policies["cancellation_policies.organization_id"] --> organizations
  booking_addons["booking_addons.organization_id"] --> organizations
  bookings_org["bookings.organization_id"] --> organizations
  bookings_cust["bookings.customer_user_id"] --> users
  booking_participants["booking_participants.user_id"] --> users
  booking_status_history["booking_status_history.changed_by_user_id"] --> users
  waitlist_entries_org["waitlist_entries.organization_id"] --> organizations
  waitlist_entries_user["waitlist_entries.customer_user_id"] --> users
  booking_quotas_org["booking_quotas.organization_id"] --> organizations
  booking_quotas_role["booking_quotas.target_role_or_tier_id"] --> roles

  %% Utilities Links
  bookings_tax["bookings.cancellation_reason_code"] --> taxonomies
  booking_items_inv["booking_items.id"] -.-> invoices
  bookings_notif["bookings.id"] -.-> notifications
  resource_dependencies_cfg["resource_dependencies.id"] -.-> configurations

  %% Ops Links
  bookings_audit["bookings.id"] -.-> audit_logs

  %% Extensions Links
  availability_windows_sched["availability_windows.id"] -.-> schedules
  external_calendar_links_int["external_calendar_links.provider"] -.-> integrations
  booking_external_events_mon["booking_external_events.sync_status"] -.-> monitoring_events
  booking_external_events_gov["booking_external_events.id"] -.-> data_retention_policies

```
