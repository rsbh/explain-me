# explain-me

Explain codebases: data flow, architecture, files, functions/classes.
Works with Claude Code and OpenAI Codex.

## Levels

Every skill takes an optional level. The default is `intermediate`.

| Level | For someone who |
|---|---|
| `beginner` | knows nothing about the topic. Every term is defined. |
| `intermediate` | knows similar things, e.g. knows Go or Java but not Rust. Compares to what they know. |
| `advanced` | knows the topic or works on this code. Only the non-obvious parts. |

Example: `/explain-me:fn parse_header beginner`

## Claude Code

Install:
```bash
claude plugin marketplace add rsbh/skills
claude plugin install explain-me@rsbh
```

Use:
| Command | Explains |
|---|---|
| `/explain-me:flow <feature> [level]` | Data flow |
| `/explain-me:arch [path] [level]` | Architecture |
| `/explain-me:file <path> [level]` | A file, line by line |
| `/explain-me:fn <name> [level]` | A function or class, line by line |

Update:
```bash
claude plugin marketplace update rsbh
claude plugin update explain-me@rsbh
```

## Codex

Add the marketplace:
```bash
codex plugin marketplace add rsbh/skills
```
Then install `explain-me` from the Plugins directory (ChatGPT desktop app, or `/plugins` in Codex if available).

Use: `$flow <feature> [level]`, `$arch [path] [level]`, `$file <path> [level]`, `$fn <name> [level]`, or pick from `/skills`.

Update:
```bash
codex plugin marketplace upgrade rsbh
```

### Codex without the plugin

Copy the skills directly:
```bash
git clone https://github.com/rsbh/skills /tmp/rsbh-skills
mkdir -p ~/.agents/skills
cp -r /tmp/rsbh-skills/plugins/explain-me/skills/* ~/.agents/skills/
```

## License

MIT
