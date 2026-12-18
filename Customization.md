# Customization

Set options in `UseHonuEntityFlow`:

```csharp
builder.UseHonuEntityFlow(options =>
{
    options.AddProvider<CustomerProvider>();
    options.AddToolbarItemEnabled = true;
    options.PageSize = 30;
    options.Texts.SortTitle = "Seřadit podle";
    options.Edit.Text = "Upravit";
    options.Filter.Icon = "filter.png";
    options.Filter.ActiveIcon = "filter_active.png";
});
```

## Options

| Option | Default | Effect |
|---|---|---|
| `PageSize` | 15 | rows loaded at once |
| `AddToolbarItemEnabled` | `false` | shows Add on lists |
| `ConfirmDiscardChanges` | `true` | asks about unsaved changes |
| `FilterStoreScope` | none | e.g. `() => userId`; keeps the stored filters of users apart |
| `Texts` | English | sort, discard, copy and offline texts |

## Toolbar items

`Filter`, `Sort`, `Add`, `Edit`, `Save` and `Confirm` each have `Text`, `Icon` and `AutomationId`. An icon replaces the
text. `Filter.ActiveIcon` is shown while a filter is applied.

## Errors

Register a handler to show errors of loading and saving. Without one they propagate.

```csharp
public sealed class AlertErrorHandler : IEntityFlowErrorHandler
{
    public async ValueTask HandleAsync(Exception exception, Page? page)
    {
        if (page is not null)
        {
            await page.DisplayAlertAsync("Error", exception.Message, "OK");
        }
    }
}
```

```csharp
builder.Services.AddSingleton<IEntityFlowErrorHandler, AlertErrorHandler>();
```

## Replaceable services

Register your own implementation; it wins over the default.

| Service | Default | Does |
|---|---|---|
| `IEntityFlowDialogService` | MAUI alerts and action sheets | asks questions |
| `IListFilterStore` | memory | remembers filters |
| `IEntityFlowLauncher` | MAUI Essentials | opens links, dials, copies |
| `IEntityFlowErrorHandler` | none | shows errors |
