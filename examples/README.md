# Multi-module treasury example

This example demonstrates:

- Explicit module declarations and imports.
- Public functions and typed parameters.
- Immutable local bindings.
- Cross-module function calls.
- Conditional control flow.
- Standard library output.

## Build and run

Requires Dwarf C 0.3.1 and a native C compiler.

From the repository root:

    dwarfc build --root examples --cc gcc -o build treasure
    ./build/treasure

Alternatively, use Clang:

    dwarfc build --root examples --cc clang -o build treasure

## Expected output

    Dwarven Treasury
    Final balance: 1400 gold
    Treasury is healthy.

The compiler is currently developed privately.
These examples document the language and its usage.
