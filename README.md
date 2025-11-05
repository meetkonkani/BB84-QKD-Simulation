# 🛡️ BB84 Quantum Key Distribution (QKD) Simulator

## Project Title
**Implementation and Security Analysis of the BB84 Quantum Key Distribution Protocol**

---

## 🚀 Overview

This project presents a practical **simulation of the BB84 Quantum Key Distribution (QKD) protocol** using the Qiskit quantum computing framework. As a capstone project, it validates quantum mechanics as a foundation for secure, future-proof encryption against threats posed by quantum computers running algorithms like Shor's.

The simulation includes:
* Secure key generation between two parties, **Alice** and **Bob**.
* Modeling of an **"intercept-resend" attack** by an eavesdropper, **Eve**.
* Validation of the core security principle: **Eavesdropping is detectable** via a significant rise in the Quantum Bit Error Rate (QBER).

---

## 📈 Key Results

The simulation successfully demonstrates the protocol's security in two key scenarios:

| Parameter | Secure Scenario (No Eve) | Compromised Scenario (With Eve) | Theoretical Expectation |
| :--- | :--- | :--- | :--- |
| Initial Key Length | 1,024 bits | 1,024 bits | N/A |
| Sifted Key Length | $\approx 518$ bits | $\approx 506$ bits | $\approx 50\%$ |
| Calculated QBER | $\approx 1.9\%$ | $\approx 25.1\%$ | $\mathbf{0\% \text{ vs } 25\%}$ |
| Conclusion | Key accepted and secured. | **Eavesdropper detected!** |

The measured **25.1% QBER** in the compromised scenario aligns perfectly with the theoretical prediction that Eve's random basis guesses will introduce an average 25% error rate.

---

## ⚙️ Methodology and Implementation

### Core Principles
The security relies on three foundational quantum mechanics principles:
1.  **No-Cloning Theorem:** Prevents Eve from creating a copy of the unknown quantum state.
2.  **Wavefunction Collapse:** Measurement (by Eve) irreversibly disturbs the quantum system.
3.  **Heisenberg Uncertainty:** Alice and Bob detect Eve's disturbance when they compare a subset of their keys.

### Tools and Setup
The project is built on the Python ecosystem and utilized the following tools:

| Category | Tool/Framework | Purpose |
| :--- | :--- | :--- |
| **Quantum Framework** | `Qiskit` | Building and simulating quantum circuits. |
| **Simulator Backend** | `Qiskit AerSimulator` | Running fast, high-shot simulations. |
| **Data Processing** | `NumPy`, `Pandas` | Generating random bits/bases and performing sifting/analysis. |
| **Reporting** | `Matplotlib` | Generating the final PDF report and visualizations. |

### Running the Project
The simulation requires the following Python libraries:

```bash
pip install qiskit qiskit-aer numpy matplotlib pandas scipy
