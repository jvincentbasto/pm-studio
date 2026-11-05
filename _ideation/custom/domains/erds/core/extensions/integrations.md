# Integration

## Section: Integration Catalog

### `Provider Registry V1`

```mermaid
erDiagram
    integration_apps ||--o{ integration_versions : "publishes"

    integration_apps {
        uuid id PK
        varchar slug UK "stripe, slack, hubspot"
        varchar name
        varchar category "crm, payment, messaging, storage"
        text description
        varchar auth_type "oauth2, api_key, basic, jwt"
        varchar base_url
        varchar documentation_url
        uuid icon_file_id FK "App logo in File Management"
        boolean is_official
        boolean is_active
        timestamp created_at
        timestamp updated_at
    }

    integration_versions {
        uuid id PK
        uuid integration_app_id FK
        varchar version "v1, 2025-01-01"
        varchar status "active, deprecated, sunset"
        jsonb config_schema "JSON Schema for connection settings"
        timestamp deprecated_at
        timestamp created_at
        timestamp updated_at
    }

```

```mermaid
flowchart TD
    subgraph Integration [Ext: Integration]
        IA_F[integration_apps.icon_file_id]
    end

    subgraph Utilities [Utils: Standard Utilities]
        FILE[files.id]
    end

    IA_F -->|FK -> PK| FILE

```

## Section: Connection Management

### `Tenant Connections V1`

```mermaid
erDiagram
    integration_apps ||--o{ integration_connections : "instantiated as"
    integration_versions ||--o{ integration_connections : "uses version"

    integration_apps {
        uuid id PK
        varchar slug UK
        varchar name
    }

    integration_versions {
        uuid id PK
        uuid integration_app_id FK
        varchar version
    }

    integration_connections {
        uuid id PK
        uuid organization_id FK
        uuid integration_app_id FK
        uuid integration_version_id FK
        varchar name "Production Stripe, EU HubSpot"
        varchar environment "production, sandbox"
        varchar status "pending, connected, expired, error, revoked"
        jsonb settings "Non-secret tenant configuration"
        uuid connected_by FK
        timestamp last_connected_at
        timestamp created_at
        timestamp updated_at
    }

```

```mermaid
flowchart TD
    subgraph Integration [Ext: Integration]
        IC_O[integration_connections.organization_id]
        IC_U[integration_connections.connected_by]
    end

    subgraph Foundation [Fnd: Core Foundation]
        ORG[organizations.id]
        USR[users.id]
    end

    IC_O -->|FK -> PK| ORG
    IC_U -->|FK -> PK| USR

```

## Section: Authentication Credentials

### `Vaulted Credentials V1`

```mermaid
erDiagram
    integration_connections ||--o{ integration_credentials : "authenticates via"

    integration_connections {
        uuid id PK
        varchar name
        varchar status
    }

    integration_credentials {
        uuid id PK
        uuid integration_connection_id FK
        varchar credential_type "oauth2, api_key, bearer, webhook_secret"
        varchar vault_secret_ref "KMS/Vault reference ID"
        jsonb scopes "Granted OAuth scopes"
        timestamp access_token_expires_at
        timestamp refresh_token_expires_at
        timestamp last_rotated_at
        boolean is_active
        uuid created_by FK
        timestamp created_at
        timestamp updated_at
    }

```

```mermaid
flowchart TD
    subgraph Integration [Ext: Integration]
        ICR_U[integration_credentials.created_by]
    end

    subgraph Foundation [Fnd: Core Foundation]
        USR[users.id]
    end

    ICR_U -->|FK -> PK| USR

```

## Section: API Request Tracking

### `Outbound Request Logs V1`

```mermaid
erDiagram
    integration_connections ||--o{ integration_requests : "executes"
    integration_connections ||--o{ integration_rate_limits : "enforces"

    integration_connections {
        uuid id PK
        varchar name
    }

    integration_requests {
        uuid id PK
        uuid integration_connection_id FK
        varchar correlation_id "Distributed trace ID"
        varchar http_method "GET, POST, PUT, DELETE"
        varchar endpoint_path
        integer status_code
        integer duration_ms
        boolean is_retry
        integer retry_count
        text error_message
        timestamp requested_at
    }

    integration_rate_limits {
        uuid id PK
        uuid integration_connection_id FK
        varchar bucket_key "global, users_write, search"
        integer window_seconds
        integer max_requests
        integer remaining_requests
        timestamp reset_at
        timestamp updated_at
    }

```

## Section: Webhooks

### `Webhook Endpoints & Deliveries V1`

```mermaid
erDiagram
    integration_connections ||--o{ webhooks : "configures"
    webhooks ||--o{ webhook_logs : "records delivery"

    integration_connections {
        uuid id PK
        varchar name
    }

    webhooks {
        uuid id PK
        uuid organization_id FK
        uuid integration_connection_id FK "Nullable for custom outbound webhooks"
        varchar direction "inbound, outbound"
        varchar target_url
        varchar signing_secret_ref "HMAC secret reference"
        jsonb subscribed_events "Array of event patterns"
        integer max_retries
        boolean is_active
        timestamp created_at
        timestamp updated_at
    }

    webhook_logs {
        uuid id PK
        uuid webhook_id FK
        varchar external_event_id "Idempotency key"
        varchar event_type
        varchar status "pending, delivered, failed, dead_letter"
        integer http_status_code
        integer attempt_number
        boolean signature_valid
        jsonb payload_snapshot
        text error_detail
        timestamp next_retry_at
        timestamp delivered_at
        timestamp created_at
    }

```

```mermaid
flowchart TD
    subgraph Integration [Ext: Integration]
        WH_O[webhooks.organization_id]
    end

    subgraph Foundation [Fnd: Core Foundation]
        ORG[organizations.id]
    end

    WH_O -->|FK -> PK| ORG

```

## Section: Event Subscriptions

### `Event Catalog & Routing V1`

```mermaid
erDiagram
    integration_apps ||--o{ integration_events : "emits or consumes"
    integration_events ||--o{ event_subscriptions : "subscribed by"
    integration_connections ||--o{ event_subscriptions : "routes through"

    integration_apps {
        uuid id PK
        varchar slug UK
    }

    integration_events {
        uuid id PK
        uuid integration_app_id FK "Nullable for internal system events"
        varchar event_key UK "invoice.paid, contact.updated"
        varchar direction "inbound, outbound"
        text description
        jsonb payload_schema
        boolean is_active
        timestamp created_at
    }

    event_subscriptions {
        uuid id PK
        uuid organization_id FK
        uuid integration_connection_id FK
        uuid integration_event_id FK
        varchar handler_type "webhook, sync_trigger, internal_queue"
        jsonb filter_rules "Conditional JSON rules"
        boolean is_active
        timestamp created_at
        timestamp updated_at
    }

```

```mermaid
flowchart TD
    subgraph Integration [Ext: Integration]
        ES_O[event_subscriptions.organization_id]
    end

    subgraph Foundation [Fnd: Core Foundation]
        ORG[organizations.id]
    end

    ES_O -->|FK -> PK| ORG

```

## Section: Sync Mapping

### `Field & Value Mapping V1`

```mermaid
erDiagram
    integration_connections ||--o{ integration_mappings : "defines schema map"
    integration_mappings ||--o{ integration_field_maps : "contains field rules"

    integration_connections {
        uuid id PK
        varchar name
    }

    integration_mappings {
        uuid id PK
        uuid integration_connection_id FK
        varchar name "HubSpot Contacts to Users"
        varchar source_entity "external_contact"
        varchar target_entity "users"
        varchar direction "inbound, outbound, bidirectional"
        varchar conflict_strategy "source_wins, target_wins, newest_wins"
        boolean is_active
        timestamp created_at
        timestamp updated_at
    }

    integration_field_maps {
        uuid id PK
        uuid integration_mapping_id FK
        varchar source_field "properties.email"
        varchar target_field "email"
        varchar transform_type "direct, lowercase, date_iso, lookup, template"
        jsonb transform_config
        varchar default_value
        boolean is_required
        integer sort_order
    }

```

## Section: Data Synchronization

### `Sync Pipelines & Cursors V1`

```mermaid
erDiagram
    integration_connections ||--o{ sync_cursors : "tracks watermarks"
    integration_connections ||--o{ sync_jobs : "executes"
    integration_mappings ||--o{ sync_jobs : "applies"
    sync_jobs ||--o{ sync_records : "processes"

    integration_connections {
        uuid id PK
        varchar name
    }

    integration_mappings {
        uuid id PK
        varchar name
    }

    sync_cursors {
        uuid id PK
        uuid integration_connection_id FK
        varchar entity_type
        varchar cursor_token "Last watermark ID or timestamp"
        timestamp last_synced_at
        timestamp updated_at
    }

    sync_jobs {
        uuid id PK
        uuid integration_connection_id FK
        uuid integration_mapping_id FK
        varchar trigger_type "scheduled, manual, webhook"
        varchar sync_mode "full, incremental"
        varchar status "queued, running, completed, partial_failed, failed"
        integer records_processed
        integer records_created
        integer records_updated
        integer records_failed
        uuid triggered_by FK "Nullable for scheduled jobs"
        timestamp started_at
        timestamp completed_at
    }

    sync_records {
        uuid id PK
        uuid sync_job_id FK
        varchar external_record_id
        uuid internal_record_id "Polymorphic internal entity ID"
        varchar operation "create, update, skip, delete"
        varchar status "success, failed"
        varchar payload_checksum "SHA-256 hash to skip unchanged"
        text error_message
        timestamp processed_at
    }

```

```mermaid
flowchart TD
    subgraph Integration [Ext: Integration]
        SJ_U[sync_jobs.triggered_by]
    end

    subgraph Foundation [Fnd: Core Foundation]
        USR[users.id]
    end

    SJ_U -->|FK -> PK| USR

```

## Section: Integration Marketplace

### `App Listings & Policies V1`

```mermaid
erDiagram
    integration_apps ||--o{ integration_policies : "governed by"

    integration_apps {
        uuid id PK
        varchar slug UK
        varchar name
        varchar visibility "public, private, beta, enterprise_only"
        boolean requires_admin_approval
    }

    integration_policies {
        uuid id PK
        uuid organization_id FK
        uuid integration_app_id FK "Nullable for org-wide default policy"
        boolean is_allowed
        boolean require_approval
        jsonb allowed_scopes "Max permitted OAuth scopes"
        uuid approved_by FK
        timestamp approved_at
        timestamp created_at
        timestamp updated_at
    }

```

```mermaid
flowchart TD
    subgraph Integration [Ext: Integration]
        IP_O[integration_policies.organization_id]
        IP_U[integration_policies.approved_by]
    end

    subgraph Foundation [Fnd: Core Foundation]
        ORG[organizations.id]
        USR[users.id]
    end

    IP_O -->|FK -> PK| ORG
    IP_U -->|FK -> PK| USR

```

## Section: Integration Monitoring

### `Health Checks & Alerts V1`

```mermaid
erDiagram
    integration_connections ||--o{ integration_health_checks : "monitored by"
    integration_connections ||--o{ integration_alerts : "triggers"

    integration_connections {
        uuid id PK
        varchar name
        varchar status
    }

    integration_health_checks {
        uuid id PK
        uuid integration_connection_id FK
        varchar status "healthy, degraded, down"
        varchar circuit_state "closed, open, half_open"
        integer latency_ms
        integer consecutive_failures
        text diagnostic_message
        timestamp checked_at
    }

    integration_alerts {
        uuid id PK
        uuid organization_id FK
        uuid integration_connection_id FK
        varchar alert_type "token_expiring, sync_failed, rate_limited, circuit_open"
        varchar severity "info, warning, critical"
        varchar status "open, acknowledged, resolved"
        uuid notification_id FK "Reference to sent notification"
        timestamp resolved_at
        timestamp created_at
    }

```

```mermaid
flowchart TD
    subgraph Integration [Ext: Integration]
        IA_O[integration_alerts.organization_id]
        IA_N[integration_alerts.notification_id]
    end

    subgraph Foundation [Fnd: Core Foundation]
        ORG[organizations.id]
    end

    subgraph Utilities [Utils: Standard Utilities]
        NOTIF[notifications.id]
    end

    IA_O -->|FK -> PK| ORG
    IA_N -->|FK -> PK| NOTIF

```

## Section: Table Classification Summary

### `Base/Entity Tables V1`

```mermaid
flowchart TD
    subgraph Base_Entity_Tables [Base / Entity Tables]
        INT_CONN[integration_connections]
        INT_CRED[integration_credentials]
        INT_REQ[integration_requests]
        INT_RATE[integration_rate_limits]
        WEBHOOKS[webhooks]
        WH_LOGS[webhook_logs]
        INT_MAP[integration_mappings]
        INT_FMAP[integration_field_maps]
        SYNC_CUR[sync_cursors]
        SYNC_JOBS[sync_jobs]
        SYNC_REC[sync_records]
        INT_HC[integration_health_checks]
        INT_ALERT[integration_alerts]
    end

```

### `Lookup Tables V1`

```mermaid
flowchart TD
    subgraph Lookup_Tables [Lookup Tables]
        INT_APPS[integration_apps]
        INT_VER[integration_versions]
        INT_EVT[integration_events]
    end

```

### `Junction Tables V1`

```mermaid
flowchart TD
    subgraph Junction_Tables [Junction / Policy Tables]
        EVT_SUB[event_subscriptions]
        INT_POL[integration_policies]
    end

```

## Section: Final

### `Final V1`

```mermaid
erDiagram
    integration_apps ||--o{ integration_versions : "publishes"
    integration_apps ||--o{ integration_connections : "instantiated as"
    integration_versions ||--o{ integration_connections : "uses"
    integration_apps ||--o{ integration_events : "defines"
    integration_apps ||--o{ integration_policies : "governed by"
    integration_connections ||--o{ integration_credentials : "authenticates"
    integration_connections ||--o{ integration_requests : "logs"
    integration_connections ||--o{ integration_rate_limits : "throttles"
    integration_connections ||--o{ webhooks : "configures"
    webhooks ||--o{ webhook_logs : "records"
    integration_connections ||--o{ event_subscriptions : "routes"
    integration_events ||--o{ event_subscriptions : "triggers"
    integration_connections ||--o{ integration_mappings : "maps"
    integration_mappings ||--o{ integration_field_maps : "rules"
    integration_connections ||--o{ sync_cursors : "watermarks"
    integration_connections ||--o{ sync_jobs : "executes"
    integration_mappings ||--o{ sync_jobs : "applies"
    sync_jobs ||--o{ sync_records : "processes"
    integration_connections ||--o{ integration_health_checks : "monitors"
    integration_connections ||--o{ integration_alerts : "alerts"

    integration_apps {
        uuid id PK
        varchar slug UK
        varchar name
        varchar category
        varchar auth_type
        varchar visibility
        uuid icon_file_id FK
        boolean is_active
    }

    integration_versions {
        uuid id PK
        uuid integration_app_id FK
        varchar version
        varchar status
    }

    integration_connections {
        uuid id PK
        uuid organization_id FK
        uuid integration_app_id FK
        uuid integration_version_id FK
        varchar name
        varchar environment
        varchar status
        uuid connected_by FK
    }

    integration_credentials {
        uuid id PK
        uuid integration_connection_id FK
        varchar credential_type
        varchar vault_secret_ref
        timestamp access_token_expires_at
        uuid created_by FK
    }

    integration_requests {
        uuid id PK
        uuid integration_connection_id FK
        varchar http_method
        varchar endpoint_path
        integer status_code
        integer duration_ms
    }

    integration_rate_limits {
        uuid id PK
        uuid integration_connection_id FK
        varchar bucket_key
        integer remaining_requests
        timestamp reset_at
    }

    webhooks {
        uuid id PK
        uuid organization_id FK
        uuid integration_connection_id FK
        varchar direction
        varchar target_url
        boolean is_active
    }

    webhook_logs {
        uuid id PK
        uuid webhook_id FK
        varchar external_event_id
        varchar status
        integer http_status_code
        integer attempt_number
    }

    integration_events {
        uuid id PK
        uuid integration_app_id FK
        varchar event_key UK
        varchar direction
    }

    event_subscriptions {
        uuid id PK
        uuid organization_id FK
        uuid integration_connection_id FK
        uuid integration_event_id FK
        varchar handler_type
        boolean is_active
    }

    integration_mappings {
        uuid id PK
        uuid integration_connection_id FK
        varchar source_entity
        varchar target_entity
        varchar direction
        varchar conflict_strategy
    }

    integration_field_maps {
        uuid id PK
        uuid integration_mapping_id FK
        varchar source_field
        varchar target_field
        varchar transform_type
    }

    sync_cursors {
        uuid id PK
        uuid integration_connection_id FK
        varchar entity_type
        varchar cursor_token
    }

    sync_jobs {
        uuid id PK
        uuid integration_connection_id FK
        uuid integration_mapping_id FK
        varchar sync_mode
        varchar status
        uuid triggered_by FK
    }

    sync_records {
        uuid id PK
        uuid sync_job_id FK
        varchar external_record_id
        uuid internal_record_id
        varchar operation
        varchar status
    }

    integration_policies {
        uuid id PK
        uuid organization_id FK
        uuid integration_app_id FK
        boolean is_allowed
        uuid approved_by FK
    }

    integration_health_checks {
        uuid id PK
        uuid integration_connection_id FK
        varchar status
        varchar circuit_state
        integer latency_ms
    }

    integration_alerts {
        uuid id PK
        uuid organization_id FK
        uuid integration_connection_id FK
        varchar alert_type
        varchar severity
        varchar status
        uuid notification_id FK
    }

```

```mermaid
flowchart TD
    subgraph Integration [Ext: Integration]
        IC_O[integration_connections.organization_id]
        WH_O[webhooks.organization_id]
        ES_O[event_subscriptions.organization_id]
        IP_O[integration_policies.organization_id]
        IA_O[integration_alerts.organization_id]
        IC_U[integration_connections.connected_by]
        ICR_U[integration_credentials.created_by]
        SJ_U[sync_jobs.triggered_by]
        IP_U[integration_policies.approved_by]
        IA_F[integration_apps.icon_file_id]
        IA_N[integration_alerts.notification_id]
    end

    subgraph Foundation [Fnd: Core Foundation]
        ORG[organizations.id]
        USR[users.id]
    end

    subgraph Utilities [Utils: Standard Utilities]
        FILE[files.id]
        NOTIF[notifications.id]
    end

    IC_O -->|FK -> PK| ORG
    WH_O -->|FK -> PK| ORG
    ES_O -->|FK -> PK| ORG
    IP_O -->|FK -> PK| ORG
    IA_O -->|FK -> PK| ORG
    IC_U -->|FK -> PK| USR
    ICR_U -->|FK -> PK| USR
    SJ_U -->|FK -> PK| USR
    IP_U -->|FK -> PK| USR
    IA_F -->|FK -> PK| FILE
    IA_N -->|FK -> PK| NOTIF

```
