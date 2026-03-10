# Mapanare Skills for AI Coding Agents

Give your AI coding agent fluency in **Mapanare** — the first AI-native compiled programming language with first-class agents, signals, streams, and tensors.

## Install

### Claude Code

```bash
npx skills add Mapanare-Research/skills
```

### Manual

Copy the `mapanare/` directory into `~/.claude/skills/` (global) or `.claude/skills/` (project-level):

```bash
# Global — available in all projects
cp -r mapanare/ ~/.claude/skills/mapanare/

# Project — available only in this repo
cp -r mapanare/ .claude/skills/mapanare/
```

## What It Does

Once installed, your AI agent automatically:

- Knows Mapanare syntax, types, and idioms
- Writes correct `.mn` code with proper agents, signals, streams, and tensors
- Uses `Result<T, E>` and `Option<T>` instead of exceptions
- Generates structs and enums instead of classes
- Leverages the `|>` pipe operator for data pipelines
- Uses compile-time tensor shape checking with `@` matrix multiply
- Runs Mapanare CLI commands (`mapanare run`, `build`, `check`, `fmt`)

## What's Included

```
mapanare/
├── SKILL.md                    # Skill definition & instructions
└── reference/
    └── llms-full.txt           # Complete language documentation
```

## Example

After installing, just ask your agent:

> "Create a Mapanare agent that processes sensor readings and alerts on anomalies"

Your agent will write idiomatic Mapanare code with typed channels, reactive signals, and proper error handling — no prompting required.

## Links

- [Mapanare Website](https://mapanare.dev)
- [Mapanare GitHub](https://github.com/Mapanare-Research/Mapanare)
- [Documentation](https://mapanare.dev/docs)
- [Discord](https://discord.gg/5hpGBm3WXf)

## License

MIT
