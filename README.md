# Exploring Quantum Entanglement Through Bell States

**Project Level:** Beginner  
**Student:** Aaruni Shukla  
**Institution:** AU QUASAR  
**Semester:** First Semester

## Project Overview

This project explores quantum entanglement by preparing and simulating the four Bell states using Python and Qiskit.

The implementation demonstrates how quantum gates can create entangled two-qubit states and examines the measurement correlations obtained through simulation.

## Bell States Implemented

- **Φ⁺:** (|00⟩ + |11⟩) / √2
- **Φ⁻:** (|00⟩ − |11⟩) / √2
- **Ψ⁺:** (|01⟩ + |10⟩) / √2
- **Ψ⁻:** (|01⟩ − |10⟩) / √2

## Tools and Technologies

- Python
- Qiskit
- Qiskit Aer
- Matplotlib
- Google Colab

## Methodology

The Bell states are constructed using quantum gates, including the Hadamard (H), Controlled-NOT (CX), Pauli-X (X), and Pauli-Z (Z) gates.

Each circuit is simulated with 2,048 measurement shots. The resulting measurement counts are visualised using histograms.

## Results

The simulations demonstrate the expected correlations:

- Φ⁺ and Φ⁻ produce correlated measurement outcomes (00 and 11).
- Ψ⁺ and Ψ⁻ produce anti-correlated measurement outcomes (01 and 10).

The simulation results are included in the executed Jupyter notebook and presentation.

**Limitation:** Measurement in the computational basis demonstrates the correlations but does not distinguish the relative phases of the Bell states. Additional measurement bases would be needed to investigate those phase differences.

## Project Files

- `Bell_States_Quantum_Entanglement_Project.ipynb` — Executed Jupyter notebook containing the implementation, simulations, and outputs.
- `Bell_States_Quantum_Entanglement_Presentation_REVIEWED.pptx` — Project presentation.

## Acknowledgement

This project was developed as part of the Quantum Computing Virtual Internship. The project was based on Beginner Project 5, *Multi-Qubit Gates & Entangled States*, from the internship handbook.

AI tools were used for learning support, code drafting, and presentation editing. The notebook was executed in Google Colab, and the simulation outputs were reviewed as part of the project work.
