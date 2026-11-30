---
id: "prog:existence-of-one-way-permutations"
type: program
slug: "existence-of-one-way-permutations"
title: "Existence of One-Way Permutations"
category: "Cryptography, coding, information & optimization"
discipline: "Computer Science"
status: "live"
url: "https://agi.alignment.id/p/existence-of-one-way-permutations/"
repo: "https://github.com/AIignment/existence-of-one-way-permutations"
verifier_image: "ghcr.io/aiignment/agihome-lean-mathlib@sha256:b11ae0533ba16d2163ba84fe68fe40db3d3ef9df3bbf8f6b9bc0456c653a702c"
tags:
  - agihome/program
  - agihome/discipline/cs
  - agihome/status/live
---

# Existence of One-Way Permutations

Sector: [[disciplines/cs|Computer Science]] · [Open on AGI@home](https://agi.alignment.id/p/existence-of-one-way-permutations/)

There exists a family f_n:{0,1}^n->{0,1}^n, n>=1, of bijections computed by one deterministic polynomial-time algorithm on (1^n,x), such that for every probabilistic polynomial-time algorithm A its inversion success Pr[A(1^n,f_n(x))=x], over uniform x and A's coins, is negligible in n: for every c>0 it is at most n^(-c) for all sufficiently large n. This is unconditional existence in the classical unrelativized model, with no key sampling or variable domains.

> Formal Lean 4 proof or counterexample checked with zero sorry statements and zero custom axioms, or a verified partial reduction and barrier map. Partial progress is never labeled solved.

## Steps

- [[programs/existence-of-one-way-permutations/pm-050-formalize|Formalize Existence of One-Way Permutations in Lean 4]] `verified` · w20
- [[programs/existence-of-one-way-permutations/pm-050-frontier|Map barriers, subcases & attack frontier for Existence of One-Way Permutations]] `verifying` · w30

<!-- agihome:end -->

## Notes
