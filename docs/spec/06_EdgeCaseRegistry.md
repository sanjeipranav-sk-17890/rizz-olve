# Module-Aware ServiceCollection — Edge Case Registry

## What This Document Covers

Every known edge case, its expected behavior, its current status (supported, unsupported, deferred), and its test case mapping.

## Format

Each entry:
- **ID:** EC-XXX
- **Description:** What the edge case is
- **Example:** Code that triggers it
- **Expected behavior:** What should happen
- **Status:** Supported / Unsupported / Deferred / Needs Investigation
- **Risk:** Low / Medium / High
- **Test case:** Mapped test ID
- **Notes:** Any additional context

## Registry

### EC-001: Open Generic Registration in Module Context
- **Description:** When a module registers an open generic (`IRepository<>` → `SqlRepository<>`), `ConvertToKeyed` produces a compound-keyed open generic descriptor with a `ModuleServiceKey` struct as the key. Microsoft's keyed services infrastructure for open generics may not support non-string keys. Since `ModuleServiceKey` is a `readonly struct`, it is boxed to `object` on every resolution; the open generic resolution pipeline may not round-trip the key correctly through its internal `MakeGenericType` machinery.
- **Example:**
```csharp
services.SetModule("mail");
services.AddSingleton(typeof(IRepository<>), typeof(SqlRepository<>));
// Stored as: keyed open generic with key = ModuleServiceKey("mail", null)

// Later, in mail module scope:
var repo = scope.ServiceProvider.GetService<IRepository<Order>>();
// Microsoft must close IRepository<Order> AND match compound key — will it?
```
- **Expected behavior:** `IRepository<Order>` resolves to `SqlRepository<Order>` within mail module scope, with compound key `("mail", null)` correctly matched during closed generic construction.
- **Status:** Needs Investigation
- **Risk:** High
- **Test case:** T-EDGE-001
- **Notes:** Three fallback options if struct keys fail: (1) string-serialized compound keys (e.g., `"mail::null"`), (2) closed generic registration fallback where each concrete `IRepository<T>` is registered individually, (3) document as a known limitation. Must be verified in POC phase before architecture is finalized. See also Risk R1 in tech spec §12.

---

### EC-002: Decorator Pattern (Scrutor) on Module-Keyed Registration
- **Description:** Scrutor's `Decorate<TService>()` searches the `ServiceCollection` for an existing `ServiceDescriptor` whose `ServiceType` matches `TService`. When a module registration has been auto-keyed, the descriptor's key is a `ModuleServiceKey` compound — Scrutor does not understand compound keys and will fail to locate the descriptor, silently skipping the decoration or throwing.
- **Example:**
```csharp
services.SetModule("mail");
services.AddSingleton<IMessageRenderer, MailMessageRenderer>();
// Stored as keyed with ModuleServiceKey("mail", null)

services.Decorate<IMessageRenderer, LoggingMessageRenderer>();
// Scrutor searches for ServiceDescriptor where ServiceType == typeof(IMessageRenderer)
// AND IsKeyedService == false. Finds nothing. Decoration fails.
```
- **Expected behavior:** Decoration should wrap the module-keyed `MailMessageRenderer` with `LoggingMessageRenderer`, preserving the compound key. Since Scrutor cannot do this natively, a module-aware `ModuleDecorate<TService, TDecorator>()` extension must be provided.
- **Status:** Needs Investigation
- **Risk:** Medium
- **Test case:** T-EDGE-002
- **Notes:** Mitigation is to provide a `ModuleDecorate` extension on `IModuleServiceCollection` that finds the compound-keyed descriptor for the current module and wraps it. Third-party libraries that inspect `ServiceCollection` directly may have similar issues. See Risk R2 in tech spec §12.

---

### EC-003: IOptions\<T> with Configure\<T> in Module Context
- **Description:** `Configure<T>()` registers `IConfigureOptions<T>` into the container. If called within a module context, this registration is auto-keyed with a compound key. The `IOptions<T>` infrastructure resolves `IConfigureOptions<T>` via standard non-keyed resolution — it will never find the compound-keyed descriptor, causing `IOptions<T>` to return default/empty values silently.
- **Example:**
```csharp
// WRONG — breaks IOptions<T> resolution
services.SetModule("mail");
services.Configure<SmtpOptions>(config.GetSection("Mail:Smtp"));
// IConfigureOptions<SmtpOptions> auto-keyed as ("mail", null)
// IOptions<SmtpOptions> resolves non-keyed → finds nothing → returns default SmtpOptions

// CORRECT — configuration must be in shared context
services.SetModule(null);
services.Configure<SmtpOptions>(config.GetSection("Mail:Smtp"));
```
- **Expected behavior:** `Configure<T>` in module context throws `InvalidOperationException` with message: *"Configuration registrations (Configure\<T>, PostConfigure\<T>) must be in shared context (SetModule null). Module-keyed configuration breaks IOptions\<T> resolution."* Optional enforcement: detect `IConfigureOptions<>` and `IPostConfigureOptions<>` in `Add()` and reject when `_currentModule != null`.
- **Status:** Supported
- **Risk:** High
- **Test case:** T-EDGE-003
- **Notes:** This is a silent data corruption risk — options resolve to empty defaults without any error. Enforcement detection should be enabled by default. Relates to Risk R3 in tech spec §12. See B-REG-1 for how module context auto-keying works.

---

### EC-004: IServiceProvider Injection in Singleton
- **Description:** Singletons are created by Microsoft's root `IServiceProvider`, not by `ModuleServiceProvider`. When a singleton constructor accepts `IServiceProvider`, it receives the root provider — which has no module context. Any `GetService` calls through this provider bypass module-aware resolution entirely, silently returning shared registrations or null for module-scoped types.
- **Example:**
```csharp
services.SetModule("mail");
services.AddSingleton<IMailService, MailService>();

public class MailService
{
    public MailService(IServiceProvider provider)
    {
        // provider is Microsoft's root IServiceProvider, NOT ModuleServiceProvider
        var storage = provider.GetService<IStorage>();
        // Returns null (IStorage is module-scoped, no module context here)
    }
}
```
- **Expected behavior:** Singletons that need module-scoped services must inject `IModuleScopeFactory` instead of `IServiceProvider`. Scoped/transient services resolved within a module scope correctly receive `ModuleServiceProvider`. Document this as a binding convention.
- **Status:** Supported
- **Risk:** Medium
- **Test case:** T-EDGE-004
- **Notes:** Consider adding a Roslyn analyzer or build-time lint rule that warns when a singleton constructor accepts `IServiceProvider`. The correct pattern for singletons is `IModuleScopeFactory`. See B-RES-6 for `IServiceProvider` self-reference behavior within module scopes. See Risk R6 in tech spec §12.

---

### EC-005: TryAdd with Module-Keyed Registrations
- **Description:** Microsoft's `TryAddSingleton<TService, TImpl>()` checks for an existing non-keyed `ServiceDescriptor` with matching `ServiceType`. Compound-keyed registrations are invisible to this check — `TryAdd` will not detect them and will add a duplicate non-keyed registration, breaking module isolation.
- **Example:**
```csharp
services.SetModule("mail");
services.AddSingleton<IFoo, MailFoo>();
// Stored as keyed: ModuleServiceKey("mail", null) → MailFoo

services.TryAddSingleton<IFoo, FallbackFoo>();
// Microsoft's TryAdd checks non-keyed IFoo → not found → adds non-keyed FallbackFoo
// Now IFoo has BOTH a compound-keyed and a non-keyed registration — breaks isolation
```
- **Expected behavior:** Module-aware `TryAdd` extensions on `IModuleServiceCollection` check whether the `(serviceType, currentModule)` pair already has a registration. If it does, the `TryAdd` is a no-op. Shared context delegates to standard `TryAdd`.
- **Status:** Supported
- **Risk:** Medium
- **Test case:** T-EDGE-005
- **Notes:** Libraries that call Microsoft's `TryAdd` directly via `IServiceCollection` (bypassing `IModuleServiceCollection`) will still hit this gap. Document as known limitation: all registration calls within module context should go through `IModuleServiceCollection` extensions. See Risk R4 in tech spec §12.

---

### EC-006: Factory-Based Registration with Closure Over Module Context
- **Description:** When a library registers a factory lambda (`sp => new Foo(sp.GetService<IBar>())`), the lambda captures no module context — the `sp` parameter will be whatever `IServiceProvider` Microsoft passes during resolution. `ConvertToKeyed` (Case 4) wraps this as `(sp, _) => factory(sp)`, converting it to a keyed factory signature while preserving the original factory logic.
- **Example:**
```csharp
services.SetModule("mail");
services.AddSingleton<IFoo>(sp => new Foo(sp.GetRequiredService<IBar>()));
// ConvertToKeyed Case 4: wraps as (sp, _) => originalFactory(sp)
// Stored as keyed factory with key = ModuleServiceKey("mail", null)
```
- **Expected behavior:** The factory is stored as a keyed factory descriptor with the compound key. At resolution time, the `sp` parameter is Microsoft's root provider (for singletons) or scoped provider. The `_` parameter (the key) is discarded. Factory behavior is identical to the original registration — dependencies resolved via `sp` follow standard rules (not module-aware within the factory itself).
- **Status:** Supported
- **Risk:** Low
- **Test case:** T-EDGE-006
- **Notes:** The `sp` inside the factory is NOT a `ModuleServiceProvider` — it is Microsoft's raw provider. If the factory calls `sp.GetService<IModuleScopedType>()`, it will not resolve module-scoped services. This is consistent with EC-004. Factories needing module context should inject `IModuleScopeFactory`. See ConvertToKeyed Case 4 in tech spec §5.2.

---

### EC-007: Instance-Based Registration in Module Context (Disposal Ownership)
- **Description:** When a library provides a pre-constructed instance (`AddSingleton<IFoo>(existingInstance)`), `ConvertToKeyed` (Case 5) stores it as a keyed instance descriptor with the compound key. The instance was externally created, so the container does NOT own its disposal lifecycle — no disposal transfer issues arise.
- **Example:**
```csharp
var myLogger = new FileLogger("app.log");

services.SetModule("mail");
services.AddSingleton<ILogger>(myLogger);
// ConvertToKeyed Case 5: new ServiceDescriptor(typeof(ILogger), compoundKey, myLogger)
// Instance is stored as-is with compound key ("mail", null)
```
- **Expected behavior:** The instance is resolved correctly via compound key from within the mail module scope. Container does not dispose the instance (externally owned). `GetService<ILogger>()` from mail scope returns the exact `myLogger` reference.
- **Status:** Supported
- **Risk:** Low
- **Test case:** T-EDGE-007
- **Notes:** If the instance implements `IDisposable`, the caller is responsible for its lifetime — the container will not call `Dispose()`. This is standard Microsoft DI behavior for instance-based registrations. See ConvertToKeyed Case 5 in tech spec §5.2.

---

### EC-008: ServiceDescriptor.IsKeyedService Detection for Various Registration Methods
- **Description:** `ServiceDescriptor.IsKeyedService` returns `true` only for descriptors created via `AddKeyed*` methods. Standard `AddSingleton`, factory-based, and instance-based descriptors have `IsKeyedService = false`. The `ConvertToKeyed` method in `ModuleServiceCollection.Add()` must correctly identify all 6 descriptor variants and convert each appropriately.
- **Example:**
```csharp
services.SetModule("mail");

// Case 1: Keyed with implementation type (IsKeyedService = true)
services.AddKeyedSingleton<IFoo, Bar>(MyKey.X);

// Case 2: Keyed with factory (IsKeyedService = true)
services.AddKeyedSingleton<IFoo>(MyKey.X, (sp, key) => new Bar());

// Case 3: Standard with implementation type (IsKeyedService = false)
services.AddSingleton<IFoo, Bar>();

// Case 4: Standard with factory (IsKeyedService = false)
services.AddSingleton<IFoo>(sp => new Bar());

// Case 5: Standard with instance (IsKeyedService = false)
services.AddSingleton<IFoo>(new Bar());

// Case 6: None of the above → InvalidOperationException
```
- **Expected behavior:** Each case is detected and converted to a compound-keyed descriptor. Cases 1–2 already have keyed metadata; `ConvertToKeyed` replaces the key with the compound key. Cases 3–5 have no keyed metadata; `ConvertToKeyed` creates new keyed descriptors. Case 6 throws `InvalidOperationException("Cannot convert descriptor for '{typeName}' to keyed.")`.
- **Status:** Supported
- **Risk:** Low
- **Test case:** T-EDGE-008
- **Notes:** All 6 cases are explicitly defined in tech spec §5.2. Each case must be unit-tested individually. The detection order matters: check `KeyedImplementationType`, `KeyedImplementationFactory`, `ImplementationType`, `ImplementationFactory`, `ImplementationInstance`, then fallback to throw.

---

### EC-009: Nested IEnumerable\<IEnumerable\<T>> Resolution
- **Description:** Resolving `IEnumerable<IEnumerable<T>>` is not a standard DI pattern. The outer `IEnumerable` is not module-scoped (there is no compound-keyed registration of `IEnumerable<T>` itself). The `ModuleServiceProvider` checks whether the element type is module-scoped; since `IEnumerable<T>` is not a registered service type, it falls through to standard resolution.
- **Example:**
```csharp
services.SetModule("mail");
services.AddSingleton<IHandler, MailHandler>();

// Unusual resolution attempt:
var nested = scope.ServiceProvider.GetService<IEnumerable<IEnumerable<IHandler>>>();
// Outer element type = IEnumerable<IHandler>
// IEnumerable<IHandler> is NOT module-scoped → standard resolution
// Microsoft's container returns empty or null for IEnumerable<IEnumerable<T>>
```
- **Expected behavior:** The outer `IEnumerable` is resolved via standard (non-module-aware) resolution since `IEnumerable<IHandler>` is not in the module registration metadata. The result is whatever Microsoft's container returns for `IEnumerable<IEnumerable<T>>` — typically an empty collection. Inner `IEnumerable<IHandler>` resolution, if triggered separately, follows normal module-aware aggregation rules per B-RES-4.
- **Status:** Supported
- **Risk:** Low
- **Test case:** T-EDGE-009
- **Notes:** This is a degenerate pattern unlikely to appear in real code. The `ResolveEnumerable` logic extracts the element type and checks `_metadata.IsModuleScoped(elementType)`. Since `IEnumerable<T>` itself is never registered by modules, the check returns false and delegates to `_inner`. No special handling required.

---

### EC-010: Resolving Module-Scoped Type from Root Provider (No Module Context)
- **Description:** When code resolves a module-scoped type from the root `IServiceProvider` (outside any module scope), there is no module context to form a compound key. The type is module-scoped so it will not be found via non-keyed resolution. This commonly happens when singletons or middleware attempt to resolve module-scoped services directly.
- **Example:**
```csharp
services.SetModule("mail");
services.AddSingleton<IMailService, MailService>();

var rootProvider = services.BuildServiceProvider();

// From root — no module context
var svc = rootProvider.GetService<IMailService>();       // Returns null
var svc2 = rootProvider.GetRequiredService<IMailService>(); // Throws InvalidOperationException
```
- **Expected behavior:** `GetService<T>()` returns `null`. `GetRequiredService<T>()` throws `InvalidOperationException`. The error message should guide the developer: *"Service '{typeName}' is module-scoped and cannot be resolved from the root provider. Use IModuleScopeFactory.CreateScope(moduleName) to create a module-aware scope."*
- **Status:** Supported
- **Risk:** Medium
- **Test case:** T-EDGE-010
- **Notes:** This is a common mistake during migration. The enhanced error message is critical for developer experience. Note that the root provider is Microsoft's — not `ModuleServiceProvider` — so the error comes from Microsoft's "no service registered" path. Consider wrapping the root provider with a diagnostic proxy that detects module-scoped types and provides better errors. See B-RES-1 for correct module-scope resolution.

---

### EC-011: Keyed Registration Where Original Key is a ModuleServiceKey (Recursive Compound)
- **Description:** If a library explicitly uses a `ModuleServiceKey` as the original key in `AddKeyedSingleton`, the compound key becomes `ModuleServiceKey("mail", ModuleServiceKey("x", y))` — a nested struct. While this is structurally valid (equality and hashing work recursively via `Equals` and `HashCode.Combine`), it is a pathological pattern that indicates misuse.
- **Example:**
```csharp
var nestedKey = new ModuleServiceKey("x", someValue);

services.SetModule("mail");
services.AddKeyedSingleton<IFoo, Bar>(nestedKey);
// Compound key: ModuleServiceKey("mail", ModuleServiceKey("x", someValue))
// Deeply nested. Confusing. No legitimate use case.
```
- **Expected behavior:** The system does NOT prevent this, but it is officially unsupported. Behavior is undefined if `ModuleServiceKey` is used as an original key. Libraries should never reference `ModuleServiceKey` — it is an internal infrastructure type.
- **Status:** Unsupported
- **Risk:** Low
- **Test case:** T-EDGE-011
- **Notes:** `ModuleServiceKey` should be `internal` to prevent external use. If it must be `public` (e.g., for testing), document that using it as a registration key is unsupported. Consider adding a guardrail in `Add()` that throws if `originalKey is ModuleServiceKey`.

---

### EC-012: Thread Safety During Registration Phase
- **Description:** The registration phase (`SetModule`, `Add`, `TryAdd`, etc.) is single-threaded by contract. `ModuleServiceCollection` uses non-concurrent collections (`HashSet<T>`, `Dictionary<K,V>`) for state tracking. Concurrent `Add` calls from multiple threads produce undefined behavior — data corruption, lost registrations, or spurious exceptions.
- **Example:**
```csharp
var services = new ModuleServiceCollection();

// WRONG — concurrent registration
Parallel.Invoke(
    () => { services.SetModule("mail"); services.AddSingleton<IFoo, MailFoo>(); },
    () => { services.SetModule("chat"); services.AddSingleton<IFoo, ChatFoo>(); }
);
// Race condition on _currentModule, _registeredModules, _lifetimeMap, etc.
```
- **Expected behavior:** Registration is single-threaded. All `SetModule` / `Add` / `TryAdd` / `Build` calls must happen sequentially from a single thread. This is NOT enforced at runtime (adding `lock` or `ConcurrentDictionary` has measurable performance cost for a phase that should inherently be single-threaded). Documented as a binding contract.
- **Status:** Supported
- **Risk:** Low
- **Test case:** T-EDGE-012
- **Notes:** This matches Microsoft's own `ServiceCollection` behavior — it is also not thread-safe during registration. The composition root (app startup) is inherently single-threaded. No runtime enforcement needed. See G-REG-1 through G-REG-3 for guardrails that assume single-threaded access.

---

### EC-013: Thread Safety During Resolution Phase
- **Description:** After `Build()`, the resolution phase is fully thread-safe. `ModuleServiceProvider.GetService()` reads only immutable state: `ModuleRegistrationMetadata` (frozen at build time) and the `_moduleName` field (set once at construction). Microsoft's built `IServiceProvider` is also documented as thread-safe for concurrent `GetService` calls.
- **Example:**
```csharp
var provider = services.Build();
var scopeFactory = provider.GetRequiredService<IModuleScopeFactory>();

// SAFE — concurrent resolution from different module scopes
Parallel.ForEach(new[] { "mail", "chat", "notes" }, moduleName =>
{
    using var scope = scopeFactory.CreateScope(moduleName);
    var foo = scope.ServiceProvider.GetService<IFoo>(); // Thread-safe
    var bar = scope.ServiceProvider.GetService<IBar>(); // Thread-safe
});
```
- **Expected behavior:** Concurrent `GetService` / `GetKeyedService` calls from any number of threads and module scopes are safe. No locks required. Metadata is immutable. Microsoft's provider handles its own internal synchronization for singleton creation.
- **Status:** Supported
- **Risk:** Low
- **Test case:** T-EDGE-013
- **Notes:** Singleton creation synchronization is handled by Microsoft's container internally (it uses `Lazy<T>`-like patterns). Scoped service resolution within a single scope is also safe as long as the scope is not disposed concurrently. See B-RES-1 through B-RES-8 for resolution behaviors.

---

### EC-014: Concurrent Module Scope Creation
- **Description:** `IModuleScopeFactory.CreateScope(string moduleName)` can be called concurrently from multiple threads. Each call creates an independent scope with its own `ModuleServiceProvider` wrapper. No shared mutable state is accessed during scope creation.
- **Example:**
```csharp
var scopeFactory = provider.GetRequiredService<IModuleScopeFactory>();

// SAFE — concurrent scope creation
var tasks = Enumerable.Range(0, 100).Select(_ => Task.Run(() =>
{
    using var scope = scopeFactory.CreateScope("mail");
    var svc = scope.ServiceProvider.GetService<IMailService>();
    // Each scope is independent. No interference.
}));
await Task.WhenAll(tasks);
```
- **Expected behavior:** All 100 scopes are created successfully. Each scope has its own `ModuleServiceProvider` with module name "mail". Scoped services are independent per scope. Singletons are shared (Microsoft handles synchronization).
- **Status:** Supported
- **Risk:** Low
- **Test case:** T-EDGE-014
- **Notes:** `CreateScope` internally calls `rootProvider.CreateScope()` (Microsoft's, which is thread-safe) and wraps the result. The `ModuleRegistrationMetadata` is read-only. No contention points exist.

---

### EC-015: Disposing Module Scope While Sub-Scope Is Active
- **Description:** If a parent module scope is disposed while a sub-scope created from it is still active, the sub-scope may become invalid. This follows Microsoft's standard disposal cascading behavior — disposing a parent scope invalidates its children.
- **Example:**
```csharp
var scopeFactory = provider.GetRequiredService<IModuleScopeFactory>();
using var parentScope = scopeFactory.CreateScope("mail");

var subScopeFactory = parentScope.ServiceProvider
    .GetRequiredService<IServiceScopeFactory>();
var subScope = subScopeFactory.CreateScope();

parentScope.Dispose(); // Parent disposed

var svc = subScope.ServiceProvider.GetService<IFoo>();
// Sub-scope may throw ObjectDisposedException
```
- **Expected behavior:** After parent disposal, the sub-scope becomes invalid. Attempting to resolve services from the sub-scope throws `ObjectDisposedException`. This is consistent with Microsoft's built-in scope disposal semantics — no additional handling by the module-aware layer is needed.
- **Status:** Supported
- **Risk:** Low
- **Test case:** T-EDGE-015
- **Notes:** Developers should follow the pattern of disposing scopes in reverse creation order. The module-aware wrapper (`ModuleScopeWrapper`) delegates `Dispose()` to the inner scope — Microsoft handles the actual disposal cascade. See B-RES-8 for sub-scope behavior.

---

### EC-016: Registering IServiceProvider or IServiceScopeFactory Explicitly
- **Description:** If a library explicitly registers `IServiceProvider` or `IServiceScopeFactory`, it can overwrite the module-aware wrappers that `ModuleServiceProvider` returns for these types. These are infrastructure-reserved types that must not be registered by modules or shared context.
- **Example:**
```csharp
services.SetModule("mail");
services.AddSingleton<IServiceProvider>(sp => sp); // WRONG — overwrites module-aware provider
services.AddSingleton<IServiceScopeFactory, MyFactory>(); // WRONG — breaks module scope chain
```
- **Expected behavior:** `ModuleServiceCollection.Add()` detects registrations of `IServiceProvider` and `IServiceScopeFactory` and throws `InvalidOperationException` with message: *"Cannot register infrastructure type '{typeName}'. IServiceProvider and IServiceScopeFactory are managed by the module-aware DI infrastructure."* This applies to both module and shared contexts.
- **Status:** Supported
- **Risk:** High
- **Test case:** T-EDGE-016
- **Notes:** This is a critical guardrail. If these types are overwritten, the entire module-aware resolution chain breaks silently. Detection should be in the `Add()` method alongside protected type checks. See G-BUILD-2 for build-time infrastructure type detection. See Risk R10 in tech spec §12.

---

### EC-017: Open Generic with Keyed Constraint
- **Description:** When an open generic registration includes a keyed constraint (e.g., `where T : IKeyedService`), the interaction between the generic constraint resolution and compound `ModuleServiceKey` struct keys is unknown. This is a variant of EC-001 with additional complexity from the constraint evaluation.
- **Example:**
```csharp
services.SetModule("mail");
services.AddSingleton(typeof(IValidator<>), typeof(KeyedValidator<>));
// KeyedValidator<T> may have constraints that interact with keyed resolution

// Resolution:
var validator = scope.ServiceProvider.GetService<IValidator<Order>>();
// Must close generic AND match compound key AND satisfy constraints
```
- **Expected behavior:** If Microsoft's container supports open generic resolution with struct-based keyed service keys and generic constraints, the behavior is identical to EC-001 with constraints evaluated normally. If not supported, falls back to the same mitigation strategies as EC-001.
- **Status:** Needs Investigation
- **Risk:** High
- **Test case:** T-EDGE-017
- **Notes:** This is strictly more complex than EC-001 and should be tested alongside it. If EC-001 fails, EC-017 will also fail. If EC-001 succeeds, EC-017 needs independent verification for the constraint interaction. Same fallback options apply: string-serialized keys, closed generics, or documented limitation.

---

### EC-018: Keyed Service with null Key in Module Context
- **Description:** When a library calls `AddKeyedSingleton<IFoo, Bar>(null)` in a module context, the `originalKey` is `null`. This produces the compound key `ModuleServiceKey("mail", null)` — identical to what a non-keyed `AddSingleton<IFoo, Bar>()` produces. The two registrations are semantically equivalent within the module-aware system.
- **Example:**
```csharp
services.SetModule("mail");

// These two are equivalent:
services.AddSingleton<IFoo, Bar>();                  // originalKey = null → ("mail", null)
services.AddKeyedSingleton<IFoo, Bar>((object?)null); // originalKey = null → ("mail", null)
```
- **Expected behavior:** Both registrations produce compound key `ModuleServiceKey("mail", null)`. If both are present, the second is treated as a duplicate registration (same compound key, potentially different implementation — last wins for single resolution, both returned for `IEnumerable`). Lifetime conflict detection applies: if lifetimes differ, `G-REG-2` throws.
- **Status:** Supported
- **Risk:** Low
- **Test case:** T-EDGE-018
- **Notes:** This is by design. `ModuleServiceKey` treats `null` original keys uniformly regardless of whether the registration was keyed or non-keyed. See B-REG-1 and B-REG-2 for registration behaviors with null vs. non-null original keys.

---

### EC-019: Empty Module (SetModule + no registrations + SetModule next)
- **Description:** A module context is opened with `SetModule("mail")` but no services are registered before `SetModule("chat")` is called. The "mail" module is finalized with zero registrations. This is a valid but potentially unintentional pattern.
- **Example:**
```csharp
services.SetModule("mail");
// No registrations
services.SetModule("chat");
services.AddSingleton<IFoo, ChatFoo>();

// "mail" is in _moduleFinalized with no entries in _moduleRegistrations
```
- **Expected behavior:** Valid operation. "mail" is finalized with no registrations. No entries in `ModuleRegistrationMetadata` for "mail". Module "mail" cannot be reopened (G-REG-3 applies). Creating a scope for "mail" is valid but resolving module-scoped types returns null (no registrations exist). Shared services still resolve normally.
- **Status:** Supported
- **Risk:** Low
- **Test case:** T-EDGE-019
- **Notes:** This may indicate a registration ordering bug (e.g., `AddMailServices()` was never called). Consider adding a build-time warning (not error) when a finalized module has zero registrations. See G-REG-3 for module name reuse prevention.

---

### EC-020: Build() Called Twice
- **Description:** Calling `Build()` a second time on the same `ModuleServiceCollection` after it has already been built. The container is frozen after the first `Build()` — a second call is invalid.
- **Example:**
```csharp
var services = new ModuleServiceCollection();
services.SetModule("mail");
services.AddSingleton<IFoo, MailFoo>();

var provider1 = services.Build(); // OK
var provider2 = services.Build(); // Should throw
```
- **Expected behavior:** The second `Build()` call throws `InvalidOperationException` with message: *"ServiceCollection has already been built. Cannot build again."* The first provider remains valid and unaffected.
- **Status:** Supported
- **Risk:** Low
- **Test case:** T-EDGE-020
- **Notes:** Implementation: set a `_built` flag to `true` on first `Build()`. Check at entry of `Build()`. This prevents accidental double-builds in complex startup sequences. See B-BUILD-2 for successful build behavior.

---

### EC-021: Registrations After Build()
- **Description:** Attempting to call `Add`, `SetModule`, or any registration method after `Build()` has been called. The `ServiceCollection` is frozen and must reject further modifications.
- **Example:**
```csharp
var services = new ModuleServiceCollection();
services.AddSingleton<IFoo, FooImpl>();
var provider = services.Build();

services.SetModule("mail"); // Should throw
services.AddSingleton<IBar, BarImpl>(); // Should throw
```
- **Expected behavior:** Any registration call (`Add`, `SetModule`, `TryAdd`, etc.) after `Build()` throws `InvalidOperationException` with message: *"Cannot modify ServiceCollection after Build() has been called. All registrations must occur before building the container."*
- **Status:** Supported
- **Risk:** Low
- **Test case:** T-EDGE-021
- **Notes:** Implementation: check the `_built` flag at entry of `Add()` and `SetModule()`. This is a safety net against registration-after-build bugs that are extremely difficult to diagnose at runtime. Standard Microsoft `ServiceCollection` does not enforce this — our wrapper adds this guardrail.

---

### EC-022: Module Name is Empty String
- **Description:** Calling `SetModule("")` with an empty string. An empty string is not `null` (which means shared context) but is meaningless as a module identifier. It would create compound keys like `ModuleServiceKey("", null)` which are confusing and error-prone.
- **Example:**
```csharp
services.SetModule(""); // Empty string — should be rejected
services.AddSingleton<IFoo, Bar>();
```
- **Expected behavior:** `SetModule("")` throws `InvalidOperationException` with message: *"Module name cannot be null or empty. Use SetModule(null) to switch to shared context."* Whitespace-only strings (e.g., `" "`) should also be rejected.
- **Status:** Supported
- **Risk:** Low
- **Test case:** T-EDGE-022
- **Notes:** Use `string.IsNullOrWhiteSpace()` to validate — but note that `null` is valid (it means "switch to shared context"). The check should be: if `moduleName` is not `null` AND `string.IsNullOrWhiteSpace(moduleName)`, throw.

---

### EC-023: Module Name Contains Special Characters
- **Description:** Module names like `"mail/chat"`, `"mail:v2"`, `"mail.imap"`, or `"mail—internal"` contain special characters. Since module names are used as components of `ModuleServiceKey` (compared via string equality), any valid non-null, non-empty string should work.
- **Example:**
```csharp
services.SetModule("mail/imap");    // slash
services.AddSingleton<IFoo, ImapFoo>();

services.SetModule("mail:v2");      // colon
services.AddSingleton<IFoo, V2Foo>();

services.SetModule("desk.tickets"); // dot
services.AddSingleton<IFoo, TicketFoo>();
```
- **Expected behavior:** All registrations succeed. Module names are opaque strings — no character restrictions beyond the null/empty check (EC-022). `ModuleServiceKey` uses `string.Equals` for comparison, which handles all Unicode characters correctly. Compound keys are distinct as long as module name strings differ.
- **Status:** Supported
- **Risk:** Low
- **Test case:** T-EDGE-023
- **Notes:** Convention recommendation: use simple lowercase alphanumeric names (`"mail"`, `"chat"`, `"calendar"`) for consistency. Special characters are allowed but not encouraged. If module names appear in logs or error messages, characters like newlines or control characters could cause display issues — consider rejecting control characters as a minor guardrail.

---

### EC-024: OriginalKey is a Complex Object with Custom Equals/GetHashCode
- **Description:** When a library uses a complex object as the original key (not a simple enum or string), the compound key's equality and hash code depend on the original key's `Equals` and `GetHashCode` implementations. `ModuleServiceKey.Equals` calls `Equals(OriginalKey, other.OriginalKey)` and `HashCode.Combine(ModuleName, OriginalKey)` — both delegate to the key's own implementations.
- **Example:**
```csharp
public class TenantKey
{
    public string TenantId { get; init; }
    public string Region { get; init; }

    // If these are wrong, compound key lookup fails silently
    public override bool Equals(object? obj) =>
        obj is TenantKey other && TenantId == other.TenantId && Region == other.Region;
    public override int GetHashCode() => HashCode.Combine(TenantId, Region);
}

services.SetModule("mail");
services.AddKeyedSingleton<IStore, TenantStore>(new TenantKey { TenantId = "z1", Region = "us" });

// Resolution with a different TenantKey instance but same values:
var key = new TenantKey { TenantId = "z1", Region = "us" };
var store = scope.ServiceProvider.GetKeyedService<IStore>(key);
// Works ONLY if TenantKey.Equals and GetHashCode are correct
```
- **Expected behavior:** Resolution succeeds if and only if the original key type implements correct value-based `Equals` and `GetHashCode`. If the key uses reference equality (default `object.Equals`), two structurally identical keys will not match and resolution returns null silently.
- **Status:** Supported
- **Risk:** Medium
- **Test case:** T-EDGE-024
- **Notes:** Document as a binding requirement: any object used as a keyed service key MUST implement value-based equality semantics. Prefer `record` types, enums, or strings as keys — these have correct equality by default. This is not specific to the module-aware system; it is a general requirement of Microsoft's keyed services infrastructure. `ModuleServiceKey` itself is a struct with correct equality, so it does not introduce additional risk.

---

### EC-025: IEnumerable\<T> Where T Has Both Module and Shared Registrations
- **Description:** When `IEnumerable<T>` is resolved and `T` has both module-scoped registrations (from `SetModule` contexts) and shared registrations (from `null` module context), the aggregation must include both. The `ResolveEnumerable` method iterates all module compound keys first, then appends shared (non-keyed) registrations.
- **Example:**
```csharp
// Shared
services.SetModule(null);
services.AddSingleton<IHandler, GlobalHandler>();

// Module registrations
services.SetModule("mail");
services.AddSingleton<IHandler, MailHandler>();

services.SetModule("chat");
services.AddSingleton<IHandler, ChatHandler>();

// Resolution from any module scope:
var handlers = scope.ServiceProvider.GetService<IEnumerable<IHandler>>();
// Returns: [MailHandler, ChatHandler, GlobalHandler]
// Module registrations in SetModule order, then shared
```
- **Expected behavior:** `IEnumerable<IHandler>` returns all registrations: module-scoped entries first (iterated in `SetModule` declaration order, then by original key within each module), followed by shared entries. Order: `[MailHandler, ChatHandler, GlobalHandler]`. All implementations are included — none are filtered by the requesting module's context.
- **Status:** Supported
- **Risk:** Low
- **Test case:** T-EDGE-025
- **Notes:** The aggregation order is deterministic: modules in `_registeredModules` insertion order (which matches `SetModule` call order), original keys in `_originalKeys` insertion order within each module, and shared registrations appended last. See B-RES-4 for `IEnumerable` module-scoped resolution and B-RES-5 for shared `IEnumerable` resolution. See `ResolveEnumerable` in tech spec §5.4 for the complete algorithm.