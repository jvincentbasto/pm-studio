# Configuration

## Section: System Reference Lookups

### `System Reference Lookups V1`

```mermaid
erDiagram
  system_data_statuses {
    uuid id PK
    varchar code UK
    varchar name
  }
  system_data_types {
    uuid id PK
    varchar code UK
    varchar validation_regex
  }
  system_data_effects {
    uuid id PK
    varchar code UK
    varchar description
  }
  system_operators {
    uuid id PK
    varchar symbol UK
    varchar name
  }

```

## Section: Global Settings & Categories

### `Global Settings V1`

Basic Flat Key-Value

```mermaid
erDiagram
  settings {
    uuid id PK
    varchar key UK
    text value
    uuid data_type_id FK
    timestamp updated_at
  }

```

### `Global Settings V2`

Categorized & Override-Controlled

```mermaid
erDiagram
  configuration_categories ||--o{ configuration_categories : parent
  configuration_categories ||--o{ settings : categorizes
  configuration_categories {
    uuid id PK
    uuid parent_id FK
    varchar slug UK
    varchar name
    int sort_order
  }
  settings {
    uuid id PK
    uuid category_id FK
    uuid data_type_id FK
    uuid status_id FK
    varchar key UK
    text default_value
    boolean is_overridable
    boolean is_sensitive
  }

```

### `Global Settings V3`

Validation Constraints & UI Metadata

```mermaid
erDiagram
  configuration_categories ||--o{ configuration_categories : parent
  configuration_categories ||--o{ settings : categorizes
  system_data_types ||--o{ settings : enforces
  system_data_statuses ||--o{ settings : tracks
  configuration_categories {
    uuid id PK
    uuid parent_id FK
    varchar slug UK
    varchar name
    int sort_order
  }
  settings {
    uuid id PK
    uuid category_id FK
    uuid data_type_id FK
    uuid status_id FK
    varchar key UK
    text default_value
    jsonb validation_rules
    jsonb ui_metadata
    boolean is_overridable
    boolean is_sensitive
    boolean requires_restart
  }

```

## Section: Environment Overrides

### `Environment Overrides V1`

Multi-Environment Support

```mermaid
erDiagram
  environments ||--o{ environment_settings : scopes
  settings ||--o{ environment_settings : overridden_by
  environments {
    uuid id PK
    varchar code UK
    varchar name
    int priority_order
  }
  environment_settings {
    uuid id PK
    uuid environment_id FK
    uuid setting_id FK
    text value
    timestamp updated_at
  }

```

## Section: Organization/Tenant & User Overrides

### `Organization/Tenant Settings V1`

Multi-Tenant Overrides

```mermaid
erDiagram
  settings ||--o{ organization_settings : customized_by
  environments ||--o{ organization_settings : scoped_to
  organization_settings {
    uuid id PK
    uuid organization_id FK
    uuid environment_id FK
    uuid setting_id FK
    text value
    boolean is_locked_for_users
  }

```

```mermaid
flowchart TD
  subgraph Configuration ["Utils: Configuration"]
    ORG_SET["organization_settings.organization_id"]
  end
  subgraph Foundation ["Fnd: Core Foundation"]
    ORGS["organizations.id"]
  end
  ORG_SET --> ORGS

```

### `User Preferences V2`

Individual Overrides & Cross-Domain Links

```mermaid
erDiagram
  settings ||--o{ user_preferences : personalized_by
  environments ||--o{ user_preferences : scoped_to
  user_preferences {
    uuid id PK
    uuid user_id FK
    uuid organization_id FK
    uuid environment_id FK
    uuid setting_id FK
    text value
    timestamp updated_at
  }

```

```mermaid
flowchart TD
  subgraph Configuration ["Utils: Configuration"]
    ORG_SET["organization_settings.organization_id"]
    USER_PREF_U["user_preferences.user_id"]
    USER_PREF_O["user_preferences.organization_id"]
  end
  subgraph Foundation ["Fnd: Core Foundation"]
    ORGS["organizations.id"]
    USERS["users.id"]
  end
  ORG_SET --> ORGS
  USER_PREF_U --> USERS
  USER_PREF_O --> ORGS

```

## Section: Feature Flags

### `Feature Flags V1`

Basic Boolean Toggles

```mermaid
erDiagram
  features {
    uuid id PK
    varchar key UK
    varchar name
    boolean is_enabled_globally
  }

```

### `Feature Flags V2`

Targeted Assignments & Percentage Rollouts

```mermaid
erDiagram
  features ||--o{ feature_assignments : targeted_via
  system_data_statuses ||--o{ features : status
  features {
    uuid id PK
    uuid status_id FK
    varchar key UK
    varchar name
    varchar salt_key
    int rollout_percentage
  }
  feature_assignments {
    uuid id PK
    uuid feature_id FK
    varchar target_type
    uuid target_id
    boolean is_enabled
  }

```

### `Feature Flags V3`

Enterprise Rules, Multi-Variate Payloads & Direct Overrides

```mermaid
erDiagram
  features ||--o{ feature_variants : defines
  features ||--o{ feature_rules : evaluated_by
  features ||--o{ feature_assignments : overridden_by
  feature_variants ||--o{ feature_rules : serves
  feature_variants ||--o{ feature_assignments : assigns
  system_operators ||--o{ feature_rules : compares_with
  system_data_effects ||--o{ feature_rules : resolves
  system_data_statuses ||--o{ features : lifecycle
  features {
    uuid id PK
    uuid status_id FK
    uuid default_variant_id FK
    varchar key UK
    varchar name
    varchar salt_key
  }
  feature_variants {
    uuid id PK
    uuid feature_id FK
    varchar variant_key
    jsonb payload
    int weight
  }
  feature_rules {
    uuid id PK
    uuid feature_id FK
    uuid variant_id FK
    uuid operator_id FK
    uuid effect_id FK
    varchar condition_group
    varchar attribute_key
    jsonb comparison_values
    int priority
  }
  feature_assignments {
    uuid id PK
    uuid feature_id FK
    uuid variant_id FK
    varchar target_type
    uuid target_id
  }

```

## Section: Dynamic Configuration Schema

### `Dynamic Configuration Schema V1`

Structured JSON Validation

```mermaid
erDiagram
  configuration_schemas ||--o{ configuration_values : validates
  configuration_schemas {
    uuid id PK
    varchar namespace UK
    int schema_version
    jsonb json_schema
  }
  configuration_values {
    uuid id PK
    uuid schema_id FK
    varchar scope_type
    uuid scope_id
    jsonb structured_value
  }

```

## Section: Secret Management

### `Secret Management V1`

Encrypted Key-Value Vault

```mermaid
erDiagram
  environments ||--o{ secrets : scopes
  secrets {
    uuid id PK
    uuid environment_id FK
    uuid organization_id FK
    varchar key
    bytea encrypted_value
    varchar kms_key_id
  }

```

```mermaid
flowchart TD
  subgraph Configuration ["Utils: Configuration"]
    SEC_ORG["secrets.organization_id"]
  end
  subgraph Foundation ["Fnd: Core Foundation"]
    ORGS["organizations.id"]
  end
  SEC_ORG --> ORGS

```

### `Secret Management V2`

Enterprise Secret Rotation

```mermaid
erDiagram
  environments ||--o{ secrets : scopes
  secrets ||--o{ secret_versions : rotates
  system_data_statuses ||--o{ secret_versions : state
  secrets {
    uuid id PK
    uuid environment_id FK
    uuid organization_id FK
    varchar key
    uuid active_version_id FK
    int rotation_interval_days
  }
  secret_versions {
    uuid id PK
    uuid secret_id FK
    uuid status_id FK
    int version_number
    bytea encrypted_value
    varchar kms_key_id
    timestamp expires_at
  }

```

### `Secret Management V3`

Zero-Downtime Rotation & Secret Access Logs

```mermaid
erDiagram
  environments ||--o{ secrets : scopes
  secrets ||--o{ secret_versions : rotates
  secrets ||--o{ secret_access_logs : audited_by
  secret_versions ||--o{ secret_access_logs : accessed_version
  system_data_statuses ||--o{ secret_versions : state
  secrets {
    uuid id PK
    uuid environment_id FK
    uuid organization_id FK
    varchar key
    uuid active_version_id FK
    int rotation_interval_days
  }
  secret_versions {
    uuid id PK
    uuid secret_id FK
    uuid status_id FK
    int version_number
    bytea encrypted_value
    varchar kms_key_id
    timestamp expires_at
  }
  secret_access_logs {
    uuid id PK
    uuid secret_id FK
    uuid secret_version_id FK
    uuid accessed_by FK
    varchar service_principal
    varchar access_type
    timestamp accessed_at
  }

```

```mermaid
flowchart TD
  subgraph Configuration ["Utils: Configuration"]
    SEC_ORG["secrets.organization_id"]
    SEC_LOG["secret_access_logs.accessed_by"]
  end
  subgraph Foundation ["Fnd: Core Foundation"]
    ORGS["organizations.id"]
    USERS["users.id"]
  end
  SEC_ORG --> ORGS
  SEC_LOG --> USERS

```

## Section: Configuration Templates & Snapshots

### `Configuration Versioning V1`

Reusable Tenant Blueprints

```mermaid
erDiagram
  configuration_templates ||--o{ configuration_template_items : contains
  settings ||--o{ configuration_template_items : preset_in
  configuration_templates {
    uuid id PK
    varchar code UK
    varchar name
    int version
    boolean is_default_for_new_orgs
  }
  configuration_template_items {
    uuid id PK
    uuid template_id FK
    uuid setting_id FK
    text preset_value
  }

```

### `Configuration Versioning V2`

Point-in-Time Snapshots & Rollbacks

```mermaid
erDiagram
  environments ||--o{ configuration_versions : scopes
  configuration_versions ||--o{ configuration_versions : parent_version
  configuration_versions ||--o{ configuration_version_items : snapshots
  configuration_versions {
    uuid id PK
    uuid parent_version_id FK
    uuid environment_id FK
    uuid organization_id FK
    varchar version_tag
    text change_reason
    uuid published_by FK
    timestamp published_at
  }
  configuration_version_items {
    uuid id PK
    uuid version_id FK
    varchar setting_key
    text resolved_value
  }

```

```mermaid
flowchart TD
  subgraph Configuration ["Utils: Configuration"]
    VER_ORG["configuration_versions.organization_id"]
    VER_PUB["configuration_versions.published_by"]
  end
  subgraph Foundation ["Fnd: Core Foundation"]
    ORGS["organizations.id"]
    USERS["users.id"]
  end
  VER_ORG --> ORGS
  VER_PUB --> USERS

```

## Section: Configuration Change Governance

### `Configuration Change Requests V1`

Maker-Checker Approval Workflow

```mermaid
erDiagram
  environments ||--o{ configuration_change_requests : scopes
  configuration_change_requests ||--o{ configuration_change_items : proposes
  system_data_statuses ||--o{ configuration_change_requests : approval_state
  configuration_change_requests {
    uuid id PK
    uuid environment_id FK
    uuid organization_id FK
    uuid status_id FK
    uuid requested_by FK
    uuid approved_by FK
    text justification
    timestamp scheduled_for
    timestamp created_at
  }
  configuration_change_items {
    uuid id PK
    uuid change_request_id FK
    varchar target_table
    uuid target_record_id
    text previous_value
    text proposed_value
  }

```

```mermaid
flowchart TD
  subgraph Configuration ["Utils: Configuration"]
    CR_ORG["configuration_change_requests.organization_id"]
    REQ_BY["configuration_change_requests.requested_by"]
    APP_BY["configuration_change_requests.approved_by"]
  end
  subgraph Foundation ["Fnd: Core Foundation"]
    ORGS["organizations.id"]
    USERS["users.id"]
  end
  CR_ORG --> ORGS
  REQ_BY --> USERS
  APP_BY --> USERS

```

## Section: Runtime Propagation & Cache

### `Runtime Configuration Cache V1`

Distributed Edge Cache

```mermaid
erDiagram
  environments ||--o{ configuration_cache : caches
  configuration_cache {
    varchar cache_key PK
    uuid organization_id FK
    uuid environment_id FK
    jsonb resolved_payload
    varchar etag
    timestamp expires_at
  }
  configuration_subscriptions {
    uuid id PK
    varchar service_name
    varchar webhook_url
    varchar secret_token
    boolean is_active
  }

```

### `Runtime Configuration Cache V2`

Webhook Delivery & Outbox Tracking

```mermaid
erDiagram
  environments ||--o{ configuration_cache : caches
  configuration_subscriptions ||--o{ configuration_webhook_deliveries : dispatches
  system_data_statuses ||--o{ configuration_webhook_deliveries : delivery_state
  configuration_cache {
    varchar cache_key PK
    uuid organization_id FK
    uuid environment_id FK
    jsonb resolved_payload
    varchar etag
    timestamp expires_at
  }
  configuration_subscriptions {
    uuid id PK
    varchar service_name
    varchar webhook_url
    varchar secret_token
    boolean is_active
  }
  configuration_webhook_deliveries {
    uuid id PK
    uuid subscription_id FK
    uuid status_id FK
    varchar payload_hash
    int http_status_code
    int attempt_count
    timestamp next_retry_at
    timestamp delivered_at
  }

```

## Section: Table Classification Summary

### `Base/Entity Tables V1`

```mermaid
flowchart TD
  subgraph Base_Entity ["Base / Entity Tables"]
    configuration_categories
    settings
    environments
    features
    feature_variants
    feature_rules
    configuration_schemas
    configuration_values
    secrets
    secret_versions
    secret_access_logs
    configuration_templates
    configuration_versions
    configuration_change_requests
    configuration_cache
    configuration_subscriptions
    configuration_webhook_deliveries
  end
```

### `Lookup Tables V1`

```mermaid
flowchart TD
  subgraph Lookup ["Lookup Tables"]
    system_data_statuses
    system_data_types
    system_data_effects
    system_operators
  end
```

### `Junction Tables V1`

```mermaid
flowchart TD
  subgraph Junction ["Junction / Override Tables"]
    environment_settings
    organization_settings
    user_preferences
    feature_assignments
    configuration_template_items
    configuration_version_items
    configuration_change_items
  end
```

## Section: Final

Complete Enterprise Configuration ERD

### `Final V1`

```mermaid
erDiagram
  system_data_statuses ||--o{ settings : status
  system_data_statuses ||--o{ features : status
  system_data_statuses ||--o{ secret_versions : state
  system_data_statuses ||--o{ configuration_change_requests : approval_state
  system_data_statuses ||--o{ configuration_webhook_deliveries : delivery_state
  system_data_types ||--o{ settings : validates
  system_data_effects ||--o{ feature_rules : resolves
  system_operators ||--o{ feature_rules : evaluates

  configuration_categories ||--o{ configuration_categories : parent
  configuration_categories ||--o{ settings : groups

  settings ||--o{ environment_settings : env_override
  settings ||--o{ organization_settings : org_override
  settings ||--o{ user_preferences : user_override
  settings ||--o{ configuration_template_items : templated

  environments ||--o{ environment_settings : scopes
  environments ||--o{ organization_settings : scopes
  environments ||--o{ user_preferences : scopes
  environments ||--o{ secrets : scopes
  environments ||--o{ configuration_versions : snapshots
  environments ||--o{ configuration_change_requests : scopes
  environments ||--o{ configuration_cache : caches

  features ||--o{ feature_assignments : assigns
  features ||--o{ feature_variants : defines
  features ||--o{ feature_rules : evaluates
  feature_variants ||--o{ feature_rules : targets
  feature_variants ||--o{ feature_assignments : assigns

  configuration_schemas ||--o{ configuration_values : validates

  secrets ||--o{ secret_versions : versions
  secrets ||--o{ secret_access_logs : audited_by
  secret_versions ||--o{ secret_access_logs : accessed_version

  configuration_templates ||--o{ configuration_template_items : includes
  configuration_versions ||--o{ configuration_versions : parent_version
  configuration_versions ||--o{ configuration_version_items : archives
  configuration_change_requests ||--o{ configuration_change_items : proposes
  configuration_subscriptions ||--o{ configuration_webhook_deliveries : dispatches

  system_data_statuses { uuid id PK }
  system_data_types { uuid id PK }
  system_data_effects { uuid id PK }
  system_operators { uuid id PK }
  configuration_categories { uuid id PK }
  settings { uuid id PK }
  environments { uuid id PK }
  environment_settings { uuid id PK }
  organization_settings { uuid id PK }
  user_preferences { uuid id PK }
  features { uuid id PK }
  feature_assignments { uuid id PK }
  feature_variants { uuid id PK }
  feature_rules { uuid id PK }
  configuration_schemas { uuid id PK }
  configuration_values { uuid id PK }
  secrets { uuid id PK }
  secret_versions { uuid id PK }
  secret_access_logs { uuid id PK }
  configuration_templates { uuid id PK }
  configuration_template_items { uuid id PK }
  configuration_versions { uuid id PK }
  configuration_version_items { uuid id PK }
  configuration_change_requests { uuid id PK }
  configuration_change_items { uuid id PK }
  configuration_cache { varchar cache_key PK }
  configuration_subscriptions { uuid id PK }
  configuration_webhook_deliveries { uuid id PK }

```

```mermaid
flowchart TD
  subgraph Configuration ["Utils: Configuration"]
    ORG_SET["organization_settings.organization_id"]
    USER_PREF_U["user_preferences.user_id"]
    USER_PREF_O["user_preferences.organization_id"]
    SEC_ORG["secrets.organization_id"]
    SEC_LOG["secret_access_logs.accessed_by"]
    VER_ORG["configuration_versions.organization_id"]
    VER_PUB["configuration_versions.published_by"]
    CR_ORG["configuration_change_requests.organization_id"]
    REQ_BY["configuration_change_requests.requested_by"]
    APP_BY["configuration_change_requests.approved_by"]
    CACHE_ORG["configuration_cache.organization_id"]
  end
  subgraph Foundation ["Fnd: Core Foundation"]
    ORGS["organizations.id"]
    USERS["users.id"]
  end
  ORG_SET --> ORGS
  USER_PREF_O --> ORGS
  SEC_ORG --> ORGS
  VER_ORG --> ORGS
  CR_ORG --> ORGS
  CACHE_ORG --> ORGS
  USER_PREF_U --> USERS
  SEC_LOG --> USERS
  VER_PUB --> USERS
  REQ_BY --> USERS
  APP_BY --> USERS

```
