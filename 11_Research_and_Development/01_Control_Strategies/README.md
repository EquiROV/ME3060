# EquiROV — Control Strategies Research

## 1. Overview

This research investigates suitable control strategies for attitude stabilization and recovery of tethered and untethered underwater robotic vehicles subjected to external disturbances.

The study considers:

- Laminar, transitional and turbulent flow conditions.
- Tether-induced forces and moments.
- Different tether attachment configurations.
- Small-angle, large-angle and extreme attitude disturbances.
- Nonlinear stability and disturbance rejection.

## 2. Investigated Control Strategies

| No. | Control Strategy | Research Status |
|---|---|---|
| 01 | Conventional / Cascaded PID | Baseline |
| 02 | LQR / Gain Scheduling | Under investigation |
| 03 | H-Infinity Robust Control | Under investigation |
| 04 | Feedback Linearization | Under investigation |
| 05 | Backstepping Control | Under investigation |
| 06 | Sliding Mode Control | Under investigation |
| 07 | Adaptive Control | Under investigation |
| 08 | Geometric Control on SO(3) | Under investigation |
| 09 | Disturbance-Aware Geometric Control | Under investigation |
| 10 | Hybrid Geometric / Quaternion Control | Under investigation |
| 11 | Nonlinear Model Predictive Control | Under investigation |
| 12 | Reinforcement Learning Control | Under investigation |

## 3. Supervisor-Recommended Control Strategy

### Intrinsic PID Control on Lie Groups

Following the discussion with the project supervisor, Intrinsic PID Control on Lie Groups has been identified as the primary approach for initial investigation and implementation.

**Supervisor's recommendation:**

> The following controller achieves almost global stability… meaning the largest practically possible for continuous control.

Unlike conventional Euler-angle-based PID control, intrinsic control operates directly on the geometric configuration space of the rigid body.

The proposed investigation focuses on:

- Almost-global attitude stability.
- Nonlinear rigid-body dynamics.
- Intrinsic attitude error representation.
- Avoidance of Euler-angle singularities.
- External disturbance rejection.
- Tether-induced force and moment compensation.
- Stability under different flow conditions.

### Reference Implementation

[Intrinsic PID on Lie Groups — Reference Notebook](https://github.com/mugalan/intrinsic-rigid-body-control-estimation/blob/main/rigid-body-control/Intrinsic_PID_on_Lie_Groups.ipynb)

## 4. External Disturbance Modelling

The controller will be investigated alongside mathematical models of external disturbances.

| Disturbance | Modelling Approach |
|---|---|
| Tether tension | Elastic and spring-damper models |
| Tether-induced moment | Attachment position and force relationship |
| Distributed tether dynamics | Lumped-mass modelling |
| Laminar flow | Hydrodynamic force modelling |
| Transitional flow | Flow-dependent disturbance modelling |
| Turbulent flow | Time-varying stochastic disturbance modelling |
| Combined disturbances | Coupled vehicle, tether and flow dynamics |

## 5. Evaluation Criteria

- Mathematical stability guarantees.
- Attitude recovery capability.
- Disturbance rejection.
- Recovery time.
- Steady-state error.
- Control effort and energy consumption.
- Robustness against parameter uncertainties.
- Computational efficiency.
- Practical implementation feasibility.

## 6. Development Roadmap

- [ ] Study Intrinsic PID Control on Lie Groups.
- [ ] Derive nonlinear underwater vehicle dynamics.
- [ ] Develop the tether force and moment model.
- [ ] Develop external flow disturbance models.
- [ ] Implement the intrinsic PID controller.
- [ ] Establish the simulation environment.
- [ ] Evaluate stability without external disturbances.
- [ ] Evaluate stability under tether-induced disturbances.
- [ ] Evaluate stability under turbulent flow disturbances.
- [ ] Investigate combined disturbance conditions.
- [ ] Compare performance against alternative controllers.
- [ ] Document mathematical and simulation results.

## 7. Current Research Direction

The initial development will prioritize Intrinsic PID Control on Lie Groups and external disturbance modelling.

The remaining control strategies will be retained for comparative research and potential future improvements. Disturbance-Aware Hybrid Geometric Control remains an exploratory research candidate rather than the selected controller.

Almost-global stability does not imply recovery from every possible initial attitude. The stability conditions and exceptional configurations must be investigated explicitly.

## 8. Contribution Guidelines

- Create a separate branch for each research contribution.
- Include relevant mathematical derivations and references.
- Document assumptions and model limitations.
- Submit changes through pull requests.
- Obtain team review before merging into the main branch.

---

**Project:** EquiROV  
**Course:** ME3060 — Group Project  
**Department:** Mechanical Engineering  
**University:** University of Peradeniya  
**Status:** Research and Development
