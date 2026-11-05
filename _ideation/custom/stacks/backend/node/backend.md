# Backend

## Foundation

### `Requirements`

#### Scope & Constraints

- **Scopes & Limitations**
  - Define system boundaries, constraints, and operational limits.
- **Functional & Non-Functional Specs**
  - Document core user stories, business rules, and target SLAs/SLOs.

### `Architecture`

#### System Topology

- **Architectural Style**
  - Define system structure such as modular monolith, microservices, or event-driven.
- **API Gateway & Routing**
  - Centralize request routing, TLS termination, and edge rate limiting.

### `Design`

#### Code & API Standards

- **Patterns, Conventions & Type Safety**
  - Enforce architectural patterns, coding conventions, and strict typing.
- **API Design Contracts**
  - Standardize REST/GraphQL schemas, URL conventions, and unified error responses.

### `Structure`

#### Codebase Organization

- **Directory & Module Hierarchy**
  - Organize code using domain-driven modules and clear layer boundaries.
- **Repository Strategy**
  - Define monorepo or polyrepo structure and shared package boundaries.

### `Configuration`

#### Environments & Secrets

- **Multi-Environment Setup**
  - Configure logins and settings across dev, staging, and prod environments.
- **Secrets Management**
  - Store and rotate API keys and credentials securely using a vault manager.
- **Feature Flags**
  - Toggle features dynamically in production without requiring new code deployments.

### `Implementation`

#### Core Stack & Validation

- **Runtime & Frameworks**
  - Standardize core server frameworks, ORMs, and database query builders.
- **Input Validation**
  - Validate and sanitize all incoming payloads using strict schema validators.
- **testing tools**:
  - jest, vitest, or mocha

#### Export Tools & Libraries

- **Supported Formats**
  - Handle data exports across PDF, Excel, JSON, and Docs.
- **PDF Libraries**
  - Utilize pdf-lib, pdfkit, pdf-parse, jspdf, and pdf-node.
- **Excel Libraries**
  - Utilize exceljs, excel4node, and xlsx-template.
- **Document Libraries**
  - Utilize docx, @turbodocx/html-to-docx, and officegen.

## Connectivity

### `Integration`

#### Messaging & Notifications

- **Email Services**
  - Manage subscriptions and delivery via Mailtrap, Resend, and Brevo.
- **SMS Services**
  - Handle text messaging via providers like Twilio.
- **Push Notifications**
  - Deliver real-time push alerts to client devices.

#### Communication Protocols & APIs

- **Webhooks**
  - Trigger and verify event-driven HTTP callbacks with retry handling.
- **MQTT**
  - Lightweight walkie-talkie protocol built for low-power smart home and IoT gadgets.
- **AMQP (RabbitMQ)**
  - Smart post office that routes heavy background tasks to worker servers.
- **Kafka**
  - Continuous security tape that records massive streams of data forever.
- **Real-Time & RPC Protocols**
  - Support communication via WebRTC, gRPC, tRPC, and SSE.

#### External Services

- **Storage Providers**
  - Store media via Cloudinary and large files via Cloudflare.
- **Search Engines**
  - Implement search functionality using services like Algolia.
- **Payment Gateways**
  - Process billing, webhooks, and transactions via providers like Stripe.

### `Compatibility`

#### Cross-Platform & Versioning

- **Multi-Platform Logins**
  - Support authentication across desktop, mobile, and browsers (Chrome, Firefox, Brave).
- **API Versioning & Deprecation**
  - Maintain backward compatibility and sunset policies for older API versions.

### `Accessibility`

#### Inclusive API Support

- **Accessible Error & Media Metadata**
  - Return human-readable error messages and enforce alt-text metadata on uploaded media.

### `Localization`

#### Internationalization (i18n)

- **Languages & Templates**
  - Serve localized API messages, email templates, and SMS notifications.
- **Timezones & Currencies**
  - Store all timestamps in UTC and handle multi-currency formatting accurately.

## Protection

### `Security`

#### Authentication

- **Basic & Social Auth**
  - Support email/password and OAuth logins via Google and GitHub.
- **Passwordless & SSO**
  - Provide email/SMS login (with optional validation) and optional SSO.
- **Regular Guest Accounts**
  - Passwordless accounts with optional passwords, resource limits, and 3-day auto-deletion.
- **Browser-Sandbox Accounts**
  - No-login sessions with data and states scoped strictly to browser localStorage.
- **Session & Token Management**
  - Enforce short-lived JWTs, refresh token rotation, and secure HTTP-only cookies.

#### Authorization & Permissions

- **Default Access Models**
  - Implement RBAC, ABAC, and PBAC for core permission checks.
- **Optional Access Models**
  - Support granular access using ReBAC and ACL.

#### Network & Data Defense

- **Database Security**
  - Secure database access, parameterization, and encryption at rest/in transit.
- **Edge & Abuse Protection**
  - Enforce rate limiting, DDoS mitigation, CORS rules, and CSRF/XSS defenses.

### `Privacy`

#### Data Protection Compliance

- **PII Handling & Masking**
  - Redact personally identifiable information from logs and non-essential payloads.
- **User Data Rights**
  - Support GDPR/CCPA data export requests, consent tracking, and right-to-be-forgotten deletion.

### `Governance`

#### Auditing & Standards

- **Audit Trails**
  - Record immutable logs tracking who modified critical data and when.
- **Retention & Compliance**
  - Enforce data retention schedules and adhere to standards like SOC2 or HIPAA.

## Runtime

### `Performance`

#### Optimization & Benchmarking

- **Database Performance & Caching**
  - Optimize query indexes and implement caching layers like Redis or edge CDNs.
- **Benchmarks**
  - Measure and evaluate backend throughput, latency, and runtime performance.

### `Scalability`

#### Growth & Load Handling

- **Horizontal Scaling & Load Balancing**
  - Keep services stateless to scale instances horizontally behind load balancers.
- **Database Scaling**
  - Utilize connection pooling, read replicas, and sharding for high traffic.

### `Reliability`

#### Consistency & Uptime

- **Idempotency & Transactions**
  - Use idempotency keys for safe request retries and ACID transactions for data integrity.
- **Availability Targets**
  - Design service redundancy to meet defined uptime commitments.

### `Resilience`

#### Failover & Recovery

- **Standalone Fallbacks**
  - Provide alternative flows for auth, OTP, and subscriptions, and others, if primary services like email, and others fail.
- **Fault Tolerance Patterns**
  - Implement circuit breakers, exponential backoff retries, and dead-letter queues (DLQs).

## Quality

### `Testability`

#### Automated Verification

- **Testing Pyramid**
  - Maintain unit, integration, end-to-end (E2E), and load testing suites.
- **Test Environments**
  - Use deterministic database seeding and isolated mocks for external services.

### `Maintainability`

#### Code Health

- **Static Analysis & Formatting**
  - Enforce automated linting, formatting, and pre-commit quality checks.
- **Dependency & Debt Management**
  - Schedule automated dependency updates and track technical debt systematically.

### `Extensibility`

#### Modular Growth

- **Plugins & Middleware**
  - Support modular request pipelines, lifecycle hooks, and clean service interfaces.

### `Portability`

#### Vendor Independence

- **Database Flexibility**
  - Support easy migration plans between SQL and NoSQL databases.
- **Provider Abstraction**
  - Wrap storage, email, and queue providers behind interfaces to avoid vendor lock-in.

## Business

### `Productization`

#### SaaS & Monetization Readiness

- **Multi-Tenancy**
  - Isolate tenant data and configurations securely across shared infrastructure.
- **Usage Metering & Quotas**
  - Track API usage and enforce rate or feature limits per subscription tier.

### `Cost`

#### FinOps & Optimization

- **Resource Budgeting & Alerts**
  - Set cloud spend thresholds, billing alerts, and auto-scaling caps.
- **Storage & Query Efficiency**
  - Move cold data to archival storage and optimize expensive database queries.

## Delivery

### `Deployment`

#### Infrastructure & Hosting

- **Containers & Orchestration**
  - Package and orchestrate services using Docker and Kubernetes (k8s).
- **Compute & Cloud**
  - Deploy applications across serverless architectures, VPS, and cloud providers.
- **Cloud Platform Selection & Idle Policies**
  - Prefer providers with zero auto-pausing, or idle windows of at least 2 weeks to 3 months
    - ex: MongoDB Atlas at 3 months over Appwrite at 1 week.
    - but if no choices left, then consider options with idle windows of less than 2 weeks
- **Cold Start & Overage Safeguards**
  - Evaluate wake-up latency, permanent deletion thresholds, and hard spending caps to prevent surprise outages or bills.
- **Infrastructure as Code (IaC)**
  - Provision and manage infrastructure programmatically.

### `Migration`

#### Backup & Transitions

- **Easy Migration Plans**
  - Maintain straightforward backup and transition strategies across systems.
- **Schema Migrations**
  - Version-control database schema changes with automated forward and rollback scripts.

### `Lifecycle`

#### Release Management

- **CI/CD Pipelines**
  - Automate building, testing, and deploying code on every pull request and release.
- **Release & Branching Strategies**
  - Use semantic versioning and zero-downtime rollouts like blue/green or canary deployments.

## Operations

### `Observability`

#### Monitoring & Tracking

- **Logging & Event Tracking**
  - Record structured system logs and stream tracking events.
- **Metrics, Tracing & Health Checks**
  - Expose health endpoints, collect system metrics, and trace distributed requests.

### `Operations`

#### Background Processing & Incident Management

- **Scheduled Jobs & Automations**
  - Execute background tasks using cron jobs, schedulers, and workflow automations.
- **Incident Response & Disaster Recovery**
  - Maintain operational runbooks and test backups against RTO/RPO recovery targets.

### `Support`

#### Internal Tooling & Escalation

- **Admin & Debugging Tools**
  - Provide internal dashboards and audited user impersonation for troubleshooting.
- **Escalation Workflows**
  - Define on-call rotations and clear triage paths for customer-reported bugs.

### `Documentation`

#### API & Code Docs

- **Technical Documentation**
  - Generate and maintain codebase and API references using JSDoc and Swagger.
