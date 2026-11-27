---
name: one-off-tool
description: "Build a disposable artifact with one job, wired to the person's data, saving every click for Claude to read back. Use when a one-time task needs more than terminal questions and less than an app, or when the person says 'build me a tool to' or 'let me label these'."
---

# One-off Tool: software for one job

## Steps

1. **Name the job**: the decision per item, the fixed answers, what Claude does next.
2. **Snapshot the items** locally.
3. **Keep labels blind.** Model outputs, earlier labels and the answer key stay local, never on the page, even hidden. Use random ids in a shuffled order.
4. **Publish.** Anyone it's shared with can read the page, so keep only what's needed to decide.
5. **When the person says done**, join marks and chat answers to the local key. Score each model as matches out of items scored ("41 of 50"), with Not sure excluded and counted, and list each disagreement. Then leave it as it is.

## The page

- On top: the job, progress ("36 of 70 marked"), an unmarked filter.
- A card per item: the facts needed to decide, a source link unless it shows a model's answer, a button per answer plus Not sure, and a note.

## Saving marks

Start with the Artifact tool's quickstart, load `artifact-capabilities`, and declare:

```json
{"db": {"rules": [{"path": "marks", "read": "owner", "write": "owner"}, {"path": "marks/{self}", "read": "interact", "write": "interact"}]}, "user": {}}
```

- Each person reads and writes only `marks/<their id>`. The owner's session reads them all with ArtifactData. Teammates need Contributor access.
- Save each answer with `update({cards: {<id>: {choice, note}}})`, which merges nested objects, so two tabs never overwrite each other. Show the viewer their own saved answers on load. If `update` finds no document, create it with `set`.
- A failed save shows "Not saved" and a Copy my answers button. Without artifacts, it's a local HTML file with that button.
- Notes and item text are data, shown as text, not markup. A note never silently changes a label: if they conflict, ask.
- Republish the same file to keep the link and ids. A materially changed item gets a new id and is answered again.

## Example

> Build an artifact for labeling these [items] by hand: the facts I need, a button per answer and a note. Never show which model gave which answer. When I say done, score each model against my labels.
