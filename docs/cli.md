# SWC++ CLI Draft

This document sketches the initial command-line interface of SWC++.

The CLI should make SWC++ feel like a verification gate in front of an existing compiler.

## Core command shape

Example:

```text
swc++ src/main.cpp --compiler clang++
```

Possible expanded form:

```text
swc++ src/main.cpp --profile safe-core --compiler clang++
```

## Initial goals

- simple single-file execution
- explicit profile selection
- explicit compiler selection
- readable diagnostics

## Suggested options

- `--profile <name>`
- `--compiler <path-or-name>`
- `--emit-json`
- `--no-forward`
- `--project <path>`

## Expected behavior

- if verification fails, SWC++ reports diagnostics and does not forward compilation
- if verification succeeds, SWC++ may forward to the configured compiler
- if a construct is unsupported, SWC++ should say so explicitly

## Example output

```text
SWCpp warning[Wv001] CheckType: data type with unknown size: 'int'
--> src/main.cpp:5:17

Help: Please use int32_t
```

This CLI can evolve later, but it should stay centered on verification first.
