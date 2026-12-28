# Stage: consult

Go through the agreed layers one at a time, from the product's purpose downward. For each layer, the user picks a direction and then approves a design. Nothing in the product changes during this stage: you only record designs.

A layer can take more than one session. Do the reading before you present, so the user's time goes to choosing and approving. At the end of every session, update `Status`. Keep the difference between "option chosen" and "design approved" visible in `Last done`.

## The round for each layer

### 1. Survey the layer and present options

Read every component in the layer. Do not judge the layer from a few representative files. If something is unread, say so and make no claim about it.

Also look a little into the layer below. Seeing how this layer's components are used and implemented one level down tells you whether a design here will hold when you get there. The options you present are still for this layer.

When what you see below forces a choice between two things, ask the user to choose. Give your recommendation, based on design principles and on which choice has the better tradeoff.

Understand the layer in the context of the product's purpose and the designs already approved above it. Start from the candidate moves noted in `survey`, and look for more with `moves.md`.

**Ask where this layer is heading.** Some directions only the user knows: a market about to open, a new kind of customer, a part that will stay still for years. After reading the layer, show the user what the repository already says about its direction: plans, half-built features, TODOs, change patterns in the history. Then ask, one question at a time, how this layer will grow: what there will be more of, what new kind of thing is coming, what will not change. Keep each question concrete to this layer, such as "will there be more routes, or new kinds of ticket?", not a general question about the roadmap. The answers decide how each part of the design grows.

Organise your thinking around three questions.

**What is used together.** Code is not furniture at rest. Agents look for it, take it out, change it and leave it, and a structure that looks tidy at rest can make that work awkward. Before drawing options, map what moves together in this layer, from two sources in the repository: the path each reference task takes through real commits, and files that always change together in the history. For example, if every commit that adds a lesson type touches `views/`, `scoring/` and `progress/`, and only that lesson type's part of each, the lesson type is the unit that moves together, not the screen or the scoring rule.

Arranging by what is used together and arranging by kind, such as all screens in one folder and all scoring rules in another, each make different work cheap. This is a tradeoff to present to the user, not a rule. Arranged by use, the common tasks stay in one place: adding a lesson type happens in one folder. Arranged by kind, each kind stays consistent and work across one kind stays in one place: changing how every screen behaves offline happens in one folder, and the shared mechanics are not copied into every lesson type. For each option, show which work becomes cheaper and which becomes dearer, using the reference tasks and how often each kind of change appears in the history, and give your recommendation. Look first for a way to have both, as described under the options below. For example, each lesson type can keep its own rules and declare what it needs from the shared mechanics, while one shared component reads those declarations and serves every type: adding a type touches one folder, and the shared mechanics stay in one place. The new cost is the declaration itself, which must be designed and kept stable.

**Split or merge.** Put peer components side by side and look at where their responsibilities divide.

- Splitting gives clearer, more specialised responsibilities, but there are more components to manage.
- Merging gives fewer components and more reuse, but each component carries more and is more complex inside.

Show this tradeoff with the actual components in this layer. Judge a merge by the redundancy it removes and the capability it keeps. Fewer classes can simply move the complexity into one large class. If a shared definition needs many branches for individual callers, the common part has probably been drawn in the wrong place.

**Coordination between peers.** Prefer peers that do not depend on each other. Using a combo box should not require pulling in the button class.

- For each dependency between peers, say why it exists, how it could be reduced or removed, and what keeping it costs and gains.
- When peers must coordinate, put the coordination in the nearest component that uses them and owns their shared work. Example: a `Window` holds a `ComboBox` and a `Label`. The combo box reports a change; the window decides what to update and calls the label. Neither control knows the other exists. If the coordination belongs to one panel, the panel coordinates, not the whole window.
- If a coordinating component grows too large, apply split or merge to it.

Weigh the three questions together. Splitting into classes that must always be used together adds no real independence. Merging everything can hide the tangle inside. Where tidiness at rest and convenience in use pull apart, show both sides in the tradeoff. Settle how the peers are organised before going inside any one of them.

Then present the options:

- Each option has its tradeoff. On the benefit side, name concrete work that becomes cheaper, grounded in what the repository shows: half-built features, TODOs, plans, change patterns that repeat in the history. Mark your own extra hopes as expectations.
- Walk each option through the reference tasks from `survey` that this layer touches. Say where a new agent would go and what it would copy, and compare that with the right way under this option: the shared definition used, the layers respected, data kept with its owner. A shortcut being handier than the right way is normal and is not a fault of the option. The option's job is to make the right way easy to find, through names, entry notes and the place that shows how to copy. Do not design guards against shortcuts here; `checkup` proposes guards later, where agents are seen taking a shortcut often. Count it as a weakness only when the right way itself is seriously inconvenient, such as adding one event by editing ten places in a fixed ritual. The number of places an agent must read, today and under the option, is one line of the tradeoff, not the goal.
- Before presenting any tradeoff as unavoidable, check whether the conflict is real. Often a way exists to have both sides: separating the shared part out, reversing which side controls the other, or adding a party in between. For example, a food delivery app weighing delivery fees computed on the server, with one owner for the rule, against computed in the app, so the price shows the moment the customer drags the pin, can have both: the server publishes the fee rule as a table, the app uses that table to show a price at once, and the server computes again when the order is placed. Such a way always brings a new cost of its own, here a versioned table and a price marked as provisional, so present it as an option with that cost. If you find none, say that you looked and found none; do not invent one.
- When convenience and a good principle cannot both be had, the principle comes first. If keeping it causes serious inconvenience, first look for a design that keeps the principle with less inconvenience. If there is none, present relaxing it as an explicit option: which principle, where, what the inconvenience is, and what would make it worth revisiting, such as a change in the platform or in the load that caused the inconvenience.
- Every proposed shared definition has its complete list of places that will use it. For each place, note anything that does not fit yet.
- Include one bold option: what this layer would look like if rebuilt today with everything now known.
- Say which option you recommend and why.

Use the components under discussion as evidence. Do not turn this into a generic checklist of criteria.

### 2. Record the choice and design the layer

When the user chooses, record the choice and the reasons. If you believe the choice will harm the product, say so once with your reasons, then respect it and record your disagreement.

Then think the design through and present it for this layer only:

- customer and operational commitments from survey for this layer, including valued quirks, compatibility and measurable limits where relevant. Review changes with `product-ops` and carry unresolved decisions forward explicitly;
- the target structure: components kept, merged, split, added or removed;
- for each component: its responsibility, its contract, and the conventions it follows;
- names taken from the glossary. Where a name in the code differs from the team's term, or one word carries two meanings, the design renames it;
- counts given as definitions and instances separately;
- for each reference task this layer touches, its zone: the paths where its changes go. Aim for each task to sit within one zone. Make the boundary between zones an interface in its own file, with contract tests on its behaviour. A change inside a zone that keeps the contract then cannot break another zone, and the self-check loop can tell from paths alone when a change touches a boundary;
- how the layer grows, following the direction the user gave. A new case of an existing kind follows the designed unit of growth. Completing or correcting an existing responsibility may change the unit that owns it; assess whether it takes on another responsibility, rather than treating every added branch, field or method as a mistake. For each place that will grow, name its unit of growth: what one new case is and where it goes. It can be a folder, a file, a function, a class or a row in a table. For example, a bus ticket app about to open routes to Laos and Cambodia grows by one subfolder per route and one fare rule per region, instead of branches by province inside one fare function. Where the user says a part will stay still, design no extension point for it;
- the part of the folder tree this layer adds. For each folder: what it holds, which zone it belongs to, and how it grows: its unit of growth with a named model, or no growth. The tree is the most concrete picture of the design, the one the user can read in a minute and the first thing an agent sees, so use it to build a shared understanding with the user. Propose each folder's role and growth yourself; the user reads the tree and corrects it. The tree grows layer by layer from the top, and the user approves this part of it together with the layer design. For example:

  ```
  booking/                booking; zone booking
    services/             one subfolder per service; model: services/haircut/
      haircut/
      shave/
    stylist-calendar/     stylists' working hours; no growth
  reminders/              reminders; zone reminders; reads what each service declares
  ```
- the capabilities that must be preserved;
- the components likely to need upgrading or replacing later, and for those components only, an interface with its behaviour contract: error handling, ordering of results and side effects, not only names and types. An implementation that meets the same contract can then be swapped in without changing its callers. This does not need an `interface` keyword: in languages without one, use the simplest means that fits, such as an agreed set of functions or methods written down next to the code, a base class, or a duck-typed convention;
- what must be checked when you reach the layers below;
- notes to yourself for `supervise`: the contracts most likely to be implemented wrongly, the edge cases that worry you, and how you would check each one. You understand this design best right now, and the session that reviews the milestone will know only what you write here;
- any change this needs in another layer's interface or responsibilities, stated for the user to review.

Anything the design would remove goes to the user as a question first.

### 3. Discuss and approve

If the user has agreed to it, let the future agent read the design first, as described below, and bring its reading to the user together with the design.

The user reviews the design, asks for changes or approves it. Choosing a direction did not approve the design. Approving the design does not permit changing the product.

#### The future agent's voice

The agents that will work in the new codebase are the people this restructure is for, and none of them is in the room. You cannot speak for them: you have spent sessions with the user and know too much to see what the written design leaves out. With the user's permission, give them a voice: a new subagent that reads the design as a newcomer would.

- **What it reads:** only this layer's design in the record, including the folder tree, the `Grows` lines, the zones and the contracts, and the code in the repositories. Never the conversation with the user. Its independence lies there.
- **What it does:** says in its own words what the design proposes; walks each reference task this layer touches on the design, saying which folder it would enter, which model it would copy and what unit it would add; and names where it got lost and what a newcomer would ask.
- **What it does not do:** judge the design choices. That belongs to the user and to second opinions from reviewers the user chooses, as described in `SKILL.md`.

Give its reading to the user as it is, without selecting from it. Answer each point: what you agree with and what that changes in the design, and what you disagree with and why. Ask the user to compare its reading with their own understanding of the design. Where the three readings differ, the design is not yet understood the same way by all, and that is the thing to settle before approval.

If a new subagent cannot be created, say so and continue without it. Do not read the design yourself in its place; that would be the designer checking its own work again.

### 4. Move to the next layer

Record the approved design and use it as the basis for the next layer. Set `Current position` to the next layer.

## When something does not fit

- Avoid reopening approved designs. If a lower layer runs into a problem with a design approved above, first look for a solution within the current layer. Propose reopening the approved design only when doing so brings real value. In that case, bring it to the user with the evidence and your recommendation. Never change an approved design yourself.
- If the deeper reading shows the layer framework itself does not fit, propose the adjustment to the user with its reasons.

## Write to the record for each layer

- current state and goals;
- the direction of this layer: what the repository shows and what the user said about how it will grow;
- the map of what is used together in this layer, with the commits and history signals it rests on;
- options with tradeoffs, and your recommendation;
- the choice, the reasons, and any disagreement;
- the approved design, including the zones, their boundary files, and this layer's part of the folder tree;
- capabilities to preserve;
- the walk-through of each reference task this layer touches, and any principle relaxed, with where, why, and when to revisit it;
- points to check in lower layers;
- the designer's notes for `supervise`, kept next to the approved design;
- the future agent's reading, if there was one, with your answer to each point and what it changed.

## Overall review

After the last layer, review the whole design before asking for overall approval:

- how the layers relate to each other;
- each reference task walked from start to end through all the approved layers, not layer by layer: where an agent goes, what it changes, and whether what it changes together sits together, within one zone. A walk cut by layers can make every piece look fine while the whole task is awkward. Walk it on the whole folder tree, so the user can see which folders each task enters and what it copies;
- that every capability that must be preserved is still covered;
- dependencies the design introduces;
- the effect on the product as a whole, including work to read, maintain, test and review the proposed structure. Walk a common change through all of it. Simplify duplicate steps or automate routine work while preserving the protection;
- whether the expected gains still justify that effort and each customer or operational commitment has an agreed outcome and a way to verify it. Resolve open behaviour decisions before approval.

If the user has agreed to the future agent's voice, let it read the whole design and walk every reference task from start to end on the whole folder tree before you present.

Present the whole picture to the user. Before the user approves the whole design, encourage a second opinion, as described in `SKILL.md`.

## Done when

The user approves the whole design. The approved folder tree becomes the folder map in the record, the input to `plan`. Ask the user to move to `plan`, then set `Status` to `Stage: plan`.
