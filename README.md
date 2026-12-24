# Automatic Control: Inverted Pendulum Control

This repository contains the final project of the Automatic Control course at the University of Tehran. It covers the modeling and control of an inverted pendulum mounted on a cart that is driven by a DC motor through a rack and pinion, in MATLAB, Simulink and Simscape. The system is linearized about both the stable (hanging) and the unstable (upright) equilibrium positions.

<p align="center">
  <img src="Images/Cart_Pendulum_FBD.png" width="450" alt="Free-body diagram of the cart and pendulum">
</p>

The system parameters are: cart mass M = 4 kg, pendulum mass m = 0.25 kg, pendulum length L = 0.3 m, cart friction coefficient b = 0.1 N·s/m, and pinion radius r = 0.075 m. The motor has armature resistance 1.94 Ω, armature inductance 4.45 mH, torque constant 0.0265 N·m/A, and back-EMF constant 0.0298 V·s/rad.

| Part | Topic | Folder |
|------|-------|--------|
| Phase 1 and 2 | Modeling, linearization, stability analysis, and the effect of a pivot spring and damper | [Phase_1_2_Cart_Pendulum_Modeling_and_Stability](Phase_1_2_Cart_Pendulum_Modeling_and_Stability) |
| Phase 3 | Controller and compensator design for the cart position | [Phase_3_Cart_Pendulum_Compensators_and_Controllers](Phase_3_Cart_Pendulum_Compensators_and_Controllers) |

This was a group project completed with two classmates.