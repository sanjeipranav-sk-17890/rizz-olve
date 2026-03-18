# Module-Aware ServiceCollection — API Contract

## What This Document Covers

Complete public API surface with method signatures, XML documentation, parameter constraints, return types, exception specifications, and usage examples. Internal types are documented at a lighter level for implementers.

---

## Thread Safety Model

| Phase | Guarantee |
|---|---|
| **Registration** (Add, SetModule, ProtectType, Build) | Single-threaded only. No concurrent calls. |
| **Resolution** (GetService, GetKeyedService) | Thread-safe. Concurrent calls from multiple threads. |
| **IModuleScopeFactory.CreateScope** | Thread-safe. Concurrent scope creation allowed. |
| **IModuleScope.Dispose** | NOT thread-safe with concurrent use of the same scope instance. |

---

## 1. ModuleServiceKey

**Assembly:** ZCommon.Core.IOC
**Namespace:** `ZCommon.DependencyInjection`

### Summary

Compound key combining a module name with the library's original key. Used internally as the actual service key stored in Microsoft's container. Libraries never construct or inspect this type directly.

### Declaration

```csharp
/// <summary>
/// Compound key that wraps a module name and the library's original keyed-service key.
/// Two registrations with different <see cref="ModuleName"/> values never collide,
/// even when the <see cref="OriginalKey"/> is identical.
/// </summary>
public readonly struct ModuleServiceKey : IEquatable<ModuleServiceKey>
```

---

### Properties

#### ModuleName

```csharp
/// <summary>
/// The module that owns this registration.
/// </summary>
public string ModuleName { get; }
```

| Aspect | Detail |
|---|---|
| Type | `string` |
| Nullable | Never null. Constructor enforces non-null. |

#### OriginalKey

```csharp
/// <summary>
/// The key the library originally supplied via <c>AddKeyed*</c>, or <c>null</c>
/// for registrations made through non-keyed <c>Add*</c> methods.
/// </summary>
public object? OriginalKey { get; }
```

| Aspect | Detail |
|---|---|
| Type | `object?` |
| Nullable | `null` when the library used a non-keyed registration (`AddSingleton`, not `AddKeyedSingleton`). |

---

### Constructor

```csharp
/// <summary>
/// Creates a compound key for the given module and optional original key.
/// </summary>
/// <param name="moduleName">Module name. Must not be null.</param>
/// <param name="originalKey">
/// The library's original key, or <c>null</c> for non-keyed registrations.
/// </param>
/// <exception cref="ArgumentNullException">
/// <paramref name="moduleName"/> is <c>null</c>.
/// </exception>
public ModuleServiceKey(string moduleName, object? originalKey)
```

| Parameter | Type | Constraints | Null behavior |
|---|---|---|---|
| `moduleName` | `string` | Non-null, non-empty | Throws `ArgumentNullException` |
| `originalKey` | `object?` | Any value or null | `null` represents a non-keyed registration |

**Thread safety:** Immutable value type. Safe to use from any thread after construction.

---

### Equals (IEquatable)

```csharp
/// <summary>
/// Determines equality based on both <see cref="ModuleName"/> and
/// <see cref="OriginalKey"/>.
/// </summary>
public bool Equals(ModuleServiceKey other)
```

| Returns | Condition |
|---|---|
| `true` | `ModuleName` ordinal-equals AND `OriginalKey` structurally equals |
| `false` | Otherwise |

**Equality semantics:**
- `("mail", StorageType.Local)` ≠ `("chat", StorageType.Local)` — different modules
- `("mail", StorageType.Local)` ≠ `("mail", StorageType.Cloud)` — different original keys
- `("mail", null)` ≠ `("mail", StorageType.Local)` — null vs non-null original key

### Equals (object)

```csharp
/// <summary>
/// Returns <c>true</c> only when <paramref name="obj"/> is a
/// <see cref="ModuleServiceKey"/> and both fields match.
/// </summary>
public override bool Equals(object? obj)
```

| Returns | Condition |
|---|---|
| `true` | `obj` is `ModuleServiceKey` and fields match |
| `false` | Otherwise (including `null`) |

### GetHashCode

```csharp
/// <summary>
/// Hash code derived from both <see cref="ModuleName"/> and <see cref="OriginalKey"/>.
/// </summary>
public override int GetHashCode()
    => HashCode.Combine(ModuleName, OriginalKey);
```

### ToString

```csharp
/// <summary>
/// Returns a diagnostic string: <c>[moduleName:originalKey]</c> or <c>[moduleName]</c>
/// when <see cref="OriginalKey"/> is null.
/// </summary>
public override string ToString()
    => OriginalKey != null
        ? $"[{ModuleName}:{OriginalKey}]"
        : $"[{ModuleName}]";
```

---

### Example Usage

```csharp
// Typically constructed internally by ModuleServiceCollection.
// Shown here for illustration only — libraries never create these.
var key = new ModuleServiceKey("mail", null);           // non-keyed mail registration
var keyed = new ModuleServiceKey("mail", StorageType.Local); // keyed mail registration

Console.WriteLine(key);    // [mail]
Console.WriteLine(keyed);  // [mail:Local]

// Equality
Debug.Assert(key != keyed);
Debug.Assert(key == new ModuleServiceKey("mail", null));
```

**Related behaviors:** B-REG-1, B-REG-2 (compound key creation during registration)

---

## 2. IModuleServiceCollection

**Assembly:** ZCommon.Core.IOC
**Namespace:** `ZCommon.DependencyInjection`

### Summary

Extended service collection that intercepts standard `IServiceCollection.Add()` calls, converts module-context registrations to compound-keyed registrations, and enforces guardrails. This is the primary registration-time API used by the host's composition root.

### Declaration

```csharp
/// <summary>
/// A service collection that supports module-aware registration.
/// Extends <see cref="IServiceCollection"/> so libraries can use standard
/// <c>AddSingleton</c>, <c>AddScoped</c>, <c>AddTransient</c>, and <c>AddKeyed*</c>
/// methods without modification.
/// </summary>
public interface IModuleServiceCollection : IServiceCollection
```

**Thread safety:** All members are single-threaded only. Do not call any member concurrently.

---

### Property: CurrentModule

```csharp
/// <summary>
/// The name of the module currently being registered, or <c>null</c> if in shared context.
/// </summary>
string? CurrentModule { get; }
```

| Aspect | Detail |
|---|---|
| Returns | `string?` — current module name, or `null` for shared context |
| Default | `null` (shared context) at construction |

---

### Property: RegisteredModules

```csharp
/// <summary>
/// All module names that have been passed to <see cref="SetModule"/> (excluding null).
/// </summary>
IReadOnlySet<string> RegisteredModules { get; }
```

| Aspect | Detail |
|---|---|
| Returns | `IReadOnlySet<string>` — never null, may be empty |
| Content | Every non-null module name that has ever been set via `SetModule` |

---

### Method: SetModule

```csharp
/// <summary>
/// Sets the current module context. All subsequent <c>Add*</c> calls will be
/// auto-keyed under this module until the next <see cref="SetModule"/> call.
/// Pass <c>null</c> to return to shared context.
/// </summary>
/// <param name="moduleName">
/// The module name, or <c>null</c> for shared context. Must not be reused after
/// the module has been finalized (switched away from).
/// </param>
/// <exception cref="InvalidOperationException">
/// <paramref name="moduleName"/> was previously finalized.
/// See guardrail <strong>G-REG-3</strong>.
/// </exception>
void SetModule(string? moduleName);
```

| Parameter | Type | Constraints | Null behavior |
|---|---|---|---|
| `moduleName` | `string?` | Must not be a previously finalized module name | `null` switches to shared context; finalizes the current module if non-null |

| Returns | — |
|---|---|
| `void` | — |

| Exception | Condition | Guardrail |
|---|---|---|
| `InvalidOperationException` | `moduleName` is non-null and was previously set then switched away from | G-REG-3 |

**Side effects:**
1. If `CurrentModule` was non-null, it is added to the finalized set (cannot be reopened).
2. `moduleName` (if non-null) is added to `RegisteredModules`.

**Example:**

```csharp
var services = new ModuleServiceCollection();

services.SetModule("mail");
// ... register Mail services ...

services.SetModule("chat");
// ... register Chat services ...

services.SetModule(null);
// Back to shared context

services.SetModule("mail"); // THROWS InvalidOperationException (G-REG-3)
```

**Related behaviors:** B-REG-8 (module name reuse)

---

### Method: ProtectType\<T\>

```csharp
/// <summary>
/// Marks a service type as protected. Any attempt to register this type from
/// a non-null module context will throw. Only the host (shared context) may
/// register protected types.
/// </summary>
/// <typeparam name="T">The service type to protect.</typeparam>
void ProtectType<T>();
```

| Type Parameter | Constraints |
|---|---|
| `T` | None (any type) |

| Returns | — |
|---|---|
| `void` | — |

**Side effects:** Adds `typeof(T)` to the internal protected-types set. Subsequent module-context registrations of `T` will throw.

**Example:**

```csharp
services.ProtectType<ILogger>();
services.ProtectType<IAppConfig>();

services.SetModule(null);
services.AddSingleton<ILogger, AppLogger>(); // OK — shared context

services.SetModule("mail");
services.AddSingleton<ILogger, MailLogger>(); // THROWS InvalidOperationException (G-REG-1)
```

**Related behaviors:** B-REG-5 (protected type violation)

---

### Method: Build

```csharp
/// <summary>
/// Validates all registrations, registers infrastructure singletons
/// (<see cref="ModuleRegistrationMetadata"/>, <see cref="IModuleScopeFactory"/>),
/// and builds the final <see cref="IServiceProvider"/>.
/// </summary>
/// <returns>
/// A fully configured <see cref="IServiceProvider"/> with module-aware resolution.
/// Never null.
/// </returns>
/// <exception cref="InvalidOperationException">
/// A non-auto-keyed registration uses a registered module name as its explicit key.
/// See guardrail <strong>G-BUILD-1</strong>.
/// </exception>
IServiceProvider Build();
```

| Returns | Detail |
|---|---|
| `IServiceProvider` | The built service provider. Never null. |

| Exception | Condition | Guardrail |
|---|---|---|
| `InvalidOperationException` | An explicit keyed registration uses a string key that matches a registered module name | G-BUILD-1 |

**Build steps:**
1. Validate: no non-auto-keyed descriptor uses a registered module name as its key.
2. Create `ModuleRegistrationMetadata` from internal tracking state (deep copy).
3. Register metadata as singleton.
4. Register `ModuleScopeFactory` as singleton `IModuleScopeFactory`.
5. Call `BuildServiceProvider(new ServiceProviderOptions { ValidateScopes = true, ValidateOnBuild = true })`.
6. Return the built `IServiceProvider`.

**Example:**

```csharp
var services = new ModuleServiceCollection();

services.ProtectType<ILogger>();
services.AddSingleton<ILogger, AppLogger>();

services.SetModule("mail");
services.AddSingleton<IMessageRenderer, MailMessageRenderer>();

services.SetModule("chat");
services.AddSingleton<IMessageRenderer, ChatMessageRenderer>();

services.SetModule(null);
IServiceProvider provider = services.Build();

// Use IModuleScopeFactory from the built provider
var scopeFactory = provider.GetRequiredService<IModuleScopeFactory>();
```

**Related behaviors:** B-BUILD-1 (reserved key validation), B-BUILD-2 (successful build)

---

### Method: HasModuleRegistration

```csharp
/// <summary>
/// Returns whether the given service type has been registered within the specified
/// module context. Used by <see cref="ModuleServiceCollectionExtensions"/> to
/// implement module-aware TryAdd behavior.
/// </summary>
/// <param name="serviceType">The service type to check.</param>
/// <param name="moduleName">The module name to check against.</param>
/// <returns><c>true</c> if <paramref name="serviceType"/> has at least one
/// registration under <paramref name="moduleName"/>; otherwise <c>false</c>.</returns>
bool HasModuleRegistration(Type serviceType, string moduleName);
```

| Parameter | Type | Constraints | Null behavior |
|---|---|---|---|
| `serviceType` | `Type` | Non-null | Throws `ArgumentNullException` |
| `moduleName` | `string` | Non-null | Throws `ArgumentNullException` |

| Returns | Detail |
|---|---|
| `bool` | `true` if at least one registration exists for the (type, module) pair |

**Example:**

```csharp
services.SetModule("mail");
services.AddSingleton<IMessageRenderer, MailMessageRenderer>();

bool registered = services.HasModuleRegistration(typeof(IMessageRenderer), "mail"); // true
bool other = services.HasModuleRegistration(typeof(IMessageRenderer), "chat");      // false
```

---

### Inherited: IServiceCollection.Add (intercepted)

When a `ServiceDescriptor` is added through the inherited `IServiceCollection` interface (e.g., via `AddSingleton`, `AddKeyedSingleton`), `ModuleServiceCollection` intercepts the call:

| Current Context | Descriptor Type | Behavior |
|---|---|---|
| `null` (shared) | Non-keyed | Pass-through to inner collection unchanged |
| `null` (shared) | Keyed | Pass-through to inner collection unchanged |
| Non-null (module) | Non-keyed | Converted to keyed with compound key `ModuleServiceKey(module, null)` |
| Non-null (module) | Keyed with key X | Converted to keyed with compound key `ModuleServiceKey(module, X)` |

**Exceptions on Add:**

| Exception | Condition | Guardrail |
|---|---|---|
| `InvalidOperationException` | Service type is protected AND `CurrentModule` is non-null | G-REG-1 |
| `InvalidOperationException` | Lifetime conflicts with existing registration for same (type, module, originalKey) triple | G-REG-2 |

**Related behaviors:** B-REG-1, B-REG-2, B-REG-3, B-REG-4, B-REG-5, B-REG-6, B-REG-7, B-REG-9

---

## 3. IModuleScopeFactory

**Assembly:** ZCommon.Core.IOC
**Namespace:** `ZCommon.DependencyInjection`

### Summary

Factory for creating module-aware scopes. Registered as a singleton during `Build()`. This is the primary runtime API for entering a module's resolution context.

### Declaration

```csharp
/// <summary>
/// Creates <see cref="IModuleScope"/> instances that provide module-aware
/// service resolution. Resolved from the root provider after
/// <see cref="IModuleServiceCollection.Build"/>.
/// </summary>
public interface IModuleScopeFactory
```

**Thread safety:** `CreateScope` is thread-safe. Multiple threads may create scopes concurrently.

---

### Method: CreateScope

```csharp
/// <summary>
/// Creates a new module scope for the specified module. Services resolved from
/// the scope's <see cref="IModuleScope.ServiceProvider"/> will use the module's
/// compound-keyed registrations for module-scoped types, and shared registrations
/// for everything else.
/// </summary>
/// <param name="moduleName">
/// The module to create a scope for. Must correspond to a module name that was
/// registered via <see cref="IModuleServiceCollection.SetModule"/>.
/// </param>
/// <returns>
/// A new <see cref="IModuleScope"/>. Never null. The caller is responsible for
/// disposing the scope.
/// </returns>
/// <exception cref="ArgumentNullException">
/// <paramref name="moduleName"/> is <c>null</c>.
/// </exception>
/// <exception cref="ArgumentException">
/// <paramref name="moduleName"/> is empty or whitespace.
/// </exception>
IModuleScope CreateScope(string moduleName);
```

| Parameter | Type | Constraints | Null behavior |
|---|---|---|---|
| `moduleName` | `string` | Non-null, non-empty. Should be a name that was registered via `SetModule`. | Throws `ArgumentNullException` |

| Returns | Detail |
|---|---|
| `IModuleScope` | A new disposable module scope. Never null. |

| Exception | Condition |
|---|---|
| `ArgumentNullException` | `moduleName` is `null` |
| `ArgumentException` | `moduleName` is empty or whitespace |

**Thread safety:** Thread-safe. May be called from multiple threads concurrently.

**Implementation steps:**
1. Call `rootProvider.CreateScope()` to get a standard `IServiceScope`.
2. Retrieve `ModuleRegistrationMetadata` from root provider.
3. Create `ModuleScope(moduleName, standardScope, metadata)`.
4. Return the scope.

**Example:**

```csharp
var scopeFactory = provider.GetRequiredService<IModuleScopeFactory>();

// Create module scopes — one per module
using var mailScope = scopeFactory.CreateScope("mail");
using var chatScope = scopeFactory.CreateScope("chat");

var mailRenderer = mailScope.ServiceProvider.GetService<IMessageRenderer>();
// Returns MailMessageRenderer

var chatRenderer = chatScope.ServiceProvider.GetService<IMessageRenderer>();
// Returns ChatMessageRenderer
```

**Related behaviors:** B-RES-1 (module-scoped resolution), B-RES-3 (shared type resolution)

---

## 4. IModuleScope

**Assembly:** ZCommon.Core.IOC
**Namespace:** `ZCommon.DependencyInjection`

### Summary

A disposable scope that knows its module identity. Exposes a module-aware `IServiceProvider` that transparently routes resolution to compound-keyed or shared registrations.

### Declaration

```csharp
/// <summary>
/// A scope bound to a specific module. Services resolved from
/// <see cref="ServiceProvider"/> are automatically routed to the module's
/// compound-keyed registrations for module-scoped types.
/// </summary>
public interface IModuleScope : IDisposable
```

**Thread safety:** The scope itself may be shared across threads for resolution (the inner `ServiceProvider` is thread-safe for reads). However, `Dispose` is NOT thread-safe with concurrent use of the same scope instance. Do not resolve services and dispose concurrently.

---

### Property: ModuleName

```csharp
/// <summary>
/// The module this scope is bound to.
/// </summary>
string ModuleName { get; }
```

| Aspect | Detail |
|---|---|
| Type | `string` |
| Nullable | Never null |

---

### Property: ServiceProvider

```csharp
/// <summary>
/// A module-aware service provider. <c>GetService</c> and <c>GetKeyedService</c>
/// calls are intercepted to resolve module-scoped types via compound keys.
/// Shared types are resolved via standard non-keyed resolution.
/// </summary>
IServiceProvider ServiceProvider { get; }
```

| Aspect | Detail |
|---|---|
| Type | `IServiceProvider` (runtime type: `ModuleServiceProvider`) |
| Nullable | Never null |
| Also implements | `IKeyedServiceProvider` (for `GetKeyedService` / `GetRequiredKeyedService`) |

**Resolution behavior of the returned provider:**

| Request | Module-scoped type? | Resolution |
|---|---|---|
| `GetService<IFoo>()` | Yes | `GetKeyedService(typeof(IFoo), new ModuleServiceKey(moduleName, null))` |
| `GetService<IFoo>()` | No | Standard `GetService` from inner provider |
| `GetKeyedService<IFoo>(key)` | Yes | `GetKeyedService(typeof(IFoo), new ModuleServiceKey(moduleName, key))` |
| `GetKeyedService<IFoo>(key)` | No | Standard `GetKeyedService(typeof(IFoo), key)` from inner provider |
| `GetService<IEnumerable<IFoo>>()` | Yes (any module) | Aggregates across all modules × all original keys + shared |
| `GetService<IEnumerable<IFoo>>()` | No | Standard `IEnumerable` resolution |
| `GetService<IServiceProvider>()` | — | Returns the `ModuleServiceProvider` itself (self-reference) |
| `GetService<IServiceScopeFactory>()` | — | Returns module-aware `ModuleScopeServiceFactory` |

**Related behaviors:** B-RES-1 through B-RES-8

---

### Method: CreateSubScope

```csharp
/// <summary>
/// Creates a child scope that inherits this scope's module context. Scoped services
/// in the sub-scope are fresh instances; singletons are shared with the root.
/// </summary>
/// <returns>
/// A new <see cref="IServiceScope"/> whose <see cref="IServiceScope.ServiceProvider"/>
/// is module-aware for the same module. Never null. Caller must dispose.
/// </returns>
IServiceScope CreateSubScope();
```

| Returns | Detail |
|---|---|
| `IServiceScope` | A module-aware sub-scope (runtime type: `ModuleScopeWrapper`). Never null. |

**Thread safety:** Thread-safe. Multiple sub-scopes may be created concurrently.

**Example:**

```csharp
using var mailScope = scopeFactory.CreateScope("mail");

// Create a sub-scope for a unit of work
using var subScope = mailScope.CreateSubScope();
var dbAdapter = subScope.ServiceProvider.GetService<IDBAdapter>();
// Resolves Mail's Scoped IDBAdapter — fresh instance, same module context
```

**Related behaviors:** B-RES-8 (sub-scope resolution)

---

### Method: Dispose (inherited from IDisposable)

```csharp
/// <summary>
/// Disposes the underlying service scope, releasing all scoped service instances.
/// </summary>
void Dispose();
```

**Thread safety:** NOT thread-safe with concurrent resolution on the same scope. Ensure all service usage has completed before disposing.

---

### Full Scope Lifecycle Example

```csharp
var provider = services.Build();
var scopeFactory = provider.GetRequiredService<IModuleScopeFactory>();

// Module entry point (e.g., during module initialization)
using var mailScope = scopeFactory.CreateScope("mail");
var sp = mailScope.ServiceProvider;

// Resolve module-scoped services
var renderer = sp.GetRequiredService<IMessageRenderer>();   // MailMessageRenderer (B-RES-1)
var logger = sp.GetRequiredService<ILogger>();                // Shared AppLogger (B-RES-3)

// Keyed resolution within module
var ksp = (IKeyedServiceProvider)sp;
var localStorage = ksp.GetKeyedService<IStorage>(StorageType.Local);  // Mail's LocalStorage (B-RES-2)

// Sub-scopes inherit module context
using var subScope = mailScope.CreateSubScope();
var scopedDb = subScope.ServiceProvider.GetService<IDBAdapter>(); // Fresh scoped instance (B-RES-8)

// IServiceScopeFactory also inherits module context
var innerFactory = sp.GetRequiredService<IServiceScopeFactory>();
using var innerScope = innerFactory.CreateScope();
var r2 = innerScope.ServiceProvider.GetService<IMessageRenderer>(); // Still MailMessageRenderer (B-RES-7)
```

---

## 5. ModuleServiceCollectionExtensions

**Assembly:** ZCommon.Core.IOC
**Namespace:** `ZCommon.DependencyInjection`

### Summary

Module-aware replacements for Microsoft's `TryAdd*` extension methods. Standard `TryAdd*` methods check for non-keyed registrations and cannot detect compound-keyed duplicates. These extensions correctly check module-context registrations.

### Declaration

```csharp
/// <summary>
/// Extension methods providing module-aware <c>TryAdd</c> behavior for
/// <see cref="IModuleServiceCollection"/>.
/// </summary>
public static class ModuleServiceCollectionExtensions
```

**Thread safety:** Single-threaded only (registration phase).

---

### Method: TryAddSingleton\<TService, TImpl\>

```csharp
/// <summary>
/// Adds a singleton registration for <typeparamref name="TService"/> only if no
/// registration for this type exists in the current module context (or shared context).
/// </summary>
/// <typeparam name="TService">The service type.</typeparam>
/// <typeparam name="TImpl">The implementation type.</typeparam>
/// <param name="services">The module service collection.</param>
public static void TryAddSingleton<TService, TImpl>(
    this IModuleServiceCollection services)
    where TService : class
    where TImpl : class, TService
```

| Type Parameter | Constraints |
|---|---|
| `TService` | `class` |
| `TImpl` | `class, TService` |

| Parameter | Type | Constraints | Null behavior |
|---|---|---|---|
| `services` | `IModuleServiceCollection` | Non-null | Throws `NullReferenceException` |

| Returns | — |
|---|---|
| `void` | — |

**Behavior:**
- If `CurrentModule` is `null` (shared): delegates to `Microsoft.Extensions.DependencyInjection.Extensions.ServiceCollectionDescriptorExtensions.TryAddSingleton<TService, TImpl>`.
- If `CurrentModule` is non-null: calls `HasModuleRegistration(typeof(TService), currentModule)`. If `false`, calls `AddSingleton<TService, TImpl>()`. If `true`, no-op.

**Example:**

```csharp
services.SetModule("mail");
services.AddSingleton<IMessageRenderer, MailMessageRenderer>();

// No-op — IMessageRenderer already registered for "mail"
services.TryAddSingleton<IMessageRenderer, FallbackRenderer>();

// Different type — added
services.TryAddSingleton<IMailService, DefaultMailService>();
```

---

### Method: TryAddScoped\<TService, TImpl\>

```csharp
/// <summary>
/// Adds a scoped registration for <typeparamref name="TService"/> only if no
/// registration for this type exists in the current module context (or shared context).
/// </summary>
/// <typeparam name="TService">The service type.</typeparam>
/// <typeparam name="TImpl">The implementation type.</typeparam>
/// <param name="services">The module service collection.</param>
public static void TryAddScoped<TService, TImpl>(
    this IModuleServiceCollection services)
    where TService : class
    where TImpl : class, TService
```

| Type Parameter | Constraints |
|---|---|
| `TService` | `class` |
| `TImpl` | `class, TService` |

| Parameter | Type | Constraints | Null behavior |
|---|---|---|---|
| `services` | `IModuleServiceCollection` | Non-null | Throws `NullReferenceException` |

| Returns | — |
|---|---|
| `void` | — |

**Behavior:** Same as `TryAddSingleton` but registers as `Scoped` lifetime.

---

### Method: TryAddTransient\<TService, TImpl\>

```csharp
/// <summary>
/// Adds a transient registration for <typeparamref name="TService"/> only if no
/// registration for this type exists in the current module context (or shared context).
/// </summary>
/// <typeparam name="TService">The service type.</typeparam>
/// <typeparam name="TImpl">The implementation type.</typeparam>
/// <param name="services">The module service collection.</param>
public static void TryAddTransient<TService, TImpl>(
    this IModuleServiceCollection services)
    where TService : class
    where TImpl : class, TService
```

| Type Parameter | Constraints |
|---|---|
| `TService` | `class` |
| `TImpl` | `class, TService` |

| Parameter | Type | Constraints | Null behavior |
|---|---|---|---|
| `services` | `IModuleServiceCollection` | Non-null | Throws `NullReferenceException` |

| Returns | — |
|---|---|
| `void` | — |

**Behavior:** Same as `TryAddSingleton` but registers as `Transient` lifetime.

---

### TryAdd Limitation

> **Important:** If libraries bypass `IModuleServiceCollection` and call Microsoft's `TryAddSingleton` via the `IServiceCollection` interface directly, the standard `TryAdd` logic will not detect compound-keyed duplicates. Libraries should use these extensions or call `Add*` (not `TryAdd*`) when within a module context.

---

## Internal Types (For Implementers)

The following types are `internal`. Libraries and host code never reference them directly. They are documented here for implementation guidance.

---

## 6. ModuleServiceCollection

```csharp
internal class ModuleServiceCollection : IModuleServiceCollection
```

### Responsibility

Intercepts `IServiceCollection.Add()` calls. Converts module-context registrations to compound-keyed registrations. Enforces registration-time guardrails.

### State

| Field | Type | Purpose |
|---|---|---|
| `_inner` | `ServiceCollection` | Microsoft's real `ServiceCollection` that receives converted descriptors |
| `_currentModule` | `string?` | Current module context (`null` = shared) |
| `_registeredModules` | `HashSet<string>` | All module names ever set via `SetModule` |
| `_moduleFinalized` | `HashSet<string>` | Modules that have been switched away from (prevents reuse) |
| `_protectedTypes` | `HashSet<Type>` | Types that only shared context may register |
| `_moduleRegistrations` | `Dictionary<Type, HashSet<string>>` | Maps service types → set of module names that registered them |
| `_originalKeys` | `Dictionary<(Type, string), HashSet<object?>>` | Maps (serviceType, moduleName) → set of original library keys |
| `_lifetimeMap` | `Dictionary<(Type, string?, object?), ServiceLifetime>` | Tracks lifetime per (type, module, originalKey) triple for conflict detection |
| `_autoKeyedDescriptors` | `HashSet<ServiceDescriptor>` | Tracks descriptors created by auto-keying (for Build validation) |

### Behavior: Add(ServiceDescriptor)

**Step 1 — Protection Check:**
If `serviceType` is in `_protectedTypes` AND `_currentModule` is non-null → throw `InvalidOperationException` (G-REG-1).

**Step 2 — Shared vs Module:**

| Context | Keyed? | Action |
|---|---|---|
| Shared (`_currentModule == null`) | No | Enforce lifetime for (type, null, null). Add unchanged. |
| Shared (`_currentModule == null`) | Yes | Enforce lifetime for (type, null, originalKey). Add unchanged. |
| Module | No | Enforce lifetime for (type, module, null). Convert to keyed with `ModuleServiceKey(module, null)`. Add. Track. |
| Module | Yes (key X) | Enforce lifetime for (type, module, X). Convert to keyed with `ModuleServiceKey(module, X)`. Add. Track. |

**Related behaviors:** B-REG-1 through B-REG-9

### Behavior: ConvertToKeyed(ServiceDescriptor, ModuleServiceKey)

Handles six descriptor forms:

| Source Descriptor | Conversion |
|---|---|
| `KeyedImplementationType` | New keyed descriptor with same type, compound key, same lifetime |
| `KeyedImplementationFactory` | New keyed descriptor with same factory, compound key, same lifetime |
| `ImplementationType` | New keyed descriptor with same type, compound key, same lifetime |
| `ImplementationFactory` | New keyed descriptor with wrapper factory `(sp, _) => factory(sp)`, compound key, same lifetime |
| `ImplementationInstance` | New keyed descriptor with same instance, compound key |
| None of the above | Throw `InvalidOperationException` |

### Behavior: EnforceLifetimeConsistency(Type, string?, object?, ServiceLifetime)

Lookup key: `(serviceType, moduleName, originalKey)`.
- If key exists in `_lifetimeMap` with different lifetime → throw `InvalidOperationException` (G-REG-2).
- Otherwise, store the mapping.

**Related behaviors:** B-REG-6 (lifetime conflict), B-REG-7 (different lifetimes across modules — allowed)

---

## 7. ModuleRegistrationMetadata

```csharp
internal class ModuleRegistrationMetadata
```

### Responsibility

Immutable lookup table created once during `Build()`. Answers: "Is this type module-scoped? Which modules registered it? What original keys did each module use?"

### State

| Field | Type | Purpose |
|---|---|---|
| `_moduleRegistrations` | `IReadOnlyDictionary<Type, IReadOnlySet<string>>` | Type → module names |
| `_originalKeys` | `IReadOnlyDictionary<(Type, string), IReadOnlySet<object?>>` | (Type, module) → original keys |

### Methods

#### IsModuleScoped

```csharp
internal bool IsModuleScoped(Type serviceType)
```

Returns `true` if any module registered this type. Used by `ModuleServiceProvider` to decide between compound-keyed vs standard resolution.

#### GetModuleKeys

```csharp
internal IReadOnlySet<string>? GetModuleKeys(Type serviceType)
```

Returns all module names that registered this type, or `null` if the type is not module-scoped. Used by `ResolveEnumerable` to iterate modules.

#### GetOriginalKeys

```csharp
internal IReadOnlySet<object?>? GetOriginalKeys(Type serviceType, string moduleName)
```

Returns all original library keys that the given module used for this type, or `null` if the module didn't register this type. Used by `ResolveEnumerable` to iterate keys within a module.

---

## 8. ModuleServiceProvider

```csharp
internal class ModuleServiceProvider : IServiceProvider, IKeyedServiceProvider
```

### Responsibility

Wraps Microsoft's `IServiceProvider`. Intercepts `GetService()` and `GetKeyedService()` calls. Routes to compound-keyed or standard resolution based on module context and metadata.

### State

| Field | Type | Purpose |
|---|---|---|
| `_moduleName` | `string` | The module this provider serves |
| `_inner` | `IServiceProvider` | Microsoft's provider (delegates shared resolution) |
| `_keyedInner` | `IKeyedServiceProvider` | Microsoft's provider cast for keyed resolution |
| `_metadata` | `ModuleRegistrationMetadata` | The lookup table |

### GetService(Type serviceType) — Decision Tree 1

```
1. serviceType == typeof(IServiceProvider)
   → return this                                              // B-RES-6

2. serviceType == typeof(IServiceScopeFactory)
   → return new ModuleScopeServiceFactory(...)                // B-RES-7

3. serviceType is IEnumerable<T>
   → return ResolveEnumerable(serviceType)                    // B-RES-4, B-RES-5

4. _metadata.IsModuleScoped(serviceType) == true
   → return _keyedInner.GetKeyedService(
         serviceType, new ModuleServiceKey(_moduleName, null)) // B-RES-1

5. else
   → return _inner.GetService(serviceType)                    // B-RES-3
```

### GetKeyedService(Type serviceType, object? serviceKey) — Decision Tree 2

```
1. _metadata.IsModuleScoped(serviceType) == true
   → compoundKey = new ModuleServiceKey(_moduleName, serviceKey)
   → return _keyedInner.GetKeyedService(serviceType, compoundKey) // B-RES-2

2. else
   → return _keyedInner.GetKeyedService(serviceType, serviceKey)
```

### GetRequiredKeyedService(Type serviceType, object? serviceKey) — Decision Tree 5

Same logic as `GetKeyedService` but delegates to `_keyedInner.GetRequiredKeyedService`, which throws `InvalidOperationException` if the service is not found.

### ResolveEnumerable(Type serviceType) — Decision Tree 3

```
1. Extract elementType from IEnumerable<T>

2. If elementType is NOT module-scoped:
   → return _inner.GetService(serviceType)                    // B-RES-5

3. Get all modules: _metadata.GetModuleKeys(elementType)

4. For each module:
     For each originalKey in _metadata.GetOriginalKeys(elementType, module):
       compoundKey = new ModuleServiceKey(module, originalKey)
       service = _keyedInner.GetKeyedService(elementType, compoundKey)
       if service != null → add to results

5. Also add shared (non-keyed) registrations from _inner

6. Return typed array                                          // B-RES-4
```

---

## 9. ModuleScopeFactory

```csharp
internal class ModuleScopeFactory : IModuleScopeFactory
```

### Responsibility

Creates module-aware scopes from the root provider. Registered as a singleton during `Build()`.

### State

| Field | Type | Purpose |
|---|---|---|
| `_rootProvider` | `IServiceProvider` | The root provider built by `ModuleServiceCollection.Build()` |
| `_metadata` | `ModuleRegistrationMetadata` | The lookup table |

### CreateScope(string moduleName)

1. Call `_rootProvider.CreateScope()` → standard `IServiceScope`.
2. Retrieve `ModuleRegistrationMetadata` from root provider (or use cached reference).
3. Return `new ModuleScope(moduleName, standardScope, _metadata)`.

---

## 10. ModuleScope

```csharp
internal class ModuleScope : IModuleScope
```

### Responsibility

A scope that knows its module. Exposes a `ModuleServiceProvider` wrapping the inner scope's provider.

### State

| Field | Type | Purpose |
|---|---|---|
| `_moduleName` | `string` | Module identity |
| `_innerScope` | `IServiceScope` | Microsoft's standard scope |
| `_metadata` | `ModuleRegistrationMetadata` | The lookup table |
| `_serviceProvider` | `ModuleServiceProvider` | Lazy or eager wrapper around `_innerScope.ServiceProvider` |

### Properties

- `ModuleName` → `_moduleName`
- `ServiceProvider` → `_serviceProvider` (a `ModuleServiceProvider` wrapping `_innerScope.ServiceProvider`)

### CreateSubScope()

1. Call `_innerScope.ServiceProvider.GetRequiredService<IServiceScopeFactory>().CreateScope()` → standard sub-scope.
2. Return `new ModuleScopeWrapper(_moduleName, subScope, _metadata)`.

### Dispose()

Disposes `_innerScope`, releasing all scoped instances.

---

## 11. ModuleScopeWrapper

```csharp
internal class ModuleScopeWrapper : IServiceScope
```

### Responsibility

Wraps a standard `IServiceScope` to make sub-scopes module-aware. Returned by `ModuleScope.CreateSubScope()` and `ModuleScopeServiceFactory.CreateScope()`.

### Properties

- `ServiceProvider` → `new ModuleServiceProvider(_moduleName, _innerScope.ServiceProvider, _metadata)`

### Dispose()

Delegates to `_innerScope.Dispose()`.

---

## 12. ModuleScopeServiceFactory

```csharp
internal class ModuleScopeServiceFactory : IServiceScopeFactory
```

### Responsibility

Returned when code inside a module scope calls `GetService<IServiceScopeFactory>()`. Ensures `CreateScope()` produces module-aware child scopes that inherit the module context.

### State

| Field | Type | Purpose |
|---|---|---|
| `_moduleName` | `string` | Module identity to propagate |
| `_inner` | `IServiceProvider` | The inner provider for creating standard scopes |
| `_metadata` | `ModuleRegistrationMetadata` | The lookup table |

### CreateScope()

1. Call `_inner.GetRequiredService<IServiceScopeFactory>().CreateScope()` → standard scope.
2. Return `new ModuleScopeWrapper(_moduleName, scope, _metadata)`.

**Related behaviors:** B-RES-7 (IServiceScopeFactory from module scope), B-RES-8 (sub-scope resolution)

---

## Cross-Reference Index

### Behavioral Spec → API Surface

| Behavior ID | Primary API |
|---|---|
| B-REG-1 | `IModuleServiceCollection.Add` (intercepted, module context, non-keyed) |
| B-REG-2 | `IModuleServiceCollection.Add` (intercepted, module context, keyed) |
| B-REG-3 | `IModuleServiceCollection.Add` (intercepted, shared context, non-keyed) |
| B-REG-4 | `IModuleServiceCollection.Add` (intercepted, shared context, keyed) |
| B-REG-5 | `IModuleServiceCollection.Add` + `ProtectType<T>` |
| B-REG-6 | `ModuleServiceCollection.EnforceLifetimeConsistency` |
| B-REG-7 | `ModuleServiceCollection.EnforceLifetimeConsistency` (cross-module — allowed) |
| B-REG-8 | `IModuleServiceCollection.SetModule` |
| B-REG-9 | `IModuleServiceCollection.Add` (multiple impls, same module/key/lifetime) |
| B-RES-1 | `ModuleServiceProvider.GetService` (step 4) |
| B-RES-2 | `ModuleServiceProvider.GetKeyedService` (step 1) |
| B-RES-3 | `ModuleServiceProvider.GetService` (step 5) |
| B-RES-4 | `ModuleServiceProvider.ResolveEnumerable` (module-scoped) |
| B-RES-5 | `ModuleServiceProvider.ResolveEnumerable` (shared) |
| B-RES-6 | `ModuleServiceProvider.GetService` (step 1 — self-reference) |
| B-RES-7 | `ModuleServiceProvider.GetService` (step 2 — scope factory) |
| B-RES-8 | `IModuleScope.CreateSubScope`, `ModuleScopeServiceFactory.CreateScope` |
| B-BUILD-1 | `IModuleServiceCollection.Build` (reserved key validation) |
| B-BUILD-2 | `IModuleServiceCollection.Build` (successful build) |

### Guardrail Spec → API Surface

| Guardrail ID | Throwing API | Exception |
|---|---|---|
| G-REG-1 | `ModuleServiceCollection.Add` | `InvalidOperationException` — protected type in module context |
| G-REG-2 | `ModuleServiceCollection.EnforceLifetimeConsistency` | `InvalidOperationException` — lifetime mismatch |
| G-REG-3 | `IModuleServiceCollection.SetModule` | `InvalidOperationException` — module name reuse |
| G-BUILD-1 | `IModuleServiceCollection.Build` | `InvalidOperationException` — reserved key collision |

---

## End-to-End Host Example

```csharp
// ── Composition Root (Host) ──

var services = new ModuleServiceCollection();

// 1. Protect shared types
services.ProtectType<ILogger>();
services.ProtectType<IAppConfig>();

// 2. Register shared services (null module context)
services.AddSingleton<ILogger, AppLogger>();
services.AddSingleton<IAppConfig, AppConfig>();

// 3. Register module services
services.SetModule("mail");
MailModule.AddMailServices(services);           // uses standard AddSingleton etc.

services.SetModule("chat");
ChatModule.AddChatServices(services);           // uses standard AddSingleton etc.

services.SetModule("drive");
DriveModule.AddDriveServices(services);

// 4. Return to shared context and build
services.SetModule(null);
IServiceProvider rootProvider = services.Build();

// 5. Create module scopes at runtime
var scopeFactory = rootProvider.GetRequiredService<IModuleScopeFactory>();

using var mailScope = scopeFactory.CreateScope("mail");
var mailService = mailScope.ServiceProvider.GetRequiredService<IMailService>();

// 6. Sub-scopes for units of work
using var unitOfWork = mailScope.CreateSubScope();
var db = unitOfWork.ServiceProvider.GetRequiredService<IDBAdapter>();

// 7. IEnumerable aggregation (all modules)
var allHandlers = mailScope.ServiceProvider
    .GetRequiredService<IEnumerable<INotificationHandler>>();
// Returns handlers from mail, chat, drive, and shared registrations
```