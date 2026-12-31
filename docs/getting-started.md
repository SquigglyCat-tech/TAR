# Getting started with TAR

TAR is an experimental language project at the design stage. This guide introduces the project and points to the current language proposal; it does not describe an installable toolchain.

## What TAR is

TAR is a proposed general-purpose programming language with English-inspired keywords and an emphasis on readable, consistent code. The long-term design aims to combine an approachable syntax with strong static typing and good performance.

## Current availability

There is not yet an implementation to install or run. In particular, this repository does not currently provide `tarc`, `tar-runtime`, `tarpkg`, a compiler, an interpreter, a build system, or downloadable binaries. Example programs are illustrative and have not been executed.

## Explore the proposal

Start with the [README](../README.md) for the overview and system monitor example, then read:

- [Syntax notes](syntax.md) for proposed statements, expressions, and conventions.
- [Architecture direction](architecture.md) for the proposed implementation approach.
- [Roadmap](roadmap.md) for planned development milestones.

## A proposed first program

```tar
start {
    let name = "World"
    say "Hello, " + name
}
```

This demonstrates the intended entry block, inferred local binding, and output syntax. It is not executable with the current contents of this repository.
