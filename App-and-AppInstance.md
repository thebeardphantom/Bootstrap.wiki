# App

`App` is Bootstrap's static entry point. It holds the one currently running `AppInstance` and exposes the handful of static operations that don't belong on the instance itself.

## Extensions

`App.GetExtension<T>()` returns the singleton instance of an extension type. To register one, implement the empty `IAppExtension` marker interface, give the type a public parameterless constructor, and declare it with `[assembly: AppExtensionType(typeof(YourExtension))]`. Discovery and creation of your extension will happen automatically.

Use an extension for functionality that has to exist outside of any single session: before the first `AppInstance` bootstraps, between sessions, or across resets. Services can't fill that role, since they only exist while a session is running. For example, Bootstrap's own `StartupLogsAppExtension` queues log messages written before the log service is available, then hands them to the log service once it initializes.

Because an extension outlives every `AppInstance`, it's subject to the same leaking-state problem as [static state](#editor-and-reset-safety). If it holds per-session state, subscribe to `App.AppInstanceDestroyed` and clear that state there.

## Resetting

`App.Reset()` tears down the current `AppInstance` and bootstraps a new one without leaving play mode. At runtime it restarts from the bootstrap scene. In edit mode it re-bootstraps the edit mode services. This function only works if bootstrapping has finished (`BootstrapState` is `Ready`).

# AppInstance

Bootstrap minimizes static state to avoid hard-to-debug issues between [AppSessions](Glossary#appsession). Instead, a session's state lives on an `AppInstance`: its services, its task scheduler, and its current [bootstrap state](Bootstrap-Flow#2-bootstrapping). Only one exists at a time. Use `App.Instance` to get it, or `App.TryGetInstance` if there might not be one.

Every `AppInstance` has a `SessionGuid` that uniquely identifies its session, which can be used as a mechanism to detect when the session has changed.

## Lifetime Token

`AppLifetimeCancellationToken` is cancelled when the session ends, whether from a quit or a reset. Use it for long-running work that should stop when the session does.

## App-Scoped Objects

To keep a `UnityEngine.Object` alive across scene loads for the rest of the session, call `ScopeToApp(obj)` or `InstantiateAndScopeToApp(original)` on the current `AppInstance`. These apply `DontDestroyOnLoad` and register the object with the session, so it's destroyed when the app resets. You can also add the `AppScopedObject` component to a GameObject, which scopes it in `Awake`.

A UI service that needs an `EventSystem` no matter which scene is loaded is a typical use:

```csharp
[Serializable]
public class UIService : IService
{
    [field: SerializeField]
    private GameObject EventSystemPrefab { get; set; }

    void IService.InitService(BootstrapContext context)
    {
        // Survives scene loads for the rest of the session, and is destroyed on a reset.
        App.Instance.InstantiateAndScopeToApp(EventSystemPrefab);
    }
}
```

# Editor and Reset Safety

Bootstrap expects sessions to start and stop repeatedly, in the editor or through `App.Reset()`, without state leaking from one session into the next. Two habits keep your code safe:

- **Avoid static state.** A `static` field outlives any single `AppInstance`, so whatever it holds carries over into the next session. Store state on a service instead, and reach it through [Accessing Services](Services#accessing-services).
- **Use [app-scoped objects](#app-scoped-objects) instead of calling `DontDestroyOnLoad` directly.** Bootstrap doesn't know about objects you mark yourself, so they survive a reset and the next session creates duplicates.
