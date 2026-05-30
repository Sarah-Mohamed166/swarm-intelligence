<div align="center">

<img src="images/logo.svg" alt="Swarm Intelligence Logo" width="220"/>

<br/>

# Swarm Intelligence — Final Project

### ABC Optimization · Genetic Algorithm · Webots Simulation

![Python](https://img.shields.io/badge/Python-3.10-3776AB?style=flat&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=flat&logo=jupyter&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557C?style=flat)
![Webots](https://img.shields.io/badge/Webots-Simulation-E95420?style=flat)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=flat)
![Domain](https://img.shields.io/badge/Domain-AI%20%26%20Swarm%20Intelligence-8B5CF6?style=flat)

---

**Designed & Built by [Sarah Mohamed](https://github.com/Sarah-Mohamed166)**

*AI Student | Machine Learning Engineer*

</div>

---

## About the Author

| | |
|---|---|
| **Developer** | Sarah Mohamed |
| **GitHub** | [@Sarah-Mohamed166](https://github.com/Sarah-Mohamed166) |
| **Domain** | Artificial Intelligence & Swarm Intelligence |
| **Course** | Swarm Intelligence — Final Project |
| **Algorithms** | Artificial Bee Colony (ABC) + Genetic Algorithm (GA) |

> This project was independently researched, implemented, and documented by **Sarah Mohamed**. Both algorithms — the full ABC optimizer with animated swarm visualization and the real-coded Genetic Algorithm with SBX crossover and polynomial mutation — were coded from scratch in Python, alongside Webots robot controller integration.

---

## 📌 Overview

This project covers two major swarm/evolutionary intelligence algorithms applied to real-world optimization problems:

- **Part 1 — Artificial Bee Colony (ABC):** A swarm of robots (modelled in Webots) collectively navigates a 2D Rastrigin terrain surface to find its global minimum, using the ABC metaheuristic.
- **Part 2 — Genetic Algorithm (GA):** A real-coded GA minimizes the total fabrication cost of a cylindrical pressure vessel subject to mechanical engineering constraints.

---

## 🐝 Part 1 — Artificial Bee Colony (ABC)

### Problem Statement

A swarm of robots must collectively find the **global minimum** of the 2D Rastrigin function — a classic multimodal benchmark with many local minima — using distributed, bio-inspired search.

**Objective function:**

```
f(x) = A·n + Σ [xᵢ² - A·cos(2π·xᵢ)]
A = 10,  search space: [-5.12, 5.12]²
Global minimum = 0 at (0, 0)
```

### How the ABC Algorithm Works

The colony is divided into three specialist bee types:

| Phase | Bee Type | Role |
|-------|----------|------|
| 1 | **Employed bee** | Exploits known food sources via local neighborhood search |
| 2 | **Onlooker bee** | Selects food sources proportional to fitness (probability-based) |
| 3 | **Scout bee** | Abandons exhausted sources and reinitializes randomly |

```
Initialize food sources randomly
↓
Repeat until max_iter:
  ├── Employed phase  → local search around each source
  ├── Onlooker phase → fitness-weighted source selection
  └── Scout phase    → abandon sources exceeding limit, explore new
↓
Return global best position
```

### ABC Parameters

| Parameter | Value | Description |
|-----------|-------|-------------|
| `n_bees` | 30 | Colony size |
| `max_iter` | 200 | Maximum cycles |
| `limit` | 20 | Abandonment threshold (scout trigger) |
| `bounds` | [−5.12, 5.12]² | 2D search space |

### Webots Integration

The ABC optimizer is deployed across a real robot swarm in Webots:

- `abc_supervisor.py` — Supervisor controller; maintains shared ABC state, broadcasts food source positions to all robots via emitter/receiver
- `abc_robot_controller.py` — Per-robot controller; each e-puck robot navigates to its assigned food source position on the terrain

---

## 🧬 Part 2 — Genetic Algorithm (GA)

### Problem Statement

Minimize the **total fabrication cost** of a cylindrical pressure vessel:

```
minimize:  f(x) = 0.6224·x₁·x₃·x₄ + 1.7781·x₂·x₃² + 3.1661·x₁²·x₄ + 19.84·x₁²·x₃
```

Subject to 4 mechanical constraints (wall thickness, head thickness, vessel volume, shell length). This is a classic engineering benchmark from the optimization literature.

### Decision Variables

| Variable | Symbol | Range | Meaning |
|----------|--------|-------|---------|
| Shell thickness | x₁ | [0.0625, 6.1875] | Thickness of cylindrical shell |
| Head thickness | x₂ | [0.0625, 6.1875] | Thickness of spherical head |
| Inner radius | x₃ | [10, 200] | Inner radius of vessel |
| Shell length | x₄ | [10, 200] | Length of cylindrical section |

### GA Implementation

| Feature | Implementation |
|---------|---------------|
| **Selection** | Tournament selection (k=3) |
| **Crossover** | Simulated Binary Crossover (SBX, η=15) |
| **Mutation** | Polynomial mutation (η=20) |
| **Constraint handling** | Large penalty (1e6) for violations |
| **Elitism** | Best individual carried forward each generation |

---

## 📊 Results & Visualizations

| File | Description |
|------|-------------|
| `assets/abc_convergence.png` | ABC fitness convergence on Rastrigin surface |
| `assets/ga_results.png` | GA optimization results — pressure vessel cost |
| `assets/ga_diversity.png` | Population diversity and selection pressure over generations |

---

## 📂 Project Structure

```
swarm-intelligence/
│
├── swarm_intelligence_project.ipynb    # Full implementation notebook
├── README.md                           # Project documentation
│
├── images/
│   └── logo.svg                        # Custom project logo
│
└── assets/
    ├── abc_convergence.png             # ABC convergence curve
    ├── ga_results.png                  # GA optimization results
    └── ga_diversity.png                # Population diversity analysis
```

---

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/Sarah-Mohamed166/swarm-intelligence.git
cd swarm-intelligence
```

### 2. Install dependencies
```bash
pip install numpy matplotlib jupyter
```

### 3. Run the notebook
```bash
jupyter notebook swarm_intelligence_project.ipynb
```

### 4. For Webots simulation
- Install [Webots](https://cyberbotics.com/) R2023b or later
- Copy `abc_supervisor.py` and `abc_robot_controller.py` (from notebook) into a Webots project
- Set up e-puck robots with emitter/receiver nodes

---

## 📈 Summary Comparison

| | Part 1 — ABC | Part 2 — GA |
|---|---|---|
| **Problem** | Global minimum on Rastrigin terrain (robot swarm) | Pressure vessel cost minimization |
| **Algorithm** | Artificial Bee Colony | Real-coded Genetic Algorithm |
| **Type** | Swarm intelligence | Evolutionary computation |
| **Search space** | Continuous 2D, multimodal | Continuous 4D, constrained |
| **Benchmark** | Rastrigin function | Engineering cost function |
| **Simulation** | Webots robot simulator | Pure Python optimization |

---

## 🧩 Key Concepts Demonstrated

| Concept | Implementation |
|---------|---------------|
| Swarm intelligence | Collective bee colony behavior (employed/onlooker/scout phases) |
| Evolutionary computation | Tournament selection, SBX crossover, polynomial mutation |
| Multimodal optimization | Rastrigin landscape with many local minima |
| Constrained optimization | Penalty-based constraint handling in GA |
| Agent-based simulation | Webots robot controller with supervisor communication |
| Population diversity | Tracking and visualizing genetic diversity over generations |

---

## Built With

| Technology | Purpose |
|------------|---------|
| Python 3.10 | Core implementation |
| NumPy | Vectorized numerical operations |
| Matplotlib | Convergence plots, swarm animation, diversity charts |
| Jupyter Notebook | Interactive experimentation and visualization |
| Webots | Robot swarm simulation environment |

---

<div align="center">

*Built with 🐝 by **[Sarah Mohamed](https://github.com/Sarah-Mohamed166)***

*"Collective intelligence emerges from the simplest rules."*

---

⭐ If this project helped you understand swarm intelligence, consider giving it a star!

</div>
