# explain-me

Explain codebases: data flow, architecture, files, functions/classes.
Works with Claude Code and OpenAI Codex.

## Claude Code

Install:
```bash
claude plugin marketplace add rsbh/explain-me
claude plugin install explain-me@rsbh
```

Use:
| Command | Explains |
|---|---|
| `/explain-me:flow <feature>` | Data flow |
| `/explain-me:arch [path]` | Architecture |
| `/explain-me:file <path>` | A file |
| `/explain-me:fn <name>` | A function or class |

Update:
```bash
claude plugin marketplace update rsbh
claude plugin update explain-me@rsbh
```

## Codex

Add the marketplace:
```bash
codex plugin marketplace add rsbh/explain-me
```
Then install `explain-me` from the Plugins directory (ChatGPT desktop app, or `/plugins` in Codex if available).

Use: `$flow <feature>`, `$arch [path]`, `$file <path>`, `$fn <name>`, or pick from `/skills`.

Update:
```bash
codex plugin marketplace upgrade rsbh
```

### Codex without the plugin

Copy the skills directly:
```bash
git clone https://github.com/rsbh/explain-me /tmp/explain-me
mkdir -p ~/.agents/skills
cp -r /tmp/explain-me/skills/* ~/.agents/skills/
```

## License

MIT
