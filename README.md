<p align="center"><img src="assets/banner.png" alt="build-skill: prove a skill helps before you keep it" width="100%"></p>

# build-skill

An agent skill for building other skills, and for proving they actually help.

It runs the same prompts with and without the skill, then a fresh agent judges the results without knowing which is which. If the skill makes no real difference, it tells you to drop it.

> **Status: experimental / in development.** Expect changes.

## Use

```text
build me a skill that turns my messy meeting notes into a short action list
does my changelog skill actually help? test it
I rewrote my review skill. compare the old one with the new one
```

## What it does

1. Pins down what the skill should do, using your chat.
2. Drafts it.
3. Agrees on 2 or 3 test prompts and what good output looks like.
4. Runs each prompt twice in fresh agents: with the skill and without.
5. Has another fresh agent judge the pairs blind.
6. Shows you both answers side by side with the verdict.
7. Fixes the cause and runs it again.
8. Checks that the skill fires when it should, and stays quiet when it shouldn't.

If you only ask for a test or comparison, it stops after step 6 and changes nothing.

**Cost:** testing 3 prompts takes 7 to 9 agent runs each round (6 answers and 1 to 3 judges).

## Install

Clone or download this repo, then copy `skills/build-skill` into your agent's skills folder:

| Agent | Folder |
|---|---|
| Claude Code | `~/.claude/skills/build-skill` |
| Codex | `~/.agents/skills/build-skill` |
| Cursor | `~/.cursor/skills/build-skill` |
| OpenCode | `~/.config/opencode/skills/build-skill` |
| Antigravity | `~/.gemini/antigravity/skills/build-skill` |

Keep `SKILL.md` directly inside the `build-skill` folder.

- **Only tested in Claude Code.** Other agents need to be able to start subagents (fresh helper agents), because the test depends on them.
- **Optional:** add Matt Pocock's [`writing-for-agents`](https://github.com/mattpocock/skills). build-skill uses it for the draft when it's installed, and works without it.

## Credits

- Anthropic's [`skill-creator`](https://github.com/anthropics/skills/tree/main/skills/skill-creator): the idea of testing with and without a skill, blind comparison, and near-miss prompts. This is a short rewrite, not a copy. Use the original if you want benchmarks and a results viewer.
- Matt Pocock's [`writing-for-agents`](https://github.com/mattpocock/skills): the writing rules it leans on.

## License

[MIT](LICENSE)
