# Phase 3: Compensators and Controllers

This phase designs controllers for the cart position of the stable (hanging) system, with the motor voltage as input and the targets of a settling time of 10 s and a maximum overshoot of 10%. The Bode and Nyquist diagrams of the cart-position transfer function give its stability margins. P, PI, PD and PID controllers are then tuned with the PID Tuner on the Simscape model, and lead, lag and lag-lead compensators are designed on the root locus with the Control System Designer. The step responses and frequency-domain margins of all designs are compared against the targets.

`MATLAB_Simulink/Phase_3_Compensators.mlx` contains the compensator designs, and `MATLAB_Simulink/Phase_3_Controllers.mlx` simulates the four controllers with the `Stable_Simscape_P.slx`, `Stable_Simscape_PI.slx`, `Stable_Simscape_PD.slx` and `Stable_Simscape_PID.slx` models. `Data.mat` holds the system parameters. All of these are in the `MATLAB_Simulink` folder.
