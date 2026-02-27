# Assignment 1: Quantum Computing

**Author:** Jayraj Choudhury  
**Program:** PGP in AI & Data Science, Jio Institute  
**Quarter:** 5 - Quantum Computing  

---

## About

This repository contains my solutions for **Assignment 1** of the Quantum Computing course. The two notebooks implement core quantum communication protocols — **Quantum Teleportation** and **Superdense Coding** — using the **Qiskit** framework and simulated on the **Aer** backend.

---

## File Listing

| File | Description |
|------|-------------|
| `Jayraj_Choudhury_Assignment_1_Problem_1_Part_A.ipynb` | Problem 1: Teleportation protocol implementation |
| `Jayraj_Choudhury_Assignment_1_Problem_2_Part_A.ipynb` | Problem 2: Superdense coding implementation |
| `README.md` | This file |

---

## Problem 1: Teleportation Protocol (Part A)

### Objective
Demonstrate that an unknown quantum state can be reliably transferred from Alice to Bob through the quantum teleportation protocol, leveraging shared entanglement and unitary gate operations.

### Implementation Details

The protocol is executed in five stages:

1. **Preparing the Input Qubit** — Qubit 0 is placed in an arbitrary state |ψ⟩ using Ry(θ) and Rz(φ) rotations with θ = 1.8, φ = 0.9 (within the required range of 0.5–2.5).
2. **Establishing the Bell Channel** — Qubits 1 and 2 are entangled into a Bell state through Hadamard + CNOT. Alice retains qubit 1; Bob holds qubit 2.
3. **Joint Bell-Basis Measurement** — A CNOT (qubit 0 → qubit 1) followed by Hadamard (qubit 0) projects Alice's pair into the Bell basis.
4. **Bob's State Correction** — Controlled-X (conditioned on qubit 1) and controlled-Z (conditioned on qubit 0) gates are applied to qubit 2, replacing classical communication with coherent operations.
5. **Verification via Inverse Preparation** — The adjoint of the state preparation (Rz(−φ) then Ry(−θ)) is applied to Bob's qubit and it is measured.

### Result
Over 4096 simulation shots, the output is **`{'0': 4096}`** — every measurement returns |0⟩. This confirms that the quantum state was **teleported with perfect fidelity**.

---

## Problem 2: Superdense Coding (Part A)

### Objective
Show that two bits of classical information can be encoded into and decoded from a single qubit, given that the communicating parties share an entangled pair in advance.

### Implementation Details

The protocol proceeds as follows:

1. **Creating the Shared Entangled State** — A Bell state |Φ+⟩ is prepared across qubit 0 (Alice) and qubit 1 (Bob) using H + CNOT.
2. **Selecting the Message** — The two-bit message **'10'** is chosen for transmission.
3. **Encoding Step** — For message '10', the encoding table prescribes applying the Z gate (phase-flip) on Alice's qubit.
4. **Decoding by Bob** — Bob applies CNOT and Hadamard to reverse the entanglement and map the encoded state to a computational basis state.
5. **Measurement** — Both qubits are measured to recover the two classical bits.

### Result
With 2048 shots, the simulator yields **`{'10': 2048}`** — the intended message is **recovered without error** on every trial.

---

## Dependencies

| Package | Purpose |
|---------|---------|
| **Python 3.12.0** | Runtime environment |
| **Qiskit** | Building and manipulating quantum circuits |
| **Qiskit Aer** | Local quantum circuit simulation |
| **Matplotlib** | Rendering circuit diagrams and result histograms |

---

## Execution Instructions

1. **Set up the environment:**
   ```bash
   pip install qiskit qiskit-aer matplotlib
   ```

2. **Open Jupyter:**
   ```bash
   jupyter notebook
   ```

3. Navigate to the desired notebook and run all cells from top to bottom.

---

## Glossary

| Concept | Description |
|---------|-------------|
| **Quantum Teleportation** | Protocol for transmitting quantum information using entanglement and two classical bits |
| **Superdense Coding** | Protocol for encoding two classical bits into one qubit via shared entanglement |
| **Bell / EPR State** | Two-qubit maximally entangled state, the key resource for both protocols |
| **Hadamard Gate (H)** | Single-qubit gate producing equal superposition: \|0⟩ → (\|0⟩+\|1⟩)/√2 |
| **CNOT (CX)** | Two-qubit gate that flips the target qubit conditioned on the control being \|1⟩ |
| **Ry / Rz Rotation Gates** | Parameterized gates rotating a qubit state about the Y or Z axis by a specified angle |

---

## License

Academic submission for **Jio Institute** coursework.
