sequenceDiagram
    autonumber
    
    actor User as Race Engineer (Next.js UI)
    participant Gateway as Node.js Realtime Bus
    participant Arbiter as Python Agentic Orchestrator
    participant Agents as Sub-Agents (Aero/Tire)
    participant Physics as C++ Physics Kernel (gRPC)

    Note over Gateway,Physics: Track State: DRY | Lap 35/60
    
    %% Ingestion & Trigger
    Gateway->>Gateway: Ingest FastF1 Tick (Track Temp Drop, Moisture +80%)
    Gateway-->>User: WebSocket Stream: [ALERT: Rain Detected Sector 1]
    Gateway->>Arbiter: Publish Event: [Stochastic Trigger: Rain]
    
    activate Arbiter
    Arbiter->>Agents: Initiate Chaos Debate Loop
    activate Agents
    
    %% Agent Debate
    Agents->>Agents: Tire Agent: "Slicks will lose thermal threshold in 2 laps."
    Agents->>Agents: Aero Agent: "Propose +3 front wing for wet grip."
    Agents-->>Arbiter: Submit Candidate Setups [Stay Out vs. Box Inters]
    deactivate Agents
    
    %% Physics Validation
    Arbiter->>Physics: Request Simulation Batch (Current vs Inters Setup)
    activate Physics
    Note right of Physics: C++ calculates Pacejka grip & wet lap deltas
    Physics-->>Arbiter: Return Delta: Inters yield -4.2s/lap advantage
    deactivate Physics
    
    %% Arbitration & Execution
    Arbiter->>Arbiter: Objective J optimized. Action selected.
    Arbiter->>Gateway: Publish Decision: BOX L36 FOR INTERS
    deactivate Arbiter
    
    %% UI Update
    Gateway-->>User: WebSocket Stream: [COMMAND: BOX THIS LAP - CONFIDENCE 94%]
    Note over User,Gateway: UI Terminal logs full agent debate & C++ rationale