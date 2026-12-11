# Course Project 5 Smart-Elevator-Optimization

## Project Overview

This project focuses on improving and evaluating smart elevator allocation algorithms through academic research, reproducible implementation, simulation, and comparative experiments.

The project builds upon **Assignment 3 – Smart Elevator System**, which provides the initial elevator simulation environment and allocation algorithms.

The main research goal is to identify an existing academic approach to elevator group control or elevator allocation, reproduce its methodology using an available implementation, and investigate whether it can be improved or adapted to different traffic conditions.

The project will compare the reproduced approach against the existing algorithms and newly developed optimization methods under identical simulation conditions.

## Research Objectives

1. Identify an academic paper addressing elevator allocation, elevator group control, or a closely related optimization problem.
2. Select a paper with an available implementation or reproducible source code.
3. Study the paper's algorithm, assumptions, objectives, and experimental methodology.
4. Reproduce the selected approach as faithfully as possible.
5. Integrate the reproduced method into a common simulation and evaluation environment.
6. Compare it fairly against the existing elevator allocation algorithms.
7. Develop and evaluate improvements for different traffic scenarios.
8. Analyze the results and identify the strengths, limitations, and possible future applications of the proposed approach.

## Initial System Concept

The simulation environment will represent one or more buildings containing multiple elevators.

For fair algorithm comparison, the compared systems will receive equivalent configurations and workloads:

- Identical building layouts and served floors.
- Identical elevator specifications and initial conditions.
- Identical passenger request workloads.
- Reproducible random seeds and passenger profiles.
- Consistent physical and operational constraints.

The system is intended to support experiments with two or three equivalent building instances, allowing different allocation algorithms to operate independently under the same conditions.

Passenger requests will be generated using configurable traffic patterns and realistic scenarios.

## Algorithms and Comparison

The initial comparison will include:

- **Nearest Elevator:** A baseline approach based primarily on elevator proximity.
- **Smart Elevator:** The existing heuristic allocation algorithm developed in Assignment 3.
- **Reproduced Research Algorithm:** An algorithm based on the selected academic paper.
- **Proposed Improved Algorithm:** A new or adapted optimization method developed during this project.

The final algorithm selection and comparison scope will depend on the selected paper and the results of the reproduction phase.

## Research and Evaluation Scenarios

The simulation will support configurable traffic scenarios, potentially including:

- Morning up-peak traffic.
- Evening down-peak traffic.
- Inter-floor traffic.
- Mixed traffic.
- Uneven demand across floors.
- Sudden traffic bursts.
- Different passenger arrival rates.
- Different building sizes and elevator configurations.

The optimization methods will be evaluated under multiple scenarios rather than relying on a single workload.

## Evaluation Metrics

The experiments are expected to evaluate:

- Total passenger waiting time.
- Average passenger waiting time.
- Maximum and percentile waiting times.
- Average journey time.
- Total journey time.
- Number of elevator stops.
- Elevator utilization and workload distribution.
- Algorithm execution time and computational requirements.

All algorithms will be evaluated using consistent metric definitions and equivalent workloads.

## Project Milestones

### Milestone 1 – Research and Paper Selection
- Review academic literature on elevator group control and allocation.
- Identify relevant open-source projects, simulators, and implementations.
- Select an academic paper with reproducible code.
- Document the paper's objectives, assumptions, and methodology.

### Milestone 2 – Reproduction of Existing Research
- Study the selected implementation and its dependencies.
- Reproduce the original method and, where possible, its reported experiments.
- Document any differences between the original environment and this project.
- Verify that the reproduced implementation behaves consistently.

### Milestone 3 – Simulation Integration
- Establish a common interface for comparing allocation algorithms.
- Integrate the reproduced algorithm into the simulation environment.
- Ensure equivalent building configurations and passenger workloads.
- Preserve reproducibility through controlled random seeds and configuration files.

### Milestone 4 – Scenario-Based Experiments
- Define representative passenger traffic scenarios.
- Run the baseline, existing, and reproduced algorithms.
- Collect performance metrics and simulation results.
- Analyze algorithm behavior under different traffic conditions.

### Milestone 5 – Algorithm Improvement
- Identify limitations and opportunities for improvement.
- Develop an optimized or adapted allocation algorithm.
- Evaluate the proposed method across the selected scenarios.
- Compare its performance against the reproduced research method and existing baselines.

### Milestone 6 – Results and Documentation
- Present experimental results using tables and visualizations.
- Discuss performance improvements, trade-offs, and limitations.
- Document reproducibility instructions and configuration requirements.
- Prepare the final research report.

## Planned Research Paper Structure

1. **Abstract**
2. **Introduction and Problem Definition**
   - Elevator allocation problem.
   - System concept and motivation.
   - Problem illustration.
3. **Literature Review**
   - Academic research and theoretical methods.
   - Existing open-source platforms and simulators.
   - Elevator hardware and control architecture.
4. **System Model and Problem Decomposition**
   - Building, elevator, and passenger models.
   - Constraints and optimization objectives.
   - Naive allocation baseline.
5. **Proposed Algorithm**
   - Algorithm design.
   - Optimization strategy.
   - Adaptation to different traffic scenarios.
6. **Experimental Results**
   - Experimental setup.
   - Comparison against existing and reproduced methods.
   - Performance analysis.
7. **Conclusions and Future Work**
   - Main findings.
   - Potential applications.
   - Hardware deployment considerations.
   - Future improvements.

## Technology and Implementation

The initial implementation is based on the Python elevator simulation developed in Assignment 3.

The project will prioritize:
- Modular and maintainable software architecture.
- Reproducible experiments.
- Configurable simulation parameters.
- Automated testing.
- Clear separation between simulation, allocation algorithms, and evaluation.
- Compatibility with future hardware-oriented implementations where practical.

Potential hardware deployment, including ESP32-based allocation, will be considered as an extension of the research and system architecture.

## Current Project Status

<ins>Planning and research preparation</ins>

- [x] Define the research direction.
- [x] Identify Assignment 3 as the project baseline.
- [ ] Select the academic paper.
- [ ] Reproduce the selected research implementation.
- [ ] Integrate the reproduced algorithm.
- [ ] Define and execute comparative experiments.
- [ ] Develop the improved algorithm.
- [ ] Analyze and document results.

**Note:** The academic paper, reproduced implementation, and experimental results have not yet been finalized. This repository will be updated as the project progresses.
