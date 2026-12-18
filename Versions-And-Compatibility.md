# Versions and compatibility

| | Version |
|---|---|
| .NET, .NET MAUI | 11 |
| `Microsoft.Maui.Controls` | 11.0.20 or newer |
| `Microsoft.EntityFrameworkCore` | 11.0.1 |
| `CommunityToolkit.Maui` (Popups only) | 18.0.0 |
| `DevExpress.Xpo` | 24.2 |
| `PanoramicData.OData.Client` | 10.0.205 |

## Platforms

| Platform | State |
|---|---|
| Android | both samples run on an Android 16 emulator |
| Windows | the sample runs |
| iOS | not run yet; reports from anyone who runs it are welcome |

## Versioning

- Honu has its own version numbers, starting at 1.0. They do not follow .NET MAUI; the table above says what a
  release needs.
- A new major version means that your app may need changes: something in the API was removed or changed, or a new
  major version of .NET and MAUI is needed.
- Minor versions are regular releases, patch versions are fixes.
- All packages are released together with the same version. Use one version for all of them.
- Changes are listed in the release notes.

## Honu.Maui.Wizard

The wizard used to be a package of its own. It is now in `Honu.Maui.Core` with the same C# and XAML namespace: replace
the package reference. `UseHonuWizard()` is now in the namespace `Microsoft.Maui.Hosting`.
