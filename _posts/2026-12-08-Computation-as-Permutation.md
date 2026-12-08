---
layout: post
title: "Computation as Permutation: Every Binary Boolean Function from Bit Flips"
tags: [reversible-computing, group-theory, permutations, boolean-logic, optimization]
---

What is the smallest model of computation in which every step is reversible
and nothing is ever erased? I wanted something small enough to answer *every*
question about it exactly, so I built one around a single primitive: flip a
bit.

The result is the
[Reversible Boolean Machine](https://dhilst.github.io/omega/), a static
playground with a short paper attached. The code is at
[github.com/dhilst/omega](https://github.com/dhilst/omega). I wrote the
specification and had Claude implement it. This post walks through the ideas.

## The machine

The machine has three bits, `a`, `b` and `c`. `a` and `b` are inputs and are
never written. `c` is the only bit computation touches, and the only thing
computation can do to it is **flip it, conditionally on the inputs**.

So there are four elementary instructions, one per input pattern:

```text
00!c   flip c when a=0, b=0
01!c   flip c when a=0, b=1
10!c   flip c when a=1, b=0
11!c   flip c when a=1, b=1
```

The register has 2³ = 8 states, `000` to `111`. The instruction `11!c` sends
`110 → 111` and `111 → 110` and leaves the other six states alone. In other
words, it is a **transposition**, a permutation that swaps two elements:

```text
00!c = (000 001)    01!c = (010 011)
10!c = (100 101)    11!c = (110 111)
```

A program is a sequence of instructions, so a program is a **product of
transpositions**, which is a permutation. Running a program means applying
that permutation. Flipping a bit never loses information (flip it again and
it comes back), so every program is reversible by construction.

## Sixteen permutations

Which permutations can we build? The four transpositions are *disjoint*: no
state is moved by two of them. That has two consequences:

- They **commute**: `00!c * 11!c = 11!c * 00!c`.
- Each is an **involution**: `11!c * 11!c = id`.

So in any program, the only thing that matters about each transposition is
whether it appears an odd or even number of times. That is four bits of
information, which gives 2⁴ = 16 possible permutations. The group they form
is `S₂⁴ ≅ (ℤ/2)⁴`.

This gives each program a natural encoding as a **four-bit mask**, one bit
per input pattern:

```text
00!c = 1000   01!c = 0100   10!c = 0010   11!c = 0001
```

Composition is XOR of masks, the identity is `0000`, and every element is its
own inverse. Checking whether two programs are equal comes down to comparing
four bits.

## Recovering every binary function

Read a mask as a truth table. The mask `0111` says "flip `c` on inputs `01`,
`10` and `11`, but not on `00`". Starting from `c = 0`, that leaves `c = a ∨ b`.
So `0111` **is** OR.

In general, the permutation with mask `m` does exactly this:

```text
(a, b, c)  ↦  (a, b, c ⊕ f(a, b))      where the truth table of f is m
```

There are 2^(2²) = 16 Boolean functions `f : 𝔹 × 𝔹 → 𝔹`, and there are 16
masks. The correspondence is one-to-one. **The sixteen permutations recover
the sixteen binary Boolean functions, each exactly once.** This is the central
result of the paper:

| f | truth table = mask | permutation |
|---|---|---|
| FALSE | 0000 | id |
| AND | 0001 | (110 111) |
| projection a | 0011 | (100 101)(110 111) |
| XOR | 0110 | (010 011)(100 101) |
| OR | 0111 | (010 011)(100 101)(110 111) |
| NAND | 1110 | (000 001)(010 011)(100 101) |
| TRUE | 1111 | (000 001)(010 011)(100 101)(110 111) |

(The paper lists all sixteen, and the engine verifies every row on all eight
states.)

The cycle decomposition of each function is just *one transposition for each
input on which f is true*. The truth table is literally the list of flips to
apply.

Because the result is XOR-ed into `c` rather than written over it, nothing is
erased. Applying the same permutation a second time uncomputes `f`. That is
Bennett's uncomputation trick in miniature, and the reason the reversible AND
(`11!c`, the Toffoli gate with fixed controls) does not pay Landauer's cost the
way `c := a ∧ b` does.

## Composition adds functions

In ordinary logic, composing functions means feeding one function's output
into another's input: `NOT(AND(a, b))` is NAND. Here composition does
something else. Each instruction adds a function of the fixed inputs into
`c`, so a product of programs **adds their functions modulo 2**:

```text
AND * OR       = 0001 ⊕ 0111        = 0110 = XOR
AND * NOT      = 0001 ⊕ 1111        = 1110 = NAND
AND * OR * XOR = 0001 ⊕ 0111 ⊕ 0110 = 0000 = id
```

The first one surprised me until I wrote it out:
`(a ∧ b) ⊕ (a ∨ b) = a ⊕ b`.

## Normal forms in one pass

Using only `TᵢTⱼ = TⱼTᵢ` and `TᵢTᵢ = id`, any program reduces to a product
of *distinct* transpositions written in a fixed order. That is the canonical
normal form:

```text
11!c * 01!c * 11!c
  = 11!c * 11!c * 01!c     (commute)
  = 01!c                   (cancel)
```

The normalizer does not need to rewrite anything. It XORs each transposition
into a four-bit accumulator: one pass, O(N) time, O(1) space. Two programs are
equivalent exactly when their normal forms match. When they don't match, the
XOR of the two masks says where they differ: any `1` bit names an input
pattern `p`, and the state `p0` is a concrete counterexample. For instance,
`AND` and `OR` differ by `0110`, and on input `010` AND gives `010` while OR
gives `011`.

## Optimization as a shortest path

The normal form uses the fewest *elementary* instructions, but the language
also has wildcards: `?` matches either bit. `?0!c` flips `c` whenever `b = 0`,
so

```text
00!c * 10!c  =  ?0!c
```

There are less obvious rewrites too. OR is `0111 = 1111 ⊕ 1000`, which reads
"flip always, then unflip on 00":

```text
OR = 01!c * 10!c * 11!c  =  ??!c * 00!c
```

The optimizer runs three greedy passes (cancel, merge patterns, algebraic
rewriting) because they are easy to explain. The answer itself comes from a
fourth, exact pass, which uses a **Cayley graph**. There is one vertex for
each of the 16 transformations, and an edge from `g` to `g ⊕ i` for each
available instruction `i`. A program is a walk that starts at the identity,
so an optimal program is a **shortest path**: breadth-first search when every
instruction costs the same, Dijkstra when you give them different costs.

With only the four elementary instructions, the Cayley graph is a 4-cube and
its diameter is 4. Add the five wildcards and the diameter drops to **2**:
every binary function can be computed in at most two instructions. With 16
vertices, the optimal program for every element can be precomputed, so
optimizing any program is a normalization followed by a table lookup.

Why keep the exact pass, if greedy usually works? Because it does not always
work. Make `0?!c` and `1?!c` cheap (0.5), `?0!c` and `?1!c` expensive (3),
and elementary instructions cost 1. Then for `01!c * 11!c` (cost 2), greedy
merging produces `?1!c` (cost 3), and rewriting improves that to
`0?!c * 00!c * 11!c` (cost 2.5). Dijkstra returns the original program,
which was already optimal. The playground computes this example live, and the
test suite checks optimality for every cost model by brute force.

(The costs are an abstract model. Fewer instructions do not mean faster
wall-clock time on any real machine.)

## Running backward

Since every instruction is its own inverse, running backward is just running
the inverses in reverse order *on the current registers*. No history, no
snapshots. In the playground you can set the registers to an output, press
*Treat as output*, then *Run back*, and the machine walks to the unique input
that produces it.

## What it can't do

The machine is complete for `𝔹 × 𝔹 → 𝔹`, but it is **not** computationally
universal. Every permutation it builds fixes `a` and `b`, so it reaches 16 of
the 8! = 40,320 permutations of its eight states. It cannot swap `a` and `c`,
cannot negate `a`, and since `c` never feeds back into an instruction, it
cannot chain one result into the next computation. Universal reversible
computation needs gates whose controls and targets can be any wire, such as
Toffoli or Fredkin gates on arbitrary wires plus ancilla bits.

That restriction is also what makes everything here exact. In the general
problem the group is the full symmetric group on 2ⁿ states, and the Cayley
graph has (2ⁿ)! vertices, which is why exact synthesis of reversible circuits
is hard. With two read-only inputs, the pipeline (normalize, then search the
Cayley graph) fits in sixteen vertices.

## The playground

The [site](https://dhilst.github.io/omega/) has:

- **Paper**: the formal version, with definitions, theorems, proofs and the
  live tables.
- **Laboratory**: an editor and debugger that steps forward and backward and
  shows the eight states with the active swaps.
- **Normal Form**: cancellation, two-line and cycle notation, and the
  input/output mapping.
- **Optimizer**: three cost models with configurable weights, and a report
  with an equivalence proof and an optimality guarantee.
- **Cayley Graph**: the 16 elements drawn as a projection of the 4-cube.
  You can follow the shortest path or your program's walk.
- **Equivalence**: two editors and a verdict, with a counterexample when the
  programs differ.

Everything is plain JavaScript with no build step. The engine is independent
of the DOM, and the tests are exhaustive rather than sampled: all 16³ triples
for associativity, all 341 elementary programs up to length 4, every program
up to length 3 over all 19 instructions under six cost models, and so on. With
only 8 states and 16 transformations, there is no reason to settle for random
testing.
