# Notification

## Section: System Reference Lookups

### `System Reference Lookups V1`

```mermaid
erDiagram
  notification_priorities {
    uuid id PK
    varchar code UK
    varchar name
    int weight
  }
  delivery_statuses {
    uuid id PK
    varchar code UK
    varchar name
  }
  channel_types {
    uuid id PK
    varchar code UK
    varchar name
  }

```

## Section: Basic Notifications & Actions

### `Basic Notifications V1`

Simple In-App Inbox

```mermaid
erDiagram
  notification_priorities ||--o{ notifications : prioritizes
  notifications {
    uuid id PK
    uuid organization_id FK
    uuid recipient_user_id FK
    uuid priority_id FK
    varchar idempotency_key UK
    varchar title
    text body
    boolean is_read
    timestamp read_at
    timestamp expires_at
    timestamp created_at
  }

```

### `Actions & Rich Payloads V2`

Interactive CTAs & Deep Links

```mermaid
erDiagram
  notification_priorities ||--o{ notifications : prioritizes
  notifications ||--o{ notification_actions : has_buttons
  notifications {
    uuid id PK
    uuid organization_id FK
    uuid recipient_user_id FK
    uuid template_id FK
    uuid priority_id FK
    varchar idempotency_key UK
    varchar group_key
    varchar title
    text body
    jsonb metadata_payload
    boolean is_read
    timestamp read_at
    timestamp expires_at
    timestamp created_at
  }
  notification_actions {
    uuid id PK
    uuid notification_id FK
    varchar label
    varchar action_type
    varchar deep_link_url
    jsonb action_payload
    int sort_order
  }

```

```mermaid
flowchart TD
  subgraph Notification ["Utils: Notification"]
    NOTIF_ORG["notifications.organization_id"]
    NOTIF_USR["notifications.recipient_user_id"]
  end
  subgraph Foundation ["Fnd: Core Foundation"]
    ORGS["organizations.id"]
    USERS["users.id"]
  end
  NOTIF_ORG --> ORGS
  NOTIF_USR --> USERS

```

## Section: In-App Notification Center

### `In-App Notification Center V1`

Folders & Tabs

```mermaid
erDiagram
  notification_folders ||--o{ notification_folder_items : organizes
  notifications ||--o{ notification_folder_items : filed_in
  notification_folders {
    uuid id PK
    uuid user_id FK
    varchar slug
    varchar name
    boolean is_system
    int sort_order
  }
  notification_folder_items {
    uuid id PK
    uuid folder_id FK
    uuid notification_id FK
    timestamp added_at
  }

```

```mermaid
flowchart TD
  subgraph Notification ["Utils: Notification"]
    FLD_USR["notification_folders.user_id"]
  end
  subgraph Foundation ["Fnd: Core Foundation"]
    USERS["users.id"]
  end
  FLD_USR --> USERS

```

## Section: Delivery Channels, Devices & Providers

### `Delivery Channels V1`

Multi-Channel Routing

```mermaid
erDiagram
  channel_types ||--o{ notification_channels : categorizes
  notifications ||--o{ notification_deliveries : dispatched_via
  notification_channels ||--o{ notification_deliveries : routes
  delivery_statuses ||--o{ notification_deliveries : tracks
  notification_channels {
    uuid id PK
    uuid channel_type_id FK
    varchar code UK
    varchar name
    boolean is_active
  }
  notification_deliveries {
    uuid id PK
    uuid notification_id FK
    uuid channel_id FK
    uuid status_id FK
    varchar recipient_address
    int attempt_count
    timestamp next_retry_at
    timestamp sent_at
  }

```

### `User Devices & Push Endpoints V2`

Mobile & Web Push Registration

```mermaid
erDiagram
  user_devices ||--o{ notification_deliveries : receives_push
  user_devices {
    uuid id PK
    uuid user_id FK
    varchar platform
    varchar push_token UK
    varchar device_name
    boolean is_active
    timestamp last_active_at
  }
  notification_deliveries {
    uuid id PK
    uuid notification_id FK
    uuid channel_id FK
    uuid device_id FK
    uuid status_id FK
    varchar recipient_address
    int attempt_count
    timestamp sent_at
  }

```

### `Enterprise Providers, Failover & Telemetry V3`

Vendor Fallback, Suppressions & Attempt Logs

```mermaid
erDiagram
  notification_channels ||--o{ notification_providers : backed_by
  notification_providers ||--o{ notification_deliveries : executed_by
  notification_deliveries ||--o{ notification_delivery_attempts : logs
  delivery_statuses ||--o{ notification_delivery_attempts : attempt_result
  notification_channels ||--o{ notification_suppressions : blocks
  notification_providers {
    uuid id PK
    uuid channel_id FK
    varchar vendor_name
    jsonb config_ref
    int fallback_priority
    boolean is_active
  }
  notification_delivery_attempts {
    uuid id PK
    uuid delivery_id FK
    uuid provider_id FK
    uuid status_id FK
    int attempt_number
    varchar external_message_id
    varchar response_code
    text error_message
    timestamp attempted_at
  }
  notification_suppressions {
    uuid id PK
    uuid channel_id FK
    varchar address UK
    varchar reason
    timestamp suppressed_at
  }

```

```mermaid
flowchart TD
  subgraph Notification ["Utils: Notification"]
    DEV_USR["user_devices.user_id"]
  end
  subgraph Foundation ["Fnd: Core Foundation"]
    USERS["users.id"]
  end
  DEV_USR --> USERS

```

## Section: Notification Templates

### `Notification Templates V1`

Reusable Multi-Channel Blueprints

```mermaid
erDiagram
  notification_templates ||--o{ notification_template_channels : formatted_for
  notification_channels ||--o{ notification_template_channels : uses
  notification_templates {
    uuid id PK
    uuid organization_id FK
    varchar event_key UK
    varchar name
    jsonb default_variables
  }
  notification_template_channels {
    uuid id PK
    uuid template_id FK
    uuid channel_id FK
    varchar subject_template
    text body_template
  }

```

### `Notification Templates V2`

Multi-Language & Tenant Overrides

```mermaid
erDiagram
  notification_templates ||--o{ notification_template_channels : localized_for
  notification_channels ||--o{ notification_template_channels : uses
  notification_templates {
    uuid id PK
    uuid organization_id FK
    varchar event_key UK
    varchar name
    jsonb default_variables
    boolean is_system
  }
  notification_template_channels {
    uuid id PK
    uuid template_id FK
    uuid channel_id FK
    varchar locale_code FK
    varchar subject_template
    text body_template
    text plain_text_fallback
  }

```

```mermaid
flowchart TD
  subgraph Notification ["Utils: Notification"]
    TPL_ORG["notification_templates.organization_id"]
    TPL_LOC["notification_template_channels.locale_code"]
  end
  subgraph Foundation ["Fnd: Core Foundation"]
    ORGS["organizations.id"]
  end
  subgraph Localization ["Ext: Localization"]
    LOCALES["locales.code"]
  end
  TPL_ORG --> ORGS
  TPL_LOC --> LOCALES

```

## Section: Topics & User Preferences

### `Notification Groups / Topics V1`

Opt-in Categories

```mermaid
erDiagram
  notification_topics ||--o{ notification_subscriptions : subscribed_by
  notification_topics {
    uuid id PK
    varchar code UK
    varchar name
    boolean is_mandatory
  }
  notification_subscriptions {
    uuid id PK
    uuid topic_id FK
    uuid user_id FK
    boolean is_subscribed
    timestamp updated_at
  }

```

### `User Preferences V2`

Per-Channel & Quiet Hours Control

```mermaid
erDiagram
  notification_topics ||--o{ notification_preferences : configured_for
  notification_channels ||--o{ notification_preferences : toggled_on
  notification_preferences {
    uuid id PK
    uuid user_id FK
    uuid topic_id FK
    uuid channel_id FK
    boolean is_enabled
    varchar frequency
    time quiet_hours_start
    time quiet_hours_end
    varchar timezone
  }

```

```mermaid
flowchart TD
  subgraph Notification ["Utils: Notification"]
    SUB_USR["notification_subscriptions.user_id"]
    PREF_USR["notification_preferences.user_id"]
  end
  subgraph Foundation ["Fnd: Core Foundation"]
    USERS["users.id"]
  end
  SUB_USR --> USERS
  PREF_USR --> USERS

```

## Section: Digest & Batching (Enterprise Noise Control)

### `Digest & Batching V1`

Summary Rollups

```mermaid
erDiagram
  notification_digests ||--o{ notification_digest_items : aggregates
  notifications ||--o{ notification_digest_items : bundled_in
  notification_channels ||--o{ notification_digests : delivered_via
  delivery_statuses ||--o{ notification_digests : rollup_state
  notification_digests {
    uuid id PK
    uuid user_id FK
    uuid channel_id FK
    uuid status_id FK
    varchar frequency
    timestamp scheduled_for
    timestamp sent_at
  }
  notification_digest_items {
    uuid id PK
    uuid digest_id FK
    uuid notification_id FK
  }

```

```mermaid
flowchart TD
  subgraph Notification ["Utils: Notification"]
    DIG_USR["notification_digests.user_id"]
  end
  subgraph Foundation ["Fnd: Core Foundation"]
    USERS["users.id"]
  end
  DIG_USR --> USERS

```

## Section: Bulk Notifications & Automation Rules

### `Bulk Notifications V1`

Broadcast Campaigns

```mermaid
erDiagram
  notification_templates ||--o{ notification_campaigns : uses
  notification_campaigns ||--o{ campaign_recipients : targets
  delivery_statuses ||--o{ notification_campaigns : campaign_state
  delivery_statuses ||--o{ campaign_recipients : recipient_state
  notification_campaigns {
    uuid id PK
    uuid organization_id FK
    uuid template_id FK
    uuid status_id FK
    uuid created_by FK
    varchar name
    jsonb audience_filter
    timestamp scheduled_at
  }
  campaign_recipients {
    uuid id PK
    uuid campaign_id FK
    uuid user_id FK
    uuid status_id FK
    timestamp processed_at
  }

```

### `Notification Rules / Automation V1`

Event-Driven Triggers

```mermaid
erDiagram
  notification_templates ||--o{ notification_rules : triggers
  notification_rules ||--o{ notification_rule_channels : dispatches_to
  notification_channels ||--o{ notification_rule_channels : selected_in
  notification_rules {
    uuid id PK
    uuid organization_id FK
    uuid template_id FK
    varchar trigger_event
    jsonb condition_expression
    int throttle_seconds
    boolean is_active
  }
  notification_rule_channels {
    uuid id PK
    uuid rule_id FK
    uuid channel_id FK
  }

```

```mermaid
flowchart TD
  subgraph Notification ["Utils: Notification"]
    CMP_ORG["notification_campaigns.organization_id"]
    CMP_BY["notification_campaigns.created_by"]
    CMP_REC["campaign_recipients.user_id"]
    RUL_ORG["notification_rules.organization_id"]
  end
  subgraph Foundation ["Fnd: Core Foundation"]
    ORGS["organizations.id"]
    USERS["users.id"]
  end
  CMP_ORG --> ORGS
  RUL_ORG --> ORGS
  CMP_BY --> USERS
  CMP_REC --> USERS

```

## Section: Table Classification Summary

### `Base/Entity Tables V1`

```mermaid
flowchart TD
  subgraph Base_Entity ["Base / Entity Tables"]
    notifications
    notification_actions
    notification_folders
    notification_channels
    user_devices
    notification_deliveries
    notification_providers
    notification_delivery_attempts
    notification_suppressions
    notification_templates
    notification_topics
    notification_digests
    notification_campaigns
    notification_rules
  end

```

### `Lookup Tables V1`

```mermaid
flowchart TD
  subgraph Lookup ["Lookup Tables"]
    notification_priorities
    delivery_statuses
    channel_types
  end

```

### `Junction Tables V1`

```mermaid
flowchart TD
  subgraph Junction ["Junction / Association Tables"]
    notification_folder_items
    notification_template_channels
    notification_subscriptions
    notification_preferences
    notification_digest_items
    campaign_recipients
    notification_rule_channels
  end

```

## Section: Final

Complete Enterprise Notification ERD

### `Final V1`

```mermaid
erDiagram
  notification_priorities ||--o{ notifications : prioritizes
  channel_types ||--o{ notification_channels : categorizes
  delivery_statuses ||--o{ notification_deliveries : status
  delivery_statuses ||--o{ notification_delivery_attempts : attempt_status
  delivery_statuses ||--o{ notification_digests : digest_status
  delivery_statuses ||--o{ notification_campaigns : campaign_status
  delivery_statuses ||--o{ campaign_recipients : recipient_status

  notifications ||--o{ notification_actions : actions
  notifications ||--o{ notification_folder_items : filed
  notifications ||--o{ notification_deliveries : deliveries
  notifications ||--o{ notification_digest_items : digested

  notification_folders ||--o{ notification_folder_items : contains

  notification_channels ||--o{ notification_deliveries : routes
  notification_channels ||--o{ notification_providers : providers
  notification_channels ||--o{ notification_suppressions : suppresses
  notification_channels ||--o{ notification_template_channels : templates
  notification_channels ||--o{ notification_preferences : preferences
  notification_channels ||--o{ notification_rule_channels : rules
  notification_channels ||--o{ notification_digests : digests

  user_devices ||--o{ notification_deliveries : receives_push
  notification_providers ||--o{ notification_deliveries : sends
  notification_providers ||--o{ notification_delivery_attempts : executes
  notification_deliveries ||--o{ notification_delivery_attempts : attempts

  notification_templates ||--o{ notifications : renders
  notification_templates ||--o{ notification_template_channels : variants
  notification_templates ||--o{ notification_campaigns : campaigns
  notification_templates ||--o{ notification_rules : rules

  notification_topics ||--o{ notification_subscriptions : subscriptions
  notification_topics ||--o{ notification_preferences : preferences

  notification_digests ||--o{ notification_digest_items : items
  notification_campaigns ||--o{ campaign_recipients : recipients
  notification_rules ||--o{ notification_rule_channels : channels

  notification_priorities { uuid id PK }
  channel_types { uuid id PK }
  delivery_statuses { uuid id PK }
  notifications { uuid id PK }
  notification_actions { uuid id PK }
  notification_folders { uuid id PK }
  notification_folder_items { uuid id PK }
  notification_channels { uuid id PK }
  user_devices { uuid id PK }
  notification_providers { uuid id PK }
  notification_deliveries { uuid id PK }
  notification_delivery_attempts { uuid id PK }
  notification_suppressions { uuid id PK }
  notification_templates { uuid id PK }
  notification_template_channels { uuid id PK }
  notification_topics { uuid id PK }
  notification_subscriptions { uuid id PK }
  notification_preferences { uuid id PK }
  notification_digests { uuid id PK }
  notification_digest_items { uuid id PK }
  notification_campaigns { uuid id PK }
  campaign_recipients { uuid id PK }
  notification_rules { uuid id PK }
  notification_rule_channels { uuid id PK }

```

```mermaid
flowchart TD
  subgraph Notification ["Utils: Notification"]
    NOTIF_ORG["notifications.organization_id"]
    NOTIF_USR["notifications.recipient_user_id"]
    FLD_USR["notification_folders.user_id"]
    DEV_USR["user_devices.user_id"]
    TPL_ORG["notification_templates.organization_id"]
    TPL_LOC["notification_template_channels.locale_code"]
    SUB_USR["notification_subscriptions.user_id"]
    PREF_USR["notification_preferences.user_id"]
    DIG_USR["notification_digests.user_id"]
    CMP_ORG["notification_campaigns.organization_id"]
    CMP_BY["notification_campaigns.created_by"]
    CMP_REC["campaign_recipients.user_id"]
    RUL_ORG["notification_rules.organization_id"]
  end
  subgraph Foundation ["Fnd: Core Foundation"]
    ORGS["organizations.id"]
    USERS["users.id"]
  end
  subgraph Localization ["Ext: Localization"]
    LOCALES["locales.code"]
  end
  NOTIF_ORG --> ORGS
  TPL_ORG --> ORGS
  CMP_ORG --> ORGS
  RUL_ORG --> ORGS
  NOTIF_USR --> USERS
  FLD_USR --> USERS
  DEV_USR --> USERS
  SUB_USR --> USERS
  PREF_USR --> USERS
  DIG_USR --> USERS
  CMP_BY --> USERS
  CMP_REC --> USERS
  TPL_LOC --> LOCALES

```
