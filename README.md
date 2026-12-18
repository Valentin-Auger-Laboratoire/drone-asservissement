# Drone pitch control: modelling, identification, control

**Try the demo:** https://valentin-auger-laboratoire.github.io/portfolio/demos/drone/

![Preview](apercu.jpg)

## Where it comes from
In a CPGE TSI lab (French preparatory class), I studied a single-axis drone test bench. It is a pivoting arm with a propeller at each end, controlled by two loops: shaft position, then speed. I found it fascinating, so I redid everything from scratch.

This repository is a **simulation written in 2026**. It is not the bench software, and no lab handout is published. The **physical values are assumptions** (orders of magnitude):
- inertia: 0.012 kg·m²;
- arm: 2 × 20 cm;
- maximum thrust: 3 N per propeller;
- motors: 60 ms time constant;
- end stops: ±45°.

## What is modelled
- **Mechanics:** J·θ'' = Lb·(F₂ − F₁) − f·θ' + disturbances, with thrusts in kT·ω² and first-order motors. With a symmetric command (throttle ± d), the torque is **exactly** 4·Lb·kT·throttle·ωmax²·d. Without a controller, the arm behaves like a double integrator.
- **Sensors:**
  - the gyroscope has a slowly drifting bias (random walk) and noise;
  - the accelerometer is noisy because of motor vibrations, and distorted by tangential acceleration.
- **Estimation:** integrated gyroscope, accelerometer alone, complementary filter, and a Kalman filter that estimates the angle and the gyroscope bias.
- **Control:**
  - PID with filtered derivative and anti-windup;
  - **cascade** as on the bench: a P position loop gives a speed set point, limited to ±3 rad/s, to a PI speed loop;
  - **LQR state feedback** with integral action, computed by solving the discrete Riccati equation. It uses the real propeller speed, which the bench measures with an infrared sensor.
- **Frequency analysis:** Bode plot of the open loop, phase and gain margins.
- **Identification:**
  - 60 s test with a pseudo-random binary signal;
  - second-order discrete ARX model, sampled at 50 Hz;
  - least-squares estimation, then **instrumental variables**, because measurement noise biases ordinary least squares on the motor time constant.
- **Disturbances:** wind gust, mass added at the end of the arm, propeller losing 20 % of its thrust.

## Results
- **Cascade with default tuning:** 20° step settled in 0.57 s, 1.4 % overshoot, 67° phase margin, 12.9 dB gain margin.
- **Damaged propeller:** without integral action, the error stays at about 4° (the value predicted by the torque balance). With integral action, it goes to zero.
- **Sensors:** the integrated gyroscope alone drifts by several degrees. With the Kalman filter, the error stays below 1°.
- **Identification with noise:** instrumental variables recover J within 5 % and τ within 20 %. Ordinary least squares underestimate τ by a factor of about 3.

## Files
| File | Purpose |
|---|---|
| `drone.js` | Engine: model, sensors, estimation, controllers, Bode and margins, LQR, identification (testable with Node) |
| `index.html` | French / English interface: animated bench, curves, Bode plot, sensor fusion, identification |
| `tests/test.js` | 43 tests |

```bash
node tests/test.js
```
- The torque is exactly linear, and the free response is exact.
- The Bode magnitude is exact. The margins are **confirmed in simulation**: at 0.8 times the gain margin, the loop stays stable; beyond the margin, it oscillates.
- Gust rejection, effect of integral action, anti-windup.
- Sensor fusion and gyroscope bias estimated by the Kalman filter.
- Riccati equation solved and closed loop stable.
- Correct identification without noise, and with noise thanks to instrumental variables.

## Limitations
- A single axis.
- No ground effect and no airflow between the propellers.
- Idealised first-order motors.
- Assumed physical values.

---

← [Portfolio](https://valentin-auger-laboratoire.github.io/portfolio/#projets)
