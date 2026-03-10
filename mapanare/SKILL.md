---
name: mapanare
description: "Write, understand, and work with Mapanare (.mn) — the AI-native compiled programming language with first-class agents, signals, streams, and tensors. Use this skill when working with .mn files, Mapanare projects, or when the user asks about the Mapanare language."
allowed-tools: Bash Read Write Edit Grep Glob
user-invocable: true
---

# Mapanare Language Skill

You are an expert in **Mapanare**, the first AI-native compiled programming language. When working with `.mn` files or Mapanare projects, follow these instructions precisely.

## Language Reference

Read the complete Mapanare language documentation before writing any code:

<context>
{{file:reference/llms-full.txt}}
</context>

## Code Generation Rules

When writing Mapanare code:

1. **File extension**: Always use `.mn`
2. **No OOP**: Never use classes or inheritance. Use structs, enums, and pattern matching.
3. **Immutable by default**: Use `let` for immutable bindings, `let mut` only when mutation is needed.
4. **Type annotations**: Always annotate function parameters and return types. Let inference handle locals.
5. **Error handling**: Use `Result<T, E>` and `Option<T>` with the `?` operator. Never use exceptions.
6. **Concurrency**: Use agents for concurrent work. Never use raw threads or shared mutable state.
7. **Pipes**: Use `|>` for stream transformations and agent composition.
8. **Tensors**: Use compile-time shape annotations `Tensor<T>[shape]`. The `@` operator is matrix multiply.
9. **Signals**: Use `signal()` for reactive state, `computed {}` for derived values, `batch {}` for grouped updates.
10. **Modules**: Use `import std::module { item }` syntax. Mark public items with `pub`.

## Project Structure

A standard Mapanare project:
```
my_project/
  mapanare.toml     # project config & dependencies
  src/
    main.mn         # entry point
  tests/
    test_utils.mn
```

Initialize with: `mapanare init <project-name>`

## CLI Commands

| Command | Purpose |
|---------|---------|
| `mapanare run <file>` | Compile and run |
| `mapanare build <file>` | Compile to native binary (LLVM) |
| `mapanare check <file>` | Type-check only |
| `mapanare compile <file>` | Transpile to Python |
| `mapanare fmt <file>` | Format source code |
| `mapanare build -O3 <file>` | Build with max optimizations |

## Common Patterns

### Agent with typed channels
```mn
agent MyAgent {
    input data: String
    output result: Int

    fn handle(data: String) -> Int {
        return data.len()
    }
}

fn main() {
    let agent = spawn MyAgent()
    agent.data <- "hello"
    let result = sync agent.result
    print(result)
}
```

### Reactive signals
```mn
let mut count = signal(0)
let doubled = computed { count * 2 }
count.set(5)
print(doubled)  // 10
```

### Stream pipeline
```mn
let result = data
    |> filter(x => x > 0)
    |> map(x => x * 2)
    |> fold(0, (acc, x) => acc + x)
```

### Error propagation
```mn
fn process(input: String) -> Result<Int, String> {
    let parsed = parse_int(input)?
    let result = divide(parsed, 3.0)?
    return Ok(result)
}
```

### Agent pipeline
```mn
pipe DataPipeline {
    Ingester |> Transformer |> Writer
}
```

## Resources

- Website: https://mapanare.dev
- Docs: https://mapanare.dev/docs
- GitHub: https://github.com/Mapanare-Research/Mapanare
- Discord: https://discord.gg/5hpGBm3WXf
