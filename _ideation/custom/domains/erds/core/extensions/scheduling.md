# Scheduling

## Section: Calendar Containers & Holidays

### `Calendars & Holiday Calendars V1`

```mermaid
erDiagram
    calendars ||--o{ holiday_calendars : "observes"
    holiday_calendars ||--o{ holidays : "contains"

    calendars {
        uuid id PK
        uuid organization_id FK
        uuid owner_user_id FK "Nullable for shared org calendars"
        varchar name "Engineering On-Call, Executive Room A"
        varchar calendar_type "personal, team, resource, shared"
        uuid timezone_id FK "Reference to Ext: Localization"
        varchar color_hex "#3B82F6"
        boolean is_default
        boolean is_active
        timestamp created_at
        timestamp updated_at
    }

    holiday_calendars {
        uuid id PK
        uuid organization_id FK "Nullable for system-standard country holidays"
        uuid country_id FK "Reference to Ext: Localization"
        varchar name "Philippines Regular Holidays, US Federal"
        boolean is_active
        timestamp created_at
    }

    holidays {
        uuid id PK
        uuid holiday_calendar_id FK
        varchar name "Independence Day, New Year's Day"
        date holiday_date
        varchar holiday_type "public, company, optional"
        boolean is_recurring_yearly
        timestamp created_at
    }

```

```mermaid
flowchart TD
    subgraph Scheduling [Ext: Scheduling]
        CAL_O[calendars.organization_id]
        CAL_U[calendars.owner_user_id]
        CAL_TZ[calendars.timezone_id]
        HC_O[holiday_calendars.organization_id]
        HC_C[holiday_calendars.country_id]
    end

    subgraph Foundation [Fnd: Core Foundation]
        ORG[organizations.id]
        USR[users.id]
    end

    subgraph Localization [Ext: Localization]
        TZ[timezones.id]
        CTRY[countries.id]
    end

    CAL_O -->|FK -> PK| ORG
    CAL_U -->|FK -> PK| USR
    CAL_TZ -->|FK -> PK| TZ
    HC_O -->|FK -> PK| ORG
    HC_C -->|FK -> PK| CTRY

```

## Section: Basic Scheduled Events

### `Scheduled Events V1`

```mermaid
erDiagram
    calendars ||--o{ schedules : "hosts"

    calendars {
        uuid id PK
        varchar name
    }

    schedules {
        uuid id PK
        uuid organization_id FK
        uuid calendar_id FK
        varchar title
        text description
        varchar event_type "meeting, task, shift, maintenance, appointment"
        varchar location_text
        varchar meeting_url
        uuid timezone_id FK "Original event timezone"
        timestamp starts_at
        timestamp ends_at
        boolean is_all_day
        varchar status "tentative, confirmed, cancelled"
        varchar visibility "public, private, confidential"
        uuid organizer_user_id FK
        timestamp created_at
        timestamp updated_at
    }

```

```mermaid
flowchart TD
    subgraph Scheduling [Ext: Scheduling]
        SCH_O[schedules.organization_id]
        SCH_U[schedules.organizer_user_id]
        SCH_TZ[schedules.timezone_id]
    end

    subgraph Foundation [Fnd: Core Foundation]
        ORG[organizations.id]
        USR[users.id]
    end

    subgraph Localization [Ext: Localization]
        TZ[timezones.id]
    end

    SCH_O -->|FK -> PK| ORG
    SCH_U -->|FK -> PK| USR
    SCH_TZ -->|FK -> PK| TZ

```

## Section: Participants

### `Event Participants & RSVP V1`

```mermaid
erDiagram
    schedules ||--o{ schedule_participants : "invites"

    schedules {
        uuid id PK
        varchar title
    }

    schedule_participants {
        uuid id PK
        uuid schedule_id FK
        uuid user_id FK "Nullable for external guests"
        varchar external_email "For non-system attendees"
        varchar external_name
        varchar role "organizer, required, optional, observer"
        varchar rsvp_status "pending, accepted, declined, tentative"
        text response_note
        timestamp responded_at
        timestamp created_at
    }

```

```mermaid
flowchart TD
    subgraph Scheduling [Ext: Scheduling]
        SP_U[schedule_participants.user_id]
    end

    subgraph Foundation [Fnd: Core Foundation]
        USR[users.id]
    end

    SP_U -->|FK -> PK| USR

```

## Section: Recurring Events

### `Recurrence Rules V1`

```mermaid
erDiagram
    schedules ||--o| schedule_recurrence : "repeats via"

    schedules {
        uuid id PK
        varchar title
        timestamp starts_at
    }

    schedule_recurrence {
        uuid id PK
        uuid schedule_id FK
        varchar rrule "RFC 5545 RRULE (FREQ=WEEKLY;BYDAY=MO,WE,FR)"
        varchar frequency "daily, weekly, monthly, yearly, custom"
        integer interval_count "Every N days/weeks/months"
        jsonb by_day "['MO', 'WE', 'FR']"
        integer by_month_day
        integer count_limit "Max occurrences (nullable)"
        timestamp until_at "Recurrence end boundary (nullable)"
        timestamp created_at
        timestamp updated_at
    }

```

## Section: Exceptions

### `Recurrence Exceptions & Overrides V1`

```mermaid
erDiagram
    schedules ||--o{ schedule_exceptions : "modifies instance"

    schedules {
        uuid id PK
        varchar title
    }

    schedule_exceptions {
        uuid id PK
        uuid schedule_id FK
        timestamp original_starts_at "Target occurrence timestamp"
        varchar exception_type "cancelled, rescheduled, modified"
        varchar override_title "Nullable unless changed"
        timestamp new_starts_at "Nullable if cancelled"
        timestamp new_ends_at "Nullable if cancelled"
        varchar override_location
        text reason
        uuid updated_by FK
        timestamp created_at
    }

```

```mermaid
flowchart TD
    subgraph Scheduling [Ext: Scheduling]
        SE_U[schedule_exceptions.updated_by]
    end

    subgraph Foundation [Fnd: Core Foundation]
        USR[users.id]
    end

    SE_U -->|FK -> PK| USR

```

## Section: Availability & Blocking

### `Working Hours & Time Off V1`

```mermaid
erDiagram
    user_availability {
        uuid id PK
        uuid organization_id FK
        uuid user_id FK
        integer day_of_week "0=Sunday to 6=Saturday"
        time start_time "09:00:00"
        time end_time "17:00:00"
        uuid timezone_id FK
        boolean is_available
        timestamp effective_from
        timestamp effective_to
    }

    schedule_blocks {
        uuid id PK
        uuid organization_id FK
        uuid user_id FK
        varchar block_type "pto, sick_leave, focus_time, holiday, out_of_office"
        varchar title
        timestamp starts_at
        timestamp ends_at
        varchar approval_status "not_required, pending, approved, rejected"
        boolean auto_decline_invites
        timestamp created_at
        timestamp updated_at
    }

```

```mermaid
flowchart TD
    subgraph Scheduling [Ext: Scheduling]
        UA_O[user_availability.organization_id]
        UA_U[user_availability.user_id]
        UA_TZ[user_availability.timezone_id]
        SB_O[schedule_blocks.organization_id]
        SB_U[schedule_blocks.user_id]
    end

    subgraph Foundation [Fnd: Core Foundation]
        ORG[organizations.id]
        USR[users.id]
    end

    subgraph Localization [Ext: Localization]
        TZ[timezones.id]
    end

    UA_O -->|FK -> PK| ORG
    UA_U -->|FK -> PK| USR
    UA_TZ -->|FK -> PK| TZ
    SB_O -->|FK -> PK| ORG
    SB_U -->|FK -> PK| USR

```

## Section: Resource Booking

### `Bookable Resources & Allocations V1`

```mermaid
erDiagram
    bookable_resources ||--o{ schedule_resources : "allocated via"
    schedules ||--o{ schedule_resources : "books"

    schedules {
        uuid id PK
        varchar title
        timestamp starts_at
        timestamp ends_at
    }

    bookable_resources {
        uuid id PK
        uuid organization_id FK
        varchar name "Boardroom A, Company Van 02, Staging Cluster"
        varchar resource_type "room, equipment, vehicle, virtual_license"
        varchar location_detail
        integer capacity
        boolean requires_approval
        boolean is_active
        timestamp created_at
        timestamp updated_at
    }

    schedule_resources {
        uuid id PK
        uuid schedule_id FK
        uuid bookable_resource_id FK
        integer quantity
        varchar booking_status "pending, confirmed, rejected, released"
        text notes
        timestamp created_at
    }

```

```mermaid
flowchart TD
    subgraph Scheduling [Ext: Scheduling]
        BR_O[bookable_resources.organization_id]
    end

    subgraph Foundation [Fnd: Core Foundation]
        ORG[organizations.id]
    end

    BR_O -->|FK -> PK| ORG

```

## Section: Approval Workflow

### `Schedule & Resource Approvals V1`

```mermaid
erDiagram
    schedule_approvals {
        uuid id PK
        uuid organization_id FK
        varchar target_type "schedule, schedule_block, schedule_resource"
        uuid target_id "Polymorphic ID of schedule, block, or resource booking"
        uuid requested_by FK
        uuid reviewer_id FK
        varchar status "pending, approved, rejected, cancelled"
        text reviewer_comment
        timestamp reviewed_at
        timestamp created_at
    }

```

```mermaid
flowchart TD
    subgraph Scheduling [Ext: Scheduling]
        SA_O[schedule_approvals.organization_id]
        SA_REQ[schedule_approvals.requested_by]
        SA_REV[schedule_approvals.reviewer_id]
    end

    subgraph Foundation [Fnd: Core Foundation]
        ORG[organizations.id]
        USR[users.id]
    end

    SA_O -->|FK -> PK| ORG
    SA_REQ -->|FK -> PK| USR
    SA_REV -->|FK -> PK| USR

```

## Section: Dependencies

### `Event Dependencies V1`

```mermaid
erDiagram
    schedules ||--o{ schedule_dependencies : "predecessor in"
    schedules ||--o{ schedule_dependencies : "successor in"

    schedules {
        uuid id PK
        varchar title
        timestamp starts_at
        timestamp ends_at
    }

    schedule_dependencies {
        uuid id PK
        uuid predecessor_schedule_id FK
        uuid successor_schedule_id FK
        varchar dependency_type "finish_to_start, start_to_start, finish_to_finish, start_to_finish"
        integer lag_minutes "Buffer or overlap offset"
        boolean is_blocking
        timestamp created_at
    }

```

## Section: Reminders & Notifications

### `Reminders & Scheduled Dispatch V1`

```mermaid
erDiagram
    schedules ||--o{ schedule_reminders : "triggers"
    schedule_reminders ||--o{ scheduled_notifications : "queues"

    schedules {
        uuid id PK
        varchar title
        timestamp starts_at
    }

    schedule_reminders {
        uuid id PK
        uuid schedule_id FK
        uuid user_id FK "Nullable for all-participant reminder"
        integer offset_minutes "15, 60, 1440 before start"
        varchar channel "email, push, in_app, sms"
        boolean is_active
        timestamp created_at
    }

    scheduled_notifications {
        uuid id PK
        uuid organization_id FK
        uuid schedule_id FK "Nullable for standalone scheduled alerts"
        uuid schedule_reminder_id FK
        uuid recipient_user_id FK
        uuid notification_id FK "Reference to Utils: Notifications"
        varchar status "scheduled, queued, sent, cancelled, failed"
        timestamp scheduled_for
        timestamp sent_at
        timestamp created_at
    }

```

```mermaid
flowchart TD
    subgraph Scheduling [Ext: Scheduling]
        SR_U[schedule_reminders.user_id]
        SN_O[scheduled_notifications.organization_id]
        SN_U[scheduled_notifications.recipient_user_id]
        SN_N[scheduled_notifications.notification_id]
    end

    subgraph Foundation [Fnd: Core Foundation]
        ORG[organizations.id]
        USR[users.id]
    end

    subgraph Utilities [Utils: Standard Utilities]
        NOTIF[notifications.id]
    end

    SR_U -->|FK -> PK| USR
    SN_O -->|FK -> PK| ORG
    SN_U -->|FK -> PK| USR
    SN_N -->|FK -> PK| NOTIF

```

## Section: External Calendar Sync

### `Calendar Integrations V1`

```mermaid
erDiagram
    calendars ||--o{ calendar_integrations : "syncs with"

    calendars {
        uuid id PK
        varchar name
    }

    calendar_integrations {
        uuid id PK
        uuid organization_id FK
        uuid user_id FK
        uuid calendar_id FK
        uuid integration_connection_id FK "Reference to Ext: Integration"
        varchar provider "google_calendar, outlook_365, apple_icloud, caldav"
        varchar external_calendar_id
        varchar sync_direction "one_way_in, one_way_out, bidirectional"
        varchar sync_token "Incremental sync watermark"
        varchar sync_status "active, paused, error"
        timestamp last_synced_at
        timestamp created_at
        timestamp updated_at
    }

```

```mermaid
flowchart TD
    subgraph Scheduling [Ext: Scheduling]
        CI_O[calendar_integrations.organization_id]
        CI_U[calendar_integrations.user_id]
        CI_IC[calendar_integrations.integration_connection_id]
    end

    subgraph Foundation [Fnd: Core Foundation]
        ORG[organizations.id]
        USR[users.id]
    end

    subgraph Integration [Ext: Integration]
        ICONN[integration_connections.id]
    end

    CI_O -->|FK -> PK| ORG
    CI_U -->|FK -> PK| USR
    CI_IC -->|FK -> PK| ICONN

```

## Section: Tags & Audit History

### `Schedule Metadata & History V1`

```mermaid
erDiagram
    schedules ||--o{ schedule_tag_assignments : "tagged with"
    schedule_tags ||--o{ schedule_tag_assignments : "applied to"
    schedules ||--o{ schedule_history : "logs changes"

    schedules {
        uuid id PK
        varchar title
    }

    schedule_tags {
        uuid id PK
        uuid organization_id FK
        varchar name "Client Meeting, Billable, High Priority"
        varchar color_hex
        timestamp created_at
    }

    schedule_tag_assignments {
        uuid id PK
        uuid schedule_id FK
        uuid schedule_tag_id FK
        timestamp assigned_at
    }

    schedule_history {
        uuid id PK
        uuid schedule_id FK
        varchar action "created, rescheduled, cancelled, participant_added, approved"
        jsonb previous_values
        jsonb new_values
        uuid changed_by FK
        timestamp changed_at
    }

```

```mermaid
flowchart TD
    subgraph Scheduling [Ext: Scheduling]
        ST_O[schedule_tags.organization_id]
        SH_U[schedule_history.changed_by]
    end

    subgraph Foundation [Fnd: Core Foundation]
        ORG[organizations.id]
        USR[users.id]
    end

    ST_O -->|FK -> PK| ORG
    SH_U -->|FK -> PK| USR

```

## Section: Table Classification Summary

### `Base/Entity Tables V1`

```mermaid
flowchart TD
    subgraph Base_Entity_Tables [Base / Entity Tables]
        CAL[calendars]
        HOL_CAL[holiday_calendars]
        HOLIDAYS[holidays]
        SCHEDULES[schedules]
        SCH_REC[schedule_recurrence]
        SCH_EXC[schedule_exceptions]
        USR_AVAIL[user_availability]
        SCH_BLK[schedule_blocks]
        BOOK_RES[bookable_resources]
        SCH_APP[schedule_approvals]
        SCH_REM[schedule_reminders]
        SCH_NOTIF[scheduled_notifications]
        CAL_INT[calendar_integrations]
        SCH_HIST[schedule_history]
    end

```

### `Lookup Tables V1`

```mermaid
flowchart TD
    subgraph Lookup_Tables [Lookup Tables]
        SCH_TAGS[schedule_tags]
    end

```

### `Junction Tables V1`

```mermaid
flowchart TD
    subgraph Junction_Tables [Junction / Mapping Tables]
        SCH_PART[schedule_participants]
        SCH_RES[schedule_resources]
        SCH_DEP[schedule_dependencies]
        SCH_TAG_ASN[schedule_tag_assignments]
    end

```

## Section: Final

### `Final V1`

```mermaid
erDiagram
    calendars ||--o{ holiday_calendars : "observes"
    holiday_calendars ||--o{ holidays : "contains"
    calendars ||--o{ schedules : "hosts"
    schedules ||--o{ schedule_participants : "invites"
    schedules ||--o| schedule_recurrence : "repeats"
    schedules ||--o{ schedule_exceptions : "exceptions"
    bookable_resources ||--o{ schedule_resources : "allocated"
    schedules ||--o{ schedule_resources : "books"
    schedules ||--o{ schedule_dependencies : "predecessor"
    schedules ||--o{ schedule_dependencies : "successor"
    schedules ||--o{ schedule_reminders : "reminders"
    schedule_reminders ||--o{ scheduled_notifications : "queues"
    calendars ||--o{ calendar_integrations : "syncs"
    schedules ||--o{ schedule_tag_assignments : "tagged"
    schedule_tags ||--o{ schedule_tag_assignments : "tags"
    schedules ||--o{ schedule_history : "history"

    calendars {
        uuid id PK
        uuid organization_id FK
        uuid owner_user_id FK
        varchar name
        varchar calendar_type
        uuid timezone_id FK
    }

    holiday_calendars {
        uuid id PK
        uuid organization_id FK
        uuid country_id FK
        varchar name
    }

    holidays {
        uuid id PK
        uuid holiday_calendar_id FK
        varchar name
        date holiday_date
    }

    schedules {
        uuid id PK
        uuid organization_id FK
        uuid calendar_id FK
        varchar title
        varchar event_type
        uuid timezone_id FK
        timestamp starts_at
        timestamp ends_at
        varchar status
        uuid organizer_user_id FK
    }

    schedule_participants {
        uuid id PK
        uuid schedule_id FK
        uuid user_id FK
        varchar role
        varchar rsvp_status
    }

    schedule_recurrence {
        uuid id PK
        uuid schedule_id FK
        varchar rrule
        varchar frequency
    }

    schedule_exceptions {
        uuid id PK
        uuid schedule_id FK
        timestamp original_starts_at
        varchar exception_type
        uuid updated_by FK
    }

    user_availability {
        uuid id PK
        uuid organization_id FK
        uuid user_id FK
        integer day_of_week
        time start_time
        time end_time
        uuid timezone_id FK
    }

    schedule_blocks {
        uuid id PK
        uuid organization_id FK
        uuid user_id FK
        varchar block_type
        timestamp starts_at
        timestamp ends_at
        varchar approval_status
    }

    bookable_resources {
        uuid id PK
        uuid organization_id FK
        varchar name
        varchar resource_type
        integer capacity
    }

    schedule_resources {
        uuid id PK
        uuid schedule_id FK
        uuid bookable_resource_id FK
        varchar booking_status
    }

    schedule_approvals {
        uuid id PK
        uuid organization_id FK
        varchar target_type
        uuid target_id
        uuid requested_by FK
        uuid reviewer_id FK
        varchar status
    }

    schedule_dependencies {
        uuid id PK
        uuid predecessor_schedule_id FK
        uuid successor_schedule_id FK
        varchar dependency_type
    }

    schedule_reminders {
        uuid id PK
        uuid schedule_id FK
        uuid user_id FK
        integer offset_minutes
        varchar channel
    }

    scheduled_notifications {
        uuid id PK
        uuid organization_id FK
        uuid schedule_id FK
        uuid schedule_reminder_id FK
        uuid recipient_user_id FK
        uuid notification_id FK
        varchar status
        timestamp scheduled_for
    }

    calendar_integrations {
        uuid id PK
        uuid organization_id FK
        uuid user_id FK
        uuid calendar_id FK
        uuid integration_connection_id FK
        varchar provider
    }

    schedule_tags {
        uuid id PK
        uuid organization_id FK
        varchar name
    }

    schedule_tag_assignments {
        uuid id PK
        uuid schedule_id FK
        uuid schedule_tag_id FK
    }

    schedule_history {
        uuid id PK
        uuid schedule_id FK
        varchar action
        uuid changed_by FK
    }

```

```mermaid
flowchart TD
    subgraph Scheduling [Ext: Scheduling]
        CAL_O[calendars.organization_id]
        HC_O[holiday_calendars.organization_id]
        SCH_O[schedules.organization_id]
        UA_O[user_availability.organization_id]
        SB_O[schedule_blocks.organization_id]
        BR_O[bookable_resources.organization_id]
        SA_O[schedule_approvals.organization_id]
        SN_O[scheduled_notifications.organization_id]
        CI_O[calendar_integrations.organization_id]
        ST_O[schedule_tags.organization_id]
        CAL_U[calendars.owner_user_id]
        SCH_U[schedules.organizer_user_id]
        SP_U[schedule_participants.user_id]
        SE_U[schedule_exceptions.updated_by]
        UA_U[user_availability.user_id]
        SB_U[schedule_blocks.user_id]
        SA_REQ[schedule_approvals.requested_by]
        SA_REV[schedule_approvals.reviewer_id]
        SR_U[schedule_reminders.user_id]
        SN_U[scheduled_notifications.recipient_user_id]
        CI_U[calendar_integrations.user_id]
        SH_U[schedule_history.changed_by]
        CAL_TZ[calendars.timezone_id]
        SCH_TZ[schedules.timezone_id]
        UA_TZ[user_availability.timezone_id]
        HC_C[holiday_calendars.country_id]
        SN_N[scheduled_notifications.notification_id]
        CI_IC[calendar_integrations.integration_connection_id]
    end

    subgraph Foundation [Fnd: Core Foundation]
        ORG[organizations.id]
        USR[users.id]
    end

    subgraph Localization [Ext: Localization]
        TZ[timezones.id]
        CTRY[countries.id]
    end

    subgraph Utilities [Utils: Standard Utilities]
        NOTIF[notifications.id]
    end

    subgraph Integration [Ext: Integration]
        ICONN[integration_connections.id]
    end

    CAL_O -->|FK -> PK| ORG
    HC_O -->|FK -> PK| ORG
    SCH_O -->|FK -> PK| ORG
    UA_O -->|FK -> PK| ORG
    SB_O -->|FK -> PK| ORG
    BR_O -->|FK -> PK| ORG
    SA_O -->|FK -> PK| ORG
    SN_O -->|FK -> PK| ORG
    CI_O -->|FK -> PK| ORG
    ST_O -->|FK -> PK| ORG
    CAL_U -->|FK -> PK| USR
    SCH_U -->|FK -> PK| USR
    SP_U -->|FK -> PK| USR
    SE_U -->|FK -> PK| USR
    UA_U -->|FK -> PK| USR
    SB_U -->|FK -> PK| USR
    SA_REQ -->|FK -> PK| USR
    SA_REV -->|FK -> PK| USR
    SR_U -->|FK -> PK| USR
    SN_U -->|FK -> PK| USR
    CI_U -->|FK -> PK| USR
    SH_U -->|FK -> PK| USR
    CAL_TZ -->|FK -> PK| TZ
    SCH_TZ -->|FK -> PK| TZ
    UA_TZ -->|FK -> PK| TZ
    HC_C -->|FK -> PK| CTRY
    SN_N -->|FK -> PK| NOTIF
    CI_IC -->|FK -> PK| ICONN

```
