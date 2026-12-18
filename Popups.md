# Popups

`Honu.Maui.Popups` adds a dialog that returns a result and a wait form. Both are windows above the current page that do
not cover it whole. They are built on the [popup of CommunityToolkit.Maui](https://learn.microsoft.com/dotnet/communitytoolkit/maui/views/popup).

```csharp
builder
    .UseMauiApp<App>()
    .UseMauiCommunityToolkit()      // the toolkit requires it right here
    .UseHonuNavigation()
    .UseHonuPopups();
```

## Dialog with a result

The view model is the same as for a [page with a result](Navigation#pages-with-a-result): it implements
`IAcceptsNavigationResult<T>`. Only the view differs, a `ContentView` instead of a page.

```csharp
public sealed class RatingDialogUseCase(IDialogService dialogs)
{
    public async Task RunAsync()
    {
        var result = await dialogs.ShowForResultAsync<int>(new RatingDialog(new RatingViewModel()));
        if (result.IsConfirmed)
        {
            Save(result.Value);
        }
    }
}
```

A tap outside the dialog, the Android back button or other navigation cancels it. Pass the toolkit's `PopupOptions` to
change that, or the look:

```csharp
await dialogs.ShowForResultAsync<int>(view, new PopupOptions { CanBeDismissedByTappingOutsideOfPopup = false });
```

## Wait form

`IWaitForm` blocks the app with a message while work runs.

```csharp
var report = await waitForm.RunAsync("Preparing the report…", () => service.CreateReportAsync());
await navigation.PushAsync(new ReportPage(report));
```

- The form appears only when the work takes longer than 300 ms, so quick work does not flash it.
- It closes with the work, also when the work fails. The exception goes to you.
- The user cannot dismiss it.
- Navigate after the work, as above, not inside it.

To show it while an [edit page](Detail-And-Edit) saves, override `OnSaving` in its view model:

```csharp
public override Task<Product> OnSaving(Product modelInstance)
    => waitForm.RunAsync("Saving…", () => base.OnSaving(modelInstance));
```

Change the delay or the look in the registration:

```csharp
builder.UseHonuPopups(options =>
{
    options.WaitFormDelay = TimeSpan.FromMilliseconds(500);
    options.WaitFormView = message => new MyWaitView(message);
});
```

## The page below

The page below a popup stays visible, so Honu does not treat it as left: its view model gets no
[lifecycle](Navigation#lifecycle) calls, its toolbar stays, a list does not reload, and `CurrentPage` is still that page.
This also holds for popups you open with the toolkit directly.

MAUI itself does raise `Disappearing` and `Appearing` on the page. Code that handles these events sees them.

**Samples:** `UseCases/Popups`, and *Page lifecycle* with its button *Open a dialog*.
