# Architecture direction

This is a proposed implementation plan. No compiler, runtime, package manager, or build infrastructure exists in the repository yet.

## Initial implementation direction

The project intends to use C11 or newer and CMake, with portability across Windows and Linux as a design constraint. The first usable execution engine is planned as an interpreter; a native backend is not part of the initial requirement.

Potential compiler stages:

1. **Lexer** — turns source text into tokens and records file, line, and column.
2. **Parser** — checks syntax and builds an abstract syntax tree.
3. **Semantic analysis** — resolves names and checks types and function usage.
4. **Interpreter** — executes validated programs and reports runtime failures.

These components are goals, not existing directories or modules.

## Future execution paths

The initial architecture should avoid tying the language specification to one execution strategy. A later milestone may introduce bytecode and a virtual machine. Native compilation is a longer-term possibility; LLVM is optional and must not be presented as a dependency or capability until implemented.

## Modules and packages

The module design is expected to start with standard-library and local imports. A future package manager may support project metadata and local packages before any registry is considered. This repository does not operate or promise an online registry.

## Reliability goals

Planned engineering work includes source-positioned diagnostics, a test suite for language behavior, and cross-platform CI. Until those exist, examples remain design illustrations and should not be treated as conformance tests.
