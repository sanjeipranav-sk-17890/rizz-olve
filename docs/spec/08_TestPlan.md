# Module-Aware ServiceCollection — Test Plan

## What This Document Covers

Every test case mapped to a behavioral spec item, guardrail, or edge case. Organized by component.

## Priority Definitions

- **P0:** Must pass before any PR is merged. Launch blocker.
- **P1:** Must pass before release. Important but not blocking development.
- **P2:** Should pass. Documents known behavior. Can be deferred.

## Format

| Test ID | Category | Description | Maps to | Priority |
|---|---|---|---|---|
| T-REG-001 | Registration | Non-keyed Add in module context produces compound key | B-REG-1 | P0 |

---

## 1. Registration Tests (T-REG-XXX)

Map to B-REG-1 through B-REG-9.

| Test ID | Category | Description | Maps to | Priority |
|---|---|---|---|---|
| T-REG-001 | Registration | Non-keyed `AddSingleton<IFoo, Bar>()` in module "mail" stored as keyed with compound key ("mail", null) | B-REG-1 | P0 |
| T-REG-002 | Registration | Non-keyed module registration is NOT resolvable via non-keyed resolution from root provider | B-REG-1 | P0 |
| T-REG-003 | Registration | Keyed `AddKeyedSingleton<IFoo, Bar>(MyKey.X)` in module "mail" stored with compound key ("mail", MyKey.X) | B-REG-2 | P0 |
| T-REG-004 | Registration | Keyed module registration is NOT resolvable via keyed resolution with original key from root provider | B-REG-2 | P0 |
| T-REG-005 | Registration | Non-keyed `AddSingleton<IFoo, Bar>()` in shared context (null module) stored as standard non-keyed — no compound key | B-REG-3 | P0 |
| T-REG-006 | Registration | Shared non-keyed registration resolvable from any scope via standard non-keyed resolution | B-REG-3 | P0 |
| T-REG-007 | Registration | Keyed `AddKeyedSingleton<IFoo, Bar>(MyKey.X)` in shared context stored with original key MyKey.X — no compound key | B-REG-4 | P0 |
| T-REG-008 | Registration | Shared keyed registration resolvable from any scope via keyed resolution with original key | B-REG-4 | P0 |
| T-REG-009 | Registration | Different lifetimes for same type across different modules both stored, no error | B-REG-7 | P0 |
| T-REG-010 | Registration | Mail scope resolves Scoped, Chat scope resolves Transient for same interface registered with different lifetimes | B-REG-7 | P0 |
| T-REG-011 | Registration | Multiple implementations same module/key/lifetime: `AddSingleton<IHandler, A>()` then `AddSingleton<IHandler, B>()` — both stored, no error | B-REG-9 | P0 |
| T-REG-012 | Registration | Multiple implementations: single-service resolution returns last registered (B wins over A) | B-REG-9 | P0 |
| T-REG-013 | Registration | Multiple implementations: `IEnumerable<IHandler>` returns [A, B] in registration order | B-REG-9 | P0 |
| T-REG-014 | Registration | `AddScoped` in module context produces compound-keyed scoped registration | B-REG-1 | P1 |
| T-REG-015 | Registration | `AddTransient` in module context produces compound-keyed transient registration | B-REG-1 | P1 |
| T-REG-016 | Registration | Keyed `AddKeyedScoped` in module context preserves original key in compound | B-REG-2 | P1 |

---

## 2. Resolution Tests (T-RES-XXX)

Map to B-RES-1 through B-RES-14.

| Test ID | Category | Description | Maps to | Priority |
|---|---|---|---|---|
| T-RES-001 | Resolution | Non-keyed `GetService<IFoo>()` from module scope "mail" resolves via compound key ("mail", null) | B-RES-1 | P0 |
| T-RES-002 | Resolution | Non-keyed resolution from module scope returns the implementation registered by that module | B-RES-1 | P0 |
| T-RES-003 | Resolution | Keyed `GetKeyedService<IFoo>(MyKey.X)` from module scope "mail" resolves via compound key ("mail", MyKey.X) | B-RES-2 | P0 |
| T-RES-004 | Resolution | Same original key from different module scopes resolves to different implementations | B-RES-2 | P0 |
| T-RES-005 | Resolution | `GetService<ILogger>()` from module scope "mail" — ILogger has no module registrations — returns shared instance | B-RES-3 | P0 |
| T-RES-006 | Resolution | Shared type resolution from module scope uses standard non-keyed resolution (no compound key) | B-RES-3 | P0 |
| T-RES-007 | Resolution | `GetKeyedService<ICache>(CacheRegion.Global)` from module scope — ICache has no module registrations — returns shared keyed instance | B-RES-9 | P0 |
| T-RES-008 | Resolution | Keyed shared resolution is a passthrough, no compound key involved | B-RES-9 | P0 |
| T-RES-009 | Resolution | `GetService<IEnumerable<IFoo>>()` for module-scoped type aggregates across all modules × all original keys | B-RES-4 | P0 |
| T-RES-010 | Resolution | IEnumerable module-scoped includes shared registrations appended at end | B-RES-4 | P0 |
| T-RES-011 | Resolution | `GetService<IEnumerable<IFoo>>()` for shared-only type — standard IEnumerable resolution from container | B-RES-5 | P0 |
| T-RES-012 | Resolution | `GetService<IServiceProvider>()` from module scope returns the ModuleServiceProvider itself | B-RES-6 | P0 |
| T-RES-013 | Resolution | Subsequent GetService calls through injected IServiceProvider maintain module context | B-RES-6 | P0 |
| T-RES-014 | Resolution | `GetService<IServiceScopeFactory>()` from module scope returns a module-aware scope factory | B-RES-7 | P0 |
| T-RES-015 | Resolution | `CreateScope()` from module-aware factory produces scope with same module context | B-RES-7 | P0 |
| T-RES-016 | Resolution | Sub-scope from module scope "mail": `IFoo` (Scoped) is a fresh instance, different from parent | B-RES-8 | P0 |
| T-RES-017 | Resolution | Sub-scope preserves module context — resolves with compound key ("mail", null) | B-RES-8 | P0 |
| T-RES-018 | Resolution | Sub-scope shares singletons with parent scope | B-RES-8 | P0 |
| T-RES-019 | Resolution | `GetService<IMessageRenderer>()` from root provider (no module scope) returns null for module-only type | B-RES-10 | P0 |
| T-RES-020 | Resolution | `GetRequiredService<IMessageRenderer>()` from root provider throws for module-only type | B-RES-10 | P0 |
| T-RES-021 | Resolution | `GetRequiredService<IFoo>()` from module scope "mail" throws when "mail" didn't register IFoo — error message includes module name | B-RES-11 | P0 |
| T-RES-022 | Resolution | `GetRequiredKeyedService<IStorage>(StorageType.Cloud)` from "mail" scope throws — error includes module, original key, and compound key | B-RES-12 | P0 |
| T-RES-023 | Resolution | IEnumerable with mixed module + shared: aggregates all module registrations plus shared registrations | B-RES-13 | P0 |
| T-RES-024 | Resolution | IEnumerable ordering: module registrations in SetModule call order, within module in registration order, shared last | B-RES-14 | P0 |
| T-RES-025 | Resolution | IEnumerable ordering: SetModule("mail") [A, B], SetModule("chat") [C], shared [D] → [A, B, C, D] | B-RES-14 | P0 |

---

## 3. Guardrail Tests (T-GUARD-XXX)

Map to G-REG-1 through G-REG-5, G-BUILD-1, G-BUILD-2, and runtime guardrails.

| Test ID | Category | Description | Maps to | Priority |
|---|---|---|---|---|
| T-GUARD-001 | Guardrail | Protected type registration from module context throws `InvalidOperationException` | G-REG-1, B-REG-5 | P0 |
| T-GUARD-002 | Guardrail | Protected type throw message includes module name and type name | G-REG-1 | P0 |
| T-GUARD-003 | Guardrail | Protected type registered from shared context (null module) succeeds | G-REG-1 | P0 |
| T-GUARD-004 | Guardrail | Collection unchanged after protected type violation — registration not added | G-REG-1, B-REG-5 | P0 |
| T-GUARD-005 | Guardrail | Lifetime conflict: same module, same original key, different lifetime throws `InvalidOperationException` | G-REG-2, B-REG-6 | P0 |
| T-GUARD-006 | Guardrail | Lifetime conflict throw message includes type, module, key, existing lifetime, and new lifetime | G-REG-2 | P0 |
| T-GUARD-007 | Guardrail | Lifetime conflict: first registration preserved, second rejected | G-REG-2, B-REG-6 | P0 |
| T-GUARD-008 | Guardrail | Lifetime conflict: same module, same type, different original keys — allowed (no conflict) | G-REG-2 | P1 |
| T-GUARD-009 | Guardrail | Module name reuse: `SetModule("mail")` after "mail" finalized throws `InvalidOperationException` | G-REG-3, B-REG-8 | P0 |
| T-GUARD-010 | Guardrail | Module name reuse throw message includes module name | G-REG-3 | P0 |
| T-GUARD-011 | Guardrail | Module name reuse: `SetModule("mail")`, register, `SetModule("chat")`, register, `SetModule("mail")` again → throws | G-REG-3, B-REG-8 | P0 |
| T-GUARD-012 | Guardrail | Reserved key violation: shared `AddKeyedSingleton<IFoo, Bar>("mail")` where "mail" is a module name — `Build()` throws | G-BUILD-1, B-BUILD-1 | P0 |
| T-GUARD-013 | Guardrail | Reserved key violation: container not built after throw | G-BUILD-1, B-BUILD-1 | P0 |
| T-GUARD-014 | Guardrail | Infrastructure type detection: module registering `IServiceProvider` explicitly throws | G-BUILD-2 | P0 |
| T-GUARD-015 | Guardrail | Infrastructure type detection: module registering `IServiceScopeFactory` explicitly throws | G-BUILD-2 | P0 |
| T-GUARD-016 | Guardrail | Lifetime conflict across different modules — allowed, no error | G-REG-2 (negative) | P0 |

---

## 4. Scope Tests (T-SCOPE-XXX)

Map to B-SCOPE-1 through B-SCOPE-7.

| Test ID | Category | Description | Maps to | Priority |
|---|---|---|---|---|
| T-SCOPE-001 | Scope | `IModuleScopeFactory.CreateScope("mail")` returns `IModuleScope` with `ModuleName == "mail"` | B-SCOPE-1 | P0 |
| T-SCOPE-002 | Scope | `IModuleScope.ServiceProvider` is module-aware — all GetService calls route through compound key resolution | B-SCOPE-1 | P0 |
| T-SCOPE-003 | Scope | `CreateScope()` from within module scope "mail" returns sub-scope with `ModuleServiceProvider("mail")` | B-SCOPE-2 | P0 |
| T-SCOPE-004 | Scope | Sub-scope has same module identity as parent — compound key prefix matches | B-SCOPE-2 | P0 |
| T-SCOPE-005 | Scope | Scoped `IDBAdapter` resolved from parent and sub-scope are different instances | B-SCOPE-3 | P0 |
| T-SCOPE-006 | Scope | Both parent and sub-scope scoped instances resolved with same compound key ("mail", null) | B-SCOPE-3 | P0 |
| T-SCOPE-007 | Scope | Singleton `IMessageRenderer` resolved from parent and sub-scope returns same instance | B-SCOPE-4 | P0 |
| T-SCOPE-008 | Scope | Singletons shared across all scopes regardless of nesting depth | B-SCOPE-4 | P0 |
| T-SCOPE-009 | Scope | Disposing module scope calls `Dispose()` on scoped services | B-SCOPE-5 | P0 |
| T-SCOPE-010 | Scope | Disposing module scope does NOT dispose singletons | B-SCOPE-5 | P0 |
| T-SCOPE-011 | Scope | Disposing module scope does not affect parent scope or root | B-SCOPE-5 | P0 |
| T-SCOPE-012 | Scope | Disposing sub-scope disposes sub-scope's scoped services only | B-SCOPE-6 | P0 |
| T-SCOPE-013 | Scope | Disposing sub-scope does NOT affect parent scope's scoped services | B-SCOPE-6 | P0 |
| T-SCOPE-014 | Scope | Parent scope continues to function normally after sub-scope disposal | B-SCOPE-6 | P0 |
| T-SCOPE-015 | Scope | Doubly nested sub-scope chain: module scope → sub → sub-sub preserves module context | B-SCOPE-7 | P0 |
| T-SCOPE-016 | Scope | Innermost scope resolves with compound key ("mail", null) — same impl as parent and grandparent | B-SCOPE-7 | P0 |
| T-SCOPE-017 | Scope | Module context propagates through arbitrary nesting depth (3+ levels) | B-SCOPE-7 | P1 |

---

## 5. Lifetime Tests (T-LIFE-XXX)

Map to B-LIFE-1 through B-LIFE-4.

| Test ID | Category | Description | Maps to | Priority |
|---|---|---|---|---|
| T-LIFE-001 | Lifetime | Singleton: resolve from Mail scope, Mail sub-scope, and second Mail scope — same instance from all three | B-LIFE-1 | P0 |
| T-LIFE-002 | Lifetime | Singleton: exactly one instance created by root provider on first resolve | B-LIFE-1 | P0 |
| T-LIFE-003 | Lifetime | Scoped: resolve from Mail scope and Mail sub-scope — different instance per scope | B-LIFE-2 | P0 |
| T-LIFE-004 | Lifetime | Scoped: subsequent resolves within same scope return same instance | B-LIFE-2 | P0 |
| T-LIFE-005 | Lifetime | Transient: two `GetService<IFoo>()` calls from same scope return two different instances | B-LIFE-3 | P0 |
| T-LIFE-006 | Lifetime | Transient: not tracked or cached by container | B-LIFE-3 | P0 |
| T-LIFE-007 | Lifetime | Module "mail" scoped + module "chat" transient for same type — Mail scope: scoped behavior, Chat scope: transient behavior | B-LIFE-4 | P0 |
| T-LIFE-008 | Lifetime | Module context selects WHICH implementation, lifetime selects HOW MANY instances | B-LIFE-4 | P0 |

---

## 6. Build Tests (T-BUILD-XXX)

Map to B-BUILD-1 through B-BUILD-5.

| Test ID | Category | Description | Maps to | Priority |
|---|---|---|---|---|
| T-BUILD-001 | Build | Shared keyed registration using module name as key — `Build()` throws `InvalidOperationException` | B-BUILD-1 | P0 |
| T-BUILD-002 | Build | Container not built after reserved key violation | B-BUILD-1 | P0 |
| T-BUILD-003 | Build | Valid registrations with no conflicts — `Build()` returns `IServiceProvider` | B-BUILD-2 | P0 |
| T-BUILD-004 | Build | After successful build: `ModuleRegistrationMetadata` registered as singleton | B-BUILD-2, B-BUILD-3 | P0 |
| T-BUILD-005 | Build | After successful build: `IModuleScopeFactory` registered as singleton | B-BUILD-2, B-BUILD-4 | P0 |
| T-BUILD-006 | Build | `ModuleRegistrationMetadata` is resolvable from root and contains immutable snapshot of all module → type → key mappings | B-BUILD-3 | P0 |
| T-BUILD-007 | Build | `IModuleScopeFactory` is resolvable from root — entry point for creating module scopes | B-BUILD-4 | P0 |
| T-BUILD-008 | Build | `Build()` calls `BuildServiceProvider` with `ValidateScopes: true` and `ValidateOnBuild: true` | B-BUILD-5 | P0 |
| T-BUILD-009 | Build | Invalid scope configuration (scoped dependency in singleton) caught at build time | B-BUILD-5 | P1 |

---

## 7. Infrastructure Tests (T-INFRA-XXX)

Map to B-INFRA-1 through B-INFRA-3.

| Test ID | Category | Description | Maps to | Priority |
|---|---|---|---|---|
| T-INFRA-001 | Infrastructure | `GetRequiredService<IModuleScopeFactory>()` from root provider after Build — returns singleton | B-INFRA-1 | P0 |
| T-INFRA-002 | Infrastructure | `IModuleScopeFactory` available without module context — it IS the entry point | B-INFRA-1 | P0 |
| T-INFRA-003 | Infrastructure | `GetRequiredService<ModuleRegistrationMetadata>()` from root provider — returns immutable metadata | B-INFRA-2 | P0 |
| T-INFRA-004 | Infrastructure | Metadata contains all module → type → key mappings | B-INFRA-2 | P0 |
| T-INFRA-005 | Infrastructure | Resolve `IServiceProvider` from module scope "mail", then resolve `IMessageRenderer` through it — gets compound key ("mail", null) resolution | B-INFRA-3 | P0 |
| T-INFRA-006 | Infrastructure | Module context is never lost through IServiceProvider chains — injected provider IS the ModuleServiceProvider | B-INFRA-3 | P0 |

---

## 8. IEnumerable Tests (T-ENUM-XXX)

Detailed tests for IEnumerable aggregation behavior.

| Test ID | Category | Description | Maps to | Priority |
|---|---|---|---|---|
| T-ENUM-001 | IEnumerable | Module-scoped: aggregates across all modules for non-keyed registrations | B-RES-4 | P0 |
| T-ENUM-002 | IEnumerable | Module-scoped: aggregates across all modules × all original keys | B-RES-4 | P0 |
| T-ENUM-003 | IEnumerable | Shared-only: standard IEnumerable resolution, returns all non-keyed registrations | B-RES-5 | P0 |
| T-ENUM-004 | IEnumerable | Mixed module + shared: returns all module registrations (all modules × all keys) plus shared registrations | B-RES-13 | P0 |
| T-ENUM-005 | IEnumerable | Ordering: module registrations in SetModule call order | B-RES-14 | P0 |
| T-ENUM-006 | IEnumerable | Ordering: within each module, registration order preserved | B-RES-14 | P0 |
| T-ENUM-007 | IEnumerable | Ordering: shared registrations appear last | B-RES-14 | P0 |
| T-ENUM-008 | IEnumerable | Ordering: [mail/A, mail/B, chat/C, shared/D] for sequential SetModule("mail") → SetModule("chat") → shared | B-RES-14 | P0 |
| T-ENUM-009 | IEnumerable | Empty module (no registrations for type) contributes zero items to aggregate | B-RES-4 | P1 |
| T-ENUM-010 | IEnumerable | Single module with multiple keys: all included in aggregate | B-RES-4 | P1 |
| T-ENUM-011 | IEnumerable | Order is deterministic within a single build (multiple resolves yield same order) | B-RES-14 | P1 |

---

## 9. Guardrail Tests (T-GUARD-XXX) — Extended

Additional guardrail coverage for edge conditions.

| Test ID | Category | Description | Maps to | Priority |
|---|---|---|---|---|
| T-GUARD-017 | Guardrail | Multiple protected types all enforced — each throws independently | G-REG-1 | P1 |
| T-GUARD-018 | Guardrail | Lifetime conflict with keyed registration: same module, same original key, different lifetime throws | G-REG-2 | P1 |
| T-GUARD-019 | Guardrail | Lifetime conflict: same module, null original key, Scoped then Transient — throws on second | G-REG-2 | P0 |
| T-GUARD-020 | Guardrail | Reserved key violation with string key matching module name (case-sensitive check) | G-BUILD-1 | P1 |

---

## 10. Edge Case Tests (T-EDGE-XXX)

Map to EC-001 through EC-025. One test per edge case minimum.

| Test ID | Category | Description | Maps to | Priority |
|---|---|---|---|---|
| T-EDGE-001 | Edge Case | Open generic `AddSingleton(typeof(IRepo<>), typeof(Repo<>))` in module context — compound key applied to open generic registration | EC-001 | P1 |
| T-EDGE-002 | Edge Case | Open generic resolved from module scope: `GetService<IRepo<Foo>>()` — closed generic resolved via compound key | EC-001 | P1 |
| T-EDGE-003 | Edge Case | Decorator pattern (Scrutor) on module-keyed registration — decorator wraps correct compound-keyed service | EC-002 | P2 |
| T-EDGE-004 | Edge Case | `IOptions<T>` with `Configure<T>` in module context — behavior documented (throws or warns per policy) | EC-003 | P1 |
| T-EDGE-005 | Edge Case | Singleton receives `IServiceProvider` — injected provider is root, not module-aware; document this limitation | EC-004 | P1 |
| T-EDGE-006 | Edge Case | `TryAdd` in module context: module-aware `TryAdd` detects existing compound-keyed registration and skips | EC-005 | P1 |
| T-EDGE-007 | Edge Case | `TryAdd` in shared context: standard `TryAdd` behavior (no compound key awareness) | EC-005 | P1 |
| T-EDGE-008 | Edge Case | Factory-based registration `AddSingleton<IFoo>(sp => new Bar(sp))` in module context — closure captures module context correctly | EC-006 | P1 |
| T-EDGE-009 | Edge Case | Instance-based registration `AddSingleton<IFoo>(instance)` in module context — disposal ownership follows container rules | EC-007 | P1 |
| T-EDGE-010 | Edge Case | `ServiceDescriptor.IsKeyedService` returns true for auto-keyed (compound key) descriptors created from non-keyed module registrations | EC-008 | P1 |
| T-EDGE-011 | Edge Case | Nested `IEnumerable<IEnumerable<T>>` resolution — outer enumerable behavior documented | EC-009 | P2 |
| T-EDGE-012 | Edge Case | Module-scoped type from root provider (no module context): `GetService` returns null, `GetRequiredService` throws | EC-010 | P0 |
| T-EDGE-013 | Edge Case | Original key is a `ModuleServiceKey` (recursive compound) — system handles or rejects gracefully | EC-011 | P1 |
| T-EDGE-014 | Edge Case | Thread safety: concurrent registrations in same `ModuleServiceCollection` — no data corruption | EC-012 | P1 |
| T-EDGE-015 | Edge Case | Thread safety: concurrent resolutions from same module scope — no data races | EC-013 | P1 |
| T-EDGE-016 | Edge Case | Concurrent module scope creation via `IModuleScopeFactory` — thread-safe | EC-014 | P1 |
| T-EDGE-017 | Edge Case | Disposing module scope while sub-scope is still active — sub-scope disposal behavior documented | EC-015 | P1 |
| T-EDGE-018 | Edge Case | Module explicitly registers `IServiceProvider` — guardrail throws | EC-016 | P0 |
| T-EDGE-019 | Edge Case | Module explicitly registers `IServiceScopeFactory` — guardrail throws | EC-016 | P0 |
| T-EDGE-020 | Edge Case | Open generic with keyed constraint `[FromKeyedServices]` — compound key transparent to constraint resolution | EC-017 | P2 |
| T-EDGE-021 | Edge Case | Keyed service with explicit null key in module context: `AddKeyedSingleton<IFoo, Bar>(null)` — treated as non-keyed, compound key ("module", null) | EC-018 | P1 |
| T-EDGE-022 | Edge Case | Empty module: `SetModule("empty")` followed immediately by `SetModule("next")` with no registrations — no error, module finalized | EC-019 | P1 |
| T-EDGE-023 | Edge Case | `Build()` called twice — throws or returns same provider (document expected behavior) | EC-020 | P1 |
| T-EDGE-024 | Edge Case | Registrations after `Build()` — throws `InvalidOperationException` (collection sealed) | EC-021 | P1 |
| T-EDGE-025 | Edge Case | Module name is empty string `""` — behavior defined (throws or treated as shared) | EC-022 | P1 |
| T-EDGE-026 | Edge Case | Module name contains special characters (spaces, dots, slashes) — compound key handles correctly | EC-023 | P1 |
| T-EDGE-027 | Edge Case | Original key is a complex object with custom `Equals`/`GetHashCode` — compound key equality uses object's equality | EC-024 | P1 |
| T-EDGE-028 | Edge Case | `IEnumerable<T>` where T has both module and shared registrations — aggregation includes both, shared last | EC-025 | P0 |

---

## 11. Performance Tests (T-PERF-XXX)

From tech spec section 11. Benchmark thresholds.

| Test ID | Category | Description | Maps to | Priority |
|---|---|---|---|---|
| T-PERF-001 | Performance | Resolution latency overhead vs standard DI container: < 5% per resolution | Tech Spec §11 | P1 |
| T-PERF-002 | Performance | Compound key creation + hash lookup overhead: < 100ns per resolution | Tech Spec §11 | P1 |
| T-PERF-003 | Performance | Memory overhead per module scope: < 1KB per scope | Tech Spec §11 | P1 |
| T-PERF-004 | Performance | Startup time overhead (registration + build): < 100ms for 500 registrations across modules | Tech Spec §11 | P1 |
| T-PERF-005 | Performance | IEnumerable aggregation time (10 modules × 3 keys each = 30 entries): < 1ms | Tech Spec §11 | P1 |
| T-PERF-006 | Performance | Compound key struct `Equals` + `GetHashCode` via `HashCode.Combine` — no boxing overhead in hot path | Tech Spec §11 | P2 |
| T-PERF-007 | Performance | Module scope creation time is constant regardless of total registration count | Tech Spec §11 | P2 |

---

## 12. Integration Tests (T-INT-XXX)

From tech spec section 11. End-to-end scenarios.

| Test ID | Category | Description | Maps to | Priority |
|---|---|---|---|---|
| T-INT-001 | Integration | Full composition: 5+ modules with overlapping interfaces (keyed and non-keyed). Build. Resolve from each module scope. Verify correct implementations. | Tech Spec §11 | P0 |
| T-INT-002 | Integration | Cross-module handler: register handler using `IModuleScopeFactory`. Resolve. Verify it gets services from specific target modules. | Tech Spec §11 | P0 |
| T-INT-003 | Integration | Notification aggregation: `INotificationHandler` from 5 modules. `IEnumerable<INotificationHandler>` returns all 5. | Tech Spec §11 | P0 |
| T-INT-004 | Integration | Storage aggregation: `IStorage` with `StorageType.Local` and `StorageType.Cloud` from 3 modules → `IEnumerable<IStorage>` returns all 6. | Tech Spec §11 | P0 |
| T-INT-005 | Integration | Nested sub-scopes: module scope → sub-scope → sub-sub-scope. Module context preserved. Scoped services fresh at each level. Keyed resolution works at every level. | Tech Spec §11 | P0 |
| T-INT-006 | Integration | Real Trident services: logger, DB adapter, network adapter through module-aware resolution with compound keys. | Tech Spec §11 | P1 |
| T-INT-007 | Integration | Mixed lifetimes across modules: singletons shared globally, scoped fresh per scope, transients fresh per call — all in same build. | B-LIFE-1..4 | P0 |
| T-INT-008 | Integration | Module scope disposal cascade: create module scope, create sub-scopes, resolve scoped services, dispose module scope — verify scoped cleanup, singletons survive. | B-SCOPE-5..6 | P1 |
| T-INT-009 | Integration | IServiceProvider chain: module scope → resolve `IServiceProvider` → resolve `IServiceScopeFactory` → `CreateScope()` → resolve module-scoped type — module context preserved through entire chain. | B-INFRA-3, B-RES-6, B-RES-7 | P0 |
| T-INT-010 | Integration | `[FromKeyedServices(X)]` constructor injection within module scope resolves compound key transparently — library code unchanged. | Tech Spec §11 | P0 |

---

## Coverage Matrix

### Behavioral Spec Coverage

| Spec ID | Test IDs | Status |
|---|---|---|
| B-REG-1 | T-REG-001, T-REG-002, T-REG-014, T-REG-015 | ✅ Covered |
| B-REG-2 | T-REG-003, T-REG-004, T-REG-016 | ✅ Covered |
| B-REG-3 | T-REG-005, T-REG-006 | ✅ Covered |
| B-REG-4 | T-REG-007, T-REG-008 | ✅ Covered |
| B-REG-5 | T-GUARD-001, T-GUARD-004 | ✅ Covered |
| B-REG-6 | T-GUARD-005, T-GUARD-007, T-GUARD-019 | ✅ Covered |
| B-REG-7 | T-REG-009, T-REG-010 | ✅ Covered |
| B-REG-8 | T-GUARD-009, T-GUARD-011 | ✅ Covered |
| B-REG-9 | T-REG-011, T-REG-012, T-REG-013 | ✅ Covered |
| B-RES-1 | T-RES-001, T-RES-002 | ✅ Covered |
| B-RES-2 | T-RES-003, T-RES-004 | ✅ Covered |
| B-RES-3 | T-RES-005, T-RES-006 | ✅ Covered |
| B-RES-4 | T-ENUM-001, T-ENUM-002, T-RES-009, T-RES-010 | ✅ Covered |
| B-RES-5 | T-ENUM-003, T-RES-011 | ✅ Covered |
| B-RES-6 | T-RES-012, T-RES-013 | ✅ Covered |
| B-RES-7 | T-RES-014, T-RES-015 | ✅ Covered |
| B-RES-8 | T-RES-016, T-RES-017, T-RES-018 | ✅ Covered |
| B-RES-9 | T-RES-007, T-RES-008 | ✅ Covered |
| B-RES-10 | T-RES-019, T-RES-020, T-EDGE-012 | ✅ Covered |
| B-RES-11 | T-RES-021 | ✅ Covered |
| B-RES-12 | T-RES-022 | ✅ Covered |
| B-RES-13 | T-RES-023, T-ENUM-004 | ✅ Covered |
| B-RES-14 | T-RES-024, T-RES-025, T-ENUM-005..008, T-ENUM-011 | ✅ Covered |
| B-BUILD-1 | T-BUILD-001, T-BUILD-002, T-GUARD-012, T-GUARD-013 | ✅ Covered |
| B-BUILD-2 | T-BUILD-003, T-BUILD-004, T-BUILD-005 | ✅ Covered |
| B-BUILD-3 | T-BUILD-006, T-INFRA-003, T-INFRA-004 | ✅ Covered |
| B-BUILD-4 | T-BUILD-007, T-INFRA-001, T-INFRA-002 | ✅ Covered |
| B-BUILD-5 | T-BUILD-008, T-BUILD-009 | ✅ Covered |
| B-SCOPE-1 | T-SCOPE-001, T-SCOPE-002 | ✅ Covered |
| B-SCOPE-2 | T-SCOPE-003, T-SCOPE-004 | ✅ Covered |
| B-SCOPE-3 | T-SCOPE-005, T-SCOPE-006 | ✅ Covered |
| B-SCOPE-4 | T-SCOPE-007, T-SCOPE-008 | ✅ Covered |
| B-SCOPE-5 | T-SCOPE-009, T-SCOPE-010, T-SCOPE-011 | ✅ Covered |
| B-SCOPE-6 | T-SCOPE-012, T-SCOPE-013, T-SCOPE-014 | ✅ Covered |
| B-SCOPE-7 | T-SCOPE-015, T-SCOPE-016, T-SCOPE-017 | ✅ Covered |
| B-LIFE-1 | T-LIFE-001, T-LIFE-002 | ✅ Covered |
| B-LIFE-2 | T-LIFE-003, T-LIFE-004 | ✅ Covered |
| B-LIFE-3 | T-LIFE-005, T-LIFE-006 | ✅ Covered |
| B-LIFE-4 | T-LIFE-007, T-LIFE-008 | ✅ Covered |
| B-INFRA-1 | T-INFRA-001, T-INFRA-002 | ✅ Covered |
| B-INFRA-2 | T-INFRA-003, T-INFRA-004 | ✅ Covered |
| B-INFRA-3 | T-INFRA-005, T-INFRA-006, T-INT-009 | ✅ Covered |

### Guardrail Spec Coverage

| Spec ID | Test IDs | Status |
|---|---|---|
| G-REG-1 | T-GUARD-001..004, T-GUARD-017 | ✅ Covered |
| G-REG-2 | T-GUARD-005..008, T-GUARD-016, T-GUARD-018, T-GUARD-019 | ✅ Covered |
| G-REG-3 | T-GUARD-009..011 | ✅ Covered |
| G-BUILD-1 | T-GUARD-012, T-GUARD-013, T-GUARD-020, T-BUILD-001, T-BUILD-002 | ✅ Covered |
| G-BUILD-2 | T-GUARD-014, T-GUARD-015, T-EDGE-018, T-EDGE-019 | ✅ Covered |

### Edge Case Coverage

| Spec ID | Test IDs | Status |
|---|---|---|
| EC-001 | T-EDGE-001, T-EDGE-002 | ✅ Covered |
| EC-002 | T-EDGE-003 | ✅ Covered |
| EC-003 | T-EDGE-004 | ✅ Covered |
| EC-004 | T-EDGE-005 | ✅ Covered |
| EC-005 | T-EDGE-006, T-EDGE-007 | ✅ Covered |
| EC-006 | T-EDGE-008 | ✅ Covered |
| EC-007 | T-EDGE-009 | ✅ Covered |
| EC-008 | T-EDGE-010 | ✅ Covered |
| EC-009 | T-EDGE-011 | ✅ Covered |
| EC-010 | T-EDGE-012 | ✅ Covered |
| EC-011 | T-EDGE-013 | ✅ Covered |
| EC-012 | T-EDGE-014 | ✅ Covered |
| EC-013 | T-EDGE-015 | ✅ Covered |
| EC-014 | T-EDGE-016 | ✅ Covered |
| EC-015 | T-EDGE-017 | ✅ Covered |
| EC-016 | T-EDGE-018, T-EDGE-019 | ✅ Covered |
| EC-017 | T-EDGE-020 | ✅ Covered |
| EC-018 | T-EDGE-021 | ✅ Covered |
| EC-019 | T-EDGE-022 | ✅ Covered |
| EC-020 | T-EDGE-023 | ✅ Covered |
| EC-021 | T-EDGE-024 | ✅ Covered |
| EC-022 | T-EDGE-025 | ✅ Covered |
| EC-023 | T-EDGE-026 | ✅ Covered |
| EC-024 | T-EDGE-027 | ✅ Covered |
| EC-025 | T-EDGE-028 | ✅ Covered |

---

## Test Count Summary

| Category | Count | P0 | P1 | P2 |
|---|---|---|---|---|
| Registration (T-REG) | 16 | 13 | 3 | 0 |
| Resolution (T-RES) | 25 | 25 | 0 | 0 |
| Guardrail (T-GUARD) | 20 | 15 | 5 | 0 |
| Scope (T-SCOPE) | 17 | 16 | 1 | 0 |
| Lifetime (T-LIFE) | 8 | 8 | 0 | 0 |
| Build (T-BUILD) | 9 | 8 | 1 | 0 |
| Infrastructure (T-INFRA) | 6 | 6 | 0 | 0 |
| IEnumerable (T-ENUM) | 11 | 8 | 3 | 0 |
| Edge Case (T-EDGE) | 28 | 4 | 21 | 3 |
| Performance (T-PERF) | 7 | 0 | 5 | 2 |
| Integration (T-INT) | 10 | 7 | 3 | 0 |
| **Total** | **157** | **110** | **42** | **5** |