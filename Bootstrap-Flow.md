# The Runtime Bootstrap Flow

This page describes what happens from beginning to end during [runtime](Glossary#runtime). In the editor that's from the moment you press Play until you stop. In a build it's from launch until quit. Play mode and builds share most of the flow, so they're described together, and the differences are called out in each step and in the [diagram](#diagram).

**Parts of this page describe the behavior of the *default* [Bootstrap Handlers](Bootstrap-Handlers).**

## 1. Exiting Edit Mode (Editor Only)

When you press Play, Bootstrap prepares to redirect play mode automatically through the bootstrap scene. If the **Editor Flow Enabled** setting (see [Bootstrap Settings](Bootstrap-Settings)) is off, none of this happens and play mode starts on whatever scenes you have open.

Otherwise:
1. If an untitled scene is open, you're prompted to save it. Declining cancels play mode. You're also prompted to save any other modified scenes.
2. Bootstrap picks which [environment](Environments) to boot. See [Choosing an Environment](Environments#choosing-an-environment).
3. Bootstrap remembers which scenes you have open and what you have selected, then starts play mode in the bootstrap scene (the first scene in your build's scene list).

## 2. Bootstrapping

Bootstrapping starts as soon as the app launches, before any scene objects run `Awake`. An `AppInstance` is created and steps through these states, exposed as `AppInstance.BootstrapState`:

| State | What happens |
|---|---|
| `BootstrapHandlerDiscovery` | Determines which pre/post bootstrap handlers run this session. |
| `PreBootstrap` | Runs the pre-bootstrap handler, before any service exists. |
| `ServiceDiscovery` | Reads the environment's [ServiceList](Services#servicelists) and sorts its services by init priority. |
| `ServiceBinding` | Registers each service under its type (and any additional types it declares) so it can be located later. |
| `ServiceInit` | Calls `InitService` on every service, in priority order. |
| `AsyncTaskFlush` | Waits for any work services scheduled during init to finish. |
| `PostBootstrap` | Runs the post-bootstrap handler, now that every service is live. |
| `Ready` | Bootstrap is complete. |

Your other scenes are only loaded once bootstrapping finishes (step 3), so code in their `Awake` and `Start` can safely use services. See [Services](Services) for more on discovery, binding, and init.

## 3. Post Bootstrapping

Once every service is live, the environment's post-bootstrap handler runs. The default handler loads your scenes:

- **In the editor**, it loads the scenes you had open in edit mode and restores your selection. If you had no other scenes open, it loads the scene at index 1 instead.
- **In a build**, it loads the scene at index 1.

An environment can supply its own handler instead. See [Bootstrap Handlers](Bootstrap-Handlers).

## 4. App Exit

When you stop play mode or quit a build, every service that implements `IDisposable` is disposed. In the editor, Unity then restores the scenes you had open, and [edit mode services](#edit-mode-bootstrapping) bootstrap again.

## Edge Cases

- **Editor Flow disabled**, **no environment resolves**, or **no scene in the build's scene list**: play mode starts on your open scenes with no redirect, and no services are bootstrapped.
- **Recompiling scripts** during play mode stops play mode, since the domain reload would leave the running app in an invalid state.

## Diagram

```mermaid
graph TD
    PlayInEditor(["Press Play in the editor"])
    LaunchBuild(["Launch a build"])

    PlayInEditor --> ExitEditMode["1. Exiting Edit Mode:<br/>pick environment, remember scenes<br/>and selection, start in bootstrap scene"]
    ExitEditMode --> Bootstrapping
    LaunchBuild --> Bootstrapping

    Bootstrapping["2. Bootstrapping:<br/>pre-bootstrap, service discovery,<br/>binding, init, async task flush"]
    Bootstrapping --> IsEditor{"3. Post Bootstrapping:<br/>in the editor?"}

    IsEditor -->|Yes| RestoreScenes["Load edit mode scenes,<br/>restore selection"]
    IsEditor -->|No| LoadScene["Load the scene at index 1"]

    RestoreScenes --> Ready(["Ready"])
    LoadScene --> Ready

    Ready --> AppExit["4. App Exit:<br/>dispose services"]
    AppExit --> IsEditor2{"In the editor?"}
    IsEditor2 -->|Yes| EditMode["Edit mode services bootstrap"]
```

# Edit Mode Bootstrapping

Whenever the editor is open and not in play mode, Bootstrap keeps the [Edit Mode Services](Bootstrap-Settings) ServiceList running for editor tooling. It's much simpler than the runtime flow: there's no environment and there are no bootstrap handlers, only service discovery, binding, and init, followed by a flush of any scheduled work.

One major reason for its simplicity is the lack of control over the edit mode application lifecycle we have as Unity users. The runtime flow effectively sandboxes gameplay code via utilization of a bootstrap scene at index 0 and `RuntimeInitializeOnLoad`. There are very few similar and reliable mechanisms available to us in edit mode. This means blocking on a user's async initialization is impossible, and other service-dependent user code will execute immediately when edit mode begins, so initialization must be synchronous to minimize exceptions, errors, and invalid state from out-of-order operations.

Edit mode services bootstrap again whenever the editor finishes loading or reloading scripts, play mode ends, the Edit Mode Services setting changes, or you click **Re-Bootstrap Edit Mode** in the [Bootstrap Settings Window](Editor-Windows#bootstrap-settings-window). The previous services are disposed first.
