# MU — ECS Design

Using [Arch](https://github.com/genaray/Arch) — a high-performance archetype-based ECS framework for .NET.

## Why Arch

- Archetype-based, SoA layout, 16KB chunks — aligns with our zero-alloc goals
- `QueryDescription` + delegate-based iteration — no LINQ, no boxing
- CommandBuffers for deferred structural changes (safe during iteration)
- Multithreaded queries (`World.ForEachParallel`)
- AOT-friendly, .NET 10 compatible
- Apache-2.0 license

## Usage Pattern

```csharp
// Components — plain record structs
public record struct Position(float X, float Y, float Z);
public record struct Velocity(float Dx, float Dy, float Dz);

// Create world and entities
using var world = World.Create();
var player = world.Create(new Position(0,0,0), new Velocity(1,0,0));

// Query and update
var query = new QueryDescription().WithAll<Position, Velocity>();
world.Query(in query, (ref Position pos, ref Velocity vel) =>
{
    pos.X += vel.Dx;
    pos.Y += vel.Dy;
    pos.Z += vel.Dz;
});
```

## Integration

- **Mu.Core**: Depends on `Arch` NuGet package. Provides domain-specific component structs and system base classes.
- **Mu.Server**: WorldActor owns an `Arch.World` instance, runs systems each tick.
- **Mu.Client**: Headless client owns an `Arch.World` for local prediction/state.

## Components We Define

Game-specific components (structs only, no behavior):

- `Position` — world position
- `Velocity` — movement direction + speed
- `Rotation` — orientation
- `Health` — current/max HP
- `PlayerId` — link to player actor
- `MovementInput` — pending input from client
- More TBD as gameplay develops

## Systems We Define

Systems = classes that query Arch world each tick:

- `MovementSystem` — apply velocity to position
- `PhysicsSystem` — BepuPhysics integration
- `AoiSystem` — area-of-interest updates
- More TBD

## Server Tick Loop

WorldActor runs a fixed timestep loop:

```csharp
while (running)
{
    var now = Stopwatch.GetTimestamp();
    while (accumulator >= tickDelta)
    {
        world.Tick(new GameTime(tick++, tickDelta));
        accumulator -= tickDelta;
    }
    await Task.Delay(1); // yield to message queue
}
```
