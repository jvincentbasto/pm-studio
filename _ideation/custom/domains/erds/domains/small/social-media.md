# Social Media

## Section: Profiles & Social Feed

### `Profiles, Posts & Media Attachments V1`

```mermaid
erDiagram
  SOCIAL_PROFILES {
    uuid user_id PK, FK
    varchar handle UK
    varchar display_name
    text bio
    uuid avatar_file_id FK
    uuid banner_file_id FK
    boolean is_private
    boolean is_verified
    int followers_count
    int following_count
  }
  SOCIAL_POSTS {
    uuid id PK
    uuid author_id FK
    uuid parent_post_id FK
    uuid quoted_post_id FK
    text content
    varchar visibility
    varchar post_type
    timestamp expires_at
    timestamp created_at
  }
  POST_MEDIA {
    uuid id PK
    uuid post_id FK
    uuid file_id FK
    varchar media_type
    varchar alt_text
    int display_order
  }
  SOCIAL_PROFILES ||--o{ SOCIAL_POSTS : "publishes"
  SOCIAL_POSTS ||--o{ SOCIAL_POSTS : "replies or quotes"
  SOCIAL_POSTS ||--o{ POST_MEDIA : "embeds"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    USERS["users (id)"]
  end
  subgraph Utils ["Standard Utilities (Utils)"]
    FILES["files (id)"]
  end
  PROF_U["social_profiles.user_id"] --> USERS
  PROF_F["social_profiles (avatar / banner)"] --> FILES
  POST_A["social_posts.author_id"] --> USERS
  MEDIA_F["post_media.file_id"] --> FILES

```

### `Hashtags, Mentions & Feed Discovery V2`

```mermaid
erDiagram
  SOCIAL_POSTS {
    uuid id PK
  }
  POST_TAXONOMIES {
    uuid post_id PK, FK
    uuid taxonomy_term_id PK, FK
  }
  POST_MENTIONS {
    uuid id PK
    uuid post_id FK
    uuid mentioned_user_id FK
    uuid notification_id FK
  }
  BOOKMARKS {
    uuid user_id PK, FK
    uuid post_id PK, FK
    timestamp saved_at
  }
  SOCIAL_POSTS ||--o{ POST_TAXONOMIES : "tagged with hashtags"
  SOCIAL_POSTS ||--o{ POST_MENTIONS : "tags"
  SOCIAL_POSTS ||--o{ BOOKMARKS : "saved by"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    USERS["users (id)"]
  end
  subgraph Utils ["Standard Utilities (Utils)"]
    TAXONOMIES["taxonomy_terms (hashtags)"]
    NOTIFICATIONS["notifications (id)"]
  end
  subgraph Ops ["Operational Tracking (Ops)"]
    ENGAGEMENTS["engagements (likes / reposts / views)"]
    SEARCH_IDX["search_indices (trending & discovery)"]
  end
  TAX_P["post_taxonomies.taxonomy_term_id"] --> TAXONOMIES
  MEN_U["post_mentions.mentioned_user_id"] --> USERS
  MEN_N["post_mentions.notification_id"] --> NOTIFICATIONS
  BOOK_U["bookmarks.user_id"] --> USERS
  POST_E["social_posts.id"] --> ENGAGEMENTS
  POST_S["social_posts.id"] --> SEARCH_IDX

```

## Section: Social Graph & Connections

### `Follows, Lists & User Blocks V1`

```mermaid
erDiagram
  USER_FOLLOWS {
    uuid follower_id PK, FK
    uuid followee_id PK, FK
    varchar status
    timestamp created_at
  }
  USER_BLOCKS {
    uuid blocker_id PK, FK
    uuid blocked_id PK, FK
    varchar block_type
    timestamp created_at
  }
  CURATED_LISTS {
    uuid id PK
    uuid owner_id FK
    varchar name
    text description
    boolean is_private
  }
  LIST_MEMBERS {
    uuid list_id PK, FK
    uuid member_user_id PK, FK
    timestamp added_at
  }
  CURATED_LISTS ||--o{ LIST_MEMBERS : "groups"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    USERS["users (id)"]
  end
  subgraph Utils ["Standard Utilities (Utils)"]
    NOTIFICATIONS["notifications (follow alerts)"]
  end
  FOL_U["user_follows (follower / followee)"] --> USERS
  FOL_N["user_follows"] --> NOTIFICATIONS
  BLK_U["user_blocks (blocker / blocked)"] --> USERS
  LST_O["curated_lists.owner_id"] --> USERS
  LST_M["list_members.member_user_id"] --> USERS

```

## Section: Direct Messaging & Conversations

### `Threads, Participants & Encrypted Messages V1`

```mermaid
erDiagram
  CONVERSATIONS {
    uuid id PK
    varchar type
    varchar title
    uuid avatar_file_id FK
    timestamp last_message_at
  }
  CONVERSATION_PARTICIPANTS {
    uuid conversation_id PK, FK
    uuid user_id PK, FK
    varchar role
    timestamp last_read_at
    boolean is_muted
  }
  DIRECT_MESSAGES {
    uuid id PK
    uuid conversation_id FK
    uuid sender_id FK
    uuid shared_post_id FK
    uuid attachment_file_id FK
    text encrypted_body
    timestamp created_at
  }
  CONVERSATIONS ||--o{ CONVERSATION_PARTICIPANTS : "includes"
  CONVERSATIONS ||--o{ DIRECT_MESSAGES : "contains"
  SOCIAL_POSTS ||--o{ DIRECT_MESSAGES : "shared inside"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    USERS["users (id)"]
    SECURITY["security_keys (e2ee)"]
  end
  subgraph Utils ["Standard Utilities (Utils)"]
    FILES["files (id)"]
    NOTIFICATIONS["notifications (push alerts)"]
  end
  PART_U["conversation_participants.user_id"] --> USERS
  MSG_S["direct_messages.sender_id"] --> USERS
  MSG_F["direct_messages.attachment_file_id"] --> FILES
  MSG_K["direct_messages.encrypted_body"] --> SECURITY
  MSG_N["direct_messages"] --> NOTIFICATIONS

```

## Section: Creator Monetization & Brand Accounts

### `Creator Subscriptions, Tips & Verified Orgs V1`

```mermaid
erDiagram
  BRAND_PROFILES {
    uuid id PK
    uuid organization_id FK
    uuid profile_user_id FK
    varchar badge_type
  }
  CREATOR_TIERS {
    uuid id PK
    uuid creator_id FK
    uuid billing_plan_id FK
    varchar name
    text perks_description
  }
  CREATOR_SUBSCRIPTIONS {
    uuid id PK
    uuid subscriber_id FK
    uuid tier_id FK
    varchar status
    timestamp renews_at
  }
  CREATOR_TIERS ||--o{ CREATOR_SUBSCRIPTIONS : "grants subscriber access"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    ORGS["organizations (id)"]
    USERS["users (id)"]
  end
  subgraph Utils ["Standard Utilities (Utils)"]
    BILLING["billing_plans (id)"]
  end
  BRAND_O["brand_profiles.organization_id"] --> ORGS
  BRAND_U["brand_profiles.profile_user_id"] --> USERS
  TIER_C["creator_tiers.creator_id"] --> USERS
  TIER_B["creator_tiers.billing_plan_id"] --> BILLING
  SUB_U["creator_subscriptions.subscriber_id"] --> USERS

```

## Section: Trust, Safety & Enterprise Governance

### `Content Moderation, Community Notes & Compliance V1`

```mermaid
erDiagram
  SOCIAL_POSTS {
    uuid id PK
    uuid schedule_job_id FK
    varchar locale_code FK
  }
  SAFETY_REPORTS {
    uuid id PK
    uuid reporter_id FK
    uuid target_post_id FK
    uuid target_user_id FK
    varchar violation_category
    varchar status
  }
  CONTENT_LABELS {
    uuid id PK
    uuid post_id FK
    uuid applied_by FK
    varchar label_type
    text context_note
    boolean is_community_note
  }
  SOCIAL_POSTS ||--o{ SAFETY_REPORTS : "flagged via"
  SOCIAL_POSTS ||--o{ CONTENT_LABELS : "annotated with"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    USERS["users (id)"]
    ROLES["authorization_roles (trust & safety)"]
  end
  subgraph Ops ["Operational Tracking (Ops)"]
    AUDIT["audit_logs (moderation history)"]
    LOGGING["system_logs (spam & abuse signals)"]
  end
  subgraph Ext ["Optional Extensions (Ext)"]
    SCHEDULES["scheduled_jobs (post scheduling)"]
    LOCALES["locales (post language)"]
    INTEGRATIONS["integrations_webhooks (social APIs)"]
    DATA_GOV["data_retention_policies (GDPR / exports)"]
  end
  POST_S["social_posts.schedule_job_id"] --> SCHEDULES
  POST_L["social_posts.locale_code"] --> LOCALES
  REP_U["safety_reports.reporter_id"] --> USERS
  REP_A["safety_reports"] --> AUDIT
  LBL_R["content_labels.applied_by"] --> ROLES
  ABUSE_L["social_posts / messages"] --> LOGGING
  API_I["social_posts / profiles"] --> INTEGRATIONS
  GOV_D["social_entities"] --> DATA_GOV

```

## Section: Table Classification Summary

### `Base/Entity Tables V1`

```mermaid
flowchart TD
  subgraph Base_Entity ["Base / Entity Tables"]
    SOCIAL_PROFILES["social_profiles"]
    BRAND_PROFILES["brand_profiles"]
    SOCIAL_POSTS["social_posts"]
    POST_MEDIA["post_media"]
    POST_MENTIONS["post_mentions"]
    CURATED_LISTS["curated_lists"]
    CONVERSATIONS["conversations"]
    DIRECT_MESSAGES["direct_messages"]
    CREATOR_TIERS["creator_tiers"]
    CREATOR_SUBSCRIPTIONS["creator_subscriptions"]
    SAFETY_REPORTS["safety_reports"]
    CONTENT_LABELS["content_labels"]
  end

```

### `Lookup Tables V1`

```mermaid
flowchart TD
  subgraph Lookup ["Lookup Tables"]
    POST_VISIBILITIES["post_visibilities (ref/enum)"]
    POST_TYPES["post_types (ref/enum)"]
    FOLLOW_STATUSES["follow_statuses (ref/enum)"]
    VIOLATION_CATEGORIES["violation_categories (ref/enum)"]
    LABEL_TYPES["label_types (ref/enum)"]
  end

```

### `Junction Tables V1`

```mermaid
flowchart TD
  subgraph Junction ["Junction / Association Tables"]
    POST_TAXONOMIES["post_taxonomies"]
    BOOKMARKS["bookmarks"]
    USER_FOLLOWS["user_follows"]
    USER_BLOCKS["user_blocks"]
    LIST_MEMBERS["list_members"]
    CONVERSATION_PARTICIPANTS["conversation_participants"]
  end

```

## Section: Final

### `Final V1`

```mermaid
erDiagram
  SOCIAL_PROFILES {
    uuid user_id PK, FK
    varchar handle UK
    varchar display_name
    text bio
    uuid avatar_file_id FK
    boolean is_private
    boolean is_verified
  }
  BRAND_PROFILES {
    uuid id PK
    uuid organization_id FK
    uuid profile_user_id FK
    varchar badge_type
  }
  SOCIAL_POSTS {
    uuid id PK
    uuid author_id FK
    uuid parent_post_id FK
    uuid quoted_post_id FK
    uuid schedule_job_id FK
    varchar locale_code FK
    text content
    varchar visibility
    varchar post_type
    timestamp expires_at
  }
  POST_MEDIA {
    uuid id PK
    uuid post_id FK
    uuid file_id FK
    varchar media_type
    int display_order
  }
  POST_TAXONOMIES {
    uuid post_id PK, FK
    uuid taxonomy_term_id PK, FK
  }
  POST_MENTIONS {
    uuid id PK
    uuid post_id FK
    uuid mentioned_user_id FK
    uuid notification_id FK
  }
  BOOKMARKS {
    uuid user_id PK, FK
    uuid post_id PK, FK
    timestamp saved_at
  }
  USER_FOLLOWS {
    uuid follower_id PK, FK
    uuid followee_id PK, FK
    varchar status
  }
  USER_BLOCKS {
    uuid blocker_id PK, FK
    uuid blocked_id PK, FK
    varchar block_type
  }
  CURATED_LISTS {
    uuid id PK
    uuid owner_id FK
    varchar name
    boolean is_private
  }
  LIST_MEMBERS {
    uuid list_id PK, FK
    uuid member_user_id PK, FK
  }
  CONVERSATIONS {
    uuid id PK
    varchar type
    varchar title
    timestamp last_message_at
  }
  CONVERSATION_PARTICIPANTS {
    uuid conversation_id PK, FK
    uuid user_id PK, FK
    varchar role
    timestamp last_read_at
  }
  DIRECT_MESSAGES {
    uuid id PK
    uuid conversation_id FK
    uuid sender_id FK
    uuid shared_post_id FK
    uuid attachment_file_id FK
    text encrypted_body
  }
  CREATOR_TIERS {
    uuid id PK
    uuid creator_id FK
    uuid billing_plan_id FK
    varchar name
  }
  CREATOR_SUBSCRIPTIONS {
    uuid id PK
    uuid subscriber_id FK
    uuid tier_id FK
    varchar status
  }
  SAFETY_REPORTS {
    uuid id PK
    uuid reporter_id FK
    uuid target_post_id FK
    uuid target_user_id FK
    varchar violation_category
    varchar status
  }
  CONTENT_LABELS {
    uuid id PK
    uuid post_id FK
    uuid applied_by FK
    varchar label_type
    boolean is_community_note
  }

  SOCIAL_PROFILES ||--o{ SOCIAL_POSTS : "publishes"
  SOCIAL_POSTS ||--o{ SOCIAL_POSTS : "replies or quotes"
  SOCIAL_POSTS ||--o{ POST_MEDIA : "attaches"
  SOCIAL_POSTS ||--o{ POST_TAXONOMIES : "categorizes"
  SOCIAL_POSTS ||--o{ POST_MENTIONS : "mentions"
  SOCIAL_POSTS ||--o{ BOOKMARKS : "saved by"
  CURATED_LISTS ||--o{ LIST_MEMBERS : "includes"
  CONVERSATIONS ||--o{ CONVERSATION_PARTICIPANTS : "has"
  CONVERSATIONS ||--o{ DIRECT_MESSAGES : "contains"
  SOCIAL_POSTS ||--o{ DIRECT_MESSAGES : "shared in"
  CREATOR_TIERS ||--o{ CREATOR_SUBSCRIPTIONS : "enrolls"
  SOCIAL_POSTS ||--o{ SAFETY_REPORTS : "reported via"
  SOCIAL_POSTS ||--o{ CONTENT_LABELS : "labeled by"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    USERS["users (id)"]
    ORGS["organizations (id)"]
    ROLES["authorization_roles (id)"]
    SECURITY["security_keys (id)"]
  end
  subgraph Utils ["Standard Utilities (Utils)"]
    FILES["files (id)"]
    TAXONOMIES["taxonomy_terms (id)"]
    BILLING["billing_plans (id)"]
    NOTIFS["notifications (id)"]
  end
  subgraph Ops ["Operational Tracking (Ops)"]
    ENGAGEMENTS["engagements (id)"]
    AUDIT["audit_logs (id)"]
    SEARCH["search_indices (id)"]
    LOGGING["system_logs (id)"]
  end
  subgraph Ext ["Optional Extensions (Ext)"]
    SCHEDULES["scheduled_jobs (id)"]
    LOCALES["locales (code)"]
    INTEGRATIONS["integrations_webhooks (id)"]
    DATA_GOV["data_retention_policies (id)"]
  end

  SOCIAL_PROFILES["social_profiles"] --> USERS
  SOCIAL_PROFILES --> FILES
  BRAND_PROFILES["brand_profiles"] --> ORGS
  SOCIAL_POSTS["social_posts"] --> USERS
  SOCIAL_POSTS --> ENGAGEMENTS
  SOCIAL_POSTS --> SEARCH
  SOCIAL_POSTS --> SCHEDULES
  SOCIAL_POSTS --> LOCALES
  POST_MEDIA["post_media"] --> FILES
  POST_TAXONOMIES["post_taxonomies"] --> TAXONOMIES
  POST_MENTIONS["post_mentions"] --> USERS
  POST_MENTIONS --> NOTIFS
  BOOKMARKS["bookmarks"] --> USERS
  USER_FOLLOWS["user_follows"] --> USERS
  USER_FOLLOWS --> NOTIFS
  USER_BLOCKS["user_blocks"] --> USERS
  CURATED_LISTS["curated_lists"] --> USERS
  LIST_MEMBERS["list_members"] --> USERS
  CONVERSATION_PARTICIPANTS["conversation_participants"] --> USERS
  DIRECT_MESSAGES["direct_messages"] --> USERS
  DIRECT_MESSAGES --> FILES
  DIRECT_MESSAGES --> SECURITY
  DIRECT_MESSAGES --> NOTIFS
  CREATOR_TIERS["creator_tiers"] --> USERS
  CREATOR_TIERS --> BILLING
  CREATOR_SUBSCRIPTIONS["creator_subscriptions"] --> USERS
  SAFETY_REPORTS["safety_reports"] --> USERS
  SAFETY_REPORTS --> AUDIT
  CONTENT_LABELS["content_labels"] --> ROLES
  ABUSE_SIGNALS["social_entities"] --> LOGGING
  API_WEBHOOKS["social_events"] --> INTEGRATIONS
  GOVERNANCE["social_entities"] --> DATA_GOV

```
