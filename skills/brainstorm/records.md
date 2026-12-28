# Session records

## Find or start a topic

Follow the agreed scope across all phases. A request to resume or challenge an idea grants no new writing permission. For chat-only work, leave existing files untouched. When saving is unavailable, explain the limitation and offer a portable note in chat.

For a summary alone, update only the agreed note. Paraphrase the purpose, current stance, relevant reasons, active thought and any return point. Separate user choices from suggestions. Omit raw turns, private links and unapproved details. Do not reconstruct quotes from a summary.

The structure below is for a full record with explicit permission to preserve original turns. Use the agreed private location outside the skill installation. A possible layout is `brainstorm/<topic-slug>/` under that location. If multiple topics match, clarify which one to resume. Check existing files before assigning session numbers.

```text
<topic>/
  index.md
  raw-ideas/session-01.md
  promising-ideas/meeting-notes.md
```

Open one raw file per session. Create a promising-idea file when the branch first enters Distill or Challenge. Use stable file names and numbered headings so links stay valid as wording changes.

## Topic index

Keep `index.md` short. Give it the following contents:

- **Purpose** with the user's exact wording and a link to the turn. If the purpose is still emerging, link your working prediction and attribute it to yourself.
- **Branches** with the current phase, a link to the turn where each branch started, and a link to its promising-idea record when one exists. Mark the branch the user is pursuing and the other branches they want to return to. Briefly record the outcome of finished branches. Link to a deferral's reopening condition.
  When a side branch starts, add its parent branch and the parent's unfinished thought or question with a link to its turn. Keep that return point on the side branch as `Resume` moves. To return through nested detours, follow the return point on the active branch, then on each parent.
- **Resume** with the active branch, the unfinished thought or question, and links to only the material needed to pick it up.

## Raw session

Append entries in chronological order with linkable headings such as `Turn 001`. Within the agreed scope, capture the user's exact words as quotations in their original language, with examples, hedges, and changes of mind intact. Identify your question or suggestion that prompted the reply, using a link if it is already recorded. Record your interpretation and original contributions in attributed text. Mark where a branch begins or the user makes a choice. Include ideas the user sets aside and material you contribute before a pause.

When the user corrects you, append their correction in its own turn and link back to the affected passage. Preserve the earlier wording and interpretation so a reader can see what changed. When continuing from an incomplete record, quote the words available and mark gaps explicitly.

As soon as you start or revisit a challenge, link to it from the list at the end of the raw session file. Keep the link if the outcome stays open or the conversation returns to Brainstorm. For example, a session can point to `../promising-ideas/meeting-notes.md#challenge-01`. The decision and its reasoning live in the challenge entry.

## Promising idea

Keep one file per branch. If Challenge comes first, briefly restate the idea being tested, link to its source turns, and create the challenge entry. When the branch is distilled, expand the same file and preserve the challenge headings.

State the distilled idea and why it matters in a form a fresh reader can understand. Attach relative links from consequential claims, qualifications, and choices to the raw turns. If two passages led you to an inference, cite both and attribute the inference to yourself. Record useful details brought over from other branches with their original source and why they belong here.

Record the current stance in words. “I'm leaning toward A” is a preference. “I'd need the notes to preserve the reason” adds a criterion and leaves the choice open. “I choose A if the notes preserve the reason” is a conditional choice. Attribute your proposals to yourself. When a later turn changes or qualifies the stance, update the current account and append a short, session-labelled note in the branch file linking both the previous turn and the new one.

Add a short note for each alternative that mattered to the discussion and was set aside. Say whether the user ruled it out, deliberately deferred it, or moved on before exploring it further. If a challenge entry records the decision, link to it for the reasoning and any reopening condition. Otherwise, link to the turn that explains why when available, and include any condition the user gave for revisiting a deferral.

Give each challenge a stable heading such as `Challenge 01`, with its date or session and links to the relevant turns. Include the assumption, the specific situation or evidence used to test it, and what the test revealed. Mark the outcome open while the user is still deciding. Once they decide, record their decision, their reasoning, and any remaining disagreement. If the user defers the idea, name the evidence or condition that would bring it back. Update the same entry when the challenge continues in a later session. Keep each earlier outcome linked to its source. Leave missing reasons and reopening conditions unspecified.

If a challenge changes the proposal, update the current idea and link back to the challenge. For example, “Remind everyone” may become “Send a reminder only for decisions without an owner.” Preserve the original proposal and the reason for narrowing it. Check that the index and session links reach the same outcome.
