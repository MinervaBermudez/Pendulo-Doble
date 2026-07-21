# Double Pendulum: Numerical Simulation and Chaotic Dynamics

This repository contains a numerical study of the **double pendulum**, a nonlinear mechanical system that can exhibit periodic, quasiperiodic and chaotic behaviour.

The project includes:

- Numerical integration of the equations of motion.
- Reconstruction of the Cartesian motion of both pendulums.
- Phase-space trajectories.
- Poincaré sections.
- Lissajous-type curves.
- Comparison of trajectories with nearby initial conditions.
- A finite-time estimate of trajectory divergence.

The simulations were implemented in C++ using the classical fourth-order Runge–Kutta method.

---

## Physical model

The system consists of two pendulums connected in series.

The implementation assumes:

- Equal masses: $m_1=m_2=1$.
- Equal lengths: $l_1=l_2=1$.
- Gravitational acceleration: $g=9.8\ \mathrm{m/s^2}$.
- No friction.
- No external forcing.

The state of the system is described by

$$(\theta_1,\theta_2,\dot{\theta}_1,\dot{\theta}_2).$$

Here, $\theta_1$ and $\theta_2$ are the angular positions of the two pendulums, while $\dot{\theta}_1$ and $\dot{\theta}_2$ are their angular velocities.

The angles are measured with respect to the downward vertical direction.

---

## Equations of motion

For equal masses and equal lengths, the angular accelerations are

$$\ddot{\theta}_1=\frac{-3g\sin\theta_1-g\sin(\theta_1-2\theta_2)-2\sin(\theta_1-\theta_2)\left[\dot{\theta}_2^2+\dot{\theta}_1^2\cos(\theta_1-\theta_2)\right]}{3-\cos(2\theta_1-2\theta_2)}.$$

$$\ddot{\theta}_2=\frac{2\sin(\theta_1-\theta_2)\left[2g\cos\theta_1+2\dot{\theta}_1^2+\dot{\theta}_2^2\cos(\theta_1-\theta_2)\right]}{3-\cos(2\theta_1-2\theta_2)}.$$

These equations are nonlinear and strongly coupled. As a result, small changes in the initial conditions can produce very different long-term trajectories.

At low energies, the motion is generally regular and approximately periodic. At higher energies, the system can display sensitive dependence on initial conditions and chaotic behaviour.

---

## Initial conditions

The initial value of $\dot{\theta}_1$ can be obtained from a prescribed energy $E$, assuming $\dot{\theta}_2(0)=0$.

$$\dot{\theta}_1(0)=-\sqrt{E-2g\left[1-\cos\theta_1(0)\right]-g\left[1-\cos\theta_2(0)\right]}.$$

For this value to be real, the selected energy must satisfy

$$E\geq2g\left[1-\cos\theta_1(0)\right]+g\left[1-\cos\theta_2(0)\right].$$

Different energies and initial angles can be used to explore regular and chaotic regimes.

---

## Numerical method

The second-order equations are rewritten as a system of four first-order ordinary differential equations:

$$\frac{d\theta_1}{dt}=\dot{\theta}_1,$$

$$\frac{d\theta_2}{dt}=\dot{\theta}_2,$$

$$\frac{d\dot{\theta}_1}{dt}=\ddot{\theta}_1,$$

$$\frac{d\dot{\theta}_2}{dt}=\ddot{\theta}_2.$$

The system is integrated using the classical fourth-order **Runge–Kutta method (RK4)** with a default time step of

$$\Delta t=0.01\ \mathrm{s}.$$

The method evaluates the derivatives at four intermediate points during each time step and combines them to obtain the next state.

---

## Cartesian coordinates

The angular variables are converted into Cartesian coordinates to reconstruct the physical motion.

For the first mass,

$$x_1=\sin\theta_1,$$

$$y_1=-\cos\theta_1.$$

For the second mass,

$$x_2=\sin\theta_1+\sin\theta_2,$$

$$y_2=-\cos\theta_1-\cos\theta_2.$$

The coordinates of the fixed pivot and the two masses are saved in separate blocks. These data can be used to generate an animation of the double pendulum.

---

## Phase-space analysis

The complete state

$$(\theta_1,\theta_2,\dot{\theta}_1,\dot{\theta}_2)$$

is stored throughout the simulation.

Phase-space representations provide information about the nature of the motion:

- Periodic motion usually produces closed trajectories.
- Quasiperiodic motion generally produces ordered curves on a restricted region.
- Chaotic motion can produce irregular trajectories that cover a larger region of phase space.

---

## Poincaré sections

The program records selected states when the trajectory passes close to specific conditions.

The generated representations include:

- $\theta_1$ versus $\theta_2$ when both angular velocities are close to zero.
- $\theta_2$ versus $\dot{\theta}_2$ when $\theta_1$ and $\dot{\theta}_1$ are close to zero.
- $\theta_2$ versus $\dot{\theta}_1$ when $\theta_1$ and $\dot{\theta}_2$ are close to zero.

Because the simulation uses discrete time steps, the section conditions are implemented using a numerical tolerance instead of exact equalities.

Poincaré sections help distinguish different dynamical regimes:

- Regular trajectories usually produce isolated points or smooth curves.
- Chaotic trajectories generally produce irregular or scattered sets of points.

---

## Lissajous-type curves

The program saves the parametric curve

$$(\theta_1(t),\theta_2(t)).$$

This representation shows the relationship between the angular motion of both pendulums.

For regular motion, the curve may form closed or ordered structures. In chaotic regimes, the curve becomes more irregular and can fill a larger region of the plane.

---

## Sensitivity to initial conditions

A second program simulates two double pendulums whose initial conditions differ by a small perturbation.

Their states are represented by

$$\mathbf{z}_1(t)=(\theta_{11},\theta_{21},\dot{\theta}_{11},\dot{\theta}_{21}),$$

$$\mathbf{z}_2(t)=(\theta_{12},\theta_{22},\dot{\theta}_{12},\dot{\theta}_{22}).$$

The separation between the trajectories is studied through a distance $d(t)$ in phase space.

In a chaotic regime, nearby trajectories may separate approximately according to

$$d(t)\approx d_0e^{\lambda t},$$

where $\lambda$ is the largest Lyapunov exponent.

A positive Lyapunov exponent is associated with exponential sensitivity to initial conditions.

The current program should be interpreted as a finite-time trajectory-divergence analysis. A rigorous computation of the largest Lyapunov exponent would require periodically renormalising the perturbation vector.

---

## Output files

### Main double-pendulum simulation

| File | Contents |
| :--- | :--- |
| `pendulodoble.txt` | Cartesian coordinates of the pivot and both masses, stored for animation. |
| `todo.txt` | Evolution of $\theta_1$, $\theta_2$, $\dot{\theta}_1$ and $\dot{\theta}_2$. |
| `poincaretheta1theta2.txt` | Selected values of $\theta_1$ and $\theta_2$. |
| `poincaretheta2theta2punto.txt` | Selected values of $\theta_2$ and $\dot{\theta}_2$. |
| `poincaretheta2theta1punto.txt` | Selected values of $\theta_2$ and $\dot{\theta}_1$. |
| `curvalis.txt` | Values of $\theta_1(t)$ and $\theta_2(t)$ for the Lissajous-type curve. |

### Nearby-trajectory simulation

| File | Contents |
| :--- | :--- |
| `exponentelyapunov.txt` | Finite-time estimate of trajectory divergence. |
| `pendulo1theta1.txt` | Evolution of $\theta_1$ for the first trajectory. |
| `pendulo2theta1.txt` | Evolution of $\theta_1$ for the perturbed trajectory. |
| `pendulo1theta2.txt` | Evolution of $\theta_2$ for the first trajectory. |
| `pendulo2theta2.txt` | Evolution of $\theta_2$ for the perturbed trajectory. |
