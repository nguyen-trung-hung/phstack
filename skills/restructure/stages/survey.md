# Stage: survey

In a formal engagement, understand the product well enough to say whether it needs a restructure, and if so, how the consulting will be organised. This stage can span several sessions. Update `Status` at the end of each one. For an advice-only request, use the read-only assessment in `SKILL.md` and report the findings in chat.

## 1. Set up the restructure repository

Once the user has chosen to start a formal engagement, if no record exists yet, ask where to create the restructure repository. Create it as a new, separate repository, not a branch or worktree of the original. Add `restructure/RECORD.md` with a `Status` block set to `Stage: survey`.

Add an empty `GLOSSARY.md` at its root, in the format described in `SKILL.md`.

At this point the repository holds only the record and the glossary. The original repository is read-only for the consulting and executing agents; the team may continue developing it. Record its path and full baseline commit ID as described under "Source baseline" in `SKILL.md`.

## 2. Learn the product

Read the original repository at the recorded baseline: code, docs and commit history. Do not run the app or game by default; if runtime-only wiring cannot be verified by reading, ask the user before running a short check. Build an understanding of:

- **Purpose:** what the product is for and who uses it.
- **Business functions:** what it does for its users, in the team's own terms.
- **Current structure:** the main parts, how they depend on each other, and where each business function lives in the code.
- **Distinguishing parts:** where care and effort clearly went, the parts that set the product apart.
- **Direction:** plans, half-built features, TODOs and recent history that show where the product is heading.
- **History signals:** files that always change together, code patched again and again, parts rewritten and then fixed again.

From the history, pick the **reference tasks**: a handful of kinds of work the team does again and again, such as adding an event, adding an item type or changing a reward value. For each one, point to real commits that did it, and describe how it is done today: where an agent has to look, what it would copy, how many places it has to read, and which shortcuts lie close at hand. These tasks are the scenarios for the whole engagement: `consult` walks each option through them, `supervise` walks them through the converted code, and `checkup` walks them again. The questions each time: would an agent new to the code find the right way to do the task, and is the right way free of serious inconvenience? The number of places to read is one observation, not a score. All of this is done by reading code, not by running anything.

Judge for yourself which parts matter most. Ask the user only about business meaning you cannot infer from the repository, or about a judgement you are unsure of.

While reading, keep a log of every place where you got lost: a task that needed many files to understand, a name that pointed the wrong way, a guess you had to take back. This log is evidence for later proposals.

With `product-ops` where available, identify what existing customers and operators depend on. Look for old data and history, active sessions, older clients and integrations, performance under real workloads, monitoring, support and recovery tools. Use redacted operational evidence and firsthand accounts to find unexpected uses, following the decision rule in `SKILL.md`. Record the relevant baseline, conditions, evidence gaps and agreed expectations.

## 3. Note candidate moves

Read `moves.md` and note candidate moves as you see them, with where they are in the code. They are leads at this stage. Full options and tradeoffs come later, layer by layer, in `consult`.

You are free to note moves that `moves.md` does not list.

## 4. Read the survey together with the user

Before recommending anything, go through your understanding with the user, so that the two of you build the same picture of the product.

Ask one question at a time and wait for the answer before the next. Do not hand the user a long report to fill in and send back.

- Start where you are least sure. Each question takes one point of your understanding, such as a business function, what a name means, or how a reference task is done today, and asks whether you have it right.
- With each point, say whether you read it in the code, inferred it, or guessed it, and say what you have not read around it.
- When the user corrects you, update your understanding. Add the correction to the log of places you got lost: what you understood, what is true, and what in the code led you there. If you misread it, the next agent will misread it the same way, so each correction is evidence for later proposals on names, layout and entry notes.
- When a correction settles what a business term means, write it in the glossary then and there. If the code uses one word for two things, ask what the team calls each.

Continue until the points you were unsure of are settled, or the user says it is enough.

## 5. Recommend scope and timing

First explain where the structure helps or hurts. Then compare acting now with leaving it alone. Consider remaining product life, upcoming changes, recurring effort and failures, conversion and parallel upkeep, ongoing overhead, risk and work displaced. Draw on `vision`, `biz-sense` and `product-ops` where useful. Check business cash commitments with `biz-ops` or the responsible person. If the owner is considering personal funding, use `finance` privately and carry only authorized business figures into the record. For each expected gain, record the evidence today, assumptions, and what real work would later confirm or contradict it. Avoid invented estimates.

Recommend a path with tradeoffs. Encourage a second opinion before a major commitment. Record the user's choice and reasons.

- **Keep or defer.** Set `Stage: done (no change)` or `Stage: deferred`. For deferral, agree what would justify revisiting and record it in `Next step`.
- **Traditional refactor.** Local cleanup suffices within the current architecture. Use the report below.
- **Targeted redesign.** A few areas need different responsibilities or boundaries, even in an otherwise healthy product. This can also be a practical first step when parallel repositories would cost too much. State any wider need that remains.
- **Full restructure.** Only this path continues to steps 6 and 7 and later migration stages in the separate repository.

### Targeted redesign handoff

Stay in survey while preparing a scoped roadmap in `RECORD.md`. Read the affected components and their interactions with neighbours. Show alternatives, tradeoffs and your recommendation. After the user chooses a direction, describe the target responsibilities, interfaces, areas left intact and ordered increments. For each increment give the original source revision and paths, dependencies, coexistence with old code, customer and operational checks, rollback and when old paths may be retired with approval. Identify the first useful change and when to stop or reassess.

When resuming, use Status to distinguish a chosen direction from a pending roadmap approval. Get the user's approval of the roadmap separately. Set `Stage: done (targeted redesign)` and point the user to the roadmap for `co-forge` or their own agent to implement in the existing product repository. Restructure leaves that repository untouched. Roadmap approval alone grants no code changes.

### Refactor report

Write `restructure/REFACTOR-REPORT.md` in the restructure repository and give the user its path. The user will hand it to their own AI coding agent, which reads it and makes the changes. Write it so that agent can act on each item without this conversation.

Include the original repository path and source baseline commit ID so the receiving agent knows which version the findings describe.

1. **Verdict:** state plainly that the codebase does not need restructuring, only the refactoring below, and why.
2. **Refactor items:** one entry per item, each with:
   - where it is: files, classes or functions;
   - what is wrong;
   - the refactor you recommend;
   - your assessment: why it matters, what it costs to leave it, and anything the agent must preserve or check.

Then set `Status` to `Stage: done (traditional refactor)`.

## 6. Propose a layer framework

Choose a layer framework that fits this kind of product. A super-app, a game client, and a backend service are organised differently.

1. Research models suited to this product type: literature, standards and established practice in its field. ArchiMate, C4, TOGAF and similar models are possible references, not defaults.
2. Propose a framework to the user. Show the sources, why they fit, what needs adjusting for this product, and the tradeoffs.
3. Keep three things apart when you present it: what the source says, how you interpret it, and how you propose to apply it here. Check your understanding with the user.

Layers go from the product's purpose down to how it is implemented. A lower layer is deeper into implementation, not less important.

The framework may be adjusted later if the deeper survey in `consult` shows a mismatch. Bring that adjustment to the user with its reasons.

## 7. Propose the engagement plan

Once the framework is agreed, propose how the consulting will run:

- the layers to go through, in order from purpose downward;
- roughly how many sessions;
- what the user will decide in each session;
- whether the user wants the future agent's voice, described in `stages/consult.md`: a new subagent that reads each layer design as an agent new to the codebase would, before the user approves it. Say what it costs, one subagent per layer and one for the overall review, and that the user can turn it on or off at any layer.

Do the reading and research before each session, so the user's time goes only to choosing and approving.

## Write to the record

For every path, keep the findings, investment reasoning, baseline and decision in the record. For a full restructure include:

- the original repository path and baseline commit ID;
- a summary of the product: purpose, users, business functions, current structure;
- the parts judged most important and the distinguishing parts;
- the log of places you got lost, including the corrections from reading the survey together;
- history signals and the product's direction;
- the reference tasks, each with the commits it was drawn from and how it is done today;
- candidate moves with their locations;
- the full restructure decision, with reasons;
- the agreed layer framework, with its sources and adjustments;
- the agreed engagement plan.

## Done when

For an early exit, stop at the status specified in step 5. For a full restructure, the user has agreed the layer framework and the engagement plan. Ask the user to move to `consult`, then set `Status` to `Stage: consult`, with the first layer as `Current position`.
