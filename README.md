# A.R.C OS (Autonomous Race Control OS)

![Status](https://img.shields.io/badge/status-planning%20%2B%20foundation-orange)
![Domain](https://img.shields.io/badge/domain-Formula%201%20Race%20Engineering-red)
![Architecture](https://img.shields.io/badge/architecture-multi--agent%20%2B%20physics-blue)

A.R.C OS is a multi-agent, physics-grounded Formula 1 race engineering platform. It is designed to transform telemetry into low-latency, legality-aware race decisions through a closed-loop system of agent proposals, simulation, and arbitration.

## What Problem This Solves

Race strategy decisions are high-stakes and time-constrained. Purely manual workflows are slow and inconsistent, while black-box AI can be hard to trust.

A.R.C OS combines:

- Realtime telemetry ingestion.
- Structured multi-agent reasoning.
- C++ simulation for physics-grounded evaluation.
- Constraint-aware arbitration with rationale and confidence.

## Core Objective

The optimization target is:

$$
J = w_1 \cdot \text{LapTime} + w_2 \cdot \text{TireDeg} + w_3 \cdot \text{RiskPenalty}
$$

Subject to legality, thermal, and strategy constraints.

## Planned System Flow

1. Ingest telemetry from replay/live sources.
2. Build a race-state snapshot.
3. Generate candidate actions via specialized agents.
4. Evaluate candidates in the physics kernel.
5. Filter illegal/high-risk actions.
6. Arbitrate and publish the final recommendation.
7. Log all decisions for traceability and reproducibility.

## Target Architecture

- Web Command Center: Next.js + TypeScript.
- Realtime Gateway: Node.js + Fastify/Socket.IO.
- Agent Orchestrator: Python + FastAPI + LangGraph.
- Physics Kernel: C++20 service bridge.
- Data Layer: MongoDB (history) + Redis (live/cache).

## Current Repository State

This repository is currently documentation-first and in planning/foundation stage.

```text
A.R.C OS/
├── README.md
└── docs/
	├── implementation plan.md
	├── PRD.md
	└── sequece-diagrams.md
```

## Key Documents

- Product requirements: [docs/PRD.md](docs/PRD.md)
- Implementation roadmap: [docs/implementation plan.md](docs/implementation%20plan.md)
- Sequence diagrams: [docs/sequece-diagrams.md](docs/sequece-diagrams.md)

## Success Metrics (MVP Targets)

- Decision latency: median <2s per decision cycle.
- Reliability: >=99% successful planning cycles under nominal load.
- Safety: constraint violation rate <0.5% in simulation.
- Explainability: every recommendation includes confidence + rationale.

## Development Roadmap (Condensed)

1. Phase 1: contracts, schema definitions, acceptance criteria.
2. Phase 2: monorepo scaffold, CI, local dev foundation.
3. Phase 3: telemetry ingestion and realtime distribution.
4. Phase 4: command center UI baseline.
5. Phase 5+: orchestration, simulation depth, and optimization.

## Getting Started (Now)

At the moment, the best starting point is to align on architecture and contracts:

1. Review [docs/PRD.md](docs/PRD.md).
2. Review [docs/implementation plan.md](docs/implementation%20plan.md).
3. Create initial service folders and shared schemas from the PRD requirements.

## Near-Term Build Plan

Planned first implementation units:

- `shared-schemas`: telemetry/proposal/simulation contracts.
- `realtime`: ingest + socket gateway skeleton.
- `agents`: bounded debate and arbiter loop.
- `physics`: minimal C++ scoring kernel + service bridge.
- `web`: dashboard shell and recommendation panel.

## Guiding Principles

- Keep simulation physically grounded and measurable.
- Prefer strict contracts at service boundaries.
- Log every decision for reproducibility.
- Compare against simple baselines before claiming performance gains.

## License

No license file is set yet. Add one before public distribution.