# Goldbach proof archive

Personal archive of Lean 4 proofs accepted by the Goldbach research desk by
`@AasagumoChihaya`. This repository now holds the four accepted proofs from the
2026-12-18 session (total **91 points**).

- Official repository:
  <https://github.com/CGandGameEngineLearner/goldbach-proofs>
- Personal fork:
  <https://github.com/AasagumoChihaya/goldbach-proofs>
- Personal archive:
  <https://github.com/AasagumoChihaya/goldbach-hpm18a-gap-envelope>

The official proof commits remain the authoritative record. This repository is
a separate personal archive; the proofs below are copies of the files published
by the official CI.

## Accepted proofs

### 1. `L-goldbach-hpm18a-gap-envelope` — 22 points

- Module: `Conjectures.Goldbach.Hpm18aGapEnvelope`
- Submission ID: `ce7822e84b4dcfd1bef9f36617b11326bbf3d775`
- Official proof commit: <https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/d144f791433266db5999fd8a996a23fe3481ea02>
- Archived proof: [Hpm18aGapEnvelope.lean](lean/Conjectures/Goldbach/Hpm18aGapEnvelope.lean)
- Summary: integer strong-duality / threshold-optimality for a finite bounded
  box linear program with one sum constraint.

### 2. `L-goldbach-hpz26m-round-sharp` — 27 points

- Module: `Conjectures.Goldbach.Hpz26mRoundSharp`
- Submission ID: `b52dd1c958d08c83c6994b65357b3f932c8d22c9`
- Official proof commit: <https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/d84e1c450094edb2591918f7ea1ab21b54865aba>
- Archived proof: [Hpz26mRoundSharp.lean](lean/Conjectures/Goldbach/Hpz26mRoundSharp.lean)
- Summary: sharp lower bound for a quadratic form on the unit square, its exact
  minimizer, and the threshold for a negative value on an integer lattice box.

### 3. `L-goldbach-hpz30s-alarm-anchor` — 22 points

- Module: `Conjectures.Goldbach.Hpz30sAlarmAnchor`
- Submission ID: `7f6ce93b5fd2f8857413645e349958f931e37426`
- Official proof commit: <https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/75b40cb2f819480dfee98a79a0b20af637a8aea9>
- Archived proof: [Hpz30sAlarmAnchor.lean](lean/Conjectures/Goldbach/Hpz30sAlarmAnchor.lean)
- Summary: first-occurrence union bound with an anchor event and parent-window
  overlaps.

### 4. `L-goldbach-hpz35s-assign` — 20 points

- Module: `Conjectures.Goldbach.Hpz35sAssign`
- Submission ID: `74e5e5f0eaa59b121483a294048cb531693e7a01`
- Official proof commit: <https://github.com/CGandGameEngineLearner/goldbach-proofs/commit/2cb66853b892a747b4eb519643fff54a2b6f4be4>
- Archived proof: [Hpz35sAssign.lean](lean/Conjectures/Goldbach/Hpz35sAssign.lean)
- Summary: partition identity assigning each covered set to its least covering
  index.

## Contribution-graph note

The official repository is a fork of `open-goat/pequalnp-proofs`; commits in it
do not count toward the GitHub contribution graph. Commits in this personal,
non-fork archive repository do count.

## Official verification

All four proofs were checked by the official Goldbach CI with Lean 4.36.0 and
the Leck kernel replay, and were accepted with axioms `Classical.choice`,
`Quot.sound`, and `propext`.

## License

The archived proof files come from the official repository and are distributed
under the Apache License 2.0. This archive is also distributed under the Apache
License 2.0; see [LICENSE](LICENSE).
