# Builds

## Architectural Design Options

### `Core System`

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

- Layered (N-Tier)
- Hexagonal
- Clean
- Onion
- Component-Based - `Default`

### `UI Presentation Patterns (Micro-Scale)`

- MVC - `Default`
- MVVM
- MVP

## Software Configuration & Lifecycle Management (SCLM)

### `Repository Topologies`

- Standard (Single Project Repo) - `Default`
- Monorepo
- Multirepo

## Cloud

### `Level 1: Cloud Depployment Models`

- Public Cloud
- Private Cloud
- Hybrid Cloud
- Multi-Cloud
- Distributed / Edge Cloud - `Default`

### `Level 2: Cloud-as-a-Service (CaaS)`

- Shared Hosting
- VPS (Virtual Private Server)
- Dedicated Server
- Bare Metal Cloud
- PaaS Compute - `Default - Backend`
- Serverless Compute
- Edge PaaS / Edge Functions - `Default - Frontend`

### `Level 3: X-as-a-Service (XaaS)`

**Main Options:**

- IaaS (Infrastructure as a Service) - `Scale`
- CaaS (Containers as a Service) - `Scale`
- PaaS (Platform as a Service) - `Default`
- FaaS (Function as a Service / Serverless)
- BaaS (Backend as a Service)
- SaaS (Software as a Service)
- SECaaS (Security as a Service)
- DaaS (Desktop as a Service)

**Others Options:**

- Database as a Service (DBaaS)
- Storage as a Service (STaaS)
- Network as a Service (NaaS)
- Data as a Service (DaaS)

### `Level 4: Cloud Service Providers (CSP)`

#### `Cloud Service Providers (CSPs) by Archetype`

**Hyper-scalers (All-in-One: IaaS, PaaS, FaaS, SaaS):**

- Amazon Web Services (AWS) - `Default Scale`
- Microsoft Azure
- Google Cloud Platform (GCP)

**Developer Platforms & Edge PaaS:**

- Render (PaaS) - `Default Backend`
- Railway (PaaS)
- Heroku (PaaS)
- Vercel (Edge PaaS) - `Default Frontend`
- Netlify (Edge PaaS) - `Default Frontend`

**Alternative / Developer IaaS:**
  
- DigitalOcean - `Default`
- Linode

## Frontend (FE)

### `FE-Option 1` - `Default`

- Architectural: SPA
- SCLM: Standard
- Cloud:
  - Vercel
  - Render

## Backend (BE)

### `BE-Option 1` - `Default`

- Architectural: Monolith
- SCLM: Standard
- Cloud:
  - Render
  - Vercel

### `BE-Option 2`

- Architectural: Monolith
- SCLM: Monorepo
- Cloud:
  - Render
  - Vercel

### `BE-Option 3`

All repos pulled into one build (auth, api, orders, etc)

- Architectural: Decoupled/Modular Monolith
- SCLM: Multirepo
- Cloud:
  - Render
  - Vercel

### `BE-Option 4`

All repos communicate over network (auth, api, etc)\
But requires constant synchronous server calls:

```sh
# sample

# default:
# user -> auth
# user -> api

# chaining (synchronouse server calls)
# user -> api (auth -> api)

```

- Architectural: Distributed Monolith
- SCLM: Multirepo
- Cloud:
  - Vercel (some), Render (some) - `Not Recommended`
  - Render (all) - `Not Recommended`
  - Vercel (all)

### `BE-Option 5`

Split features (auth, api, orders, etc)\
and communicates without waiting a response with each other

Uses message brokers like RabbitMQ or Kafka\
Which are true asynchronous architecture,\
Where a service drops off an event and moves on immediately

- Architectural: Microservices
- SCLM: Multirepo
- Cloud:
  - Vercel (some), Render (some) - `Not Recommended`
  - Render (all) - `Not Recommended`
  - Vercel (all)

### `BE-Option 6`

- Architectural: Microservices
- SCLM: Monorepo
- Cloud:
  - Vercel (some), Render (some) - `Not Recommended`
  - Render (all) - `Not Recommended`
  - Vercel (all)

## Fullstack (FS)

### `FS-Option 1`

- Architectural: Monolith
- SCLM: Monorepo
- Cloud:
  - Render
  - Vercel

### `FS-Option 2`

All repos pulled into one build (FE, BE, etc)

- Architectural: Decoupled/Modular Monolith
- SCLM: Multirepo
- Cloud:
  - Render
  - Vercel

### `FS-Option 3`

Split Deployments (FE, BE)

- Architectural: Decoupled Monolith
- SCLM: Monorepo
  - select by paths for deployment (FE,BE)
- Cloud:
  - Vercel (FE), Render (BE) - `Not Recommended`
  - Render (Both) - `Not Recommended`
  - Vercel (Both)

### `FS-Option 4`

FE, split BE features (auth, api, orders, etc)
and communicates without waiting a response with each other

- Architectural: Microservice
- SCLM: multirepo
- Cloud:
  - Vercel (FE), Render (BE) - `Not Recommended`
  - Render (Both) - `Not Recommended`
  - Vercel (Both)

### `FS-Option 5`

- Architectural: Microservice
- SCLM: monorepo
- Cloud:
  - Vercel (FE), Render (BE) - `Not Recommended`
  - Render (Both) - `Not Recommended`
  - Vercel (Both)
