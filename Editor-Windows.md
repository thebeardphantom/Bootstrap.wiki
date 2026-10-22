Bootstrap adds a few pieces of editor UI: a one-time setup wizard, a settings page, a toolbar dropdown, and a read-only status window.

# Bootstrap Wizard

**Edit > Bootstrap Wizard**, modify the settings to your liking, and click **Run Setup**.

![Bootstrap Wizard](media/Bootstrap-Wizard.png)

Each checkbox controls one part of the scaffolding, all enabled by default:

- **Create Bootstrap Scene**: creates a bootstrap scene at `Assets/Bootstrap/Bootstrap.unity`.
- **Modify Scenes List**: adds that scene to the build settings scene list, at index 0.
- **Create Default Environment**: creates a default [Environment](Environments) asset, sets it as both the project's **Default Play Mode Environment** and **Default Build Environment** (see [Bootstrap Settings](Bootstrap-Settings)), and maps it to the new bootstrap scene.
- **Create Edit Mode Service List**: creates a ServiceList asset and assigns it as the project's **Edit Mode Services** list.

The default environment the wizard creates doesn't come with a ServiceList assigned yet. See [Quick Start](Quick-Start) for adding one and your first service.

# Bootstrap Settings Window

**Editor > Project Settings > Bootstrap**

This is the window for editing the settings described in [Bootstrap Settings](Bootstrap-Settings). It has two tabs:

**Project**

![Bootstrap settings, Project tab](media/Settings-Project-Tab.png)

and **User**.

![Bootstrap settings, User tab](media/Settings-User-Tab.png)

Every setting on the User tab has its own checkbox next to it. Checking it lets you specify a value that overrides the Project setting, but only for that one setting, on your machine. A Project setting's value is always in effect unless a User override replaces it.

The window also contains a **Re-Bootstrap Edit Mode** button, which tears down and reinitializes the currently running edit-mode app instance. This is useful after modifying the current Edit Mode Services ServiceList.

The User tab is also where the currently [Selected Environment](Environments#choosing-an-environment) lives.

# Main Toolbar Dropdown

*(Unity 6000.3 and newer)*

You can enable the Main Toolbar Dropdown by context-clicking on the main toolbar and enabling **Bootstrap > Options**.

![Enabling the Bootstrap dropdown from the main toolbar context menu](media/Main-Toolbar.png)

The **🥾Bootstrap** dropdown to the main editor toolbar will now be visible, centered next to the Play Mode Controls by default.

![Bootstrap main toolbar dropdown](media/Main-Toolbar-Dropdown.png)

# Bootstrap Status Window

**Window > General > Bootstrap Status Window**

This window shows the current read-only state of the App and the current AppInstance. It also shows your live ServiceList, and any serialized properties can be modified here.

![Bootstrap Status Window](media/Status-Window.png)