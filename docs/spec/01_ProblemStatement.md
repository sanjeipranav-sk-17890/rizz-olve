# Module-Aware ServiceCollection — Problem Statement & Motivation

## What This Document Covers

Why this library exists. What problems in `Microsoft.Extensions.DependencyInjection` it addresses. What it is NOT.

## Core Problem

`Microsoft.Extensions.DependencyInjection` treats `ServiceCollection` as a flat, unscoped list. When multiple independent libraries register services into the same collection, the following problems emerge with no built-in mechanism to prevent them:

### P1: Silent Registration Override

When two libraries register the same interface, the last registration wins for single-service resolution. No error. No warning. The first library silently receives the wrong implementation.

### P2: Lifetime Conflicts

When two libraries register the same interface with different lifetimes (e.g., Scoped vs Transient), the last registration wins. The first library's lifetime assumptions are silently violated.

### P3: Keyed Registration Collision

When two libraries independently choose the same keyed service key (because the key makes domain sense in both contexts), the registrations collide. Microsoft's container has no concept of "this key belongs to Library A."

### P4: No Shared Service Protection

Any library can override any registration, including foundational services like logging or configuration. There is no mechanism to mark certain registrations as host-owned and immutable.

### P5: Late Integration Cost

When an independently developed library is integrated into an existing composition root, interface and key collisions require manual refactoring proportional to the number of collisions multiplied by the number of consumers.

## What This Library Does

Extends `IServiceCollection` and `IServiceProvider` with module-awareness:
- Libraries register services using standard Microsoft DI APIs (no custom methods)
- The host assigns a module context before each library's registrations
- The collection auto-isolates registrations by module using compound keys
- Module-aware scopes auto-resolve the correct implementation through standard constructor injection
- Libraries don't know any of this is happening

## What This Library Does NOT Do

- Does NOT replace Microsoft's DI container (wraps it)
- Does NOT provide fault isolation (one broken module still crashes the container build)
- Does NOT support runtime module loading/unloading
- Does NOT auto-resolve across module boundaries (cross-module is explicit by design)

## Target Audience

Any .NET team composing multiple independent libraries into a single DI container where registration collisions, lifetime conflicts, or shared service overrides are a risk.