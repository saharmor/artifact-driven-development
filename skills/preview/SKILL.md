---
name: preview
description: "Show a change people will see before Claude builds it: what happens today and throwaway prototypes, as videos or screens in one artifact with a measured number in every caption. Use when the person says 'show me first', 'preview it' or 'record a video of'."
---

# Preview: watch the feature before Claude builds it

## Steps

1. **Name the journey and the number** that tells options apart.
2. **Record today first** on a local build with made-up data and fake outside writes.
3. **Build two or three throwaway prototypes** and record each the same way, in the format asked for. Video means video. Screens only if asked, or if the format is open and nothing moves.
4. **Caption each with the measured number**: "6 of 7 details typed", never "a bit tedious".
5. **Publish, then read back** the marks and chat answers. The person's reply starts the plan, even over Claude's pick.

## The page

- On top: the journey, and what the number counts.
- A card per option (`today`, `a`, `b`): video or screens, caption, build cost and risk.
- Claude's pick and reason, labeled as Claude's.
- Each card: Pick this, Not this and a note, one pick at a time. A page-wide "None of these" note (`none`).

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

> before we plan anything, record a video of what happens today when [a user does X]. then build a couple of ways to handle it, with a video each. in each caption tell me [the number that matters]
