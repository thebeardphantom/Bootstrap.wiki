# 1. Run the Bootstrap Wizard

**Edit > Bootstrap Wizard**, modify the settings to your liking, and click **Run Setup**. 

This creates a bootstrap scene wired into your build settings, a default environment already set as both your Default Play Mode Environment and Default Build Environment (see [Bootstrap Settings](Bootstrap-Settings)), and an Edit Mode Services list.

<img width="393" height="333" alt="image" src="https://github.com/user-attachments/assets/eb18411f-5452-4c5c-b97a-6fd65410cec9" />

# 2. Add Your First Service

The default environment the wizard created doesn't come with a Service List assigned yet. Create one (**Assets > Create > Bootstrap > ServiceList**) and assign it to the environment's Service List field.

From there, add a service to the list the same way described in [Service Lists](Services#service-lists). See [Writing Services](Services#writing-services) if you don't have one to add yet.

# 3. Press Play

That's it. Hit Play from whatever scene you're working in. Bootstrap runs the flow described in [Bootstrap Flow](Bootstrap-Flow): it boots through the bootstrap scene, initializes your service, and drops you back into the scene you were editing.

# Next Steps

- [Services](Services): how Service Lists work, and how to write and access a service
- [Bootstrap Settings](Bootstrap-Settings): environments, edit mode services, and the Project/User override system
- [Bootstrap Flow](Bootstrap-Flow): exactly what happens between pressing Play and your game running
- [Source Generation](Source-Generation): cutting down boilerplate with `[GenerateSingleton]` and `[GenerateLogger]`
- [App and AppInstance](App): the static entry point and the object behind a running session
