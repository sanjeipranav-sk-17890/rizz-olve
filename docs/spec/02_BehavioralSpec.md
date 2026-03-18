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

(... continue for every observable behavior)