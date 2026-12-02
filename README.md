# Grover's Search Algorithm: A Constraint-Based Operational Search Problem

## Overview

This project is part of my journey into quantum computing and my effort to build a portfolio around quantum.

As I continue exploring the foundations of quantum computing through IBM Quantum Learning resources, I wanted to go beyond understanding the theory and experiment with implementing the algorithms through code.

This project focuses on **Grover's Search Algorithm** and explores how it can be applied to a constraint-based operational search problem. I use a simplified operational scenario to explore how a search problem can be formulated, translated into a Boolean function, and implemented using quantum operations.

## The Problem

Consider an organization facing a customer delivery delay. The operations team needs to identify a combination of interventions that meets the required delivery timeline without exceeding the available budget.

Two possible interventions are considered:

- **Expedite the critical supplier:** Pay for expedited delivery of a required component.
- **Activate overtime:** Authorize an additional overtime shift to accelerate internal processing.

Each intervention is represented by a binary decision variable, resulting in four possible configurations.

The objective is to identify the configuration that satisfies both operational constraints.

For this simplified scenario, the function is defined as:

\[
f(x_1,x_0)=x_1\land\neg x_0
\]

The function marks the configuration in which the supplier is expedited and overtime is not activated.

The operational outcomes are synthetic and are used exclusively for this educational demonstration.

## Project Objectives

The project explores the following:

- Formulating a constraint-based operational problem as a Boolean search problem.
- Establishing a classical brute-force search baseline.
- Encoding binary configurations into quantum states.
- Constructing a quantum phase oracle.
- Implementing a diffusion operator.
- Combining the oracle and diffusion operator into the Grover operator.
- Calculating the optimal number of Grover iterations.
- Simulating quantum states and evaluating measurement outcomes.
- Comparing classical and quantum oracle query complexity.
- Examining the assumptions and practical limitations of Grover's algorithm.

## Technical Implementation

The project is implemented in Python using Qiskit and Jupyter Notebook.

The notebook is organized into seven phases.

### 1. Problem definition and mathematical formulation

Define the operational scenario, decision variables, search space, and validity conditions. Translate the business constraints into a Boolean function and establish the corresponding quantum search problem.

### 2. Classical baseline

Implement a classical brute-force search to evaluate the validity function across the possible configurations. Establish the worst-case classical query complexity as \(O(N)\).

### 3. Quantum encoding and oracle construction

Represent the operational configurations using a two-qubit register, prepare a uniform superposition using Hadamard gates, and construct a phase oracle that marks the target configuration.

### 4. Implementation of the grover operator

Implement the diffusion operator and combine it with the phase oracle to construct the Grover operator. Inspect the quantum state after each operation to understand amplitude amplification.

### 5. Optimal iteration analysis

Calculate the number of possible states, the number of marked solutions, and the optimal number of Grover iterations. Compare theoretical success probabilities across different iteration counts.

### 6. Simulation and experimental validation

Use Qiskit Aer to execute measurement-based simulations. Compare the baseline measurement distribution against the distribution obtained after applying Grover's algorithm.

### 7. Classical versus quantum comparison and conclusions

Compare classical and quantum query complexity, explain the quadratic speedup, examine the assumptions behind the oracle, and discuss limitations and potential applications.

## Key Results

The search space consists of four possible configurations, represented by two qubits:

\[
N=2^2=4
\]

There is one valid configuration:

\[
M=1
\]

The optimal number of Grover iterations is calculated using:

\[
\theta=\sin^{-1}\sqrt{\frac{M}{N}}
\]

\[
t=\left\lfloor\frac{\pi}{4\theta}\right\rfloor=1
\]

The simulation results demonstrate that:

- Before applying Grover's algorithm, all four configurations have an equal probability of 25%.
- The phase oracle marks the target configuration through a phase inversion.
- The diffusion operator amplifies the probability of measuring the target configuration.
- After one Grover iteration, the ideal simulator returns the valid configuration with a theoretical probability of 100%.

The project also illustrates the difference in query complexity between classical unstructured search, \(O(N)\), and Grover's algorithm, \(O(\sqrt{N})\).

## Repository Structure

```text
grover-search-operational-problem/
│
├── 01_grover_search_algorithm.ipynb
├── README.md
├── requirements.txt
├── .gitignore
└── LICENSE
```

## Getting Started

### Prerequisites

- Python 3.10 or later
- VS Code or another Jupyter-compatible environment
- pip

### Installation

Clone the repository:

```bash
git clone https://github.com/berrayananour/grover-search-operational-problem.git
cd grover-search-operational-problem
```

Create and activate a virtual environment (recommended):

```bash
python -m venv .venv
```

On Windows:

```powershell
.venv\Scripts\activate
```

Install the required packages:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook or open the notebook directly in VS Code:

```bash
jupyter notebook
```

Open `01_grover_search_algorithm.ipynb` and execute the cells sequentially.

## Learning Resources

This project builds on concepts covered in the IBM Quantum Learning course:

**Fundamentals of Quantum Algorithms — Grover's Algorithm**

Additional documentation:

- [Qiskit Documentation](https://docs.quantum.ibm.com/)
- [Qiskit Aer Documentation](https://qiskit.github.io/qiskit-aer/)

## Motivation and Next Steps

This project represents one step in my broader effort to develop practical experience with quantum algorithm implementation and explore how they could address problems encountered in industry.

My approach is to build on structured learning through IBM Quantum courses, and reinforce the thoery by implementing the concepts and experimenting with quantum circuits.

Future projects will continue exploring quantum algorithms and their possible relevance to optimization and computational problems.

---

*This is an educational portfolio project. The operational scenario uses synthetic assumptions, and the results are obtained through quantum simulation.*