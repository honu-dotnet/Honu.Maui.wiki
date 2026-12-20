# Getting started

Requirements: .NET 11 and `Microsoft.Maui.Controls` 11.0.20 or newer
(see [Versions](Versions-And-Compatibility)).

This page builds a product list with a detail and an edit page over EF Core. If you want only navigation, the
toolbar or the wizard, install `Honu.Maui.Core` and go to [their pages](Home).

## 1. Packages

```bash
dotnet add package Honu.Maui.EntityFlow
dotnet add package Honu.Maui.EntityFlow.EntityFrameworkCore
```

## 2. Entity

An entity implements `IModelEntity`. `ObservableObject` (CommunityToolkit.Mvvm) lets the edit page notice
unsaved changes.

```csharp
public sealed class Product : ObservableObject, IModelEntity
{
    private string _name = string.Empty;

    public int Id { get; set; }

    public string Name { get => _name; set => SetProperty(ref _name, value); }

    public bool IsNewObject => Id == 0;
}
```

## 3. View models

```csharp
public sealed class ProductListViewModel(IEntityStore<Product> store, EntityFlowContext context, ListRequest request)
    : EntityListViewModel<Product>(store, context, request)
{
    protected override string GetPageTitle() => "Products";
}

public sealed class ProductDetailViewModel(IEntityStore<Product> store, EntityFlowContext context, Product entity)
    : EntityDetailViewModel<Product>(store, context, entity);

public sealed class ProductEditViewModel(IEntityStore<Product> store, EntityFlowContext context, EditContext<Product> editContext)
    : EntityEditViewModel<Product>(store, context, editContext);
```

## 4. Pages

The list page needs only a row template:

```xml
<honu:EntityListPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
                     xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
                     xmlns:honu="http://schemas.slachta.eu/honu/maui"
                     xmlns:local="clr-namespace:MyApp"
                     x:Class="MyApp.ProductListPage">
    <honu:EntityListPage.ItemTemplate>
        <DataTemplate x:DataType="local:Product">
            <Label Text="{Binding Name}" Padding="16,10" />
        </DataTemplate>
    </honu:EntityListPage.ItemTemplate>
</honu:EntityListPage>
```

```csharp
public partial class ProductListPage : EntityListPage   // Honu.Maui.EntityFlow.Controls
{
    public ProductListPage(ProductListViewModel viewModel)
    {
        InitializeComponent();
        BindingContext = viewModel;
    }
}
```

`ProductDetailPage` and `ProductEditPage` are ordinary `ContentPage`s with the same constructor. Bind their
controls to `ModelInstance`:

```xml
<!-- detail -->
<honu:DetailItem Title="Name" Text="{Binding ModelInstance.Name}" />

<!-- edit -->
<Entry Text="{Binding ModelInstance.Name}" />
```

## 5. Provider

The provider says which pages belong to the entity. `CreatePage` builds the view model and the page with
dependency injection; neither has to be registered.

```csharp
public sealed class ProductProvider(IServiceProvider services) : EntityWorkflowProvider<Product>(services)
{
    public override Page CreateListPage(ListRequest request) => CreatePage<ProductListPage, ProductListViewModel>(request);

    public override Page CreateDetailPage(Product entity) => CreatePage<ProductDetailPage, ProductDetailViewModel>(entity);

    public override Page CreateEditPage(EditContext<Product> context) => CreatePage<ProductEditPage, ProductEditViewModel>(context);
}
```

## 6. Registration

```csharp
builder
    .UseMauiApp<App>()
    .UseHonuNavigation(options => options.UseNavigationPage())   // or UseShell()
    .UseHonuEntityFlow(options =>
    {
        options.AddProvider<ProductProvider>();
        options.AddToolbarItemEnabled = true;                    // show Add on lists
    });

builder.Services.AddDbContextFactory<AppDbContext>(o => o.UseSqlite(connectionString));
builder.Services.AddEntityFrameworkEntityStore<AppDbContext, Product>(o => o
    .AddSort("name", "Name", q => q.OrderBy(p => p.Name))
    .UseSearch((q, text) => q.Where(p => p.Name.Contains(text))));
```

## 7. Open it

Inject `IEntityFlowNavigator` into the constructor of `App` or `AppShell`.

With `NavigationPage`, in `App.xaml.cs`:

```csharp
protected override Window CreateWindow(IActivationState? activationState)
    => new(new HonuNavigationPage(_navigator.CreateRootListPage<Product>()));
```

With Shell, in the `AppShell` constructor:

```csharp
Items.Add(new ShellContent { Title = "Products", Content = navigator.CreateRootListPage<Product>() });
```

From any other page: `await navigator.OpenListAsync<Product>();`

The list now searches, sorts, loads more rows while scrolling and opens the detail. Edit, Save and the question
about unsaved changes work too.

Next: [how EntityFlow fits together](EntityFlow), and the [contract test](Contract-Test) that catches wiring mistakes.
