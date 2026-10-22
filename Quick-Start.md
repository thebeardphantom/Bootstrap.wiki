# 1. Run the Bootstrap Wizard

**Edit > Bootstrap Wizard**, modify the settings to your liking, and click **Run Setup**. 

This creates a bootstrap scene wired into your build settings, a default environment with an empty ServiceList (set as both your Default Play Mode Environment and Default Build Environment, see [Bootstrap Settings](Bootstrap-Settings)), and an Edit Mode Services list.

# 2. Add Your First Service

Next, [write your service class](Services) and [add it](Services#adding-a-service) to the default environment's ServiceList.

# 3. Press Play

Hit Play from whatever scene you're working in. Bootstrap will then run the flow described in [Bootstrap Flow](Bootstrap-Flow): it boots through the bootstrap scene, initializes your service, and drops you back into the scenes you had open in edit mode.

# Next Steps

Read [Services](Services) to learn more about writing and accessing services, then browse the rest of the [guides](Home#guides).
