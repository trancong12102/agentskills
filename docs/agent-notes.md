# Notes for agents

## Writing the agents' prompts

- A prompt keeps only what the model cannot know: the outcome, the bar an answer has to clear, environment facts, traps found by testing. No steps, self-check instructions, pressure or capitals. One default per intent, not a menu.
- When a rule has a scope, state it and name the excluded case. That cut failures from 11/12 to 5/12 in a test here.
- An agent's `description` is the main session's only signal for when to delegate, and it is always in context: a few sentences on which questions the agent answers, what it hands back, and the case it is not for. Leave out pressure phrases ("use proactively"), comparisons with built-in agents and the tool list. The body never repeats it. An unquoted description breaks on a colon followed by a space.
- Before a rewrite, read the current guide for the model that will read the prompt: https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6

## Versions

`.claude-plugin/marketplace.json` carries no versions; only each plugin's `plugin.json` does.
