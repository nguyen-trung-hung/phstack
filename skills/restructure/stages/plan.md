# Stage: plan

Turn the approved design into an execution plan. Other AI coding agents will carry it out, one task per session, without this skill and without memory of the consulting. The plan is how the restructure stays on course, so do not leave the ordering or the scope of tasks for executing agents to decide.

Execution happens in the restructure repository. The original repository at the recorded source baseline is the source of the code worth keeping and the reference for business behaviour.

## Nothing comes over by default

Do not copy the original code across wholesale. That brings the duplicates, leftovers and weaker implementations along, and agents then learn from them.

The restructure repository starts from the structure of the approved design. Each task identifies the code to bring over or the new implementation the design calls for:

- **Bring the best implementation.** The source is the implementation chosen as the shared model during consulting. Weaker variants stay behind. Their legitimate needs, recorded in the shared definition's usage list, are folded into the model.
- **Bring nothing the platform now provides.** Code replaced by a platform feature or library is not brought over.
- **Adapt only lightly.** A piece brought over may be renamed to the agreed names from the glossary, fitted to its layer's interface and contracts, and freed from dependencies on things that are not coming. If it needs a substantial implementation rewrite beyond that, the task stops and reports it: either this was not the best source, or the design needs another look. That goes back to the user; the executing agent does not rewrite it. A structural departure alone follows the review workflow below and does not stop the task.
- **Implement a new component when the approved design calls for it.** For example, a new fare-rule reader may preserve pricing behaviour previously spread across several routes. Cite the design decision authorising the reader and the original pricing files that supply the expected results for its tests.

## What the plan contains

Write `restructure/PLAN.md` for the milestones and the business coverage table, and one file per task under `restructure/tasks/`, so the user can hand a single task file to an agent.

### Milestones

Order milestones by what makes execution safe, not by the order of the consulting layers.

- **Lay out the structure first.** The first milestone sets up the layers, folders and interfaces of the approved design, with nothing inside yet but what they need to build. Set up `REVIEW-STANDARDS.md` and `restructure/FEEDBACK.md` in this milestone so its structural review has the instructions and a place to record findings. It builds the folder tree from the folder map in the record. Every folder gets its entry note from the start, even while empty, and the note has a fixed line naming the unit of growth of what the folder holds, at whatever level the design chose, with its model. For example `Grows: one subfolder per route; model routes/hanoi-vientiane/`, `Grows: one file per room type, implementing RoomType; model room-types/meeting-room.ts`, or `Grows: no`. The entry notes are the folder map in the new repository; there is no separate map file, so a folder's role is written in one place, where an agent reads it as it enters.
- **Build the self-check loop early.** Agents must be able to check behaviour against the recorded source baseline: builds, tests, and checks that pin down its behaviour where tests are missing. The loop also reports structural departures with the zone and folder checks described below. These reports do not stop task execution and are kept separate from build and behaviour-test results. Every later milestone depends on this loop.
- **Reach a minimal working path.** Bring over the smallest set that lets the product run one main flow end to end, for example start, reach the lobby and play one round.
- **Add business functions milestone by milestone.** Each milestone brings over a group of business functions and checks each one against the original repository. State for each milestone which functions it brings and how they are checked.
- **Bring the most-copied patterns first.** Agents copy the nearest code. Put first the parts other code will be modelled on, so later agents copy the right way. Milestone acceptance comes at its end, so a model that is wrong could be copied by tasks after it in the same milestone. Give the tasks that lay down a model their own small milestone, or place them last in the milestone before, so that `supervise` reviews the model before any task copies it. A task that lays down a model gives it the shape the design chose for growth, at file level and inside files, such as one fare rule per region. Name that reshaping in the task's `Scope` as approved work; light adaptation still applies to the rest.
- **Use the designed tree.** Plan tasks to put code into existing folders or subfolders allowed by the parent's `Grows` line, such as `routes/hanoi-phnompenh/` for the task that brings that route. If code fits no folder, the agent finishes the work, documents the new folder and explains the departure for structural review.

For each milestone, list its tasks, which tasks can run in parallel, and which must wait for others.

### Structural check reports

The zone check compares the task's changed paths with its declared scope and identifies changed boundary files. Record a comparison commit when work starts in the restructure repository; include committed, staged and unstaged changes and new untracked project files. This comparison commit is distinct from the original repository's source baseline. Run this check against each task’s own diff, including its changes to shared files such as the glossary.

Declare the code paths, tests and shared documentation needed by the task, including glossary and feedback updates. A scope may contain several paths. Keep the declaration used at task start so the report still shows departures after execution.

The folder check reports folders outside the approved tree, its permitted `Grows` expansions or recorded user-approved additions. It also reports missing entry notes where required. Adding an entry note alone does not make a folder approved. Check project folders, excluding Git internals, dependency installations and generated build output.

Both checks preserve their findings for review; structural findings alone do not fail the task's self-check command. The agent explains each departure and finishes its work. The neutral review below determines the outcome.

### Business coverage table

Start with one row per business function from `survey`. Cross-check the rows against the capabilities to preserve in every approved layer design from `consult`. When a capability adds a case to an existing function, record the case and its expected result in that row. Add a row when the design identifies a distinct business function.

For example, the row for buying an item with gold covers both a successful purchase that deducts the price and a purchase that fails after the deduction and restores the original balance. Assign each function to a milestone and include its cases in the relevant tasks’ `Done when` checks.

Include agreed customer behaviours and operational requirements in the affected rows or a cross-cutting row. With `product-ops`, specify baseline conditions, safe fixtures, expected results and evidence needed for acceptance. Carry them into task checks. For example, an existing customer must still find past purchases after conversion, and support must still be able to trace a failed one. Distinguish approved changes from regressions.

### Tasks

Size each task so one agent can finish it in one session. Make each task file self-contained: an agent reading only that file, and the record sections it points to, can do the work without reading the whole repository.

Each task file has:

- **Goal:** what this brings over or changes, and why, in one or two sentences.
- **Work in:** the path to the restructure repository. State that the original repository is read-only.
- **Source:** the repository, full commit ID and files supplying the implementation to copy or the behaviour to preserve. For an approved new implementation, also cite the design decision in the record. Use the recorded original baseline for migration unless the team has chosen a newer source as described in `SKILL.md`. Later stages name the current implementation revision and the approved change.
- **Not brought:** the variants left behind or removals approved by the user, and where their legitimate needs are covered. Write "none" when there are none.
- **Read first:** the record sections and files in the restructure repository the agent needs.
- **Scope:** the expected code, test and documentation paths, boundary files, and the comparison commit recorded when work starts; then the intended changes and routine decisions the agent can make itself. Structural departures are reported for review after execution. Identify any approved new implementation explicitly. Apply light adaptation to the portions brought over from the original. For tasks from later stages, use that stage's approved scope.
- **Preserve:** business behaviour and contracts that must not change.
- **Structural review:** state directly that structural departures do not stop execution. Run the checks, preserve their findings and explain each departure: why it was needed, alternatives considered within the design and checks run. Point to `REVIEW-STANDARDS.md` for the neutral review after completion. Completing the task does not approve departures.
- **Stop and report:** state the nonstructural limits agreed with the user. Stop affected migration work if it requires new implementation beyond the approved scope, a substantial rewrite of code selected to copy, a change of source or business behaviour, an unapproved removal, or a guess about a missing business rule. For those blockers, report the evidence, changes made and checks run, and wait for a revised task. Do not use this field to reintroduce a stop for structural departures alone; other matters remain between the user and the executing agent.
- **Done when:** the commands to run and the results expected. The agent must be able to check this itself. Ask the agent also to list, in the message of its final commit, the decisions it made itself because the task did not say: a few lines, not a report. They show `supervise` where a task was thin.
- **Order:** list dependencies and parallel tasks. For parallel work, specify a separate worktree of the restructure repository per task or an equivalent way to isolate each task’s diff. Schedule the tasks sequentially if their diffs cannot be separated.

Example:

```markdown
# M3-T2: Bring the gold balance into PlayerWallet

Goal: PlayerWallet becomes the single owner of the gold balance, so every screen shows the same amount.

Work in: the restructure repository at <restructure-repo-path>. The original repository is read-only.

Source: original repo at <full-baseline-commit>, src/profile/GoldStore.ts (chosen model, RECORD.md layer "data model", decision 4)

Not brought: the gold fields in ShopScreen and RewardPopup. Both now read from PlayerWallet; their refund-on-failure need is covered by spend() returning false.

Read first:
- RECORD.md, layer "data model", decision 4
- src/player/PlayerWallet.interface.ts (laid out in M1)

Scope:
- Zone: src/player/ and tests/player/; shared documentation: GLOSSARY.md and restructure/FEEDBACK.md.
- Record the restructure repository comparison commit before starting work.
- PlayerWallet.interface.ts is a boundary; report any change to it for structural review.
- Rename GoldStore to PlayerWallet.
- Implement balance, spend() and grant() as defined in the interface.
- Drop the dependency on the old LegacyEventBus; it is not coming over.

Preserve:
- Spending more than the balance is refused with the same message as the original.

Structural review:
- Finish the task even if it departs from the structural scope. Preserve check findings and explain why each departure was needed, alternatives considered and checks run.
- Hand the result to a neutral reviewer following REVIEW-STANDARDS.md; completion does not approve departures.

Stop and report:
- Stop the affected work for a substantial rewrite beyond light adaptation, a different source, a business behaviour change, an unapproved removal or a guess about a missing business rule. Structural departures alone follow the review above.
- Report the blocker and evidence, changes already made and checks run. Wait for a revised task before continuing.

Done when:
- `npm test -- wallet` passes, including the checks written against the source revision above in M2.
- Zone and folder reports are saved, with explanations for any structural departures.
- The final commit message lists the decisions you made that this task did not specify.

Order: after M2. Run alongside M3-T3 in separate worktrees of the restructure repository, or run the two tasks sequentially in a shared working tree.
```

### Keeping the new structure in place

Include tasks that help later agents keep to the new structure:

- decisions and their reasons placed next to the code they concern. Where the user approved relaxing a principle, the note says plainly that this place is an exception, not a pattern to copy: which principle is relaxed, why, when to revisit it, and the record section that holds the full tradeoff. An agent working nearby reads that tradeoff to see whether its own case shares the reason. Start every such note with the same searchable word, chosen to fit the team's comment style, and write the word in the record so `checkup` can find every exception;
- for each kind of work, the one place that shows the right way to copy;
- short notes at the entry of each folder, saying what it does, what it does not do, where to add new work and new cases, which zone it belongs to and which files are its boundary, and its `Grows` line;
- behaviour and contract tests in the self-check loop, including the checks against the original's behaviour. Beyond the zone and folder checks, which are built from the start, guards against particular shortcuts are proposed in `checkup`, when repeated departures from the approved way provide evidence for them;
- `restructure/FEEDBACK.md` for obstacles found while working in the new codebase. `checkup` reads this file;
- a short section "Working in this codebase" in the repository's agent instructions file (for example `AGENTS.md` or `CLAUDE.md`), described below;
- `REVIEW-STANDARDS.md` for the neutral agent that reviews structural departures after execution, described below. It also serves the team's daily review agent where there is one.

#### Review standards

Give the neutral structural reviewer `REVIEW-STANDARDS.md` at the repository root. The design principles are written out in it, because nothing else in the new codebase states them. The approved design of each part is not copied: the file says where to read it, so each rule stays in one place.

Put this workflow in the file before the standards:

1. After the executing agent finishes, a neutral agent reads the task, approved design, diff and check results and forms its own assessment before reading the executing agent's explanations. Use a fresh reviewer that did not implement the change or author its design; provide the written artifacts rather than the conversation. If no such agent is available in the environment, give the user the review materials for a separate agent and keep the review pending.
2. Review each structural departure on its merits. The implementation, task scope or design may be at fault; a departure is not automatically a defect.
3. If the agent ignored a reasonable way already provided by the design, fix the change. If the task omitted needed paths, correct the task scope. If a rule is too narrow or the design inconvenient, record the case and proposed adjustment in `restructure/FEEDBACK.md` for discussion with the user.
4. Record the disposition of each departure. Verify required fixes; design changes go to the user for a decision. Finishing the task or recording feedback does not itself accept a departure. This workflow concerns structural constraints only; other matters remain between the user and the executing agent.

For a change under review, the agent checks it against three groups of standards.

**Design principles.** These come from this skill and apply everywhere:

1. **Clear responsibilities:** the change puts nothing into a component that lies outside its responsibility. The entry note's "what it does not do" is the reference.
2. **Independent peers:** dependencies fit the responsibilities and relationships in the approved design, without unnecessary coupling. Coordination sits in the nearest component that uses them and owns their shared work.
3. **Respected layers:** no call skips a layer, except where the exception word marks it and points to a record section that covers this place.
4. **One owner for each piece of data:** each datum has one authoritative source. Copies such as caches, snapshots and display data have a clear role and update policy.
5. **One shared definition for work of the same nature:** the change does not define again what the codebase already has. Search by behaviour, not only by name.

**The approved design of this codebase.** Read it in the entry notes and the record sections they point to:

6. **Right place, right model:** for every zone the change touches, the change adds work where the entry note says and follows the model it names. A new case follows the unit of growth named by `Grows`. Completing or correcting an existing responsibility may change its owning unit; check whether it takes on another responsibility, not simply whether a branch, field or method was added.
7. **Conventions:** the change follows the conventions agreed for the component, such as how it handles errors or names things.
8. **Contracts:** a change inside a component keeps the behaviour its contract promises, not only the names and types.
9. **Names:** new names match the glossary, and no word takes a second meaning.

**Keeping the codebase a good teacher for the next agent:**

10. **Notes still true:** after the change, the entry notes and the decisions next to the code still hold. A change that makes a new decision records it next to the code.
11. **Tests for new behaviour:** new business behaviour has a behaviour test in the self-check loop.
12. **Nothing wrong to copy:** new code becomes the nearest code for later agents, so the change leaves behind no old pattern or shortcut that others would copy.

Also apply the notes that `checkup` has added for what needs judgement.

Review like a manager reminding a new colleague, not like a judge. Each remark names the standard and points to where the right way is. Where a departure might be better than the design, raise it as a question, not a defect. Record reviewed departures in a separate section of `restructure/FEEDBACK.md`: the task, departure, assessed cause and disposition, with links to any fixes or proposed adjustments. Distinguish implementation errors from shortcomings in the task, rules or design.

Tell the user how to hand the completed work and this file to a neutral review agent. Keep the standards themselves out of the working agent's instructions; include only the review handoff pointer below.

#### Working in this codebase

Agents of the team will work in the new codebase long after the engagement, each starting without memory. Give them one short path through it in the agent instructions file. Keep the section thin: it points to other files and does not copy their rules, so each rule stays in one place.

Let the working agent put its effort into the business logic. Finding the zone and starting from its model belong to doing the work, because they are the shortest way to logic that fits. Conformance to the structure belongs to review afterwards, like a new colleague who finishes the job first and is then told what to watch. The agent has no next time, so required implementation fixes belong in the same change. Review records departures and their causes in `FEEDBACK.md`, where `checkup` follows up on improvements for later agents.

- **Focus:** get the business logic right; structure rules are checked in review.
- **Zones:** one line per zone, with its path and boundary files. The zone's entry note says the rest.
- **Glossary:** read `GLOSSARY.md` to learn what the team's words mean, and add a term when its meaning is settled with the person the agent works with.
- **Find the way:** find the zone for the work, read its entry note, and start from the model it names. A new case follows the `Grows` line; completing or correcting an existing responsibility may change its owning unit.
- **Check:** how to declare the zone, and the command that runs the self-check loop. Save the zone and folder reports and finish the task. Explain each departure, alternatives considered and checks run for the neutral reviewer. Give new folders entry notes with `Grows` lines; the notes do not themselves approve the folders.
- **Review:** hand the completed work to a neutral agent using `REVIEW-STANDARDS.md`, and address its findings in the same change.
- **Feedback:** when stuck, or when the right way was worked around, add an entry to `restructure/FEEDBACK.md`: the task being done, where it got stuck, how it was worked around.

For example:

```markdown
## Working in this codebase

Focus on getting the business logic right. Rules about structure are
checked in review afterwards; you do not need to carry them.

Zones (each folder's entry note says what it does and where new work goes):
- `exam-rules/`: grading rules; boundary `exam-rules/ExamRules.interface.ts`
- ...

1. Read `GLOSSARY.md` to learn what the team's words mean. Add a term when
   you settle its meaning with the person you work with.
2. Find the zone for your work, read its entry note, and start from the
   model it names. It is the shortest way to logic that fits. A new case
   follows `Grows`; fixes to an existing responsibility may change its unit.
3. Declare your zone: `<command>`. Run the self-check loop: `<command>`.
   Save the structural reports and finish the task. Explain each departure,
   alternatives considered and checks run. Give new folders entry notes
   with `Grows` lines; notes do not themselves approve new folders.
4. Hand completed work to a neutral reviewer using REVIEW-STANDARDS.md
   and address the findings in this change.
5. Stuck, or found a workaround? Add an entry to `restructure/FEEDBACK.md`:
   the task, where you got stuck, how you worked around it.
```

## Removals

Leaving something behind is a removal from the product. Only what the user has approved stays behind. List it in the `Not brought` field of the task concerned.

## Present the plan

Present the plan and the business coverage table to the user. Recommend executing it milestone by milestone with AI coding agents, and point out which tasks can be given to agents in parallel.

The user may ask for changes. If a change would contradict the approved design, say so and bring the design decision back to the user. Do not change the design inside the plan.

## Done when

The user approves the plan. Ask the user to move to `supervise`, then set `Status` to `Stage: supervise`, with `Current position: milestone 1 of N`.
