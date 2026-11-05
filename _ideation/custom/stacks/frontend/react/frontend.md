# Frontend

## Foundation

### `Requirements`

#### Scope & Targets

- **Browser & Device Support**
  - Define target desktop/mobile browsers, viewport breakpoints, and SEO requirements.

### `Architecture`

#### Rendering & Routing

- **Rendering Strategies**
  - Combine Server-Side Rendering (SSR) and Client-Side Rendering (CSR) based on page needs.
- **Routing Architecture**
  - Manage client-side navigation, nested routes, and protected route guards.

### `Design`

#### UI/UX & Code Standards

- **Patterns & Conventions**
  - Enforce component patterns, coding conventions, and strict TypeScript safety.
- **UI/UX & Styling**
  - Build bare/minimal layouts before polished UI/UX layouts and components, then optional animations.

### `Structure`

#### Codebase & State Organization

- **Folder & Component Structure**
  - Organize code using feature-based.
- **State Management**
  - Manage global client state with Redux Toolkit and server cache state with TanStack Query.

### `Configuration`

#### Environments & Build Settings

- **Environment & Build Config**
  - Manage public environment variables, build targets, and feature flags across environments.

### `Implementation`

#### Data Grids & Querying

- **Server-Side Data Operations**
  - Implement server-side search, filtering, sorting, pagination, infinite scrolling, and polling.
- **Client-Side Data Operations**
  - Handle client-side search, filtering, sorting, and pagination on fetched frontend state.

#### Rich UI Components & Libraries

- **Data Visualization & Charts**
  - Render charts using:
    - Chart.js, ApexCharts
    - Recharts, shadcn/ui Charts
    - D3, visx
    - nivo, Tremor
    - AG Charts, Highcharts
- **Rich Text Editors**
  - Implement rich text editing:
    - via @tiptap/react, @lexical/react,
    - slate-react, react-quill-new,
    - @tinymce/tinymce-react, or jodit-react.

#### Client Export Tools

- **Supported Export Formats**
  - Generate client-side exports for PDF, Excel, JSON, and Docs.
- **PDF & Excel Libraries**
  - Utilize @react-pdf/renderer or react-pdf for PDFs and xlsx for Excel spreadsheets.

## Connectivity

### `Integration`

#### API & Real-Time Clients

- **HTTP & Real-Time Fetching**
  - Connect to backend REST/GraphQL APIs, WebSockets, and Server-Sent Events (SSE).

### `Compatibility`

#### Cross-Browser & Offline Support

- **Responsive & Cross-Browser**
  - Ensure consistent rendering across Chrome, Firefox, Safari, Brave, and mobile viewports.
- **Offline & PWA Support**
  - Cache static assets and handle offline states using service workers.

### `Accessibility`

#### Inclusive UI (a11y)

- **WCAG & Keyboard Navigation**
  - Enforce semantic HTML, ARIA attributes, screen-reader labels, and full keyboard navigation.

### `Localization`

#### Internationalization (i18n)

- **Translations & Formatting**
  - Support multi-language strings, RTL layouts, and locale-aware dates, numbers, and currencies.

## Protection

### `Security`

#### Client-Side Defense

- **Access Restrictions & Route Guards**
  - Enforce role-based UI visibility, route protection, and client-side limitations.
- **XSS, CSRF & Token Safety**
  - Sanitize rich-text HTML inputs, enforce Content Security Policy (CSP), and store auth tokens securely.

### `Privacy`

#### User Consent & Data

- **Cookie Consent & Tracking Opt-Out**
  - Manage user privacy preferences, GDPR/CCPA consent banners, and PII redaction in client logs.

### `Governance`

#### Compliance & Standards

- **Content & License Governance**
  - Enforce user-generated content moderation rules and open-source dependency license checks.

## Runtime

### `Performance`

#### Speed & Caching

- **Caching & Asset Optimization**
  - Optimize bundle size with code splitting, lazy loading, image compression, and query caching.
- **Core Web Vitals**
  - Monitor and optimize LCP, INP, and CLS metrics for fast user interactions.

### `Scalability`

#### Build & Multi-Env Growth

- **Scalable Builds & Environments**
  - Optimize build pipelines, module federation, and multi-environment deployments as the app grows.

### `Reliability`

#### Fault Containment

- **Error Boundaries & Fallbacks**
  - Isolate component crashes using React Error Boundaries and provide recovery fallback UIs.

### `Resilience`

#### Graceful Degradation

- **Loading & Offline Recovery**
  - Display skeleton loaders, retry failed network requests, and degrade gracefully during API outages.

## Quality

### `Testability`

#### Automated UI Testing

- **Unit, Component & E2E Tests**
  - Verify logic and user flows with Vitest/Jest, React Testing Library, and Playwright or Cypress.

### `Maintainability`

#### Code & Design Health

- **Linting & Component Catalogs**
  - Enforce ESLint/Prettier rules and document isolated UI components in Storybook.

### `Extensibility`

#### Theming & Customization

- **Design Tokens & Plugin Hooks**
  - Support theme customization, CSS variables, and extensible component slots.

### `Portability`

#### Decoupled Architecture

- **API Adapter Layers**
  - Isolate UI components from raw backend payloads using data mappers and clean interfaces.

## Business

### `Productization`

#### Plan-Based UI & Branding

- **Feature Gating & White-Labeling**
  - Dynamically show, hide, or lock UI features based on user subscription tiers and tenant branding.

### `Cost`

#### Bandwidth & Asset Budgets

- **Bundle & CDN Optimization**
  - Enforce JavaScript bundle size budgets and optimize media delivery to minimize CDN bandwidth costs.

## Delivery

### `Deployment`

#### Hosting & Edge Delivery

- **Static & SSR Hosting**
  - Deploy frontend builds to edge networks and CDNs such as Vercel, Netlify, or Cloudflare Pages.

### `Migration`

#### Client State & Route Transitions

- **URL Redirects & Storage Versioning**
  - Handle legacy route redirects and migrate localStorage/IndexedDB schemas safely across updates.

### `Lifecycle`

#### Release & Preview Workflows

- **CI/CD & Preview Environments**
  - Automate build checks and spin up isolated preview URLs for every pull request.

## Operations

### `Observability`

#### Client Monitoring

- **Error Tracking & Analytics**
  - Capture runtime browser exceptions via Sentry and track user journeys with product analytics.

### `Operations`

#### Client Version Control

- **Cache Invalidation & Force Updates**
  - Prompt users to refresh when critical new frontend versions deploy and bust stale asset caches.

### `Support`

#### User Troubleshooting

- **In-App Feedback & Debug Info**
  - Provide user bug-reporting widgets that attach app version, browser metadata, and session context.

### `Documentation`

#### UI & Developer Guides

- **Component & Style Documentation**
  - Maintain design system guidelines, component usage examples, and frontend onboarding docs.
