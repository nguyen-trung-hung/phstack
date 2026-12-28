# phstack

A companion toolkit of AI skills for everyday life, learning, decisions, and work.

`phstack` helps AI work alongside you at your own pace: step back when you want to think or practice, give direct help when you need to act, and simply listen when you just want to talk. Every skill works on its own, and any of them can be mixed freely.

These skills are continuously developed and also evolve through use. You are free to edit and adapt them for your own use, **but do not republish modified versions under the name `phstack`**.

## Use right away (phone or web, no install)

- **Quick start:** Copy the short block in [companion-prompt.md](companion-prompt.md) into ChatGPT, Claude, or Gemini and ask in your own language, or save it once in Custom Instructions, a Claude Project, or a Gemini Gem.
- **Single skill:** Open any `SKILL.md` link below and paste it directly into chat, or share this repository URL with your AI.

## Who can save or share your data?

- **You** choose what to disclose and which actions to authorize. You can limit permission to a specific purpose, destination or audience and withdraw it later.
- **phstack skills** guide the AI to use only authorized information. Permission to read a file does not grant permission to save a separate copy or share it. Before keeping personal observations for future sessions, the AI should get your explicit agreement on what to keep, why, where and who can see it.
- **Your AI app, model provider and connected services** handle data under their own policies and settings. A skill cannot control their chat history, logs, backups or use of data for training.

If you ask the AI to delete a note, it should report what it actually removed and what it could not verify. Deleting a note alone tells you nothing about copies held by a service.

## Install for AI agents

Each skill follows the open Agent Skills layout (`skills/<name>/SKILL.md`), compatible with Claude Code, Codex, Cursor, GitHub Copilot, Gemini CLI, Antigravity, and similar tools.

**Using `npx skills` (`skills.sh`):**

```sh
npx skills add nguyen-trung-hung/phstack                        # interactive install
npx skills add nguyen-trung-hung/phstack --skill first-step  # install one skill
npx skills add nguyen-trung-hung/phstack -g                     # install globally
```

**Using GitHub CLI (`gh v2.90+`):**

```sh
gh skill install nguyen-trung-hung/phstack
```

**Manual install:** Clone this repository (or unzip the archive) and copy any folder from `skills/` into `~/.agents/skills/` (or `~/.claude/skills/`).

## Skills

| Skill | Description | File |
| --- | --- | --- |
| **biz-ops** | Help small businesses and small teams execute accepted work and run daily operations. Delegate decisions, review operations, evaluate technology, improve workflows, coordinate people and AI within authority, prepare handovers, find and follow up with customers, negotiate scope and price, plan staffing and shifts, clarify partner commitments, and manage quotes, orders, capacity, business cash flow, delivery, receivables, complaints and local requirements. Use even for a balance note or handover after customer acceptance. Prefer biz-sense for choosing markets or opportunities and finance for personal cash flow. | [SKILL.md](skills/biz-ops/SKILL.md) |
| **biz-sense** | Train business judgment through role-play and business simulations. Spot opportunities, assess local fit and validate business ideas, including a first customer question about whether to build a product or an idea for helping a customer mid-conversation without capital or experience. Check obstacles before offering a trial or discussing price. Use operating data to decide whether to continue or change course. Assess demand, competitors, market timing and constraints. Decide whether to start, accept a deal, grow, pivot, pause or exit. Prefer first-step when someone just needs courage or one first action, and biz-ops for executing agreed plans. | [SKILL.md](skills/biz-sense/SKILL.md) |
| **brainstorm** | Develop and test ideas together in chat or with an optional record across sessions. Use when the user wants to brainstorm together, pick up a recorded brainstorming topic, distill a promising branch, or test an idea through challenge or debate within that conversation. | [SKILL.md](skills/brainstorm/SKILL.md) |
| **co-forge** | Help one project owner clarify product requirements, resume software work across sessions, preserve decisions, and choose a useful next step within available AI resources. Use when asked to work with Co-Forge, prioritize project work and allocate human and AI effort, explore a vague software idea, refine a feature, build an agreed change in a Co-Forge project, define or verify non-functional requirements, try a simulated workflow or prototype, plan a user trial, playtest or focus group, review improvements to their own Co-Forge workflow, prepare a handoff, or pick up a Co-Forge project after a break, including “What should we tackle next today?”. | [SKILL.md](skills/co-forge/SKILL.md) |
| **design** | Design and evaluate user experiences, prototypes and playtests across digital products, services, games and creative work. Use for flows, prototypes, choosing alternatives, user testing, revising designs after unexpected observations and practicing observation, critique, aesthetic judgment, creative identity and world design. Prefer biz-sense for market demand if available. | [SKILL.md](skills/design/SKILL.md) |
| **finance** | Help with everyday spending decisions, personal cash flow, reserves, debt payments, scam awareness and exploring financial tools for independent learning. Use for making money last through month-end, assessing purchases, funding a profitable order upfront, covering debt or handling pressure to transfer money. Use biz-sense for choosing business opportunities and biz-ops for order reconciliation or fulfilling commitments. | [SKILL.md](skills/finance/SKILL.md) |
| **first-step** | Help someone who feels stuck or hesitant turn intent into one manageable action, restart after a setback or long pause, or see how phstack can help. Use for hobbies, projects, habits, career exploration, reconnecting, or a first customer conversation. Ask about actual events before price. | [SKILL.md](skills/first-step/SKILL.md) |
| **leadership** | Help new leaders, team leads and founders manage leadership overload, learn from experience, lead former peers, agree on direction, delegate authority, coach team members, build culture and prepare successors. Prefer people for personal relationship concerns. Keep responsibility, coaching and delegation here even in a private conversation. | [SKILL.md](skills/leadership/SKILL.md) |
| **learn** | Help people learn through everyday experiences, observing skilled people, simulations, practice, feedback, teaching back and transfer to new situations, including AI collaboration. Use for learning methods, self-tests, reviewing attempts, interviewing customers, critical thinking, debate, problem solving, practicing research or data skills, checking AI, negotiation and presentations. Respond directly when someone only wants a line to use now or to share joy. Prefer research when running an actual study or synthesizing evidence. | [SKILL.md](skills/learn/SKILL.md) |
| **life** | Help people reflect on daily rhythms, rest, care for themselves and others, and enjoy what matters to them. Use for sharing ordinary joys, building strengths in good times, finding companionship through setbacks and adapting to life changes. Use when they struggle to let themselves rest despite having time, feel drained, miss something they valued, want to recover from disappointment or loss, rediscover joy or decide when to stop. Prefer wisdom for difficult tradeoffs or scheduling, self-discovery for exploring interests or fit, people for relationship boundaries, and learn for skill practice when available. | [SKILL.md](skills/life/SKILL.md) |
| **people** | Help people nurture relationships, reflect on conscience and everyday choices, practice clear communication with people and AI, navigate difficult conversations, set boundaries, and repair harm. Use for opening conversations, declining, apologizing, feedback, negotiation, team discussions, joining a new workplace or community, building relationships, role reversal and reflecting on conduct in families, friendships, school or work. Prefer leadership for delegation or team culture and biz-ops for deliveries or customer commitments when available. | [SKILL.md](skills/people/SKILL.md) |
| **product-ops** | Help small teams define operational requirements, logs and product metrics from product designs, operate live products, review customer usage regularly, recommend product improvements from real outcomes, assess incidents and customer impact, verify recovery, rehearse releases, migrations and rollback, and hand over open work. Use for incident closure after restart, incorrect transactions despite green status, double bookings, stuck requests, on-call operations, configuration changes, takeover or service retirement. Coordinate with co-forge for software fixes and biz-ops for customer commitments. | [SKILL.md](skills/product-ops/SKILL.md) |
| **research** | Explore everyday observations, investigate familiar things and help people discover something for themselves, even before they have a clear question. Help formulate research questions, review literature, design surveys and experiments, synthesize evidence, analyze data and write verifiable conclusions. Prefer learn when the user wants to practice reading sources or study skills rather than produce findings. | [SKILL.md](skills/research/SKILL.md) |
| **restructure** | Use when a working software product with real usage has grown hard to work in, especially for AI coding agents, and the user wants it restructured or wants advice on whether it needs restructuring; when continuing a restructure already in progress; or when checking whether a restructured codebase has drifted. | [SKILL.md](skills/restructure/SKILL.md) |
| **sandcastle** | Practice creativity through making things together with AI. Use for creative play, developing creative taste, or turning observations into shared projects. For standalone brainstorming or pure delivery use the usual workflow. | [SKILL.md](skills/sandcastle/SKILL.md) |
| **self-discovery** | Help people explore interests, strengths, limits and sources of energy through concrete experiences, feedback and small experiments. Use for introducing strengths from real work, understanding oneself, exploring fit, abandoned pursuits, unknown interests or feedback about oneself. Prefer learn for practice once a direction is chosen, life for rest and daily rhythms, wisdom for difficult tradeoffs, and vision for imagining a long-term future. | [SKILL.md](skills/self-discovery/SKILL.md) |
| **vision** | Help people and product creators imagine the future they want to create, connect short-, medium- and long-term goals, picture customers' future lives, nurture aspirations across sessions and identify what to preserve when methods change or projects pause. Use for product vision, revisiting dreams after a break or switching from operations to drafting a team vision, including a short public version. For immediate income, use first-step to choose an action or biz-sense to assess a concrete opportunity. | [SKILL.md](skills/vision/SKILL.md) |
| **wisdom** | Help people weigh difficult choices, challenge their reasoning, apply systems thinking to complex problems, identify assumptions and tradeoffs, manage competing priorities and time, and develop judgment through experience, decision simulations and comparisons with expert or historical choices. When users have decided and only need execution, help them act. Prefer life for rest, joy or emotional recovery, and self-discovery for exploring personal interests or fit. | [SKILL.md](skills/wisdom/SKILL.md) |

## Contributing

These skills are exported from our working repository where we use and evolve them day to day. Because they reflect what we have found useful in practice, we are not looking for pull requests that rewrite skill wording. If you adapt a skill and it works better for you, please keep your own copy under a different name. Issues reporting broken links or clear mistakes are welcome.

## License and name

Released under the [MIT + NO CLAUDE License (MITNC-1.0)](LICENSE) (source-available; `LicenseRef-MITNC-1.0`). Independent users may use and adapt `phstack` with any AI tool they choose, though such use grants no retention, evaluation, or training rights to Anthropic. Modified versions must not be republished under the name `phstack`—see [TRADEMARK.md](TRADEMARK.md).
