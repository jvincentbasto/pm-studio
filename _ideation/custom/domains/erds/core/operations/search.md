# Search

## Section: Search Execution, History & Caching

### `Search Execution & Query History V1`

```mermaid
erDiagram
    search_scopes ||--o{ searches : "restricts"

    searches {
        uuid id PK
        uuid organization_id FK
        uuid user_id FK
        int scope_id FK
        string query_text
        string normalized_query
        int result_count
        int latency_ms
        timestamp searched_at
    }

    search_scopes {
        int id PK
        string code
        string entity_type
    }

```

```mermaid
flowchart TD
    subgraph Ops_Search [Ops: Search]
        S_ORG[organization_id]
        S_USR[user_id]
    end
    subgraph Fnd_Core [Fnd: Core Foundation]
        F_ORG[organizations.id]
        F_USR[users.id]
    end
    S_ORG --> F_ORG
    S_USR --> F_USR

```

### `Query Result Caching V2`

```mermaid
erDiagram
    search_scopes ||--o{ search_cache_entries : "partitions"

    search_cache_entries {
        uuid id PK
        uuid organization_id FK
        int scope_id FK
        string query_hash
        jsonb filter_payload
        jsonb cached_result_ids
        int total_hits
        timestamp expires_at
        timestamp created_at
    }

    search_scopes {
        int id PK
        string code
    }

```

## Section: Saved Searches, Filters & Smart Collections

### `Saved Searches & Structured Filters V1`

```mermaid
erDiagram
    search_scopes ||--o{ saved_searches : "targets"
    saved_searches ||--o{ saved_search_filters : "applies"
    filter_operators ||--o{ saved_search_filters : "evaluates"

    saved_searches {
        uuid id PK
        uuid organization_id FK
        uuid user_id FK
        int scope_id FK
        string name
        string query_text
        boolean is_shared
        boolean alert_on_new_matches
        timestamp created_at
    }

    saved_search_filters {
        uuid id PK
        uuid saved_search_id FK
        int operator_id FK
        string field_name
        jsonb filter_value
        int sort_order
    }

    search_scopes {
        int id PK
        string code
    }

    filter_operators {
        int id PK
        string code
    }

```

### `Search Collections & Tagging V2`

```mermaid
erDiagram
    search_collections ||--o{ search_collection_items : "groups"
    saved_searches ||--o{ search_collection_items : "curated_in"
    search_tags ||--o{ search_tag_assignments : "labels"
    saved_searches ||--o{ search_tag_assignments : "tagged_with"

    search_collections {
        uuid id PK
        uuid organization_id FK
        uuid owner_id FK
        string name
        string description
        boolean is_public
        timestamp created_at
    }

    search_collection_items {
        uuid collection_id PK, FK
        uuid saved_search_id PK, FK
        int sort_order
        timestamp added_at
    }

    search_tags {
        uuid id PK
        uuid organization_id FK
        string name
        string color_hex
    }

    search_tag_assignments {
        uuid tag_id PK, FK
        uuid saved_search_id PK, FK
        timestamp assigned_at
    }

    saved_searches {
        uuid id PK
        string name
    }

```

## Section: Autocomplete, Synonyms & Relevance Tuning

### `Autocomplete Suggestions & Synonyms V1`

```mermaid
erDiagram
    search_synonym_types ||--o{ search_synonyms : "classifies"

    search_suggestions {
        uuid id PK
        uuid organization_id FK
        string language_code FK
        string prefix_term
        string suggested_query
        int popularity_score
        boolean is_promoted
        timestamp updated_at
    }

    search_synonyms {
        uuid id PK
        uuid organization_id FK
        string language_code FK
        int synonym_type_id FK
        string source_term
        jsonb mapped_terms
        boolean is_active
    }

    search_synonym_types {
        int id PK
        string code
    }

```

```mermaid
flowchart TD
    subgraph Ops_Search [Ops: Search]
        SS_LANG[search_suggestions.language_code]
        SYN_LANG[search_synonyms.language_code]
    end
    subgraph Ext [Ext: Optional Extensions]
        E_LANG[languages.code]
    end
    SS_LANG --> E_LANG
    SYN_LANG --> E_LANG

```

### `Relevance Boosting & Result Pinning Rules V2`

```mermaid
erDiagram
    search_scopes ||--o{ search_boost_rules : "applies_to"

    search_boost_rules {
        uuid id PK
        uuid organization_id FK
        int scope_id FK
        string trigger_query_pattern
        string target_entity_type
        uuid target_entity_id
        string rule_action
        decimal boost_weight
        int pinned_position
        boolean is_active
        timestamp expires_at
    }

    search_scopes {
        int id PK
        string code
    }

```

## Section: Search Indexing, Multi-Provider & Vector Search

### `Search Engines & Global Configurations V1`

```mermaid
erDiagram
    search_engine_providers ||--o{ search_engines : "implements"
    search_engines ||--o{ search_configurations : "powers"

    search_engines {
        uuid id PK
        int provider_id FK
        string name
        string endpoint_uri
        boolean is_default
        boolean is_healthy
        timestamp updated_at
    }

    search_configurations {
        uuid id PK
        uuid organization_id FK
        uuid search_engine_id FK
        string language_code FK
        int min_query_length
        boolean fuzzy_matching_enabled
        int typo_tolerance_distance
        jsonb field_weights
    }

    search_engine_providers {
        int id PK
        string code
    }

```

### `Search Indices, Sync Jobs & Vector Embeddings V2`

```mermaid
erDiagram
    search_engines ||--o{ search_indices : "hosts"
    search_indices ||--o{ search_index_documents : "indexes"
    search_indices ||--o{ search_reindex_jobs : "rebuilt_by"

    search_indices {
        uuid id PK
        uuid search_engine_id FK
        string index_name
        string entity_type
        string language_code FK
        int schema_version
        string status
        timestamp last_synced_at
    }

    search_index_documents {
        uuid id PK
        uuid search_index_id FK
        uuid organization_id FK
        string entity_type
        uuid entity_id
        string content_checksum
        jsonb indexed_payload
        string embedding_model
        timestamp indexed_at
    }

    search_reindex_jobs {
        uuid id PK
        uuid search_index_id FK
        uuid triggered_by FK
        string job_status
        bigint documents_processed
        timestamp started_at
        timestamp completed_at
    }

    search_engines {
        uuid id PK
        string name
    }

```

## Section: Search Analytics & Click-Through Telemetry

### `Query Metrics & Result Click Tracking V1`

```mermaid
erDiagram
    searches ||--o{ search_click_events : "generates"

    searches {
        uuid id PK
        string query_text
    }

    search_click_events {
        uuid id PK
        uuid search_id FK
        uuid user_id FK
        string clicked_entity_type
        uuid clicked_entity_id
        int result_rank_position
        timestamp clicked_at
    }

    search_analytics {
        uuid id PK
        uuid organization_id FK
        date bucket_date
        string normalized_query
        bigint search_count
        bigint zero_result_count
        bigint click_count
        decimal click_through_rate
        int avg_latency_ms
    }

```

## Section: Table Classification Summary

### `Base/Entity Tables V1`

```mermaid
flowchart TD
    subgraph Base_Entity_Tables [Base & Entity Tables]
        direction TB
        subgraph Query_User [Query, Cache & Saved Searches]
            searches
            search_cache_entries
            saved_searches
            saved_search_filters
            search_collections
            search_tags
        end
        subgraph Relevance_Telemetry [Relevance & Analytics]
            search_suggestions
            search_synonyms
            search_boost_rules
            search_click_events
            search_analytics
        end
        subgraph Infra_Indexing [Engines, Indices & Vector Docs]
            search_engines
            search_configurations
            search_indices
            search_index_documents
            search_reindex_jobs
        end
    end

```

### `Lookup Tables V1`

```mermaid
flowchart TD
    subgraph Lookup_Tables [Lookup & Reference Tables]
        direction TB
        search_scopes
        filter_operators
        search_synonym_types
        search_engine_providers
    end

```

### `Junction Tables V1`

```mermaid
flowchart TD
    subgraph Junction_Tables [Junction Tables]
        direction TB
        search_collection_items
        search_tag_assignments
    end

```

## Section: Final

### `Final V1`

```mermaid
erDiagram
    %% Execution, Cache & Clicks
    search_scopes ||--o{ searches : "restricts"
    search_scopes ||--o{ search_cache_entries : "partitions"
    searches ||--o{ search_click_events : "generates"

    %% Saved Searches, Filters, Collections & Tags
    search_scopes ||--o{ saved_searches : "targets"
    saved_searches ||--o{ saved_search_filters : "applies"
    filter_operators ||--o{ saved_search_filters : "evaluates"
    search_collections ||--o{ search_collection_items : "groups"
    saved_searches ||--o{ search_collection_items : "curated_in"
    search_tags ||--o{ search_tag_assignments : "labels"
    saved_searches ||--o{ search_tag_assignments : "tagged_with"

    %% Suggestions, Synonyms & Boosting
    search_synonym_types ||--o{ search_synonyms : "classifies"
    search_scopes ||--o{ search_boost_rules : "applies_to"

    %% Engines, Configs & Indices
    search_engine_providers ||--o{ search_engines : "implements"
    search_engines ||--o{ search_configurations : "powers"
    search_engines ||--o{ search_indices : "hosts"
    search_indices ||--o{ search_index_documents : "indexes"
    search_indices ||--o{ search_reindex_jobs : "rebuilt_by"

    searches {
        uuid id PK
        uuid organization_id FK
        uuid user_id FK
        int scope_id FK
        string query_text
        string normalized_query
        int result_count
        int latency_ms
        timestamp searched_at
    }

    search_cache_entries {
        uuid id PK
        uuid organization_id FK
        int scope_id FK
        string query_hash
        jsonb cached_result_ids
        timestamp expires_at
    }

    saved_searches {
        uuid id PK
        uuid organization_id FK
        uuid user_id FK
        int scope_id FK
        string name
        string query_text
        boolean is_shared
        timestamp created_at
    }

    saved_search_filters {
        uuid id PK
        uuid saved_search_id FK
        int operator_id FK
        string field_name
        jsonb filter_value
    }

    search_collections {
        uuid id PK
        uuid organization_id FK
        uuid owner_id FK
        string name
        boolean is_public
    }

    search_collection_items {
        uuid collection_id PK, FK
        uuid saved_search_id PK, FK
        int sort_order
    }

    search_tags {
        uuid id PK
        uuid organization_id FK
        string name
        string color_hex
    }

    search_tag_assignments {
        uuid tag_id PK, FK
        uuid saved_search_id PK, FK
    }

    search_suggestions {
        uuid id PK
        uuid organization_id FK
        string language_code FK
        string prefix_term
        string suggested_query
        int popularity_score
    }

    search_synonyms {
        uuid id PK
        uuid organization_id FK
        string language_code FK
        int synonym_type_id FK
        string source_term
        jsonb mapped_terms
    }

    search_boost_rules {
        uuid id PK
        uuid organization_id FK
        int scope_id FK
        string trigger_query_pattern
        string target_entity_type
        uuid target_entity_id
        decimal boost_weight
    }

    search_engines {
        uuid id PK
        int provider_id FK
        string name
        string endpoint_uri
        boolean is_default
    }

    search_configurations {
        uuid id PK
        uuid organization_id FK
        uuid search_engine_id FK
        string language_code FK
        boolean fuzzy_matching_enabled
        jsonb field_weights
    }

    search_indices {
        uuid id PK
        uuid search_engine_id FK
        string index_name
        string entity_type
        string language_code FK
        string status
    }

    search_index_documents {
        uuid id PK
        uuid search_index_id FK
        uuid organization_id FK
        string entity_type
        uuid entity_id
        string content_checksum
        timestamp indexed_at
    }

    search_reindex_jobs {
        uuid id PK
        uuid search_index_id FK
        uuid triggered_by FK
        string job_status
        bigint documents_processed
    }

    search_click_events {
        uuid id PK
        uuid search_id FK
        uuid user_id FK
        string clicked_entity_type
        uuid clicked_entity_id
        int result_rank_position
        timestamp clicked_at
    }

    search_analytics {
        uuid id PK
        uuid organization_id FK
        date bucket_date
        string normalized_query
        bigint search_count
        bigint zero_result_count
        decimal click_through_rate
    }

    search_scopes {
        int id PK
        string code
    }
    filter_operators {
        int id PK
        string code
    }
    search_synonym_types {
        int id PK
        string code
    }
    search_engine_providers {
        int id PK
        string code
    }

```

```mermaid
flowchart TD
    subgraph Ops_Search [Ops: Search]
        S_ORG[organization_id]
        S_USR[user_id / owner_id / triggered_by]
        S_LANG[language_code]
    end

    subgraph Fnd_Core [Fnd: Core Foundation]
        F_ORG[organizations.id]
        F_USR[users.id]
    end

    subgraph Ext [Ext: Optional Extensions]
        E_LANG[languages.code]
    end

    S_ORG --> F_ORG
    S_USR --> F_USR
    S_LANG --> E_LANG

```
