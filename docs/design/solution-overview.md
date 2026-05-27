# MU — Solution Overview

MMO game server + headless game client in C# 14 / .NET 10. Successor to mm3.

## Key Decisions

| Decision | Choice |
|---|---|
| Game type | MMO, persistent world, seamless (spatial partitioning) |
| Scale | 10k+ concurrent players |
| Networking | TCP + custom binary protocol (opcode + length + payload) |
| Entity model | [Arch ECS](https://github.com/genaray/Arch) — archetype-based, SoA, zero-alloc |
| Server architecture | Distributed actor system (Orleans-inspired custom) |
| Concurrency | Turn-based per actor (single-threaded, message queue) |
| Physics | BepuPhysics v2 |
| Client role | First-class logic owner — engine is rendering/input only |

## Solution Structure

```
mu.sln
├── src/
│   ├── Mu.Core/       — Domain types, ECS framework, infra (DI, logging, config)
│   ├── Mu.Shared/     — Network protocol, message definitions, serialization
│   ├── Mu.Server/     — Actor system, actors, networking, world simulation, persistence
│   └── Mu.Client/     — Headless game logic, engine adapter interface
└── tests/
    ├── Mu.Core.Tests/
    ├── Mu.Shared.Tests/
    ├── Mu.Server.Tests/
    └── Mu.Client.Tests/
```

Dependencies: `Core ← Shared ← Server`, `Core ← Shared ← Client`

## Projects

**Mu.Core** — Domain types (Vector3, Quaternion, GameTime), game components, Arch ECS integration, infra (DI, logging, config, ObjectPool). No dependencies.

**Mu.Shared** — Message structs (C2S, S2C), Span-based binary serialization, protocol framing. Depends on Core.

**Mu.Server** — Actor system, Gate/Player/World actors, TCP listener, ECS tick loop, BepuPhysics, spatial partitioning, persistence (snapshot), Redis discovery. Depends on Core, Shared.

**Mu.Client** — All game logic, network layer, `IGameEngineAdapter` interface. Depends on Core, Shared.

## Server Architecture (summary)

Distributed actor nodes connected via Redis discovery. Each node hosts actors and exposes a port for inter-node TCP.

**Actors:**
- **Gate** — owns client TCP connection, auth, routes requests (world ops → WorldActor, else → PlayerActor)
- **Player** — per-player non-world state (session, inventory, stats)
- **World** — one per spatial region (pre-created), owns ECS + BepuPhysics, runs tick loop, handles region handoff

**Flow:** `Client → Gate → World` (movement/combat) or `Client → Gate → Player` (inventory/session)

**Persistence:** Read on activate, write on deactivate + periodic snapshot.

**Fault tolerance:** Actor crashes are isolated — runtime restarts the actor on same or different node. Node failure detected via discovery TTL, actors reactivated elsewhere.

See [server-architecture.md](server-architecture.md) for details.
