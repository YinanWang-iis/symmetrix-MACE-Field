# Symmetrix with MACE-Field support

This repository is a fork of [symmetrix](https://github.com/wcwitt/symmetrix) 0.3.1 that adds
[MACE-Field](https://github.com/mdi-group/mace-field) (electric-field-aware MACE) models to the GPU foundation
evaluator: the Python `MACEFoundation` calculator and the LAMMPS `pair_style symmetrix/mace/foundation/kk`
(`efield` keyword, polarization via `compute pair`). See the
[pair_symmetrix README](pair_symmetrix/README.md#mace-field-models-experimental-prototype-kokkos-gpu-only) for usage.

### Speed-up

LAMMPS NVE MD of BaTiO<sub>3</sub> with a MACE-Field model fine-tuned from MACE-MP-0 medium, field
&epsilon;<sub>z</sub> = 0.03 V/&Aring;, 1 fs time step, one RTX 5090. Reference: the same model in LAMMPS through
ML-IAP (`pair_style mliap unified`, fp32, cuEquivariance).

| Atoms | mliap fp32 | symmetrix fp64 | symmetrix fp32 | symmetrix fp32-mixed |
|---:|---:|---:|---:|---:|
| 2,560 | 1.46 ns/day | 2.20 ns/day (1.5&times;) | 21.4 ns/day (**14.6&times;**) | 25.7 ns/day (**17.5&times;**) |
| 20,480 | out of memory | 0.30 ns/day | 3.71 ns/day | 4.60 ns/day |

<p>
<img src="docs/macefield/speed_2560.png" width="45%">
<img src="docs/macefield/speed_20480.png" width="45%">
</p>

The GPU was shared with another job during the benchmark, so absolute numbers are indicative.

### Comparison with other MACE engines

Single-point speed on one RTX 3090, against [TurboMACE](https://github.com/SMTG-Bham/TurboMACE),
[Symmetrix-XL](https://github.com/bonan-group/symmetrix-xl) and mace-torch + cuEquivariance, all in fp32:

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/macefield/speed_comparison_dark.png">
  <img src="docs/macefield/speed_comparison.png" width="90%" alt="ns/day versus number of atoms for four MACE engines">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/macefield/speedup_dark.png">
  <img src="docs/macefield/speedup.png" width="90%" alt="Speed-up of this repository, TurboMACE and Symmetrix-XL over mace-torch + cuEquivariance">
</picture>

In fp32 this repo was 1.8–2.2× faster than TurboMACE, 2.5–4× faster than Symmetrix-XL (from 512 atoms up) and
27–108× faster than mace-torch + cuEquivariance. Setup, tables, accuracy and feature support:
[docs/macefield/engine_comparison.md](docs/macefield/engine_comparison.md).

---

# Symmetrix

[![CI](https://github.com/wcwitt/symmetrix/actions/workflows/ci.yaml/badge.svg)](https://github.com/wcwitt/symmetrix/actions/workflows/ci.yaml?branch=main)

`symmetrix` — a package for functions equivariant under:
**translation**, **rotation**, **inversion**, and **exchange** of particles.

-----

### Python package and ASE calculator

See the `symmetrix` [README](symmetrix/README.md) to build and use the Python package.

### LAMMPS integration

See the `pair_symmetrix` [README](pair_symmetrix/README.md) for use from LAMMPS.

### Development Setup

Use `uv` to create a virtual environment and install the package with its test dependencies:

```bash
uv venv
source .venv/bin/activate
uv pip install -e "./symmetrix[test]"
```

Run Python formatting and lint checks with `uvx pre-commit run --all-files`.

### Citing Symmetrix

The earliest `symmetrix` results are reported in:
* D. P. Kovács, J. H. Moore, N. J. Browning, I. Batatia, J. T. Horton, Y. Pu, V. Kapil, W. C. Witt, I.-B. Magdău, D. J. Cole, G. Csányi, "MACE-OFF: Short-Range Transferable Machine Learning Force Fields for Organic Molecules", _Journal of the American Chemical Society_ **147**, 17598 (2025). [[arxiv]](https://arxiv.org/abs/2312.15211) [[journal]](https://doi.org/10.1021/jacs.4c07099)

Subsequent performance improvements are reported in:
* I. Batatia, P. Benner, Y. Chiang, A. M. Elena, D. P. Kovács, J. Riebesell, ...+78 others..., W. C. Witt, T. Wolf, F. Zills, G. Csányi, "A foundation model for atomistic materials chemistry," _Journal of Chemical Physics_ **163**, 184110 (2025). [[arxiv]](https://arxiv.org/abs/2401.00096) [[journal]](https://doi.org/10.1063/5.0297006)

Please cite these papers when using `symmetrix`.

Beginning with version 0.2.0, the radial splines are evaluated directly inside the tensor product kernels, taking inspiration from the Symmetrix-XL fork:
* L. Fu, Z. Feng, Y. Li, H. Du, X. He, J. Wu, K. Bao, Y. Zhang, Z. Deng, Z. Lu, B. Zhu, "Train for Accuracy, Execute at Scale: Architecture-Preserving Inference for Equivariant Atomistic Foundation Models," arXiv:2610.01036 (2026). [[arxiv]](https://arxiv.org/abs/2610.01036)

### Licensing

The default license for this project is the [MIT License](./LICENSE).

The `pair_symmetrix` subdirectory, which enables integration with LAMMPS,
is licensed under the [GNU General Public License (GPLv2)](pair_symmetrix/LICENSE)
to maintain consistency with LAMMPS.

### Acknowledgements

An early phase of this project, leading to the Kokkos-based MACE implementation, was supported by the Schmidt Sciences Virtual Institute for Scientific Software (VISS). This engagment involved key contributions from Dave Brownell and Ketan Bhardwaj of the Center for Scientific and Software Engineering at Georgia Tech.
