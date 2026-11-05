# File Management

## Section: System Reference Lookups

### `System Reference Lookups V1`

```mermaid
erDiagram
  file_statuses {
    uuid id PK
    varchar code UK
    varchar name
  }
  storage_driver_types {
    uuid id PK
    varchar code UK
    varchar name
  }
  storage_tiers {
    uuid id PK
    varchar code UK
    varchar name
  }
  rendition_types {
    uuid id PK
    varchar code UK
    varchar target_mime_type
  }
  scan_statuses {
    uuid id PK
    varchar code UK
    varchar name
  }

```

## Section: External Storage & Basic File Storage

### `Basic File Storage V1`

Single Storage Bucket

```mermaid
erDiagram
  file_statuses ||--o{ files : has_status
  files {
    uuid id PK
    uuid status_id FK
    varchar original_name
    varchar storage_path UK
    varchar mime_type
    bigint size_bytes
    varchar checksum_sha256
    timestamp created_at
  }

```

### `External Storage V2`

Multi-Provider & Multi-Bucket Routing

```mermaid
erDiagram
  storage_driver_types ||--o{ storage_providers : uses_driver
  storage_providers ||--o{ storage_buckets : hosts
  storage_buckets ||--o{ files : stores
  storage_tiers ||--o{ files : stored_in_tier
  file_statuses ||--o{ files : has_status
  storage_providers {
    uuid id PK
    uuid driver_type_id FK
    varchar name
    jsonb credentials_ref
    boolean is_default
  }
  storage_buckets {
    uuid id PK
    uuid provider_id FK
    varchar bucket_name
    varchar region
    boolean is_public
  }
  files {
    uuid id PK
    uuid bucket_id FK
    uuid status_id FK
    uuid storage_tier_id FK
    varchar original_name
    varchar storage_key
    varchar mime_type
    bigint size_bytes
    varchar checksum_sha256
    timestamp deleted_at
    timestamp created_at
  }

```

### `Multipart & Resumable Uploads V3`

Enterprise Large File Ingestion

```mermaid
erDiagram
  storage_buckets ||--o{ file_upload_sessions : targets
  file_upload_sessions ||--o{ file_upload_chunks : tracks
  files ||--o| file_upload_sessions : finalized_from
  file_statuses ||--o{ file_upload_sessions : session_state
  file_upload_sessions {
    uuid id PK
    uuid bucket_id FK
    uuid status_id FK
    uuid uploaded_by FK
    varchar external_upload_id
    varchar file_name
    varchar mime_type
    bigint total_size_bytes
    timestamp expires_at
  }
  file_upload_chunks {
    uuid id PK
    uuid session_id FK
    int part_number
    varchar etag
    bigint chunk_size_bytes
  }

```

```mermaid
flowchart TD
  subgraph File_Management ["Utils: File Management"]
    UP_BY["file_upload_sessions.uploaded_by"]
  end
  subgraph Foundation ["Fnd: Core Foundation"]
    USERS["users.id"]
  end
  UP_BY --> USERS

```

## Section: File Ownership (Polymorphic) & Quotas

### `File Ownership (Polymorphic) V1`

Multi-Entity Attachment

```mermaid
erDiagram
  files ||--o{ file_owners : attached_to
  file_owners {
    uuid id PK
    uuid file_id FK
    varchar owner_type
    uuid owner_id
    varchar relation_role
    boolean is_primary
  }

```

### `Storage Quotas V2`

Tenant & User Capacity Limits

```mermaid
erDiagram
  storage_quotas {
    uuid id PK
    varchar owner_type
    uuid owner_id
    bigint max_bytes
    bigint used_bytes
    int max_file_count
    int used_file_count
    timestamp updated_at
  }

```

```mermaid
flowchart TD
  subgraph File_Management ["Utils: File Management"]
    OWN_ID["file_owners.owner_id"]
    QUOTA_ID["storage_quotas.owner_id"]
  end
  subgraph Foundation ["Fnd: Core Foundation"]
    ORGS["organizations.id"]
    USERS["users.id"]
  end
  OWN_ID --> ORGS
  OWN_ID --> USERS
  QUOTA_ID --> ORGS
  QUOTA_ID --> USERS

```

## Section: File Folders

### `File Folders V1`

Hierarchical Directory Tree

```mermaid
erDiagram
  folders ||--o{ folders : parent_of
  folders ||--o{ folder_files : contains
  files ||--o{ folder_files : placed_in
  folders {
    uuid id PK
    uuid parent_id FK
    varchar owner_type
    uuid owner_id
    varchar name
    ltree material_path
    timestamp deleted_at
  }
  folder_files {
    uuid id PK
    uuid folder_id FK
    uuid file_id FK
    timestamp added_at
  }

```

```mermaid
flowchart TD
  subgraph File_Management ["Utils: File Management"]
    FLD_OWN["folders.owner_id"]
  end
  subgraph Foundation ["Fnd: Core Foundation"]
    ORGS["organizations.id"]
    USERS["users.id"]
  end
  FLD_OWN --> ORGS
  FLD_OWN --> USERS

```

## Section: File Versions

### `File Versions V1`

Revision History & Rollback

```mermaid
erDiagram
  files ||--o{ file_versions : has_revisions
  storage_buckets ||--o{ file_versions : stores_revision
  storage_tiers ||--o{ file_versions : stored_in_tier
  files {
    uuid id PK
    uuid current_version_id FK
    varchar original_name
  }
  file_versions {
    uuid id PK
    uuid file_id FK
    uuid bucket_id FK
    uuid storage_tier_id FK
    uuid uploaded_by FK
    int version_number
    varchar storage_key
    bigint size_bytes
    varchar checksum_sha256
    text change_note
    boolean is_current
    timestamp created_at
  }

```

```mermaid
flowchart TD
  subgraph File_Management ["Utils: File Management"]
    VER_UP["file_versions.uploaded_by"]
  end
  subgraph Foundation ["Fnd: Core Foundation"]
    USERS["users.id"]
  end
  VER_UP --> USERS

```

## Section: Preview & Metadata

### `Preview & Metadata V1`

EXIF, Document Props & Thumbnails

```mermaid
erDiagram
  files ||--o| file_metadata : described_by
  files ||--o{ file_renditions : generates
  rendition_types ||--o{ file_renditions : defines_format
  file_statuses ||--o{ file_renditions : processing_state
  file_metadata {
    uuid id PK
    uuid file_id FK
    int width
    int height
    int duration_seconds
    int page_count
    jsonb extracted_exif
    text ocr_text
  }
  file_renditions {
    uuid id PK
    uuid file_id FK
    uuid rendition_type_id FK
    uuid status_id FK
    varchar storage_key
    varchar mime_type
    bigint size_bytes
  }

```

## Section: File Sharing & Access Control

### `File Sharing V1`

Public & Expiring Share Links

```mermaid
erDiagram
  files ||--o{ file_shares : shared_via
  folders ||--o{ file_shares : shared_via
  file_shares {
    uuid id PK
    uuid file_id FK
    uuid folder_id FK
    uuid created_by FK
    varchar share_token UK
    varchar password_hash
    boolean allow_download
    int max_downloads
    int download_count
    timestamp expires_at
  }

```

### `Access Control V2`

Granular User/Role Permissions

```mermaid
erDiagram
  files ||--o{ file_permissions : restricts
  folders ||--o{ file_permissions : restricts
  file_permissions {
    uuid id PK
    uuid file_id FK
    uuid folder_id FK
    varchar grantee_type
    uuid grantee_id
    varchar access_level
    boolean inherit_to_children
    timestamp expires_at
  }

```

### `Access Control V3`

Download & View Telemetry

```mermaid
erDiagram
  files ||--o{ file_access_logs : tracks
  file_shares ||--o{ file_access_logs : accessed_through
  file_access_logs {
    uuid id PK
    uuid file_id FK
    uuid share_id FK
    uuid accessed_by FK
    varchar action_type
    inet ip_address
    varchar user_agent
    timestamp accessed_at
  }

```

```mermaid
flowchart TD
  subgraph File_Management ["Utils: File Management"]
    SHR_BY["file_shares.created_by"]
    PERM_G["file_permissions.grantee_id"]
    LOG_BY["file_access_logs.accessed_by"]
  end
  subgraph Foundation ["Fnd: Core Foundation"]
    USERS["users.id"]
    ROLES["roles.id"]
  end
  SHR_BY --> USERS
  PERM_G --> USERS
  PERM_G --> ROLES
  LOG_BY --> USERS

```

## Section: Virus Scan & Lifecycle Management

### `Virus Scan V1`

Malware & DLP Inspection

```mermaid
erDiagram
  files ||--o{ file_scans : inspected_by
  scan_statuses ||--o{ file_scans : result
  file_scans {
    uuid id PK
    uuid file_id FK
    uuid status_id FK
    varchar engine_name
    varchar engine_version
    varchar threat_signature
    jsonb dlp_findings
    timestamp scanned_at
  }

```

### `Lifecycle Management V1`

Tiered Archival & Auto-Purge

```mermaid
erDiagram
  files ||--o{ file_retention_assignments : governed_by
  storage_tiers ||--o{ file_retention_assignments : target_tier
  file_retention_assignments {
    uuid id PK
    uuid file_id FK
    uuid policy_id FK
    uuid target_storage_tier_id FK
    boolean is_legal_hold
    timestamp archive_after
    timestamp purge_after
  }

```

```mermaid
flowchart TD
  subgraph File_Management ["Utils: File Management"]
    RET_POL["file_retention_assignments.policy_id"]
  end
  subgraph Data_Governance ["Ext: Data-Governance"]
    POLICIES["retention_policies.id"]
  end
  RET_POL --> POLICIES

```

## Section: Table Classification Summary

### `Base/Entity Tables V1`

```mermaid
flowchart TD
  subgraph Base_Entity ["Base / Entity Tables"]
    storage_providers
    storage_buckets
    files
    file_upload_sessions
    file_upload_chunks
    storage_quotas
    folders
    file_versions
    file_metadata
    file_renditions
    file_shares
    file_permissions
    file_access_logs
    file_scans
  end

```

### `Lookup Tables V1`

```mermaid
flowchart TD
  subgraph Lookup ["Lookup Tables"]
    file_statuses
    storage_driver_types
    storage_tiers
    rendition_types
    scan_statuses
  end

```

### `Junction Tables V1`

```mermaid
flowchart TD
  subgraph Junction ["Junction / Association Tables"]
    file_owners
    folder_files
    file_retention_assignments
  end

```

## Section: Final

### `Final V1`

```mermaid
erDiagram
  storage_driver_types ||--o{ storage_providers : type
  storage_providers ||--o{ storage_buckets : contains
  storage_buckets ||--o{ files : stores
  storage_buckets ||--o{ file_upload_sessions : stages
  storage_buckets ||--o{ file_versions : archives

  storage_tiers ||--o{ files : tier
  storage_tiers ||--o{ file_versions : tier
  storage_tiers ||--o{ file_retention_assignments : target_tier

  file_statuses ||--o{ files : status
  file_statuses ||--o{ file_upload_sessions : state
  file_statuses ||--o{ file_renditions : state
  rendition_types ||--o{ file_renditions : format
  scan_statuses ||--o{ file_scans : status

  file_upload_sessions ||--o{ file_upload_chunks : chunks
  files ||--o| file_upload_sessions : created_from

  files ||--o{ file_owners : owned_by
  files ||--o{ folder_files : linked_to
  folders ||--o{ folders : parent
  folders ||--o{ folder_files : contains

  files ||--o{ file_versions : versions
  files ||--o| file_metadata : metadata
  files ||--o{ file_renditions : renditions
  files ||--o{ file_shares : shared_via
  folders ||--o{ file_shares : shared_via
  files ||--o{ file_permissions : permissions
  folders ||--o{ file_permissions : permissions
  files ||--o{ file_access_logs : audited_by
  file_shares ||--o{ file_access_logs : accessed_via
  files ||--o{ file_scans : scanned_by
  files ||--o{ file_retention_assignments : retention

  storage_driver_types { uuid id PK }
  storage_providers { uuid id PK }
  storage_buckets { uuid id PK }
  storage_tiers { uuid id PK }
  file_statuses { uuid id PK }
  rendition_types { uuid id PK }
  scan_statuses { uuid id PK }
  files { uuid id PK }
  file_upload_sessions { uuid id PK }
  file_upload_chunks { uuid id PK }
  storage_quotas { uuid id PK }
  folders { uuid id PK }
  folder_files { uuid id PK }
  file_owners { uuid id PK }
  file_versions { uuid id PK }
  file_metadata { uuid id PK }
  file_renditions { uuid id PK }
  file_shares { uuid id PK }
  file_permissions { uuid id PK }
  file_access_logs { uuid id PK }
  file_scans { uuid id PK }
  file_retention_assignments { uuid id PK }

```

```mermaid
flowchart TD
  subgraph File_Management ["Utils: File Management"]
    UP_BY["file_upload_sessions.uploaded_by"]
    OWN_ID["file_owners.owner_id"]
    QUOTA_ID["storage_quotas.owner_id"]
    FLD_OWN["folders.owner_id"]
    VER_UP["file_versions.uploaded_by"]
    SHR_BY["file_shares.created_by"]
    PERM_G["file_permissions.grantee_id"]
    LOG_BY["file_access_logs.accessed_by"]
    RET_POL["file_retention_assignments.policy_id"]
  end
  subgraph Foundation ["Fnd: Core Foundation"]
    USERS["users.id"]
    ORGS["organizations.id"]
    ROLES["roles.id"]
  end
  subgraph Data_Governance ["Ext: Data-Governance"]
    POLICIES["retention_policies.id"]
  end
  UP_BY --> USERS
  VER_UP --> USERS
  SHR_BY --> USERS
  LOG_BY --> USERS
  OWN_ID --> USERS
  OWN_ID --> ORGS
  QUOTA_ID --> USERS
  QUOTA_ID --> ORGS
  FLD_OWN --> USERS
  FLD_OWN --> ORGS
  PERM_G --> USERS
  PERM_G --> ROLES
  RET_POL --> POLICIES

```
