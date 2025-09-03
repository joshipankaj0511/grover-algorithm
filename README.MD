# Grover's Algorithm Implementation (Qiskit)

This project implements **Grover’s Search Algorithm** in Qiskit to demonstrate **quadratic speedup** over classical search.

## 🔹 How It Works
- Search space size = 2^n
- A marked element (e.g., `101`) is chosen
- Grover’s Oracle marks the solution
- The Diffuser amplifies the probability of the marked state
- Measurement collapses the qubits to reveal the solution with high probability

## 🔹 Features
- Implemented for 3-qubit system (search space size = 8)
- Runs on Qiskit Aer simulator
- Shows probability distribution as a histogram

## 🔹 Run the Notebook
Install dependencies:
```bash
pip install -r requirements.txt
