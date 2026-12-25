# Dwarf C — Systems Programming Language

Dwarf C is an experimental statically typed programming
language and compiler targeting C17.

This repository presents a technical case study of a
language developed under my technical direction using
AI-assisted software engineering.

## Design objectives

- Explicit, acyclic module dependencies.
- Compiler-managed module interfaces.
- Compile-time correctness and ownership checks.
- Portable C17 code generation.
- Reproducible verification and build provenance.

## Compilation pipeline

Dwarf C source -> semantic analysis -> generated C17
-> native C compiler -> executable.

## Verification

Compiler version: 0.3.1
Language version: 0.3
Platform: x86-64 Linux
Build configuration: Release, CMake and Ninja

| Host compiler | Tests passed | Wall time |
|---|---:|---:|
| Clang 23.1.7 | 28/28 | 67.18 s |
| GCC 16.2.1 | 28/28 | 69.28 s |

Both test runs used six parallel jobs.

The test suite covers language semantics, compiler
diagnostics, generated code, C interoperability,
ownership, concurrency and frontend fuzz testing.

A multi-module example was also successfully compiled
using both GCC and Clang as native C backends.

## My role

- Language design objectives and architectural decisions.
- Technical requirements and development direction.
- AI-assisted implementation and engineering workflows.
- Independent build verification and evaluation.

## Limitations

Dwarf C remains an experimental language.

The standalone compiler passes its registered test suite
under both tested host compilers. The broader ScriptEngine
repository has outstanding toolchain compatibility issues.

The complete compiler source is not distributed through
this portfolio repository.
