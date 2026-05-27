# Claude Project Guide

## Work Rules

- Design doc in `docs/design/` before implementation. Test before marking Done.
- Consider parent/child task dependencies before implementing.

## Architecture

- Feature-based / domain-driven folder layout.

## Code Style — C# 14 / .NET 10

- **Hot loops** (`Tick`, `Update`, Network Receive): zero allocations. Use `Span<T>`, `ReadOnlySpan<T>`, `ObjectPool<T>`.
- Use C# 13 `params Span<T>` to avoid implicit array allocations.
- Align perf-critical structs to 64-byte cache lines.
- PascalCase methods/classes, camelCase locals, `_camelCase` private fields.
- Prefer Roslyn `IIncrementalGenerator` / Interceptors over runtime reflection.
- Use `ValueTask<T>` for frequently-synchronous async paths.
