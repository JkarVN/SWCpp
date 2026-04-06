# SWC++ `safe-core` Profile

This document defines the first intended safety profile of Safety Wrapper C++: `safe-core`.

`safe-core` is the profile that gives SWC++ its first practical identity. It is not a complete model of safe C++, and it is not a promise to support all language features. It is a deliberately narrow contract that trades breadth for soundness.

## Purpose

The purpose of `safe-core` is to provide:

- a clearly defined supported subset
- a small set of strong safety guarantees
- explicit rejection of constructs that weaken proof-oriented reasoning
- a practical starting point for implementation

If SWC++ accepts a program under `safe-core`, that acceptance should mean something precise and defensible.

## Design philosophy

`safe-core` follows these principles:

- accept less, but mean it
- reject unsupported constructs explicitly
- prefer semantic guarantees over heuristic warnings
- model real aliasing, lifetime, and invalidation hazards
- grow only when guarantees remain understandable

`safe-core` is not meant to be permissive. It is meant to be trustworthy.

## What `safe-core` guarantees

Within the supported subset, `safe-core` aims to guarantee:

1. No modeled mutable access occurs while an incompatible modeled borrow is active.
2. No modeled reference-like value outlives its source storage.
3. No modeled iterator, span, or view is used after a modeled invalidating operation.
4. No modeled container mutation occurs during active iteration unless explicitly proven safe by the model.
5. Selected ambiguous low-level constructs that weaken verifiability are either warned on or rejected.

These guarantees apply only inside the semantic boundary that SWC++ actually models.

## Supported subset: initial intent

The first version of `safe-core` should target a strict subset of modern C++ with predictable semantics.

### Language constructs that should be supported early

- translation units with ordinary source files
- namespaces
- free functions
- local variables
- structured blocks
- `if`, `else`, and simple loops
- range-based `for`
- basic class and struct declarations
- object construction in simple forms
- references and `const` in modeled cases
- function calls in the supported resolution subset

### Standard library areas that should be modeled early

- `std::vector`
- `std::array`
- `std::span`
- `std::string` in a restricted form
- smart pointers in restricted forms

### Constructs that should likely be rejected in early `safe-core`

- raw pointer arithmetic
- unsupported macro-driven control flow
- advanced template metaprogramming
- compiler-specific extensions
- inline assembly
- unchecked interaction with unanalyzed foreign code
- mutation patterns whose alias effects cannot be resolved

The profile should be strict by default, especially in the beginning.

## Rule families

`safe-core` should organize its checks by rule family, each with its own diagnostic category.

## 1. Borrow exclusivity

This family prevents incompatible simultaneous access to the same object.

Examples of violations:

- mutating a container while a range-based loop is actively borrowing it
- mutating through one alias while another alias depends on immutable stability
- two overlapping mutable borrows of the same modeled object

Expected severity:

- error

## 2. Lifetime validity

This family ensures that modeled references and views do not outlive their source.

Examples of violations:

- returning a reference to a local variable
- storing a borrowed view into longer-lived state
- keeping a span alive after its source object is destroyed or replaced

Expected severity:

- error

## 3. Invalidation safety

This family prevents continued use of handles after known invalidating operations.

Examples of violations:

- using a `std::vector` iterator after `push_back` in a context where reallocation may occur
- using a view after reassignment of the owning object
- assuming reference stability after an operation modeled as invalidating

Expected severity:

- error

## 4. Alias-sensitive mutation

This family covers mutation that is dangerous because of unresolved or conflicting aliases.

Examples of violations:

- mutating through one path while another path may observe incompatible state
- calling a function with aliasing relationships that violate the profile’s borrow rules

Expected severity:

- error when conflict is established
- unsupported when the alias relation cannot be modeled soundly

## 5. Type clarity and width certainty

This family improves portability and makes future proofs sharper.

Examples:

- plain `int` in profile-sensitive code paths
- implementation-defined numeric assumptions
- conversions that blur exact type intent

Expected severity:

- warning by default
- may become error under stricter future profiles

## Acceptance classes

Under `safe-core`, a program element should fall into one of the following classes.

## Accepted

The construct is supported, modeled, and satisfies the profile rules.

## Rejected: rule violation

The construct is supported well enough for SWC++ to conclude that it breaks a `safe-core` rule.

## Rejected: unsupported

The construct lies outside the modeled subset or requires semantic knowledge that `safe-core` does not yet have.

`safe-core` should be proud to reject unsupported constructs. That is a sign of boundary discipline, not weakness.

## Diagnostics policy

The profile should have a consistent diagnostic policy.

### Errors

Used when:

- a rule is violated
- a construct is forbidden by profile design
- a construct cannot be accepted without breaking soundness

### Warnings

Used when:

- the program is accepted
- the construct weakens clarity, portability, or proof strength
- the issue does not invalidate the current profile contract

Warnings should not be used as a fallback for truly unsupported semantics.

### Help messages

Used when:

- SWC++ can suggest a more verifiable alternative
- a safer library type or coding pattern exists
- the rejection is fixable through a clear refactor

Example:

```text
SWCpp warning[Wv001] CheckType: data type with unknown size: 'int'
Help: Please use int32_t
```

## Example guarantees and rejections

## Example 1: mutation during iteration

```cpp
std::vector<int> vec { 11, 15, 20 };

for (int x : vec) {
    if (x % 2 != 0) {
        vec.push_back(x);
    }
}
```

Expected result under `safe-core`:

- rejected with a borrow/invalidation error

Reason:

The loop creates active iteration state over `vec`. `push_back` may mutate and invalidate that state.

## Example 2: returning a dangling reference

```cpp
const int& bad_ref() {
    int x = 42;
    return x;
}
```

Expected result under `safe-core`:

- rejected with a lifetime error

Reason:

The returned reference outlives its source storage.

## Example 3: width-ambiguous primitive type

```cpp
int counter = 0;
```

Expected result under early `safe-core`:

- accepted with a warning, or rejected in stricter configurations

Reason:

The width and portability guarantees of `int` are weaker than fixed-width types.

## Library modeling expectations

`safe-core` cannot function well without semantic contracts for selected standard library types.

At minimum, each modeled library type should document:

- borrow-producing operations
- mutation-producing operations
- invalidating operations
- ownership-returning operations
- reference/view-returning operations

For example, `std::vector` should eventually have a contract that describes:

- when iterators and references may be invalidated
- which methods mutate capacity or storage
- which returned values borrow from the container

## Unknown code and trusted boundaries

If code crosses outside the modeled subset, `safe-core` should not silently preserve the same guarantee strength.

Examples:

- calling external code without a trusted contract
- interacting with opaque wrappers
- passing modeled references into unanalyzed low-level code

Possible outcomes:

- reject
- require explicit trusted annotation
- downgrade guarantees in a controlled and visible way

The default should favor rejection unless the trust mechanism is explicit.

## Non-goals of `safe-core`

`safe-core` does not try to:

- support all valid C++ programs
- prove absence of every form of undefined behavior
- replace compiler optimization or code generation
- validate business logic correctness
- eliminate all manual escape hatches forever

Its job is narrower and more important:

Define the first subset of C++ for which SWC++ can make real safety claims.

## Implementation priorities

To make `safe-core` real, implementation should likely proceed in this order:

1. diagnostics and error taxonomy
2. AST and semantic bindings
3. control-flow graph
4. borrow and lifetime graph
5. first library contracts, especially `std::vector`
6. rule engine for `safe-core`
7. sample programs and regression suite

## Exit criteria for the first usable version

The first usable `safe-core` should satisfy conditions like these:

- it can reject the motivating mutation-during-iteration example
- it can reject basic dangling-reference programs
- it can explain why a construct is unsupported
- it can produce readable diagnostics with rule identifiers
- it has documented semantics for at least a few standard library types

## Future evolution

`safe-core` is meant to be the first trustworthy profile, not the final one.

Later profiles may:

- support more language constructs
- introduce explicit `unsafe` escape hatches
- tighten type rules
- strengthen library contracts
- formalize proofs more deeply

But every later profile should still preserve the central idea established here:

Acceptance must correspond to a real and documented safety contract.
