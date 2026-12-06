# Prepare another WPF repo for migration

## Overview

This guide prepares any WPF repo for a spec-driven web migration, in the order ExpenseIt went through. Four scripts
from this repo each scaffold one step, and an agent fills it in. Every script checks its output, so you can tell when
a step is done.

| Step | Output | Script | Agent | Done when |
| :---- | :---- | :---- | :---- | :---- |
| 1 | `AGENTS.md`, `docs/wpf-web-migration.md` | `New-WpfMigrationAgentsMd.ps1` | none (fill the `<...>` placeholders by hand) | no placeholder left that matters |
| 2 | `docs/system.md`, `docs/wpf-inventory.json` | `New-WpfSystemMd.ps1` | "follow docs/system-md-fill.md" | no `FILL:` left; optional vally eval passes |
| 3 | baseline specs in `openspec/specs/` | `New-WpfBaselineSpecs.ps1` | `copilot --agent spec-drafter` | `-Check` exits 0; change reviewed and archived |
| 4 | characterization tests in `<App>.Tests/` | `New-WpfCharacterizationTests.ps1` | `copilot --agent test-writer` | `-Check` exits 0; merge request reviewed |

Each step needs the one before it: the specs are drafted from `system.md`, and the tests are named after the specs.

## Before you start

Before you start, ensure:

* PowerShell 7.2 or later (`pwsh`) and the OpenSpec CLI (`openspec`) are on PATH.
* The .NET SDK of the WPF app is installed. Step 4's check builds and runs the tests, so it needs Windows.
* The WPF app is SDK-style and targets `net6.0-windows` or later (step 4 only).
* You have a copy of this repo's `scripts/` folder. `<repo>` below is the WPF repo's root.

## Prepare the repo

1. Write `AGENTS.md` and the migration playbook:

    ```sh
    pwsh scripts/New-WpfMigrationAgentsMd.ps1 -Path <repo> -WebStack BlazorMudBlazor
    ```

    Fill in the `<...>` placeholders the scan couldn't find. Until step 4, the test command says "none yet". That's
    expected.

2. Write the `system.md` skeleton and let an agent fill it:

    ```sh
    pwsh scripts/New-WpfSystemMd.ps1 -Path <repo> -Eval
    ```

    Then tell your agent "follow docs/system-md-fill.md". With `-Eval`, a vally eval checks the result against the code.

3. Draft the baseline specs:

    ```sh
    cd <repo>
    openspec init                                   # only if the repo has no openspec/ folder
    pwsh scripts/New-WpfBaselineSpecs.ps1 -Path .
    copilot --agent spec-drafter                    # or: "follow docs/spec-drafting.md"
    pwsh -NoProfile -File scripts/New-WpfBaselineSpecs.ps1 -Path . -Check
    ```

    A person reviews the change `add-baseline-specs`. After merge, `openspec archive add-baseline-specs` creates
    `openspec/specs/`.

4. Scaffold and write the characterization tests:

    ```sh
    pwsh scripts/New-WpfCharacterizationTests.ps1 -Path .     # add -AppProject <csproj> if the repo has several WPF apps
    dotnet sln add <App>.Tests/<App>.Tests.csproj
    copilot --agent test-writer                               # or: "follow docs/characterization-testing.md"
    pwsh -NoProfile -File scripts/New-WpfCharacterizationTests.ps1 -Path . -Check
    ```

    The scaffold has the following:
    * a headless harness that starts the app's `Application` on an STA thread without showing a window;
    * the coverage gate `SpecCoverageTests`, which fails when a scenario has neither a test nor a row;
    * one class per capability, with one skipped `[Fact]` per scenario named `"<capability> / <Scenario>"`;
    * a `Gap=true` trait on each scenario that `docs/spec-trace.md` maps to a known gap;
    * `scenario-coverage.md`, with one `FILL` row per scenario.

    The agent writes `Harness/Seed.cs` and the test bodies. It marks a scenario `manual` (with a reason) when the
    scenario can't run headless. When the app contradicts a scenario, the agent stops and lists the scenario under
    "Spec mismatches", and a person turns it into a spec change.

5. Optional: rerun step 1 with `-Force`. This fills the test command and OpenSpec root into `AGENTS.md`, but it
   overwrites hand edits, so merge those back in.

## Next steps

The repo is ready for its first web change, the web shell. After that, migrate one capability per change. See
[[Migration status|Blazor-Migration]] for how ExpenseIt did it.

## Related resources

* [`AGENTS.md`](https://github.com/dertnius/OpenspecV1/blob/blazor-rewrite/AGENTS.md): every script's command line
* [`scripts/`](https://github.com/dertnius/OpenspecV1/tree/blazor-rewrite/scripts): the four scripts (`New-WpfCharacterizationTests.ps1` lands with [#24](https://github.com/dertnius/OpenspecV1/pull/24)); run any of them with `Get-Help <script> -Full`
* [[How to run the tests|Testing]]: how the tests and coverage gate work in ExpenseIt
