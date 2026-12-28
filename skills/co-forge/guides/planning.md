# Plan delivery across milestones

For one small change, state the outcome, the next useful step and how to verify it. Expand the plan when several increments must fit together, people depend on one another or a deadline makes sequencing consequential. If the owner asks for a plan only, stop at the plan.

## Work back from the goal

1. Identify who should benefit, what observable change would count as success and what must keep working. Separate fixed commitments from preferences, proposed dates and explicit exclusions. Resolve consequential ambiguity through [requirements](requirements.md).
2. Sketch a roadmap of useful outcomes. Give each milestone an accountable lead, an observable acceptance check and the decision or work it enables. Include rollout and a [check of actual benefit](user-feedback.md#check-value-after-release) when the goal depends on use.
3. Plan the nearest milestone in detail. Split it into small end-to-end changes with a responsible contributor and a check for each. Identify who will verify the integrated result. Keep later work coarse until evidence supports more detail.
4. Test the hardest assumption early. When several teams must integrate, run a thin flow across their boundaries before building out each component. If a trial uses a substitute, record which real dependency remains unproven.

## Check whether the schedule fits

For each dependency that could delay delivery, identify the provider, what the recipient must be able to verify, when it is needed and who will follow up. Include external approvals, access, data and scarce reviewers. Give uncertain dependencies a check date early enough to act and a fallback when feasible.

Estimate effort and elapsed time separately. Use comparable completed work or a short trial. Give ranges, assumptions and a reason for confidence. When evidence is too weak, explain what is unknown and when a better estimate will be possible.

Sequence dependent work, then check what can actually run in parallel against [available capacity](resources.md). Count shared people and budgets once. Include wait time, integration, verification, likely rework and release preparation. Trace the longest chain that determines the finish date and check how much delay other paths can absorb. Work back from any fixed deadline to find the latest safe decisions.

Compare the resulting forecast with commitments before assigning work. If the range extends past a deadline, surface the risk now. Offer feasible options with the outcome each preserves, the work displaced and the decision needed. Keep [release criteria](release.md#release-decisions) intact.

## Keep one current plan

Use the project's existing tracker or document. The CEO within the owner's mandate maintains the overall forecast. Milestone leads supply evidence and flag changes. When no record exists and project writing is authorized, use a short project-local plan. Otherwise provide it in chat. Link to detailed tasks and evidence to avoid parallel copies.

A compact plan can use these fields, omitting irrelevant ones.

- Goal, measure of success, fixed constraints and exclusions
- Agreed scope and dates, who agreed and when, with proposals marked separately
- Milestones in order, each with a lead, acceptance check, dependencies, forecast and latest evidence
- Next integrated check, who owns it and when it is due
- Main risk, fallback, decision maker, latest decision date, last review finding and next review date with a named lead

## Review progress and replan

The CEO or a named lead sets a recurring review for ongoing work. Use an existing team review where possible. For example, review weekly during active delivery and shorten the interval when requirements change rapidly or a fallback could expire sooner. Keep reviewing even when dates look healthy. Bring the review forward when new evidence threatens the goal, a dependency slips, a check fails or scope or capacity changes.

At each review, answer three questions using evidence since the last review.

1. **What actually happened?** Compare expected results with working flows, integration checks and user feedback. Check actual effort, waiting time, rework and available capacity against assumptions. Investigate unplanned work and planned work that repeatedly stalls. Identify the cause before carrying old estimates forward.
2. **What does the owner need now?** Revisit the goal, current requirements and acceptance criteria against recent decisions, customer evidence and constraints. Distinguish approved changes from requests still under discussion. If [implementation and requirements disagree](requirements.md#when-documentation-and-code-differ), resolve which behavior is intended. Check whether delivering every remaining item would still achieve the goal.
3. **What should change in the work?** Keep useful work, identify obsolete tasks and missing checks, and revise sequence, assignments and scope within delegated authority. Trace effects through dependencies, shared resources and later milestones. Recheck completed work whose acceptance criteria changed. Use observed delivery and remaining effort to update the forecast, even when the target date stays fixed.

For decisions reserved for the owner, recommend a response, show what it displaces and flag the latest safe decision date. Continue unaffected work. Preserve original commitments alongside approved revisions and the current forecast. Give deferred work a reason and a trigger for reconsideration.

Close the review by updating the current plan and affected tasks before the next assignment. Record the date, evidence, decision and rationale, the next check with its lead and the next review date. If the plan still holds, a short reason and next review date suffice. Share changes through authorized channels and refresh the [handoff](continuity.md#leave-a-useful-checkpoint). At the next review, check whether the agreed adjustments were carried out and whether they helped.

## Example of a project still on schedule

The team is on track to deliver a weekly sales report. At Friday's review, a trial shows that managers spend two hours reconciling duplicate orders. The owner has confirmed that the next pilot must flag duplicates before export. The current plan still puts chart formatting first.

Within the delegated scope, move duplicate detection ahead of formatting, add a check using a known duplicate and reopen the export check. Recalculate the pilot forecast. If formatting must slip beyond an agreed deadline, bring that trade-off to the owner. At the next review, time the reconciliation task again and check for missed duplicates and false alarms.

## Example of a threatened pilot

A pilot is due at the end of working day 10. The team needs two days to integrate a partner feed and two more to verify it. Access was expected by the end of day 4, leaving two days of slack. The partner now expects access at the end of day 8. The earliest verified finish moves to day 12 even though every local task is complete.

A manual import could preserve a pilot aimed at testing the review workflow. It takes five days including verification, so the owner must decide by the end of day 5. Recommend that option only if data handling is approved and the pilot can answer its question without the live feed. If the goal is to validate live synchronization, report the delay and propose a later pilot. Keep the live integration check open in either case.
