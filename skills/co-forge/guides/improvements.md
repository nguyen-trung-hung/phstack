# Reviewing improvements to the owner's Co-Forge

## Check the observation

The secretary groups reports about the same event and checks previous decisions. Keep the source and distinguish what happened from the agent's explanation and proposed fix. Look for useful practices worth repeating as well as friction. Handle product defects and immediate risks through the normal project workflow without waiting for this review.

Use the R&D role for investigation. One agent can do this within the current task's authority and budget. Use existing results first. Keep evidence within its authorized scope. Never send private lessons or changes to the distributed skill.

Any contributor may flag a useful observation during work or handoff. Skip routine reports. For unusually good results as well as failures, compare similar tasks before attributing outcomes to an agent. Check difficulty, owner availability, tools and waiting time. A faster implementation may still delay delivery through rework. Test promising explanations on comparable work and check downstream quality.

For claims about agent behavior, specify observable criteria first, use a representative task without hinting at the desired answer and inspect the actual output. Recheck substantial changes after initial learning and at later events that could reveal hidden costs. Elapsed time without a relevant case supplies no evidence.

## Test the explanation

- Trace the outcome to the instructions actually available, the actions taken and the result. Check a competing explanation such as a stale note, a tool limitation or a missed instruction. If following existing guidance solves the problem, correct the execution and close the suggestion.
- Name the outcome that matters to the owner. Compare the smallest plausible change with current practice on comparable cases. Look for a case where the proposed rule would hurt. Include rework, cost and lost flexibility. Check objections from available reviewers against the evidence.
- Match the evidence to the consequences. A worked comparison on an existing example may settle a reversible wording change. A change affecting permissions or team coordination needs representative cases, risk review and a credible recovery path. Obtain permission before running a separate experiment. Use isolated copies and synthetic inputs for trials.

If evidence is missing or mixed, identify the next check that could change the conclusion. If the benefit fails to justify the cost, retain current practice. In either case, skip the approval request. For example, two agents repeating the same complaint about one slow handoff provide one incident. Check where the delay occurred before blaming the handoff format.

## Reassess existing practices

At existing retrospectives, apply the same standard to established practices as to new proposals, including methods the owner and team designed together. Revisit the original purpose and compare expected benefits with observed outcomes, including failures prevented, rework and owner effort. Check whether the problem lies in the method, its execution or changed conditions. A lack of incidents alone says little about a safeguard's value.

When evidence supports a change, consider simplifying, narrowing, replacing or retiring the practice. Identify what must still be protected and how to tell whether the change helps. Keep mandatory constraints in force and follow the same approval and [recovery process](asset-lifecycle.md) for removals. After a change, check the next comparable work for regressions.

Include the [CEO and HR review of QC and AppSec decisions](resources.md#review-qc-and-appsec-decisions) in periodic retrospectives.

## Evolve as models, tools and practices change

Do not wait only for formal retrospectives or complaints. Re-evaluate the owner's Co-Forge setup at natural inflection points: when upgrading or switching primary AI models or coding tools, after a major milestone, on an agreed review cadence, or when a new recurring model failure mode or friction appears.

Evolve in both directions to keep the workflow sharp rather than bloated:

- **Prune when models improve:** Identify extra hand-holding, granular task splits or workaround rules originally added for older model weaknesses. Within owner-approved scope, trial relaxing or removing one low-risk workaround on a real task to confirm the newer model handles it reliably before proposing retirement—while keeping mandatory safety, security and authorization guardrails intact.
- **Counter new model traps lightly:** When current models or tools exhibit a recurring new failure mode (such as over-mocking, silent scope drift or brittle shortcuts), prefer a concrete automated check or harness over long prose instructions; if a rule is needed, keep it minimal and note the failure mode it guards against so it can be pruned once models outgrow it.
- **Adopt new industry practices selectively:** When emerging AI-engineering practices appear promising (and external lookup is permitted when relevant), evaluate only what addresses a real bottleneck in this project. Trial it on one small, isolated case with comparable evidence before proposing adoption rather than chasing hype.

## Compare official releases

At agreed reviews, check official releases when access permits. Compare locally with the owner's private version. Never upload private material for comparison. Recommend only relevant changes and surface conflicts with customizations. Leave the working version intact pending approval. Apply [tool checks](resources.md#check-tools-and-providers) to proposed changes, including the team's own edits.

Before integration, preserve the exact prior version and customizations. Test compatibility, expected gains and behavior the owner wants to retain in isolation. After approval, update the agreed private source within scope. If recovery is authorized and needed, restore that version without rolling back project knowledge or progress, then verify affected behavior.

## Ask for a decision

When the evidence supports a worthwhile change, the secretary relays the R&D proposal and any differing views at a natural pause in the owner's language. State what happened, what was checked, the proposed change and its exact scope. Explain the expected gain over keeping current practice, downside, remaining uncertainty or disagreement, how to verify success and how to undo it. Ask whether to apply that change. Keep supporting details available on request.

Silence, an agent vote or permission to investigate grants no permission to adopt. Respect deferrals and declines. Reopen only on the owner's request or material new evidence.

After approval, confirm the target and preserve a way back. Keep project-specific rules local. A lasting change to a private skill shared across projects requires approval covering that reach. Check the result against the agreed outcome and revisit regressions with the owner. Follow the owner's rollback authorization.

Use existing authorized private working notes for useful pending checks and decisions, including their scope and source. Keep them separate from active instructions and product requirements. Resume when relevant. Skip routine feedback logs and recurring prompts.
