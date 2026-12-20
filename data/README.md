# Dataset format

Four compressed NumPy archives are provided. Load with `numpy.load(path)` (or an equivalent NPZ reader). Each contains `t` (161,), `x` (N,161,2), and `w` (N,160,5). Axes are trajectory (N), time step, and variable. `x[...,0]` is x1; `x[...,1]` is x2. The five columns of `w` are ambient a, cooling u1, cooling u2, heat load d1, heat load d2, in that order. `w[j,k]` applies on [t[k],t[k+1]); no input is needed after the last sample. Time is in hours. Inputs change every 0.5 hours and are constant between changes. States are sampled every 0.05 hours over 8 hours. No measurement noise is added.

| File | Trajectories |
|---|---:|
| training.npz | 40 |
| validation.npz | 10 |
| test_interpolation.npz | 10 |
| test_extrapolation.npz | 10 |

For the first three splits, initial states were sampled independently uniformly from [−1.5,1.5]. The extrapolation split has initial x1 in [−5,−3] or [3,5], with initial x2 sampled from the usual range. Each input update independently samples ambient and cooling inputs uniformly from [0,2], and loads from [0,0.2]. The interpolation split uses the same generating distribution as training, but individual states can fall outside observed training extrema. All splits consist of separate trajectories. Use training to fit, validation to select models, and test sets for final evaluation. The hidden residual and generator are not provided.
