# SWC++ Initial Language Subset

This document describes the first intended language subset for SWC++.

The purpose of this subset is not to mirror all of C++. Its purpose is to define the first area where strong safety reasoning is realistic.

## Principles

The initial subset should be:

- small
- understandable
- semantically modelable
- useful enough to prove the first safety rules

## Included early

- translation units
- namespaces
- free functions
- local variables
- block scopes
- `if` and `else`
- simple `for` and `while`
- range-based `for`
- basic expressions
- references in modeled cases
- `const` in modeled cases
- simple `struct` and `class`
- straightforward function calls

## Included later

- function overloading beyond the simplest supported subset
- richer class semantics
- restricted templates
- selected `constexpr` behavior
- richer library-based views and wrappers

## Excluded early

- raw pointer arithmetic
- unrestricted macro-heavy code
- advanced template metaprogramming
- inline assembly
- compiler-specific extensions
- highly dynamic alias patterns that cannot be modeled soundly

## Why the subset matters

Without a strict subset boundary, SWC++ risks collapsing into a vague analyzer that tries to comment on everything without proving enough about anything.

The subset is not a weakness. It is the foundation of soundness.
