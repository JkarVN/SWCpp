# Safety Wrapper C++ (SWC / SWC++)

Safety Wrapper C++ is a safety-oriented semantic front-end for C++.

Its goal is not to replace C++, and not to behave like a traditional static analyzer that only emits best-effort diagnostics. The goal is to place a strong verification layer in front of an existing C++ compiler so that unsafe programs can be rejected before code generation.

In short:

`C++ source -> SWC++ verifier/front-end -> existing C++ compiler/backend`

## Why SWC++ exists

C++ gives developers power, but many classes of bugs remain possible:

- invalid iterator and reference usage
- aliasing and mutation conflicts
- lifetime violations
- unsafe container mutation during iteration
- hidden undefined behavior behind valid syntax

Traditional static analyzers help, but they usually operate as advisory tools. They report suspicious patterns, but they do not define a safety model for the program as a whole.

SWC++ aims higher. It tries to understand program semantics deeply enough to prove or reject concrete safety properties.

## Not just another static analyzer

SWC++ is called a wrapper because it wraps the existing C++ workflow rather than inventing a separate production language.

However, at the technical level, this wrapper must be much deeper than a linter:

- it must parse C++ itself
- it must build its own semantic model
- it must analyze control flow and relationships between values
- it must enforce additional safety rules before the normal compiler runs

That means SWC++ is product-wise a wrapper, but technically it is close to a dedicated semantic front-end.

## Example

Source:

```cpp
#include <iostream>
#include <vector>

int main() {
    std::vector<int> vec { 11, 15, 20 };

    for (int x : vec) {
        if (x % 2 != 0) {
            vec.push_back(x);
        }

        std::cout << x << std::endl;
    }

    return 0;
}
```

Possible SWC++ output:

```text
swc++ src/main.cpp compiler=clang++

SWCpp error[Ev072] BorrowChecking: cannot borrow `vec` as mutable because it is also borrowed as immutable
--> src/main.cpp:8:13

SWCpp warning[Wv001] CheckType: data type with unknown size: 'int'
--> src/main.cpp:5:17

Help: Please use int32_t
```

This is the spirit of the project: not just "this pattern looks suspicious", but "this program violates a rule in the safety model".

## Core idea

SWC++ should verify safety properties from the logic of the program, not from surface heuristics alone.

To do that, the project will likely need:

- a custom lexer and parser
- semantic analysis and name resolution
- type reasoning
- graph-based program analysis
- control-flow modeling
- borrow and ownership rules
- lifetime and alias analysis
- rules for iterator/container invalidation
- a small semantic interpreter for difficult language machinery such as:
  - template metaprogramming
  - macro expansion modeling
  - overload resolution
  - ADL

The project does not need to generate machine code, but it must understand enough of the language to make strong safety decisions.

## Design principles

- Soundness over convenience
- Verification over heuristics
- Reject when proof is insufficient
- Preserve C++ ecosystem compatibility where possible
- Avoid changing the language unless absolutely necessary
- Define a safe and provable subset before chasing full language coverage

## What "wrapper" means here

SWC++ is a wrapper in workflow, not a thin wrapper in implementation.

It should:

- accept C++ source code
- apply stronger semantic and safety rules
- forward accepted programs to an existing compiler such as Clang or GCC

This allows SWC++ to stay connected to the existing ecosystem while still building a much stricter trust boundary.

## Early scope

At the beginning, SWC++ should not try to support all of C++.

The realistic path is:

1. define a safe subset of modern C++
2. formalize the first safety properties
3. implement a semantic front-end for that subset
4. reject unsupported or unprovable constructs explicitly
5. expand coverage gradually

## Non-goals for the first stage

- full compatibility with every compiler extension
- full support for all macros and template tricks
- perfect support for every legacy C++ idiom
- acting as a style checker or code formatter

## Project direction

This repository begins as a design-first project.

The first priority is to write down:

- the vision
- the safety model
- the assumptions
- the boundaries of the first supported subset

Implementation comes after the model is clear.

## Status

This project is at the concept and documentation stage.

No compiler front-end is implemented yet.

## Name

- Full name: `Safety Wrapper C++`
- Short names: `SWC`, `SWC++`

## Mission

Make C++ safer through semantic verification and mathematically grounded safety rules, without abandoning the existing C++ ecosystem.
