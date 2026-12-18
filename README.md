# Goldbach proof archive: L-goldbach-hpm18a-gap-envelope

Personal archive of the Lean 4 proof for the Goldbach research desk task
`L-goldbach-hpm18a-gap-envelope` (module
`Conjectures.Goldbach.Hpm18aGapEnvelope`).

## Official record

- Accepted proof commit:
  <https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/d144f791433266db5999fd8a996a23fe3481ea02>
- Official repository:
  <https://github.com/CGandGameEngineLearner/goldbach-proofs>
- Official proof file: `lean/Conjectures/Goldbach/Hpm18aGapEnvelope.lean`
- Submission ID: `ce7822e84b4dcfd1bef9f36617b11326bbf3d775`
- Status: accepted, 22 points
- Contributor: @AasagumoChihaya
- Proof produced with: deepseek-flash / deepseek-harness (unknown)

The official proof was submitted through the Goldbach CLI's confidential direct
submission flow and published to the official repository by its CI verification
commit. This repository is a separate personal archive. Its commit is not the
official submission, and the official commit remains the authoritative record.

## What the proof shows

For a finite set `D`, functions `c, l, u : ℤ → ℤ`, and integer `s`, consider
integer functions `f` satisfying `l(d) ≤ f(d) ≤ u(d)` for all `d ∈ D` and
`∑ d ∈ D, f(d) = s`. If such an `f` exists, then there are an integer feasible
`g` and an integer threshold `t` such that

`∑ d ∈ D, c(d) * g(d) = t*s + ∑ d ∈ D, max ((c(d)-t)*l(d)) ((c(d)-t)*u(d))`

and every feasible `f` satisfies
`∑ d ∈ D, c(d) * f(d) ≤ ∑ d ∈ D, c(d) * g(d)`.

In other words, this is an integer strong-duality / greedy-optimality statement
for a finite linear program with box constraints and a single sum constraint.

## License

The archived proof file comes from the official repository and is distributed
under the Apache License 2.0. This archive is also distributed under the Apache
License 2.0; see [LICENSE](LICENSE).
