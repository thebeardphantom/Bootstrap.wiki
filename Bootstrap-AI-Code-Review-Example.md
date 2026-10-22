# Bootstrap AI Code Review Example (6.29.0)

Code review · Packages/ and Ext/

Eighth pass, at `3ece557` plus the uncommitted source generator work. The two new commits bump the package to 6.29.0 and reformat the generator projects, with no behavior change. The working tree converts the generator to `IIncrementalGenerator`, and the shipped generator DLL matches a Release build of that working tree.

The conversion fixes the only open bug. Each attributed type is now generated once with a fully qualified hint name, so a partial type or a repeated type name no longer stops generation for the assembly. Failures show up as `BSG001` compiler errors instead of a temp log, and nested types are rejected with a clear message. Generic types and `record struct` still produce wrong output, and `WorkItem.cs` and `Class1.SecondPart.cs` aren't tracked by git yet.

Package **6.29.0** Branch **release/6.0** At **3ece557** + working tree Previous pass at **793aeec** Nothing compiled or run

new found in this pass partly fixed improved but still open likely depends on Unity, MSBuild, or Roslyn behavior that wasn't tested here

[Bugs 0](#bugs) [Potential bugs 22](#potential-bugs-and-edge-cases) [Simplifications 21](#simplifications) [Dead code 3](#dead-code) [Resolved 41](#resolved)

## Bugs

0 findings

Issues that break in ordinary setups.

No open bugs. The duplicate hint name bug from the last pass is fixed; see Resolved.

## Potential bugs and edge cases

22 findings

Issues that need a specific setup, timing, or input to show up, or behavior changes that may not be intended.

#### Source generator and build (Ext)

- ### Generic types and `record struct` still produce mismatched declarations partly fixed

  Ext/Supplemental/SourceGen/WorkItem.cs:56-61, 65, 73-92Ext/Supplemental/SourceGen/CodeGenHelper.cs:96-106

  Most of this is fixed. The templates leave out the accessibility modifier, the namespace comes from `ContainingNamespace`, and nested types now return a `BSG001` error instead of emitting a stray top-level type. Two cases remain:
  - A generic type such as `Foo<T>` gets `partial class Foo`, which declares a second, non-generic type. The generated members land there.
  - `GetKeywordForType` returns `record` for every `RecordDeclarationSyntax`, so a `record struct` gets `partial record`, which is a record class. That conflicts with the original declaration.

  No attributed type in the repo is generic or a record today.

  Reject `namedTypeSymbol.IsGenericType` next to the nested-type check. Return `record struct` when the declaration's `ClassOrStructKeyword` is `struct`, or take the keyword from `TypeKind` and `IsRecord` on the symbol.
- ### `BSG001` errors have no source location new

  Ext/Supplemental/SourceGen/BootstrapSourceGenerator.cs:57Ext/Supplemental/SourceGen/WorkItem.cs:96-102

  The diagnostic uses `Location.None`, so the error shows up in Unity and the IDE without a file or line, and double-clicking it goes nowhere. The message names the type and attribute, which helps, but it also carries the full exception text and stack trace in a single compiler error.

  Store the file path, `TextSpan` and `LinePositionSpan` of the declaration in `WorkItem` (all value types, so caching still works) and rebuild the location with `Location.Create` in the output step. Use `e.Message` in the diagnostic and leave the stack trace out.
- ### A Debug build of SourceGen overwrites the shipped DLL likely

  Ext/Supplemental/SourceGen/SourceGen.csproj:25-27Ext/Supplemental/SourceGenAttributes/SourceGenAttributes.csproj:17-19Ext/Supplemental/SourceGen/BootstrapSourceGenerator.cs:69-71

  Still open. The `xcopy` step runs `AfterTargets="ILRepacker"`, and MSBuild runs it even when ILRepack's Release-only condition skips that target, so a Debug build copies an unmerged generator into the package. That build calls `Debugger.Launch()` in `Initialize`, and `CreateAttributeInstance` can't find the attribute types with `Type.GetType`, so every attributed type gets a `BSG001` error instead of its members. `SourceGenAttributes.csproj` copies its DLL after every build too. The package currently holds the Release build of both DLLs.

  Add `Condition="'$(Configuration)' == 'Release'"` to both `PostBuild` targets.
- ### The new generator files aren't tracked new

  Ext/Supplemental/SourceGen/WorkItem.csExt/Supplemental/SourceGenTest/Class1.SecondPart.cs

  Both files were staged earlier and now show as untracked. `BootstrapSourceGenerator.cs` depends on `WorkItem`, so committing the modified files without them leaves `Ext` unable to build, while the package DLL, built from the full working tree, still looks correct.

  `git add` both files before committing.

#### Package and project (Packages)

- ### `IsRunningTests` is set but nothing reads it likely

  Runtime/Runtime/PlayMode/PlayModeAppInstance.cs:53Runtime/Runtime/PlayMode/PlayModeBootstrapHandler.cs:70-74Runtime/Runtime/Build/BuildBootstrapHandler.cs:26-29Runtime/EditMode/EditModeAppInstance.cs:136-139

  Both post handlers lost their early return in `5fb3fdc`. In a test run `LoadedScenes` is empty, so `PlayModeBootstrapHandler` calls `SceneManager.LoadScene(1)` over the test runner's InitTestScene. The test controller survives scene loads, so tests still run, but every play mode test run now starts with scene 1 loaded. Player test builds hit the same path through `BuildBootstrapHandler`. The flag is set in `PlayModeAppInstance.TryLoadEnvironment`, so it's accurate regardless of the pre handler, but it still only feeds the status window.

  If not intended, check `App.State.IsRunningTests` at the top of both post handlers.
- ### Breaking changes to public API, with no CHANGELOG

  Runtime/Core/BootstrapContext.csRuntime/Runtime/RuntimeAppInstance.cs:44Runtime/Services/ServiceLocator.cs:82Runtime/EditMode/SettingsProperty.csEditor/PolymorphicTypeSelector/PolymorphicTypeSelectorDropdown.cs:30-36

  Since 6.28 these public members were removed or changed:
  - `BootstrapContext.EditModeState`, and `partial` on the class.
  - `TryDetermineSessionEnvironment`, renamed to `TryLoadEnvironment`.
  - `ServiceLocator`'s parameterless constructor, replaced by `ServiceLocator(AppInstance)`.
  - new `SettingsProperty.SetValue` and `ValueChanged` (the `Value` setter is public instead).
  - new `BootstrapEditorUserSettings.SelectedEnvironment`.
  - new The `PolymorphicTypeSelectorDropdown(Type)` constructor.
  - new The parameterless `SettingsPropertyField()` constructor.

  Code outside the package that uses any of these stops compiling. Nothing in the sample project does. new The package folder has no `CHANGELOG.md`, which UPM expects, and the repo-root `CHANGELOG.md` is empty, so none of this is written down anywhere.

  Add `Packages/com.beardphantom.bootstrap/CHANGELOG.md` with a 6.29.0 entry listing these, or treat the release as a major bump.
- ### Reset refuses after a bootstrap that never reached `Ready`

  Runtime/Core/App/App.cs:154-158Runtime/EditMode/EditModeAppInstance.cs:165-168, 185-194, 222-226

  The guard blocks every instance that stopped short of `Ready`. That covers edit mode with no edit mode services configured, the early return at line 165, and any bootstrap that threw. Edit-mode exceptions now reach the console, so the cause is visible, but after fixing the config, Reset still only logs a warning.

  Track whether a bootstrap is in progress and refuse only then, instead of comparing against `Ready`.
- ### The quit hook exists only after bootstrap finishes

  Runtime/Runtime/RuntimeAppInstance.cs:93Runtime/Runtime/ComponentMessageRelay.cs:51-55

  `ComponentMessageRelay.Create()` runs after the post handler. In builds, the relay's `OnApplicationQuit` is the only caller of `App.Quit`. If the player quits during bootstrap, or bootstrap throws, services are never disposed, and `DefaultLogService` never disposes the file logger, so buffered entries can be lost. Update-loop services also don't tick during `AsyncTaskFlush` and `PostBootstrap`. The relay only checks `CanLocateServices` now, so creating it earlier would fix both.

  Subscribe to `Application.quitting` in `RuntimeEntryPoint` instead of relying on the relay.
- ### Half-initialized edit-mode instance

  Runtime/EditMode/EditModeAppInstance.cs:165-168Runtime/Core/App/App.Editor.cs:26Runtime/Core/App/AppInstance.cs:106

  The early return leaves `s_instance` set while `ServiceLocator` and `TaskScheduler` are null. `Dispose` and `TryLocate` then throw. If this happens on the way into play mode, `ThrowIfAppInstanceCreated` makes `RuntimeEntryPoint` throw and play mode runs with no app. The delayed creator checks `Application.isPlaying`, which is still false while play mode is pending.

  Check `isPlayingOrWillChangePlaymode` in the delayed creator, and make `Dispose` null-safe.
- ### `CanLocateServices` edge cases partly fixed

  Runtime/Services/ServiceLocator.cs:47

  The locator checks its owning `AppInstance` instead of `App.Instance`, so it no longer throws when no app exists. After `NotifyQuitting` or `NotifyResetting` the state stays `Ready`, so disposed services can still be located. Because of the same change, a locator that some code kept from before a reset reports `true` instead of following the new instance. The relay and `App` helpers always fetch the current locator, so only code that stores one is affected.

  Also check `App.State.IsQuittingOrResetting`, which is now accurate, or the instance's `Disposed` flag.
- ### Duplicate or invalid bindings

  Runtime/Services/ServiceLocator.cs:152, 158, 166, 229, 270

  `_typeToServices.Add` throws a bare `ArgumentException` partway through bootstrap. Custom binding types aren't checked against the service, so the cast in `LocateService` can throw later. The type picker now disables types already in a `ServiceList`, which prevents the most common duplicate, but custom bindings can still collide.

  Check `type.IsInstanceOfType(service)` and log a clear error.
- ### Unbounded log queue

  Runtime/Logging/ZLogger/StaticSafeLogger.cs:51-56

  If ZLogger is installed but no `ILogService` is in the active list, every log is queued forever.
- ### Selection restore isn't scene-scoped partly fixed

  Runtime/Utility/ObjectUtility.cs:29-33Runtime/Runtime/PlayMode/PlayModeBootstrapHandler.cs:106

  The `.Trim()` problem is fixed. `FindInScene` is still a stub that ignores its `scene` argument and calls `GameObject.Find`. With two scenes open that share a hierarchy path, the object from the wrong scene gets selected. Inactive objects are still skipped.

  Walk `scene.GetRootGameObjects()` and follow the path with `Transform.Find`, which also finds inactive children.
- ### Dropdown item IDs collide likely

  Editor/PolymorphicTypeSelector/PolymorphicTypeSelectorDropdown.cs:106, 118

  `AdvancedDropdownItem`'s default `id` is a hash of its name. Two services with the same short name in different namespaces make `_itemIdToSelectableType.Add` throw.

  Assign IDs from a counter.
- ### The type picker offers types it can't use

  Editor/PolymorphicTypeSelector/PolymorphicTypeSelectorDropdown.cs:42Editor/PolymorphicTypeSelector/PolymorphicTypeSelectorPropertyDrawer.cs:196

  `IsValidType` lets through open generics, types with no parameterless constructor (`Activator.CreateInstance` fails), and types without `[Serializable]`.
- ### The property drawer rebuilds on every child edit likely

  Editor/PolymorphicTypeSelector/PolymorphicTypeSelectorPropertyDrawer.cs:106

  `TrackPropertyValue` on the managed-reference property fires for any child change, so the UI rebuilds on each keystroke and a text field loses focus while you type.

  Rebuild only when the reference's type or id changes.
- ### Null dictionary keys likely

  Runtime/EditMode/SerializableDictionary.cs:55Runtime/EditMode/MappedEnvironmentCollection.cs:81

  After a scene or profile asset is deleted and the editor restarts, its key deserializes as null, and `this[null] = ...` throws inside `OnAfterDeserialize`. `TryFindEnvironmentForKey(null)` also throws.
- ### Cancelling play-mode entry still destroys the edit-mode app

  Runtime/EditMode/EditModeAppInstance.cs:94-97Runtime/Core/App/App.Editor.cs:84-90

  `OnExitingEditMode` cancels play mode, but the caller still runs `Quit()` and `DestroyAppInstance()`.
- ### The bootstrap scene lookup ignores `enabled`

  Runtime/EditMode/EditModeAppInstance.cs:111-112, 143Runtime/Runtime/PlayMode/PlayModeBootstrapHandler.cs:42

  A disabled first scene has buildIndex -1, which breaks the `buildIndex != 0` logic. The same asset is also loaded twice.
- ### One bad extension attribute stops all extension registration

  Runtime/Core/App/App.cs:255-270Runtime/Core/App/AppExtensionTypeAttribute.cs:25-40

  An attribute constructor that throws aborts `Init`. If it throws partway through, the `Count > 0` guard means the remaining extensions are never registered. On 6.0 the list comes from `AppDomain.GetAssemblies()`, which includes every loaded assembly.

  Catch errors per assembly.
- ### `BuildProfileUtility` reflection is fragile

  Editor/BuildProfileUtility.cs:67-92

  The static constructor calls `.Single()` on Unity internals. If Unity renames any of them, you get a `TypeInitializationException` in an `[InitializeOnLoad]` class and every build fails.
- ### Smaller issues
  - partly fixed Attributes are matched by exact metadata name now, so the base-class simple-name check is gone. `CodeGenHelper.CreateAttributeInstance` and `TypedConstantToObject` (`Ext/Supplemental/SourceGen/CodeGenHelper.cs:62-94, 108-149`) still load types with `Type.GetType(displayString)`, which only searches the generator's own assembly. That works only because ILRepack merges the attributes in. A `typeof(UserType)` argument resolves to null, and nested attribute or enum types fail because the display name uses `.` instead of `+`.
  - new `WorkItem.Equals(object)` (`WorkItem.cs:145`) casts with `(WorkItem)obj`, which throws `InvalidCastException` for any other type. `return obj is WorkItem other && Equals(other);` replaces the whole method body.
  - new Generated files have no `// <auto-generated/>` header, so analyzers and warnings-as-errors settings treat them as hand-written code.
  - new `PolymorphicTypeSelectorPropertyDrawer.GetProperty()` (line 66-69) returns null if the property path stops existing, for example when the array shrinks while a callback is still registered. `GetLabel` and `RebuildUI` then throw.
  - new likely `package.json` depends on `com.unity.nuget.newtonsoft-json` `"0.0.0"`. It resolves to 3.2.2 here, but it states no real minimum. The package only uses Newtonsoft in editor code.
  - new `Packages/manifest.json` pulls ZLogger, ZString and NuGetForUnity from Git without a `#tag` or hash. `packages-lock.json` pins them, but anyone who deletes the lock file gets whatever is on the default branch.
  - new Both `.csproj` post-build steps use `xcopy`, so `Ext` only builds on Windows.
  - `App.GetInstance<T>` (`App.cs:59-68`) returns null when there's no instance, where `Instance` throws a clear error. Callers like `PlayModeBootstrapHandler` then fail with a `NullReferenceException` one line later. Casting `Instance` instead of `s_instance` gives the clearer error.
  - `TaskScheduler.cs:87-88` dequeues a task and then drops it if cancellation is requested.
  - `BootstrapSettingsEditor` never destroys `_editor`.
  - `ScheduledTask.cs:65` logs task exceptions with `Logging.Error(e)`, which turns them into message strings. `Debug.LogException` keeps the clickable stack trace, as `EditModeAppInstance` now does.
  - likely `SetPrefixFormatterThreadSafe` just calls `SetPrefixFormatter`. If ZLogger formats file entries on its writer thread, the file log always shows `-` for the frame, and the method name and "thread-safe" doc comment no longer describe anything different.
  - Sample project: `TestService.Update` reads `Keyboard.current.rKey` without a null check, which throws every frame on a machine or device with no keyboard.

## Simplifications

21 findings

Same behavior, less code, plus a few consistency cleanups.

- ### SourceGen cleanups

  `SourceGenAttributes.csproj` references `JetBrains.Annotations`, but nothing in the project uses it. `GenerateSingletonAttribute` imports `UnityEngine` into every generated file without using it. Both assemblies are still at version 1.0.1 through breaking changes such as the `SingletonAccessors` rework and the incremental rewrite, which makes it hard to tell which generator a package version ships. The `Console.WriteLine` calls are gone.
- ### Merge the two state containers

  `EditorAppStateContainer` and `BuildAppStateContainer` differ only in `IsPlaying`. One internal class with an `#if` in that getter replaces both and `CreateAppStateContainer`. Both are public, but they implement the interface explicitly and are only reachable through `App.State`, so public adds nothing.
- ### New public API has no XML docs

  The rest of the package documents its public members. These don't: `App.State` (which also sits in the private field block), `IAppStateContainer` and its members, both container classes, `DefaultLogService.ServiceInitPriority`, `EditModeState.HasTestRunnerScene`, `BootstrapUtility.IsTestRunnerScene`, `BootstrapUtility.GetFrameCountString`, and the `ServiceLocator(AppInstance)` constructor. The two `BootstrapUtility` methods could also be internal. `ScheduledTask.InvokeAsync` has an empty `<param>` tag. new The three remaining `PolymorphicTypeSelectorDropdown` constructors lost their docs in `793aeec`.
- ### `ServiceLocator` member order

  The `_appInstance` field sits above the delegate, away from the other fields, and the constructor sits between `GetServiceAccessException` and `Create`. Grouping them with the other fields and before the methods matches the rest of the file. In `ComponentMessageRelay.FixedUpdate`, `Time.deltaTime` is correct because Unity returns the fixed step there, but `Time.fixedDeltaTime` says so directly.
- ### `in` parameters that add nothing

  These remain on reference types and enums: `TaskScheduler.Schedule` (lines 43, 53, 62), `ILogHandler.Log`, `GetWithScope`, and `OnAppBootstrapStateChanged`.
- ### `SerializedPropertyUtility`

  The span builder can be `$"<{propertyName}>k__BackingField"`.
- ### `SerializableDictionary.RemoveAll`

  Remove the matching keys directly instead of round-tripping through `SerializedPairs`.
- ### `ScheduledTask` and `SelectableType` comparisons

  Nothing uses `ScheduledTask`'s `IComparable`, `CompareTo`, or four comparison operators, because the queue now orders by the `(Priority, TaskNumber)` tuple. `CompareTo` also disagrees with `Equals`. The same applies to `SelectableType`'s operators and its non-generic `IComparable`.
- ### `BuildAppInstance.TryLoadEnvironment`

  `FindObjectsOfTypeAll` never returns null entries, so the loop reduces to `FirstOrDefault` plus a warning when there's more than one.
- ### `BootstrapBuildProcessor` lookups

  Replace the two foreach loops with `TryFindEnvironmentForKey`, keeping the check that skips mappings whose environment was deleted. `GetValue` never returns null for the two collections, so the `IsNull` checks on them can go.
- ### `BuildProfileEnvironmentEditor`

  The two draw methods differ only in key type and selector, so one generic helper can replace them.
- ### `BuildProfileUtility`

  Replace the shared argument arrays and their try/finally blocks with inline `new object[] {...}`. `GetSubtarget` can be `(int)s_subTargetProperty.GetValue(summary)`.
- ### `AwaitableUtility.WaitUntil`

  Use `Awaitable.NextFrameAsync(token)` instead of `Task.Yield()` (line 31).
- ### `StartupLogsAppExtension.Flush`

  The inner `TryDequeue` loop is enough on its own.
- ### `StaticSafeLogger.cs:94`

  `_acquisitionGuid == appInstance.SessionGuid` works directly on the nullable.
- ### `EditModeAppInstance`

  The `Dispose` override (line 55) duplicates `ServiceLocator.Dispose`, which already destroys the same clone. The `ClearProgressBar` at line 211 repeats the one in `finally`.
- ### Repeated reinit sequence

  Quit, `DestroyAppInstance`, `CreateAppInstance<EditModeAppInstance>` is written out twice (`EditModeAppInstance.cs:82-84`, `BootstrapSettingsEditor.cs:77-79`). Move it into one `App` helper.
- ### `App` accessors

  `Instance` can be `s_instance ?? throw ...`, and `TryGetInstance<T>` can be `instance = s_instance as T`. `AppInstance` isn't a Unity object, so `IsNull` adds nothing.
- ### `SettingsProperty` constructors

  The two constructors (lines 32, 38) overlap. Remove `= default` from the second.
- ### Small editor cleanups

  `PolymorphicTypeSelectorPropertyDrawer.cs`: the else branch near line 124 repeats work already done. `SceneAssetEnvironmentEditor.cs:25`: the `out var scope` value is never used. `BootstrapMainToolbarElements.cs:6-7` lists `UnityEditor.Toolbars` before `UnityEditor`.
- ### Redundant conditional compilation
  - `[Conditional("UNITY_EDITOR")]` inside a file already wrapped in `#if UNITY_EDITOR` (`App.Editor.cs:17`).
  - `#if UNITY_EDITOR` in an Editor-only assembly (`BootstrapSettingsProvider`).
  - `#if BOOTSTRAP_ZLOGGER` in an assembly whose `defineConstraints` already require it. `NullLogger` is the only file without it.

## Dead code

3 findings

Code that nothing calls, or that can never take effect.

- ### `DefaultLogService` leftovers

  Line 215 (`"Test startup log."`) looks like test code. The class summary (line 19) and the `InitService` doc (line 209) still say it installs `BootstrapZLogHandler`, which was deleted, so those crefs don't resolve. The `InitService` doc also says it records the main thread ID and flushes startup logs directly, and it does neither.
- ### `SourceGenTest` isn't a test likely

  `Class1.SecondPart.cs` adds a second partial declaration, which is the right case to cover, but the project still has no assertions. It references neither Unity nor the Bootstrap runtime, so the code the generator emits for it (`using UnityEngine`, `ServiceRef<T>`, `LogUtility`) can't compile there. At most it shows that the generator runs. Either turn it into a real test project with `CSharpGeneratorDriver` and checks of the output and diagnostics, or remove it from the solution.
- ### `CodeGenHelper.TryGetParentSyntax` new

  The incremental rewrite removed its last caller (`CodeGenHelper.cs:19-49`). The only call left is its own recursion.

## Resolved

41 findings

Findings from earlier passes that are now fixed or moot. Commits `100d008` and `4057184` were rewritten with new dates, and they're listed here as `2421431` and `ea8539e`.

#### This pass (3ece557 and working tree)

- ### One duplicate hint name stopped source generation for the whole assembly

  `ForAttributeWithMetadataName` produces one result per attributed declaration, and the attribute can't be applied twice, so a type with several partial declarations is generated once. Hint names come from the fully qualified type name, so same-named types in different namespaces no longer collide.
- ### The generator scanned every assembly on every compile

  It's an `IIncrementalGenerator` now. Only attributed types are visited, and `WorkItem` compares its rendered output and error message by value, so unchanged results are cached.
- ### Silent failures and the shared console redirect

  The temp log, the `Console.Out` redirect and the catch-all are gone. Failures are reported per type as `BSG001` errors that name the type and attribute. The missing source location is listed under potential bugs.

#### Seventh pass (793aeec)

- ### `SettingsProperty.ValueChanged` had no subscribers

  Removed along with `SetValue`. `Value` now has a public setter.
- ### `ServiceLocator.ServiceInitialized` was never raised

  It's raised after each `InitService`, and the `CS0067` suppression is gone.
- ### `SelectedEnvironment` and `AwaitableUtility<T>` were unused

  Both removed.
- ### Component object-field picker

  `FixComponentObjectFields`, its selector handler, and `BootstrapEditorUtility` are deleted. The "from prefab" wording in `EditModeAppInstance` is gone too.
- ### Dropdown disabled types were unused

  The property drawer now disables types already in a `ServiceList` and skips empty slots, so the "Only one allowed" dialog is reachable.
- ### `BootstrapSettingsProvider._serializedObject` was unused

  Removed.
- ### The parameterless `SettingsPropertyField()` constructor would throw

  Removed. The class wasn't registered with UXML, so nothing could call it.

#### Sixth pass (ea8539e)

- ### `ComponentMessageRelay` update loops

  `ServiceLocator.Create` builds fixed-update, update and late-update lists once, and each relay callback walks its own list after one `CanLocateServices` check.

#### Fifth pass (2421431)

- ### A failed build left the environment in Preloaded Assets permanently

  `OnPreprocessBuild` now unpacks first, so only one environment is ever packed. Profile and platform mappings whose environment asset was deleted are skipped instead of returning null. An intermediate version dropped the default environment and passed null to `PackEnvironmentAsset`. That's fixed too.
- ### A custom pre-bootstrap handler with the default post handler threw in the editor

  The post handler now reads `EditModeState` from `PlayModeAppInstance`, which loads it in `TryLoadEnvironment`, so it no longer depends on which pre handler ran. `IsRunningTests` is set there too, so test detection works with any pre handler. The duplicate JSON deserialization is gone.
- ### The toolbar's "Flow Enabled" toggle flipped the wrong value and never saved

  The menu shows the effective value, the toggle sets the user override to its opposite, and the settings are saved. The ignored `GetDialogOptOutDecision` call is gone. Two intermediate versions would have broken compilation on 6.3+ (a missing `using UnityEditor.Toolbars`, then a leftover `SetValue` call). Both were caught before they were committed.
- ### The wizard didn't persist its changes

  The service list is created first and assigned before the environment's `CreateAsset`. Both the runtime and edit-mode branches now write to one settings object that's saved once.

#### Fourth pass (d99e4cf)

- ### Every runtime bootstrap with an environment threw a NullReferenceException

  The check now reads `environmentAssetSource.ServiceListAsset`. This also closes the original "environment with no ServiceList" bug.
- ### An environment with no ServiceList threw a NullReferenceException

  Fixed together with the item above. Bootstrap logs an error and continues to `Ready`.
- ### The FIFO change let lower-priority tasks run ahead of higher-priority ones

  The queue now orders by a `(Priority, TaskNumber)` tuple, so priority wins and the task number only breaks ties.
- ### `IsQuitting` and `IsResetting` stayed true after an edit-mode re-bootstrap

  Both are now cleared in `CreateAppInstanceAsync`, which every creation path goes through.
- ### Edit-mode bootstrap errors never reached the console

  The catch now calls `Debug.LogException`.
- ### Edit mode didn't re-bootstrap when the wizard changed the service list

  The wizard now calls `ReinitializeIfNecessary`.
- ### Cancelled tasks were logged as errors

  A filtered `OperationCanceledException` catch now comes first.
- ### `BootstrapAppWindow` could update UI before it existed

  `Update` and `RefreshUI` now return early until `CreateGUI` has run.
- ### `TaskScheduler` used a pooled Stopwatch

  Replaced with one Stopwatch field, which is just as simple as `GetTimestamp`.

#### Third pass (b1ca74f, f2ed5aa)

- ### The Unity 6.4+ branch of `GetLoadedAssemblies` didn't compile

  Now calls `CurrentAssemblies.GetLoadedAssemblies()`.
- ### A throwing scheduled task stopped the flush loop and could hang bootstrap

  `ScheduledTask.InvokeAsync` catches and logs.
- ### A null entry in `ServiceList.Services` crashed bootstrap

  Null entries are skipped with an error.
- ### Edit-mode logs got stuck in the startup queue

  Edit mode sets `AsyncTaskFlush` before flushing.
- ### `AppLifetimeCancellationToken` threw after `Dispose`

  The source is only cancelled.
- ### `EditModeAppInstance` leaked settings subscriptions

  The subscriptions and their handler are gone.
- ### `ScopeToApp(component)` leaked the GameObject on reset

  Components destroy their GameObject.
- ### Services were disposed in init order

  Reverse order with a try/catch per service.
- ### `Time.frameCount` read off the main thread

  `GetFrameCountString` returns `-` off the main thread.
- ### `CreateAppStateContainer` used `UNITY_EDITOR` instead of `IS_EDITOR`

  Now consistent.

#### Second pass (3e0cb49 to b3361b8)

- ### A reset during bootstrap left the old bootstrap running

  Fixed by `acf15cd`. The guard is stricter than it needs to be; see the potential bug about Reset.
- ### The `MinLogLevel` setting was never applied at startup

  Fixed by `7cdfdbf`.
- ### Startup logs stuck in play mode and builds

  Fixed by `b3361b8`.
- ### `in` on `OnPreBootstrapAsync` blocked async implementations

  Fixed in `3e0cb49`.
- ### `ServicesDependentTestSuite` loaded scene 0 and could hang

  Fixed in `5fb3fdc`.
- ### `LogHandler` never switched back after `DefaultLogService` was disposed

  Moot since `BootstrapZLogHandler` was removed.
- ### Dead `EditModeServicesEntityIdSessionStateKey` and the `AddressablesBootstrapHandler` test check

  The key was removed. No handler checks `IsRunningTests` anymore; see that potential bug.

Static review only. Nothing was compiled, run, or tested. Scope is `Packages/` (the package plus `manifest.json` and `packages-lock.json`) and `Ext/` (tracked files only, not build output). Package paths without a prefix are relative to `Packages/com.beardphantom.bootstrap/`. Line numbers refer to `release/6.0` at commit `3ece557`, and to the working tree for files under `Ext/Supplemental/SourceGen`.