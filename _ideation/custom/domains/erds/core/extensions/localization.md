# Localization

## Section: Supported Languages

### `Language Registry V1`

```mermaid
erDiagram
    languages {
        uuid id PK
        varchar code UK "ISO 639-1 (en, es, ja)"
        varchar iso_639_3 UK "ISO 639-3 (eng, spa, jpn)"
        varchar name_en
        varchar native_name
        varchar direction "ltr, rtl"
        boolean is_active
        timestamp created_at
        timestamp updated_at
    }

```

## Section: Regional Standards

### `Countries & Timezones V1`

```mermaid
erDiagram
    countries ||--o{ timezones : "spans"

    countries {
        uuid id PK
        varchar iso_alpha2 UK "US, PH, JP"
        varchar iso_alpha3 UK "USA, PHL, JPN"
        varchar numeric_code "840, 608, 392"
        varchar name
        varchar phone_code "+1, +63, +81"
        boolean is_active
        timestamp created_at
        timestamp updated_at
    }

    timezones {
        uuid id PK
        uuid country_id FK
        varchar iana_name UK "America/New_York, Asia/Manila"
        varchar abbreviation "EST, PHT"
        integer utc_offset_minutes
        boolean observes_dst
        boolean is_active
        timestamp created_at
        timestamp updated_at
    }

```

### `Currencies V1`

```mermaid
erDiagram
    currencies {
        uuid id PK
        varchar code UK "ISO 4217 (USD, PHP, EUR)"
        varchar numeric_code "840, 608, 978"
        varchar name
        varchar symbol "$, ₱, €"
        integer decimal_places "2, 0, 3"
        boolean is_active
        timestamp created_at
        timestamp updated_at
    }

```

## Section: Locale Profiles

### `Locale Definitions V1`

```mermaid
erDiagram
    languages ||--o{ locales : "defines base language"
    countries ||--o{ locales : "defines region"
    currencies ||--o{ locales : "sets default currency"
    locales ||--o{ locales : "falls back to"

    languages {
        uuid id PK
        varchar code UK
        varchar native_name
        varchar direction
    }

    countries {
        uuid id PK
        varchar iso_alpha2 UK
        varchar name
    }

    currencies {
        uuid id PK
        varchar code UK
        varchar symbol
    }

    locales {
        uuid id PK
        varchar code UK "BCP 47 (en-US, en-PH, es-419)"
        uuid language_id FK
        uuid country_id FK "Nullable for generic language"
        uuid default_currency_id FK
        uuid fallback_locale_id FK "Self-referencing fallback chain"
        varchar display_name
        boolean is_default
        boolean is_active
        timestamp created_at
        timestamp updated_at
    }

```

## Section: Formatting Rules

### `Regional Formatting V1`

```mermaid
erDiagram
    locales ||--|| formatting_rules : "configures"

    locales {
        uuid id PK
        varchar code UK
    }

    formatting_rules {
        uuid id PK
        uuid locale_id FK
        varchar date_format_short "MM/DD/YYYY, DD/MM/YYYY"
        varchar date_format_long "MMMM D, YYYY"
        varchar time_format "h:mm A, HH:mm"
        integer first_day_of_week "0=Sun, 1=Mon"
        varchar decimal_separator "., ,"
        varchar thousands_separator ",, ."
        varchar currency_position "prefix, suffix"
        boolean currency_space
        varchar measurement_system "metric, imperial"
        timestamp created_at
        timestamp updated_at
    }

```

## Section: UI Translation Keys

### `Key-Value Translations V1`

```mermaid
erDiagram
    translation_keys ||--o{ translation_values : "translated into"
    locales ||--o{ translation_values : "targets"

    locales {
        uuid id PK
        varchar code UK
    }

    translation_keys {
        uuid id PK
        varchar namespace "auth, billing, common"
        varchar key "login.submit_button"
        text description "Translator context"
        integer max_length "UI character constraint"
        boolean is_deprecated
        timestamp created_at
        timestamp updated_at
    }

    translation_values {
        uuid id PK
        uuid translation_key_id FK
        uuid locale_id FK
        text value
        boolean is_verified
        timestamp created_at
        timestamp updated_at
    }

```

## Section: Advanced String Rules

### `ICU & Pluralization V1`

```mermaid
erDiagram
    translation_keys ||--o{ translation_values : "supports plural & gender variants"
    locales ||--o{ translation_values : "targets"

    translation_keys {
        uuid id PK
        varchar namespace
        varchar key
        text description
        varchar screenshot_url "Visual UI context"
        boolean is_plural
        boolean is_gendered
        integer max_length
        timestamp created_at
        timestamp updated_at
    }

    translation_values {
        uuid id PK
        uuid translation_key_id FK
        uuid locale_id FK
        varchar plural_form "zero, one, two, few, many, other"
        varchar gender_form "neutral, masculine, feminine"
        text value
        varchar status "draft, needs_review, approved, published"
        integer version
        uuid translated_by FK
        uuid reviewed_by FK
        timestamp created_at
        timestamp updated_at
    }

```

```mermaid
flowchart TD
    subgraph Localization [Ext: Localization]
        TV_T[translation_values.translated_by]
        TV_R[translation_values.reviewed_by]
    end

    subgraph Foundation [Fnd: Core Foundation]
        USR[users.id]
    end

    TV_T -->|FK -> PK| USR
    TV_R -->|FK -> PK| USR

```

## Section: Entity Translations

### `Dynamic Content Localization V1`

```mermaid
erDiagram
    locales ||--o{ entity_translations : "localizes record into"

    locales {
        uuid id PK
        varchar code UK
    }

    entity_translations {
        uuid id PK
        varchar entity_type "products, articles, plans"
        uuid entity_id "Polymorphic target record ID"
        varchar field_name "title, description, slug"
        uuid locale_id FK
        text translated_value
        varchar status "draft, published"
        uuid updated_by FK
        timestamp created_at
        timestamp updated_at
    }

```

```mermaid
flowchart TD
    subgraph Localization [Ext: Localization]
        ET_U[entity_translations.updated_by]
    end

    subgraph Foundation [Fnd: Core Foundation]
        USR[users.id]
    end

    ET_U -->|FK -> PK| USR

```

## Section: Preference Resolution

### `User & Org Localization V1`

```mermaid
erDiagram
    locales ||--o{ organization_locales : "enabled for tenant"
    locales ||--o{ user_locales : "preferred by user"
    timezones ||--o{ user_locales : "sets display timezone"
    currencies ||--o{ user_locales : "sets display currency"

    locales {
        uuid id PK
        varchar code UK
    }

    timezones {
        uuid id PK
        varchar iana_name UK
    }

    currencies {
        uuid id PK
        varchar code UK
    }

    organization_locales {
        uuid id PK
        uuid organization_id FK
        uuid locale_id FK
        boolean is_default
        boolean is_enabled
        timestamp created_at
        timestamp updated_at
    }

    user_locales {
        uuid id PK
        uuid user_id FK
        uuid locale_id FK
        uuid timezone_id FK
        uuid currency_id FK
        boolean auto_detect_timezone
        timestamp created_at
        timestamp updated_at
    }

```

```mermaid
flowchart TD
    subgraph Localization [Ext: Localization]
        OL[organization_locales.organization_id]
        UL[user_locales.user_id]
    end

    subgraph Foundation [Fnd: Core Foundation]
        ORG[organizations.id]
        USR[users.id]
    end

    OL -->|FK -> PK| ORG
    UL -->|FK -> PK| USR

```

## Section: Domain Translations

### `Taxonomy Translations V1`

```mermaid
erDiagram
    locales ||--o{ taxonomy_translations : "localizes taxonomy"
    locales ||--o{ taxonomy_term_translations : "localizes term"

    locales {
        uuid id PK
        varchar code UK
    }

    taxonomy_translations {
        uuid id PK
        uuid taxonomy_id FK
        uuid locale_id FK
        varchar name
        text description
        timestamp created_at
        timestamp updated_at
    }

    taxonomy_term_translations {
        uuid id PK
        uuid taxonomy_term_id FK
        uuid locale_id FK
        varchar name
        varchar slug
        text description
        timestamp created_at
        timestamp updated_at
    }

```

```mermaid
flowchart TD
    subgraph Localization [Ext: Localization]
        TT[taxonomy_translations.taxonomy_id]
        TTT[taxonomy_term_translations.taxonomy_term_id]
    end

    subgraph Utilities [Utils: Standard Utilities]
        TAX[taxonomies.id]
        TERM[taxonomy_terms.id]
    end

    TT -->|FK -> PK| TAX
    TTT -->|FK -> PK| TERM

```

### `Notification Translations V1`

```mermaid
erDiagram
    locales ||--o{ notification_translations : "localizes template"

    locales {
        uuid id PK
        varchar code UK
    }

    notification_translations {
        uuid id PK
        uuid notification_template_id FK
        uuid locale_id FK
        varchar subject
        text body_html
        text body_text
        varchar push_title
        text push_body
        timestamp created_at
        timestamp updated_at
    }

```

```mermaid
flowchart TD
    subgraph Localization [Ext: Localization]
        NT[notification_translations.notification_template_id]
    end

    subgraph Utilities [Utils: Standard Utilities]
        NTMPL[notification_templates.id]
    end

    NT -->|FK -> PK| NTMPL

```

## Section: Translation Management (TMS)

### `Glossary, Memory & Sync V1`

```mermaid
erDiagram
    locales ||--o{ translation_glossaries : "defines term rules"
    locales ||--o{ translation_memory : "stores source segment"
    locales ||--o{ translation_memory : "stores target segment"
    locales ||--o{ translation_files : "imports/exports bundle"

    locales {
        uuid id PK
        varchar code UK
    }

    translation_glossaries {
        uuid id PK
        uuid organization_id FK "Nullable for system-wide terms"
        uuid locale_id FK
        varchar source_term
        varchar preferred_translation
        boolean do_not_translate
        boolean case_sensitive
        text notes
        timestamp created_at
        timestamp updated_at
    }

    translation_memory {
        uuid id PK
        uuid organization_id FK "Nullable for global memory"
        uuid source_locale_id FK
        uuid target_locale_id FK
        varchar source_hash "SHA-256 of normalized source"
        text source_text
        text target_text
        integer usage_count
        timestamp last_used_at
        timestamp created_at
    }

    translation_files {
        uuid id PK
        uuid organization_id FK
        uuid locale_id FK
        uuid file_id FK "Reference to File Management"
        varchar direction "import, export"
        varchar format "json, po, xliff, csv, arb"
        varchar status "pending, processing, completed, failed"
        integer keys_processed
        text error_log
        uuid created_by FK
        timestamp created_at
        timestamp completed_at
    }

```

```mermaid
flowchart TD
    subgraph Localization [Ext: Localization]
        TG_O[translation_glossaries.organization_id]
        TM_O[translation_memory.organization_id]
        TF_O[translation_files.organization_id]
        TF_U[translation_files.created_by]
        TF_F[translation_files.file_id]
    end

    subgraph Foundation [Fnd: Core Foundation]
        ORG[organizations.id]
        USR[users.id]
    end

    subgraph Utilities [Utils: Standard Utilities]
        FILE[files.id]
    end

    TG_O -->|FK -> PK| ORG
    TM_O -->|FK -> PK| ORG
    TF_O -->|FK -> PK| ORG
    TF_U -->|FK -> PK| USR
    TF_F -->|FK -> PK| FILE

```

## Section: Table Classification Summary

### `Base/Entity Tables V1`

```mermaid
flowchart TD
    subgraph Base_Entity_Tables [Base / Entity Tables]
        LOCALES[locales]
        FMT_RULES[formatting_rules]
        TRANS_KEYS[translation_keys]
        TRANS_VALS[translation_values]
        ENTITY_TRANS[entity_translations]
        TRANS_GLOSS[translation_glossaries]
        TRANS_MEM[translation_memory]
        TRANS_FILES[translation_files]
    end

```

### `Lookup Tables V1`

```mermaid
flowchart TD
    subgraph Lookup_Tables [Lookup Tables]
        LANGUAGES[languages]
        COUNTRIES[countries]
        TIMEZONES[timezones]
        CURRENCIES[currencies]
    end

```

### `Junction Tables V1`

```mermaid
flowchart TD
    subgraph Junction_Tables [Junction / Cross-Domain Tables]
        ORG_LOCALES[organization_locales]
        USER_LOCALES[user_locales]
        TAX_TRANS[taxonomy_translations]
        TAX_TERM_TRANS[taxonomy_term_translations]
        NOTIF_TRANS[notification_translations]
    end

```

## Section: Final

Complete Enterprise Authentication ERD

### `Final V1`

```mermaid
erDiagram
    languages ||--o{ locales : "base language"
    countries ||--o{ timezones : "spans"
    countries ||--o{ locales : "region"
    currencies ||--o{ locales : "default currency"
    locales ||--o{ locales : "fallback"
    locales ||--|| formatting_rules : "formats"
    locales ||--o{ organization_locales : "enabled in"
    locales ||--o{ user_locales : "preferred by"
    timezones ||--o{ user_locales : "user timezone"
    currencies ||--o{ user_locales : "user currency"
    translation_keys ||--o{ translation_values : "has values"
    locales ||--o{ translation_values : "locale"
    locales ||--o{ entity_translations : "localizes entity"
    locales ||--o{ taxonomy_translations : "localizes taxonomy"
    locales ||--o{ taxonomy_term_translations : "localizes term"
    locales ||--o{ notification_translations : "localizes notification"
    locales ||--o{ translation_glossaries : "glossary locale"
    locales ||--o{ translation_memory : "source/target"
    locales ||--o{ translation_files : "bundle locale"

    languages {
        uuid id PK
        varchar code UK
        varchar native_name
        varchar direction
        boolean is_active
    }

    countries {
        uuid id PK
        varchar iso_alpha2 UK
        varchar name
        boolean is_active
    }

    timezones {
        uuid id PK
        uuid country_id FK
        varchar iana_name UK
        integer utc_offset_minutes
    }

    currencies {
        uuid id PK
        varchar code UK
        varchar symbol
        integer decimal_places
    }

    locales {
        uuid id PK
        varchar code UK
        uuid language_id FK
        uuid country_id FK
        uuid default_currency_id FK
        uuid fallback_locale_id FK
        boolean is_default
        boolean is_active
    }

    formatting_rules {
        uuid id PK
        uuid locale_id FK
        varchar date_format_short
        varchar time_format
        varchar decimal_separator
        varchar thousands_separator
    }

    organization_locales {
        uuid id PK
        uuid organization_id FK
        uuid locale_id FK
        boolean is_default
        boolean is_enabled
    }

    user_locales {
        uuid id PK
        uuid user_id FK
        uuid locale_id FK
        uuid timezone_id FK
        uuid currency_id FK
    }

    translation_keys {
        uuid id PK
        varchar namespace
        varchar key
        boolean is_plural
        boolean is_gendered
    }

    translation_values {
        uuid id PK
        uuid translation_key_id FK
        uuid locale_id FK
        varchar plural_form
        varchar gender_form
        text value
        varchar status
        uuid translated_by FK
        uuid reviewed_by FK
    }

    entity_translations {
        uuid id PK
        varchar entity_type
        uuid entity_id
        varchar field_name
        uuid locale_id FK
        text translated_value
        uuid updated_by FK
    }

    taxonomy_translations {
        uuid id PK
        uuid taxonomy_id FK
        uuid locale_id FK
        varchar name
    }

    taxonomy_term_translations {
        uuid id PK
        uuid taxonomy_term_id FK
        uuid locale_id FK
        varchar name
        varchar slug
    }

    notification_translations {
        uuid id PK
        uuid notification_template_id FK
        uuid locale_id FK
        varchar subject
        text body_html
    }

    translation_glossaries {
        uuid id PK
        uuid organization_id FK
        uuid locale_id FK
        varchar source_term
        varchar preferred_translation
        boolean do_not_translate
    }

    translation_memory {
        uuid id PK
        uuid organization_id FK
        uuid source_locale_id FK
        uuid target_locale_id FK
        varchar source_hash
        text source_text
        text target_text
    }

    translation_files {
        uuid id PK
        uuid organization_id FK
        uuid locale_id FK
        uuid file_id FK
        varchar direction
        varchar format
        varchar status
        uuid created_by FK
    }

```

```mermaid
flowchart TD
    subgraph Localization [Ext: Localization]
        OL[organization_locales.organization_id]
        TG_O[translation_glossaries.organization_id]
        TM_O[translation_memory.organization_id]
        TF_O[translation_files.organization_id]
        UL[user_locales.user_id]
        TV_T[translation_values.translated_by]
        TV_R[translation_values.reviewed_by]
        ET_U[entity_translations.updated_by]
        TF_U[translation_files.created_by]
        TT[taxonomy_translations.taxonomy_id]
        TTT[taxonomy_term_translations.taxonomy_term_id]
        NT[notification_translations.notification_template_id]
        TF_F[translation_files.file_id]
    end

    subgraph Foundation [Fnd: Core Foundation]
        ORG[organizations.id]
        USR[users.id]
    end

    subgraph Utilities [Utils: Standard Utilities]
        TAX[taxonomies.id]
        TERM[taxonomy_terms.id]
        NTMPL[notification_templates.id]
        FILE[files.id]
    end

    OL -->|FK -> PK| ORG
    TG_O -->|FK -> PK| ORG
    TM_O -->|FK -> PK| ORG
    TF_O -->|FK -> PK| ORG
    UL -->|FK -> PK| USR
    TV_T -->|FK -> PK| USR
    TV_R -->|FK -> PK| USR
    ET_U -->|FK -> PK| USR
    TF_U -->|FK -> PK| USR
    TT -->|FK -> PK| TAX
    TTT -->|FK -> PK| TERM
    NT -->|FK -> PK| NTMPL
    TF_F -->|FK -> PK| FILE

```
