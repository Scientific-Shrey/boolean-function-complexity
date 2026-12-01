# Sampling and Complexity of Special Boolean Functions

Undergraduate Project, IIT Kanpur (Jan–Apr 2026), with [Prof. Rajat Mittal](https://cse.iitk.ac.in/users/rmittal/). Joint work with Aditya Gupta.

## Problem
Searched for a counterexample to the open conjecture that the decision tree complexity D(f) of a Boolean function is at most the square of its degree deg(f), using monotone and k-zebra functions as candidates.

## Approach
Wrote approximately uniform samplers for monotone functions, running in O(n·2^n) and calibrated across Hamming weights, and a generator for nested k-zebra functions. Computed deg(f) with the fast Möbius transform and D(f) by memoised recursion over subcubes for every sampled function.

## Result
Found no counterexample for n ≤ 12 with 10,000 samples per n, and showed that a search has to be biased towards low-degree functions, with deg(f) = O(√n), to have a real chance of success.

## Contents
- `report.pdf`: project report
- Code: to be added

---
Shrey Solanki, IIT Kanpur · [github.com/Scientific-Shrey](https://github.com/Scientific-Shrey)
