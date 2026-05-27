# Mu.Core — Implementation Tasks

Ordered by dependency. Each task = 1-3 files, specific types and methods. Test after each task.

Uses [Arch ECS](https://github.com/genaray/Arch) — no custom ECS implementation needed. See [ecs-design.md](../design/ecs-design.md) for details.

---

## T1: Vector3 and Quaternion

**Files:** `src/Mu.Core/Math/Vector3.cs`, `src/Mu.Core/Math/Quaternion.cs`

```csharp
[StructLayout(LayoutKind.Sequential)]
public struct Vector3 : IEquatable<Vector3>
{
    public float X, Y, Z;

    public static readonly Vector3 Zero;
    public static readonly Vector3 One;

    public Vector3(float x, float y, float z);
    public float Magnitude();
    public Vector3 Normalized();
    public static float Dot(Vector3 a, Vector3 b);
    public static Vector3 Cross(Vector3 a, Vector3 b);

    public static Vector3 operator +(Vector3 a, Vector3 b);
    public static Vector3 operator -(Vector3 a, Vector3 b);
    public static Vector3 operator *(Vector3 a, float scalar);
    public bool Equals(Vector3 other);
    // GetHashCode, ToString, operator ==, !=
}

[StructLayout(LayoutKind.Sequential)]
public struct Quaternion : IEquatable<Quaternion>
{
    public float X, Y, Z, W;

    public static readonly Quaternion Identity;

    public Quaternion(float x, float y, float z, float w);
    public static Quaternion FromAxisAngle(Vector3 axis, float radians);
    public static Quaternion operator *(Quaternion a, Quaternion b);
    public Vector3 Rotate(Vector3 v);
    public Quaternion Normalized();
    public bool Equals(Quaternion other);
    // GetHashCode, ToString, operator ==, !=
}
```

**Tests:** `tests/Mu.Core.Tests/Math/Vector3Tests.cs`, `QuaternionTests.cs`
- Arithmetic operators
- Magnitude, Normalize, Dot, Cross
- Quaternion rotation, multiplication, identity

---

## T2: GameTime

**Files:** `src/Mu.Core/GameTime.cs`

```csharp
public readonly struct GameTime
{
    public ulong Tick { get; }          // Current tick number
    public float DeltaTime { get; }     // Seconds per tick (fixed)

    public GameTime(ulong tick, float deltaTime);
}
```

**Tests:** `tests/Mu.Core.Tests/GameTimeTests.cs`
- Construction, properties

---

## T3: ObjectPool<T>

**Files:** `src/Mu.Core/Infra/ObjectPool.cs`

```csharp
public sealed class ObjectPool<T> where T : class
{
    private readonly Func<T> _factory;
    private readonly Action<T>? _reset;
    private readonly ConcurrentBag<T> _pool;

    public ObjectPool(Func<T> factory, Action<T>? reset = null, int initialSize = 0);
    public T Rent();
    public void Return(T item);
}
```

**Tests:** `tests/Mu.Core.Tests/Infra/ObjectPoolTests.cs`
- Rent returns instance
- Return reuses instance
- Reset is called on return

---

## T4: ILogger

**Files:** `src/Mu.Core/Infra/ILogger.cs`

```csharp
public interface ILogger
{
    void Log(LogLevel level, string message);
    void Log(LogLevel level, string message, Exception exception);
}

public enum LogLevel
{
    Debug, Info, Warning, Error, Critical
}

public static class LoggerExtensions
{
    public static void Debug(this ILogger logger, string message);
    public static void Info(this ILogger logger, string message);
    public static void Warning(this ILogger logger, string message);
    public static void Error(this ILogger logger, string message);
    public static void Error(this ILogger logger, string message, Exception ex);
    public static void Critical(this ILogger logger, string message);
}
```

**Tests:** `tests/Mu.Core.Tests/Infra/LoggerTests.cs`
- Extension methods call Log with correct level

---

## T5: Config

**Files:** `src/Mu.Core/Infra/Config.cs`

```csharp
public interface IConfigProvider
{
    string? Get(string key);
    T Get<T>(string key, T defaultValue);
}

public sealed class DictionaryConfigProvider : IConfigProvider
{
    public DictionaryConfigProvider(IReadOnlyDictionary<string, string> values);
    public string? Get(string key);
    public T Get<T>(string key, T defaultValue);
}
```

**Tests:** `tests/Mu.Core.Tests/Infra/ConfigTests.cs`
- Get existing key
- Get missing key returns default
- Type conversion (int, float, bool)

---

## T6: Add Arch ECS Package

**Files:** `src/Mu.Core/Mu.Core.csproj` (modify)

```bash
dotnet add src/Mu.Core/Mu.Core.csproj package Arch
```

Verify: `dotnet build` succeeds with Arch imported.

**No tests** — package integration verified by build.

---

## T7: Define ECS Components

**Files:** `src/Mu.Core/Ecs/Components.cs`

Initial game components — plain record structs:

```csharp
public record struct Position(float X, float Y, float Z);
public record struct Velocity(float Dx, float Dy, float Dz);
public record struct Rotation(float X, float Y, float Z, float W);
public record struct Health(int Current, int Max);
public record struct PlayerId(int Value);  // Links entity to player actor
public record struct MovementInput(float Dx, float Dy, float Dz);  // Pending client input
```

**Tests:** `tests/Mu.Core.Tests/Ecs/ComponentsTests.cs`
- Create Arch World, create entity with components, query and verify values
- Add/remove component, verify entity moves archetype

---

## T8: SystemBase

**Files:** `src/Mu.Core/Ecs/SystemBase.cs`

```csharp
public abstract class SystemBase
{
    public abstract void Update(World world, GameTime time);
}
```

**Tests:** `tests/Mu.Core.Tests/Ecs/SystemBaseTests.cs`
- Concrete system receives World and GameTime in Update

---

## T9: MovementSystem

**Files:** `src/Mu.Core/Ecs/Systems/MovementSystem.cs`

```csharp
public sealed class MovementSystem : SystemBase
{
    public override void Update(World world, GameTime time)
    {
        var query = new QueryDescription().WithAll<Position, Velocity>();
        world.Query(in query, (ref Position pos, ref Velocity vel) =>
        {
            pos.X += vel.Dx * time.DeltaTime;
            pos.Y += vel.Dy * time.DeltaTime;
            pos.Z += vel.Dz * time.DeltaTime;
        });
    }
}
```

**Tests:** `tests/Mu.Core.Tests/Ecs/Systems/MovementSystemTests.cs`
- Create entity with Position + Velocity, tick once, verify position changed
- Entity with only Position (no Velocity) is skipped
