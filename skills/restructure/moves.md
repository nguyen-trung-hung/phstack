# Restructuring moves

Moves you are invited to look for during `survey` and `consult`. Each one names a situation in the code, what it costs end users or AI coding agents, and what you are invited to find and propose.

This is a source of ideas, not a checklist. Skip moves that do not fit the product, and propose moves this file does not list.

Every move you bring to the user is an option. It comes with its tradeoff and your recommendation. When a move would remove something, ask the user before removing it.

## Condense to one proven definition

### Same behaviour under different names

- **Situation:** components do the same work under different names. Duplicates with similar names are usually spotted and merged early. The ones left tend to have different names, like `RoomList`, `TableBrowser` and `LobbyView`, which all list joinable tables.
- **Cost:** the same fix or feature has to be made several times, and an agent searching one name never finds the others.
- **Invited to:** compare what components do, not what they are called. Use commit history too: files far apart that always change together often implement the same thing.

### Complete usage list for each shared definition

- **Situation:** a proposed shared definition leaves out a place that should use it, or a place handles business behaviour or real situations that the shared definition does not. A weaker copy may hold a fix added after a real incident that the chosen one never needed.
- **Cost:** the missed place becomes an obstacle during execution, and behaviour the product relies on is lost when the place moves onto the shared definition.
- **Invited to:** attach to every proposed shared definition the complete list of places that will move onto it. For each place, list the business behaviour and the situations it handles that the shared definition does not, found in the code and in its history of bug fixes. The question for each is not whether to carry its code over, but whether the situation still occurs under the shared definition. Sometimes the better code already rules it out, and the fix is no longer needed. Where it still occurs, the shared definition takes on handling for it, with a test. Decide yourself when the code shows clearly that the situation is ruled out. Ask the user when your conclusion rests on a guess about the business, or when you are unsure the situation still matters to the product.

### Well-solved code in obscure places

- **Situation:** a clever solution sits in a rarely visited part of the code, and even the owner may not know its value.
- **Cost:** the rest of the product keeps solving the same problem less well.
- **Invited to:** propose promoting it to serve the whole product.

### Code that could be data

- **Situation:** forty event popups differ only in content.
- **Cost:** every new popup needs a programmer. Going further than "one class, forty instances" means an operator adds the forty-first with a config file.
- **Invited to:** find code that could become data. This changes who on the team can do what.

### Code the platform already provides

- **Situation:** the product maintains its own scheduler, tweening or config reader, while the platform or a well-maintained library already offers a better one.
- **Cost:** the team maintains code that is not part of what makes the product distinct.
- **Invited to:** use your knowledge of platforms and libraries to point these out, so the team keeps only the code that makes the product itself.

### Overlapping libraries and mechanisms

- **Situation:** two networking libraries, three ways to handle dates, both callbacks and coroutines for the same kind of waiting.
- **Cost:** each one is more to learn, update and ship, and an agent cannot tell which to use.
- **Invited to:** list every set of overlapping tools and advise which one to keep.

### Cross-cutting concerns implemented per feature

- **Situation:** every feature builds its own loading screen, disconnect handling, retries and logging. These sit inside each component, so comparing components side by side does not reveal them.
- **Cost:** behaviour differs from screen to screen, and fixes must be repeated in each feature.
- **Invited to:** look inside components to find them and propose one shared service per concern.

### Duplicate and unused assets

- **Situation:** near-identical buttons drawn several times, copies of the same sound, files nothing references.
- **Cost:** a larger install, which users notice immediately, and more files for agents to sort through.
- **Invited to:** compare thousands of files to find these. Ask before removing anything, and suggest a practice that prevents new duplicates.

## Remove what no longer has a reason to exist

### Pass-through layers

- **Situation:** "manager" or "helper" classes whose every method just calls another class without making any decision.
- **Cost:** a longer path from request to the code that does the work, and more files for an agent to read.
- **Invited to:** point these out and propose removing them.

### Changes that need edits in many places

- **Situation:** adding one item type means touching the ID table, the factory registration, branches in three `switch` statements and the config.
- **Cost:** no step is hard, but forgetting any one is a bug, and an agent has no way to know the full list.
- **Invited to:** find these change patterns and propose a structure where adding something happens in one place.

### Code whose reason has expired

- **Situation:** feature flags permanently on, finished experiments with both branches still present, compatibility code for versions nobody runs, migrations from old data formats.
- **Cost:** dead branches that agents must read and keep consistent.
- **Invited to:** find code whose reason to exist has ended, and suggest giving new flags an expiry date when they are created. Always ask the user before removing any of it.

### Unreachable code

- **Situation:** components still built and maintained that no path from the product's entry points reaches.
- **Cost:** maintenance and reading effort spent on code that does nothing.
- **Invited to:** trace from the entry points to see what is really reached, and report the list. Ask before removing, because some things are reached by name at runtime and reading the code will not show it.

## Make responsibilities and boundaries clear

### Single owner for each piece of data

- **Situation:** the player's gold lives in three objects synced by hand.
- **Cost:** two screens can show two different amounts.
- **Invited to:** find competing owners of the same data and propose one authoritative source. Copies such as caches, snapshots and display data may remain, with a clear role and update policy.

### Business values in one place

- **Situation:** business numbers are hard-coded in many places, such as a 30-second cooldown, a 500-gold reward, or 5 tries a day.
- **Cost:** nobody can see all the rules at once, and changing one means finding every copy.
- **Invited to:** gather them into one policy table, so the product owner reads all of the product's rules on one page and changes each one in one place.

### Undocumented assumptions

- **Situation:** code that only works when called in a certain order, or that relies on unrecorded assumptions. Examples: one thing must be initialised before another, or a list passed in must already be sorted.
- **Cost:** an agent that does not know the assumption calls it the wrong way and introduces a bug.
- **Invited to:** find these assumptions and propose a structure that makes misuse impossible. If that is not possible, write the assumption down as a contract.

### Code split by the order it runs

- **Situation:** code divided by steps of execution, such as load, validate, transform and save, each in its own folder. Every step knows part of the business rules, so one rule is spread across all the steps. For example, a claims system has `ingest/`, `validate/`, `enrich/` and `export/`; adding dental claims means reading the dental form in one, checking dental limits in another, looking up procedure codes in a third and writing the payer file in the fourth. Each folder looks tidy, so the structure seems fine at rest.
- **Cost:** adding one kind of business item means editing every step, and an agent changing one step does not see what the others assume.
- **Invited to:** walk the reference tasks through the structure, and look in the history for files in different steps that always change together for one business item. Propose grouping by business knowledge: each business item keeps its rules in one place, and the steps call into it. The order code runs in does not decide who owns it.

### Calls that skip a layer

- **Situation:** UI calling the network or storage directly, skipping the business layer.
- **Cost:** the layering is true only on paper, and an agent cannot rely on it.
- **Invited to:** map these calls. The user decides whether to route them through the proper layer or to accept them as official paths.

### Members that are public but used only internally

- **Situation:** almost every method and field is public, so any code can change another component's state.
- **Cost:** any change may break an unknown caller.
- **Invited to:** count exactly what is public but only used internally, and propose making it private. This is safe because nothing outside uses it yet. Afterwards each component only has to keep the promises it really makes.

### Misplaced inheritance

- **Situation:** a subclass that overrides most of its parent, or disables most of what it inherits.
- **Cost:** the class hierarchy suggests a relationship that does not exist.
- **Invited to:** find these relationships and propose the right place for each class.

### Global events and global state

- **Situation:** global events and global variables that any code can send, read or change.
- **Cost:** changing one sender has unknown effects, and an agent cannot see who depends on what.
- **Invited to:** trace who sends and who listens for each event, and propose which ones should become direct connections between exactly two parties. If an event has listeners but no sender left, report it for the user to decide.

### A class everything depends on

- **Situation:** a class that nearly every component calls, carrying many unrelated responsibilities.
- **Cost:** any change to it is a risk to the whole product, and an agent must read all of it to change any part.
- **Invited to:** measure how many places depend on it and what it carries, then propose moving each responsibility to its proper place.

## Make the codebase work for AI coding agents

### Everything a task needs, close together

- **Situation:** a common task requires reading many scattered places.
- **Cost:** the agent's limited context fills before it understands enough to act.
- **Invited to:** for the reference tasks chosen in `survey`, the kinds of work the team does again and again, count how many places an agent must read to understand enough to act. Put that count, before and after, in the tradeoff of each option. It is one line of the tradeoff, not the goal: fewer places reached by breaking a good principle is not an improvement.

### Names, layout and entry notes

- **Situation:** agents find their way by searching names and following folders.
- **Cost:** names that do not say what things do, or folders not organised by business purpose, send an agent to the wrong place.
- **Invited to:** propose names, folder layout, and a short note at the entry of each part in the target design. The note says what this part does, what it does not do, and where to add new work. Use the names the team already uses.

### Fast checks agents can run themselves

- **Situation:** after a change, only builds, tests and checks the agent can run itself tell it whether something broke.
- **Cost:** a slow check, or one that needs a manual run of the app, leaves the agent unsure whether its work is correct.
- **Invited to:** see what self-check each common task has today, and propose building or shortening those loops as part of the target structure. A fast check that points at the broken spot lets an agent correct itself.

### Parallel work without conflicts

- **Situation:** a central registry or shared constants file that every feature must edit.
- **Cost:** several agents adding features in parallel all edit the same file and conflict.
- **Invited to:** find these choke points and propose a structure where independent work lives in independent places, so the user can run many tasks at once.

### Wiring that search cannot find

- **Situation:** functions called through strings built at runtime, buttons in editor scene files bound to functions by name, configuration kept on an admin page outside the repository.
- **Cost:** an agent searching by name finds no caller, then edits the wrong thing or concludes the code is unused.
- **Invited to:** list this wiring and propose turning it into text that search can find, or at least noting it next to the place being called.

### Leftover code in the old style

- **Situation:** one place has moved to the shared definition while nine still use the old way.
- **Cost:** agents copy the nearest code, so they learn from the nine.
- **Invited to:** pick, for each kind of work, one place that best shows the right way to copy. In the migration order, put first the places that would teach the wrong way the most if left half-done.

### Trust boundaries and outdated dependencies

- **Situation:** untrusted external inputs flow straight into core business logic without clear validation/authorization boundaries, or legacy packages with known vulnerabilities or abandoned maintenance are carried over by habit.
- **Cost:** future agents copy unsafe patterns across new features and preserve preventable security debt.
- **Invited to:** use "nothing comes over by default" to establish clean trust boundaries at entry points and replace or drop unmaintained, vulnerable dependencies rather than migrating them blindly.

## Use the product's history and direction

### Signals from commit history

- **Situation:** history shows files that always change together, code patched again and again, and parts rewritten and then immediately fixed again.
- **Cost:** none by itself. It is evidence that the current code does not show.
- **Invited to:** use history as evidence for the moves above. It lives in the repository, so it is part of surveying code and docs.

### Structure for the next stage of the product

- **Situation:** plans, half-built features and recent direction show where the product is heading. For example, the team may be starting a second game on the same codebase.
- **Cost:** a structure that fits only today's product makes that next step expensive.
- **Invited to:** propose structure that is ready for it. In the example, the shared definitions could become the base for a whole family of games.
