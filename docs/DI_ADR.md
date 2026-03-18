# Trident DI Architecture Guide
## From Dependency Noodles to a Single Container

**Last updated:** 2026-03-11

---

## How to Read This Document

This document is structured as a story. Each part builds on the previous one. If you skip ahead, you will miss the *why* behind each decision.

- **Part 0** teaches the fundamentals. If you already know DI cold, skim it, but do not skip the lifetime section.
- **Parts 1–3** explain what went wrong in the old architecture and why it hurt.
- **Parts 4–5** present the new architecture and the patterns you will use daily.
- **Parts 6–7** are your migration playbook and quick-reference cheat sheets.

---

# PART 0 — DI Primer (Ground Zero)

## What Is a DI Container?

Think of a DI container as a **vending machine for objects**.

You tell it ahead of time: "When someone asks for a `ILogger`, give them an `AppLogger`." Later, any part of the app can walk up to the machine, press the `ILogger` button, and get the right object — without knowing how it was built, what constructor arguments it needed, or where the class lives.

Without DI, your code looks like this:

```csharp
// WITHOUT DI — you build everything yourself
// Every class must know how to construct its dependencies.
// Change the constructor of AppLogger? Fix it in 47 places.
public class MailService
{
    private readonly ILogger _logger;

    public MailService()
    {
        var config = new LoggingConfiguration(new LoggingOptions());
        var writer = new FileLogWriter("mail.log", @"C:\Logs");
        _logger = new AppLogger(config, writer); // tight coupling
    }
}
```

With DI, your code looks like this:

```csharp
// WITH DI — the container builds it for you
// MailService declares what it needs. The container figures out the rest.
public class MailService
{
    private readonly ILogger _logger;

    public MailService(ILogger logger)  // "I need a logger"
    {
        _logger = logger;  // container hands it in
    }
}
```

The class does not care *which* logger, *how* it was built, or *where* it came from. It just declares a dependency, and the container satisfies it.

---

## What `GetService<T>()` Actually Does

When you call `provider.GetService<ILogger>()`, here is what happens inside:

```
1. The container looks up its internal registry:
   "Do I have a registration for ILogger?"

2. If yes, it checks the lifetime:
   - Singleton → "Have I already built one? Return the same one."
   - Scoped    → "Have I built one in THIS scope? Return the same one."
   - Transient → "Build a brand new one every time."

3. It checks the constructor of the implementation type (e.g., AppLogger):
   - Does AppLogger need an ILoggingConfiguration? Resolve that first. (Recursive)
   - Does AppLogger need an ILogWriter? Resolve that first.

4. Once all constructor arguments are resolved, it calls:
   new AppLogger(resolvedConfig, resolvedWriter);

5. It returns that object to you.
```

Important: the container builds the *entire dependency tree* automatically. If `AppLogger` needs `ILoggingConfiguration`, and `LoggingConfiguration` needs `IOptions<LoggingOptions>`, the container resolves the whole chain. You do not wire any of this by hand.

If a type is not registered, `GetService<T>()` returns `null`. Its stricter cousin `GetRequiredService<T>()` throws an exception instead. **Prefer `GetRequiredService<T>()`** — you want a fast, loud failure at startup, not a `NullReferenceException` five minutes later in production.

---

## Lifetimes — The Most Important DI Decision You Will Make

Every registration has a **lifetime** that controls how many instances the container creates.

### The Analogy

| Lifetime | Real-World Analogy |
|---|---|
| **Singleton** | The office printer. One printer, everyone shares it, it exists for the entire life of the office. |
| **Scoped** | A whiteboard in a meeting room. Everyone in *that meeting* shares the same whiteboard. Next meeting gets a fresh one. |
| **Transient** | A paper cup at the water cooler. Every person gets a new cup. Nobody shares. |

### The Code

```csharp
var services = new ServiceCollection();

// SINGLETON — one instance for the entire application lifetime
// Use for: loggers, configuration, app-wide caches, HTTP client factories
services.AddSingleton<ILogger, AppLogger>();

// SCOPED — one instance per scope (a scope is an explicit boundary you create)
// Use for: database connections, unit-of-work objects, per-request state
services.AddScoped<IDBAdapter, SQLiteDBAdapter>();

// TRANSIENT — a new instance every time someone asks
// Use for: stateless utilities, lightweight operations, disposable helpers
services.AddTransient<IEmailValidator, EmailValidator>();
```

### Why This Matters (It Is Not Cosmetic)

Choosing the wrong lifetime causes real bugs:

| Mistake | What Happens |
|---|---|
| Stateful service registered as Transient | State is lost between calls because each call gets a new instance |
| Disposable service registered as Transient without tracking | Memory leak — the container does not track transient disposables by default |
| Scoped service injected into a Singleton | The scoped service lives forever inside the singleton — called a **captive dependency**. It holds stale state and never disposes. |
| Singleton service registered in multiple containers | You get multiple "singletons" — see Part 3 |

**Rule of thumb:** When in doubt, start with Singleton. Only drop to Scoped when you need per-operation isolation. Only use Transient for genuinely stateless, lightweight objects.

---

## ServiceCollection and BuildServiceProvider

The DI workflow has two distinct phases:

**Phase 1: Registration (writing the menu)**

```csharp
// Phase 1 — tell the container WHAT to build and HOW
var services = new ServiceCollection();
services.AddSingleton<ILogger, AppLogger>();
services.AddScoped<IDBAdapter, SQLiteDBAdapter>();
services.AddTransient<IEmailValidator, EmailValidator>();
```

At this point, nothing is built. No objects are created. You are just writing a list of instructions.

**Phase 2: Build (opening the restaurant)**

```csharp
// Phase 2 — build the actual container from the instructions
var provider = services.BuildServiceProvider();
```

Now the container is live. You can resolve services from it:

```csharp
var logger = provider.GetRequiredService<ILogger>();
```

**Critical rule:**  
`BuildServiceProvider()` should be called **exactly once** in your application. Every additional call creates a completely separate container with its own set of singleton instances. This is the root cause of the bugs described in Parts 2–3.

### ValidateScopes and ValidateOnBuild

`BuildServiceProvider()` accepts options that catch bugs at startup:

```csharp
var provider = services.BuildServiceProvider(new ServiceProviderOptions
{
    // Catches captive dependencies (scoped service inside singleton)
    ValidateScopes = true,

    // Verifies all registrations can actually be resolved (no missing dependencies)
    ValidateOnBuild = true
});
```

**Always enable both in development.** They turn silent runtime failures into loud startup crashes.

---

## Keyed Services

Sometimes you need multiple implementations of the same interface, selected by a key. .NET 8+ supports this natively:

```csharp
// Registration — use an enum as the key for type safety
public enum StorageType { Local, Cloud, Hybrid }

services.AddKeyedSingleton<IStorageService, LocalStorageService>(StorageType.Local);
services.AddKeyedSingleton<IStorageService, CloudStorageService>(StorageType.Cloud);
services.AddKeyedSingleton<IStorageService, HybridStorageService>(StorageType.Hybrid);
```

```csharp
// Resolution by key — injected via attribute
public class BackupManager
{
    private readonly IStorageService _storage;

    public BackupManager(
        [FromKeyedServices(StorageType.Cloud)] IStorageService storage)
    {
        _storage = storage;
    }
}
```

```csharp
// Or resolved manually from the provider
var cloudStorage = provider.GetRequiredKeyedService<IStorageService>(StorageType.Cloud);
```

**When to use:** When you have multiple strategies, adapters, or implementations of the same contract and the choice is known at composition time (not at runtime — for runtime decisions, see Factory pattern in Part 5).

**Prefer enums or string Constants as keys.**   Enums \string constants give you IntelliSense and compile-time safety.

---

## The IOptions Pattern

The `IOptions<T>` pattern separates configuration data from the code that uses it.

**Step 1: Define an options class (a plain POCO)**

```csharp
// A simple class with properties — no interfaces, no base classes
public class LoggingOptions
{
    public string LogFolderPath { get; set; } = string.Empty;
    public string LogBaseFileName { get; set; } = "App";
    public LogLevel LogLevel { get; set; } = LogLevel.Info;
    public bool EnablePerformanceLogging { get; set; }
}
```

**Step 2: Bind it to configuration at registration time**

```csharp
// Bind from appsettings.json section
services.Configure<LoggingOptions>(configuration.GetSection("Logging"));

// OR configure in code
services.Configure<LoggingOptions>(options =>
{
    options.LogFolderPath = @"C:\Logs";
    options.LogBaseFileName = "Trident";
});
```

**Step 3: Inject and use**

```csharp
public class AppLogger : ILogger
{
    private readonly LoggingOptions _options;

    // IOptions<T> wraps your options class
    // Access the values via .Value
    public AppLogger(IOptions<LoggingOptions> options)
    {
        _options = options.Value;
    }
}
```

### IOptions vs IOptionsMonitor vs IOptionsSnapshot

| Type | Lifetime | Reloads on config change? | Use when |
|---|---|---|---|
| `IOptions<T>` | Singleton | No — reads once at startup | Config is static for the app's lifetime |
| `IOptionsSnapshot<T>` | Scoped | Yes — per scope | Config can change and you want per-request freshness |
| `IOptionsMonitor<T>` | Singleton | Yes — push-based notifications | Config can change and you need real-time reaction |

For Trident, prefer `IOptions<T>` for most cases. Our configuration does not hot-reload in a desktop app.

### PostConfigure — Layered Overrides

`PostConfigure` runs *after* all `Configure` calls, letting you apply final overrides:

```csharp
// First: bind from appsettings.json
services.Configure<LoggingOptions>(configuration.GetSection("Logging"));

// Then: override specific values (runs after binding)
services.PostConfigure<LoggingOptions>(options =>
{
    #if DEBUG
    options.LogBaseFileName = "Trident_Debug";
    options.EnablePerformanceLogging = true;
    #endif
});
```

This is how `AddClientLogger()` in Trident applies debug-specific overrides on top of the JSON-bound values.

---

# PART 1 — The Original Sin: WinCommon and Dependency Noodles

## What WinCommon Was Supposed to Be

WinCommon (`ZohoWinCommon`) was designed as a shared .NET Standard library for pure utilities, helpers, and cross-cutting abstractions. UWPCommon (`ZohoUWPCommon`) was its platform-specific counterpart.

The intent was clean:

```
WinCommon  = Pure .NET helpers, utils, extensions, models
UWPCommon  = UWP-specific common code (file pickers, toast notifications, etc.)
Modules    = Mail, Chat, Calendar, Notes, Desk — each with their own logic
```

## What Actually Happened

Over time, WinCommon became the **junk drawer of the codebase**. Teams from every module started dumping their contracts (interfaces), implementations, and even module-specific business logic into it because it was the path of least resistance.

Here is the actual folder structure of WinCommon today:

```
ZohoWinCommon/
├── Analytics/           ← analytics contracts and data handlers
├── Annotations/         ← drawing/annotation system (module-specific!)
├── Contract/            ← interfaces for ForceSignOut, GlobalNotifications, Views
├── CrashLogs/           ← crash logging infrastructure
├── Data/                ← response parsers, data handlers
├── DeepLinking/         ← deep linking handler (should be its own library)
├── DeviceSelection/     ← device selection utils
├── DI/                  ← DIServiceProviderBase, WinCommonDIServiceProvider
├── Encryption/          ← encryption contracts
├── Error/               ← error types (ZError, ZExceptions)
├── Extensions/          ← 20+ extension method files
├── Images/              ← ?
├── L10N/                ← localization
├── Migration/           ← DB migration system 
├── Model/               ← 15+ model classes (AppSetting, BadgeCount, DiagnosticInfo...)
├── NetworkTransfer/     ← file download / upload system
├── Notification/        ← The architectural equivalent of yelling into a void and hoping the right person hears
├── Services/            ← service layer
├── Settings/            ← settings infrastructure
├── StorageItemAccess/   ← storage permissions (with its own DI provider!)
├── Transaction/         ← transaction manager
├── UseCase/             ← use case base
├── Util/                ← more utilities
├── VOIP/                ← VOIP system (with its own DI provider!)
├── Web/                 ← urls static class
├── ZDateTimeFormatter/  ← date formatting
├── ZProfilePic/         ← profile picture handling
├── ZURLLauncher/        ← URL launching system
└── ...
```

**The problem is visible just from the folder names.** A library called "WinCommon" has no business containing VOIP, Migration, Notifications, ProfilePic, or DeepLinking. These are module-specific concerns that ended up in the shared library because "everyone already references WinCommon."

## The Dependency Domino Effect

When WinCommon absorbs everything, a vicious cycle forms:

```
┌────────────────────────────────────────────────────────────────────────┐
│                        THE BLOAT CYCLE                                │
│                                                                       │
│   Module A needs ZTransactionManager (in WinCommon/Transaction)       │
│       → Must reference ALL of WinCommon                               │
│           → WinCommon needs SQLiteAdapter for some other util         │
│               → Now Module A transitively depends on SQLiteAdapter    │
│                   → Even though Module A never uses SQLite            │
│                                                                       │
│   Module B adds a new contract to WinCommon                           │
│       → Every module that references WinCommon gets recompiled        │
│           → Build times increase                                      │       
│                   → Technical debt compounds                          │
└────────────────────────────────────────────────────────────────────────┘
```

### Concrete Symptoms the Team Recognized

**1. Slow Startup**  
Every module must load WinCommon, which drags in 30+ namespaces and their transitive dependencies — even if the module only needs one utility class.

**2. Untestable Units**  
To test a class that depends on something in WinCommon, you must satisfy the entire WinCommon dependency chain. Unit tests become integration tests by accident.

**3. Circular Dependencies**  
Module A puts an interface in WinCommon. Module B implements it. Module A needs the implementation. Now A references WinCommon which conceptually depends on B which depends on A. The code compiles (via interface indirection), but the architecture is circular.

**4. Fear of Touching Base Classes**  
`DotNetDIServiceProviderBase` (the DI base class in WinCommon) is inherited by every module's DI provider. Changing one line in the base class could break Mail, Chat, Calendar, Notes, Desk, Tasks, and Connect simultaneously. Nobody dares to refactor it.

**5. The Path of Least Resistance**  
WinCommon was the easiest place to put new code because every module already referenced it. No new project needed, no dependency decisions to make — it just worked. Over time, many small additions added up, and the library grew well beyond its original scope.

## The DI Base Class: Ground Zero of the Coupling

The real damage was not just in the code organization. It was in the DI architecture. Here is `DotNetDIServiceProviderBase` — the base class every module's DI provider inherits from:

```csharp
// ZohoWinCommon/DI/DIServiceProviderBase.cs
public abstract class DotNetDIServiceProviderBase : IServiceProvider
{
    private IServiceProvider Container { get; set; }

    protected virtual void BuildServiceProvider(
        IServiceCollection servicesCollection,
        bool addDefaultServices = true)
    {
        if (addDefaultServices)
        {
            // Forces every child container to pull from WinCommonDIServiceProvider
            servicesCollection.AddSingleton(typeof(IPasswordProvider),
                WinCommonDIServiceProvider.Instance.GetService<IPasswordProvider>());

            servicesCollection.AddSingleton(typeof(IDBAdapter), typeof(SQLiteDBAdapter));

            servicesCollection.AddSingleton(typeof(IHttpHandlerFactory),
                WinCommonDIServiceProvider.Instance.GetService<IHttpHandlerFactory>());

            servicesCollection.AddSingleton<INetworkAdapter, ZNetworkAdapter>();

            // ... 8 more services pulled from WinCommonDIServiceProvider ...
        }

        Container = servicesCollection.BuildServiceProvider(); // ← BUILDS A NEW CONTAINER
    }
}
```

**Observe what this does:**

1. It pulls services from `WinCommonDIServiceProvider.Instance` (a static singleton)
2. It re-registers them into a *new* `ServiceCollection`
3. It calls `BuildServiceProvider()` — creating *yet another* container
4. **Every module that inherits this class gets its own separate container**

### The Problem Statement

> **A base class that builds containers, distributes services, and requires every module to inherit from it is not dependency injection — it is a service locator wearing a trench coat. It just happens to also couple every module to WinCommon, make unit testing a theoretical exercise.**

---

# PART 2 — First Fix: "Build Yourself" Pattern

## What Changed

The team recognized that inheriting from WinCommon's bloated base classes was unsustainable. The first migration step was a shift: instead of inheriting from `DotNetDIServiceProviderBase`, each module or library would:

1. Receive a `ServiceCollection` from the host
2. Add its own registrations to that collection
3. Build its own container from the result

This is visible in the current `App.xaml.cs`:

```csharp
// ZApp.Host/App.xaml.cs — current state
private void BuildServiceProvider()
{
    var services = new ServiceCollection();

    var configuration = new ConfigurationBuilder()
        .SetBasePath(AppContext.BaseDirectory)
        .AddJsonFile("appsettings.json", optional: false, reloadOnChange: false)
        .Build();

    // Step 1: Add services via extension methods — the GOOD part
    services.AddHostCoreServices(configuration)
            .AddViewAdapter()
            .AddViewManager()
            .AddWindowFactory()
            .AddShellFactory<AppShellFactory>()
            .AddZAppearance()
            .AddAppInitializationPipeline()
            .AddCommonUtils(opts => opts.DefaultSettingsContainerName = "TRex");

    // Step 2: Pass the collection to ComponentsDIServiceProvider
    // It calls BuildServiceProvider() internally — creates Container #1
    ComponentsDIServiceProvider.Initialize(services);

    // Step 3: Build ANOTHER provider from the SAME collection
    // Creates Container #2
    IOC.Instance.InitializeServices(services.BuildServiceProvider());

    // Step 4: ZAppServiceManager creates yet ANOTHER internal container
    // Creates Container #3
    ZAppServiceManager.Initialize("TRex");
}
```

### And in the legacy UWP codebase, it was worse — much worse:

```csharp
// ZohoUWPMailSuite/AppSuite/InitializationManager.cs — legacy production code (abridged)
public override void InitializeDI()
{
    // Container 1: FileSystemProvider
    FileSystemProvider.Initialize(
        FileSystemProviderUtil.GetDefaultServices(new ServiceCollection()...));

    // Container 2: StorageItemPermissionDIProvider
    StorageItemPermissionDIProvider.Instance.InitializeDI();

    // Container 3: WinCommon
    ZCommonServiceManager.InitializeWinCommonDI(serviceCollection);

    // Container 4: ComponentsDIServiceProvider
    ComponentsDIServiceProvider.Initialize(new ServiceCollection()...);

    // Container 5: InAppToast
    ZUWPInAppToastServiceInitializer.Instance.Initialize();

    // Container 6: WinAppSuiteLib
    WinAppSuiteLibDIServiceProvider.Initialize(winAppSuiteServices);

    // Container 7: MailCommon
    MailCommonDIServiceProvider.Initialize(services);

    // Container 8: MailStreams (MailDI)
    MailDIServiceProvider.Initialize(mailStreamsServices);

    // Container 9: WidgetUI
    WidgetUIDIServiceProvider.Instance.Initialize(servicesCollection);

    // Container 10: EWidgetUI
    EWidgetUIDIServiceProvider.Instance.Initialize(_EWidgetServicesCollection);

    // Container 11: ContactDetail
    ContactDetailDIServiceProvider.Instance.Initialize(servicesCollectionContacts);

    // Container 12: Tasks
    TasksServiceManager.InitializeDI(tasksServices);

    // Container 13 & 14: Streams
    StreamsLibManager.InitializeDI(streamsServices);
    StreamsLibraryManager.InitializeDI(streamsServices);

    // Container 15: Chat
    ChatServiceManager.InitializeDI(chatServices);

    // Container 16: Editor
    EditorVMManager.InitializeServiceCollection();

    // Container 17: FileParser
    LocalFileServiceManager.InitializeFileParserDI(fileParserServiceCollection);

    // Container 18: NativeInterop
    NativeInteropProvider.Initialize();

    // Container 19: StreamsCollab
    StreamsCollabServiceManager.Instance.InitializeAsync(...);

    // Container 20: Desk
    DeskServiceManager.InitializeUIDIServices();
}
```

**That is twenty separate DI containers initialized in a single method.** Each with `new ServiceCollection()`. Each calling `BuildServiceProvider()` internally.

## What This Pattern Solved ✅

| Before (Inheritance) | After (Build Yourself) |
|---|---|
| Every module inherits from WinCommon base | Modules are self-contained — no inheritance |
| WinCommon changes break everything | Each module owns its registrations |
| Base class forces dependencies on you | You choose what goes into your collection |
| Module code lives in WinCommon | Module code stays in the module |

This was genuine progress. The team broke free from the inheritance chain.

## What This Silently Introduced ⚠️

But every one of those `Initialize()` calls does something devastating. It calls `BuildServiceProvider()` inside, creating a completely isolated container.

And that means every "singleton" is only singleton *within its own container*.

This leads us to Part 3: the most important bug in Trident's DI architecture.

---

# PART 3 — The Silent Killer: Singleton Illusion

## The Core Problem

When every module builds its own container, `AddSingleton` is a **lie**.

Here is why. `AddSingleton<ILogger, AppLogger>()` means: "within *this container*, create only one `AppLogger` and reuse it."

But if you build 5 containers that each register `ILogger`:

```
Container 1 (Components)   → AppLogger instance #1
Container 2 (IOC)          → AppLogger instance #2
Container 3 (ZAppService)  → AppLogger instance #3
Container 4 (Mail)         → AppLogger instance #4
Container 5 (Chat)         → AppLogger instance #5
```

You now have **five "singletons"** of the same class. They do not share state. They do not share file handles. They do not coordinate. The entire point of making something singleton — one instance, one source of truth — is defeated.

### Visual: The Singleton Illusion

```
What you THINK you have:          What you ACTUALLY have:

┌─────────────────────┐           ┌──────────┐ ┌──────────┐ ┌──────────┐
│     Application     │           │Container1│ │Container2│ │Container3│
│  ┌───────────────┐  │           │┌────────┐│ │┌────────┐│ │┌────────┐│
│  │   ILogger     │  │           ││ILogger ││ ││ILogger ││ ││ILogger ││
│  │  (singleton)  │  │           ││inst #1 ││ ││inst #2 ││ ││inst #3 ││
│  │  ONE instance │  │           │└────────┘│ │└────────┘│ │└────────┘│
│  └───────────────┘  │           │┌────────┐│ │┌────────┐│ │┌────────┐│
│         │           │           ││IDBAdapt││ ││IDBAdapt││ ││IDBAdapt││
│    Used by ALL      │           ││inst #1 ││ ││inst #2 ││ ││inst #3 ││
│    modules          │           │└────────┘│ │└────────┘│ │└────────┘│
└─────────────────────┘           └──────────┘ └──────────┘ └──────────┘
                                  3 "singletons" = 3 separate objects
```

### Real Consequence: The Logging Bug

Consider `ILogger`. If each container gets its own `AppLogger`, and each `AppLogger` opens its own file handle to write logs:

- In the best case, you get duplicate log entries (both loggers write the same event)
- In the worst case, you get file locking conflicts (two loggers fighting over the same file)
- In the debugging case, you see logs in one container's logger but not another's, because `ILogger` resolved in Container 1 is a different *object* than `ILogger` resolved in Container 2

The same problem applies to `IDBAdapter`, `INetworkAdapter`, `IPasswordProvider`, and every other "singleton" that was duplicated across containers.

## The Band-Aid: Class-Level Singletons

When developers discovered that DI singletons were not truly singleton, many resorted to a classic workaround: implementing the singleton pattern at the *class level*, bypassing DI entirely:

```csharp
// THE ANTI-PATTERN — class-level singleton to "fix" the DI singleton problem
public sealed class WinCommonDIServiceProvider : DotNetDIServiceProviderBase
{
    // Static instance — guaranteed one per process
    public static WinCommonDIServiceProvider Instance
    {
        get { return WinCommonDIServiceProviderSingleton.Instance; }
    }

    private class WinCommonDIServiceProviderSingleton
    {
        static WinCommonDIServiceProviderSingleton() { }
        internal static readonly WinCommonDIServiceProvider Instance
            = new WinCommonDIServiceProvider();
    }

    // Now other containers pull from THIS static instance:
    // WinCommonDIServiceProvider.Instance.GetService<IPasswordProvider>()
}
```

This was visible across the codebase:

- `WinCommonDIServiceProvider.Instance`
- `MigrationDIServiceProvider.Instance`
- `ComponentsDIServiceProvider.Instance`
- `StorageItemPermissionDIProvider.Instance`
- `VOIPDIServiceProvider.Instance`

### Why This Is Worse Than the Original Problem

| Problem | Impact |
|---|---|
| Bypasses DI entirely | The whole point of DI is to inject dependencies. Static singletons are the opposite — they are global mutable state accessed directly. |
| Untestable | You cannot substitute a test double for `WinCommonDIServiceProvider.Instance` without reflection hacks. |
| Hidden coupling | Code depends on a static accessor that does not appear in the constructor. You cannot see the dependency by reading the constructor signature. |
| Initialization order landmines | If `CommonMigrationHandler` (a static class) accesses `MigrationDIServiceProvider.Instance` in a static field initializer, and that happens before `Initialize()` is called, you get a `NullReferenceException`. This exact bug exists in production — documented as a known issue. |
| Lifetime confusion | Is the service managed by DI? By the static singleton? Both? Which one wins? (Answer: it depends on which container you ask.) |

## Why `App.xaml.cs` Was a Step in the Right Direction But Still Broken

The current `App.xaml.cs` shows the team *trying* to centralize registration:

```csharp
services.AddHostCoreServices(configuration)
        .AddViewAdapter()
        .AddViewManager()
        .AddWindowFactory()
        .AddShellFactory<AppShellFactory>()
        .AddZAppearance()
        .AddAppInitializationPipeline()
        .AddCommonUtils(opts => opts.DefaultSettingsContainerName = "TRex");
```

This part is correct. All registrations go into one `ServiceCollection`. The extension method pattern (`AddXxx`) is the right approach.

**But then it does this:**

```csharp
ComponentsDIServiceProvider.Initialize(services);                    // builds Container #1
IOC.Instance.InitializeServices(services.BuildServiceProvider());    // builds Container #2
ZAppServiceManager.Initialize("TRex");                               // builds Container #3
```

Three calls. Three containers. Three separate sets of "singletons."

The registration was centralized. The *building* was not. And it is the building that creates the actual objects.

### The Conclusion

> **The singleton contract is broken by design. Every `BuildServiceProvider()` call creates a new universe. Multiple universes cannot share a singleton.**

---

# PART 4 — The Real Fix: Single DI Container + Scopes

## The Core Philosophy

Everything in Parts 1–3 boils down to one sentence:

> **Register everywhere, build once.**

Every library, module, component, and adapter can add registrations to the shared `ServiceCollection`. But only the application host — the composition root — calls `BuildServiceProvider()`. Nobody else. Ever.

## One Container, One Source of Truth

```
┌─────────────────────────────────────────────────────────────────────┐
│                    APPLICATION HOST (Composition Root)               │
│                                                                     │
│  var services = new ServiceCollection();                            │
│                                                                     │
│  // Every library just ADDS registrations                           │
│  services.AddHostCoreServices(configuration);                       │
│  services.AddViewAdapter();                                         │
│  services.AddViewManager();                                         │
│  services.AddWindowFactory();                                       │
│  services.AddZAppearance();                                         │
│  services.AddAppInitializationPipeline();                           │
│  services.AddCommonUtils(...);                                      │
│                                                                     │
│  // BUILD ONCE — this is the ONLY BuildServiceProvider()            │
│  var rootProvider = services.BuildServiceProvider();                 │
│                                                                     │
│  // Static accessors receive the BUILT provider — they do NOT build │
│  IOC.Instance.InitializeServices(rootProvider);                     │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
                              │
                    ┌─────────┴─────────┐
                    │  rootProvider      │
                    │                   │
                    │  ILogger → inst#1 │  ← ONE logger for the entire app
                    │  IDBAdapter → ... │
                    │  IConfig → ...    │
                    │                   │
                    └───────────────────┘
```

Now `AddSingleton` actually means singleton. One container. One instance. Used everywhere.

## What Changes for Libraries

Libraries stop calling `BuildServiceProvider()`. They only expose an `AddXxx()` extension method:

**Before (broken):**

```csharp
// Library creates its own container — WRONG
public sealed class ZAppServiceManager : DIServiceProviderBase
{
    public static void Initialize(string serviceName, IServiceCollection? services = default)
    {
        services ??= new ServiceCollection();
        services.AddSQLiteAdapter();
        services.AddSingleton<IZAppDBHandler>(...);

        _instance.Value.BuildServiceProvider(services); // ← ANOTHER container
    }
}
```

**After (correct):**

```csharp
// Library only registers — host builds
public static class ZAppServiceCollectionExtensions
{
    public static IServiceCollection AddZAppServices(
        this IServiceCollection services)
    {
        services.AddSQLiteAdapter();
        services.AddSingleton<IZAppDBHandler>(sp =>
            new ZAppDBHandler(sp.GetRequiredService<IDBAdapter>()));
        services.AddSingleton<ICreateTableDataManager, CreateTableDataManager>();
        services.AddSingleton<IAddUserDataManager, AddUserDataManager>();
        
        return services; // ← returns the collection, does NOT build
    }
}
```

The library does not know or care about the container. It just declares registrations.

## Introducing Scopes — Controlled Lifetime Boundaries

A scope is a boundary within the same container. It controls when scoped services are created and disposed, without creating a separate container.

### The Analogy

Think of the root container as a **hotel**. The hotel has permanent services — a reception desk (Singleton) that serves all guests. A scope is like checking into a **hotel room**. Within that room, you get a fresh set of towels (Scoped services). When you check out, the towels are collected and disposed. But the reception desk is still the same one shared by everyone.

```
┌─────────────────────────────────────────────┐
│              ROOT CONTAINER (Hotel)          │
│                                              │
│  ILogger (Singleton) ──────────────────────┐ │
│  IAppConfig (Singleton) ──────────────────┐│ │
│                                            ││ │
│  ┌─────────── Scope 1 (Room 101) ────────┐││ │
│  │  IDBAdapter (Scoped) — fresh instance │││ │
│  │  Uses same ILogger ←──────────────────┘││ │
│  │  Uses same IAppConfig ←────────────────┘│ │
│  └─────────────────────────────────────────┘ │
│                                              │
│  ┌─────────── Scope 2 (Room 102) ────────┐  │
│  │  IDBAdapter (Scoped) — different inst │  │
│  │  Uses same ILogger ←─── SAME object   │  │
│  │  Uses same IAppConfig ←─ SAME object  │  │
│  └─────────────────────────────────────────┘ │
│                                              │
└──────────────────────────────────────────────┘
```

Key insight: **singletons are shared across all scopes.** That is how you maintain one logger, one config, one set of app-wide services — while still giving each operation its own database connection or unit-of-work.

### Scopes in Code

```csharp
var rootProvider = services.BuildServiceProvider();

// Creating a scope — like checking into a hotel room
using var scope = rootProvider.CreateScope();
var scopedProvider = scope.ServiceProvider;

// Scoped services are fresh within this scope
var db = scopedProvider.GetRequiredService<IDBAdapter>();

// Singletons are the SAME instance as the root
var logger = scopedProvider.GetRequiredService<ILogger>();
// logger here IS the same object as rootProvider.GetRequiredService<ILogger>()

// When 'using' block ends, scope is disposed:
// - Scoped IDBAdapter is disposed (connection closed)
// - Singleton ILogger is NOT disposed (it belongs to the root)
```

### POC Proof: Single Container with Scopes

The `POC.SingleProvider` project proved this architecture works with Trident-style services. Here is the demonstration:

**Setup: One collection, one provider**

```csharp
// Program.cs — composition root
var services = new ServiceCollection();

// All adapters and services registered ONCE
services.AddScoped<IDBAdapter, DBAdapter>();
services.AddScoped<INetworkAdapter, NetworkAdapter>();
services.AddScoped<IMailService, MailService>();
services.AddScoped<IChatService, ChatService>();
services.AddScoped<ICalendarService, CalendarService>();

var appProvider = services.BuildServiceProvider(); // ← ONCE
```

**Pattern A — Isolated Scopes (each service gets its own adapters)**

```csharp
// Three scopes — each service gets its own DB and Network adapters
using var scope1 = appProvider.CreateScope();
MailLibraryManager.InitializeDI(scope1.ServiceProvider); // ← pass the scope's provider to the library
using var scope2 = appProvider.CreateScope();
ChatLibraryManager.InitializeDI(scope2.ServiceProvider);
using var scope3 = appProvider.CreateScope();
CalendarLibraryManager.InitializeDI(scope3.ServiceProvider);

var mail     = MailDI.GetRequiredService<IMailService>();
var chat     = ChatDI.GetRequiredService<IChatService>();
var calendar = CalendarDI.GetRequiredService<ICalendarService>();

// Output:
// [DBAdapter] Created: 3b4e7090     ← scope1
// [DBAdapter] Created: 8408d863     ← scope2
// [DBAdapter] Created: 7462296a     ← scope3
// [MailService]     DB: 3b4e7090     ← unique
// [ChatService]     DB: 8408d863     ← unique
// [CalendarService] DB: 7462296a     ← unique
```

**The critical insight:** Switching between shared and isolated adapters requires **zero changes to adapter code, zero changes to service code, zero changes to registration.** Only the scope wiring changes.

### Before vs After: Side-by-Side Comparison

| Dimension | Old: N Containers | New: Single Container + Scopes |
|---|---|---|
| Number of `ServiceProvider` instances | N (one per module) | 1 |
| `AddSingleton` means... | One per container (N total) | One per application (truly global) |
| Cross-service sharing | Impossible without static hacks | Natural — same scope shares instances |
| Service isolation | Always forced (can't share even if you need to) | Controlled — host decides via scope boundaries |
| Correct disposal | Risky — who disposes which container? | Automatic — scope disposes scoped services |
| Testability | Hard — static singletons everywhere | Easy — build a test container with mocks |
| Host control | None — each library owns its container | Full — host is the composition root |

---

# PART 5 — Real World Patterns in the New Architecture

## Strategy Registry Pattern

**What it is:** Registering multiple implementations of the same interface, then selecting the right one based on context.

**Where it fits:** When you have several ways to do the same thing (e.g., different storage backends, different authentication providers, different notification channels) and the choice is known at registration or composition time.

**Code example:**

```csharp
// Registration — keyed by enum for type safety
public enum NotificationChannel { InApp, Push, Email }

services.AddKeyedSingleton<INotificationSender, InAppNotificationSender>(NotificationChannel.InApp);
services.AddKeyedSingleton<INotificationSender, PushNotificationSender>(NotificationChannel.Push);
services.AddKeyedSingleton<INotificationSender, EmailNotificationSender>(NotificationChannel.Email);

// Injection — consumer declares which key it needs
public class AlertService
{
    private readonly INotificationSender _sender;

    public AlertService(
        [FromKeyedServices(NotificationChannel.Push)] INotificationSender sender)
    {
        _sender = sender;
    }
}
```

**Alternatively, inject all implementations:** If you need to iterate over all strategies (e.g., "send to all channels"), inject `IEnumerable<INotificationSender>`:

```csharp
public class BroadcastService
{
    private readonly IEnumerable<INotificationSender> _senders;

    // DI automatically injects ALL registered INotificationSender implementations
    public BroadcastService(IEnumerable<INotificationSender> senders)
    {
        _senders = senders;
    }

    public async Task NotifyAllAsync(string message)
    {
        foreach (var sender in _senders)
            await sender.SendAsync(message);
    }
}
```

**Warning:** Do not register 50 strategies just because you can. If you find yourself with more than ~5–6 keyed registrations of the same interface, consider whether a factory pattern with a configuration-driven lookup would be cleaner.

---

## Factory Pattern

**What it is:** A class that creates objects at runtime, using the container for dependency resolution but adding runtime parameters.

**Where it fits:** When the decision of *which* implementation to create cannot be made at registration time — it depends on user input, database state, or runtime configuration.

**Code example:**

```csharp
// The factory interface
public interface IMailClientFactory
{
    IMailClient Create(AccountType accountType, string userId);
}

// The factory implementation — registered in DI, resolves shared services from the container
internal class MailClientFactory : IMailClientFactory
{
    private readonly IServiceProvider _provider;

    public MailClientFactory(IServiceProvider provider)
    {
        _provider = provider;
    }

    public IMailClient Create(AccountType accountType, string userId)
    {
        // Runtime decision — cannot be made at registration time
        var logger = _provider.GetRequiredService<ILogger>();
        var network = _provider.GetRequiredService<INetworkAdapter>();

        return accountType switch
        {
            AccountType.IMAP => new ImapMailClient(logger, network, userId),
            AccountType.Exchange => new ExchangeMailClient(logger, network, userId),
            AccountType.ZohoMail => new ZohoMailClient(logger, network, userId),
            _ => throw new ArgumentOutOfRangeException(nameof(accountType))
        };
    }
}

// Registration
services.AddSingleton<IMailClientFactory, MailClientFactory>();

// Usage
public class MailService
{
    private readonly IMailClientFactory _factory;

    public MailService(IMailClientFactory factory)
    {
        _factory = factory;
    }

    public async Task SendAsync(Account account, Email email)
    {
        // Decision at runtime based on account type
        var client = _factory.Create(account.Type, account.UserId);
        await client.SendAsync(email);
    }
}
```

**Warning:** Do not inject `IServiceProvider` directly into business classes. Only factories and framework-level infrastructure should hold a reference to the provider. If you find yourself writing `provider.GetRequiredService<T>()` inside a domain service, you are using the service locator anti-pattern — restructure so the dependency is constructor-injected instead.

---

## Decision Guide: What Goes into the Single Container?

Use this flowchart when deciding where a class belongs:

```
  START HERE
      │
      ▼
  ┌──────────────────────────────────┐
  │ Does it need other services?     │
  │ (logger, DB, config, network,    │
  │  adapters, options, etc.)        │
  └───────────────┬──────────────────┘
                  │
        ┌─────YES─┴─NO──────┐
        ▼                    ▼
  ┌───────────┐    ┌─────────────────────────┐
  │           │    │ Is it a plain data class │
  │ REGISTER  │    │ (DTO, model, record)?   │
  │  IN DI    │    └────────────┬────────────┘
  │           │           ┌─YES─┴─NO──┐
  │  (pick a  │           ▼           ▼
  │  lifetime │    ┌────────────┐  ┌──────────────────────────┐
  │  below)   │    │ Use 'new'  │  │ Does it hold data that   │
  │           │    │ directly.  │  │ changes between calls?   │
  └─────┬─────┘    │ No DI.     │  └────────────┬─────────────┘
        │          └────────────┘         ┌─YES─┴─NO──┐
        ▼                                 ▼           ▼
  ┌──────────────────────────┐    ┌────────────┐  ┌──────────────────┐
  │ How long should it live? │    │ REGISTER   │  │ Is it stateless  │
  └─────────────┬────────────┘    │ IN DI as   │  │ with no deps?    │
                │                 │ Scoped or  │  │ (e.g., string    │
     ┌──────────┼──────────┐      │ Singleton  │  │  extensions,     │
     ▼          ▼          ▼      └────────────┘  │  math helpers)   │
 ┌────────┐ ┌────────┐ ┌────────┐                 └───────┬──────────┘
 │SINGLE- │ │SCOPED  │ │TRANSI- │                   ┌─YES─┴─NO──┐
 │TON     │ │        │ │ENT     │                   ▼           ▼
 │        │ │        │ │        │            ┌────────────┐  ┌────────────┐
 │One for │ │One per │ │New one │            │ Static     │  │ Use 'new'  │
 │the     │ │scope / │ │every   │            │ class.     │  │ directly.  │
 │whole   │ │window /│ │time    │            │ No DI.     │  │ No DI.     │
 │app.    │ │request.│ │asked.  │            └────────────┘  └────────────┘
 │        │ │        │ │        │
 │Examples│ │Examples│ │Examples│
 │Logger  │ │DB conn │ │View    │
 │Config  │ │Unit of │ │models  │
 │HTTP    │ │work    │ │Dispos- │
 │factory │ │Per-user│ │able    │
 │App info│ │state   │ │helpers │
 │Data    │ │        │ │        │
 │managers│ │        │ │        │
 └────────┘ └────────┘ └────────┘
```

### Quick Decision Table

| Scenario | Register in DI? | Lifetime | Reason |
|---|---|---|---|
| Logger | Yes | Singleton | One logger for the app. Shared everywhere. |
| Database adapter | Yes | Scoped | Per-Serivce isolation.  |
| INetAdapter | Yes | Scoped | Manages http connection pool for a service |
| DataManager (e.g., MailDataManager) | Yes | Singleton | Owns data read/write for a domain. Multiple instances means conflicting state — stale reads, duplicate writes, data corruption. One manager, one source of truth. |
| Email validator | Depends | Transient or Static | If stateless with no deps, make it a static utility. If it needs config, register as transient. |
| View model | Yes | Transient | One per view. May depend on scoped or singleton services. |
| DTO / Model class | No | N/A | Plain data. Use `new`. |
| Extension methods | No | N/A | Static. Not a service. |
| Third-party SDK wrapper | Yes | Singleton | Wraps an external resource. One instance. |
| Configuration options | Yes (via IOptions) | Singleton | Bound from appsettings.json. |

### Edge Cases

**Stateful services:**  
If a class holds state that should not be shared (e.g., shared data within a service like mail), register it as Scoped. Create a scope per user/window/operation/service.

**Third-party libraries:**  
If a third-party library has its own static initialization (e.g., SQLite), wrap it in a registered service. Do not let static initialization happen outside the container's control.

**Legacy code not ready for DI:**  
If a legacy class cannot accept constructor injection yet, create a thin wrapper/adapter that is DI-compatible, and delegate to the legacy class internally. Do not force the legacy class into the container if it fights you — wrap it first.

---

# PART 6 — Migration Guide

## What Is Already Migrated

The following libraries already use the `AddXxx()` extension method pattern and do not build their own containers:

| Library | Extension Method | Container-Free? |
|---|---|---|
| ZLogger | `AddLogging()` / `AddLogging(IConfigurationSection)` | ✅ Yes |
| ZCommon.Core.Utils | `AddCommonUtils()` | ✅ Yes |
| ZAppPaths | `AddAppPaths()` | ✅ Yes |
| ZNetworkAdapter | `AddNetworkAdapter()` | ✅ Yes |
| ZSQLiteAdapter | `AddSQLiteAdapter()` | ✅ Yes |
| ZComponents.Appearance | `AddZAppearance()` | ✅ Yes |
| ZComponents.ViewManagement | `AddViewManager()`, `AddWindowFactory()` | ✅ Yes |
| DeviceInfo | `AddDeviceInfo()` | ✅ Yes |
| AppInfo | `AddAppInfo()` | ✅ Yes |

### What Still Builds Its Own Container

| Component | Problem | Migration Path |
|---|---|---|
| `ComponentsDIServiceProvider` | Calls `BuildServiceProvider()` inside `Initialize()` | Change to accept `IServiceProvider` |
| `IOC.Instance` | Receives a built provider, but the provider is built separately from Components | Should be the single root provider |
| `ZAppServiceManager` | Builds its own internal container in `Initialize()` | Convert to `AddZAppServices()` extension method |
| `ZSSODIProvider` | Builds its own container from `IServiceCollection` | Convert to `AddZSSOAdapters()` extension method |
| `FileSystemProvider` | Builds its own container in `Initialize()` | Convert to `AddFileSystem()` extension method |

## Step-by-Step: Onboarding a Service into Single DI

Follow this process when migrating a module (e.g., hypothetical `TasksLibrary`):

### Step 1: Identify the Module's Current Registrations

Find the module's DI provider. Look for a class that:
- Creates `new ServiceCollection()`
- Calls `BuildServiceProvider()` or inherits from `DIServiceProviderBase`
- Has a static `Instance` property or `Initialize()` method

Document every `AddSingleton`, `AddScoped`, `AddTransient` call.

### Step 2: Create an Extension Method

Create a file at `{ModuleName}/Extensions/{ModuleName}ServiceCollectionExtensions.cs`:

```csharp
using Microsoft.Extensions.DependencyInjection;

namespace Zoho.DI.Extensions;  // namespace hijacking for IntelliSense

public static class TasksServiceCollectionExtensions
{
    public static IServiceCollection AddTasksLibrary(this IServiceCollection services)
    {
        ArgumentNullException.ThrowIfNull(services);

        // Move all registrations here from the old DI provider
        services.AddSingleton<ITasksRepository, TasksRepository>();
        services.AddSingleton<ITaskSyncManager, TaskSyncManager>();
        services.AddScoped<ITaskOperationHandler, TaskOperationHandler>();

        return services;
    }
}
```

### Step 3: Remove the Old DI Provider's Container Building

The old provider likely does something like:

```csharp
// OLD — delete this pattern
public static void Initialize(IServiceCollection services)
{
    services.AddSingleton<ITasksRepository, TasksRepository>();
    _instance.BuildServiceProvider(services);  // ← REMOVE THIS
}
```

If the old provider is still needed as a facade (other code calls `TasksDIServiceProvider.Instance.GetService<T>()`), change it to delegate to the root container:

```csharp
// TRANSITIONAL — delegate to root container
public static void Initialize(IServiceProvider rootProvider)
{
    _rootProvider = rootProvider;
}

public T? GetService<T>() => _rootProvider.GetService<T>();
```

### Step 4: Register in the Host

In `App.xaml.cs` (via `AddAppStartup<TShellFactory>()` or the relevant extension method), add a single line:

```csharp
services.AddTasksLibrary();
```

### Step 5: Remove Direct Static Accessor Usage

Search the codebase for `TasksDIServiceProvider.Instance.GetService<T>()` calls. Replace them with constructor injection:

```csharp
// OLD
public class TaskListViewModel
{
    private readonly ITasksRepository _repo =
        TasksDIServiceProvider.Instance.GetService<ITasksRepository>();
}

// NEW
public class TaskListViewModel
{
    private readonly ITasksRepository _repo;

    public TaskListViewModel(ITasksRepository repo)
    {
        _repo = repo;
    }
}
```

### Step 6: Verify

- Build the project
- Run the app
- Check that the module works as before
- Search for any remaining `TasksDIServiceProvider.Instance` references
- Confirm no new `BuildServiceProvider()` calls were introduced

## Common Migration Mistakes

| Mistake | Why It Happens | How to Catch It |
|---|---|---|
| Module still calls `BuildServiceProvider()` internally | Missed during migration | Search for `BuildServiceProvider` in the module's code |
| Captive dependency — scoped inside singleton | Lifetime mismatch after moving to single container | Enable `ValidateScopes = true` |
| Missing registration — service was in the old base class | `DotNetDIServiceProviderBase` auto-added defaults | Error at startup: "Unable to resolve service" |
| Static field initializer still uses old `Provider.Instance` | Hard to find | Search for `= XXXDIServiceProvider.Instance.GetService` |
| `IServiceCollection` passed around after building | Collection is mutable but provider is immutable — changes do not propagate | Only add to collection before `BuildServiceProvider()` |

## Checklist: "Is My Service Single DI Ready?"

- [ ] My module does NOT create `new ServiceCollection()` anywhere
- [ ] My module does NOT call `BuildServiceProvider()` anywhere
- [ ] My module exposes an `AddXxx(this IServiceCollection)` extension method
- [ ] All service registrations are in the extension method, not scattered in `Initialize()`
- [ ] No static field initializers resolve from a static DI provider
- [ ] No class-level singleton pattern (`static Instance { get; }`) for DI-managed types
- [ ] Constructor injection is used instead of `Provider.Instance.GetService<T>()`
- [ ] Implementation classes are `internal`, interfaces are `public`
- [ ] Extension method is in namespace `Zoho.DI.Extensions`

---

# PART 7 — Team Playbook (Quick Reference)

## Lifetime Cheat Sheet

| Service Type | Lifetime | Why |
|---|---|---|
| Logger (ILogger, ICrashLogger, etc.) | Singleton | One logger per app. File handles are shared. |
| Logging configuration | Singleton | Read once from appsettings.json at startup. |
| Device info / App info | Singleton | Does not change during app lifetime. |
| App paths | Singleton | Directory paths are constant. |
| Network adapter |  Scoped | connection-pooled per service |
| Database adapter | Scoped | Per-operation. Isolate transactions. Dispose after use. |
| SSO token provider | Singleton | Token cache is app-wide. |
| View model | Transient | One per View. Short-lived. |
| Options / Configuration | Singleton (via IOptions) | Bound at startup. |
| Migration handlers | Transient | Short-lived. Used once at startup. |
| Factory classes | Singleton | Factories live forever. Objects they create may be transient. |

## Pattern Decision Table

| Scenario | Pattern | Example |
|---|---|---|
| Multiple implementations, choice at registration time | Keyed Services | `AddKeyedSingleton<IStorage, LocalStorage>(StorageType.Local)` |
| Multiple implementations, choice at runtime | Factory Pattern | `IMailClientFactory.Create(accountType)` |
| Cross-cutting concern shared by all modules | Singleton in root container | `ILogger`, `IAppConfig` |
| Per-operation isolation (DB connection, transaction) | Scoped + Scope boundary | `using var scope = provider.CreateScope()` |
| Module needs internal object creation | Internal Factory + DI registration | Factory registered in DI, creates internal types |
| Legacy code with static accessor | Transitional wrapper | Static accessor delegates to root provider |
| Configuration from appsettings.json | IOptions pattern | `services.Configure<T>(section)` |
| Post-configuration overrides | PostConfigure | `services.PostConfigure<T>(opts => ...)` |

## FAQ — From the Skeptical Developer

### "Why can't I just use `new`?"

You can — for plain data objects (DTOs, models, value types) and pure utility functions. Use `new` when the object:
- Has no injected dependencies
- Holds no shared state
- Does not need lifetime management (disposal)

Do NOT use `new` when the object depends on a logger, database adapter, network adapter, or any other shared service. That is what DI is for.

### "What if my service needs to be isolated?"

Use a **scope**, not a separate container. A scope gives you isolation for scoped services (like `IDBAdapter`) while still sharing singletons (like `ILogger`). That is exactly the behavior you want.

**Exception — internal-only providers:** A service *can* build its own `ServiceProvider` internally, but only if:
- It is strictly for the service's own internal wiring — private implementation detail, not exposed to consumers.
- It does not serve any public API surface. No other module resolves from it.
- It forces a clear boundary: "this is my independent DI, stay out."

This is acceptable for self-contained subsystems (e.g., a plugin host, an embedded engine) that genuinely own their entire dependency graph. But the moment another module needs something from that provider, it belongs in the root container instead.

If you truly need *total* isolation (different versions of a dependency, sandboxing, plugin scenarios), that is rare and should be discussed with the architecture team before implementing.

### "How do I test with a Single DI container?"

Build a test container with mock implementations:

```csharp
[Fact]
public void MailService_SendsEmail()
{
    var services = new ServiceCollection();
    services.AddSingleton<ILogger, NullLogger>();
    services.AddSingleton<INetworkAdapter, MockNetworkAdapter>();
    services.AddSingleton<IMailService, MailService>();

    var provider = services.BuildServiceProvider();
    var mailService = provider.GetRequiredService<IMailService>();

    mailService.Send(testEmail);

    // Assert...
}
```

In tests, you ARE allowed to call `BuildServiceProvider()` — each test gets its own isolated container. The "build once" rule applies to the production app, not to tests.

### "What happens if I register in the wrong scope?"

| You Registered As | But It Should Be | Symptom |
|---|---|---|
| Singleton | Scoped | One instance for the whole app. Cannot isolate per-operation. Stale state leaks between requests/windows. |
| Scoped | Singleton | `InvalidOperationException` at runtime (if `ValidateScopes` is on). Instance lives beyond intended scope. |
| Transient | Singleton | New instance every time. Wasteful. Multiple instances of what should be one shared object. |
| Singleton | Transient | Holds resources forever. Never disposed until app exits. |

**Enable `ValidateScopes` and `ValidateOnBuild` in development.** They catch most of these mistakes automatically.

### "When should I escalate a design concern?"

Raise it with the team if:
- You feel the urge to create `new ServiceCollection()` outside of a test
- You want to call `BuildServiceProvider()` in library code
- You need a static singleton (`public static Instance { get; }`) for a DI-managed type
- A class needs more than ~7 constructor parameters (sign of a god class)
- You are unsure whether something should be Singleton vs Scoped
- A third-party library fights with DI and you are considering a workaround

### "Is it okay to have 1000+ services in one container?"

Yes. The container is an optimized dictionary lookup. Microsoft's own ASP.NET Core apps routinely have hundreds of registrations in a single container. Performance is not a concern.

What matters is not the *size* of the container but the *number* of containers. One container with 1000 registrations is architecturally sound. Ten containers with 100 registrations each is architecturally broken.

---

## Golden Rules (Pin This)

1. **Register everywhere, build once.**
2. **Libraries expose `AddXxx()`. Only the host calls `BuildServiceProvider()`.**
3. **Singleton means app-wide. Scoped means per-operation. Transient means per-call.**
4. **Use scopes for isolation. Never build a second container.**
5. **Constructor injection, not `Provider.Instance.GetService<T>()`.**
6. **Enable `ValidateScopes` and `ValidateOnBuild` in development.**
7. **When in doubt, ask. Do not invent a workaround.**
