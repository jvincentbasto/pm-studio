# Security

## Section: Login Attempts

### `Login Attempts V1`

Credential & Auth Attempt Tracking

```mermaid
erDiagram
  login_identifiers ||--o{ login_attempts : "identifies_via"
  login_attempt_types ||--o{ login_attempts : "categorizes"
  login_attempt_results ||--o{ login_attempts : "outcomes"
  login_attempt_failure_reasons ||--o{ login_attempts : "explains"

  login_identifiers {
    uuid id PK
    string name UK
  }

  login_attempt_types {
    uuid id PK
    string name UK
  }

  login_attempt_results {
    uuid id PK
    string name UK
  }

  login_attempt_failure_reasons {
    uuid id PK
    string name UK
  }

  login_attempts {
    uuid id PK
    uuid organization_id FK
    uuid user_id FK
    uuid login_attempt_identifier_id FK
    uuid login_attempt_type_id FK
    uuid login_attempt_result_id FK
    uuid login_attempt_failure_reason_id FK
    string identifier_value
    string ip_address
    text user_agent
    string device_fingerprint
    timestamp attempted_at
  }

```

```mermaid
flowchart TD
  subgraph Security [Fnd: Security]
    la_user[login_attempts.user_id]
    la_org[login_attempts.organization_id]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  subgraph Organizations [Fnd: Organizations]
    orgs_pk[organizations.id]
  end

  la_user -->|FK -> PK| users_pk
  la_org -->|FK -> PK| orgs_pk

```

## Section: Account Lockouts

### `Account Lockouts V1`

Manual & Automated Lockout Records

```mermaid
erDiagram
  account_lockout_entities ||--o{ account_lockouts : "locked_by_system"
  account_lockout_statuses ||--o{ account_lockouts : "tracks"
  account_lockout_reasons ||--o{ account_lockouts : "explains"

  account_lockout_entities {
    uuid id PK
    string name UK
  }

  account_lockout_statuses {
    uuid id PK
    string name UK
  }

  account_lockout_reasons {
    uuid id PK
    string name UK
  }

  account_lockouts {
    uuid id PK
    uuid organization_id FK
    uuid user_id FK
    uuid account_lockout_entity_id FK
    uuid locked_by_user_id FK
    uuid account_lockout_status_id FK
    uuid account_lockout_reason_id FK
    text notes
    timestamp locked_at
    timestamp released_at
    timestamp expires_at
  }

```

```mermaid
flowchart TD
  subgraph Security [Fnd: Security]
    al_users[account_lockouts.user_id, locked_by_user_id]
    al_org[account_lockouts.organization_id]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  subgraph Organizations [Fnd: Organizations]
    orgs_pk[organizations.id]
  end

  al_users -->|FK -> PK| users_pk
  al_org -->|FK -> PK| orgs_pk

```

### `Account Lockouts V2`

Configurable Brute-Force Lockout Policies

```mermaid
erDiagram
  account_lockout_policies ||--o{ account_lockouts : "triggers"

  account_lockout_policies {
    uuid id PK
    uuid organization_id FK, UK
    int max_failed_attempts
    int observation_window_minutes
    int lockout_duration_minutes
    boolean progressive_backoff
    boolean require_admin_unlock
    boolean enabled
    timestamp created_at
    timestamp updated_at
  }

  account_lockouts {
    uuid id PK
    uuid user_id FK
    uuid policy_id FK
    int failed_attempt_count
    timestamp locked_at
    timestamp expires_at
  }

```

```mermaid
flowchart TD
  subgraph Security [Fnd: Security]
    alp_org[account_lockout_policies.organization_id]
    al_user[account_lockouts.user_id]
  end

  subgraph Organizations [Fnd: Organizations]
    orgs_pk[organizations.id]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  alp_org -->|FK -> PK| orgs_pk
  al_user -->|FK -> PK| users_pk

```

## Section: Blacklists & Whitelists (Access Control Lists)

### `Access Lists V1`

Global Blacklists & Whitelists

```mermaid
erDiagram
  blacklist_issuers ||--o{ blacklists : "issued_by"
  blacklist_types ||--o{ blacklists : "types"
  blacklist_reasons ||--o{ blacklists : "explains"
  blacklist_statuses ||--o{ blacklists : "tracks"

  whitelist_issuers ||--o{ whitelists : "issued_by"
  whitelist_types ||--o{ whitelists : "types"
  whitelist_statuses ||--o{ whitelists : "tracks"

  blacklist_issuers {
    uuid id PK
    string name UK
  }

  blacklist_types {
    uuid id PK
    string name UK
  }

  blacklist_reasons {
    uuid id PK
    string name UK
  }

  blacklist_statuses {
    uuid id PK
    string name UK
  }

  blacklists {
    uuid id PK
    uuid blacklist_issuer_id FK
    uuid target_user_id FK
    uuid created_by_user_id FK
    uuid blacklist_type_id FK
    uuid blacklist_reason_id FK
    uuid blacklist_status_id FK
    string value
    timestamp expires_at
    timestamp created_at
  }

  whitelist_issuers {
    uuid id PK
    string name UK
  }

  whitelist_types {
    uuid id PK
    string name UK
  }

  whitelist_statuses {
    uuid id PK
    string name UK
  }

  whitelists {
    uuid id PK
    uuid whitelist_issuer_id FK
    uuid target_user_id FK
    uuid created_by_user_id FK
    uuid whitelist_type_id FK
    uuid whitelist_status_id FK
    string value
    text reason
    timestamp expires_at
    timestamp created_at
  }

```

```mermaid
flowchart TD
  subgraph Security [Fnd: Security]
    bl_users[blacklists.target_user_id, created_by_user_id]
    wl_users[whitelists.target_user_id, created_by_user_id]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  bl_users -->|FK -> PK| users_pk
  wl_users -->|FK -> PK| users_pk

```

### `Access Lists V2`

Scoped / Per-Entity Polymorphic Lists

```mermaid
erDiagram
  blacklists {
    uuid id PK
    string scope_type
    uuid scope_id
    uuid blacklist_type_id FK
    uuid blacklist_reason_id FK
    uuid blacklist_status_id FK
    string value
    timestamp expires_at
    timestamp created_at
  }

  whitelists {
    uuid id PK
    string scope_type
    uuid scope_id
    uuid whitelist_type_id FK
    uuid whitelist_status_id FK
    string value
    text reason
    timestamp expires_at
    timestamp created_at
  }

```

## Section: Device Trust & Fingerprinting

### `Device Trust V1`

Fingerprints & Trust Verification

```mermaid
erDiagram
  device_types ||--o{ device_fingerprints : "classifies"
  os_types ||--o{ device_fingerprints : "identifies_os"
  browser_types ||--o{ device_fingerprints : "identifies_browser"
  device_fingerprint_statuses ||--o{ device_fingerprints : "tracks"

  device_fingerprints ||--o{ trusted_devices : "verified_as"
  trusted_device_verifiers ||--o{ trusted_devices : "verified_by"
  trusted_device_level_types ||--o{ trusted_devices : "trust_tier"
  trusted_device_statuses ||--o{ trusted_devices : "tracks"

  device_types {
    uuid id PK
    string name UK
  }

  os_types {
    uuid id PK
    string name UK
  }

  browser_types {
    uuid id PK
    string name UK
  }

  device_fingerprint_statuses {
    uuid id PK
    string name UK
  }

  device_fingerprints {
    uuid id PK
    uuid user_id FK
    uuid device_type_id FK
    uuid os_type_id FK
    uuid browser_type_id FK
    uuid device_fingerprint_status_id FK
    string platform
    string os_version
    string browser_version
    string fingerprint_hash
    string screen_resolution
    string timezone
    string language
    timestamp first_seen_at
    timestamp last_seen_at
  }

  trusted_device_verifiers {
    uuid id PK
    string name UK
  }

  trusted_device_level_types {
    uuid id PK
    string name UK
  }

  trusted_device_statuses {
    uuid id PK
    string name UK
  }

  trusted_devices {
    uuid id PK
    uuid user_id FK
    uuid device_fingerprint_id FK
    uuid trusted_device_verifier_id FK
    uuid trusted_device_level_type_id FK
    uuid trusted_device_status_id FK
    timestamp verified_at
    timestamp last_used_at
    timestamp expires_at
  }

```

```mermaid
flowchart TD
  subgraph Security [Fnd: Security]
    df_user[device_fingerprints.user_id]
    td_user[trusted_devices.user_id]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  df_user -->|FK -> PK| users_pk
  td_user -->|FK -> PK| users_pk

```

### `Device Trust V2`

Device Trust Audit History & Zero-Trust Posture Checks

```mermaid
erDiagram
  trusted_devices ||--o{ user_device_trust_history : "audits"
  device_fingerprints ||--o{ device_posture_checks : "evaluates"

  device_fingerprints {
    uuid id PK
    uuid user_id FK
    string fingerprint_hash
  }

  trusted_devices {
    uuid id PK
    uuid user_id FK
    uuid device_fingerprint_id FK
  }

  user_device_trust_history {
    uuid id PK
    uuid user_id FK
    uuid trusted_device_id FK
    uuid changed_by_user_id FK
    string previous_status
    string new_status
    text reason
    string ip_address
    timestamp changed_at
  }

  device_posture_checks {
    uuid id PK
    uuid device_fingerprint_id FK
    boolean disk_encrypted
    boolean firewall_enabled
    boolean is_rooted_or_jailbroken
    boolean os_patch_compliant
    string posture_status
    timestamp checked_at
  }

```

```mermaid
flowchart TD
  subgraph Security [Fnd: Security]
    udth_users[user_device_trust_history.user_id, changed_by_user_id]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  udth_users -->|FK -> PK| users_pk

```

## Section: Rate Limiting

### `Rate Limiting V1`

Violation Tracking

```mermaid
erDiagram
  rate_limit_violation_scopes ||--o{ rate_limit_violations : "scopes"
  rate_limit_violation_methods ||--o{ rate_limit_violations : "algorithm"
  rate_limit_violation_limit_types ||--o{ rate_limit_violations : "quota_type"
  rate_limit_violation_actions ||--o{ rate_limit_violations : "enforces"

  rate_limit_violation_scopes {
    uuid id PK
    string name UK
  }

  rate_limit_violation_methods {
    uuid id PK
    string name UK
  }

  rate_limit_violation_limit_types {
    uuid id PK
    string name UK
  }

  rate_limit_violation_actions {
    uuid id PK
    string name UK
  }

  rate_limit_violations {
    uuid id PK
    uuid rate_limit_violation_scope_id FK
    uuid rate_limit_violation_method_id FK
    uuid rate_limit_violation_limit_type_id FK
    uuid rate_limit_violation_action_id FK
    string endpoint
    string scope_value
    int request_count
    int limit_threshold
    timestamp window_start
    timestamp window_end
  }

```

### `Rate Limiting V2`

Configurable Rate Limit Rules & Quotas

```mermaid
erDiagram
  rate_limit_rules ||--o{ rate_limit_violations : "triggers"
  rate_limit_violation_scopes ||--o{ rate_limit_rules : "scopes"
  rate_limit_violation_methods ||--o{ rate_limit_rules : "uses_algorithm"
  rate_limit_violation_actions ||--o{ rate_limit_rules : "applies_action"

  rate_limit_violation_scopes {
    uuid id PK
    string name UK
  }

  rate_limit_violation_methods {
    uuid id PK
    string name UK
  }

  rate_limit_violation_actions {
    uuid id PK
    string name UK
  }

  rate_limit_rules {
    uuid id PK
    uuid organization_id FK
    uuid scope_id FK
    uuid method_id FK
    uuid action_id FK
    string route_pattern
    int max_requests
    int window_seconds
    int burst_capacity
    boolean enabled
    timestamp created_at
    timestamp updated_at
  }

  rate_limit_violations {
    uuid id PK
    uuid rate_limit_rule_id FK
    string scope_value
    int request_count
    timestamp window_start
  }

```

```mermaid
flowchart TD
  subgraph Security [Fnd: Security]
    rlr_org[rate_limit_rules.organization_id]
  end

  subgraph Organizations [Fnd: Organizations]
    orgs_pk[organizations.id]
  end

  rlr_org -->|FK -> PK| orgs_pk

```

## Section: IP Intelligence, Geolocation & Impossible Travel

### `Geo & IP Intelligence V1`

IP Reputation, Geolocation History & Impossible Travel

```mermaid
erDiagram
  ip_providers ||--o{ ip_reputation_cache : "queried_from"
  ip_reputations ||--o{ ip_reputation_cache : "classifies"

  geolocation_sources ||--o{ geolocation_histories : "resolved_via"

  geolocation_histories ||--o{ impossible_travel_events : "previous_loc"
  geolocation_histories ||--o{ impossible_travel_events : "current_loc"
  impossible_travel_statuses ||--o{ impossible_travel_events : "tracks"
  impossible_travel_actions ||--o{ impossible_travel_events : "mitigates"

  ip_providers {
    uuid id PK
    string name UK
  }

  ip_reputations {
    uuid id PK
    string name UK
  }

  ip_reputation_cache {
    uuid id PK
    uuid ip_provider_id FK
    uuid ip_reputation_id FK
    string ip_address UK
    string asn
    string country
    int risk_score
    boolean is_proxy
    boolean is_vpn
    boolean is_tor
    timestamp checked_at
    timestamp expires_at
  }

  geolocation_sources {
    uuid id PK
    string name UK
  }

  geolocation_histories {
    uuid id PK
    uuid user_id FK
    uuid geolocation_source_id FK
    string country
    string state
    string city
    decimal latitude
    decimal longitude
    string ip_address
    timestamp recorded_at
  }

  impossible_travel_statuses {
    uuid id PK
    string name UK
  }

  impossible_travel_actions {
    uuid id PK
    string name UK
  }

  impossible_travel_events {
    uuid id PK
    uuid user_id FK
    uuid previous_location_id FK
    uuid current_location_id FK
    uuid impossible_travel_status_id FK
    uuid impossible_travel_action_id FK
    decimal distance_km
    int travel_time_minutes
    decimal required_speed_kmh
    timestamp detected_at
  }

```

```mermaid
flowchart TD
  subgraph Security [Fnd: Security]
    gh_user[geolocation_histories.user_id]
    ite_user[impossible_travel_events.user_id]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  gh_user -->|FK -> PK| users_pk
  ite_user -->|FK -> PK| users_pk

```

## Section: Risk Scoring, Threat Detection & Active Challenges

### `Threat & Risk Engine V1`

Risk Scores, Threat Detections & CAPTCHA Challenges

```mermaid
erDiagram
  login_attempts ||--o| risk_scores : "evaluated_for"
  risk_score_authorizers ||--o{ risk_scores : "calculated_by"
  risk_score_levels ||--o{ risk_scores : "bands"
  risk_score_decisions ||--o{ risk_scores : "decides"

  threat_detection_authorizers ||--o{ threat_detections : "detected_by"
  threat_detection_sources ||--o{ threat_detections : "sourced_from"
  threat_detection_types ||--o{ threat_detections : "classifies"
  threat_detection_severities ||--o{ threat_detections : "rates"
  threat_detection_statuses ||--o{ threat_detections : "tracks"

  security_challenge_types ||--o{ security_challenges : "mechanism"
  security_challenge_trigger_reasons ||--o{ security_challenges : "triggered_by"
  security_challenge_statuses ||--o{ security_challenges : "tracks"

  login_attempts {
    uuid id PK
    uuid user_id FK
  }

  risk_score_authorizers {
    uuid id PK
    string name UK
  }

  risk_score_levels {
    uuid id PK
    string name UK
  }

  risk_score_decisions {
    uuid id PK
    string name UK
  }

  risk_scores {
    uuid id PK
    uuid user_id FK
    uuid calculated_by FK
    uuid login_attempt_id FK
    uuid risk_score_level_id FK
    uuid risk_score_decision_id FK
    text reason
    int score
    timestamp calculated_at
  }

  threat_detection_authorizers {
    uuid id PK
    string name UK
  }

  threat_detection_sources {
    uuid id PK
    string name UK
  }

  threat_detection_types {
    uuid id PK
    string name UK
  }

  threat_detection_severities {
    uuid id PK
    string name UK
  }

  threat_detection_statuses {
    uuid id PK
    string name UK
  }

  threat_detections {
    uuid id PK
    uuid user_id FK
    uuid detected_by FK
    uuid threat_detection_source_id FK
    uuid threat_detection_type_id FK
    uuid threat_detection_severity_id FK
    uuid threat_detection_status_id FK
    text description
    timestamp detected_at
  }

  security_challenge_types {
    uuid id PK
    string name UK
  }

  security_challenge_trigger_reasons {
    uuid id PK
    string name UK
  }

  security_challenge_statuses {
    uuid id PK
    string name UK
  }

  security_challenges {
    uuid id PK
    uuid user_id FK
    uuid security_challenge_type_id FK
    uuid security_challenge_trigger_reason_id FK
    uuid security_challenge_status_id FK
    timestamp completed_at
    timestamp expires_at
    timestamp created_at
  }

```

```mermaid
flowchart TD
  subgraph Security [Fnd: Security]
    rs_user[risk_scores.user_id]
    td_user[threat_detections.user_id]
    sc_user[security_challenges.user_id]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  rs_user -->|FK -> PK| users_pk
  td_user -->|FK -> PK| users_pk
  sc_user -->|FK -> PK| users_pk

```

### `Security Incidents V2`

Incident Response & Containment Grouping

```mermaid
erDiagram
  security_incidents ||--o{ threat_detections : "aggregates"
  threat_detection_severities ||--o{ security_incidents : "rates"
  security_incident_statuses ||--o{ security_incidents : "tracks"

  threat_detection_severities {
    uuid id PK
    string name UK
  }

  security_incident_statuses {
    uuid id PK
    string name UK
  }

  security_incidents {
    uuid id PK
    uuid organization_id FK
    uuid assigned_to_user_id FK
    uuid severity_id FK
    uuid status_id FK
    string title
    text root_cause_summary
    timestamp opened_at
    timestamp contained_at
    timestamp resolved_at
  }

  threat_detections {
    uuid id PK
    uuid security_incident_id FK
    uuid user_id FK
    timestamp detected_at
  }

```

```mermaid
flowchart TD
  subgraph Security [Fnd: Security]
    si_org[security_incidents.organization_id]
    si_user[security_incidents.assigned_to_user_id]
    td_user[threat_detections.user_id]
  end

  subgraph Organizations [Fnd: Organizations]
    orgs_pk[organizations.id]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  si_org -->|FK -> PK| orgs_pk
  si_user -->|FK -> PK| users_pk
  td_user -->|FK -> PK| users_pk

```

## Section: Credential Hygiene & Cryptography

### `Cryptography & Secrets V1`

Password History, Secret Rotation & KMS Key Registry

```mermaid
erDiagram
  password_history_issuers ||--o{ password_histories : "initiated_by"

  secret_rotation_types ||--o{ secret_rotations : "types"
  secret_rotation_reasons ||--o{ secret_rotations : "explains"
  secret_rotation_statuses ||--o{ secret_rotations : "tracks"

  encryption_key_providers ||--o{ encryption_keys : "managed_by"
  encryption_key_algorithms ||--o{ encryption_keys : "uses_cipher"
  encryption_key_usages ||--o{ encryption_keys : "purpose"
  encryption_key_statuses ||--o{ encryption_keys : "lifecycle"

  password_history_issuers {
    uuid id PK
    string name UK
  }

  password_histories {
    uuid id PK
    uuid user_id FK
    uuid password_history_issuer_id FK
    uuid changed_by_user_id FK
    string password_hash
    timestamp changed_at
    timestamp expires_at
  }

  secret_rotation_types {
    uuid id PK
    string name UK
  }

  secret_rotation_reasons {
    uuid id PK
    string name UK
  }

  secret_rotation_statuses {
    uuid id PK
    string name UK
  }

  secret_rotations {
    uuid id PK
    uuid organization_id FK
    uuid rotated_by_user_id FK
    uuid secret_rotation_type_id FK
    uuid secret_rotation_reason_id FK
    uuid secret_rotation_status_id FK
    string secret_name
    int version
    timestamp rotated_at
    timestamp expires_at
  }

  encryption_key_providers {
    uuid id PK
    string name UK
  }

  encryption_key_algorithms {
    uuid id PK
    string name UK
  }

  encryption_key_usages {
    uuid id PK
    string name UK
  }

  encryption_key_statuses {
    uuid id PK
    string name UK
  }

  encryption_keys {
    uuid id PK
    uuid organization_id FK
    uuid encryption_key_provider_id FK
    uuid encryption_key_algorithm_id FK
    uuid encryption_key_usage_id FK
    uuid encryption_key_status_id FK
    string key_identifier UK
    timestamp created_at
    timestamp rotated_at
    timestamp destroyed_at
    timestamp expires_at
  }

```

```mermaid
flowchart TD
  subgraph Security [Fnd: Security]
    ph_users[password_histories.user_id, changed_by_user_id]
    sr_user[secret_rotations.rotated_by_user_id]
    sr_org[secret_rotations.organization_id]
    ek_org[encryption_keys.organization_id]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  subgraph Organizations [Fnd: Organizations]
    orgs_pk[organizations.id]
  end

  ph_users -->|FK -> PK| users_pk
  sr_user -->|FK -> PK| users_pk
  sr_org -->|FK -> PK| orgs_pk
  ek_org -->|FK -> PK| orgs_pk

```

## Section: Data Loss Prevention (DLP)

### `Data Loss Prevention (DLP) V1`

DLP Event Enforcement

```mermaid
erDiagram
  data_loss_enforcers ||--o{ data_loss_prevention_events : "enforced_by"
  data_loss_resource_types ||--o{ data_loss_prevention_events : "inspected_type"
  data_loss_actions ||--o{ data_loss_prevention_events : "action_taken"
  data_loss_classifications ||--o{ data_loss_prevention_events : "sensitivity"
  data_loss_policy_results ||--o{ data_loss_prevention_events : "outcome"

  data_loss_enforcers {
    uuid id PK
    string name UK
  }

  data_loss_resource_types {
    uuid id PK
    string name UK
  }

  data_loss_actions {
    uuid id PK
    string name UK
  }

  data_loss_classifications {
    uuid id PK
    string name UK
  }

  data_loss_policy_results {
    uuid id PK
    string name UK
  }

  data_loss_prevention_events {
    uuid id PK
    uuid organization_id FK
    uuid user_id FK
    uuid data_loss_enforcer_id FK
    uuid data_loss_resource_type_id FK
    uuid data_loss_action_id FK
    uuid data_loss_classification_id FK
    uuid data_loss_policy_result_id FK
    text reason
    timestamp occurred_at
  }

```

```mermaid
flowchart TD
  subgraph Security [Fnd: Security]
    dlp_user[data_loss_prevention_events.user_id]
    dlp_org[data_loss_prevention_events.organization_id]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  subgraph Organizations [Fnd: Organizations]
    orgs_pk[organizations.id]
  end

  dlp_user -->|FK -> PK| users_pk
  dlp_org -->|FK -> PK| orgs_pk

```

### `Data Loss Prevention (DLP) V2`

DLP Rules & Pattern Classifiers

```mermaid
erDiagram
  dlp_policies ||--o{ dlp_detection_rules : "contains"
  dlp_policies ||--o{ data_loss_prevention_events : "triggers"
  data_loss_classifications ||--o{ dlp_policies : "protects"
  data_loss_actions ||--o{ dlp_policies : "enforces"

  data_loss_classifications {
    uuid id PK
    string name UK
  }

  data_loss_actions {
    uuid id PK
    string name UK
  }

  dlp_policies {
    uuid id PK
    uuid organization_id FK
    uuid classification_id FK
    uuid action_id FK
    string name
    boolean enabled
    timestamp created_at
    timestamp updated_at
  }

  dlp_detection_rules {
    uuid id PK
    uuid dlp_policy_id FK
    string detector_type
    text pattern_or_model
    int min_match_threshold
  }

  data_loss_prevention_events {
    uuid id PK
    uuid dlp_policy_id FK
    uuid user_id FK
    timestamp occurred_at
  }

```

```mermaid
flowchart TD
  subgraph Security [Fnd: Security]
    dlpp_org[dlp_policies.organization_id]
    dlpe_user[data_loss_prevention_events.user_id]
  end

  subgraph Organizations [Fnd: Organizations]
    orgs_pk[organizations.id]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  dlpp_org -->|FK -> PK| orgs_pk
  dlpe_user -->|FK -> PK| users_pk

```

## Section: Network Perimeter Security

### `Network Security V1`

CORS Origins & Client Certificates

```mermaid
erDiagram
  organization_cors_origins {
    uuid id PK
    uuid organization_id FK
    string origin_url
    boolean allow_credentials
    boolean enabled
    timestamp created_at
  }

  client_certificates {
    uuid id PK
    uuid organization_id FK
    string subject_dn
    string sha256_fingerprint UK
    timestamp valid_from
    timestamp expires_at
    timestamp revoked_at
    timestamp created_at
  }

```

```mermaid
flowchart TD
  subgraph Security [Fnd: Security]
    cors_org[organization_cors_origins.organization_id]
    cc_org[client_certificates.organization_id]
  end

  subgraph Organizations [Fnd: Organizations]
    orgs_pk[organizations.id]
  end

  cors_org -->|FK -> PK| orgs_pk
  cc_org -->|FK -> PK| orgs_pk

```

### `Network Security V2`

Tenant IP Allowlists & CIDR Geofencing Policies

```mermaid
erDiagram
  organization_ip_policies {
    uuid id PK
    uuid organization_id FK
    uuid created_by_user_id FK
    string cidr_block
    string rule_effect
    string description
    boolean bypass_for_owners
    boolean enabled
    timestamp created_at
  }

```

```mermaid
flowchart TD
  subgraph Security [Fnd: Security]
    oip_org[organization_ip_policies.organization_id]
    oip_user[organization_ip_policies.created_by_user_id]
  end

  subgraph Organizations [Fnd: Organizations]
    orgs_pk[organizations.id]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  oip_org -->|FK -> PK| orgs_pk
  oip_user -->|FK -> PK| users_pk

```

## Section: Table Classification Summary

### `Base/Entity Tables V1`

```mermaid
flowchart TD
  subgraph AuthAndAccessDefense [Brute-Force, Lockouts & ACLs]
    direction TB
    login_attempts
    account_lockouts
    account_lockout_policies
    blacklists
    whitelists
  end

  subgraph DeviceAndNetworkPerimeter [Device Trust, Geo & Network Perimeter]
    direction TB
    device_fingerprints
    device_posture_checks
    user_device_trust_history
    rate_limit_rules
    rate_limit_violations
    ip_reputation_cache
    geolocation_histories
    impossible_travel_events
    organization_cors_origins
    client_certificates
    organization_ip_policies
  end

  subgraph ThreatAndIncidentResponse [Risk Scoring, Threats & Incidents]
    direction TB
    risk_scores
    threat_detections
    security_incidents
    security_challenges
  end

  subgraph CryptoAndDLP [Cryptography & Data Loss Prevention]
    direction TB
    password_histories
    secret_rotations
    encryption_keys
    dlp_policies
    dlp_detection_rules
    data_loss_prevention_events
  end

```

### `Lookup Tables V1`

```mermaid
flowchart TD
  subgraph LoginAndLockoutLookups [Login, Lockout & ACL Lookups]
    direction TB
    login_identifiers
    login_attempt_types
    login_attempt_results
    login_attempt_failure_reasons
    account_lockout_entities
    account_lockout_statuses
    account_lockout_reasons
    blacklist_issuers
    blacklist_types
    blacklist_reasons
    blacklist_statuses
    whitelist_issuers
    whitelist_types
    whitelist_statuses
  end

  subgraph DeviceRateAndGeoLookups [Device, Rate Limit & Geo Lookups]
    direction TB
    device_types
    os_types
    browser_types
    device_fingerprint_statuses
    trusted_device_verifiers
    trusted_device_level_types
    trusted_device_statuses
    rate_limit_violation_scopes
    rate_limit_violation_methods
    rate_limit_violation_limit_types
    rate_limit_violation_actions
    ip_providers
    ip_reputations
    geolocation_sources
    impossible_travel_statuses
    impossible_travel_actions
  end

  subgraph ThreatCryptoAndDLPLookups [Risk, Threat, Crypto & DLP Lookups]
    direction TB
    risk_score_authorizers
    risk_score_levels
    risk_score_decisions
    threat_detection_authorizers
    threat_detection_sources
    threat_detection_types
    threat_detection_severities
    threat_detection_statuses
    security_incident_statuses
    security_challenge_types
    security_challenge_trigger_reasons
    security_challenge_statuses
    password_history_issuers
    secret_rotation_types
    secret_rotation_reasons
    secret_rotation_statuses
    encryption_key_providers
    encryption_key_algorithms
    encryption_key_usages
    encryption_key_statuses
    data_loss_enforcers
    data_loss_resource_types
    data_loss_actions
    data_loss_classifications
    data_loss_policy_results
  end

```

### `Junction Tables V1`

```mermaid
flowchart TD
  subgraph DeviceTrustJunctions [Device-User Trust Bindings]
    direction TB
    trusted_devices
  end

```

## Section: Final

### `Final V1`

```mermaid
erDiagram
  login_identifiers ||--o{ login_attempts : "identifier"
  login_attempt_types ||--o{ login_attempts : "type"
  login_attempt_results ||--o{ login_attempts : "result"
  login_attempt_failure_reasons ||--o{ login_attempts : "failure_reason"

  account_lockout_policies ||--o{ account_lockouts : "enforces"
  account_lockout_entities ||--o{ account_lockouts : "entity"
  account_lockout_statuses ||--o{ account_lockouts : "status"
  account_lockout_reasons ||--o{ account_lockouts : "reason"

  blacklist_issuers ||--o{ blacklists : "issuer"
  blacklist_types ||--o{ blacklists : "type"
  blacklist_reasons ||--o{ blacklists : "reason"
  blacklist_statuses ||--o{ blacklists : "status"

  whitelist_issuers ||--o{ whitelists : "issuer"
  whitelist_types ||--o{ whitelists : "type"
  whitelist_statuses ||--o{ whitelists : "status"

  device_types ||--o{ device_fingerprints : "device_type"
  os_types ||--o{ device_fingerprints : "os"
  browser_types ||--o{ device_fingerprints : "browser"
  device_fingerprint_statuses ||--o{ device_fingerprints : "status"
  device_fingerprints ||--o{ trusted_devices : "verified_as"
  device_fingerprints ||--o{ device_posture_checks : "posture"
  trusted_devices ||--o{ user_device_trust_history : "audits"
  trusted_device_verifiers ||--o{ trusted_devices : "verifier"
  trusted_device_level_types ||--o{ trusted_devices : "level"
  trusted_device_statuses ||--o{ trusted_devices : "status"

  rate_limit_rules ||--o{ rate_limit_violations : "records"
  rate_limit_violation_scopes ||--o{ rate_limit_rules : "scope"
  rate_limit_violation_methods ||--o{ rate_limit_rules : "method"
  rate_limit_violation_actions ||--o{ rate_limit_rules : "action"
  rate_limit_violation_limit_types ||--o{ rate_limit_violations : "limit_type"

  ip_providers ||--o{ ip_reputation_cache : "provider"
  ip_reputations ||--o{ ip_reputation_cache : "reputation"
  geolocation_sources ||--o{ geolocation_histories : "source"
  geolocation_histories ||--o{ impossible_travel_events : "compares"
  impossible_travel_statuses ||--o{ impossible_travel_events : "status"
  impossible_travel_actions ||--o{ impossible_travel_events : "action"

  login_attempts ||--o| risk_scores : "scored_by"
  risk_score_authorizers ||--o{ risk_scores : "authorizer"
  risk_score_levels ||--o{ risk_scores : "level"
  risk_score_decisions ||--o{ risk_scores : "decision"

  security_incidents ||--o{ threat_detections : "groups"
  threat_detection_severities ||--o{ security_incidents : "severity"
  security_incident_statuses ||--o{ security_incidents : "status"
  threat_detection_authorizers ||--o{ threat_detections : "authorizer"
  threat_detection_sources ||--o{ threat_detections : "source"
  threat_detection_types ||--o{ threat_detections : "type"
  threat_detection_severities ||--o{ threat_detections : "severity"
  threat_detection_statuses ||--o{ threat_detections : "status"

  security_challenge_types ||--o{ security_challenges : "type"
  security_challenge_trigger_reasons ||--o{ security_challenges : "trigger"
  security_challenge_statuses ||--o{ security_challenges : "status"

  password_history_issuers ||--o{ password_histories : "issuer"
  secret_rotation_types ||--o{ secret_rotations : "type"
  secret_rotation_reasons ||--o{ secret_rotations : "reason"
  secret_rotation_statuses ||--o{ secret_rotations : "status"
  encryption_key_providers ||--o{ encryption_keys : "provider"
  encryption_key_algorithms ||--o{ encryption_keys : "algorithm"
  encryption_key_usages ||--o{ encryption_keys : "usage"
  encryption_key_statuses ||--o{ encryption_keys : "status"

  dlp_policies ||--o{ dlp_detection_rules : "defines"
  dlp_policies ||--o{ data_loss_prevention_events : "fires"
  data_loss_classifications ||--o{ dlp_policies : "classification"
  data_loss_actions ||--o{ dlp_policies : "action"
  data_loss_enforcers ||--o{ data_loss_prevention_events : "enforcer"
  data_loss_resource_types ||--o{ data_loss_prevention_events : "resource_type"
  data_loss_policy_results ||--o{ data_loss_prevention_events : "result"

  login_attempts { uuid id PK uuid user_id FK string ip_address timestamp attempted_at }
  account_lockout_policies { uuid id PK uuid organization_id FK, UK int max_failed_attempts }
  account_lockouts { uuid id PK uuid user_id FK uuid policy_id FK timestamp locked_at }
  blacklists { uuid id PK string scope_type uuid scope_id string value }
  whitelists { uuid id PK string scope_type uuid scope_id string value }
  device_fingerprints { uuid id PK uuid user_id FK string fingerprint_hash }
  trusted_devices { uuid id PK uuid user_id FK uuid device_fingerprint_id FK }
  user_device_trust_history { uuid id PK uuid user_id FK uuid trusted_device_id FK }
  device_posture_checks { uuid id PK uuid device_fingerprint_id FK string posture_status }
  rate_limit_rules { uuid id PK uuid organization_id FK string route_pattern int max_requests }
  rate_limit_violations { uuid id PK uuid rate_limit_rule_id FK string scope_value }
  ip_reputation_cache { uuid id PK string ip_address UK int risk_score }
  geolocation_histories { uuid id PK uuid user_id FK decimal latitude decimal longitude }
  impossible_travel_events { uuid id PK uuid user_id FK uuid previous_location_id FK uuid current_location_id FK }
  risk_scores { uuid id PK uuid user_id FK uuid login_attempt_id FK int score }
  threat_detections { uuid id PK uuid user_id FK uuid security_incident_id FK }
  security_incidents { uuid id PK uuid organization_id FK uuid assigned_to_user_id FK }
  security_challenges { uuid id PK uuid user_id FK timestamp expires_at }
  password_histories { uuid id PK uuid user_id FK string password_hash }
  secret_rotations { uuid id PK uuid organization_id FK string secret_name int version }
  encryption_keys { uuid id PK uuid organization_id FK string key_identifier UK }
  dlp_policies { uuid id PK uuid organization_id FK string name }
  dlp_detection_rules { uuid id PK uuid dlp_policy_id FK string detector_type }
  data_loss_prevention_events { uuid id PK uuid user_id FK uuid dlp_policy_id FK }
  organization_cors_origins { uuid id PK uuid organization_id FK string origin_url }
  client_certificates { uuid id PK uuid organization_id FK string sha256_fingerprint UK }
  organization_ip_policies { uuid id PK uuid organization_id FK string cidr_block string rule_effect }

```

```mermaid
flowchart TD
  subgraph Security [Fnd: Security]
    sec_user_fks[login_attempts, account_lockouts, blacklists, whitelists, device_fingerprints, trusted_devices, user_device_trust_history, geolocation_histories, impossible_travel_events, risk_scores, threat_detections, security_incidents, security_challenges, password_histories, secret_rotations, data_loss_prevention_events, organization_ip_policies]
    sec_org_fks[login_attempts, account_lockouts, account_lockout_policies, rate_limit_rules, security_incidents, secret_rotations, encryption_keys, dlp_policies, data_loss_prevention_events, organization_cors_origins, client_certificates, organization_ip_policies]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  subgraph Organizations [Fnd: Organizations]
    orgs_pk[organizations.id]
  end

  sec_user_fks -->|user_id / actor FK -> PK| users_pk
  sec_org_fks -->|organization_id FK -> PK| orgs_pk

```
