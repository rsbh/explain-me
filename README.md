# rsbh/skills

A plugin marketplace for Claude Code and OpenAI Codex. Add it once, then install only the plugins you want.

## Plugins

| Plugin | What it does |
|---|---|
| [explain-me](plugins/explain-me) | Explain data flow, architecture, files, and functions/classes in a codebase. |
| [pre-pr](plugins/pre-pr) | Verify a change before a PR: local DB and curl/grpcurl for backend, a real browser for frontend, edge cases included. |

## Claude Code

```bash
claude plugin marketplace add rsbh/skills
claude plugin install explain-me@rsbh
claude plugin install pre-pr@rsbh
```

Update:
```bash
claude plugin marketplace update rsbh
claude plugin update explain-me@rsbh
```

## Codex

```bash
codex plugin marketplace add rsbh/skills
```
Then install a plugin from the Plugins directory (ChatGPT desktop app, or `/plugins` in Codex if available).

Update:
```bash
codex plugin marketplace upgrade rsbh
```

## Adding a plugin

1. Create `plugins/<name>/` with `plugin.json` (Codex), `.claude-plugin/plugin.json` (Claude Code), and `skills/<skill>/SKILL.md`.
2. Add an entry to `.claude-plugin/marketplace.json` and `.agents/plugins/marketplace.json`.

## License

MIT
