# Detail and edit

Both view models load their own copy of the entity into `ModelInstance`. No other page sees the changes on the edit
page until they are saved.

## Detail

```csharp
public sealed class OrderDetailViewModel(IEntityStore<Order> store, EntityFlowContext context, Order entity)
    : EntityDetailViewModel<Order>(store, context, entity)
{
    // Hide Edit for closed orders.
    protected override void OnInitializeFinished() => IsEditable = !ModelInstance.IsClosed;
}
```

To show related data, inject its store and load it in `OnInitializeAsync` after `base.OnInitializeAsync`.

Your own actions go to the [toolbar](Toolbar) of the page. After an action has changed the entity, show the new state
with `UpdateModelInstance(entity)`.

## Validation

Throw from `ValidateModel`. Saving stops and the [error handler](Customization#errors) shows the message.

```csharp
public override void ValidateModel()
{
    if (string.IsNullOrWhiteSpace(ModelInstance?.Name))
    {
        throw new ValidationException("Name is required.");
    }
}
```

## Save pipeline

Save runs these methods in order. Override the one you need.

| Method | For |
|---|---|
| `OnBeforeSave(args, entity)` | completing or normalising values; `args.Handled = true` stops |
| `ValidateModel()` | checking the entity |
| `OnCustomSaving(entity, args)` | saving differently; `args.Handled = true` skips the store |
| `OnCustomSaved(entity, args)` | work after the save; `args.Handled = true` skips the navigation |
| `OnSavingFailure(exception)` | reacting to an error in any of them |

## After the save

By default the detail replaces the edit page. The provider can choose something else:

```csharp
public override AfterSaveAction ResolveAfterSave(EntitySavedContext<Order> context)
    => context.WasNew ? AfterSaveAction.GoBack : AfterSaveAction.ShowDetail;
```

`AfterSaveAction.Show(page)` continues to any page of yours.

## Unsaved changes

When the entity implements `INotifyPropertyChanged`, the edit page knows about changes (`IsChangedRecord`,
`ChangedProperties`) and asks before the user leaves. Turn the question off with
`options.ConfirmDiscardChanges = false`. What exactly is guarded depends on the [host](Navigation#back-guards).

## Read-only entities

```csharp
public override (bool IsEditable, string Reason) GetModelEditableState()
    => EditContext.Model is { IsClosed: true } ? (false, "The order is closed.") : (true, string.Empty);
```

Save disappears from the toolbar. Bind `IsEnabled` of the inputs to `IsEditable` and show `IsModelEditableReason`.

## Prefilled new entity

The store creates the new entity. Pass your values as a template and copy them once it exists:

```csharp
await navigator.CreateAsync(new EditContext<Order>(new Order { CustomerId = customer.Id }, isNew: true));
```

```csharp
protected override async Task OnInitializeAsync(CancellationToken cancellationToken)
{
    await base.OnInitializeAsync(cancellationToken);
    if (EditContext is { IsNew: true, Model: { } template })
    {
        ModelInstance!.CustomerId = template.CustomerId;
    }
}
```

Values set here do not count as unsaved changes. For the Add button of a list, return the same context from
`CreateEntityEditContext()` of the list view model.

## Picking a related entity

```csharp
var result = await Navigator.SelectAsync<Customer>();
if (result.IsConfirmed && result.Value?.FirstOrDefault() is { } customer)
{
    ModelInstance!.CustomerId = customer.Id;
}
```

**Samples:** `Orders` (rules, picker, prefilled entity), `Products` (save pipeline, page after save), `Customers`
(validation, own actions).
