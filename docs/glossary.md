# SWC++ Glossary

This document defines the core terms used across the SWC++ project.

Its purpose is not to provide mathematically formal definitions yet. Its purpose is to keep the project consistent, especially when moving from vision documents into design and implementation.

## Accepted program

A program, construct, or operation that lies inside the supported subset and satisfies the active safety profile.

Acceptance in SWC++ does not mean universal C++ safety. It means the construct satisfies the guarantees documented by the active SWC++ profile under the current semantic model.

## Active profile

The currently selected safety contract that determines which rules are enforced, which constructs are supported, and how diagnostics are classified.

Example:

- `safe-core`

## Alias

A second access path, name, or handle that may refer to the same underlying object as another path.

Aliasing is not automatically forbidden. It becomes important when it affects mutation, lifetime, or reasoning precision.

## Alias-sensitive mutation

Mutation whose safety depends on whether two or more access paths may refer to the same underlying object.

## Analysis graph

A graph representation used to support semantic verification.

Examples:

- control-flow graph
- borrow graph
- lifetime graph
- invalidation graph
- object graph

## AST

Abstract Syntax Tree.

A structural representation of parsed source code. In SWC++, AST is an important early representation, but not the final verification model.

## Borrow

A modeled temporary right to access a value, object, or storage without taking full ownership of it.

SWC++ uses the term to reason about read access, mutable access, iteration state, and other reference-like relationships.

## Borrow conflict

A situation where one borrow or access mode is incompatible with another active borrow or access mode on the same modeled object.

## Borrow graph

A graph or equivalent representation that records borrow-producing relationships, borrow scope, and conflicts between access modes.

## Boundary diagnostic

A diagnostic emitted when analysis crosses a trust boundary, unsupported region, or external semantic area that weakens or blocks verification.

## Call graph

A graph describing call relationships between functions or callable entities, usually in a restricted or approximate form in early SWC++.

## Compiler forwarding

The step where SWC++ passes accepted code to an existing compiler such as Clang or GCC after verification succeeds.

## Compiler integration layer

The architectural subsystem responsible for connecting SWC++ to an existing compiler toolchain.

## Conflict

A modeled incompatibility between accesses, borrows, lifetimes, or invalidation states that causes rejection under the active profile.

## Constness

The modeled immutability properties associated with a value, reference, or access path.

In SWC++, constness matters because it affects which borrows and mutations are compatible.

## Control-flow graph

CFG.

A graph describing the possible flow of execution through a function or program fragment.

## Data-flow analysis

An analysis technique that tracks how facts move through a program as execution flows from one point to another.

In SWC++, data-flow supports borrow, lifetime, invalidation, and safety-rule reasoning.

## Diagnostic

A structured message emitted by SWC++ to explain an error, warning, or unsupported construct.

A diagnostic should normally include a code, severity, source location, explanation, and possibly a help message.

## Driver

The orchestration layer that runs SWC++ as a tool.

It handles configuration, inputs, profile selection, pipeline execution, and output formatting.

## Error

A diagnostic outcome indicating either:

- a rule violation under the active profile, or
- a construct that cannot be accepted without breaking soundness

## External code

Code outside the current verified semantic boundary.

Examples:

- foreign libraries
- opaque binaries
- compiler intrinsics
- bodies unavailable for analysis

## Formalization

The process of moving project definitions and guarantees toward a precise, auditable, and eventually more mathematical specification.

## Front-end

The part of the system that reads, parses, and semantically understands source code before any backend compilation step.

In SWC++, the front-end is the heart of the verifier.

## Graph analysis

Reasoning performed over graph-based representations such as CFGs, object graphs, borrow graphs, and lifetime graphs.

## Invalidation

A modeled state change where a previously valid iterator, reference, view, handle, or borrow-dependent entity may no longer be safe to use.

## Invalidation graph

A representation that tracks where invalidating operations occur and which dependent entities may be affected.

## Library semantic contract

A documented semantic model for a library type or operation.

It should describe behavior relevant to safety, such as mutation, borrowing, ownership, invalidation, and aliasing.

## Lifetime

The modeled duration for which storage, an object, or a reference-like relationship remains valid.

## Lifetime escape

A situation where a reference-like entity may outlive the storage or object it depends on.

## Lifetime graph

A representation used to reason about storage duration, reference dependencies, and escape relationships.

## Macro modeling

The strategy SWC++ uses to understand, restrict, or reject macro behavior for sound verification.

## Modeled construct

A construct whose semantics SWC++ understands well enough to use in its verification logic.

Only modeled constructs can receive strong acceptance guarantees.

## Mutability

The modeled ability of a value or object to be changed through a given access path.

## Object graph

A representation of object identities and relationships between objects, references, views, and access paths.

## Ownership

The modeled notion that a value, storage location, or object is controlled by a particular entity with authority over its lifetime and mutation.

SWC++ may not model ownership exactly like another language. The term should always be interpreted within SWC++’s own safety model.

## Parser

The subsystem that converts tokens into syntax structure.

## Profile

A named bundle of safety rules, support boundaries, and diagnostic policy.

Profiles define what SWC++ guarantees for accepted code.

## Proof-oriented safety

A design goal where acceptance is based on explicit semantic reasoning and documented guarantees, rather than heuristic suspicion alone.

## Range-based iteration

The C++ `for (x : container)` style iteration form.

In SWC++, this form is especially important because it often creates active iteration-related borrow and invalidation constraints.

## Reference-like entity

Any modeled construct that behaves like a reference, view, iterator, span, borrow, or similar dependent access into another object’s storage.

## Region

A modeled scope or lifetime area used to reason about where storage or borrows remain valid.

## Rejected: unsafe

A result where SWC++ understands enough to conclude that a safety rule is violated.

## Rejected: unsupported

A result where SWC++ does not model the construct sufficiently to justify acceptance.

This is not the same as proving the construct unsafe.

## Resolution

The process of determining the meaning of a name, function call, member access, overload set, or template use.

## Rule engine

The subsystem that maps semantic analysis facts to profile rules and diagnostic outcomes.

## Safe subset

The subset of C++ constructs that a given SWC++ profile supports strongly enough to verify.

## `safe-core`

The first intended SWC++ safety profile.

It defines the initial supported subset, rule families, and guarantee boundaries for the project.

## Safety contract

The documented meaning of acceptance under a given profile.

It states what SWC++ guarantees, what it does not guarantee, and where trust boundaries exist.

## Safety model

The conceptual framework that defines what safety properties SWC++ tries to enforce and how acceptance should be interpreted.

## Semantic analysis

The phase that turns syntax into meaning by resolving names, types, bindings, access modes, and other program facts.

## Semantic front-end

A front-end that does not stop at parsing. It constructs a meaning model of the program that can support verification.

## Semantic IR

An internal representation that captures resolved program meaning more explicitly than raw AST.

Its purpose in SWC++ is verification, not machine code generation.

## Soundness

The property that accepted code should not receive stronger guarantees than the verifier can justify from its model.

In practical SWC++ terms, soundness means it is better to reject than to accept code without enough semantic justification.

## Source span

A precise mapping from an internal representation back to a location in the source file.

Used for diagnostics and explanation.

## Standard library modeling

The process of defining semantic contracts for selected standard library components so that SWC++ can reason about them.

## Supported subset

The portion of C++ and library behavior that SWC++ currently models well enough to analyze with confidence.

## Syntax layer

The architectural part of SWC++ responsible for tokenization, parsing, AST generation, and syntax diagnostics.

## Template instantiation

The compile-time process by which a template is turned into a concrete form for a particular set of arguments.

This is one of the hardest semantic areas SWC++ must eventually address.

## Trust boundary

A point where SWC++ must rely on assumptions, annotations, or external guarantees instead of its own full semantic model.

Examples:

- external library calls
- trusted wrappers
- compiler intrinsics

## Trusted annotation

An explicit marker indicating that a construct, function, or boundary is being accepted under declared trust rather than full local verification.

## Type clarity

The degree to which a type choice supports portability, precision, and verification.

Examples:

- fixed-width integers usually provide stronger type clarity than plain `int`

## Unsupported construct

A construct that lies outside the current supported subset or requires semantic reasoning that SWC++ does not yet provide.

## Verification

The act of deciding, using explicit semantic reasoning, whether a construct satisfies the active safety contract.

## Verification graph layer

The architectural subsystem that builds CFGs and other graph structures used by the safety analyses.

## Verifier

The part of SWC++ that determines whether code satisfies the active safety profile.

## Warning

A diagnostic outcome indicating that accepted code contains a construct that weakens clarity, portability, or future proof strength, without invalidating the current acceptance contract.
