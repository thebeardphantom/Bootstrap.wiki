**Window > General > Bootstrap Status Window**

A read-only view into whatever `AppInstance` is currently running, in edit mode or play mode. It doesn't have any controls, it's a status window, not a control panel.

<img width="597" height="407" alt="image" src="https://github.com/user-attachments/assets/e322b8a1-cf2a-4c1a-987d-010357056bab" />

## What It Shows

**App**
- **Session GUID**: the current session's `SessionGuid`.
- **Create Timestamp**: when the session's bootstrap started.
- **App Type**: the concrete `AppInstance` type currently running (e.g. `EditModeAppInstance`, `PlayModeAppInstance`).

**Services**
- **Source Asset**: a read-only reference to the on-disk [Service List](Services#service-lists) the active list was cloned from.
- Below that, a read-only inspector of the active service list itself, so you can see which services are actually live without leaving Play mode or digging through the Project window for the cloned instance. This is the primary way to adjust serialized properties on live services.

If nothing is currently bootstrapped, all of the above is simply blank.

## Refresh Behavior

The window updates when a session starts or ends (`App.Initialized`/`App.Deinitialized`), not continuously. It doesn't poll, and it isn't wired up to intermediate steps of the [Bootstrap Flow](Bootstrap-Flow), so you won't see it reflect states like `PreBootstrap` or `AsyncTaskFlush` while they're happening. Treat it as "what's live right now," not a step-by-step trace of bootstrapping in progress.