# Writing Services

A service is a **plain C# class** that is added to a [ServiceList](#servicelists) asset. This section covers what's required to write one and the optional interfaces that add extra behavior.

```csharp
public interface IService
{
    void InitService(BootstrapContext context);
}
```

A service must:
- Be a concrete class (not abstract, not an interface).
- Not derive from `UnityEngine.Object` (no `MonoBehaviours` or `ScriptableObjects`).
- Have a parameterless constructor.
- Be decorated with the `[System.Serializable]` attribute.
- Implement `IService` (or one of the other [optional service interfaces](#optional-capability-interfaces)).

`InitService` is where setup happens, but should be limited to **self setup**: work that only touches that service's own state. Anything that depends on another service should be scheduled as **cooperative work** during `InitService`, instead. This is covered in the next section.

## Self Setup and Cooperative Work

Anything a service does immediately inside `InitService` should be **self setup**: work that only touches its own state and doesn't assume any other service is ready yet.

Work that depends on other services is **cooperative work**, and belongs in `context.Scheduler.Schedule(...)` calls instead of running inline. Scheduled work doesn't run until every service has finished `InitService` (the [`AsyncTaskFlush` step of the Bootstrap Flow](Bootstrap-Flow#2-runtimeentrypoint)), so by the time it actually runs, every other service is guaranteed to exist and have finished its own self setup.

```csharp
[Serializable]
public class SaveDataService : IService
{
    private Dictionary<string, SaveSlot> _slots;

    void IService.InitService(BootstrapContext context)
    {
        // Self setup: only touches this service's own state, safe to run immediately.
        _slots = new Dictionary<string, SaveSlot>();

        // Cooperative work: depends on another service, deferred until every
        // service has finished InitService.
        context.Scheduler.Schedule(LoadSlotsFromDiskAsync);
    }

    private async Awaitable LoadSlotsFromDiskAsync()
    {
        // FileIOService is another service, so it's only safe to look up
        // and use here, not from InitService.
        var fileIO = App.Locate<FileIOService>();

        foreach (string path in fileIO.EnumerateFiles("Save/"))
        {
            byte[] bytes = await fileIO.ReadFileAsync(path);
            SaveSlot slot = SaveSlot.Deserialize(bytes);
            _slots[slot.Id] = slot;
        }
    }
}
```

`InitService` runs in priority order (see [Initialization Order](#initialization-order) below), which means a lower-priority service's `InitService` can run before a higher-priority service has had its own `InitService` called at all. 

`Scheduler.Schedule` also accepts a plain `Action` for cooperative work that doesn't need to run asynchronously.

## Optional Capability Interfaces

A service can opt into additional behavior with these interfaces. These interfaces below already extend `IService`, so **they're implemented instead of `IService`, not alongside it**:

| Interface | Purpose |
|---|---|
| `IServiceWithInitPriority` | Controls where this service falls in [init order](#initialization-order) |
| `IServiceWithCustomBindings` | Exposes the service under additional types (e.g. an interface it implements), instead of just its declared type |
| `IServiceWithUpdateLoop` / `IServiceWithLateUpdateLoop` / `IServiceWithFixedUpdateLoop` | Per-frame callbacks, without needing a `MonoBehaviour` |

Your services can also implement `IDisposable`, and they will have their `Dispose()` method invoked automatically when the [AppInstance](App-and-AppInstance#appinstance) is quitting or resetting. This happens in reverse initialization order (services initialized *last* are disposed *first*).


## Referencing Other Services

Services don't take constructor dependencies on each other. The Bootstrap library intentionally avoids inversion of control design. See the next section for ways to locate a Service.

Looking up another service from inside `InitService` itself isn't safe, since that other Service may not have run its own `InitService` yet. In fact, in Bootstrap it is explicitly disallowed and attempting to locate a Service before every `InitService` call has finished will fail: `Locate<T>()` and the generated `Instance` property throw an exception, and `TryLocate<T>()` returns `false`. You can locate and cache references to other services from work scheduled via `context.Scheduler.Schedule(...)` instead.

# Accessing Services

Any code that needs a service, whether it's another service, game code, or editor tooling, looks it up through the app's active service locator, populated during the [Bootstrap Flow](Bootstrap-Flow)'s Service Binding step. There are two ways to do that lookup.

## Access Methods

### `App.Locate<T>()` and `App.TryLocate<T>()`

The most direct way to access a service. `Locate<T>()` throws if the service can't be found. `TryLocate<T>(out T service)` returns `false` instead.

```csharp
MatchmakingService matchmaking = App.Locate<MatchmakingService>();

if (App.TryLocate(out MatchmakingService matchmaking))
{
    matchmaking.StartMatch();
}
```

### Source-Generated Singleton Accessor

Applying [Source Generation](Source-Generation)'s `[GenerateSingleton]` to a service class generates a static accessor directly on that class, itself just a thin wrapper around `ServiceRef<T>.Instance`.

```csharp
[GenerateSingleton]
public partial class MatchmakingService : IService
{
    // ...
}

// Elsewhere:
MatchmakingService.Instance.StartMatch();
```

If you'd like to discourage repeated calls to the `.Instance` property you can also generate an `out` method:

```csharp
[GenerateSingleton(SingletonAccessors.OutMethod)]
public partial class MatchmakingService : IService
{
    // ...
}

// Elsewhere:
MatchmakingService.GetInstance(out MatchmakingService matchmakingService);
matchmakingService.StartMatch();
```

You can generate both accessors by specifying `SingletonAccessors.OutMethod | SingletonAccessors.Property`.

## Custom Bindings

A service is normally located by its own declared type. A service that implements `IServiceWithCustomBindings` (see [Optional Capability Interfaces](#optional-capability-interfaces)) can additionally be located under other types, such as an interface it implements.

# ServiceLists

A **ServiceList** is the asset that actually declares which services exist during any given AppSession. You can create one via

**Assets > Create > Bootstrap > ServiceList**

An [Environment](Environments) references a single ServiceList, and is what actually gets bootstrapped in play mode or in a build. Different environments can point at different ServiceLists (or even share one), which is how a project can boot a different set of services depending on scene, platform, or build profile. ServiceList assets are never used directly. They're cloned first, so every AppSession utilizes fresh instances, instead of mutating the asset on disk.

Environments are not used for edit mode. To use Services in edit mode you can provide a ServiceList via your project's **Edit Mode Services** setting (see [Bootstrap Settings](Bootstrap-Settings)).


## Adding a Service

Each element in the list starts as an empty slot with a **Create new IService** button. Clicking it opens a searchable dropdown of every concrete type in the project that implements `IService`, grouped by namespace. Picking one creates an instance and shows its serialized fields inline, the same as any other Unity object.

## Initialization Order

By default, services are initialized in the order they appear in their ServiceList. A service can override this by implementing `IServiceWithInitPriority`, which assigns it an explicit `InitPriority`. Lower values run first. This is how, for example, a logging service can guarantee it comes online before every other service that might want to log during its own initialization.

There's no dependency graph or attribute-based ordering. If a service depends on another being ready first, that's expressed by giving it a higher `InitPriority` than its dependency.
