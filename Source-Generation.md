Bootstrap ships a small Roslyn source generator that cuts down on boilerplate for two specific things: singleton-style access to a service, and per-class loggers. Both are opt-in attributes you apply to your own classes.

# Requirements

- A class using either attribute must be declared `partial`. Nested classes aren't supported.
- The asmdef your class lives in needs a reference to `BeardPhantom.Bootstrap.SourceGenAttributes.dll`.
- The attributes live in the `BeardPhantom.Bootstrap.SourceGen` namespace.

# `[GenerateSingleton]`

Generates a static accessor for a service, so callers don't have to go through [Services](Services)'s `App.Locate<T>()` directly. The service is cached after the first lookup, and the cache clears when the session ends.

```csharp
[GenerateSingleton]
public partial class MatchmakingService : IService
{
    // ...
}

// Elsewhere:
MatchmakingService.Instance.StartMatch();
```

The attribute takes an optional `SingletonAccessors` flag to control which member(s) get generated:

| Value | Generates |
|---|---|
| `SingletonAccessors.Property` (default) | A `public static {Type} Instance` property |
| `SingletonAccessors.OutMethod` | A `public static void GetInstance(out {Type} instance)` method. This pattern can be used to discourage multiple calls to a `.Instance` property. |

Both can be combined, e.g. `[GenerateSingleton(SingletonAccessors.Property | SingletonAccessors.OutMethod)]`, to generate both members on the same class.

# `[GenerateLogger]`

Generates a private static `ILogger` field named `s_logger`, using the class's name as its category. It works on any class, not just services.

```csharp
[GenerateLogger]
public partial class MatchmakingService : IService
{
    void IService.InitService(BootstrapContext context)
    {
        s_logger.ZLogInformation($"{nameof(MatchmakingService)} initialized.");
    }
}
```

This attribute requires the ZLogger package to be installed, since the generated field depends on Bootstrap's ZLogger integration.
