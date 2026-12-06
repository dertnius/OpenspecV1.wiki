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
| 3 | `migrate-employee-directory-to-blazor-web` | `employee-directory` (no delta, `skip_specs`) | [#3](https://github.com/dertnius/OpenspecV1/pull/3) | In review | 35 passed | 32 / 0 / 8 (all migrated so far) | [screenshots](https://github.com/dertnius/OpenspecV1/tree/migrate-employee-directory-to-blazor-web/re-write/evidence/migrate-employee-directory-to-blazor-web) |
| - | `remove-edit-box-control` | `edit-box-control` (retired, not migrated) | [#4](https://github.com/dertnius/OpenspecV1/pull/4) | In review | n/a (WPF 58 passed) | n/a | none (no user-visible change) |

The entry screen is complete with change 3. Tools, time and cost of this first run:
[`docs/blazor-migration-run-report.md`](https://github.com/dertnius/OpenspecV1/blob/migrate-employee-directory-to-blazor-web/docs/blazor-migration-run-report.md).

## How a migration is checked

* **Spec first.** The change's delta keeps every existing scenario heading and rewords only what the web forces
  (for example, the web app has no Exit).
* **Two coverage gates.** `WPF/ExpenseItDemo.Tests` and `re-write/tests/ExpenseIt.Web.Tests` each fail when a scenario
  has no test and no justified row (`manual`, `web-only`, `wpf-only`).
* **Evidence.** Every e2e test saves a screenshot to `re-write/evidence/<change>/`, next to the coverage report.

## Remaining capabilities

`expense-line-items` (the Create Expense Report dialog), `expense-totals`, `expense-report-submission`,
`expense-chart` and `ui-accessibility`. `edit-box-control` is removed instead of migrated (PR #4).
The dialog change also settles the web shortcut: Ctrl+N is reserved by browsers, so a Ctrl+K command bar is proposed.
Order and notes: see the process document.
