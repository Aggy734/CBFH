# Cosmic Boundary Field Hypothesis
Agassttya Revankar · Collected work through 15 December 2026

## Reading order
1. Original proposal, 3 December. The illustrated PDF supplied by the author is preserved byte for byte. First record https://zenodo.org/records/24784443
2. Theoretical audit, 6 December, v1.2. https://doi.org/10.5281/zenodo.24896893
3. Expansion of a Charged Spherical Shell in CBFH Revised, 15 December, v1.0. https://doi.org/10.5281/zenodo.25242524
4. Research archive. Start with README.md and REMAINING_WORK.md. The project files document earlier stages. Use the dated PDFs for the published wording. The numerical project predates the December 15 note.

## What changed after the first proposal
The original two-field model admits an exact planar wall. The audit gives a minimum-energy argument in that sector and a large-charge trial bound. Its spherical solutions are numerical. A first candidate failed the energy-charge slope check. A corrected branch passed at the reported point. A different branch exhibited growing radial modes.

The revised membrane adds independent assumptions about charge and bending. The equilibrium and gravitational examples have restricted domains of validity. The surface model has yet to be derived in a controlled limit from the original nonlinear fields.

The expansion paper adds a vacuum energy difference. In its flat thin wall model, a shell released from rest above 2σ/ε expands indefinitely. At equal vacuum energy the same model bounds the radius at finite energy. The original vacua have equal energy.

## Additional calculation from the discussion
For a comoving wall of radius R in a spatially flat interior, write H² = A/R³ + B/R⁴ + C for dust, radiation and vacuum. With a fixed mass vacuum exterior of curvature parameter H₊², let s = αR + b/R³, where α = 4πGσ and b is the conserved charge coefficient. The angular junction condition on the ordinary branch requires 1 − s ≥ 0 and

2GM = A + B/R + (C − H₊² − α²)R³ + 2αR² − 2αb/R + 2b/R² − b²/R⁵.

Only the tension term contributes R². Distinct powers are independent on every open interval of positive radii, so constant positive tension precludes a fixed M throughout exact comoving expansion under these assumptions. This extends the vacuum calculation in code/check_comoving_flrw_shell.py algebraically. It does not rule out motion relative to matter or energy exchange. Variable tension would require a consistent conservation law.

## Observational scope
The existing six-component BOSS DR12 comparison gives approximate minimum chi-square 97.38 for flat pure de Sitter and 2.09 for the flat matter-plus-vacuum reference. See data/pure_desitter_boss_fit.json. This rejects the simple vacuum-only fit. No complete CBFH cosmology has been fitted. The existence of a boundary around our universe remains unverified.

This companion guide was prepared with AI assistance. It has not undergone independent peer review. The checksum list identifies the enclosed copies.
