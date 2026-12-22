# Agent Skills Repo

The ora Claude Code plugin (`plugins/ora/`): the `explore` and `research` agents, both called from Opus 5.6 and running on it, and a `SubagentStop` hook that logs their answers.

- When you change an agent, hook or manifest, bump `version` in that plugin's `plugin.json`, once per commit.
- The plugin installs no CLIs: keep the ones the prompts name, `Brewfile` and the README in step.
- Before changing a prompt or a `description`, read [docs/agent-notes.md](docs/agent-notes.md) for what testing here showed.
