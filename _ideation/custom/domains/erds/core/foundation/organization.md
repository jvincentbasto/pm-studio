# Organization

## Section: Core Tenant & Profiles

### `Tenant V1`

Core Tenant Entity

```mermaid
erDiagram
  organization_types ||--o{ organizations : "categorizes"
  organization_statuses ||--o{ organizations : "tracks"

  organization_types {
    uuid id PK
    string code UK
    string name
  }

  organization_statuses {
    uuid id PK
    string code UK
    string name
  }

  organizations {
    uuid id PK
    uuid owner_user_id FK
    uuid organization_type_id FK
    uuid organization_status_id FK
    string name
    string slug UK
    timestamp created_at
    timestamp updated_at
    timestamp deleted_at
  }

```

```mermaid
flowchart TD
  subgraph Organizations [Fnd: Organizations]
    org_owner[organizations.owner_user_id]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  org_owner -->|FK -> PK| users_pk

```

### `Tenant V2`

Organization Profiles & Legal/Billing Addresses

```mermaid
erDiagram
  organizations ||--|| organization_profiles : "has_profile"
  organizations ||--o{ organization_addresses : "has_address"

  organizations {
    uuid id PK
    uuid owner_user_id FK
    uuid organization_type_id FK
    uuid organization_status_id FK
    string name
    string slug UK
    timestamp created_at
    timestamp updated_at
    timestamp deleted_at
  }

  organization_profiles {
    uuid id PK
    uuid organization_id FK, UK
    uuid logo_file_id FK
    uuid banner_file_id FK
    string legal_name
    string tax_id
    string industry
    string company_size
    string website_url
    string support_email
    text description
    timestamp updated_at
  }

  organization_addresses {
    uuid id PK
    uuid organization_id FK
    string address_type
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
  subgraph Organizations [Fnd: Organizations]
    org_owner[organizations.owner_user_id]
    prof_files[organization_profiles.logo_file_id, banner_file_id]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  subgraph FileManagement [Utils: File Management]
    files_pk[files.id]
  end

  org_owner -->|FK -> PK| users_pk
  prof_files -->|FK -> PK| files_pk

```

### Section: Membership & Invitations

### `Membership V1`

Members & Email Invitations

```mermaid
erDiagram
  organizations ||--o{ organization_members : "has_member"
  organization_member_statuses ||--o{ organization_members : "tracks"

  organizations ||--o{ organization_invitations : "sends"
  organization_invitation_statuses ||--o{ organization_invitations : "tracks"

  organizations {
    uuid id PK
    string slug UK
  }

  organization_member_statuses {
    uuid id PK
    string code UK
    string name
  }

  organization_members {
    uuid id PK
    uuid organization_id FK
    uuid user_id FK
    uuid role_id FK
    uuid member_status_id FK
    uuid invited_by_user_id FK
    string title
    boolean is_owner
    timestamp joined_at
    timestamp last_active_at
  }

  organization_invitation_statuses {
    uuid id PK
    string code UK
    string name
  }

  organization_invitations {
    uuid id PK
    uuid organization_id FK
    uuid role_id FK
    uuid invitation_status_id FK
    uuid invited_by_user_id FK
    string email
    string token_hash UK
    timestamp accepted_at
    timestamp revoked_at
    timestamp expires_at
    timestamp created_at
  }

```

```mermaid
flowchart TD
  subgraph Organizations [Fnd: Organizations]
    om_users[organization_members.user_id, invited_by_user_id]
    oi_user[organization_invitations.invited_by_user_id]
    om_role[organization_members.role_id]
    oi_role[organization_invitations.role_id]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  subgraph Authorization [Fnd: Authorization]
    roles_pk[roles.id]
  end

  om_users -->|FK -> PK| users_pk
  oi_user -->|FK -> PK| users_pk
  om_role -->|FK -> PK| roles_pk
  oi_role -->|FK -> PK| roles_pk

```

### `Membership V2`

User Join Requests & Ownership Transfers

```mermaid
erDiagram
  organizations ||--o{ organization_join_requests : "receives"
  organizations ||--o{ organization_ownership_transfers : "transfers"
  organization_request_statuses ||--o{ organization_join_requests : "tracks"
  organization_request_statuses ||--o{ organization_ownership_transfers : "tracks"

  organizations {
    uuid id PK
    uuid owner_user_id FK
    string slug UK
  }

  organization_request_statuses {
    uuid id PK
    string code UK
    string name
  }

  organization_join_requests {
    uuid id PK
    uuid organization_id FK
    uuid user_id FK
    uuid reviewed_by_user_id FK
    uuid request_status_id FK
    text message
    timestamp reviewed_at
    timestamp created_at
  }

  organization_ownership_transfers {
    uuid id PK
    uuid organization_id FK
    uuid from_user_id FK
    uuid to_user_id FK
    uuid request_status_id FK
    string token_hash UK
    timestamp accepted_at
    timestamp expires_at
    timestamp created_at
  }

```

```mermaid
flowchart TD
  subgraph Organizations [Fnd: Organizations]
    org_owner[organizations.owner_user_id]
    ojr_users[organization_join_requests.user_id, reviewed_by_user_id]
    oot_users[organization_ownership_transfers.from_user_id, to_user_id]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  org_owner -->|FK -> PK| users_pk
  ojr_users -->|FK -> PK| users_pk
  oot_users -->|FK -> PK| users_pk

```

### Section: Domains & Auto-Provisioning

### `DNS V1`

DNS Domain Ownership Verification

```mermaid
erDiagram
  organizations ||--o{ organization_domains : "claims"
  domain_verification_methods ||--o{ organization_domains : "verified_via"
  domain_verification_statuses ||--o{ organization_domains : "tracks"

  organizations {
    uuid id PK
    string slug UK
  }

  domain_verification_methods {
    uuid id PK
    string code UK
    string name
  }

  domain_verification_statuses {
    uuid id PK
    string code UK
    string name
  }

  organization_domains {
    uuid id PK
    uuid organization_id FK
    uuid verification_method_id FK
    uuid verification_status_id FK
    string domain UK
    string verification_token
    boolean is_primary
    timestamp verified_at
    timestamp last_checked_at
    timestamp created_at
  }

```

### `DNS V2`

Domain Auto-Join & Capture Policies

```mermaid
erDiagram
  organizations ||--o{ organization_domain_policies : "enforces"
  organization_domains ||--o| organization_domain_policies : "governed_by"

  organizations {
    uuid id PK
    string slug UK
  }

  organization_domains {
    uuid id PK
    uuid organization_id FK
    string domain UK
  }

  organization_domain_policies {
    uuid id PK
    uuid organization_id FK
    uuid organization_domain_id FK, UK
    uuid default_role_id FK
    string join_mode
    boolean auto_provision_users
    boolean require_sso
    boolean enabled
    timestamp updated_at
  }

```

```mermaid
flowchart TD
  subgraph Organizations [Fnd: Organizations]
    odp_role[organization_domain_policies.default_role_id]
  end

  subgraph Authorization [Fnd: Authorization]
    roles_pk[roles.id]
  end

  odp_role -->|FK -> PK| roles_pk

```

### Section: Teams & User Groups

### `Teams V1`

Internal Org-Chart Teams, Departments & Squads

```mermaid
erDiagram
  organizations ||--o{ organization_teams : "contains"
  organization_teams ||--o{ organization_teams : "parent_team"
  organization_teams ||--o{ organization_team_members : "assigns"
  organization_members ||--o{ organization_team_members : "participates"

  organizations {
    uuid id PK
    string slug UK
  }

  organization_members {
    uuid id PK
    uuid organization_id FK
    uuid user_id FK
  }

  organization_teams {
    uuid id PK
    uuid organization_id FK
    uuid parent_team_id FK
    string name
    string slug
    text description
    boolean is_default
    timestamp created_at
  }

  organization_team_members {
    uuid id PK
    uuid organization_team_id FK
    uuid organization_member_id FK
    string team_role
    timestamp joined_at
  }

```

### `Teams V2`

Internal Org-Chart Teams, Departments & Squads

```mermaid
erDiagram
  organizations ||--o{ organization_groups : "defines"
  organization_groups ||--o{ organization_group_members : "contains"
  organization_members ||--o{ organization_group_members : "belongs_to"

  organizations {
    uuid id PK
    string slug UK
  }

  organization_members {
    uuid id PK
    uuid organization_id FK
    uuid user_id FK
  }

  organization_groups {
    uuid id PK
    uuid organization_id FK
    string external_scim_id
    string name
    text description
    boolean is_scim_managed
    timestamp created_at
    timestamp updated_at
  }

  organization_group_members {
    uuid id PK
    uuid organization_group_id FK
    uuid organization_member_id FK
    timestamp added_at
  }

```

### Section: Enterprise Hierarchies

### `Hierarchy V1`

Parent-Child Organizations & Subsidiaries

```mermaid
erDiagram
  organizations ||--o{ organization_hierarchies : "parent_org"
  organizations ||--o{ organization_hierarchies : "child_org"
  organization_hierarchy_types ||--o{ organization_hierarchies : "classifies"

  organizations {
    uuid id PK
    string name
    string slug UK
  }

  organization_hierarchy_types {
    uuid id PK
    string code UK
    string name
  }

  organization_hierarchies {
    uuid id PK
    uuid parent_organization_id FK
    uuid child_organization_id FK
    uuid hierarchy_type_id FK
    boolean inherit_policies
    boolean inherit_billing
    timestamp created_at
  }

```

### Section: Tenant Settings & Isolation

### `Tenant Settings V1`

White-Label Hostnames, Preferences & Data Residency

```mermaid
erDiagram
  organizations ||--|| organization_settings : "configures"
  organizations ||--|| organization_tenant_configs : "isolates"
  organizations ||--o{ organization_custom_hostnames : "routes"

  organizations {
    uuid id PK
    string slug UK
  }

  organization_settings {
    uuid organization_id PK, FK
    string default_locale
    string default_timezone
    string date_format
    boolean allow_member_invites
    boolean allow_public_profiles
    jsonb custom_metadata
    timestamp updated_at
  }

  organization_tenant_configs {
    uuid organization_id PK, FK
    string isolation_tier
    string data_region
    string db_schema_or_shard_key
    uuid kms_encryption_key_id FK
    int max_seats
    timestamp updated_at
  }

  organization_custom_hostnames {
    uuid id PK
    uuid organization_id FK
    string hostname UK
    string ssl_status
    string dns_target
    boolean is_primary
    timestamp verified_at
    timestamp created_at
  }

```

```mermaid
flowchart TD
  subgraph Organizations [Fnd: Organizations]
    otc_kms[organization_tenant_configs.kms_encryption_key_id]
  end

  subgraph Security [Fnd: Security]
    kms_pk[encryption_keys.id]
  end

  otc_kms -->|FK -> PK| kms_pk

```

### `Lifecycle & Offboarding V1`

Tenant Suspension, Compliance Hold & Deletion Scheduling

```mermaid
erDiagram
  organizations ||--o{ organization_deletion_requests : "schedules_offboarding"

  organizations {
    uuid id PK
    string slug UK
  }

  organization_deletion_requests {
    uuid id PK
    uuid organization_id FK
    uuid requested_by_user_id FK
    uuid cancelled_by_user_id FK
    text reason
    string status
    boolean legal_hold
    timestamp scheduled_purge_at
    timestamp purged_at
    timestamp created_at
  }

```

```mermaid
flowchart TD
  subgraph Organizations [Fnd: Organizations]
    odr_users[organization_deletion_requests.requested_by_user_id, cancelled_by_user_id]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  odr_users -->|FK -> PK| users_pk

```

### Section: Table Classification Summary

### `Base/Entity Tables V1`

```mermaid
flowchart TD
  subgraph CoreTenantAndProfiles [Core Tenant & Profiles]
    direction TB
    organizations
    organization_profiles
    organization_addresses
  end

  subgraph MembershipAndDomains [Membership, Requests & Domains]
    direction TB
    organization_invitations
    organization_join_requests
    organization_ownership_transfers
    organization_domains
    organization_domain_policies
  end

  subgraph TeamsAndGroups [Teams & User Groups]
    direction TB
    organization_teams
    organization_groups
  end

  subgraph SettingsIsolationAndLifecycle [Settings, Isolation & Offboarding]
    direction TB
    organization_settings
    organization_tenant_configs
    organization_custom_hostnames
    organization_deletion_requests
  end

```

### `Lookup Tables V1`

```mermaid
flowchart TD
  subgraph OrganizationLookups [Organization Reference Lookups]
    direction TB
    organization_types
    organization_statuses
    organization_member_statuses
    organization_invitation_statuses
    organization_request_statuses
    domain_verification_methods
    domain_verification_statuses
    organization_hierarchy_types
  end

```

### `Junction Tables V1`

```mermaid
flowchart TD
  subgraph MembershipAndHierarchyJunctions [Membership, Team & Hierarchy Junctions]
    direction TB
    organization_members
    organization_team_members
    organization_group_members
    organization_hierarchies
  end

```

### Section: Final

### `Final V1`

```mermaid
erDiagram
  organization_types ||--o{ organizations : "type"
  organization_statuses ||--o{ organizations : "status"

  organizations ||--|| organization_profiles : "profile"
  organizations ||--o{ organization_addresses : "addresses"
  organizations ||--o{ organization_members : "members"
  organizations ||--o{ organization_invitations : "invitations"
  organizations ||--o{ organization_join_requests : "join_requests"
  organizations ||--o{ organization_ownership_transfers : "ownership_transfers"
  organizations ||--o{ organization_domains : "domains"
  organizations ||--o{ organization_domain_policies : "domain_policies"
  organizations ||--o{ organization_teams : "teams"
  organizations ||--o{ organization_groups : "groups"
  organizations ||--o{ organization_hierarchies : "hierarchy"
  organizations ||--|| organization_settings : "settings"
  organizations ||--|| organization_tenant_configs : "tenant_config"
  organizations ||--o{ organization_custom_hostnames : "custom_hostnames"
  organizations ||--o{ organization_deletion_requests : "deletion_requests"

  organization_member_statuses ||--o{ organization_members : "member_status"
  organization_invitation_statuses ||--o{ organization_invitations : "invitation_status"
  organization_request_statuses ||--o{ organization_join_requests : "request_status"
  organization_request_statuses ||--o{ organization_ownership_transfers : "transfer_status"
  domain_verification_methods ||--o{ organization_domains : "method"
  domain_verification_statuses ||--o{ organization_domains : "verification_status"
  organization_domains ||--o| organization_domain_policies : "scoped_domain"

  organization_teams ||--o{ organization_teams : "sub_teams"
  organization_teams ||--o{ organization_team_members : "team_members"
  organization_members ||--o{ organization_team_members : "assigned_teams"

  organization_groups ||--o{ organization_group_members : "group_members"
  organization_members ||--o{ organization_group_members : "assigned_groups"

  organization_hierarchy_types ||--o{ organization_hierarchies : "hierarchy_type"

  organization_types {
    uuid id PK
    string code UK
    string name
  }

  organization_statuses {
    uuid id PK
    string code UK
    string name
  }

  organization_member_statuses {
    uuid id PK
    string code UK
    string name
  }

  organization_invitation_statuses {
    uuid id PK
    string code UK
    string name
  }

  organization_request_statuses {
    uuid id PK
    string code UK
    string name
  }

  domain_verification_methods {
    uuid id PK
    string code UK
    string name
  }

  domain_verification_statuses {
    uuid id PK
    string code UK
    string name
  }

  organization_hierarchy_types {
    uuid id PK
    string code UK
    string name
  }

  organizations {
    uuid id PK
    uuid owner_user_id FK
    uuid organization_type_id FK
    uuid organization_status_id FK
    string name
    string slug UK
  }

  organization_profiles {
    uuid id PK
    uuid organization_id FK, UK
    uuid logo_file_id FK
    uuid banner_file_id FK
    string legal_name
    string industry
  }

  organization_addresses {
    uuid id PK
    uuid organization_id FK
    string city
    string country_code
  }

  organization_members {
    uuid id PK
    uuid organization_id FK
    uuid user_id FK
    uuid role_id FK
    uuid member_status_id FK
    boolean is_owner
  }

  organization_invitations {
    uuid id PK
    uuid organization_id FK
    uuid role_id FK
    uuid invitation_status_id FK
    uuid invited_by_user_id FK
    string email
    string token_hash UK
  }

  organization_join_requests {
    uuid id PK
    uuid organization_id FK
    uuid user_id FK
    uuid request_status_id FK
  }

  organization_ownership_transfers {
    uuid id PK
    uuid organization_id FK
    uuid from_user_id FK
    uuid to_user_id FK
    uuid request_status_id FK
  }

  organization_domains {
    uuid id PK
    uuid organization_id FK
    uuid verification_method_id FK
    uuid verification_status_id FK
    string domain UK
    boolean is_primary
  }

  organization_domain_policies {
    uuid id PK
    uuid organization_id FK
    uuid organization_domain_id FK, UK
    uuid default_role_id FK
    string join_mode
  }

  organization_teams {
    uuid id PK
    uuid organization_id FK
    uuid parent_team_id FK
    string name
  }

  organization_team_members {
    uuid id PK
    uuid organization_team_id FK
    uuid organization_member_id FK
    string team_role
  }

  organization_groups {
    uuid id PK
    uuid organization_id FK
    string external_scim_id
    string name
  }

  organization_group_members {
    uuid id PK
    uuid organization_group_id FK
    uuid organization_member_id FK
  }

  organization_hierarchies {
    uuid id PK
    uuid parent_organization_id FK
    uuid child_organization_id FK
    uuid hierarchy_type_id FK
  }

  organization_settings {
    uuid organization_id PK, FK
    string default_locale
    string default_timezone
  }

  organization_tenant_configs {
    uuid organization_id PK, FK
    string isolation_tier
    string data_region
    uuid kms_encryption_key_id FK
  }

  organization_custom_hostnames {
    uuid id PK
    uuid organization_id FK
    string hostname UK
    string ssl_status
  }

  organization_deletion_requests {
    uuid id PK
    uuid organization_id FK
    uuid requested_by_user_id FK
    string status
    timestamp scheduled_purge_at
  }

```

```mermaid
flowchart TD
  subgraph Organizations [Fnd: Organizations]
    orgs_user_fks[organizations, organization_members, organization_invitations, organization_join_requests, organization_ownership_transfers, organization_deletion_requests]
    orgs_role_fks[organization_members, organization_invitations, organization_domain_policies]
    orgs_file_fks[organization_profiles.logo_file_id, banner_file_id]
    orgs_kms_fks[organization_tenant_configs.kms_encryption_key_id]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  subgraph Authorization [Fnd: Authorization]
    roles_pk[roles.id]
  end

  subgraph FileManagement [Utils: File Management]
    files_pk[files.id]
  end

  subgraph Security [Fnd: Security]
    kms_pk[encryption_keys.id]
  end

  orgs_user_fks -->|user_id / owner_user_id FK -> PK| users_pk
  orgs_role_fks -->|role_id / default_role_id FK -> PK| roles_pk
  orgs_file_fks -->|FK -> PK| files_pk
  orgs_kms_fks -->|FK -> PK| kms_pk

```
