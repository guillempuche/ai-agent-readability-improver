# ai-agent-readability-improver

Use this agent to improve code readability through renaming, comments, and whitespace. Use after writing complex logic or when code would benefit from clarification. The agent is selective — it skips self-documenting code.

## Install

```bash
# Add marketplace (uses repo slug)
/plugin marketplace add guillempuche/ai-agent-readability-improver

# Install plugin (plugin name is topic-only)
/plugin install readability-improver@guillempuche-ai-agent-readability-improver
```

In Codex, copy [`codex/agents/readability-improver.toml`](codex/agents/readability-improver.toml) into `.codex/agents/` (project) or `~/.codex/agents/` (personal); Codex plugins cannot install agents.

## Part of AI Standards

This agent is also available in the [ai-standards](https://github.com/guillempuche/ai-standards) bundle with other skills and agents.

## License

MIT
