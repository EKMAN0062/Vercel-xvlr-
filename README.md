XVLR Continuous Assurance & Treasury Daemon

Proprietary financial, commercial and computational assurance infrastructure.

Platform: app.xvlr.org

Version: 1.0.0 — Development

Overview

XVLR Continuous Assurance & Treasury Daemon is a persistent backend orchestration service designed to support the XVLR holding company ecosystem, comprising 99 commercial IP properties and one research and development property.

The daemon is designed to continuously evaluate technical functionality, financial evidence, commercial readiness and operational governance across independently managed business services.

Technology Stack

Technology	Responsibility
Idris 2	Dependent types, financial invariants and logical governance
TypeScript	Runtime execution, API connectivity and orchestration
Node.js	Background process runtime
Docker	Containerized execution
Vercel Daemons	Persistent cloud deployment
GitHub	Source control and version governance
GitHub Actions	Continuous integration
PostgreSQL	Planned persistent financial ledger
AWS	Planned supporting cloud infrastructure
HashiCorp	Planned infrastructure and secrets management

Core Objectives

* Continuous frontend and backend reconciliation.
* Financial evidence verification.
* Capital availability and allocation calculations.
* Commercial readiness assessment.
* Independent business property governance.
* Detection of incomplete or conflicting implementations.
* Financial reconciliation and auditability.
* Polyglot source code orchestration.
* Continuous infrastructure health monitoring.

Financial Governance

The daemon distinguishes between proposed, committed, received, verified, restricted, available and allocated capital.

Financial calculations use integer monetary units rather than floating-point arithmetic.

Funding commitments must not be represented as received capital. Restricted funds must not be represented as unrestricted operating capital.

Actual financial verification requires authenticated external evidence and reconciliation against authoritative financial records.

The initial architecture is read-only and does not independently authorize or execute financial transfers.

Repository Structure

xvlr-daemon/
├── .github/
│   └── workflows/
│       └── ci.yml
├── worker/
│   ├── Main.idr
│   ├── worker.ts
│   ├── policy.ts
│   ├── policy.test.ts
│   ├── Dockerfile
│   └── package.json
├── public/
│   └── index.html
├── .gitignore
├── vercel.json
└── README.md

Local Development

Requirements:

* Node.js
* npm
* Idris 2
* Docker
* Git
* Vercel CLI

Install dependencies:

cd worker
npm install

Run configured unit tests:

npm test

Build the daemon container:

docker build -t xvlr-assurance .

Complete the evidence gateway configuration before attempting live financial verification.

Vercel Deployment

Target configuration:

* Team: ekman0062
* Project: xvlr-daemon
* Daemon: xvlr-assurance
* Region: iad1
* Initial instances: 1
* Health endpoint: /health
* Internal health port: 1234

From the repository root, authenticate and link the project:

npx vercel login
npx vercel link --scope ekman0062

After successful local builds, integration tests and environment configuration:

npx vercel deploy --prod --scope ekman0062

Verify the daemon’s running status, instance health and logs through the Vercel project dashboard.

Security Requirements

* Never commit credentials or production environment values.
* Maintain least-privilege access controls.
* Use authenticated financial evidence providers.
* Reject stale, incomplete or unverifiable evidence.
* Maintain independent business authorization boundaries.
* Require explicit authorization for financial transfers.
* Preserve immutable or tamper-evident audit records.
* Isolate untrusted code compilation from production infrastructure.

Source Code Governance

This repository is an independent infrastructure component of XVLR.

It does not replace the canonical XVLR master source code. Integration into the master backend requires deliberate review, dependency validation, native compilation and successful integration testing.

Development Status

* [x]	Initial daemon architecture
* [x]	TypeScript financial validation
* [x]	Initial TypeScript unit tests
* [x]	Idris 2 financial logic source
* [x]	Docker configuration
* [x]	Vercel configuration
* [x]	GitHub Actions configuration
* [ ]	Verified Idris 2 compilation
* [ ]	Verified Docker build
* [ ]	PostgreSQL ledger integration
* [ ]	Live banking connectivity
* [ ]	Funding authority integration
* [ ]	Frontend reconciliation engine
* [ ]	Polyglot compiler orchestration
* [ ]	Production deployment
* [ ]	Operational daemon verification

Intellectual Property

Copyright © 2026 XVLR. All rights reserved.

This repository contains proprietary source code, architecture, computational methods and operational designs.

No permission is granted to reproduce, redistribute, sublicense or commercially exploit this software without express written authorization from the applicable rights holder.

Disclaimer

This software is under development. It does not constitute a licensed banking institution, payment processor, financial auditor or investment adviser.

Financial verification capabilities depend on authenticated data sources, implemented integrations and successful operational validation.

⸻

XVLR — Unified infrastructure. Independent businesses. Continuous assurance.
