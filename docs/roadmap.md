# SWC++ Roadmap

This roadmap describes a realistic path for building Safety Wrapper C++ as a safety-oriented semantic front-end for C++.

The main rule behind this roadmap is simple:

Build proof-oriented safety in layers, and do not try to support all of C++ at once.

## Guiding strategy

SWC++ should grow in this order:

1. define the safety model
2. define the first supported subset of C++
3. build the front-end needed to understand that subset
4. enforce a small number of strong safety rules
5. expand language coverage carefully

The project should prefer:

- soundness over broad compatibility
- explicit rejection over weak guessing
- narrow success over vague coverage

## Phase 0: Foundation and definitions

Goal: define what the project is trying to prove.

Deliverables:

- project vision
- terminology glossary
- first problem statement
- first definition of "safe C++" inside SWC++
- first list of non-goals
- architecture notes for the verifier/front-end

Questions to answer:

- What safety properties are in scope first?
- What does SWC++ reject by design?
- What kinds of programs are considered unsupported, not unsafe?
- What is the difference between an error, a warning, and an unsupported construct?

Exit criteria:

- the team can explain the purpose of SWC++ in one page
- the first safety properties are written precisely
- the first subset boundary is documented

## Phase 1: Minimal language front-end

Goal: parse and understand a strict subset of modern C++.

Deliverables:

- lexer
- parser
- AST representation
- source span tracking
- basic diagnostics framework
- symbol tables
- basic name resolution

Initial language targets:

- translation units
- namespaces
- functions
- local variables
- structured blocks
- expressions
- references and value categories at a basic level
- simple class and struct declarations
- range-based `for`

Out of scope at first:

- advanced templates
- macro-heavy code
- full preprocessor compatibility
- compiler-specific extensions

Exit criteria:

- SWC++ can parse selected sample programs reliably
- syntax diagnostics are stable and readable
- the AST is rich enough for semantic analysis

## Phase 2: Semantic model and type reasoning

Goal: understand what the program means, not just what it looks like.

Deliverables:

- semantic analysis pass
- type representation
- scope and binding resolution
- function call resolution for a limited subset
- basic class member lookup
- value mutability model
- initial library semantic model for selected standard types

Priority semantic targets:

- variable declarations and assignments
- references, constness, and mutation
- function parameters and return values
- object identity and aliasing
- container operations for a small approved set

Exit criteria:

- SWC++ can produce a semantic model for supported programs
- types and symbol bindings are available to later analyses
- diagnostics can point to semantic conflicts, not just syntax failures

## Phase 3: Control flow and graph analysis

Goal: build the program relationships needed for verification.

Deliverables:

- control-flow graph
- data-flow framework
- object relationship graph
- borrow graph or equivalent ownership graph
- region or lifetime model
- invalidation tracking model

Priority checks:

- use after invalidation
- mutation during active read borrow
- conflicting mutable and immutable access
- lifetime escape in simple cases
- unsafe mutation in range-based loops

Exit criteria:

- SWC++ can reproduce the motivating borrow-conflict example
- the graph model is precise enough for a first safety proof pass
- basic safety errors are deterministic and explainable

## Phase 4: First proof-oriented safety profile

Goal: ship the first meaningful safety contract.

Deliverables:

- `safe-core` profile
- borrow checking rules for supported constructs
- lifetime rules for local objects and references
- banned or restricted operations list
- initial standard container safety rules
- documented error codes and messages

Possible early rules:

- no container mutation during active iteration unless proven safe
- no mutable borrow while immutable borrow is active
- no escaping reference to shorter-lived storage
- discourage ambiguous-width integer types such as `int`

Exit criteria:

- users can run SWC++ on a small project subset
- the tool rejects concrete unsafe programs with clear reasons
- accepted programs satisfy the documented `safe-core` guarantees

## Phase 5: Preprocessor, templates, and harder C++ semantics

Goal: expand toward real-world C++ without losing soundness.

Deliverables:

- preprocessing strategy
- macro expansion model or controlled integration boundary
- template declaration model
- template instantiation support for a restricted subset
- overload resolution expansion
- ADL support in controlled cases
- semantic interpreter for compile-time constructs where necessary

Important note:

This phase is likely one of the hardest parts of the whole project. It should be approached incrementally and with strict limits.

Exit criteria:

- SWC++ can handle carefully chosen generic code patterns
- unsupported template or macro behavior is rejected explicitly
- soundness is preserved for accepted constructs

## Phase 6: Standard library semantic profiles

Goal: model real behavior of selected library components.

Deliverables:

- semantic contracts for containers
- iterator invalidation tables
- reference stability rules
- ownership and mutation effects for common APIs
- approved safe subsets for selected standard library types

Priority library targets:

- `std::vector`
- `std::array`
- `std::span`
- `std::string`
- smart pointers
- optional and variant-like wrappers

Exit criteria:

- common library patterns can be checked with meaningful precision
- diagnostics refer to documented library semantics rather than hidden rules

## Phase 7: Annotations, profiles, and escape hatches

Goal: let users adopt SWC++ gradually without collapsing the model.

Deliverables:

- profile configuration
- explicit unsafe blocks or escape hatches
- annotations for trusted functions or wrappers
- suppression policy
- boundary rules for foreign or unknown code

Design constraint:

Escape hatches must be explicit, visible, and costly enough that they do not erase the value of the verifier.

Exit criteria:

- teams can adopt SWC++ incrementally
- trusted boundaries are explicit
- unsupported code paths do not silently weaken guarantees

## Phase 8: Tooling and developer workflow

Goal: make the verifier practical to use.

Deliverables:

- command-line interface
- machine-readable diagnostics
- compiler forwarding
- baseline project configuration
- documentation site
- examples and sample safe code patterns
- CI integration

Exit criteria:

- SWC++ can fit into a normal local and CI workflow
- output is readable by both humans and tooling

## Phase 9: Formalization and verification maturity

Goal: move closer to mathematically grounded claims.

Deliverables:

- formalized subset semantics
- formalized safety properties
- proof sketches or machine-checked components where feasible
- soundness notes and known limitations
- regression suite for accepted and rejected programs

Important note:

SWC++ does not need full formal verification of all C++ to be valuable. But if it claims proof-oriented safety, its supported subset and guarantees must become increasingly precise over time.

Exit criteria:

- guarantees are written in a form precise enough to audit
- known unsound areas are documented openly
- the project can justify what its safety claims mean

## Suggested implementation order

If the team is small, the most practical order is:

1. vision and safety model
2. diagnostics infrastructure
3. lexer and parser
4. AST and semantic model
5. control-flow and object graph
6. first borrow/lifetime checks
7. `safe-core` profile
8. limited library modeling
9. templates and macro strategy
10. tooling polish

## What success looks like

In the near term, success does not mean "supports all C++".

Success means:

- SWC++ has a clear safety model
- SWC++ accepts a small but useful subset
- SWC++ rejects important unsafe programs for principled reasons
- users understand what guarantees accepted code actually gets

## Immediate next documents

After this roadmap, the next useful documents are:

- `docs/safety-model.md`
- `docs/architecture.md`
- `docs/safe-core.md`
- `docs/glossary.md`

These documents should sharpen the project from vision into an executable engineering plan.
