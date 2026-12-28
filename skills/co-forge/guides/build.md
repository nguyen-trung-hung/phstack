# Build a usable increment

## Defects outside the assignment

Use the agreed outcome and acceptance criteria to judge scope. Correct regressions caused by your change within your mandate. If you discover an unrelated defect, even in the same file or a one-line fix, leave it out of the current change. Review, testing and rollout can cost more than the edit.

Update an existing backlog item or add a concise one with location, trigger, expected and observed behavior, impact and uncertainty as known. Avoid an investigation detour. If backlog writes are unavailable or unauthorized, give the team a ready-to-file entry and say it is pending. Logging a defect grants no authority to fix it.

Escalate serious risks promptly alongside recording them. If the defect blocks the assigned outcome, surface the dependency and seek a scope decision. Continue unaffected work. Start the fix only under a separate authorization or an explicit change of scope.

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

Rehearse on synthetic cases spanning the change, including pending requests. Have authorized operators reconcile live results. Even when totals match, verify each deposit still belongs to the right booking and customer. For unexpected differences, pause expansion, assess affected records and compare partial or full restoration with forward repair by isolation, risk and cost. Follow [recovery permissions](#plan-rollout-and-recovery), preserve new transactions and recheck both old relationships and new activity.

## Notice stalls and help early

Contributors should ask for help when they lack a promising next check. The person responsible for the integrated result also watches for stalls without waiting for a request. Use available updates, test results and changes at natural checkpoints. If progress is opaque, agree on a brief update before the next costly step. Match oversight to risk, cost per attempt and remaining budget. Avoid constant polling, duplicate investigations and fixed retry counts.

Judge progress by what changed in the evidence. A failing test that rules out a cause is progress. Repeated edits based on the same unsupported assumption warrant intervention. Silence alone is inconclusive.

Pause an unproductive approach. Identify what is known, what was ruled out and what remains unclear. Supply missing context, narrow the problem or suggest the cheapest check that can distinguish the remaining explanations. If a reviewer or different model would help, pass along that evidence within existing permissions and budget. For a [session change](continuity.md#refresh-an-agent-session), preserve the task state and check the handoff. Check whether the intervention produced new information before spending more.

## Check your own work

Before handing off, each contributor checks their changes against the assigned outcome. Compare expected and observed behavior. Choose checks proportionate to the consequences of an error. Fix issues within scope and recheck. Report the result, supporting evidence and any remaining uncertainty briefly.

Leave the workspace clean: remove temporary artifacts you created for this task once they are no longer needed for verification or review—such as scratch files, debug scripts, temporary branches or worktrees, trial Docker images or containers, and throwaway packages—using targeted removal rather than broad wipe commands. If a temporary item must stay until QC, owner testing or later cleanup (or you lack permission or session capacity to remove it), record what it is, where it lives and when it can be removed in the [handoff](continuity.md#leave-a-useful-checkpoint) so another agent can finish cleaning up. Note unrelated leftover clutter for [periodic housekeeping](asset-lifecycle.md#periodic-housekeeping) instead of mixing it into the current change.

## Choose review depth

Every implementer checks their own work. Before assigning extra review, weigh the consequences of a mistake, reversibility, complexity, affected flows and demonstrated capability on comparable work. Follow mandatory project checks.

- Low risk: self-checks usually suffice.
- Meaningful risk: arrange independent review after implementation.
- High risk or hard-to-reverse consequences: involve an independent reviewer while design choices are still open and review the implementation again.

Reassess when scope or evidence changes. If independent review is unavailable, state the gap and its impact on the decision to proceed. Keep review effort focused on the risks that justify it.

## Review an implementation for risk

Form an independent view from the original requirement, context and acceptance criteria before reading the implementer's rationale. Identify what must remain true and the most damaging plausible failures. Inspect the change, affected callers, state transitions and recovery paths. Then compare the implementer's explanation with the evidence and resolve discrepancies. Keep this brief for low-risk changes.

Review focuses on how implementation choices could cause or amplify harm. Run a focused check when it can resolve a specific concern. Leave broad validation of product behavior against user scenarios to QC. If a serious risk spans both roles, surface it immediately and identify the remaining behavior to verify.

Classify findings by consequence and lead with the largest credible impact. Consider who is affected, how far the damage spreads, whether it is visible and what recovery takes. Keep likelihood and confidence separate from severity. A rare failure can still cause lasting harm.

- **High:** Serious loss, an incorrect irreversible action or a critical workflow failing without a viable workaround. Flag promptly and explain how to prevent or contain the harm.
- **Moderate:** A meaningful disruption with bounded impact and a workable recovery. Give the trigger and a proportionate remedy.
- **Minor:** Small, readily corrected inconvenience. Omit routine nits and style preferences. Keep actual [out-of-scope defects](#defects-outside-the-assignment) in the backlog. Reassess if repetition creates material cumulative harm.

For each material concern, connect the triggering condition and implementation evidence to the user impact. Distinguish confirmed defects from open risks. For example, releasing the original table before securing its replacement could leave a guest without either reservation. Check whether a failed change preserves the original booking. If no material issues emerge, say so and identify meaningful limits. Finding counts are no measure of success.

### Request a pause for serious risks

When a credible risk of serious harm warrants delaying integration or release, the reviewer can request a pause immediately. Identify the affected change, evidence, potential harm and the check that would resolve the concern. The authorized decision-maker assesses the request and determines what to pause and when to resume. Keep safe, independent work moving. Route potential violations to QC for quality or AppSec for security. A pause request is distinct from a release block.

## Release decisions

Check the exact candidate, target environment and applicable release policy. Any reviewer can recommend a pause for credible serious harm. A new recommendation, preference or stricter standard proposed by a specialist alone cannot block release.

- **Confirmed violation.** QC blocks for an applicable mandatory quality failure and AppSec for an applicable mandatory security failure. Cite the requirement, evidence, affected scope and condition for clearance. Hold both manual and automated release of that candidate. Flag automation you cannot control promptly. Neither the CEO nor a deadline can lift a block.
- **Insufficient evidence.** Try another proportionate check. Keep the result unverified and apply the agreed policy. If proof is required, release stays pending. Escalate uncovered decisions to the owner.
- **Disputed standard.** Keep the current rule in force while checking whether it fits this product and environment. Explain the risk, burden, delay and lighter options. Only the owner can revise a discretionary mandatory rule or approve an exception within their authority. Record scope, rationale, remaining risk and expiry or review trigger. Preserve binding obligations.
- **Clearance.** After a fix, removal of the affected feature or an authorized policy decision, each blocking role rechecks the actual candidate against the applicable requirements and clears its own block. Preserve the evidence, including any exception. Clearance alone grants no permission to deploy.

## Plan rollout and recovery

Before a significant release, agree on [outcomes and follow-up](user-feedback.md#check-value-after-release) with operations. Match rollout to risk. Use direct release for authorized, readily reversible changes, staging for uncertain integration or migration, and limited exposure when it can reduce meaningful harm. Identify the operator, observer and signals to expand, hold or recover. Check old-client compatibility and how to preserve new data during recovery. Verify affected journeys afterward. When evidence is missing or a stop signal fires, withhold the next batch and alert the authorized operator. Deployment approval and stop signals alone grant no permission to disable a feature, roll back or modify live records. Honor existing delegation for the exact action and affected group. If a control would affect more users, seek a new decision. Coordinate one customer update with business operations and send only with permission.

## Verify quality requirements

Follow the [verification assignments from Understand](understand.md#plan-verification-when-defining-the-requirement). The lead compares the evidence with the agreed conditions and target, then reports what passed, failed or remains unverified. Coordinate complementary checks. For example, a reviewer can flag a slow query while QC measures response time under representative load.

## Check product behavior independently

Allocate testing effort by the cost of a missed defect. Protect essential user journeys and failures that are hard to detect or reverse, even in rarely used features. Weigh likelihood, usage frequency, how often the code changes and the cost of building and maintaining checks. Use coverage to locate possible gaps. A percentage alone cannot establish that a critical outcome is safe.

For high-impact paths, exercise credible failures and verify the resulting state and recovery in isolation. For low-impact, easily corrected changes, a focused check may suffice. Favor durable regression tests where repeated use justifies upkeep. When time is tight, preserve mandatory checks, prioritize the next test that most reduces consequential uncertainty and report material gaps before release.

Before consulting the implementation or its tests, derive scenarios and expected outcomes from agreed requirements, real workflows and consequential risks. Prioritize the main user task and failures with serious impact. Identify assumptions where business rules are unclear.

Then compare these scenarios with existing evidence. Reuse reliable results that cover the relevant version, conditions and expected behavior. Check gaps through the interface or API. Repeat a check when the evidence is doubtful or the risk warrants independent confirmation. State which results you reused and what you verified yourself.

Once those requirement-driven scenarios are set, QC may also inspect the implementation, data schemas, shared state, permissions, events and module boundaries (whitebox review) to uncover hidden edge branches and cross-feature interactions that feature-scoped checks missed—keeping implementers focused on their assigned scope rather than checking the whole app on every change. Exercise cross-feature checks against real internal modules and state (mocking only external boundaries such as payment gateways or email), and report any defects with reproducible steps, evidence and affected flows back to the implementer.

QC can challenge an agreed requirement even when the product passes it. Report conformance separately from the concern. Show the situation, who is affected, what could go wrong and a practical alternative or check. Bring material conflicts back to [Requirements](requirements.md) for a decision. Keep the agreed criteria intact until an authorized change, then update the affected scenarios.

### Run periodic full-app QC sweeps

Rapid feature delivery often accumulates cross-feature bugs that local feature tests miss. Agree with the owner on a recurring cadence or trigger—such as a calendar interval, a burst of consecutive new features, or before a milestone or release—and keep the next trigger in the project handoff. Because a full-app sweep consumes time and AI budget, propose the scope and estimated cost for owner confirmation when due rather than launching it automatically.

During an approved sweep, run the full test suite against real internal state, pair whitebox inspection of recently changed shared state or contracts with mixed end-to-end user journeys that combine old and new features on synthetic data, and report defects back through the defect loop. Turn severe or escaped cross-feature defects into durable regression tests. On a 1–2 agent team, run the sweep as a dedicated pass (or assign an independent QC session within budget) and state plainly if independent QC was unavailable. Update the next trigger once complete.

### Verify security independently (AppSec)

For changes touching authentication, authorization, sensitive user data, payments, public endpoints or external integrations, verify security with the same independence as QC. Before reading the implementation, derive credible abuse and privilege-escalation scenarios from the requirements and trust boundaries—such as cross-user data access (IDOR), bypassed permission checks, injection, or secrets and private details leaking through logs or error messages.

Test only in isolated test environments with synthetic data; never run destructive or intrusive security probes against production. When AppSec blocks a release for a mandatory security violation, provide reproducible evidence, affected scope and concrete impact. After a fix, re-verify both the patched path and sibling flows that could share the same flaw. On a 1–2 agent team where no separate AppSec reviewer is available, run this pass explicitly and report the gap honestly before release.

## Close the loop on a defect

During an important task, the active implementer may request an independent review within delegation and budget. When the reviewer identifies an in-scope issue, the implementer checks the finding, makes the necessary correction and self-checks before returning it for review. Route unrelated findings to the [backlog](#defects-outside-the-assignment).

For defects found later, use normal assignment based on current availability, expertise and review requirements. No need to recall or wait for the original agent. Give whoever takes the authorized fix the affected version, trigger, expected and actual results, evidence and impact so they can investigate and verify it without the old session. For final acceptance delegated to the team in the owner's absence, keep the separate fix task with a different agent as agreed.

Recheck the original failure and affected behavior on the corrected version. With one agent, use the original acceptance criteria and a reproducible test, marking the result as self-verified. With a second agent already checking the work, reuse that agent for the focused retest. Keep the retest within the owner's budget and concurrency limit. Record the lesson briefly in the issue.

## Prevent similar failures

Once the cause is established, check directly affected code and callers. Widen the inquiry when harm is serious, the cause appears systemic, recurrence is likely or prevention costs little compared with potential loss. Within scope and budget, follow the mechanism across business workflows even when they share no code. For example, if a retry after a slow response duplicates a booking, check whether retries could also duplicate charges or refunds. Use safe examples. Keep confirmed defects and plausible risks distinct in the [backlog](#defects-outside-the-assignment). Seek separate authorization for out-of-scope fixes or broader sweeps.

Look for evidence of what design, implementation or testing missed. For example, did the team test a request that succeeded but whose reply never arrived? Propose the smallest useful [change in practice](improvements.md) and check its effect on comparable work. Skip a team-wide review for an isolated low-impact slip.

## Resolve prior harm

Start assessing impact with operations as soon as harm is plausible. Identify the affected window, actions and dependent records, including pending requests. State coverage gaps. Reuse or link existing remediation work to the defect. For each unresolved outcome, identify a responsible person, next check and evidence required to close it. Flag unassigned work. Keep these items visible across handoffs even after the technical issue closes.

- **Development** verifies the root cause fix against the original failure and checks related paths for the same mechanism. A verified workaround leaves the cause open. If needed, provide authorized operators with detection or repair tools tested on synthetic examples.
- **Product operations** reconciles affected cases against live evidence within authority, checks data corrections and shares authorized summaries with development. Keep personal records in the appropriate restricted system.
- **Business operations** follows customer commitments through fulfillment. For example, a refund request may still be pending after duplicate charges stop. Confirm settlement and reconcile the account before closing that case. Contact and refunds require their own authorization.

Use the responsible people when specialist skills are unavailable. Report root cause status, service recovery and remaining customer outcomes separately. Close the root cause issue only after verification. Check the linked work together until prior harm is accounted for. If full recovery is impossible, surface the remaining loss and decisions needed instead of claiming restoration.

## Manage the test lifecycle

Before adding a test, identify the behavior and failure it protects against. Reuse or extend an existing check where it covers the same risk. Prioritize automation for critical behavior, likely regressions, frequent checks and costly manual work. Make the expected outcome clear in the test or its linked scenario.

Review the suite periodically during existing maintenance work and when requirements change, defects escape or checks become unreliable or expensive. Compare the harm each test can prevent with the cost of running, investigating and maintaining it.

- Keep checks with unique value. A rarely run recovery test that always passes may be the only protection against irreversible loss.
- Investigate inconsistent failures before changing assertions. Distinguish a product defect from a test or environment problem. Update expectations against approved behavior.
- Merge checks only when their conditions, failure modes and assertions are equivalent or preserved. Follow [asset removal and recovery](asset-lifecycle.md) to retire obsolete checks once the requirement is gone or equivalent protection is verified. Preserve mandatory checks.
- Run the affected suite after changes. For a past defect, replay the known failure in isolation when practical to confirm the remaining test catches it. Flag any material gap.

## Verify the approved design

Build from the [approved version](requirements.md#preserve-the-approved-design) as a whole, including layout, hierarchy, appearance and interaction. Give special attention to details the owner emphasized. Silence about other visible choices gives no license to redesign them. Fill unspecified states and adapt to screen sizes using the product's design system and established patterns. Preserve the intended effect. Require exact dimensions only where the design calls for them.

In review and QC, compare the running interface with the corresponding mockup screen by screen and state by state under comparable conditions. Identify what was actually checked and what remains unverified. Separate implementation drift from a problem with the approved design itself.

If a new condition or overlooked constraint impairs real use, proactively show the owner the affected task, evidence, proposed difference and tradeoffs, even when the implementation matches perfectly. For example, enlarged text may push a fixed confirmation button over the final price. Show how moving the button into the flow would affect visibility and scrolling. Seek the owner's decision before changing an approved choice. After approval, update the shared reference and scope, then recheck both the affected case and the original experience.

## Give usability feedback during QC

Even when the feature works, try a representative task from the intended user's starting point using only cues available to them. Look for moments where the next action, consequence, current state or recovery path is unclear. Focus on friction that could cause mistakes, abandonment or repeated effort.

Describe the observed interaction, likely impact and a small improvement or check. Distinguish a failed requirement from a usability suggestion. Label predicted reactions as hypotheses unless users actually reported or demonstrated them. Skip cosmetic preferences with no meaningful impact.

For example, a booking change may succeed while the confirmation shows only “Saved”. Report that the new time is missing and the guest may need to reopen the booking to confirm it. If you only inspected the design, say so.

## Check the integrated result and invite feedback

If the owner is waiting to try a low-risk change, check the changed behavior first and share the trial with any relevant limitations. Continue verification before reporting completion.

Run the actual user path on the integrated result. Check the consequential failure cases and nearby behavior that could regress. Inspect the final changes. If a check is unavailable, state what remains unverified. Distinguish your own checks from independent review and owner acceptance.

When the result suits the owner's preferred level of polish, offer a short way to try it and say what is simulated or incomplete. Seek feedback where their judgment matters. Use [the owner’s feedback](requirements.md#build-on-the-owners-proposal) to choose what to revisit. At important milestones, proactively [plan a trial with real target users](user-feedback.md#milestone-trials) as soon as a meaningful task is safe to try. Respect an earlier deferral. A successful trial alone gives no authority to release. At a pause, follow [Session continuity](continuity.md).
