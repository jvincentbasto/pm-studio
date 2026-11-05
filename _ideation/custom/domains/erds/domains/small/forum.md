# Forum

## Section: Core Discussions

### `Threads & Replies V1`

```mermaid
erDiagram
  THREADS {
    uuid id PK
    uuid author_id FK
    varchar title
    varchar slug UK
    text body_markdown
    varchar status
    boolean is_pinned
    boolean is_locked
    timestamp last_activity_at
    timestamp created_at
  }
  REPLIES {
    uuid id PK
    uuid thread_id FK
    uuid author_id FK
    uuid parent_reply_id FK
    text body_markdown
    boolean is_accepted_answer
    varchar status
    timestamp created_at
  }
  THREADS ||--o{ REPLIES : "contains"
  REPLIES ||--o{ REPLIES : "quotes or nests"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    USERS["users (id)"]
  end
  THREADS_A["threads.author_id"] --> USERS
  REPLIES_A["replies.author_id"] --> USERS

```

### `Rich Attachments & Mentions V2`

```mermaid
erDiagram
  THREADS {
    uuid id PK
  }
  REPLIES {
    uuid id PK
  }
  POST_ATTACHMENTS {
    uuid id PK
    uuid thread_id FK
    uuid reply_id FK
    uuid file_id FK
    int display_order
  }
  USER_MENTIONS {
    uuid id PK
    uuid thread_id FK
    uuid reply_id FK
    uuid mentioned_user_id FK
    uuid notification_id FK
  }
  THREADS ||--o{ POST_ATTACHMENTS : "embeds"
  REPLIES ||--o{ POST_ATTACHMENTS : "embeds"
  THREADS ||--o{ USER_MENTIONS : "triggers"
  REPLIES ||--o{ USER_MENTIONS : "triggers"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    USERS["users (id)"]
  end
  subgraph Utils ["Standard Utilities (Utils)"]
    FILES["files (id)"]
    NOTIFICATIONS["notifications (id)"]
  end
  ATT_F["post_attachments.file_id"] --> FILES
  MEN_U["user_mentions.mentioned_user_id"] --> USERS
  MEN_N["user_mentions.notification_id"] --> NOTIFICATIONS

```

## Section: Boards, Topics & Discovery

### `Boards & Tagging V1`

```mermaid
erDiagram
  BOARDS {
    uuid id PK
    uuid parent_board_id FK
    uuid config_id FK
    varchar name
    varchar slug UK
    text description
    int display_order
    boolean is_private
  }
  THREADS {
    uuid id PK
    uuid board_id FK
  }
  THREAD_TAXONOMIES {
    uuid thread_id PK, FK
    uuid taxonomy_term_id PK, FK
  }
  BOARDS ||--o{ BOARDS : "sub-boards"
  BOARDS ||--o{ THREADS : "hosts"
  THREADS ||--o{ THREAD_TAXONOMIES : "tagged with"

```

```mermaid
flowchart TD
  subgraph Utils ["Standard Utilities (Utils)"]
    CONFIGS["configurations (id)"]
    TAXONOMIES["taxonomy_terms (id)"]
  end
  subgraph Ops ["Operational Tracking (Ops)"]
    SEARCH_IDX["search_indices (id)"]
  end
  BOARD_C["boards.config_id"] --> CONFIGS
  THREAD_T["thread_taxonomies.taxonomy_term_id"] --> TAXONOMIES
  THREAD_S["threads.id"] --> SEARCH_IDX

```

## Section: Reputation, Polls & Member Interaction

### `Votes, Polls & Trust Levels V1`

```mermaid
erDiagram
  THREADS {
    uuid id PK
  }
  POLLS {
    uuid id PK
    uuid thread_id FK
    varchar question
    boolean allow_multiple
    timestamp closes_at
  }
  POLL_OPTIONS {
    uuid id PK
    uuid poll_id FK
    varchar option_text
    int display_order
  }
  POLL_VOTES {
    uuid poll_option_id PK, FK
    uuid user_id PK, FK
    timestamp voted_at
  }
  MEMBER_PROFILES {
    uuid user_id PK, FK
    int reputation_score
    varchar trust_level
    int threads_count
    int replies_count
  }
  THREADS ||--o| POLLS : "embeds"
  POLLS ||--o{ POLL_OPTIONS : "offers"
  POLL_OPTIONS ||--o{ POLL_VOTES : "records"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    USERS["users (id)"]
  end
  subgraph Ops ["Operational Tracking (Ops)"]
    ENGAGEMENTS["engagements (id)"]
  end
  MEM_U["member_profiles.user_id"] --> USERS
  VOTE_U["poll_votes.user_id"] --> USERS
  REACT_E["threads / replies (upvotes/reactions)"] --> ENGAGEMENTS

```

## Section: Moderation & Community Governance

### `Flags, Bans & Mod Actions V1`

```mermaid
erDiagram
  CONTENT_REPORTS {
    uuid id PK
    uuid reporter_id FK
    uuid thread_id FK
    uuid reply_id FK
    varchar reason_code
    text details
    varchar status
    timestamp created_at
  }
  MODERATION_ACTIONS {
    uuid id PK
    uuid moderator_id FK
    uuid report_id FK
    uuid target_user_id FK
    uuid audit_log_id FK
    varchar action_type
    text reason
    timestamp expires_at
  }
  CONTENT_REPORTS ||--o{ MODERATION_ACTIONS : "resolved by"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    USERS["users (id)"]
    ROLES["authorization_roles (id)"]
  end
  subgraph Ops ["Operational Tracking (Ops)"]
    AUDIT_LOGS["audit_logs (id)"]
  end
  REP_U["content_reports.reporter_id"] --> USERS
  MOD_U["moderation_actions.moderator_id"] --> USERS
  MOD_T["moderation_actions.target_user_id"] --> USERS
  MOD_A["moderation_actions.audit_log_id"] --> AUDIT_LOGS
  MOD_R["board_moderators"] --> ROLES

```

## Section: Enterprise Multi-Community & Federation

### `Communities, Private Access & Webhooks V1`

```mermaid
erDiagram
  COMMUNITIES {
    uuid id PK
    uuid organization_id FK
    uuid billing_plan_id FK
    varchar name
    varchar custom_domain UK
  }
  BOARDS {
    uuid id PK
    uuid community_id FK
  }
  BOARD_ACCESS_RULES {
    uuid board_id PK, FK
    uuid role_id PK, FK
    boolean can_view
    boolean can_post
    boolean can_moderate
  }
  THREAD_SUBSCRIPTIONS {
    uuid thread_id PK, FK
    uuid user_id PK, FK
    varchar notification_level
  }
  COMMUNITIES ||--o{ BOARDS : "organizes"
  BOARDS ||--o{ BOARD_ACCESS_RULES : "restricts via"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    ORGS["organizations (id)"]
    ROLES["authorization_roles (id)"]
    USERS["users (id)"]
  end
  subgraph Utils ["Standard Utilities (Utils)"]
    BILLING["billing_plans (id)"]
  end
  subgraph Ext ["Optional Extensions (Ext)"]
    INTEGRATIONS["integrations_webhooks (id)"]
    SCHEDULES["scheduled_jobs (id)"]
    DATA_GOV["data_retention_policies (id)"]
  end
  COMM_O["communities.organization_id"] --> ORGS
  COMM_B["communities.billing_plan_id"] --> BILLING
  ACC_R["board_access_rules.role_id"] --> ROLES
  SUB_U["thread_subscriptions.user_id"] --> USERS
  EVENTS_I["thread / reply events"] --> INTEGRATIONS
  DIGEST_S["forum_digests"] --> SCHEDULES
  GOV_D["threads / replies"] --> DATA_GOV

```

## Section: Table Classification Summary

### `Base/Entity Tables V1`

```mermaid
flowchart TD
  subgraph Base_Entity ["Base / Entity Tables"]
    COMMUNITIES["communities"]
    BOARDS["boards"]
    THREADS["threads"]
    REPLIES["replies"]
    POST_ATTACHMENTS["post_attachments"]
    USER_MENTIONS["user_mentions"]
    POLLS["polls"]
    POLL_OPTIONS["poll_options"]
    MEMBER_PROFILES["member_profiles"]
    CONTENT_REPORTS["content_reports"]
    MODERATION_ACTIONS["moderation_actions"]
  end

```

### `Lookup Tables V1`

```mermaid
flowchart TD
  subgraph Lookup ["Lookup Tables"]
    THREAD_STATUSES["thread_statuses (ref/enum)"]
    TRUST_LEVELS["trust_levels (ref/enum)"]
    REPORT_REASONS["report_reasons (ref/enum)"]
    MOD_ACTION_TYPES["mod_action_types (ref/enum)"]
  end

```

### `Junction Tables V1`

```mermaid
flowchart TD
  subgraph Junction ["Junction / Association Tables"]
    THREAD_TAXONOMIES["thread_taxonomies"]
    POLL_VOTES["poll_votes"]
    BOARD_ACCESS_RULES["board_access_rules"]
    THREAD_SUBSCRIPTIONS["thread_subscriptions"]
  end

```

## Section: Final

### `Final V1`

```mermaid
erDiagram
  COMMUNITIES {
    uuid id PK
    uuid organization_id FK
    uuid billing_plan_id FK
    varchar name
    varchar custom_domain UK
  }
  BOARDS {
    uuid id PK
    uuid community_id FK
    uuid parent_board_id FK
    uuid config_id FK
    varchar name
    varchar slug UK
    boolean is_private
  }
  BOARD_ACCESS_RULES {
    uuid board_id PK, FK
    uuid role_id PK, FK
    boolean can_view
    boolean can_post
    boolean can_moderate
  }
  THREADS {
    uuid id PK
    uuid board_id FK
    uuid author_id FK
    varchar title
    varchar slug UK
    text body_markdown
    varchar status
    boolean is_pinned
    boolean is_locked
    timestamp last_activity_at
  }
  REPLIES {
    uuid id PK
    uuid thread_id FK
    uuid author_id FK
    uuid parent_reply_id FK
    text body_markdown
    boolean is_accepted_answer
    varchar status
  }
  POST_ATTACHMENTS {
    uuid id PK
    uuid thread_id FK
    uuid reply_id FK
    uuid file_id FK
    int display_order
  }
  USER_MENTIONS {
    uuid id PK
    uuid thread_id FK
    uuid reply_id FK
    uuid mentioned_user_id FK
    uuid notification_id FK
  }
  THREAD_TAXONOMIES {
    uuid thread_id PK, FK
    uuid taxonomy_term_id PK, FK
  }
  THREAD_SUBSCRIPTIONS {
    uuid thread_id PK, FK
    uuid user_id PK, FK
    varchar notification_level
  }
  POLLS {
    uuid id PK
    uuid thread_id FK
    varchar question
    boolean allow_multiple
    timestamp closes_at
  }
  POLL_OPTIONS {
    uuid id PK
    uuid poll_id FK
    varchar option_text
    int display_order
  }
  POLL_VOTES {
    uuid poll_option_id PK, FK
    uuid user_id PK, FK
    timestamp voted_at
  }
  MEMBER_PROFILES {
    uuid user_id PK, FK
    int reputation_score
    varchar trust_level
  }
  CONTENT_REPORTS {
    uuid id PK
    uuid reporter_id FK
    uuid thread_id FK
    uuid reply_id FK
    varchar reason_code
    varchar status
  }
  MODERATION_ACTIONS {
    uuid id PK
    uuid moderator_id FK
    uuid report_id FK
    uuid target_user_id FK
    uuid audit_log_id FK
    varchar action_type
    timestamp expires_at
  }

  COMMUNITIES ||--o{ BOARDS : "contains"
  BOARDS ||--o{ BOARDS : "nests"
  BOARDS ||--o{ BOARD_ACCESS_RULES : "enforces"
  BOARDS ||--o{ THREADS : "hosts"
  THREADS ||--o{ REPLIES : "has"
  REPLIES ||--o{ REPLIES : "nests"
  THREADS ||--o{ POST_ATTACHMENTS : "attaches"
  REPLIES ||--o{ POST_ATTACHMENTS : "attaches"
  THREADS ||--o{ USER_MENTIONS : "mentions in"
  REPLIES ||--o{ USER_MENTIONS : "mentions in"
  THREADS ||--o{ THREAD_TAXONOMIES : "categorizes"
  THREADS ||--o{ THREAD_SUBSCRIPTIONS : "watched by"
  THREADS ||--o| POLLS : "includes"
  POLLS ||--o{ POLL_OPTIONS : "has"
  POLL_OPTIONS ||--o{ POLL_VOTES : "tallies"
  CONTENT_REPORTS ||--o{ MODERATION_ACTIONS : "leads to"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    USERS["users (id)"]
    ORGS["organizations (id)"]
    ROLES["authorization_roles (id)"]
  end
  subgraph Utils ["Standard Utilities (Utils)"]
    FILES["files (id)"]
    TAXONOMIES["taxonomy_terms (id)"]
    BILLING["billing_plans (id)"]
    NOTIFS["notifications (id)"]
    CONFIGS["configurations (id)"]
  end
  subgraph Ops ["Operational Tracking (Ops)"]
    ENGAGEMENTS["engagements (id)"]
    AUDIT["audit_logs (id)"]
    SEARCH["search_indices (id)"]
  end
  subgraph Ext ["Optional Extensions (Ext)"]
    INTEGRATIONS["integrations_webhooks (id)"]
    SCHEDULES["scheduled_jobs (id)"]
    DATA_GOV["data_retention_policies (id)"]
  end

  COMMUNITIES["communities"] --> ORGS
  COMMUNITIES --> BILLING
  BOARDS["boards"] --> CONFIGS
  BOARD_ACCESS_RULES["board_access_rules"] --> ROLES
  THREADS["threads"] --> USERS
  THREADS --> SEARCH
  REPLIES["replies"] --> USERS
  POST_ATTACHMENTS["post_attachments"] --> FILES
  USER_MENTIONS["user_mentions"] --> USERS
  USER_MENTIONS --> NOTIFS
  THREAD_TAXONOMIES["thread_taxonomies"] --> TAXONOMIES
  THREAD_SUBSCRIPTIONS["thread_subscriptions"] --> USERS
  POLL_VOTES["poll_votes"] --> USERS
  MEMBER_PROFILES["member_profiles"] --> USERS
  REACTIONS["threads / replies"] --> ENGAGEMENTS
  CONTENT_REPORTS["content_reports"] --> USERS
  MODERATION_ACTIONS["moderation_actions"] --> USERS
  MODERATION_ACTIONS --> AUDIT
  WEBHOOKS["forum_events"] --> INTEGRATIONS
  DIGESTS["forum_digests"] --> SCHEDULES
  GOVERNANCE["forum_entities"] --> DATA_GOV

```
