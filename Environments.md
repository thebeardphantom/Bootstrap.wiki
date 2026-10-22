An **Environment** is a named configuration that bundles one [ServiceList](Services#servicelists) with optional overrides for the [Bootstrap Handlers](Bootstrap-Handlers) that run around it. Different scenes, platforms, or build profiles can each be mapped to a different environment, which is how a single project can boot a different set of services depending on context, without touching any code. Multiple environments can share the same ServiceList. You can create an environment via:

**Assets > Create > Bootstrap > Environment Asset**

# Environment Selection

Bootstrap picks one environment per session:

## Play Mode in the Editor

The selected environment is decided in the following order.

1. The environment mapped to the active scene, set with the **Bootstrap Environment** field in a scene asset's inspector.
2. Otherwise, the project's **Default Play Mode Environment** (see [Bootstrap Settings](Bootstrap-Settings)).
3. If neither is set, play mode starts on your open scenes with no services.

## Builds

A build's environment is set with the **Bootstrap Environment** field in the Build Profiles window.

1. If the active build profile has an environment set, that one is used.
2. Otherwise, the environment set for the build's platform.
3. Otherwise, the project's **Default Build Environment**.
4. If none of these is set, the build ships without an environment and a warning is logged.
