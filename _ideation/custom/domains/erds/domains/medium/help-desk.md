# Help Desk

## Section: Ticket Intake & Agent Triage

### `Tickets, Queues & Assignments V1`

```mermaid
erDiagram
  support_queues {
    uuid id PK
    uuid organization_id FK
    varchar name
    varchar slug UK
    varchar routing_strategy "MANUAL, ROUND_ROBIN, LOAD_BALANCED, SKILL_BASED"
    boolean is_active
  }

  tickets {
    uuid id PK
    uuid organization_id FK
    uuid queue_id FK
    uuid requester_user_id FK
    uuid assignee_user_id FK
    uuid category_taxonomy_id FK
    varchar ticket_number UK
    varchar subject
    varchar status "NEW, OPEN, PENDING, ON_HOLD, SOLVED, CLOSED"
    varchar priority "LOW, NORMAL, HIGH, URGENT"
    varchar channel "WEB, EMAIL, CHAT, API, PHONE"
    timestamp first_responded_at
    timestamp resolved_at
    timestamp created_at
  }

  ticket_watchers {
    uuid ticket_id PK, FK
    uuid user_id PK, FK
    timestamp added_at
  }

  support_queues ||--o{ tickets : "routes"
  tickets ||--o{ ticket_watchers : "subscribed by"

```

```mermaid
flowchart TD
  %% FK (related) -> PK (unrelated/cross-domain)
  subgraph Fnd ["Core Foundation (Fnd)"]
    organizations["organizations (id)"]
    users["users (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    taxonomies["taxonomies (id)"]
    notifications["notifications (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    search_indexes["search_indexes (id)"]
  end

  support_queues_org["support_queues.organization_id"] --> organizations
  tickets_org["tickets.organization_id"] --> organizations
  tickets_req["tickets.requester_user_id"] --> users
  tickets_assg["tickets.assignee_user_id"] --> users
  ticket_watchers_user["ticket_watchers.user_id"] --> users
  tickets_cat["tickets.category_taxonomy_id"] --> taxonomies
  tickets_notif["tickets.id"] -.-> notifications
  tickets_search["tickets.id"] -.-> search_indexes

```

## Section: Threaded Conversations & Attachments

### `Ticket Messages, Internal Notes & Evidence V1`

```mermaid
erDiagram
  ticket_messages {
    uuid id PK
    uuid ticket_id FK
    uuid author_user_id FK
    varchar message_type "PUBLIC_REPLY, INTERNAL_NOTE, SYSTEM_EVENT"
    text body_html
    text body_plain
    varchar external_message_id
    timestamp created_at
  }

  ticket_attachments {
    uuid id PK
    uuid message_id FK
    uuid file_id FK
    varchar file_name
    integer size_bytes
  }

  ticket_messages ||--o{ ticket_attachments : "includes"

```

```mermaid
flowchart TD
  %% FK (related) -> PK (unrelated/cross-domain)
  subgraph Fnd ["Core Foundation (Fnd)"]
    users["users (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    files["files (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    audit_logs["audit_logs (id)"]
  end

  ticket_messages_author["ticket_messages.author_user_id"] --> users
  ticket_attachments_file["ticket_attachments.file_id"] --> files
  ticket_messages_audit["ticket_messages.id"] -.-> audit_logs

```

## Section: SLA Policies & Escalation Timers

### `Service Level Agreements & Breach Tracking V1`

```mermaid
erDiagram
  sla_policies {
    uuid id PK
    uuid organization_id FK
    varchar name
    varchar priority_match "LOW, NORMAL, HIGH, URGENT"
    integer first_response_mins
    integer next_response_mins
    integer resolution_mins
    boolean use_business_hours
    boolean is_active
  }

  ticket_sla_trackers {
    uuid id PK
    uuid ticket_id FK
    uuid sla_policy_id FK
    varchar metric_type "FIRST_RESPONSE, NEXT_RESPONSE, RESOLUTION"
    timestamp target_due_at
    timestamp paused_at
    integer total_paused_seconds
    varchar status "ACTIVE, PAUSED, MET, BREACHED"
    timestamp completed_at
  }

  sla_policies ||--o{ ticket_sla_trackers : "governs"

```

```mermaid
flowchart TD
  %% FK (related) -> PK (unrelated/cross-domain)
  subgraph Fnd ["Core Foundation (Fnd)"]
    organizations["organizations (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    schedules["schedules (id)"]
    monitoring_events["monitoring_events (id)"]
  end

  sla_policies_org["sla_policies.organization_id"] --> organizations
  sla_policies_sched["sla_policies.use_business_hours"] -.-> schedules
  ticket_sla_trackers_mon["ticket_sla_trackers.status"] -.-> monitoring_events

```

## Section: Agent Productivity, Macros & Automation

### `Canned Responses, Triggers & CSAT Surveys V1`

```mermaid
erDiagram
  canned_responses {
    uuid id PK
    uuid organization_id FK
    uuid queue_id FK
    uuid created_by_user_id FK
    varchar title
    varchar shortcut_slug
    text content_template
    jsonb field_actions
  }

  automation_rules {
    uuid id PK
    uuid organization_id FK
    varchar name
    varchar trigger_event "TICKET_CREATED, TICKET_UPDATED, SLA_WARNING"
    jsonb conditions_json
    jsonb actions_json
    integer execution_order
    boolean is_active
  }

  satisfaction_surveys {
    uuid id PK
    uuid ticket_id FK
    uuid respondent_user_id FK
    smallint rating_score "1-5"
    text feedback_comment
    timestamp submitted_at
  }

```

```mermaid
flowchart TD
  %% FK (related) -> PK (unrelated/cross-domain)
  subgraph Fnd ["Core Foundation (Fnd)"]
    organizations["organizations (id)"]
    users["users (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    engagement_events["engagement_events (id)"]
  end

  canned_responses_org["canned_responses.organization_id"] --> organizations
  canned_responses_user["canned_responses.created_by_user_id"] --> users
  automation_rules_org["automation_rules.organization_id"] --> organizations
  satisfaction_surveys_user["satisfaction_surveys.respondent_user_id"] --> users
  satisfaction_surveys_eng["satisfaction_surveys.id"] -.-> engagement_events

```

## Section: Self-Service Knowledge Base & Deflection

### `Help Center Articles & Ticket Deflection V1`

```mermaid
erDiagram
  kb_articles {
    uuid id PK
    uuid organization_id FK
    uuid category_taxonomy_id FK
    uuid author_user_id FK
    varchar title
    varchar slug UK
    text body_markdown
    varchar visibility "PUBLIC, INTERNAL_ONLY, AUTHENTICATED_CUSTOMERS"
    varchar status "DRAFT, PUBLISHED, ARCHIVED"
    integer helpful_count
    integer not_helpful_count
    timestamp published_at
  }

  ticket_article_links {
    uuid ticket_id PK, FK
    uuid article_id PK, FK
    varchar link_type "DEFLECTED_BEFORE_SUBMIT, ATTACHED_BY_AGENT"
    timestamp linked_at
  }

  kb_articles ||--o{ ticket_article_links : "resolves"

```

```mermaid
flowchart TD
  %% FK (related) -> PK (unrelated/cross-domain)
  subgraph Fnd ["Core Foundation (Fnd)"]
    organizations["organizations (id)"]
    users["users (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    taxonomies["taxonomies (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    search_indexes["search_indexes (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    localizations["localizations (id)"]
  end

  kb_articles_org["kb_articles.organization_id"] --> organizations
  kb_articles_author["kb_articles.author_user_id"] --> users
  kb_articles_cat["kb_articles.category_taxonomy_id"] --> taxonomies
  kb_articles_search["kb_articles.id"] -.-> search_indexes
  kb_articles_loc["kb_articles.id"] -.-> localizations

```

## Section: Enterprise Omnichannel & Incident Linking

### `Agent Skills, Omni-Channels & Problem-Incident Merging V1

```mermaid
erDiagram
  agent_skills {
    uuid id PK
    uuid organization_id FK
    varchar name
    varchar skill_code UK
  }

  agent_skill_assignments {
    uuid user_id PK, FK
    uuid skill_id PK, FK
    smallint proficiency_level "1-5"
  }

  ticket_relationships {
    uuid id PK
    uuid source_ticket_id FK
    uuid target_ticket_id FK
    varchar relation_type "DUPLICATE_OF, INCIDENT_OF_PROBLEM, BLOCKED_BY, RELATED_TO"
    timestamp created_at
  }

  support_channels {
    uuid id PK
    uuid organization_id FK
    uuid default_queue_id FK
    varchar channel_type "EMAIL_INBOX, SLACK_CONNECT, WHATSAPP, LIVE_CHAT"
    varchar address_or_handle
    boolean is_active
  }

  agent_skills ||--o{ agent_skill_assignments : "assigned to"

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
    data_governance_policies["data_governance_policies (id)"]
  end

  agent_skills_org["agent_skills.organization_id"] --> organizations
  agent_skill_assignments_user["agent_skill_assignments.user_id"] --> users
  support_channels_org["support_channels.organization_id"] --> organizations
  support_channels_int["support_channels.channel_type"] -.-> integrations
  ticket_relationships_gov["ticket_relationships.id"] -.-> data_governance_policies

```

## Section: Table Classification Summary

### `Base/Entity Tables V1`

```mermaid
flowchart TD
  subgraph Base_Entity ["Base / Entity Tables"]
    support_queues
    tickets
    ticket_messages
    ticket_attachments
    sla_policies
    ticket_sla_trackers
    canned_responses
    automation_rules
    satisfaction_surveys
    kb_articles
    agent_skills
    ticket_relationships
    support_channels
  end

```

### `Lookup Tables V1`

```mermaid
flowchart TD
  subgraph Lookup ["Lookup Tables"]
    ticket_statuses["(Enum) ticket_status"]
    ticket_priorities["(Enum) ticket_priority"]
    support_channel_types["(Enum) channel_type"]
    message_types["(Enum) message_type"]
    sla_metrics["(Enum) metric_type"]
    relation_types["(Enum) relation_type"]
  end

```

### `Junction Tables V1`

```mermaid
flowchart TD
  subgraph Junction ["Junction / Association Tables"]
    ticket_watchers
    ticket_article_links
    agent_skill_assignments
  end

```

## Section: Final

### `Final V1`

```mermaid
erDiagram
  support_queues {
    uuid id PK
    uuid organization_id FK
    varchar name
    varchar slug UK
    varchar routing_strategy
    boolean is_active
  }

  support_channels {
    uuid id PK
    uuid organization_id FK
    uuid default_queue_id FK
    varchar channel_type
    varchar address_or_handle
    boolean is_active
  }

  tickets {
    uuid id PK
    uuid organization_id FK
    uuid queue_id FK
    uuid channel_id FK
    uuid requester_user_id FK
    uuid assignee_user_id FK
    uuid category_taxonomy_id FK
    varchar ticket_number UK
    varchar subject
    varchar status
    varchar priority
    timestamp first_responded_at
    timestamp resolved_at
    timestamp created_at
  }

  ticket_watchers {
    uuid ticket_id PK, FK
    uuid user_id PK, FK
    timestamp added_at
  }

  ticket_messages {
    uuid id PK
    uuid ticket_id FK
    uuid author_user_id FK
    varchar message_type
    text body_html
    text body_plain
    timestamp created_at
  }

  ticket_attachments {
    uuid id PK
    uuid message_id FK
    uuid file_id FK
    varchar file_name
    integer size_bytes
  }

  sla_policies {
    uuid id PK
    uuid organization_id FK
    varchar name
    varchar priority_match
    integer first_response_mins
    integer next_response_mins
    integer resolution_mins
    boolean is_active
  }

  ticket_sla_trackers {
    uuid id PK
    uuid ticket_id FK
    uuid sla_policy_id FK
    varchar metric_type
    timestamp target_due_at
    timestamp paused_at
    integer total_paused_seconds
    varchar status
  }

  canned_responses {
    uuid id PK
    uuid organization_id FK
    uuid queue_id FK
    uuid created_by_user_id FK
    varchar title
    varchar shortcut_slug
    text content_template
  }

  automation_rules {
    uuid id PK
    uuid organization_id FK
    varchar name
    varchar trigger_event
    jsonb conditions_json
    jsonb actions_json
    boolean is_active
  }

  satisfaction_surveys {
    uuid id PK
    uuid ticket_id FK
    uuid respondent_user_id FK
    smallint rating_score
    text feedback_comment
    timestamp submitted_at
  }

  kb_articles {
    uuid id PK
    uuid organization_id FK
    uuid category_taxonomy_id FK
    uuid author_user_id FK
    varchar title
    varchar slug UK
    text body_markdown
    varchar visibility
    varchar status
  }

  ticket_article_links {
    uuid ticket_id PK, FK
    uuid article_id PK, FK
    varchar link_type
    timestamp linked_at
  }

  agent_skills {
    uuid id PK
    uuid organization_id FK
    varchar name
    varchar skill_code UK
  }

  agent_skill_assignments {
    uuid user_id PK, FK
    uuid skill_id PK, FK
    smallint proficiency_level
  }

  ticket_relationships {
    uuid id PK
    uuid source_ticket_id FK
    uuid target_ticket_id FK
    varchar relation_type
    timestamp created_at
  }

  support_queues ||--o{ tickets : "routes"
  support_queues ||--o{ support_channels : "receives from"
  support_queues ||--o{ canned_responses : "scopes"
  support_channels ||--o{ tickets : "ingests"
  tickets ||--o{ ticket_watchers : "watched by"
  tickets ||--|{ ticket_messages : "contains"
  tickets ||--o{ ticket_sla_trackers : "measured by"
  tickets ||--o| satisfaction_surveys : "rated by"
  tickets ||--o{ ticket_article_links : "linked to"
  tickets ||--o{ ticket_relationships : "source"
  tickets ||--o{ ticket_relationships : "target"
  ticket_messages ||--o{ ticket_attachments : "has"
  sla_policies ||--o{ ticket_sla_trackers : "applied to"
  kb_articles ||--o{ ticket_article_links : "deflects"
  agent_skills ||--o{ agent_skill_assignments : "assigned via"

```

```mermaid
flowchart TD
  %% FK (related) -> PK (unrelated/cross-domain)
  subgraph Fnd ["Core Foundation (Fnd)"]
    organizations["organizations (id)"]
    users["users (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    taxonomies["taxonomies (id)"]
    files["files (id)"]
    notifications["notifications (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    audit_logs["audit_logs (id)"]
    search_indexes["search_indexes (id)"]
    engagement_events["engagement_events (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    schedules["schedules (id)"]
    integrations["integrations (id)"]
    localizations["localizations (id)"]
    monitoring_events["monitoring_events (id)"]
    data_governance_policies["data_governance_policies (id)"]
  end

  %% Foundation Links
  queues_org["support_queues.organization_id"] --> organizations
  channels_org["support_channels.organization_id"] --> organizations
  tickets_org["tickets.organization_id"] --> organizations
  tickets_req["tickets.requester_user_id"] --> users
  tickets_assg["tickets.assignee_user_id"] --> users
  watchers_user["ticket_watchers.user_id"] --> users
  messages_author["ticket_messages.author_user_id"] --> users
  sla_org["sla_policies.organization_id"] --> organizations
  canned_org["canned_responses.organization_id"] --> organizations
  canned_user["canned_responses.created_by_user_id"] --> users
  rules_org["automation_rules.organization_id"] --> organizations
  surveys_user["satisfaction_surveys.respondent_user_id"] --> users
  kb_org["kb_articles.organization_id"] --> organizations
  kb_author["kb_articles.author_user_id"] --> users
  skills_org["agent_skills.organization_id"] --> organizations
  skill_assg_user["agent_skill_assignments.user_id"] --> users

  %% Utilities Links
  tickets_tax["tickets.category_taxonomy_id"] --> taxonomies
  kb_tax["kb_articles.category_taxonomy_id"] --> taxonomies
  attachments_file["ticket_attachments.file_id"] --> files
  tickets_notif["tickets.id"] -.-> notifications

  %% Ops Links
  tickets_search["tickets.id"] -.-> search_indexes
  kb_search["kb_articles.id"] -.-> search_indexes
  messages_audit["ticket_messages.id"] -.-> audit_logs
  surveys_eng["satisfaction_surveys.id"] -.-> engagement_events

  %% Extensions Links
  sla_sched["sla_policies.use_business_hours"] -.-> schedules
  channels_int["support_channels.channel_type"] -.-> integrations
  kb_loc["kb_articles.id"] -.-> localizations
  sla_mon["ticket_sla_trackers.status"] -.-> monitoring_events
  rel_gov["ticket_relationships.id"] -.-> data_governance_policies

```
