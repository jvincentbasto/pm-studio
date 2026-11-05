# Monitoring

## Section: Monitored Services

### `Service & Component Registry V1`

```mermaid
erDiagram
    monitored_services ||--o{ service_components : "composed of"
    monitored_services ||--o{ system_statuses : "tracks status"

    monitored_services {
        uuid id PK
        uuid organization_id FK
        varchar slug UK "core-api, billing-worker, auth-service"
        varchar name
        varchar tier "tier_1_critical, tier_2_high, tier_3_standard"
        varchar environment "production, staging"
        uuid owner_user_id FK
        boolean is_public_status
        boolean is_active
        timestamp created_at
        timestamp updated_at
    }

    service_components {
        uuid id PK
        uuid monitored_service_id FK
        varchar name "Primary Postgres, Redis Cache, Webhook Queue"
        varchar component_type "database, cache, queue, api, worker"
        varchar current_status "operational, degraded, partial_outage, major_outage, maintenance"
        integer sort_order
        timestamp updated_at
    }

    system_statuses {
        uuid id PK
        uuid organization_id FK
        uuid monitored_service_id FK
        varchar overall_status "operational, degraded, partial_outage, major_outage, maintenance"
        varchar summary_message
        timestamp effective_from
        timestamp effective_to
        timestamp updated_at
    }

```

```mermaid
flowchart TD
    subgraph Monitoring [Ext: Monitoring]
        MS_O[monitored_services.organization_id]
        MS_U[monitored_services.owner_user_id]
        SS_O[system_statuses.organization_id]
    end

    subgraph Foundation [Fnd: Core Foundation]
        ORG[organizations.id]
        USR[users.id]
    end

    MS_O -->|FK -> PK| ORG
    MS_U -->|FK -> PK| USR
    SS_O -->|FK -> PK| ORG

```

## Section: System Health Checks

### `Active Health Probes V1`

```mermaid
erDiagram
    monitored_services ||--o{ health_checks : "monitored by"
    service_components ||--o{ health_checks : "targets component"
    health_checks ||--o{ healthcheck_results : "records execution"

    monitored_services {
        uuid id PK
        varchar name
    }

    service_components {
        uuid id PK
        varchar name
    }

    health_checks {
        uuid id PK
        uuid monitored_service_id FK
        uuid service_component_id FK "Nullable for service-wide probe"
        varchar name "Database Ping, Redis Heartbeat"
        varchar check_type "http, tcp, grpc, sql, custom_heartbeat"
        varchar target_uri
        integer interval_seconds
        integer timeout_ms
        integer failure_threshold
        boolean is_active
        timestamp created_at
        timestamp updated_at
    }

    healthcheck_results {
        uuid id PK
        uuid health_check_id FK
        varchar status "healthy, degraded, unhealthy, timeout"
        integer response_time_ms
        integer status_code
        jsonb metadata "Diagnostic details"
        text error_message
        timestamp checked_at
    }

```

## Section: Synthetic Uptime Monitoring

### `Uptime Probes & Outages V1`

```mermaid
erDiagram
    monitored_services ||--o{ monitored_endpoints : "exposes"
    monitored_endpoints ||--o{ uptime_checks : "sampled by"
    monitored_endpoints ||--o{ downtime_events : "experiences"

    monitored_services {
        uuid id PK
        varchar name
    }

    monitored_endpoints {
        uuid id PK
        uuid organization_id FK
        uuid monitored_service_id FK
        varchar name "Public Checkout API"
        varchar url
        varchar http_method "GET, HEAD, POST"
        jsonb expected_status_codes "[200, 204]"
        varchar keyword_match "Optional body assertion"
        jsonb probe_regions "['us-east', 'eu-west', 'ap-southeast']"
        integer check_interval_seconds
        boolean verify_ssl
        timestamp ssl_expires_at
        boolean is_active
        timestamp created_at
        timestamp updated_at
    }

    uptime_checks {
        uuid id PK
        uuid monitored_endpoint_id FK
        varchar probe_region "us-east, ap-southeast"
        boolean is_up
        integer http_status_code
        integer dns_ms
        integer tls_ms
        integer total_latency_ms
        text failure_reason
        timestamp checked_at
    }

    downtime_events {
        uuid id PK
        uuid monitored_endpoint_id FK
        varchar status "ongoing, resolved"
        varchar root_cause_category "http_5xx, timeout, dns_error, ssl_expired"
        integer duration_seconds
        timestamp started_at
        timestamp resolved_at
    }

```

```mermaid
flowchart TD
    subgraph Monitoring [Ext: Monitoring]
        ME_O[monitored_endpoints.organization_id]
    end

    subgraph Foundation [Fnd: Core Foundation]
        ORG[organizations.id]
    end

    ME_O -->|FK -> PK| ORG

```

## Section: Metrics Collection

### `Metric Definitions & Series V1`

```mermaid
erDiagram
    metric_sources ||--o{ metric_values : "emits"
    metrics ||--o{ metric_values : "defines schema"

    metric_sources {
        uuid id PK
        uuid organization_id FK
        uuid monitored_service_id FK
        varchar source_key UK "agent-prod-01, prometheus-eu"
        varchar source_type "agent, otel_collector, sdk, cloudwatch"
        jsonb default_tags "{'env': 'prod', 'region': 'ap-southeast-1'}"
        timestamp last_seen_at
        timestamp created_at
    }

    metrics {
        uuid id PK
        uuid organization_id FK "Nullable for system-standard metrics"
        varchar metric_name UK "http.request.duration, system.cpu.utilization"
        varchar metric_type "gauge, counter, histogram, summary"
        varchar unit "ms, percent, bytes, count"
        text description
        integer retention_days
        timestamp created_at
    }

    metric_values {
        uuid id PK
        uuid metric_id FK
        uuid metric_source_id FK
        double value
        jsonb dimensions "{'route': '/v1/orders', 'status': '200'}"
        timestamp recorded_at
    }

```

```mermaid
flowchart TD
    subgraph Monitoring [Ext: Monitoring]
        MSRC_O[metric_sources.organization_id]
        MET_O[metrics.organization_id]
    end

    subgraph Foundation [Fnd: Core Foundation]
        ORG[organizations.id]
    end

    MSRC_O -->|FK -> PK| ORG
    MET_O -->|FK -> PK| ORG

```

## Section: Infrastructure Monitoring

### `Hosts & Compute Resources V1`

```mermaid
erDiagram
    servers ||--o{ server_resources : "snapshots telemetry"
    servers ||--o{ services : "hosts"
    monitored_services ||--o{ services : "deployed as"

    monitored_services {
        uuid id PK
        varchar name
    }

    servers {
        uuid id PK
        uuid organization_id FK
        varchar hostname UK "prod-web-01.internal"
        varchar ip_address
        varchar provider "aws, gcp, azure, bare_metal"
        varchar region "ap-southeast-1, us-east-1"
        varchar instance_type "c6i.2xlarge"
        varchar os_version "Ubuntu 24.04 LTS"
        integer cpu_cores
        integer memory_total_mb
        varchar status "online, degraded, offline, decommissioned"
        timestamp last_heartbeat_at
        timestamp created_at
        timestamp updated_at
    }

    server_resources {
        uuid id PK
        uuid server_id FK
        double cpu_usage_percent
        double load_avg_1m
        integer memory_used_mb
        double disk_usage_percent
        bigint network_rx_bytes
        bigint network_tx_bytes
        timestamp sampled_at
    }

    services {
        uuid id PK
        uuid server_id FK
        uuid monitored_service_id FK
        varchar process_name "nginx, postgres, node-worker"
        varchar runtime_type "systemd, docker, kubernetes_pod"
        varchar status "running, stopped, restarting, crashed"
        integer pid
        integer memory_rss_mb
        double cpu_percent
        timestamp started_at
        timestamp updated_at
    }

```

```mermaid
flowchart TD
    subgraph Monitoring [Ext: Monitoring]
        SRV_O[servers.organization_id]
    end

    subgraph Foundation [Fnd: Core Foundation]
        ORG[organizations.id]
    end

    SRV_O -->|FK -> PK| ORG

```

## Section: Application Performance Monitoring (APM)

### `Traces & Error Tracking V1`

```mermaid
erDiagram
    monitored_services ||--|| applications : "instrumented by"
    applications ||--o{ application_requests : "records trace"
    applications ||--o{ error_groups : "groups exceptions"
    error_groups ||--o{ error_events : "captures occurrence"
    application_requests ||--o{ error_events : "correlates with"

    monitored_services {
        uuid id PK
        varchar name
    }

    applications {
        uuid id PK
        uuid organization_id FK
        uuid monitored_service_id FK
        varchar app_key UK
        varchar language_runtime "nodejs, python, go, java"
        varchar sdk_version
        double trace_sample_rate "0.0 to 1.0"
        boolean is_active
        timestamp created_at
        timestamp updated_at
    }

    application_requests {
        uuid id PK
        uuid application_id FK
        varchar trace_id "W3C Trace Context ID"
        varchar span_id
        varchar transaction_name "POST /api/v1/checkout"
        varchar http_method
        integer status_code
        integer duration_ms
        integer db_time_ms
        integer external_time_ms
        timestamp started_at
    }

    error_groups {
        uuid id PK
        uuid application_id FK
        varchar fingerprint UK "SHA-256 stack trace hash"
        varchar exception_class "NullPointerException, TimeoutError"
        text message_template
        varchar status "unresolved, ignored, resolved, regressed"
        integer occurrence_count
        uuid assigned_to FK
        timestamp first_seen_at
        timestamp last_seen_at
    }

    error_events {
        uuid id PK
        uuid error_group_id FK
        uuid application_request_id FK "Nullable for background errors"
        text exception_message
        jsonb stack_trace
        jsonb request_context "Headers, redacted params, release version"
        uuid affected_user_id FK "Nullable"
        timestamp occurred_at
    }

```

```mermaid
flowchart TD
    subgraph Monitoring [Ext: Monitoring]
        APP_O[applications.organization_id]
        EG_U[error_groups.assigned_to]
        EE_U[error_events.affected_user_id]
    end

    subgraph Foundation [Fnd: Core Foundation]
        ORG[organizations.id]
        USR[users.id]
    end

    APP_O -->|FK -> PK| ORG
    EG_U -->|FK -> PK| USR
    EE_U -->|FK -> PK| USR

```

## Section: Alert Rules

### `Threshold Rules & Alerts V1`

```mermaid
erDiagram
    monitored_services ||--o{ alert_rules : "evaluated by"
    metrics ||--o{ alert_rules : "measured against"
    alert_rules ||--o{ alert_rule_actions : "executes"
    alert_rules ||--o{ alerts : "fires"
    alert_rules ||--o{ alert_silences : "muted by"

    monitored_services {
        uuid id PK
        varchar name
    }

    metrics {
        uuid id PK
        varchar metric_name UK
    }

    alert_rules {
        uuid id PK
        uuid organization_id FK
        uuid monitored_service_id FK
        uuid metric_id FK "Nullable for log/uptime rules"
        varchar name "High API Latency > 500ms"
        varchar condition_operator "gt, gte, lt, lte, eq, absent"
        double threshold_value
        integer evaluation_window_seconds
        varchar severity "info, warning, critical, page"
        boolean auto_create_incident
        boolean is_active
        uuid created_by FK
        timestamp created_at
        timestamp updated_at
    }

    alert_rule_actions {
        uuid id PK
        uuid alert_rule_id FK
        varchar action_type "notification, webhook, slack, pagerduty, auto_remediate"
        varchar target_channel
        integer escalation_delay_minutes
        jsonb action_config
        boolean is_active
    }

    alerts {
        uuid id PK
        uuid alert_rule_id FK
        uuid incident_id FK "Nullable until escalated"
        varchar fingerprint "Deduplication key"
        varchar status "firing, acknowledged, resolved"
        double trigger_value
        jsonb labels
        uuid acknowledged_by FK
        timestamp fired_at
        timestamp acknowledged_at
        timestamp resolved_at
    }

    alert_silences {
        uuid id PK
        uuid organization_id FK
        uuid monitored_service_id FK
        uuid alert_rule_id FK "Nullable to mute entire service"
        text reason "Scheduled DB migration"
        timestamp starts_at
        timestamp ends_at
        uuid created_by FK
        timestamp created_at
    }

```

```mermaid
flowchart TD
    subgraph Monitoring [Ext: Monitoring]
        AR_O[alert_rules.organization_id]
        AR_U[alert_rules.created_by]
        AL_U[alerts.acknowledged_by]
        AS_O[alert_silences.organization_id]
        AS_U[alert_silences.created_by]
    end

    subgraph Foundation [Fnd: Core Foundation]
        ORG[organizations.id]
        USR[users.id]
    end

    AR_O -->|FK -> PK| ORG
    AR_U -->|FK -> PK| USR
    AL_U -->|FK -> PK| USR
    AS_O -->|FK -> PK| ORG
    AS_U -->|FK -> PK| USR

```

## Section: Incident Management

### `Incidents & Postmortems V1`

```mermaid
erDiagram
    monitored_services ||--o{ incidents : "impacted by"
    incidents ||--o{ alerts : "groups"
    incidents ||--o{ incident_updates : "publishes timeline"
    incidents ||--o{ incident_history : "audits changes"
    incidents ||--o| incident_postmortems : "documented in"

    monitored_services {
        uuid id PK
        varchar name
    }

    alerts {
        uuid id PK
        uuid incident_id FK
        varchar status
    }

    incidents {
        uuid id PK
        uuid organization_id FK
        uuid monitored_service_id FK
        varchar incident_number UK "INC-1042"
        varchar title
        varchar severity "sev1, sev2, sev3, sev4"
        varchar status "investigating, identified, monitoring, resolved"
        boolean is_public
        uuid commander_id FK
        timestamp detected_at
        timestamp acknowledged_at
        timestamp mitigated_at
        timestamp resolved_at
        timestamp created_at
        timestamp updated_at
    }

    incident_updates {
        uuid id PK
        uuid incident_id FK
        varchar status "investigating, identified, monitoring, resolved"
        varchar visibility "public, internal"
        text message
        uuid posted_by FK
        timestamp posted_at
    }

    incident_history {
        uuid id PK
        uuid incident_id FK
        varchar field_changed "status, severity, commander_id"
        varchar old_value
        varchar new_value
        uuid changed_by FK
        timestamp changed_at
    }

    incident_postmortems {
        uuid id PK
        uuid incident_id FK
        varchar status "draft, in_review, published"
        text executive_summary
        text root_cause
        text timeline_summary
        jsonb action_items
        uuid author_id FK
        timestamp published_at
        timestamp created_at
        timestamp updated_at
    }

```

```mermaid
flowchart TD
    subgraph Monitoring [Ext: Monitoring]
        INC_O[incidents.organization_id]
        INC_U[incidents.commander_id]
        IU_U[incident_updates.posted_by]
        IH_U[incident_history.changed_by]
        IP_U[incident_postmortems.author_id]
    end

    subgraph Foundation [Fnd: Core Foundation]
        ORG[organizations.id]
        USR[users.id]
    end

    INC_O -->|FK -> PK| ORG
    INC_U -->|FK -> PK| USR
    IU_U -->|FK -> PK| USR
    IH_U -->|FK -> PK| USR
    IP_U -->|FK -> PK| USR

```

## Section: SLO & SLA Tracking

### `Service Level Objectives V1`

```mermaid
erDiagram
    monitored_services ||--o{ slo_definitions : "commits to"
    slo_definitions ||--o{ slo_evaluations : "measures compliance"

    monitored_services {
        uuid id PK
        varchar name
    }

    slo_definitions {
        uuid id PK
        uuid organization_id FK
        uuid monitored_service_id FK
        varchar name "99.95% Checkout Availability"
        varchar sli_type "availability, latency_p95, latency_p99, error_rate"
        double target_percentage "99.95"
        double threshold_ms "Nullable for availability SLOs"
        integer rolling_window_days "7, 28, 30, 90"
        boolean is_active
        timestamp created_at
        timestamp updated_at
    }

    slo_evaluations {
        uuid id PK
        uuid slo_definition_id FK
        double actual_percentage
        double error_budget_remaining_percent
        integer error_budget_remaining_minutes
        double burn_rate "1.0 = normal, >2.0 = fast burn"
        timestamp period_start
        timestamp period_end
        timestamp evaluated_at
    }

```

```mermaid
flowchart TD
    subgraph Monitoring [Ext: Monitoring]
        SLO_O[slo_definitions.organization_id]
    end

    subgraph Foundation [Fnd: Core Foundation]
        ORG[organizations.id]
    end

    SLO_O -->|FK -> PK| ORG

```

## Section: Dashboards & Alert Ingestion

### `Custom Dashboards & Webhooks V1`

```mermaid
erDiagram
    dashboards ||--o{ dashboard_widgets : "contains"
    monitoring_integrations ||--o{ external_alert_events : "ingests"
    alerts ||--o{ external_alert_events : "correlates to"

    alerts {
        uuid id PK
        varchar status
    }

    dashboards {
        uuid id PK
        uuid organization_id FK
        varchar title "Executive SRE Overview"
        text description
        varchar visibility "private, organization, public"
        integer refresh_interval_seconds
        uuid created_by FK
        timestamp created_at
        timestamp updated_at
    }

    dashboard_widgets {
        uuid id PK
        uuid dashboard_id FK
        varchar title
        varchar widget_type "timeseries, gauge, status_grid, error_list, slo_burn"
        jsonb query_config "Metric, service, or filter expression"
        integer grid_x
        integer grid_y
        integer grid_w
        integer grid_h
        timestamp updated_at
    }

    monitoring_integrations {
        uuid id PK
        uuid organization_id FK
        uuid integration_connection_id FK "Reference to Ext: Integration"
        varchar provider "prometheus, datadog, sentry, cloudwatch, grafana"
        varchar ingest_endpoint_token UK
        boolean is_active
        timestamp created_at
        timestamp updated_at
    }

    external_alert_events {
        uuid id PK
        uuid monitoring_integration_id FK
        uuid alert_id FK "Nullable if ignored/deduplicated"
        varchar external_event_id
        varchar severity
        jsonb raw_payload
        varchar processing_status "processed, deduplicated, ignored, failed"
        timestamp received_at
    }

```

```mermaid
flowchart TD
    subgraph Monitoring [Ext: Monitoring]
        DB_O[dashboards.organization_id]
        DB_U[dashboards.created_by]
        MI_O[monitoring_integrations.organization_id]
        MI_IC[monitoring_integrations.integration_connection_id]
    end

    subgraph Foundation [Fnd: Core Foundation]
        ORG[organizations.id]
        USR[users.id]
    end

    subgraph Integration [Ext: Integration]
        ICONN[integration_connections.id]
    end

    DB_O -->|FK -> PK| ORG
    DB_U -->|FK -> PK| USR
    MI_O -->|FK -> PK| ORG
    MI_IC -->|FK -> PK| ICONN

```

## Section: Table Classification Summary

### `Base/Entity Tables V1`

```mermaid
flowchart TD
    subgraph Base_Entity_Tables [Base / Entity Tables]
        MON_SVC[monitored_services]
        SVC_COMP[service_components]
        SYS_STAT[system_statuses]
        HLTH_CHK[health_checks]
        HLTH_RES[healthcheck_results]
        MON_END[monitored_endpoints]
        UP_CHK[uptime_checks]
        DOWN_EVT[downtime_events]
        MET_SRC[metric_sources]
        MET_VAL[metric_values]
        SERVERS[servers]
        SRV_RES[server_resources]
        SERVICES[services]
        APPS[applications]
        APP_REQ[application_requests]
        ERR_GRP[error_groups]
        ERR_EVT[error_events]
        ALRT_RULE[alert_rules]
        ALRT_ACT[alert_rule_actions]
        ALERTS[alerts]
        ALRT_SIL[alert_silences]
        INCIDENTS[incidents]
        INC_UPD[incident_updates]
        INC_HIST[incident_history]
        INC_POST[incident_postmortems]
        SLO_DEF[slo_definitions]
        SLO_EVAL[slo_evaluations]
        DASH[dashboards]
        DASH_WID[dashboard_widgets]
        MON_INT[monitoring_integrations]
        EXT_ALRT[external_alert_events]
    end

```

### `Lookup Tables V1`

```mermaid
flowchart TD
    subgraph Lookup_Tables [Lookup Tables]
        METRICS[metrics]
    end

```

### `Junction Tables V1`

```mermaid
flowchart TD
    subgraph Junction_Tables [Junction / Mapping Tables]
        ALRT_INC_MAP[alerts.incident_id]
        SVC_HOST_MAP[services]
    end

```

## Section: Final

### `Final V1`

```mermaid
erDiagram
    monitored_services ||--o{ service_components : "has"
    monitored_services ||--o{ system_statuses : "status"
    monitored_services ||--o{ health_checks : "checks"
    service_components ||--o{ health_checks : "component check"
    health_checks ||--o{ healthcheck_results : "results"
    monitored_services ||--o{ monitored_endpoints : "endpoints"
    monitored_endpoints ||--o{ uptime_checks : "probes"
    monitored_endpoints ||--o{ downtime_events : "outages"
    metric_sources ||--o{ metric_values : "emits"
    metrics ||--o{ metric_values : "defines"
    servers ||--o{ server_resources : "resources"
    servers ||--o{ services : "runs"
    monitored_services ||--o{ services : "deployed as"
    monitored_services ||--|| applications : "instrumented by"
    applications ||--o{ application_requests : "traces"
    applications ||--o{ error_groups : "errors"
    error_groups ||--o{ error_events : "events"
    application_requests ||--o{ error_events : "trace errors"
    monitored_services ||--o{ alert_rules : "rules"
    metrics ||--o{ alert_rules : "thresholds"
    alert_rules ||--o{ alert_rule_actions : "actions"
    alert_rules ||--o{ alerts : "fires"
    alert_rules ||--o{ alert_silences : "silences"
    monitored_services ||--o{ incidents : "incidents"
    incidents ||--o{ alerts : "groups"
    incidents ||--o{ incident_updates : "updates"
    incidents ||--o{ incident_history : "history"
    incidents ||--o| incident_postmortems : "postmortem"
    monitored_services ||--o{ slo_definitions : "slos"
    slo_definitions ||--o{ slo_evaluations : "evaluations"
    dashboards ||--o{ dashboard_widgets : "widgets"
    monitoring_integrations ||--o{ external_alert_events : "ingests"
    alerts ||--o{ external_alert_events : "correlates"

    monitored_services {
        uuid id PK
        uuid organization_id FK
        varchar slug UK
        varchar name
        varchar tier
        uuid owner_user_id FK
    }

    service_components {
        uuid id PK
        uuid monitored_service_id FK
        varchar name
        varchar current_status
    }

    system_statuses {
        uuid id PK
        uuid organization_id FK
        uuid monitored_service_id FK
        varchar overall_status
    }

    health_checks {
        uuid id PK
        uuid monitored_service_id FK
        uuid service_component_id FK
        varchar check_type
    }

    healthcheck_results {
        uuid id PK
        uuid health_check_id FK
        varchar status
        integer response_time_ms
    }

    monitored_endpoints {
        uuid id PK
        uuid organization_id FK
        uuid monitored_service_id FK
        varchar url
    }

    uptime_checks {
        uuid id PK
        uuid monitored_endpoint_id FK
        varchar probe_region
        boolean is_up
        integer total_latency_ms
    }

    downtime_events {
        uuid id PK
        uuid monitored_endpoint_id FK
        varchar status
        integer duration_seconds
    }

    metric_sources {
        uuid id PK
        uuid organization_id FK
        uuid monitored_service_id FK
        varchar source_key UK
    }

    metrics {
        uuid id PK
        uuid organization_id FK
        varchar metric_name UK
        varchar metric_type
    }

    metric_values {
        uuid id PK
        uuid metric_id FK
        uuid metric_source_id FK
        double value
        timestamp recorded_at
    }

    servers {
        uuid id PK
        uuid organization_id FK
        varchar hostname UK
        varchar status
    }

    server_resources {
        uuid id PK
        uuid server_id FK
        double cpu_usage_percent
        integer memory_used_mb
    }

    services {
        uuid id PK
        uuid server_id FK
        uuid monitored_service_id FK
        varchar process_name
        varchar status
    }

    applications {
        uuid id PK
        uuid organization_id FK
        uuid monitored_service_id FK
        varchar app_key UK
    }

    application_requests {
        uuid id PK
        uuid application_id FK
        varchar trace_id
        integer duration_ms
    }

    error_groups {
        uuid id PK
        uuid application_id FK
        varchar fingerprint UK
        varchar status
        uuid assigned_to FK
    }

    error_events {
        uuid id PK
        uuid error_group_id FK
        uuid application_request_id FK
        uuid affected_user_id FK
    }

    alert_rules {
        uuid id PK
        uuid organization_id FK
        uuid monitored_service_id FK
        uuid metric_id FK
        varchar severity
        uuid created_by FK
    }

    alert_rule_actions {
        uuid id PK
        uuid alert_rule_id FK
        varchar action_type
    }

    alerts {
        uuid id PK
        uuid alert_rule_id FK
        uuid incident_id FK
        varchar status
        uuid acknowledged_by FK
    }

    alert_silences {
        uuid id PK
        uuid organization_id FK
        uuid monitored_service_id FK
        uuid alert_rule_id FK
        uuid created_by FK
    }

    incidents {
        uuid id PK
        uuid organization_id FK
        uuid monitored_service_id FK
        varchar incident_number UK
        varchar severity
        varchar status
        uuid commander_id FK
    }

    incident_updates {
        uuid id PK
        uuid incident_id FK
        varchar status
        uuid posted_by FK
    }

    incident_history {
        uuid id PK
        uuid incident_id FK
        varchar field_changed
        uuid changed_by FK
    }

    incident_postmortems {
        uuid id PK
        uuid incident_id FK
        varchar status
        uuid author_id FK
    }

    slo_definitions {
        uuid id PK
        uuid organization_id FK
        uuid monitored_service_id FK
        double target_percentage
    }

    slo_evaluations {
        uuid id PK
        uuid slo_definition_id FK
        double actual_percentage
        double burn_rate
    }

    dashboards {
        uuid id PK
        uuid organization_id FK
        varchar title
        uuid created_by FK
    }

    dashboard_widgets {
        uuid id PK
        uuid dashboard_id FK
        varchar widget_type
    }

    monitoring_integrations {
        uuid id PK
        uuid organization_id FK
        uuid integration_connection_id FK
        varchar provider
    }

    external_alert_events {
        uuid id PK
        uuid monitoring_integration_id FK
        uuid alert_id FK
        varchar processing_status
    }

```

```mermaid
flowchart TD
    subgraph Monitoring [Ext: Monitoring]
        MS_O[monitored_services.organization_id]
        SS_O[system_statuses.organization_id]
        ME_O[monitored_endpoints.organization_id]
        MSRC_O[metric_sources.organization_id]
        MET_O[metrics.organization_id]
        SRV_O[servers.organization_id]
        APP_O[applications.organization_id]
        AR_O[alert_rules.organization_id]
        AS_O[alert_silences.organization_id]
        INC_O[incidents.organization_id]
        SLO_O[slo_definitions.organization_id]
        DB_O[dashboards.organization_id]
        MI_O[monitoring_integrations.organization_id]
        MS_U[monitored_services.owner_user_id]
        EG_U[error_groups.assigned_to]
        EE_U[error_events.affected_user_id]
        AR_U[alert_rules.created_by]
        AL_U[alerts.acknowledged_by]
        AS_U[alert_silences.created_by]
        INC_U[incidents.commander_id]
        IU_U[incident_updates.posted_by]
        IH_U[incident_history.changed_by]
        IP_U[incident_postmortems.author_id]
        DB_U[dashboards.created_by]
        MI_IC[monitoring_integrations.integration_connection_id]
    end

    subgraph Foundation [Fnd: Core Foundation]
        ORG[organizations.id]
        USR[users.id]
    end

    subgraph Integration [Ext: Integration]
        ICONN[integration_connections.id]
    end

    MS_O -->|FK -> PK| ORG
    SS_O -->|FK -> PK| ORG
    ME_O -->|FK -> PK| ORG
    MSRC_O -->|FK -> PK| ORG
    MET_O -->|FK -> PK| ORG
    SRV_O -->|FK -> PK| ORG
    APP_O -->|FK -> PK| ORG
    AR_O -->|FK -> PK| ORG
    AS_O -->|FK -> PK| ORG
    INC_O -->|FK -> PK| ORG
    SLO_O -->|FK -> PK| ORG
    DB_O -->|FK -> PK| ORG
    MI_O -->|FK -> PK| ORG
    MS_U -->|FK -> PK| USR
    EG_U -->|FK -> PK| USR
    EE_U -->|FK -> PK| USR
    AR_U -->|FK -> PK| USR
    AL_U -->|FK -> PK| USR
    AS_U -->|FK -> PK| USR
    INC_U -->|FK -> PK| USR
    IU_U -->|FK -> PK| USR
    IH_U -->|FK -> PK| USR
    IP_U -->|FK -> PK| USR
    DB_U -->|FK -> PK| USR
    MI_IC -->|FK -> PK| ICONN

```
