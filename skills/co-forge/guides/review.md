# Review an implementation

Use [QC](quality.md) for independent behavior checks and [AppSec](release.md#verify-security-independently-appsec) for security checks. Follow [release decisions](release.md) for any proposed hold.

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
- **Minor:** Small, readily corrected inconvenience. Omit routine nits and style preferences. Keep actual [out-of-scope defects](quality.md#defects-outside-the-assignment) in the backlog. Reassess if repetition creates material cumulative harm.

For each material concern, connect the triggering condition and implementation evidence to the user impact. Distinguish confirmed defects from open risks. For example, releasing the original table before securing its replacement could leave a guest without either reservation. Check whether a failed change preserves the original booking. If no material issues emerge, say so and identify meaningful limits. Finding counts are no measure of success.

### Request a pause for serious risks

When a credible risk of serious harm warrants delaying integration or release, the reviewer can request a pause immediately. Identify the affected change, evidence, potential harm and the check that would resolve the concern. The authorized decision-maker assesses the request and determines what to pause and when to resume. Keep safe, independent work moving. Route potential violations to QC for quality or AppSec for security. A pause request is distinct from a release block.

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
