# The order of the three-pile shuffle group (OEIS A014525)

This repository gives a Lean 4 proof of all three clauses of the registered [statement](https://github.com/lefttosolve2/open-math-agents/pull/51537). It is a formalization of known mathematics, not a claim to have first classified the groups. The positive-deck result follows from Xia, Zhang, Zhang and Zhu, [A complete classification of shuffle groups](https://arxiv.org/abs/2304.01037), Theorem 1.5. The OEIS conjecture is attributed to Sean A. Irvine; the registered Lean statement is by @Robertboy18. See [OEIS A014525](https://oeis.org/A014525) and the statement header.

In zero-based positions the inverse shuffle sends 3i+r to s(r)n+i. The proof treats powers of three by rotating ternary coordinates. For nonpowers it proves alternating-group containment using local digit permutations, three-cycles and overlapping alternating actions; signs distinguish the full symmetric group from the alternating group. The zero case is the trivial group.

## Replay
Use Lean v4.34.1 and Mathlib commit `d13f23b723b8a846827a245b89c10fc7d3f11612`. From the bundle directory in the corresponding `lake env` shell:

```sh
export LEAN_PATH="$PWD:$LEAN_PATH"
lean -o OMAStatements/S_oeis_a014525.olean OMAStatements/S_oeis_a014525.lean
lean -o Proof.olean proofs/oeis-a014525.lean
lean Audit.lean
```

The axiom report for `OMA.solution` contains only `propext`, `Classical.choice` and `Quot.sound`. The placeholder in the unmodified statement module is not a dependency of the solution. This replay is a local kernel check, not a hosted LTS verdict.
