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

3. Walk the manual scenarios by hand. They are the `manual` rows in
   [`scenario-coverage.md`](https://github.com/dertnius/OpenspecV1/blob/blazor-rewrite/WPF/ExpenseItDemo.Tests/scenario-coverage.md), each with a reason.

## Read the coverage

1. Collect code coverage:

    ```sh
    dotnet test WPF/ExpenseItDemo.Tests -s WPF/ExpenseItDemo.Tests/coverage.runsettings
    ```

    The Cobertura XML lands in `WPF/ExpenseItDemo.Tests/TestResults/`.

2. Open `scenario-coverage-report.md` next to the test DLL (`bin/Debug/net10.0-windows/`). Every run writes it,
   with a summary per capability and the status of each scenario.

Current results (2026-12-06):

| Measure | Result |
| :---- | :---- |
| Scenarios | 80: 64 automated (10 model, 54 window), 16 manual |
| Line coverage | 78.6% of the app, 90.4% of `EditBoxControlLibrary` |
| Pinned gaps | Stale total after deleting a row; validation message hidden behind the tooltip |

## See also

* [[Specs]]: what each scenario belongs to
* [[How to change a spec|How-to-Change-a-Spec]]: keeping tests and specs in step
* [`AGENTS.md`](https://github.com/dertnius/OpenspecV1/blob/blazor-rewrite/AGENTS.md): all commands
