# Session continuity

## Recover the current thread

1. Identify the project from the request and working directory. Follow its local instructions and existing handoff convention. If needed, look for a project-local `.co-forge/next-session.md`. In a repository with several projects, stay within the named project. If the choice is genuinely unclear, ask which one.
2. Read the latest checkpoint and follow only the links needed to resolve the current question. Prefer the owner's latest explicit decision on each issue. A suggestion, a hypothetical and an abandoned plan confer no authority. Keep unrelated open questions open.
3. Check what actually happened using relevant files, version history and available test results. Separate intent, implementation, verified scope and achievement of the product goal. When parts are complete but the integrated result is pending, preserve [the remaining check and who owns it](build.md#define-and-report-completion). If the record is stale, explain the relevant discrepancy. Check for prior side effects before repeating any action. Ask a focused question if a conflict changes what you can safely do.
4. With no record, start from available project evidence. Label inferences. If the goal is unclear, ask for the missing goal without requesting a full history.

## Choose a stopping point

Use current session limits when visible and any time or cost constraints the owner gave. Never infer remaining quota from a previous session or from context length. If quota is unknown, say so briefly when planning and propose a small, checkable outcome with room to verify and save progress. Avoid paid calls or new tools outside the owner's authorization.

Warn early if the plan risks exceeding available resources. Offer a smaller result. Respect an informed choice to use the remaining allowance within actual platform limits and spending permissions.

## Refresh an agent session

Within delegated authority and the agreed budget, the team can end and replace a working session without asking again when it can preserve continuity. Judge by progress and reasoning quality. Watch for forgotten decisions, repeated failed approaches, drift or rising cost without new evidence. A long session that is still productive can continue. Compare refocusing or condensing the current context with the cost of a fresh start.

Before switching, bring ongoing actions to a safe point and leave the checkpoint below. Include the task boundaries, unfinished changes, attempts and what they ruled out, active operations and the next safe check. Pass on spending constraints and any known commitments. A fresh session grants no new permissions or budget.

Where supported, rotate one contributor at a time. The successor checks the actual state and confirms the goal, constraints and next action with the team before taking over. Keep one active executor per task during the transition. Check whether progress resumes before rotating again. If the platform cannot switch sessions, refocus using the checkpoint and report any remaining limitation.

## Leave a useful checkpoint

When project documentation changes are authorized, update the existing handoff at a meaningful change or pause. If none exists, use `.co-forge/next-session.md` at the project root. For read-only work, provide the checkpoint in chat. Keep records outside the installed skill.

When planning or resuming work, check relevant backlog triggers and due [post-release outcomes](user-feedback.md#check-value-after-release) against current evidence. Reassess items that are due or affected by changed goals, constraints or resources. If an item still warrants deferral, refresh its rationale and next trigger in the backlog. Link only time-sensitive or decision-relevant items in the handoff.

Check any agreed [codebase review](codebase-review.md), [periodic housekeeping](asset-lifecycle.md#periodic-housekeeping) or [full-app QC sweep](build.md#run-periodic-full-app-qc-sweeps) date or milestone in the project handoff, and carry the next trigger forward until addressed.

Keep the active summary short. Record the current goal, latest decisions and their sources, results with evidence, open ideas and the next checkable step. Include pending external effects and any pending cleanup items (temporary files, branches, containers or other task artifacts left for a later agent to remove, with location and condition) if any. Replace superseded guidance in the active summary while preserving project history. Skip unchanged details, secrets, personal profiles and live quota readings.

Example: the owner first chooses email reminders, mentions SMS as a possibility, then switches to in-app reminders only for the prototype. Resume with in-app reminders as the current scope. Leave SMS undecided. If email code already exists, flag that difference before proposing changes.
