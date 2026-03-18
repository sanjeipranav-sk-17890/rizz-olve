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
- **Message:** "Module '{module}' has already been finalized. Cannot reopen module registration context."

(... continue for every guardrail)

## Build-Time Guardrails

### G-BUILD-1: Reserved Key Violation
### G-BUILD-2: Infrastructure Type Registration Detection

## Runtime Guardrails

(Document any runtime checks, if applicable)

## Guardrail Summary Table

| ID | When | Condition | Action | Severity |
|---|---|---|---|---|
| G-REG-1 | Registration | Protected type + module context | Throw | Critical |
| G-REG-2 | Registration | Lifetime mismatch | Throw | Critical |
| G-REG-3 | SetModule | Module name reused | Throw | Critical |
| G-BUILD-1 | Build | Explicit key uses module name | Throw | Critical |
| ... | | | | |