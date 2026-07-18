# Bootstrap Wizard

The Bootstrap Wizard is a one-time setup tool that scaffolds the assets and project settings a new project needs to start using Bootstrap. Rather than hand-creating a bootstrap scene, an environment asset, and wiring them together in Project Settings, the wizard does it for you in one pass.

## Opening the Wizard

**Edit > Bootstrap Wizard**

This opens a small window with four toggles. Each one controls a single piece of setup and can be disabled independently if you already have that piece in place or want to set it up yourself.

## What It Creates

All generated assets are placed under `Assets/Bootstrap/`.

### Create Bootstrap Scene

Creates an empty scene at `Assets/Bootstrap/Bootstrap.unity`. This is the scene Bootstrap always enters Play mode through, regardless of which scene you were editing. See [[Bootstrap Flow|Bootstrap-Flow]] for exactly how that redirect works.

### Modify Scenes List

Inserts the new bootstrap scene as the first entry in the project's Scenes in Build list (`EditorBuildSettings.scenes`), removing any existing entry for it first. This keeps the bootstrap scene at index `0`, which is where the build process expects to find it.

### Create Default Environment

Creates a default **Environment** asset at `Assets/Bootstrap/Env_Default.asset`, then registers it in the project's Bootstrap settings (**Project Settings > Project > Bootstrap**) as both:
- the **Default Play Mode Environment**: used when entering Play mode from a scene that doesn't have its own environment mapping
- the **Default Build Environment**: the environment whose services actually ship in built players

It also maps the bootstrap scene itself to this environment, so pressing Play immediately has a valid environment to boot into.

An environment doesn't hold services directly. Instead, it points to a [Service List](Services#service-lists) asset (the actual set of services to construct and initialize) and can optionally run logic just before or after bootstrapping. Different scenes, platforms, or build profiles can be mapped to different environments, so a project can boot a different set of services depending on context without duplicating the bootstrap flow itself.

### Create Edit Mode Service List Asset

Creates an empty [Service List](Services#service-lists) asset at `Assets/Bootstrap/EditModeServices.asset` and assigns it to the project's **Edit Mode Services** setting.

This list is separate from any environment. It's kept running in the background any time the editor is open and not in Play mode, independent of whichever scene or environment you're working with. This is the mechanism editor tooling (custom windows, inspectors, asset-processing helpers, etc.) can rely on to have services available without needing to press Play.

## After Running Setup

Once the wizard finishes, the project has:
- A bootstrap scene wired into the build settings
- A default environment with an (initially empty) service list, ready to have services added to it
- An edit-mode service list, also initially empty

From here, services are added by populating the relevant Service List asset(s) in the Inspector. The wizard only needs to be run once per project. Re-running it with a toggle enabled will overwrite that piece of setup.
