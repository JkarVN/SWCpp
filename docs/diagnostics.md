# SWC++ Diagnostics Registry

This document is the first registry of published SWC++ diagnostic codes.

It complements:

- `docs/error-model.md`
- `docs/safe-core.md`
- `docs/safety-model.md`

The purpose of this registry is to provide one place where diagnostic codes can be looked up quickly.

## Registry format

Each entry should include:

- code
- severity
- group
- status
- summary
- typical help text

Status meanings:

- `published` = stable enough to document publicly
- `reserved` = held for planned use, but not fully defined yet

## Published diagnostics

## `Wv001`

- Severity: `warning`
- Group: `CheckType`
- Status: `published`
- Summary: Prefer fixed-width integer types such as `int32_t` over width-ambiguous types such as `int` in safety-sensitive code.
- Typical help: `Please use int32_t`

## `Wf001`

- Severity: `warning`
- Group: `MainReturn`
- Status: `published`
- Summary: Prefer `EXIT_SUCCESS` and `EXIT_FAILURE` over raw integer literals in `main`.
- Typical help: `Please use EXIT_SUCCESS or EXIT_FAILURE`

## Reserved diagnostics

## `Eb001`

- Severity: `error`
- Group: `BorrowChecking`
- Status: `reserved`
- Summary: Mutable access conflicts with an active incompatible borrow.

## `El001`

- Severity: `error`
- Group: `Lifetime`
- Status: `reserved`
- Summary: A reference-like value escapes beyond the lifetime of its source storage.

## `Ei001`

- Severity: `error`
- Group: `Invalidation`
- Status: `reserved`
- Summary: A handle, iterator, span, or view is used after a modeled invalidating operation.

## `Ec001`

- Severity: `error`
- Group: `ContainerMutation`
- Status: `reserved`
- Summary: A modeled container is mutated during active iteration or other incompatible dependent use.

## `Ux001`

- Severity: `unsupported`
- Group: `ExternalBoundary`
- Status: `reserved`
- Summary: Verification crosses an external or untrusted boundary without sufficient semantic contract.

## `Um001`

- Severity: `unsupported`
- Group: `UnsupportedMacro`
- Status: `reserved`
- Summary: Macro behavior falls outside the current supported semantic model.

## `Um101`

- Severity: `unsupported`
- Group: `UnsupportedTemplate`
- Status: `reserved`
- Summary: Template behavior falls outside the currently verified subset.

## Notes

- Published codes should remain stable once implementation starts emitting them.
- Reserved codes can still evolve, but their intended family should remain consistent.
- This file should grow with the implementation, not drift away from it.
