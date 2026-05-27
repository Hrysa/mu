# MU — Server Architecture

Detailed design of the actor system, networking, and world simulation. See [solution-overview.md](solution-overview.md) for the high-level summary.

## Actor Framework

Orleans-inspired custom actor runtime, lives in `Mu.Server` only.

| Concept | Behavior |
|---|---|
| Concurrency | Turn-based — single-threaded per actor, message queue, no locks |
| Activation | On-demand when first message arrives |
| Deactivation | Idle timeout + graceful shutdown |
| Persistence | Read state on activate, write on deactivate + periodic snapshot |
| Placement | Placement strategy decides which node runs an actor |
| Routing | Actor address = (Type, ID) → resolved via discovery service |
| Communication | Async message passing between actors, direct TCP from clients |

## Actor Node

A process that hosts actors, exposes a port for inter-node TCP, and uses discovery service for clustering.

- Registers itself with Discovery Service on startup
- Discovers other nodes via Discovery Service
- Routes messages to local actors or forwards to remote nodes

## Discovery Service

```csharp
IDiscoveryService
├── RegisterNodeAsync(NodeInfo)
├── UnregisterNodeAsync(NodeId)
├── GetNodesAsync() → NodeInfo[]
└── SubscribeToChangesAsync(callback)
```

Impl: `RedisDiscoveryService` — Redis keys with TTL, pub/sub for change notifications.

## Actor Types

### Gate Actor (`GateActor`)

- **Owns**: Client TCP connection
- **Responsibilities**: Auth/handshake, request routing, response forwarding
- **Routing**: World ops → WorldActor, non-world ops → PlayerActor
- **Lifecycle**: One per connected client, destroyed on disconnect

### Player Actor (`PlayerActor`)

- **Owns**: Per-player non-world state (session, inventory, stats, cooldowns)
- **Does NOT own**: World position, health, combat (those are ECS components in WorldActor)
- **Lifecycle**: Activated on login, deactivated on disconnect + idle timeout
- **Persistence**: Snapshot on deactivate + periodic checkpoint

### World Actor (`WorldActor`)

- **Owns**: ECS world state for one spatial region, BepuPhysics simulation
- **One per region**: Pre-created at startup, each covers a spatial chunk
- **Responsibilities**:
  - ECS tick loop (fixed timestep, e.g. 20 ticks/sec)
  - Process movement, combat, ability requests
  - Physics via BepuPhysics v2
  - Area-of-interest — only send entities in player's AoI
  - Player handoff on region boundary crossing
- **Receives from**: GateActor (direct, world ops only)
- **Persistence**: Snapshot on interval + on shutdown

## Message Flow

```
Client ──TCP──► GateActor ──► WorldActor (movement/combat)
                   │
                   └──► PlayerActor (inventory/session)
```

World ops bypass PlayerActor — Gate routes directly to the WorldActor responsible for the player's current region.

## Region Management

- Regions are pre-created at startup (fixed grid of WorldActors)
- Each WorldActor covers a spatial chunk (e.g. 256x256 units)
- Region handoff when player crosses boundary:
  1. Current WorldActor serializes player's ECS state
  2. Sends handoff message to adjacent WorldActor
  3. Adjacent WorldActor deserializes and activates player in its ECS
  4. GateActor's routing updated to point to new WorldActor

## Networking

- **Client protocol**: TCP, length-prefixed, opcode (2 bytes) + length (4 bytes) + payload
- **Inter-node protocol**: TCP between actor nodes for cross-node actor messaging
- **C2S messages**: Player input, actions, requests
- **S2C messages**: World state snapshots, entity deltas, events

### State Sync

- WorldActor sends periodic full snapshots to players in AoI (e.g. every 1-2 sec)
- Between snapshots, send entity deltas (spawn/despawn/component changes)
- Interest management: only send entities within player's AoI radius
- Client receives state and applies to its local ECS

### Message Reliability

- **Per-actor ordering**: Messages to a single actor are processed in FIFO order
- **Inter-node**: TCP provides ordering and reliability within a connection
- **At-most-once delivery**: Dropped messages on node failure — actor reactivation recovers via snapshot
- **No distributed transactions**: Actors communicate via fire-and-forget messages, no 2PC

## Fault Tolerance

- **Actor crash**: Runtime catches, restarts actor on same node (re-reads last snapshot)
- **Node failure**: Detected via discovery TTL expiry. Actors reactivated on surviving nodes via snapshot recovery
- **Graceful shutdown**: Node drains in-flight messages, persists all actor snapshots, unregisters from discovery, then exits
- **WorldActor crash**: Region becomes temporarily unavailable, players reconnect to same region after restart

## Configuration

Tick rate, region size, AoI radius, snapshot interval, idle timeout — all configurable via config file or environment variables. Loaded at node startup.

## Open Questions

- Cross-region AoI — how to query entities in neighboring WorldActors efficiently
- Snapshot storage backend (SQLite dev / Postgres prod?)
- Auth flow (simple token? OAuth?)
- Gateway/proxy layer for load balancing client connections
