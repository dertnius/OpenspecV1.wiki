# Testing

`WPF/ExpenseItDemo.Tests` holds xUnit **characterization tests**. They pin what the WPF app does today, known bugs
included, so the Blazor rewrite has a safety net and an acceptance checklist.

## Run

```sh
dotnet test WPF/ExpenseItDemo.Tests                      # all 68 tests, headless, no window shown
dotnet test WPF/ExpenseItDemo.Tests --filter "Layer=model"
dotnet test WPF/ExpenseItDemo.Tests --filter "Layer=window"
dotnet test WPF/ExpenseItDemo.Tests --filter "Gap=true"  # tests that pin a known bug
dotnet test WPF/ExpenseItDemo.Tests -s WPF/ExpenseItDemo.Tests/coverage.runsettings   # code coverage
```

You need the .NET 10 SDK on Windows. The coverage run writes Cobertura XML to `TestResults/`.

## How it works

- **One test per spec scenario.** Each test is named `"<capability> / <Scenario>"`, after an OpenSpec `#### Scenario:` heading.
- **Two layers:**
  - **model**: plain unit tests.
  - **window**: windows built on one shared STA thread and never shown. `Harness/WpfApp` runs the app,
    and `Seed.Reset()` gives each test fresh seed data.
- **Scenario matrix:** `scenario-coverage.md` lists every scenario as automated or manual, with a reason for each
  manual one. `SpecCoverageTests` fails if a scenario in a spec, or in an open change, has neither.
  Every run also writes `scenario-coverage-report.md` next to the test DLL.

## Status (2026-12-06)

| | |
|---|---|
| Scenarios | 80: 64 automated (10 model, 54 window), 16 manual |
| Line coverage | 78.6% of the app, 90.4% of `EditBoxControlLibrary` |
| Pinned gaps (`Gap=true`) | Stale total after deleting a row; validation message hidden behind the tooltip |

The manual scenarios need a MessageBox, a modal dialog, access keys or arrow-key focus, high-contrast mode, or an
app restart. Walk them by hand.

## Found by the tests

- **Sorting the grid also re-sorts the chart.** The baseline spec said the chart keeps its order.
- **`EditBox.IsEditing` can be set directly** with `SetValue`, which skips showing the editor.

Both specs now describe what the code does today. Whether to change that behavior is still open
(see `WPF/system.md`, gaps 10 and 11).
