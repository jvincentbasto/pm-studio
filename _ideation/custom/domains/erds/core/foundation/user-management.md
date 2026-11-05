# User Management

## Section: Basic & Profiles

### `Basic V1`

Core User Record & Basic Profile

```mermaid
erDiagram
  user_statuses ||--o{ users : "classifies"
  users ||--|| user_profiles : "has_profile"

  user_statuses {
    uuid id PK
    string code UK
    string name
  }

  users {
    uuid id PK
    uuid user_status_id FK
    string first_name
    string last_name
    string username UK
    string email UK
    string phone UK
    timestamp created_at
    timestamp updated_at
    timestamp deleted_at
  }

  user_profiles {
    uuid id PK
    uuid user_id FK, UK
    uuid avatar_file_id
    text bio
    string gender
    date birth_date
  }

```

```mermaid
flowchart TD
  subgraph UserManagement [Fnd: User Management]
    up_avatar[user_profiles.avatar_file_id]
  end

  subgraph FileStorage [Fnd: File Storage]
    files_pk[files.id]
  end

  up_avatar -->|FK -> PK| files_pk

```

### `Basic V2`

Enterprise Directory & Localization Profile

```mermaid
erDiagram
  user_statuses ||--o{ users : "classifies"
  users ||--|| user_profiles : "has_profile"
  genders ||--o{ user_profiles : "identifies"

  user_statuses {
    uuid id PK
    string code UK
    string name
  }

  users {
    uuid id PK
    uuid user_status_id FK
    string first_name
    string middle_name
    string last_name
    string display_name
    string username UK
    string email UK
    string phone UK
    timestamp last_active_at
    timestamp created_at
    timestamp updated_at
    timestamp deleted_at
  }

  genders {
    uuid id PK
    string code UK
    string name
  }

  user_profiles {
    uuid id PK
    uuid user_id FK, UK
    uuid avatar_file_id
    uuid cover_file_id
    uuid gender_id FK
    string job_title
    string department
    string company_name
    string website_url
    string locale
    string timezone
    text bio
    date birth_date
    timestamp updated_at
  }

```

```mermaid
flowchart TD
  subgraph UserManagement [Fnd: User Management]
    up_media[user_profiles.avatar_file_id, cover_file_id]
  end

  subgraph FileStorage [Fnd: File Storage]
    files_pk[files.id]
  end

  up_media -->|FK -> PK| files_pk

```

## Section: User Contact Information

### `User Contact Information V1`

Multiple Contacts & Physical Addresses

```mermaid
erDiagram
  user_contact_types ||--o{ user_contacts : "categorizes"
  user_address_types ||--o{ user_addresses : "categorizes"

  user_contact_types {
    uuid id PK
    string code UK
    string name
  }

  user_contacts {
    uuid id PK
    uuid user_id FK
    uuid user_contact_type_id FK
    string value
    boolean is_primary
    timestamp verified_at
    timestamp created_at
  }

  user_address_types {
    uuid id PK
    string code UK
    string name
  }

  user_addresses {
    uuid id PK
    uuid user_id FK
    uuid user_address_type_id FK
    string label
    string street_line_1
    string street_line_2
    string city
    string state
    string country_code
    string postal_code
    boolean is_primary
    timestamp created_at
  }

```

```mermaid
flowchart TD
  subgraph UserManagement [Fnd: User Management]
    uc_user[user_contacts.user_id]
    ua_user[user_addresses.user_id]
  end

  subgraph UsersCore [Users]
    users_pk[users.id]
  end

  uc_user -->|FK -> PK| users_pk
  ua_user -->|FK -> PK| users_pk

```

### `User Contact Information V2`

Secondary Contact Verification & Geocoding

```mermaid
erDiagram
  user_contacts ||--o{ user_contact_verifications : "verifies"
  user_address_types ||--o{ user_addresses : "categorizes"

  user_address_types {
    uuid id PK
    string code UK
    string name
  }

  user_contacts {
    uuid id PK
    uuid user_id FK
    string value
    boolean is_primary
    timestamp verified_at
  }

  user_contact_verifications {
    uuid id PK
    uuid user_contact_id FK
    string verification_code_hash
    int attempts
    timestamp verified_at
    timestamp expires_at
  }

  user_addresses {
    uuid id PK
    uuid user_id FK
    uuid user_address_type_id FK
    string street_line_1
    string city
    string state
    string country_code
    string postal_code
    decimal latitude
    decimal longitude
    boolean is_verified
    boolean is_primary
  }

```

```mermaid
flowchart TD
  subgraph UserManagement [Fnd: User Management]
    uc_user[user_contacts.user_id]
    ua_user[user_addresses.user_id]
  end

  subgraph UsersCore [Users]
    users_pk[users.id]
  end

  uc_user -->|FK -> PK| users_pk
  ua_user -->|FK -> PK| users_pk

```

## Section: User Devices

### `User Devices V1`

User Hardware & Client Inventory

```mermaid
erDiagram
  user_devices {
    uuid id PK
    uuid user_id FK
    string device_name
    string device_type
    string platform
    string os_name
    string os_version
    string browser_name
    string push_token
    boolean is_active
    timestamp first_seen_at
    timestamp last_seen_at
  }

```

```mermaid
flowchart TD
  subgraph UserManagement [Fnd: User Management]
    ud_user[user_devices.user_id]
  end

  subgraph UsersCore [Users]
    users_pk[users.id]
  end

  ud_user -->|FK -> PK| users_pk

```

### `User Devices V2`

Multi-App Push Notification Tokens & Device Lifecycle

```mermaid
erDiagram
  user_devices ||--o{ user_push_tokens : "registers"

  user_devices {
    uuid id PK
    uuid user_id FK
    string device_name
    string platform
    boolean is_active
  }

  user_push_tokens {
    uuid id PK
    uuid user_device_id FK
    string provider
    string app_bundle_id
    string token_hash UK
    boolean is_revoked
    timestamp last_used_at
    timestamp expires_at
    timestamp created_at
  }

```

## Section: User Preferences

### `User Preferences V1`

Per-User Application & Privacy Settings

```mermaid
erDiagram
  user_preferences {
    uuid user_id PK, FK
    string theme
    string language
    string timezone
    string date_format
    string time_format
    string profile_visibility
    boolean allow_marketing_emails
    timestamp updated_at
  }

  user_custom_settings {
    uuid id PK
    uuid user_id FK
    string setting_key
    jsonb setting_value
    timestamp updated_at
  }

```

```mermaid
flowchart TD
  subgraph UserManagement [Fnd: User Management]
    up_user[user_preferences.user_id]
    ucs_user[user_custom_settings.user_id]
  end

  subgraph UsersCore [Users]
    users_pk[users.id]
  end

  up_user -->|FK -> PK| users_pk
  ucs_user -->|FK -> PK| users_pk

```

## Section: User Status Lifecycle

### `User Status Lifecycle V1`

Status Transition History

```mermaid
erDiagram
  user_statuses ||--o{ user_status_histories : "old_status"
  user_statuses ||--o{ user_status_histories : "new_status"

  user_statuses {
    uuid id PK
    string code UK
    string name
  }

  user_status_histories {
    uuid id PK
    uuid user_id FK
    uuid changed_by_user_id FK
    uuid old_status_id FK
    uuid new_status_id FK
    text reason
    timestamp changed_at
  }

```

```mermaid
flowchart TD
  subgraph UserManagement [Fnd: User Management]
    ush_users[user_status_histories.user_id, changed_by_user_id]
  end

  subgraph UsersCore [Users]
    users_pk[users.id]
  end

  ush_users -->|FK -> PK| users_pk

```

### `User Status Lifecycle V2`

Account Deactivation & GDPR Offboarding

```mermaid
erDiagram
  offboarding_request_types ||--o{ user_offboarding_requests : "categorizes"
  offboarding_request_statuses ||--o{ user_offboarding_requests : "tracks"

  offboarding_request_types {
    uuid id PK
    string code UK
    string name
  }

  offboarding_request_statuses {
    uuid id PK
    string code UK
    string name
  }

  user_offboarding_requests {
    uuid id PK
    uuid user_id FK
    uuid processed_by_user_id FK
    uuid request_type_id FK
    uuid status_id FK
    text reason
    timestamp scheduled_purge_at
    timestamp anonymized_at
    timestamp created_at
  }

```

```mermaid
flowchart TD
  subgraph UserManagement [Fnd: User Management]
    uor_users[user_offboarding_requests.user_id, processed_by_user_id]
  end

  subgraph UsersCore [Users]
    users_pk[users.id]
  end

  uor_users -->|FK -> PK| users_pk

```

## Section: User Consent & Privacy

### `User Consent & Privacy V1`

Privacy Consents & Data Subject Export Requests

```mermaid
erDiagram
  consent_purposes ||--o{ user_consents : "defines"

  consent_purposes {
    uuid id PK
    string code UK
    string name
    boolean is_required
  }

  user_consents {
    uuid id PK
    uuid user_id FK
    uuid consent_purpose_id FK
    string policy_version
    boolean granted
    string ip_address
    timestamp granted_at
    timestamp revoked_at
  }

  user_data_export_requests {
    uuid id PK
    uuid user_id FK
    uuid export_file_id
    string format
    string status
    timestamp requested_at
    timestamp completed_at
    timestamp expires_at
  }

```

```mermaid
flowchart TD
  subgraph UserManagement [Fnd: User Management]
    uc_user[user_consents.user_id]
    uder_user[user_data_export_requests.user_id]
    uder_file[user_data_export_requests.export_file_id]
  end

  subgraph UsersCore [Users]
    users_pk[users.id]
  end

  subgraph FileStorage [Fnd: File Storage]
    files_pk[files.id]
  end

  uc_user -->|FK -> PK| users_pk
  uder_user -->|FK -> PK| users_pk
  uder_file -->|FK -> PK| files_pk

```

## Section: User Groups

### `User Groups V1`

```mermaid
erDiagram
  group_types ||--o{ groups : "categorizes"
  group_statuses ||--o{ groups : "tracks"
  groups ||--o{ user_groups : "contains"
  user_group_statuses ||--o{ user_groups : "tracks_membership"

  group_types {
    uuid id PK
    string code UK
    string name
  }

  group_statuses {
    uuid id PK
    string code UK
    string name
  }

  groups {
    uuid id PK
    uuid organization_id FK
    uuid group_type_id FK
    uuid group_status_id FK
    uuid created_by_user_id FK
    string name
    text description
    timestamp created_at
  }

  user_group_statuses {
    uuid id PK
    string code UK
    string name
  }

  user_groups {
    uuid id PK
    uuid user_id FK
    uuid group_id FK
    uuid user_group_status_id FK
    uuid added_by_user_id FK
    string group_role
    timestamp joined_at
  }

```

```mermaid
flowchart TD
  subgraph UserManagement [Fnd: User Management]
    g_creator[groups.created_by_user_id]
    g_org[groups.organization_id]
    ug_users[user_groups.user_id, added_by_user_id]
  end

  subgraph UsersCore [Users]
    users_pk[users.id]
  end

  subgraph Organizations [Fnd: Organizations]
    orgs_pk[organizations.id]
  end

  g_creator -->|FK -> PK| users_pk
  g_org -->|FK -> PK| orgs_pk
  ug_users -->|FK -> PK| users_pk

```

## Section: User Relationships

### `User Relationships V1`

Social Graph, Blocking & Reporting Lines

```mermaid
erDiagram
  user_relationship_types ||--o{ user_relationships : "defines"
  user_relationship_statuses ||--o{ user_relationships : "tracks"

  user_relationship_types {
    uuid id PK
    string code UK
    string name
    boolean is_symmetric
  }

  user_relationship_statuses {
    uuid id PK
    string code UK
    string name
  }

  user_relationships {
    uuid id PK
    uuid source_user_id FK
    uuid target_user_id FK
    uuid user_relationship_type_id FK
    uuid user_relationship_status_id FK
    timestamp created_at
    timestamp updated_at
  }

```

```mermaid
flowchart TD
  subgraph UserManagement [Fnd: User Management]
    ur_users[user_relationships.source_user_id, target_user_id]
  end

  subgraph UsersCore [Users]
    users_pk[users.id]
  end

  ur_users -->|FK -> PK| users_pk

```

## Section: Table Classification Summary

### `Base/Entity Tables V1`

```mermaid
flowchart TD
  subgraph ProfileAndContactEntities [Profiles, Contacts & Preferences]
    direction TB
    users
    user_profiles
    user_contacts
    user_contact_verifications
    user_addresses
    user_preferences
    user_custom_settings
  end

  subgraph DeviceAndLifecycleEntities [Devices, Lifecycle & Privacy]
    direction TB
    user_devices
    user_push_tokens
    user_status_histories
    user_offboarding_requests
    user_consents
    user_data_export_requests
    groups
  end

```

### `Lookup Tables V1`

```mermaid
flowchart TD
  subgraph ProfileAndContactLookups [Profile, Contact & Group Lookups]
    direction TB
    user_statuses
    genders
    user_contact_types
    user_address_types
    group_types
    group_statuses
    user_group_statuses
  end

  subgraph LifecyclePrivacyAndRelationshipLookups [Lifecycle, Privacy & Relationship Lookups]
    direction TB
    offboarding_request_types
    offboarding_request_statuses
    consent_purposes
    user_relationship_types
    user_relationship_statuses
  end

```

### `Junction Tables V1`

```mermaid
flowchart TD
  subgraph MembershipAndGraphJunctions [Group Memberships & User Relationships]
    direction TB
    user_groups
    user_relationships
  end

```

## Section: Final

### `Final V1`

```mermaid
erDiagram
  user_statuses ||--o{ users : "classifies"
  user_statuses ||--o{ user_status_histories : "tracks_transition"

  users ||--|| user_profiles : "has_profile"
  users ||--o{ user_contacts : "has_contacts"
  users ||--o{ user_addresses : "has_addresses"
  users ||--o{ user_devices : "owns_devices"
  users ||--|| user_preferences : "has_preferences"
  users ||--o{ user_custom_settings : "has_settings"
  users ||--o{ user_status_histories : "status_log"
  users ||--o{ user_offboarding_requests : "offboards"
  users ||--o{ user_consents : "consents"
  users ||--o{ user_data_export_requests : "exports_data"
  users ||--o{ user_groups : "member_of"
  users ||--o{ user_relationships : "relates_to"

  genders ||--o{ user_profiles : "gender"
  user_contact_types ||--o{ user_contacts : "contact_type"
  user_contacts ||--o{ user_contact_verifications : "verifies"
  user_address_types ||--o{ user_addresses : "address_type"
  user_devices ||--o{ user_push_tokens : "push_tokens"

  offboarding_request_types ||--o{ user_offboarding_requests : "request_type"
  offboarding_request_statuses ||--o{ user_offboarding_requests : "offboarding_status"
  consent_purposes ||--o{ user_consents : "purpose"

  group_types ||--o{ groups : "group_type"
  group_statuses ||--o{ groups : "group_status"
  groups ||--o{ user_groups : "members"
  user_group_statuses ||--o{ user_groups : "membership_status"

  user_relationship_types ||--o{ user_relationships : "relationship_type"
  user_relationship_statuses ||--o{ user_relationships : "relationship_status"

  user_statuses { uuid id PK string code UK string name }
  genders { uuid id PK string code UK string name }
  user_contact_types { uuid id PK string code UK string name }
  user_address_types { uuid id PK string code UK string name }
  offboarding_request_types { uuid id PK string code UK string name }
  offboarding_request_statuses { uuid id PK string code UK string name }
  consent_purposes { uuid id PK string code UK string name }
  group_types { uuid id PK string code UK string name }
  group_statuses { uuid id PK string code UK string name }
  user_group_statuses { uuid id PK string code UK string name }
  user_relationship_types { uuid id PK string code UK string name }
  user_relationship_statuses { uuid id PK string code UK string name }

  users {
    uuid id PK
    uuid user_status_id FK
    string first_name
    string last_name
    string display_name
    string username UK
    string email UK
    string phone UK
    timestamp created_at
    timestamp updated_at
    timestamp deleted_at
  }

  user_profiles {
    uuid id PK
    uuid user_id FK, UK
    uuid avatar_file_id
    uuid gender_id FK
    string job_title
    string department
    string locale
    string timezone
    date birth_date
  }

  user_contacts {
    uuid id PK
    uuid user_id FK
    uuid user_contact_type_id FK
    string value
    boolean is_primary
    timestamp verified_at
  }

  user_contact_verifications {
    uuid id PK
    uuid user_contact_id FK
    string verification_code_hash
    timestamp expires_at
  }

  user_addresses {
    uuid id PK
    uuid user_id FK
    uuid user_address_type_id FK
    string street_line_1
    string city
    string state
    string country_code
    string postal_code
    boolean is_primary
  }

  user_devices {
    uuid id PK
    uuid user_id FK
    string device_name
    string platform
    string os_name
    boolean is_active
  }

  user_push_tokens {
    uuid id PK
    uuid user_device_id FK
    string provider
    string token_hash UK
    boolean is_revoked
  }

  user_preferences {
    uuid user_id PK, FK
    string theme
    string language
    string timezone
  }

  user_custom_settings {
    uuid id PK
    uuid user_id FK
    string setting_key
    jsonb setting_value
  }

  user_status_histories {
    uuid id PK
    uuid user_id FK
    uuid changed_by_user_id FK
    uuid old_status_id FK
    uuid new_status_id FK
    timestamp changed_at
  }

  user_offboarding_requests {
    uuid id PK
    uuid user_id FK
    uuid processed_by_user_id FK
    uuid request_type_id FK
    uuid status_id FK
    timestamp scheduled_purge_at
  }

  user_consents {
    uuid id PK
    uuid user_id FK
    uuid consent_purpose_id FK
    boolean granted
    timestamp granted_at
  }

  user_data_export_requests {
    uuid id PK
    uuid user_id FK
    uuid export_file_id
    string status
    timestamp requested_at
  }

  groups {
    uuid id PK
    uuid organization_id FK
    uuid group_type_id FK
    uuid group_status_id FK
    string name
  }

  user_groups {
    uuid id PK
    uuid user_id FK
    uuid group_id FK
    uuid user_group_status_id FK
    timestamp joined_at
  }

  user_relationships {
    uuid id PK
    uuid source_user_id FK
    uuid target_user_id FK
    uuid user_relationship_type_id FK
    uuid user_relationship_status_id FK
  }

```

```mermaid
flowchart TD
  subgraph UserManagement [Fnd: User Management]
    um_org_fks[groups.organization_id]
    um_file_fks[user_profiles.avatar_file_id, cover_file_id, user_data_export_requests.export_file_id]
  end

  subgraph Organizations [Fnd: Organizations]
    orgs_pk[organizations.id]
  end

  subgraph FileStorage [Fnd: File Storage]
    files_pk[files.id]
  end

  um_org_fks -->|organization_id FK -> PK| orgs_pk
  um_file_fks -->|file_id FK -> PK| files_pk

```
