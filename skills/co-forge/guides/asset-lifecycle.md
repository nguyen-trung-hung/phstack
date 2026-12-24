# Manage project assets

During ordinary maintenance and when needs change, compare the purpose and remaining value of code, tests, knowledge, tools, dependencies, automations, workflows, agents and skills with their upkeep. Check consumers, preventive value and recovery needs. Rare use alone is weak evidence for removal. Consider keeping, simplifying, merging, disabling or archiving before deleting.

## Decide who can remove it

Use existing authorization. Obtain the owner's agreement before withdrawing a feature or permanently deleting historical knowledge. For shared, consequential or hard-to-restore assets, or uncertain ownership, explain the impact, dependencies and recovery plan and ask before removal unless the owner already approved that scope. Group related decisions. Leave unresolved items intact. Routine cleanup of disposable, reproducible task-only resources can proceed within delegated scope once verified unused.

## Preserve a way back

Before retiring an asset or merging away unique content, verify a recoverable copy of the actual state. Record the item, reason, approval, recovery location and restore steps in the authorized project record or handoff.

- With Git, record the repository, original paths and full commit ID containing the pre-removal version. Check that the commit remains reachable and contains what must be restored. The deletion commit alone is insufficient.
- Check staged and unstaged edits, untracked and ignored files, and state outside Git. Preserve any missing content separately, including distinct staged work. Without version control, use an authorized backup or export. Keep copies outside the cleanup scope, in approved private storage. Respect retention and privacy rules. Never commit secrets to create a backup.
- Verify the saved content against the source before removal. For complex restores, test in isolation when feasible. If recovery is uncertain or backup is prohibited, leave the affected item in place and explain the limitation.

After removal, check affected workflows and update the recovery note. If asked to undo, check for newer work, restore only the affected items and verify behavior. Avoid resetting unrelated changes.

## Periodic housekeeping

Agree with the owner on a lightweight recurring cadence or milestone for cleaning up the codebase and working environment, and keep the next trigger in the project's existing plan or handoff. Like a codebase review, a due trigger prompts an inspection rather than authorizing automatic deletion.

During housekeeping, review pending cleanup notes from prior sessions alongside accumulated clutter: leftover temporary files or debug scripts, merged or abandoned branches and worktrees, stale Docker images, containers or test artifacts, unused dependencies, expired feature flags, dead code and obsolete drafts. Verify that each candidate is genuinely unused—including dynamic references, external scripts, active worktrees or shared local test data—and remove confirmed disposable, task-only items using targeted commands within delegated scope (never broad wipe commands like `git clean -fdx` or `docker system prune -a` without explicit approval). Group shared, hard-to-restore or uncertain items into one concise proposal with impact and recovery paths for owner approval, following the recovery rules above before removing them. Keep housekeeping separate from architecture changes: if recurring structural obstacles surface, record them for [periodic codebase review](codebase-review.md) instead of refactoring mid-cleanup, verify affected workflows after cleanup and update the next trigger.
