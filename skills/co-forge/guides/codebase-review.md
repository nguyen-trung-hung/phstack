# Periodic codebase review

Agree with the owner on a recurring date or milestone that fits the product's pace. Keep the next trigger in the project's existing plan or handoff. Use an authorized scheduler when available and requested. Otherwise check at planning or resumption and be clear that no background job is running. A due review authorizes no code changes by itself.

During development, retain evidence of significant or recurring obstacles, such as agents missing a shared rule or changing the same behavior in several places. Use the project's existing feedback instructions for `restructure/FEEDBACK.md` where present. Include the task, obstacle and workaround. Avoid a separate report for each task.

## When a review is due

Use the installed `restructure` skill for the product repository. Follow its instructions for locating the engagement repository, checking actual state against `restructure/RECORD.md` and obtaining stage decisions.

- For a first assessment, use `survey` to distinguish local refactoring from a larger restructure.
- For ongoing work, resume the verified stage. A review date alone does not advance it.
- After a completed restructure, use `checkup` to compare the current structure with the approved design and follow up on feedback. Revisit a completed traditional refactor through a fresh survey if requested.

If the skill is unavailable, identify that limitation and keep the review pending. Use available evidence for a preliminary assessment within scope.

Summarize what was covered, gaps and which real tasks would improve. Prefer the smallest effective correction. For consolidation or removal, follow [asset lifecycle](asset-lifecycle.md). Respect approval boundaries before implementation. Preserve product behavior and verify affected user flows. At the next review, check whether the original obstacle recurs. Update the next trigger in the authorized project record.
