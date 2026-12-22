# Project Nebula

**Pytret / Systems Design — Coordinated Discord Bot Ecosystem**

Modular TypeScript / Node.js foundation, PostgreSQL service-owned schemas, and Python FastAPI AI orchestrator implementing the **Project Nebula** architecture (18 named components and submodules).

## Architecture & Modules

| Domain | Components | Location |
| --- | --- | --- |
| **Experience** | Pulsar, Electron, Nebula, Current | `src/modules/{pulsar,electron,nebula,current}/` |
| **Coordination** | Cyclotron, Valency, Tetra | `src/modules/{cyclotron,valency}/`, `services/tetra/` |
| **State & Response** | Klystron, Singularity, Uranus, Baryon, Hadron, Phoenix, Anti-Matter | `src/modules/{klystron,singularity,uranus,baryon,hadron,phoenix,anti-matter}/` |
| **Administration** | Positron (`Prism`, `Omega`, `Quantum` submodules) | `src/modules/positron/` |

### Key Files

- `src/contracts/index.ts` — Shared versioned `EventEnvelope`, `CommandRequest`, `GuildSnapshot`, `ServiceOutcome`, and authorization helpers (bots never receive admin rights from bot messages alone).
- `src/modules/valency/index.ts` — In-process event bus with schema validation, publisher ACLs, `eventId` deduplication, and dead-letter queue (swappable for NATS JetStream).
- `src/modules/klystron/index.ts` — Guild-scoped audit store with secret/field redaction, pagination, and retention purge.
- `src/modules/cyclotron/index.ts` — Versioned configuration snapshots, outbox flush, and consumer checkpoints.
- `src/modules/singularity/index.ts` — Bounded-window burst detector with maintenance suppression and review confidence cutoffs.
- `src/modules/uranus/index.ts` — Approval-gated reversible containment preserving owner recovery channels.
- `src/modules/baryon/index.ts` — Redacted chronological incident timeline & report builder.
- `src/modules/hadron/index.ts` — Approved-scope spam cleanup with partial failure reporting.
- `src/modules/phoenix/index.ts` — Baseline diff, conflict detection, and safe restoration.
- `src/modules/anti-matter/index.ts` — Cross-server enforcement requiring guild opt-in, human reviewer, and supporting appeals/revocation (no AI-score-only global bans).
- `src/modules/positron/index.ts` — Server manager with `Prism` (non-destructive category moves), `Omega` (role hierarchy & protected-role guard), and `Quantum` (aggregated quiet-category insights).
- `src/modules/pulsar/index.ts` — Slash command registry, interaction deduplication, and permission-checked router.
- `src/modules/electron/index.ts` — Per-guild voice playback queue and access-controlled session actions.
- `src/modules/nebula/index.ts` — Member onboarding with opt-outs, duplicate join protection, and DM fallback.
- `src/modules/current/index.ts` — Approved integration release announcements deduplicated per channel.
- `services/tetra/main.py` — Isolated Python FastAPI AI orchestrator with secret redaction, budget caps, and advisory/untrusted output framing (zero Discord credentials).
- `db/migrations/001_initial_schema.sql` — PostgreSQL schema migration with service-owned schemas.
- `tests/nebula.test.ts` — End-to-end integration tests for contracts, security rules, and the incident lifecycle.

## Quick Start

```bash
cp .env.example .env
npm install
npm run build
npm test
npm start
```

### Local Infrastructure (Optional)

```bash
docker compose up -d
```

Starts PostgreSQL (with `001_initial_schema.sql`), Redis, NATS JetStream, and the `tetra` FastAPI service on port `8000`.

### Tetra AI Orchestrator (Python)

```bash
cd services/tetra
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```
