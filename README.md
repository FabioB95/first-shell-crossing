# When is a shell crossing visible? — code and data (v2)

Everything needed to reproduce "When is a shell crossing visible? A μ^{3/2} law
for randomly perturbed spherical dust collapse".

## Code

| File | Role |
|---|---|
| `ltb_exact.py` | Exact LTB worldlines in universal (Stumpff) form; first meeting of adjacent worldlines |
| `fields.py` | Monopole of an isotropic 3D Gaussian field (Karhunen–Loève), and the cosine-series robustness field |
| `engine_E0.py` | Code (i): closed-form E = 0 ensembles, vectorised, with outgoing null rays (event-horizon test) |
| `general_engine.py` | Code (ii): any E; exact worldlines, first crossing, null ray dt/dr = R'/√(1+2E) |
| `lo_theory.py` | Code (iii): the scaling limit μ → 0 at fixed x (Theorem 1) |
| `validate_v2.py`, `resolution_v2.py` | Validation and resolution studies |
| `run_lo.py`, `run_E0.py`, `run_general.py` | Production runs |
| `example_fig.py` | Data for the spacetime diagram |
| `postprocess_v2.py`, `fill_v2.py` | Figure data, tables, and every number in the text, from the data |
| `common.py` | Code hash written into every data file |

## Reproduce

```bash
python3 validate_v2.py
python3 run_lo.py                 # ~5 min
python3 run_E0.py                 # ~15 min
python3 run_general.py velocity 2 # ~2 h on 2 cores
python3 run_general.py rest 2 100 0.03,0.1,0.3
python3 resolution_v2.py
python3 example_fig.py
python3 postprocess_v2.py && python3 fill_v2.py
```

## Overleaf

Upload `paper/` and compile `main.tex` with pdfLaTeX + BibTeX. Every figure is
drawn by pgfplots from `paper/figdata/*.dat`; there are no external images.

## Code versions

`common.code_hash()` hashes the core modules (ltb_exact.py, fields.py, engine_E0.py,
lo_theory.py, general_engine.py). Every data file used in the paper was regenerated
in v3 or later with these modules unchanged, and carries the hash 3f330f704c00
(checked by `check_provenance.py`). Analysis modules added later (lqg_engine.py,
cosmo_engine.py, peaks.py, conservative.py, ...) are hashed separately by
`common.analysis_hash()`, which is stored in their outputs.

## v3 additions (quantum bounce, compensated peaks)
- `lqg_engine.py` — effective-LQG marginally bound dust (closed form R^3 = (9M/2)(t-alpha)^2 + 2 M Delta), first crossing in closed form, outgoing ray, redshift, fate (ESC/TRAP/CORE/WH). Reduces to engine_E0 for Delta = 0 (checked to 4e-16).
- `run_lqg.py` → data/LQG_part2.json (ensemble A, mu = 0.1, 0.01, delta = 0, 1e-3, 1e-2, 1e-1; central law for a concentrated profile).
- `run_gbh.py` → data/GBH_part3.json (compensated curvature peak of Galoppo–Bruni–Harada 2605.30145 as density shape).
- `figdata_lqg.py` → paper/figdata/lqg_*.dat (Fig. 6).
- Ensembles B and C regenerated unseeded (`run_general.py <kind> 2 <K> 0.01,0.1 scan`; K = 300 velocity, 150 rest). Old seeded files in data/superseded/.
- All data files carry code hash 3f330f704c00.

## v4 (council round 3)
- `run_smalldelta.py` → data/LQG_smalldelta.json (fate of the central quantum crossing down to delta = 1e-6 (n=1), 1e-10 (n=2)).
- `run_gbh_bound.py` → data/GBH_bound_LQG.json (GBH bound growing-mode data, effective E≠0 equation of Cipriani–Fazzini–Wilson-Ewing; delay 0.955 sqrt(Delta) vs c_2 = 0.957).

## v5 (PBH section, Kokubu check)
- `kokubu_check.py` (scaling-limit ODE) and `kokubu_exact.py` (exact LTB, vectorised): central-singularity coefficient u_c/mu^{3/2} = 5.745 (ODE), [5.73, 5.79] exact at mu = 1e-2, 1e-3; Kokubu et al. fit: 7.00.
- `cosmo_engine.py`: growing-mode bound LTB (closed cycloids, R' closed form) for matter-era collapse; `run_cosmo.py` → data/COSMO_pbh.json.
- `run_gbh_bound.py` rerun from t_C(0) - 400 sqrt(Delta), time resolution 1e-4 sqrt(Delta): delay 0.9567–0.9581 vs c_2 = 0.9574.
- `kokubu_compare.py` → data/KOKUBU_compare.json: exact LTB vs Kokubu fit f2, agreement within 1% for 0.02 ≤ mu ≤ 0.14.

## v8 (two referee rounds, six referees)
Checks added in response to referees (all write to data/):
- conservative.py / run_conservative.py / run_threeway.py / run_strict_vs_cons_B.py: Lemma 1 checks, three-way classification (visible / hidden / undetermined), any band origin, first singularity.
- run_E0_extra_mu.py, fit_exponent.py, lo_paired_main.py: exponent at small mu (same 2000 realisations), paired scaling limit.
- convergence.py: grid convergence (fields drawn on 4001 nodes and subsampled).
- run_lqg_v7.py, run_lqg_sensitivity.py: Planck content of the quantum crossing, eps2 ~ delta^{1/2} tolerance, GBH nonlinear alpha2, classical central ray, sensitivity of single-stream test.
- cosmo_engine.py, run_cosmo.py, peaks.py, run_constrained.py, run_constrained_peaks.py: matter-era growing-mode collapse, constrained (BBKS / Hoffman-Ribak) ensembles.
- kokubu_exact.py, kokubu_compare.py, kokubu_backward.py, kokubu_check.py: three independent methods for u_c = 5.745 mu^{3/2}.
Build: python3 postprocess_v2.py; python3 fill_v2.py; python3 fill_v3.py; then pdflatex/bibtex paper/main.tex.
