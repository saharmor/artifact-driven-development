# Artifact-Driven Development

Four Claude Code skills where Claude publishes an artifact for a feature, you and your team mark it, and Claude reads your marks back and revises it at the same link.

See it in action, with a demo you can try, at [artifactdriven.dev](https://artifactdriven.dev).

## Install

In Claude Code:

```
/plugin marketplace add saharmor/artifact-driven-development
/plugin install artifact-driven-development@artifact-driven-development
```

Then try it in a repo with a web app:

```
before we plan anything, record a video of what happens today when a new user signs up. then build a couple of ways to make it shorter, with a video each. in each caption tell me how many fields they fill in
```

You can also call a skill by name, such as `/artifact-driven-development:preview`, or copy one skill folder into `~/.claude/skills/` on its own.

## The skills

| Skill | Use it when | What Claude publishes |
| --- | --- | --- |
| **Preview** | Before you plan a change people will see | Videos or screens of today and two or three options, with a number in every caption |
| **Decide** | A plan has open questions | Only the questions that need you, each with trade-offs and Claude's recommendation |
| **Launch Check** | Before you merge or turn something on | Every change users, your team and your operations will notice, how each was checked, and what wasn't |
| **One-off Tool** | A one-time task needs its own interface | An artifact with one job, wired to your data, that saves every click for Claude to read back |

## What you need

- A Claude Code session with artifacts. Claude publishes each page there and reads your marks back from it. Without artifacts, Claude writes a local HTML file instead, and you copy your answers from it back into the chat.
- For Preview and Launch Check, a browser Claude can drive, such as Playwright.

The patterns come from [Artifact-Driven Development](https://www.aitidbits.ai/p/artifact-driven-development) on AI Tidbits, which walks through a real feature built this way. Start with Preview: ask Claude to show you what it intends to build before it commits to an implementation.

## License

MIT
