# Service Lists

A **Service List** is the asset that actually declares which services exist. Everything else in Bootstrap (environments, [[Bootstrap Wizard|Bootstrap-Wizard]] setup, edit-mode tooling) ultimately points at one of these to know what to construct.

## Creating One

**Assets > Create > Bootstrap > ServiceList**

A Service List is just an ordered array of services. On its own it does nothing. It needs to be referenced somewhere before it's ever bootstrapped (see Where They're Used below).

## Adding a Service

Each element in the list starts as an empty slot with a **Create new IService** button. Clicking it opens a searchable dropdown of every concrete type in the project that implements `IService`, grouped by namespace. Picking one creates an instance and shows its serialized fields inline, the same as any other Unity object. No scene objects or prefabs are involved. Everything lives directly in the asset.

Because entries are added by type name rather than by dragging in a component, adding a new service to the project is as simple as writing a class that implements `IService` (see [[Writing Services|Writing-Services]]). It then appears in the dropdown automatically.

## Initialization Order

Services are not initialized in array order. Each service is assigned a priority (`IServiceWithInitPriority.InitPriority`, or `0` if the interface isn't implemented), and the list is sorted by that priority before anything is constructed. Lower values run first. This is how, for example, a logging service can guarantee it comes online before every other service that might want to log during its own initialization.

There's no dependency graph or attribute-based ordering. If a service depends on another being ready first, that's expressed by giving it a higher `InitPriority` than its dependency.

## Where They're Used

A Service List isn't bootstrapped on its own. Something has to point at it:

- A **Bootstrap Environment Asset** references one Service List as its payload, and is what actually gets bootstrapped in play mode or in a build. Different environments can point at different Service Lists (or even share one), which is how a project can boot a different set of services depending on scene, platform, or build profile.
- The project's **Edit Mode Services** setting (see [[Bootstrap Wizard|Bootstrap-Wizard]]) points at a standalone Service List that's bootstrapped continuously whenever the editor is open and not in play mode, independent of any environment.

At runtime and in play mode, a Service List asset is never bootstrapped directly. It's cloned first, so every boot gets fresh service instances instead of mutating the asset on disk.
