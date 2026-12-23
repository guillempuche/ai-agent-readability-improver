# ai-agent-readability-improver

Use this agent to improve code readability through renaming, comments, and whitespace. Use after writing complex logic or when code would benefit from clarification. The agent is selective — it skips self-documenting code.

## Install

```bash
/plugin install readability-improver --marketplace guillempuche/ai-agent-readability-improver
```

In Codex, copy [`codex/agents/readability-improver.toml`](codex/agents/readability-improver.toml) into `.codex/agents/` (project) or `~/.codex/agents/` (personal); Codex plugins cannot install agents.
In OpenCode, copy [`opencode/agents/readability-improver.md`](opencode/agents/readability-improver.md) into `.opencode/agents/` (project) or `~/.config/opencode/agents/` (personal); it names no model, so the agent runs on the session's.

## Part of AI Standards

This agent is also available in the [ai-standards](https://github.com/guillempuche/ai-standards) bundle with other skills and agents.

## License

MIT
