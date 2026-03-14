# A.R.C OS — Product Requirements Document (PRD)

## 1. Overview

**Product name:** A.R.C OS (Autonomous Race Control OS)

**Purpose:** A multi-agent, physics-grounded race engineering platform that converts telemetry into low-latency, legality-aware strategic decisions via closed-loop simulation, agentic debate, and an arbiter.

**Stakeholders:** Project owner, dev team (frontend, realtime, agents, physics), race engineers (users), advisors/mentors, recruiters.

**Target release (MVP):** Phase 1–4 baseline within 3 months (prototype ingest, dashboard, agent proposals, simulation loop).

---

## 2. Problem Statement

Race teams need fast, explainable, and legally compliant decisions under uncertainty (weather, safety car, tyre degradation). Manual decisioning is slow and inconsistent; naive ML/LLM approaches lack physical grounding. A.R.C OS provides automated proposals, simulation-evaluated outcomes, and an arbiter to pick best legal actions with confidence and rationale.

---

## 3. Goals and Success Metrics

- Decision latency: median <2s for a decision cycle (target). 
- Effectiveness: mean lap-time delta vs baseline heuristic > 0.2s (per simulated scenario).
- Constraint safety: constraint violation rate < 0.5% during simulation.
- Reliability: 99% successful planning cycles under nominal load.
- Explainability: every recommendation includes structured rationale and a confidence score.

---

## 4. Personas

- Pit Engineer: needs concise, high-confidence recommendations during live race.
- Data Engineer: integrates telemetry and validates schema.
- ML/Agent Developer: tunes agent orchestration and ranking.
- Project Maintainer: monitors system health and performance.

---

## 5. Scope

MVP (in scope):
- Telemetry ingestion (FastF1 replay + sample live stream).
- Realtime gateway (socket-based tick distribution).
- Agentic orchestrator (Aero/Tire/Dynamics/Strategy + Arbiter) with structured outputs.
- C++ physics kernel simulator (basic tyre and aero models) exposed via service bridge.
- Dashboard UI (Next.js) showing proposals, sim results, and arbiter decisions.
- Logging, metrics, and contract schemas (Pydantic/JSON Schema).

Out of scope (MVP):
- Full-scale hardware-in-the-loop integration.
- Production-grade horizontal scaling and multi-region deployment.
- Advanced optimizer (NSGA-II/Bayesian) beyond simple ranker.

---

## 6. User Stories

- As a Pit Engineer, I want succinct recommendations with confidence so I can decide quickly.
- As a Data Engineer, I want schema validation and sample replays so I can verify ingestion correctness.
- As an Agent Developer, I want reproducible simulation traces so I can debug agent proposals.

---

## 7. Functional Requirements

FR1 — Telemetry Ingestion: the system accepts historical replay files and a live telemetry stream, normalizes to the shared telemetry schema, and stores samples for replay.

FR2 — Realtime Gateway: publishes race-state ticks to subscribers with <200ms median publish latency.

FR3 — Agent Orchestrator: runs a bounded multi-agent cycle producing structured proposals (action, expected_delta, risk_estimate, confidence, rationale).

FR4 — Physics Evaluation: simulates candidate proposals and returns quantitative metrics (lap-time delta, tire_deg, legality flags).

FR5 — Arbiter: ranks simulated proposals and selects the top legal action; exposes reason and confidence.

FR6 — Dashboard: presents telemetry, proposals, sim results, and final recommendations; allows replay and manual override.

FR7 — Contracts: JSON Schemas and Pydantic models for all service boundaries.

---

## 8. Non-functional Requirements

NFR1 — Latency: full decision loop target <2s under prototype load.

NFR2 — Observability: traces, metrics, and logs must be emitted for every decision cycle.

NFR3 — Reproducibility: every proposal/simulation pair must be logged with deterministic seeds.

NFR4 — Security: access to the dashboard and APIs must be authenticated (MVP: basic auth or local dev token).

NFR5 — Portability: services should be containerized for local reproducible runs via Docker Compose.

---

## 9. Data and Schemas

Minimum telemetry fields (example): timestamp, car_id, pos_x, pos_y, speed, rpm, throttle, brake, steering, tyre_temps, tyre_wear, fuel.

Simulation result object: {proposal_id, lap_delta, tire_deg, legality: boolean, violation_reasons:[], runtime_ms}

Store canonical schemas in `shared-schemas` (Pydantic + JSON Schema) and automate validation at ingress.

---

## 10. Architecture Overview (high level)

- Ingest → Realtime Gateway → Agent Orchestrator → Physics Kernel → Arbiter → Dashboard
- Data flow: telemetry stored in MongoDB; transient state in Redis; events via Redis Pub/Sub or NATS.
- Services: Next.js UI, Node gateway, Python orchestrator, C++ physics service.

---

## 11. Security & Privacy

- Limit telemetry access to project team during development.
- Sanitize and avoid storing any PII.
- Use secrets for service credentials; in MVP local `.env` is acceptable.

---

## 12. Risks & Mitigations

- Risk: Simulation is too slow for target latency. Mitigation: use simplified surrogate models and batch sims; profile and optimize C++.
- Risk: Agents propose illegal actions. Mitigation: enforce constraint filtering and fast legality checks pre-simulation.
- Risk: Ingest schema drift. Mitigation: strict schema validation + schema-driven unit tests.

---

## 13. Roadmap & Milestones (short)

Week 1–2: Phase 1 — Contracts, schemas, PRD finalization.
Week 3–4: Phase 2 — Monorepo scaffold, basic ingest, Next.js shell.
Week 5–8: Phase 3 — Agent orchestrator prototype + simple physics bridge.
Week 9–12: Phase 4 — Dashboard polish, replay mode, and improved sim/arbiter.

---

## 14. Acceptance Criteria

- End-to-end prototype run: ingest sample replay → agent proposals → sim → arbiter decision displayed in dashboard.
- Decision loop logs contain deterministic trace and result for each candidate.
- Basic metrics dashboard displays latency, success rate, and constraint violations.

---

## 15. Appendix / Next Steps

- Create `shared-schemas` directory and add Pydantic models.
- Add example replay and a minimal Docker Compose file to bring up the prototype locally.


*Document created by the dev team; iterate as implementation reveals new constraints.*
