# Blog

## Section: Content Publishing

### `Core Articles V1`

```mermaid
erDiagram
  POSTS {
    uuid id PK
    uuid author_id FK
    varchar title
    varchar slug UK
    text body_markdown
    varchar status
    timestamp published_at
    timestamp created_at
  }

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    USERS["users (id)"]
  end
  POSTS["posts.author_id"] --> USERS

```

### `Editorial & Revisions V2`

```mermaid
erDiagram
  POSTS {
    uuid id PK
    uuid author_id FK
    uuid editor_id FK
    uuid featured_media_id FK
    varchar title
    varchar slug UK
    text excerpt
    text body_markdown
    varchar status
    timestamp published_at
  }
  POST_REVISIONS {
    uuid id PK
    uuid post_id FK
    uuid edited_by FK
    int version_number
    varchar title_snapshot
    text body_snapshot
    varchar change_summary
    timestamp created_at
  }
  POSTS ||--o{ POST_REVISIONS : "tracks history"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    USERS["users (id)"]
  end
  subgraph Utils ["Standard Utilities (Utils)"]
    FILES["files (id)"]
  end
  POSTS_A["posts.author_id"] --> USERS
  POSTS_E["posts.editor_id"] --> USERS
  POSTS_M["posts.featured_media_id"] --> FILES
  REV_U["post_revisions.edited_by"] --> USERS

```

## Section: Discovery & Curation

### `Taxonomies & Series V1`

```mermaid
erDiagram
  POSTS {
    uuid id PK
  }
  POST_TAXONOMIES {
    uuid post_id PK, FK
    uuid taxonomy_term_id PK, FK
    boolean is_primary
  }
  SERIES {
    uuid id PK
    varchar title
    varchar slug UK
    text description
  }
  SERIES_POSTS {
    uuid series_id PK, FK
    uuid post_id PK, FK
    int part_order
  }
  POSTS ||--o{ POST_TAXONOMIES : "categorized by"
  SERIES ||--o{ SERIES_POSTS : "groups"
  POSTS ||--o{ SERIES_POSTS : "belongs to"

```

```mermaid
flowchart TD
  subgraph Utils ["Standard Utilities (Utils)"]
    TAXONOMY_TERMS["taxonomy_terms (id)"]
  end
  POST_TAX["post_taxonomies.taxonomy_term_id"] --> TAXONOMY_TERMS

```

## Section: Community & Reader Interaction

### `Threaded Discussions V1`

```mermaid
erDiagram
  POSTS {
    uuid id PK
  }
  COMMENTS {
    uuid id PK
    uuid post_id FK
    uuid author_id FK
    uuid parent_comment_id FK
    text body
    varchar status
    timestamp created_at
  }
  POSTS ||--o{ COMMENTS : "receives"
  COMMENTS ||--o{ COMMENTS : "replies to"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    USERS["users (id)"]
  end
  subgraph Ops ["Operational Tracking (Ops)"]
    ENGAGEMENTS["engagements (id)"]
    AUDIT_LOGS["audit_logs (id)"]
  end
  COMMENTS_A["comments.author_id"] --> USERS
  COMMENTS_E["comments.id (likes/claps)"] --> ENGAGEMENTS
  COMMENTS_M["comments.status (moderation)"] --> AUDIT_LOGS

```

## Section: Monetization & Membership

### `Gated Content & Newsletters V1`

```mermaid
erDiagram
  POSTS {
    uuid id PK
    varchar access_tier
  }
  PUBLICATION_TIERS {
    uuid id PK
    uuid billing_plan_id FK
    varchar name
    varchar access_level
  }
  SUBSCRIBERS {
    uuid id PK
    uuid user_id FK
    uuid tier_id FK
    varchar email
    varchar status
    timestamp subscribed_at
  }
  NEWSLETTER_DISPATCHES {
    uuid id PK
    uuid post_id FK
    uuid notification_batch_id FK
    int recipient_count
    timestamp sent_at
  }
  PUBLICATION_TIERS ||--o{ SUBSCRIBERS : "grants access"
  POSTS ||--o{ NEWSLETTER_DISPATCHES : "distributed via"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    USERS["users (id)"]
  end
  subgraph Utils ["Standard Utilities (Utils)"]
    BILLING_PLANS["billing_plans (id)"]
    NOTIFICATIONS["notifications (id)"]
  end
  TIERS_B["publication_tiers.billing_plan_id"] --> BILLING_PLANS
  SUBS_U["subscribers.user_id"] --> USERS
  DISP_N["newsletter_dispatches.notification_batch_id"] --> NOTIFICATIONS

```

## Section: Enterprise Multi-Tenant & Global Operations

### `Publications, Localization & Governance V1`

```mermaid
erDiagram
  PUBLICATIONS {
    uuid id PK
    uuid organization_id FK
    varchar name
    varchar custom_domain UK
    uuid config_id FK
  }
  POSTS {
    uuid id PK
    uuid publication_id FK
    uuid schedule_job_id FK
  }
  POST_LOCALIZATIONS {
    uuid id PK
    uuid post_id FK
    varchar locale_code FK
    varchar localized_title
    varchar localized_slug
    text localized_body
    varchar translation_status
  }
  PUBLICATIONS ||--o{ POSTS : "publishes"
  POSTS ||--o{ POST_LOCALIZATIONS : "translated into"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    ORGS["organizations (id)"]
    ROLES["authorization_roles (id)"]
  end
  subgraph Utils ["Standard Utilities (Utils)"]
    CONFIGS["configurations (id)"]
  end
  subgraph Ops ["Operational Tracking (Ops)"]
    SEARCH_IDX["search_indices (id)"]
    AUDIT_LOGS["audit_logs (id)"]
  end
  subgraph Ext ["Optional Extensions (Ext)"]
    SCHEDULES["scheduled_jobs (id)"]
    LOCALES["locales (code)"]
    DATA_GOV["data_retention_policies (id)"]
  end
  PUB_O["publications.organization_id"] --> ORGS
  PUB_C["publications.config_id"] --> CONFIGS
  POST_S["posts.schedule_job_id"] --> SCHEDULES
  POST_SRCH["posts.id"] --> SEARCH_IDX
  LOC_C["post_localizations.locale_code"] --> LOCALES
  GOV["posts / comments"] --> DATA_GOV

```

## Section: Table Classification Summary

### `Base/Entity Tables V1`

```mermaid
flowchart TD
  subgraph Base_Entity ["Base / Entity Tables"]
    PUBLICATIONS["publications"]
    POSTS["posts"]
    POST_REVISIONS["post_revisions"]
    POST_LOCALIZATIONS["post_localizations"]
    SERIES["series"]
    COMMENTS["comments"]
    PUBLICATION_TIERS["publication_tiers"]
    SUBSCRIBERS["subscribers"]
    NEWSLETTER_DISPATCHES["newsletter_dispatches"]
  end

```

### `Lookup Tables V1`

```mermaid
flowchart TD
  subgraph Lookup ["Lookup Tables"]
    POST_STATUSES["post_statuses (ref/enum)"]
    ACCESS_TIERS["access_tiers (ref/enum)"]
    TRANSLATION_STATUSES["translation_statuses (ref/enum)"]
  end

```

### `Junction Tables V1`

```mermaid
flowchart TD
  subgraph Junction ["Junction / Association Tables"]
    POST_TAXONOMIES["post_taxonomies"]
    SERIES_POSTS["series_posts"]
  end

```

## Section: Final

### `Final V1`

```mermaid
erDiagram
  PUBLICATIONS {
    uuid id PK
    uuid organization_id FK
    uuid config_id FK
    varchar name
    varchar custom_domain UK
  }
  POSTS {
    uuid id PK
    uuid publication_id FK
    uuid author_id FK
    uuid editor_id FK
    uuid featured_media_id FK
    uuid schedule_job_id FK
    varchar title
    varchar slug UK
    text excerpt
    text body_markdown
    varchar status
    varchar access_tier
    timestamp published_at
  }
  POST_REVISIONS {
    uuid id PK
    uuid post_id FK
    uuid edited_by FK
    int version_number
    varchar title_snapshot
    text body_snapshot
    timestamp created_at
  }
  POST_LOCALIZATIONS {
    uuid id PK
    uuid post_id FK
    varchar locale_code FK
    varchar localized_title
    varchar localized_slug
    text localized_body
    varchar translation_status
  }
  POST_TAXONOMIES {
    uuid post_id PK, FK
    uuid taxonomy_term_id PK, FK
    boolean is_primary
  }
  SERIES {
    uuid id PK
    varchar title
    varchar slug UK
  }
  SERIES_POSTS {
    uuid series_id PK, FK
    uuid post_id PK, FK
    int part_order
  }
  COMMENTS {
    uuid id PK
    uuid post_id FK
    uuid author_id FK
    uuid parent_comment_id FK
    text body
    varchar status
  }
  PUBLICATION_TIERS {
    uuid id PK
    uuid billing_plan_id FK
    varchar name
    varchar access_level
  }
  SUBSCRIBERS {
    uuid id PK
    uuid user_id FK
    uuid tier_id FK
    varchar email
    varchar status
  }
  NEWSLETTER_DISPATCHES {
    uuid id PK
    uuid post_id FK
    uuid notification_batch_id FK
    int recipient_count
    timestamp sent_at
  }

  PUBLICATIONS ||--o{ POSTS : "owns"
  POSTS ||--o{ POST_REVISIONS : "tracks"
  POSTS ||--o{ POST_LOCALIZATIONS : "localizes"
  POSTS ||--o{ POST_TAXONOMIES : "categorizes"
  SERIES ||--o{ SERIES_POSTS : "organizes"
  POSTS ||--o{ SERIES_POSTS : "included in"
  POSTS ||--o{ COMMENTS : "has"
  COMMENTS ||--o{ COMMENTS : "replies to"
  PUBLICATION_TIERS ||--o{ SUBSCRIBERS : "enrolls"
  POSTS ||--o{ NEWSLETTER_DISPATCHES : "sends via"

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
    SCHEDULES["scheduled_jobs (id)"]
    LOCALES["locales (code)"]
    DATA_GOV["data_retention_policies (id)"]
  end

  PUBLICATIONS["publications"] --> ORGS
  PUBLICATIONS --> CONFIGS
  POSTS["posts"] --> USERS
  POSTS --> FILES
  POSTS --> SCHEDULES
  POSTS --> SEARCH
  POST_REVISIONS["post_revisions"] --> USERS
  POST_LOCALIZATIONS["post_localizations"] --> LOCALES
  POST_TAXONOMIES["post_taxonomies"] --> TAXONOMIES
  COMMENTS["comments"] --> USERS
  COMMENTS --> ENGAGEMENTS
  COMMENTS --> AUDIT
  PUBLICATION_TIERS["publication_tiers"] --> BILLING
  SUBSCRIBERS["subscribers"] --> USERS
  NEWSLETTER_DISPATCHES["newsletter_dispatches"] --> NOTIFS
  GOVERNANCE["blog_entities"] --> DATA_GOV

```
