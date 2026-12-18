# Controls

XAML namespace: `xmlns:honu="http://schemas.slachta.eu/honu/maui"`. C# namespace: `Honu.Maui.EntityFlow.Controls`.

## EntityListPage

A complete list page for an [`EntityListViewModel<T>`](Lists). Only the row template is required.

```xml
<honu:EntityListPage x:Class="MyApp.CustomerListPage" EmptyView="No customers" …>
    <honu:EntityListPage.ItemTemplate>
        <DataTemplate x:DataType="local:Customer">…</DataTemplate>
    </honu:EntityListPage.ItemTemplate>
</honu:EntityListPage>
```

Its list is available as `ListView`, for example to hide the search bar.

## EntityListView

The same list as a view, for pages with other content around it.

| Property | Default |
|---|---|
| `ItemTemplate` | required |
| `EmptyView` | nothing; a text or a view |
| `ShowSearch`, `SearchPlaceholder` | `true`, "Search" |
| `ShowCount`, `CountFormat` | `true`, "{0} records" |
| `OfflineText` | "Offline – showing saved records" |

The inner controls (`SearchBar`, `CountLabel`, `BusyIndicator`, `RefreshView`, `CollectionView`) are public, so you can
style them.

## DetailItem

A caption above a value.

```xml
<honu:DetailItem Title="City" Text="{Binding ModelInstance.City}" />
```

Colours: `ItemLabelTextColor`, `ItemValueTextColor`. Style classes: `HonuDetailItemTitle`, `HonuDetailItemText`.

## ClickableDetailItem

A `DetailItem` whose value does something when tapped.

```xml
<honu:ClickableDetailItem Title="Phone" Text="{Binding ModelInstance.Phone}" TapAction="Phone" />
<honu:ClickableDetailItem Title="Customer" Text="{Binding ModelInstance.CustomerName}"
                          TapAction="ShowDetail" Entity="{Binding Customer}" />
<honu:ClickableDetailItem Title="Orders" Text="Show orders" Command="{Binding ShowOrdersCommand}" />
```

| `TapAction` | Effect |
|---|---|
| `Phone` | opens the dialer |
| `Email` | opens a new email |
| `Uri` | opens the link; `https://` is added when missing |
| `ShowDetail` | opens the detail of `Entity` |

A `Command` wins over `TapAction`. When the device cannot call, send or open, the user is offered to copy the text.

## InteractiveLabel

The label inside `ClickableDetailItem`, for use on its own. It has the same `TapAction`, `Entity` and `Command`, and
`IsUnderlined`.

To change how phone numbers and links are opened, register your own `IEntityFlowLauncher`.
