# Writing Services

A service is a plain C# class that implements `IService` and is added to a [[Service List|Service-Lists]] asset. This page covers what's required to write one and the optional interfaces that add extra behavior.

## The `IService` Interface

```csharp
public interface IService
{
    void InitService(BootstrapContext context);
}
```

That's the entire required contract. A service must also:
- Be a concrete class (not abstract, not an interface)
- Not derive from `UnityEngine.Object` (no `MonoBehaviour`s or `ScriptableObject`s)
- Have a parameterless constructor

`InitService` is where setup happens, but it should be limited to **self setup**: work that only touches this service's own state. Anything that depends on another service should be scheduled as **cooperative work** instead. See below for the distinction.

## Optional Capability Interfaces

A service can opt into additional behavior with these interfaces. These interfaces below already extend `IService`, so they're implemented instead of `IService`, not alongside it:

| Interface | Purpose |
|---|---|
| `IServiceWithInitPriority` | Controls where this service falls in init order. See [[Service Lists|Service-Lists]] |
| `IServiceWithCustomBindings` | Exposes the service under additional types (e.g. an interface it implements), instead of just its declared type |
| `IServiceWithUpdateLoop` / `IServiceWithLateUpdateLoop` / `IServiceWithFixedUpdateLoop` | Per-frame callbacks, without needing a `MonoBehaviour` |

Your services can also implement `IDisposable`, and they will have their `Dispose()` method invoked when the App is quitting or resetting.

## Self Setup vs. Cooperative Work

`InitService` runs in priority order (see [[Service Lists|Service-Lists]]), which means a lower-priority service's `InitService` can run before a higher-priority service has had its own `InitService` called at all. Anything a service does inside `InitService` should be **self setup**: work that only touches its own state and doesn't assume any other service is ready yet.

Work that does depend on other services is **cooperative work**, and belongs on `context.Scheduler` instead of running inline. Scheduled work doesn't run until every service has finished `InitService` (the `AsyncTaskFlush` step of the [[Bootstrap Flow|Bootstrap-Flow]]), so by the time it actually runs, every other service is guaranteed to exist and have finished its own self setup.

```csharp
[Serializable]
public class SaveDataService : IService
{
    private Dictionary<string, SaveSlot> _slots;

    public void InitService(BootstrapContext context)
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

`Scheduler.Schedule` also accepts a plain `Action` for cooperative work that doesn't need to run asynchronously.

## Referencing Other Services

Services don't take constructor dependencies on each other. There are two intended ways to reference one instead:

- `App.Locate<T>()` and `App.TryLocate<T>()`.
- A **singleton-like accessor** generated via [[Source Generation|Source-Generation]], which wraps the same lookup behind a static property.

Looking up another service from inside `InitService` itself isn't safe, since that other service may not have run its own `InitService` yet. Do that lookup from cooperative work scheduled on `context.Scheduler` instead, where every service is guaranteed to be ready.