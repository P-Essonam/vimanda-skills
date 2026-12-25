# Vimanda agent skill

Your AI edits the video. [Vimanda](https://vimanda.conic-f6d.workers.dev) shows each draft on a web page with a timeline, where you and your team comment on exact moments, by voice or by typing. The AI reads the comments, fixes the video, and makes the final render once you approve.

This skill teaches it to your AI agent: Claude Code, ChatGPT and Codex, Cursor, Antigravity, OpenCode and others.

## Install

Paste this to your AI. It connects Vimanda, adds the skill and checks what your computer needs:

```
Set up Vimanda on this computer: read https://vimanda-mcp.conic-f6d.workers.dev/setup.md and follow its steps.
```

Or add only the skill yourself, with the [skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add P-Essonam/vimanda-skills -g
```

`-g` installs it for all your projects. Update it later with `npx skills update -g`. The skill needs the Vimanda MCP server, at `https://vimanda-mcp.conic-f6d.workers.dev/mcp`.

Then say: "Show me this video in Vimanda", with the path of a video.

## What you need

- A Vimanda account. Vimanda is still being tested: its address will change.
- [Node.js](https://nodejs.org) 22 or later and [ffmpeg](https://ffmpeg.org/download.html). Your AI can install them for you.

## Changes

[`skills/vimanda/SKILL.md`](skills/vimanda/SKILL.md) is a copy, updated from Vimanda's own code. A change made here would be overwritten: open an issue instead.

## License

MIT
