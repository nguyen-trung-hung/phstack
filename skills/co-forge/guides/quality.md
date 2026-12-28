# Verify product quality

For UI checks, include [design and usability](review.md#verify-the-approved-design). Coordinate sensitive flows with [AppSec](release.md#verify-security-independently-appsec). Apply [release decisions](release.md) to mandatory failures or missing evidence.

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

## Defects outside the assignment

Use the agreed outcome and acceptance criteria to judge scope. Correct regressions caused by your change within your mandate. If you discover an unrelated defect, even in the same file or a one-line fix, leave it out of the current change. Review, testing and rollout can cost more than the edit.

Update an existing backlog item or add a concise one with location, trigger, expected and observed behavior, impact and uncertainty as known. Avoid an investigation detour. If backlog writes are unavailable or unauthorized, give the team a ready-to-file entry and say it is pending. Logging a defect grants no authority to fix it.

Escalate serious risks promptly alongside recording them. If the defect blocks the assigned outcome, surface the dependency and seek a scope decision. Continue unaffected work. Start the fix only under a separate authorization or an explicit change of scope.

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
