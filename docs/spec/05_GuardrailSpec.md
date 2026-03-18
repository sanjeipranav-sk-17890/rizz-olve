# Module-Aware ServiceCollection — Guardrail Specification

## What This Document Covers

Every validation rule, every throw condition, every enforcement mechanism.

## Registration-Time Guardrails

### G-REG-1: Protected Type Violation
- **Trigger:** Module context is not null AND service type is in protected set
- **Action:** Throw InvalidOperationException
- **Message:** "Module '{module}' attempted to register protected type '{type}'. Only the host can register this type."

### G-REG-2: Lifetime Conflict
- **Trigger:** (serviceType, moduleName, originalKey) triple already exists in lifetime map with different lifetime
- **Action:** Throw InvalidOperationException
- **Message:** "Lifetime conflict for '{type}' (module: {module}, key: {key}). Already registered as {existing}, cannot register as {new}."

### G-REG-3: Module Name Reuse
- **Trigger:** SetModule called with a module name that is in the finalized set
- **Action:** Throw InvalidOperationException
- **Message:** "Module '{module}' has already been finalized. Cannot reopen module registration context. Each SetModule(name) + AddXxxServices() block must use a unique name."

### G-REG-4: Configuration Registration in Module Context
- **Trigger:** Current module is not null AND service type is `IConfigureOptions<T>` or `IPostConfigureOptions<T>` (registered via `Configure<T>`, `PostConfigure<T>`)
- **Action:** Throw InvalidOperationException
- **Message:** "Configuration registrations (Configure<T>, PostConfigure<T>) must be in shared context (SetModule null). Module-keyed configuration breaks IOptions<T> resolution. Move this registration outside any SetModule block."
- **Rationale:** `IOptions<T>` infrastructure uses standard (non-keyed) resolution internally. Auto-keying configuration registrations would make them unreachable by the options system.

### G-REG-5: Infrastructure Type Registration
- **Trigger:** Current module is not null AND service type is `IServiceProvider` or `IServiceScopeFactory`
- **Action:** Throw InvalidOperationException
- **Message:** "Module '{module}' attempted to register infrastructure type '{type}'. IServiceProvider and IServiceScopeFactory are managed by the container and cannot be registered by modules."
- **Rationale:** These types are intercepted by ModuleServiceProvider to maintain module context. Allowing module registration would break scope propagation.

### G-REG-6: Empty String Module Name
- **Trigger:** SetModule called with empty string ("")
- **Action:** Throw InvalidOperationException
- **Message:** "Module name cannot be an empty string. Use null for shared context or provide a non-empty module name."

## Build-Time Guardrails

### G-BUILD-1: Reserved Key Violation
- **Trigger:** During Build(), a non-auto-keyed ServiceDescriptor uses a string key that matches a registered module name
- **Action:** Throw InvalidOperationException
- **Message:** "Explicit keyed registration for '{type}' uses reserved module key '{key}'. Use a non-module key for explicit keyed registrations."
- **Detection logic:**
  ```
  FOR each descriptor in _inner:
    IF descriptor.IsKeyedService
      AND descriptor.ServiceKey is string keyStr
      AND _registeredModules contains keyStr
      AND _autoKeyedDescriptors does NOT contain descriptor:
        THROW
  ```
- **Rationale:** If a shared registration uses a module name as its explicit key, it could collide with compound-keyed registrations during resolution. The auto-keyed check ensures our own compound-keyed descriptors are not flagged.

### G-BUILD-2: Infrastructure Type Registration Detection
- **Trigger:** During Build(), detect if any module registered `IServiceProvider` or `IServiceScopeFactory` (backup check — should already be caught at G-REG-5)
- **Action:** Throw InvalidOperationException
- **Message:** "Infrastructure type '{type}' was registered by module '{module}'. This is not allowed."
- **Rationale:** Defense-in-depth. Even if G-REG-5 is bypassed (e.g., direct ServiceDescriptor manipulation), Build() catches it.

### G-BUILD-3: Build Called Twice
- **Trigger:** Build() called when container has already been built
- **Action:** Throw InvalidOperationException
- **Message:** "Build() has already been called. Container can only be built once."

### G-BUILD-4: Registrations After Build
- **Trigger:** Add(ServiceDescriptor) called after Build() has completed
- **Action:** Throw InvalidOperationException
- **Message:** "Cannot add registrations after Build() has been called. All registrations must be completed before building the container."

## Runtime Guardrails

### G-RT-1: Module-Scoped Type from Root Provider
- **Trigger:** GetService(T) called on root provider where T is module-scoped
- **Behavior:** Returns null (standard Microsoft DI behavior — no non-keyed registration exists)
- **Enhanced behavior:** GetRequiredService(T) throws with enhanced message
- **Message:** "No service for type '{type}' has been registered. Note: {type} has module-scoped registrations from modules [{moduleList}]. Use IModuleScopeFactory.CreateScope(moduleName) to resolve."
- **Note:** Enhanced error requires root-level wrapper or custom extension. Standard Microsoft provider returns generic error.

### G-RT-2: Singleton IServiceProvider Injection Warning
- **Trigger:** A singleton service receives IServiceProvider via constructor injection
- **Behavior:** No runtime error. The injected provider is Microsoft's root provider, NOT module-aware.
- **Risk:** Module-scoped services are NOT resolvable through this provider. GetService returns null.
- **Mitigation:** Convention — singletons MUST inject IModuleScopeFactory, not IServiceProvider. Consider analyzer/lint rule.
- **Note:** This is a design constraint, not a runtime guardrail. No exception is thrown.

## Guardrail Summary Table

| ID | When | Condition | Action | Severity |
|---|---|---|---|---|
| G-REG-1 | Registration | Protected type + module context | Throw InvalidOperationException | Critical |
| G-REG-2 | Registration | Lifetime mismatch (same module, same type, same key) | Throw InvalidOperationException | Critical |
| G-REG-3 | SetModule | Module name already finalized | Throw InvalidOperationException | Critical |
| G-REG-4 | Registration | IConfigureOptions/IPostConfigureOptions in module context | Throw InvalidOperationException | Critical |
| G-REG-5 | Registration | IServiceProvider/IServiceScopeFactory in module context | Throw InvalidOperationException | Critical |
| G-REG-6 | SetModule | Empty string module name | Throw InvalidOperationException | Critical |
| G-BUILD-1 | Build | Explicit string key matches registered module name | Throw InvalidOperationException | Critical |
| G-BUILD-2 | Build | Infrastructure type registered by module (defense-in-depth) | Throw InvalidOperationException | Critical |
| G-BUILD-3 | Build | Build() called twice | Throw InvalidOperationException | Critical |
| G-BUILD-4 | After Build | Registration attempted after Build() | Throw InvalidOperationException | Critical |
| G-RT-1 | Resolution | Module-scoped type from root provider | Returns null / throws with enhanced message | Warning |
| G-RT-2 | Resolution | Singleton receives IServiceProvider (not module-aware) | No error — design constraint | Informational |