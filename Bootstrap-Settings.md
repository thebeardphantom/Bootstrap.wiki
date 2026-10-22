# Bootstrap Settings

Bootstrap's editor settings, such as the default [environments](Environments), the [Edit Mode Services](Services#servicelists) list, and whether the editor flow is enabled, are split into two scopes, **Project** and **User**. You edit them in the [Bootstrap Settings Window](Editor-Windows#bootstrap-settings-window).

## Project vs. User

- **Project** is the shared baseline. It's saved to `ProjectSettings/BootstrapProjectSettings.asset`, so it's committed to source control and applies to everyone on the project.
- **User** is per-machine. It's saved to `UserSettings/BootstrapUserSettings.asset`, which Unity's default `.gitignore` excludes, so it never affects anyone else.

Any User setting can individually override its Project counterpart. On the User tab, check the box next to a setting to override it. A setting with no override falls back to the Project value.

## Reading Settings from Code

In editor code, `BootstrapEditorSettingsUtility.GetValue` returns a setting's effective value, using the User override if one is enabled and the Project value otherwise:

```csharp
BootstrapLogLevel minLogLevel = BootstrapEditorSettingsUtility.GetValue(asset => asset.MinLogLevel);
```
