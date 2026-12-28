# Periodic codebase review

Agree with the owner on a recurring date or milestone that fits the product's pace. Keep the next trigger in the project's existing plan or handoff. Use an authorized scheduler when available and requested. Otherwise check at planning or resumption and be clear that no background job is running. A due review authorizes inspection and proposals only—never code changes by itself.

During development, retain evidence of significant or recurring structural obstacles (such as agents missing a shared rule or changing the same behavior in several places) as well as recurring performance or resource bottlenecks (such as slow user flows, expensive queries, high memory/CPU usage, or slow builds and tests). Use the project's existing feedback instructions for `restructure/FEEDBACK.md` where present. Include the task, obstacle or measured symptom, and workaround. Avoid a separate report for each task.

## When a review is due

Use the installed `restructure` skill for the product repository when assessing structural health. Follow its instructions for locating the engagement repository, checking actual state against `restructure/RECORD.md` and obtaining stage decisions.

- Keep initial advice read-only. Start a formal survey only when requested. Respect decisions to keep or defer and revisit when the agreed conditions change.
- For a targeted redesign, read the approved roadmap in the engagement record. Check the source revision and current work, then propose the next bounded increment in the existing product repository. Follow owner approval below, preserve unaffected areas, verify coexistence, customer and operational outcomes and rollback readiness. Record results and remaining risks in the normal project handoff. Reassess before widening scope or retiring old paths.
- For ongoing work, resume the verified stage. A review date alone does not advance it.
- After a completed restructure, use `checkup` to compare the current structure with the approved design and follow up on feedback. Revisit a completed traditional refactor through a fresh survey if requested.

If the skill is unavailable, identify that limitation and keep structural restructure work pending, using available evidence for a preliminary assessment within scope.

## Propose and verify refactoring or optimization

Refactoring and code optimization carry regression risk and consume AI and time budgets, so require explicit owner approval before changing code. Skip premature optimization when real user or cost impact is small. When a candidate is worth considering, present a concise proposal to the owner covering:

- the concrete evidence (recurring maintenance friction or measured bottleneck),
- expected benefit versus estimated AI/time cost and what competing work would wait,
- regression risks, rollback path and the before/after check that defines success.

Proceed only after the owner confirms. Measure before and after under matching isolated or representative conditions:

- **Optimization:** Profile first to confirm the actual bottleneck and record a reproducible baseline (such as latency, throughput, memory/CPU, query count, or build/test duration) with the test setup and inputs. After the approved change, rerun the same benchmark under matching conditions (with enough runs to account for noise), verify behavior and safety remain intact, and report the before/after comparison honestly. Revert if the measured gain does not justify the added complexity.
- **Local refactoring:** State the concrete structural improvement before and after (such as consolidating a duplicated rule or isolating a high-churn boundary), verify affected user flows still pass, and run a quick before/after check on performance-sensitive paths to confirm no regression.

Summarize what was covered, gaps and which real tasks would improve. Prefer the smallest effective correction. For consolidation or removal, follow [asset lifecycle](asset-lifecycle.md). Preserve product behavior and verify affected user flows. At the next review, check whether the original obstacle or bottleneck recurs. For targeted redesign, compare real changes and total upkeep with the roadmap’s expected gains, including any new burdens. Recommend whether to stop, adjust or continue. Update the next trigger in the authorized project record.
