
# Ant Colony Optimization for the Traveling Salesman Problem

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![Artificial Intelligence](https://img.shields.io/badge/Artificial%20Intelligence-Optimization-blue)
![Swarm Intelligence](https://img.shields.io/badge/Swarm-Intelligence-green)

## Project Overview

This project explores the application of Ant Colony Optimization (ACO), a nature-inspired metaheuristic algorithm, to solve the Traveling Salesman Problem (TSP).

The objective is to find a short route that visits every city exactly once and returns to the starting city.

The algorithm is implemented from scratch in Python using a modular, function-based approach, without relying on pre-built optimization algorithms or trained machine learning models.

The project includes comparative experiments, hyperparameter analysis, convergence visualization, and performance evaluation.

## Problem Definition

The Traveling Salesman Problem is a classical combinatorial optimization problem with applications in:

- Logistics and transportation
- Supply chain optimization
- Route planning
- Robotics
- Network optimization
- Operations research

The objective is to minimize the total distance of a complete tour.

$$
L(\pi)=\sum_{i=1}^{n-1}d_{\pi_i,\pi_{i+1}}+d_{\pi_n,\pi_1}
$$

Where:

- n is the number of cities.
- d represents the distance between two cities.
- π represents the visiting order.
- L represents the total tour length.

## Ant Colony Optimization

ACO is inspired by the collective behavior of real ants searching for food.

Artificial ants construct candidate solutions using two main factors:

- Pheromone intensity
- Heuristic information based on distance

The probability of selecting the next unvisited city is determined by:

$$
P_{ij}=\frac{\tau_{ij}^{\alpha}\eta_{ij}^{\beta}}
{\sum_{k\in U_i}\tau_{ik}^{\alpha}\eta_{ik}^{\beta}}
$$

Where:

- τ represents pheromone intensity.
- η represents inverse distance.
- α controls pheromone influence.
- β controls heuristic influence.
- U represents the set of unvisited cities.

After each iteration, pheromone evaporation and reinforcement are applied.

$$
\tau_{ij}\leftarrow(1-\rho)\tau_{ij}
$$

Each ant deposits pheromone on its traversed edges according to:

$$
\Delta\tau_{ij}=\frac{Q}{L}
$$

Shorter tours receive stronger pheromone reinforcement.

## Algorithm Workflow

1. Generate city coordinates.
2. Calculate the Euclidean distance matrix.
3. Initialize pheromone and heuristic matrices.
4. Randomly select a starting city for each ant.
5. Construct tours using probabilistic city selection.
6. Calculate the total length of each tour.
7. Update the best solution found so far.
8. Apply pheromone evaporation and reinforcement.
9. Repeat the process for the specified number of iterations.
10. Return and visualize the best solution.

## Default Hyperparameters

| Parameter | Value | Description |
|---|---:|---|
| Number of cities | 20 | Problem size |
| Number of ants | 12 | Candidate tours per iteration |
| Iterations | 40 | Optimization iterations |
| Alpha | 1 | Pheromone influence |
| Beta | 3 | Heuristic influence |
| Rho | 0.3 | Pheromone evaporation rate |
| Q | 100 | Pheromone reinforcement constant |
| Seed | 7 | Reproducibility |

With these default settings, the algorithm constructs and evaluates 480 candidate tours per execution.

## Repository Structure

| Notebook | Description |
|---|---|
| [Main Project](ACO_TSP_Project.ipynb) | Complete ACO implementation |
| [Experiment 1](ACO_Experiment_1_exact.ipynb) | Comparison with exhaustive search |
| [Experiment 2](ACO_Experiment_2_cities.ipynb) | Effect of the number of cities |
| [Experiment 3](ACO_Experiment_3_ants.ipynb) | Effect of the number of ants |
| [Experiment 4](ACO_Experiment_4_iterations.ipynb) | Effect of iteration count |
| [Experiment 5](ACO_Experiment_5_Q.ipynb) | Pheromone reinforcement analysis |
| [Experiment 6](ACO_Experiment_6_Multistart.ipynb) | Comparison with Multi-start Nearest Neighbor |

## Experimental Analysis

### Experiment 1: Exact Solution Validation

ACO is compared with exhaustive search on small TSP instances containing 4, 6, 8, and 10 cities.

| Cities | Exact Length | Mean ACO Length | Optimal Runs |
|---:|---:|---:|---:|
| 4 | 196.3285 | 196.3285 | 3/3 |
| 6 | 227.1876 | 227.1876 | 3/3 |
| 8 | 240.4857 | 240.4857 | 3/3 |
| 10 | 264.5280 | 264.5280 | 3/3 |

ACO matched the exact optimal tour length in all 12 tested executions.

### Experiment 2: Scalability

The algorithm is evaluated on instances containing 10, 20, 30, and 50 cities.

The objective is to investigate how increasing problem size affects solution quality and computational cost.

### Experiment 3: Number of Ants

The following configurations are evaluated:

- 6 ants
- 12 ants
- 24 ants
- 48 ants

Increasing the number of ants from 6 to 12 improved the average solution quality and consistency in the tested instance.

Further increases did not improve the final solution but increased computational cost.

### Experiment 4: Number of Iterations

The following iteration counts are evaluated:

- 10 iterations
- 20 iterations
- 40 iterations
- 80 iterations
- 160 iterations

The results indicate that 40 iterations provided a practical balance between solution quality and execution time for the tested configuration.

### Experiment 5: Pheromone Reinforcement

The pheromone reinforcement constant Q is evaluated using:

- Q = 1
- Q = 10
- Q = 50
- Q = 100
- Q = 500
- Q = 1000

All tested values achieved the same final tour length in the selected instance.

Execution times showed minor fluctuations without a clear trend. Therefore, the default value of Q = 100 was retained.

### Experiment 6: Multi-start Nearest Neighbor

Three optimization approaches are compared:

- Standard Nearest Neighbor
- Multi-start Nearest Neighbor
- Ant Colony Optimization

Unlike standard Nearest Neighbor, the multi-start approach constructs a tour from every possible starting city and selects the shortest resulting tour.

This experiment investigates the trade-off between solution quality and computational cost.

## Key Results

For the selected 20-city instance:

| Metric | Result |
|---|---:|
| Nearest Neighbor tour length | 403.3091 |
| ACO tour length | 341.5783 |
| Distance reduction | 15.31% |
| Candidate tours per ACO execution | 480 |
| Number of ants | 12 |
| Number of iterations | 40 |

ACO produced a route approximately 15.31% shorter than the standard Nearest Neighbor baseline in this instance.

These results demonstrate the potential of swarm intelligence for combinatorial optimization.


## Visualizations

### 1. Route Comparison

The following figures compare the standard Nearest Neighbor algorithm with Ant Colony Optimization on the selected 20-city TSP instance.

| Nearest Neighbor | Ant Colony Optimization |
|:---:|:---:|
| ![Nearest Neighbor](Nearest_neighbor.png) | ![ACO Route](ACO.png) |
| Tour length: 403.31 | Tour length: 341.58 |

**Distance reduction: 15.31% compared to standard Nearest Neighbor.**

### 2. Convergence Analysis

![Convergence Analysis](convergence.png)

The convergence plot illustrates the optimization process across 40 iterations:

- Best-so-far tour length
- Iteration-best tour length
- Iteration-mean tour length

### 3. Final Pheromone Distribution

![Pheromone Heatmap](pheromone_heatmap.png)

The heatmap represents the final pheromone intensity between cities after 40 iterations of the ACO algorithm.


## Technologies

- Python
- NumPy
- Pandas
- Matplotlib
- Jupyter Notebook
- Git and GitHub

## Installation and Usage

Clone the repository:

```bash
git clone https://github.com/sadafkhalili/ant-colony-optimization-tsp.git
cd ant-colony-optimization-tsp
```

Install the required libraries:

```bash
pip install numpy pandas matplotlib jupyter
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `ACO_TSP_Project.ipynb` and execute the cells in order.

The experimental notebooks can also be executed to reproduce the comparative analyses.

## Reproducibility

Independent experiments use fixed random seeds to support reproducibility.

Performance is evaluated using:

- Best tour length
- Mean tour length
- Standard deviation
- Percentage gap against reference solutions
- Execution time
- Convergence behavior

Execution times may vary depending on hardware and system conditions.

## Limitations

- ACO does not guarantee a globally optimal solution.
- Performance depends on hyperparameter settings.
- Experimental conclusions are specific to the tested instances.
- Larger problem sizes may require additional computational resources.
- The compared algorithms do not necessarily use equal computational budgets.

## Future Improvements

- Automated hyperparameter optimization
- Integration with 2-opt local search
- Adaptive pheromone evaporation
- Parallel ant execution
- Evaluation on standard TSPLIB benchmarks
- Comparison with Genetic Algorithms and Simulated Annealing

## Conclusion

This project demonstrates the practical implementation and experimental evaluation of Ant Colony Optimization for the Traveling Salesman Problem.

It highlights the relationship between solution quality, computational efficiency, stochastic search, and hyperparameter selection.

## Project Topics

Artificial Intelligence · Swarm Intelligence · Metaheuristics · Combinatorial Optimization · Algorithm Design · Python · Data Visualization
