# Audit

## Section: Core Action & Change Auditing

### `Action Audit Trail V1`

```mermaid
erDiagram
    audit_logs {
        uuid id PK
        uuid organization_id FK
        uuid actor_id FK
        string actor_type
        string entity_type
        uuid entity_id
        string action
        string status
        string ip_address
        string user_agent
        timestamp created_at
    }

```

```mermaid
flowchart TD
    subgraph Ops_Audit [Ops: Audit]
        AL_ORG[audit_logs.organization_id]
        AL_ACT[audit_logs.actor_id]
    end
    subgraph Fnd_Core [Fnd: Core Foundation]
        ORG[organizations.id]
        USR[users.id]
    end
    AL_ORG --> ORG
    AL_ACT --> USR

```

### `Structured Lookups & Field-Level Diffs V2`

```mermaid
erDiagram
    audit_logs ||--o{ audit_changes : "captures"
    audit_log_modules ||--o{ audit_logs : "categorizes"
    audit_entity_types ||--o{ audit_logs : "targets"
    audit_log_actions ||--o{ audit_logs : "defines"
    audit_log_statuses ||--o{ audit_logs : "tracks"
    audit_change_data_types ||--o{ audit_changes : "types"

    audit_logs {
        uuid id PK
        uuid organization_id FK
        uuid actor_id FK
        uuid impersonator_id FK
        int module_id FK
        int entity_type_id FK
        int action_id FK
        int status_id FK
        uuid entity_id
        string correlation_id
        jsonb metadata
        timestamp created_at
    }

    audit_changes {
        uuid id PK
        uuid audit_log_id FK
        int data_type_id FK
        string field_name
        text old_value
        text new_value
        boolean is_sensitive
    }

    audit_log_modules {
        int id PK
        string code
        string name
    }

    audit_entity_types {
        int id PK
        string code
        string table_name
    }

    audit_log_actions {
        int id PK
        string code
    }

    audit_log_statuses {
        int id PK
        string code
    }

    audit_change_data_types {
        int id PK
        string code
    }

```

```mermaid
flowchart TD
    subgraph Ops_Audit [Ops: Audit]
        AL_IMP[audit_logs.impersonator_id]
    end
    subgraph Fnd_Core [Fnd: Core Foundation]
        USR[users.id]
    end
    AL_IMP --> USR

```

## Section: Sensitive Data & PII Read Auditing

### `PII & Resource Access Tracking V1`

```mermaid
erDiagram
    data_access_logs ||--o{ data_access_fields : "exposes"
    data_access_reasons ||--o{ data_access_logs : "justifies"

    data_access_logs {
        uuid id PK
        uuid organization_id FK
        uuid actor_id FK
        int reason_id FK
        string entity_type
        uuid entity_id
        string access_channel
        int record_count
        timestamp accessed_at
    }

    data_access_fields {
        uuid id PK
        uuid data_access_log_id FK
        string field_name
        string classification_level
    }

    data_access_reasons {
        int id PK
        string code
        string description
    }

```

```mermaid
flowchart TD
    subgraph Ops_Audit [Ops: Audit]
        DAL_ORG[data_access_logs.organization_id]
        DAL_ACT[data_access_logs.actor_id]
    end
    subgraph Fnd_Core [Fnd: Core Foundation]
        ORG[organizations.id]
        USR[users.id]
    end
    DAL_ORG --> ORG
    DAL_ACT --> USR

```

## Section: Domain-Specific & Security Audit Trails

### `Foundation & Utility Satellite Logs V1`

```mermaid
erDiagram
    security_event_types ||--o{ security_events : "classifies"
    security_event_severities ||--o{ security_events : "rates"
    security_event_statuses ||--o{ security_events : "tracks"

    security_events {
        uuid id PK
        uuid organization_id FK
        uuid actor_id FK
        int type_id FK
        int severity_id FK
        int status_id FK
        string ip_address
        jsonb context
        timestamp occurred_at
    }

    auth_audit_logs {
        uuid id PK
        uuid user_id FK
        uuid session_id FK
        string event_type
        string auth_method
        boolean is_success
        string failure_reason
        timestamp created_at
    }

    authorization_change_audit_logs {
        uuid id PK
        uuid organization_id FK
        uuid actor_id FK
        uuid target_user_id FK
        uuid role_id FK
        string change_type
        jsonb policy_diff
        timestamp created_at
    }

    billing_audit_logs {
        uuid id PK
        uuid organization_id FK
        uuid subscription_id FK
        uuid actor_id FK
        string event_type
        decimal amount_delta
        string currency
        timestamp created_at
    }

    file_access_logs {
        uuid id PK
        uuid file_id FK
        uuid actor_id FK
        string action_type
        string ip_address
        timestamp created_at
    }

    security_event_types {
        int id PK
        string code
    }

    security_event_severities {
        int id PK
        string code
    }

    security_event_statuses {
        int id PK
        string code
    }

```

```mermaid
flowchart TD
    subgraph Ops_Audit [Ops: Audit]
        AUTH_SESS[auth_audit_logs.session_id]
        AUTHZ_ROLE[authorization_change_audit_logs.role_id]
        BILL_SUB[billing_audit_logs.subscription_id]
        FILE_ID[file_access_logs.file_id]
    end
    subgraph Fnd_Core [Fnd: Core Foundation]
        SESS[user_sessions.id]
        ROLE[roles.id]
    end
    subgraph Utils [Utils: Standard Utilities]
        SUB[subscriptions.id]
        FILE[files.id]
    end
    AUTH_SESS --> SESS
    AUTHZ_ROLE --> ROLE
    BILL_SUB --> SUB
    FILE_ID --> FILE

```

## Section: State Snapshots, Approvals & Recovery

### `Entity Versioning & Point-in-Time Restore V1`

```mermaid
erDiagram
    entity_versions ||--o{ restore_histories : "restored_via"
    approval_history_decision_types ||--o{ approval_histories : "decides"
    approval_history_decision_types ||--o{ restore_histories : "authorizes"
    approval_histories ||--o| restore_histories : "gates"

    entity_versions {
        uuid id PK
        uuid organization_id FK
        string entity_type
        uuid entity_id
        int version_number
        jsonb snapshot_data
        string checksum
        uuid created_by FK
        timestamp created_at
    }

    approval_histories {
        uuid id PK
        uuid organization_id FK
        string entity_type
        uuid entity_id
        int decision_type_id FK
        uuid requested_by FK
        uuid reviewed_by FK
        text comments
        timestamp decided_at
    }

    restore_histories {
        uuid id PK
        uuid entity_version_id FK
        uuid approval_history_id FK
        int decision_type_id FK
        uuid restored_by FK
        string restore_reason
        timestamp restored_at
    }

    approval_history_decision_types {
        int id PK
        string code
    }

```

## Section: Enterprise Retention, Archival & Tamper Protection

### `Retention Policies & Cold Storage Archival V1`

```mermaid
erDiagram
    audit_retention_policies ||--o{ audit_archives : "governs"
    audit_export_formats ||--o{ audit_exports : "formats"
    audit_export_statuses ||--o{ audit_exports : "tracks"

    audit_retention_policies {
        uuid id PK
        uuid organization_id FK
        string target_table
        int hot_retention_days
        int cold_archive_days
        boolean legal_hold_active
        timestamp updated_at
    }

    audit_archives {
        uuid id PK
        uuid retention_policy_id FK
        timestamp range_start
        timestamp range_end
        bigint record_count
        string storage_uri
        string archive_checksum
        timestamp archived_at
    }

    audit_exports {
        uuid id PK
        uuid organization_id FK
        uuid requested_by FK
        int format_id FK
        int status_id FK
        jsonb filter_criteria
        string download_url
        timestamp expires_at
        timestamp created_at
    }

    audit_export_formats {
        int id PK
        string code
    }

    audit_export_statuses {
        int id PK
        string code
    }

```

### `Cryptographic Hash Chaining & Tamper Verification V2`

```mermaid
erDiagram
    audit_logs ||--|| audit_integrities : "sealed_by"
    audit_integrity_algorithm_types ||--o{ audit_integrities : "hashes_with"
    audit_integrities ||--o{ audit_integrity_verifications : "audited_by"

    audit_logs {
        uuid id PK
        timestamp created_at
    }

    audit_integrities {
        uuid id PK
        uuid audit_log_id FK
        int algorithm_type_id FK
        bigint sequence_number
        string previous_hash
        string current_hash
        string external_anchor_tx
        timestamp sealed_at
    }

    audit_integrity_verifications {
        uuid id PK
        uuid audit_integrity_id FK
        uuid verified_by FK
        boolean is_valid
        string failure_details
        timestamp verified_at
    }

    audit_integrity_algorithm_types {
        int id PK
        string code
    }

```

## Section: Table Classification Summary

### `Base/Entity Tables V1`

```mermaid
flowchart TD
    subgraph Base_Entity_Tables [Base & Entity Tables]
        direction TB
        subgraph Core_Logs [Core & Field Diffs]
            audit_logs
            audit_changes
            entity_histories
            entity_versions
            user_activities
            approval_histories
            restore_histories
        end
        subgraph Domain_Logs [Domain & Security Trails]
            security_events
            engine_decision_events
            authorization_change_audit_logs
            auth_audit_logs
            session_activity_logs
            organization_audit_logs
            billing_audit_logs
            taxonomy_audit_logs
            file_access_logs
            setting_history
            configuration_exports
            configuration_imports
            data_access_logs
            data_access_fields
        end
        subgraph Enterprise_Gov [Governance & Tamper Protection]
            audit_retention_policies
            audit_archives
            audit_exports
            audit_integrities
            audit_integrity_verifications
        end
    end

```

### `Lookup Tables V1`

```mermaid
flowchart TD
    subgraph Lookup_Tables [Lookup & Reference Tables]
        direction TB
        subgraph Core_Lookups [Core & Activity Lookups]
            audit_log_modules
            audit_entity_types
            audit_log_actions
            audit_log_statuses
            audit_change_data_types
            entity_history_events
            user_activity_types
            approval_history_decision_types
        end
        subgraph Security_Gov_Lookups [Security, Access & Governance Lookups]
            security_event_types
            security_event_severities
            security_event_statuses
            data_access_reasons
            audit_export_formats
            audit_export_statuses
            audit_integrity_algorithm_types
        end
    end

```

### `Junction Tables V1`

```mermaid
flowchart TD
    subgraph Junction_Tables [Junction Tables]
        audit_retention_policy_entities
    end

```

## Section: Final

Complete Enterprise Authentication ERD

### `Final V1`

```mermaid
erDiagram
    %% Core Audit & Field Diffs
    audit_log_modules ||--o{ audit_logs : "categorizes"
    audit_entity_types ||--o{ audit_logs : "targets"
    audit_log_actions ||--o{ audit_logs : "defines"
    audit_log_statuses ||--o{ audit_logs : "tracks"
    audit_logs ||--o{ audit_changes : "captures"
    audit_change_data_types ||--o{ audit_changes : "types"

    %% Entity Timeline & User Activity
    entity_history_events ||--o{ entity_histories : "classifies"
    user_activity_types ||--o{ user_activities : "categorizes"

    %% Snapshots, Approvals & Restores
    entity_versions ||--o{ restore_histories : "restored_via"
    approval_history_decision_types ||--o{ approval_histories : "decides"
    approval_history_decision_types ||--o{ restore_histories : "authorizes"
    approval_histories ||--o| restore_histories : "gates"

    %% PII / Read Access Auditing
    data_access_reasons ||--o{ data_access_logs : "justifies"
    data_access_logs ||--o{ data_access_fields : "exposes"

    %% Security & Compliance Trails
    security_event_types ||--o{ security_events : "classifies"
    security_event_severities ||--o{ security_events : "rates"
    security_event_statuses ||--o{ security_events : "tracks"

    %% Retention, Archival & Exports
    audit_retention_policies ||--o{ audit_archives : "governs"
    audit_retention_policies ||--o{ audit_retention_policy_entities : "applies_to"
    audit_entity_types ||--o{ audit_retention_policy_entities : "scoped_by"
    audit_export_formats ||--o{ audit_exports : "formats"
    audit_export_statuses ||--o{ audit_exports : "tracks"

    %% Tamper Protection
    audit_logs ||--|| audit_integrities : "sealed_by"
    audit_integrity_algorithm_types ||--o{ audit_integrities : "hashes_with"
    audit_integrities ||--o{ audit_integrity_verifications : "verified_by"

    audit_logs {
        uuid id PK
        uuid organization_id FK
        uuid actor_id FK
        uuid impersonator_id FK
        int module_id FK
        int entity_type_id FK
        int action_id FK
        int status_id FK
        uuid entity_id
        string correlation_id
        string ip_address
        jsonb metadata
        timestamp created_at
    }

    audit_changes {
        uuid id PK
        uuid audit_log_id FK
        int data_type_id FK
        string field_name
        text old_value
        text new_value
        boolean is_sensitive
    }

    entity_histories {
        uuid id PK
        uuid organization_id FK
        int event_id FK
        string entity_type
        uuid entity_id
        uuid actor_id FK
        jsonb summary
        timestamp created_at
    }

    user_activities {
        uuid id PK
        uuid organization_id FK
        uuid user_id FK
        int activity_type_id FK
        jsonb context
        timestamp occurred_at
    }

    entity_versions {
        uuid id PK
        uuid organization_id FK
        string entity_type
        uuid entity_id
        int version_number
        jsonb snapshot_data
        string checksum
        uuid created_by FK
        timestamp created_at
    }

    approval_histories {
        uuid id PK
        uuid organization_id FK
        string entity_type
        uuid entity_id
        int decision_type_id FK
        uuid requested_by FK
        uuid reviewed_by FK
        text comments
        timestamp decided_at
    }

    restore_histories {
        uuid id PK
        uuid entity_version_id FK
        uuid approval_history_id FK
        int decision_type_id FK
        uuid restored_by FK
        string restore_reason
        timestamp restored_at
    }

    data_access_logs {
        uuid id PK
        uuid organization_id FK
        uuid actor_id FK
        int reason_id FK
        string entity_type
        uuid entity_id
        string access_channel
        timestamp accessed_at
    }

    data_access_fields {
        uuid id PK
        uuid data_access_log_id FK
        string field_name
        string classification_level
    }

    security_events {
        uuid id PK
        uuid organization_id FK
        uuid actor_id FK
        int type_id FK
        int severity_id FK
        int status_id FK
        string ip_address
        jsonb context
        timestamp occurred_at
    }

    engine_decision_events {
        uuid id PK
        uuid organization_id FK
        uuid actor_id FK
        string resource
        string action
        string decision
        jsonb evaluated_policies
        timestamp created_at
    }

    authorization_change_audit_logs {
        uuid id PK
        uuid organization_id FK
        uuid actor_id FK
        uuid target_user_id FK
        uuid role_id FK
        string change_type
        jsonb policy_diff
        timestamp created_at
    }

    auth_audit_logs {
        uuid id PK
        uuid user_id FK
        uuid session_id FK
        string event_type
        string auth_method
        boolean is_success
        timestamp created_at
    }

    session_activity_logs {
        uuid id PK
        uuid session_id FK
        string activity_type
        string ip_address
        timestamp created_at
    }

    organization_audit_logs {
        uuid id PK
        uuid organization_id FK
        uuid actor_id FK
        string event_type
        jsonb changes
        timestamp created_at
    }

    billing_audit_logs {
        uuid id PK
        uuid organization_id FK
        uuid subscription_id FK
        uuid actor_id FK
        string event_type
        decimal amount_delta
        timestamp created_at
    }

    taxonomy_audit_logs {
        uuid id PK
        uuid organization_id FK
        uuid actor_id FK
        uuid source_term_id FK
        uuid target_term_id FK
        string operation_type
        timestamp created_at
    }

    file_access_logs {
        uuid id PK
        uuid file_id FK
        uuid actor_id FK
        string action_type
        string ip_address
        timestamp created_at
    }

    setting_history {
        uuid id PK
        uuid organization_id FK
        uuid actor_id FK
        string setting_key
        text old_value
        text new_value
        timestamp created_at
    }

    configuration_exports {
        uuid id PK
        uuid organization_id FK
        uuid exported_by FK
        string checksum
        timestamp created_at
    }

    configuration_imports {
        uuid id PK
        uuid organization_id FK
        uuid imported_by FK
        string status
        timestamp created_at
    }

    audit_retention_policies {
        uuid id PK
        uuid organization_id FK
        int hot_retention_days
        int cold_archive_days
        boolean legal_hold_active
        timestamp updated_at
    }

    audit_retention_policy_entities {
        uuid retention_policy_id PK, FK
        int entity_type_id PK, FK
    }

    audit_archives {
        uuid id PK
        uuid retention_policy_id FK
        timestamp range_start
        timestamp range_end
        bigint record_count
        string storage_uri
        timestamp archived_at
    }

    audit_exports {
        uuid id PK
        uuid organization_id FK
        uuid requested_by FK
        int format_id FK
        int status_id FK
        string download_url
        timestamp created_at
    }

    audit_integrities {
        uuid id PK
        uuid audit_log_id FK
        int algorithm_type_id FK
        bigint sequence_number
        string previous_hash
        string current_hash
        timestamp sealed_at
    }

    audit_integrity_verifications {
        uuid id PK
        uuid audit_integrity_id FK
        uuid verified_by FK
        boolean is_valid
        timestamp verified_at
    }

    audit_log_modules {
        int id PK
        string code
    }
    audit_entity_types {
        int id PK
        string code
    }
    audit_log_actions {
        int id PK
        string code
    }
    audit_log_statuses {
        int id PK
        string code
    }
    audit_change_data_types {
        int id PK
        string code
    }
    entity_history_events {
        int id PK
        string code
    }
    user_activity_types {
        int id PK
        string code
    }
    approval_history_decision_types {
        int id PK
        string code
    }
    data_access_reasons {
        int id PK
        string code
    }
    security_event_types {
        int id PK
        string code
    }
    security_event_severities {
        int id PK
        string code
    }
    security_event_statuses {
        int id PK
        string code
    }
    audit_export_formats {
        int id PK
        string code
    }
    audit_export_statuses {
        int id PK
        string code
    }
    audit_integrity_algorithm_types {
        int id PK
        string code
    }

```

```mermaid
flowchart TD
    subgraph Ops_Audit [Ops: Audit]
        A_ORG[organization_id]
        A_USR[actor_id / user_id / reviewed_by]
        A_SESS[session_id]
        A_ROLE[role_id]
        A_SUB[subscription_id]
        A_FILE[file_id]
        A_TAX[source_term_id / target_term_id]
    end

    subgraph Fnd_Core [Fnd: Core Foundation]
        F_ORG[organizations.id]
        F_USR[users.id]
        F_SESS[user_sessions.id]
        F_ROLE[roles.id]
    end

    subgraph Utils [Utils: Standard Utilities]
        U_SUB[subscriptions.id]
        U_FILE[files.id]
        U_TAX[taxonomy_terms.id]
    end

    A_ORG --> F_ORG
    A_USR --> F_USR
    A_SESS --> F_SESS
    A_ROLE --> F_ROLE
    A_SUB --> U_SUB
    A_FILE --> U_FILE
    A_TAX --> U_TAX

```
