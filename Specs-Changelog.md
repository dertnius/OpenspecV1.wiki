# Specs Changelog

All notable changes to the specs in `WPF/openspec/specs/`. One release per archived OpenSpec change.
The format follows GitLab's `CHANGELOG.md`: a version and date, then entries grouped by category with a count.
Categories: Added, Changed, Deprecated, Removed, Fixed, Security, Other.
Versioning rules are on the [[Specs]] page.

## Unreleased

No open changes.

## 1.1.0 (2026-12-06)

Change: [`add-characterization-tests`](https://github.com/dertnius/OpenspecV1/blob/blazor-rewrite/WPF/openspec/changes/archive/2026-12-06-add-characterization-tests) ·
Commits: [0f2ea19](https://github.com/dertnius/OpenspecV1/commit/0f2ea19), [428f24c](https://github.com/dertnius/OpenspecV1/commit/428f24c)

The characterization tests found two places where the baseline specs did not match the code.
The specs were corrected to describe today's behavior; changing that behavior is a separate decision
(`WPF/system.md`, gaps 10 and 11).

### Added (2 changes)

- **expense-chart**: Scenario "Chart follows the grid's sort order". A chart window opened after sorting shows the bars in the grid's order.
- **edit-box-control**: Scenario "Editing state set directly". Setting `IsEditing` through its dependency property leaves the editor hidden and disabled.

### Changed (3 changes)

- **expense-line-items**: Requirement "Grid column interaction". Sorting the grid also reorders the chart preview and chart windows, which share one view of the line items. Scenario "Sort by cost" now expects the chart in cost order. It used to say the chart keeps the original order.
- **expense-chart**: Requirement "One bar per line item". Bars follow the grid's current order, which is line item order unless the grid is sorted.
- **edit-box-control**: Requirement "Value and editing state". `IsEditing` can't be assigned as a property, but its dependency property is writable. It used to say "read-only to callers".

## 1.0.0 (2026-12-06)

Commit: [0d9b169](https://github.com/dertnius/OpenspecV1/commit/0d9b169)

Baseline specs captured from the WPF code, describing current behavior with its gaps.

### Added (10 changes)

- **application-shell**: 6 requirements, 9 scenarios.
- **edit-box-control**: 5 requirements, 9 scenarios.
- **employee-directory**: 5 requirements, 6 scenarios.
- **employee-profile**: 6 requirements, 8 scenarios.
- **expense-chart**: 4 requirements, 5 scenarios.
- **expense-line-items**: 7 requirements, 8 scenarios.
- **expense-report-submission**: 5 requirements, 6 scenarios.
- **expense-totals**: 4 requirements, 5 scenarios.
- **input-validation**: 4 requirements, 11 scenarios.
- **ui-accessibility**: 8 requirements, 11 scenarios.

---

## Entry template

Copy this when archiving a change:

```markdown
## <version> (<YYYY-MM-DD>)

Change: [`<change-name>`](<link to openspec/changes/archive/<date>-<change-name>>) · Commit: [<sha>](<commit link>)

<One or two sentences: why the specs changed.>

### Added (<n> changes)

- **<capability>**: Requirement or Scenario "<name>". <What it now says.>

### Changed (<n> changes)

- **<capability>**: Requirement "<name>". <New behavior>. It used to say <old behavior>.

### Removed (<n> changes)

- **<capability>**: Requirement "<name>". Reason: <why>. Migration: <what replaces it>.
```
