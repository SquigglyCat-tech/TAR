<div align="center">
  <img src="assets/tar-banner.png" alt="TAR — A programming language built for simplicity" width="100%">
  <h1>TAR</h1>
  <p><strong>A programming language built for simplicity.</strong></p>
  <p><em>An experimental, general-purpose language exploring readable syntax, clarity, and performance.</em></p>
</div>

---

> **Project status: design stage.** This repository currently contains project documentation and design examples only. TAR does not yet have an executable compiler, interpreter, runtime, package manager, or downloadable builds. Code examples below illustrate the proposed language and are not currently runnable.

TAR is an independent language project built around a simple idea: programs should be approachable to read without limiting the kinds of software people can eventually build. Its English-inspired keywords and consistent conventions are intended to make intent visible while leaving room for a capable, statically typed language underneath.

## At a glance

- **Language:** TAR (`.tar`)
- **Planned toolchain:** `tarc` compiler, `tar-runtime`, and `tarpkg`
- **Implementation direction:** C11 or newer, with CMake
- **Initial execution model:** interpreter, with bytecode architecture as a future step
- **Native compilation:** a possible later backend; not implemented
- **Current release:** none

## A taste of TAR

The syntax is a proposal, not a finalized language specification:

```tar
start {
    let name = "World"
    say "Hello, " + name
}
```

The design also explores readable conditions, repetition, and functions:

```tar
func describe_temperature(degrees) {
    if degrees is greater than 30 {
        say "Warm"
    } else {
        say "Cool"
    }
}

start {
    repeat 3 {
        describe_temperature(24)
    }
}
```

See [the syntax notes](docs/syntax.md) for proposed constructs and their current status.

## Example: system monitor simulator

This larger proposal brings together variables, functions, conditions, loops, arithmetic, output, and imports. It is included to communicate the intended feel of TAR; it has **not** been tested by an interpreter because no interpreter exists yet.

```tar
use math
use strings

func display_header(title) {
    say ""
    say "========================================"
    say "  " + title
    say "========================================"
}

func check_status(name, value, limit) {
    if value is greater than limit {
        say "[WARNING] " + name + " usage is high!"
    } else {
        say "[OK] " + name + " operating normally."
    }
}

func calculate_average(first, second) {
    return (first + second) / 2
}

start {
    let system_name = "TAR Workstation"
    let version = "0.1.0"

    let cpu_usage = 67
    let memory_usage = 82
    let disk_usage = 45
    let system_running = true

    display_header("TAR SYSTEM MONITOR")

    say "System: " + system_name
    say "Version: " + version

    say ""
    say "SYSTEM INFORMATION"
    say "------------------"
    say "CPU Usage: " + cpu_usage + "%"
    say "Memory Usage: " + memory_usage + "%"
    say "Disk Usage: " + disk_usage + "%"

    display_header("HEALTH CHECK")
    check_status("CPU", cpu_usage, 90)
    check_status("Memory", memory_usage, 90)
    check_status("Disk", disk_usage, 90)

    display_header("PERFORMANCE ANALYSIS")
    let average_usage = calculate_average(cpu_usage, memory_usage)
    say "Average CPU/Memory usage: " + average_usage + "%"

    if system_running and cpu_usage is less than 90 {
        say "System status: HEALTHY"
    } else {
        say "System status: ATTENTION REQUIRED"
    }

    display_header("COUNTDOWN")
    repeat 5 {
        say "TAR monitoring cycle active..."
    }

    display_header("MONITORING COMPLETE")
    say "Thank you for using TAR."
}
```

*This example demonstrates TAR's English-inspired syntax, variables, functions, conditional logic, loops, mathematical operations, and modular imports in a simulated system monitoring application.*

## Design principles

- **Readable by default:** familiar words and consistent structure should make code easy to scan.
- **Simple, not simplistic:** approachable entry points should coexist with room for advanced language features.
- **Strong foundations:** the long-term design targets static typing, useful diagnostics, and predictable behavior.
- **Performance with honesty:** performance is a goal, not a current claim; native code generation will only be described as available when it exists.
- **Portable tooling:** the planned C and CMake toolchain aims to support Windows and Linux.

## Planned language and tooling

All items below are goals, not implemented features.

| Area | Direction |
| --- | --- |
| Core syntax | Entry blocks, inferred local variables, output, expressions, conditions, loops, and functions |
| Type system | Strong static typing with clear type diagnostics |
| Modules | Standard-library and local imports, with third-party package support designed for later |
| Execution | An interpreter first; bytecode and a virtual machine are later milestones |
| Standard library | Initial `math`, `strings`, `files`, `collections`, and `time` modules |
| Tooling | `tarc` for compiler commands and `tarpkg` for local package management |
| Native backend | A future possibility; LLVM is not a required dependency for the initial design |

## Roadmap

These are development goals, not release announcements or claims of completed functionality.

| Milestone | Focus | Status |
| --- | --- | --- |
| **0.1.0** | Initial syntax, lexer/parser/interpreter design, variables, output, conditions, loops, functions, and examples | Planned |
| **0.2.0** | Stronger type system, modules/imports, standard-library expansion, better diagnostics | Planned |
| **0.3.0** | Bytecode architecture, virtual machine, optimization, expanded package management | Planned |
| **0.5.0** | Native-compilation groundwork, standard-library and performance work | Planned |
| **1.0.0** | Stable specification, reliable tooling, complete documentation, cross-platform readiness | Planned |

The more detailed milestone notes live in the [roadmap](docs/roadmap.md).

## Repository guide

- [Getting started](docs/getting-started.md) — project status and how to explore TAR
- [Syntax notes](docs/syntax.md) — proposed language constructs
- [Architecture direction](docs/architecture.md) — a possible compiler and runtime layout
- [Roadmap](docs/roadmap.md) — development milestones and non-goals
- [Contributing](CONTRIBUTING.md) — ways to help at the design stage
- [Changelog](CHANGELOG.md) — notable repository changes
- [Issue tracker](https://github.com/SquigglyCat-tech/TAR/issues) — discussion and proposals

## Development status

TAR is at the **pre-implementation design stage**. The repository is being organized as a home for the language proposal and future work. There is no build system, CLI, test suite, standard library, package manager, compiler, interpreter, or runtime available to use today. No release binaries or download links are provided.

The syntax and feature set may change as the design becomes more precise. Please treat code blocks in this repository as illustrative until an implementation and conformance tests exist.

## License

No license has been selected for this repository yet. Until the project owner adds one, permissions for reuse and distribution are not defined.

## Contributing

Thoughtful feedback is welcome, especially on language clarity, syntax consistency, documentation, and roadmap priorities. Before proposing a feature, check the existing [issues](https://github.com/SquigglyCat-tech/TAR/issues) and describe the problem it solves. See [CONTRIBUTING.md](CONTRIBUTING.md) for project conventions.

---

<div align="center">
  <sub>TAR — an independent language project, built around simplicity.</sub>
</div>
