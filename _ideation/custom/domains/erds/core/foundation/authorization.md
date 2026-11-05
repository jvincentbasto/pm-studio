# Authorization

## Section: Roles

### `Roles V1`

Basic Flat Roles

```mermaid
erDiagram
  roles ||--o{ user_roles : "granted_via"

  roles {
    uuid id PK
    string name UK
    text description
    timestamp created_at
  }

  user_roles {
    uuid id PK
    uuid user_id FK
    uuid role_id FK
    uuid assigned_by FK
    string status
    timestamp expires_at
    timestamp created_at
  }

```

```mermaid
flowchart TD
  subgraph Authorization [Fnd: Authorization]
    ur_user[user_roles.user_id]
    ur_assigner[user_roles.assigned_by]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  ur_user -->|FK -> PK| users_pk
  ur_assigner -->|FK -> PK| users_pk

```

### `Roles V2`

System Roles & Status Normalization

```mermaid
erDiagram
  roles ||--o{ user_roles : "granted_via"
  role_statuses ||--o{ user_roles : "classifies"

  roles {
    uuid id PK
    string system_role_code UK
    string name
    text description
    boolean is_system
    timestamp created_at
    timestamp updated_at
  }

  role_statuses {
    uuid id PK
    string system_status_code UK
    string name
  }

  user_roles {
    uuid id PK
    uuid user_id FK
    uuid role_id FK
    uuid role_status_id FK
    uuid assigned_by FK
    timestamp expires_at
    timestamp created_at
  }

```

```mermaid
flowchart TD
  subgraph Authorization [Fnd: Authorization]
    ur_user[user_roles.user_id]
    ur_assigner[user_roles.assigned_by]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  ur_user -->|FK -> PK| users_pk
  ur_assigner -->|FK -> PK| users_pk

```

## Section: Permissions

### `Permissions V1`

Direct User Permissions

```mermaid
erDiagram
  permissions ||--o{ user_permissions : "granted_via"

  permissions {
    uuid id PK
    string name UK
    string resource
    string action
    text description
    timestamp created_at
  }

  user_permissions {
    uuid id PK
    uuid user_id FK
    uuid permission_id FK
    uuid assigned_by FK
    string effect
    string status
    timestamp expires_at
    timestamp created_at
  }

```

```mermaid
flowchart TD
  subgraph Authorization [Fnd: Authorization]
    up_user[user_permissions.user_id]
    up_assigner[user_permissions.assigned_by]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  up_user -->|FK -> PK| users_pk
  up_assigner -->|FK -> PK| users_pk

```

### `Permissions V2`

Normalized Resource/Action Groups & Effects

```mermaid
erDiagram
  permission_resource_groups ||--o{ permission_resources : "groups"
  permission_action_groups ||--o{ permission_actions : "groups"
  permission_resources ||--o{ permissions : "defines_target"
  permission_actions ||--o{ permissions : "defines_verb"

  permissions ||--o{ user_permissions : "granted_via"
  permission_effects ||--o{ user_permissions : "allows_or_denies"
  permission_statuses ||--o{ user_permissions : "tracks_state"

  permission_resource_groups {
    uuid id PK
    string system_resource_group_code UK
    string name
  }

  permission_resources {
    uuid id PK
    uuid permission_resource_group_id FK
    string name UK
  }

  permission_action_groups {
    uuid id PK
    string system_action_group_code UK
    string name
  }

  permission_actions {
    uuid id PK
    uuid permission_action_group_id FK
    string name UK
  }

  permissions {
    uuid id PK
    uuid permission_resource_id FK
    uuid permission_action_id FK
    string name UK
    text description
    timestamp created_at
  }

  permission_effects {
    uuid id PK
    string system_effect_code UK
    string name
  }

  permission_statuses {
    uuid id PK
    string system_status_code UK
    string name
  }

  user_permissions {
    uuid id PK
    uuid user_id FK
    uuid permission_id FK
    uuid permission_effect_id FK
    uuid permission_status_id FK
    uuid assigned_by FK
    timestamp expires_at
    timestamp created_at
  }

```

```mermaid
flowchart TD
  subgraph Authorization [Fnd: Authorization]
    up_user[user_permissions.user_id]
    up_assigner[user_permissions.assigned_by]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  up_user -->|FK -> PK| users_pk
  up_assigner -->|FK -> PK| users_pk

```

### `Permissions V3`

Row-Level Data Scopes & Field-Level Security Masks

```mermaid
erDiagram
  permission_data_scopes ||--o{ permissions : "constrains_rows"
  permissions ||--o{ permission_field_masks : "restricts_columns"

  permission_data_scopes {
    uuid id PK
    string system_scope_code UK
    string name
    text description
  }

  permissions {
    uuid id PK
    uuid permission_resource_id FK
    uuid permission_action_id FK
    uuid permission_data_scope_id FK
    string name UK
  }

  permission_field_masks {
    uuid id PK
    uuid permission_id FK
    string field_name
    string mask_mode
    string mask_pattern
    timestamp created_at
  }

```

## Section: Permission Groups

### `Permission Groups V1`

Reusable Permission Bundles

```mermaid
erDiagram
  roles ||--o{ role_permission_groups : "receives"
  permission_groups ||--o{ role_permission_groups : "attached_to"
  permission_groups ||--o{ permission_group_permissions : "bundles"
  permissions ||--o{ permission_group_permissions : "included_in"

  roles {
    uuid id PK
    uuid organization_id FK
    string system_role_code
    string name
    text description
  }

  permissions {
    uuid id PK
    uuid permission_resource_id FK
    uuid permission_action_id FK
    string name UK
    text description
  }

  permission_groups {
    uuid id PK
    uuid organization_id FK
    string system_permission_group_code
    string name
    text description
    boolean is_system
    timestamp created_at
  }

  permission_group_permissions {
    uuid id PK
    uuid permission_group_id FK
    uuid permission_id FK
    uuid assigned_by FK
    timestamp assigned_at
  }

  role_permission_groups {
    uuid id PK
    uuid role_id FK
    uuid permission_group_id FK
    uuid assigned_by FK
    timestamp assigned_at
  }

```

```mermaid
flowchart TD
  subgraph Authorization [Fnd: Authorization]
    roles_org[roles.organization_id]
    pg_org[permission_groups.organization_id]
    pgp_assigner[permission_group_permissions.assigned_by]
    rpg_assigner[role_permission_groups.assigned_by]
  end

  subgraph Organizations [Fnd: Organizations]
    orgs_pk[organizations.id]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  roles_org -->|FK -> PK| orgs_pk
  pg_org -->|FK -> PK| orgs_pk
  pgp_assigner -->|FK -> PK| users_pk
  rpg_assigner -->|FK -> PK| users_pk

```

## Section: RBAC

### `RBAC V1`

Standard Role-Based Access Control

```mermaid
erDiagram
  roles ||--o{ user_roles : "assigned_to"
  role_statuses ||--o{ user_roles : "tracks"
  roles ||--o{ role_permissions : "grants"
  permissions ||--o{ role_permissions : "bound_to"
  permission_statuses ||--o{ role_permissions : "tracks"

  roles {
    uuid id PK
    string system_role_code UK
    string name
    text description
  }

  role_statuses {
    uuid id PK
    string system_status_code UK
    string name
  }

  permission_statuses {
    uuid id PK
    string system_status_code UK
    string name
  }

  permissions {
    uuid id PK
    uuid permission_resource_id FK
    uuid permission_action_id FK
    string name UK
    text description
  }

  user_roles {
    uuid id PK
    uuid user_id FK
    uuid role_id FK
    uuid role_status_id FK
    uuid assigned_by FK
    timestamp expires_at
    timestamp created_at
  }

  role_permissions {
    uuid id PK
    uuid role_id FK
    uuid permission_id FK
    uuid permission_status_id FK
    uuid assigned_by FK
    timestamp assigned_at
  }

```

```mermaid
flowchart TD
  subgraph Authorization [Fnd: Authorization]
    ur_user[user_roles.user_id]
    ur_assigner[user_roles.assigned_by]
    rp_assigner[role_permissions.assigned_by]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  ur_user -->|FK -> PK| users_pk
  ur_assigner -->|FK -> PK| users_pk
  rp_assigner -->|FK -> PK| users_pk

```

### `RBAC V2`

Multi-Tenant / Organization-Scoped RBAC

```mermaid
erDiagram
  roles ||--o{ user_roles : "assigned_to"
  role_statuses ||--o{ user_roles : "tracks"

  roles {
    uuid id PK
    uuid organization_id FK
    string system_role_code
    string name
    boolean is_system
    timestamp created_at
  }

  role_statuses {
    uuid id PK
    string system_status_code UK
    string name
  }

  user_roles {
    uuid id PK
    uuid organization_id FK
    uuid user_id FK
    uuid role_id FK
    uuid role_status_id FK
    uuid assigned_by FK
    timestamp expires_at
    timestamp created_at
  }

```

```mermaid
flowchart TD
  subgraph Authorization [Fnd: Authorization]
    roles_org[roles.organization_id]
    ur_org[user_roles.organization_id]
    ur_user[user_roles.user_id]
    ur_assigner[user_roles.assigned_by]
  end

  subgraph Organizations [Fnd: Organizations]
    orgs_pk[organizations.id]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  roles_org -->|FK -> PK| orgs_pk
  ur_org -->|FK -> PK| orgs_pk
  ur_user -->|FK -> PK| users_pk
  ur_assigner -->|FK -> PK| users_pk

```

### `RBAC V3`

Team & Organization Group Role Inheritance

```mermaid
erDiagram
  roles ||--o{ group_roles : "inherited_via_group"
  role_statuses ||--o{ group_roles : "tracks"

  roles {
    uuid id PK
    uuid organization_id FK
    string name
  }

  role_statuses {
    uuid id PK
    string system_status_code UK
    string name
  }

  group_roles {
    uuid id PK
    uuid organization_id FK
    uuid organization_group_id FK
    uuid role_id FK
    uuid role_status_id FK
    uuid assigned_by FK
    timestamp expires_at
    timestamp created_at
  }

```

```mermaid
flowchart TD
  subgraph Authorization [Fnd: Authorization]
    gr_org[group_roles.organization_id]
    gr_group[group_roles.organization_group_id]
    gr_assigner[group_roles.assigned_by]
  end

  subgraph Organizations [Fnd: Organizations]
    orgs_pk[organizations.id]
    org_groups_pk[organization_groups.id]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  gr_org -->|FK -> PK| orgs_pk
  gr_group -->|FK -> PK| org_groups_pk
  gr_assigner -->|FK -> PK| users_pk

```

## Section: Hiemrchy RBAC

### `Hiemrchy RBAC V1`

Role Inheritance DAG

```mermaid
erDiagram
  roles ||--o{ role_hierarchies : "parent_role"
  roles ||--o{ role_hierarchies : "child_role"
  roles ||--o{ role_permissions : "grants"
  permissions ||--o{ role_permissions : "bound_to"
  permission_statuses ||--o{ role_permissions : "tracks"

  roles {
    uuid id PK
    uuid organization_id FK
    string system_role_code
    string name
    text description
  }

  permissions {
    uuid id PK
    uuid permission_resource_id FK
    uuid permission_action_id FK
    string name UK
    text description
  }

  permission_statuses {
    uuid id PK
    string system_status_code UK
    string name
  }

  role_hierarchies {
    uuid id PK
    uuid parent_role_id FK
    uuid child_role_id FK
    uuid assigned_by FK
    string hierarchy_type
    timestamp assigned_at
  }

  role_permissions {
    uuid id PK
    uuid role_id FK
    uuid permission_id FK
    uuid permission_status_id FK
    uuid assigned_by FK
    timestamp assigned_at
  }

```

```mermaid
flowchart TD
  subgraph Authorization [Fnd: Authorization]
    roles_org[roles.organization_id]
    rh_assigner[role_hierarchies.assigned_by]
    rp_assigner[role_permissions.assigned_by]
  end

  subgraph Organizations [Fnd: Organizations]
    orgs_pk[organizations.id]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  roles_org -->|FK -> PK| orgs_pk
  rh_assigner -->|FK -> PK| users_pk
  rp_assigner -->|FK -> PK| users_pk

```

## Section: ABAC

### `ABAC V1`

Subject Attributes & Nested Boolean Policy Rules

```mermaid
erDiagram
  attribute_data_types ||--o{ attributes : "types"
  attributes ||--o{ user_attributes : "defines"

  policy_effects ||--o{ policies : "enforces"
  policy_statuses ||--o{ policies : "tracks"
  policies ||--o{ policy_attribute_groups : "contains"
  policy_attribute_groups ||--o{ policy_attribute_groups : "nests"
  policy_attribute_groups ||--o{ policy_attributes : "evaluates"
  attributes ||--o{ policy_attributes : "inspected_by"
  policy_operators ||--o{ policy_attributes : "compares_with"
  policy_operator_groups ||--o{ policy_operators : "categorizes"

  attribute_data_types {
    uuid id PK
    string system_data_type_code UK
    string name
  }

  attributes {
    uuid id PK
    uuid organization_id FK
    uuid attribute_data_type_id FK
    string name
    text description
    timestamp created_at
  }

  user_attributes {
    uuid id PK
    uuid user_id FK
    uuid attribute_id FK
    uuid assigned_by FK
    jsonb value
    timestamp assigned_at
  }

  policy_effects {
    uuid id PK
    string system_effect_code UK
    string name
  }

  policy_statuses {
    uuid id PK
    string system_status_code UK
    string name
  }

  policies {
    uuid id PK
    uuid organization_id FK
    uuid policy_effect_id FK
    uuid policy_status_id FK
    string name
    string combining_algorithm
    int priority
    text description
    timestamp created_at
  }

  policy_operator_groups {
    uuid id PK
    string name UK
  }

  policy_operators {
    uuid id PK
    uuid policy_operator_group_id FK
    string system_operator_code UK
    string name
    string symbol
  }

  policy_attribute_groups {
    uuid id PK
    uuid policy_id FK
    uuid parent_id FK
    string logical_operator
  }

  policy_attributes {
    uuid id PK
    uuid policy_attribute_group_id FK
    uuid attribute_id FK
    uuid policy_operator_id FK
    jsonb value
  }

```

```mermaid
flowchart TD
  subgraph Authorization [Fnd: Authorization]
    attr_org[attributes.organization_id]
    pol_org[policies.organization_id]
    ua_user[user_attributes.user_id]
    ua_assigner[user_attributes.assigned_by]
  end

  subgraph Organizations [Fnd: Organizations]
    orgs_pk[organizations.id]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  attr_org -->|FK -> PK| orgs_pk
  pol_org -->|FK -> PK| orgs_pk
  ua_user -->|FK -> PK| users_pk
  ua_assigner -->|FK -> PK| users_pk

```

### `ABAC V2`

Resource & Environment Attributes

```mermaid
erDiagram
  attributes ||--o{ resource_attributes : "describes"
  attributes ||--o{ policy_attributes : "compares"

  attributes {
    uuid id PK
    uuid organization_id FK
    uuid attribute_data_type_id FK
    string attribute_scope
    string name
  }

  resource_attributes {
    uuid id PK
    uuid organization_id FK
    string resource_type
    uuid resource_id
    uuid attribute_id FK
    jsonb value
    timestamp updated_at
  }

  policy_attributes {
    uuid id PK
    uuid policy_attribute_group_id FK
    uuid attribute_id FK
    uuid policy_operator_id FK
    string comparison_target
    jsonb value
  }

```

```mermaid
flowchart TD
  subgraph Authorization [Fnd: Authorization]
    attr_org[attributes.organization_id]
    ra_org[resource_attributes.organization_id]
  end

  subgraph Organizations [Fnd: Organizations]
    orgs_pk[organizations.id]
  end

  attr_org -->|FK -> PK| orgs_pk
  ra_org -->|FK -> PK| orgs_pk

```

## Section: PBAC

### `PBAC V1`

Policy Rules on Permissions

```mermaid
erDiagram
  policies ||--o{ policy_rules : "defines"
  permissions ||--o{ policy_rules : "governed_by"
  policy_effects ||--o{ policy_rules : "applies"
  policy_effects ||--o{ policies : "default_effect"
  policy_statuses ||--o{ policies : "tracks"

  permissions {
    uuid id PK
    uuid permission_resource_id FK
    uuid permission_action_id FK
    string name UK
  }

  policy_effects {
    uuid id PK
    string system_effect_code UK
    string name
  }

  policy_statuses {
    uuid id PK
    string system_status_code UK
    string name
  }

  policies {
    uuid id PK
    uuid organization_id FK
    uuid policy_effect_id FK
    uuid policy_status_id FK
    string name
    string combining_algorithm
    int priority
    text description
  }

  policy_rules {
    uuid id PK
    uuid policy_id FK
    uuid permission_id FK
    uuid policy_effect_id FK
    int priority
  }

```

```mermaid
flowchart TD
  subgraph Authorization [Fnd: Authorization]
    pol_org[policies.organization_id]
  end

  subgraph Organizations [Fnd: Organizations]
    orgs_pk[organizations.id]
  end

  pol_org -->|FK -> PK| orgs_pk

```

### `PBAC V2`

Policy Assignments to Users, Roles & Organizations

```mermaid
erDiagram
  policies ||--o{ policy_assignments : "bound_via"
  roles ||--o{ policy_assignments : "assigned_to_role"
  policy_statuses ||--o{ policy_assignments : "tracks"

  roles {
    uuid id PK
    uuid organization_id FK
    string name
  }

  policies {
    uuid id PK
    uuid organization_id FK
    string name
  }

  policy_statuses {
    uuid id PK
    string system_status_code UK
    string name
  }

  policy_assignments {
    uuid id PK
    uuid policy_id FK
    uuid organization_id FK
    uuid role_id FK
    uuid user_id FK
    uuid policy_status_id FK
    uuid assigned_by FK
    timestamp assigned_at
    timestamp expires_at
  }

```

```mermaid
flowchart TD
  subgraph Authorization [Fnd: Authorization]
    pa_org[policy_assignments.organization_id]
    pa_user[policy_assignments.user_id]
    pa_assigner[policy_assignments.assigned_by]
  end

  subgraph Organizations [Fnd: Organizations]
    orgs_pk[organizations.id]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  pa_org -->|FK -> PK| orgs_pk
  pa_user -->|FK -> PK| users_pk
  pa_assigner -->|FK -> PK| users_pk

```

## Section: ReBAC

### `ReBAC V1`

Relationship Tuples & Relation-Based Permissions

```mermaid
erDiagram
  relation_statuses ||--o{ relation_types : "tracks"
  relation_statuses ||--o{ relation_resource_types : "tracks"
  relation_statuses ||--o{ relation_resource_associations : "tracks"

  relation_types ||--o{ relation_resource_associations : "links_via"
  relation_types ||--o{ relation_resource_associations : "subject_set_relation"
  relation_resource_types ||--o{ relation_resource_associations : "source_type"
  relation_resource_types ||--o{ relation_resource_associations : "target_type"

  relation_types ||--o{ relation_resource_constraints : "constrains"
  relation_resource_types ||--o{ relation_resource_constraints : "allowed_source"
  relation_resource_types ||--o{ relation_resource_constraints : "allowed_target"

  relation_types ||--o{ relation_type_permissions : "grants"
  permissions ||--o{ relation_type_permissions : "unlocked_by"
  relation_effects ||--o{ relation_type_permissions : "applies"

  permissions {
    uuid id PK
    uuid permission_resource_id FK
    uuid permission_action_id FK
    string name UK
  }

  relation_effects {
    uuid id PK
    string system_effect_code UK
    string name
  }

  relation_statuses {
    uuid id PK
    string system_status_code UK
    string name
  }

  relation_types {
    uuid id PK
    uuid relation_status_id FK
    string system_relation_type_code UK
    string name
    text description
  }

  relation_resource_types {
    uuid id PK
    uuid relation_status_id FK
    string system_resource_type_code UK
    string name
    text description
  }

  relation_resource_constraints {
    uuid id PK
    uuid relation_type_id FK
    uuid source_resource_type_id FK
    uuid target_resource_type_id FK
    uuid relation_status_id FK
    boolean allowed
  }

  relation_resource_associations {
    uuid id PK
    uuid organization_id FK
    uuid relation_type_id FK
    uuid source_resource_type_id FK
    uuid source_resource_id
    uuid source_relation_type_id FK
    uuid target_resource_type_id FK
    uuid target_resource_id
    uuid relation_status_id FK
    timestamp expires_at
    timestamp created_at
  }

  relation_type_permissions {
    uuid id PK
    uuid relation_type_id FK
    uuid permission_id FK
    uuid relation_effect_id FK
    uuid relation_status_id FK
    int priority
  }

```

```mermaid
flowchart TD
  subgraph Authorization [Fnd: Authorization]
    rra_org[relation_resource_associations.organization_id]
  end

  subgraph Organizations [Fnd: Organizations]
    orgs_pk[organizations.id]
  end

  rra_org -->|FK -> PK| orgs_pk

```

### `ReBAC V2`

Transitive Relation Inheritance / Tuple-to-Userset

```mermaid
erDiagram
  relation_types ||--o{ relation_inheritance_rules : "parent_relation"
  relation_types ||--o{ relation_inheritance_rules : "derived_relation"
  relation_resource_types ||--o{ relation_inheritance_rules : "via_resource_type"

  relation_types {
    uuid id PK
    string name UK
  }

  relation_resource_types {
    uuid id PK
    string name UK
  }

  relation_inheritance_rules {
    uuid id PK
    uuid parent_relation_type_id FK
    uuid via_resource_type_id FK
    uuid derived_relation_type_id FK
    boolean enabled
  }

```

## Section: Delegation, Elevation & Governance

### `Delegation & Elevation V1`

Temporary Role Delegation & Just-in-Time Elevation

```mermaid
erDiagram
  roles ||--o{ role_delegations : "delegated_role"
  roles ||--o{ privilege_elevation_requests : "target_role"
  elevation_statuses ||--o{ role_delegations : "tracks"
  elevation_statuses ||--o{ privilege_elevation_requests : "tracks"

  roles {
    uuid id PK
    uuid organization_id FK
    string name
  }

  elevation_statuses {
    uuid id PK
    string system_status_code UK
    string name
  }

  role_delegations {
    uuid id PK
    uuid organization_id FK
    uuid delegator_user_id FK
    uuid delegatee_user_id FK
    uuid role_id FK
    uuid elevation_status_id FK
    text reason
    timestamp starts_at
    timestamp expires_at
    timestamp revoked_at
    timestamp created_at
  }

  privilege_elevation_requests {
    uuid id PK
    uuid organization_id FK
    uuid user_id FK
    uuid role_id FK
    uuid elevation_status_id FK
    uuid approved_by FK
    uuid revoked_by FK
    text justification
    text rejection_reason
    timestamp activated_at
    timestamp expires_at
    timestamp revoked_at
    timestamp created_at
  }

```

```mermaid
flowchart TD
  subgraph Authorization [Fnd: Authorization]
    rd_org[role_delegations.organization_id]
    per_org[privilege_elevation_requests.organization_id]
    rd_users[role_delegations.delegator_user_id, delegatee_user_id]
    per_users[privilege_elevation_requests.user_id, approved_by, revoked_by]
  end

  subgraph Organizations [Fnd: Organizations]
    orgs_pk[organizations.id]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  rd_org -->|FK -> PK| orgs_pk
  per_org -->|FK -> PK| orgs_pk
  rd_users -->|FK -> PK| users_pk
  per_users -->|FK -> PK| users_pk

```

### `Governance & SoD V1`

Separation of Duties (Toxic Role Conflict Prevention)

```mermaid
erDiagram
  sod_policies ||--o{ sod_policy_roles : "restricts"
  roles ||--o{ sod_policy_roles : "participates_in"

  roles {
    uuid id PK
    uuid organization_id FK
    string name
  }

  sod_policies {
    uuid id PK
    uuid organization_id FK
    string name
    text description
    string enforcement_mode
    boolean enabled
    timestamp created_at
  }

  sod_policy_roles {
    uuid id PK
    uuid sod_policy_id FK
    uuid role_id FK
  }

```

```mermaid
flowchart TD
  subgraph Authorization [Fnd: Authorization]
    sod_org[sod_policies.organization_id]
  end

  subgraph Organizations [Fnd: Organizations]
    orgs_pk[organizations.id]
  end

  sod_org -->|FK -> PK| orgs_pk

```

### `Access Reviews V1`

Periodic Access Certification Campaigns

```mermaid
erDiagram
  access_review_campaigns ||--o{ access_review_items : "audits"
  user_roles ||--o{ access_review_items : "reviews_role"
  user_permissions ||--o{ access_review_items : "reviews_permission"
  policy_assignments ||--o{ access_review_items : "reviews_policy"

  user_roles {
    uuid id PK
    uuid user_id FK
    uuid role_id FK
  }

  user_permissions {
    uuid id PK
    uuid user_id FK
    uuid permission_id FK
  }

  policy_assignments {
    uuid id PK
    uuid user_id FK
    uuid policy_id FK
  }

  access_review_campaigns {
    uuid id PK
    uuid organization_id FK
    uuid created_by FK
    string name
    string status
    timestamp starts_at
    timestamp due_at
    timestamp completed_at
  }

  access_review_items {
    uuid id PK
    uuid campaign_id FK
    uuid subject_user_id FK
    uuid reviewer_user_id FK
    uuid user_role_id FK
    uuid user_permission_id FK
    uuid policy_assignment_id FK
    string decision
    text reviewer_comment
    timestamp decided_at
  }

```

```mermaid
flowchart TD
  subgraph Authorization [Fnd: Authorization]
    arc_org[access_review_campaigns.organization_id]
    arc_creator[access_review_campaigns.created_by]
    ari_users[access_review_items.subject_user_id, reviewer_user_id]
  end

  subgraph Organizations [Fnd: Organizations]
    orgs_pk[organizations.id]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  arc_org -->|FK -> PK| orgs_pk
  arc_creator -->|FK -> PK| users_pk
  ari_users -->|FK -> PK| users_pk

```

## Section: Authorization Engine

### `Authorization Engine V1`

Policy Decision Point (PDP) & Evaluation Trace

```mermaid
erDiagram
  engine_decision_strategies ||--o{ engine_decision_rules : "configures"
  engine_decision_strategies ||--o{ engine_decisions : "resolved_by"
  engine_decision_methods ||--o{ engine_decisions : "evaluated_via"
  engine_decision_providers ||--o{ engine_decisions : "executed_by"
  engine_decision_requests ||--|| engine_decisions : "produces"
  policies ||--o{ engine_decisions : "matched_policy"

  policies {
    uuid id PK
    string name
  }

  engine_decision_strategies {
    uuid id PK
    string name UK
  }

  engine_decision_methods {
    uuid id PK
    string name UK
  }

  engine_decision_providers {
    uuid id PK
    string name UK
  }

  engine_decision_rules {
    uuid id PK
    uuid decision_strategy_id FK
    text description
    int priority
    boolean enabled
    boolean stop_on_match
  }

  engine_decision_requests {
    uuid id PK
    uuid organization_id FK
    uuid requested_by FK
    string subject_type
    uuid subject_id
    string resource
    uuid resource_id
    string action
    jsonb context
    timestamp requested_at
  }

  engine_decisions {
    uuid id PK
    uuid engine_request_id FK
    uuid decision_strategy_id FK
    uuid decision_method_id FK
    uuid decision_provider_id FK
    uuid matched_policy_id FK
    string decision
    text deny_reason
    int execution_time_ms
    timestamp evaluated_at
  }

```

```mermaid
flowchart TD
  subgraph Authorization [Fnd: Authorization]
    edr_org[engine_decision_requests.organization_id]
    edr_user[engine_decision_requests.requested_by]
  end

  subgraph Organizations [Fnd: Organizations]
    orgs_pk[organizations.id]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  edr_org -->|FK -> PK| orgs_pk
  edr_user -->|FK -> PK| users_pk

```

### `Authorization Engine V2`

Context-Aware Decision Cache & Versioning

```mermaid
erDiagram
  engine_decision_cache {
    uuid id PK
    uuid organization_id FK
    string subject_type
    uuid subject_id
    string resource
    uuid resource_id
    string action
    string context_hash
    string decision
    bigint resource_version
    timestamp cached_at
    timestamp expires_at
  }

```

```mermaid
flowchart TD
  subgraph Authorization [Fnd: Authorization]
    edc_org[engine_decision_cache.organization_id]
  end

  subgraph Organizations [Fnd: Organizations]
    orgs_pk[organizations.id]
  end

  edc_org -->|FK -> PK| orgs_pk

```

## Section: Table Classification Summary

### `Base/Entity Tables V1`

```mermaid
flowchart TD
  subgraph RolesAndPermissions [Roles, Permissions & Scopes]
    direction TB
    roles
    permissions
    permission_groups
    permission_field_masks
  end

  subgraph AttributeAndPolicy [ABAC & PBAC Entities]
    direction TB
    attributes
    policies
    policy_attribute_groups
  end

  subgraph ReBACAndGovernance [ReBAC & Governance Entities]
    direction TB
    relation_types
    relation_resource_types
    sod_policies
    access_review_campaigns
  end

  subgraph DecisionEngine [PDP Engine & Cache]
    direction TB
    engine_decision_rules
    engine_decision_requests
    engine_decisions
    engine_decision_cache
  end

```

### `Lookup Tables V1`

```mermaid
flowchart TD
  subgraph PermissionLookups [Permission & Status Lookups]
    direction TB
    role_statuses
    permission_resource_groups
    permission_resources
    permission_action_groups
    permission_actions
    permission_effects
    permission_statuses
    permission_data_scopes
  end

  subgraph PolicyAndAttributeLookups [ABAC & PBAC Lookups]
    direction TB
    attribute_data_types
    policy_effects
    policy_statuses
    policy_operator_groups
    policy_operators
  end

  subgraph ReBACElevationAndEngineLookups [ReBAC, Elevation & Engine Lookups]
    direction TB
    relation_effects
    relation_statuses
    elevation_statuses
    engine_decision_strategies
    engine_decision_methods
    engine_decision_providers
  end

```

### `Junction Tables V1`

```mermaid
flowchart TD
  subgraph RBACJunctions [RBAC & Bundle Junctions]
    direction TB
    user_roles
    group_roles
    user_permissions
    role_permissions
    role_hierarchies
    permission_group_permissions
    role_permission_groups
  end

  subgraph ABACAndPBACJunctions [ABAC & PBAC Junctions]
    direction TB
    user_attributes
    resource_attributes
    policy_attributes
    policy_rules
    policy_assignments
  end

  subgraph ReBACAndGovernanceJunctions [ReBAC, Delegation & Governance Junctions]
    direction TB
    relation_resource_constraints
    relation_resource_associations
    relation_type_permissions
    relation_inheritance_rules
    role_delegations
    privilege_elevation_requests
    sod_policy_roles
    access_review_items
  end

```

## Section: Final

### `Final V1`

Complete Enterprise Hybrid Authorization ERD: RBAC + ABAC + PBAC + ReBAC + Governance + PDP

```mermaid
erDiagram
  roles ||--o{ user_roles : "assigned"
  roles ||--o{ group_roles : "group_assigned"
  roles ||--o{ role_permissions : "grants_perm"
  roles ||--o{ role_permission_groups : "grants_group"
  roles ||--o{ role_hierarchies : "inherits"
  roles ||--o{ policy_assignments : "bound_policy"
  roles ||--o{ role_delegations : "delegated"
  roles ||--o{ privilege_elevation_requests : "elevated"
  roles ||--o{ sod_policy_roles : "constrained_by"
  role_statuses ||--o{ user_roles : "status"
  role_statuses ||--o{ group_roles : "status"

  permission_resource_groups ||--o{ permission_resources : "groups"
  permission_action_groups ||--o{ permission_actions : "groups"
  permission_resources ||--o{ permissions : "target"
  permission_actions ||--o{ permissions : "action"
  permission_data_scopes ||--o{ permissions : "row_scope"

  permissions ||--o{ permission_field_masks : "column_mask"
  permissions ||--o{ user_permissions : "direct"
  permissions ||--o{ role_permissions : "via_role"
  permissions ||--o{ permission_group_permissions : "via_group"
  permissions ||--o{ policy_rules : "via_policy"
  permissions ||--o{ relation_type_permissions : "via_relation"
  permission_groups ||--o{ permission_group_permissions : "contains"
  permission_groups ||--o{ role_permission_groups : "attached"
  permission_effects ||--o{ user_permissions : "effect"
  permission_statuses ||--o{ user_permissions : "status"
  permission_statuses ||--o{ role_permissions : "status"

  attribute_data_types ||--o{ attributes : "types"
  attributes ||--o{ user_attributes : "user_val"
  attributes ||--o{ resource_attributes : "resource_val"
  attributes ||--o{ policy_attributes : "policy_cond"

  policies ||--o{ policy_rules : "has_rule"
  policies ||--o{ policy_assignments : "assigned"
  policies ||--o{ policy_attribute_groups : "has_condition_group"
  policies ||--o{ engine_decisions : "matched_by"
  policy_attribute_groups ||--o{ policy_attribute_groups : "nests"
  policy_attribute_groups ||--o{ policy_attributes : "contains"
  policy_operators ||--o{ policy_attributes : "operator"
  policy_operator_groups ||--o{ policy_operators : "groups"
  policy_effects ||--o{ policies : "effect"
  policy_effects ||--o{ policy_rules : "rule_effect"
  policy_statuses ||--o{ policies : "status"
  policy_statuses ||--o{ policy_assignments : "status"

  relation_types ||--o{ relation_resource_associations : "tuple_rel"
  relation_types ||--o{ relation_resource_constraints : "constrains"
  relation_types ||--o{ relation_type_permissions : "grants"
  relation_types ||--o{ relation_inheritance_rules : "derives"
  relation_resource_types ||--o{ relation_resource_associations : "entity_type"
  relation_resource_types ||--o{ relation_resource_constraints : "validates"
  relation_resource_types ||--o{ relation_inheritance_rules : "traverses"
  relation_effects ||--o{ relation_type_permissions : "effect"
  relation_statuses ||--o{ relation_resource_associations : "status"

  elevation_statuses ||--o{ role_delegations : "status"
  elevation_statuses ||--o{ privilege_elevation_requests : "status"
  sod_policies ||--o{ sod_policy_roles : "restricts"
  access_review_campaigns ||--o{ access_review_items : "audits"
  user_roles ||--o{ access_review_items : "reviewed"
  user_permissions ||--o{ access_review_items : "reviewed"
  policy_assignments ||--o{ access_review_items : "reviewed"

  engine_decision_strategies ||--o{ engine_decision_rules : "strategy"
  engine_decision_strategies ||--o{ engine_decisions : "strategy"
  engine_decision_methods ||--o{ engine_decisions : "method"
  engine_decision_providers ||--o{ engine_decisions : "provider"
  engine_decision_requests ||--|| engine_decisions : "evaluates"

  roles {
    uuid id PK
    uuid organization_id FK
    string name
  }

  role_statuses {
    uuid id PK
    string name
  }

  user_roles {
    uuid id PK
    uuid organization_id FK
    uuid user_id FK
    uuid role_id FK
    uuid role_status_id FK
    timestamp expires_at
  }

  group_roles {
    uuid id PK
    uuid organization_id FK
    uuid organization_group_id FK
    uuid role_id FK
    uuid role_status_id FK
  }

  permission_resource_groups {
    uuid id PK
    string name
  }

  permission_resources {
    uuid id PK
    uuid permission_resource_group_id FK
    string name UK
  }

  permission_action_groups {
    uuid id PK
    string name
  }

  permission_actions {
    uuid id PK
    uuid permission_action_group_id FK
    string name UK
  }

  permission_data_scopes {
    uuid id PK
    string system_scope_code UK
    string name
  }

  permissions {
    uuid id PK
    uuid permission_resource_id FK
    uuid permission_action_id FK
    uuid permission_data_scope_id FK
    string name UK
  }

  permission_field_masks {
    uuid id PK
    uuid permission_id FK
    string field_name
    string mask_mode
  }

  permission_effects {
    uuid id PK
    string name
  }

  permission_statuses {
    uuid id PK
    string name
  }

  user_permissions {
    uuid id PK
    uuid user_id FK
    uuid permission_id FK
    uuid permission_effect_id FK
    uuid permission_status_id FK
  }

  permission_groups {
    uuid id PK
    uuid organization_id FK
    string name
  }

  permission_group_permissions {
    uuid id PK
    uuid permission_group_id FK
    uuid permission_id FK
  }

  role_permission_groups {
    uuid id PK
    uuid role_id FK
    uuid permission_group_id FK
  }

  role_permissions {
    uuid id PK
    uuid role_id FK
    uuid permission_id FK
    uuid permission_status_id FK
  }

  role_hierarchies {
    uuid id PK
    uuid parent_role_id FK
    uuid child_role_id FK
  }

  attribute_data_types {
    uuid id PK
    string name
  }

  attributes {
    uuid id PK
    uuid organization_id FK
    uuid attribute_data_type_id FK
    string name
  }

  user_attributes {
    uuid id PK
    uuid user_id FK
    uuid attribute_id FK
    jsonb value
  }

  resource_attributes {
    uuid id PK
    uuid organization_id FK
    string resource_type
    uuid resource_id
    uuid attribute_id FK
    jsonb value
  }

  policy_effects {
    uuid id PK
    string name
  }

  policy_statuses {
    uuid id PK
    string name
  }

  policies {
    uuid id PK
    uuid organization_id FK
    uuid policy_effect_id FK
    uuid policy_status_id FK
    string name
    string combining_algorithm
    int priority
  }

  policy_operator_groups {
    uuid id PK
    string name
  }

  policy_operators {
    uuid id PK
    uuid policy_operator_group_id FK
    string symbol
  }

  policy_attribute_groups {
    uuid id PK
    uuid policy_id FK
    uuid parent_id FK
    string logical_operator
  }

  policy_attributes {
    uuid id PK
    uuid policy_attribute_group_id FK
    uuid attribute_id FK
    uuid policy_operator_id FK
    jsonb value
  }

  policy_rules {
    uuid id PK
    uuid policy_id FK
    uuid permission_id FK
    uuid policy_effect_id FK
    int priority
  }

  policy_assignments {
    uuid id PK
    uuid policy_id FK
    uuid organization_id FK
    uuid role_id FK
    uuid user_id FK
    uuid policy_status_id FK
  }

  relation_effects {
    uuid id PK
    string name
  }

  relation_statuses {
    uuid id PK
    string name
  }

  relation_types {
    uuid id PK
    string name UK
  }

  relation_resource_types {
    uuid id PK
    string name UK
  }

  relation_resource_constraints {
    uuid id PK
    uuid relation_type_id FK
    uuid source_resource_type_id FK
    uuid target_resource_type_id FK
    boolean allowed
  }

  relation_resource_associations {
    uuid id PK
    uuid organization_id FK
    uuid relation_type_id FK
    uuid source_resource_type_id FK
    uuid source_resource_id
    uuid source_relation_type_id FK
    uuid target_resource_type_id FK
    uuid target_resource_id
    uuid relation_status_id FK
  }

  relation_type_permissions {
    uuid id PK
    uuid relation_type_id FK
    uuid permission_id FK
    uuid relation_effect_id FK
  }

  relation_inheritance_rules {
    uuid id PK
    uuid parent_relation_type_id FK
    uuid via_resource_type_id FK
    uuid derived_relation_type_id FK
  }

  elevation_statuses {
    uuid id PK
    string name
  }

  role_delegations {
    uuid id PK
    uuid organization_id FK
    uuid delegator_user_id FK
    uuid delegatee_user_id FK
    uuid role_id FK
    uuid elevation_status_id FK
    timestamp expires_at
  }

  privilege_elevation_requests {
    uuid id PK
    uuid organization_id FK
    uuid user_id FK
    uuid role_id FK
    uuid elevation_status_id FK
    timestamp expires_at
  }

  sod_policies {
    uuid id PK
    uuid organization_id FK
    string name
    string enforcement_mode
  }

  sod_policy_roles {
    uuid id PK
    uuid sod_policy_id FK
    uuid role_id FK
  }

  access_review_campaigns {
    uuid id PK
    uuid organization_id FK
    uuid created_by FK
    string name
    string status
  }

  access_review_items {
    uuid id PK
    uuid campaign_id FK
    uuid subject_user_id FK
    uuid reviewer_user_id FK
    uuid user_role_id FK
    uuid user_permission_id FK
    uuid policy_assignment_id FK
    string decision
  }

  engine_decision_strategies {
    uuid id PK
    string name UK
  }

  engine_decision_methods {
    uuid id PK
    string name UK
  }

  engine_decision_providers {
    uuid id PK
    string name UK
  }

  engine_decision_rules {
    uuid id PK
    uuid decision_strategy_id FK
    int priority
  }

  engine_decision_requests {
    uuid id PK
    uuid organization_id FK
    uuid requested_by FK
    string subject_type
    uuid subject_id
    string resource
    string action
  }

  engine_decisions {
    uuid id PK
    uuid engine_request_id FK
    uuid matched_policy_id FK
    string decision
  }

  engine_decision_cache {
    uuid id PK
    uuid organization_id FK
    string subject_type
    uuid subject_id
    string resource
    string action
    string context_hash
    string decision
  }

```

```mermaid
flowchart TD
  subgraph Authorization [Fnd: Authorization]
    authz_user_fks[user_roles, user_permissions, user_attributes, policy_assignments, role_delegations, privilege_elevation_requests, access_review_campaigns, access_review_items, engine_decision_requests]
    authz_org_fks[roles, user_roles, group_roles, permission_groups, attributes, resource_attributes, policies, policy_assignments, relation_resource_associations, role_delegations, privilege_elevation_requests, sod_policies, access_review_campaigns, engine_decision_requests, engine_decision_cache]
    authz_group_fks[group_roles.organization_group_id]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  subgraph Organizations [Fnd: Organizations]
    orgs_pk[organizations.id]
    org_groups_pk[organization_groups.id]
  end

  authz_user_fks -->|user_id / assigned_by FK -> PK| users_pk
  authz_org_fks -->|organization_id FK -> PK| orgs_pk
  authz_group_fks -->|FK -> PK| org_groups_pk

```
