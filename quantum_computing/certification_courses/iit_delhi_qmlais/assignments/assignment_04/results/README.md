# Assignment 4 — Results
1. The two-qubit circuit starts in ∣00⟩. Applying one Pauli-X gate to qubit q0 changes it to 1. Under Qiskit’s ∣q1q0⟩ ordering, the resulting state is ∣01⟩. The printed state dictionary is {'01': (1+0j)}, and comparison with the expected state returns True.

2. Program starts with Qiskit’s default ∣000⟩. Applied X to q0 and q1 and prepared ∣011⟩ in Qiskit’s ∣q2q1q0⟩ order. Used q0 and q1 as controls and q2 as the target. Predicted that the Toffoli gate will flip q2, producing ∣111⟩. Observed final state to be {'111': (1+0j)}

3. Gates used:['h', 'cz', 'h']

Matrix matches expected CNOT: True
Uses only H and CZ gates: True
Contains a CX gate: False

Verification successful.

4. 