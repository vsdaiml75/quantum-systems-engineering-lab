## Question 1 — Building the State |01⟩

The expected result was the two-qubit computational-basis state |01⟩ using exactly one quantum gate. Since Qiskit initializes a two-qubit circuit in |00⟩, only one of the qubits needed to be changed from 0 to 1.

Qiskit represents the displayed state in the order |q₁q₀⟩. Therefore, applying a Pauli-X gate to q₀ changes the initial state from |00⟩ to |01⟩. A statevector was generated from the circuit and compared with an independently defined expected state of |01⟩.

The printed state was `{'01': (1+0j)}`. This means that |01⟩ has an amplitude of 1, while every other basis state has an amplitude of 0. The statevector comparison returned `True`, confirming that the circuit produced the expected state using exactly one gate.

## Question 2 — Toffoli-Gate Prediction

The question did not prescribe an initial state, so a non-trivial input was deliberately constructed to demonstrate the conditional behaviour of a Toffoli gate. The prediction was that if both control qubits were set to 1 and the target qubit was initially 0, the Toffoli gate would flip the target and produce |111⟩.

The three-qubit circuit began in Qiskit’s default state |000⟩. Pauli-X gates were applied to q₀ and q₁, producing |011⟩ under Qiskit’s |q₂q₁q₀⟩ ordering. A Toffoli gate was then applied with q₀ and q₁ as the control qubits and q₂ as the target. Since both controls were 1, the target was expected to change from 0 to 1.

The state immediately before the Toffoli gate was printed as `{'011': (1+0j)}`, and the final state was printed as `{'111': (1+0j)}`. The final statevector matched the predicted |111⟩ state, and the verification returned `True`.

## Question 3 — Constructing CNOT Using Only H and CZ

The expected result was a circuit whose complete unitary matrix was identical to that of a CNOT gate, while using only Hadamard and controlled-Z gates. The construction was based on the identity that placing a Hadamard gate on the target before and after CZ converts the phase-flip action of CZ into the target-flip action of CNOT.

The circuit used q₀ as the control and q₁ as the target. A Hadamard gate was first applied to q₁, followed by CZ between q₀ and q₁, and then another Hadamard gate on q₁. When the control is 0, CZ has no effect and the two Hadamard gates cancel because H² = I. When the control is 1, the target effectively undergoes HZH = X, which reproduces the target-flipping behaviour of CNOT.

The matrix generated from the constructed circuit matched the expected CNOT matrix under Qiskit’s |q₁q₀⟩ basis ordering. The recorded gate sequence was `['h', 'cz', 'h']`, confirming that no `cx` operation was present. Both the matrix comparison and the allowed-gate verification returned `True`.

## Question 4 — CNOT with a Control Already in State 1

The input was |11⟩, with the first qubit treated as the control and the second as the target. Because the control was already 1, the prediction was that CNOT would flip the target from 1 to 0 while leaving the control unchanged. The predicted transformation was therefore |11⟩ → |10⟩.

Qiskit displays two-qubit states in the order |q₁q₀⟩. To preserve the question’s convention that the left-hand qubit is the control, q₁ was used as the control and q₀ as the target. Both qubits were first changed from 0 to 1 using Pauli-X gates, preparing |11⟩, after which CNOT was applied from q₁ to q₀.

The prepared input was printed as `{'11': (1+0j)}`, and the observed final state was `{'10': (1+0j)}`. The observed state matched the prediction, and the statevector verification returned `True`.

## Question 5 — Predict the histogram for two independent Hadamards

The circuit applied one Hadamard gate independently to each qubit. As predicted, the resulting state contained equal amplitudes for all four computational-basis states.

The exact probability calculation assigned a probability of 0.25 to each of `00`, `01`, `10`, and `11`, and the programmatic verification returned `True`. The sampled histogram (refer to q05_two_independent_hadamards_histogram.png in results folder )contains four approximately equal-height bars. Minor differences between the sampled counts are expected statistical variations and
do not contradict the uniform theoretical distribution.

This confirms that two independently Hadamard-transformed qubits produce a uniform product-state distribution rather than an entangled state.

## Question 6 — Constructing SWAP from CNOT Gates

The circuit was constructed using three CNOT gates with alternating control and target directions. Its calculated unitary matrix was compared with the expected SWAP matrix.

The two matrices matched exactly within numerical tolerance. The gate inspection returned `['cx', 'cx', 'cx']`, confirming that the circuit used exactly three CNOT gates and did not contain a `swap` operation.

The result confirms that the three-CNOT construction exchanges the states of the two qubits and is therefore exactly equivalent to a SWAP gate.