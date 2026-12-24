# Phase 1 and 2: Modeling and Stability Analysis

This part analyzes the open-loop cart and pendulum system at its two equilibrium positions: the stable position with the pendulum hanging down (θ = 180°) and the unstable position with the pendulum pointing up (θ = 0°). For each position, the transfer function from the motor input to the system output is derived, and its poles and zeros, root locus, and Routh-Hurwitz stability are examined. The transfer-function model in Simulink is compared with the full physical model in Simscape.

The effect of adding a spring and a damper at the pendulum pivot is then studied, using the root locus with respect to the spring stiffness and damping coefficient and the step responses, for both equilibrium positions.

`Main_Script.mlx` runs the whole analysis, and `rhStabilityCriterion.m` implements the Routh-Hurwitz criterion. The `Equivalent_TF_*_Simulink.slx` files are the transfer-function models and the `*_Simscape.slx` files are the physical models, each for the stable and unstable positions, with and without the spring and damper (`Spring_Damper`). `Data.mat` holds the system parameters.
