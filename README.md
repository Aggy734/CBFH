# Cosmic Boundary Field Hypothesis

**Agassttya Revankar** · Independent researcher · December 2026

[Read the 22-page collection](CBFH_Collected_Papers.pdf) · [Download code and data](https://github.com/Aggy734/CBFH/raw/main/CBFH_Research.zip) · [Explore the derivations](START%20HERE.md)

![Cross sections of a field wall and two possible shell histories](boundary.svg)

**Could a field form a boundary around a region of space? And if it did, what would keep it from collapsing?**

Imagine a bubble. Surface tension pulls its wall inward. Now suppose the vacuum inside has a lower energy density than the vacuum outside. As the bubble grows, its surface area grows with the square of its radius, while the volume grows with the cube. At a large enough radius, the energy released by converting more volume can outweigh the cost of making more wall.

That competition motivates the expansion paper. **Whether our universe has a physical boundary remains an open question.**

## One assumption changes the outcome

In the revised charged thin-shell model in flat spacetime, let σ be the surface tension and ε the exterior vacuum energy density minus the interior value.

| Starting conditions | What the model allows |
| --- | --- |
| Equal vacuum energies, ε = 0 | Finite total energy puts an upper bound on the radius. |
| Lower energy inside, ε > 0 | A shell released from rest above the threshold below can expand indefinitely. |

$$R_0 > \frac{2\sigma}{\varepsilon}$$

This is a **sufficient condition**. It does not classify every smaller shell. The original model has equal vacuum energies, so the expanding example requires an additional assumption.

## Read and cite the papers

| Question | Collection pages | Zenodo record |
| --- | --- | --- |
| How can a scalar field form a wall? | 1–8 | [CBFH Original](https://doi.org/10.5281/zenodo.24784443) |
| Which solutions survive mathematical and numerical checks? | 9–19 | [Theoretical audit](https://doi.org/10.5281/zenodo.24896893) |
| When can a charged shell keep expanding? | 20–21 | [CBFH Revised · Expansion](https://doi.org/10.5281/zenodo.25242524) |

Page 22 summarizes the assumptions. Cite the DOI for the result you use. The archive preserves the three individual PDFs.

## Try to reproduce a result

Download and extract the [research ZIP](https://github.com/Aggy734/CBFH/raw/main/CBFH_Research.zip). From the extracted folder, run these checks with Python 3. Work on a copy because scripts can regenerate data files.

```sh
cd "04 Research"
python3 code/reproduce_checks.py
python3 code/fit_pure_desitter_boss.py
```

Compare the second result with `data/pure_desitter_boss_fit.json`. For six BOSS DR12 measurements, the approximate minimum χ² values are **97.38** for flat pure de Sitter expansion and **2.09** for the flat matter-plus-vacuum reference. The vacuum-only example fits poorly. A complete CBFH cosmology has yet to be tested against these data.

The archive contains 25 Python scripts. Some additional solvers require NumPy. The numerical project predates the expansion paper.

## Help test the hypothesis

- **Mathematics** — Can the revised shell equations be derived directly from the original fields?
- **Numerics** — Do the spherical solutions survive changes in grid spacing, domain size and perturbations?
- **Observations** — What measurable prediction would distinguish a boundary from standard cosmology?

[Open an issue](https://github.com/Aggy734/CBFH/issues) with the paper and equation, or the script, parameters and output. A counterexample is especially useful.

*This guide was prepared with AI assistance. Independent verification is welcome.*
