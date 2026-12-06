# Specs changelog

This page records every change to the specs in `WPF/openspec/specs/`, newest first. Each version is one archived
OpenSpec change. Versions follow [Semantic Versioning](https://semver.org/); see [[Specs]] for when to bump which
part. To add a version, follow [[How to change a spec|How-to-Change-a-Spec]].

## 1.1.0 - 2026-12-06

Change: [`add-characterization-tests`](https://github.com/dertnius/OpenspecV1/blob/blazor-rewrite/WPF/openspec/changes/archive/2026-12-06-add-characterization-tests)

### Release highlights

* Corrected specs: The characterization tests found two places where the baseline specs did not match the code.
  The specs now describe today's behavior. Changing that behavior is a separate decision
  (`WPF/system.md`, gaps 10 and 11).

### Added

* Added the scenario "Chart follows the grid's sort order" to **expense-chart**. A chart window opened after sorting shows the bars in the grid's order. [428f24c](https://github.com/dertnius/OpenspecV1/commit/428f24c) [@dertnius](https://github.com/dertnius)
* Added the scenario "Editing state set directly" to **edit-box-control**. Setting `IsEditing` through its dependency property leaves the editor hidden and disabled. [428f24c](https://github.com/dertnius/OpenspecV1/commit/428f24c) [@dertnius](https://github.com/dertnius)

### Changed

* Changed "Grid column interaction" in **expense-line-items**: sorting the grid also reorders the chart preview and chart windows. It used to say the chart keeps the original order. [428f24c](https://github.com/dertnius/OpenspecV1/commit/428f24c) [@dertnius](https://github.com/dertnius)
* Changed "One bar per line item" in **expense-chart**: bars follow the grid's current order. It used to say line item order. [428f24c](https://github.com/dertnius/OpenspecV1/commit/428f24c) [@dertnius](https://github.com/dertnius)
* Changed "Value and editing state" in **edit-box-control**: `IsEditing` can't be assigned as a property, but its dependency property is writable. It used to say "read-only to callers". [428f24c](https://github.com/dertnius/OpenspecV1/commit/428f24c) [@dertnius](https://github.com/dertnius)

### Fixed

* Fixed the `CS0162` warning in `CreateExpenseReportDialogBox.cs` so the app builds with `-warnaserror`. No spec change. [0f2ea19](https://github.com/dertnius/OpenspecV1/commit/0f2ea19) [@dertnius](https://github.com/dertnius)

## 1.0.0 - 2026-12-06

### Release highlights

* Baseline specs: Captured 10 capabilities from the WPF code, describing current behavior with its known gaps.

### Added

* Added **application-shell** with 6 requirements and 9 scenarios. [0d9b169](https://github.com/dertnius/OpenspecV1/commit/0d9b169) [@dertnius](https://github.com/dertnius)
* Added **edit-box-control** with 5 requirements and 9 scenarios. [0d9b169](https://github.com/dertnius/OpenspecV1/commit/0d9b169) [@dertnius](https://github.com/dertnius)
* Added **employee-directory** with 5 requirements and 6 scenarios. [0d9b169](https://github.com/dertnius/OpenspecV1/commit/0d9b169) [@dertnius](https://github.com/dertnius)
* Added **employee-profile** with 6 requirements and 8 scenarios. [0d9b169](https://github.com/dertnius/OpenspecV1/commit/0d9b169) [@dertnius](https://github.com/dertnius)
* Added **expense-chart** with 4 requirements and 5 scenarios. [0d9b169](https://github.com/dertnius/OpenspecV1/commit/0d9b169) [@dertnius](https://github.com/dertnius)
* Added **expense-line-items** with 7 requirements and 8 scenarios. [0d9b169](https://github.com/dertnius/OpenspecV1/commit/0d9b169) [@dertnius](https://github.com/dertnius)
* Added **expense-report-submission** with 5 requirements and 6 scenarios. [0d9b169](https://github.com/dertnius/OpenspecV1/commit/0d9b169) [@dertnius](https://github.com/dertnius)
* Added **expense-totals** with 4 requirements and 5 scenarios. [0d9b169](https://github.com/dertnius/OpenspecV1/commit/0d9b169) [@dertnius](https://github.com/dertnius)
* Added **input-validation** with 4 requirements and 11 scenarios. [0d9b169](https://github.com/dertnius/OpenspecV1/commit/0d9b169) [@dertnius](https://github.com/dertnius)
* Added **ui-accessibility** with 8 requirements and 11 scenarios. [0d9b169](https://github.com/dertnius/OpenspecV1/commit/0d9b169) [@dertnius](https://github.com/dertnius)
