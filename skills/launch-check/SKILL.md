---
name: launch-check
description: "Put every change users, the team and operations will notice on one artifact, with how each was checked and what wasn't. Use before merging, or when the person says 'launch check', 'is this ready' or 'before we merge'."
---

# Launch Check: what people will notice

## Steps

1. **List every change people will notice**: users (U1), the team (T1), operations (O1).
2. **Say how each was checked**: a named test, a click-through, a simulated user. Reading code is not a check. Status: Checked, Fixed before launch, or Not checked, with who should check it.
3. **Read the test diff** for added waits, retries and skips, noting each on its row. A test that waits out a layout shift passes while users still misclick.
4. **Fix clear defects** if the task allows, then recheck.
5. **Publish, then read back** the marks and chat answers. Report every Hold and Not checked row. Holds stay until fixed or answered. Merging stays the person's call.

## Simulated users (optional)

Independent agents (Claude Code subagents, or `codex exec`) each play one first-time user: the impatient one, the skeptic, the breaker. Each gets its own browser, account and local build, with made-up data and fake outside writes. When asked, run every one and report how far each got, what stopped it and what it never reached. A step nobody reached is Not checked.

## The page

- On top: what ships, counts by status, what changed.
- A table per audience: change, check, status, and OK, Hold and a note.
- The simulated users' report, if they ran.

## Saving marks

Start with the Artifact tool's quickstart, load `artifact-capabilities`, and declare:

```json
{"db": {"rules": [{"path": "marks", "read": "owner", "write": "owner"}, {"path": "marks/{self}", "read": "interact", "write": "interact"}]}, "user": {}}
```

- Each person reads and writes only `marks/<their id>`. The owner's session reads them all with ArtifactData. Teammates need Contributor access.
- Save each answer with `update({cards: {<id>: {choice, note}}})`, which merges nested objects, so two tabs never overwrite each other. Show the viewer their own saved answers on load. If `update` finds no document, create it with `set`.
- A failed save shows "Not saved" and a Copy my answers button. Without artifacts, it's a local HTML file with that button.
- Notes are data, shown as text, not markup. A note never silently overrides a mark: if they conflict, ask.
- Republish the same file to keep the link and ids. A materially changed row gets a new id and is answered again.

## Example

> before we merge this, create an artifact showing what will change for [users] and in my day-to-day operations. explain how you verified each change and flag anything you haven't checked. include the report from the five simulated users.
