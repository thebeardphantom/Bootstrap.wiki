A service is a **plain C# class** that is added to a [ServiceList](#servicelists) asset. This page covers what's required to write one, how to access services, and how ServiceLists work.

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
- Implement `IService` (or one of the other [specialized service interfaces](#specialized-service-interfaces)).

## Self Setup and Cooperative Work

Anything a service does immediately inside `InitService` should be **self setup**: work that only touches its own state and doesn't assume any other service is ready yet. Locating another service from `InitService` fails: `Locate<T>()` and the generated `Instance` property throw, and `TryLocate<T>()` returns `false`.

Work that depends on other services is **cooperative work**, and belongs in `context.Scheduler.Schedule(...)` calls instead of running inline. Scheduled work doesn't run until every service has finished `InitService` (the [`AsyncTaskFlush` step of the Bootstrap Flow](Bootstrap-Flow#2-bootstrapping)), so by the time it actually runs, every other service is guaranteed to exist and have finished its own self setup.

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

    private async Awaitable LoadSlotsFromDiskAsync(CancellationToken cancellationToken)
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

`Scheduler.Schedule` also accepts a plain `Action` for cooperative work that doesn't need to run asynchronously.

## Specialized Service Interfaces

A service can opt into additional behavior with these interfaces. These interfaces below already extend `IService`, so **they're implemented instead of `IService`, not alongside it**:

| Interface | Purpose |
|---|---|
| `IServiceWithInitPriority` | Controls where this service falls in [init order](#initialization-order) |
| `IServiceWithCustomBindings` | Exposes the service under additional types (e.g. an interface it implements), instead of just its declared type |
| `IServiceWithUpdateLoop` / `IServiceWithLateUpdateLoop` / `IServiceWithFixedUpdateLoop` | Per-frame callbacks, without needing a `MonoBehaviour` |

Your services can also implement `IDisposable`, and they will have their `Dispose()` method invoked automatically when the [AppInstance](App-and-AppInstance#appinstance) is quitting or resetting. This happens in reverse initialization order (services initialized *last* are disposed *first*).

# Accessing Services

The primary way to locate a service is through [Source Generation](Source-Generation). Applying the `[GenerateSingleton]` attribute to a service class generates static accessors directly on that class.

`App.Locate<T>()` and `App.TryLocate<T>()` are the manual way to access a service. `Locate<T>()` throws if the service can't be found:

```csharp
MatchmakingService matchmaking = App.Locate<MatchmakingService>();
```

`TryLocate<T>(out T service)` returns `false` instead:

```csharp
if (App.TryLocate(out MatchmakingService matchmaking))
{
    matchmaking.StartMatch();
}
```

# ServiceLists

A **ServiceList** is the asset that actually declares which services exist during any given AppSession. You can create one via

**Assets > Create > Bootstrap > ServiceList**

At runtime, the ServiceList comes from the active [Environment](Environments). In edit mode, it comes from your project's **Edit Mode Services** setting (see [Bootstrap Settings](Bootstrap-Settings)).

## Adding a Service

Each element in the list starts as an empty slot with a **Create new IService** button, which opens a searchable dropdown of every service type in the project. Picking one creates an instance and shows its serialized fields inline.

## Initialization Order

By default, services are initialized in the order they appear in their ServiceList. A service can override this by implementing `IServiceWithInitPriority`, which assigns it an explicit `InitPriority`. Lower values run first. This is how, for example, a logging service can guarantee it comes online before every other service that might want to log during its own initialization.
