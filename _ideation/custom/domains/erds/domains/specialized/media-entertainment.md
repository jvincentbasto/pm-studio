# Media & Entertainment

## Section: Content Catalog, Rights & Media Assets

### `Titles, Seasons/Episodes & Streaming Renditions V1`

```mermaid
erDiagram
  MEDIA_TITLE {
    uuid id PK
    varchar title_code UK "SERIES-STRM-001, FILM-INDIE-042, LIVE-FEST-2026"
    varchar title_name
    varchar content_type "MOVIE, TV_SERIES, DOCUMENTARY, PODCAST_SHOW, LIVE_EVENT"
    int release_year
    int duration_seconds "Nullable for multi-episode series"
    varchar content_rating "G, PG, PG_13, R_18, TV_MA"
    varchar synopsis
    boolean is_published
  }

  EPISODE_OR_CHAPTER {
    uuid id PK
    uuid title_id FK
    int season_number
    int episode_number
    varchar episode_title
    int duration_seconds
    date air_or_release_date
  }

  MEDIA_ASSET_RENDITION {
    uuid id PK
    uuid title_id FK
    uuid episode_id FK "Nullable for standalone movie/event"
    varchar rendition_code UK "HLS_1080P_H264, DASH_4K_AV1, AUDIO_AAC_256K"
    varchar format_container "HLS_M3U8, MPEG_DASH, MP3_AAC, WEBRTC_LIVE"
    varchar video_codec
    varchar audio_codec
    int bitrate_kbps
    varchar drm_scheme "WIDEVINE, FAIRPLAY, PLAYREADY, NONE"
    varchar stream_manifest_url
    varchar encoding_status "QUEUED, TRANSCODING, READY, ARCHIVED"
  }

  CONTENT_RIGHTS_WINDOW {
    uuid id PK
    uuid title_id FK
    uuid licensor_org_id FK "Ref: Fnd.ORGANIZATION (Studio/Distributor)"
    char territory_country_code "ISO-3166 alpha-2 e.g. PH, US, SG"
    varchar license_model "SVOD_SUBSCRIPTION, AVOD_AD_SUPPORTED, TVOD_RENTAL_BUY, LIVE_PPV"
    timestamptz license_starts_at
    timestamptz license_ends_at
  }

  MEDIA_TITLE ||--o{ EPISODE_OR_CHAPTER : "structures"
  MEDIA_TITLE ||--|{ MEDIA_ASSET_RENDITION : "encodes_into"
  EPISODE_OR_CHAPTER ||--o{ MEDIA_ASSET_RENDITION : "delivers"
  MEDIA_TITLE ||--|{ CONTENT_RIGHTS_WINDOW : "governed_by"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_ORG["ORGANIZATION (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_TAX["GENRE_MOOD_TAG (id)"]
    Utils_FILE["POSTER_TRAILER_SUBTITLE_FILE (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    Ext_INTG["CDN_PACKAGER_DRM_GATEWAY (id)"]
  end

  subgraph Catalog_V1 ["Catalog & Rights V1"]
    MEDIA_TITLE["MEDIA_TITLE (id)"]
    MEDIA_ASSET_RENDITION["MEDIA_ASSET_RENDITION (id)"]
    CONTENT_RIGHTS_WINDOW["CONTENT_RIGHTS_WINDOW (licensor_org_id)"]
  end

  MEDIA_TITLE -.->|sci-fi, action, drama, K-drama tags| Utils_TAX
  MEDIA_TITLE -.->|key art, SRT/VTT captions, trailers| Utils_FILE
  MEDIA_ASSET_RENDITION -.->|signs HLS/DASH URLs & Widevine/FairPlay keys| Ext_INTG
  CONTENT_RIGHTS_WINDOW -->|licensor_org_id -> id| Fnd_ORG

```

## Section: Subscriber Accounts, Profiles & Entitlements

### `Accounts, Viewer Profiles & Subscription Plans V1`

```mermaid
erDiagram
  STREAMING_ACCOUNT {
    uuid id PK
    uuid user_id FK "Ref: Fnd.USER"
    varchar account_code UK
    char billing_country_code
    varchar account_status "TRIAL, ACTIVE, PAST_DUE, CANCELLED, SUSPENDED"
    timestamptz created_at
  }

  VIEWER_PROFILE {
    uuid id PK
    uuid account_id FK
    varchar profile_name
    varchar avatar_code
    boolean is_kids_profile
    varchar maturity_rating_cap "G, PG, PG_13, R_18"
    varchar preferred_audio_lang
    varchar preferred_subtitle_lang
  }

  SUBSCRIPTION_PLAN {
    uuid id PK
    varchar plan_code UK "MOBILE_BASIC, STD_HD_2DEV, ULTRA_4K_4DEV, AD_LITE_MONTHLY"
    varchar plan_name
    varchar billing_interval "MONTHLY, QUARTERLY, ANNUAL"
    decimal price_amount
    char currency_code
    int max_concurrent_streams
    int max_offline_downloads
    boolean is_ad_supported
    boolean is_active
  }

  ACCOUNT_SUBSCRIPTION {
    uuid id PK
    uuid account_id FK
    uuid plan_id FK
    varchar status "ACTIVE, GRACE_PERIOD, PAUSED, EXPIRED, CANCELLED"
    timestamptz current_period_start
    timestamptz current_period_end
    boolean auto_renew
  }

  STREAMING_ACCOUNT ||--|{ VIEWER_PROFILE : "contains"
  STREAMING_ACCOUNT ||--o{ ACCOUNT_SUBSCRIPTION : "subscribes_via"
  SUBSCRIPTION_PLAN ||--o{ ACCOUNT_SUBSCRIPTION : "provisions"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_BILLING["RECURRING_CARD_WALLET_BILLING (id)"]
    Utils_NOTIF["RENEWAL_PAYMENT_ALERT (id)"]
  end

  subgraph Subs_V1 ["Accounts & Subscriptions V1"]
    STREAMING_ACCOUNT["STREAMING_ACCOUNT (user_id)"]
    ACCOUNT_SUBSCRIPTION["ACCOUNT_SUBSCRIPTION (id)"]
  end

  STREAMING_ACCOUNT -->|user_id -> id| Fnd_USER
  ACCOUNT_SUBSCRIPTION -.->|charges monthly/annual plan| Utils_BILLING
  ACCOUNT_SUBSCRIPTION -.->|notifies on trial end / failed charge| Utils_NOTIF

```

## Section: Playback Sessions, Watch History & Ads/Royalties

### `Watch Progress, QoE Telemetry & Ad/Creator Payouts V1`

```mermaid
erDiagram
  PLAYBACK_SESSION {
    uuid id PK
    uuid profile_id FK "Ref: VIEWER_PROFILE"
    uuid title_id FK "Ref: MEDIA_TITLE"
    uuid episode_id FK "Ref: EPISODE_OR_CHAPTER (Nullable)"
    uuid rendition_id FK "Ref: MEDIA_ASSET_RENDITION"
    varchar session_token UK
    varchar device_platform "SMART_TV, IOS, ANDROID, WEB, CONSOLE"
    int resume_position_seconds
    int total_watched_seconds
    int rebuffer_count
    int startup_time_ms
    boolean is_completed
    timestamptz started_at
    timestamptz last_heartbeat_at
  }

  AD_IMPRESSION_EVENT {
    uuid id PK
    uuid playback_session_id FK
    varchar ad_pod_position "PRE_ROLL, MID_ROLL, POST_ROLL"
    varchar campaign_or_advertiser_code
    varchar event_type "IMPRESSION, QUARTILE_25, QUARTILE_50, QUARTILE_75, COMPLETE, CLICK"
    decimal estimated_cpm_revenue
    timestamptz occurred_at
  }

  ROYALTY_PAYOUT_STATEMENT {
    uuid id PK
    uuid licensor_or_creator_org_id FK "Ref: Fnd.ORGANIZATION"
    uuid title_id FK "Ref: MEDIA_TITLE"
    varchar statement_period "e.g., 2026-11"
    bigint total_stream_seconds_or_views
    decimal gross_attributed_revenue
    decimal royalty_share_amount
    char currency_code
    varchar payout_status "CALCULATED, APPROVED, PAID"
    timestamptz paid_at
  }

  PLAYBACK_SESSION ||--o{ AD_IMPRESSION_EVENT : "serves"
  MEDIA_TITLE ||--o{ ROYALTY_PAYOUT_STATEMENT : "accrues"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_ORG["ORGANIZATION (id)"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_BILLING["ROYALTY_SETTLEMENT_TRANSFER (id)"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    Ops_LOG["PLAYER_HEARTBEAT_QOE_STREAM (id)"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    Ext_INTG["SSAI_AD_SERVER_VAST_GW (id)"]
  end

  subgraph Playback_V1 ["Playback, Ads & Royalties V1"]
    PLAYBACK_SESSION["PLAYBACK_SESSION (id)"]
    AD_IMPRESSION_EVENT["AD_IMPRESSION_EVENT (id)"]
    ROYALTY_PAYOUT_STATEMENT["ROYALTY_PAYOUT_STATEMENT (licensor_or_creator_org_id)"]
  end

  PLAYBACK_SESSION -.->|ingests 10s watch heartbeats & QoE| Ops_LOG
  AD_IMPRESSION_EVENT -.->|stitches server-side ads (SSAI/VAST)| Ext_INTG
  ROYALTY_PAYOUT_STATEMENT -->|licensor_or_creator_org_id -> id| Fnd_ORG
  ROYALTY_PAYOUT_STATEMENT -.->|disburses studio/creator payouts| Utils_BILLING

```

## Section: Table Classification Summary

### `Base/Entity Tables V1`

```mermaid
flowchart TD
  subgraph Base_Entity ["Base / Entity Tables"]
    MEDIA_TITLE["MEDIA_TITLE"]
    EPISODE_OR_CHAPTER["EPISODE_OR_CHAPTER"]
    MEDIA_ASSET_RENDITION["MEDIA_ASSET_RENDITION"]
    CONTENT_RIGHTS_WINDOW["CONTENT_RIGHTS_WINDOW"]
    STREAMING_ACCOUNT["STREAMING_ACCOUNT"]
    VIEWER_PROFILE["VIEWER_PROFILE"]
    ACCOUNT_SUBSCRIPTION["ACCOUNT_SUBSCRIPTION"]
    PLAYBACK_SESSION["PLAYBACK_SESSION"]
    AD_IMPRESSION_EVENT["AD_IMPRESSION_EVENT"]
    ROYALTY_PAYOUT_STATEMENT["ROYALTY_PAYOUT_STATEMENT"]
  end

```

### `Lookup Tables V1`

```mermaid
flowchart TD
  subgraph Lookup ["Lookup Tables"]
    SUBSCRIPTION_PLAN["SUBSCRIPTION_PLAN"]
  end

```

### `Junction Tables V1`

```mermaid
flowchart TD
  subgraph Junction ["Junction / Association Tables"]
    ACCT_SUB_JUNC["ACCOUNT_SUBSCRIPTION (STREAMING_ACCOUNT <-> SUBSCRIPTION_PLAN)"]
  end

```

## Section: Final

### `Final V1`

```mermaid
erDiagram
  MEDIA_TITLE ||--o{ EPISODE_OR_CHAPTER : "structures"
  MEDIA_TITLE ||--|{ MEDIA_ASSET_RENDITION : "encodes_into"
  EPISODE_OR_CHAPTER ||--o{ MEDIA_ASSET_RENDITION : "delivers"
  MEDIA_TITLE ||--|{ CONTENT_RIGHTS_WINDOW : "governed_by"
  STREAMING_ACCOUNT ||--|{ VIEWER_PROFILE : "contains"
  STREAMING_ACCOUNT ||--o{ ACCOUNT_SUBSCRIPTION : "subscribes_via"
  SUBSCRIPTION_PLAN ||--o{ ACCOUNT_SUBSCRIPTION : "provisions"
  VIEWER_PROFILE ||--o{ PLAYBACK_SESSION : "watches"
  MEDIA_TITLE ||--o{ PLAYBACK_SESSION : "played_in"
  EPISODE_OR_CHAPTER ||--o{ PLAYBACK_SESSION : "episode_played"
  MEDIA_ASSET_RENDITION ||--o{ PLAYBACK_SESSION : "streamed_via"
  PLAYBACK_SESSION ||--o{ AD_IMPRESSION_EVENT : "serves"
  MEDIA_TITLE ||--o{ ROYALTY_PAYOUT_STATEMENT : "accrues"

```

```mermaid
flowchart TD
  subgraph Fnd ["Core Foundation (Fnd)"]
    Fnd_USER["USER"]
    Fnd_ORG["ORGANIZATION"]
  end

  subgraph Utils ["Standard Utilities (Utils)"]
    Utils_FILE["DOCUMENT_FILE"]
    Utils_NOTIF["NOTIFICATION_TEMPLATE"]
    Utils_TAX["GENRE_MOOD_TAG"]
    Utils_BILLING["BILLING_AND_ROYALTY_LEDGER"]
  end

  subgraph Ops ["Operational Tracking (Ops)"]
    Ops_LOG["PLAYER_HEARTBEAT_QOE_STREAM"]
  end

  subgraph Ext ["Optional Extensions (Ext)"]
    Ext_INTG["CDN_DRM_AND_SSAI_GATEWAY"]
  end

  subgraph Media_Core ["Media & Entertainment Domain Core"]
    MEDIA_TITLE["MEDIA_TITLE"]
    EPISODE_OR_CHAPTER["EPISODE_OR_CHAPTER"]
    MEDIA_ASSET_RENDITION["MEDIA_ASSET_RENDITION"]
    CONTENT_RIGHTS_WINDOW["CONTENT_RIGHTS_WINDOW"]
    STREAMING_ACCOUNT["STREAMING_ACCOUNT"]
    VIEWER_PROFILE["VIEWER_PROFILE"]
    ACCOUNT_SUBSCRIPTION["ACCOUNT_SUBSCRIPTION"]
    PLAYBACK_SESSION["PLAYBACK_SESSION"]
    AD_IMPRESSION_EVENT["AD_IMPRESSION_EVENT"]
    ROYALTY_PAYOUT_STATEMENT["ROYALTY_PAYOUT_STATEMENT"]
  end

  MEDIA_TITLE -.-> Utils_TAX
  MEDIA_TITLE -.-> Utils_FILE
  MEDIA_ASSET_RENDITION -.-> Ext_INTG
  CONTENT_RIGHTS_WINDOW -->|licensor_org_id| Fnd_ORG
  STREAMING_ACCOUNT -->|user_id| Fnd_USER
  ACCOUNT_SUBSCRIPTION -.-> Utils_BILLING
  ACCOUNT_SUBSCRIPTION -.-> Utils_NOTIF
  PLAYBACK_SESSION -.-> Ops_LOG
  AD_IMPRESSION_EVENT -.-> Ext_INTG
  ROYALTY_PAYOUT_STATEMENT -->|licensor_or_creator_org_id| Fnd_ORG
  ROYALTY_PAYOUT_STATEMENT -.-> Utils_BILLING

```
