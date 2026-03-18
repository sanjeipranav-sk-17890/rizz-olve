# Trident DI Architecture — Module-Aware Dependency Injection

A lightweight DI extension layer built on top of `Microsoft.Extensions.DependencyInjection` that provides **module-level isolation** within a **single container**. Designed for Trident — a monolithic desktop application where 8+ modules (Mail, Chat, Calendar, Drive, Notes, Tasks, Desk, Streams) are composed into one process.

> **Target:** .NET 10 · **Status:** Draft · **Author:** Trident Infrastructure Team

---

## The Problem

Trident's legacy architecture suffered from **20+ separate DI containers**, each calling `BuildServiceProvider()` independently. This caused:

- **Singleton Illusion** — `AddSingleton` produced one instance *per container*, not per application. Five containers = five "singletons" that don't share state.
- **Static Singleton Workarounds** — Developers bypassed DI with `Provider.Instance` statics, creating untestable, tightly coupled code.
- **WinCommon Bloat** — A shared library became a junk drawer where every module dumped code, creating transitive dependency chains and build-time bloat.

Moving to a **single container** solved these problems, but introduced new ones — standard `Microsoft.Extensions.DependencyInjection` uses a flat service collection where the **last registration wins**:

| Problem | What Happens |
|---|---|
| **Silent Registration Override** | Two modules register `IMessageRenderer` — last one wins, no error, no warning. |
| **Lifetime Conflicts** | One module registers `IDBAdapter` as Scoped, another as Transient — last wins silently. |
| **Late Integration Collision** | Modules developed independently collide when composed together. |
| **No Shared Service Protection** | Any module can accidentally override app-wide `ILogger`. |
| **Keyed Registration Collision** | Two modules use the same `[FromKeyedServices]` key — last wins. |

---

## The Solution: Module-Aware DI

Module-Aware DI wraps Microsoft's DI container (not replaces it) to provide **automatic module isolation** with **zero changes to library code**.

### Core Idea: Compound Keys

Every module registration is transparently wrapped with a compound key combining the **module name** and the library's **original key**:

```
Library calls:                     Stored in container as:
───────────────                    ──────────────────────
AddSingleton<IFoo, Bar>()          key = ("mail", null)
AddKeyedSingleton<IFoo>(Local)     key = ("mail", Local)

Same calls from Chat module:
AddSingleton<IFoo, Baz>()          key = ("chat", null)
AddKeyedSingleton<IFoo>(Local)     key = ("chat", Local)
```

Libraries never see compound keys — resolution is transparent through `ModuleServiceProvider`.

### Architecture Layers

```
HOST LAYER            → Composition root (App.xaml.cs). Only layer aware of modules.
LIBRARY LAYER         → Standard IServiceCollection APIs. Zero custom types.
INTERCEPTION LAYER    → ModuleServiceCollection converts to compound-keyed registrations.
MICROSOFT DI LAYER    → Standard container. Untouched.
RESOLUTION LAYER      → ModuleServiceProvider routes requests by module context.
```

---

## Quick Start

### 1. Compose Modules (Host Layer)

```csharp
var services = new ModuleServiceCollection();

// Shared services (no module context)
services.SetModule(null);
services.AddSingleton<ILogger, AppLogger>();
services.ProtectType<ILogger>();  // prevent module overrides

// Register modules — libraries use standard IServiceCollection
services.SetModule("mail");
services.AddMailServices();

services.SetModule("chat");
services.AddChatServices();

IServiceProvider rootProvider = services.Build();
```

### 2. Create Module Scopes

```csharp
var scopeFactory = rootProvider.GetRequiredService<IModuleScopeFactory>();

using var mailScope = scopeFactory.CreateScope("mail");
var renderer = mailScope.ServiceProvider.GetRequiredService<IMessageRenderer>();
// → MailMessageRenderer ✅ (never ChatMessageRenderer)
```

### 3. Library Code (Zero Changes Required)

```csharp
// Libraries use standard DI — they know nothing about modules
public static IServiceCollection AddMailServices(this IServiceCollection services)
{
    services.AddSingleton<IMessageRenderer, MailMessageRenderer>();
    services.AddKeyedSingleton<IStorage, LocalStorage>(StorageType.Local);
    services.AddScoped<IDBAdapter, SQLiteDBAdapter>();
    return services;
}

// Constructor injection works as usual — compound keys are transparent
public class MailBackupService
{
    public MailBackupService(
        [FromKeyedServices(StorageType.Local)] IStorage storage,  // → Mail's LocalStorage
        IMessageRenderer renderer,                                 // → Mail's MailMessageRenderer
        ILogger logger)                                            // → shared AppLogger
    { }
}
```

---

## Guardrails

| Guardrail | Behavior |
|---|---|
| **Protected Types** | `ProtectType<ILogger>()` — modules attempting to register throw at registration time. |
| **Lifetime Conflict Detection** | Same module registering `IFoo` as Scoped then Transient throws immediately. |
| **Module Name Finalization** | Reopening a previously used module name throws. |
| **Reserved Key Validation** | `Build()` rejects explicit keyed registrations using a module name as key. |

---

## Cross-Module Access

Cross-module dependencies are **explicit** — use `IModuleScopeFactory`:

```csharp
public class MailArchiveExporter
{
    private readonly IModuleScopeFactory _scopeFactory;

    public MailArchiveExporter(IModuleScopeFactory scopeFactory)
        => _scopeFactory = scopeFactory;

    public void Export()
    {
        using var mailScope = _scopeFactory.CreateScope("mail");
        var storage = mailScope.ServiceProvider
            .GetRequiredKeyedService<IStorage>(StorageType.Local);
        // Gets Mail's LocalStorage ✅
    }
}
```

---

## IEnumerable Aggregation

`IEnumerable<T>` automatically aggregates across **all modules × all original keys**:

```csharp
var allStorage = scope.ServiceProvider.GetServices<IStorage>();
// Returns ALL storage implementations from ALL modules
```

---

## Public API

```csharp
public interface IModuleServiceCollection : IServiceCollection
{
    void SetModule(string? moduleName);
    string? CurrentModule { get; }
    void ProtectType<T>();
    IServiceProvider Build();
}

public readonly struct ModuleServiceKey : IEquatable<ModuleServiceKey>
{
    public string ModuleName { get; }
    public object? OriginalKey { get; }
}

public interface IModuleScopeFactory
{
    IModuleScope CreateScope(string moduleName);
}

public interface IModuleScope : IDisposable
{
    string ModuleName { get; }
    IServiceProvider ServiceProvider { get; }
    IServiceScope CreateSubScope();
}
```

---

## Migration Path

| Phase | Description |
|---|---|
| **Phase 1** | Build infrastructure — `ModuleServiceKey`, `ModuleServiceCollection`, `ModuleServiceProvider`, scope infrastructure. |
| **Phase 2** | Validate with POC — 3 mock modules, keyed + non-keyed, open generics, `IOptions<T>`. |
| **Phase 3** | Migrate host — replace `ServiceCollection` with `ModuleServiceCollection`, add `SetModule()` calls. **Zero library changes.** |
| **Phase 4** | Validate in dev — full app testing, cross-module features, performance benchmarks. |
| **Phase 5** | Remove legacy DI — remove `ComponentsDIServiceProvider.Initialize()`, `IOC.Instance`, static accessors. |

---

## Known Limitations

| Limitation | Workaround |
|---|---|
| `IOptions<T>` / `Configure<T>` | Must be registered in shared context (`SetModule(null)`). |
| Singletons injecting `IServiceProvider` | Receive Microsoft's root provider (not module-aware). Use `IModuleScopeFactory`. |
| Microsoft's `TryAdd` | Doesn't detect compound-keyed duplicates. Use module-aware `TryAdd` extensions. |
| Scrutor decorators | May not find compound-keyed registrations. Module-aware decorator planned. |
| Open generics with struct keys | Needs verification — `ModuleServiceKey` struct may have edge cases. |

---

## Performance Targets

| Metric | Threshold |
|---|---|
| Resolution latency overhead | < 5% vs standard DI |
| Compound key creation + lookup | < 100 ns per resolution |
| Memory per module scope | < 1 KB |
| Startup (500 registrations) | < 100 ms |
| `IEnumerable` aggregation (10 modules × 3 keys) | < 1 ms |

---

## Golden Rules

1. **Register everywhere, build once.**
2. **Libraries expose `AddXxx()`. Only the host calls `Build()`.**
3. **Singleton = app-wide. Scoped = per-operation. Transient = per-call.**
4. **Use scopes for isolation. Never build a second container.**
5. **Constructor injection, not `Provider.Instance.GetService<T>()`.**
6. **Enable `ValidateScopes` and `ValidateOnBuild` in development.**
7. **When in doubt, ask. Do not invent a workaround.**

---

## Documentation

| Document | Description |
|---|---|
| [`docs/DI_ADR.md`](docs/DI_ADR.md) | Architecture Decision Record — the full story from legacy multi-container architecture to single container + scopes, patterns, migration guide, and team playbook. |
| [`docs/ModuleAwareDI_TechnicalSpec_Version2.md`](docs/ModuleAwareDI_TechnicalSpec_Version2.md) | Technical Specification — detailed component specs, compound key model, collision handling, edge cases, API surface, testing strategy, and risk mitigations. |

---

## License

Internal — Trident Infrastructure Team.
