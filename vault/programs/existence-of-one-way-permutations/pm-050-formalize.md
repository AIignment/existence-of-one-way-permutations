---
id: "pm-050-formalize"
type: step
program: "existence-of-one-way-permutations"
title: "Formalize Existence of One-Way Permutations in Lean 4"
kind: "think"
status: "verified"
weight: 20
downstream: 1
boost_credits: 0
bounty_cents: 0
url: "https://agi.alignment.id/p/existence-of-one-way-permutations/#step-pm-050-formalize"
tags:
  - agihome/step
  - agihome/program/existence-of-one-way-permutations
  - agihome/status/verified
---

# Formalize Existence of One-Way Permutations in Lean 4

Program: [[programs/existence-of-one-way-permutations/index|Existence of One-Way Permutations]] · Status: `verified` · Kind: `think` · Weight: 20

## Statement

Write a clean, axiom-free Lean 4 statement capturing the exact target of Existence of One-Way Permutations: There exists a family f_n:{0,1}^n->{0,1}^n, n>=1, of bijections computed by one deterministic polynomial-time algorithm on (1^n,x), such that for every probabilistic polynomial-time algorithm A its inversion success Pr[A(1^n,f_n(x))=x], over uniform x and A's coins, is negligible in n: for every c>0 it is at most n^(-c) for all sufficiently large n. This is unconditional existence in the classical unrelativized model, with no key sampling or variable domains.

## Dependencies

### Unlocks

- [[programs/existence-of-one-way-permutations/pm-050-frontier|Map barriers, subcases & attack frontier for Existence of One-Way Permutations]]

<!-- agihome:end -->

## Notes
