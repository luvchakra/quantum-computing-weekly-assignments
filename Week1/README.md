# Week 1 Assignment: Quantum Computing Fundamentals and Programming

**Course:** Quantum Computing with Qiskit: From Fundamentals to Quantum Algorithms
**Sessions covered:** Session 1 (Introduction to Quantum Computing) and Session 2 (Introduction to Qiskit and PennyLane)
**Participant:** Kunal (GitHub: [`luvchakra`](https://github.com/luvchakra))
**Difficulty:** Beginner | **Language:** Python

## Contents

| File | What it is |
|---|---|
| [`Week1_Assignment.ipynb`](Week1_Assignment.ipynb) | Completed notebook for Tasks 1 to 7 and the optional challenge, executed with all outputs |
| [`Week1_Coding_Solutions.ipynb`](Week1_Coding_Solutions.ipynb) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/luvchakra/quantum-computing-weekly-assignments/blob/main/Week1/Week1_Coding_Solutions.ipynb) | Coding tasks only (Tasks 2 to 7 and the challenge), with background notes before each task; install cell runs automatically in Colab |
| [`Week1_Written_Answers.docx`](Week1_Written_Answers.docx) | All non-coding answers (theory, hand calculations, explanations); upload to Google Drive to open as a Google Doc |
| [`figures/`](figures) | Plots, circuit diagrams and Bloch spheres saved by the notebook (used below as screenshots) |
| [`requirements.txt`](requirements.txt) | Python packages needed to run the notebook |

## Objectives

* Differentiate between classical bits and qubits, and use Dirac notation.
* Calculate measurement probabilities from probability amplitudes.
* Interpret single-qubit states on the Bloch sphere.
* Build and run circuits in Qiskit (statevector and Qiskit Aer shots).
* Build QNodes in PennyLane, construct a Bell state and compare the two frameworks.

## Tasks completed

| Task | Topic | Status |
|---|---|---|
| 1 | Theory questions | ✅ |
| 2 | Quantum state analysis with NumPy (+3 extra states) | ✅ |
| 3 | Bloch sphere (coordinates table, 7 states drawn, phase sweep) | ✅ |
| 4 | Qiskit circuits: H, X/Y/Z/H gates, Aer with 1,000 and 10,000 shots | ✅ |
| 5 | PennyLane device, QNodes, `qml.state()`, `qml.probs()`, `qml.draw()` | ✅ |
| 6 | Bell state with and without CNOT, entanglement test | ✅ |
| 7 | Qiskit vs PennyLane comparison | ✅ |
| Optional | Custom quantum circuit explorer (single and sequential gates) | ✅ |

## Tools and libraries

Python 3, NumPy, Matplotlib, Qiskit 2.x, Qiskit Aer, PennyLane (`default.qubit`). The notebook was executed with Qiskit 2.6.3, Qiskit Aer 0.18.4 and PennyLane 0.45.1.

## How to run

**Google Colab:** open the notebook in Colab (File → Open notebook → GitHub, paste this repository's URL), uncomment the `!pip install` line in the first code cell, then *Runtime → Run all*.

**Locally:**

```bash
cd Week1
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook Week1_Assignment.ipynb
```

Running the notebook also regenerates every image in `figures/`.

---

## Task 1: Theory answers

**1. Classical vs quantum computing.** A classical computer stores bits that are always 0 or 1 and changes them with deterministic logic gates. A quantum computer stores qubits whose state is a vector of complex amplitudes, |ψ⟩ = α|0⟩ + β|1⟩, and changes them with unitary (reversible) gates. Three things have no classical equivalent: **superposition** (n qubits are described by 2ⁿ amplitudes at once), **interference** (amplitudes can add up or cancel, which algorithms use to boost right answers) and **entanglement** (the joint state of several qubits cannot be split into separate qubit states). Reading the result is probabilistic: each measurement gives one bit-string, so circuits are run many times (shots).

**2. What is a qubit?** A qubit is a two-level quantum system and the basic unit of quantum information. Mathematically it is a unit vector

$$|\psi\rangle = \alpha|0\rangle + \beta|1\rangle,\qquad \alpha,\beta\in\mathbb{C},\qquad |\alpha|^2+|\beta|^2 = 1 .$$

A classical bit has two possible values. A qubit has a continuum of possible states (every point on the Bloch sphere), but measuring it still gives one bit: 0 with probability |α|² or 1 with probability |β|².

**3. Superposition.** The state is a linear combination of basis states. Example:

$$H|0\rangle = |+\rangle = \tfrac{1}{\sqrt2}|0\rangle + \tfrac{1}{\sqrt2}|1\rangle = \tfrac{1}{\sqrt2}\begin{pmatrix}1\\1\end{pmatrix}.$$

It is one definite state with two amplitudes, not "secretly 0 or 1". Measuring it gives 0 or 1 with probability 1/2 each. For n qubits, |ψ⟩ = Σₓ cₓ|x⟩ with Σ|cₓ|² = 1.

**4. Quantum measurement.** Measurement turns quantum information into a classical result. Measuring α|0⟩ + β|1⟩ in the computational basis gives 0 with probability |α|² and 1 with probability |β|² (Born rule). The state then **collapses** to the observed basis state, so the amplitudes are lost and measuring again immediately gives the same answer. That is why probabilities are estimated by repeating the circuit many times.

**5. Amplitude vs probability.** A probability amplitude (α, β) is a complex number that carries a phase and can be negative. A measurement probability is its squared magnitude, P(0) = |α|², a real number in [0, 1]. Amplitudes interfere, probabilities do not. Example: |+⟩ and |−⟩ = (|0⟩ − |1⟩)/√2 have different amplitudes but the same 50/50 probabilities.

**6. Dirac notation.** Bra-ket notation for state vectors: a ket |·⟩ is a column vector, a bra ⟨·| its conjugate transpose, and ⟨φ|ψ⟩ an inner product.
* |0⟩ = (1, 0)ᵀ is the basis state that always measures 0.
* |1⟩ = (0, 1)ᵀ is the basis state that always measures 1.
* |ψ⟩ = α|0⟩ + β|1⟩ = (α, β)ᵀ is a general qubit state, normalised when ⟨ψ|ψ⟩ = 1.

**7. Why complex numbers?** Amplitudes need a size and a **phase**. The phase does not show up in one Z-basis measurement but decides how amplitudes interfere after more gates (H|+⟩ = |0⟩ but H|−⟩ = |1⟩). Real numbers only allow a sign; complex numbers re^{iφ} allow any phase, which is needed for states like |+i⟩ = (|0⟩ + i|1⟩)/√2, gates like Y, S, T and R_z(φ), and the Schrödinger equation, whose time evolution is e^{−iHt/ħ}.

---

## Task 2: Quantum state analysis

Given state: |ψ⟩ = (1/√3)|0⟩ + √(2/3)|1⟩

| Step | Calculation | Result |
|---|---|---|
| Amplitudes | α = 1/√3, β = √(2/3) | α ≈ 0.5774, β ≈ 0.8165 |
| Normalisation | \|α\|² + \|β\|² = 1/3 + 2/3 | 1 ✔ normalised |
| P(0) | \|α\|² = 1/3 | 0.3333 (33.33 %) |
| P(1) | \|β\|² = 2/3 | 0.6667 (66.67 %) |

Extra states analysed by the NumPy program:

| State | α | β | P(0) | P(1) |
|---|---|---|---|---|
| \|+⟩ = (\|0⟩ + \|1⟩)/√2 | 0.7071 | 0.7071 | 50.00 % | 50.00 % |
| \|+i⟩ = (\|0⟩ + i\|1⟩)/√2 | 0.7071 | 0.7071i | 50.00 % | 50.00 % |
| cos(π/8)\|0⟩ + e^{iπ/4} sin(π/8)\|1⟩ | 0.9239 | 0.2706 + 0.2706i | 85.36 % | 14.64 % |
| [1, 1] (not normalised) | detected (norm² = 2), divided by √2 | | 50.00 % | 50.00 % |

![Task 2 probabilities](figures/task2_probabilities.png)

**Observation:** |+⟩ and |+i⟩ have different amplitudes but identical probabilities. Phase never shows up in a single computational-basis measurement.

---

## Task 3: Bloch sphere

Any qubit state (up to global phase) is |ψ⟩ = cos(θ/2)|0⟩ + e^{iφ} sin(θ/2)|1⟩, which is the point (x, y, z) = (sin θ cos φ, sin θ sin φ, cos θ) on a unit sphere. |0⟩ is the north pole, |1⟩ the south pole, and equal superpositions lie on the equator.

* **θ** (polar angle) sets the balance between |0⟩ and |1⟩: P(0) = cos²(θ/2) = (1 + z)/2.
* **φ** (azimuthal angle) is the relative phase. It rotates the point around the Z axis.

Coordinates were computed from the statevector as (⟨X⟩, ⟨Y⟩, ⟨Z⟩):

| State | θ | φ | (x, y, z) | P(0) | P(1) |
|---|---|---|---|---|---|
| \|0⟩ | 0° | – | (0, 0, 1) | 1.00 | 0.00 |
| \|1⟩ | 180° | – | (0, 0, −1) | 0.00 | 1.00 |
| \|+⟩ | 90° | 0° | (1, 0, 0) | 0.50 | 0.50 |
| \|−⟩ | 90° | 180° | (−1, 0, 0) | 0.50 | 0.50 |
| \|+i⟩ | 90° | 90° | (0, 1, 0) | 0.50 | 0.50 |
| θ = π/3, φ = π/4 | 60° | 45° | (0.612, 0.612, 0.500) | 0.75 | 0.25 |
| θ = 2π/3, φ = 3π/2 | 120° | 270° | (0, −0.866, −0.500) | 0.25 | 0.75 |

![Bloch spheres](figures/task3_bloch_spheres.png)

Effect of the relative phase φ (θ fixed at π/2):

![Phase sweep](figures/task3_phase_sweep.png)

**Observations.** Changing θ moves the arrow up or down and changes the probabilities. Changing φ spins the arrow around the Z axis (|+⟩ → |+i⟩ → |−⟩ → |−i⟩) and leaves P(0) and P(1) exactly the same, but the state is physically different: it behaves differently after another gate (H|+⟩ = |0⟩, H|−⟩ = |1⟩) or when measured in the X or Y basis.

> These Bloch sphere images were drawn by this notebook with Qiskit's `plot_bloch_vector`, using the same θ and φ values one would set in the Session 1 interactive Bloch sphere notebook.

---

## Task 4: Qiskit circuits

**Part A: Hadamard on one qubit.** Statevector [0.7071, 0.7071], so P(0) = P(1) = 0.5.

![H circuit](figures/task4a_circuit.png)

**Part B: Gate exploration on |0⟩.**

![Gate circuits](figures/task4b_gate_circuits.png)

| Gate | Statevector | P(0) | P(1) | Effect on \|0⟩ |
|---|---|---|---|---|
| X | [0, 1] | 0 | 1 | Bit flip: \|0⟩ → \|1⟩ (north pole to south pole) |
| Y | [0, i] | 0 | 1 | Bit flip with a global phase i: \|0⟩ → i\|1⟩ |
| Z | [1, 0] | 1 | 0 | No visible change: Z only flips the sign of \|1⟩ |
| H | [0.707, 0.707] | 0.5 | 0.5 | Equal superposition \|+⟩ |

![Gates on the Bloch sphere](figures/task4b_gate_bloch.png)

**Part C: Qiskit Aer execution** (H + measure, `seed_simulator=7`).

![Measured circuit](figures/task4c_circuit.png)

| Shots | Counts | Observed P(0) | Theory | Difference |
|---|---|---|---|---|
| 1,000 | 0: 514, 1: 486 | 0.5140 | 0.5000 | 0.0140 |
| 10,000 | 0: 5012, 1: 4988 | 0.5012 | 0.5000 | 0.0012 |

![Histograms](figures/task4c_histograms.png)

![Error vs shots](figures/task4c_error_vs_shots.png)

**Comparison.** The underlying distribution is the same 50/50 in both runs; only the estimate improves. Each shot is a random draw, so the counts fluctuate with a standard deviation of √(p(1−p)/N): about 1.6 % for 1,000 shots and 0.5 % for 10,000 shots. The error-vs-shots plot confirms the 1/√N trend.

---

## Task 5: PennyLane basics

* Device: `qml.device("default.qubit", wires=1)`
* Quantum function `hadamard_circuit()` applies `qml.Hadamard(wires=0)` and returns `qml.state()`; `qml.QNode(hadamard_circuit, dev_1q)` makes it a QNode.
* A second QNode (decorator `@qml.qnode`) returns `qml.probs(wires=0)`.

| Output | Value |
|---|---|
| Statevector | [0.7071, 0.7071] |
| Probabilities | [0.5, 0.5] |
| `qml.draw` | `0: ──H─┤  Probs` |

![PennyLane circuit](figures/task5_pennylane_circuit.png)

---

## Task 6: Bell state

By hand: |00⟩ → (H on qubit 0) → (|00⟩ + |10⟩)/√2 → (CNOT 0→1) → (|00⟩ + |11⟩)/√2 = |Φ⁺⟩.

| Circuit | Statevector [00, 01, 10, 11] | Probabilities | Entangled? |
|---|---|---|---|
| H + CNOT | [0.7071, 0, 0, 0.7071] | 00: 0.5, 11: 0.5 | Yes (ad − bc = 0.5) |
| H only | [0.7071, 0, 0.7071, 0] | 00: 0.5, 10: 0.5 | No (ad − bc = 0) |

With CNOT | Without CNOT
---|---
![Bell circuit](figures/task6_bell_circuit.png) | ![No CNOT circuit](figures/task6_no_cnot_circuit.png)

![Bell vs no CNOT](figures/task6_bell_vs_no_cnot.png)

**Why it is entangled.** A product state (a|0⟩ + b|1⟩)⊗(c|0⟩ + d|1⟩) = ac|00⟩ + ad|01⟩ + bc|10⟩ + bd|11⟩. To match |Φ⁺⟩ we would need ad = bc = 0 but ac ≠ 0 and bd ≠ 0, which is impossible. So |Φ⁺⟩ cannot be written as two separate qubits. Each qubit alone is a 50/50 coin, but the two results always agree.

**Role of the CNOT.** Without CNOT the state is |+⟩ ⊗ |0⟩: qubit 0 is random, qubit 1 is always 0, and they are independent. The CNOT flips the target only in the branch where the control is |1⟩, turning |10⟩ into |11⟩. This conditional two-qubit gate is what links the qubits; single-qubit gates alone can never create entanglement.

---

## Task 7: Qiskit vs PennyLane

| | Qiskit | PennyLane |
|---|---|---|
| Circuit | `qc = QuantumCircuit(2); qc.h(0); qc.cx(0, 1)` | `qml.Hadamard(wires=0); qml.CNOT(wires=[0, 1])` inside a QNode |
| Statevector | [0.7071, 0, 0, 0.7071] | [0.7071, 0, 0, 0.7071] |
| Probabilities | [0.5, 0, 0, 0.5] | [0.5, 0, 0, 0.5] |

NumPy comparison: `np.allclose` → **True**, fidelity |⟨q|p⟩|² = **1.0**, max probability difference = **0.0**.

![Qiskit Bell circuit](figures/task7_qiskit_bell.png)

![Comparison](figures/task7_comparison.png)

**Qubit ordering.** Qiskit is little-endian (qubit 0 is the rightmost bit), PennyLane is big-endian (wire 0 is the leftmost). The Bell state is symmetric so it does not matter here, but the notebook shows that X on qubit 0 gives [0, 1, 0, 0] in Qiskit and [0, 0, 1, 0] in PennyLane; after `Statevector.reverse_qargs()` they match.

**Answers.**
* **Similarities:** both are open-source Python libraries with the same standard gates, exact statevector and shot-based simulators, and access to real hardware. Both gave the identical Bell state.
* **How construction differs:** Qiskit is object-based (create a `QuantumCircuit`, append gates to it). PennyLane is function-based (write a Python function that calls operations and returns a measurement, then bind it to a device).
* **Role of `QuantumCircuit`:** the container for the program: registers, the ordered list of gates and measurements; it can be drawn, transpiled and executed on a backend.
* **Role of a QNode:** joins a quantum function to a device so calling it runs the circuit and returns the measurement; it is differentiable, so it can be trained inside machine-learning models.
* **Same state from two frameworks?** Yes. The state is fixed by the mathematics of the gates, not by the software, as long as the qubit-ordering convention is respected.

---

## Optional challenge: Quantum circuit explorer

`explore(["h", "s"])` applies any sequence of X, Y, Z, H, S, S†, T, T† gates to |0⟩ and prints the circuit, statevector, probabilities and Bloch vector.

| Gates | Final state | P(0) | Bloch vector |
|---|---|---|---|
| X | \|1⟩ | 0.000 | (0, 0, −1) |
| H | \|+⟩ | 0.500 | (1, 0, 0) |
| S or T alone | \|0⟩ (phase only on \|1⟩, which is empty) | 1.000 | (0, 0, 1) |
| H → Z → H | \|1⟩ (acts like X) | 0.000 | (0, 0, −1) |
| H → S | \|+i⟩ | 0.500 | (0, 1, 0) |
| H → T → H | | 0.854 | (0, −0.707, 0.707) |

![Explorer](figures/challenge_explorer.png)

---

## Analysis and observations

* Probabilities depend only on the magnitudes of amplitudes; phases matter once further gates make amplitudes interfere (|+⟩ vs |+i⟩, H T H).
* On the Bloch sphere θ controls the measurement probabilities and φ is the relative phase.
* Simulated shot counts match theory, with statistical error shrinking like 1/√N.
* The CNOT is what turns a product state into the entangled Bell state.
* Qiskit and PennyLane produce identical states; only the API style and qubit ordering differ.

## Conclusion

This assignment connected the maths of Week 1 (Dirac notation, amplitudes, Born rule, Bloch sphere) to working code in two frameworks. Every theoretical prediction, from P(0) = 1/3 for the given state to the 50/50 Bell correlations, was reproduced numerically. Qiskit's circuit-object style and PennyLane's function-and-QNode style are two ways of describing the same physics.
