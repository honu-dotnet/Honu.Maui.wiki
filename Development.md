# Development

## Repository

| Folder | Content |
|---|---|
| `src/` | the packages, one folder per feature |
| `tests/` | headless tests (`net11.0`, xunit); `tests/Shared` is linked into all of them |
| `samples/` | the [sample app](Samples) |
| `docs/adr/` | why things are the way they are |
| `docs/layout.md` | types and their responsibilities, roadmap |
| `docs/ai/add-entity.md` | instructions for an AI agent that adds an entity to your app; copy it there |
| `src/Directory.Build.props` | settings and package metadata common to all packages |
| `targets/` | versioning |

## Build and test

Needs the .NET 11 SDK or newer with the MAUI workload.

```bash
dotnet build Honu.Maui.slnx
dotnet test tests/Honu.Maui.Core.Tests
dotnet test tests/Honu.Maui.Popups.Tests
dotnet test tests/Honu.Maui.EntityFlow.Tests
dotnet test tests/Honu.Maui.EntityFlow.Adapters.Tests
```

The tests use `FakeNavigationHost` instead of the navigation stack and a stub instead of the UI thread, so they need no
device. Try the behaviour of the real Shell in the sample app.

## Conventions

- One type per file.
- Public members have XML documentation; the start and end tags are on their own lines. Comments say why, not what.
- A new feature comes with a use case in the sample and a paragraph in this wiki.
- A change of responsibility between types needs a decision record in `docs/adr`.
