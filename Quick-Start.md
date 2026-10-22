# 1. Run the Bootstrap Wizard

**Edit > Bootstrap Wizard**, modify the settings to your liking, and click **Run Setup**. 

This creates a bootstrap scene wired into your build settings, a default environment already set as both your Default Play Mode Environment and Default Build Environment (see [Bootstrap Settings](Bootstrap-Settings)), and an Edit Mode Services list. See [Editor Windows](Editor-Windows#bootstrap-wizard) for what each of its options does.

# 2. Add Your First Service

Next, [write your service class](Services#writing-services) and [add it to the ServiceList](Services#service-lists).

# 3. Press Play

Hit Play from whatever scene you're working in. Bootstrap will then run the flow described in [Bootstrap Flow](Bootstrap-Flow): it boots through the bootstrap scene, initializes your service, and drops you back into the scenes you had open in edit mode.

# Next Steps

- [Services](Services): how Service Lists work, and how to write and access a service
- [Environments](Environments): what an environment is, and how one gets chosen for play mode or a build
- [Bootstrap Settings](Bootstrap-Settings): edit mode services, default environments, and the Project/User override system
- [Bootstrap Flow](Bootstrap-Flow): exactly what happens between pressing Play and your game running
- [Source Generation](Source-Generation): cutting down boilerplate with `[GenerateSingleton]` and `[GenerateLogger]`
- [App and AppInstance](App-and-AppInstance): the static entry point and the object behind a running session
- [Editor Windows](Editor-Windows): the Bootstrap Wizard, Settings window, main toolbar dropdown, and Status window
