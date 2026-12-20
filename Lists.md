# Lists

`EntityListViewModel<T>` loads more rows while the user scrolls, searches, sorts, filters and opens the detail.
The page is usually an [`EntityListPage`](Controls#entitylistpage) with a row template.

## Opening a list differently

One list serves several purposes through `ListRequest`:

```csharp
await navigator.OpenListAsync<Customer>(new ListRequest
{
    PageTitle = "Active customers",
    PreFilterCode = "active",
    IsAddButtonVisible = false,
});
```

| Property | Default | Effect |
|---|---|---|
| `PageTitle` | `GetPageTitle()` of the view model | title |
| `PreFilterCode` | none | fixed filter defined in the store with `AddPreFilter` |
| `IsAddButtonVisible` | `true` | offers Add (also needs `AddToolbarItemEnabled`) |
| `HasFilterActionEnabled` | `true` | offers the filter |
| `CanNavigateToDetail` | `true` | a tap opens the detail |
| `RefreshOnReappearing` | `true` | reloads after returning to the list; `false` keeps rows and scroll position |
| `ListViewId` | entity and prefilter | identity of the list; its stored filter belongs to it |
| `CustomData` | empty | anything for your view model, see [below](#restricting-the-query) |

## Sorting

Sort options are defined with the store. The first one is the default.

```csharp
services.AddEntityFrameworkEntityStore<AppDbContext, Customer>(o => o
    .AddSort("name", "Name", q => q.OrderBy(c => c.Name))
    .AddSort("city", "City", q => q.OrderBy(c => c.City).ThenBy(c => c.Name)));
```

A list that offers **fewer options or another default** overrides them:

```csharp
protected override IReadOnlyList<SortOption> GetSortOptions()
    => [.. Store.SortOptions.OrderByDescending(o => o.Key == "city")];
```

A list that sorts or searches **in its own way** gets its own store under a key:

```csharp
services.AddEntityFrameworkEntityStore<AppDbContext, Customer>("directory", o => o
    .AddSort("newest", "Newest first", q => q.OrderByDescending(c => c.Id)));
```

```csharp
public CustomerDirectoryViewModel([FromKeyedServices("directory")] IEntityStore<Customer> store, EntityFlowContext context)
    : base(store, context, new ListRequest { ListViewId = "Directory" })
```

A keyed store takes nothing over from the default one. Keep the default one as well: detail and edit use it.

## Search

`UseSearch` in the store says what the text matches. The search bar runs it; clearing the text restores the list.

## Filter

1. A class with the values, stored as JSON:

   ```csharp
   public sealed class CustomerFilter : IFilterObject
   {
       public string? City { get; set; }
   }
   ```

2. Its translation in the store:

   ```csharp
   .UseFilter((q, filter) => filter is CustomerFilter { City.Length: > 0 } f ? q.Where(c => c.City == f.City) : q)
   ```

3. A view model, and a page bound to `FilterInstance`, `ApplyFilterCommand` and `CancelFilterCommand`:

   ```csharp
   public sealed class CustomerFilterViewModel(IEntityListViewModel list, EntityFlowContext context)
       : EntityFilterViewModel<Customer, CustomerFilter>(list, context);
   ```

4. In the provider:

   ```csharp
   public override Page? CreateFilterPage(IEntityListViewModel list)
       => CreatePage<CustomerFilterPage, CustomerFilterViewModel>(list);
   ```

The applied filter is remembered for each list until the app closes. To keep it longer, register your own
`IListFilterStore`; the sample has one over `Preferences`. `FilterStoreScope` in the options keeps the filters of
different users apart.

## Select mode

```csharp
var result = await navigator.SelectAsync<Customer>();
if (result.IsConfirmed)
{
    Use(result.Value);   // IReadOnlyList<Customer>
}
```

A tap selects, Confirm returns the selection, Back cancels. `IsSelectMode` tells the view model how it was opened.

## Restricting the query

Pass data in the request and use it in `BuildQuery`:

```csharp
await navigator.OpenListAsync<Order>(new ListRequest().WithCustomData("customer", customer));
```

```csharp
protected override EntityQuery BuildQuery(int skip, int take)
{
    var query = base.BuildQuery(skip, take);
    return Request.GetCustomData<Customer>("customer") is { } customer
        ? query with { Filter = new OrderFilter { CustomerId = customer.Id } }
        : query;
}
```

This replaces the user's filter. If the list has a filter page as well, combine both in one filter class.

## Changing loaded rows

`Items` is an observable collection. Change it directly when a reload would be wasteful:

```csharp
Items[Items.IndexOf(customer)] = updated;   // replace a row
Items.Remove(customer);                     // remove it
ItemTotalCount--;                           // keep the count right
```

To reload everything: `await ReloadListViewCommandHandler();`

**Rows arranged by the user.** Store a position with the entity, make it a sort option and swap neighbours:

```csharp
Items.Move(index, target);
await products.SwapAsync(product, Items[index]);   // your service saves both positions
```

## Actions on a row

The command belongs to the list view model and the row is its parameter:

```xml
<Button Text="Delete"
        Command="{Binding DeleteCommand, Source={RelativeSource AncestorType={x:Type local:CustomerListViewModel}}, x:DataType=local:CustomerListViewModel}"
        CommandParameter="{Binding}" />
```

EntityFlow stores read and save, they do not delete. Deleting is an operation of your own service, see
`CustomerService` in the sample.

## More overrides

| Member | To |
|---|---|
| `PageSize` | load more or fewer rows at once |
| `OnSelectionChanged(item)` | do something else on tap |
| `CreateEntityEditContext()` | prefill the entity created with Add |
| `OnConfirmSelection()` | change the result of select mode |

**Samples:** group *Lists* of the menu.
