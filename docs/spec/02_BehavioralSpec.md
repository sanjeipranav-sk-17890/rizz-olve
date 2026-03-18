# Module-Aware ServiceCollection — Behavioral Specification

## What This Document Covers

Observable behavior of the system. Every input, every output, every side effect. No implementation details. A different team should be able to build a compatible implementation from this document alone.

## Definitions

- **Module:** A named group of service registrations belonging to one logical library.
- **Shared registration:** A registration made outside any module context. Accessible from all module scopes.
- **Module registration:** A registration made within a module context. Isolated to that module's scope by default.
- **Compound key:** An internal key combining (moduleName, originalKey). Libraries never see this.
- **Module scope:** A scope aware of its module identity. Resolves module-scoped services for that module.
- **Original key:** The key the library explicitly provided via AddKeyed*, or null for non-keyed registrations.

## Registration Behaviors

### B-REG-1: Non-keyed registration in module context
**Input:** `services.AddSingleton<IFoo, Bar>()` when current module is "mail"
**Output:** Stored as keyed registration with compound key ("mail", null)
**Observable:** IFoo is NOT available via non-keyed resolution from root provider

### B-REG-2: Keyed registration in module context
**Input:** `services.AddKeyedSingleton<IFoo, Bar>(MyKey.X)` when current module is "mail"
**Output:** Stored as keyed registration with compound key ("mail", MyKey.X)
**Observable:** IFoo is NOT available via keyed resolution with key MyKey.X from root provider

### B-REG-3: Non-keyed registration in shared context
**Input:** `services.AddSingleton<IFoo, Bar>()` when current module is null
**Output:** Stored as standard non-keyed registration (no compound key)
**Observable:** IFoo available via non-keyed resolution from any scope

### B-REG-4: Keyed registration in shared context
**Input:** `services.AddKeyedSingleton<IFoo, Bar>(MyKey.X)` when current module is null
**Output:** Stored as standard keyed registration with key MyKey.X (no compound key)
**Observable:** IFoo available via keyed resolution with key MyKey.X from any scope

### B-REG-5: Protected type violation
**Input:** IFoo is protected. Module "mail" calls `AddSingleton<IFoo, Bar>()`
**Output:** Throws InvalidOperationException
**Observable:** Registration not added. Collection unchanged.

### B-REG-6: Lifetime conflict (same module, same original key)
**Input:** Module "mail" registers IFoo as Scoped, then IFoo as Transient (both null original key)
**Output:** Throws InvalidOperationException on second registration
**Observable:** First registration preserved. Second rejected.

### B-REG-7: Different lifetimes across modules
**Input:** Module "mail" registers IFoo as Scoped. Module "chat" registers IFoo as Transient.
**Output:** Both stored. No error.
**Observable:** Mail scope resolves Scoped. Chat scope resolves Transient.

### B-REG-8: Module name reuse
**Input:** SetModule("mail"), register, SetModule("chat"), register, SetModule("mail") again
**Output:** Throws InvalidOperationException on second SetModule("mail")
**Observable:** Cannot reopen a finalized module context.

### B-REG-9: Multiple implementations, same module, same key, same lifetime
**Input:** Module "mail" calls AddSingleton<IHandler, A>() then AddSingleton<IHandler, B>()
**Output:** Both stored with compound key ("mail", null). No error.
**Observable:** Single-service resolution returns B (last wins). IEnumerable returns [A, B].

## Resolution Behaviors

### B-RES-1: Non-keyed resolution of module-scoped type from module scope
**Input:** GetService<IFoo>() from scope with module "mail". IFoo has module registrations.
**Output:** Resolves with compound key ("mail", null)
**Observable:** Returns the implementation registered by module "mail" without an original key.

### B-RES-2: Keyed resolution of module-scoped type from module scope
**Input:** GetKeyedService<IFoo>(MyKey.X) from scope with module "mail". IFoo has module registrations.
**Output:** Resolves with compound key ("mail", MyKey.X)
**Observable:** Returns the implementation registered by module "mail" with original key MyKey.X.

### B-RES-3: Resolution of shared type from module scope
**Input:** GetService<ILogger>() from scope with module "mail". ILogger has NO module registrations.
**Output:** Standard non-keyed resolution
**Observable:** Returns the shared ILogger instance.

### B-RES-4: IEnumerable resolution of module-scoped type
**Input:** GetService<IEnumerable<IFoo>>() from any scope. IFoo registered by modules "mail" and "chat", each with original keys null, X, and Y.
**Output:** Aggregates across all modules × all original keys.
**Observable:** Returns [mail/null, mail/X, mail/Y, chat/null, chat/X, chat/Y] plus any shared IFoo registrations.

### B-RES-5: IEnumerable resolution of shared type
**Input:** GetService<IEnumerable<IFoo>>() from any scope. IFoo has NO module registrations.
**Output:** Standard IEnumerable resolution from Microsoft's container.
**Observable:** Returns all non-keyed IFoo registrations.

### B-RES-6: IServiceProvider self-reference
**Input:** GetService<IServiceProvider>() from module scope.
**Output:** Returns the ModuleServiceProvider itself.
**Observable:** Subsequent GetService calls through the returned provider maintain module context.

### B-RES-7: IServiceScopeFactory from module scope
**Input:** GetService<IServiceScopeFactory>() from module scope.
**Output:** Returns a module-aware scope factory.
**Observable:** CreateScope() from this factory produces a scope with the same module context.

### B-RES-8: Sub-scope resolution
**Input:** CreateScope() from within module scope "mail". Resolve IFoo (Scoped) from sub-scope.
**Output:** Fresh scoped instance of IFoo, resolved with compound key ("mail", null).
**Observable:** Different instance from parent scope's IFoo. Same module context. Singletons shared.

## Build Behaviors

### B-BUILD-1: Reserved key validation
**Input:** Shared context registers AddKeyedSingleton<IFoo, Bar>("mail") where "mail" is a registered module name.
**Output:** Build() throws InvalidOperationException.
**Observable:** Container not built.

### B-BUILD-2: Successful build
**Input:** Valid registrations with no conflicts.
**Output:** IServiceProvider returned. ModuleRegistrationMetadata and IModuleScopeFactory registered as singletons.
**Observable:** Container ready. Module scopes can be created.

### B-RES-9: Keyed resolution of shared type from module scope
**Input:** GetKeyedService<ICache>(CacheRegion.Global) from scope with module "mail". ICache has NO module registrations.
**Output:** Standard keyed resolution with key CacheRegion.Global (passthrough)
**Observable:** Returns the shared ICache registered with key CacheRegion.Global. No compound key involved.

### B-RES-10: Resolution of module-scoped type from root provider
**Input:** GetService<IMessageRenderer>() from root provider (no module scope). IMessageRenderer has module registrations only.
**Output:** Returns null (no non-keyed IMessageRenderer exists in container)
**Observable:** Module registrations are stored with compound keys. Root provider has no module context. GetRequiredService throws.

### B-RES-11: GetRequiredService for missing module-scoped registration
**Input:** GetRequiredService<IFoo>() from scope with module "mail". Module "mail" did not register IFoo. IFoo has module registrations from other modules.
**Output:** Throws InvalidOperationException
**Observable:** Error message includes module name and compound key: "No service for type 'IFoo' registered (module: mail, compound key: [mail])."

### B-RES-12: GetRequiredKeyedService for missing keyed module-scoped registration
**Input:** GetRequiredKeyedService<IStorage>(StorageType.Cloud) from scope with module "mail". Module "mail" did not register IStorage with key StorageType.Cloud.
**Output:** Throws InvalidOperationException
**Observable:** Error message includes module name, original key, and compound key: "No keyed service for type 'IStorage' with key 'Cloud' registered (module: mail, compound key: [mail:Cloud])."

### B-RES-13: IEnumerable resolution with mixed module and shared registrations
**Input:** GetService<IEnumerable<INotificationService>>() from any module scope. INotificationService registered by modules "mail" and "chat", and also registered in shared context.
**Output:** Aggregates all module registrations (all modules × all original keys) plus shared registrations.
**Observable:** Returns module registrations in module registration order (order of SetModule calls), then shared registrations last. Order is deterministic within a single build.

### B-RES-14: IEnumerable ordering guarantee
**Input:** SetModule("mail") registers IHandler (A, B). SetModule("chat") registers IHandler (C). Shared registers IHandler (D). Resolve IEnumerable<IHandler>.
**Output:** [A, B, C, D]
**Observable:** Module registrations appear in SetModule call order. Within each module, registration order preserved. Shared registrations appear last.

## Scope Behaviors

### B-SCOPE-1: Module scope creation via IModuleScopeFactory
**Input:** IModuleScopeFactory.CreateScope("mail")
**Output:** IModuleScope with ModuleName = "mail" and ServiceProvider = ModuleServiceProvider("mail")
**Observable:** ServiceProvider is module-aware. All GetService calls route through compound key resolution for module-scoped types.

### B-SCOPE-2: Sub-scope creation inherits module context
**Input:** CreateScope() called from within module scope "mail"
**Output:** New IServiceScope where ServiceProvider is ModuleServiceProvider("mail")
**Observable:** Sub-scope has same module identity as parent. Module-scoped resolution uses same compound key prefix.

### B-SCOPE-3: Sub-scope scoped services are fresh instances
**Input:** Resolve IDBAdapter (Scoped) from parent module scope "mail". CreateScope(). Resolve IDBAdapter from sub-scope.
**Output:** Different instance than parent scope's IDBAdapter.
**Observable:** Each scope gets its own scoped instance. Both instances resolved with compound key ("mail", null).

### B-SCOPE-4: Singletons shared across all scopes
**Input:** Resolve IMessageRenderer (Singleton, module "mail") from parent scope. Resolve same from sub-scope.
**Output:** Same instance returned from both scopes.
**Observable:** Singletons are created by root provider and shared across all scopes regardless of nesting depth.

### B-SCOPE-5: Module scope disposal
**Input:** Dispose module scope "mail". Scope contains scoped IDBAdapter instance.
**Output:** IDBAdapter.Dispose() called. Singletons NOT disposed.
**Observable:** Scoped services disposed. Parent scope and root singletons unaffected.

### B-SCOPE-6: Sub-scope disposal does not affect parent
**Input:** Create sub-scope from module scope "mail". Resolve scoped IDBAdapter in sub-scope. Dispose sub-scope.
**Output:** Sub-scope's IDBAdapter.Dispose() called. Parent scope's IDBAdapter NOT affected.
**Observable:** Sub-scope disposal is isolated. Parent scope continues to function normally.

### B-SCOPE-7: Nested sub-scope chain preserves module context
**Input:** Module scope "mail" → CreateScope() → CreateScope() (double nesting). Resolve IMessageRenderer from innermost scope.
**Output:** Resolved with compound key ("mail", null). Same implementation as parent and grandparent scope.
**Observable:** Module context propagates through arbitrary nesting depth.

## Lifetime Behaviors

### B-LIFE-1: Singleton through module scopes
**Input:** Module "mail" registers IMessageRenderer as Singleton. Resolve from Mail scope, Mail sub-scope, and second Mail scope.
**Output:** Same instance from all three scopes.
**Observable:** Exactly one instance created (by root provider on first resolve). Shared everywhere.

### B-LIFE-2: Scoped through module scopes
**Input:** Module "mail" registers IDBAdapter as Scoped. Resolve from Mail scope and Mail sub-scope.
**Output:** Different instance per scope.
**Observable:** Each scope creates its own instance on first resolve. Subsequent resolves within same scope return same instance.

### B-LIFE-3: Transient through module scopes
**Input:** Module "mail" registers IFoo as Transient. Call GetService<IFoo>() twice from same scope.
**Output:** Two different instances.
**Observable:** New instance on every resolution call. Not tracked or cached by container.

### B-LIFE-4: Lifetime and module context are independent axes
**Input:** Module "mail" registers IFoo as Scoped. Module "chat" registers IFoo as Transient.
**Output:** Mail scope: scoped behavior (one per scope). Chat scope: transient behavior (one per call).
**Observable:** Module context selects WHICH implementation. Lifetime selects HOW MANY instances.

## Infrastructure Behaviors

### B-INFRA-1: IModuleScopeFactory resolvable from root
**Input:** GetRequiredService<IModuleScopeFactory>() from root provider (after Build).
**Output:** Returns the singleton IModuleScopeFactory.
**Observable:** Registered during Build(). Available without module context. This is the entry point for creating module scopes.

### B-INFRA-2: ModuleRegistrationMetadata resolvable from root
**Input:** GetRequiredService<ModuleRegistrationMetadata>() from root provider (after Build).
**Output:** Returns the immutable metadata snapshot.
**Observable:** Registered during Build(). Available without module context. Contains all module → type → key mappings.

### B-INFRA-3: IServiceProvider chain preserves module context
**Input:** Resolve IServiceProvider from module scope "mail". Use returned provider to resolve IMessageRenderer.
**Output:** IMessageRenderer resolved with compound key ("mail", null).
**Observable:** Injected IServiceProvider is the ModuleServiceProvider itself. All subsequent resolutions maintain module context. Module context is never lost through IServiceProvider chains.

## Additional Build Behaviors

### B-BUILD-3: Build registers ModuleRegistrationMetadata as singleton
**Input:** services.Build() on valid collection with module registrations.
**Output:** ModuleRegistrationMetadata available as singleton in built provider.
**Observable:** Root provider can resolve ModuleRegistrationMetadata. Contains immutable snapshot of all module → type → key mappings.

### B-BUILD-4: Build registers IModuleScopeFactory as singleton
**Input:** services.Build() on valid collection.
**Output:** IModuleScopeFactory available as singleton in built provider.
**Observable:** Root provider can resolve IModuleScopeFactory. Used to create module-aware scopes.

### B-BUILD-5: Build enables validation
**Input:** services.Build() on valid collection.
**Output:** BuildServiceProvider called with ValidateScopes: true, ValidateOnBuild: true.
**Observable:** Invalid scope configurations (e.g., scoped dependency in singleton) caught at build time, not at first resolve.