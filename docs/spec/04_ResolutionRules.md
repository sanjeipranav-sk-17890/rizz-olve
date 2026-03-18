# Module-Aware ServiceCollection — Resolution Rules

## What This Document Covers

Complete decision tree for every resolution path. Given a service type, a resolution context (module scope, root, shared), and a resolution method (GetService, GetKeyedService, IEnumerable), what exactly happens.

## Decision Tree: GetService(Type)

(Document the exact flowchart from ModuleServiceProvider.GetService with every branch, every condition, every fallback.)

## Decision Tree: GetKeyedService(Type, object?)

(Document compound key construction for keyed resolution, including the interception that prevents library keys from bypassing module isolation.)

## Decision Tree: IEnumerable<T>

(Document the aggregation algorithm: iterate modules × original keys, collect shared, combine, return typed array.)

## Resolution Context Rules

| Resolved from | Module-scoped type | Shared type | Cross-module type |
|---|---|---|---|
| Module scope "mail" | Compound key ("mail", ...) | Non-keyed from inner | Must use IModuleScopeFactory |
| Root provider (no module) | NOT resolvable (no module context) | Non-keyed from inner | Must use IModuleScopeFactory |
| Sub-scope of "mail" | Compound key ("mail", ...) inherited | Non-keyed from inner | Must use IModuleScopeFactory |

## Singleton Resolution Context

(Document the IServiceProvider injection in singleton edge case. When Microsoft's root provider creates a singleton, the injected IServiceProvider is Microsoft's, not module-aware. Document the IModuleScopeFactory pattern.)