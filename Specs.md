# Specs

The specs in `WPF/openspec/specs/` are the behavior contract for both the WPF app and the Blazor rewrite.
Each one describes **current behavior, known gaps included**. Every requirement uses SHALL/MUST and has
`#### Scenario:` blocks in GIVEN/WHEN/THEN form. Spec changes are recorded in the [[Specs Changelog|Specs-Changelog]].

**Spec set version:** 1.1.0 (2026-12-06). 10 capabilities, 54 requirements, 80 scenarios.

## Catalog

| Capability | Requirements | Scenarios | What it covers |
|---|---|---|---|
| [application-shell](https://github.com/dertnius/OpenspecV1/blob/blazor-rewrite/WPF/openspec/specs/application-shell/spec.md) | 6 | 9 | Startup, main window, menu, and the Create, Exit and About commands |
| [employee-profile](https://github.com/dertnius/OpenspecV1/blob/blazor-rewrite/WPF/openspec/specs/employee-profile/spec.md) | 6 | 8 | Email alias, employee number and cost center: edited in the main window, read-only in the dialog |
| [employee-directory](https://github.com/dertnius/OpenspecV1/blob/blazor-rewrite/WPF/openspec/specs/employee-directory/spec.md) | 5 | 6 | Fixed employee list filtered by type (FTE, CSG, Vendor); selection is display-only |
| [expense-line-items](https://github.com/dertnius/OpenspecV1/blob/blazor-rewrite/WPF/openspec/specs/expense-line-items/spec.md) | 7 | 8 | Expense rows: list, add, edit in place, delete, sort |
| [expense-totals](https://github.com/dertnius/OpenspecV1/blob/blazor-rewrite/WPF/openspec/specs/expense-totals/spec.md) | 4 | 5 | Total expense calculation and refresh (stale after a delete) |
| [expense-report-submission](https://github.com/dertnius/OpenspecV1/blob/blazor-rewrite/WPF/openspec/specs/expense-report-submission/spec.md) | 5 | 6 | OK and Cancel in the dialog; nothing is saved or sent |
| [expense-chart](https://github.com/dertnius/OpenspecV1/blob/blazor-rewrite/WPF/openspec/specs/expense-chart/spec.md) | 4 | 6 | Bar chart preview and chart window; follows the grid's sort order |
| [input-validation](https://github.com/dertnius/OpenspecV1/blob/blazor-rewrite/WPF/openspec/specs/input-validation/spec.md) | 4 | 11 | Email and number validation rules |
| [ui-accessibility](https://github.com/dertnius/OpenspecV1/blob/blazor-rewrite/WPF/openspec/specs/ui-accessibility/spec.md) | 8 | 11 | Automation names, access keys, tooltips, keyboard navigation, high contrast |
| [edit-box-control](https://github.com/dertnius/OpenspecV1/blob/blazor-rewrite/WPF/openspec/specs/edit-box-control/spec.md) | 5 | 10 | The unused in-place `EditBox` control library |

Each scenario is covered by a test or listed as manual in `WPF/ExpenseItDemo.Tests/scenario-coverage.md`
(see [[Testing]]).

## How a spec changes

Specs never change silently. Every change goes through an OpenSpec change:

1. **Propose:** `/openspec-propose <verb-name>` creates `proposal.md`, `design.md`, `tasks.md` and spec
   deltas (`## ADDED`, `## MODIFIED`, `## REMOVED` or `## RENAMED Requirements`).
2. **Validate:** `openspec validate <change> --strict` (run from `WPF/`).
3. **Apply:** `/openspec-apply-change <change>`. Keep the tests and `scenario-coverage.md` in step.
4. **Archive** after merge: `/openspec-archive-change <change>` folds the deltas into the main specs and moves the
   change to [`openspec/changes/archive/`](https://github.com/dertnius/OpenspecV1/blob/blazor-rewrite/WPF/openspec/changes/archive).
5. **Changelog:** add a release entry to [[Specs Changelog|Specs-Changelog]].

## Versioning

The spec set uses semantic versioning:

| Bump | When |
|---|---|
| **Major** | A requirement is removed or its behavior changes incompatibly, for example a migration that drops WPF-only behavior |
| **Minor** | Requirements or scenarios are added, or a requirement is corrected to match the code |
| **Patch** | Wording only, with no change in behavior |

## Useful commands

```sh
cd WPF
openspec list --specs                        # catalog with requirement counts
openspec show <capability> --type spec       # read one spec
openspec validate --specs --strict           # check every spec
openspec list                                # changes in flight
```
