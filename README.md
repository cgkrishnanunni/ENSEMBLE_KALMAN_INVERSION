# Ensemble Kalman Inversion: duality and convergence acceleration

Code for the paper

> C. G. Krishnanunni, J. Wittmer, T. Bui-Thanh and Q. P. Nguyen,
> *A New Look at the Ensemble Kalman Filter for Inverse Problems: Duality, Non-Asymptotic Analysis and Convergence Acceleration.*

The paper derives the ensemble Kalman filter update from a randomized dual problem and uses it to build two inflation schedules for Ensemble Kalman Inversion (EnKI):

- **EnKI-MC (I):** one covariance inflation factor per iteration, shared by all members.
- **EnKI-MC (II):** one inflation factor per ensemble member.

The notebooks run these methods and the comparison methods on four test problems.

## Test problems

| Problem | Type | Unknowns | Observations | Data |
|---|---|---|---|---|
| 1D deconvolution | linear | 1000 | 1000 | `LINEAR_PROBLEM/DATA/DATA` |
| Advection–diffusion, initial condition | linear | 2868 | 200 | `LINEAR_PROBLEM/DATA/DATA_INITIAL` |
| Lorenz 96, initial condition | nonlinear | 500 | 500 | `NON_LINEAR_PROBLEM/DATA/DATA_LORENTZ` |
| Steady-state heat equation, log-conductivity | nonlinear | 2304 | 500 | `NON_LINEAR_PROBLEM/DATA/DATA_POISSON` |

## Repository layout

```
LINEAR_PROBLEM/
├── DATA/                       data for the two linear problems
├── RESULTS/                    output folders
├── VANILLA_ENKI.ipynb          vanilla EnKI
├── ENKI_MC_MODIFIED.ipynb      EnKI-MC (I)
├── ENKI_MC_2_MODIFIED.ipynb    EnKI-MC (II)
├── ENKI_CHADA.ipynb            growing step size (Chada and Tong)
├── NESTROV.ipynb               Nesterov acceleration (Vernon, Bach and Dunbar)
├── EnKI_MC.ipynb               earlier experiment, not used in the paper
└── ENKI_MC_2.ipynb             earlier experiment, not used in the paper

NON_LINEAR_PROBLEM/
├── DATA/                       data for the two nonlinear problems
├── RESULTS/                    saved results (heat equation in RESULTS/<METHOD>/, Lorenz 96 in RESULTS/LORENTZ/<METHOD>/)
├── VANILLA.ipynb               vanilla EnKI
├── ENKI_MC.ipynb               EnKI-MC (I) and the comparison plots
├── EnKI_MC_2.ipynb             EnKI-MC (II)
├── ENKI_MC2_SPEED_UP.ipynb     EnKI-MC (II), parallelized with joblib
├── CHADA.ipynb                 growing step size (Chada and Tong)
└── NESTROV.ipynb               Nesterov acceleration
```

## Requirements

```bash
pip install numpy scipy matplotlib joblib jupyter
```

`joblib` is needed only for the nonlinear EnKI-MC (II) notebooks.

## Usage

Each notebook contains the data for both problems in its folder, so run the cells in this order:

1. Run the first cell, which defines the algorithm.
2. Run the data cell, and for nonlinear problems the forward-model cell, of the problem you want.
3. Run the cell that calls the algorithm. Check `max_iter` first.
4. Run the save cell for that problem. Results are not saved automatically.

The save cells write the ensemble mean, the relative error with respect to the truth, the data misfit, the collapse history and, for EnKI-MC, the inflation factors, as `.npy` files in `RESULTS/`.

`NON_LINEAR_PROBLEM/RESULTS` already contains the results for both nonlinear problems, so the comparison plots in `NON_LINEAR_PROBLEM/ENKI_MC.ipynb` can be drawn without rerunning the methods.

## Citation

```bibtex
@article{krishnanunni2025newlook,
  title   = {A New Look at the Ensemble {K}alman Filter for Inverse Problems: Duality, Non-Asymptotic Analysis and Convergence Acceleration},
  author  = {Krishnanunni, C. G. and Wittmer, Jonathan and Bui-Thanh, Tan and Nguyen, Quoc P.},
  journal = {Inverse Problems},
  note    = {Under review},
  year    = {2025}
}
```
