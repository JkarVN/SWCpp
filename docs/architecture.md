# SWC++ Architecture

This document describes the intended architecture of Safety Wrapper C++.

The goal of the architecture is not to build a traditional compiler that focuses on optimization and code generation. The goal is to build a semantic verification front-end that can understand enough of C++ to reject unsafe programs and forward accepted ones to an existing compiler toolchain.

In short:

`C++ source -> SWC++ front-end/verifier -> existing compiler/backend`

## Architectural position

SWC++ should be understood as:

- a wrapper at the workflow level
- a semantic front-end at the technical level
- a verifier before code generation

This means the architecture must prioritize:

- precise parsing
- strong semantic modeling
- graph-based reasoning
- explicit safety diagnostics
- controlled integration with existing compilers

It does not need to prioritize:

- machine code generation
- optimization passes
- backend portability for code emission

## High-level pipeline

The intended processing pipeline is:

1. source loading
2. lexical analysis
3. parsing
4. AST construction
5. semantic analysis
6. intermediate semantic graph construction
7. control-flow and data-flow analysis
8. borrow, lifetime, alias, and invalidation analysis
9. rule evaluation under the active safety profile
10. diagnostic emission
11. compiler forwarding for accepted programs

This pipeline is intentionally front-end heavy.

## Top-level subsystems

The system should be organized around a small number of major subsystems.

## 1. Driver and orchestration layer

The driver is responsible for the outer workflow of SWC++.

Responsibilities:

- read command-line options
- load project configuration
- determine the active safety profile
- discover source files and translation units
- invoke the analysis pipeline
- format diagnostics
- forward accepted translation units to the configured compiler

The driver should remain thin. It coordinates the system, but should not own language semantics.

## 2. Front-end language layer

This layer is responsible for understanding the source text as C++ syntax.

Responsibilities:

- tokenization
- parsing
- source span tracking
- syntax diagnostics
- AST creation

This layer should be deterministic and loss-aware enough to support high-quality diagnostics later.

Outputs:

- token stream
- syntax tree or AST
- source mapping information

## 3. Semantic layer

This layer converts syntax into meaning.

Responsibilities:

- scope creation
- symbol binding
- name lookup
- type representation
- function and member resolution in the supported subset
- value category and mutability modeling
- object identity modeling

This layer is where SWC++ starts to become more than a parser. It should define the semantic objects that later analyses can reason about.

Outputs:

- semantic symbols
- typed expressions
- resolved declarations
- initial object and access relationships

## 4. Verification graph layer

This layer builds the core representations used by safety analysis.

Possible graph forms:

- control-flow graph
- data-flow facts
- object graph
- borrow graph
- lifetime or region graph
- invalidation graph
- call graph in a restricted form

This layer matters because many SWC++ decisions cannot be made from AST alone.

Examples:

- whether a mutation conflicts with an active borrow
- whether a reference escapes its source lifetime
- whether an iterator remains valid across a path

## 5. Rule engine and safety profiles

This layer evaluates the active safety contract.

Responsibilities:

- load or activate the selected profile, such as `safe-core`
- map analysis facts to rule conditions
- assign severity and diagnostic codes
- determine accepted, unsafe, and unsupported outcomes

The rule engine should not duplicate low-level semantic work. It should consume already-built semantic facts and make policy decisions.

## 6. Library semantic contracts

SWC++ cannot be credible without semantic knowledge of selected standard library types and operations.

This subsystem should define contracts for modeled library components.

Each contract should describe:

- ownership behavior
- borrow-producing behavior
- mutation behavior
- invalidation behavior
- return value semantics
- aliasing implications

Examples of early targets:

- `std::vector`
- `std::array`
- `std::span`
- `std::string`
- smart pointers

This subsystem is effectively part of the verifier’s semantic knowledge base.

## 7. Compiler integration layer

Accepted programs should continue into an existing C++ toolchain.

Responsibilities:

- invoke the selected compiler, such as Clang or GCC
- pass through the source or compilation command
- preserve compatibility with the host build flow where possible
- maintain clear separation between SWC++ diagnostics and compiler diagnostics

This layer should make SWC++ feel like a safety gate inserted before normal compilation.

## Core data representations

SWC++ should rely on a few durable internal representations rather than mixing everything into the AST.

## Tokens

Used for:

- parsing
- low-level syntax recovery
- precise source diagnostics

## AST

Used for:

- structural syntax representation
- later semantic binding
- high-level source navigation

The AST should not be treated as the final analysis model.

## Semantic IR

SWC++ should likely define a semantic intermediate representation beyond raw AST.

Possible purpose:

- normalized expression and statement meaning
- resolved symbol references
- explicit object and access nodes
- easier graph construction

This semantic IR does not need to look like LLVM IR or a codegen IR. Its job is verification, not optimization.

## Analysis graphs

These graphs should support:

- path-sensitive reasoning where needed
- borrow and lifetime tracking
- invalidation propagation
- conflict detection

The exact representation may evolve, but the architecture should assume graph-based analysis from the start.

## Suggested phase boundaries

The architecture becomes easier to maintain if each phase has a clear contract.

## Phase A: Syntax

Input:

- source text

Output:

- AST with source spans

## Phase B: Semantics

Input:

- AST

Output:

- resolved symbols
- typed nodes
- semantic facts

## Phase C: Verification modeling

Input:

- semantic facts

Output:

- CFG
- borrow/lifetime/alias/invalidation graphs

## Phase D: Rule evaluation

Input:

- verification graphs
- active profile

Output:

- diagnostics
- accepted or rejected result

This separation should reduce accidental coupling and make testing easier.

## Handling unsupported complexity

C++ contains many features that can easily destroy soundness if accepted too early.

The architecture should therefore support explicit unsupported outcomes as a first-class result.

Examples:

- macro behavior outside the supported model
- template behavior outside the supported instantiation subset
- external code without trusted contracts
- unresolved overload sets that depend on unmodeled rules

Architectural principle:

If a later phase cannot justify acceptance, it must be able to report "unsupported" without pretending the construct is safe.

## Templates, macros, and compile-time behavior

These parts of C++ are hard enough that the architecture should acknowledge them explicitly rather than hiding them inside generic semantic analysis.

The system will likely need a dedicated subsystem or tightly controlled sub-pipeline for:

- preprocessing strategy
- macro expansion modeling
- template declaration and instantiation
- overload resolution
- ADL
- compile-time interpretation for selected constructs

This subsystem should be incremental. It does not need full generality in the first implementation.

## Error model

The architecture should support at least three diagnostic outcomes:

- rule violation
- unsupported construct
- advisory warning

Each diagnostic should carry:

- code
- category
- severity
- primary source location
- optional secondary locations
- explanation
- optional help text

Good diagnostics are part of the product, not a cosmetic layer.

## Trust and boundary management

SWC++ must not silently assume semantic knowledge it does not have.

The architecture should therefore model trust boundaries explicitly.

Examples:

- calls into unverified external code
- compiler intrinsics
- inline assembly
- trusted wrappers

This suggests the need for:

- trust annotations or metadata
- boundary diagnostics
- downgraded guarantee tracking where trust is injected

## Configuration model

The architecture should support project-level configuration without letting configuration destroy the meaning of safety claims.

Likely configuration areas:

- active profile
- selected compiler backend
- include paths and project inputs
- trust boundary declarations
- warning policy
- library modeling policy for supported types

Configuration should refine the verifier, not turn it into an arbitrary lint engine.

## Testing strategy implied by the architecture

The architecture suggests several layers of testing.

### Syntax tests

- tokenization tests
- parser recovery tests
- AST shape tests

### Semantic tests

- symbol resolution tests
- type reasoning tests
- binding and lookup tests

### Verification tests

- borrow conflict tests
- lifetime escape tests
- invalidation tests
- alias-sensitive mutation tests

### Contract tests

- standard library semantic contract tests
- profile behavior tests
- accepted versus rejected corpus tests

### End-to-end tests

- CLI behavior
- diagnostic formatting
- compiler forwarding

## Implementation guidance

To keep the system manageable, the architecture should evolve with these rules:

- avoid embedding safety policy directly into parsing
- avoid making AST nodes carry too much derived semantic state
- isolate library contracts from parser logic
- keep the rule engine separate from raw fact generation
- design unsupported outcomes early, not as an afterthought

## First practical architecture slice

The first architecture slice that is worth building should probably include:

1. driver
2. lexer
3. parser
4. AST
5. basic semantic binding
6. minimal CFG
7. first `std::vector` semantic contract
8. borrow and invalidation check for range-based iteration
9. diagnostic engine

That slice is narrow, but it is enough to demonstrate the project’s core idea.

## Long-term architectural character

If SWC++ succeeds, it should grow into:

- a semantic verifier with clear safety contracts
- a front-end with its own internal meaning model of C++
- a safety gate that fits existing build systems

It should not drift into:

- a generic style linter
- a vague warning aggregator
- a partial compiler that makes undocumented promises

The architecture should always serve the central mission:

Understand enough C++ semantics to make safety acceptance meaningful.
