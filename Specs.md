# Specs reference

This page lists every capability spec in `WPF/openspec/specs/`, the parts a spec is made of, and the commands to
work with them. For how a spec changes, see [[How to change a spec|How-to-Change-a-Spec]]. For the history, see
the [[Specs changelog|Specs-Changelog]].

**Current version:** 1.1.0 (2026-12-06). 10 capabilities, 54 requirements, 80 scenarios.

## Capabilities

| Capability | Description | Requirements | Scenarios |
| :---- | :---- | :---- | :---- |
| [application-shell](https://github.com/dertnius/OpenspecV1/blob/blazor-rewrite/WPF/openspec/specs/application-shell/spec.md) | Startup, main window, menu, and the Create, Exit and About commands | 6 | 9 |
| [employee-profile](https://github.com/dertnius/OpenspecV1/blob/blazor-rewrite/WPF/openspec/specs/employee-profile/spec.md) | Email alias, employee number and cost center: edited in the main window, read-only in the dialog | 6 | 8 |
| [employee-directory](https://github.com/dertnius/OpenspecV1/blob/blazor-rewrite/WPF/openspec/specs/employee-directory/spec.md) | Fixed employee list filtered by type (FTE, CSG, Vendor); selection is display-only | 5 | 6 |
| [expense-line-items](https://github.com/dertnius/OpenspecV1/blob/blazor-rewrite/WPF/openspec/specs/expense-line-items/spec.md) | Expense rows: list, add, edit in place, delete, sort | 7 | 8 |
| [expense-totals](https://github.com/dertnius/OpenspecV1/blob/blazor-rewrite/WPF/openspec/specs/expense-totals/spec.md) | Total expense calculation and refresh (stale after a delete) | 4 | 5 |
| [expense-report-submission](https://github.com/dertnius/OpenspecV1/blob/blazor-rewrite/WPF/openspec/specs/expense-report-submission/spec.md) | OK and Cancel in the dialog; nothing is saved or sent | 5 | 6 |
| [expense-chart](https://github.com/dertnius/OpenspecV1/blob/blazor-rewrite/WPF/openspec/specs/expense-chart/spec.md) | Bar chart preview and chart window; bars follow the grid's sort order | 4 | 6 |
| [input-validation](https://github.com/dertnius/OpenspecV1/blob/blazor-rewrite/WPF/openspec/specs/input-validation/spec.md) | Email and number validation rules | 4 | 11 |
| [ui-accessibility](https://github.com/dertnius/OpenspecV1/blob/blazor-rewrite/WPF/openspec/specs/ui-accessibility/spec.md) | Automation names, access keys, tooltips, keyboard navigation, high contrast | 8 | 11 |
| [edit-box-control](https://github.com/dertnius/OpenspecV1/blob/blazor-rewrite/WPF/openspec/specs/edit-box-control/spec.md) | The unused in-place `EditBox` control library | 5 | 10 |

## Spec structure

| Field | Description | Example |
| :---- | :---- | :---- |
| Capability ID | Folder name. A kebab-case noun phrase naming a behavior, not a class | `expense-line-items` |
| `## Purpose` | One paragraph: what the capability covers and where the baseline came from | "Defines the expense rows of a report..." |
| `### Requirement:` | One behavior, stated with SHALL or MUST, at most 500 characters | "Add expense" |
| `#### Scenario:` | A testable example in GIVEN/WHEN/THEN form. Every requirement has at least one | "Add a new expense row" |
| Test name | Each scenario has a test named `"<capability> / <Scenario>"`, or a manual row in `scenario-coverage.md` | `expense-totals / Delete a row` |

## Versioning

The spec set uses [Semantic Versioning](https://semver.org/).

| Version part | Description | Example |
| :---- | :---- | :---- |
| Major | A requirement is removed, or its behavior changes incompatibly | A migration drops a WPF-only behavior |
| Minor | Requirements or scenarios are added, or a requirement is corrected to match the code | 1.1.0 |
| Patch | Wording only, with no change in behavior | Fixing a typo in a scenario |

## Commands

Run these from `WPF/`.

| Command | Description | Argument | Example |
| :---- | :---- | :---- | :---- |
| `openspec list --specs` | Lists capabilities with requirement counts | None | `openspec list --specs --json` |
| `openspec show <id> --type spec` | Shows one spec with its scenarios | Required: capability ID | `openspec show expense-totals --type spec` |
| `openspec validate --specs --strict` | Checks every spec's structure | None | `openspec validate --specs --strict` |
| `openspec list` | Lists changes in flight | None | `openspec list --json` |
