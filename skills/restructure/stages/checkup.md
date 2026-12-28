# Stage: checkup

The user calls the skill from time to time after the restructure is complete. A checkup reads what people and agents have reported while working in the new codebase, checks whether the code has drifted from the approved design, and proposes small adjustments. The user decides what to adjust.

## Inputs

- **`restructure/FEEDBACK.md`:** obstacles that users and AI coding agents ran into while working in the new codebase. The plan sets this file up, together with the section "Working in this codebase" in the repository's agent instructions file (for example `AGENTS.md` or `CLAUDE.md`), so every agent knows when and how to add to it. The file has a second section for reviewed structural departures, their assessed causes and dispositions.
- **`REVIEW-STANDARDS.md`:** how that agent checks a change against the design.
- **The record:** the approved design, its decisions and reasons, the completion commit, and the last checkup entry with its date, outcome and `Reviewed through` commit.

At the start, capture the full commit ID of the restructure repository revision under review. For changes since the last checkup, compare its recorded `Reviewed through` commit with this revision. Use the restructure completion commit for the first checkup. If an older record lacks a usable starting commit, use the completion commit if available. Otherwise review the full tree at the captured revision and record that as the basis for future comparisons.

## 1. Read the feedback

Read new feedback and every open entry, including those awaiting a decision and tasks awaiting execution or verification. An obstacle gives the task, where it got stuck and how it was worked around. A reviewed departure gives the task, departure, assessed cause and disposition. Revisit open tasks and verify whether their results resolve the original obstacle; writing or completing a task alone does not close its feedback.

Group entries that share a place or a cause. One entry may be noise. Several entries pointing at the same place are evidence.

Read the two sections for different things. An obstacle says the right way was hard to find or inconvenient: look at the design, the names or the entry notes. A reviewed departure may show an implementation error, an incomplete task scope or a rule or design that made the work awkward. Follow its assessed cause rather than assuming the agent was wrong. Repeated implementation errors are candidates for the ladder below.

## 2. Check for drift

Compare the codebase with the record:

- duplicates that have come back, possibly under other names;
- shared definitions being bypassed;
- calls that skip a layer, or new dependencies the design does not have. A bypass marked as an approved exception, with the word recorded for such notes, is a decision, not drift: check only whether its condition for revisiting has been reached, and if so, bring it to the user. A bypass with no mark, or with a mark whose record section does not cover this place, is drift;
- old patterns copied into new code;
- units that are swelling: a function, class or file that every commit adding a new case also changes, such as the last six commits that added a room type all editing `Booking`. Use this as a lead, then distinguish adding cases from completing or correcting an existing responsibility; added fields, methods or branches alone are not defects;
- structural review outcomes for changes outside declared paths, to boundary files or outside the folder tree: implementation errors, incomplete task scopes and design inconveniences, including any unresolved dispositions;
- reference tasks where recent work took a shortcut around the approved way, or where the approved way has become seriously inconvenient;
- decisions next to the code, entry notes and example places that are missing or out of date;
- automatic checks that were removed, disabled or no longer pass.

Find new folders and their entry notes since the last checkup, from git. Distinguish permitted growth from departures reviewed after execution. An entry note alone is not approval. For accepted additions, reconcile the record's folder map; for unresolved departures, follow up on the review. Cases where agents lacked a right place for their code may call for a design adjustment.

Ask the user whether the direction of any layer has changed: a new market, a new kind of customer, a part that has stopped growing. The design shaped each part's growth by that direction, so a changed direction may call for a changed shape.

Read the glossary entries added since the last checkup. Each word has one meaning, holds no code details, and does not clash with a word already used in the code for something else. Look also for names in the code that have drifted from the glossary.

Also check the section "Working in this codebase" in the agent instructions file: it is still there, its list of zones matches the codebase, its commands still run, and the pointers to the glossary and to `FEEDBACK.md` are still in it. Check that `REVIEW-STANDARDS.md` still matches the record and the exception word, and flag redundant notes for possible removal.

## Revisit the investment and maintenance burden

At each checkup, even without complaints, revisit the original reasons and expected gains in the record. Trace comparable real changes before and after using commits, reviews, feedback and owner experience. Look at rework, regressions, owner intervention and the whole effort including reading, documentation, checks and review. Account for changes in task mix, agents and product direction. Counts alone cannot establish success. If evidence is thin, say what remains unknown and what to observe next.

Identify gains, new costs, mistaken advice and what you learned. Look for rules, documents and checks that duplicate work or have outlived their purpose. Consider the risk they still prevent even when rarely used. Propose simplifying, automating or retiring them with evidence and tradeoffs. Leave removal to approved tasks.

## 3. Propose adjustments

For each group of feedback and each drift found, propose an adjustment:

- the evidence: the feedback entries and the places in the code;
- the adjustment, with its tradeoff;
- your recommendation.

Where agents have taken the same shortcut around the approved way again and again, propose a guard against it. One case may be noise; repeated cases are the reason to add a guard. This is where guards against shortcuts come from: they answer what agents really do, and are not designed in advance. Checks of structural conformance report findings for neutral review after execution; they do not stop the task. The workflow does not govern other matters between the user and executing agent.

Look for the guard from the top of this ladder down, and propose the highest rung that can be had:

1. **Structure** that makes the mistake impossible: one owner for the data, one way to do the work, internals hidden so a wrong import fails at once, the old way removed so there is nothing left to copy.
2. **Types** that make the wrong code impossible to write.
3. **A lint rule or automatic check** whose message names the file, type or function to use instead, so the agent can fix the mistake by reading it. Most languages have a linter that takes custom rules, and Semgrep covers many more. Where nothing fits, a script in the self-check loop can scan the lines added in the diff. A rule like this sees only patterns on the surface of the code; a mistake in meaning needs the rungs above.
4. **A behaviour test.**
5. **A written note for agents,** only for what needs judgement, since nothing signals when an agent skips it. Put it in `REVIEW-STANDARDS.md`, so the review agent carries it and the working agent does not.

If only structure would truly block the mistake, that is a larger design change: present it as an option with its tradeoff, together with a lower rung that can be used now. Run each new check against a commit where the mistake really happened, to show it catches it. If the shortcut has already spread, the task that brings stray code back to the shared definition and the new guard go together. Record each guard next to the mistake it answers. When a later change makes a mistake impossible, propose removing the guards that no longer have work to do.

Keep adjustments small: a design detail, a name, an entry note, a missing check, a task to bring stray code back to the shared definition. If the evidence points to a larger change in the design, say so and present it as options with tradeoffs. The user decides whether to take it on.

Your own design may be the cause. Say so plainly when it is.

## 4. Turn chosen adjustments into tasks

Write each adjustment the user chooses as a task file in the format of `stages/plan.md`, for the user's AI coding agents to carry out. Update the record where the adjustment changes the design.

Keep the decision separate from the result for each feedback entry:

- **Decision:** adjustment chosen, with its task links; not to adjust, with the user's reason; or awaiting a decision.
- **Result:** awaiting execution, awaiting verification, or verified, with evidence that the original problem was resolved.

Close an entry only when its adjustment is verified or the user decides not to adjust it. Otherwise keep it open, even if the task has been written or reported complete. Review completed fixes as in `stages/supervise.md`, using the adjustment's scope. Report the verification evidence and any remaining work.

## Report to the user

Give the user a short summary in the conversation: what the feedback and the drift check showed, the adjustments you recommend, and what was decided. Point to the files for details.

## Write to the record

Once the drift review is complete, write `Reviewed through: <full commit ID>` in the checkup entry using the revision captured at the start. Record the date, what was found, expectations versus actual outcomes and lessons for future advice, the adjustments chosen and not chosen, and the reasons. Set `Status` to `Stage: checkup`, with `Last done` naming this checkup and `Next step` pointing to pending decisions, execution or verification work, as well as new feedback for the next checkup.
