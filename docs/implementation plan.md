# A.R.C OS Master Plan

## 1) Project Vision

**A.R.C OS (Autonomous Race Control OS)** is a flagship, deeply engineered Formula 1 race engineering platform that combines:

- Agentic AI (multi-agent reasoning and arbitration)
- Real-time telemetry analytics
- C++ physics simulation kernel
- Full-stack command center UI
- Hardware-in-the-loop readiness

Goal: build a thesis-grade and recruiter-grade capstone that demonstrates architecture depth, mathematics, systems engineering, and long-term execution discipline.

---

## 2) Strong Project Ideas (F1 + Web + AI + Agentic AI)

These are the top flagship-level options discussed:

1. **Autonomous Race Engineering OS (Selected)**
   - Multi-agent setup optimization + physics simulation + live strategy arbitration

2. **Safety Car & Incident Response Optimizer**
   - MDP/POMDP-style decisioning under stochastic events

3. **Driver-in-the-Loop Adaptive Engineer**
   - Personalized setup + coaching from wheel/pedal telemetry

4. **Aero-Suspension Co-Design Studio**
   - Multi-objective optimization under legality constraints

### Selected Direction

You chose: **Autonomous Race Engineering OS (Digital Twin + Multi-Agent Pit Wall)**

Why this is best:

- Best blend of full-stack + AI + C++ + optimization
- Strong internship and grad-school storytelling
- Can scale from dashboard MVP to cyber-physical AI platform

---

## 3) Core Problem Statement

Build a closed-loop race engineering system where specialized AI agents propose setup and strategy changes, run them through a physically grounded simulator, debate outcomes, and select the best legal action under latency constraints.

### Optimization Objective

Minimize:

\[
J = w_1 \cdot \text{LapTime} + w_2 \cdot \text{TireDeg} + w_3 \cdot \text{RiskPenalty}
\]

Subject to:

- FIA legality constraints
- Tire thermal limits
- Ride-height / bottom-out limits
- Strategy and pit-window constraints

### Tire Dynamics Core (Pacejka reference)

\[
F_y = D \sin\left(C \arctan\left(B\alpha - E\left(B\alpha - \arctan(B\alpha)\right)\right)\right)
\]

---

## 4) Recommended Tech Stack (Next.js-based)

### Why Next.js?

Yes, Next.js is a strong fit for this project:

- Great full-stack DX for dashboards and control-plane APIs
- Clean App Router structure for complex UI modules
- Works well with external Python and C++ services

### Stack Blueprint

1. **Frontend / Web Platform**
   - Next.js (App Router), React, TypeScript, Tailwind CSS, Recharts

2. **Realtime Layer**
   - Node.js (Fastify or Express), Socket.IO/WebSocket, Redis Pub/Sub

3. **Agentic Orchestration**
   - Python, FastAPI, LangGraph (or CrewAI), Pydantic

4. **Physics Kernel**
   - C++20, CMake, gRPC/HTTP service bridge
   - Optional WebAssembly later for browser replay/sandbox

5. **Data Layer**
   - MongoDB (historical telemetry, decisions, logs), Redis (live state/cache)

6. **Messaging**
   - NATS or RabbitMQ (optional but recommended for decoupling)

7. **Observability and Ops**
   - OpenTelemetry, Prometheus, Grafana, Loki

8. **Experiment Tracking**
   - MLflow or Weights & Biases

9. **CI/CD and Delivery**
   - Docker, Docker Compose, GitHub Actions

---

## 5) System Architecture (Logical)

1. Telemetry source (FastF1 replay/live stream)

2. Ingestion pipeline normalizes data and stores in MongoDB

3. Realtime gateway publishes state updates via sockets

4. Agent Orchestrator receives race state and starts debate cycle

5. Candidate setups/strategies are sent to C++ physics kernel

6. Kernel returns lap-time, degradation, risk, legality outcomes

7. Arbiter agent selects best action with confidence and rationale

8. Decision is streamed to Pit Wall UI and persisted

9. New telemetry closes the loop and triggers replan

---

## 6) End-to-End Workflow (Operational)

1. **Ingest**
   - Pull historical/live telemetry and weather/event streams

2. **State Build**
   - Build race-state snapshot (stint, tire health, traffic, track state)

3. **Agent Proposal**
   - Aero, Tire, Dynamics, Strategy agents propose deltas

4. **Debate and Critique**
   - Agents challenge each proposal with bounded rounds

5. **Physics Evaluation**
   - C++ kernel batch-simulates candidate actions

6. **Constraint Filtering**
   - Reject candidates violating legality/thermal/mechanical limits

7. **Arbiter Decision**
   - Select best expected-value legal action

8. **Broadcast to UI**
   - Push recommendation, confidence, and explanation to dashboard

9. **Execution Feedback**
   - Measure realized delta from incoming telemetry

10. **Continuous Replanning**

- Repeat every decision window or when chaos events occur

Chaos events supported:

- Sudden rain
- VSC/SC deployment
- Tire puncture risk spikes
- Strategy window collapse

---

## 7) 10-Phase Implementation Timeline (12 Months)

### Phase 1: Product Spec and Contracts (Weeks 1-2)

Implement:

- PRD and non-functional targets
- Service boundaries and sequence diagrams
- JSON schemas for telemetry, proposals, simulation I/O, final decisions
- Acceptance metrics and success criteria

Output:

- Versioned contracts and architecture baseline

---

### Phase 2: Monorepo and Dev Foundation (Weeks 3-4)

Implement:

- Monorepo layout (`web`, `realtime`, `agents`, `physics`, `shared-schemas`, `infra`)
- Lint/format/test standards for TS, Python, C++
- Docker Compose local environment
- GitHub Actions for build/lint/test checks

Output:

- Reproducible one-command local startup

---

### Phase 3: Data Ingestion and Telemetry Pipeline (Weeks 5-8)

Implement:

- FastF1 ingestion jobs and normalization
- MongoDB schema + indexes
- Redis live state channels
- Data quality checks (nulls/outliers/schema validation)

Output:

- Replay-ready historical + live-sim telemetry pipeline

---

### Phase 4: Next.js Command Center v1 (Weeks 9-12)

Implement:

- Dashboard shell, routing, design system tokens
- Telemetry panels, setup matrix, agent terminal UI
- Replay mode and socket-driven updates
- Accessibility and responsive behavior

Output:

- Production-style Pit Wall UI baseline

---

### Phase 5: Realtime Gateway and Event Bus (Weeks 13-16)

Implement:

- Fastify/Socket.IO gateway
- Redis pub/sub bridge
- Event taxonomy (telemetry tick, proposal, sim result, arbiter action, alert)
- Backpressure, reconnect, heartbeat logic

Output:

- Stable low-latency event distribution

---

### Phase 6: Agentic Orchestrator v1 (Weeks 17-22)

Implement:

- LangGraph flow: Aero → Tire → Dynamics → Strategy → Arbiter
- Structured outputs (confidence, rationale, risk)
- Bounded debate rounds and fallback policies
- Trace logging for every decision cycle

Output:

- Deterministic, machine-readable multi-agent decision loop

---

### Phase 7: C++ Physics Kernel Integration (Weeks 23-30)

Implement:

- Tire, aero, suspension core models in C++
- Constraint checks: legality/thermal/bottom-out
- Service bridge (gRPC/HTTP) from Python orchestrator
- Numerical validation tests and performance profiling

Output:

- Physics-evaluated candidate scoring at runtime

---

### Phase 8: Optimization and Arbiter Intelligence (Weeks 31-38)

Implement:

- Multi-objective optimizer (Bayesian optimization or NSGA-II)
- Pareto frontier generation and ranker
- Context-aware objective weighting (quali/race/wet modes)
- Explainable selection rationale in UI

Output:

- Optimized, explainable strategy selection

---

### Phase 9: Closed-Loop Live Ops + Chaos Engine (Weeks 39-46)

Implement:

- Full closed-loop run: ingest → debate → simulate → arbitrate → broadcast
- Chaos event simulator (rain/SC/puncture)
- Latency tuning to meet <2s replanning target
- Optional hardware-in-the-loop alpha feed from wheel/pedals

Output:

- Live autonomous pit-wall mode under uncertainty

---

### Phase 10: Validation, Deployment, Thesis Packaging (Weeks 47-52)

Implement:

- Baselines: heuristic, single-agent LLM, no-sim planner
- Ablation studies: remove tire model, arbiter, uncertainty module
- Quantitative reports: regret, lap delta, failure rate, latency, calibration
- Security and reliability hardening
- Final report, demo script, deployment playbook

Output:

- Publishable, defensible capstone + recruiter-ready demo

---

## 8) Metrics That Must Be Tracked

1. **Decision latency** (target <2 seconds)

2. **Lap-time delta vs baseline**

3. **Strategy regret vs oracle/offline best**

4. **Cycle reliability** (successful planning loops)

5. **Constraint violation rate**

6. **Confidence calibration quality**

7. **Thermal and degradation prediction error**

---

## 9) Skills You Build Through This Project

1. Full-stack system design and implementation

2. Realtime data engineering and event architecture

3. Agentic AI orchestration and structured reasoning

4. C++ performance and physics-based simulation

5. Optimization under constraints and uncertainty

6. MLOps, observability, and reproducibility

7. Research communication (ablations, baselines, technical writing)

---

## 10) Tools and Technologies (Complete List)

### Frontend

- Next.js
- React
- TypeScript
- Tailwind CSS
- Recharts

### Realtime/API

- Node.js
- Fastify or Express
- Socket.IO / WebSocket
- Redis

### AI/Agents

- Python
- FastAPI
- LangGraph (or CrewAI)
- Pydantic

### Physics/Performance

- C++20
- CMake
- GoogleTest
- gRPC (or HTTP bridge)
- Optional Emscripten (Wasm)

### Data & Analysis

- MongoDB
- FastF1
- Pandas
- NumPy

### DevOps/Observability

- Docker
- Docker Compose
- GitHub Actions
- OpenTelemetry
- Prometheus
- Grafana
- Loki
- MLflow or Weights & Biases

### Quality

- ESLint, Prettier
- Black, Ruff, Pytest
- Contract tests and load tests

---

## 11) Implementation Guardrails (Important)

1. Start with native C++ backend first; add Wasm only if browser simulation is needed.

2. Keep realtime streaming in dedicated service; do not overload Next.js server actions for high-frequency sockets.

3. Enforce strict schema validation at service boundaries.

4. Log every agent decision and simulation result for reproducibility.

5. Always compare against simple baselines to prove real performance gain.

---

## 12) Recommended Next Immediate Actions (This Week)

1. Finalize Phase 1 contracts and success metrics.

2. Create monorepo scaffold and CI checks.

3. Build telemetry schema and one sample replay ingestion job.

4. Split your current dashboard prototype into Next.js component boundaries.

5. Draft a 30-day milestone board (deliverables, owners, risks).

---

## 13) One-Line Capstone Pitch

**A.R.C OS is a multi-agent, physics-grounded autonomous Formula 1 race engineering platform that turns telemetry into low-latency, legality-aware strategic decisions through closed-loop simulation and arbitration.**
