# Mapanare skill for AI coding agents

Mapanare is new, so most models haven't seen much of it, and some remember syntax that no longer compiles. This skill gives your agent the current language, version 5.63.0.

## Install

```bash
npx skills add Mapanare-Research/skills
```

Or copy the `mapanare/` folder yourself:

```bash
# For every project
cp -r mapanare/ ~/.claude/skills/mapanare/

# For one project
cp -r mapanare/ .claude/skills/mapanare/
```

Your agent needs the `mnc` compiler to check what it writes. [Install it here](https://mapanare.dev/docs/getting-started).

## What's in it

```
mapanare/
├── SKILL.md                    # The syntax, the common mistakes and the commands
└── reference/
    └── llms-full.txt           # The whole documentation
```

## Try it

Ask for something like "write a Mapanare agent that warns me when a sensor reading jumps":

```mn
agent Monitor:
    input reading: Float
    output warning: Option<String>

    let mut last: Float = 20.0

    fn handle(reading: Float) -> Option<String>:
        let change = reading - self.last
        self.last = reading
        if change > 10.0 || change < -10.0:
            return Some("jumped to ${reading}")
        return none

fn main():
    let monitor = spawn Monitor()
    for reading in [21.5, 55.0]:
        monitor.reading <- reading
        match sync monitor.warning:
            Some(text) => print(text)  // jumped to 55
            None => print("ok")  // ok
```

## Links

- [Website](https://mapanare.dev) and [documentation](https://mapanare.dev/docs)
- [Source code](https://github.com/Mapanare-Research/Mapanare)
- [Discord](https://discord.gg/5hpGBm3WXf)

## License

MIT
