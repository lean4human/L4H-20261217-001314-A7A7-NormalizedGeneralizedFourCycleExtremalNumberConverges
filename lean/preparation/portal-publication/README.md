# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Füredi’s convergence question for generalized four-cycle extremal numbers

## Original statement

    For every fixed integer $t\ge 4$, does the following sequence converge to a real limit as $n\to\infty$?
    $$\frac{M_t(n)}{\binom{n}{t-1}}.$$

## Source or original work

    Zoltán Füredi, Hypergraphs in which all disjoint pairs have distinct unions (1984), p. 167, remark following Proposition 6.1. Oleg Pikhurko and Jacques Verstraëte, author preprint (2007), p. 2, after equation (2).

## Definitions and assumptions

    Let $n$ and $t$ be positive integers and let the edges of a simple $t$-uniform hypergraph be distinct $t$-element subsets of an $n$-element vertex set. A generalized four-cycle consists of four pairwise distinct edges $A,B,C,D$ with
    $$A\cap B=C\cap D=\varnothing,\qquad A\cup B=C\cup D.$$
    Write $M_t(n)$ for the maximum number of edges in a hypergraph avoiding this configuration. Take $n\ge t-1$ when forming the ratio. Füredi’s Proposition 6.1 establishes convergence at $t=3$.
