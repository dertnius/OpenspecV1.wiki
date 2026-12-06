# Blazor migration

Status of the WPF to Blazor rewrite, one row per OpenSpec change. Each change migrates one capability into
`re-write/` (Blazor Web App, Interactive Server, MudBlazor), proves every web scenario with a bUnit or Playwright test,
and ships as one PR with screenshots as evidence. The process is in
[`docs/blazor-migration-loop.md`](https://github.com/dertnius/OpenspecV1/blob/add-blazor-web-shell/docs/blazor-migration-loop.md).

## Changes

The first three PRs are stacked and reviewed together: each one's base is the one before.

| # | Change | Capability | PR | Status | Web tests | Web scenarios (auto / manual / WPF only) | Evidence |
|---|---|---|---|---|---|---|---|
| 1 | `add-blazor-web-shell` | `application-shell` | [#1](https://github.com/dertnius/OpenspecV1/pull/1) | In review | 9 passed | 6 / 2 / 7 | [screenshots](https://github.com/dertnius/OpenspecV1/tree/add-blazor-web-shell/re-write/evidence/add-blazor-web-shell) |
| 2 | `migrate-employee-profile-to-blazor-web` | `employee-profile`, `input-validation` | [#2](https://github.com/dertnius/OpenspecV1/pull/2) | In review | 29 passed | 26 / 0 / 8 (all migrated so far; the 2 shell manual rows are now e2e) | [screenshots](https://github.com/dertnius/OpenspecV1/tree/migrate-employee-profile-to-blazor-web/re-write/evidence/migrate-employee-profile-to-blazor-web) |

## How a migration is checked

* **Spec first.** The change's delta keeps every existing scenario heading and rewords only what the web forces
  (for example, the web app has no Exit).
* **Two coverage gates.** `WPF/ExpenseItDemo.Tests` and `re-write/tests/ExpenseIt.Web.Tests` each fail when a scenario
  has no test and no justified row (`manual`, `web-only`, `wpf-only`).
* **Evidence.** Every e2e test saves a screenshot to `re-write/evidence/<change>/`, next to the coverage report.

## Remaining capabilities

`expense-line-items` (the Create Expense Report dialog), `expense-totals`, `expense-report-submission`,
`input-validation` (Cost rule), `expense-chart`, `ui-accessibility`, and a decision on `edit-box-control`.
Order and notes: see the process document.
