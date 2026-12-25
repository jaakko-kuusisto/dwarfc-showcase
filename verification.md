# Verification report

## Environment

- Platform: x86-64 Arch Linux
- Compiler under test: Dwarf C 0.3.1
- Language version: 0.3
- Build system: CMake and Ninja
- Configuration: Release
- Parallel jobs: 6

## Host compiler verification

| Compiler | Passed | Failed | Wall time |
|---|---:|---:|---:|
| Clang 23.1.7 | 28 | 0 | 67.18 s |
| GCC 16.2.1 | 28 | 0 | 69.28 s |

No source modifications or warning suppressions
were required for the standalone compiler.

## Native backend verification

The multi-module treasury example was compiled
using GCC and Clang as native C backends.

Both executables produced:

    Dwarven Treasury
    Final balance: 1400 gold
    Treasury is healthy.

The generated-code SHA-256 manifests were identical.

## Known limitations

The complete ScriptEngine build encountered
compatibility issues outside the Dwarf C targets.

These results establish compatibility for the tested
configurations, not universal C17 portability.

Test durations are not controlled performance benchmarks.
