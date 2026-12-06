# Migrate a new WPF repo autonomously

## Overview

This page lists the steps that take a new WPF repo from no docs to a migrated web app, with agents doing most of the
work. Four steps need a person. These gates stop an agent from silently changing behavior.

## Before you start

Before you start, ensure:

* `pwsh` 7.2 or later, the OpenSpec CLI, the GitHub Copilot CLI and the app's .NET SDK are installed.
* The WPF app is SDK-style and targets `net6.0-windows` or later.

## Steps

1. Copy this repo's `scripts/` folder into the new repo, then run `openspec init`.
2. Run `pwsh scripts/New-WpfMigrationAgentsMd.ps1 -Path . -WebStack BlazorMudBlazor`. This writes `AGENTS.md` and
   the playbook `docs/wpf-web-migration.md`. Fill in the `<...>` placeholders.
3. Run `pwsh scripts/New-WpfSystemMd.ps1 -Path . -Eval`. Then have an agent "follow docs/system-md-fill.md", and
   check the result with the vally eval.
4. Run `pwsh scripts/New-WpfBaselineSpecs.ps1 -Path .`, then `copilot --agent spec-drafter` until `-Check` exits 0.
   **Gate:** a person reviews the specs and merges, then runs `openspec archive add-baseline-specs`.
5. Run `pwsh scripts/New-WpfCharacterizationTests.ps1 -Path .`, then `copilot --agent test-writer` until `-Check`
   exits 0. **Gate:** a person reviews the tests and merges.
6. **Gate:** a person decides the migration order and the open decisions in section 4 of the playbook. The loop
   applies them and never reopens them.
7. Make the web shell the first change: the empty web app, its unit and e2e test harness, and the web coverage gate.
8. Migrate one capability per change, named `migrate-<capability>-to-blazor-web`, in one headless run each. Each run
   ends in a PR with tests and screenshots. Follow the playbook's stop conditions: a question ends the run.
9. **Gate:** a person merges the stacked PRs bottom up (`scripts/merge-stack.sh`). Archive each change after its
   merge, then repeat step 8 until every capability is migrated.

## Artifacts

These are the artifacts a WPF repo needs before an agent can migrate it. The baseline specs, the characterization
tests and the decisions are the ones you can't skip: the specs set what to build, the tests prove the specs are true,
and the decisions let the loop run without asking questions.

| Artifact | Created by | Why it's needed |
| :---- | :---- | :---- |
| `AGENTS.md` | `New-WpfMigrationAgentsMd.ps1` | Gives every agent the repo's commands, workflow and limits ("no spec, no code", never push to main) |
| `docs/wpf-web-migration.md` (playbook) | `New-WpfMigrationAgentsMd.ps1` | The per-capability loop, its gates, stop conditions and lessons, so headless runs follow the same rules |
| `docs/wpf-inventory.json` | `New-WpfSystemMd.ps1` | Facts from the code with file:line evidence (views, commands, rules, data), so nothing is missed or invented |
| `docs/system.md` | `New-WpfSystemMd.ps1`, then an agent | Lists the capabilities and known gaps; sets what gets specified and in what order |
| `openspec/specs/` (baseline specs) | `New-WpfBaselineSpecs.ps1`, `spec-drafter`, review | The behavior contract both apps must meet; every migration change is a delta against it |
| `docs/spec-trace.md` | `New-WpfBaselineSpecs.ps1`, `spec-drafter` | Proves every inventory item and gap maps to a scenario, and marks which tests pin bugs |
| `<App>.Tests/` (characterization tests) | `New-WpfCharacterizationTests.ps1`, `test-writer` | Shows the specs match today's WPF behavior, bugs included, so the web app copies real behavior and not guesses |
| `scenario-coverage.md` and `SpecCoverageTests` | `New-WpfCharacterizationTests.ps1` | A gate that fails when any scenario has neither a test nor a reasoned manual row |
| Decisions (playbook section 4) | A person | Settles what can't be ported 1:1 (menus, access keys, modal dialogs), so headless runs never stop to ask |
| Web shell and web `scenario-coverage.md` | First web change | The test harness and coverage gate for the web app, so every migrated scenario is proven there |
| One OpenSpec change per capability (`migrate-<cap>-to-blazor-web`) | The loop | Holds the spec delta, tasks and evidence for one PR; a person reviews it, merges it, then it's archived |

## Where each step is described

| Steps | Document |
| :---- | :---- |
| 1 to 5 | [[Prepare another WPF repo\|Preparing-Another-WPF-Repo]] |
| 6 to 9 | `docs/wpf-web-migration.md` in the new repo, sections 0 to 6 (generated in step 2) |
| 8, unattended | [`docs/blazor-migration-loop.md`](https://github.com/dertnius/OpenspecV1/blob/blazor-rewrite/docs/blazor-migration-loop.md), "Running it unattended" |

> **Note:** Step 8's runner, `scripts/run-migration.sh`, and its guide `docs/blazor-migration-loop.md` are written
> for ExpenseIt. Adapt the paths and capability list for the new repo. No generic runner exists yet.

## Related resources

* [[Migration status|Blazor-Migration]]: how ExpenseIt went through steps 7 to 9, with cost per run
