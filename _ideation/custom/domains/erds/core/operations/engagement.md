# Engagement

## Section: Reactions & Bookmarks

### `Polymorphic Reactions & Bookmarks V1`

```mermaid
erDiagram
    reaction_types ||--o{ reactions : "defines"

    reactions {
        uuid id PK
        uuid organization_id FK
        uuid user_id FK
        int reaction_type_id FK
        string entity_type
        uuid entity_id
        timestamp created_at
    }

    bookmarks {
        uuid id PK
        uuid organization_id FK
        uuid user_id FK
        string entity_type
        uuid entity_id
        string folder_name
        timestamp created_at
    }

    reaction_types {
        int id PK
        string code
        string emoji
        string label
    }

```

```mermaid
flowchart TD
    subgraph Ops_Engagement [Ops: Engagement]
        E_ORG[organization_id]
        E_USR[user_id]
    end
    subgraph Fnd_Core [Fnd: Core Foundation]
        F_ORG[organizations.id]
        F_USR[users.id]
    end
    E_ORG --> F_ORG
    E_USR --> F_USR

```

## Section: Threaded Discussions & Mentions

### `Polymorphic Comments & Replies V1`

```mermaid
erDiagram
    comments ||--o{ comments : "replies_to"
    comment_statuses ||--o{ comments : "tracks"

    comments {
        uuid id PK
        uuid organization_id FK
        uuid author_id FK
        uuid parent_comment_id FK
        int status_id FK
        string entity_type
        uuid entity_id
        text body
        boolean is_pinned
        timestamp edited_at
        timestamp created_at
    }

    comment_statuses {
        int id PK
        string code
    }

```

### `User Mentions & Comment Moderation V2`

```mermaid
erDiagram
    comments ||--o{ comment_mentions : "tags"
    comments ||--o{ comment_reports : "flagged_by"
    report_reasons ||--o{ comment_reports : "categorizes"

    comments {
        uuid id PK
        text body
    }

    comment_mentions {
        uuid id PK
        uuid comment_id FK
        uuid mentioned_user_id FK
        boolean is_notified
        timestamp created_at
    }

    comment_reports {
        uuid id PK
        uuid comment_id FK
        uuid reported_by FK
        int reason_id FK
        string resolution_status
        uuid resolved_by FK
        timestamp created_at
    }

    report_reasons {
        int id PK
        string code
    }

```

```mermaid
flowchart TD
    subgraph Ops_Engagement [Ops: Engagement]
        CM_USR[comment_mentions.mentioned_user_id]
        CR_USR[comment_reports.reported_by / resolved_by]
    end
    subgraph Fnd_Core [Fnd: Core Foundation]
        F_USR[users.id]
    end
    subgraph Utils [Utils: Standard Utilities]
        U_NOTIF[notifications.id]
    end
    CM_USR --> F_USR
    CR_USR --> F_USR
    CM_USR -.->|triggers| U_NOTIF

```

## Section: User Following & Subscriptions

### `Entity & User Subscriptions V1`

```mermaid
erDiagram
    subscription_levels ||--o{ entity_subscriptions : "configures"

    user_follows {
        uuid follower_id PK, FK
        uuid following_id PK, FK
        uuid organization_id FK
        timestamp created_at
    }

    entity_subscriptions {
        uuid id PK
        uuid organization_id FK
        uuid user_id FK
        int level_id FK
        string entity_type
        uuid entity_id
        timestamp created_at
    }

    subscription_levels {
        int id PK
        string code
        string description
    }

```

## Section: Announcements, Onboarding & Changelogs

### `In-App Announcements & Read Receipts V1`

```mermaid
erDiagram
    announcement_types ||--o{ announcements : "classifies"
    announcements ||--o{ announcement_receipts : "acknowledged_by"
    announcements ||--o{ announcement_target_roles : "scoped_to"

    announcements {
        uuid id PK
        uuid organization_id FK
        uuid created_by FK
        int type_id FK
        string title
        text content
        string cta_url
        boolean require_acknowledgment
        timestamp starts_at
        timestamp expires_at
        timestamp created_at
    }

    announcement_receipts {
        uuid announcement_id PK, FK
        uuid user_id PK, FK
        timestamp viewed_at
        timestamp dismissed_at
        timestamp acknowledged_at
    }

    announcement_target_roles {
        uuid announcement_id PK, FK
        uuid role_id PK, FK
    }

    announcement_types {
        int id PK
        string code
    }

```

```mermaid
flowchart TD
    subgraph Ops_Engagement [Ops: Engagement]
        ATR_ROLE[announcement_target_roles.role_id]
    end
    subgraph Fnd_Core [Fnd: Core Foundation]
        F_ROLE[roles.id]
    end
    ATR_ROLE --> F_ROLE

```

### `Interactive Onboarding Checklists V2`

```mermaid
erDiagram
    onboarding_checklists ||--o{ onboarding_steps : "contains"
    onboarding_steps ||--o{ user_onboarding_progress : "completed_by"

    onboarding_checklists {
        uuid id PK
        uuid organization_id FK
        string code
        string title
        boolean is_active
        timestamp created_at
    }

    onboarding_steps {
        uuid id PK
        uuid checklist_id FK
        string title
        string action_route
        int sort_order
        boolean is_required
    }

    user_onboarding_progress {
        uuid user_id PK, FK
        uuid step_id PK, FK
        timestamp completed_at
    }

```

## Section: Feedback, Ratings & NPS Surveys

### `Ratings, Reviews & Feature Requests V1`

```mermaid
erDiagram
    feedback_categories ||--o{ user_feedback : "groups"
    feedback_statuses ||--o{ user_feedback : "tracks"
    user_feedback ||--o{ feedback_upvotes : "voted_by"

    entity_ratings {
        uuid id PK
        uuid organization_id FK
        uuid user_id FK
        string entity_type
        uuid entity_id
        int score
        text review_text
        timestamp created_at
    }

    user_feedback {
        uuid id PK
        uuid organization_id FK
        uuid submitted_by FK
        int category_id FK
        int status_id FK
        string title
        text description
        int upvote_count
        timestamp created_at
    }

    feedback_upvotes {
        uuid feedback_id PK, FK
        uuid user_id PK, FK
        timestamp created_at
    }

    feedback_categories {
        int id PK
        string code
    }

    feedback_statuses {
        int id PK
        string code
    }

```

### `Targeted NPS & CSAT Campaigns V2`

```mermaid
erDiagram
    survey_campaigns ||--o{ survey_responses : "collects"

    survey_campaigns {
        uuid id PK
        uuid organization_id FK
        string survey_type
        string question_prompt
        int sample_percentage
        boolean is_active
        timestamp starts_at
        timestamp ends_at
    }

    survey_responses {
        uuid id PK
        uuid campaign_id FK
        uuid user_id FK
        int score
        text verbatim_comment
        string page_context
        timestamp submitted_at
    }

```

## Section: Gamification, Streaks & Engagement Scoring

### `Badges, Points & Activity Streaks V1`

```mermaid
erDiagram
    badges ||--o{ user_badges : "awarded_as"
    point_rules ||--o{ user_point_ledger : "grants"

    badges {
        uuid id PK
        uuid organization_id FK
        string code
        string name
        string icon_url
        jsonb criteria_rule
    }

    user_badges {
        uuid id PK
        uuid user_id FK
        uuid badge_id FK
        timestamp awarded_at
    }

    point_rules {
        uuid id PK
        uuid organization_id FK
        string event_code
        int points_awarded
        int daily_cap
        boolean is_active
    }

    user_point_ledger {
        uuid id PK
        uuid organization_id FK
        uuid user_id FK
        uuid rule_id FK
        int points_delta
        string reference_entity_type
        uuid reference_entity_id
        timestamp created_at
    }

    user_streaks {
        uuid user_id PK, FK
        uuid organization_id PK, FK
        int current_streak_days
        int longest_streak_days
        date last_active_date
        int freeze_tokens_remaining
    }

```

### `Organization & User Health Scoring V2`

```mermaid
erDiagram
    engagement_health_tiers ||--o{ engagement_scores : "classifies"

    engagement_scores {
        uuid id PK
        uuid organization_id FK
        uuid user_id FK
        int health_tier_id FK
        decimal composite_score
        int active_days_30d
        int feature_adoption_count
        timestamp calculated_at
    }

    engagement_health_tiers {
        int id PK
        string code
        int min_score
        int max_score
    }

```

## Section: Table Classification Summary

### `Base/Entity Tables V1`

```mermaid
flowchart TD
    subgraph Base_Entity_Tables [Base & Entity Tables]
        direction TB
        subgraph Core_Interactions [Reactions, Comments & Subscriptions]
            reactions
            bookmarks
            comments
            comment_mentions
            comment_reports
            entity_subscriptions
        end
        subgraph Comms_Feedback [Announcements, Onboarding & Feedback]
            announcements
            onboarding_checklists
            onboarding_steps
            entity_ratings
            user_feedback
            survey_campaigns
            survey_responses
        end
        subgraph Gamification_Scoring [Gamification & Health Scoring]
            badges
            user_badges
            point_rules
            user_point_ledger
            user_streaks
            engagement_scores
        end
    end

```

### `Lookup Tables V1`

```mermaid
flowchart TD
    subgraph Lookup_Tables [Lookup & Reference Tables]
        direction TB
        reaction_types
        comment_statuses
        report_reasons
        subscription_levels
        announcement_types
        feedback_categories
        feedback_statuses
        engagement_health_tiers
    end

```

### `Junction Tables V1`

```mermaid
flowchart TD
    subgraph Junction_Tables [Junction Tables]
        direction TB
        user_follows
        announcement_receipts
        announcement_target_roles
        user_onboarding_progress
        feedback_upvotes
    end

```

## Section: Final

### `Final V1`

```mermaid
erDiagram
    %% Reactions & Comments
    reaction_types ||--o{ reactions : "defines"
    comment_statuses ||--o{ comments : "tracks"
    comments ||--o{ comments : "replies_to"
    comments ||--o{ comment_mentions : "tags"
    comments ||--o{ comment_reports : "flagged_by"
    report_reasons ||--o{ comment_reports : "categorizes"

    %% Subscriptions
    subscription_levels ||--o{ entity_subscriptions : "configures"

    %% Announcements & Onboarding
    announcement_types ||--o{ announcements : "classifies"
    announcements ||--o{ announcement_receipts : "acknowledged_by"
    announcements ||--o{ announcement_target_roles : "scoped_to"
    onboarding_checklists ||--o{ onboarding_steps : "contains"
    onboarding_steps ||--o{ user_onboarding_progress : "completed_by"

    %% Feedback & Surveys
    feedback_categories ||--o{ user_feedback : "groups"
    feedback_statuses ||--o{ user_feedback : "tracks"
    user_feedback ||--o{ feedback_upvotes : "voted_by"
    survey_campaigns ||--o{ survey_responses : "collects"

    %% Gamification & Scoring
    badges ||--o{ user_badges : "awarded_as"
    point_rules ||--o{ user_point_ledger : "grants"
    engagement_health_tiers ||--o{ engagement_scores : "classifies"

    reactions {
        uuid id PK
        uuid organization_id FK
        uuid user_id FK
        int reaction_type_id FK
        string entity_type
        uuid entity_id
        timestamp created_at
    }

    bookmarks {
        uuid id PK
        uuid organization_id FK
        uuid user_id FK
        string entity_type
        uuid entity_id
        string folder_name
        timestamp created_at
    }

    comments {
        uuid id PK
        uuid organization_id FK
        uuid author_id FK
        uuid parent_comment_id FK
        int status_id FK
        string entity_type
        uuid entity_id
        text body
        boolean is_pinned
        timestamp created_at
    }

    comment_mentions {
        uuid id PK
        uuid comment_id FK
        uuid mentioned_user_id FK
        boolean is_notified
        timestamp created_at
    }

    comment_reports {
        uuid id PK
        uuid comment_id FK
        uuid reported_by FK
        int reason_id FK
        string resolution_status
        uuid resolved_by FK
        timestamp created_at
    }

    user_follows {
        uuid follower_id PK, FK
        uuid following_id PK, FK
        uuid organization_id FK
        timestamp created_at
    }

    entity_subscriptions {
        uuid id PK
        uuid organization_id FK
        uuid user_id FK
        int level_id FK
        string entity_type
        uuid entity_id
        timestamp created_at
    }

    announcements {
        uuid id PK
        uuid organization_id FK
        uuid created_by FK
        int type_id FK
        string title
        text content
        boolean require_acknowledgment
        timestamp starts_at
        timestamp expires_at
    }

    announcement_receipts {
        uuid announcement_id PK, FK
        uuid user_id PK, FK
        timestamp viewed_at
        timestamp acknowledged_at
    }

    announcement_target_roles {
        uuid announcement_id PK, FK
        uuid role_id PK, FK
    }

    onboarding_checklists {
        uuid id PK
        uuid organization_id FK
        string code
        string title
        boolean is_active
    }

    onboarding_steps {
        uuid id PK
        uuid checklist_id FK
        string title
        string action_route
        int sort_order
    }

    user_onboarding_progress {
        uuid user_id PK, FK
        uuid step_id PK, FK
        timestamp completed_at
    }

    entity_ratings {
        uuid id PK
        uuid organization_id FK
        uuid user_id FK
        string entity_type
        uuid entity_id
        int score
        text review_text
        timestamp created_at
    }

    user_feedback {
        uuid id PK
        uuid organization_id FK
        uuid submitted_by FK
        int category_id FK
        int status_id FK
        string title
        text description
        int upvote_count
        timestamp created_at
    }

    feedback_upvotes {
        uuid feedback_id PK, FK
        uuid user_id PK, FK
        timestamp created_at
    }

    survey_campaigns {
        uuid id PK
        uuid organization_id FK
        string survey_type
        string question_prompt
        boolean is_active
        timestamp starts_at
    }

    survey_responses {
        uuid id PK
        uuid campaign_id FK
        uuid user_id FK
        int score
        text verbatim_comment
        timestamp submitted_at
    }

    badges {
        uuid id PK
        uuid organization_id FK
        string code
        string name
        jsonb criteria_rule
    }

    user_badges {
        uuid id PK
        uuid user_id FK
        uuid badge_id FK
        timestamp awarded_at
    }

    point_rules {
        uuid id PK
        uuid organization_id FK
        string event_code
        int points_awarded
        boolean is_active
    }

    user_point_ledger {
        uuid id PK
        uuid organization_id FK
        uuid user_id FK
        uuid rule_id FK
        int points_delta
        timestamp created_at
    }

    user_streaks {
        uuid user_id PK, FK
        uuid organization_id PK, FK
        int current_streak_days
        int longest_streak_days
        date last_active_date
    }

    engagement_scores {
        uuid id PK
        uuid organization_id FK
        uuid user_id FK
        int health_tier_id FK
        decimal composite_score
        timestamp calculated_at
    }

    reaction_types {
        int id PK
        string code
    }
    comment_statuses {
        int id PK
        string code
    }
    report_reasons {
        int id PK
        string code
    }
    subscription_levels {
        int id PK
        string code
    }
    announcement_types {
        int id PK
        string code
    }
    feedback_categories {
        int id PK
        string code
    }
    feedback_statuses {
        int id PK
        string code
    }
    engagement_health_tiers {
        int id PK
        string code
    }

```

```mermaid
flowchart TD
    subgraph Ops_Engagement [Ops: Engagement]
        E_ORG[organization_id]
        E_USR[user_id / author_id / follower_id / submitted_by]
        E_ROLE[announcement_target_roles.role_id]
    end

    subgraph Fnd_Core [Fnd: Core Foundation]
        F_ORG[organizations.id]
        F_USR[users.id]
        F_ROLE[roles.id]
    end

    subgraph Utils [Utils: Standard Utilities]
        U_NOTIF[notifications.id]
        U_FILE[files.id]
    end

    E_ORG --> F_ORG
    E_USR --> F_USR
    E_ROLE --> F_ROLE
    Ops_Engagement -.->|triggers| U_NOTIF
    Ops_Engagement -.->|attaches| U_FILE

```
