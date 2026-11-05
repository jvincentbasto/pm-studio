# Architectures

## Order

`LOCATION` → `COMPUTE TYPE` → `SERVICE MODEL` → `PROVIDERS`

## Architectural Styles

### `Core System Architecture Styles`

**Main:**

- Monolith - `Default Backend`
  - Decoupled/Modular - `Default Backend`
  - Distributed
- Microservices

**Frontend:**

- Frontend Monolith
- Component-Based
- SPA - `Default`
- MPA

### `Codebase Structure (Meso-Scale)`

- Layered (N-Tier) Architecture
  - Organizes application components into rigid, horizontal hierarchies (Presentation, Business Logic, Data Access).
- Hexagonal Architecture (Ports and Adapters)
  - Decouples core business logic from external systems by making the core interact strictly through abstract interfaces.
- Clean Architecture
  - Organizes code into concentric circular layers, enforcing a strict rule where code on the inside can never know about tools on the outside.
- Onion Architecture
  - Places the domain data models and core business rules at the absolute center, while external infrastructure lives on the outermost edge.
- Component-Based Architecture - `Default`
  - Decomposes a single system codebase into highly modular, cohesive, and reusable functional blocks.

### `UI Presentation Patterns (Micro-Scale)`

- Model-View-Controller (MVC) - `Default`
- Model-View-ViewModel (MVVM)
- Model-View-Presenter (MVP)

## Software Configuration & Lifecycle Management (SCLM)

### `Repository Topologies`

- Standard (Single Project Repo) - `Default`
- Monorepo
- Polyrepo / Multirepo

## Cloud

### `Level 1: Cloud Deployment Models (The Location Layer)`

**Hierarchy:**

- Public Cloud, Private Cloud, Hybrid Cloud, Multi-Cloud

**Options:**

- Public Cloud
- Private Cloud
- Hybrid Cloud
- Multi-Cloud
  - The deliberate use of cloud services from multiple distinct public cloud providers (e.g., AWS + Google Cloud).
- Distributed / Edge Cloud - `Default`
  - Infrastructure running physically closer to the user to reduce latency, outside centralized data centers.

### `Level 2: Compute-as-a-Service Models (The Slicing Layer)`

**Hierarchy:**
  
- Dedicated Server → Bare Metal → VPS → Shared Hosting → Serverless.

**Options:**

- Shared Hosting
- VPS (Virtual Private Server)
- Dedicated Server
- Bare Metal Cloud
- PaaS Compute - `Default - Backend`
- Serverless Compute
- Edge PaaS / Edge Functions - `Default - Frontend`

### `Level 3: Cloud Service Spectrum / XaaS (The Management Layer)`

**Hierarchy:** (Less Managed to Fully Managed)

- IaaS → CaaS → PaaS → FaaS → BaaS → SaaS

**Main Options:**

- IaaS (Infrastructure as a Service) - `Scale`
- CaaS (Containers as a Service) - `Scale`
- PaaS (Platform as a Service) - `Default`
- FaaS (Function as a Service / Serverless)
- BaaS (Backend as a Service)
  - Provides pre-built web/mobile backend services like authentication and databases via APIs (e.g., Firebase).
- SaaS (Software as a Service)
  - Delivers complete, end-user applications managed entirely by the vendor over a web browser.
- SECaaS (Security as a Service)
  - Cloud-delivered security services like firewalls, identity management, and threat monitoring.
- DaaS (Desktop as a Service)
  - Virtual cloud desktops streamed securely to users' physical devices anywhere.

**Others Options:**

- Database as a Service (DBaaS)
  - Managed relational or NoSQL engines where the provider handles provisioning, scaling, and patching.
- Storage as a Service (STaaS)
  - Scalable raw storage spaces accessible via APIs, covering object, block, or file storage types.
- Network as a Service (NaaS)
  - Virtual networks, VPNs, and routing managed by a cloud provider instead of physical hardware setups.
- Data as a Service (DaaS)
  - On-demand data streaming, aggregation, and analytics tools provided via centralized cloud APIs.

### `Level 4: Cloud Service Providers (CSP) (The Implementation Layer)`

**Hierarchy:**

- Hyperscalers (AWS/GCP), Specialized PaaS (Render/Vercel), Alt-IaaS (DigitalOcean).

#### `Cloud Service Providers (CSPs) by Archetype`

**Hyper-scalers (All-in-One: IaaS, PaaS, FaaS, SaaS):**

- Amazon Web Services (AWS) - `Default Scale`
  - The market leader, offering everything from raw VMs (EC2) to FaaS (Lambda).
- Microsoft Azure
  - Strong enterprise focus, deeply integrated with Windows ecosystems and hybrid setups.
- Google Cloud Platform (GCP)
  - Renowned for data analytics, machine learning, and pioneering Kubernetes.

**Developer Platforms & Edge PaaS:**

- Render (PaaS) - `Default Backend`
- Railway (PaaS)
- Heroku (PaaS)
- Vercel (Edge PaaS) - `Default Frontend`
- Netlify (Edge PaaS) - `Default Frontend`

**Alternative / Developer IaaS:**
  
- DigitalOcean - `Default`
- Linode
