# Toolbar

Declare toolbar items once, in the page constructor. Honu keeps them in step with the view model: the toolbar is
rebuilt whenever the binding context raises `PropertyChanged`.

```csharp
using Honu.Maui.Toolbar;

public CustomerDetailPage(CustomerDetailViewModel viewModel)
{
    InitializeComponent();
    BindingContext = viewModel;

    this.CreateToolbarItem("Customer.NewOrder")
        .UseText("New order")
        .UseVisibilityEvaluator<CustomerDetailViewModel>(vm => vm.ModelInstance.IsActive)
        .UseCommand<CustomerDetailViewModel>(vm => vm.CreateOrderAsync())
        .Register();
}
```

It works on any page and with any view model. Nothing has to be registered at startup.

## Builder

| Method | Effect |
|---|---|
| `UseText`, `UseIcon` | caption, icon; a primary item with an icon shows only the icon |
| `UseIconEvaluator<T>(vm => …)` | icon that depends on the view model |
| `UseVisibilityEvaluator<T>(vm => …)` | shows the item only while true |
| `UseCommand(command)` | runs an `ICommand` |
| `UseCommand<T>(vm => …)` | runs a method of the view model |
| `UseBinding(property, path)` | binds a property of the item, e.g. a changing caption |
| `UseOrder(ToolbarItemOrder.Secondary)` | puts the item into the overflow menu |
| `UsePriority(n)` | order of the items |
| `UseAutomationId(id)` | id for UI tests |
| `Register()` | adds the item; always the last call |

A caption that changes:

```csharp
this.CreateToolbarItem("Customer.ToggleActive")
    .UseBinding(MenuItem.TextProperty, nameof(CustomerDetailViewModel.ToggleActiveText))
    .UseCommand<CustomerDetailViewModel>(vm => vm.ToggleActiveAsync())
    .Register();
```

## Changing items later

- Registering an item with the **same identifier** replaces it.
- `page.RemoveToolbarItem(id)` removes it.
- `page.RefreshToolbarAsync()` rebuilds the toolbar now.
- A view model with state that does not raise `PropertyChanged` implements `IToolbarRefreshTrigger` and raises
  `ToolbarRefreshRequested`.

Items you declare in XAML are left alone.

## Items of EntityFlow

[EntityFlow](EntityFlow) adds Filter, Sort, Add, Edit, Save and Confirm this way. Their identifiers are the
automation ids, e.g. `Honu.EntityFlow.Edit`. Captions and icons are set in [Customization](Customization#toolbar-items).

To add an action to all pages, register it in an [interceptor](Navigation#interceptors).

**Samples:** `UseCases/Toolbar`, `CustomerDetailPage`, `PageSourceInterceptor`.
