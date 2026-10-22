Bootstrap adds a few pieces of editor UI: a one-time setup wizard, a settings page, a toolbar dropdown, and a status window.

# Bootstrap Wizard

**Edit > Bootstrap Wizard**, modify the settings to your liking, and click **Run Setup**. Hover over an option to see what it creates.

![Bootstrap Wizard](media/Bootstrap-Wizard.png)

# Bootstrap Settings Window

**Edit > Project Settings > Bootstrap**

This is the window for editing the settings described in [Bootstrap Settings](Bootstrap-Settings). It has a **Project** tab and a **User** tab.

![Bootstrap settings, Project tab](media/Settings-Project-Tab.png)

![Bootstrap settings, User tab](media/Settings-User-Tab.png)

Any User setting can individually override its Project counterpart. On the User tab, check the box next to a setting to override it. A setting with no override falls back to the Project value.

The window also contains a **Re-Bootstrap Edit Mode** button, which tears down and reinitializes the currently running edit-mode app instance. This is useful after modifying the current Edit Mode Services ServiceList.

# Main Toolbar Dropdown

*(Unity 6000.3 and newer)*

You can enable the Main Toolbar Dropdown by context-clicking on the main toolbar and enabling **Bootstrap > Options**.

![Enabling the Bootstrap dropdown from the main toolbar context menu](media/Main-Toolbar.png)

The **🥾Bootstrap** dropdown then appears on the main toolbar, next to the Play Mode controls by default.

![Bootstrap main toolbar dropdown](media/Main-Toolbar-Dropdown.png)

# Bootstrap Status Window

**Window > General > Bootstrap Status Window**

This window shows the current read-only state of the App and the current AppInstance. It also shows your live ServiceList, and any serialized properties can be modified here.

![Bootstrap Status Window](media/Status-Window.png)
