# OpenspecV1

ExpenseIt is a small WPF expense-report app (.NET 10). It is being rewritten as a Blazor web app with MudBlazor
on the `blazor-rewrite` branch. Development is spec-driven with [OpenSpec](https://github.com/Fission-AI/OpenSpec):
**no spec, no code.**

| Where | What |
|---|---|
| `WPF/ExpenseItDemo/` | The WPF app |
| `WPF/ExpenseItDemo.Tests/` | Characterization tests, see [[Testing]] |
| `WPF/openspec/specs/` | 10 capability specs, the contract for both apps. See [[Specs]] and the [[Specs Changelog|Specs-Changelog]] |
| `WPF/system.md` | Capability overview and known gaps |
| `re-write/` | The Blazor + MudBlazor app (not started) |
| `AGENTS.md` | Commands, workflow and rules for coding agents |

## Workflow

Explore, then propose, apply and archive, one OpenSpec change per screen. Each change is named
`migrate-<capability>-to-blazor-web`. The order is in `docs/wpf-to-blazor-sequence.html`.

## Capabilities

`application-shell`, `employee-profile`, `employee-directory`, `expense-line-items`, `expense-totals`,
`expense-report-submission`, `expense-chart`, `input-validation`, `ui-accessibility`, `edit-box-control`.
