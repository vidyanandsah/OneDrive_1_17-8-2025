Project Title: The Asteroid Threat: A Race Against Time

Overview:
This project simulates and optimizes the launch of a rocket from Earth to intercept a dynamically moving asteroid in space. The system considers Earth’s gravitational pull, time-varying rocket mass due to fuel burn, and constant-magnitude thrust with optimized direction over time. The objective is to minimize the time of flight while ensuring successful interception and avoiding re-entry into Earth.

Key Features:
- 2D simulation of orbital mechanics with Earth gravity
- Dynamically moving asteroid with initial velocity and gravity influence
- Variable mass rocket model (fuel burn)
- Constant thrust magnitude, time-varying thrust direction
- RK4 numerical integration for motion simulation
- Nonlinear constrained optimization (`scipy.optimize.minimize`)
- Visualizations for rocket, asteroid, Earth, and final positions

Simulation Parameters:
**Earth**
- Radius: 6.371e6 m
- Mass: 5.972e24 kg

**Rocket**
- Initial Mass: 10,000 kg
- Thrust: 30,000,000 N
- Fuel Burn Rate: 50 kg/s
- Launch Latitude: 45°

**Asteroid**
- Initial Position: (-RE - 1e6, RE + 5e6) m
- Initial Velocity: (500, -300) m/s or other values depending on the test case
- Affected only by Earth’s gravity

Optimization Details:
- Objective: Minimize final time-of-flight (`tf`)
- Variables: Discretized thrust direction profile `θ(t)`, and `tf`
- Constraints:
  - Rocket altitude ≥ Earth's radius at all times
  - Final rocket position within ±1 km of asteroid’s final position
- Solver: `trust-constr` method in `scipy.optimize.minimize`
- Bounds:
  - `θ(t) ∈ [0, 2π]`
  - `tf ∈ [100 s, 5000 s]`

Code Structure:
- `simulate()`: Rocket trajectory with thrust and mass loss
- `simulate_asteroid()`: Asteroid trajectory under gravity
- `rocket_dynamics()`: Equations of motion with time-varying mass
- `objective()`: Time-of-flight minimization function
- `altitude_constraint()`: Ensures rocket stays above Earth
- `final_position_constraint()`: Ensures proximity to asteroid

Output:
- Optimal thrust angle profile and time of flight
- 2D plots showing:
  - Earth (blue circle)
  - Rocket trajectory (black line)
  - Asteroid trajectory (dashed red line)
  - Launch and interception points
- Verbose optimization log

Requirements:
- Python 3.x
- Libraries:
  - `numpy`
  - `scipy`
  - `matplotlib`

Run Instructions:
1. Install required libraries:
   ```
   pip install numpy scipy matplotlib
   ```
2. Run the script:
   ```
   python main.py
   ```

Notes:
- The model assumes a 2D plane and no atmospheric drag.
- Mass is capped at 1000 kg to avoid division by near-zero values.
- You can adjust thrust, fuel rate, discretization steps (`N`), or target position for experimentation.
- Visualization and animation features can be extended using `matplotlib.animation`.
