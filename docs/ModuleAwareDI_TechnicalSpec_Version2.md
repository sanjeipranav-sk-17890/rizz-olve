# Module-Aware DI — Technical Specification & PRD

**Author:** Trident Infrastructure Team
**Last updated:** 2026-03-18
**Status:** Draft
**Target:** .NET 10

---

## Table of Contents

- [1. Problem Statement](#1-problem-statement)
- [2. Goals and Non-Goals](#2-goals-and-non-goals)
- [3. User Stories](#3-user-stories)
- [4. Architecture Overview](#4-architecture-overview)
- [5. Component Specification](#5-component-specification)
- [6. Key Collision Handling](#6-key-collision-handling)
- [7. Edge Cases and Boundaries](#7-edge-cases-and-boundaries)
- [8. What This Does NOT Solve](#8-what-this-does-not-solve)
- [9. API Surface](#9-api-surface)
- [10. Migration Path](#10-migration-path)
- [11. Testing Strategy](#11-testing-strategy)
- [12. Risks and Mitigations](#12-risks-and-mitigations)
- [13. Success Criteria](#13-success-criteria)

---

# 1. Problem Statement

Trident is a monolithic desktop application where 8+ modules (Mail, Chat, Calendar, Drive, Notes, Tasks, Desk, Streams) are composed into a single process. The current DI architecture has three fundamental problems that standard `Microsoft.Extensions.DependencyInjection` does not solve:

### Problem 1: Silent Registration Override

```csharp
// Mail registers IMessageRenderer
services.AddSingleton<IMessageRenderer, MailMessageRenderer>();

// Chat also registers IMessageRenderer
services.AddSingleton<IMessageRenderer, ChatMessageRenderer>();

// Result: ChatMessageRenderer wins (last registration).
// Mail silently receives ChatMessageRenderer.
// No error. No warning. Bug surfaces at runtime.
```

Standard `ServiceCollection` is a flat list. Last registration wins for single-service resolution. There is no mechanism to detect or prevent accidental overrides across modules.

### Problem 2: Lifetime Conflicts

```csharp
// Mail registers IDBAdapter as Scoped (per-operation isolation)
services.AddScoped<IDBAdapter, SQLiteDBAdapter>();

// Chat registers IDBAdapter as Transient (stateless, per-call)
services.AddTransient<IDBAdapter, SQLiteDBAdapter>();

// Result: Transient wins (last registration).
// Mail's assumption of per-scope sharing is violated.
// Stale state bugs. Disposed objects reused. Silent corruption.
```

No mechanism to detect when two modules register the same interface with incompatible lifetimes.

### Problem 3: Late Integration Collision

```
Month 1: Mail registers IMessageRenderer → MailMessageRenderer. Works fine.
Month 6: Chat team builds standalone Chat app. Registers IMessageRenderer → ChatMessageRenderer. Works fine.
Month 9: Product decision: integrate Chat into Trident.

services.AddMailServices();   // IMessageRenderer → MailMessageRenderer
services.AddChatServices();   // IMessageRenderer → ChatMessageRenderer  💥

Collision. Someone must refactor. Keyed services, interface renaming, or adapters.
Blast radius: every constructor injecting IMessageRenderer in both codebases.
```

Neither team did anything wrong. The collision is emergent. Standard DI has no mechanism to handle it without manual refactoring.

### Problem 4: No Shared Service Protection

```csharp
// Host registers app-wide logger
services.AddSingleton<ILogger, AppLogger>();

// Any module can override it — no protection
services.AddSingleton<ILogger, NotesLogger>();  // Notes team does this

// Every module now gets NotesLogger. Including Mail, Chat, Drive.
// No error. Silent corruption.
```

### Problem 5: Library Keyed Registrations Collide Across Modules

```csharp
// Mail's extension method
public static IServiceCollection AddMailServices(this IServiceCollection services)
{
    services.AddKeyedSingleton<IStorage, LocalStorage>(StorageType.Local);
    return services;
}

// Chat's extension method — same key, different implementation
public static IServiceCollection AddChatServices(this IServiceCollection services)
{
    services.AddKeyedSingleton<IStorage, ChatLocalStorage>(StorageType.Local);
    return services;
}

// Result: Both use key StorageType.Local. Last registration wins.
// Mail silently receives ChatLocalStorage.
```

When two libraries independently choose the same service key (because the key makes domain sense in both contexts), standard DI has no mechanism to isolate them.

### What We Need

A system that:
- Lets libraries use **standard DI APIs** (`AddSingleton`, `AddScoped`, `AddTransient`, `AddKeyedSingleton`)
- **Auto-isolates** module registrations so they never collide, including keyed registrations
- **Protects** shared services from module overrides
- **Detects** lifetime conflicts at registration time
- Preserves **cross-module `IEnumerable<T>` aggregation**
- Preserves **library-defined keys** within module boundaries
- Requires **zero changes** to library code or consumer constructors
- Keeps **one container** (not N containers)

---

# 2. Goals and Non-Goals

## Goals

| # | Goal | Success Metric |
|---|---|---|
| G1 | Libraries use standard `AddSingleton`/`AddScoped`/`AddTransient`/`AddKeyedSingleton` without modification | Zero library code changes required for adoption |
| G2 | Two modules registering the same interface never collide (keyed or non-keyed) | No `InvalidOperationException` from overrides, no silent last-wins behavior |
| G3 | Shared services (ILogger, IAppConfig) are protected from module overrides | `ProtectType<T>()` throws at registration time if a module attempts override |
| G4 | Lifetime conflicts within the same module are caught at registration time | Registering IFoo as Scoped then Transient within same module throws |
| G5 | `IEnumerable<T>` aggregates across all modules automatically | `IEnumerable<INotificationHandler>` returns handlers from all modules without manual wiring |
| G6 | Standard constructor injection works without `[FromKeyedServices]` in library code | Library constructors use `IMessageRenderer`, not `[FromKeyedServices("mail")] IMessageRenderer` |
| G7 | Library-defined `[FromKeyedServices]` works correctly within module scope | `[FromKeyedServices(StorageType.Local)]` resolves to the correct module's registration |
| G8 | Sub-scopes created within a module inherit module context | Mail's internal `CreateScope()` produces scopes that still resolve "mail"-keyed services |
| G9 | Cross-module resolution is explicit and visible | Only integration-layer code uses module-aware keyed resolution. This is intentional. |
| G10 | External team code (Sheet, third-party) works without changes | External team calls `AddSingleton` or `AddKeyedSingleton` through standard `IServiceCollection`. Auto-keyed transparently. |

## Non-Goals

| # | Non-Goal | Reason |
|---|---|---|
| NG1 | Fault isolation (one module breaks, others survive) | This is a Hybrid DI advantage. Module-aware scopes don't change the fact that one container means one `BuildServiceProvider()` validation pass. A broken registration still crashes the app. |
| NG2 | Runtime module loading/unloading | Loading a new module at runtime would require rebuilding the container. This system is for compile-time composition. |
| NG3 | Replacing Microsoft's DI container | We wrap it. We don't replace it. All standard DI behaviors (open generics, standard scoping, keyed services) are delegated to Microsoft's implementation. |
| NG4 | Automatic cross-module constructor injection | Cross-module dependencies require explicit keyed resolution. We do not auto-resolve across modules for non-keyed injection. This is intentional — crossing boundaries should be visible. |
| NG5 | Backward compatibility with old multi-container architecture | Modules that still call `BuildServiceProvider()` internally must be migrated. This system does not support N containers. |

---

# 3. User Stories

### US1: Library Developer (Mail Team)

> As a Mail library developer, I want to register my services using standard `AddSingleton`/`AddScoped` and `AddKeyedSingleton` without knowing about module boundaries, so that my code works in both standalone Mail app and inside Trident without changes.

**Acceptance Criteria:**
- Mail's `AddMailServices()` uses standard `IServiceCollection` methods including keyed registration
- No module-specific attributes or custom APIs in Mail's library code
- `[FromKeyedServices(StorageType.Local)]` in Mail's constructors resolves to Mail's `LocalStorage`, not Chat's
- Same `AddMailServices()` works when Mail is standalone and when Mail is inside Trident

### US2: Host Developer (Trident Team)

> As a host developer, I want to compose 8+ modules into one container without registration collisions, lifetime conflicts, or silent overrides, including when modules use the same explicit keyed service keys.

**Acceptance Criteria:**
- Two modules registering same interface (keyed or non-keyed) don't collide
- Protected types throw if a module tries to override
- Lifetime conflicts within a module throw at registration
- Different lifetimes across modules for the same interface are allowed
- Single `Build()` call produces the container

### US3: Integration Developer

> As an integration developer, I want to build cross-module features (mail-to-drive drag-drop) with explicit dependencies visible in the constructor.

**Acceptance Criteria:**
- Cross-module handler can access specific modules' services explicitly
- Cross-module dependencies are visible in code
- Shared services (INotificationService) resolved without keys

### US4: Platform Developer

> As a platform developer, I want `IEnumerable<INotificationHandler>` to automatically aggregate handlers from all modules without manual wiring, including when modules use keyed registrations.

**Acceptance Criteria:**
- `IEnumerable<INotificationHandler>` returns handlers from all modules
- `IEnumerable<IStorage>` returns all keyed storage implementations from all modules
- Adding a new module's handler requires zero changes to the orchestrator
- Works from any module scope

### US5: External Team (Sheet)

> As an external team developer, I want to use standard `AddSingleton` and `AddKeyedSingleton` and have it work inside Trident without learning any custom APIs.

**Acceptance Criteria:**
- External team's `AddSheetServices()` works without modification
- External team's keyed registrations are isolated from other modules' keyed registrations
- Host does `services.SetModule("sheet"); services.AddSheetServices();`
- External team never sees `ModuleServiceCollection`, `SetModule`, or any custom type

---

# 4. Architecture Overview

## Layered Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        HOST LAYER                                │
│  App.xaml.cs (Composition Root)                                  │
│  Uses: ModuleServiceCollection, SetModule, ProtectType, Build   │
│  This is the ONLY layer that knows about module-awareness.       │
└────────┬────────────────────────────────────────────────────────┘
         │ passes IServiceCollection to libraries
         ▼
┌─────────────────────────────────────────────────────────────────┐
│                      LIBRARY LAYER                               │
│  AddMailServices(), AddChatServices(), AddDriveServices()        │
│  Uses: Standard IServiceCollection                               │
│  (AddSingleton, AddScoped, AddKeyedSingleton, [FromKeyedServices])│
│  Knows NOTHING about modules, compound keys, or custom collection.│
└────────┬────────────────────────────────────────────────────────┘
         │ registrations intercepted
         ▼
┌─────────────────────────────────────────────────────────────────┐
│                   INTERCEPTION LAYER                              │
│  ModuleServiceCollection                                         │
│  Converts: AddSingleton<IFoo, Bar>()                             │
│       To:  AddKeyedSingleton<IFoo, Bar>(key: ("module", null))   │
│  Converts: AddKeyedSingleton<IFoo, Bar>(StorageType.Local)       │
│       To:  AddKeyedSingleton<IFoo, Bar>(key: ("module", Local))  │
│  Enforces: Protected types, lifetime consistency                 │
│  Records:  ModuleRegistrationMetadata + original keys            │
└────────┬────────────────────────────────────────────────────────┘
         │ compound-keyed registrations
         ▼
┌─────────────────────────────────────────────────────────────────┐
│                    MICROSOFT DI LAYER                             │
│  Standard ServiceCollection + BuildServiceProvider()             │
│  Stores compound-keyed and non-keyed registrations               │
│  Handles: lifetime management, scope creation, disposal          │
│  We DO NOT modify or replace this layer.                         │
└────────┬─────────────────────────────────────────────────��──────┘
         │ IServiceProvider
         ▼
┌─────────────────────────────────────────────────────────────────┐
│                    RESOLUTION LAYER                               │
│  ModuleServiceProvider                                           │
│  Wraps Microsoft's IServiceProvider                              │
│  Intercepts GetService() AND GetKeyedService() calls             │
│  Routes:                                                         │
│    Non-keyed + module-scoped → compound key (module, null)       │
│    Keyed + module-scoped → compound key (module, originalKey)    │
│    Shared type → standard non-keyed resolution                   │
│    IEnumerable<T> → aggregate across all modules × all keys      │
│    IServiceProvider → return self (preserves context)            │
│    IServiceScopeFactory → return module-aware factory            │
└─────────────────────────────────────────────────────────────────┘
```

## Compound Key Model

The core innovation of this system is the compound key. Every module registration is stored with a key that combines the module name and the library's original key (if any).

```
┌─────────────────────────────────────────────────────────────────┐
│                    COMPOUND KEY MODEL                             │
│                                                                  │
│  Library calls:                    Stored as:                    │
│  ─────────────                    ──────────                     │
│  AddSingleton<IFoo, Bar>()        key = ("mail", null)           │
│  AddKeyedSingleton<IFoo>(Local)   key = ("mail", Local)          │
│  AddKeyedSingleton<IFoo>(Cloud)   key = ("mail", Cloud)          │
│                                                                  │
│  Same library calls from Chat:    Stored as:                     │
│  ─────────────                    ──────────                     │
│  AddSingleton<IFoo, Baz>()        key = ("chat", null)           │
│  AddKeyedSingleton<IFoo>(Local)   key = ("chat", Local)          │
│  AddKeyedSingleton<IFoo>(Cloud)   key = ("chat", Cloud)          │
│                                                                  │
│  Resolution from Mail scope:                                     │
│  ─────────────────────────                                       │
│  GetService<IFoo>()               → lookup ("mail", null) → Bar │
│  GetKeyedService<IFoo>(Local)     → lookup ("mail", Local) → Bar│
│                                                                  │
│  Resolution from Chat scope:                                     │
│  ─────────────────────────                                       │
│  GetService<IFoo>()               → lookup ("chat", null) → Baz │
│  GetKeyedService<IFoo>(Local)     → lookup ("chat", Local) → Baz│
│                                                                  │
│  Library's original key is ALWAYS preserved inside the compound. │
│  Module key is ALWAYS added as an outer wrapper.                 │
│  Library code never sees the compound key.                       │
└─────────────────────────────────────────────────────────────────┘
```

## Data Flow

```
Registration Phase:

  Case A: Library calls AddSingleton<IFoo, Bar>() (no library key)
      → ModuleServiceCollection.Add() intercepts
      → Checks: protected type? lifetime conflict?
      → Creates compound key: ModuleServiceKey("mail", null)
      → Stores as keyed registration with compound key
      → Records in metadata: IFoo → module "mail", original key null

  Case B: Library calls AddKeyedSingleton<IFoo, Bar>(StorageType.Local) (has library key)
      → ModuleServiceCollection.Add() intercepts
      → Detects existing key: StorageType.Local
      → Creates compound key: ModuleServiceKey("mail", StorageType.Local)
      → Stores as keyed registration with compound key
      → Records in metadata: IFoo → module "mail", original key StorageType.Local

  Case C: Shared registration (SetModule null)
      → ModuleServiceCollection.Add() intercepts
      → No module context → pass through as-is (no compound key)
      → Not recorded in module metadata

Build Phase:
  Host calls services.Build()
      → Creates ModuleRegistrationMetadata (immutable snapshot)
      → Registers metadata as singleton
      → Registers IModuleScopeFactory as singleton
      → Calls BuildServiceProvider()
      → Returns standard IServiceProvider

Scope Creation Phase:
  Host calls scopeFactory.CreateScope("mail")
      → Creates standard scope from Microsoft's provider
      → Wraps with ModuleScope
      → ModuleScope.ServiceProvider = ModuleServiceProvider("mail")

Resolution Phase:

  Case A: Non-keyed resolution from module scope
      → ModuleServiceProvider.GetService(typeof(IFoo))
      → Metadata: IFoo is module-scoped
      → Compound key: ("mail", null)
      → Delegates: _keyedInner.GetKeyedService(IFoo, ("mail", null))
      → Returns Bar

  Case B: Keyed resolution from module scope
      → ModuleServiceProvider.GetKeyedService(typeof(IFoo), StorageType.Local)
      → Metadata: IFoo is module-scoped
      → Compound key: ("mail", StorageType.Local)
      → Delegates: _keyedInner.GetKeyedService(IFoo, ("mail", StorageType.Local))
      → Returns Bar

  Case C: Shared resolution from module scope
      → ModuleServiceProvider.GetService(typeof(ILogger))
      → Metadata: ILogger is NOT module-scoped
      → Delegates: _inner.GetService(ILogger)
      → Returns AppLogger (shared singleton)
```

---

# 5. Component Specification

## 5.1 ModuleServiceKey

**Responsibility:** Compound key that combines module name and library's original key. Used as the actual key stored in Microsoft's container. Libraries never see this type.

```csharp
public readonly struct ModuleServiceKey : IEquatable<ModuleServiceKey>
{
    public string ModuleName { get; }
    public object? OriginalKey { get; }

    public ModuleServiceKey(string moduleName, object? originalKey)
    {
        ModuleName = moduleName;
        OriginalKey = originalKey;
    }

    public bool Equals(ModuleServiceKey other)
        => ModuleName == other.ModuleName
        && Equals(OriginalKey, other.OriginalKey);

    public override bool Equals(object? obj)
        => obj is ModuleServiceKey other && Equals(other);

    public override int GetHashCode()
        => HashCode.Combine(ModuleName, OriginalKey);

    public override string ToString()
        => OriginalKey != null
            ? $"[{ModuleName}:{OriginalKey}]"
            : $"[{ModuleName}]";
}
```

**Key properties:**
- Immutable value type (struct)
- Equality based on both `ModuleName` AND `OriginalKey`
- `("mail", StorageType.Local)` ≠ `("chat", StorageType.Local)` — different modules
- `("mail", StorageType.Local)` ≠ `("mail", StorageType.Cloud)` — different original keys
- `("mail", null)` — represents a non-keyed registration from module "mail"

---

## 5.2 ModuleServiceCollection

**Responsibility:** Intercept standard `IServiceCollection.Add()` calls. Convert module-context registrations to compound-keyed registrations. Enforce guardrails.

**Implements:** `IModuleServiceCollection` (extends `IServiceCollection`)

### State

| Field | Type | Purpose |
|---|---|---|
| `_inner` | `ServiceCollection` | The real Microsoft `ServiceCollection` that receives converted registrations |
| `_currentModule` | `string?` | Current module context. `null` = shared. |
| `_registeredModules` | `HashSet<string>` | All module names that have registered services |
| `_moduleFinalized` | `HashSet<string>` | Modules that have been switched away from (prevents reuse) |
| `_protectedTypes` | `HashSet<Type>` | Types that only the host (null module) can register |
| `_moduleRegistrations` | `Dictionary<Type, HashSet<string>>` | Maps service types to the set of module keys that registered them |
| `_originalKeys` | `Dictionary<(Type, string), HashSet<object?>>` | Maps (serviceType, moduleName) to the set of original library keys used |
| `_lifetimeMap` | `Dictionary<(Type, string?, object?), ServiceLifetime>` | Tracks lifetime per (type, module, originalKey) triple for conflict detection |
| `_autoKeyedDescriptors` | `HashSet<ServiceDescriptor>` | Tracks descriptors created by our auto-keying (for Build validation) |

### Behavior: `SetModule(string? moduleName)`

```
IF moduleName != null AND _moduleFinalized contains moduleName:
    THROW InvalidOperationException
    "Module '{moduleName}' has already been finalized. Cannot reopen module
     registration context. Each SetModule(name) + AddXxxServices() block
     must use a unique name."

IF _currentModule != null:
    Add _currentModule to _moduleFinalized

Set _currentModule = moduleName

IF moduleName != null:
    Add moduleName to _registeredModules
```

### Behavior: `Add(ServiceDescriptor descriptor)`

```
Input: ServiceDescriptor from library's Add/AddKeyed call.
       May or may not already have a key.

serviceType = descriptor.ServiceType
originalKey = descriptor.IsKeyedService ? descriptor.ServiceKey : null

─── STEP 1: Protection Check ───

IF serviceType is in _protectedTypes AND _currentModule != null:
    THROW InvalidOperationException
    "Module '{_currentModule}' attempted to register protected type
     '{typeName}'. Only the host can register this type."

─── STEP 2: Shared vs Module ───

IF _currentModule == null:
    // SHARED registration
    IF descriptor.IsKeyedService:
        // Shared keyed registration — pass through as-is
        Enforce lifetime consistency for (serviceType, null, originalKey)
        Add descriptor to _inner unchanged
    ELSE:
        // Shared non-keyed registration — pass through as-is
        Enforce lifetime consistency for (serviceType, null, null)
        Add descriptor to _inner unchanged

ELSE:
    // MODULE registration — compound key
    Enforce lifetime consistency for (serviceType, _currentModule, originalKey)
    compoundKey = new ModuleServiceKey(_currentModule, originalKey)
    Convert descriptor to keyed descriptor with key = compoundKey
    Add converted descriptor to _inner
    Add to _autoKeyedDescriptors
    Record: _moduleRegistrations[serviceType].Add(_currentModule)
    Record: _originalKeys[(serviceType, _currentModule)].Add(originalKey)
```

### Behavior: `EnforceLifetimeConsistency(Type, string?, object?, ServiceLifetime)`

```
lookupKey = (serviceType, moduleName, originalKey)

IF _lifetimeMap contains lookupKey AND existing lifetime != new lifetime:
    THROW InvalidOperationException
    "Lifetime conflict for '{typeName}' (module: {moduleName}, key: {originalKey}).
     Already registered as {existing}, cannot register as {new}."

ELSE:
    Store lookupKey → lifetime in _lifetimeMap
```

### Behavior: `ConvertToKeyed(ServiceDescriptor, ModuleServiceKey compoundKey)`

```
─── Case 1: Descriptor has KeyedImplementationType (library used AddKeyed) ───
Return new ServiceDescriptor(serviceType, compoundKey, keyedImplType, lifetime)

─── Case 2: Descriptor has KeyedImplementationFactory (library used AddKeyed with factory) ───
Return new ServiceDescriptor(serviceType, compoundKey, keyedFactory, lifetime)

─── Case 3: Descriptor has ImplementationType (library used standard Add) ───
Return new ServiceDescriptor(serviceType, compoundKey, implType, lifetime)

─── Case 4: Descriptor has ImplementationFactory (library used standard Add with factory) ───
Return new ServiceDescriptor(serviceType, compoundKey, (sp, _) => factory(sp), lifetime)

─── Case 5: Descriptor has ImplementationInstance ───
Return new ServiceDescriptor(serviceType, compoundKey, instance)

─── Case 6: None of the above ───
THROW InvalidOperationException
"Cannot convert descriptor for '{typeName}' to keyed."
```

### Behavior: `Build()`

```
1. Validate: no non-auto-keyed registration uses a registered module name as its key
   FOR each descriptor in _inner:
     IF descriptor is keyed
       AND descriptor.ServiceKey is string keyStr
       AND _registeredModules contains keyStr
       AND _autoKeyedDescriptors does NOT contain descriptor:
         THROW InvalidOperationException
         "Explicit keyed registration for '{typeName}' uses reserved module key '{keyStr}'.
          Use a non-module key for explicit keyed registrations."

2. Create ModuleRegistrationMetadata from _moduleRegistrations and _originalKeys (deep copy)
3. Register metadata as singleton in _inner
4. Register ModuleScopeFactory as singleton in _inner
5. Call _inner.BuildServiceProvider(ValidateScopes: true, ValidateOnBuild: true)
6. Return the built IServiceProvider
```

---

## 5.3 ModuleRegistrationMetadata

**Responsibility:** Immutable lookup table. Answers: "Is this type module-scoped? Which modules registered it? What original keys did each module use?"

**Created:** Once, during `Build()`. Never modified after.

### State

| Field | Type | Purpose |
|---|---|---|
| `_moduleRegistrations` | `Dictionary<Type, HashSet<string>>` | Which modules registered this type |
| `_originalKeys` | `Dictionary<(Type, string), HashSet<object?>>` | Which original keys each module used for this type |

### API

```
IsModuleScoped(Type serviceType) → bool
    Returns true if any module registered this type.
    Used by ModuleServiceProvider to decide resolution strategy.

GetModuleKeys(Type serviceType) → IReadOnlySet<string>?
    Returns all module keys that registered this type.
    Used by IEnumerable<T> aggregation to iterate modules.

GetOriginalKeys(Type serviceType, string moduleName) → IReadOnlySet<object?>?
    Returns all original library keys that this module used for this type.
    Used by IEnumerable<T> aggregation to iterate keys within a module.
    Returns null if module didn't register this type.
```

---

## 5.4 ModuleServiceProvider

**Responsibility:** Wrap Microsoft's `IServiceProvider`. Intercept `GetService()` AND `GetKeyedService()` calls. Route to correct compound-keyed or non-keyed resolution based on module context.

**Implements:** `IServiceProvider`, `IKeyedServiceProvider`

### State

| Field | Type | Purpose |
|---|---|---|
| `_moduleName` | `string` | Which module this provider serves |
| `_inner` | `IServiceProvider` | Microsoft's provider (delegates shared resolution here) |
| `_keyedInner` | `IKeyedServiceProvider` | Microsoft's provider cast for keyed resolution |
| `_metadata` | `ModuleRegistrationMetadata` | The lookup table |

### Behavior: `GetService(Type serviceType)`

Decision tree executed in order:

```
1. serviceType == typeof(IServiceProvider)
   → return this
   WHY: injected IServiceProvider must be module-aware.
        If we return _inner, module context is lost.

2. serviceType == typeof(IServiceScopeFactory)
   → return new ModuleScopeServiceFactory(_moduleName, _inner, _metadata)
   WHY: CreateScope() from within a module scope must produce
        child scopes that inherit the module context.

3. serviceType is IEnumerable<T> (generic type check)
   → return ResolveEnumerable(serviceType)
   WHY: IEnumerable must aggregate across ALL modules × ALL original keys.

4. _metadata.IsModuleScoped(serviceType) == true
   → compoundKey = new ModuleServiceKey(_moduleName, null)
   → return _keyedInner.GetKeyedService(serviceType, compoundKey)
   WHY: this type has module-specific registrations.
        Non-keyed resolution from library maps to compound key (module, null).

5. ELSE (shared type)
   → return _inner.GetService(serviceType)
   WHY: not module-scoped. Standard non-keyed resolution.
```

### Behavior: `GetKeyedService(Type serviceType, object? serviceKey)`

```
IF _metadata.IsModuleScoped(serviceType):
    // Library used [FromKeyedServices(X)] — compound with module name
    compoundKey = new ModuleServiceKey(_moduleName, serviceKey)
    return _keyedInner.GetKeyedService(serviceType, compoundKey)

ELSE:
    // Not module-scoped — pass through as-is
    return _keyedInner.GetKeyedService(serviceType, serviceKey)
```

### Behavior: `GetRequiredKeyedService(Type serviceType, object? serviceKey)`

Same logic as `GetKeyedService` but throws if service not found.

```
IF _metadata.IsModuleScoped(serviceType):
    compoundKey = new ModuleServiceKey(_moduleName, serviceKey)
    return _keyedInner.GetRequiredKeyedService(serviceType, compoundKey)

ELSE:
    return _keyedInner.GetRequiredKeyedService(serviceType, serviceKey)
```

### Behavior: `ResolveEnumerable(Type serviceType)`

```
1. Extract element type from IEnumerable<T>
   Example: IEnumerable<IStorage> → elementType = IStorage

2. IF element type is NOT module-scoped:
   → return _inner.GetService(serviceType)
   Standard resolution. All registrations are non-keyed.

3. Get all module keys for element type:
   modules = _metadata.GetModuleKeys(elementType)
   Example: { "mail", "chat" }

4. For each module:
   originalKeys = _metadata.GetOriginalKeys(elementType, module)
   Example for "mail": { null, StorageType.Local, StorageType.Cloud }

   For each originalKey:
     compoundKey = new ModuleServiceKey(module, originalKey)
     service = _keyedInner.GetKeyedService(elementType, compoundKey)
     IF service != null: add to results

5. Also check for shared (non-keyed) registrations:
   shared = _inner.GetService(typeof(IEnumerable<elementType>))
   Add any results to list

6. Convert list to typed array and return
```

**Example trace for `IEnumerable<IStorage>`:**

```
Modules with IStorage: { "mail", "chat" }

Module "mail", original keys: { null, StorageType.Local, StorageType.Cloud }
  → ("mail", null) → MailDefaultStorage
  → ("mail", StorageType.Local) → LocalStorage
  → ("mail", StorageType.Cloud) → CloudStorage

Module "chat", original keys: { null, StorageType.Local, StorageType.Cloud }
  → ("chat", null) → ChatDefaultStorage
  → ("chat", StorageType.Local) → ChatLocalStorage
  → ("chat", StorageType.Cloud) → ChatCloudStorage

Result: [MailDefaultStorage, LocalStorage, CloudStorage,
         ChatDefaultStorage, ChatLocalStorage, ChatCloudStorage]
```

---

## 5.5 Module Scope Infrastructure

### ModuleScopeFactory

**Responsibility:** Create module-aware scopes from the root provider. Registered as singleton.

```
CreateScope(string moduleName):
  1. Call rootProvider.CreateScope() → standard IServiceScope
  2. Get ModuleRegistrationMetadata from rootProvider
  3. Create ModuleScope(moduleName, standardScope, metadata)
  4. Return ModuleScope
```

### ModuleScope

**Responsibility:** A scope that knows its module. Exposes a `ModuleServiceProvider`.

```
Properties:
  ModuleName → string
  ServiceProvider → ModuleServiceProvider (wraps inner scope's provider)

CreateSubScope():
  1. Call innerScope.ServiceProvider.CreateScope() → standard sub-scope
  2. Wrap with ModuleScopeWrapper(moduleName, subScope, metadata)
  3. Module context inherited
```

### ModuleScopeWrapper

**Responsibility:** Wraps a standard `IServiceScope` to make sub-scopes module-aware.

```
Implements: IServiceScope
ServiceProvider → ModuleServiceProvider(moduleName, inner.ServiceProvider, metadata)
Dispose() → inner.Dispose()
```

### ModuleScopeServiceFactory

**Responsibility:** Returned when code inside a module scope calls `GetService(IServiceScopeFactory)`. Ensures `CreateScope()` produces module-aware child scopes.

```
Implements: IServiceScopeFactory
CreateScope():
  1. Call _inner.CreateScope() → standard scope
  2. Wrap with ModuleScopeWrapper(_moduleName, scope, _metadata)
  3. Return wrapped scope
```

---

# 6. Key Collision Handling

## Scenario 1: Two Modules Register Same Interface, No Library Key

```csharp
services.SetModule("mail");
services.AddSingleton<IMessageRenderer, MailMessageRenderer>();

services.SetModule("chat");
services.AddSingleton<IMessageRenderer, ChatMessageRenderer>();
```

| Registration | Compound Key | Implementation |
|---|---|---|
| Mail's | `("mail", null)` | `MailMessageRenderer` |
| Chat's | `("chat", null)` | `ChatMessageRenderer` |

**Collision?** No. Different compound keys.

**Resolution:**
- Mail scope → `GetService(IMessageRenderer)` → compound `("mail", null)` → `MailMessageRenderer`
- Chat scope → `GetService(IMessageRenderer)` → compound `("chat", null)` → `ChatMessageRenderer`
- `IEnumerable<IMessageRenderer>` → both

---

## Scenario 2: Two Modules Register Same Interface, Same Library Key

```csharp
// Mail
services.AddKeyedSingleton<IStorage, LocalStorage>(StorageType.Local);

// Chat
services.AddKeyedSingleton<IStorage, ChatLocalStorage>(StorageType.Local);
```

| Registration | Compound Key | Implementation |
|---|---|---|
| Mail's | `("mail", StorageType.Local)` | `LocalStorage` |
| Chat's | `("chat", StorageType.Local)` | `ChatLocalStorage` |

**Collision?** No. Same original key, different module. Different compound keys.

**Resolution:**
- Mail scope → `GetKeyedService(IStorage, StorageType.Local)` → compound `("mail", StorageType.Local)` → `LocalStorage`
- Chat scope → `GetKeyedService(IStorage, StorageType.Local)` → compound `("chat", StorageType.Local)` → `ChatLocalStorage`

---

## Scenario 3: Same Module, Same Interface, Different Library Keys

```csharp
services.SetModule("mail");
services.AddKeyedSingleton<IStorage, LocalStorage>(StorageType.Local);
services.AddKeyedSingleton<IStorage, CloudStorage>(StorageType.Cloud);
```

| Registration | Compound Key | Implementation |
|---|---|---|
| First | `("mail", StorageType.Local)` | `LocalStorage` |
| Second | `("mail", StorageType.Cloud)` | `CloudStorage` |

**Collision?** No. Same module, different original keys. Different compound keys.

**Resolution:**
- `[FromKeyedServices(StorageType.Local)]` → compound `("mail", StorageType.Local)` → `LocalStorage`
- `[FromKeyedServices(StorageType.Cloud)]` → compound `("mail", StorageType.Cloud)` → `CloudStorage`

---

## Scenario 4: Same Module, Same Interface, Same Library Key, Same Lifetime

```csharp
services.SetModule("mail");
services.AddSingleton<INotificationHandler, MailPushHandler>();
services.AddSingleton<INotificationHandler, MailEmailHandler>();
```

| Registration | Compound Key | Implementation |
|---|---|---|
| First | `("mail", null)` | `MailPushHandler` |
| Second | `("mail", null)` | `MailEmailHandler` |

**Collision?** Partial. Same compound key, two implementations. Microsoft's keyed container allows this. Single-service resolution returns last. `IEnumerable` returns both.

**This is intentional and supported.** The module is registering multiple implementations (e.g., multiple notification handlers). Lifetime consistency is enforced (both must be same lifetime).

---

## Scenario 5: Same Module, Same Interface, Same Library Key, Different Lifetime

```csharp
services.SetModule("mail");
services.AddScoped<IDBAdapter, SQLiteDBAdapter>();
services.AddTransient<IDBAdapter, SQLiteDBAdapter>();
```

**Result:** `EnforceLifetimeConsistency` throws:

```
"Lifetime conflict for 'IDBAdapter' (module: mail, key: null).
 Already registered as Scoped, cannot register as Transient."
```

---

## Scenario 6: Different Modules, Same Interface, Different Lifetimes

```csharp
services.SetModule("mail");
services.AddScoped<IDBAdapter, SQLiteDBAdapter>();       // ("mail", null), Scoped

services.SetModule("chat");
services.AddTransient<IDBAdapter, SQLiteDBAdapter>();    // ("chat", null), Transient
```

**Collision?** No. Different modules = different lifetime map keys.

```
_lifetimeMap[(IDBAdapter, "mail", null)] = Scoped
_lifetimeMap[(IDBAdapter, "chat", null)] = Transient
No conflict. Independent.
```

---

## Scenario 7: Module Overrides Protected Shared Type

```csharp
services.SetModule(null);
services.AddSingleton<ILogger, AppLogger>();
services.ProtectType<ILogger>();

services.SetModule("mail");
services.AddSingleton<ILogger, MailLogger>();
```

**Result:** Protection check throws:

```
"Module 'mail' attempted to register protected type 'ILogger'.
 Only the host can register this type."
```

---

## Scenario 8: Shared + Module Registration of Same Type

```csharp
services.SetModule(null);
services.AddSingleton<INotificationService, NotificationService>();  // shared, no key

services.SetModule("mail");
services.AddSingleton<INotificationService, MailNotificationService>();  // ("mail", null)
```

| Registration | Key | Implementation |
|---|---|---|
| Shared | (none) | `NotificationService` |
| Mail's | `("mail", null)` | `MailNotificationService` |

**Resolution in Mail scope:**
- `GetService(INotificationService)` → module-scoped? YES → compound `("mail", null)` → `MailNotificationService`
- Module explicitly registered its own, so it gets its own.

**Resolution via `IEnumerable<INotificationService>`:**
- Module keys → `("mail", null)` → `MailNotificationService`
- Shared → `NotificationService`
- Combined: `[MailNotificationService, NotificationService]`

---

## Scenario 9: Explicit Keyed Registration Uses Module Name as Key

```csharp
services.SetModule(null);
services.AddKeyedSingleton<IMessageRenderer, SpecialRenderer>("mail");
// "mail" is a registered module name — potential collision with auto-keyed
```

**Result:** `Build()` validation catches this:

```
"Explicit keyed registration for 'IMessageRenderer' uses reserved module key 'mail'.
 Use a non-module key for explicit keyed registrations."
```

**Convention:** Host MUST use distinct key namespace for explicit keyed registrations.

```csharp
// WRONG
services.AddKeyedSingleton<IRenderer, X>("mail");

// RIGHT
services.AddKeyedSingleton<IRenderer, X>(RendererType.Special);
services.AddKeyedSingleton<IRenderer, X>("host:special");
```

---

## Scenario 10: Module Name Reuse

```csharp
services.SetModule("mail");
services.AddMailServices();

services.SetModule("chat");
services.AddChatServices();

services.SetModule("mail");   // trying to reopen "mail"
services.AddMoreMailStuff();
```

**Result:** `SetModule` finalization check throws:

```
"Module 'mail' has already been finalized. Cannot reopen module
 registration context. Each SetModule(name) + AddXxxServices() block
 must use a unique name."
```

---

## Scenario 11: Cross-Module Access to Specific Module's Keyed Service

```csharp
// Integration handler needs Mail's local storage specifically
// Registered in shared context
services.SetModule(null);
services.AddSingleton<MailArchiveExporter>();
```

```csharp
public class MailArchiveExporter
{
    private readonly IModuleScopeFactory _scopeFactory;

    public MailArchiveExporter(IModuleScopeFactory scopeFactory)
    {
        _scopeFactory = scopeFactory;
    }

    public void Export()
    {
        using var mailScope = _scopeFactory.CreateScope("mail");
        var storage = mailScope.ServiceProvider
            .GetRequiredKeyedService<IStorage>(StorageType.Local);
        // Resolves with compound key ("mail", StorageType.Local)
        // Gets Mail's LocalStorage ✅
    }
}
```

**Alternative for simpler cross-module cases:** Register handler within a module scope and use standard keyed injection.

---

## Key Collision Summary Table

| # | Scenario | Same Interface | Same Original Key | Same Module | Same Lifetime | Result |
|---|---|---|---|---|---|---|
| 1 | Two modules, no library key | Yes | Yes (null) | No | Any | ✅ No collision. Different compound keys. |
| 2 | Two modules, same library key | Yes | Yes | No | Any | ✅ No collision. Different compound keys. |
| 3 | Same module, different library keys | Yes | No | Yes | Any | ✅ No collision. Different compound keys. |
| 4 | Same module, same key, same lifetime | Yes | Yes | Yes | Yes | ✅ Multiple implementations. Last wins single, all for IEnumerable. |
| 5 | Same module, same key, different lifetime | Yes | Yes | Yes | No | ❌ Throws. Lifetime conflict. |
| 6 | Different modules, different lifetimes | Yes | Yes (null) | No | No | ✅ Allowed. Different compound keys = independent lifetime tracking. |
| 7 | Module overrides protected type | Yes | N/A | N/A | Any | ❌ Throws. Protected type violation. |
| 8 | Shared + module registration | Yes | Partial (null vs compound) | N/A | Any | ✅ Module scope gets module version. IEnumerable gets both. |
| 9 | Explicit key uses module name | Yes | N/A | N/A | Any | ❌ Throws at Build(). Reserved key violation. |
| 10 | Module name reuse | N/A | N/A | Yes (reopened) | N/A | ❌ Throws at SetModule(). Finalization violation. |
| 11 | Cross-module keyed access | Yes | Yes | No (cross) | Any | ✅ Use IModuleScopeFactory to create target module's scope. |

---

# 7. Edge Cases and Boundaries

## 7.1 Open Generics

```csharp
services.SetModule("mail");
services.AddSingleton(typeof(IRepository<>), typeof(SqlRepository<>));
```

**Expected behavior:** Auto-keyed as compound `("mail", null)` with open generic `IRepository<>`.

**Risk:** Microsoft's keyed services support for open generics with non-string keys needs verification. `ModuleServiceKey` is a struct, not a string. Open generic resolution with struct keys may have edge cases.

**Mitigation:** Test explicitly in POC phase. If open generics don't work with `ModuleServiceKey`, options:
- Use string-serialized compound keys instead of struct ("`mail::null`", "`mail::Local`")
- Fall back to closed generic registration
- Document as limitation

## 7.2 Decorator Pattern

```csharp
services.SetModule("mail");
services.AddSingleton<IMessageRenderer, MailMessageRenderer>();
services.Decorate<IMessageRenderer, LoggingMessageRenderer>();  // Scrutor
```

**Risk:** `Decorate` (from Scrutor) searches for existing `ServiceDescriptor` with matching `ServiceType`. Our registration is compound-keyed. Scrutor may not find it.

**Mitigation:** Test with Scrutor. If incompatible, provide module-aware `Decorate` extension:

```csharp
public static IServiceCollection ModuleDecorate<TService, TDecorator>(
    this IModuleServiceCollection services)
    where TDecorator : TService
{
    // Find the compound-keyed registration for current module
    // Wrap it with decorator
}
```

## 7.3 IOptions\<T\> and Configuration

```csharp
services.SetModule("mail");
services.Configure<SmtpOptions>(config.GetSection("Mail:Smtp"));
```

**Risk:** `Configure<T>` registers `IConfigureOptions<SmtpOptions>`. If auto-keyed, `IOptions<SmtpOptions>` resolution may not collect it because `IOptions<T>` infrastructure uses standard (non-keyed) resolution.

**Mitigation:** Configuration registrations MUST be in shared context:

```csharp
// CORRECT
services.SetModule(null);
services.Configure<SmtpOptions>(config.GetSection("Mail:Smtp"));

// WRONG
services.SetModule("mail");
services.Configure<SmtpOptions>(config.GetSection("Mail:Smtp"));
```

**Optional enforcement:** In `Add()`, detect `IConfigureOptions<>` and `IPostConfigureOptions<>` registrations. If current module is not null, throw:

```
"Configuration registrations (Configure<T>, PostConfigure<T>) must be
 in shared context (SetModule null). Module-keyed configuration breaks
 IOptions<T> resolution."
```

## 7.4 IServiceProvider Injection in Singleton

```csharp
services.SetModule("mail");
services.AddSingleton<IMailService, MailService>();

public class MailService
{
    public MailService(IServiceProvider provider) { }
}
```

**Risk:** Singletons are created by the root provider (Microsoft's). The injected `IServiceProvider` is Microsoft's, not module-aware.

**Behavior:** `MailService` gets Microsoft's root provider. Any `GetService` calls bypass module-awareness.

**Mitigation:** Document convention: **singletons that need module-scoped services MUST inject `IModuleScopeFactory`, not `IServiceProvider`.**

```csharp
// CORRECT for singletons
public class MailService
{
    private readonly IModuleScopeFactory _scopeFactory;
    public MailService(IModuleScopeFactory scopeFactory) { }
}

// OK for scoped/transient services (resolved within module scope)
public class MailComposerVM
{
    public MailComposerVM(IServiceProvider provider) { }
    // provider is ModuleServiceProvider because resolved within module scope
}
```

## 7.5 TryAdd Behavior

```csharp
services.SetModule("mail");
services.TryAddSingleton<IMessageRenderer, MailMessageRenderer>();
```

**Risk:** Microsoft's `TryAdd` checks for non-keyed `IMessageRenderer`. Our registration is compound-keyed. `TryAdd` won't find it and adds a non-keyed duplicate.

**Mitigation:** Provide module-aware `TryAdd` extensions:

```csharp
public static class ModuleServiceCollectionExtensions
{
    public static void TryAddSingleton<TService, TImpl>(
        this IModuleServiceCollection services)
        where TService : class
        where TImpl : class, TService
    {
        var module = services.CurrentModule;
        if (module == null)
        {
            // Shared — standard TryAdd
            ServiceCollectionDescriptorExtensions
                .TryAddSingleton<TService, TImpl>(services);
        }
        else
        {
            // Module — check if (type, module) pair already registered
            if (!services.HasModuleRegistration(typeof(TService), module))
            {
                services.AddSingleton<TService, TImpl>();
            }
        }
    }

    // Same for TryAddScoped, TryAddTransient
}
```

**Limitation:** If libraries use Microsoft's `TryAdd` directly through `IServiceCollection` (not our extensions), the behavior may not detect compound-keyed duplicates. Document this as a known gap.

## 7.6 ServiceDescriptor.IsKeyedService Detection

```csharp
// Some ServiceDescriptor properties differ between keyed and non-keyed
// Our interception must correctly identify both cases
```

**Risk:** `ServiceDescriptor.IsKeyedService` returns true only for descriptors created via `AddKeyed*` methods. Descriptors from standard `AddSingleton` have `IsKeyedService = false`. Our interception handles both, but we must test edge cases:
- Factory-based registrations (`services.AddSingleton<IFoo>(sp => new Bar())`)
- Instance-based registrations (`services.AddSingleton<IFoo>(existingInstance)`)
- Mixed factory-based keyed registrations

---

# 8. What This Does NOT Solve

| Problem | Why not | Alternative |
|---|---|---|
| **Fault isolation** | One container = one `BuildServiceProvider()` = one validation pass. A broken registration crashes the entire app. | Staged validation at host level. Wrap each `AddXxxServices()` in try-catch during pre-validation phase. |
| **Runtime module loading** | New module at runtime would require new registrations after `BuildServiceProvider()`. Not supported. | Hybrid DI for plugin scenarios. Or rebuild container (expensive, restarts all singletons). |
| **Automatic cross-module injection** | If `MailComposer` needs `IDriveUploadService`, it must explicitly use module scope factory or `[FromKeyedServices]`. No auto cross-module. | By design. Crossing module boundaries should be explicit and visible. |
| **Circular module dependencies** | If Mail and Chat depend on each other's services, both need cross-module access patterns. | Refactor: extract shared contract into shared context. Or use event bus. |
| **Compile-time module name validation** | `SetModule("mal")` (typo) produces a valid but useless module. No compile-time check. | Use constants or enum: `ModuleNames.Mail`. Document convention. |
| **Open generic edge cases** | Keyed open generic resolution with struct keys is not fully documented by Microsoft. | Test explicitly. Document limitations. Fall back to closed generics if needed. |
| **Third-party DI extensions (Scrutor)** | Decorator/interception libraries may not understand compound-keyed registrations. | Test compatibility. Provide module-aware alternatives where needed. |
| **TryAdd detection of compound keys** | Microsoft's `TryAdd` doesn't understand compound-keyed registrations. | Use our `TryAdd` extensions. Document limitation. |

---

# 9. API Surface

## Public API (Host Layer)

```csharp
// ── IModuleServiceCollection ──
public interface IModuleServiceCollection : IServiceCollection
{
    void SetModule(string? moduleName);
    string? CurrentModule { get; }
    void ProtectType<T>();
    IServiceProvider Build();
    IReadOnlySet<string> RegisteredModules { get; }
    bool HasModuleRegistration(Type serviceType, string moduleName);
}

// ── ModuleServiceKey (compound key) ──
public readonly struct ModuleServiceKey : IEquatable<ModuleServiceKey>
{
    public string ModuleName { get; }
    public object? OriginalKey { get; }
    // Equality, GetHashCode, ToString
}

// ── IModuleScopeFactory ──
public interface IModuleScopeFactory
{
    IModuleScope CreateScope(string moduleName);
}

// ── IModuleScope ──
public interface IModuleScope : IDisposable
{
    string ModuleName { get; }
    IServiceProvider ServiceProvider { get; }
    IServiceScope CreateSubScope();
}

// ── TryAdd Extensions ──
public static class ModuleServiceCollectionExtensions
{
    public static void TryAddSingleton<TService, TImpl>(this IModuleServiceCollection services);
    public static void TryAddScoped<TService, TImpl>(this IModuleServiceCollection services);
    public static void TryAddTransient<TService, TImpl>(this IModuleServiceCollection services);
}
```

## Internal API (Resolution Layer)

```csharp
// Libraries never see these. Internal implementation details.

internal class ModuleServiceCollection : IModuleServiceCollection { }
internal class ModuleRegistrationMetadata { }
internal class ModuleServiceProvider : IServiceProvider, IKeyedServiceProvider { }
internal class ModuleScopeFactory : IModuleScopeFactory { }
internal class ModuleScope : IModuleScope { }
internal class ModuleScopeWrapper : IServiceScope { }
internal class ModuleScopeServiceFactory : IServiceScopeFactory { }
```

## Library API (What Libraries See)

```csharp
// Libraries see ONLY standard IServiceCollection.
// They never reference any custom type.

public static IServiceCollection AddMailServices(this IServiceCollection services)
{
    services.AddSingleton<IMessageRenderer, MailMessageRenderer>();
    services.AddKeyedSingleton<IStorage, LocalStorage>(StorageType.Local);
    services.AddKeyedSingleton<IStorage, CloudStorage>(StorageType.Cloud);
    services.AddScoped<IDBAdapter, SQLiteDBAdapter>();
    return services;
}

// Library consumer code — standard injection, including keyed
public class MailBackupService
{
    public MailBackupService(
        [FromKeyedServices(StorageType.Local)] IStorage storage,
        IMessageRenderer renderer,
        ILogger logger)
    {
        // storage → Mail's LocalStorage (compound key resolved transparently)
        // renderer → Mail's MailMessageRenderer (compound key resolved transparently)
        // logger → shared AppLogger (non-keyed, shared resolution)
    }
}
```

---

# 10. Migration Path

## Phase 1: Build Infrastructure (Week 1-2)

- Implement `ModuleServiceKey` struct
- Implement `ModuleServiceCollection` with compound key support
- Implement `ModuleRegistrationMetadata` with original key tracking
- Implement `ModuleServiceProvider` with keyed interception
- Implement scope infrastructure (`ModuleScopeFactory`, `ModuleScope`, wrappers)
- Implement module-aware `TryAdd` extensions
- Unit tests for all resolution paths, collision scenarios, and guardrails

## Phase 2: Validate with POC (Week 3)

- Create a POC project with 3 mock modules using both keyed and non-keyed registrations
- Verify: auto-keying, compound keys, resolution, `IEnumerable` aggregation, sub-scopes
- Verify: library `[FromKeyedServices]` works correctly within module scope
- Verify: open generics, `IOptions<T>`, `TryAdd` behavior
- Verify: protected types, lifetime conflict detection
- Document any edge cases discovered

## Phase 3: Migrate Host (Week 4)

- Replace `new ServiceCollection()` with `new ModuleServiceCollection()` in `App.xaml.cs`
- Add `SetModule()` calls before each `AddXxxServices()`
- Add `ProtectType<T>()` for shared services
- Move `Configure<T>` calls to shared context
- Replace `BuildServiceProvider()` with `services.Build()`
- Create module scopes via `IModuleScopeFactory`
- **Zero changes to library code**

## Phase 4: Validate in Dev (Week 5)

- Run full application with module-aware DI
- Verify all modules initialize correctly
- Verify cross-module features (drag-drop, unified contacts, notifications)
- Verify library keyed services resolve correctly within module scopes
- Performance benchmarking: resolution latency, memory overhead
- Fix edge cases

## Phase 5: Remove Legacy DI Providers (Week 6+)

- Remove `ComponentsDIServiceProvider.Initialize()`
- Remove `IOC.Instance`
- Remove `ZAppServiceManager.Initialize()`
- Remove static `Instance` accessors
- Replace `Provider.Instance.GetService<T>()` with constructor injection

---

# 11. Testing Strategy

## Unit Tests

| Category | Test Cases |
|---|---|
| **Compound key equality** | Same module + same original key → equal. Same module + different original key → not equal. Different module + same original key → not equal. Null original key handled correctly. |
| **Auto-keying (non-keyed)** | Standard `AddSingleton` within module context produces compound-keyed registration with null original key. |
| **Auto-keying (keyed)** | `AddKeyedSingleton` within module context produces compound-keyed registration preserving original key. |
| **Shared passthrough** | Shared context registration (null module) stored as-is, no compound key. |
| **Protected types** | Module attempting to register protected type throws. Host can register protected type. |
| **Lifetime conflict (same module)** | Same module registering same interface with different lifetimes throws. Same lifetime allows multiple implementations. |
| **Lifetime conflict (different modules)** | Different modules can use different lifetimes for same interface. |
| **Module name finalization** | Reopening a finalized module throws. |
| **Build validation** | Explicit keyed registration using module name as key throws at Build(). |
| **Non-keyed resolution** | Module scope resolves non-keyed service to compound key (module, null). Shared service resolves without key. |
| **Keyed resolution** | Module scope resolves `[FromKeyedServices(X)]` to compound key (module, X). Different module scope resolves same original key to different implementation. |
| **IEnumerable (non-keyed)** | Aggregates across all modules for non-keyed registrations. |
| **IEnumerable (keyed)** | Aggregates across all modules × all original keys. Returns every registration. |
| **IEnumerable (mixed)** | Combines module-keyed and shared registrations correctly. |
| **IServiceProvider self-reference** | Injected `IServiceProvider` within module scope is module-aware. |
| **Sub-scope creation** | Sub-scopes inherit module context. Scoped services fresh. Module resolution preserved. |
| **Sub-scope disposal** | Disposing sub-scope disposes scoped services only. Parent and singletons unaffected. |
| **TryAdd (module-aware)** | Module-aware `TryAdd` detects existing compound-keyed registration. Shared `TryAdd` uses standard behavior. |
| **Configuration detection** | `Configure<T>` in module context throws (optional enforcement) or documents warning. |

## Integration Tests

| Category | Test Cases |
|---|---|
| **Full composition** | Register 5+ modules with overlapping interfaces (keyed and non-keyed). Build. Resolve from each module scope. Verify correct implementations. |
| **Cross-module handler** | Register cross-module handler using `IModuleScopeFactory`. Resolve. Verify it gets services from specific modules. |
| **Notification aggregation** | Register `INotificationHandler` from 5 modules. Resolve `IEnumerable<INotificationHandler>`. Verify all present. |
| **Storage aggregation** | Register `IStorage` with `StorageType.Local` and `StorageType.Cloud` from 3 modules. Resolve `IEnumerable<IStorage>`. Verify all 6 present. |
| **Nested sub-scopes** | Create module scope → sub-scope → sub-sub-scope. Verify module context preserved. Verify scoped services fresh at each level. Verify keyed resolution works at every level. |
| **Real services** | Use actual Trident services (logger, DB adapter, network adapter). Verify they work through module-aware resolution with compound keys. |

## Performance Tests

| Metric | Threshold |
|---|---|
| Resolution latency overhead vs standard DI | < 5% per resolution |
| Compound key creation + hash lookup overhead | < 100ns per resolution |
| Memory overhead per module scope | < 1KB per scope |
| Startup time overhead (registration + build) | < 100ms for 500 registrations |
| `IEnumerable` aggregation time (10 modules × 3 keys each) | < 1ms |

---

# 12. Risks and Mitigations

| # | Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| R1 | Open generic resolution fails with `ModuleServiceKey` struct keys | Medium | High | Test in POC. If struct keys don't work, use string-serialized compound keys. |
| R2 | Scrutor decorators incompatible with compound-keyed registrations | Medium | Medium | Test in POC. Provide module-aware decorator extension if needed. |
| R3 | `IOptions<T>` breaks when `Configure<T>` is auto-keyed | High | High | Enforce: `Configure<T>` only in shared context. Detect and throw in `Add()`. |
| R4 | Microsoft's `TryAdd` doesn't detect compound-keyed duplicates | High | Medium | Provide module-aware `TryAdd` extensions. Document limitation. |
| R5 | Performance regression from compound key creation and hash lookup | Low | Medium | Benchmark. Struct + `HashCode.Combine` should be < 100ns. Profile if concern arises. |
| R6 | Singleton receiving non-module-aware `IServiceProvider` | Medium | Medium | Document: singletons use `IModuleScopeFactory`. Add analyzer/lint rule. |
| R7 | Developer uses module name as explicit keyed service key | Medium | Low | `Build()` validation throws. Document reserved key namespace. |
| R8 | .NET update changes keyed services behavior | Low | High | Pin .NET version. Test on each update. Keyed services API is stable since .NET 8. |
| R9 | `ModuleServiceKey` as `object` boxed on every resolution | Medium | Low | Struct boxing occurs when passed as `object? serviceKey`. Consider caching compound keys per (module, originalKey) pair. |
| R10 | Library registers `IServiceProvider` or `IServiceScopeFactory` explicitly | Low | High | Detect in `Add()` and throw. These types are infrastructure-reserved. |

---

# 13. Success Criteria

## Must Have (Launch Blockers)

- [ ] Libraries use standard `AddSingleton`/`AddScoped`/`AddTransient`/`AddKeyedSingleton` without modification
- [ ] Two modules registering same interface (keyed or non-keyed) don't collide
- [ ] Library `[FromKeyedServices]` resolves correctly within module scope (compound key transparent)
- [ ] Protected types throw at registration time if module attempts override
- [ ] Lifetime conflicts within same module throw at registration time
- [ ] Module scope resolves module-keyed services through standard constructor injection
- [ ] Shared services resolve from any module scope
- [ ] `IEnumerable<T>` aggregates across all modules × all original keys
- [ ] Sub-scopes inherit module context (including keyed resolution)
- [ ] All existing Trident modules initialize correctly
- [ ] Cross-module features (drag-drop, unified contacts) work
- [ ] Performance overhead < 5% per resolution

## Should Have (Post-Launch)

- [ ] Module name finalization (prevent reuse)
- [ ] Build-time validation of explicit keyed registrations using reserved module names
- [ ] Module-aware `TryAdd` extensions for Singleton, Scoped, and Transient
- [ ] `Configure<T>` in module context detection and enforcement
- [ ] Custom diagnostic logging for module resolution tracing (compound key → resolved type)
- [ ] Analyzer/lint rule for singletons injecting `IServiceProvider` instead of `IModuleScopeFactory`

## Nice to Have (Future)

- [ ] Module-aware decorator support
- [ ] Open generic verification and documentation
- [ ] Visual diagnostic tool showing registration table grouped by module with compound keys
- [ ] Staged validation for fault isolation (pre-validate each module before final build)
- [ ] Compound key caching to avoid struct boxing overhead
- [ ] `IServiceProvider` and `IServiceScopeFactory` registration detection and rejection