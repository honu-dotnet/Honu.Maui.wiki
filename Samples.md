# Sample

`samples/Honu.Maui.Sample` is one app with Shell tabs. It shows every feature as a use case.

```bash
dotnet build samples/Honu.Maui.Sample -f net11.0-android -t:Run
```

The first page is a menu. Each entry is one small class implementing `IUseCase`. **Page source** in the overflow menu of
any page names the classes behind it.

## Use cases

| Use case | Shows | Read |
|---|---|---|
| **Lists** | | |
| Customers | the default workflow with a filter | `Customers/` |
| Active customers | one list opened differently | `ActiveCustomersUseCase` |
| Customer directory | own page and sorting, row actions, rows changed in place | `CustomerDirectoryViewModel` |
| Pick customers | select mode | `PickCustomersUseCase` |
| Orders | read-only entities, link to another entity | `Orders/` |
| Orders of one customer | query restricted by passed data | `CustomerOrders`, `OrderListViewModel` |
| Products | EF Core with SQLite, rows arranged by the user | `Products/` |
| **Editing** | | |
| New customer | validation, unsaved changes | `CustomerEditViewModel` |
| New order of a customer | prefilled entity, going back after the save | `OrderEditViewModel`, `OrderProvider` |
| New product | computed values, own page after the save | `ProductEditViewModel`, `ProductProvider` |
| **Navigation** | | |
| Page with a result | awaiting a value | `RatingViewModel` |
| Guarded page | asking before leaving | `NoteViewModel` |
| Replace a page | a page that takes the place of another | `StepViewModel` |
| Page lifecycle | log of all callbacks; a dialog causes none | `LifecycleViewModel` |
| Shell route | route with a parameter | `RouteUseCase` |
| **Popups** | | |
| Dialog with a result | the same view model as on a page | `RatingDialogUseCase` |
| Wait form | long work under a form | `WaitFormUseCase` |
| **Toolbar** | | |
| Reactive toolbar | icon, caption and visibility from state | `ToolbarPage` |
| **Wizard** | | |
| Order wizard | checked, confirmed and skipped steps | `OrderWizardViewModel` |

Own toolbar actions are on the customer detail (`CustomerDetailPage`), an action on all pages is in
`PageSourceInterceptor`. Everything is registered in `SampleHostingExtensions`.

Customers and orders live in memory; a restart resets them. Products are in a SQLite file.

`samples/Honu.Maui.NavigationPageSample` is a small app on `NavigationPage` instead of Shell: one list of contacts with
detail and edit, kept in memory. Only the registration and the root page differ, see
[Getting started](Getting-Started#7-open-it).

XPO and OData have no sample, because they need a licence or a server. See [Stores](Stores).
