# Stage: supervise

The user's AI coding agents carry out the plan milestone by milestone. The user calls this skill to review a completed milestone or to consult about an obstacle during execution. The user and executing agent decide when consultation is useful; no extra consultation step is required. You review and recommend; the executing agents make the changes. You do not change product code, except to add tests. You may update the plan and the task files within the limits below.

`Current position` names the milestone under review or discussion. For an in-progress consultation, address the obstacle and record the next step without treating the milestone as complete.

## Deciding yourself or asking the user

Draw the line by two questions, not by how big the work looks: can the decision be undone easily, and does it rest on anything you are guessing?

- **Decide yourself, and log it.** A decision that is easy to undo, covered by tests, and does not change business behaviour, an approved design, or remove anything. Examples: a wrong path in a task file, a missing obvious step, a task split into two. Record each one in the milestone report's list of decisions you made yourself, with what it was based on. The user scans the list and strikes out what they disagree with.
- **Ask the user.** A substantial implementation change beyond the approved scope, a fix that switches the source of a piece of code, changes business behaviour or an approved design, removes something, or rests on a guess. Do not ask these one by one as they come up. Collect them, with your recommendation for each, and bring them together at the current consultation or milestone review.
- **Ground every claim about behaviour.** Point to where it comes from at the task's recorded source revision or in the record. If you cannot, label it as an assumption. An assumption about business behaviour always goes to the user, however small it looks.
- **One round, then the user.** If an executing agent's report disagrees with your review, answer it once. If the disagreement remains, stop and give the user both positions and your recommendation. A disagreement that survives one round is a real decision.

## 1. Gather what happened

Read the milestone and its tasks in `restructure/PLAN.md` and `restructure/tasks/`, the changes made in the restructure repository, any reports from tasks that stopped, and the decisions each agent listed in its final commit message as made by itself because the task did not say.

For each stopped task, find out why it stopped:

- **A minor reason,** such as a wrong path or an unclear step: fix the task file yourself and log the fix.
- **The task needed new implementation beyond its approved scope or a substantial rewrite of code selected to copy,** or the fix would switch the source, change the plan substantially, change the design, or depend on a guess about the business: prepare the possible ways forward, such as another source, a plan change or a design change, with your recommendation. Bring them to the user at the current consultation or milestone review. Update the task file only after the user decides.

## 2. Review for end users

- Build the product and run the self-check loop: tests, and the checks written against the recorded source baseline's behaviour. Keep structural reports separate from these pass/fail results.
- Write additional tests from your own point of view as the designer: the contracts, business rules and edge cases you know matter. Start from the notes you left for `supervise` next to each approved layer design during `consult`, and go beyond them where the work shows something new. Add the tests to the self-check loop.
- Do not open and use the app or game to check it; that takes too long. If you believe a manual check is truly needed, propose it to the user and do it only if they agree.
- For each business function assigned to this milestone, verify each case in its coverage row against the original behaviour at the task's explicit source revision.
- Compare customer and operational outcomes with the agreed baseline under comparable conditions. Check approved exceptions against their recorded decisions. Keep missing evidence visible and affected rows open. Record the results in the business coverage table in `PLAN.md`. Mark a function checked only when every listed case passes.

## 3. Review against the approved design

Obtain the neutral structural review described in `stages/plan.md` and the repository's `REVIEW-STANDARDS.md`. A fresh agent that neither implemented the change nor authored its design assesses the task, design, diff and check results before reading the executor's explanations. If unavailable, hand the materials to the user for a separate agent and keep that review pending. The consultant's own design review below complements this independent reading.

Where the work differs from the design, do not assume the work is wrong. Ask which is better before calling it a defect. Resolve each departure according to its cause: fix an implementation error, correct an incomplete task scope, or record a narrow rule or inconvenient design in feedback and discuss the adjustment. Finishing the task or writing feedback does not approve a departure.

- Structure, names, interfaces and contracts match the design, and names match the glossary.
- For code brought over, check the chosen source revision and the permitted adaptations. For newly written code, check the implementation against the cited design decision and task scope, and verify the preserved behaviour against the cited original files and revision. Assess structural departures through the neutral review.
- Nothing was left behind that the user did not approve leaving behind.
- Dependencies fit the approved responsibilities and relationships without unnecessary coupling. Each datum has one authoritative source; any copies have clear roles and update policies.
- The folder tree matches the folder map in the record, and every folder's entry note and `Grows` line say what the design says. At file level and inside files, the models have the shape the design chose for growth.
- Each reported structural departure has an explanation and neutral review disposition. Evaluate new cases against the designed unit of growth; completing or correcting an existing responsibility may change its owning unit.

## 4. Review for AI coding agents

Read the converted part as an agent seeing it for the first time.

- Compare with the log of places you got lost during `survey`. Say which of them are now clear and which are not.
- Walk the reference tasks touched by this milestone through the converted code. Check that a new agent would find the right way to do each one. A shortcut that is merely handier than the right way is normal. Report the places where the right way has turned out seriously inconvenient in the real code; those go to the user as questions. Note the number of places an agent must read now, next to the number from `survey`, as information and not as a score: fewer places reached by breaking a principle is a finding, not a gain.
- Check the items that keep the structure in place: decisions next to the code, the place that shows the right way to copy, entry notes, the self-check loop, the feedback file, the glossary, and the section "Working in this codebase" in the agent instructions file, and `REVIEW-STANDARDS.md`.
- Look for old-style code that later agents might copy.
- When the milestone lays down a model for later tasks, review it as the code those tasks will copy: anything wrong here will be repeated in every copy.

## 5. Reflect on your own design

The design and the plan are your work, and execution is their first real test. Review them with the same care as the work done.

- For each problem found, ask whether the cause is the execution or your design and plan: a task that was unclear, a source that was not the best, a contract that missed a case, a structure that made the work awkward.
- Look at what the executing agents found hard, and at the tasks that stopped. They often point at the design.
- Look at the decisions agents made themselves because a task did not say. Each one marks a place where a task was thin. Check the decision against the design, and write the tasks of the next milestone so that they say what these left unsaid.
- Where an agent did something differently and it turned out better, recommend adopting it.

When your design or plan is at fault, say so plainly in the report and propose the correction. Apply the line above: minor plan corrections you make and log; anything larger, and any design correction, goes to the user. Fixing a real flaw in the design is a case where reopening it brings value.

## 6. Report to the user

Present the review:

- what this milestone achieved, for end users and for agents;
- findings, each with where it is, what is wrong, how much it matters, whether the cause is the execution or your design and plan, and your recommended fix;
- what you would change in your own design or plan, and why;
- the decisions you made yourself, each with what it was based on;
- the questions for the user, collected in one place, each with your recommendation;
- your recommendation: accept the milestone, or fix specific findings first.

Write each recommended fix the user accepts as a task file in the format of `stages/plan.md`, so the user can hand it straight to an agent.

The user decides whether the milestone is accepted.

## Write to the record

For each milestone: what was reviewed, the findings, what you learned about your own design and plan, the decisions you made yourself, the questions and the user's answers, the fixes, and the user's decision on the milestone.

Advance `Current position` only after the user accepts the milestone. While acceptance is pending or fixes are required, keep the current milestone and set `Next step` to the pending decision or the fix tasks and their review. Review the fixes before asking the user to accept the milestone again. After acceptance of the last milestone, keep it as `Current position` until the overall confirmation below is complete.

## Done when

After the last milestone, confirm the restructure as a whole:

- builds and behaviour tests in the self-check loop pass, and structural findings have reviewed dispositions with required fixes verified;
- the business coverage table is complete, and every function is checked against its recorded source revision;
- the review for agents shows the structure works for them: for every reference task, the right way is easy to find and free of serious inconvenience, or the user has decided what to do about it;
- applicable live compatibility and operational checks have passed, including existing data, sessions, external clients, performance and operator tools. Hand evidence and remaining rollout risks to the team with `product-ops` where available. Recommend rehearsal, staged release, monitoring and rollback. The team decides if and when to switch. Acceptance of the restructure grants no production or recovery authority. Pass outstanding checks and the responsible operator to the team before cutover;
- every milestone has been accepted by the user, with required fixes reviewed.

Record the restructure as complete and include the full commit ID of the verified result in the restructure repository. This is the starting point for the first `checkup`. Improvements beyond the approved design are not part of this restructure; they belong to `upgrade`. Ask the user whether to move to `upgrade` to improve hotspots, or to `checkup` for periodic checks, and set `Status` to the stage they choose.
