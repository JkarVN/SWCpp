# SWC++ Error Model and Diagnostic Codes

This document defines the intended diagnostic model for SWC++.

Its goal is to make diagnostics:

- consistent
- readable
- expandable
- semantically meaningful

A diagnostic in SWC++ is not just a message. It is part of the safety contract of the tool.

## Purpose

The diagnostic system should answer four questions clearly:

1. What happened?
2. Why did it happen?
3. How severe is it?
4. What should the user do next?

To support that, each diagnostic should have:

- a stable code
- a category
- a severity
- a short title
- a primary source location
- optional secondary source locations
- an explanation
- an optional help message

## Diagnostic classes

SWC++ diagnostics should be grouped into three top-level classes:

- `error`
- `warning`
- `unsupported`

## Error

An `error` means one of the following:

- a safety rule has been violated
- the active profile forbids the construct
- the construct cannot be accepted without breaking soundness

Errors reject the current program unit under the active profile.

Example:

```text
SWCpp error[Ev072] BorrowChecking: cannot borrow `vec` as mutable because it is also borrowed as immutable
--> src/main.cpp:8:13
```

## Warning

A `warning` means the program is still accepted under the active profile, but contains a construct that weakens:

- type clarity
- portability
- proof strength
- future maintainability of the safety model

Warnings should not be used to hide real soundness gaps.

Examples:

- use of `int` instead of a fixed-width integer type
- returning `0` or `1` directly from `main` instead of using named intent

## Unsupported

An `unsupported` diagnostic means SWC++ does not yet model the construct well enough to justify acceptance.

This is not the same as proving the construct unsafe.

Examples:

- unsupported macro behavior
- unsupported template instantiation pattern
- unresolved behavior crossing untrusted external code

Depending on implementation policy, `unsupported` may appear as its own visible class or be emitted as a specialized error-level diagnostic.

## Diagnostic structure

Each diagnostic should follow a structure similar to this:

```text
SWCpp <severity>[<code>] <group>: <message>
--> <file>:<line>:<column>

Help: <suggested improvement>
```

Example:

```text
SWCpp warning[Wv001] CheckType: data type with unknown size: 'int'
--> src/main.cpp:5:17

Help: Please use int32_t
```

## Code format

The proposed code format is:

`<SeverityLetter><DomainLetter><Number>`

Examples:

- `Wv001`
- `Wf001`
- `Ev072`

Meaning:

- `SeverityLetter`
  - `E` = error
  - `W` = warning
  - `U` = unsupported
- `DomainLetter`
  - indicates the diagnostic family or subject area
- `Number`
  - a zero-padded identifier within that family

## Suggested domain letters

The exact set may evolve, but an initial scheme could be:

- `v` = variable or value usage
- `f` = function usage
- `t` = type system and type clarity
- `b` = borrow and ownership rules
- `l` = lifetime rules
- `i` = invalidation rules
- `c` = container and collection rules
- `m` = macro or metaprogramming rules
- `p` = profile or policy rules
- `x` = external boundary or trust issues

This scheme does not need to be perfect on day one, but it should stay stable once published.

## Severity conventions

Severity should describe the effect on acceptance, not just the emotional tone of the message.

### `E`

Use `E` when:

- the program must be rejected
- a rule violation is established
- acceptance would overstate safety guarantees

### `W`

Use `W` when:

- the program remains accepted
- the issue is advisory or profile-soft
- the message encourages a more precise or safer form

### `U`

Use `U` when:

- SWC++ lacks the semantic coverage needed to accept the construct honestly

If the implementation chooses not to expose `unsupported` as a visible severity word, the code family should still preserve that distinction.

## Diagnostic groups

Each diagnostic should also include a textual group label that gives humans a fast clue about the kind of issue.

Examples:

- `CheckType`
- `MainReturn`
- `BorrowChecking`
- `Lifetime`
- `Invalidation`
- `UnsupportedTemplate`

These group names should remain short and consistent.

## Help text policy

Help text should be used when SWC++ can suggest a better alternative with confidence.

Good help text:

- is specific
- is actionable
- avoids lecturing
- prefers one concrete next step

Bad help text:

- is vague
- gives multiple unrelated fixes at once
- pretends certainty where SWC++ only has suspicion

## Primary and secondary locations

Many diagnostics need more than one source location.

Examples:

- a borrow conflict may need to show both the mutable access and the active immutable borrow
- a lifetime error may need to show both the escaping reference and the short-lived source

The model should therefore support:

- one primary location
- zero or more secondary locations

This is especially important for semantic diagnostics.

## Stability policy

Diagnostic codes should be treated as part of the public interface of SWC++.

That means:

- published codes should not be renamed casually
- meanings should remain stable over time
- documentation should track code definitions
- tests should lock expected diagnostics where practical

Users should be able to rely on codes in CI and documentation.

## First warning codes

The project already has two good early warning candidates.

## `Wv001` - precise integer type preferred

Category:

- warning

Domain:

- variable or value usage

Group:

- `CheckType`

Intent:

Warn when a program uses an integer type such as `int` in contexts where width ambiguity weakens portability or verification clarity.

Example message:

```text
SWCpp warning[Wv001] CheckType: data type with unknown size: 'int'
--> src/main.cpp:5:17

Help: Please use int32_t
```

Reasoning:

- `int` is valid C++, but its width is implementation-defined
- fixed-width integers communicate stronger intent
- fixed-width integers are easier to use in safety-oriented reasoning

Expected profile behavior:

- warning in early `safe-core`
- possibly error in stricter future profiles

## `Wf001` - named `main` exit result preferred

Category:

- warning

Domain:

- function usage

Group:

- `MainReturn`

Intent:

Warn when `main` returns a raw literal such as `0` or `1` instead of using `EXIT_SUCCESS` or `EXIT_FAILURE`.

Example message:

```text
SWCpp warning[Wf001] MainReturn: prefer EXIT_SUCCESS or EXIT_FAILURE instead of raw integer literals in `main`
--> src/main.cpp:14:12

Help: Please use EXIT_SUCCESS or EXIT_FAILURE
```

Reasoning:

- named exit codes communicate intent more clearly
- the code becomes easier to audit
- the rule encourages explicitness in externally visible program behavior

Expected profile behavior:

- warning in early profiles

## First error code families

The project should also reserve families for core semantic rule violations.

Examples:

- `Eb***` for borrow rule violations
- `El***` for lifetime rule violations
- `Ei***` for invalidation rule violations
- `Ec***` for container mutation conflicts

The exact numbering can be assigned later, but the family structure should be decided early.

## Example semantic diagnostic

```text
SWCpp error[Eb072] BorrowChecking: cannot borrow `vec` as mutable because it is also borrowed as immutable
--> src/main.cpp:8:13
note: immutable borrow begins here
--> src/main.cpp:6:18
```

This example shows why codes, group names, and multiple locations all matter.

## Suggested code allocation policy

To keep the code space organized:

- reserve `001-049` for style-of-safety warnings and clarity rules
- reserve `050-099` for core semantic conflicts
- reserve `100-149` for profile and policy enforcement
- reserve `150-199` for unsupported language constructs

This can change, but using blocks early will reduce churn later.

## Documentation policy

Each published diagnostic code should eventually have:

- code
- name
- severity
- profile behavior
- trigger condition
- rationale
- example
- suggested fix if applicable

This can live in:

- the main error model document
- a generated diagnostics reference
- or dedicated diagnostic family documents later

## Non-goals

The diagnostic system is not trying to:

- mimic compiler wording exactly
- maximize the number of warnings
- act as a generic style linter
- hide uncertainty behind confident language

Its role is narrower and more important:

Communicate SWC++ safety decisions precisely and consistently.

## Immediate next step

After this document, the project should likely create:

- a diagnostics registry file or table
- the first published list of warning and error families
- sample outputs for `safe-core`

That will allow implementation and documentation to evolve together.
