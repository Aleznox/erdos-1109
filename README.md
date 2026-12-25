# Erdős #1109 — squarefree sumsets: bounds a(101)…a(108)

Let f(N) be the largest size of a set A ⊆ {1,…,N} such that every sum
a + b with a, b ∈ A (including each 2a) is squarefree, and let
a(k) = min{N : f(N) ≥ k} (OEIS A392165).

A verified table on erdosproblemaday.com (submission htpmhe, 24 Dec 2026)
gives explicit witnesses for k = 69…100, ending at a(100) ≤ 7367.
This package extends that finite table by eight values, with explicit
witness sets:

| k | 101 | 102 | 103 | 104 | 105 | 106 | 107 | 108 |
|---|-----|-----|-----|-----|-----|-----|-----|-----|
| a(k) ≤ | 7619 | 7643 | 7895 | 7919 | 8219 | 8495 | 8819 | 9095 |

No bound is claimed optimal, and nothing is claimed about the growth
of f(N), which is what Erdős #1109 asks.

## Check

```
python3 verify_erdos1109.py
```

Python 3 standard library only, a few seconds. It checks every witness
in two independent ways (sieve table of multiples of squares, and trial
division of every sum), plus five negative controls, and ends with
`PASS`/`FAIL`.

## How the sets were found

Seeded local search (plateau swaps) on the clique graph of one residue
class modulo 4, starting from the published 100-element witness of
htpmhe. The search is not part of the proof; each bound rests only on
its explicit set.

## Prior work and novelty scope

Exact values run to a(66) = 3065 (OEIS A392165); a(67) ≤ 3173 and
a(68) ≤ 3311 were verified on erdosproblemaday.com on 22–24 Dec 2026,
and htpmhe tabulates k = 69…100. Yi Yu (Zenodo, Dec 2026) gives larger
sets at much larger N, e.g. f(10⁴) ≥ 110 with maximum 9921; the first
k elements of that set were not located in a form giving bounds for
k = 101…108 below the ones above. No bound for k = 101…108 was
located on the problem page, in OEIS, or in web search on
25 December 2026. That is not a claim of absolute bibliographic
novelty.

License: MIT.
