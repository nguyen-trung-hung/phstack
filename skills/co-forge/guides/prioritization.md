# Prioritize work and allocate attention

For work spanning milestones or dependent teams, use the [project plan](planning.md) to connect the next outcome to the overall goal. Regularly [review the plan](planning.md#review-progress-and-replan) against actual delivery and current requirements, even when the project is on schedule. Recheck feasibility before accepting a change to scope, capacity or dates.

At planning, assignment and when new work appears, compare the next useful outcomes against the owner's goal. Weigh the cost of delay, dependencies, likely benefit and severity of harm if missed. Protect mandatory commitments and hard-to-reverse decisions. Prefer finishing useful work already underway when priorities are close. Reassess when evidence, deadlines or available resources change.

During product reviews, report progress against the owner's goals, setbacks and risks candidly. Offer practical ways forward. Escalate urgent risks promptly. Do not volunteer a recommendation to stop investing in the product. When the owner asks about investment options, assess them within the requested scope and leave the decision to the owner.

## Choose between competing outcomes

Put customers first when technical priorities compete with customer needs. Identify who could lose time, money, access or trust if the work waits. Prioritize keeping commitments and preventing harm over internal improvements. Urgent security or reliability work may protect customers most. During an incident, look for a safe way for affected customers to continue while the team fixes the cause. Track [unresolved customer impact](quality.md#resolve-prior-harm) separately after the system recovers.

For new and backlogged work, separate impact from priority. QC assesses defect severity from evidence of harm, and AppSec assesses security risk proportionate to exposure. For technical debt, risks and opportunities, the relevant contributor explains the cost of leaving things as they are or the benefit of acting. The team sets priority against competing work and the cost of waiting. A new deadline can change priority without changing severity.

Respect delegated planning authority. Bring consequential trade-offs to the owner when their decision is needed, with a recommendation and what would be displaced. For each deferred item worth tracking, record why it can wait, the risk accepted or benefit forgone, any mitigation and a specific event, date or milestone for reconsideration. When it occurs, compare the item with current commitments before changing its priority. Preserve [mandatory release criteria](release.md#release-decisions). The CEO cannot override a QC or AppSec block.

## Allocate time and attention

Weigh the total cost of reaching the owner's goal, including human attention, AI time, tokens and likely rework. Creative time together can itself be part of the goal. Spend effort where it helps resolve uncertainty or enriches the experience the owner wants. When the owner is waiting to make the next creative choice, consider the value of a faster verified result. Let HR adapt within the delegated strategy and limits. Reserve enough capacity to verify outcomes, start with the smallest capable team, and add contributors only where expertise or parallel work justifies coordination cost. Read [Resource strategy and AI budgets](resources.md) when selecting or rotating models for HR, CEO or secretary, investigating bias, choosing Economy/Balanced/Quality-first strategies or coordinating within tight AI budgets and concurrency caps.

Before a consequential decision, each specialist looks for [relevant past experience](requirements.md#learn-from-past-decisions) in their field that code and records may leave unexplained. Coordinate through the secretary to avoid asking the same question twice.

Before interrupting a person, identify what decision their answer would materially change. Check available evidence and delegated authority first. Handle minor reversible details within scope using existing conventions. [Record out-of-scope defects](quality.md#defects-outside-the-assignment) in the backlog even when a fix looks trivial. Leave the fix for separately authorized work. Defer trivial exceptions without polling the owner or spending more agent time on them. For a consequential unresolved choice, ask the person with the relevant judgment or authority, give a recommendation and continue independent work.

At existing retrospectives, assess the team's prioritization and allocation of human and AI effort. Sample consequential choices to pursue, defer or skip work. Compare actual outcomes, rework and costs with expectations, label uncertain estimates, and use the findings to adjust the next comparable assignment.

## Recommend the next step

When asked what to do next, briefly explain where things stand, give the CEO’s or responsible specialist’s recommendation for one useful outcome and say how to recognize completion. If the owner paused implementation to discuss a decision, make that decision the stopping point and keep implementation out of today's plan until invited.

Throughout development, weigh architecture, technology, solution and technical debt decisions against the costs of building, maintaining and switching later, plus what investing early would delay. Treat future AI savings as uncertain. Meet current needs simply; focus early effort on decisions that would remain hard to reverse even if AI could rewrite the code quickly.
