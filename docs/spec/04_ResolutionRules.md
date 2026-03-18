# Module-Aware ServiceCollection — Resolution Rules

## What This Document Covers

Complete decision trees for every resolution path. Given a service type, a resolution context (module scope, root, shared), and a resolution method (`GetService`, `GetKeyedService`, `IEnumerable<T>`), this document specifies exactly what happens at every step.

These rules are the contract. If an implementation produces a different result for any input described here, it is a bug.

---

## Definitions

| Term | Meaning |
|---|---|
| **Module scope** | A scope created via `IModuleScopeFactory.CreateScope("moduleName")`. Has a module identity. |
| **Sub-scope** | A scope created via `CreateScope()` from within a module scope. Inherits parent's module identity. |
| **Root provider** | The `IServiceProvider` returned by `Build()`. Microsoft's provider. No module identity. |
| **Module-scoped type** | A service type that exists in `ModuleRegistrationMetadata`. At least one module registered it. |
| **Shared type** | A service type NOT in `ModuleRegistrationMetadata`. Registered in shared context (SetModule null). |
| **Compound key** | `ModuleServiceKey(moduleName, originalKey)`. The actual key stored in Microsoft's container. |
| **Original key** | The key the library provided via `AddKeyed*`. Null for non-keyed registrations. |

---

## Decision Tree 1: GetService(Type serviceType)

Called when library code uses standard constructor injection (`IFoo foo`) or explicit `GetService<IFoo>()`.

```
GetService(Type serviceType)
│
├─ serviceType == typeof(IServiceProvider) ?
│  │
│  YES ──► return this
│          │
│          WHY: Injected IServiceProvider must stay module-aware.
│               Returning _inner would lose module context for
│               all subsequent GetService calls from that reference.
│
│  NO
│  │
│  ▼
├─ serviceType == typeof(IServiceScopeFactory) ?
│  │
│  YES ──► return new ModuleScopeServiceFactory(
│          │   _moduleName,
│          │   _inner,
│          │   _metadata
│          │ )
│          │
│          WHY: CreateScope() from within a module scope must
│               produce child scopes that inherit module context.
│
│  NO
│  │
│  ▼
├─ serviceType is IEnumerable<T> ?
│  │  (serviceType.IsGenericType &&
│  │   serviceType.GetGenericTypeDefinition() == typeof(IEnumerable<>))
│  │
│  YES ──► Go to Decision Tree 3: ResolveEnumerable
│
│  NO
│  │
│  ▼
├─ _metadata.IsModuleScoped(serviceType) ?
│  │
│  YES ──► compoundKey = ModuleServiceKey(_moduleName, null)
│  │       return _keyedInner.GetKeyedService(serviceType, compoundKey)
│  │       │
│  │       WHY: Type has module-specific registrations. Non-keyed
│  │            resolution maps to compound key with null original key.
│  │
│  NO
│  │
│  ▼
└─ return _inner.GetService(serviceType)
   │
   WHY: Type is shared. Standard non-keyed resolution
        from Microsoft's provider.
```

### Trace Examples

**Example 1: Module-scoped type, non-keyed**

```
Context: Mail module scope
Call:    GetService(typeof(IMessageRenderer))

Step 1: typeof(IServiceProvider)?       → NO
Step 2: typeof(IServiceScopeFactory)?   → NO
Step 3: IEnumerable<>?                  → NO
Step 4: IsModuleScoped(IMessageRenderer)? → YES
Step 5: compoundKey = ("mail", null)
Step 6: _keyedInner.GetKeyedService(IMessageRenderer, ("mail", null))

Result: MailMessageRenderer ✅
```

**Example 2: Shared type**

```
Context: Mail module scope
Call:    GetService(typeof(ILogger))

Step 1: typeof(IServiceProvider)?       → NO
Step 2: typeof(IServiceScopeFactory)?   → NO
Step 3: IEnumerable<>?                  → NO
Step 4: IsModuleScoped(ILogger)?        → NO
Step 5: _inner.GetService(ILogger)

Result: AppLogger (shared singleton) ✅
```

**Example 3: IServiceProvider self-reference**

```
Context: Mail module scope
Call:    GetService(typeof(IServiceProvider))

Step 1: typeof(IServiceProvider)?       → YES
Step 2: return this (ModuleServiceProvider for "mail")

Result: ModuleServiceProvider ✅

Subsequent call from returned provider:
  provider.GetService(typeof(IMessageRenderer))
  → Same decision tree
  → Same module context "mail"
  → compound key ("mail", null)
  → Returns MailMessageRenderer ✅
```

---

## Decision Tree 2: GetKeyedService(Type serviceType, object? serviceKey)

Called when library code uses `[FromKeyedServices(X)]` attribute or explicit `GetKeyedService<IFoo>(key)`.

```
GetKeyedService(Type serviceType, object? serviceKey)
│
├─ _metadata.IsModuleScoped(serviceType) ?
│  │
│  YES ──► compoundKey = ModuleServiceKey(_moduleName, serviceKey)
│  │       return _keyedInner.GetKeyedService(serviceType, compoundKey)
│  │       │
│  │       WHY: Library's key must be preserved but scoped to this
│  │            module. Compound key combines both. Library asked for
│  │            key "Local", we look up ("mail", "Local").
│  │
│  NO
│  │
│  ▼
└─ return _keyedInner.GetKeyedService(serviceType, serviceKey)
   │
   WHY: Type is not module-scoped. Library's key used as-is.
        Shared keyed registration. Direct passthrough.
```

### Why Keyed Resolution Is Also Intercepted

Without interception, a library's `[FromKeyedServices(StorageType.Local)]` would ask Microsoft's container for key `StorageType.Local`. But we stored it as `("mail", StorageType.Local)`. The library's key alone can't find it.

```
WITHOUT interception (broken):

  Library asks:    GetKeyedService(IStorage, StorageType.Local)
  Container has:   IStorage keyed ("mail", StorageType.Local)
  Lookup key:      StorageType.Local
  Match:           NONE
  Result:          null → 💥


WITH interception (correct):

  Library asks:    GetKeyedService(IStorage, StorageType.Local)
  We intercept:    compound = ("mail", StorageType.Local)
  We delegate:     GetKeyedService(IStorage, ("mail", StorageType.Local))
  Container has:   IStorage keyed ("mail", StorageType.Local)
  Match:           LocalStorage
  Result:          LocalStorage ✅
```

### Trace Examples

**Example 1: Keyed resolution within module scope**

```
Context: Mail module scope
Call:    GetKeyedService(typeof(IStorage), StorageType.Local)

Step 1: IsModuleScoped(IStorage)?   → YES
Step 2: compoundKey = ("mail", StorageType.Local)
Step 3: _keyedInner.GetKeyedService(IStorage, ("mail", StorageType.Local))

Result: LocalStorage ✅
```

**Example 2: Same key, different module scope**

```
Context: Chat module scope
Call:    GetKeyedService(typeof(IStorage), StorageType.Local)

Step 1: IsModuleScoped(IStorage)?   → YES
Step 2: compoundKey = ("chat", StorageType.Local)
Step 3: _keyedInner.GetKeyedService(IStorage, ("chat", StorageType.Local))

Result: ChatLocalStorage ✅

Same [FromKeyedServices(StorageType.Local)].
Different scope. Different result.
Library code identical in both modules.
```

**Example 3: Keyed resolution of shared type**

```
Context: Mail module scope
Call:    GetKeyedService(typeof(ICache), CacheRegion.Global)

Step 1: IsModuleScoped(ICache)?     → NO (registered in shared context)
Step 2: _keyedInner.GetKeyedService(ICache, CacheRegion.Global)
        Direct passthrough, no compound key.

Result: GlobalCache ✅
```

---

## Decision Tree 3: ResolveEnumerable(Type serviceType)

Called when `GetService` receives `IEnumerable<T>`. Must aggregate across all modules and all original keys.

```
ResolveEnumerable(typeof(IEnumerable<T>))
│
├─ Step 1: Extract elementType from IEnumerable<T>
│          Example: IEnumerable<IStorage> → elementType = IStorage
│
├─ Step 2: _metadata.IsModuleScoped(elementType) ?
│  │
│  NO ──► return _inner.GetService(typeof(IEnumerable<T>))
│         │
│         WHY: No module registrations. Standard Microsoft resolution.
│              Returns all non-keyed registrations of T.
│
│  YES
│  │
│  ▼
├─ Step 3: modules = _metadata.GetModuleKeys(elementType)
│          Example: { "mail", "chat", "calendar" }
│
├─ Step 4: results = empty list
│
├─ Step 5: FOR EACH module IN modules
│  │
│  ├─ Step 5a: originalKeys = _metadata.GetOriginalKeys(elementType, module)
│  │           Example for "mail": { null, StorageType.Local, StorageType.Cloud }
│  │
│  ├─ Step 5b: FOR EACH originalKey IN originalKeys
│  │  │
│  │  ├─ compoundKey = ModuleServiceKey(module, originalKey)
│  │  │
│  │  ├─ service = _keyedInner.GetKeyedService(elementType, compoundKey)
│  │  │
│  │  └─ IF service != null → results.Add(service)
│  │
│  └─ (next module)
│
├─ Step 6: Collect shared (non-keyed) registrations
│          shared = _inner.GetService(typeof(IEnumerable<T>))
│          IF shared has items → results.AddRange(shared)
│
├─ Step 7: Convert to typed array
��          Array.CreateInstance(elementType, results.Count)
│          Copy results into array
│
└─ return typed array
```

### Trace Example: IEnumerable\<IStorage\>

**Registrations:**

```
Module "mail":
  AddSingleton<IStorage, MailDefaultStorage>()                      → ("mail", null)
  AddKeyedSingleton<IStorage, LocalStorage>(StorageType.Local)      → ("mail", StorageType.Local)
  AddKeyedSingleton<IStorage, CloudStorage>(StorageType.Cloud)      → ("mail", StorageType.Cloud)

Module "chat":
  AddSingleton<IStorage, ChatDefaultStorage>()                      → ("chat", null)
  AddKeyedSingleton<IStorage, ChatLocalStorage>(StorageType.Local)  → ("chat", StorageType.Local)

Shared:
  AddSingleton<IStorage, FallbackStorage>()                         → (non-keyed)
```

**Resolution trace:**

```
GetService(typeof(IEnumerable<IStorage>))
  → ResolveEnumerable

Step 1: elementType = IStorage

Step 2: IsModuleScoped(IStorage)? YES

Step 3: modules = { "mail", "chat" }

Step 4: results = []

Step 5: Module "mail"
        originalKeys = { null, StorageType.Local, StorageType.Cloud }

        compound ("mail", null)              → MailDefaultStorage   → add ✅
        compound ("mail", StorageType.Local) → LocalStorage         → add ✅
        compound ("mail", StorageType.Cloud) → CloudStorage         → add ✅

        Module "chat"
        originalKeys = { null, StorageType.Local }

        compound ("chat", null)              → ChatDefaultStorage   → add ✅
        compound ("chat", StorageType.Local) → ChatLocalStorage     → add ✅

Step 6: Shared
        _inner.GetService(IEnumerable<IStorage>) → [FallbackStorage]
        → add ✅

Step 7: Convert to typed array

Result: [
  MailDefaultStorage,       ← mail, null
  LocalStorage,             ← mail, StorageType.Local
  CloudStorage,             ← mail, StorageType.Cloud
  ChatDefaultStorage,       ← chat, null
  ChatLocalStorage,         ← chat, StorageType.Local
  FallbackStorage           ← shared
] ✅
```

### Ordering

The aggregation order is:
1. Module registrations in module registration order (order of `SetModule` calls)
2. Within each module, original keys in registration order
3. Shared registrations last

**Note:** This order is deterministic within a single build but should not be relied upon for business logic. Microsoft's container does not guarantee keyed enumeration order across .NET versions.

---

## Decision Tree 4: GetRequiredService(Type serviceType)

```
GetRequiredService(Type serviceType)
│
├─ service = GetService(serviceType)
│            → Decision Tree 1
│
├─ service == null ?
│  │
│  YES ──► throw InvalidOperationException:
│          "No service for type '{serviceType}' registered
│           (module: {_moduleName}, compound key: [{_moduleName}])."
│
│  NO
│  │
│  ▼
└─ return service
```

**Error message includes module name.** Standard Microsoft DI says "No service for type IFoo." Ours says "No service for type IFoo (module: mail)." The developer immediately knows which module scope the resolution failed in.

---

## Decision Tree 5: GetRequiredKeyedService(Type serviceType, object? serviceKey)

```
GetRequiredKeyedService(Type serviceType, object? serviceKey)
│
├─ service = GetKeyedService(serviceType, serviceKey)
│            → Decision Tree 2
│
├─ service == null ?
│  │
│  YES ──► throw InvalidOperationException:
│          "No keyed service for type '{serviceType}'
│           with key '{serviceKey}' registered
│           (module: {_moduleName},
│            compound key: [{_moduleName}:{serviceKey}])."
│
│  NO
│  │
│  ▼
└─ return service
```

**Error message includes:**
- Service type
- Library's original key
- Module name
- The compound key that was actually looked up

This gives the developer everything: "I asked for `IStorage` with key `StorageType.Local` from module `mail`. The system looked up compound key `("mail", StorageType.Local)`. Nothing was registered with that compound key."

---

## Decision Tree 6: Sub-Scope Creation from Module Scope

When code inside a module scope calls `provider.CreateScope()`.

```
provider.CreateScope()
│
│  provider is ModuleServiceProvider
│
├─ Step 1: .NET internally calls
│          provider.GetService(typeof(IServiceScopeFactory))
│
├─ Step 2: ModuleServiceProvider.GetService intercepts
│          │
│          serviceType == typeof(IServiceScopeFactory)? YES
│          │
│          return new ModuleScopeServiceFactory(
│              _moduleName,     ← "mail"
│              _inner,
│              _metadata
│          )
│
├─ Step 3: .NET calls factory.CreateScope()
│
├─ Step 4: ModuleScopeServiceFactory.CreateScope()
│          │
│          ├─ innerScope = _inner.CreateScope()
│          │  └─ Microsoft creates real scope
│          │
│          └─ return new ModuleScopeWrapper(
│                 _moduleName,     ← "mail" INHERITED
│                 innerScope,
│                 _metadata
│             )
│
├─ Step 5: ModuleScopeWrapper.ServiceProvider
│          │
│          = new ModuleServiceProvider(
│                _moduleName,     ← "mail" STILL "mail"
│                innerScope.ServiceProvider,
│                _metadata
│            )
│
└─ Step 6: Library receives IServiceScope where
           .ServiceProvider is ModuleServiceProvider("mail")

           Module identity preserved    ✅
           Scoped services: FRESH       ✅
           Singletons: SHARED           ✅
           Module context: INHERITED    ✅
```

### Trace Example: Mail Creates Sub-Scope

```
Context: Inside MailSyncOrchestrator, resolved within Mail module scope
Code:    using var scope = _provider.CreateScope();
         var db = scope.ServiceProvider.GetRequiredService<IDBAdapter>();

Step 1: _provider is ModuleServiceProvider("mail")
Step 2: .NET calls _provider.GetService(typeof(IServiceScopeFactory))
Step 3: Intercepted → returns ModuleScopeServiceFactory("mail")
Step 4: .NET calls factory.CreateScope()
Step 5: ModuleScopeServiceFactory:
          _inner.CreateScope() → Microsoft creates standard scope
          Wraps with ModuleScopeWrapper("mail", standardScope, metadata)
Step 6: ModuleScopeWrapper.ServiceProvider = ModuleServiceProvider("mail", ...)

Resolution within sub-scope:
  scope.ServiceProvider.GetRequiredService<IDBAdapter>()
  → ModuleServiceProvider("mail").GetService(typeof(IDBAdapter))
  → IsModuleScoped? YES
  → compound ("mail", null)
  → Microsoft's SCOPED provider: new scope = fresh instance
  → Returns FRESH SQLiteDBAdapter ✅
  → Different instance from parent scope's IDBAdapter ✅
  → Same module context "mail" ✅

Dispose:
  scope.Dispose()
  → ModuleScopeWrapper.Dispose()
  → innerScope.Dispose()
  → SQLiteDBAdapter.Dispose() called    ✅
  → Singletons NOT disposed             ✅
  → Parent scope's IDBAdapter NOT affected ✅
```

---

## Decision Tree 7: Resolution from Root Provider (No Module Context)

When code resolves from the root `IServiceProvider` (returned by `Build()`) without creating a module scope.

```
rootProvider.GetService(typeof(IFoo))
│
│  rootProvider is Microsoft's IServiceProvider
│  NOT ModuleServiceProvider
│  No module identity
│
├─ IFoo registered as SHARED (non-keyed)?
│  │
│  YES ──► rootProvider.GetService(IFoo) → shared implementation ✅
│
├─ IFoo registered as MODULE-SCOPED (compound-keyed only)?
│  │
│  YES ──► No non-keyed IFoo exists in container
│          rootProvider.GetService(IFoo) → null
│          rootProvider.GetRequiredService(IFoo) → throws
│          │
│          WHY: Module registrations are stored with compound keys.
│               Root provider has no module context to construct
│               the compound key. It can't know which module's
│               IFoo you want.
│
└─ To resolve module-scoped services from root:

   var scopeFactory = rootProvider
       .GetRequiredService<IModuleScopeFactory>();
       // IModuleScopeFactory is a singleton, registered by Build()
       // Resolvable from root ✅

   using var scope = scopeFactory.CreateScope("mail");
       // Creates ModuleScope with ModuleServiceProvider("mail")

   var foo = scope.ServiceProvider
       .GetRequiredService<IFoo>();
       // Now resolved through ModuleServiceProvider
       // compound key ("mail", null) → MailFoo ✅
```

### The Singleton Edge Case

```
// MailService is registered as Singleton (module "mail")
// Microsoft's root provider creates it (singletons created at root)
// Constructor receives IServiceProvider

public class MailService
{
    public MailService(IServiceProvider provider)
    {
        // provider is Microsoft's root provider
        // NOT ModuleServiceProvider
        //
        // provider.GetService<IMessageRenderer>()
        //   → No non-keyed IMessageRenderer exists
        //   → Returns null
        //   → 💥
        //
        // WHY: Singletons are created by root.
        //      Root has no module context.
        //      Module-scoped services unreachable.
    }
}

// CORRECT pattern:

public class MailService
{
    private readonly IModuleScopeFactory _scopeFactory;

    public MailService(IModuleScopeFactory scopeFactory)
    {
        // IModuleScopeFactory is a singleton
        // Registered by Build()
        // Resolvable from root ✅
        _scopeFactory = scopeFactory;
    }

    public void DoWork()
    {
        using var scope = _scopeFactory.CreateScope("mail");
        var renderer = scope.ServiceProvider
            .GetRequiredService<IMessageRenderer>();
        // ModuleServiceProvider("mail")
        // compound key ("mail", null)
        // → MailMessageRenderer ✅
    }
}
```

**Rule: Singletons that need module-scoped services MUST inject `IModuleScopeFactory`, not `IServiceProvider`.**

---

## Resolution Context Matrix

Complete matrix of what resolves where.

```
┌────────────────────────┬──────────────────────┬──────────────────────┬──────────────────────┬──────────────────────┐
│ What is being resolved │ Module Scope "mail"  │ Sub-Scope of "mail"  │ Root Provider        │ Module Scope "chat"  │
├────────────────────────┼──────────────────────┼──────────────────────┼──────────────────────┼──────────────────────┤
│                        │                      │                      │                      │                      │
│ Shared non-keyed       │ _inner.GetService    │ _inner.GetService    │ rootProvider          │ _inner.GetService    │
│ (ILogger)              │ → AppLogger          │ → AppLogger          │ .GetService           │ → AppLogger          │
│                        │ (singleton, shared)  │ (same instance)      │ → AppLogger           │ (same instance)      │
│                        │                      │                      │                      │                      │
├────────────────────────┼──────────────────────┼──────────────────────┼──────────────────────┼──────────────────────┤
│                        │                      │                      │                      │                      │
│ Shared keyed           │ _keyedInner          │ _keyedInner          │ rootProvider           │ _keyedInner          │
│ (ICache, Global)       │ .GetKeyedService     │ .GetKeyedService     │ .GetKeyedService      │ .GetKeyedService     │
│                        │ → GlobalCache        │ → GlobalCache        │ → GlobalCache         │ → GlobalCache        │
│                        │ (passthrough)        │ (same instance)      │                      │ (same instance)      │
│                        │                      │                      │                      │                      │
├────────────────────────┼──────────────────────┼──────────────────────┼──────────────────────┼──────────────────────┤
│                        │                      │                      │                      │                      │
│ Module non-keyed       │ compound             │ compound             │ null                 │ compound             │
│ (IMessageRenderer)     │ ("mail", null)       │ ("mail", null)       │ (no module context)  │ ("chat", null)       │
│                        │ → MailMsgRenderer    │ → MailMsgRenderer    │ → NOT RESOLVABLE     │ → ChatMsgRenderer    │
│                        │                      │ (same for singleton) │                      │                      │
│                        │                      │                      │                      │                      │
├────────────────────────┼──────────────────────┼──────────────────────┼──────────────────────┼──────────────────────┤
│                        │                      │                      │                      │                      │
│ Module keyed           │ compound             │ compound             │ null                 │ compound             │
│ (IStorage, Local)      │ ("mail", Local)      │ ("mail", Local)      │ (no module context)  │ ("chat", Local)      │
│                        │ → LocalStorage       │ → LocalStorage       │ → NOT RESOLVABLE     │ → ChatLocalStorage   │
│                        │                      │                      │                      │                      │
├────────────────────────┼──────────────────────┼──────────────────────┼──────────────────────┼──────────────────────┤
│                        │                      │                      │                      │                      │
│ Module scoped          │ compound             │ compound             │ null                 │ compound             │
│ (IDBAdapter, Scoped)   │ ("mail", null)       │ ("mail", null)       │ (no module context)  │ ("chat", null)       │
│                        │ → instance A         │ → instance B (FRESH) │ → NOT RESOLVABLE     │ → instance C         │
│                        │                      │                      │                      │                      │
├────────────────────────┼──────────────────────┼──────────────────────┼──────────────────────┼──────────────────────┤
│                        │                      │                      │                      │                      │
│ IEnumerable            │ All modules ×        │ Same aggregation     │ Non-keyed only       │ Same aggregation     │
│ <INotifHandler>        │ all keys + shared    │ (all modules)        │ (module-keyed not    │ (all modules)        │
│                        │                      │                      │  accessible)         │                      │
│                        │                      │                      │                      │                      │
├────────────────────────┼──────────────────────┼──────────────────────┼──────────────────────┼──────────────────────┤
│                        │                      │                      │                      │                      │
│ IServiceProvider       │ return this          │ return this          │ Microsoft's root     │ return this          │
│                        │ (ModuleServiceProv   │ (ModuleServiceProv   │ provider             │ (ModuleServiceProv   │
│                        │  for "mail")         │  for "mail")         │ (no module context)  │  for "chat")         │
│                        │                      │                      │                      │                      │
├────────────────────────┼──────────────────────┼──────────────────────┼──────────────────────┼──────────────────────┤
│                        │                      │                      │                      │                      │
│ IServiceScopeFactory   │ ModuleScopeService   │ ModuleScopeService   │ Microsoft's standard │ ModuleScopeService   │
│                        │ Factory("mail")      │ Factory("mail")      │ scope factory        │ Factory("chat")      │
│                        │                      │                      │                      │                      │
└────────────────────────┴──────────────────────┴──────────────────────┴──────────────────────┴──────────────────────┘
```

---

## Lifetime Behavior Through Module Scopes

How each lifetime behaves across module scopes, sub-scopes, and root.

### Singleton

```
Created by:   Root provider (Microsoft's)
Stored in:    Root container
Disposed when: Root container disposed (app exit)

Same instance across ALL scopes:

  Root Provider
    │
    └── creates singleton ONCE (on first resolve)
        │
        ├── Mail Scope ─────── same instance
        │   ├── Sub-Scope 1 ── same instance
        │   └── Sub-Scope 2 ── same instance
        │
        ├── Chat Scope ─────── same instance
        │   └── Sub-Scope 1 ── same instance
        │
        └── Root direct ────── same instance

  Total instances: 1
```

### Scoped

```
Created by:   The scope that first resolves it
Stored in:    That scope's service provider
Disposed when: That scope is disposed

Different instance per scope:

  Mail Scope
    │
    └── resolves IDBAdapter → creates instance A
        │
        ├── Sub-Scope 1
        │   └── resolves IDBAdapter → creates instance B (FRESH)
        │       └── Sub-Scope 1 disposed → B.Dispose() ✅
        │
        └── Sub-Scope 2
            └── resolves IDBAdapter → creates instance C (FRESH)
                └── Sub-Scope 2 disposed → C.Dispose() ✅
        │
        └── Mail Scope disposed → A.Dispose() ✅

  Chat Scope
    │
    └── resolves IDBAdapter → creates instance D (FRESH, different module)
        └── Chat Scope disposed → D.Dispose() ✅

  Total instances: 4 (A, B, C, D — one per scope)
```

### Transient

```
Created by:   Every resolution call
Stored in:    Not tracked by container
Disposed when: Consumer responsible (or scope tracks IDisposable)

New instance per resolution:

  Mail Scope
    │
    ├── GetService<IFoo>() → instance 1
    ├── GetService<IFoo>() → instance 2 (different)
    │
    └── Sub-Scope
        ├── GetService<IFoo>() → instance 3 (different)
        └── GetService<IFoo>() → instance 4 (different)

  Total instances: 4 (one per call, regardless of scope)
```

### Lifetime + Module Context Interaction

```
┌──────────────────────────────────────────────────────────────────┐
│                                                                  │
│  Lifetime determines: WHEN a new instance is created             │
│  Module context determines: WHICH implementation is selected     │
│                                                                  │
│  They are independent axes:                                      │
│                                                                  │
│                    Singleton    Scoped       Transient            │
│                    ─────────    ──────       ─────────            │
│  Mail scope:       Mail impl   Mail impl    Mail impl            │
│                    (1 total)   (1 per scope) (1 per call)        │
│                                                                  │
│  Chat scope:       Chat impl   Chat impl    Chat impl            │
│                    (1 total)   (1 per scope) (1 per call)        │
│                                                                  │
│  Shared:           Shared impl Shared impl  Shared impl          │
│                    (1 total)   (1 per scope) (1 per call)        │
│                                                                  │
│  Module context selects the row.                                 │
│  Lifetime selects the column.                                    │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

---

## Error Messages

Every resolution failure should include module context for debugging.

```
┌─────────────────────────────────┬──────────────────────────────────────────────────────┬─────────────────────────────────────────────────────────────────────────────────┐
│ Scenario                        │ Standard Microsoft Error                             │ Our Enhanced Error                                                            │
├─────────────────────────────────┼──────────────────────────────────────────────────────┼─────────────────────────────────────────────────────────────────────────────────┤
│                                 │                                                      │                                                                               │
│ Missing non-keyed service       │ "No service for type 'IFoo'                          │ "No service for type 'IFoo' registered                                        │
│                                 │  has been registered."                               │  (module: mail, compound key: [mail])."                                       │
│                                 │                                                      │                                                                               │
├─────────────────────────────────┼──────────────────────────────────────────────────────┼─────────────────────────────────────────────────────────────────────────────────┤
│                                 │                                                      │                                                                               │
│ Missing keyed service           │ "No service for type 'IFoo' with key 'Local'         │ "No service for type 'IFoo' with key 'Local' registered                       │
│                                 │  has been registered."                               │  (module: mail, compound key: [mail:Local])."                                 │
│                                 │                                                      │                                                                               │
├─────────────────────────────────┼──────────────────────────────────────────────────────┼─────────────────────────────────────────────────────────────────────────────────┤
│                                 │                                                      │                                                                               │
│ Module-scoped type from root    │ "No service for type 'IFoo'                          │ "No service for type 'IFoo' has been registered.                              │
│ (no module context)             │  has been registered."                               │  Note: IFoo has module-scoped registrations from                               │
│                                 │                                                      │  modules [mail, chat]. Use IModuleScopeFactory                                │
│                                 │                                                      │  .CreateScope(moduleName) to resolve."                                        │
│                                 │                                                      │                                                                               │
├─────────────────────────────────┼──────────────────────────────────────────────────────┼─────────────────────────────────────────────────────────────────────────────────┤
│                                 │                                                      │                                                                               │
│ Wrong module scope              │ (would just return wrong implementation silently)     │ N/A — module scope always resolves its own module's registration.              │
│                                 │                                                      │ If the module didn't register IFoo, compound key lookup returns null,          │
│                                 │                                                      │ and GetRequired throws with module name in error.                             │
│                                 │                                                      │                                                                               │
└─────────────────────────────────┴──────────────────────────────────────────────────────┴─────────────────────────────────────────────────────────────────────────────────┘
```

**Note on root provider errors:** When resolving a module-scoped type from root fails, the enhanced error message requires `ModuleRegistrationMetadata` to be accessible. Since metadata is registered as a singleton, the root provider CAN resolve it. A custom `GetRequiredService` wrapper at the root level can check metadata and provide the enhanced message.

---

## Resolution Rules Summary

| Rule | Condition | Action |
|---|---|---|
| R1 | `GetService(IServiceProvider)` | Return `this` (preserve module context) |
| R2 | `GetService(IServiceScopeFactory)` | Return module-aware factory (preserve context in sub-scopes) |
| R3 | `GetService(IEnumerable<T>)` where T is module-scoped | Aggregate: all modules × all original keys + shared |
| R4 | `GetService(IEnumerable<T>)` where T is shared | Delegate to Microsoft's `_inner.GetService` |
| R5 | `GetService(T)` where T is module-scoped | Compound key `(_moduleName, null)` → keyed resolution |
| R6 | `GetService(T)` where T is shared | Delegate to Microsoft's `_inner.GetService` |
| R7 | `GetKeyedService(T, key)` where T is module-scoped | Compound key `(_moduleName, key)` → keyed resolution |
| R8 | `GetKeyedService(T, key)` where T is shared | Delegate to Microsoft's `_keyedInner.GetKeyedService` |
| R9 | `GetRequiredService(T)` | `GetService(T)` + throw with module context if null |
| R10 | `GetRequiredKeyedService(T, key)` | `GetKeyedService(T, key)` + throw with module context if null |
| R11 | Any resolution from root provider for module-scoped type | Returns null / throws. Module context required. Use `IModuleScopeFactory`. |
| R12 | Sub-scope creation from module scope | New scope inherits module name. Scoped services fresh. Singletons shared. |
| R13 | Singleton IServiceProvider injection | Root provider (Microsoft's), NOT module-aware. Use `IModuleScopeFactory` instead. |