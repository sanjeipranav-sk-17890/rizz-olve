# Module-Aware ServiceCollection — Compound Key Specification

## What This Document Covers

The key model is the core innovation. This document specifies:
- What a compound key is
- How it's constructed
- Equality semantics
- How it interacts with Microsoft's keyed service infrastructure
- Boxing considerations
- Hashing behavior

## Definition

A compound key combines two pieces of information:
1. **Module name** (string, never null for module registrations)
2. **Original key** (object?, null for non-keyed library registrations, any object for keyed)

## Construction Rules

| Library call | Module context | Compound key |
|---|---|---|
| `AddSingleton<IFoo, Bar>()` | "mail" | `("mail", null)` |
| `AddKeyedSingleton<IFoo, Bar>(StorageType.Local)` | "mail" | `("mail", StorageType.Local)` |
| `AddKeyedSingleton<IFoo, Bar>("custom")` | "mail" | `("mail", "custom")` |
| `AddSingleton<IFoo, Bar>()` | null (shared) | No compound key. Standard non-keyed. |
| `AddKeyedSingleton<IFoo, Bar>(StorageType.Local)` | null (shared) | No compound key. Standard keyed with StorageType.Local. |

## Equality Semantics

Two compound keys are equal if and only if:
- ModuleName equals (ordinal string comparison)
- OriginalKey equals (object.Equals)

| Key A | Key B | Equal? |
|---|---|---|
| ("mail", null) | ("mail", null) | Yes |
| ("mail", null) | ("chat", null) | No |
| ("mail", StorageType.Local) | ("mail", StorageType.Local) | Yes |
| ("mail", StorageType.Local) | ("mail", StorageType.Cloud) | No |
| ("mail", StorageType.Local) | ("chat", StorageType.Local) | No |
| ("mail", "custom") | ("mail", "custom") | Yes |
| ("mail", "custom") | ("mail", "Custom") | No (case-sensitive) |

## Hashing

GetHashCode must be consistent with Equals. Use HashCode.Combine(ModuleName, OriginalKey).

## Boxing Consideration

ModuleServiceKey is a struct. Microsoft's keyed service API accepts `object?` as the key parameter. Passing a struct as `object?` causes boxing (heap allocation per resolution).

### Mitigation options (with trade-offs):
1. **Accept boxing.** Overhead is ~20-50ns per resolution. Acceptable for most apps.
2. **Cache compound keys.** Pre-compute and store compound keys during registration. Resolution looks up cached boxed key instead of creating new one.
3. **Use class instead of struct.** Eliminates boxing but adds GC pressure for key creation.

### Recommendation:
Start with struct (option 1). Profile. If boxing is measurable in hot paths, implement caching (option 2).

## String Representation

ToString returns `[moduleName:originalKey]` or `[moduleName]` if original key is null. Used for diagnostics and error messages only. Not used for equality or hashing.