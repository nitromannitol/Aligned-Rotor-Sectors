# Four sectors of first entries in aligned rotor aggregation, in Lean 4

[![CI](https://github.com/nitromannitol/Aligned-Rotor-Sectors/actions/workflows/build.yml/badge.svg?branch=main)](https://github.com/nitromannitol/Aligned-Rotor-Sectors/actions/workflows/build.yml)
[![Comparator audit](https://github.com/nitromannitol/Aligned-Rotor-Sectors/actions/workflows/comparator.yml/badge.svg?branch=main)](https://github.com/nitromannitol/Aligned-Rotor-Sectors/actions/workflows/comparator.yml)

**This formalization now lives in [ARW-Critical](https://github.com/nitromannitol/ARW-Critical), in
[`lean/rotor-sectors`](https://github.com/nitromannitol/ARW-Critical/tree/main/lean/rotor-sectors).**
The statements, the build instructions and further changes are there.

It proves the following for rotor-router aggregation on `ℤ²` with every rotor pointing north at first and turning
clockwise. For every `ε > 0`, every site far enough from the origin and at angle more than `ε` from the four rays at
angles `±π/2` and `±3π/4` is first entered by a step east if `|θ| < π/2`, north if `π/2 < θ < 3π/4`, west if
`|θ| > 3π/4`, and south if `−3π/4 < θ < −π/2`, where `θ ∈ (−π, π]` is its angle. Among the occupied sites other than
the origin, the shares first entered east, north, west and south tend to 1/2, 1/8, 1/4 and 1/8 as the number of
particles grows.

The files of this repository stay as they are, so that commits which other projects refer to remain available.

The Lean code of this library was written with AI assistance, using models from Anthropic (Claude).
The proofs follow a text that AI models wrote, [*First-entry sectors in aligned rotor-router aggregation, with a
rate*](https://github.com/nitromannitol/ARW-Critical/blob/main/supplementary/rotor-walk/first-entry.pdf). No person has verified it, or compared the Lean statements with it.

Licence: Apache 2.0, see `LICENSE`.
