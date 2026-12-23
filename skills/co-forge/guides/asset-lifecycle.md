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
