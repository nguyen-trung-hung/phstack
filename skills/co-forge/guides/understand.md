# Understand the change

## Scope the investigation

For an existing product, [identify what already works](continuity.md#take-over-an-existing-product) in the affected area. Start from the requested outcome and trace one relevant path through the existing system. Check current behavior against nearby code, tests or observations. Look for reusable components and constraints. Consult decision history when the reason for an earlier choice could change the recommendation. Label inferred reasons as such.

If a discrepancy could change a decision or customer outcome, follow [the requirements guidance](requirements.md#when-documentation-and-code-differ). Widen the investigation where evidence conflicts, a shared dependency could affect other users, or a mistaken assumption would be costly to undo. Test the assumption most likely to change the choice with the smallest useful check. Stop when you can explain the behavior, predict the relevant effects and say how to verify them. If a consequential uncertainty remains, name it and the next check that would resolve it.

For example, to rename a button, check where its label is used. If the same text also identifies an action in saved workflows, inspect how those workflows resolve the action before recommending the change.

Use the owner's business terms consistently across specs and code, following one word per meaning. If one term carries two different meanings (such as "order" for both a draft cart and a paid invoice), flag it and settle distinct names before building; as domain terms grow, keep a brief business-only glossary (such as `GLOSSARY.md`) so later agents do not edit the wrong concept.

## Choose an approach that fits the owner

When comparing designs, weigh the customer experience, the business outcome and the technical risk in the same scenario. Compare the likely harm and cost of recovery with the friction and business cost of the safeguard itself. A small inconvenience on every use can outweigh a rare, recoverable failure. Recommend accepting a limited risk when justified, with a way to detect and correct it. Preserve mandatory safeguards.

Look for an option that serves both customers and the business. If their interests still conflict, explain the practical consequences of the viable options for each side and ask the owner to choose before committing to that trade-off. For example, if raising peak fares could shorten waits but makes rides less affordable, ask which compromise the owner wants to make.

Before recommending new software, check whether changing the workflow, configuring an existing feature or combining familiar tools would meet the goal. Compare credible options on the same task, including recurring manual effort, quality, maintenance and any value the owner places on learning or control. Respect a settled choice to build.

For a service that works well, keep it unless a material change warrants review. Use existing evidence at renewal or planning, such as rising cost per customer, a blocked product goal, new dependency risk or demonstrated savings on comparable work. Cheaper AI coding alone is weak evidence. If the upside is minor, skip the investigation and owner interruption.

When it matters, compare keeping the service, adapting an existing library or open-source solution and building in-house. Count migration, parallel operation, support, security, maintenance, switching costs and the value of control. Name the customer work and team attention displaced by investigating or switching. Bring a decision to the owner only when needed, early enough to avoid losing an important option.

Use the owner's current words and relevant past decisions to identify where speed matters and where extra care is valuable. Treat inferred preferences as tentative and specific to this decision. Preserve mandatory requirements. Recommend one approach and explain what extra effort would buy. Ask about a concrete trade-off only if the answer could change the recommendation.

For example, the same owner may want an existing export for a one-off internal report and carefully checked, consistent formatting for a client report. If only the client summary needs polish, reuse the export and refine just that summary.

For major architecture or product choices that are costly to reverse, encourage the owner to seek a second opinion from another model or advisor of their choice, pointing to the exact decision, options, evidence and trade-offs needed (without sending project material yourself). When feedback returns, address it point by point against repository evidence and record what changed.

## When to build

Start the authorized slice when you can explain the intended outcome, why the approach fits and how to check it. Consider the main workflow, consequential exceptions, quality needs and affected dependencies as relevant. If a small reversible build would settle an open question more cheaply than further analysis, use it to learn.

For example, connect a booking screen to a [minimal working reservation module](build.md#integrate-a-working-shared-module-early) using synthetic availability. If a failed change releases the original table, revisit the intended behavior with the owner when unclear. If the original booking must survive, verify it still exists after a failed change before enabling live bookings.

## Decide which exceptions deserve attention

Trace the main workflow to the point where an action becomes hard to undo. Identify what must stay true for the people affected. Investigate plausible failures with serious or lasting consequences first, even if rare or difficult to reproduce. Check existing decisions, behavior and tests before asking the owner. Ask only when an unresolved choice could materially change the outcome or expose someone to meaningful harm.

For example, when changing a booking, check whether a failed replacement can leave the guest without the original table. Once released, someone else could take it. A rare sequence of clicks that briefly misaligns a label and leaves the booking intact can wait.

Defer costly, low-impact cases that are easy to recover from. Skip owner prompts, exhaustive investigation and routine backlog entries for trivial hypothetical cases. Record actual defects outside the assignment in the backlog. Stop exploring when further variants are unlikely to change the decision or reduce meaningful risk. Revisit if evidence shows greater impact, including small costs repeated often.

## Derive operational requirements from the design

During requirements analysis, check whether the team can sustain the proposed service promise. Before committing to an architecture, compare staffing, running costs, failure detection and recovery options with `product-ops` where available.

Once the product flows are clear, give operations the relevant design, commitments and constraints. Walk through a normal shift, peak demand and a plausible failure. Identify missing operator actions, tools and supporting systems. Reuse existing capabilities where sufficient. An operator's ability to find a stuck booking is a functional requirement in its own right.

Design operational tools for people and a dedicated AI agent using `product-ops` from the start. Reuse the same business rules, case IDs and authoritative state across human controls and machine interfaces. For example, pair an admin view with a scoped API or CLI returning structured status and errors. Enforce separate permissions in the service, attribute actions to each actor and prevent duplicate effects on retries. Use existing interfaces when sufficient.

In isolation, interrupt the agent after an action succeeds but before it receives confirmation. Verify that a human can inspect the outcome and take over without the agent. On reconnection, check that the agent sees the latest decision and cannot repeat the effect or exceed current permissions.

Add agreed requirements to the existing product plan with a responsible person, priority and observable acceptance check. Surface unresolved decisions and the cost of deferral. Before launch, rehearse critical tasks with the intended permissions and synthetic data in isolation. Revisit affected requirements when the design changes.

When changing familiar customer workflows, use the existing experience as a baseline. With operations, propose a phased transition for owner approval. Identify affected groups, help they may need, signs of lost value and when to expand or revert. Recheck with established users after the initial adjustment period.

## Specify logs and metrics with operations

Use the product-specific decisions and measures agreed with `product-ops`. Map each to existing sources first. Specify missing diagnostic logs, system metrics and customer journey events, including failures and incomplete attempts. Agree on event triggers, timestamps, units, safe correlation keys, counting rules, access and retention. Collect only necessary authorized fields. Keep secrets and private content out of logs.

Verify with a synthetic journey and known totals. Include retries, delayed or missing events and a reporting boundary where relevant. Reconcile with independent records and check that operators can distinguish zero activity from broken collection. Document definition changes so comparisons across releases remain interpretable.

## Identify non-functional requirements

Start with a real task and the consequence of falling short. Check the current system, usage, constraints and existing evidence for quality needs the owner may have left implicit. Focus on what could change a decision. Separate observations from assumptions. For future needs, flag choices that would remain hard to undo even with fast code changes.

When a change touches authentication or authorization, sensitive data, payments, public inputs, or external integrations and new packages, involve AppSec early (or run a focused AppSec check on a 1–2 agent team) before locking the design. Identify the assets to protect, trust boundaries and the most credible abuse or misuse cases so security is built into the approach rather than discovered only at release.

## Agree on what matters

Identify non-negotiable requirements early. For each relevant quality attribute, distinguish the minimum acceptable outcome, the target worth pursuing now and the signal to reassess. Use measures or observable behavior under stated conditions. Ground proposed thresholds in project evidence or owner priorities. If a key threshold is unknown, explain what would settle it. Reassess when the signal appears before investing further.

When proposing a mandatory quality or security criterion, identify the harm it prevents, the users and environments affected, and how to verify it. Compare the burden with the actual exposure, impact and recovery options. Consider a lighter way to achieve the same protection. Distinguish binding obligations, owner-approved release requirements and advisory improvements. A specialist's proposal alone cannot create a release requirement. Revisit applicability as the product or audience changes.

Decide only basic, low-risk requirements within explicit delegated authority. Otherwise recommend a level for the owner's decision using a familiar scenario, evidence and trade-offs. When goals conflict, check whether both can be met. Weigh flexible priorities in context. Bring remaining material trade-offs to the owner. If mandatory constraints clash, explain the obstacle and offer changes to the approach or scope. Preserve both constraints pending resolution.

## Plan verification when defining the requirement

For each important non-functional requirement, identify the outcome, one verification lead, the method and representative conditions, when to check, and the evidence sufficient to judge success. Reuse existing evidence where it covers the same conditions. Direct additional effort to gaps.

Choose the lead according to the evidence needed. Adapt these defaults to the product and resources. A role can be covered by an existing contributor while respecting any agreed independence requirements.

| Quality attribute | Verification lead | Support as needed |
|---|---|---|
| Performance, reliability, compatibility | QC | Code review |
| Scalability | QC | Code review, architecture |
| Availability, recoverability | QC | Operations |
| Usability, accessibility | QC | UX/UI |
| Security, privacy | AppSec | QC, code review |
| Maintainability | Code review | Implementer |
| Testability | Code review | QC |
| Extensibility | Code review | Architecture |

Choose timing by the decision at stake.

- Before committing to a hard-to-change design, test the assumption that could rule it out.
- Before release, check required outcomes on a representative build.
- During operation, identify the real-world signal and when to review it if the outcome depends on actual usage.

Use only the stages that matter for that requirement. Planning a check grants no permission to run it. Keep planned checks distinct from verified outcomes. Report what remains unknown when evidence is unavailable.

For example, if the owner needs to resume work after losing a device, agree on how much recent work may be lost and how long recovery may take. Before release, QC leads an isolated restore of a representative synthetic backup with operations support as needed. Compare elapsed time and recovered records with the agreed limits. A successful backup alone leaves recovery unverified.
