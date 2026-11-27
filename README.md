# Artifact-Driven Development

In artifact-driven development, your coding agent builds an interactive artifact for the decisions behind a feature. You and your teammates use it to compare options, see the proposed behavior and leave feedback. The agent reads that feedback from the artifact, revises it at the same link, and carries the agreed decisions through implementation and launch. I wrote up how I work this way, with the real feature and prompts, in [Artifact-Driven Development](https://www.aitidbits.ai/p/artifact-driven-development) on AI Tidbits. These four Claude Code skills package the patterns from that post.

| Skill | Use it when | What Claude publishes |
| --- | --- | --- |
| **Preview** | Before you plan a change people will see | Videos or screens of what happens today and two or three options, with a number in every caption |
| **Decide** | A plan has open questions | Decision cards for only the questions that need you, each with Claude's recommendation and the trade-offs |
| **Launch Check** | Before you merge or turn something on | Every change users, your team and your operations will notice, how each was checked, and what wasn't |
| **One-off Tool** | A one-time task needs its own interface | An artifact with one job, wired to your data, that saves every click for Claude to read back |

Each artifact saves your marks, Claude reads them back, and the next version goes out at the same link.

## Install

In Claude Code:

```
/plugin marketplace add saharmor/artifact-driven-development
/plugin install artifact-driven-development@artifact-driven-development
```

Then ask in your own words ("before we plan anything, show me what happens today when...") or call a skill by name, for example `/artifact-driven-development:preview`.

The skills publish with Claude Code's artifacts. Without them, Claude writes a local HTML file instead and you paste your answers back into the chat. Preview and Launch Check also drive a browser, so Claude needs one it can control, such as Playwright. Preview converts its recordings to MP4 so they play on phones, for example with ffmpeg. Each skill folder works on its own if you copy it into `~/.claude/skills/`.

Start with Preview: ask Claude to show you what it intends to build before it commits to an implementation.

## License

MIT
