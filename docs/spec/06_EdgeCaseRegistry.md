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
### EC-002: Decorator Pattern (Scrutor) on Module-Keyed Registration
### EC-003: IOptions<T> with Configure<T> in Module Context
### EC-004: IServiceProvider Injection in Singleton
### EC-005: TryAdd with Module-Keyed Registrations
### EC-006: Factory-Based Registration with Closure Over Module Context
### EC-007: Instance-Based Registration in Module Context (Disposal Ownership)
### EC-008: ServiceDescriptor.IsKeyedService Detection for Various Registration Methods
### EC-009: Nested IEnumerable<IEnumerable<T>> Resolution
### EC-010: Resolving Module-Scoped Type from Root Provider (No Module Context)
### EC-011: Keyed Registration Where Original Key is a ModuleServiceKey (Recursive Compound)
### EC-012: Thread Safety During Registration Phase
### EC-013: Thread Safety During Resolution Phase
### EC-014: Concurrent Module Scope Creation
### EC-015: Disposing Module Scope While Sub-Scope Is Active
### EC-016: Registering IServiceProvider or IServiceScopeFactory Explicitly
### EC-017: Open Generic with Keyed Constraint
### EC-018: Keyed Service with null Key in Module Context
### EC-019: Empty Module (SetModule + no registrations + SetModule next)
### EC-020: Build() Called Twice
### EC-021: Registrations After Build()
### EC-022: Module Name is Empty String
### EC-023: Module Name Contains Special Characters
### EC-024: OriginalKey is a Complex Object with Custom Equals/GetHashCode
### EC-025: IEnumerable<T> Where T Has Both Module and Shared Registrations