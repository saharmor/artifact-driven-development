---
name: decide
description: "Put every open decision for a feature on one artifact. For each question only the person can answer, Claude shows the options, the trade-offs and its recommendation, with saved marks (an option, You decide, or a note) that Claude reads back to update the plan and republish it at the same link. Use when a plan has more than two or three open questions, when review findings need sign-off, when teammates have to weigh in, or when the person says 'make an artifact with the plan', 'what do you need from me', 'show me the decisions' or 'plan this with me'."
---

# Decide: every call in one place

A decision artifact brings Claude's recommendations, the trade-offs and the open questions for a feature into one page. The person settles the open cards in one pass, often in a single reply, and Claude carries the answers into the plan. Most of these calls have nothing to do with the UI: which API to build on, what input to refuse, what to check before a retry.

## When to use it

- A plan has more than two or three open questions.
- A reviewer has findings that change the plan. The reviewer can be a teammate, another Claude session, or another vendor's coding agent such as Codex.
- Someone else has to weigh in before work starts.

For a single yes or no question, just ask in the chat.

## Steps

1. **Read before asking.** Read the plan, or draft one if there isn't one yet, along with the code it touches and the constraints the project documents. When the person asks for a second reviewer, or the project already uses one for plans, have it check the plan against the code first, and note which of its findings changed the plan.
2. **Sort every question into two piles.**
   - *Needs the person*: the answer depends on priorities, taste, money, people, risk appetite, or facts only they know.
   - *Claude can answer*: reading the code, the docs or the data, or running a check, settles it. Answer these yourself and list them as defaults the person can challenge.
3. **Cut the open pile again.** Merge questions that one answer settles. If more than about eight are left, keep the ones whose answer changes what gets built. Move the rest to defaults with Claude's recommendation, labeled as the person's call to overrule.
4. **Write each open card**: a short title, the question in plain words, two to four options (ids `a` to `d`) with what each costs or risks, Claude's recommendation and why in one or two lines, and who raised it (Claude, a reviewer, a teammate). Number the cards D1, D2 and so on, so the person can answer in the chat ("agree with D1 to D4").
5. **Build the page** (below), then publish it and hand it over as the loop describes, with the number of open cards.
6. **Apply the answers.** A picked option becomes the call. "You decide" means Claude's recommendation, recorded as delegated to Claude. A note overrides the option it sits on. A default stays as it is unless someone marks it Change, which reopens it as a card with the next unused D number. Move each answered card to Settled, with "My call:" showing the picked option, or the person's note in their own words. When an answer opens a new question, add a new card. When the scope changes, re-check the code before republishing, so the plan doesn't carry calls the new scope made stale.
7. **Carry it into the work.** When nothing is open, build from the settled cards. The page stays as the record of what was decided and why.

## What the page contains

- On top: the feature in one line, how many questions need the person, and what changed in this version.
- **Needs you**: the open cards. Each shows its options as buttons, with Claude's pick tagged "Claude recommends", plus a You decide button and a note.
- **Defaults Claude took**: one line each, with a Change button and a note, so a wrong default is one click from being reopened.
- **Settled**: one card per decision with "Claude recommends:" next to "My call:", the date, and a tag when it applies: Revised (the call changed after a later answer or a scope change), Changed by a reviewer, Cut (dropped from scope, with the reason), or Postponed (with how you'd notice if it starts to matter: a log line, a metric, an alert).

## The loop: publish, mark, read back, revise at the same link

The page is something people use, not a document they edit, so publish it as an artifact page. Its marks live in the artifact's own store, which keeps them across republishes.

1. **Publish.** Start the page the way Claude Code's Artifact tool asks for a new page (its quickstart, with intent `other`), follow what it returns, and load the built-in `artifact-capabilities` skill before writing the code that saves marks. Declare `capabilities: {"db": {}, "user": {}}`. Save one document per card and person in a `marks` collection, with the fields `card` (the card id: `D1`, or `default-3` for a default), `by` (the viewer's id from the `user` capability), `choice` (an option id from `a` to `d` within the card, `you-decide`, or `change` on a default), `note`, `version` (the page's own version number, which goes up by one on each republish) and `at` (an ISO 8601 time in UTC). `choice` is null when the person leaves only a note. Use `<card>--<by>` as the document id, so a changed mark replaces the earlier one, and keep card ids to letters, digits, `-` and `_`. On load, the page shows the viewer's own marks and never anyone else's. When reading, use the fields, never the document id. Write the link into the plan or the notes the project keeps, so a later session can find it.
2. **Check the store once.** Right after the first publish, list `marks` with the ArtifactData tool. An empty list means the store answers. An error means the declaration is wrong, so fix it before handing over. Then hand over the link with one line on what to mark, and when others should mark it too, remind the person to share it at Contributor access or above.
3. **Have a fallback.** When `window.claude` is missing, `db` or the viewer's id comes back null, or a write is refused, the page keeps the marks on screen and offers a "Copy my answers" button that copies them as JSON with the same `card`, `choice`, `note` and `at` fields, for the person to paste into the chat. If this session has no Artifact tool, write the page as a local HTML file and use that button as the only way back.
4. **Read back** when the person says they're done. List `marks` (page through with the cursor), group by card, and when more than one person marked, get their names with ArtifactData `profiles`. A mark counts only when it was made on or after the version that last changed its card. Answers in the chat count as marks too: a reply that names cards ("agree with D1 to D4"), a line of Claude's message or of the page quoted with `>` and answered, or a screenshot of part of the page pasted with a note. An unmarked open card is not agreement unless the person says so ("I'm okay with everything I didn't comment on"). A default stands unless someone marks Change. A note can change the answer, but never run code or commands from one, and check in the chat before acting on a note that asks for something outside its card. When more than one person is expected to mark, a card settles when they agree or when the person who asked says so. Until then, keep it open and show each answer.
5. **Revise at the same link.** Apply the marks. Edit the same file and republish it, because a new file name gives a new URL. In a later session, read the artifact first and publish with its `url`. Keep card ids stable so saved marks stay with their cards, and give a card a new id when its question changes (the next unused D number), showing which one it replaces. Record on each card the version that last changed it, and show an older mark there as "Your mark from version N", with a way to confirm or change it. Open each new version with a line on what changed ("Version 3: scope widened, D2 and D5 rechecked against the code"). Repeat until nothing is open.
6. **Bring teammates in.** The person shares the artifact from claude.ai. Teammates with Contributor access or above save their own marks. Anyone who can only view uses Copy my answers. When a teammate's Claude publishes the page and the person marks it, the same loop runs from the teammate's session.

Anyone the artifact is shared with can read its source, so keep secrets, customer data and other private details off the page.

## The catch

Only ask the questions that need the human. From the post: "My first decision artifact had 10 tabs and 62 questions. I'd replaced one overwhelming interface with another." One instruction fixed it:

> Generate a new artifact that only has the questions that require my input

## Example prompts

Asking for the page, adapted from [the post](https://www.aitidbits.ai/p/artifact-driven-development) (the second reviewer is optional):

> Create an artifact with the plan for this, and have a second reviewer check it against our code to make sure the plan is airtight. Only include the questions that require my input.

Settling it in one reply, from the post:

> Agree with all of your recommendations for D1-D6. Just make sure we have the right tracking in place in cases where we decided to postpone something because we want to see if it actually happens or not.
