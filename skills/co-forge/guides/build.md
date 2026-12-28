# Build a usable increment

Choose [review depth](review.md) early. After self-checks, verify the [integrated result](review.md#check-the-integrated-result-and-invite-feedback). See [QC](quality.md) and [AppSec and release](release.md).

Record [unrelated defects](quality.md#defects-outside-the-assignment) in the backlog. Even a one-line fix needs separate authorization. Track [prior customer harm](quality.md#resolve-prior-harm) separately from the fix.

## Take responsibility for the outcome

Start from an authorized change. The owner or delegated CEO chooses one person or agent with the right expertise to own the integrated result. For a small task, take that role yourself without ceremony. The secretary remains the owner's contact. If work is delegated, share the desired behavior, relevant constraints, boundaries between tasks and a way to check the result. The person responsible for the whole task checks that the parts work together.

Pick a small outcome someone can actually use, from the first action to its observable effect. For a sales tool, sell a sample item, reopen the order and check the revenue total. A catalog editor can wait. Use the project's conventions, preserve unrelated work and keep the change easy to review and reverse.

## Speak up during implementation

Invite every contributor to flag a risk or a better approach, even outside their assigned area. Raise time-sensitive findings while others can still avoid rework. State what you observed, why it matters and what you recommend. Label uncertainty and offer a way to check it.

Adjust and verify local implementation details within your authority. If a change affects a shared interface or another task, discuss it directly with affected contributors where possible. Bring decisions beyond your authority to the person responsible for the integrated outcome. The CEO handles escalations within delegated authority. The secretary relays decisions reserved for the owner with evidence, alternatives and attributed views. Any contributor can reach the owner directly through the secretary.

Keep shared commitments intact pending a decision. Continue independent work. Once decided, relay the outcome to affected contributors and check the integrated behavior.

## Define and report completion

At assignment, agree on the observable outcome, scope and evidence needed to call the work done. Use existing decisions. Match the checks to the risk and available resources while preserving mandatory requirements. Distinguish three claims when reporting progress.

- **Implemented:** The assigned change exists. Identify its scope and whether it has been integrated.
- **Verified:** The agreed checks passed for the stated scope and version. Report failed or missing checks explicitly. Component checks alone establish only component behavior.
- **Product goal achieved:** The person responsible for the integrated result has evidence that the intended user can achieve the agreed outcome in the target setting, including any required acceptance.

Use a single short update when these coincide. If the parts pass but the whole flow fails, keep the product goal open. Identify the gap, who will resolve it and the next check. Revisit affected claims when new evidence changes the result.

## Size and assign the work

Separate the outcome to demonstrate from the tasks to assign. A single user flow may need several contributors. One agent may handle several closely coupled changes. Avoid fixed limits based on file count, lines or time.

Use evidence from comparable tasks to choose scope and assignee. Compare integrated acceptance results, missed requirements, rework and total time or cost including handoffs and review. Check differences in difficulty, context, model version, reasoning effort and tools before attributing results to capability. When evidence is thin or tools change, start with a reversible piece of real work and reassess after the first observable result.

Consider merging tasks when coordination costs outweigh the benefit of separate work. Consider splitting when the agent loses constraints or cannot check the whole result reliably. First rule out unclear requirements or broken tooling. Check whether the adjustment improved the integrated outcome. Where authorized, update existing private capability records with the actual scope, configuration, evidence and limitations.

## Combine vertical slices with shared modules

Plan and verify progress through end-to-end user flows. Settle the boundaries that are costly to change early, including who owns each kind of data and which rules must stay consistent. Let real use of the flows guide detailed module design. Assign work independently of these boundaries.

During each change, check existing modules before duplicating behavior—recognizing same-nature code by what it does rather than only its name. Share a rule when it must change consistently across flows, and when consolidating callers onto a shared module, check that real edge cases and past bug fixes from each caller are still handled (or genuinely ruled out) and tested. If similar code may evolve differently, weigh the cost of divergence against designing and maintaining a shared interface. For example, sales and returns may share stock accounting while keeping different eligibility rules.

Keep the codebase easy for future AI coding agents to navigate and change safely:

- Favor sound design principles over one-off shortcuts, and make the right pattern easiest to find—use clear names, concise entry notes on major areas (what it owns, what it does not, and where to add new work) and one canonical example to copy rather than leaving mixed old and new styles that teach later agents the wrong pattern.
- Keep business parameters in clear policy/config locations instead of scattering hard-coded numbers, avoid central choke-point files that cause parallel agents to collide, and prefer search-findable wiring over hidden runtime string dispatch (noting any unavoidable indirection right next to the target).
- Treat places where you got lost while reading the code as direct evidence for future agents: note them alongside recurring obstacles for [periodic codebase review](codebase-review.md).

Address local duplication within scope, surface broader structural issues for [periodic review](codebase-review.md), and handle immediate correctness risks as they arise.

## Integrate a working shared module early

When several tasks depend on a missing shared module, build the smallest working version of that module first. Agree on the first operation, the state it owns and what callers should observe on success and failure. Implement the actual rule behind the interface the callers will use. Skip temporary mocks and canned responses for this dependency. Independent work can proceed in parallel.

Connect the dependent flows as soon as the operation works. Use synthetic data in isolation to check what one caller changes and what another sees. For example, when two booking flows request the last table, only one can reserve it. The other must see it as unavailable. The person responsible for integration verifies the combined outcome. Extend the same implementation as more needs emerge.

## Build and learn

Check the starting behavior. For a bug, reproduce it when practical. Connect the necessary parts early and keep a working trial available when useful. Use synthetic data and isolate side effects. Preserve a way back to the last working state. Keep changes scoped and avoid mixing unrelated broad refactors into feature or bug-fix work. Propose unplanned refactors or optimizations to the owner for confirmation rather than slipping them into feature work; for any approved optimization, follow [before/after benchmarking](codebase-review.md#propose-and-verify-refactoring-or-optimization) and revert if measured gains do not justify added complexity. For database schema or data migrations, check backward compatibility, prepare a rollback or forward-recovery path, and rehearse on representative sample data before applying to live environments.

Build security in by default during implementation: enforce authentication and authorization on every sensitive action, validate and sanitize untrusted inputs against injection or XSS, keep secrets in environment variables rather than hardcoded values or logs, and vet necessity and trustworthiness before adding third-party packages.

When results contradict a prediction, trace the discrepancy. Return to [Understand](understand.md) if the mechanism is unclear or [Requirements](requirements.md) if the intended outcome is in doubt.

Follow [new ideas during development](requirements.md#new-ideas-during-development) when work reveals an opportunity. Keep exploratory changes separate from the agreed build. If a possible change puts substantial work at risk, pause only the affected part while clarifying it. Continue independent work unless the owner asks to stop.

## Preserve data meaning

Agree with operations on intentional changes and the values, relationships and history that must survive. Keep unknowns and conflicts visible. A shared phone number alone cannot justify merging customers. Avoid guessing missing values or overwriting or deleting ambiguous records. Propose a reversible way to handle exceptions.

Rehearse on synthetic cases spanning the change, including pending requests. Have authorized operators reconcile live results. Even when totals match, verify each deposit still belongs to the right booking and customer. For unexpected differences, pause expansion, assess affected records and compare partial or full restoration with forward repair by isolation, risk and cost. Follow [recovery permissions](release.md#plan-rollout-and-recovery), preserve new transactions and recheck both old relationships and new activity.

## Notice stalls and help early

Contributors should ask for help when they lack a promising next check. The person responsible for the integrated result also watches for stalls without waiting for a request. Use available updates, test results and changes at natural checkpoints. If progress is opaque, agree on a brief update before the next costly step. Match oversight to risk, cost per attempt and remaining budget. Avoid constant polling, duplicate investigations and fixed retry counts.

Judge progress by what changed in the evidence. A failing test that rules out a cause is progress. Repeated edits based on the same unsupported assumption warrant intervention. Silence alone is inconclusive.

Pause an unproductive approach. Identify what is known, what was ruled out and what remains unclear. Supply missing context, narrow the problem or suggest the cheapest check that can distinguish the remaining explanations. If a reviewer or different model would help, pass along that evidence within existing permissions and budget. For a [session change](continuity.md#refresh-an-agent-session), preserve the task state and check the handoff. Check whether the intervention produced new information before spending more.

## Check your own work

Before handing off, each contributor checks their changes against the assigned outcome. Compare expected and observed behavior. Choose checks proportionate to the consequences of an error. Fix issues within scope and recheck. Report the result, supporting evidence and any remaining uncertainty briefly.

Remove only authorized, disposable artifacts you created once review and verification no longer need them. Target specific files, temporary branches, worktrees, test containers or packages. Avoid broad wipes. For anything retained or awaiting permission, record its location and cleanup conditions in the [handoff](continuity.md#leave-a-useful-checkpoint). Leave unrelated clutter for [periodic housekeeping](asset-lifecycle.md#periodic-housekeeping).
