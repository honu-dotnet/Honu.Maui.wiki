# Navigation

`INavigationService` opens and closes pages. It works the same under `NavigationPage` and Shell.

```csharp
builder.UseHonuNavigation(options => options.UseNavigationPage());   // or UseShell()
```

Inject `INavigationService` into your view models.

| Member | Use |
|---|---|
| `PushAsync(page)` / `PopAsync()` | open a page / go back |
| `PushModalAsync(page)` / `PopModalAsync()` | the same for a full-screen modal page; for a smaller window see [Popups](Popups) |
| `PushForResultAsync<T>(page)` | open a page and wait for its [result](#pages-with-a-result) |
| `RemovePages(pages)` | remove pages from the stack without moving |
| `PrepareRootPageAsync(page)` | run the pipeline for a page that is [not pushed](#root-pages) |
| `CurrentPage`, `NavigationStack`, `IsNavigating` | state |

A push requested while another one runs is ignored, so a double tap does not open two pages.

## Options of one push

```csharp
await navigation.PushAsync(page, NavigationOptions.Default.UsePagesToRemove(1));
```

| Option | Effect |
|---|---|
| `UseAnimate(false)` | no animation |
| `UsePagesToRemove(n)` | the new page replaces the top `n` pages |
| `UseReplacePages(pages)` | the new page replaces exactly these pages |
| `UseTabIndex(i)` | selects a tab of a pushed `TabbedPage` (not under Shell, which cannot show one) |

## Pages with a result

The view model of the opened page implements `IAcceptsNavigationResult<T>`. Completing the handle closes the page.

```csharp
public sealed class RatingViewModel : IAcceptsNavigationResult<int>
{
    private INavigationResultHandle<int>? _result;

    public void SetResultHandle(INavigationResultHandle<int> handle) => _result = handle;

    private Task RateAsync(int rating) => _result!.CompleteAsync(rating);
}
```

```csharp
var result = await navigation.PushForResultAsync<int>(new RatingPage(new RatingViewModel()));
if (result.IsConfirmed)
{
    Save(result.Value);
}
```

Leaving the page any other way returns a cancelled result; the call never hangs.

## Back guards

A view model that implements `IBackNavigationGuard` decides whether the user may leave.

```csharp
public async ValueTask<bool> CanLeaveAsync()
    => !HasChanges || await AskAsync("Discard changes?");
```

The guard runs when the **user** goes back. `PopAsync` called by the app does not ask.

| Host | Guarded | Setup |
|---|---|---|
| Shell | every way back that raises `Shell.Navigating` | none |
| `NavigationPage` | toolbar back button, Android back button and gesture | use `HonuNavigationPage` as the root |

Under `NavigationPage` on iOS, the swipe-back gesture is not guarded, and guarded pages show Honu's back button
instead of the system one. Change its caption with `BackButtonText` or turn it off with
`ReplaceBackButtonOnGuardedPages = false`. Android and Windows keep the system button.

Honu's button and the title use `BarTextColor` of the navigation page. An implicit style for `NavigationPage` needs
`ApplyToDerivedTypes="True"` to apply to `HonuNavigationPage`.

Edit pages of [EntityFlow](Detail-And-Edit#unsaved-changes) have a guard already.

## Lifecycle

A view model that implements `IPageLifecycleAware` receives:

| Callback | When |
|---|---|
| `OnAppearingAsync` | the page is about to show, also after returning to it |
| `OnAppearedAsync` | one UI turn later |
| `OnDisappearingAsync` | another page covers the page, or it is left; not for a [popup](Popups) |
| `OnLoadedAsync` / `OnUnloadedAsync` | the page enters / leaves the visual tree |
| `OnDestroyedAsync` | once, when the page has left the stack for good; release resources here |

## Interceptors

An interceptor runs for every page before (and optionally after) it is pushed. Use it for anything that belongs
on all pages.

```csharp
public sealed class HelpInterceptor : IPageNavigationInterceptor
{
    public ValueTask OnBeforePushAsync(Page page, NavigationContext context)
    {
        page.CreateToolbarItem("Help").UseText("Help").UseCommand(HelpCommand).Register();
        return ValueTask.CompletedTask;
    }
}
```

```csharp
builder.UseHonuNavigation(options => options.UseShell().AddInterceptor<HelpInterceptor>());
```

A lower `Order` runs first. `context.Items` shares data between interceptors of one push.

## Root pages

The first page of the app and the pages of Shell tabs are not pushed. Pass them to `PrepareRootPageAsync`, so they
get interceptors and lifecycle as well. `IEntityFlowNavigator.CreateRootListPage` does it for you.

```csharp
_ = navigation.PrepareRootPageAsync(homePage);
return new Window(new HonuNavigationPage(homePage));
```

## Shell routes

With `UseShell()`, inject `IShellNavigationService` to navigate by route. Shell creates the page itself,
so interceptors run right after it has appeared. Their toolbar items and the lifecycle work as usual.

```csharp
await shellNavigation.GoToAsync("greeting", new Dictionary<string, object> { ["Text"] = "Hello" });
```

**Samples:** `UseCases/Navigation`.
