# App

`App` is Bootstrap's static entry point. It holds the one currently running `AppInstance` and exposes the handful of static operations that don't belong on the instance itself: getting the current instance, locating a service without going through `ServiceRef<T>` first, resetting the app, and a couple of editor-only lifecycle hooks.

It's split across two files: `App.cs`, which is cross-platform, and `App.Editor.cs`, which only compiles in the editor and drives the transitions covered in [[Bootstrap Flow|Bootstrap-Flow]].

## Getting the Current Instance

- **`App.Instance`**: returns the current `AppInstance`, or throws if there isn't one.
- **`App.TryGetInstance(out AppInstance instance)`** and its typed overload **`App.TryGetInstance<T>(out T instance)`**: the non-throwing equivalent, the typed version only succeeding if the current instance is (or derives from) `T`.

## Locating Services

`App.Locate<T>()` and `App.TryLocate<T>()` are shortcuts for `App.Instance.Locate<T>()`/`App.Instance.TryLocate<T>()`. See [[Services]] for the full set of ways to access a service.

## Scoping Objects to the App

`App.ScopeToApp(obj)` and `App.InstantiateAndScopeToApp(original)` mark a Unity `Object` as belonging to the current app instance: it's carried across scene loads (`DontDestroyOnLoad`) and tracked so it can be cleaned up automatically. See [AppInstance](#appinstance) below for when that cleanup actually happens.

## Extensions

`App.GetExtension<T>()` returns a singleton instance of `T`, for any type registered as an extension via the assembly-level `[AppExtensionType(typeof(YourExtension))]` attribute. `YourExtension` just needs to implement the empty marker interface `IAppExtension` and have a public parameterless constructor. Registration happens once per domain, by scanning every loaded assembly for the attribute, so an extension doesn't need any manual wiring beyond declaring the attribute and implementing the interface.

## Resetting

`App.Reset()` tears down the current instance and starts a fresh one, without going through an actual editor Play mode transition: it reloads the first scene and re-triggers the runtime entry point if the app is playing, or reschedules the editor app if not. It's a no-op (with a warning) if there's no current instance.

## Editor Lifecycle Hooks

The editor-only half of `App`, `App.Editor.cs`, is what actually drives entering and exiting play mode, described in full in [[Bootstrap Flow|Bootstrap-Flow]]. Briefly, it:
- Subscribes to `EditorApplication.playModeStateChanged` and reacts to each transition (exiting edit mode, exiting play mode, entering edit mode).
- Subscribes to `CompilationPipeline.compilationStarted` to force Play mode to stop and the current instance to tear down before a script recompile swaps assemblies out from under it.
- Spins up the edit-mode `AppInstance` a couple of editor frames after the editor loads or returns to edit mode.

# AppInstance

An `AppInstance` is the stateful object behind a single app "session", everything that makes up one bootstrap: its services, its task scheduler, its current lifecycle state, and a handful of identifiers for that particular run. `AppInstance` itself is abstract; what you actually get at runtime is one of its subclasses, `PlayModeAppInstance`, `BuildAppInstance`, or `EditModeAppInstance` (the first two both derive from an intermediate `RuntimeAppInstance`). Only one `AppInstance` exists at a time, accessible through `App.Instance`.

## Identity and State

- **`SessionGuid`**: a new GUID generated every time an instance bootstraps, uniquely identifying that particular session. This can be used as a mechanism to detect session changes.
- **`CreateTimestamp`**: when this session's bootstrap started.
- **`BootstrapState`**: the current phase of the lifecycle state machine described in [[Bootstrap Flow|Bootstrap-Flow]] (`None`, `ServiceInit`, `Ready`, `Quitting`, and so on). When this value change it raises `AppBootstrapStateChanged`, with both the previous and new state.
- **`IsPlaying`**: whether this instance represents an actively playing session, as opposed to an edit-mode one.
- **`IsRunningTests`**: set when the instance is running under a Play mode test.
- **`IsQuitting`** / **`IsResetting`**: convenience checks against `BootstrapState`. Useful inside of `OnDisable()`/`OnDestroy()`/`OnApplicationQuit()` to determine what action to take based on context. 

## Services and Scheduling

- **`ServiceLocator`**: this session's service container, created fresh at the start of `BootstrapAsync()`. See [[Services]].
- **`TaskScheduler`**: this session's cooperative work queue, also created fresh at bootstrap. See [Self Setup vs. Cooperative Work](Services#self-setup-vs-cooperative-work).
- **`CanLocateServices`**: true once the `ServiceLocator` exists and reports it's ready to be queried.
- **`Locate<T>()`** / **`TryLocate<T>()`**: instance-level versions of the static `App.Locate<T>()`/`App.TryLocate<T>()`.

## App-Scoped Objects

**`ScopeToApp<T>(obj)`** applies `DontDestroyOnLoad` to `obj` and adds it to this instance's list of app-scoped objects. This is the mechanism behind `App.ScopeToApp`/`App.InstantiateAndScopeToApp`. Those objects aren't cleaned up just because the app quits: they're only destroyed as part of a **reset** (`NotifyResetting()`), not a plain quit (`NotifyQuitting()`). A quit disposes services and cancels the app's lifetime token; a reset does that too, and then additionally destroys every app-scoped object, since a reset expects to rebuild everything from scratch.

## Bootstrapping

**`BootstrapAsync()`** is what `App` awaits to bring an instance up. `AppInstance`'s own base implementation just resets the bootstrap state, generates a new `SessionGuid`, stamps `CreateTimestamp`, and constructs a fresh `ServiceLocator` and `TaskScheduler`. Each subclass overrides it to layer its own sequence on top (calling the base implementation first), which is what [[Bootstrap Flow|Bootstrap-Flow]] walks through in detail for the play mode, build, and edit mode cases.

## Lifetime Token

**`AppLifetimeCancellationToken`** is cancelled when the instance is disposed, whether from a quit or a reset. It's the token Bootstrap's own internal async work (like the task scheduler's flush loop) is tied to, and it's available for your own long-running work that should stop when the session ends.
