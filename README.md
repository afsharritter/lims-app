# lims-app

A fullstack reference implementation of a material tracking system for R&D manufacturing environments.

## Intro

This is a stripped-down version of a system I built at a battery startup to track materials cradle-to-grave: raw inputs → processing intermediates → final electrodes. The real system had 20+ services across 8 domains. This repo covers the two most interesting backend services and a Next.js frontend, all packaged within an Nx-monorepo.

> The hardest requirement wasn't the tech. It was this: _"Today we're 3D printing electrodes. Tomorrow we might be 3D printing vegan chicken nuggets. Build something that doesn't need to be rebuilt every time an engineer gets a new idea."_

---

## What's in here

```
apps/
  web/                  Next.js frontend — material browser, procedure runner, genealogy view
  materials-service/    FastAPI + PostgreSQL — material lifecycle and lineage
  procedures-service/   NestJS + MongoDB — procedure templates and run tracking

libs/
  shared-types/         TypeScript types shared between web and procedures-service
  ui/                   shared React component library
```

The infra (K8s manifests, ArgoCD, K3s setup) lives in a separate repo: [lims-infra →](https://github.com/afsharritter/lims-infra)

---

## The two services and why they're different stacks

**materials-service** is FastAPI + PostgreSQL. Materials have hard relational constraints — a child material must reference a valid parent, status transitions need to be atomic, and genealogy queries need referential integrity to be trustworthy. Python also made sense here because the people consuming this data were scientists who occasionally needed to write their own queries.

**procedures-service** is NestJS + MongoDB. Procedures are documents by nature — every procedure type has a different shape, and that shape changes week to week. NestJS's module/provider system maps cleanly onto the domain, and TypeScript's type system is worth having when you're modeling something as inherently complex as a versioned schema registry.

The Kafka event bus between them is language-agnostic, which is kind of the point. Services communicate through event contracts, not through knowledge of each other's implementation.

---

## The two problems worth understanding

### 1. Versioned procedure templates

Scientists define procedures as typed forms: fields with names, types, units, validation rules. But R&D teams change their procedures constantly — adding fields, changing units, renaming things. The naive solution (mutate the schema in place) means old data becomes uninterpretable. The other naive solution (schemaless MongoDB documents) means you can't validate or interpret anything.

The approach here: templates are versioned. Updating a procedure creates a new version document; the old one is never touched. Each procedure run permanently references the exact template version that was active when the run was created.

```
slurry-mixing v1: [mixing_speed, duration, solvent]
slurry-mixing v2: [mixing_speed, duration, solvent, temperature, viscosity]  ← scientist added fields

Run from January → template_version_id: v1  ← always interpretable against v1
Run from March   → template_version_id: v2  ← uses the newer schema
```

Data collected six months ago with a 3-field template is still fully readable. No migrations, no backfills.

### 2. Material UUID coordination across services

When a procedure run produces a new material, both services need to agree on that material's identity without a synchronous call between them. The pattern used here mirrors what happens in the physical world:

```
1. Register the output material first → get a UUID back       (label the jar)
2. Start the procedure run with that UUID as output_material_id (fill the jar)
3. Complete the run → publishes procedure.completed to Kafka
4. materials-service consumes the event → transitions material PENDING → COMPLETED
```

The material starts in `PENDING` status — it exists as a record but hasn't been produced yet. The Kafka event is what closes the loop. This keeps the services decoupled while maintaining a consistent view of the world.

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│  Browser                                                            │
│    Next.js (web)                                                    |
|                                                                     │
│      ↕ REST                                ↕ REST                   │
└─────────────────────────────────────────────────────────────────────┘
         │                                      │
         ▼                                      ▼
┌─────────────────────┐             ┌──────────────────────────┐
│  materials-service  │             │  procedures-service      │
│  FastAPI + Postgres │             │  NestJS + MongoDB        │
│                     │             │                          │
│  - material CRUD    │             │  - template versioning   │
│  - genealogy tree   │             │  - procedure runs        │
│  - status machine   │             │  - form validation       │
└────────┬────────────┘             └──────────┬───────────────┘
         │                                     │
         │            ┌──────────┐             │
         └────────────►  Kafka   ◄─────────────┘
          consumes    └──────────┘   publishes
          procedure.completed        procedure.completed
```

Deployment lives in [lims-infra](https://github.com/YOUR_USERNAME/lims-infra): K3s cluster, ArgoCD watching the manifest repo, one `kubectl apply` to bootstrap. App repo CI builds and pushes images; infra repo controls what version is actually running.

---

## Running locally

Prerequisites: Node 20+, Python 3.12+, Docker

```bash
# Install dependencies
npm install

# Start infrastructure (Kafka, Postgres, MongoDB)
docker compose up -d

# Run everything
npx nx run-many --target=serve --all

# Or individual apps:
npx nx serve web                  # http://localhost:3000
npx nx serve materials-service    # http://localhost:8000  (+ /docs for OpenAPI)
npx nx serve procedures-service   # http://localhost:3001
```

### End-to-end walkthrough

```bash
BASE_MAT=http://localhost:8000/api/v1
BASE_PROC=http://localhost:3001/api/v1

# 1. Define a procedure template
curl -X POST $BASE_PROC/templates -H "Content-Type: application/json" -d '{
  "procedureId": "slurry-mixing",
  "name": "Slurry Mixing",
  "fields": [
    { "name": "mixing_speed", "label": "Mixing Speed", "fieldType": "number", "required": true, "units": "RPM" },
    { "name": "duration",     "label": "Duration",     "fieldType": "number", "required": true, "units": "min" },
    { "name": "solvent",      "label": "Solvent",      "fieldType": "select", "required": true, "options": ["NMP", "water"] }
  ]
}'

# 2. Register a raw material (the input)
curl -X POST $BASE_MAT/materials -H "Content-Type: application/json" -d '{
  "name": "Graphite Batch 2024-001",
  "material_type": "raw_material",
  "metadata": { "vendor": "Sigma Aldrich", "lot": "SG-001", "mass_g": 500 }
}'
# save returned id → RAW_ID

# 3. Label the jar — register the output material before the run starts
curl -X POST $BASE_MAT/materials -H "Content-Type: application/json" -d '{
  "name": "Graphite Slurry 2024-001",
  "material_type": "slurry",
  "status": "pending",
  "parent_id": "<RAW_ID>"
}'
# save returned id → SLURRY_ID

# 4. Fill the jar — start the procedure run with the output UUID locked in
curl -X POST $BASE_PROC/runs -H "Content-Type: application/json" -d '{
  "procedureId": "slurry-mixing",
  "inputMaterialIds": ["<RAW_ID>"],
  "outputMaterialId": "<SLURRY_ID>",
  "data": { "mixing_speed": 500, "duration": 30, "solvent": "NMP" },
  "operator": "eng-001"
}'
# save returned id → RUN_ID

# 5. Complete the run
# procedures-service publishes procedure.completed → Kafka
# materials-service consumes it → transitions SLURRY_ID from PENDING → COMPLETED
curl -X POST $BASE_PROC/runs/<RUN_ID>/complete -H "Content-Type: application/json" -d '{
  "notes": "nominal run, no anomalies"
}'

# 6. View the full genealogy from the raw material
curl $BASE_MAT/materials/<RAW_ID>/genealogy
```

---

## Tests

```bash
npx nx test materials-service   # pytest
npx nx test procedures-service  # jest
npx nx test web                 # vitest
```

---

## What's intentionally missing

This is a portfolio reference, not the production system. Things that exist in the real version but aren't here:

- **Auth** — production used OAuth2 with per-service RBAC
- **Equipment integrations** — OPC UA + PLC integrations feeding real-time data from manufacturing tools into a dedicated equipment-service
- **Metrology and QC domains** — separate services for measurement data and quality outcomes
- **TimescaleDB** — time-series storage for equipment telemetry, separate from the operational Postgres
- **Neo4j** — the real genealogy graph used Neo4j for complex multi-hop lineage queries across 10+ processing steps
- **Observability** — Prometheus + Grafana, structured logging, distributed tracing
- **CI/CD** — GitHub Actions building images and updating image tags in lims-infra on merge to main

---

## Stack

|                    | Technology      |                                                                              |
| ------------------ | --------------- | ---------------------------------------------------------------------------- |
| Frontend           | Next.js + React |                                                                              |
| Procedures backend | NestJS          | TypeScript-native, module system maps well to DDD                            |
| Materials backend  | FastAPI         | Async Python, Pydantic, auto OpenAPI — right fit for a data-adjacent service |
| Relational DB      | PostgreSQL      | Genealogy graph needs referential integrity                                  |
| Document DB        | MongoDB         | Procedure templates are documents; schema needs to flex                      |
| Messaging          | Kafka           | Durable async decoupling; procedure.completed survives service restarts      |
| Monorepo tooling   | Nx              | Polyglot task orchestration, affected builds, shared libs                    |
| Infra              | K3s + ArgoCD    | See [lims-infra](https://github.com/YOUR_USERNAME/lims-infra)                |
