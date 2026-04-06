# SWC++ Project Structure Draft

This document proposes an initial repository structure for SWC++.

The goal is to keep documentation, verifier logic, and future tooling clearly separated.

## Suggested layout

```text
/
  README.md
  README_vi.md
  docs/
  src/
    driver/
    lexer/
    parser/
    ast/
    semantic/
    analysis/
    diagnostics/
    cli/
    library_contracts/
  tests/
    syntax/
    semantic/
    verification/
    diagnostics/
    e2e/
```

## Rationale

- `driver/` for outer orchestration
- `lexer/` and `parser/` for syntax front-end
- `ast/` for syntax representation
- `semantic/` for bindings and type reasoning
- `analysis/` for CFG and verification graphs
- `diagnostics/` for code registry and output formatting
- `library_contracts/` for modeled standard library behavior
- `tests/` separated by verification layer

## Policy

The repository structure should reinforce the architecture:

- syntax is not semantics
- semantics is not rule policy
- library contracts are not parser rules
- diagnostics are not an afterthought
