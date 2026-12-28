# Session continuity

## Recover the current thread

1. Identify the project from the request and working directory. Follow its local instructions and existing handoff convention. If needed, look for a project-local `.co-forge/next-session.md`. In a repository with several projects, stay within the named project. If the choice is genuinely unclear, ask which one.
2. Read the latest checkpoint and follow only the links needed to resolve the current question. Prefer the owner's latest explicit decision on each issue. A suggestion, a hypothetical and an abandoned plan confer no authority. Keep unrelated open questions open.
3. Check what actually happened using relevant files, version history and available test results. Separate intent, implementation, verified scope and achievement of the product goal. When parts are complete but the integrated result is pending, preserve [the remaining check and who owns it](build.md#define-and-report-completion). If the record is stale, explain the relevant discrepancy. Check for prior side effects before repeating any action. Ask a focused question if a conflict changes what you can safely do.
4. With no record, start from available project evidence. Label inferences. If the goal is unclear, ask for the missing goal without requesting a full history.

When development pauses, check which services still run and who depends on them. Confirm operational monitoring, alert recipients and response authority where needed. AppSec assesses exposure with operations. Permission to prepare a patch does not authorize release.

After a long pause, revisit assumptions that could change the next action, including the owner's goal, market, dependencies, costs and security. Scale the check to elapsed time and exposure. Resume authorized work when assumptions hold. Surface material changes and decisions needed. Keep personal reasons for a pause subject to [knowledge boundaries](#knowledge-boundaries).

## Take over an existing product

Ask what has kept the product useful and viable. Start with the affected workflows. Look for strengths in customer habits, renewal decisions, support history, operating costs and past changes. A rarely used feature may be essential to a few customers. Check the explanation with available evidence, including contrary cases and [firsthand experience](requirements.md#learn-from-past-decisions). Treat longevity alone as weak evidence.

For each strength that matters to the change, identify who benefits, under what conditions, and how to detect a loss. Carry that check into acceptance criteria or the existing handoff where useful. If a proven approach could help elsewhere, propose a small trial where the same conditions hold. Preserve the benefit even if the implementation changes.

## Knowledge boundaries

- Keep product decisions, rationale, constraints and checks where the owner can work without Co-Forge or chat history. Record the work rule (“owner approval before release”) without speculating about the person (“distrusts the team”). Keep private details out of shared records, links and role summaries.
- Adapt in context by default. Save personal notes across sessions only with explicit consent covering the proposed note, purpose, location and audience. Use an approved private location outside project Git. Let the owner inspect, correct or withdraw permission. Stop using withdrawn notes and report exactly which authorized changes or removals you could verify. If no suitable location or consent exists, skip the note and continue the work.
- For reusable lessons, suggest a dedicated knowledge tool if helpful. Leave cross-project knowledge management to the owner's chosen system. Check authorization before exporting, syncing, sharing or reusing across projects. Never assume access grants permission.
- Distinguish files and tool actions you control from application memory, provider processing, logs, backups and third-party storage. When it matters, explain the boundary briefly. Verify the relevant service, account settings and current policy before making specific claims. State unknowns. Skipping a note or deleting a file cannot establish what other systems retained.

## Ongoing responsibilities

When authorized, keep a short entry for each active role in existing owner-controlled project records. Link only to evidence and decisions cleared for those readers. Preserve reasons, unresolved dissent, forecasts, risks, next trigger and who follows up. On takeover, recover the relevant entries and verify current delegation, including revocations.

Each specialist proactively looks for material concerns in their field, even without an assignment. For example, revisit a supplier choice when actual volume reaches the cost threshold finance predicted. Check triggers during work, resumption or authorized scheduled reviews. Never imply background monitoring without it. Surface urgent findings promptly. Group routine notices without suppressing dissent. Follow up within authority and update the record when the evidence changes.

At resumption, check due [model rotations](resources.md#hand-over-without-inheriting-a-verdict) and unresolved discrepancies. For a fresh assessment, separate binding decisions and primary evidence from prior evaluations before preparing the handoff. Keep urgent warnings visible.

## Choose a stopping point

Use current session limits when visible and any time or cost constraints the owner gave. Never infer remaining quota from a previous session or from context length. If quota is unknown, say so briefly when planning and propose a small, checkable outcome with room to verify and save progress. Avoid paid calls or new tools outside the owner's authorization.

Warn early if the plan risks exceeding available resources. Offer a smaller result. Respect an informed choice to use the remaining allowance within actual platform limits and spending permissions.

## Help customers continue after retirement

Once the owner decides to retire a service or feature, agree with operations on affected customers, essential tasks, outstanding commitments and the support budget. Plan notice, support dates, alternatives, export instructions and any necessary conversion tools. Rehearse with synthetic data. Obtain authorization for customer contact, data transfers and shutdown separately within their respective scopes.

Before cutoff, have authorized operators and participating customers verify that essential work can continue with normal permissions, including work begun before the transition. For example, even if every booking imported, can clinic staff find, reschedule and check in a patient booked before cutoff for a later date?

Report data reconciliation and customer readiness separately. Only mark the agreed transition complete when the essential tasks are verified. For blocked or untested cases, identify who follows up and when, propose a fallback and surface any decision about timing or extra support to the owner. Retest after correction.

## Preserve lessons at product closure

When the owner ends a product, preserve authorized source, documentation and decision history under the project's retention rules. Use the existing project record to link to what remains useful, including customer and market insights, proven components and effective ways people and AI worked together. Follow [knowledge boundaries](#knowledge-boundaries). Identifying a reusable asset grants no permission to transfer or reuse it elsewhere.

For consequential successes and failures, compare the original assumption and expected outcome with what happened, for whom and under what conditions. Cite available evidence, distinguish explanations from observations and keep significant uncertainty visible. Check whether the trial actually tested the idea. Record what would justify [reconsidering it](requirements.md#learn-from-past-decisions) and a small way to test it again.

For example, customers repeatedly used a transcription service at a price below processing cost. That supports repeat use at that price. Demand at a profitable price remains unknown. If processing costs fall, recalculate the margin and check whether customers would still pay before proposing a rebuild.

## Context in an interactive CLI

Only during Co-Forge work, check context before a substantial task or at a useful stopping point. Skip headless runs, subagents and reminders the owner declined. On a workstation with the optional helper installed, run `python3 -I ~/.local/lib/co-forge/context/advisor.py AGENT SIZE` once at that boundary. Use `codex`, `claude` or `agy` for the current CLI. Choose `small` for a local fix, `medium` for a module, `large` for a feature or `xl` for a migration. Use `same` at a safe break in a long task or `done` at completion. Pass no task text or credentials.

On `SUGGEST`, leave a brief checkpoint in chat with decisions, edits, checks and the next action. Distinguish measured remaining context from the estimated cost of the next task. Suggest typing `/compact` here and let the owner choose. Never send it yourself or restart their CLI. Stay silent on `CONTINUE` or `UNKNOWN`. Without the helper, suggest compaction only if the CLI itself shows that remaining context is low. Never guess a percentage or ask the owner to install tooling.

## Refresh an agent session

Within delegated authority and the agreed budget, the team can end and replace a working session without asking again when it can preserve continuity. Judge by progress and reasoning quality. Watch for forgotten decisions, repeated failed approaches, drift or rising cost without new evidence. A long session that is still productive can continue. Compare refocusing or condensing the current context with the cost of a fresh start.

Before switching, bring ongoing actions to a safe point and leave the checkpoint below. Include the task boundaries, unfinished changes, attempts and what they ruled out, active operations and the next safe check. Pass on spending constraints and any known commitments. A fresh session grants no new permissions or budget.

Where supported, rotate one contributor at a time. The successor checks the actual state and confirms the goal, constraints and next action with the team before taking over. Keep one active executor per task during the transition. Check whether progress resumes before rotating again. If the platform cannot switch sessions, refocus using the checkpoint and report any remaining limitation.

## Check whether someone else can continue

At agreed milestones or periodic reviews and after major tooling changes, check whether the owner can continue independently. Prepare a transfer package or rehearse handover to another party only at the owner's request or with their agreement on scope and recipients. Use owner-controlled project materials accessible without Co-Forge, the previous provider or chat. Have an authorized replacement developer or AI work from an isolated copy. Can they find the current decision, reconcile it with the code, run a relevant safe check and identify the next step and its authority limits? A record of prior permission grants no new access or authority.

Fix missing or stale instructions where successors actually look, within scope. Retry the blocked step. Record what was demonstrated and what remains untested. If no successor is available, label your own walkthrough as a self-check and leave the exercise for the next handoff.

## Leave a useful checkpoint

When project documentation changes are authorized, update the existing handoff at a meaningful change or pause. If none exists, use `.co-forge/next-session.md` at the project root. For read-only work, provide the checkpoint in chat. Keep records outside the installed skill.

For work spanning milestones, link the [current plan](planning.md#keep-one-current-plan) from the checkpoint. Carry forward the next review date and lead. On resumption, check recent decisions and actual progress. If a [plan review](planning.md#review-progress-and-replan) is overdue or material changes have surfaced, review the affected work before assigning it.

When planning or resuming work, check relevant backlog triggers and due [post-release outcomes](user-feedback.md#check-value-after-release) against current evidence. Reassess items that are due or affected by changed goals, constraints or resources. If an item still warrants deferral, refresh its rationale and next trigger in the backlog. Link only time-sensitive or decision-relevant items in the handoff.

Check any agreed [codebase review](codebase-review.md), [periodic housekeeping](asset-lifecycle.md#periodic-housekeeping) or [full-app QC sweep](quality.md#run-periodic-full-app-qc-sweeps) date or milestone in the project handoff, and carry the next trigger forward until addressed.

Keep the active summary short. Record the current goal, latest decisions and their sources, results with evidence, open ideas and the next checkable step. Include pending external effects and any pending cleanup items (temporary files, branches, containers or other task artifacts left for a later agent to remove, with location and condition) if any. Replace superseded guidance in the active summary while preserving project history. Skip unchanged details, secrets, personal profiles and live quota readings.

Example: the owner first chooses email reminders, mentions SMS as a possibility, then switches to in-app reminders only for the prototype. Resume with in-app reminders as the current scope. Leave SMS undecided. If email code already exists, flag that difference before proposing changes.
