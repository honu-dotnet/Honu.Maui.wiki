# Wizard

`WizardControl` shows one step at a time with Back, Next and Finish buttons. It is a plain view: put it on any page.

```xml
<honu:WizardControl ShowStepTitle="True"
                    NavigatingCommand="{Binding NavigatingCommand}"
                    FinishCommand="{Binding FinishCommand}">
    <honu:WizardControl.Steps>
        <honu:WizardStep StepId="customer" Title="Customer">
            <Entry Text="{Binding Name}" />
        </honu:WizardStep>
        <honu:WizardStep StepId="address" Title="Address" IsSkipped="{Binding IsCollected}">
            <Entry Text="{Binding Address}" />
        </honu:WizardStep>
        <honu:WizardStep StepId="summary" Title="Summary">
            <Label Text="{Binding Summary}" />
        </honu:WizardStep>
    </honu:WizardControl.Steps>
</honu:WizardControl>
```

Any view can be a step. `WizardStep` adds an id, a title and skipping.

## Checking a step

`NavigatingCommand` (or the `Navigating` event) runs before the step changes. Set `Cancel` to stay.

```csharp
private async Task OnNavigatingAsync(WizardNavigatingEventArgs args)
{
    if (args.Direction == WizardNavigationDirection.Next && args.NavigatingFrom?.StepId == "customer")
    {
        using (args.GetDeferral())                    // needed only when you await
        {
            args.Cancel = !await ExistsAsync(Name);
        }
    }
}
```

Take the deferral before the first `await`; without it the wizard does not wait. It is released by `using`.

## Skipping a step

Bind `IsSkipped`. Next and Back pass over the step, but it stays in `Steps`, so indexes do not change. When only
skipped steps remain, the current one shows Finish.

## Members

| Member | Use |
|---|---|
| `GoNextAsync()`, `GoBackAsync()` | move from code; `false` when cancelled |
| `GoToStepAsync(index)`, `GoToStepAsync(id)` | jump to a step, even a skipped one |
| `CurrentStep`, `CurrentStepIndex`, `CurrentStepTitle` | where the user is |
| `StepChanged`, `Finished` | events |
| `BackText`, `NextText`, `FinishText` | captions |
| `IsFinishEnabled` | e.g. bound to the validity of the form |
| `FinishCommandParameter` | defaults to the control |
| `TransitionDuration` | milliseconds; `0` turns the animation off |

**Sample:** `UseCases/Wizard` creates an order with a validated, a skipped and a confirmed step.
