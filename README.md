# FrozenLake Reinforcement Learning

This repository implements and compares two classic reinforcement learning approaches on the FrozenLake environment using Gymnasium: Q-learning (model-free) and Value Iteration (model-based). A visualization utility is included to inspect the learned policies on the grid.

The project is designed as a compact, readable reference implementation focusing on algorithmic clarity rather than performance tuning.

## Overview

FrozenLake is a small discrete Markov Decision Process where an agent must navigate from a start state to a goal while avoiding holes. Transitions can be stochastic, making it a useful environment for studying convergence behavior and policy quality in reinforcement learning.

This project provides two complementary perspectives:

- Learning directly from interaction using Q-learning
- Computing optimal values with full environment knowledge using Value Iteration

Both approaches are applied to the same environment for comparison.

## Implemented Methods

Q-learning is a model-free reinforcement learning algorithm that estimates state–action values through repeated interaction with the environment. An epsilon-greedy strategy is used to balance exploration and exploitation, with epsilon decaying over time.

Value Iteration is a model-based dynamic programming method that assumes access to the environment’s transition probabilities. It repeatedly applies the Bellman optimality update until convergence and derives an optimal policy from the resulting value function.

A visualization script renders learned policies as directional arrows on the FrozenLake grid, highlighting the agent’s preferred action in each state.

## Repository Structure

The repository contains the following core files:

- q_learning.py  
  Trains an agent using Q-learning and saves the learned Q-table.

- value_iteration.py  
  Computes the optimal value function using Value Iteration and saves the value table.

- visualize.py  
  Loads saved results and visualizes the learned policies.

During execution, serialized result files are generated automatically and can be regenerated at any time.

## How to Run

Train the Q-learning agent:

    python q_learning.py

Run Value Iteration:

    python value_iteration.py

Visualize learned policies:

    python visualize.py

## Dependencies

This project requires Python 3 and the following libraries:

- gymnasium
- numpy
- matplotlib

They can be installed with:

    pip install gymnasium numpy matplotlib

## Generated Files and Version Control

The following files are generated during training and are not intended to be committed:

- Q_TABLE_QLearning.pkl
- V_TABLE_ValueIteration.pkl

Local virtual environments, cache directories, and serialized result files should be excluded using a .gitignore file. All generated artifacts can be reproduced by rerunning the scripts.

## Notes

This repository is intended for learning, experimentation, and demonstration purposes. All algorithms are implemented explicitly for readability and correctness.

## License

MIT License
