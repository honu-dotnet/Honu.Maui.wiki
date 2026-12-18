# EntityFlow overview

EntityFlow gives every entity the same set of pages and moves the user between them:

```
List ──tap──► Detail ──Edit──► Edit ──Save──► Detail (replaces the old detail and the edit page)
  ├──Add─────────────────────► Edit ──Save──► Detail
  ├──Filter──► Filter page
  └──select mode, Confirm──► returns the selected entities
```

You write the pages and the rules. EntityFlow does the paging, searching, sorting, saving, the question about unsaved
changes, the toolbar and the navigation.

## Parts of one entity

| Part | Base | Says |
|---|---|---|
| entity | `IModelEntity` | whether it was saved yet (`IsNewObject`) |
| [store](Stores) | `IEntityStore<T>` | how to read, sort, search, filter and save it |
| [list](Lists), [detail and edit](Detail-And-Edit) view models | `EntityListViewModel<T>`, `EntityDetailViewModel<T>`, `EntityEditViewModel<T>` | its rules |
| filter view model (optional) | `EntityFilterViewModel<T, TFilter>` | what the user can filter by |
| pages | `ContentPage`, [`EntityListPage`](Controls) | how it looks |
| provider | `EntityWorkflowProvider<T>` | which pages it has and what follows a save |

Two registration lines per entity: its store and `options.AddProvider<…>()`.

## Opening pages

Use `IEntityFlowNavigator` anywhere, or `Navigator` in the view models above.

| Call | Opens |
|---|---|
| `OpenListAsync<T>(request)` | the list |
| `OpenDetailAsync(entity)` | the detail |
| `OpenEditAsync(entity)` | the edit page |
| `CreateAsync<T>(context)` | the edit page of a new entity, optionally [prefilled](Detail-And-Edit#prefilled-new-entity) |
| `SelectAsync<T>(request)` | the list in [select mode](Lists#select-mode); returns the selection |
| `CreateRootListPage<T>(request)` | nothing; returns the list to use as a root page or tab |

## Provider

```csharp
public sealed class OrderProvider(IServiceProvider services) : EntityWorkflowProvider<Order>(services)
{
    public override Page CreateListPage(ListRequest request) => CreatePage<OrderListPage, OrderListViewModel>(request);

    public override Page CreateDetailPage(Order entity) => CreatePage<OrderDetailPage, OrderDetailViewModel>(entity);

    public override Page CreateEditPage(EditContext<Order> context) => CreatePage<OrderEditPage, OrderEditViewModel>(context);
}
```

`CreatePage<TPage, TViewModel>(args)` takes constructor parameters from `args` by type and the rest from the
container. A view model that needs a service of yours just adds a constructor parameter.

| Override | To |
|---|---|
| `CreateFilterPage` | offer a [filter](Lists#filter) |
| `ResolveAfterSave` | change [what follows a save](Detail-And-Edit#after-the-save) |
| `CanOpenDetail` | refuse the detail of some entities |
| `CreateEditContext` | change how edit contexts are created |

## Shared services

View models receive `EntityFlowContext` with `Navigator`, `Navigation`, `Dialogs`, `FilterStore`, `Options` and
`ErrorHandler`.

## View model lifecycle

The first appearing of the page loads the data. Override `OnInitializeAsync` to load more (call `base` first) and
`OnInitializeFinished` to set state from it. Bind indicators to `IsLoading` and `IsBusy`. When the page is gone for
good, loading is cancelled through `LifeTimeCts` and the store is disposed.
