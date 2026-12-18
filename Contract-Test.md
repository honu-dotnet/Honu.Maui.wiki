# Contract test

A forgotten provider or a wrong store registration shows up only when a user opens the page. One unit test finds such
mistakes for all entities:

```csharp
[Fact]
public void Every_entity_is_wired_for_EntityFlow()
{
    var services = MauiApp.CreateBuilder()
        .UseHonuNavigation(options => options.UseShell())
        .UseMyDomain()                                      // the registration your app uses
        .Build()
        .Services;

    _ = new Application { Resources = new MyStyles() };     // styles your pages refer to

    EntityFlowContract
        .Verify(services, options => options.RequireProvidersFor(typeof(Customer).Assembly))
        .ThrowIfInvalid();
}
```

It checks that every entity has a provider, that stores are transient with unique sort keys, and that the list, select,
detail, edit and filter pages can be created and have the right view models.

| Option | Use |
|---|---|
| `RequireProvidersFor(assembly)` | every public entity of the assembly needs a provider |
| `RequireProviderFor<T>()` | just this one |
| `Ignore<T>()` | an entity without pages |
| `UseEntity<T>(() => …)` | an instance for entities without a parameterless constructor (XPO) |
| `CreatePages = false` | check only the registration |

`Verify` returns a report with `Problems` and `Skipped`.

## Test project

The test runs on plain `net11.0`, without a device:

- The tested code must have a `net11.0` target. The simplest way is a class library with the domain and pages.
- MAUI needs a dispatcher. Copy `TestSetup.cs` and the dispatcher stubs from
  [`tests/Shared`](https://github.com/jslachta/Honu.Maui/tree/main/tests/Shared).
