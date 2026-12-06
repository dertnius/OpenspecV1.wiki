# How to change a spec

## Overview

This guide explains how to change the app's specified behavior through an OpenSpec change and record it in the
[[Specs changelog|Specs-Changelog]].

Do this whenever behavior changes, or when the code and a spec disagree. Specs never change silently.

## Before you start

Before you change a spec, ensure:

* OpenSpec 2.x is installed (`openspec --version`).
* You have the .NET 10 SDK, so you can run the tests.
* You have read the spec you want to change: `openspec show <capability> --type spec`.

## Change a spec

1. Create a branch for the change. Use one change per branch and per pull request.

2. Propose the change from your agent: `/openspec-propose <name>`. Start the name with a verb, for example
   `fix-total-on-row-removal`.

    This creates `proposal.md`, `design.md`, `tasks.md` and spec deltas under
    `openspec/changes/<name>/specs/<capability>/spec.md`. A delta uses `## ADDED`, `## MODIFIED`, `## REMOVED` or
    `## RENAMED Requirements`. A MODIFIED block repeats the whole requirement.

3. Validate the change from `WPF/`:

    ```sh
    openspec validate <name> --strict
    ```

4. Implement it: `/openspec-apply-change <name>`. For every scenario you add or change, add or update the test named
   `"<capability> / <Scenario>"`, or a manual row in `scenario-coverage.md`.

    `SpecCoverageTests` reads open changes too, so `dotnet test WPF/ExpenseItDemo.Tests` fails until the tests
    and the matrix match.

5. Open a pull request on GitHub and link the change folder.

6. After the merge, archive the change: `/openspec-archive-change <name>`.

    This folds the deltas into `openspec/specs/` and moves the change to `openspec/changes/archive/<date>-<name>/`.

7. Add a release to the [[Specs changelog|Specs-Changelog]]. Pick the version with the rules on the [[Specs]] page,
   and update the version on that page.

## See also

* [[Specs]]: the catalog and the structure of a spec
* [[Testing]]: run the tests and read the coverage report
* [OpenSpec](https://github.com/Fission-AI/OpenSpec)
