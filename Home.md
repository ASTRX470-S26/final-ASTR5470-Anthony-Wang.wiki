# GR-NBody: Post-Newtonian Orbital Dynamics

Welcome to the **GR-NBody** documentation. This project is a modular N-body integration codebase designed to simulate orbital dynamics under both pure Newtonian gravity and first-order Post-Newtonian (1PN) general relativistic approximations.

## Table of Contents
1. [Physics Background](#physics-background)
2. [Installation and Execution](#installation-and-execution)
3. [Configuration Guide (Inputs)](#configuration-guide-inputs)
4. [Outputs and Analysis](#outputs-and-analysis)
5. [Running the Test Suite](#running-the-test-suite)

---

## Physics Background

The core physics engine evaluates the pairwise gravitational interactions between $N$ bodies. 

### Newtonian Mode
In standard mode, the acceleration $\mathbf{a}_i$ of the $i$-th body is calculated using classical Newtonian mechanics:

$$\mathbf{a}_i = \sum_{j \neq i} \frac{G m_j}{|\mathbf{r}_{ij}|^3} \mathbf{r}_{ij}$$

where $\mathbf{r}_{ij} = \mathbf{r}_j - \mathbf{r}_i$.

### 1PN General Relativity Mode
To model phenomena such as the precession of Mercury's perihelion, the engine can be toggled to the **1PN** mode. For a test particle orbiting a massive central body of mass $M$, the 1PN corrected acceleration is implemented as:

$$\mathbf{a} = -\frac{GM}{r^3}\mathbf{r} + \frac{GM}{c^2 r^3} \left[ \left( \frac{4GM}{r} - v^2 \right)\mathbf{r} + 4(\mathbf{r} \cdot \mathbf{v})\mathbf{v} \right]$$

where $c$ is the speed of light.

---

## Installation and Execution

### Prerequisites
Ensure you have Python 3.8+ installed. Install the required dependencies:
```bash
pip install -r requirements.txt
```

### Running a Simulation
To run a simulation, pass a JSON configuration file to the main script:
```bash
python main.py configs/config.json
```

---

## Configuration Guide (Inputs)

The simulation is entirely controlled via a `.json` configuration file. This allows users to test different initial conditions without modifying the source code.

### Global Parameters
* **`dt`** *(float)*: The integration time step. Smaller values increase accuracy but require more computation time.
* **`t_max`** *(float)*: The total duration of the simulation.
* **`method`** *(string)*: The numerical integration scheme. 
  * `"rk4"`: 4th-Order Runge-Kutta (Recommended for 1PN and highly eccentric orbits).
  * `"leapfrog"`: Symplectic Leapfrog (Recommended for long-term Newtonian stability).
* **`physics_mode`** *(string)*: The active physics engine (`"newtonian"` or `"1pn"`).
* **`G`** *(float)*: Gravitational constant (can be scaled for specific unit systems).
* **`c`** *(float)*: Speed of light (used only if `physics_mode` is `"1pn"`).

### Particle Array
The `particles` key accepts a list of objects, each defining a body in the system:
* **`name`** *(string)*: Identifier for the body (used in plot legends).
* **`mass`** *(float)*: Mass of the body.
* **`position`** *(array)*: Initial 3D position vector `[x, y, z]`.
* **`velocity`** *(array)*: Initial 3D velocity vector `[vx, vy, vz]`.

**Example:**
```json
"particles": [
    {
        "name": "Star",
        "mass": 1000.0,
        "position": [0.0, 0.0, 0.0],
        "velocity": [0.0, 0.0, 0.0]
    }
]
```
*Note: For the 1PN mode, the engine assumes the body at index 0 is the dominant central mass.*

---

## Outputs and Analysis

Upon completion, the code generates several outputs in your working directory to analyze the system's behavior.

1. **`trajectory_data.csv`**: A raw data file containing the flattened time-series state vectors (positions and velocities) for all bodies at every time step.
2. **`trajectories.png`**: A 2D top-down plot of the orbital paths. The starting position of each body is marked with an 'x'.
3. **`energy_error.png`**: A logarithmic plot showing the fractional energy error over time ($|\Delta E / E_0|$). This is a crucial diagnostic tool to ensure your chosen `dt` and `method` are maintaining numerical stability.

---

## Running the Test Suite

The project includes an automated test suite to verify physical accuracy and algorithmic stability. The tests evaluate:
1. **Conservation Laws:** Verifies that the Leapfrog integrator conserves energy in a Newtonian system.
2. **Kepler's Third Law:** Verifies that $a^3 / P^2$ remains constant across multiple independent planetary orbits.
3. **Relativistic Precession:** Verifies that the 1PN mode induces orbital precession compared to a pure Newtonian baseline.

To execute the tests, run:
```bash
python tests.py
```