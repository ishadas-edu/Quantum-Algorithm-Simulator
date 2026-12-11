
# Quantum Algorithm Simulation Tool

An interactive GUI-based quantum computing simulation tool developed using Python, Qiskit, and Tkinter for implementing, visualizing, and analyzing fundamental quantum algorithms.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Qiskit](https://img.shields.io/badge/Qiskit-6929C4?style=flat-square&logo=qiskit&logoColor=white)
![Tkinter](https://img.shields.io/badge/GUI-Tkinter-green?style=flat-square)
![Matplotlib](https://img.shields.io/badge/Visualization-Matplotlib-orange?style=flat-square)

---

## Project Overview

The Quantum Algorithm Simulation Tool is an interactive desktop application designed to demonstrate the practical implementation of fundamental quantum computing algorithms.

The application allows users to configure input parameters, generate quantum circuits, execute simulations using Qiskit Aer, and visualize measurement outcomes through circuit diagrams and histograms.

The project bridges the gap between theoretical quantum computing concepts and practical implementation through an accessible graphical user interface.

## Objectives

- Implement and simulate fundamental quantum computing algorithms.
- Provide an interactive platform for quantum circuit visualization.
- Demonstrate quantum superposition, interference, and amplitude amplification.
- Explore theoretical differences between classical and quantum algorithms.
- Simplify quantum computing concepts through practical experimentation.

## Key Features

- Interactive graphical user interface using Tkinter.
- Dynamic quantum circuit generation.
- Configurable number of qubits and simulation shots.
- Algorithm-specific input parameters.
- Constant and balanced oracle selection.
- Custom target states and hidden binary strings.
- Quantum circuit visualization.
- Measurement probability histograms.
- Algorithm-specific result interpretation.
- Input validation and exception handling.

## Algorithms Implemented

### 1. Deutsch–Jozsa Algorithm

The Deutsch–Jozsa algorithm determines whether a given Boolean function is constant or balanced using a single quantum oracle query.

**Working Principle:**

1. Initialize the input and ancillary qubits.
2. Apply Hadamard gates to create superposition.
3. Execute the selected quantum oracle.
4. Apply Hadamard gates to the input register.
5. Measure the quantum circuit.
6. Interpret the measurement results.

**Expected Outcome:**

- All-zero measurement indicates a constant function.
- Non-zero measurement indicates a balanced function.

### 2. Grover's Search Algorithm

Grover's algorithm searches for a marked element within an unstructured search space using amplitude amplification.

**Working Principle:**

1. Initialize the quantum register.
2. Apply Hadamard gates to create uniform superposition.
3. Apply the oracle to mark the target state.
4. Apply the diffusion operator.
5. Repeat the required Grover iterations.
6. Measure the quantum register.

The algorithm provides a theoretical quadratic improvement in query complexity over classical unstructured search.

### 3. Bernstein–Vazirani Algorithm

The Bernstein–Vazirani algorithm identifies a hidden binary string using a single quantum oracle query.

**Working Principle:**

1. Initialize input and ancillary qubits.
2. Apply Hadamard gates.
3. Encode the hidden binary string using controlled-NOT gates.
4. Apply Hadamard gates to the input register.
5. Measure the resulting quantum state.

The algorithm demonstrates a theoretical quantum query advantage over classical approaches.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Qiskit | Quantum circuit construction |
| Qiskit Aer | Quantum circuit simulation |
| Tkinter | Graphical user interface |
| Matplotlib | Circuit and histogram visualization |
| QASM Simulator | Shot-based quantum measurements |

## System Architecture

```mermaid
flowchart TD
    A[User Interface] --> B[Algorithm Selection]
    B --> C[Input Configuration]
    C --> D[Quantum Circuit Generation]
    D --> E[Qiskit Aer Simulator]
    E --> F[Measurement Results]
    D --> G[Circuit Visualization]
    F --> H[Histogram Visualization]
    F --> I[Result Interpretation]
```

## Application Workflow

1. Launch the application.
2. Select the desired quantum algorithm.
3. Configure the number of qubits and simulation shots.
4. Provide algorithm-specific input parameters.
5. Generate the quantum circuit.
6. Execute the simulation using Qiskit Aer.
7. Visualize the circuit and measurement histogram.
8. Analyze the simulation results.

## Quantum Computing Concepts

| Concept | Description |
|---|---|
| Qubits | Fundamental units of quantum information |
| Superposition | Representation of multiple quantum basis states |
| Quantum Interference | Reinforcement or cancellation of probability amplitudes |
| Quantum Oracle | Encodes problem-specific information |
| Amplitude Amplification | Increases the probability of measuring a target state |
| Quantum Gates | Operations that transform quantum states |
| Quantum Measurement | Extracts classical information from quantum states |

## Classical vs Quantum Query Complexity

| Algorithm | Classical Complexity | Quantum Complexity |
|---|---|---|
| Deutsch–Jozsa | O(2ⁿ), deterministic worst case | O(1) |
| Grover's Search | O(N) | O(√N) |
| Bernstein–Vazirani | O(n) | O(1) |

These complexities represent theoretical oracle-query requirements rather than measured execution times on a classical simulator.

## Project Structure

```text
Quantum-Simulator/
│
├── main.py
├── requirements.txt
├── README.md
├── .gitignore
│
└── screenshots/
    ├── grover_gui.png
    ├── grover_circuit.png
    ├── grover_histogram.png
    └── grover_result.png
```

## Installation and Setup

### Prerequisites

- Python
- pip package manager
- Tkinter support

### Clone the Repository

```bash
git clone https://github.com/ishadas-edu/Quantum-Simulator.git
```

### Navigate to the Project Directory

```bash
cd Quantum-Simulator
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

If additional circuit visualization support is required:

```bash
pip install pylatexenc
```

### Run the Application

```bash
python main.py
```

## Application Screenshots

### Graphical User Interface

![Graphical User Interface](screenshots/grover_gui.png)

### Quantum Circuit Visualization

![Quantum Circuit](screenshots/grover_circuit.png)

### Measurement Histogram

![Measurement Histogram](screenshots/grover_histogram.png)

### Simulation Results

![Simulation Results](screenshots/grover_result.png)

## Potential Applications

- Quantum computing education and research.
- Academic demonstrations.
- Quantum algorithm experimentation.
- Quantum circuit design and visualization.
- Exploration of theoretical quantum computational advantages.

## Limitations

- Simulations are performed on classical computing hardware.
- Scalability depends on available computational resources.
- Limited to three fundamental quantum algorithms.
- Real quantum hardware integration is not currently supported.
- Quantum noise and decoherence are not explicitly modeled.
- Result explanations are predefined.
- Bernstein–Vazirani bit ordering requires further validation.

## Future Scope

- Integration with IBM Quantum hardware.
- Implementation of Shor's Algorithm.
- Integration of Quantum Fourier Transform.
- Quantum noise modeling and error analysis.
- Interactive quantum circuit builder.
- Performance benchmarking.
- Enhanced graphical user interface.
- Web-based quantum simulation platform.

## References

- [IBM Quantum Learning](https://learning.quantum.ibm.com/)
- [Qiskit Documentation](https://docs.quantum.ibm.com/)
- [Qiskit Aer Documentation](https://qiskit.github.io/qiskit-aer/)
- [Python Documentation](https://docs.python.org/3/)
- [Matplotlib Documentation](https://matplotlib.org/stable/)

## Contributors

Developed as an academic project focusing on quantum computing, algorithm simulation, and graphical visualization.

Add the names and respective contributions of the original project members.

## Acknowledgements

This project was developed to explore the practical implementation of quantum computing algorithms and demonstrate their theoretical computational advantages through classical simulation.
