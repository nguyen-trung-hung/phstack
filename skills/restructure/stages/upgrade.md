# Stage: upgrade

The restructure is complete and recorded as such. This stage is separate from it: you propose hotspots worth improving, and the user decides where to invest. Upgrades do not reopen the restructure, and this stage can continue for as long as the user finds it useful.

Work continues in the restructure repository.

## Output

The main output is `restructure/UPGRADE-REPORT.md`, one entry per hotspot. Each entry grows as the hotspot moves through this stage: proposal, the user's choice, the tasks, and the verified result. Every time you write to the report, also give the user a short summary in the conversation so they do not need to open the file. Point to the file for details.

## 1. Propose hotspots

Find components whose quality is worth improving: speed, stability, resource use, or how easy they are for agents to work in. Base each proposal on what you can observe:

- findings from `supervise` that were outside the approved design;
- code patched again and again in the history;
- TODOs, issue notes and plans in the repository;
- benchmarks and tests you can run.

Write an entry for each hotspot in the report:

- the component and the quality to improve;
- the evidence, kept apart from what you expect but still need to verify;
- the options, with the current implementation as the baseline, and each option's benefits, costs and risks;
- your recommendation and why.

Summarise the hotspots and your recommendations for the user. The user chooses which to upgrade and which option to take. Record the choice in each entry.

## 2. Upgrade behind the agreed interface

Each upgrade replaces an implementation behind an interface agreed during consulting. Callers do not change.

- The interface's behaviour contract is the specification: error handling, ordering of results and side effects, not only names and types. In languages without interfaces, the agreed stand-in serves the same role.
- Before the upgrade, make sure tests cover that contract. The same tests must pass for the current implementation and for the new one.
- Measure the quality being improved for the current implementation first, so the improvement can be shown and not just claimed.

Write the upgrade as task files in the format of `stages/plan.md`, for the user's AI coding agents to carry out. List the task files in the hotspot's entry.

For these tasks, `Source` names the current implementation and its full commit ID in the restructure repository and points to the user's chosen upgrade option. `Scope` states the replacement work approved by that choice, including any new implementation or dependency, while keeping callers and the behaviour contract unchanged. The migration limit of light adaptation does not apply to this approved replacement. Structural departures follow the neutral review after execution in `stages/plan.md`; retain the task's agreed nonstructural stop-and-report limits.

In `Done when`, include the shared contract tests and the measurement commands, baseline and improvement criteria agreed with the user.

If a component chosen for upgrade has no agreed interface, propose one first, with its contract, and get the user's agreement before writing the tasks.

## 3. Verify before it goes into use

Review the result as in `stages/supervise.md`:

- the contract tests pass for the new implementation;
- business behaviour is unchanged;
- the measured improvement is real.

Review the implementation against the approved upgrade scope, rather than the migration rule of copying an original source with light adaptation.

Add the result to the hotspot's entry: what was gained against the baseline and against the expectation. Summarise it for the user. The user decides whether the new implementation goes into use.

## Write to the record

Keep `RECORD.md` short for this stage: which hotspots are open, chosen, in progress or done, with a pointer to `UPGRADE-REPORT.md`.

`Status` stays at `Stage: upgrade`, with `Current position` naming the upgrade in progress. When the user has no more upgrades in mind, record that the stage is paused. The user can come back to it, or call the skill later for `checkup`.
