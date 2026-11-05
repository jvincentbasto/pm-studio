# Initial plan

This is just an initial plan.

Help me start and improve the plan. Identifying the differenct requirementes and aspects of the project such as:

- Functional Requirements (FR) and Non-Functional Requirements (NFR)
- High-Level Design (HDL) and Low-Level Design (LLD)
- Plan and implement the whole project atleast medium level at the very start
- etc

## Reference Section

- See: [Domain-Driven Design (DDD](custom/domains/_ref.md)
  - Important Implementation: Domains -> ERDs -> Core ERD (based on project domain)
- See: [MERN](custom/stacks/fullstack/mern/_ref.md)
  - Important Implementation: MERN -> Backend -> Node -> API (Path, Query)

## About

I'm starting a project management project.\
I'm still not sure what are the features.\
I'm open to suggestions

## Product Discovery & Domain-Driven Design (DDD)

### `Business/Industry Domains`

- Information Technology & Software
  - Enterprise software, SaaS

### `Archetype Domains`

- SaaS (Software as a Service)

### `Target Audience or User Model`

- B2C (Business-to-Consumer)
  - Targets individual everyday end-users purchasing products or services for personal use.
- B2B (Business-to-Business)
  - Targets companies, teams, and organizations buying for operational needs.
- SMB (Small and Medium-Sized Businesses)
  - Targets smaller companies with limited budgets and lean decision-making.
- Enterprise
  - Targets large-scale corporations with complex workflows, high budgets, strict compliance/security needs, and custom sales cycles.
- Developer / Technical User
  - Targets software engineers, IT admins, and builders integrating tools via code.

## DDD - Core Features

### `Core Foundation (Fnd)`

**User Management:**

- **Identity & Profile Registry:**
  - Self-serve registration, email verification, password resets, and basic profile details (name, avatar)
- **Account Lifecycle & Bulk Onboarding:**
  - Soft-delete/deactivation, status state management (active, invited, suspended), user preferences, and CSV bulk imports
- **Automated Directory & Support Sync:**
  - SCIM provisioning/deprovisioning, IdP directory sync (AD, Okta, Google), custom profile schemas, and support impersonation

**Authentication:**

- **Credential & Session Engine:**
  - Email/password login, logout, session timeouts, and standard JWT or cookie-based tokens
- **Multi-Factor & Passwordless Access:**
  - OAuth 2.0 social logins, MFA (TOTP, SMS, Email), magic links, and active device/session revocation
- **Federated SSO & Zero-Trust Auth:**
  - Passkeys/WebAuthn biometrics, step-up re-authentication, and enforceable password policies

**Organizations:**

- **Single-Tenant Workspace:**
  - Basic team creation, email member invitations, and isolated single-workspace membership
- **Multi-Tenant Org Management:**
  - Multi-org membership with switcher, organization profiles/billing details
- **Hierarchical & White-Label Tenancy:**
  - Nested sub-organizations, domain-based JIT auto-join, custom domains/branding, and single-tenant DB isolation

**Authorization:**

- **Binary Access Control:**
  - Simple Admin vs. Member role checks and basic route/endpoint protection
- **Role & Ownership Enforcement (RBAC):**
  - Predefined system roles (ex: Owner, Admin, Editor, Viewer) and resource-level ownership rules
- **Dynamic Policy & JIT Governance:**
  - Custom granular permission matrices, Attribute-Based Access Control (ABAC), Policy-as-Code (OPA), and temporary JIT elevation

**Security:**

- **Baseline Transport & App Hardening:**
  - HTTPS/TLS encryption in transit, strong password hashing (bcrypt/Argon2), and CORS/CSRF protection
- **API & Perimeter Defense:**
  - Scoped API key management, rate limiting/throttling, brute-force protection, and AES-256 encryption at rest
- **Zero-Trust Network & Key Governance:**
  - IP allowlisting/geofencing, WAF/DDoS mitigation, and automated secrets rotation

### `Standard Utilities (Utils)`

**Configuration:**

- **Static Environment Config:**
  - static config files, and hardcoded system defaults
- **Tenant Overrides & Feature Toggles:**
  - Admin UI for global settings, tenant-level config overrides, and boolean feature flags
- **Progressive Delivery & Config Lifecycle:**
  - Percentage rollouts, A/B targeting, configuration versioning/rollback, and environment promotion pipelines

**File Management:**

- **Direct Object Storage:**
  - Direct file uploads/downloads, size/MIME validation, and cloud bucket storage
- **Secure Media Pipeline:**
  - Pre-signed direct upload URLs, automated image resizing/thumbnails, folder hierarchies, and basic metadata
- **Content Inspection & Lifecycle Storage:**
  - Automated malware scanning, edge CDN caching, document preview/OCR, storage quotas, and archival tiering

**Notifications:**

- **Core Transactional Alerts:**
  - Essential system emails (welcome, password reset) and a basic read/unread in-app alert feed
- **Omnichannel Messaging & Preferences:**
  - Multi-channel delivery (Email, SMS, Push, In-app), customizable HTML templates, and per-channel user opt-ins
- **Intelligent Delivery & ChatOps:**
  - Scheduled digest batching, bounce/retry tracking, quiet hours (DND)

### `Operational Tracking (Ops)`

**Audit:**

- **Record Timestamping:**
  - Standard **created_at**, **updated_at**, and **created_by** database tracking columns
- **Admin Activity & State Diffs:**
  - Dedicated security activity feed, before-and-after state diffs, and a searchable admin audit UI
- **Tamper-Proof Compliance Streaming:**
  - Cryptographically signed append-only logs, and retention exports

**Logging:**

- **Console & HTTP Streams:**
  - Standard stdout/file logs and basic HTTP request/response logging
- **Structured Log & Error Aggregation:**
  - Centralized log collection, structured JSON formatting, and stack-trace error tracking (Sentry)
- **Distributed Tracing & Log Scrubbing:**
  - Cross-service OpenTelemetry tracing, end-to-end correlation IDs, and automated PII redaction at ingestion

**Search:**

- **Database Query Filtering:**
  - SQL **LIKE**/**ILIKE** pattern matching and basic sorting (newest, alphabetical)
- **Dedicated Search Indexing:**
  - Full-text search engine (Elasticsearch) with typo tolerance, faceted filtering, and typeahead autocomplete

**Engagement:**

- **Baseline Telemetry & Announcements:**
  - Basic pageview/event tracking and a simple "What's New" modal
- **Product Adoption & Feedback Loops:**
  - Funnel/retention analytics, interactive onboarding checklists/tours, and in-app feedback/bug widgets
- **Behavioral Triggers & Health Scoring:**
  - Targeted NPS/CSAT surveys, contextual behavioral tooltips, and predictive customer health/churn scoring

### `Optional Extensions (Ext)`

**Scheduling:**

- **Cron & Async Workers:**
  - Basic scheduled cron jobs and simple background task queues
- **Timezone & Recurrence Engine:**
  - iCal/RRULE recurring schedules, delayed job execution, retry policies, and timezone-aware triggers
- **Distributed Workflow Orchestration:**
  - Complex DAG job pipelines, dead-letter queues (DLQ) with inspection UI

**Integrations:**

- **Core REST & Static Docs:**
  - Basic REST API endpoints and static developer documentation
- **Event Webhooks & Pre-Built Apps:**
  - HMAC-signed outbound webhooks with retries, interactive OpenAPI/Swagger docs, and native connectors (Slack, Zapier)

**Localization:**

- **Single-Locale Baseline:**
  - Hardcoded English UI strings and standardized UTC timestamps
- **i18n & Regional Formatting:**
  - Multi-language translation files, browser locale detection, and locale-aware dates, numbers, and currencies
- **Global RTL & Over-the-Air Localization:**
  - Right-to-Left (RTL) layout mirroring, live TMS sync/OTA updates, and tenant-specific terminology overrides

**Monitoring:**

- **Uptime & Health Probes:**
  - Basic **/health** check endpoint and external uptime ping monitoring
- **Infrastructure & APM Observability:**
  - Host metrics (CPU, memory, disk), Application Performance Monitoring (APM) latency percentiles, and Slack/email alerts
- **SLO Governance & Automated Remediation:**
  - Custom SLA/SLO tracking, public status pages, synthetic checks, automated canary rollbacks, and PagerDuty on-call routing

**Data-Governance:**

- **Manual Backup & Export:**
  - Manual database snapshots and basic CSV data exports
- **Automated Recovery & Privacy Self-Serve:**
  - Point-in-time DB recovery (PITR), self-serve GDPR account deletion, and user data portability exports (JSON/CSV)
- **Sovereign Data & Compliance Controls:**
  - Multi-region data residency routing (EU/US/APAC), automated retention purging, PII discovery/masking, and legal hold/eDiscovery

## DDD - Universal Features

### `Basic (MVP)`

- **Entity & Directory Profiles:**
  - Managing external people, contacts, leads, patients, students, employees, or vendors
- **Pipeline & State Machine:**
  - Moving records through linear or Kanban stages (leads, applicants, tasks, orders, shipments, clinical encounters)
- **Content & Document Authoring:**
  - Rich-text/Markdown editing, draft/publish states, URL slug routing, and structured module/lesson grouping
- **Assignment & Task Execution:**
  - Assigning owners, due dates, priorities, checklists, and basic time-off or work approvals
- **Messaging & Proof Capture:**
  - Contextual comments, secure direct threads, forms, and e-signature/photo proof capture

### `Standard (Growth)`

- **Multi-View Visualization & Dependencies:**
  - Rendering data across Kanban, Gantt timelines, and calendars with task blockers and prerequisites
- **Revision History & Diffing:**
  - Tracking content/record versions, scheduled publishing, SEO metadata, and automated certificate/document generation
- **Live Telemetry & Communication:**
  - automated SMS/email status alerts

### `Enterprise (Scale)`

- **Compliance, KYC/AML & Risk Screening:**
  - Automated identity verification, real-time fraud scoring, legal hold, and clinical decision support alerts
- **Digital Rights & Asset Governance (DAM):**
  - Enterprise asset licensing, expiration enforcement, and strict industry compliance controls (HIPAA, SOC2, FINRA)

## DDD - Domain-Specific Features

### `Sample format`

- **[e.g., Subscription / Payment]:**
  - *Description:* [e.g., How revenue is collected]
  - *Sub-features:*
    - [e.g., Tiered pricing plans]
    - [e.g., Usage-based metering]
    - [e.g., Invoice PDF generation]
    - [e.g., Customer self-serve billing portal]
  - *Dependencies:* [e.g., Stripe Billing, Webhook handler]

### `Primary / MVP / Must-Have` - Skip

- **[Feature]:**
  - *Sub-features:*

### `Monetization & Billing (If Applicable)` - Skip

- **[Feature]:**
  - *Sub-features:*

### `Secondary / Post-MVP / Nice-to-Have` - Skip

- **[Feature]:**
  - *Sub-features:*

## Architectures - Architectural Styles

### `Core System Architecture Styles`

**Main:**

- Monolith - `Default Backend`
  - Decoupled/Modular - `Default Backend`
  - Distributed
- Microservices

**Frontend:**

- Component-Based
- SPA - `Default`
- MPA

### `Codebase Structure (Meso-Scale)`

- Clean Architecture
- Component-Based Architecture - `Default`

### `UI Presentation Patterns (Micro-Scale)`

- Model-View-Controller (MVC) - `Default`

## Architectures - SCLM

### `Repository Topologies`

- Standard (Single Project Repo) - `Default`
- Monorepo
- Polyrepo / Multirepo

## Architectures - Cloud

### `Cloud Deployment Models (The Location Layer)`

- Distributed / Edge Cloud - `Default`

### `Compute-as-a-Service Models (The Slicing Layer)`

- PaaS Compute - `Default - Backend`
- Serverless Compute
- Edge PaaS / Edge Functions - `Default - Frontend`

### `Cloud Service Spectrum / XaaS (The Management Layer)`

- IaaS (Infrastructure as a Service) - `Scale`
- CaaS (Containers as a Service) - `Scale`
- PaaS (Platform as a Service) - `Default`
- FaaS (Function as a Service / Serverless)
- SaaS (Software as a Service)

### `Cloud Service Providers (CSP) (The Implementation Layer)`

#### `Cloud Service Providers (CSPs) by Archetype`

**Hyper-scalers (All-in-One: IaaS, PaaS, FaaS, SaaS):**

- Amazon Web Services (AWS) - `Default Scale`
  - The market leader, offering everything from raw VMs (EC2) to FaaS (Lambda).
- Microsoft Azure
- Google Cloud Platform (GCP)

**Developer Platforms & Edge PaaS:**

- Render (PaaS) - `Default Backend`
- Railway (PaaS)
- Heroku (PaaS)
- Vercel (Edge PaaS) - `Default Frontend`
- Netlify (Edge PaaS) - `Default Frontend`

**Alternative / Developer IaaS:**
  
- DigitalOcean - `Default Scale`
- Linode

## App-Variants

- master-sql: an sql db version (maybe use, neon? supabase?)
- master-ts: a ts version
- master-sql-ts: a ts, sql db version
- master-graphql: a graphql version
- master-graphql-sql: a graphql, sql version
- master-graphql-sql-ts: a graphql, sql, ts version

## Builds - Frontend (FE)

### `FE-Option 1` - `Default`

- Architectural: SPA
- SCLM: Standard
- Cloud: Vercel

## Builds - Backend (BE)

### `BE-Option 1` - `Default`

- Architectural: Monolith
- SCLM: Standard
- Cloud:
  - Render
  - Vercel

### `BE-Option 3` - `Implement as App-Variants`

All repos pulled into one build (auth, api, orders, etc)

- Architectural: Decoupled/Modular Monolith
- SCLM: Multirepo
- Cloud:
  - Render
  - Vercel

### `BE-Option 4` - `Implement as App-Variants`

All repos communicate over network (auth, api, etc)\
But requires constant synchronous server calls:

```sh
# user -> api (auth -> api)

```

- Architectural: Distributed Monolith
- SCLM: Multirepo
- Cloud:
  - Vercel (all)

### `BE-Option 5` - `Implement as App-Variants`

Split features (auth, api, orders, etc)\
and communicates without waiting a response with each other
Uses message brokers like RabbitMQ or Kafka

- Architectural: Microservices
- SCLM: Multirepo
- Cloud:
  - Vercel (all)

### `BE-Option 6` - `Implement`

same as option 5

- Architectural: Microservices
- SCLM: Monorepo
- Cloud:
  - Vercel (all)

## Builds - Fullstack (FS)

### `FS-Option 1` - `Default`

- Architectural: Monolith
- SCLM: Monorepo
- Cloud:
  - Render
  - Vercel

### `FS-Option 2` - `Implement as App-Variants`

All repos pulled into one build (FE, BE, etc)

- Architectural: Decoupled/Modular Monolith
- SCLM: Multirepo
- Cloud:
  - Render
  - Vercel

### `FS-Option 3` - `Implement as App-Variants`

Split Deployments (FE, BE)

- Architectural: Decoupled Monolith
- SCLM: Monorepo
  - select by paths for deployment (FE,BE)
- Cloud:
  - Vercel (Both)

### `FS-Option 4` - `Implement as App-Variants`

FE, split BE features (auth, api, orders, etc)
and communicates without waiting a response with each other

- Architectural: Microservice
- SCLM: multirepo
- Cloud:
  - Vercel (Both)

### `FS-Option 5` - `Implement as App-Variants`

same as option 4

- Architectural: Microservice
- SCLM: monorepo
- Cloud:
  - Vercel (Both)

## Implementation - Approach Options

### `2nd Option` - `Default`

Straight forward with minimal frontend templating and testing

- Backend
  - include minimal frontend ui and backend testing
- Frontend
  - include minimal frontend testing
- Testing
  - final testing
- Documentation
- App Variants

## Tech Stack - Fullstack

### `Helpers`

- **Item:** [Tooling/Patterns]
  - *Stacks/Selected/Picked/No Label:* - your choices of tools, libraries, etc
  - *Notes:* - your reasons
  - *Options:* - list all/other possible choices
  - *Example:* - your examples
  - *Probable/Considered:* - most considered choices
  - *Undecided/Unsure:* -
  - *Familiar:* -
  - *Unfamiliar:* -
  - *Skip:* -
  - *Primary:* -
  - *Optional:* -
  - *Ranking:* -
  - *Backup/Alternative:* - use as fallback
  - *Migration:* - for migration plans
  - *Scale:* -
  - *Variants:* - setup, implement, or integrate in an alternate app version (master/*variant*)
  - *refer:* - docs, link, etc
  - Backend (BE), Frontend (FE), Fullstack (FS)
  - N/A or NA - not applicable

### `Core Application & Architecture`

- **Architecture & Repo Structure:** [Tool/Pattern]
  - monolith, monorepo
- **Core Languages & Runtimes:** [Tool/Language]
  - node js, express js
- **Frameworks & Meta-Frameworks:** [Tool]
  - next.js
- **Mobile & Desktop Wrappers:** [Tool]
  - NA
- **UI & Styling:** [Tool]
  - tailwind css, shadcn
  - variants: mui
- **State & Data Fetching:** [Tool]
  - Redux Toolkit, TanStack Query
  - variants: Zustand, Apollo Client
- **Forms & Schema Validation:** [Tool]
  - Zod, React Hook Form
- **Internationalization (i18n):** [Tool]
  - undecided: i18next, next-intl, FormatJS
- **API & Communication:** [Tool/Protocol]
  - REST
  - options: WebSockets, gRPC, tRPC
  - variants: GraphQL

### `Data, Storage & Search`

- **Primary Databases:** [Tool]
  - mongodb, mongoose
  - variants: PostgreSQL, MySQL
- **Caching & In-Memory Storage:** [Tool]
  - options: Redis, Memcached, Upstash
- **ORMs & Query Builders:** [Tool]
  - mongoose
  - variants: Prisma, Drizzle
- **Database Migrations & Seeding:** [Tool]
  - unfamiliar: Flyway, Liquibase, Atlas, Prisma Migrate
- **Asset Storage & CDNs:** [Tool]
  - Cloudinary, Cloudflare
  - reason: cloudinary (small/media), cloudflare (large file)
    options: supabase, uplaodcare
  - optional: Aws S3, Cloudflare R2, Cloudinary
  - unfamiliar: Cloudflare R2
- **Search Engines & Vector DBs:** [Tool]
  - skip: vector db
  - considered: Elasticsearch, Algolia
  - unfamiliar: Meilisearch, Pinecone
- **ETL & Data Pipelines:** [Tool]
  - unfamiliar: Apache Airflow, dbt, Fivetran

### `AI & Machine Learning`

- **AI Orchestration & LLM SDKs:** [Tool]
  - skip: section
  - options: Vercel AI SDK, LangChain, LlamaIndex, OpenAI SDK
- **Model Hosting & Inference:** [Tool]
  - skip: section
  - options: Hugging Face, AWS Bedrock, Ollama
  - unfamiliar: Replicate

### `Security, Identity & Compliance`

- **Authentication & Authorization:** [Tool]
  - Auth0 (backend)
    - socials: google, github
    - passwordless: email only login, sms (twillo)
  - variants: Clerk, NextAuth
  - unfamiliar: Keycloak, OAuth
- **Secrets & Config Management:** [Tool]
  - skip: section
  - unfamiliar: Doppler, AWS Secrets Manager, HashiCorp Vault
- **Network Security & Edge:** [Tool]
  - skip: section
  - unfamiliar: Cloudflare WAF, AWS Shield, Kong API Gateway
- **Security Scanning & Auditing:** [Tool]
  - familiar (name only): Snyk, OWASP
  - unfamiliar: Dependabot, OWASP ZAP, Trivy
- **Compliance & Privacy:** [Tool]
  - unfamiliar: OneTrust, Vanta, Cookiebot

### `Developer Experience (DX) & Code Quality`

- **Version Control & Hosting:** [Tool]
  - Git, GitHub
- **Package & Dependency Management:** [Tool]
  - npm
- **Build Tools & Bundlers:** [Tool]
  - skip: depends on language, frameworks
- **Linting, Formatting & Static Analysis:** [Tool]
  - primary: ESLint, Prettier
  - familiar (name only): Ruff, SonarQube
- **Testing Frameworks:** [Tool]
  - Jest (?: BE, FE), mocha (BE ?), Vitest (?: FE), Playwright (e2e)
  - options: puppeteer
- **Local Environment & Mocking:** [Tool]
  - unfamiliar: LocalStack, MSW, ngrok

### `Infrastructure, Deployment & Ops`

- **Hosting & Compute Platforms:** [Tool]
  - refer: [Reference Section - MERN](#reference-section)
  - scale: AWS EC2/Lambda, Kubernetes
- **Containerization & Virtualization:** [Tool]
  - considered: Docker, Podman
- **CI/CD Pipelines:** [Tool]
  - GitHub Actions
  - considered: Jenkins
- **Infrastructure as Code (IaC):** [Tool]
  - scalel: Terraform, AWS CDK
  - unfamiliar: Pulumi
- **Feature Flags & Experimentation:** [Tool]
  - skip: section
  - unfamiliar: LaunchDarkly, Statsig, Flagsmith

### `Observability & Analytics`

- **Logging & Error Tracking:** [Tool]
  - familiar (name only): Sentry, Datadog, LogRocket
  - unfamiliar: ELK Stack
- **Monitoring & APM:** [Tool]
  - familiar (name only): Prometheus, Grafana
  - unfamiliar: New Relic
- **Product & Web Analytics:** [Tool]
  - familiar (name only): Google Analytics
  - unfamiliar: PostHog, Plausible, Mixpanel

### `Documentation & Design Handoff`

- **Design & Prototyping:** [Tool]
  - skip: section
  - familiar: Figma, Framer
  - unfamiliar: Penpot
- **Component & UI Docs:** [Tool]
  - familiar (name only): Storybook
  - unfamiliar: Docusaurus
- **API Documentation:** [Tool]
  - Swagger/OpenAPI, Postman
  - unfamiliar: Scalar, Redoc

### `Third-Party Integrations & Services`

- **Message Brokers & Queues:** [Tool]
  - familiar (name only): RabbitMQ, Apache Kafka, BullMQ,
  - unfamiliar: AWS SQS
- **Payments & Billing:** [Tool]
  - considered: Stripe, PayPal
  - variants (whichever): Stripe, PayPal
  - unfamiliar: Lemon Squeezy
- **Notifications & Messaging:** [Tool]
  - backend (smtp):
    - ranking (Prod): Brevo, Mailtrap, Resend
    - familiar (name only): SendGrid, Twilio,
    - unfamiliar: Firebase Cloud Messaging

### `Others`

- **Data Visualization & Charts**
  - options:
    - Chart.js, ApexCharts
    - Recharts, shadcn/ui Charts
- **Richtext Editors**
  - options:
    - @tiptap/react, @lexical/react,
    - slate-react, react-quill-new,
    - @tinymce/tinymce-react, or jodit-react
