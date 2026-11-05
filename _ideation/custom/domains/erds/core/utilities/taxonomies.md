# Taxonomies

## Section: System Reference Lookups

### `System Reference Lookups V1`

```mermaid
erDiagram
  taxonomy_types {
    uuid id PK
    varchar code UK
    varchar name
  }
  term_statuses {
    uuid id PK
    varchar code UK
    varchar name
  }
  term_relation_types {
    uuid id PK
    varchar code UK
    varchar name
  }

```

## Section: Flat Tags (Basic)

### `Flat Tags (Basic) V1`

Simple Unstructured Tags

```mermaid
erDiagram
  tags {
    uuid id PK
    varchar slug UK
    varchar name
    varchar color_hex
    timestamp created_at
  }

```

## Section: Taxonomies & Hierarchical Terms

### `Vocabularies & Categories V2`

Grouped & Nested Classification Trees

```mermaid
erDiagram
  taxonomy_types ||--o{ taxonomies : defines_behavior
  taxonomies ||--o{ taxonomy_terms : contains
  taxonomy_terms ||--o{ taxonomy_terms : parent_of
  term_statuses ||--o{ taxonomy_terms : has_status
  taxonomies {
    uuid id PK
    uuid type_id FK
    uuid organization_id FK
    varchar code UK
    varchar name
    boolean is_hierarchical
    boolean allow_multiple
    boolean is_controlled
  }
  taxonomy_terms {
    uuid id PK
    uuid taxonomy_id FK
    uuid parent_id FK
    uuid status_id FK
    varchar slug
    varchar name
    ltree materialized_path
    int depth
    int sort_order
  }

```

### `Localized Vocabularies & Term Merges V3`

Multi-Language Labels, Rich Metadata & Deprecation Redirects

```mermaid
erDiagram
  taxonomy_types ||--o{ taxonomies : defines_behavior
  taxonomies ||--o{ taxonomy_terms : contains
  taxonomy_terms ||--o{ taxonomy_terms : parent_of
  taxonomy_terms ||--o{ taxonomy_terms : merged_into
  taxonomy_terms ||--o{ taxonomy_term_translations : localized_in
  term_statuses ||--o{ taxonomy_terms : has_status
  taxonomies {
    uuid id PK
    uuid type_id FK
    uuid organization_id FK
    uuid created_by FK
    varchar code UK
    varchar name
    boolean is_hierarchical
    boolean allow_multiple
    boolean is_controlled
    boolean is_system
  }
  taxonomy_terms {
    uuid id PK
    uuid taxonomy_id FK
    uuid parent_id FK
    uuid merged_into_term_id FK
    uuid status_id FK
    varchar slug
    varchar name
    varchar color_hex
    varchar icon
    jsonb metadata
    ltree materialized_path
    int depth
    int sort_order
    int usage_count
  }
  taxonomy_term_translations {
    uuid id PK
    uuid term_id FK
    varchar locale_code FK
    varchar translated_slug
    varchar translated_name
    text description
  }

```

```mermaid
flowchart TD
  subgraph Taxonomies ["Utils: Taxonomies"]
    TAX_ORG["taxonomies.organization_id"]
    TAX_BY["taxonomies.created_by"]
    TRM_LOC["taxonomy_term_translations.locale_code"]
  end
  subgraph Foundation ["Fnd: Core Foundation"]
    ORGS["organizations.id"]
    USERS["users.id"]
  end
  subgraph Localization ["Ext: Localization"]
    LOCALES["locales.code"]
  end
  TAX_ORG --> ORGS
  TAX_BY --> USERS
  TRM_LOC --> LOCALES

```

## Section: Polymorphic Entity Tagging

### `Entity Tagging V1`

Single-Entity File Tags — Legacy/Basic

```mermaid
erDiagram
  tags ||--o{ file_tags : tags
  file_tags {
    uuid id PK
    uuid file_id FK
    uuid tag_id FK
    timestamp created_at
  }

```

```mermaid
flowchart TD
  subgraph Taxonomies ["Utils: Taxonomies"]
    FT_FILE["file_tags.file_id"]
  end
  subgraph File_Management ["Utils: File Management"]
    FILES["files.id"]
  end
  FT_FILE --> FILES

```

### `Polymorphic Term Assignments V2`

Universal Cross-Module Tagging

```mermaid
erDiagram
  taxonomy_terms ||--o{ term_assignments : applied_via
  term_assignments {
    uuid id PK
    uuid term_id FK
    varchar entity_type
    uuid entity_id
    uuid assigned_by FK
    varchar assignment_source
    decimal confidence_score
    timestamp assigned_at
  }

```

```mermaid
flowchart TD
  subgraph Taxonomies ["Utils: Taxonomies"]
    ASN_BY["term_assignments.assigned_by"]
  end
  subgraph Foundation ["Fnd: Core Foundation"]
    USERS["users.id"]
  end
  ASN_BY --> USERS

```

## Section: Synonyms & Semantic Graph (Enterprise Thesaurus)

### `Synonyms & Term Relations V1`

Aliases, Merge Redirects & Related Concepts

```mermaid
erDiagram
  taxonomy_terms ||--o{ term_synonyms : aliased_by
  taxonomy_terms ||--o{ term_relations : source_term
  taxonomy_terms ||--o{ term_relations : target_term
  term_relation_types ||--o{ term_relations : categorizes
  term_synonyms {
    uuid id PK
    uuid term_id FK
    varchar locale_code FK
    varchar alias_slug
    varchar alias_name
    boolean is_preferred
  }
  term_relations {
    uuid id PK
    uuid source_term_id FK
    uuid target_term_id FK
    uuid relation_type_id FK
    decimal weight
  }

```

```mermaid
flowchart TD
  subgraph Taxonomies ["Utils: Taxonomies"]
    SYN_LOC["term_synonyms.locale_code"]
  end
  subgraph Localization ["Ext: Localization"]
    LOCALES["locales.code"]
  end
  SYN_LOC --> LOCALES

```

## Section: Scope Rules, Facets & Auto-Classification

### `Scope Rules & Facets V1`

Controlling Which Entities Can Use Which Taxonomies

```mermaid
erDiagram
  taxonomies ||--o{ taxonomy_entity_scopes : enabled_for
  taxonomy_entity_scopes {
    uuid id PK
    uuid taxonomy_id FK
    varchar entity_type
    boolean is_required
    int max_selections
    boolean is_filterable_facet
    int facet_sort_order
  }

```

### `Auto-Tagging & Classification Rules V2`

Automated Rule & Keyword Tagging

```mermaid
erDiagram
  taxonomy_terms ||--o{ taxonomy_auto_rules : auto_assigns
  taxonomy_auto_rules {
    uuid id PK
    uuid term_id FK
    varchar entity_type
    varchar match_field
    varchar match_operator
    text match_pattern
    decimal confidence_score
    int priority
    boolean is_active
  }

```

## Section: Table Classification Summary

### `Base/Entity Tables V1`

```mermaid
flowchart TD
  subgraph Base_Entity ["Base / Entity Tables"]
    tags
    taxonomies
    taxonomy_terms
    taxonomy_term_translations
    term_synonyms
    taxonomy_entity_scopes
    taxonomy_auto_rules
  end

```

### `Lookup Tables V1`

```mermaid
flowchart TD
  subgraph Lookup ["Lookup Tables"]
    taxonomy_types
    term_statuses
    term_relation_types
  end

```

### `Junction Tables V1`

```mermaid
flowchart TD
  subgraph Junction ["Junction / Association Tables"]
    file_tags
    term_assignments
    term_relations
  end

```

## Section: Final

### `Final V1`

```mermaid
erDiagram
  taxonomy_types ||--o{ taxonomies : type
  term_statuses ||--o{ taxonomy_terms : status
  term_relation_types ||--o{ term_relations : relation_type

  taxonomies ||--o{ taxonomy_terms : contains
  taxonomies ||--o{ taxonomy_entity_scopes : scoped_to

  taxonomy_terms ||--o{ taxonomy_terms : parent
  taxonomy_terms ||--o{ taxonomy_terms : merged_into
  taxonomy_terms ||--o{ taxonomy_term_translations : translations
  taxonomy_terms ||--o{ term_assignments : tagged_on
  taxonomy_terms ||--o{ term_synonyms : synonyms
  taxonomy_terms ||--o{ term_relations : source
  taxonomy_terms ||--o{ term_relations : target
  taxonomy_terms ||--o{ taxonomy_auto_rules : auto_rules

  taxonomy_types { uuid id PK }
  term_statuses { uuid id PK }
  term_relation_types { uuid id PK }
  taxonomies { uuid id PK }
  taxonomy_terms { uuid id PK }
  taxonomy_term_translations { uuid id PK }
  taxonomy_entity_scopes { uuid id PK }
  taxonomy_auto_rules { uuid id PK }
  term_assignments { uuid id PK }
  term_synonyms { uuid id PK }
  term_relations { uuid id PK }

```

```mermaid
flowchart TD
  subgraph Taxonomies ["Utils: Taxonomies"]
    TAX_ORG["taxonomies.organization_id"]
    TAX_BY["taxonomies.created_by"]
    ASN_BY["term_assignments.assigned_by"]
    TRM_LOC["taxonomy_term_translations.locale_code"]
    SYN_LOC["term_synonyms.locale_code"]
  end
  subgraph Foundation ["Fnd: Core Foundation"]
    ORGS["organizations.id"]
    USERS["users.id"]
  end
  subgraph Localization ["Ext: Localization"]
    LOCALES["locales.code"]
  end
  TAX_ORG --> ORGS
  TAX_BY --> USERS
  ASN_BY --> USERS
  TRM_LOC --> LOCALES
  SYN_LOC --> LOCALES

```
