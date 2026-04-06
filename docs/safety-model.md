# SWC++ Safety Model

This document defines the first safety model for Safety Wrapper C++.

Its purpose is to answer one central question:

What does it mean for a C++ program to be considered safe by SWC++?

This is not yet a formal specification. It is a design document that establishes the first precise boundaries, guarantees, and assumptions for the project.

## Core position

SWC++ does not aim to decide whether a program is "good" in a stylistic sense.

SWC++ aims to decide whether a supported C++ program satisfies a defined set of safety properties under the SWC++ model.

That means:

- accepted programs satisfy the documented safety guarantees of the current profile
- rejected programs are either:
  - proven to violate a safety rule, or
  - outside the supported subset, or
  - insufficiently understood to justify acceptance

This distinction matters. SWC++ should avoid pretending that "unsupported" and "unsafe" mean the same thing.

## Safety model goals

The first version of the model focuses on semantic safety properties that are both meaningful and realistically enforceable in a restricted subset of C++.

The first target areas are:

- alias safety
- mutation safety
- lifetime safety
- iterator and container validity
- reference escape safety
- selected type clarity rules

The model is intentionally narrower than "all undefined behavior in C++".

## What SWC++ tries to guarantee

Within the supported subset and under the active safety profile, SWC++ should aim to guarantee:

1. A value is not mutably accessed while it is still under an incompatible active borrow.
2. A reference does not outlive the storage it refers to.
3. Container mutation does not occur in contexts where it invalidates active iteration or dependent references, unless proven safe.
4. Object access does not occur through a model-known invalidated handle.
5. Selected dangerous ambiguities are rejected or warned on when they weaken verifiability.

In early versions, these guarantees apply only to constructs SWC++ explicitly models.

## What SWC++ does not guarantee yet

The initial safety model should not claim to solve all of C++ safety.

Out of scope for the early model:

- full concurrency safety
- full exception safety
- all forms of pointer arithmetic
- all undefined behavior categories
- all compiler extension behavior
- all template metaprogramming behavior
- full macro reasoning
- full ABI-level correctness

These may be addressed later, but they should not be implied by early acceptance.

## Safety domains

The model can be understood as several linked domains.

## 1. Ownership and borrow safety

SWC++ should model access to values in a way that can detect incompatible simultaneous usage.

At a minimum, the model needs to distinguish:

- read access
- mutable access
- moved or invalidated state where applicable
- active borrows created by iteration, references, or library operations

Core rule:

An object cannot be mutably accessed while an incompatible immutable or mutable borrow is active.

This is the rule behind the motivating example:

```cpp
std::vector<int> vec { 11, 15, 20 };

for (int x : vec) {
    if (x % 2 != 0) {
        vec.push_back(x);
    }
}
```

Under the SWC++ model, iterating over `vec` creates an active read-oriented relationship to the container or its iteration state. A `push_back` may mutate and invalidate that state, so the program should be rejected unless the model proves safety.

## 2. Lifetime safety

SWC++ should track whether references, views, or borrowed values can outlive the storage they depend on.

Core rule:

No accepted program may allow a modeled reference-like entity to escape beyond the lifetime of its source storage.

Examples of concerns in this domain:

- returning a reference to a local object
- storing a borrowed reference into longer-lived state
- capturing references into callbacks or objects with longer lifetime
- using iterators or spans after the source object changes or dies

## 3. Invalidation safety

Some operations do not merely mutate data. They invalidate previously valid views into data.

SWC++ should explicitly model invalidation effects for supported library types and language constructs.

Examples:

- `std::vector::push_back`
- `std::vector::reserve`
- `std::string` growth operations
- erase operations on containers
- reassignment of owning objects

Core rule:

A handle, iterator, view, or borrow that may be invalidated by a modeled operation cannot continue to be used as if still valid.

## 4. Alias and mutation safety

Two names may refer to the same underlying object. SWC++ must reason about this explicitly where possible.

The point is not to ban aliasing entirely. The point is to reject cases where aliasing makes safe reasoning impossible or reveals an actual conflict.

Core rule:

If two access paths may refer to the same object, and one path performs mutation while the other depends on incompatible stability guarantees, the program must be rejected unless safety can be established.

## 5. Type clarity and verifiability

Some C++ constructs are legal but weaken portability, precision, or verifiability.

In the first model, this category should be treated more softly than borrow or lifetime violations, but it still matters.

Examples:

- plain `int` where exact width matters to safety contracts
- implementation-defined sizes
- implicit conversions that blur ownership or lifetime reasoning

The model may treat these as:

- hard errors in strict profiles
- warnings in moderate profiles
- accepted but explicitly documented risks in permissive profiles

## Profiles

SWC++ should support the idea that safety guarantees depend on an active profile.

The first expected profile is:

- `safe-core`

`safe-core` should define:

- the supported subset
- the enforced rules
- the banned constructs
- the default severity of each rule family

Later profiles may be stricter or more permissive, but every accepted program must still have a clear contract.

## Program states under SWC++

For any analyzed construct, SWC++ should classify the result into one of three main states:

## Accepted

The construct is supported, understood, and satisfies the active safety rules.

## Rejected: unsafe

The construct is understood well enough to conclude that it violates a safety property.

Examples:

- mutable container mutation during active iteration
- reference escaping a shorter lifetime
- use of a known-invalidated iterator

## Rejected: unsupported or unproven

The construct is not accepted because SWC++ cannot currently model it with enough confidence.

Examples:

- unsupported macro interaction
- template behavior outside the verified subset
- unresolved aliasing through unmodeled external code

This state is essential to the integrity of the project. It is better to reject than to claim proof without a model.

## Errors, warnings, and unsupported constructs

The safety model should define the difference clearly.

## Error

An error means the program violates a rule required by the active profile, or enters a state that the profile disallows.

## Warning

A warning means the program is accepted under the current profile, but contains a construct that reduces clarity, portability, or future proof strength.

Warnings should not be used to hide known unsoundness.

## Unsupported

Unsupported means SWC++ does not provide sufficient semantic coverage for the construct. Depending on profile policy, this may be reported as an error or as a distinct unsupported diagnostic.

## Trust boundaries

Real programs interact with code that SWC++ may not fully model.

The safety model must therefore include trust boundaries.

Examples:

- foreign libraries
- inline assembly
- compiler intrinsics
- function bodies not available for analysis
- unverified wrappers marked as trusted

Principle:

Any trust boundary must be explicit. If SWC++ accepts code across such a boundary, the resulting guarantee must be clearly limited.

## Standard library modeling

The standard library is not just syntax support. It is part of the semantic model.

For early versions, SWC++ should define semantic contracts for a small number of standard library types. These contracts should include:

- whether operations mutate the owner
- whether operations may invalidate iterators or references
- whether returned values borrow from or own data
- whether aliasing is introduced

Without such contracts, many interesting safety claims cannot be made soundly.

## Assumptions

The first safety model depends on several assumptions:

- the accepted subset is narrower than full C++
- only modeled constructs receive strong guarantees
- library behavior is only trusted where SWC++ has explicit semantic knowledge
- unsupported behavior may be rejected even if valid under a normal C++ compiler
- soundness is more important than convenience

## Known tensions

This model has several built-in tensions that should be acknowledged early.

## Compatibility vs. soundness

The more C++ idioms SWC++ accepts, the harder it becomes to remain sound.

## Precision vs. usability

A highly conservative model may reject many real programs.

## Strength of guarantees vs. implementation complexity

Meaningful safety guarantees require deep semantic understanding, especially around templates, overload resolution, macros, and library contracts.

These tensions are normal. The project should manage them openly rather than hiding them behind vague messaging.

## First concrete rules for `safe-core`

The first version of `safe-core` should likely include rules such as:

1. No mutation of a modeled container while it is under active iteration, unless explicitly proven safe.
2. No mutable access through one path while an incompatible borrow exists through another path.
3. No return or storage of a reference-like entity beyond the lifetime of its source.
4. No continued use of a modeled iterator, span, or view after a modeled invalidating operation.
5. Warn or reject width-ambiguous primitive types in contexts where the profile requires precise type guarantees.

These rules are not complete, but they are strong enough to establish the identity of the project.

## What acceptance means

An accepted program under SWC++ should not be interpreted as:

- universally safe in every C++ sense
- free of logic bugs
- free of performance bugs
- fully verified against all UB categories

It should be interpreted as:

The program belongs to the supported subset, and satisfies the documented safety properties of the active SWC++ profile under the project’s current semantic model.

## Next work

After this document, the next technical documents should sharpen the model further:

- `docs/safe-core.md`
- `docs/architecture.md`
- `docs/glossary.md`
- library semantic contracts for supported standard types

Over time, this document should evolve from design intent toward a more formal, auditable specification.
