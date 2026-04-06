# SWC++ Library Contracts

This document describes the role of library semantic contracts in SWC++.

Standard library support in SWC++ is not just API awareness. It is semantic knowledge required for verification.

## Purpose

Library contracts should tell the verifier:

- which operations borrow
- which operations mutate
- which operations invalidate
- which operations return owned values
- which operations return reference-like values

## Early priority types

- `std::vector`
- `std::array`
- `std::span`
- `std::string`
- smart pointers

## Example: `std::vector`

For `std::vector`, SWC++ eventually needs to model:

- iteration as creating active dependent state
- `push_back` as mutation
- `reserve` as possible invalidation
- iterator and reference stability rules
- returned references as reference-like entities

Without this contract, the motivating mutation-during-iteration example cannot be verified soundly.

## Contract fields

Each library contract should eventually define:

- supported operations
- borrow effects
- mutation effects
- invalidation effects
- ownership effects
- trust assumptions

## Policy

If a library behavior is not modeled, SWC++ should not quietly claim the same strength of safety guarantees for it.
