# Testing (Frontend & Backend)

## Foundation

### `Requirements`

#### Quality Criteria & Targets

- **Coverage & Acceptance Standards**
  - Define minimum code coverage thresholds, acceptance criteria, and Definition of Done rules.

### `Architecture`

#### Test Strategy & Topology

- **Testing Pyramid & Boundaries**
  - Balance fast unit tests at the base with targeted integration and end-to-end (E2E) suites at the top.

### `Design`

#### Testing Patterns

- **Test Structure & Abstractions**
  - Enforce Arrange-Act-Assert (AAA) patterns for logic and Page Object Models (POM) for UI flows.

### `Structure`

#### Test Organization

- **Directory & Naming Conventions**
  - Standardize co-located unit tests (`*.test.ts`) and dedicated E2E/integration directories.

### `Configuration`

#### Isolated Test Environments

- **Test Config & Data Seeding**
  - Use dedicated `.env.test` variables, deterministic database seeds, and isolated mock servers.

### `Implementation`

#### Testing Frameworks & Tools

- **Frontend & Backend Runners**
  - Standardize runners and assertions using tools like Vitest, Jest, Testing Library, Supertest, and Playwright.

## Connectivity

### `Integration`

#### Service & Contract Verification

- **Integration & Contract Testing**
  - Verify database queries, third-party API mocks, and consumer-driven API contracts across services.

### `Compatibility`

#### Cross-Platform Verification

- **Cross-Browser & Device Testing**
  - Validate layouts and behavior across Chrome, Firefox, Safari, Brave, and mobile viewports.

### `Accessibility`

#### Inclusive Experience Checks

- **Usability & Accessibility (a11y) Testing**
  - Run automated WCAG audits (axe-core), keyboard-only navigation checks, and screen-reader tests.

### `Localization`

#### Multi-Locale Verification

- **i18n, RTL & Timezone Testing**
  - Verify translated text layouts, right-to-left (RTL) mirroring, and UTC/local timezone conversions.

## Protection

### `Security`

#### Vulnerability & Auth Testing

- **Security & Penetration Testing**
  - Test authentication bypasses, RBAC/ABAC permission boundaries, XSS/CSRF vectors, and rate limits.

### `Privacy`

#### Safe Test Data

- **Synthetic Data & PII Anonymization**
  - Generate fake test fixtures (Faker) and block real user PII from entering test databases or logs.

### `Governance`

#### Compliance & Dependency Audits

- **Automated Security & License Scans**
  - Enforce automated dependency vulnerability audits and compliance checks in the test pipeline.

## Runtime

### `Performance`

#### Speed & Resource Profiling

- **Performance & Benchmarks**
  - Measure API latency, database query speed, frontend Core Web Vitals, and runtime benchmarks.

### `Scalability`

#### High-Traffic & Concurrency Testing

- **Load, Stress & Spike Testing**
  - Simulate heavy concurrent traffic and prolonged soak periods using tools like k6 or Artillery.

### `Reliability`

#### Consistency & Fault Verification

- **System & Chaos Testing**
  - Validate ACID transaction integrity, idempotent retries, and system stability under partial failures.

### `Resilience`

#### Recovery & Fallback Testing

- **Failover & Degradation Testing**
  - Verify graceful UI fallbacks, circuit breakers, and backup flows when email, storage, or APIs go down.

## Quality

### `Testability`

#### Core Functional & E2E Suites

- **Unit & System Testing**
  - Test isolated functions, components, and full system workflows from end to end (E2E).
- **Functional, Regression & Smoke Suites**
  - Verify core features, prevent regressions on existing code, and run fast smoke checks on builds.
- **User Acceptance Testing (UAT)**
  - Validate real-world business scenarios with stakeholders in staging prior to production release.

### `Maintainability`

#### Suite Health & Speed

- **Flaky Test & Speed Management**
  - Quarantine non-deterministic flaky tests and enforce strict execution time budgets for CI suites.

### `Extensibility`

#### Reusable Test Utilities

- **Shared Fixtures & Custom Helpers**
  - Build reusable authentication helpers, factory builders, and custom assertions across repos.

### `Portability`

#### Consistent Execution Environments

- **Containerized Test Runners**
  - Run databases, queues, and browsers inside Docker/Testcontainers so local and CI runs match identically.

## Business

### `Productization`

#### Tenant & Plan Verification

- **Multi-Tenancy & Quota Testing**
  - Verify strict data isolation between tenants and enforce subscription tier feature/rate limits.

### `Cost`

#### CI/CD Execution Efficiency

- **Selective Test Runs**
  - Run affected-only tests on pull requests and reserve heavy load/E2E suites for release branches.

## Delivery

### `Deployment`

#### Post-Release Verification

- **Production Smoke & Canary Checks**
  - Run read-only synthetic smoke tests immediately after deployment to verify live health.

### `Migration`

#### Data & Schema Verification

- **Migration Up/Down Testing**
  - Test forward database migrations and rollback scripts against realistic data volumes before release.

### `Lifecycle`

#### Automated Quality Gates

- **Test Automation & CI Gates**
  - Automate test execution on every commit and block pull request merges if required checks fail.

## Operations

### `Observability`

#### Test Reporting & Diagnostics

- **Reports, Traces & Failure Artifacts**
  - Capture screenshots, video recordings, network traces, and coverage reports on every test failure.

### `Operations`

#### Scheduled Verification

- **Nightly Regressions & Synthetic Monitors**
  - Execute scheduled full-suite regression runs and continuous uptime probes in staging and production.

### `Support`

#### Defect Reproduction

- **Bug-to-Test Workflow**
  - Require a failing regression test reproducing every reported customer bug before merging a fix.

### `Documentation`

#### QA Guides & Test Plans

- **Testing Standards & Runbooks**
  - Document how to run local suites, write new tests, and execute manual UAT checklists.
