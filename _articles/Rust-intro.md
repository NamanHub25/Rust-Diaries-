---
Title: "Rust Ecosystem and Hello World"
Lesson: "01"
Published: 2026-12-03
Description: "Understanding the Rust ecosystem, memory safety, compilation pipeline, Cargo and our First Rust program."
Tags: [rust, fundamentals, cargo, compilation, memory]
---

# Lesson 01: Rust Ecosystem and Hello World

> Learning Rust, one compiler error at a time.

**Source File:** `01_hello_world.rs`  
**Documentation:** `Rust-intro.md`

---

## 1. What exactly is Rust?

Rust is a compiled, statically typed, general-purpose programming language designed around three major principles:

- Memory safety
- Performance
- Concurrency safety

To understand why Rust exists, we first need to understand a fundamental engineering problem:

**Managing memory without sacrificing performance or safety.**

### Comparing Rust with C and Go

| Feature | C | Go | Rust |
|---|---|---|---|
| Memory management | Manual | Garbage collector | Ownership |
| Garbage collector | No | Yes | No |
| Native compilation | Yes | Yes | Yes |
| Compile-time memory safety guarantees | Limited | Yes, for safe Go | Yes, for safe Rust |
| Low-level memory control | High | Limited | High |

Rust's distinctive feature is its **ownership system**, which allows the compiler to enforce memory safety rules without requiring a garbage collector.

We'll explore how that actually works in later lessons.

---

## 2. How does Rust code execute?

Understanding what happens behind the scenes when we execute a Rust program is an important part of understanding the language itself.

### Compilation Pipeline (`rustc` / `cargo build`)

```text
┌──────────────────────────────────────────────┐
│            COMPILATION PIPELINE              │
└──────────────────────────────────────────────┘

           Source Code (.rs)
                   │
                   ▼
            Lexing & Parsing
                   │
                   ├── Tokens & AST
                   ├── Macro expansion
                   └── Name resolution
                   │
                   ▼
            Lowering to HIR
                   │
                   ├── High-Level IR
                   ├── Desugaring
                   ├── Type checking
                   └── Trait solving
                   │
                   ▼
            Lowering to MIR
                   │
                   ├── Mid-Level IR
                   ├── Borrow checker
                   └── Control-flow optimizations
                   │
                   ▼
              LLVM Backend
                   │
                   ├── LLVM IR
                   └── Architecture-specific assembly
                   │
                   ▼
                 Linker
                   │
                   ▼
          Standalone Native Binary
            (ELF / Mach-O / PE)
```

### Runtime Execution (OS Process)

```text
┌──────────────────────────────────────────────┐
│              RUNTIME EXECUTION               │
└──────────────────────────────────────────────┘

               OS Loader
                   │
                   ├── Text segment
                   ├── Data segment
                   ├── Heap
                   └── Main thread stack
                   │
                   ▼
             Runtime Setup
                (std::rt)
                   │
                   ├── Panic handling
                   ├── I/O initialization
                   └── Program arguments
                   │
                   ▼
                fn main()
                   │
                   ▼
          Executes native machine
          instructions on the CPU
                   │
                   ▼
             Exit & Cleanup
                   │
                   ├── Deterministic RAII
                   ├── Drop trait
                   └── Returns exit code
```

---

## 3. Writing our first Rust program

Let's start with the conventional Hello World program.

```rust
fn main() {
    println!("Hello, Rust!");
}
```

### Output

```text
Hello, Rust!
```

Although this program contains only three lines of code, there are several important Rust concepts hidden inside it.

Let's break down each component individually.

### `main`

```rust
fn main()
```

`main` is the conventional entry point of a Rust executable.

When we execute our program, runtime initialization occurs, and then our `main` function is called.

Every ordinary Rust binary needs a valid entry point.

### `()`

```rust
fn main()
       ^^
```

The parentheses represent the parameter list of the function.

An empty parameter list means this function does not accept any arguments directly.

### Curly braces `{}`

```rust
fn main() {
    // Function body
}
```

Curly braces define a block of code.

Blocks also introduce scopes for local variables.

Scopes will become extremely important when we study ownership.

### `println!`

```rust
println!("Hello, Rust!");
```

This is where Rust becomes interesting.

`println!` is not an ordinary function. It is a **macro**.

The exclamation mark (`!`) indicates a macro invocation.

Macros operate on Rust syntax and expand into code during compilation.

Consider the following examples:

```rust
fn main() {
    println!("Hello, Rust!");
    println!("My age is {}", 22);
    println!("{} + {} = {}", 10, 20, 30);
}
```

**Output:**

```text
Hello, Rust!
My age is 22
10 + 20 = 30
```

Notice that the same macro accepts different numbers of arguments.

The `{}` symbols are formatting placeholders.

### `"Hello, Rust!"`

```rust
"Hello, Rust!"
```

This is a **string literal**.

In Rust, an ordinary string literal has the following type:

```rust
&'static str
```

Don't worry about the syntax yet.

We'll understand these concepts separately when we explore:

- String slices
- References
- Lifetimes

### Semicolon `;`

```rust
println!("Hello, Rust!");
```

A semicolon can turn an expression into a statement, discarding its resulting value.

Rust is an **expression-oriented language**, which makes semicolons particularly significant when returning values from functions.

---

## 4. Understanding Cargo commands

These are the commands you'll frequently use throughout your Rust engineering journey.

| Command | Purpose |
|---|---|
| `cargo new` | Creates a package |
| `cargo run` | Builds and executes a program |
| `cargo build` | Compiles the program |
| `cargo check` | Checks compilation without producing the final executable |
| `cargo build --release` | Produces an optimized build |
| `cargo fmt` | Formats Rust source code |
| `cargo clippy` | Provides additional linting suggestions |
| `cargo test` | Executes tests |
| `cargo clean` | Removes generated build artifacts |

---

## 5. Key Takeaways

- Rust is a compiled, statically typed programming language.
- Rust uses ownership instead of garbage collection.
- Rust is designed around memory safety, performance and concurrency safety.
- Rust source code is compiled into native machine instructions.
- `main()` is the conventional entry point of a Rust executable.
- `println!` is a macro, not an ordinary function.
- String literals have the type `&'static str`.
- Curly braces introduce blocks and scopes.
- Semicolons are significant in Rust's expression-oriented programming model.
- Cargo provides commands for building, running, testing, formatting and maintaining Rust projects.

---

*Part of Rust Diaries — a public journey through Rust and systems programming.*
