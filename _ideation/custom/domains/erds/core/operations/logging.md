# Logging

## Section: Core Application Logging

### `Basic Application Logs V1`

```mermaid
erDiagram
    log_source_types ||--o{ logs : "originates_from"
    log_level_types ||--o{ logs : "rates"

    logs {
        uuid id PK
        int source_type_id FK
        int level_type_id FK
        text message
        string hostname
        timestamp logged_at
    }

    log_source_types {
        int id PK
        string code
    }

    log_level_types {
        int id PK
        string code
        int severity_rank
    }

```

### `Structured & Categorized Logging V2`

```mermaid
erDiagram
    log_module_types ||--o{ logs : "scopes"
    log_event_types ||--o{ logs : "classifies"
    log_categories ||--o{ logs : "groups"
    log_level_types ||--o{ logs : "rates"

    logs {
        uuid id PK
        uuid organization_id FK
        uuid actor_id FK
        int module_type_id FK
        int event_type_id FK
        int category_id FK
        int level_type_id FK
        string trace_id
        string span_id
        text message
        jsonb structured_context
        timestamp logged_at
    }

    log_module_types {
        int id PK
        string code
    }

    log_event_types {
        int id PK
        string code
    }

    log_categories {
        int id PK
        string code
    }

    log_level_types {
        int id PK
        string code
    }

```

```mermaid
flowchart TD
    subgraph Ops_Logging [Ops: Logging]
        L_ORG[logs.organization_id]
        L_ACT[logs.actor_id]
    end
    subgraph Fnd_Core [Fnd: Core Foundation]
        F_ORG[organizations.id]
        F_USR[users.id]
    end
    L_ORG --> F_ORG
    L_ACT --> F_USR

```

## Section: Exception & Error Tracking

### `Exception & Stack Trace Logging V1`

```mermaid
erDiagram
    error_log_types ||--o{ error_logs : "categorizes"
    error_groups ||--o{ error_logs : "aggregates"

    error_groups {
        uuid id PK
        string fingerprint_hash
        string exception_class
        string title
        string resolution_status
        int occurrence_count
        timestamp first_seen_at
        timestamp last_seen_at
    }

    error_logs {
        uuid id PK
        uuid error_group_id FK
        uuid organization_id FK
        uuid user_id FK
        int error_type_id FK
        string trace_id
        text message
        text stack_trace
        jsonb request_context
        timestamp occurred_at
    }

    error_log_types {
        int id PK
        string code
    }

```

## Section: API, Webhook & Infrastructure Telemetry

### `Inbound API & Outbound Webhook Logs V1`

```mermaid
erDiagram
    api_log_method_types ||--o{ api_logs : "uses"

    api_logs {
        uuid id PK
        uuid organization_id FK
        uuid user_id FK
        uuid api_key_id FK
        int method_type_id FK
        string trace_id
        string route_template
        string request_path
        int status_code
        int duration_ms
        bigint request_bytes
        bigint response_bytes
        string client_ip
        timestamp requested_at
    }

    webhook_delivery_logs {
        uuid id PK
        uuid organization_id FK
        uuid webhook_endpoint_id FK
        string event_type
        string target_url
        int http_status_code
        int attempt_number
        int duration_ms
        text response_snippet
        timestamp delivered_at
    }

    api_log_method_types {
        int id PK
        string code
    }

```

```mermaid
flowchart TD
    subgraph Ops_Logging [Ops: Logging]
        API_KEY[api_logs.api_key_id]
        WH_EP[webhook_delivery_logs.webhook_endpoint_id]
    end
    subgraph Fnd_Core [Fnd: Core Foundation]
        F_KEY[api_keys.id]
    end
    subgraph Ext [Ext: Optional Extensions]
        E_WH[webhook_endpoints.id]
    end
    API_KEY --> F_KEY
    WH_EP --> E_WH

```

### `Database Query & Background Job Logs V2`

```mermaid
erDiagram
    job_log_statuses ||--o{ job_logs : "tracks"

    database_logs {
        uuid id PK
        string trace_id
        string query_fingerprint
        text normalized_sql
        int execution_time_ms
        bigint rows_affected
        string database_node
        boolean is_slow_query
        timestamp executed_at
    }

    job_logs {
        uuid id PK
        uuid organization_id FK
        int status_id FK
        string queue_name
        string job_class
        string job_reference_id
        int attempt_count
        int duration_ms
        jsonb payload_summary
        text failure_reason
        timestamp started_at
        timestamp finished_at
    }

    job_log_statuses {
        int id PK
        string code
    }

```

```mermaid
flowchart TD
    subgraph Ops_Logging [Ops: Logging]
        JL_JOB[job_logs.job_reference_id]
    end
    subgraph Ext [Ext: Optional Extensions]
        E_SCHED[scheduled_jobs.id]
    end
    JL_JOB -.-> E_SCHED

```

## Section: Domain Satellite & System Event Logs

### `Authorization, Notification & Activity Telemetry V1`

```mermaid
erDiagram
    activity_log_target_types ||--o{ activity_logs : "targets"
    activity_log_action_types ||--o{ activity_logs : "performs"
    activity_log_modules ||--o{ activity_logs : "scopes"
    system_event_types ||--o{ system_events : "classifies"
    system_event_severity_types ||--o{ system_events : "rates"

    engine_decision_logs {
        uuid id PK
        uuid organization_id FK
        uuid subject_id FK
        string resource_type
        string action
        boolean is_allowed
        int evaluation_time_us
        jsonb policy_trace
        timestamp evaluated_at
    }

    notification_delivery_logs {
        uuid id PK
        uuid notification_id FK
        string channel
        string provider_name
        string provider_message_id
        string delivery_status
        string error_code
        timestamp attempted_at
    }

    activity_logs {
        uuid id PK
        uuid organization_id FK
        uuid actor_id FK
        int module_id FK
        int target_type_id FK
        int action_type_id FK
        uuid target_id
        jsonb metadata
        timestamp created_at
    }

    system_events {
        uuid id PK
        int event_type_id FK
        int severity_type_id FK
        string component
        string summary
        jsonb details
        timestamp occurred_at
    }

    activity_log_target_types {
        int id PK
        string code
    }
    activity_log_action_types {
        int id PK
        string code
    }
    activity_log_modules {
        int id PK
        string code
    }
    system_event_types {
        int id PK
        string code
    }
    system_event_severity_types {
        int id PK
        string code
    }

```

```mermaid
flowchart TD
    subgraph Ops_Logging [Ops: Logging]
        NDL_NOTIF[notification_delivery_logs.notification_id]
        EDL_SUBJ[engine_decision_logs.subject_id]
    end
    subgraph Utils [Utils: Standard Utilities]
        U_NOTIF[notifications.id]
    end
    subgraph Fnd_Core [Fnd: Core Foundation]
        F_USR[users.id]
    end
    NDL_NOTIF --> U_NOTIF
    EDL_SUBJ --> F_USR

```

## Section: Distributed Tracing & Multi-Service Logging

### `Services & Distributed Logs V1`

```mermaid
erDiagram
    service_environment_types ||--o{ services : "deployed_in"
    services ||--o{ distributed_logs : "emits"
    distributed_log_level_types ||--o{ distributed_logs : "rates"

    services {
        uuid id PK
        int environment_type_id FK
        string service_name
        string version_tag
        string region
        timestamp registered_at
    }

    distributed_logs {
        uuid id PK
        uuid service_id FK
        int level_type_id FK
        string trace_id
        string span_id
        string parent_span_id
        text message
        jsonb attributes
        timestamp logged_at
    }

    service_environment_types {
        int id PK
        string code
    }

    distributed_log_level_types {
        int id PK
        string code
    }

```

### `OpenTelemetry Traces & Spans V2`

```mermaid
erDiagram
    traces ||--o{ trace_spans : "contains"
    services ||--o{ trace_spans : "executes"
    trace_spans ||--o{ trace_spans : "child_of"

    traces {
        string trace_id PK
        uuid organization_id FK
        string root_operation
        int total_duration_ms
        boolean has_error
        timestamp started_at
    }

    trace_spans {
        string span_id PK
        string trace_id FK
        string parent_span_id FK
        uuid service_id FK
        string operation_name
        string span_kind
        int duration_ms
        string status_code
        jsonb tags
        timestamp started_at
    }

    services {
        uuid id PK
        string service_name
    }

```

## Section: Observability, Metrics, Retention & Governance

### `Metrics & Threshold Alerting V1`

```mermaid
erDiagram
    services ||--o{ metrics : "reports"
    alert_rules ||--o{ alerts : "triggers"
    alert_severity_types ||--o{ alert_rules : "defines_severity"
    alert_severity_types ||--o{ alerts : "rates"
    alert_status_types ||--o{ alerts : "tracks"

    metrics {
        uuid id PK
        uuid service_id FK
        string metric_name
        string metric_type
        double value
        jsonb labels
        timestamp recorded_at
    }

    alert_rules {
        uuid id PK
        uuid organization_id FK
        int severity_type_id FK
        string name
        string query_expression
        double threshold_value
        int evaluation_window_sec
        boolean is_active
    }

    alerts {
        uuid id PK
        uuid alert_rule_id FK
        int severity_type_id FK
        int status_type_id FK
        string summary
        double observed_value
        uuid acknowledged_by FK
        timestamp triggered_at
        timestamp resolved_at
    }

    services {
        uuid id PK
        string service_name
    }

    alert_severity_types {
        int id PK
        string code
    }

    alert_status_types {
        int id PK
        string code
    }

```

### `Log Retention, Redaction & Archival V2`

```mermaid
erDiagram
    log_types ||--o{ log_retention_policies : "governed_by"
    log_retention_policies ||--o{ log_archives : "produces"
    log_types ||--o{ log_redaction_rules : "sanitized_by"

    log_retention_policies {
        uuid id PK
        uuid organization_id FK
        int log_type_id FK
        int hot_days
        int cold_days
        boolean auto_purge
        timestamp updated_at
    }

    log_archives {
        uuid id PK
        uuid retention_policy_id FK
        timestamp window_start
        timestamp window_end
        bigint record_count
        string object_storage_uri
        string checksum_sha256
        timestamp archived_at
    }

    log_redaction_rules {
        uuid id PK
        uuid organization_id FK
        int log_type_id FK
        string field_pattern
        string mask_strategy
        boolean is_active
    }

    log_types {
        int id PK
        string code
        string table_name
    }

```

## Section: Table Classification Summary

### `Base/Entity Tables V1`

```mermaid
flowchart TD
    subgraph Base_Entity_Tables [Base & Entity Tables]
        direction TB
        subgraph Core_App_Logs [Core, Error & Activity Logs]
            logs
            error_groups
            error_logs
            activity_logs
            system_events
            engine_decision_logs
            notification_delivery_logs
        end
        subgraph Infra_Telemetry [API, Webhook, DB & Job Telemetry]
            api_logs
            webhook_delivery_logs
            database_logs
            job_logs
        end
        subgraph Distributed_Obs [Distributed Tracing, Metrics & Governance]
            services
            distributed_logs
            traces
            trace_spans
            metrics
            alert_rules
            alerts
            log_retention_policies
            log_archives
            log_redaction_rules
        end
    end

```

### `Lookup Tables V1`

```mermaid
flowchart TD
    subgraph Lookup_Tables [Lookup & Reference Tables]
        direction TB
        subgraph App_Lookups [Application & Error Lookups]
            log_source_types
            log_level_types
            log_module_types
            log_event_types
            log_categories
            error_log_types
        end
        subgraph Activity_Infra_Lookups [Activity, API, Job & System Lookups]
            activity_log_target_types
            activity_log_action_types
            activity_log_modules
            api_log_method_types
            job_log_statuses
            system_event_types
            system_event_severity_types
        end
        subgraph Obs_Gov_Lookups [Distributed, Alert & Retention Lookups]
            service_environment_types
            distributed_log_level_types
            alert_severity_types
            alert_status_types
            log_types
        end
    end

```

### `Junction Tables V1`

```mermaid
flowchart TD
    subgraph Junction_Tables [Junction Tables]
        direction TB
        alert_rule_notification_channels
    end

```

## Section: Final

### `Final V1`

```mermaid
erDiagram
    %% Core Application Logs
    log_source_types ||--o{ logs : "originates_from"
    log_level_types ||--o{ logs : "rates"
    log_module_types ||--o{ logs : "scopes"
    log_event_types ||--o{ logs : "classifies"
    log_categories ||--o{ logs : "groups"

    %% Error Tracking
    error_log_types ||--o{ error_logs : "categorizes"
    error_groups ||--o{ error_logs : "aggregates"

    %% Activity, API, Jobs & System Events
    activity_log_target_types ||--o{ activity_logs : "targets"
    activity_log_action_types ||--o{ activity_logs : "performs"
    activity_log_modules ||--o{ activity_logs : "scopes"
    api_log_method_types ||--o{ api_logs : "uses"
    job_log_statuses ||--o{ job_logs : "tracks"
    system_event_types ||--o{ system_events : "classifies"
    system_event_severity_types ||--o{ system_events : "rates"

    %% Distributed Tracing & Services
    service_environment_types ||--o{ services : "deployed_in"
    services ||--o{ distributed_logs : "emits"
    distributed_log_level_types ||--o{ distributed_logs : "rates"
    traces ||--o{ trace_spans : "contains"
    services ||--o{ trace_spans : "executes"
    trace_spans ||--o{ trace_spans : "child_of"

    %% Metrics, Alerts & Governance
    services ||--o{ metrics : "reports"
    alert_severity_types ||--o{ alert_rules : "defines_severity"
    alert_rules ||--o{ alerts : "triggers"
    alert_severity_types ||--o{ alerts : "rates"
    alert_status_types ||--o{ alerts : "tracks"
    log_types ||--o{ log_retention_policies : "governed_by"
    log_retention_policies ||--o{ log_archives : "produces"
    log_types ||--o{ log_redaction_rules : "sanitized_by"

    logs {
        uuid id PK
        uuid organization_id FK
        uuid actor_id FK
        int source_type_id FK
        int module_type_id FK
        int event_type_id FK
        int category_id FK
        int level_type_id FK
        string trace_id
        string span_id
        text message
        jsonb structured_context
        timestamp logged_at
    }

    error_groups {
        uuid id PK
        string fingerprint_hash
        string exception_class
        string resolution_status
        int occurrence_count
    }

    error_logs {
        uuid id PK
        uuid error_group_id FK
        uuid organization_id FK
        uuid user_id FK
        int error_type_id FK
        string trace_id
        text message
        text stack_trace
        timestamp occurred_at
    }

    activity_logs {
        uuid id PK
        uuid organization_id FK
        uuid actor_id FK
        int module_id FK
        int target_type_id FK
        int action_type_id FK
        uuid target_id
        timestamp created_at
    }

    api_logs {
        uuid id PK
        uuid organization_id FK
        uuid user_id FK
        uuid api_key_id FK
        int method_type_id FK
        string trace_id
        string request_path
        int status_code
        int duration_ms
        timestamp requested_at
    }

    webhook_delivery_logs {
        uuid id PK
        uuid organization_id FK
        uuid webhook_endpoint_id FK
        string event_type
        int http_status_code
        int attempt_number
        timestamp delivered_at
    }

    database_logs {
        uuid id PK
        string trace_id
        string query_fingerprint
        int execution_time_ms
        boolean is_slow_query
        timestamp executed_at
    }

    job_logs {
        uuid id PK
        uuid organization_id FK
        int status_id FK
        string queue_name
        string job_class
        int duration_ms
        timestamp started_at
    }

    system_events {
        uuid id PK
        int event_type_id FK
        int severity_type_id FK
        string component
        string summary
        timestamp occurred_at
    }

    engine_decision_logs {
        uuid id PK
        uuid organization_id FK
        uuid subject_id FK
        string resource_type
        boolean is_allowed
        timestamp evaluated_at
    }

    notification_delivery_logs {
        uuid id PK
        uuid notification_id FK
        string channel
        string delivery_status
        timestamp attempted_at
    }

    services {
        uuid id PK
        int environment_type_id FK
        string service_name
        string version_tag
    }

    distributed_logs {
        uuid id PK
        uuid service_id FK
        int level_type_id FK
        string trace_id
        string span_id
        text message
        timestamp logged_at
    }

    traces {
        string trace_id PK
        uuid organization_id FK
        string root_operation
        int total_duration_ms
        timestamp started_at
    }

    trace_spans {
        string span_id PK
        string trace_id FK
        string parent_span_id FK
        uuid service_id FK
        string operation_name
        int duration_ms
    }

    metrics {
        uuid id PK
        uuid service_id FK
        string metric_name
        double value
        timestamp recorded_at
    }

    alert_rules {
        uuid id PK
        uuid organization_id FK
        int severity_type_id FK
        string name
        string query_expression
        boolean is_active
    }

    alerts {
        uuid id PK
        uuid alert_rule_id FK
        int severity_type_id FK
        int status_type_id FK
        string summary
        timestamp triggered_at
    }

    log_retention_policies {
        uuid id PK
        uuid organization_id FK
        int log_type_id FK
        int hot_days
        int cold_days
    }

    log_archives {
        uuid id PK
        uuid retention_policy_id FK
        timestamp window_start
        timestamp window_end
        string object_storage_uri
    }

    log_redaction_rules {
        uuid id PK
        uuid organization_id FK
        int log_type_id FK
        string field_pattern
        string mask_strategy
    }

    log_source_types {
        int id PK
        string code
    }
    log_level_types {
        int id PK
        string code
    }
    log_module_types {
        int id PK
        string code
    }
    log_event_types {
        int id PK
        string code
    }
    log_categories {
        int id PK
        string code
    }
    error_log_types {
        int id PK
        string code
    }
    activity_log_target_types {
        int id PK
        string code
    }
    activity_log_action_types {
        int id PK
        string code
    }
    activity_log_modules {
        int id PK
        string code
    }
    api_log_method_types {
        int id PK
        string code
    }
    job_log_statuses {
        int id PK
        string code
    }
    system_event_types {
        int id PK
        string code
    }
    system_event_severity_types {
        int id PK
        string code
    }
    service_environment_types {
        int id PK
        string code
    }
    distributed_log_level_types {
        int id PK
        string code
    }
    alert_severity_types {
        int id PK
        string code
    }
    alert_status_types {
        int id PK
        string code
    }
    log_types {
        int id PK
        string code
    }

```

```mermaid
flowchart TD
    subgraph Ops_Logging [Ops: Logging]
        L_ORG[organization_id]
        L_USR[actor_id / user_id / subject_id]
        L_KEY[api_logs.api_key_id]
        L_NOTIF[notification_delivery_logs.notification_id]
        L_WH[webhook_delivery_logs.webhook_endpoint_id]
    end

    subgraph Fnd_Core [Fnd: Core Foundation]
        F_ORG[organizations.id]
        F_USR[users.id]
        F_KEY[api_keys.id]
    end

    subgraph Utils [Utils: Standard Utilities]
        U_NOTIF[notifications.id]
    end

    subgraph Ext [Ext: Optional Extensions]
        E_WH[webhook_endpoints.id]
    end

    L_ORG --> F_ORG
    L_USR --> F_USR
    L_KEY --> F_KEY
    L_NOTIF --> U_NOTIF
    L_WH --> E_WH

```
