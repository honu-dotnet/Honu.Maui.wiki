# Offline cache

With the cache on, the [OData store](Stores#odata) keeps a copy of every entity it reads by key, for example of every
detail the user opened. When the service cannot be reached:

- an entity opened before is shown from its copy, read-only,
- a list shows the saved entities with the notice "Offline – showing saved records".

```csharp
builder.UseHonuEntityCache();
```

Delete the copies when the user signs out:

```csharp
await cache.ClearAsync();   // IEntityCache
```

The cache is for reading. Changes cannot be saved offline.

## Settings

`UseHonuEntityCache(options => …)`:

| Option | Default | Note |
|---|---|---|
| `MaxEntries` | 300 | least recently used go first |
| `MaxBytes` | 20 MB | |
| `MaxAge` | 7 days | older copies are deleted |
| `SchemaVersion` | 1 | raise it when the entity classes change incompatibly |
| `Directory` | app cache folder | the system may clear it when space runs low |
| `JsonSerializerOptions` | web defaults | use the options of your OData client |

Per entity, in `AddODataEntityStore`:

| Method | Default | Note |
|---|---|---|
| `UseOfflineCache(false)` | on | turn it off for sensitive data |
| `UseOfflineTimeout(time)` | 15 s | how long to wait before showing the copy |
| `UseOfflineRetryInterval(time)` | 30 s | how long not to ask an unreachable service again |
| `UseOfflineQuery((items, query) => …)` | all items | search and sort the saved entities |

The files are encrypted. The key is kept in the `SecureStorage` of the device.

## In the view models

`IsOfflineCopy` is true on a list or detail that shows copies. `CachedAt` on the detail says when the copy was made. The
edit page gives the reason in `IsModelEditableReason`.

Unreachable means no network, no answer in time, or status 408, 502, 503 or 504. Other errors of the service, such as
401 or 500, are reported as errors.
