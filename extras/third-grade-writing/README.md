# Third grade writing: a skill for AI agents

AI agents can do hard analysis and then explain it in a way nobody can follow. Each sentence is true, and the reader still does not get the point.

This skill teaches the agent the writing techniques that schools teach between second and eighth grade:

- Find the one thing that matters, and say it first with its "because".
- Glue each sentence to the next with because, so, therefore and but.
- After a piece of evidence, say what it shows.
- Run the "why test" on every sentence.
- Use everyday words, and never a name the reader did not see.
- Stop after the point, and offer the rest.

The whole skill is one file: [SKILL.md](SKILL.md).

## Install

**Claude Code.** Copy this folder to your skills folder:

- macOS and Linux: `~/.claude/skills/third-grade-writing/SKILL.md`
- Windows: `C:\Users\<you>\.claude\skills\third-grade-writing\SKILL.md`

Start a new session. Claude loads the skill when it writes to a person.

**Any other AI agent.** Paste the text of [SKILL.md](SKILL.md) into the agent's instructions.

## One warning

Do not add your own rule each time the agent confuses you. A long list of rules pulls against itself, and the writing gets worse. Tell the agent which sentence failed the why test, and let it fix the sentence.

## License

Apache-2.0, the same as the rest of this repository. This skill is not part of the PowerStation plugin and is not installed with it.
