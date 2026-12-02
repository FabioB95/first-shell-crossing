# Visibility of the first shell crossing in spherical dust collapse

Code, data and an interactive explorer for the paper

> F. Buffoli, *Visibility of the first shell crossing in spherical dust collapse: a scaling law, matter-era primordial black holes, and the effective quantum bounce* (submitted to Physical Review D).

Shell crossings are generic in Lemaître–Tolman–Bondi (LTB) dust collapse and often locally naked. This repository computes **whether the first shell crossing is trapped, visible from far away, or undetermined**, using exact LTB worldlines and outgoing null rays, and checks the scaling law: at small compactness μ the outcome depends only on

x = 3 σ t_b / 4 M_tot   ( = σ / μ^{3/2} for marginally bound collapse ).

## Interactive explorer

`explorer/index.html` is the **Shell-crossing light explorer**: a self-contained page that runs entirely in the browser. You can draw a perturbation, follow the shells, see where they cross first, and trace the outgoing light ray. A quantum-bounce mode uses the effective loop-quantum-gravity solution. To view it, open the file in any browser, or turn on GitHub Pages: Settings → Pages → Branch `main`, folder `/ (root)`. The page is then at `https://<user>.github.io/<repo>/explorer/`.

## Main results and where they are computed

| Result | Script | Data |
|---|---|---|
| Scaling limit (one null-ray ODE in x) | `lo_theory.py`, `run_lo.py` | `data/lo_*.npz` |
| Exact E = 0 ensembles, untrapping / visibility thresholds | `engine_E0.py`, `run_E0.py`, `run_E0_extra_mu.py` | `data/E0_*.npz` |
| General E ≠ 0 ensembles (B: velocity, C: rest) | `general_engine.py`, `run_general.py`, `merge_BC.py` | `data/GEN_*.npz` |
| Exponent of the thresholds (1.501 [1.498, 1.503] for μ ≤ 0.02) | `fit_exponent.py` | `data/EXPONENT_FIT.json` |
| Same-draw comparison: exact vs scaling limit | `lo_paired_main.py` | `data/LO_PAIRED_MAIN.json` |
| Visible / hidden / undetermined (continuation independence) | `conservative.py`, `run_conservative.py`, `run_threeway.py`, `run_strict_vs_cons_B.py` | `data/CONSERVATIVE.json`, `data/THREEWAY.json`, `data/STRICT_CONS_B.json` |
| Convergence and resolution | `convergence.py`, `resolution_v2.py`, `validate_v2.py` | `data/CONVERGENCE.json`, `data/resolution_v2.json` |
| Kokubu et al. causal criterion: u_c = 5.745 μ^{3/2} | `kokubu_exact.py`, `kokubu_compare.py`, `kokubu_backward.py`, `kokubu_check.py` | `data/KOKUBU_compare.json` |
| Matter-era PBHs: growing mode, BBKS / constrained peaks | `cosmo_engine.py`, `run_cosmo.py`, `peaks.py`, `run_peaks.py`, `run_constrained.py`, `run_constrained_peaks.py`, `run_mean_only.py` | `data/COSMO_*.json`, `data/PEAK*.json`, `data/CONSTRAINED*.json`, `data/MEAN_ONLY.json` |
| Effective LQG bounce: first post-bounce crossing, c_n = n⁻¹√(1+4n/3), Planck content, tolerance, fates | `lqg_engine.py`, `run_lqg.py`, `run_lqg_v7.py`, `run_smalldelta.py`, `run_lqg_sensitivity.py`, `test_lqg.py` | `data/LQG_*.json` |
| Compensated peaks (Galoppo–Bruni–Harada), bound effective dynamics | `run_gbh.py`, `run_gbh_bound.py` | `data/GBH_*.json` |

Core modules: `ltb_exact.py` (exact worldlines in universal/Stumpff form), `fields.py` (isotropic Gaussian monopole and cosine-series fields), `common.py` (code hashes).

## Installation

Python ≥ 3.10:

```bash
pip install -r requirements.txt
```

## Quick checks (a few minutes)

```bash
python3 check_provenance.py   # every data file carries core hash 3f330f704c00
python3 fit_exponent.py       # exponent of the thresholds from the stored ensembles
python3 postprocess_v2.py     # regenerates figure data and the threshold table in output/
python3 figdata_lqg.py        # figure data for the quantum-bounce figure
```

## Full reproduction

The ensembles are stored in `data/`, so none of this is needed to check the numbers. To regenerate them anyway:

```bash
python3 validate_v2.py
python3 run_lo.py                                   # ~5 min
python3 run_E0.py                                   # ~15 min
python3 run_general.py velocity 2 300 0.01,0.1 scan # ~2 h on 2 cores
python3 run_general.py rest     2 300 0.01,0.1 scan
TAG=_mu003 python3 run_general.py velocity 2 300 0.03 scan
TAG=_mu003 python3 run_general.py rest     2 300 0.03 scan
python3 merge_BC.py
python3 run_conservative.py && python3 run_threeway.py
python3 run_lqg.py && python3 run_lqg_v7.py && python3 run_smalldelta.py
python3 run_cosmo.py && python3 run_peaks.py && python3 run_constrained.py
python3 kokubu_compare.py && python3 kokubu_backward.py
```

## Provenance

`common.code_hash()` hashes the core modules (`ltb_exact.py`, `fields.py`, `engine_E0.py`, `lo_theory.py`, `general_engine.py`). Every data file is stamped with the hash `3f330f704c00`, and `check_provenance.py` verifies the stamps. Analysis modules added later carry their own hash, `common.analysis_hash()`, stored in their outputs.

## Citation

If you use this code, please cite the paper (see `CITATION.cff`).

## License

The code is released under the MIT License (`LICENSE`). The data in `data/` are released under CC BY 4.0.

Contact: Fabio Buffoli, University of Brescia — fabio.buffoli@unibs.it — ORCID [0009-0002-6524-2388](https://orcid.org/0009-0002-6524-2388)
