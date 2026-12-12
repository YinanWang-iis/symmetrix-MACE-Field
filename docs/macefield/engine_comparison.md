# Comparison with other MACE inference engines

How fast this fork (symmetrix 0.3.1 + MACE-Field) is compared with
[TurboMACE](https://github.com/SMTG-Bham/TurboMACE),
[Symmetrix-XL](https://github.com/bonan-group/symmetrix-xl), and
[mace-torch](https://github.com/ACEsuit/mace) with [cuEquivariance](https://github.com/NVIDIA/cuEquivariance).
All four engines were run in one session on the same GPU, with the same structures and the same timing protocol.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="speed_comparison_dark.png">
  <img src="speed_comparison.png" alt="ns/day versus number of atoms for the four engines, Si and BaTiO3">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="speedup_dark.png">
  <img src="speedup.png" alt="Speed-up of this repository, TurboMACE and Symmetrix-XL over mace-torch + cuEquivariance versus number of atoms">
</picture>

The first figure shows throughput. The second shows how many times faster each dedicated engine is than
mace-torch + cuEquivariance (set to 1) on the same structures.

## Summary

On one RTX 3090, with all engines in fp32, this repo was the fastest at every size tested:

- **TurboMACE** took 1.8–2.2× as long per call, for both Si and the BaTiO<sub>3</sub> MACE-Field model.
- **Symmetrix-XL** took 2.5–3.1× as long for Si from 512 atoms up and 3.6–4.0× as long for BaTiO<sub>3</sub>. For 64 Si atoms its time per call varied strongly between calls (median 7.9 ms, fastest call 1.4–2.0 ms).
- **mace-torch + cuEquivariance** took 27–108× as long.
- This repo in fp32-mixed was another 10–15% faster than in fp32 from about 500 atoms up.

## Time per call (ms)

Median time of one ASE `calculate` call (energy + forces + stress). The number in brackets is that engine's time
divided by the time of this repo in fp32, so a value above 1× means this repo is faster.

| System | Atoms | this repo fp32 | this repo fp32-mixed | TurboMACE fp32 | Symmetrix-XL fp32 | mace-torch + cuEq fp32 |
|---|---:|---:|---:|---:|---:|---:|
| Si | 64 | 0.33 | 0.34 (1.0×) | 0.59 (1.8×) | 7.87 (23.9×) | 25.84 (78.6×) |
| Si | 512 | 0.89 | 0.84 (0.9×) | 1.79 (2.0×) | 2.72 (3.1×) | 47.78 (53.7×) |
| Si | 4,096 | 5.44 | 4.83 (0.9×) | 10.17 (1.9×) | 13.62 (2.5×) | 146 (26.8×) |
| Si | 32,768 | 42.11 | 36.52 (0.9×) | 78.31 (1.9×) | 108 (2.6×) | 1885 (44.8×) |
| BaTiO<sub>3</sub> | 320 | 1.01 | 0.90 (0.9×) | 2.20 (2.2×) | 3.75 (3.7×) | 45.97 (45.3×) |
| BaTiO<sub>3</sub> | 2,560 | 5.35 | 4.71 (0.9×) | 9.43 (1.8×) | 19.49 (3.6×) | 161 (30.1×) |
| BaTiO<sub>3</sub> | 20,480 | 40.94 | 34.69 (0.8×) | 78.40 (1.9×) | 163 (4.0×) | 4422 (108.0×) |

ns/day in the figures is 86.4 / (ms per call), assuming a 1 fs time step and that a molecular-dynamics step costs one
force call. Separate 200-step ASE velocity-Verlet runs gave the same ranking; for example, BaTiO<sub>3</sub> with 2,560 atoms
took 6.2 ms per step with this repo in fp32, 9.6 ms with TurboMACE and 21.5 ms with Symmetrix-XL.

## Setup

| | |
|---|---|
| GPU | one NVIDIA RTX 3090 (24 GB, sm_86), under WSL2, driver with CUDA 12.6; the GPU was checked to be idle before each engine started |
| Si | diamond Si, conventional cell repeated to 64 / 512 / 4,096 / 32,768 atoms, rattled by 0.03 Å; MACE-MP-0b3 medium |
| BaTiO<sub>3</sub> | 320 / 2,560 / 20,480-atom frames from MD; a MACE-Field model fine-tuned from MACE-MP-0 medium; field ε = (0, 0, 0.03) V/Å, with energy, forces, stress and polarization computed |
| Protocol | before each call all atoms are moved randomly by 0.003 Å; 8 warm-up calls, then the median of 30 calls; three rounds with the order of the engines rotated; the table shows the median of the three rounds |
| Precision | fp32 for every engine; this repo also in fp32-mixed (`dtype="float32-mixed"`) |

Engines:

| Engine | Version | How it was called |
|---|---|---|
| this repo | symmetrix 0.3.1 + MACE-Field, built for sm_80 | `symmetrix.experimental.MACEFoundation(..., device="cuda")` |
| TurboMACE | 0.1.0, source build with run-time-compiled (NVRTC) kernels | its ASE calculator |
| Symmetrix-XL | main @ 3f02806 (after 0.2.0), source build for sm_86 | `symmetrix.Symmetrix(..., streamed_edges="direct")`, default execution profile; the `speed` profile was slower on this GPU |
| mace-torch + cuEq | mace-torch 0.3.17 + cuEquivariance 0.14.0, PyTorch 2.14.1 + CUDA 12.6 | Si: `MACECalculator(enable_cueq=True)`. BaTiO<sub>3</sub>: the mace-field fork (0.3.15) model called directly with Born charges and polarizability switched off, because its ASE calculator always computes them |

## Accuracy

Differences from mace-torch in fp64, Si with 64 and 512 atoms (largest value of the two):

| Engine | Energy (meV/atom) | Force, max (meV/Å) | Stress, max (meV/Å<sup>3</sup>) |
|---|---:|---:|---:|
| this repo fp64 | 1.6e-7 | 1.8e-4 | 7.5e-7 |
| this repo fp32 | 3.2e-5 | 2.1e-3 | 1.1e-5 |
| TurboMACE fp64 | 2.5e-7 | 2.4e-4 | 1.2e-6 |
| TurboMACE fp32 | 5.7e-5 | 1.0e-3 | 5.3e-6 |
| Symmetrix-XL fp64 | 4.4e-5 | 1.6e-2 | 3.5e-5 |
| Symmetrix-XL fp32 | 7.5e-5 | 1.6e-2 | 4.7e-5 |

For the BaTiO<sub>3</sub> MACE-Field model in fp64:
- **This repo vs mace-field:** forces agree to 5.5e-4 meV/Å and the cell dipole to 1.8e-8 e·Å.
- **TurboMACE vs mace-field:** forces agree to 1.2e-4 meV/Å and the dipole to 6e-8 e·Å.
- **Symmetrix-XL vs this repo:** forces differ by up to 0.064 meV/Å and the dipole by 2e-5 e·Å, about the same in fp64 and fp32. The difference comes from Symmetrix-XL's compact radial spline, not from its precision.
- **Unit note:** Symmetrix-XL reports `polarization` as dipole per volume (e/Å<sup>2</sup>); multiply it by the cell volume to compare with the cell dipole (e·Å) used here.

## Feature support (December 2026)

| | this repo | TurboMACE 0.1.0 | Symmetrix-XL main |
|---|---|---|---|
| MACE-Field in Python (GPU) | yes | yes | yes |
| MACE-Field in LAMMPS on GPU (Kokkos) | yes (`efield` keyword) | no (CPU and Metal only) | yes (`electric_field` keyword) |
| Polarization output | cell dipole | cell dipole | dipole per volume, plus Born charges and polarizability |

## Notes

- Symmetrix-XL's published wheel (0.2.0) crashed under WSL2 (it keeps model tables in managed memory). Its main branch, built from source, fixes this and was used here.
- Without NVRTC, TurboMACE falls back to generic kernels that are 4–5× slower. Point `TM_NVRTC_LIBRARY` at `libnvrtc.so.12` to make sure the run-time-compiled kernels are used.
- cuEquivariance could not read the GPU properties through NVML under WSL2 and used its default tuning, so its numbers may be somewhat pessimistic on this machine. It is still more than an order of magnitude slower than the three dedicated engines.
- This is one GPU model (RTX 3090). The ranking may differ on other GPUs, in particular on newer ones that Symmetrix-XL was tuned for (its paper reports results on an RTX 5090).
