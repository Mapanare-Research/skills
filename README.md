# Mapanare Skills for AI Coding Agents

Give your AI coding agent fluency in **Mapanare** — the first AI-native compiled programming language with first-class agents, signals, streams, and tensors.

## Install

### Claude Code / Cursor / Windsurf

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

## Examples

After installing, just ask your agent naturally. Here's what it can do:

---

**"Create a Mapanare agent that processes sensor readings and alerts on anomalies"**

Your agent writes:

```mn
agent SensorMonitor {
    input reading: Float
    output alert: String

    let mut baseline = signal(20.0)
    let threshold = 10.0

    fn handle(reading: Float) -> String {
        let diff = Math::abs(reading - baseline.get())
        if diff > self.threshold {
            return "ANOMALY: ${reading} (deviation: ${diff})"
        }
        self.baseline.set(reading)
        return ""
    }
}

fn main() {
    let monitor = spawn SensorMonitor()
    monitor.reading <- 21.5
    monitor.reading <- 55.0  // triggers anomaly
    let result = sync monitor.alert
    print(result)
}
```

---

**"Build a data pipeline that fetches URLs, extracts text, and classifies sentiment"**

```mn
agent Fetcher {
    input url: String
    output html: String

    fn handle(url: String) -> String {
        let response = std::http::get(url)?
        return response.body
    }
}

agent Extractor {
    input html: String
    output text: String

    fn handle(html: String) -> String {
        return html
            |> std::text::strip_tags()
            |> std::text::trim()
    }
}

agent Classifier {
    input text: String
    output label: String

    fn handle(text: String) -> String {
        let words = text.split(" ")
        let positive = words |> filter(w => w == "good" || w == "great") |> count()
        if positive > 3 { return "positive" }
        return "neutral"
    }
}

pipe SentimentPipeline {
    Fetcher |> Extractor |> Classifier
}
```

---

**"Create a reactive dashboard that tracks multiple metrics"**

```mn
let mut cpu = signal(0.0)
let mut memory = signal(0.0)
let mut requests = signal(0)

let health = computed {
    if cpu > 90.0 || memory > 85.0 {
        "critical"
    } else if cpu > 70.0 || memory > 70.0 {
        "warning"
    } else {
        "healthy"
    }
}

let summary = computed {
    "CPU: ${cpu}% | MEM: ${memory}% | REQ: ${requests} | ${health}"
}

// Updates propagate automatically
batch {
    cpu.set(78.5)
    memory.set(62.0)
    requests.set(1420)
}
print(summary)  // CPU: 78.5% | MEM: 62.0% | REQ: 1420 | warning
```

---

**"Write a matrix computation with compile-time shape checking"**

```mn
fn neural_layer(
    input: Tensor<Float>[batch, 784],
    weights: Tensor<Float>[784, 256],
    bias: Tensor<Float>[256]
) -> Tensor<Float>[batch, 256] {
    return (input @ weights) + bias  // shapes verified at compile time
}

fn main() {
    let x: Tensor<Float>[32, 784] = zeros(32, 784)
    let w: Tensor<Float>[784, 256] = ones(784, 256)
    let b: Tensor<Float>[256] = zeros(256)
    let output = neural_layer(x, w, b)  // Tensor<Float>[32, 256]
    print(output.shape)
}
```

---

**"Set up a stream that processes log entries in real time"**

```mn
agent LogWatcher {
    input path: String
    output entries: Stream<String>

    fn handle(path: String) -> Stream<String> {
        return std::io::tail(path)
    }
}

fn main() {
    let watcher = spawn LogWatcher()
    watcher.path <- "/var/log/app.log"

    watcher.entries
        |> filter(line => line.contains("ERROR"))
        |> map(line => {
            let parts = line.split(" ")
            return "${parts[0]} ${parts[1]}: ${parts[3..]}"
        })
        |> throttle(5000)
        |> for_each(entry => {
            std::log::error("Alert", message: entry)
        })
}
```

---

**"Help me scaffold a new Mapanare project"**

Your agent runs:

```bash
mapanare init my-project
cd my-project
mapanare run src/main.mn
```

And knows the full CLI: `mapanare build`, `check`, `compile`, `fmt`, `emit-llvm`, `install`, and all `-O0` to `-O3` optimization flags.

## Links

- [Mapanare Website](https://mapanare.dev)
- [Mapanare GitHub](https://github.com/Mapanare-Research/Mapanare)
- [Documentation](https://mapanare.dev/docs)
- [Discord](https://discord.gg/5hpGBm3WXf)

## License

MIT
