# Stores

A store reads and saves one entity type. Three adapters are ready, and you can [write your own](#your-own-store).

All adapters are configured the same way. The lambdas work on the query of the technology.

| Method | Says |
|---|---|
| `AddSort(key, name, …)` | a sort option; the first is the default |
| `UseSearch((query, text) => …)` | what the search text matches |
| `UseFilter((query, filter) => …)` | how the [filter](Lists#filter) is applied |
| `AddPreFilter(code, …)` | a fixed filter chosen by `ListRequest.PreFilterCode` |

Every registration has a second form with a key, for [lists with their own sorting](Lists#sorting).

## Entity Framework Core

```csharp
builder.Services.AddDbContextFactory<AppDbContext>(o => o.UseSqlite(connectionString));
builder.UseHonuEntityFlowEntityFramework<AppDbContext>();   // optional: fails at startup when the factory is missing

builder.Services.AddEntityFrameworkEntityStore<AppDbContext, Product>(o => o
    .AddSort("name", "Name", q => q.OrderBy(p => p.Name))
    .UseSearch((q, text) => q.Where(p => p.Name.Contains(text))));
```

Lists read without tracking. Each edit has its own `DbContext`. For `Include`, derive from
`EntityFrameworkEntityStore` and override `CreateQuery`.

## DevExpress XPO

```csharp
builder.UseHonuEntityFlowXpo(() => new UnitOfWork(dataLayer));

builder.Services.AddXpoEntityStore<Customer>(o => o
    .AddSort("name", "Name", q => q.OrderBy(c => c.Name)));
```

Persistent classes implement `IModelEntity` with `IsNewObject => Session.IsNewObject(this)`. Each edit has its own
`UnitOfWork`.

## OData

```csharp
builder.UseHonuEntityFlowOData(services => CreateODataClient());   // ODataClient of PanoramicData.OData.Client

builder.Services.AddODataEntityStore<Customer>(o => o
    .UseEntitySet("Customers")
    .AddSort("name", "Name", q => q.OrderBy(c => c.Name, false))
    .UseSearch((q, text) => q.Filter(c => c.Name.Contains(text))));
```

| Option | Default |
|---|---|
| `UseEntitySet(name)` | name of the entity type |
| `UseKey(e => …)` | `Id` of `IIntIdentifiedObject` |
| `UseConnectivityCheck(bool)` | `true`: fails at once when the device is offline |
| offline options | see [Offline cache](Offline-Cache) |

Use typed expressions for user input, as above. Raw `$filter` strings are accepted too, but nothing encodes the values
in them.

## Your own store

Implement `IEntityStore<T>` for a REST client, files or anything else:

| Member | Does |
|---|---|
| `SortOptions` | what the list offers |
| `QueryAsync(query)` | returns one page of rows; the query holds search, sort, filter, `Skip` and `Take` |
| `BeginEditAsync(context)` | returns a session with a fresh copy or a new entity; `SaveAsync` of the session saves it |
| `ReloadAsync(entity)` | returns the current state, or `null` when it no longer exists |

Over an `IQueryable<T>`, derive the options from `QueryableQueryOptions<T, TSelf>`; it does the sorting, searching and
paging. `InMemoryEntityStore` in the sample is a complete store of this kind.

Register stores as **transient**: every view model must have its own.
