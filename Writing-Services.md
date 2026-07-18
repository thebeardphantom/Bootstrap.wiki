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

`InitService` is where setup happens. `BootstrapContext` exposes a scheduler for queuing follow-up work (including async work) that runs as part of the bootstrap flow rather than firing-and-forgetting.

## Optional Capability Interfaces

A service can opt into additional behavior by implementing any of these alongside `IService`:

| Interface | Purpose |
|---|---|
| `IDisposable` | Cleanup when the app tears down |
| `IServiceWithInitPriority` | Controls where this service falls in init order. See [[Service Lists|Service-Lists]] |
| `IServiceWithCustomBindings` | Exposes the service under additional types (e.g. an interface it implements), instead of just its declared type |
| `IServiceWithUpdateLoop` / `IServiceWithLateUpdateLoop` / `IServiceWithFixedUpdateLoop` | Per-frame callbacks, without needing a `MonoBehaviour` |

## Referencing Other Services

Services don't take constructor dependencies on each other. Instead, any code (service or otherwise) that needs another service looks it up through `ServiceRef<T>`, the same lazily-resolving accessor used by game code (see the [[Home]] overview). There's no special-cased way for services to reach each other beyond that.

## Logging

Applying `[GenerateLogger]` to a service class (it must be `partial`) source-generates a static, per-class logger field, giving each service its own categorized log output without any manual setup. This is a general-purpose source-gen feature, not limited to services, but it's commonly used on them.
