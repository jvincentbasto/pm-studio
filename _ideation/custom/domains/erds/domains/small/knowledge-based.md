# Knowledge-Based

## Section: Documentation & Hierarchy

### `Articles & Nested Page Trees V1`

```mermaid
erDiagram
  ARTICLES {
    uuid id PK
    uuid parent_article_id FK
    uuid author_id FK
    varchar title
    varchar slug UK
    text body_markdown
    int display_order
    varchar status
    timestamp published_at
    timestamp created_at
  }
  ARTICLES ||--o{ ARTICLES : "nests sub-pages"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    USERS["users (id)"]
  end
  ARTICLES_A["articles.author_id"] --> USERS

```

### `Version Snapshots & Rich Assets V2`

```mermaid
erDiagram
  ARTICLES {
    uuid id PK
    uuid current_version_id FK
  }
  ARTICLE_VERSIONS {
    uuid id PK
    uuid article_id FK
    uuid created_by FK
    int version_number
    varchar title_snapshot
    text body_snapshot
    varchar change_note
    timestamp created_at
  }
  ARTICLE_ASSETS {
    uuid article_id PK, FK
    uuid file_id PK, FK
    varchar asset_role
  }
  ARTICLES ||--o{ ARTICLE_VERSIONS : "retains history"
  ARTICLES ||--o{ ARTICLE_ASSETS : "embeds"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    USERS["users (id)"]
  end
  subgraph Utils ["Standard Utilities (Utils)"]
    FILES["files (id)"]
  end
  VER_U["article_versions.created_by"] --> USERS
  ASS_F["article_assets.file_id"] --> FILES

```

## Section: Taxonomy, Linking & Self-Service Discovery

### `Collections, Tags & Related Links V1`

```mermaid
erDiagram
  COLLECTIONS {
    uuid id PK
    uuid parent_collection_id FK
    varchar name
    varchar slug UK
    text description
    varchar icon_name
    int display_order
  }
  ARTICLES {
    uuid id PK
    uuid collection_id FK
  }
  ARTICLE_TAXONOMIES {
    uuid article_id PK, FK
    uuid taxonomy_term_id PK, FK
  }
  RELATED_ARTICLES {
    uuid source_article_id PK, FK
    uuid target_article_id PK, FK
    varchar relation_type
  }
  COLLECTIONS ||--o{ COLLECTIONS : "organizes sub-collections"
  COLLECTIONS ||--o{ ARTICLES : "groups"
  ARTICLES ||--o{ ARTICLE_TAXONOMIES : "indexed by"
  ARTICLES ||--o{ RELATED_ARTICLES : "cross-references"

```

```mermaid
flowchart TD
  subgraph Utils ["Standard Utilities (Utils)"]
    TAXONOMIES["taxonomy_terms (id)"]
  end
  subgraph Ops ["Operational Tracking (Ops)"]
    SEARCH_IDX["search_indices (id)"]
  end
  ART_T["article_taxonomies.taxonomy_term_id"] --> TAXONOMIES
  ART_S["articles.id (full-text & semantic)"] --> SEARCH_IDX

```

## Section: Reader Feedback & Deflection Analytics

### `Helpfulness Ratings & Search Gaps V1`

```mermaid
erDiagram
  ARTICLES {
    uuid id PK
  }
  ARTICLE_FEEDBACK {
    uuid id PK
    uuid article_id FK
    uuid user_id FK
    boolean is_helpful
    varchar reason_code
    text comment
    timestamp created_at
  }
  CONTENT_GAPS {
    uuid id PK
    varchar search_query
    int zero_result_count
    uuid resolved_article_id FK
    varchar status
  }
  ARTICLES ||--o{ ARTICLE_FEEDBACK : "evaluated via"
  ARTICLES ||--o{ CONTENT_GAPS : "resolves"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    USERS["users (id)"]
  end
  subgraph Ops ["Operational Tracking (Ops)"]
    ENGAGEMENTS["engagements (id)"]
    LOGGING["system_logs (search telemetry)"]
  end
  FB_U["article_feedback.user_id"] --> USERS
  VIEWS_E["articles.id (views & deflection)"] --> ENGAGEMENTS
  GAPS_L["content_gaps.search_query"] --> LOGGING

```

## Section: Editorial Review & Content Freshness

### `Approvals, Verification & Stale Alerts V1`

```mermaid
erDiagram
  ARTICLES {
    uuid id PK
    uuid owner_id FK
    timestamp verified_at
    timestamp review_due_at
  }
  REVIEW_REQUESTS {
    uuid id PK
    uuid article_id FK
    uuid version_id FK
    uuid submitted_by FK
    uuid reviewer_id FK
    varchar status
    text reviewer_notes
    timestamp decided_at
  }
  ARTICLES ||--o{ REVIEW_REQUESTS : "requires approval"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    USERS["users (id)"]
  end
  subgraph Utils ["Standard Utilities (Utils)"]
    NOTIFICATIONS["notifications (id)"]
  end
  subgraph Ops ["Operational Tracking (Ops)"]
    AUDIT_LOGS["audit_logs (id)"]
  end
  subgraph Ext ["Optional Extensions (Ext)"]
    SCHEDULES["scheduled_jobs (id)"]
  end
  REV_U["review_requests.reviewer_id"] --> USERS
  REV_N["review_requests (approval alerts)"] --> NOTIFICATIONS
  REV_A["review_requests (publish sign-off)"] --> AUDIT_LOGS
  FRESH_S["articles.review_due_at"] --> SCHEDULES

```

## Section: Enterprise Multi-Space, Localization & Compliance

### `Knowledge Bases, Access Rules & Translations V1`

```mermaid
erDiagram
  KNOWLEDGE_BASES {
    uuid id PK
    uuid organization_id FK
    uuid config_id FK
    varchar name
    varchar visibility
    varchar custom_domain UK
  }
  COLLECTIONS {
    uuid id PK
    uuid knowledge_base_id FK
  }
  SPACE_ACCESS_RULES {
    uuid knowledge_base_id PK, FK
    uuid role_id PK, FK
    varchar permission_level
  }
  ARTICLE_LOCALIZATIONS {
    uuid id PK
    uuid article_id FK
    varchar locale_code FK
    int source_version_number
    varchar localized_title
    varchar localized_slug
    text localized_body
    boolean is_outdated
  }
  KNOWLEDGE_BASES ||--o{ COLLECTIONS : "structures"
  KNOWLEDGE_BASES ||--o{ SPACE_ACCESS_RULES : "restricts via"
  ARTICLES ||--o{ ARTICLE_LOCALIZATIONS : "translated into"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    ORGS["organizations (id)"]
    ROLES["authorization_roles (id)"]
  end
  subgraph Utils ["Standard Utilities (Utils)"]
    CONFIGS["configurations (id)"]
    BILLING["billing_plans (id)"]
  end
  subgraph Ext ["Optional Extensions (Ext)"]
    LOCALES["locales (code)"]
    INTEGRATIONS["integrations_webhooks (id)"]
    DATA_GOV["data_retention_policies (id)"]
  end
  KB_O["knowledge_bases.organization_id"] --> ORGS
  KB_C["knowledge_bases.config_id"] --> CONFIGS
  KB_B["knowledge_bases (seat/space limits)"] --> BILLING
  ACC_R["space_access_rules.role_id"] --> ROLES
  LOC_C["article_localizations.locale_code"] --> LOCALES
  WIDGET_I["knowledge_bases (help widget / bot sync)"] --> INTEGRATIONS
  GOV_D["article_versions / feedback"] --> DATA_GOV

```

## Section: Table Classification Summary

### `Base/Entity Tables V1`

```mermaid
flowchart TD
  subgraph Base_Entity ["Base / Entity Tables"]
    KNOWLEDGE_BASES["knowledge_bases"]
    COLLECTIONS["collections"]
    ARTICLES["articles"]
    ARTICLE_VERSIONS["article_versions"]
    ARTICLE_LOCALIZATIONS["article_localizations"]
    ARTICLE_FEEDBACK["article_feedback"]
    CONTENT_GAPS["content_gaps"]
    REVIEW_REQUESTS["review_requests"]
  end

```

### `Lookup Tables V1`

```mermaid
flowchart TD
  subgraph Lookup ["Lookup Tables"]
    ARTICLE_STATUSES["article_statuses (ref/enum)"]
    VISIBILITY_LEVELS["visibility_levels (ref/enum)"]
    FEEDBACK_REASONS["feedback_reasons (ref/enum)"]
    REVIEW_STATUSES["review_statuses (ref/enum)"]
  end

```

### `Junction Tables V1`

```mermaid
flowchart TD
  subgraph Junction ["Junction / Association Tables"]
    ARTICLE_ASSETS["article_assets"]
    ARTICLE_TAXONOMIES["article_taxonomies"]
    RELATED_ARTICLES["related_articles"]
    SPACE_ACCESS_RULES["space_access_rules"]
  end

```

## Section: Final

### `Final V1`

```mermaid
erDiagram
  KNOWLEDGE_BASES {
    uuid id PK
    uuid organization_id FK
    uuid config_id FK
    varchar name
    varchar visibility
    varchar custom_domain UK
  }
  SPACE_ACCESS_RULES {
    uuid knowledge_base_id PK, FK
    uuid role_id PK, FK
    varchar permission_level
  }
  COLLECTIONS {
    uuid id PK
    uuid knowledge_base_id FK
    uuid parent_collection_id FK
    varchar name
    varchar slug UK
    int display_order
  }
  ARTICLES {
    uuid id PK
    uuid collection_id FK
    uuid parent_article_id FK
    uuid author_id FK
    uuid owner_id FK
    uuid current_version_id FK
    varchar title
    varchar slug UK
    text body_markdown
    varchar status
    timestamp verified_at
    timestamp review_due_at
  }
  ARTICLE_VERSIONS {
    uuid id PK
    uuid article_id FK
    uuid created_by FK
    int version_number
    varchar title_snapshot
    text body_snapshot
    timestamp created_at
  }
  ARTICLE_LOCALIZATIONS {
    uuid id PK
    uuid article_id FK
    varchar locale_code FK
    int source_version_number
    varchar localized_title
    text localized_body
    boolean is_outdated
  }
  ARTICLE_ASSETS {
    uuid article_id PK, FK
    uuid file_id PK, FK
    varchar asset_role
  }
  ARTICLE_TAXONOMIES {
    uuid article_id PK, FK
    uuid taxonomy_term_id PK, FK
  }
  RELATED_ARTICLES {
    uuid source_article_id PK, FK
    uuid target_article_id PK, FK
    varchar relation_type
  }
  ARTICLE_FEEDBACK {
    uuid id PK
    uuid article_id FK
    uuid user_id FK
    boolean is_helpful
    varchar reason_code
    text comment
  }
  CONTENT_GAPS {
    uuid id PK
    varchar search_query
    int zero_result_count
    uuid resolved_article_id FK
    varchar status
  }
  REVIEW_REQUESTS {
    uuid id PK
    uuid article_id FK
    uuid version_id FK
    uuid submitted_by FK
    uuid reviewer_id FK
    varchar status
  }

  KNOWLEDGE_BASES ||--o{ SPACE_ACCESS_RULES : "enforces"
  KNOWLEDGE_BASES ||--o{ COLLECTIONS : "organizes"
  COLLECTIONS ||--o{ COLLECTIONS : "nests"
  COLLECTIONS ||--o{ ARTICLES : "contains"
  ARTICLES ||--o{ ARTICLES : "nests sub-pages"
  ARTICLES ||--o{ ARTICLE_VERSIONS : "tracks"
  ARTICLES ||--o{ ARTICLE_LOCALIZATIONS : "localizes"
  ARTICLES ||--o{ ARTICLE_ASSETS : "embeds"
  ARTICLES ||--o{ ARTICLE_TAXONOMIES : "categorizes"
  ARTICLES ||--o{ RELATED_ARTICLES : "links"
  ARTICLES ||--o{ ARTICLE_FEEDBACK : "collects"
  ARTICLES ||--o{ CONTENT_GAPS : "addresses"
  ARTICLES ||--o{ REVIEW_REQUESTS : "undergoes"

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
    LOGGING["system_logs (id)"]
  end
  subgraph Ext ["Optional Extensions (Ext)"]
    LOCALES["locales (code)"]
    SCHEDULES["scheduled_jobs (id)"]
    INTEGRATIONS["integrations_webhooks (id)"]
    DATA_GOV["data_retention_policies (id)"]
  end

  KNOWLEDGE_BASES["knowledge_bases"] --> ORGS
  KNOWLEDGE_BASES --> CONFIGS
  KNOWLEDGE_BASES --> BILLING
  KNOWLEDGE_BASES --> INTEGRATIONS
  SPACE_ACCESS_RULES["space_access_rules"] --> ROLES
  ARTICLES["articles"] --> USERS
  ARTICLES --> SEARCH
  ARTICLES --> ENGAGEMENTS
  ARTICLES --> SCHEDULES
  ARTICLE_VERSIONS["article_versions"] --> USERS
  ARTICLE_LOCALIZATIONS["article_localizations"] --> LOCALES
  ARTICLE_ASSETS["article_assets"] --> FILES
  ARTICLE_TAXONOMIES["article_taxonomies"] --> TAXONOMIES
  ARTICLE_FEEDBACK["article_feedback"] --> USERS
  CONTENT_GAPS["content_gaps"] --> LOGGING
  REVIEW_REQUESTS["review_requests"] --> USERS
  REVIEW_REQUESTS --> NOTIFS
  REVIEW_REQUESTS --> AUDIT
  GOVERNANCE["kb_entities"] --> DATA_GOV

```
