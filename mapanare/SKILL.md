---
name: mapanare
description: "Write, understand, and work with Mapanare (.mn), a compiled programming language with agents, signals, streams, and tensors built in. Use this skill when working with .mn files, Mapanare projects, or when the user asks about the Mapanare language."
allowed-tools: Bash Read Write Edit Grep Glob
user-invocable: true
---

# Mapanare

This skill describes Mapanare 5.63.0. The language changed a lot on the way here, so code you remember from older versions often doesn't compile.

## How to work

1. Read the part of [reference/llms-full.txt](reference/llms-full.txt) that covers what you are about to write. It is the whole documentation, with one `Source:` line per page. The newest version is at https://mapanare.dev/llms-full.txt.
2. Write the code.
3. Run `mnc check file.mn`. It lists every error with its line. Then run the program with `mnc run file.mn`.
4. If a name or method isn't in the reference, it probably doesn't exist. Check before you use it.

Run `mnc version` first. If it isn't 5.63, trust the compiler over this file.

## The basics

Blocks open with a colon and are indented. Comments start with `//`. Parameters, returns, struct fields and agent channels need types; the rest is inferred.

```mn
struct Order:
    item: String
    count: Int

enum ShopError:
    SoldOut(String)
    TooMany(Int)

fn price(order: Order) -> Result<Int, ShopError>:
    if order.item == "arepa":
        return Err(SoldOut(order.item))
    if order.count > 10:
        return Err(TooMany(order.count))
    return Ok(order.count * 3)

fn total(orders: List<Order>) -> Result<Int, ShopError>:
    let mut sum = 0
    for order in orders:
        sum += price(order)?
    return Ok(sum)

fn main():
    match total([Order("coffee", 2), new Order { item: "juice", count: 1 }]):
        Ok(sum) => print("total ${sum}")  // total 9
        Err(SoldOut(item)) => print(item + " is sold out")
        Err(TooMany(n)) => print("${n} is too many")
```

- `let` is fixed and `let mut` can change.
- There are no classes and no exceptions. Use structs, enums, `match`, `Result` and `Option`.
- A `match` on an enum has to cover every variant.
- When one case needs several lines, end it with `=>:` and indent the body.

## Agents

An agent runs on its own thread, takes one typed input and answers on a typed output.

```mn
agent Counter:
    input n: Int
    output total: Int

    let mut sum: Int = 0

    fn handle(n: Int) -> Int:
        self.sum += n
        return self.sum

fn main():
    let counter = spawn Counter()
    counter.n <- 2
    counter.n <- 3
    print(sync counter.total)  // 2
    print(sync counter.total)  // 5
```

- `spawn` takes no arguments. Send settings as a message, or give the fields starting values.
- Reach the agent's own fields through `self`.
- To connect agents, pass one reply on: `b.words <- sync a.words`.

## Signals, streams, pipes and tensors

```mn
fn double(n: Int) -> Int = n * 2

fn main():
    let mut count = signal(2)
    let price = signal { count.value * 10 }
    count.value = 5
    print(price.value)  // 50

    let evens = stream(1..=10).filter(n => n % 2 == 0).fold(0, (sum, n) => sum + n)
    print(evens)  // 30

    print(4 |> double |> double)  // 16

    let grid = Tensor<Float>[[1.0, 2.0], [3.0, 4.0]]
    print("${grid[1, 0]}")  // 3
```

- `x |> f` calls a function that takes one value. For many values, use `stream(...)` with methods.
- Tensor shapes are checked while the program runs, not when it compiles.

## What doesn't compile

| Don't write | Write |
|---|---|
| `count.get()`, `count.set(5)` | `count.value`, `count.value = 5` |
| `computed { ... }` | `signal { ... }` |
| `batch { ... }` | Nothing. Computed signals are up to date when you read them |
| `[1, 2].map(f)`, `list \|> map(f)` | `stream([1, 2]).map(f).collect()` |
| `Order { item: "x", count: 1 }` | `new Order { item: "x", count: 1 }` or `Order("x", 1)` |
| `Tensor<Float>[2, 3]` as a type | `Tensor<Float>` |
| `a @ b` | `gpu_tensor_matmul`, on a GPU |
| `import std::http` | `import net::http`. No module starts with `std` |
| `spawn Counter(3)` | `spawn Counter()`, then a message |
| `await agent.output` | `sync agent.output` |
| `"n: " + 3`, `2 * 1.5` | `"n: " + str(3)`, `2.0 * 1.5` |
| `{"a": 1}` | `#{"a": 1}` |
| `list.append(x)` | `list.push(x)` |
| `x => { return x + 1 }` | `x => x + 1`, or a named function |
| `elif`, `and`, `or`, `not` | `else if`, `&&`, `\|\|`, `!` |
| `if a: "x" else: "y"` as a value | `if a { "x" } else { "y" }` |
| `i++`, `2 ** 3`, `6 & 3` | `i += 1`, `pow` from `math`; there are no bitwise operators |
| `print(list)`, `print(some_struct)` | Print an element, a field or `len(list)` |

## What compiles but surprises

- `{ }` blocks still work but are old style. `mnc fmt file.mn` turns them into indented ones.
- A method gets a copy of `self`. Changing a field inside it doesn't change the caller's struct, so return the new value.
- Lists and structs are copied when you assign them. Maps and signals are shared.
- Pushing to a list parameter changes only the function's copy. Setting an element changes the caller's list.
- `@gpu`, `@cuda` and `@vulkan` are accepted, but the function runs on the CPU.
- `@requires` and `@ensures` are checked by `mnc prove`, not while the program runs.
- These modules can't be imported in 5.63.0: `crypto`, `net::http::auth`, `net::http::session`, `db::embedded_kv`, `ai::ask_cache`, and everything under `agent::` and `gpu::`.

## Commands

| Command | What it does |
|---|---|
| `mnc run hello.mn` | Compiles and runs |
| `mnc check hello.mn` | Lists every error without building |
| `mnc build hello.mn --release` | Makes an optimized program |
| `mnc test sums.mn` | Runs the functions marked `@test` |
| `mnc prove reward.mn` | Checks `@requires` and `@ensures` |
| `mnc fmt hello.mn` | Tidies the file |
| `mnc init shop` | Starts a project with `main.mn` and `mapanare.toml` |
| `mapanare install name` | Installs a package |

## Links

- Documentation: https://mapanare.dev/docs
- Source code: https://github.com/Mapanare-Research/Mapanare
- Discord: https://discord.gg/5hpGBm3WXf
