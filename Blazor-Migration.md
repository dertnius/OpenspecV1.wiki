# Blazor migration

Status of the WPF to Blazor rewrite, one row per OpenSpec change. Each change migrates one capability into
`re-write/` (Blazor Web App, Interactive Server, MudBlazor), proves every web scenario with a bUnit or Playwright test,
and ships as one PR with screenshots as evidence. The process is in
[`docs/blazor-migration-loop.md`](https://github.com/dertnius/OpenspecV1/blob/blazor-rewrite/docs/blazor-migration-loop.md).

## Changes

PRs #1 to #3 were stacked and reviewed together. Every PR so far is merged into `blazor-rewrite`.

The WPF side has a visual baseline to compare each migrated screen with: [`testrun.pdf`](https://github.com/dertnius/OpenspecV1/blob/blazor-rewrite/WPF/evidence/baseline/testrun.pdf) shows every visible scenario of the real WPF app with its screenshots (change `add-wpf-ui-baseline-capture`, PR #12).

| # | Change | Capability | PR | Status | Web tests | Web scenarios (auto / manual / WPF only) | Evidence |
|---|---|---|---|---|---|---|---|
| 1 | `add-blazor-web-shell` | `application-shell` | [#1](https://github.com/dertnius/OpenspecV1/pull/1) | Merged | 9 passed | 6 / 2 / 7 | [screenshots](https://github.com/dertnius/OpenspecV1/tree/blazor-rewrite/re-write/evidence/add-blazor-web-shell) |
| 2 | `migrate-employee-profile-to-blazor-web` | `employee-profile`, `input-validation` | [#2](https://github.com/dertnius/OpenspecV1/pull/2) | Merged | 29 passed | 26 / 0 / 8 (all migrated so far; the 2 shell manual rows are now e2e) | [screenshots](https://github.com/dertnius/OpenspecV1/tree/blazor-rewrite/re-write/evidence/migrate-employee-profile-to-blazor-web) |
| 3 | `migrate-employee-directory-to-blazor-web` | `employee-directory` (no delta, `skip_specs`) | [#3](https://github.com/dertnius/OpenspecV1/pull/3) | Merged | 35 passed | 32 / 0 / 8 (all migrated so far) | [screenshots](https://github.com/dertnius/OpenspecV1/tree/blazor-rewrite/re-write/evidence/migrate-employee-directory-to-blazor-web) |
| - | `remove-edit-box-control` | `edit-box-control` (retired, not migrated) | [#4](https://github.com/dertnius/OpenspecV1/pull/4) | Merged | n/a (WPF 58 passed) | n/a | none (no user-visible change) |
| - | `land-employee-directory` | lands #3 on `blazor-rewrite` (it had merged into a dead branch), archives #1 to #4 | [#5](https://github.com/dertnius/OpenspecV1/pull/5) | Merged | 35 passed | 32 / 0 / 8 | none (no app change) |
| - | `record-migration-decisions` | decisions D1 to D4 for the remaining changes | [#6](https://github.com/dertnius/OpenspecV1/pull/6) | Merged into a dead branch; landed by #7 | n/a | n/a | none (docs only) |
| - | `prepare-remaining-blazor-migrations` | lands D1 to D4, decides D5, adds `scripts/merge-stack.sh` and `scripts/run-migration.sh` (`skip_specs`) | [#7](https://github.com/dertnius/OpenspecV1/pull/7) | Merged | 35 passed (WPF 58 passed) | 32 / 0 / 8 (unchanged) | [screenshots](https://github.com/dertnius/OpenspecV1/tree/blazor-rewrite/re-write/evidence/prepare-remaining-blazor-migrations) |
| 4 | `migrate-expense-line-items-to-blazor-web` | `expense-line-items`, the dialog, the Ctrl+K command bar (`application-shell` delta) | [#9](https://github.com/dertnius/OpenspecV1/pull/9) | Merged | 46 passed (WPF 58 passed) | 43 / 0 / 6 (all migrated so far) | [screenshots](https://github.com/dertnius/OpenspecV1/tree/migrate-expense-line-items-to-blazor-web/re-write/evidence/migrate-expense-line-items-to-blazor-web) |
| - | `add-wpf-ui-baseline-capture` | WPF visual baseline: FlaUI UI tests of the real app, 58 scenarios, screenshots, PDF and video (`skip_specs`) | [#12](https://github.com/dertnius/OpenspecV1/pull/12) | Merged | n/a (WPF UI 58 passed, headless 58 passed) | n/a (WPF: 58 ui, 2 manual) | [baseline + PDF](https://github.com/dertnius/OpenspecV1/tree/blazor-rewrite/WPF/evidence/baseline) |
| - | `harden-headless-migration-run` | headless run: `verdict` check, untracked-change and unarchived-merge guards, budget cap, OpenSpec `context`/`rules`/apply guidance in `config.yaml` (`skip_specs`); archived by [#16](https://github.com/dertnius/OpenspecV1/pull/16) | [#15](https://github.com/dertnius/OpenspecV1/pull/15) | Merged | n/a | n/a | none (scripts and docs only) |
| - | `add-wpf-migration-agents-md-generator` | `scripts/New-WpfMigrationAgentsMd.ps1` (pwsh 7.2+): writes `AGENTS.md` and `docs/wpf-web-migration.md` for another WPF repo, with GitLab wording and `-WebStack BlazorMudBlazor\|Blazor\|Other` (`skip_specs`); archived by [#18](https://github.com/dertnius/OpenspecV1/pull/18) | [#17](https://github.com/dertnius/OpenspecV1/pull/17) | Merged | 46 passed (WPF 58 passed); script checks 35 passed | n/a | generated `AGENTS.md` in the PR; Linux run is a manual check |
| - | `add-wpf-system-md-generator` | `scripts/New-WpfSystemMd.ps1` (pwsh 7.2+): writes `docs/wpf-inventory.json`, a `docs/system.md` skeleton with FILL holes, `docs/system-md-fill.md` and (`-Eval`) a vally eval for another WPF repo (`skip_specs`); tested on GitHub `File-New-Project/EarTrumpet`: 13/13 holes filled, eval 2/2 passed; archived by [#21](https://github.com/dertnius/OpenspecV1/pull/21) | [#19](https://github.com/dertnius/OpenspecV1/pull/19) | Merged | 46 passed (WPF 58 passed) | n/a | skeleton, comparison with `WPF/system.md` and vally result in the PR; Linux run is a manual check |
| - | `add-wpf-baseline-spec-generator` | `scripts/New-WpfBaselineSpecs.ps1` (pwsh 7.2+): scaffolds the OpenSpec change `add-baseline-specs` (one spec skeleton per capability), `docs/spec-trace.md` and the spec-drafting agent (`docs/spec-drafting.md` and the Copilot custom agent `.github/agents/spec-drafter.agent.md`) from a filled `system.md`; `-Check` is the agent's gate (`skip_specs`). Copilot agent drafted ExpenseIt blind: 44 requirements / 61 scenarios, 88% recall against the hand-written specs, 59/61 scenarios correct, 0 wrong, 70.27 AI Credits; archived by [#23](https://github.com/dertnius/OpenspecV1/pull/23) | [#22](https://github.com/dertnius/OpenspecV1/pull/22) | Merged | 46 passed (WPF 58 passed) | n/a | Copilot run, comparison and one drafted spec in the PR; Linux run is a manual check |
| - | `add-wpf-characterization-test-generator` | `scripts/New-WpfCharacterizationTests.ps1` (pwsh 7.2+): scaffolds `<App>.Tests` for any WPF repo with OpenSpec specs (headless harness, `SpecCoverageTests` gate, one skipped fact per scenario with `Gap` traits from `docs/spec-trace.md`, `scenario-coverage.md`) and the test-writer agent (`docs/characterization-testing.md` and `.github/agents/test-writer.agent.md`); `-Check` is the agent's gate (`skip_specs`). Generated gate agrees with this repo's on ExpenseIt (77 scenarios, 68 automated, 2 manual); Copilot agent wrote `expense-totals` blind: 5/5 tests pass, 29.54 AI Credits; archived by [#25](https://github.com/dertnius/OpenspecV1/pull/25). Order for another repo: [[Prepare another WPF repo\|Preparing-Another-WPF-Repo]] | [#24](https://github.com/dertnius/OpenspecV1/pull/24) | Merged | 46 passed (WPF 58 passed) | n/a | fixture results and the agent run in the PR |

The entry screen is complete with change 3. Tools, time and cost of this first run:
[`docs/blazor-migration-run-report.md`](https://github.com/dertnius/OpenspecV1/blob/blazor-rewrite/docs/blazor-migration-run-report.md).

## How a migration is checked

* **Spec first.** The change's delta keeps every existing scenario heading and rewords only what the web forces
  (for example, the web app has no Exit).
* **Two coverage gates.** `WPF/ExpenseItDemo.Tests` and `re-write/tests/ExpenseIt.Web.Tests` each fail when a scenario
  has no test and no justified row (`manual`, `web-only`, `wpf-only`).
* **Evidence.** Every e2e test saves a screenshot to `re-write/evidence/<change>/`, next to the coverage report.

## Remaining capabilities

`expense-line-items` (the Create Expense Report dialog and the Ctrl+K command bar), `expense-totals`,
`expense-report-submission`, `expense-chart` and `ui-accessibility`. `edit-box-control` is removed instead of
migrated (PR #4). Every decision is made (D1 to D5 in the process document). D5, approved with #7: no access keys in
the web app; Tab and Ctrl+K commands replace them.

Each capability runs headless, one at a time, change 4 first: `scripts/run-migration.sh <capability>`. The exact cost
of each run lands as a comment on its PR and in the "Run cost" table below. The stacked PRs are reviewed together and
merged bottom up with `scripts/merge-stack.sh`, so none of them merges into a dead branch again (as #3 and #6 did).

## Run cost

Exact cost of each headless migration run, from `scripts/run-migration.sh`.

| Change | PR | Result | Cost (USD) | Input | Output | Cache read | Cache write | Turns | Duration |
|---|---|---|---|---|---|---|---|---|---|
| `migrate-expense-line-items-to-blazor-web` | [#9](https://github.com/dertnius/OpenspecV1/pull/9) | succeeded | $4.96 | 117 | 73,380 | 9,397,656 | 201,212 | 136 | 13 min |
