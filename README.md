# 🦀 Freestanding Rust Binary

This project is a minimal, freestanding (bare-metal) Rust executable that runs without an underlying operating system. It represents the first foundational step in **[Writing an OS in Rust](https://os.phil-opp.com/freestanding-rust-binary/)** by Philipp Oppermann.

---

## 📖 Context & Reference

This repository implements the setup described in the post:
👉 **[A Freestanding Rust Binary - Summary](https://os.phil-opp.com/freestanding-rust-binary/#summary)**

In standard Rust development, applications link to the **standard library (`std`)**, which provides threads, files, network capabilities, memory allocators, and standard output. However, since we are building an operating system from scratch, we cannot rely on any OS abstractions. This project shows how to bypass the standard runtime environments to build a bare-metal executable.

---

## 🛠️ Key Concepts & Design

### 1. Disabling the Standard Library (`#![no_std]`)
By default, Rust implicitly links the standard library. The `#![no_std]` attribute tells the compiler to bypass the standard library and only link the core library (`core`), which is platform-independent.

### 2. Disabling the Main Function Entry Point (`#![no_main]`)
In standard executables, execution starts in a C runtime library called `crt0` ("C runtime zero"), which sets up the environment and then calls the Rust entry point (which invokes `main`). Since we don't have a C runtime or an OS to load it, we disable the standard entry point with `#![no_main]`.

### 3. Overwriting the Entry Point (`_start`)
Without `main` or a C runtime, we must define our own entry point. By default, linkers look for a function named `_start`.
- `#[unsafe(no_mangle)]`: Prevents Rust from mangling the function name so the linker can find it.
- `extern "C"`: Tells the compiler to use the C calling convention.
- `-> !`: The "never" type specifies that the function never returns (as there is no OS shell to return to). It ends in a continuous loop.

### 4. Custom Panic Handler
Since `std` is disabled, we lose the standard library's panic-handling behavior (which typically prints to stdout and aborts/unwinds). We must provide a custom `#[panic_handler]` that defines what the system should do upon panicking. Here, it enters an infinite loop.

### 5. Disabling Stack Unwinding
By default, Rust unwinds the stack on panic to run destructors. Unwinding requires a platform-specific library (via the `eh_personality` language item) which relies on OS-provided features. We disable unwinding by setting `panic = "abort"` in our `Cargo.toml`. This causes the compiler to abort immediately on panic instead.

---

## 🚀 Getting Started

### 📋 Prerequisites
Ensure you have the Rust toolchain installed. To cross-compile for a bare-metal environment, you need to add a target that doesn't assume any OS. The tutorial uses an ARM Cortex-M target `thumbv7em-none-eabihf` as a simple, predefined bare-metal target.

Install the target via `rustup`:
```bash
rustup target add thumbv7em-none-eabihf
```

### 🔨 Building the Project
To compile the binary for our bare-metal target, run:
```bash
cargo build --target thumbv7em-none-eabihf
```

This compiles your freestanding binary under `target/thumbv7em-none-eabihf/debug/learn_os_in_rust`.

---

## 📂 Project Structure

- **[src/main.rs]()**: The core entry point, panic handler, and minimal loops.
- **[Cargo.toml]()**: Crate configuration disabling stack unwinding for dev/release profiles and configuring target-specific flags.

> [!NOTE]
> For more details on the transition to custom x86_64 target specifications, check out the next chapters in the [Writing an OS in Rust](https://os.phil-opp.com/) series.
