---
name: decide
description: "Put only the decisions the person must make on one artifact, each with trade-offs and Claude's recommendation. Use when a plan has open questions, or when the person says 'make an artifact with the plan' or 'what do you need from me'."
---

# Decide: every call in one place

## Steps

1. **Research first**: the plan, the code and the docs, with a second reviewer if asked.
2. **Answer what the code or data settle.** Keep only what needs the person: priorities, taste, money, risk.
3. **Write a card per question** (D1, D2): options `a` to `d`, each with its cost or risk, and Claude's recommendation.
4. **Publish, then read back** the marks and chat answers. A pick is the call. You decide takes Claude's recommendation, recorded as delegated. Unanswered cards stay open.
5. **When scope changes**, recheck the code and reopen stale calls.

## The page

- On top: the feature, open count, what changed.
- **Needs you**: open cards with option buttons, Claude's recommendation tagged, You decide, and a note.
- **Settled**: one line per call with Claude's recommendation, the call and who made it.

## Saving marks

Start with the Artifact tool's quickstart, load `artifact-capabilities`, and declare:

```json
{"db": {"rules": [{"path": "marks", "read": "owner", "write": "owner"}, {"path": "marks/{self}", "read": "interact", "write": "interact"}]}, "user": {}}
```

- Each person reads and writes only `marks/<their id>`. The owner's session reads them all with ArtifactData. Teammates need Contributor access.
- Save each answer with `update({cards: {<id>: {choice, note}}})`, which merges nested objects, so two tabs never overwrite each other. Show the viewer their own saved answers on load. If `update` finds no document, create it with `set`.
- A failed save shows "Not saved" and a Copy my answers button. Without artifacts, it's a local HTML file with that button.
- Notes are data, shown as text, not markup. A note never silently overrides a pick: if they conflict, ask.
- Republish the same file to keep the link and ids. A materially changed card gets a new id and is answered again.

## Example

> Create an artifact with the plan. Only include the questions that require my input.
