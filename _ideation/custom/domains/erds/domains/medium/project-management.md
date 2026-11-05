# Project Management

## Section: Workspaces, Projects & Membership

### `Projects, Boards & Team Roles V1`

```mermaid
erDiagram
  workspaces {
    uuid id PK
    uuid organization_id FK
    varchar name
    varchar slug UK
    boolean is_active
    timestamp created_at
  }

  projects {
    uuid id PK
    uuid workspace_id FK
    uuid lead_user_id FK
    varchar project_key UK
    varchar name
    text description
    varchar methodology "KANBAN, SCRUM, WATERFALL, HYBRID"
    varchar status "PLANNED, ACTIVE, ON_HOLD, COMPLETED, ARCHIVED"
    date start_date
    date target_end_date
    timestamp created_at
  }

  project_members {
    uuid project_id PK, FK
    uuid user_id PK, FK
    varchar project_role "ADMIN, MAINTAINER, CONTRIBUTOR, VIEWER"
    timestamp joined_at
  }

  workflow_stages {
    uuid id PK
    uuid project_id FK
    varchar name
    varchar stage_category "TODO, IN_PROGRESS, REVIEW, DONE"
    integer sort_order
    integer wip_limit
  }

  workspaces ||--o{ projects : "contains"
  projects ||--|{ project_members : "staffed by"
  projects ||--|{ workflow_stages : "defines pipeline"

```

```mermaid
flowchart TD
  %% FK (related) -> PK (unrelated/cross-domain)
  subgraph Fnd ["Core Foundation (Fnd)"]
    organizations["organizations (id)"]
    users["users (id)"]
    roles["roles (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    audit_logs["audit_logs (id)"]
  end

  workspaces_org["workspaces.organization_id"] --> organizations
  projects_lead["projects.lead_user_id"] --> users
  project_members_user["project_members.user_id"] --> users
  project_members_role["project_members.project_role"] -.-> roles
  projects_audit["projects.id"] -.-> audit_logs

```

## Section: Work Breakdown, Tasks & Collaboration

### `Tasks, Subtasks, Checklists & Comments V1`

```mermaid
erDiagram
  tasks {
    uuid id PK
    uuid project_id FK
    uuid stage_id FK
    uuid parent_task_id FK
    uuid reporter_user_id FK
    uuid assignee_user_id FK
    varchar task_key UK
    varchar title
    text description_markdown
    varchar issue_type "EPIC, STORY, TASK, BUG, SUBTASK"
    varchar priority "LOWEST, LOW, MEDIUM, HIGH, CRITICAL"
    decimal story_points
    decimal estimated_hours
    date due_date
    integer rank_order
    timestamp completed_at
    timestamp created_at
  }

  task_checklist_items {
    uuid id PK
    uuid task_id FK
    varchar label
    boolean is_checked
    integer sort_order
  }

  task_comments {
    uuid id PK
    uuid task_id FK
    uuid author_user_id FK
    text body_markdown
    timestamp created_at
    timestamp edited_at
  }

  task_attachments {
    uuid id PK
    uuid task_id FK
    uuid file_id FK
    uuid uploaded_by_user_id FK
    timestamp uploaded_at
  }

  tasks ||--o{ tasks : "decomposes into"
  tasks ||--o{ task_checklist_items : "tracks items"
  tasks ||--o{ task_comments : "discussed in"
  tasks ||--o{ task_attachments : "references"

```

```mermaid
flowchart TD
  %% FK (related) -> PK (unrelated/cross-domain)
  subgraph Fnd ["Core Foundation (Fnd)"]
    users["users (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    files["files (id)"]
    notifications["notifications (id)"]
    taxonomies["taxonomies (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    search_indexes["search_indexes (id)"]
  end

  tasks_rep["tasks.reporter_user_id"] --> users
  tasks_assg["tasks.assignee_user_id"] --> users
  task_comments_author["task_comments.author_user_id"] --> users
  task_attachments_file["task_attachments.file_id"] --> files
  task_attachments_user["task_attachments.uploaded_by_user_id"] --> users
  tasks_tax["tasks.issue_type"] -.-> taxonomies
  tasks_notif["tasks.id"] -.-> notifications
  tasks_search["tasks.id"] -.-> search_indexes

```

## Section: Agile Sprints, Milestones & Dependencies

### `Sprints, Releases & Task Dependency Graphs V1`

```mermaid
erDiagram
  sprints {
    uuid id PK
    uuid project_id FK
    varchar name
    text goal
    varchar status "FUTURE, ACTIVE, CLOSED"
    timestamp start_at
    timestamp end_at
    timestamp closed_at
  }

  sprint_tasks {
    uuid sprint_id PK, FK
    uuid task_id PK, FK
    timestamp added_at
    boolean is_carryover
  }

  milestones {
    uuid id PK
    uuid project_id FK
    varchar name
    text description
    date target_date
    varchar status "OPEN, AT_RISK, ACHIEVED, MISSED"
  }

  task_dependencies {
    uuid id PK
    uuid predecessor_task_id FK
    uuid successor_task_id FK
    varchar dependency_type "FINISH_TO_START, START_TO_START, FINISH_TO_FINISH, BLOCKS"
    integer lag_days
  }

  sprints ||--o{ sprint_tasks : "commits"
  milestones ||--o{ tasks : "gates"

```

```mermaid
flowchart TD
  %% FK (related) -> PK (unrelated/cross-domain)
  subgraph Ext ["Optional Extensions (Ext)"]
    schedules["schedules (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    notifications["notifications (id)"]
  end

  sprints_sched["sprints.id"] -.-> schedules
  milestones_notif["milestones.id"] -.-> notifications

```

## Section: Time Tracking, Budgets & Resource Capacity

### `Time Logs, Billable Rates & Allocation V1`

```mermaid
erDiagram
  time_entries {
    uuid id PK
    uuid task_id FK
    uuid user_id FK
    date work_date
    decimal duration_hours
    boolean is_billable
    decimal hourly_rate_snapshot
    text work_summary
    varchar approval_status "DRAFT, SUBMITTED, APPROVED, REJECTED"
    timestamp created_at
  }

  resource_allocations {
    uuid id PK
    uuid project_id FK
    uuid user_id FK
    date start_date
    date end_date
    decimal allocated_hours_per_week
    smallint allocation_percentage
  }

  project_budgets {
    uuid id PK
    uuid project_id FK
    varchar currency_code
    decimal planned_budget_amount
    decimal planned_hours
    decimal alert_threshold_pct
  }

```

```mermaid
flowchart TD
  %% FK (related) -> PK (unrelated/cross-domain)
  subgraph Fnd ["Core Foundation (Fnd)"]
    users["users (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    invoices["invoices (id)"]
    billing_accounts["billing_accounts (id)"]
  end

  time_entries_user["time_entries.user_id"] --> users
  resource_allocations_user["resource_allocations.user_id"] --> users
  time_entries_inv["time_entries.id"] -.-> invoices
  project_budgets_bill["project_budgets.id"] -.-> billing_accounts

```

## Section: Enterprise Portfolios, OKRs & Cross-Project Governance

### `Portfolios, Strategic Goals & Custom Field Schemas V1`

```mermaid
erDiagram
  portfolios {
    uuid id PK
    uuid organization_id FK
    uuid owner_user_id FK
    varchar name
    text vision_statement
    varchar status "ACTIVE, ARCHIVED"
  }

  portfolio_projects {
    uuid portfolio_id PK, FK
    uuid project_id PK, FK
    varchar health_status "ON_TRACK, AT_RISK, OFF_TRACK"
    timestamp added_at
  }

  strategic_goals {
    uuid id PK
    uuid portfolio_id FK
    varchar title
    varchar metric_unit
    decimal target_value
    decimal current_value
    date due_date
  }

  project_goal_alignments {
    uuid project_id PK, FK
    uuid goal_id PK, FK
    decimal contribution_weight_pct
  }

  custom_field_definitions {
    uuid id PK
    uuid organization_id FK
    varchar entity_scope "PROJECT, TASK"
    varchar field_key
    varchar label
    varchar data_type "TEXT, NUMBER, DATE, SINGLE_SELECT, USER"
    jsonb options_json
  }

  custom_field_values {
    uuid id PK
    uuid field_definition_id FK
    uuid target_entity_id
    text value_serialized
  }

  portfolios ||--o{ portfolio_projects : "groups"
  portfolios ||--o{ strategic_goals : "measures"
  strategic_goals ||--o{ project_goal_alignments : "aligned with"
  custom_field_definitions ||--o{ custom_field_values : "instantiates"

```

```mermaid
flowchart TD
  %% FK (related) -> PK (unrelated/cross-domain)
  subgraph Fnd ["Core Foundation (Fnd)"]
    organizations["organizations (id)"]
    users["users (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    integrations["integrations (id)"]
    monitoring_events["monitoring_events (id)"]
    data_governance_policies["data_governance_policies (id)"]
  end

  portfolios_org["portfolios.organization_id"] --> organizations
  portfolios_owner["portfolios.owner_user_id"] --> users
  custom_fields_org["custom_field_definitions.organization_id"] --> organizations
  portfolio_projects_mon["portfolio_projects.health_status"] -.-> monitoring_events
  projects_int["portfolio_projects.project_id"] -.-> integrations
  custom_field_values_gov["custom_field_values.id"] -.-> data_governance_policies

```

## Section: Table Classification Summary

### `Base/Entity Tables V1`

```mermaid
flowchart TD
  subgraph Base_Entity ["Base / Entity Tables"]
    workspaces
    projects
    workflow_stages
    tasks
    task_checklist_items
    task_comments
    task_attachments
    sprints
    milestones
    task_dependencies
    time_entries
    resource_allocations
    project_budgets
    portfolios
    strategic_goals
    custom_field_definitions
    custom_field_values
  end

```

### `Lookup Tables V1`

```mermaid
flowchart TD
  subgraph Lookup ["Lookup Tables"]
    methodologies["(Enum) methodology"]
    project_roles["(Enum) project_role"]
    stage_categories["(Enum) stage_category"]
    issue_types["(Enum) issue_type"]
    task_priorities["(Enum) priority"]
    dependency_types["(Enum) dependency_type"]
    health_statuses["(Enum) health_status"]
  end

```

### `Junction Tables V1`

```mermaid
flowchart TD
  subgraph Junction ["Junction / Association Tables"]
    project_members
    sprint_tasks
    portfolio_projects
    project_goal_alignments
  end

```

## Section: Final

### `Final V1`

```mermaid
erDiagram
  workspaces {
    uuid id PK
    uuid organization_id FK
    varchar name
    varchar slug UK
    boolean is_active
  }

  projects {
    uuid id PK
    uuid workspace_id FK
    uuid lead_user_id FK
    varchar project_key UK
    varchar name
    varchar methodology
    varchar status
    date start_date
    date target_end_date
  }

  project_members {
    uuid project_id PK, FK
    uuid user_id PK, FK
    varchar project_role
    timestamp joined_at
  }

  workflow_stages {
    uuid id PK
    uuid project_id FK
    varchar name
    varchar stage_category
    integer sort_order
    integer wip_limit
  }

  milestones {
    uuid id PK
    uuid project_id FK
    varchar name
    date target_date
    varchar status
  }

  tasks {
    uuid id PK
    uuid project_id FK
    uuid stage_id FK
    uuid milestone_id FK
    uuid parent_task_id FK
    uuid reporter_user_id FK
    uuid assignee_user_id FK
    varchar task_key UK
    varchar title
    varchar issue_type
    varchar priority
    decimal story_points
    decimal estimated_hours
    date due_date
  }

  task_checklist_items {
    uuid id PK
    uuid task_id FK
    varchar label
    boolean is_checked
    integer sort_order
  }

  task_comments {
    uuid id PK
    uuid task_id FK
    uuid author_user_id FK
    text body_markdown
    timestamp created_at
  }

  task_attachments {
    uuid id PK
    uuid task_id FK
    uuid file_id FK
    uuid uploaded_by_user_id FK
    timestamp uploaded_at
  }

  task_dependencies {
    uuid id PK
    uuid predecessor_task_id FK
    uuid successor_task_id FK
    varchar dependency_type
    integer lag_days
  }

  sprints {
    uuid id PK
    uuid project_id FK
    varchar name
    varchar status
    timestamp start_at
    timestamp end_at
  }

  sprint_tasks {
    uuid sprint_id PK, FK
    uuid task_id PK, FK
    boolean is_carryover
  }

  time_entries {
    uuid id PK
    uuid task_id FK
    uuid user_id FK
    date work_date
    decimal duration_hours
    boolean is_billable
    varchar approval_status
  }

  resource_allocations {
    uuid id PK
    uuid project_id FK
    uuid user_id FK
    date start_date
    date end_date
    decimal allocated_hours_per_week
  }

  project_budgets {
    uuid id PK
    uuid project_id FK
    varchar currency_code
    decimal planned_budget_amount
    decimal planned_hours
  }

  portfolios {
    uuid id PK
    uuid organization_id FK
    uuid owner_user_id FK
    varchar name
    varchar status
  }

  portfolio_projects {
    uuid portfolio_id PK, FK
    uuid project_id PK, FK
    varchar health_status
  }

  strategic_goals {
    uuid id PK
    uuid portfolio_id FK
    varchar title
    decimal target_value
    decimal current_value
  }

  project_goal_alignments {
    uuid project_id PK, FK
    uuid goal_id PK, FK
    decimal contribution_weight_pct
  }

  custom_field_definitions {
    uuid id PK
    uuid organization_id FK
    varchar entity_scope
    varchar field_key
    varchar data_type
  }

  custom_field_values {
    uuid id PK
    uuid field_definition_id FK
    uuid target_entity_id
    text value_serialized
  }

  workspaces ||--o{ projects : "contains"
  projects ||--|{ project_members : "staffed by"
  projects ||--|{ workflow_stages : "has"
  projects ||--o{ milestones : "tracks"
  projects ||--o{ tasks : "contains"
  projects ||--o{ sprints : "runs"
  projects ||--o{ resource_allocations : "schedules"
  projects ||--o| project_budgets : "funded by"
  projects ||--o{ portfolio_projects : "included in"
  projects ||--o{ project_goal_alignments : "supports"
  workflow_stages ||--o{ tasks : "categorizes"
  milestones ||--o{ tasks : "groups"
  tasks ||--o{ tasks : "parent of"
  tasks ||--o{ task_checklist_items : "has"
  tasks ||--o{ task_comments : "has"
  tasks ||--o{ task_attachments : "has"
  tasks ||--o{ task_dependencies : "predecessor"
  tasks ||--o{ task_dependencies : "successor"
  tasks ||--o{ sprint_tasks : "assigned to"
  tasks ||--o{ time_entries : "logged against"
  sprints ||--o{ sprint_tasks : "commits"
  portfolios ||--o{ portfolio_projects : "manages"
  portfolios ||--o{ strategic_goals : "defines"
  strategic_goals ||--o{ project_goal_alignments : "measured by"
  custom_field_definitions ||--o{ custom_field_values : "defines"

```

```mermaid
flowchart TD
  %% FK (related) -> PK (unrelated/cross-domain)
  subgraph Fnd ["Core Foundation (Fnd)"]
    organizations["organizations (id)"]
    users["users (id)"]
    roles["roles (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    files["files (id)"]
    notifications["notifications (id)"]
    taxonomies["taxonomies (id)"]
    invoices["invoices (id)"]
    billing_accounts["billing_accounts (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    audit_logs["audit_logs (id)"]
    search_indexes["search_indexes (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    schedules["schedules (id)"]
    integrations["integrations (id)"]
    monitoring_events["monitoring_events (id)"]
    data_governance_policies["data_governance_policies (id)"]
  end

  %% Foundation Links
  workspaces_org["workspaces.organization_id"] --> organizations
  projects_lead["projects.lead_user_id"] --> users
  members_user["project_members.user_id"] --> users
  members_role["project_members.project_role"] -.-> roles
  tasks_rep["tasks.reporter_user_id"] --> users
  tasks_assg["tasks.assignee_user_id"] --> users
  comments_author["task_comments.author_user_id"] --> users
  attachments_user["task_attachments.uploaded_by_user_id"] --> users
  time_user["time_entries.user_id"] --> users
  alloc_user["resource_allocations.user_id"] --> users
  portfolios_org["portfolios.organization_id"] --> organizations
  portfolios_owner["portfolios.owner_user_id"] --> users
  custom_fields_org["custom_field_definitions.organization_id"] --> organizations

  %% Utilities Links
  attachments_file["task_attachments.file_id"] --> files
  tasks_tax["tasks.issue_type"] -.-> taxonomies
  tasks_notif["tasks.id"] -.-> notifications
  milestones_notif["milestones.id"] -.-> notifications
  time_inv["time_entries.id"] -.-> invoices
  budgets_bill["project_budgets.id"] -.-> billing_accounts

  %% Ops Links
  projects_audit["projects.id"] -.-> audit_logs
  tasks_search["tasks.id"] -.-> search_indexes

  %% Extensions Links
  sprints_sched["sprints.id"] -.-> schedules
  portfolio_int["portfolio_projects.project_id"] -.-> integrations
  portfolio_mon["portfolio_projects.health_status"] -.-> monitoring_events
  custom_vals_gov["custom_field_values.id"] -.-> data_governance_policies

```
