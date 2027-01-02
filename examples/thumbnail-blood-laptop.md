# Worked Example: the Laptop Layout (JB's main style)

![Part 4](images/jb-laptop-style.jpg)

**Where it comes from:** JB's own [AI Agents thumbnail](images/jb-laptop-ai-agents.jpg). He rejected an action-style
version of Part 4 and asked for this layout instead. Rules: [JB.md](../JB.md)

| Part | Headline | Second line | Panel (five rows) | Code bar |
|---|---|---|---|---|
| 1 | Faster than Rust? | No Garbage Collector | Blood: None · Rust: None · Go: Built in · JavaScript: Built in · Java: Built in | `blood --version` |
| 2 | No Engine? | It Runs as Native Code | Windows: .exe · Browser: WebAssembly · Engine: None · Garbage collector: None · Catches errors: Before it runs | `main.blood → hello.exe` |
| 3 | Simpler than Rust? | Your First Blood Program | blood new: Start a project · write_out: Print text · blood check: Find errors · ?: Pass errors on · blood test: 1 passed | `write_out("hello")?` |
| 4 | Blood Types | 5 You’ll Use Every Day | u64 Whole number: 1500 · i64 Can go negative: -200 · f64 Decimal: 4.5 · bool True or false: true · str Text: "Bread" | `let price: u64 = 1500` |
| 5 | No Classes? | Use Structs & Enums | struct: Groups values · Fields: name, price · Method: total() · enum: One of a few · class: None | `pub struct Product {` |

![Part 2](images/blood-part2-laptop.jpg)

## Why it works
- The headline asks or names, the second line answers, and the panel proves there is something to learn.
- The panel uses real content: Part 4's five rows are the five types on his slide, with the slide's own values.
- One colour (red) makes the series recognisable. The yellow label gives the part number.
- "Blood Types" is a play on words and also literally true. The { } in the drop and the "Blood Lang" label stop it from
  looking like a medical video.

## What was rejected on the way
| Version | Why |
|---|---|
| "90/100 = 0?" and "Compiler Lied?" | headlines and code were not what the slides teach |
| "Stricter than JS?" with a breaking cube | JB prefers this clean layout to the action style |
