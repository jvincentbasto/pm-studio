# Authentication

## Section: Primary Credentials & Verification

### `Credentials V1`

Core Credentials & Email Verification

```mermaid
erDiagram
  email_verification_tokens {
    uuid id PK
    uuid user_id FK
    string email
    string token_hash UK
    timestamp used_at
    timestamp expires_at
    timestamp created_at
  }

  password_reset_tokens {
    uuid id PK
    uuid user_id FK
    string token_hash UK
    timestamp used_at
    timestamp expires_at
    timestamp created_at
  }

```

```mermaid
flowchart TD
  subgraph Authentication [Fnd: Authentication]
    evt[email_verification_tokens.user_id]
    prt[password_reset_tokens.user_id]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  evt -->|FK -> PK| users_pk
  prt -->|FK -> PK| users_pk

```

### `Credentials V2`

Social OAuth Linking

```mermaid
erDiagram
  auth_providers_lookup ||--o{ oauth_accounts : "categorizes"

  auth_providers_lookup {
    string code PK
    string display_name
    string category
    boolean is_active
  }

  oauth_accounts {
    uuid id PK
    uuid user_id FK
    string provider_code FK
    string provider_account_id
    string email
    text access_token
    text refresh_token
    timestamp token_expires_at
    timestamp created_at
    timestamp updated_at
  }

```

```mermaid
flowchart TD
  subgraph Authentication [Fnd: Authentication]
    oa[oauth_accounts.user_id]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  oa -->|FK -> PK| users_pk

```

### `Credentials V3`

Magic Links & Phone OTP Verification

```mermaid
erDiagram
  magic_link_tokens {
    uuid id PK
    uuid user_id FK
    string email
    string token_hash UK
    timestamp used_at
    timestamp expires_at
    timestamp created_at
  }

  phone_verification_codes {
    uuid id PK
    uuid user_id FK
    string phone
    string code_hash
    int attempts
    timestamp used_at
    timestamp expires_at
    timestamp created_at
  }

```

```mermaid
flowchart TD
  subgraph Authentication [Fnd: Authentication]
    mlt[magic_link_tokens.user_id]
    pvc[phone_verification_codes.user_id]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  mlt -->|FK -> PK| users_pk
  pvc -->|FK -> PK| users_pk

```

### `Credentials V4`

Combined Primary Authentication

```mermaid
erDiagram
  auth_providers_lookup ||--o{ oauth_accounts : "categorizes"

  auth_providers_lookup {
    string code PK
    string display_name
    string category
    boolean is_active
  }

  email_verification_tokens {
    uuid id PK
    uuid user_id FK
    string email
    string token_hash UK
    timestamp used_at
    timestamp expires_at
    timestamp created_at
  }

  password_reset_tokens {
    uuid id PK
    uuid user_id FK
    string token_hash UK
    timestamp used_at
    timestamp expires_at
    timestamp created_at
  }

  oauth_accounts {
    uuid id PK
    uuid user_id FK
    string provider_code FK
    string provider_account_id
    string email
    text access_token
    text refresh_token
    timestamp token_expires_at
    timestamp created_at
    timestamp updated_at
  }

  magic_link_tokens {
    uuid id PK
    uuid user_id FK
    string email
    string token_hash UK
    timestamp used_at
    timestamp expires_at
    timestamp created_at
  }

  phone_verification_codes {
    uuid id PK
    uuid user_id FK
    string phone
    string code_hash
    int attempts
    timestamp used_at
    timestamp expires_at
    timestamp created_at
  }

```

```mermaid
flowchart TD
  subgraph Authentication [Fnd: Authentication]
    evt[email_verification_tokens.user_id]
    prt[password_reset_tokens.user_id]
    oa[oauth_accounts.user_id]
    mlt[magic_link_tokens.user_id]
    pvc[phone_verification_codes.user_id]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  evt -->|FK -> PK| users_pk
  prt -->|FK -> PK| users_pk
  oa -->|FK -> PK| users_pk
  mlt -->|FK -> PK| users_pk
  pvc -->|FK -> PK| users_pk

```

## Section: Account Recovery & Password Hygiene

### `Recovery V1`

Security Questions & Password Reuse History

```mermaid
erDiagram
  security_questions_lookup ||--o{ user_security_questions : "defines"

  security_questions_lookup {
    uuid id PK
    string question_text
    boolean is_active
  }

  user_security_questions {
    uuid id PK
    uuid user_id FK
    uuid question_id FK
    string answer_hash
    timestamp created_at
    timestamp updated_at
  }

  password_history {
    uuid id PK
    uuid user_id FK
    string password_hash
    timestamp created_at
  }

```

```mermaid
flowchart TD
  subgraph Authentication [Fnd: Authentication]
    usq[user_security_questions.user_id]
    ph[password_history.user_id]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  usq -->|FK -> PK| users_pk
  ph -->|FK -> PK| users_pk

```

## Section: Session Management

### `Session V1`

Stateful Server Sessions

```mermaid
erDiagram
  sessions {
    uuid id PK
    uuid user_id FK
    string token_hash UK
    string old_token_hash
    string remember_token_hash
    string aal_level
    string ip_address
    text user_agent
    timestamp revoked_at
    timestamp expires_at
    timestamp last_seen_at
    timestamp created_at
  }

```

```mermaid
flowchart TD
  subgraph Authentication [Fnd: Authentication]
    sess[sessions.user_id]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  sess -->|FK -> PK| users_pk

```

### `Session V2`

Device-Bound Sessions

```mermaid
erDiagram
  devices ||--o{ sessions : "hosts"

  devices {
    uuid id PK
    uuid user_id FK
    string name
    string platform
    string os
    string browser
    string fingerprint
    boolean is_trusted
    timestamp last_seen_at
    timestamp created_at
  }

  sessions {
    uuid id PK
    uuid user_id FK
    uuid device_id FK
    string token_hash UK
    string old_token_hash
    string remember_token_hash
    string aal_level
    string ip_address
    text user_agent
    timestamp revoked_at
    timestamp expires_at
    timestamp last_seen_at
    timestamp created_at
  }

```

```mermaid
flowchart TD
  subgraph Authentication [Fnd: Authentication]
    dev[devices.user_id]
    sess[sessions.user_id]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  dev -->|FK -> PK| users_pk
  sess -->|FK -> PK| users_pk

```

## Section: Token-Based Auth (JWT)

### `JWT V1`

Stateless Access + Stateful Refresh

```mermaid
erDiagram
  refresh_tokens {
    uuid id PK
    uuid user_id FK
    string token_hash UK
    string ip_address
    text user_agent
    timestamp revoked_at
    timestamp expires_at
    timestamp last_seen_at
    timestamp created_at
  }

```

```mermaid
flowchart TD
  subgraph Authentication [Fnd: Authentication]
    rt[refresh_tokens.user_id]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  rt -->|FK -> PK| users_pk

```

### `JWT V2`

Device-Bound Refresh Rotation

```mermaid
erDiagram
  devices ||--o{ refresh_tokens : "stores"

  devices {
    uuid id PK
    uuid user_id FK
    string name
    string platform
    string fingerprint
    boolean is_trusted
    timestamp last_seen_at
    timestamp created_at
  }

  refresh_tokens {
    uuid id PK
    uuid user_id FK
    uuid device_id FK
    uuid parent_token_id FK
    string token_hash UK
    string ip_address
    text user_agent
    timestamp used_at
    timestamp revoked_at
    timestamp expires_at
    timestamp created_at
  }

```

```mermaid
flowchart TD
  subgraph Authentication [Fnd: Authentication]
    dev[devices.user_id]
    rt[refresh_tokens.user_id]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  dev -->|FK -> PK| users_pk
  rt -->|FK -> PK| users_pk

```

### `JWT V3`

Enterprise Token Families & JTI Revocation Blocklist

```mermaid
erDiagram
  devices ||--o{ refresh_token_families : "binds"
  refresh_token_families ||--o{ refresh_tokens : "rotates"
  refresh_tokens ||--o| refresh_tokens : "replaces"
  revoked_token_types_lookup ||--o{ revoked_access_tokens : "classifies"
  revoked_token_reasons_lookup ||--o{ revoked_access_tokens : "explains"

  devices {
    uuid id PK
    uuid user_id FK
    string fingerprint
  }

  refresh_token_families {
    uuid id PK
    uuid user_id FK
    uuid device_id FK
    string aal_level
    boolean compromised
    timestamp revoked_at
    timestamp created_at
  }

  refresh_tokens {
    uuid id PK
    uuid family_id FK
    uuid parent_token_id FK
    string token_hash UK
    timestamp used_at
    timestamp expires_at
    timestamp created_at
  }

  revoked_token_types_lookup {
    string code PK
    string description
  }

  revoked_token_reasons_lookup {
    string code PK
    string description
  }

  revoked_access_tokens {
    string jti PK
    uuid user_id FK
    string token_type_code FK
    string reason_code FK
    timestamp expires_at
    timestamp created_at
  }

```

```mermaid
flowchart TD
  subgraph Authentication [Fnd: Authentication]
    dev[devices.user_id]
    rtf[refresh_token_families.user_id]
    rat[revoked_access_tokens.user_id]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  dev -->|FK -> PK| users_pk
  rtf -->|FK -> PK| users_pk
  rat -->|FK -> PK| users_pk

```

## Section: Passwordless & Passkeys (WebAuthn / FIDO2)

### `Passkeys V1`

FIDO2 Credential Store — Biometrics, Screen Lock & Security Keys

```mermaid
erDiagram
  devices ||--o{ webauthn_credentials : "binds"

  devices {
    uuid id PK
    uuid user_id FK
    string name
  }

  webauthn_credentials {
    uuid id PK
    uuid user_id FK
    uuid device_id FK
    string credential_id UK
    text public_key
    bigint sign_count
    string authenticator_type
    jsonb transports
    boolean is_discoverable
    boolean backup_eligible
    boolean backup_state
    timestamp last_used_at
    timestamp revoked_at
    timestamp created_at
  }

```

```mermaid
flowchart TD
  subgraph Authentication [Fnd: Authentication]
    dev[devices.user_id]
    wc[webauthn_credentials.user_id]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  dev -->|FK -> PK| users_pk
  wc -->|FK -> PK| users_pk

```

### `Passkeys V2`

WebAuthn Ceremonies & Mobile Push Approval

```mermaid
erDiagram
  devices ||--o{ auth_push_challenges : "receives"

  devices {
    uuid id PK
    uuid user_id FK
    string push_token
  }

  webauthn_challenges {
    uuid id PK
    uuid user_id FK
    string challenge UK
    string ceremony_type
    string session_binding_hash
    timestamp expires_at
    timestamp created_at
  }

  auth_push_challenges {
    uuid id PK
    uuid user_id FK
    uuid device_id FK
    string challenge_code
    string status
    string ip_address
    timestamp responded_at
    timestamp expires_at
    timestamp created_at
  }

```

```mermaid
flowchart TD
  subgraph Authentication [Fnd: Authentication]
    dev[devices.user_id]
    wch[webauthn_challenges.user_id]
    apc[auth_push_challenges.user_id]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  dev -->|FK -> PK| users_pk
  wch -->|FK -> PK| users_pk
  apc -->|FK -> PK| users_pk

```

## Section: Multi-Factor Authentication (MFA)

### `MFA V1`

TOTP & Recovery Backup Codes

```mermaid
erDiagram
  mfa_factor_types_lookup ||--o{ mfa_factors : "defines"
  mfa_factors ||--o| mfa_totp_secrets : "configures"

  mfa_factor_types_lookup {
    string code PK
    string display_name
    int security_level
    boolean requires_device
  }

  mfa_factors {
    uuid id PK
    uuid user_id FK
    string factor_type_code FK
    string friendly_name
    boolean is_primary
    boolean verified
    timestamp last_used_at
    timestamp created_at
  }

  mfa_totp_secrets {
    uuid factor_id PK, FK
    text encrypted_secret
    string algorithm
    int digits
    int period
    timestamp created_at
  }

  mfa_backup_codes {
    uuid id PK
    uuid user_id FK
    string code_hash
    timestamp used_at
    timestamp revoked_at
    timestamp created_at
  }

```

```mermaid
flowchart TD
  subgraph Authentication [Fnd: Authentication]
    mf[mfa_factors.user_id]
    mbc[mfa_backup_codes.user_id]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  mf -->|FK -> PK| users_pk
  mbc -->|FK -> PK| users_pk

```

### `MFA V2`

OTP Challenges & Organization MFA Policies

```mermaid
erDiagram
  mfa_factors ||--o{ mfa_otp_challenges : "verifies"

  mfa_factors {
    uuid id PK
    uuid user_id FK
    string factor_type_code FK
    string destination_mask
    boolean verified
  }

  mfa_otp_challenges {
    uuid id PK
    uuid factor_id FK
    string code_hash
    int attempts
    timestamp verified_at
    timestamp expires_at
    timestamp created_at
  }

  organization_mfa_policies {
    uuid organization_id PK, FK
    boolean enforce_mfa
    jsonb allowed_factor_types
    int grace_period_days
    timestamp updated_at
  }

```

```mermaid
flowchart TD
  subgraph Authentication [Fnd: Authentication]
    mf[mfa_factors.user_id]
    omp[organization_mfa_policies.organization_id]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  subgraph Organizations [Fnd: Organizations]
    orgs_pk[organizations.id]
  end

  mf -->|FK -> PK| users_pk
  omp -->|FK -> PK| orgs_pk

```

### `MFA V3`

Step-Up Authentication & Assurance Levels

```mermaid
erDiagram
  mfa_factors ||--o{ step_up_challenges : "satisfies"

  mfa_factors {
    uuid id PK
    uuid user_id FK
    string factor_type_code FK
  }

  step_up_challenges {
    uuid id PK
    uuid user_id FK
    uuid factor_id FK
    string target_action
    string required_aal
    timestamp verified_at
    timestamp expires_at
    timestamp created_at
  }

```

```mermaid
flowchart TD
  subgraph Authentication [Fnd: Authentication]
    mf[mfa_factors.user_id]
    suc[step_up_challenges.user_id]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  mf -->|FK -> PK| users_pk
  suc -->|FK -> PK| users_pk

```

## Section: SSO (Enterprise Federation)

### `SSO V1`

Organization Identity Providers — SAML 2.0 & OIDC

```mermaid
erDiagram
  sso_protocols_lookup ||--o{ sso_providers : "standardizes"
  sso_providers ||--o| sso_saml_configs : "uses_saml"
  sso_providers ||--o| sso_oidc_configs : "uses_oidc"

  sso_protocols_lookup {
    string code PK
    string display_name
  }

  sso_providers {
    uuid id PK
    uuid organization_id FK
    string protocol_code FK
    string name
    boolean enabled
    boolean enforce_sso
    boolean jit_provisioning_enabled
    timestamp created_at
    timestamp updated_at
  }

  sso_saml_configs {
    uuid provider_id PK, FK
    string entity_id
    string sso_url
    text x509_certificate
    string name_id_format
  }

  sso_oidc_configs {
    uuid provider_id PK, FK
    string issuer_url
    string client_id
    text encrypted_client_secret
    jsonb scopes
  }

```

```mermaid
flowchart TD
  subgraph Authentication [Fnd: Authentication]
    sp[sso_providers.organization_id]
  end

  subgraph Organizations [Fnd: Organizations]
    orgs_pk[organizations.id]
  end

  sp -->|FK -> PK| orgs_pk

```

### `SSO V2`

Federated User Links & SCIM Directory Sync

```mermaid
erDiagram
  sso_providers ||--o{ sso_federated_identities : "maps"

  sso_providers {
    uuid id PK
    uuid organization_id FK
    string protocol_code FK
  }

  sso_federated_identities {
    uuid id PK
    uuid provider_id FK
    uuid user_id FK
    string external_subject_id
    jsonb raw_claims
    timestamp last_login_at
    timestamp created_at
  }

  scim_tokens {
    uuid id PK
    uuid organization_id FK
    string name
    string token_hash UK
    timestamp last_used_at
    timestamp revoked_at
    timestamp expires_at
    timestamp created_at
  }

```

```mermaid
flowchart TD
  subgraph Authentication [Fnd: Authentication]
    sfi[sso_federated_identities.user_id]
    sp[sso_providers.organization_id]
    st[scim_tokens.organization_id]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  subgraph Organizations [Fnd: Organizations]
    orgs_pk[organizations.id]
  end

  sfi -->|FK -> PK| users_pk
  sp -->|FK -> PK| orgs_pk
  st -->|FK -> PK| orgs_pk

```

### `SSO V3`

Home Realm Discovery & IdP Group Role Mapping

```mermaid
erDiagram
  sso_providers ||--o{ organization_verified_domains : "routes_via"
  sso_providers ||--o{ sso_group_mappings : "maps_groups"

  sso_providers {
    uuid id PK
    uuid organization_id FK
  }

  organization_verified_domains {
    uuid id PK
    uuid organization_id FK
    uuid sso_provider_id FK
    string domain UK
    string verification_token
    timestamp verified_at
    timestamp created_at
  }

  sso_group_mappings {
    uuid id PK
    uuid provider_id FK
    string external_group_name
    uuid internal_role_id FK
    timestamp created_at
  }

```

```mermaid
flowchart TD
  subgraph Authentication [Fnd: Authentication]
    sp[sso_providers.organization_id]
    ovd[organization_verified_domains.organization_id]
    sgm[sso_group_mappings.internal_role_id]
  end

  subgraph Organizations [Fnd: Organizations]
    orgs_pk[organizations.id]
  end

  subgraph Authorization [Fnd: Authorization]
    roles_pk[roles.id]
  end

  sp -->|FK -> PK| orgs_pk
  ovd -->|FK -> PK| orgs_pk
  sgm -->|FK -> PK| roles_pk

```

## Section: Delegated Access & Impersonation

### `Impersonation V1`

Admin Support Impersonation Sessions

```mermaid
erDiagram
  impersonation_sessions {
    uuid id PK
    uuid actor_user_id FK
    uuid target_user_id FK
    uuid organization_id FK
    string reason
    string ticket_reference
    string token_hash UK
    timestamp ended_at
    timestamp expires_at
    timestamp created_at
  }

```

```mermaid
flowchart TD
  subgraph Authentication [Fnd: Authentication]
    imp_actor[impersonation_sessions.actor_user_id]
    imp_target[impersonation_sessions.target_user_id]
    imp_org[impersonation_sessions.organization_id]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  subgraph Organizations [Fnd: Organizations]
    orgs_pk[organizations.id]
  end

  imp_actor -->|FK -> PK| users_pk
  imp_target -->|FK -> PK| users_pk
  imp_org -->|FK -> PK| orgs_pk

```

## API & Machine-to-Machine (M2M)

### `M2M V1`

Personal Access Tokens (PATs)

```mermaid
erDiagram
  personal_access_tokens {
    uuid id PK
    uuid user_id FK
    uuid organization_id FK
    string name
    string token_prefix
    string token_hash UK
    jsonb scopes
    timestamp last_used_at
    timestamp revoked_at
    timestamp expires_at
    timestamp created_at
  }

```

```mermaid
flowchart TD
  subgraph Authentication [Fnd: Authentication]
    pat_user[personal_access_tokens.user_id]
    pat_org[personal_access_tokens.organization_id]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  subgraph Organizations [Fnd: Organizations]
    orgs_pk[organizations.id]
  end

  pat_user -->|FK -> PK| users_pk
  pat_org -->|FK -> PK| orgs_pk

```

### `M2M V2`

OAuth2 Service Clients (Client Credentials)

```mermaid
erDiagram
  oauth_clients ||--o{ oauth_client_secrets : "rotates"

  oauth_clients {
    uuid id PK
    uuid organization_id FK
    string name
    string client_id UK
    jsonb redirect_uris
    jsonb allowed_scopes
    jsonb allowed_grant_types
    boolean is_confidential
    boolean enabled
    timestamp created_at
  }

  oauth_client_secrets {
    uuid id PK
    uuid oauth_client_id FK
    string secret_prefix
    string secret_hash UK
    timestamp revoked_at
    timestamp expires_at
    timestamp created_at
  }

```

```mermaid
flowchart TD
  subgraph Authentication [Fnd: Authentication]
    oc[oauth_clients.organization_id]
  end

  subgraph Organizations [Fnd: Organizations]
    orgs_pk[organizations.id]
  end

  oc -->|FK -> PK| orgs_pk

```

### `M2M V3`

3-Legged OAuth2 Authorization & User Consents

```mermaid
erDiagram
  oauth_clients ||--o{ oauth_authorization_codes : "issues"
  oauth_clients ||--o{ oauth_user_consents : "requests"

  oauth_clients {
    uuid id PK
    uuid organization_id FK
    string client_id UK
  }

  oauth_authorization_codes {
    uuid id PK
    uuid oauth_client_id FK
    uuid user_id FK
    string code_hash UK
    string redirect_uri
    string code_challenge
    string code_challenge_method
    jsonb scopes
    timestamp used_at
    timestamp expires_at
    timestamp created_at
  }

  oauth_user_consents {
    uuid id PK
    uuid oauth_client_id FK
    uuid user_id FK
    jsonb granted_scopes
    timestamp revoked_at
    timestamp created_at
    timestamp updated_at
  }

```

```mermaid
flowchart TD
  subgraph Authentication [Fnd: Authentication]
    oc[oauth_clients.organization_id]
    oac[oauth_authorization_codes.user_id]
    ouc[oauth_user_consents.user_id]
  end

  subgraph Organizations [Fnd: Organizations]
    orgs_pk[organizations.id]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  oc -->|FK -> PK| orgs_pk
  oac -->|FK -> PK| users_pk
  ouc -->|FK -> PK| users_pk

```

## Section: Table Classification Summary

### `Base/Entity Tables V1`

```mermaid
flowchart TD
  subgraph CredentialsAndRecovery [Credentials & Recovery]
    direction TB
    email_verification_tokens
    password_reset_tokens
    magic_link_tokens
    phone_verification_codes
    oauth_accounts
    user_security_questions
    password_history
  end

  subgraph SessionsAndTokens [Sessions & JWT Tokens]
    direction TB
    devices
    sessions
    refresh_token_families
    refresh_tokens
    revoked_access_tokens
  end

  subgraph PasskeysAndMFA [Passkeys & MFA]
    direction TB
    webauthn_credentials
    webauthn_challenges
    auth_push_challenges
    mfa_factors
    mfa_totp_secrets
    mfa_otp_challenges
    mfa_backup_codes
    step_up_challenges
    organization_mfa_policies
  end

  subgraph EnterpriseAndM2M [Enterprise SSO, Impersonation & M2M]
    direction TB
    sso_providers
    sso_saml_configs
    sso_oidc_configs
    organization_verified_domains
    scim_tokens
    impersonation_sessions
    personal_access_tokens
    oauth_clients
    oauth_client_secrets
    oauth_authorization_codes
  end
```

### `Lookup Tables V1`

```mermaid
flowchart TD
  subgraph ReferenceLookups [Reference Lookup Tables]
    direction TB
    auth_providers_lookup
    mfa_factor_types_lookup
    sso_protocols_lookup
    security_questions_lookup
    revoked_token_types_lookup
    revoked_token_reasons_lookup
  end
```

### `Junction Tables V1`

```mermaid
flowchart TD
  subgraph MappingJunctions [Many-to-Many & Federation Junction Tables]
    direction TB
    sso_federated_identities
    sso_group_mappings
    oauth_user_consents
  end
```

## Section: Final

### `Final V1`

```mermaid
erDiagram
  auth_providers_lookup ||--o{ oauth_accounts : "categorizes"
  security_questions_lookup ||--o{ user_security_questions : "defines"
  revoked_token_types_lookup ||--o{ revoked_access_tokens : "classifies"
  revoked_token_reasons_lookup ||--o{ revoked_access_tokens : "explains"
  mfa_factor_types_lookup ||--o{ mfa_factors : "defines"
  sso_protocols_lookup ||--o{ sso_providers : "standardizes"

  devices ||--o{ sessions : "hosts"
  devices ||--o{ refresh_token_families : "binds"
  devices ||--o{ webauthn_credentials : "binds"
  devices ||--o{ auth_push_challenges : "receives"

  refresh_token_families ||--o{ refresh_tokens : "rotates"
  refresh_tokens ||--o| refresh_tokens : "replaces"

  mfa_factors ||--o| mfa_totp_secrets : "configures"
  mfa_factors ||--o{ mfa_otp_challenges : "verifies"
  mfa_factors ||--o{ step_up_challenges : "satisfies"

  sso_providers ||--o| sso_saml_configs : "uses_saml"
  sso_providers ||--o| sso_oidc_configs : "uses_oidc"
  sso_providers ||--o{ sso_federated_identities : "maps"
  sso_providers ||--o{ organization_verified_domains : "routes_via"
  sso_providers ||--o{ sso_group_mappings : "maps_groups"

  oauth_clients ||--o{ oauth_client_secrets : "rotates"
  oauth_clients ||--o{ oauth_authorization_codes : "issues"
  oauth_clients ||--o{ oauth_user_consents : "requests"

  auth_providers_lookup {
    string code PK
    string display_name
    string category
  }

  security_questions_lookup {
    uuid id PK
    string question_text
  }

  revoked_token_types_lookup {
    string code PK
    string description
  }

  revoked_token_reasons_lookup {
    string code PK
    string description
  }

  mfa_factor_types_lookup {
    string code PK
    string display_name
    int security_level
  }

  sso_protocols_lookup {
    string code PK
    string display_name
  }

  email_verification_tokens {
    uuid id PK
    uuid user_id FK
    string email
    string token_hash UK
    timestamp expires_at
  }

  password_reset_tokens {
    uuid id PK
    uuid user_id FK
    string token_hash UK
    timestamp expires_at
  }

  magic_link_tokens {
    uuid id PK
    uuid user_id FK
    string email
    string token_hash UK
    timestamp expires_at
  }

  phone_verification_codes {
    uuid id PK
    uuid user_id FK
    string phone
    string code_hash
    timestamp expires_at
  }

  oauth_accounts {
    uuid id PK
    uuid user_id FK
    string provider_code FK
    string provider_account_id
  }

  user_security_questions {
    uuid id PK
    uuid user_id FK
    uuid question_id FK
    string answer_hash
  }

  password_history {
    uuid id PK
    uuid user_id FK
    string password_hash
  }

  devices {
    uuid id PK
    uuid user_id FK
    string fingerprint
    boolean is_trusted
  }

  sessions {
    uuid id PK
    uuid user_id FK
    uuid device_id FK
    string token_hash UK
    string aal_level
    timestamp expires_at
  }

  refresh_token_families {
    uuid id PK
    uuid user_id FK
    uuid device_id FK
    string aal_level
    boolean compromised
  }

  refresh_tokens {
    uuid id PK
    uuid family_id FK
    uuid parent_token_id FK
    string token_hash UK
    timestamp used_at
    timestamp expires_at
  }

  revoked_access_tokens {
    string jti PK
    uuid user_id FK
    string token_type_code FK
    string reason_code FK
    timestamp expires_at
  }

  webauthn_credentials {
    uuid id PK
    uuid user_id FK
    uuid device_id FK
    string credential_id UK
    text public_key
    bigint sign_count
  }

  webauthn_challenges {
    uuid id PK
    uuid user_id FK
    string challenge UK
    timestamp expires_at
  }

  auth_push_challenges {
    uuid id PK
    uuid user_id FK
    uuid device_id FK
    string status
    timestamp expires_at
  }

  mfa_factors {
    uuid id PK
    uuid user_id FK
    string factor_type_code FK
    boolean verified
  }

  mfa_totp_secrets {
    uuid factor_id PK, FK
    text encrypted_secret
  }

  mfa_otp_challenges {
    uuid id PK
    uuid factor_id FK
    string code_hash
    timestamp expires_at
  }

  mfa_backup_codes {
    uuid id PK
    uuid user_id FK
    string code_hash
  }

  step_up_challenges {
    uuid id PK
    uuid user_id FK
    uuid factor_id FK
    string target_action
    string required_aal
    timestamp expires_at
  }

  organization_mfa_policies {
    uuid organization_id PK, FK
    boolean enforce_mfa
  }

  sso_providers {
    uuid id PK
    uuid organization_id FK
    string protocol_code FK
    boolean enabled
  }

  sso_saml_configs {
    uuid provider_id PK, FK
    string entity_id
    string sso_url
  }

  sso_oidc_configs {
    uuid provider_id PK, FK
    string issuer_url
    string client_id
  }

  sso_federated_identities {
    uuid id PK
    uuid provider_id FK
    uuid user_id FK
    string external_subject_id
  }

  organization_verified_domains {
    uuid id PK
    uuid organization_id FK
    uuid sso_provider_id FK
    string domain UK
  }

  sso_group_mappings {
    uuid id PK
    uuid provider_id FK
    string external_group_name
    uuid internal_role_id FK
  }

  scim_tokens {
    uuid id PK
    uuid organization_id FK
    string token_hash UK
  }

  impersonation_sessions {
    uuid id PK
    uuid actor_user_id FK
    uuid target_user_id FK
    uuid organization_id FK
    string token_hash UK
    timestamp expires_at
  }

  personal_access_tokens {
    uuid id PK
    uuid user_id FK
    uuid organization_id FK
    string token_hash UK
  }

  oauth_clients {
    uuid id PK
    uuid organization_id FK
    string client_id UK
  }

  oauth_client_secrets {
    uuid id PK
    uuid oauth_client_id FK
    string secret_hash UK
  }

  oauth_authorization_codes {
    uuid id PK
    uuid oauth_client_id FK
    uuid user_id FK
    string code_hash UK
  }

  oauth_user_consents {
    uuid id PK
    uuid oauth_client_id FK
    uuid user_id FK
    jsonb granted_scopes
  }

```

```mermaid
flowchart TD
  subgraph Authentication [Fnd: Authentication]
    auth_user_fks[email_verification_tokens, password_reset_tokens, magic_link_tokens, phone_verification_codes, oauth_accounts, user_security_questions, password_history, devices, sessions, refresh_token_families, revoked_access_tokens, webauthn_credentials, webauthn_challenges, auth_push_challenges, mfa_factors, mfa_backup_codes, step_up_challenges, sso_federated_identities, impersonation_sessions, personal_access_tokens, oauth_authorization_codes, oauth_user_consents]
    auth_org_fks[organization_mfa_policies, sso_providers, organization_verified_domains, scim_tokens, impersonation_sessions, personal_access_tokens, oauth_clients]
    auth_role_fks[sso_group_mappings.internal_role_id]
  end

  subgraph UserManagement [Fnd: User Management]
    users_pk[users.id]
  end

  subgraph Organizations [Fnd: Organizations]
    orgs_pk[organizations.id]
  end

  subgraph Authorization [Fnd: Authorization]
    roles_pk[roles.id]
  end

  auth_user_fks -->|user_id FK -> PK| users_pk
  auth_org_fks -->|organization_id FK -> PK| orgs_pk
  auth_role_fks -->|FK -> PK| roles_pk

```
