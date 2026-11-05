# Data Governance

## Section: Data Catalog & Classification

### `Data Assets & Sensitivity Labels V1`

```mermaid
erDiagram
    data_classifications ||--o{ data_assets : "classifies"
    data_assets ||--o{ data_asset_fields : "exposes columns"
    data_classifications ||--o{ data_asset_fields : "tags field sensitivity"

    data_classifications {
        uuid id PK
        uuid organization_id FK "Nullable for system-standard classifications"
        varchar code UK "public, internal, confidential, pii, phi, pci"
        varchar name
        integer sensitivity_level "1=Public to 5=Restricted"
        boolean requires_encryption
        boolean requires_masking
        text description
        timestamp created_at
    }

    data_assets {
        uuid id PK
        uuid organization_id FK
        varchar domain_name "Foundation, Billing, Localization, Monitoring"
        varchar table_name "users, invoices, files"
        varchar display_name
        uuid data_classification_id FK
        uuid steward_user_id FK "Data owner/steward"
        text description
        boolean is_active
        timestamp created_at
        timestamp updated_at
    }

    data_asset_fields {
        uuid id PK
        uuid data_asset_id FK
        uuid data_classification_id FK
        varchar column_name "email, ssn, tax_id, ip_address"
        varchar data_type "varchar, uuid, jsonb"
        boolean is_pii
        boolean is_encrypted
        varchar masking_strategy "none, partial, hash, redact, tokenize"
        text description
    }

```

```mermaid
flowchart TD
    subgraph DataGovernance [Ext: Data-Governance]
        DC_O[data_classifications.organization_id]
        DA_O[data_assets.organization_id]
        DA_U[data_assets.steward_user_id]
    end

    subgraph Foundation [Fnd: Core Foundation]
        ORG[organizations.id]
        USR[users.id]
    end

    DC_O -->|FK -> PK| ORG
    DA_O -->|FK -> PK| ORG
    DA_U -->|FK -> PK| USR

```

## Section: Privacy & Consent Management

### `Consent Purposes & User Consents V1`

```mermaid
erDiagram
    consent_purposes ||--o{ user_consents : "recorded under"

    consent_purposes {
        uuid id PK
        uuid organization_id FK
        varchar code UK "terms_of_service, marketing_email, analytics_tracking"
        varchar title
        varchar legal_basis "consent, contract, legal_obligation, legitimate_interest"
        varchar policy_version "v1.0, v2.1"
        text policy_text
        boolean is_required
        boolean is_active
        timestamp effective_from
        timestamp created_at
    }

    user_consents {
        uuid id PK
        uuid organization_id FK
        uuid user_id FK
        uuid consent_purpose_id FK
        varchar status "granted, withdrawn, expired"
        varchar collection_method "web_signup, settings_toggle, api, offline_form"
        varchar ip_address
        text user_agent
        timestamp granted_at
        timestamp withdrawn_at
        timestamp expires_at
    }

```

```mermaid
flowchart TD
    subgraph DataGovernance [Ext: Data-Governance]
        CP_O[consent_purposes.organization_id]
        UC_O[user_consents.organization_id]
        UC_U[user_consents.user_id]
    end

    subgraph Foundation [Fnd: Core Foundation]
        ORG[organizations.id]
        USR[users.id]
    end

    CP_O -->|FK -> PK| ORG
    UC_O -->|FK -> PK| ORG
    UC_U -->|FK -> PK| USR

```

## Section: Retention & Lifecycle Policies

### `Unified & File Retention Policies V1`

```mermaid
erDiagram
    data_retention_policies ||--o{ file_retention_policies : "specializes for files"
    data_retention_policies ||--o{ retention_executions : "executes purge/archive"

    data_retention_policies {
        uuid id PK
        uuid organization_id FK
        varchar name "7-Year Financial Audit Retention"
        varchar target_domain "Billing, Audit, Files, Monitoring"
        varchar target_entity "invoices, audit_logs, files"
        integer retention_days "30, 365, 2555"
        varchar expiration_action "hard_delete, soft_delete, anonymize, cold_archive"
        jsonb filter_criteria "Optional conditional rule (e.g. status = closed)"
        boolean is_active
        uuid created_by FK
        timestamp created_at
        timestamp updated_at
    }

    file_retention_policies {
        uuid id PK
        uuid organization_id FK
        uuid data_retention_policy_id FK
        varchar file_category "kyc_documents, invoices, temp_exports, avatars"
        varchar mime_type_pattern "application/pdf, image/*"
        integer retention_days
        varchar expiration_action "delete_storage, move_glacier, redact_metadata"
        boolean auto_purge_versions
        boolean is_active
        timestamp created_at
        timestamp updated_at
    }

    retention_executions {
        uuid id PK
        uuid data_retention_policy_id FK
        varchar status "running, completed, partial_failed, failed"
        integer records_evaluated
        integer records_affected
        text error_summary
        timestamp started_at
        timestamp completed_at
    }

```

```mermaid
flowchart TD
    subgraph DataGovernance [Ext: Data-Governance]
        DRP_O[data_retention_policies.organization_id]
        DRP_U[data_retention_policies.created_by]
        FRP_O[file_retention_policies.organization_id]
    end

    subgraph Foundation [Fnd: Core Foundation]
        ORG[organizations.id]
        USR[users.id]
    end

    DRP_O -->|FK -> PK| ORG
    DRP_U -->|FK -> PK| USR
    FRP_O -->|FK -> PK| ORG

```

## Section: Legal Holds

### `Litigation & Compliance Holds V1`

```mermaid
erDiagram
    legal_holds ||--o{ legal_hold_targets : "freezes"

    legal_holds {
        uuid id PK
        uuid organization_id FK
        varchar case_number UK "LH-2026-004"
        varchar title "Regulatory Audit Q4"
        text reason
        varchar status "active, released"
        uuid custodian_user_id FK "Target user under hold (nullable)"
        uuid issued_by FK
        uuid released_by FK
        timestamp issued_at
        timestamp released_at
    }

    legal_hold_targets {
        uuid id PK
        uuid legal_hold_id FK
        varchar target_type "user, organization, file, entity_record"
        uuid target_id "Polymorphic ID protected from retention purge"
        text notes
        timestamp added_at
    }

```

```mermaid
flowchart TD
    subgraph DataGovernance [Ext: Data-Governance]
        LH_O[legal_holds.organization_id]
        LH_C[legal_holds.custodian_user_id]
        LH_I[legal_holds.issued_by]
        LH_R[legal_holds.released_by]
    end

    subgraph Foundation [Fnd: Core Foundation]
        ORG[organizations.id]
        USR[users.id]
    end

    LH_O -->|FK -> PK| ORG
    LH_C -->|FK -> PK| USR
    LH_I -->|FK -> PK| USR
    LH_R -->|FK -> PK| USR

```

## Section: Data Subject Requests (DSAR)

### `GDPR & CCPA Privacy Requests V1`

```mermaid
erDiagram
    data_subject_requests ||--o{ dsar_fulfillment_tasks : "broken into"

    data_subject_requests {
        uuid id PK
        uuid organization_id FK
        uuid subject_user_id FK "Nullable if external requester"
        varchar requester_email
        varchar request_type "access_export, erasure_delete, rectification, portability, restrict_processing"
        varchar regulation "gdpr, ccpa, pdpa, hipaa"
        varchar status "submitted, identity_verified, in_progress, completed, rejected"
        uuid export_file_id FK "Reference to Utils: File Management"
        uuid assigned_to FK
        timestamp due_at "Statutory deadline (e.g. +30 days)"
        timestamp completed_at
        timestamp created_at
    }

    dsar_fulfillment_tasks {
        uuid id PK
        uuid data_subject_request_id FK
        varchar domain_name "Foundation, Billing, Files, Analytics"
        varchar action_taken "exported, anonymized, hard_deleted, skipped_legal_hold"
        varchar status "pending, completed, blocked"
        integer records_processed
        text notes
        timestamp completed_at
    }

```

```mermaid
flowchart TD
    subgraph DataGovernance [Ext: Data-Governance]
        DSAR_O[data_subject_requests.organization_id]
        DSAR_S[data_subject_requests.subject_user_id]
        DSAR_A[data_subject_requests.assigned_to]
        DSAR_F[data_subject_requests.export_file_id]
    end

    subgraph Foundation [Fnd: Core Foundation]
        ORG[organizations.id]
        USR[users.id]
    end

    subgraph Utilities [Utils: Standard Utilities]
        FILE[files.id]
    end

    DSAR_O -->|FK -> PK| ORG
    DSAR_S -->|FK -> PK| USR
    DSAR_A -->|FK -> PK| USR
    DSAR_F -->|FK -> PK| FILE

```

## Section: Governance Approval Workflows

### `Configuration & Policy Change Requests V1`

```mermaid
erDiagram
    configuration_change_requests ||--o{ governance_approval_steps : "reviewed via"

    configuration_change_requests {
        uuid id PK
        uuid organization_id FK
        varchar change_domain "configuration, security_policy, retention_policy, data_export"
        varchar target_entity "configurations, data_retention_policies, roles"
        uuid target_record_id "Reference to target config or policy ID"
        varchar change_type "create, update, delete, bulk_export"
        jsonb current_payload "Before state"
        jsonb proposed_payload "Requested state"
        text justification
        varchar risk_level "low, medium, high, critical"
        varchar status "pending, approved, rejected, applied, cancelled"
        uuid requested_by FK
        timestamp expires_at
        timestamp applied_at
        timestamp created_at
    }

    governance_approval_steps {
        uuid id PK
        uuid configuration_change_request_id FK
        integer step_order "1 = Team Lead, 2 = Security Officer"
        varchar required_role "org_admin, security_officer, dpo"
        uuid reviewer_id FK
        varchar decision "pending, approved, rejected"
        text decision_comment
        timestamp decided_at
    }

```

```mermaid
flowchart TD
    subgraph DataGovernance [Ext: Data-Governance]
        CCR_O[configuration_change_requests.organization_id]
        CCR_U[configuration_change_requests.requested_by]
        GAS_U[governance_approval_steps.reviewer_id]
    end

    subgraph Foundation [Fnd: Core Foundation]
        ORG[organizations.id]
        USR[users.id]
    end

    CCR_O -->|FK -> PK| ORG
    CCR_U -->|FK -> PK| USR
    GAS_U -->|FK -> PK| USR

```

## Section: Access Reviews & Data Lineage

### `Periodic Access Certifications & Lineage V1`

```mermaid
erDiagram
    data_assets ||--o{ data_lineage_edges : "source in"
    data_assets ||--o{ data_lineage_edges : "target in"
    access_review_campaigns ||--o{ access_review_items : "audits"

    data_assets {
        uuid id PK
        varchar table_name
    }

    data_lineage_edges {
        uuid id PK
        uuid source_data_asset_id FK
        uuid target_data_asset_id FK
        varchar transformation_type "etl_sync, webhook_export, analytics_rollup, api_replication"
        varchar pipeline_reference
        boolean is_active
        timestamp updated_at
    }

    access_review_campaigns {
        uuid id PK
        uuid organization_id FK
        varchar name "Q4 Privileged Role & PII Access Review"
        varchar scope_type "all_members, privileged_roles, sensitive_data_assets"
        varchar status "draft, active, completed, overdue"
        uuid owner_id FK
        timestamp due_at
        timestamp completed_at
        timestamp created_at
    }

    access_review_items {
        uuid id PK
        uuid access_review_campaign_id FK
        uuid subject_user_id FK
        varchar entitlement_type "role, permission, api_key, integration_connection"
        uuid entitlement_id
        uuid reviewer_id FK
        varchar decision "pending, certified, revoked"
        text review_notes
        timestamp reviewed_at
    }

```

```mermaid
flowchart TD
    subgraph DataGovernance [Ext: Data-Governance]
        ARC_O[access_review_campaigns.organization_id]
        ARC_U[access_review_campaigns.owner_id]
        ARI_S[access_review_items.subject_user_id]
        ARI_R[access_review_items.reviewer_id]
    end

    subgraph Foundation [Fnd: Core Foundation]
        ORG[organizations.id]
        USR[users.id]
    end

    ARC_O -->|FK -> PK| ORG
    ARC_U -->|FK -> PK| USR
    ARI_S -->|FK -> PK| USR
    ARI_R -->|FK -> PK| USR

```

## Section: Table Classification Summary

### `Base/Entity Tables V1`

```mermaid
flowchart TD
    subgraph Base_Entity_Tables [Base / Entity Tables]
        DA[data_assets]
        DAF[data_asset_fields]
        CP[consent_purposes]
        UC[user_consents]
        DRP[data_retention_policies]
        FRP[file_retention_policies]
        RET_EX[retention_executions]
        LH[legal_holds]
        LHT[legal_hold_targets]
        DSAR[data_subject_requests]
        DSAR_T[dsar_fulfillment_tasks]
        CCR[configuration_change_requests]
        GAS[governance_approval_steps]
        ARC[access_review_campaigns]
        ARI[access_review_items]
    end

```

### `Lookup Tables V1`

```mermaid
flowchart TD
    subgraph Lookup_Tables [Lookup Tables]
        DC[data_classifications]
    end

```

### `Junction Tables V1`

```mermaid
flowchart TD
    subgraph Junction_Tables [Junction / Lineage Tables]
        DLE[data_lineage_edges]
    end

```

## Section: Final

### `Final V1`

```mermaid
erDiagram
    data_classifications ||--o{ data_assets : "classifies"
    data_assets ||--o{ data_asset_fields : "fields"
    data_classifications ||--o{ data_asset_fields : "sensitivity"
    data_assets ||--o{ data_lineage_edges : "source"
    data_assets ||--o{ data_lineage_edges : "target"
    consent_purposes ||--o{ user_consents : "consents"
    data_retention_policies ||--o{ file_retention_policies : "file rules"
    data_retention_policies ||--o{ retention_executions : "executions"
    legal_holds ||--o{ legal_hold_targets : "targets"
    data_subject_requests ||--o{ dsar_fulfillment_tasks : "tasks"
    configuration_change_requests ||--o{ governance_approval_steps : "steps"
    access_review_campaigns ||--o{ access_review_items : "items"

    data_classifications {
        uuid id PK
        uuid organization_id FK
        varchar code UK
        integer sensitivity_level
    }

    data_assets {
        uuid id PK
        uuid organization_id FK
        varchar domain_name
        varchar table_name
        uuid data_classification_id FK
        uuid steward_user_id FK
    }

    data_asset_fields {
        uuid id PK
        uuid data_asset_id FK
        uuid data_classification_id FK
        varchar column_name
        boolean is_pii
        varchar masking_strategy
    }

    data_lineage_edges {
        uuid id PK
        uuid source_data_asset_id FK
        uuid target_data_asset_id FK
        varchar transformation_type
    }

    consent_purposes {
        uuid id PK
        uuid organization_id FK
        varchar code UK
        varchar legal_basis
        varchar policy_version
    }

    user_consents {
        uuid id PK
        uuid organization_id FK
        uuid user_id FK
        uuid consent_purpose_id FK
        varchar status
    }

    data_retention_policies {
        uuid id PK
        uuid organization_id FK
        varchar target_domain
        varchar target_entity
        integer retention_days
        varchar expiration_action
        uuid created_by FK
    }

    file_retention_policies {
        uuid id PK
        uuid organization_id FK
        uuid data_retention_policy_id FK
        varchar file_category
        integer retention_days
    }

    retention_executions {
        uuid id PK
        uuid data_retention_policy_id FK
        varchar status
        integer records_affected
    }

    legal_holds {
        uuid id PK
        uuid organization_id FK
        varchar case_number UK
        varchar status
        uuid custodian_user_id FK
        uuid issued_by FK
        uuid released_by FK
    }

    legal_hold_targets {
        uuid id PK
        uuid legal_hold_id FK
        varchar target_type
        uuid target_id
    }

    data_subject_requests {
        uuid id PK
        uuid organization_id FK
        uuid subject_user_id FK
        varchar request_type
        varchar status
        uuid export_file_id FK
        uuid assigned_to FK
    }

    dsar_fulfillment_tasks {
        uuid id PK
        uuid data_subject_request_id FK
        varchar domain_name
        varchar status
    }

    configuration_change_requests {
        uuid id PK
        uuid organization_id FK
        varchar change_domain
        varchar target_entity
        uuid target_record_id
        varchar status
        uuid requested_by FK
    }

    governance_approval_steps {
        uuid id PK
        uuid configuration_change_request_id FK
        integer step_order
        uuid reviewer_id FK
        varchar decision
    }

    access_review_campaigns {
        uuid id PK
        uuid organization_id FK
        varchar scope_type
        varchar status
        uuid owner_id FK
    }

    access_review_items {
        uuid id PK
        uuid access_review_campaign_id FK
        uuid subject_user_id FK
        varchar entitlement_type
        uuid reviewer_id FK
        varchar decision
    }

```

```mermaid
flowchart TD
    subgraph DataGovernance [Ext: Data-Governance]
        DC_O[data_classifications.organization_id]
        DA_O[data_assets.organization_id]
        CP_O[consent_purposes.organization_id]
        UC_O[user_consents.organization_id]
        DRP_O[data_retention_policies.organization_id]
        FRP_O[file_retention_policies.organization_id]
        LH_O[legal_holds.organization_id]
        DSAR_O[data_subject_requests.organization_id]
        CCR_O[configuration_change_requests.organization_id]
        ARC_O[access_review_campaigns.organization_id]
        DA_U[data_assets.steward_user_id]
        UC_U[user_consents.user_id]
        DRP_U[data_retention_policies.created_by]
        LH_C[legal_holds.custodian_user_id]
        LH_I[legal_holds.issued_by]
        LH_R[legal_holds.released_by]
        DSAR_S[data_subject_requests.subject_user_id]
        DSAR_A[data_subject_requests.assigned_to]
        CCR_U[configuration_change_requests.requested_by]
        GAS_U[governance_approval_steps.reviewer_id]
        ARC_U[access_review_campaigns.owner_id]
        ARI_S[access_review_items.subject_user_id]
        ARI_R[access_review_items.reviewer_id]
        DSAR_F[data_subject_requests.export_file_id]
    end

    subgraph Foundation [Fnd: Core Foundation]
        ORG[organizations.id]
        USR[users.id]
    end

    subgraph Utilities [Utils: Standard Utilities]
        FILE[files.id]
    end

    DC_O -->|FK -> PK| ORG
    DA_O -->|FK -> PK| ORG
    CP_O -->|FK -> PK| ORG
    UC_O -->|FK -> PK| ORG
    DRP_O -->|FK -> PK| ORG
    FRP_O -->|FK -> PK| ORG
    LH_O -->|FK -> PK| ORG
    DSAR_O -->|FK -> PK| ORG
    CCR_O -->|FK -> PK| ORG
    ARC_O -->|FK -> PK| ORG
    DA_U -->|FK -> PK| USR
    UC_U -->|FK -> PK| USR
    DRP_U -->|FK -> PK| USR
    LH_C -->|FK -> PK| USR
    LH_I -->|FK -> PK| USR
    LH_R -->|FK -> PK| USR
    DSAR_S -->|FK -> PK| USR
    DSAR_A -->|FK -> PK| USR
    CCR_U -->|FK -> PK| USR
    GAS_U -->|FK -> PK| USR
    ARC_U -->|FK -> PK| USR
    ARI_S -->|FK -> PK| USR
    ARI_R -->|FK -> PK| USR
    DSAR_F -->|FK -> PK| FILE

```
