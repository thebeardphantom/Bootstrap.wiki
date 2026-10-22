Bootstrap handlers let you hook into the two edges of the [Bootstrap Flow](Bootstrap-Flow): right before any service is created (`IPreBootstrapHandler`), and right after every service has finished initializing (`IPostBootstrapHandler`). Both are async, returning an `Awaitable`, and receive the session's `BootstrapContext`.

## Assigning a Handler

An [Environment](Environments) has a **Pre Bootstrap Handler** and a **Post Bootstrap Handler** field. Pick a type implementing the interface from the dropdown, the same way you [add a service](Services#adding-a-service). A handler you assign replaces the default for that slot instead of running alongside it.

## Default Handlers

When an environment leaves a slot empty, the default runs. The default pre-bootstrap handler does nothing. The default post-bootstrap handler loads your scenes, as described in [Post Bootstrapping](Bootstrap-Flow#3-post-bootstrapping).

### Addressables

If the Addressables package is installed, you can assign `AddressablesBootstrapHandler` as an environment's post-bootstrap handler. It loads a scene by Addressables key instead of by build index.

## Writing Your Own

Since a custom handler replaces the default, call the default yourself if you still want its behavior. `RuntimeAppInstance.GetDefaultBootstrapHandlers` gives you the defaults for the current context (editor or build):

```csharp
[Serializable]
public class GameSessionBootstrapHandler : IPostBootstrapHandler
{
    public async Awaitable OnPostBootstrapAsync(BootstrapContext context)
    {
        // Every service is live by now.
        App.Locate<GameSessionService>().CreateSession();

        // Hand off to the default handler so your scenes still get loaded.
        var appInstance = App.GetInstance<RuntimeAppInstance>();
        appInstance.GetDefaultBootstrapHandlers(out _, out IPostBootstrapHandler defaultPostBootstrapHandler);
        await defaultPostBootstrapHandler.OnPostBootstrapAsync(context);
    }
}
```
