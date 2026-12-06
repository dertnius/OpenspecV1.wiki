# How to run the characterization tests

## Overview

This guide explains how to run the tests that check the WPF app against its specs, and how to read their coverage.

The tests are **characterization tests**: they pin what the app does today, known bugs included. Each test is named
after one spec scenario, `"<capability> / <Scenario>"`.

## Before you start

Before you run the tests, ensure:

* You are on Windows with the .NET 10 SDK (`dotnet --list-sdks`).
* You cloned the `blazor-rewrite` branch.

## Run the tests

1. Run the whole suite from the repository root:

    ```sh
    dotnet test WPF/ExpenseItDemo.Tests
    ```

    All 68 tests run headless. No window opens.

2. Optional: run a subset with a filter.

    | Filter | Runs |
    | :---- | :---- |
    | `--filter "Layer=model"` | Plain unit tests (validation rules) |
    | `--filter "Layer=window"` | Tests on real windows that are built but never shown |
    | `--filter "Gap=true"` | Tests that pin a known bug |

3. Walk the manual scenarios by hand (since PR #12 only the two high-contrast ones). They are the `manual` rows in
   [`scenario-coverage.md`](https://github.com/dertnius/OpenspecV1/blob/blazor-rewrite/WPF/ExpenseItDemo.Tests/scenario-coverage.md), each with a reason.

## Run the UI tests and the WPF baseline

`WPF/ExpenseItDemo.UiTests` starts the real `ExpenseIt9.exe` and drives it with FlaUI, one class per capability
(`Layer=ui`). Windows open and the mouse and keyboard are in use for about 7 minutes: keep the screen unlocked, close
full-screen apps, turn on Do Not Disturb, and do not touch the machine.

1. Run the tests and build the report:

    ```sh
    powershell -File scripts/Run-WpfUiBaseline.ps1 -FfmpegPath <path to ffmpeg.exe>
    ```

2. Open the evidence in `WPF/evidence/baseline/` (or `EVIDENCE_DIR`):

    | File | Holds |
    | :---- | :---- |
    | `testrun.pdf`, `report.html` | Every scenario with its GIVEN/WHEN/THEN, result, screenshots and time in the video |
    | `<capability>--<scenario>--NN-<step>.png` | One screenshot per key step, of the app's own windows |
    | `full-run.mp4` | The whole run, scenario name on every frame. Git-ignored: attach it to the PR |

    Without ffmpeg the run has no video but still makes the PDF. `-ReportOnly` rebuilds the report from the last run,
    and `-Filter "FullyQualifiedName~ApplicationShell"` runs one capability.

## Read the coverage

1. Collect code coverage:

    ```sh
    dotnet test WPF/ExpenseItDemo.Tests -s WPF/ExpenseItDemo.Tests/coverage.runsettings
    ```

    The Cobertura XML lands in `WPF/ExpenseItDemo.Tests/TestResults/`.

2. Open `scenario-coverage-report.md` next to the test DLL (`bin/Debug/net10.0-windows/`). Every run writes it,
   with a summary per capability and the status of each scenario.

Current results (2026-12-06, after PR #12):

| Measure | Result |
| :---- | :---- |
| Scenarios | 77: 68 automated (10 model, 44 window, 58 ui; a scenario can have several layers), 2 manual, 7 web-only |
| Line coverage | 78.6% of the app, 90.4% of `EditBoxControlLibrary` |
| Pinned gaps | Stale total after deleting a row; validation message hidden behind the tooltip; dialog opens off center (UI layer) |

## See also

* [[Specs]]: what each scenario belongs to
* [[How to change a spec|How-to-Change-a-Spec]]: keeping tests and specs in step
* [`AGENTS.md`](https://github.com/dertnius/OpenspecV1/blob/blazor-rewrite/AGENTS.md): all commands
