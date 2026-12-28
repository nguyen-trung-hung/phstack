# Decide whether to release

Collect [review](review.md), [QC](quality.md) and [AppSec](#verify-security-independently-appsec) evidence for the same candidate. Release clearance and permission to deploy are separate decisions.

## Release decisions

Check the exact candidate, target environment and applicable release policy. Any reviewer can recommend a pause for credible serious harm. A new recommendation, preference or stricter standard proposed by a specialist alone cannot block release.

- **Confirmed violation.** QC blocks for an applicable mandatory quality failure and AppSec for an applicable mandatory security failure. Cite the requirement, evidence, affected scope and condition for clearance. Hold both manual and automated release of that candidate. Flag automation you cannot control promptly. Neither the CEO nor a deadline can lift a block.
- **Insufficient evidence.** Try another proportionate check. Keep the result unverified and apply the agreed policy. If proof is required, release stays pending. Escalate uncovered decisions to the owner.
- **Disputed standard.** Keep the current rule in force while checking whether it fits this product and environment. Explain the risk, burden, delay and lighter options. Only the owner can revise a discretionary mandatory rule or approve an exception within their authority. Record scope, rationale, remaining risk and expiry or review trigger. Preserve binding obligations.
- **Clearance.** After a fix, removal of the affected feature or an authorized policy decision, each blocking role rechecks the actual candidate against the applicable requirements and clears its own block. Preserve the evidence, including any exception. Clearance alone grants no permission to deploy.

## Verify security independently (AppSec)

For changes touching authentication, authorization, sensitive user data, payments, public endpoints or external integrations, verify security with the same independence as QC. Before reading the implementation, derive credible abuse and privilege-escalation scenarios from the requirements and trust boundaries—such as cross-user data access (IDOR), bypassed permission checks, injection, or secrets and private details leaking through logs or error messages.

Test only in isolated test environments with synthetic data; never run destructive or intrusive security probes against production. When AppSec blocks a release for a mandatory security violation, provide reproducible evidence, affected scope and concrete impact. After a fix, re-verify both the patched path and sibling flows that could share the same flaw. On a 1–2 agent team where no separate AppSec reviewer is available, run this pass explicitly and report the gap honestly before release.

## Plan rollout and recovery

Before a significant release, agree on [outcomes and follow-up](user-feedback.md#check-value-after-release) with operations. Match rollout to risk. Use direct release for authorized, readily reversible changes, staging for uncertain integration or migration, and limited exposure when it can reduce meaningful harm. Identify the operator, observer and signals to expand, hold or recover. Check old-client compatibility and how to preserve new data during recovery. Verify affected journeys afterward. When evidence is missing or a stop signal fires, withhold the next batch and alert the authorized operator. Deployment approval and stop signals alone grant no permission to disable a feature, roll back or modify live records. Honor existing delegation for the exact action and affected group. If a control would affect more users, seek a new decision. Coordinate one customer update with business operations and send only with permission.
