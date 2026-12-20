# Honu.Maui wiki

Building blocks for .NET MAUI line-of-business apps. Use only the parts you need.

| Package | Content |
|---|---|
| `Honu.Maui.Core` | [navigation](Navigation), [reactive toolbar](Toolbar), [wizard](Wizard); depends on MAUI only |
| `Honu.Maui.Popups` | [dialog with a result, wait form](Popups) over CommunityToolkit.Maui |
| `Honu.Maui.EntityFlow` | [list, detail and edit pages](EntityFlow) of your entities; brings `Honu.Maui.Core` |
| `Honu.Maui.EntityFlow.EntityFrameworkCore` | [store](Stores) over Entity Framework Core |
| `Honu.Maui.EntityFlow.Xpo` | [store](Stores) over DevExpress XPO |
| `Honu.Maui.EntityFlow.OData` | [store](Stores) over an OData service, with an [offline cache](Offline-Cache) |

## Where to start

- New here: [Getting started](Getting-Started) builds a working list, detail and edit in a few minutes.
- You learn by example: run the [sample](Samples). Its first page is a menu of use cases.
- You want to change something: see the table below.

## How do I…

| Task | Page |
|---|---|
| open a page and get a value back | [Navigation](Navigation#pages-with-a-result) |
| show a small dialog or a wait form | [Popups](Popups) |
| ask before the user leaves a page | [Navigation](Navigation#back-guards) |
| add something to every page | [Navigation](Navigation#interceptors) |
| add my own action to a detail or list | [Toolbar](Toolbar) |
| change sorting, search or filtering | [Lists](Lists#sorting) |
| let the user pick an entity | [Lists](Lists#select-mode) |
| change or remove rows without a reload | [Lists](Lists#changing-loaded-rows) |
| validate, compute values, change what follows a save | [Detail and edit](Detail-And-Edit) |
| use my own data source | [Stores](Stores#your-own-store) |
| translate texts, set icons | [Customization](Customization) |
| check that every entity is wired | [Contract test](Contract-Test) |
