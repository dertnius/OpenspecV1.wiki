# OpenspecV1

This wiki explains how the ExpenseIt app is described, tested and rewritten with spec-driven development. It covers
the specs that define the app's behavior, how they change over time, and how the tests keep them honest.

ExpenseIt is a small WPF expense-report app on .NET 10. It is being rewritten as a Blazor web app with MudBlazor on
the `blazor-rewrite` branch. [OpenSpec](https://github.com/Fission-AI/OpenSpec) drives the work, with one rule:
**no spec, no code.**

* **Specs** are the behavior contract for both apps. Each capability has one spec, written as SHALL/MUST requirements
  with GIVEN/WHEN/THEN scenarios.
* **Changes** are proposals that edit the specs through deltas (ADDED, MODIFIED, REMOVED). An archived change folds
  its deltas into the specs.
* **Characterization tests** pin today's behavior, one test per spec scenario, so the rewrite can be checked against it.

## Background

The WPF app came without documentation or tests. Its behavior was captured as 10 baseline specs that record what the
code does, including its known gaps. The Blazor rewrite then moves one screen at a time, each through its own change
named `migrate-<capability>-to-blazor-web`.

## Use cases

* **Know what the app does:** read the [[Specs]] catalog, or `WPF/system.md` for the overview and known gaps.
* **Change behavior:** follow [[How to change a spec|How-to-Change-a-Spec]].
* **See what changed and when:** read the [[Specs changelog|Specs-Changelog]].
* **Check the WPF app still behaves as specified:** [[Run the tests|Testing]].
* **Follow the Blazor rewrite:** see the [[migration status|Blazor-Migration]], one row per migrated capability.
* **Prepare another WPF repo the same way:** follow [[Prepare another WPF repo|Preparing-Another-WPF-Repo]], four scripts in order.

## Related resources

* [Repository](https://github.com/dertnius/OpenspecV1/tree/blazor-rewrite)
* [`AGENTS.md`](https://github.com/dertnius/OpenspecV1/blob/blazor-rewrite/AGENTS.md): commands, workflow and rules for coding agents
* [`WPF/system.md`](https://github.com/dertnius/OpenspecV1/blob/blazor-rewrite/WPF/system.md): capability overview and known gaps
* [`docs/wpf-to-blazor-sequence.html`](https://github.com/dertnius/OpenspecV1/blob/blazor-rewrite/docs/wpf-to-blazor-sequence.html): migration order
