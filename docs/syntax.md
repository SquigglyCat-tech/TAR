# Proposed syntax

This document describes a **language proposal**, not a finalized specification. TAR has no parser or interpreter yet, so the examples have not been validated as executable programs. They may change as design work continues.

## Program entry

Programs are proposed to use a `start` block:

```tar
start {
    say "Hello, World!"
}
```

## Variables and values

Local variables use `let`. The design intends to infer common types from their initial values:

```tar
start {
    let username = "Developer"
    let age = 20
    let version = 0.1
    let active = true

    say username
}
```

Strings, integers, floating-point values, and booleans are proposed initial value types. Mutability rules and explicit type annotations remain to be specified.

## Conditions

English-style comparisons are a central syntax idea. Conventional comparison symbols are also under consideration:

```tar
start {
    let age = 20

    if age is greater than 18 {
        say "Adult"
    } else {
        say "Minor"
    }
}
```

Proposed logical operators include `and`, `or`, and `not`; comparisons include `is`, `is not`, `is greater than`, and `is less than`.

## Repetition

Counted repetition is proposed with `repeat`:

```tar
start {
    repeat 5 {
        say "TAR is running!"
    }
}
```

Loop boundaries, control flow, and behavior for invalid counts still need specification.

## Functions

Functions are proposed with `func`; `return` supplies a result:

```tar
func greet(name) {
    say "Hello, " + name
}

func midpoint(first, second) {
    return (first + second) / 2
}

start {
    greet("World")
    say midpoint(4, 8)
}
```

Parameter and return type rules are part of the planned static type system.

## Imports

Imports may use a module name and qualified member access:

```tar
use math

start {
    say math.sqrt(144)
}
```

Standard-library and local module behavior is planned, not implemented. See the [architecture direction](architecture.md) for the intended progression.

## Open design questions

The proposal still needs precise rules for type annotations, assignment, scope, operator precedence, errors, module resolution, and many other language details. These should be settled before treating this page as a stable specification.
