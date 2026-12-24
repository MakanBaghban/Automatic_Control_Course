# Phase 3: Compensators and Controllers

This part designs compensators and controllers for the cart and pendulum system in its stable position, with the cart position as the output. Lead, lag and lag-lead compensators are designed on the open-loop transfer function, and checked with the root locus, gain and phase margins, step response, and steady-state error. P, PI, PD and PID controllers are then simulated on the Simscape model.

`Phase_3_Compensators.mlx` contains the compensator designs, and `Phase_3_Controllers.mlx` simulates the four controllers with the `Stable_Simscape_P.slx`, `Stable_Simscape_PI.slx`, `Stable_Simscape_PD.slx` and `Stable_Simscape_PID.slx` models. `Data.mat` holds the system parameters.
