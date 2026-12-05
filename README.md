# Lights Out: Quantum Solver with Grover's Algorithm

A quantum computing solution to the **Lights Out** puzzle, built in Python with Qiskit. It uses **Grover's search algorithm** to find the combination of button presses that turns every light off.

**Version 1.0:** solves 1×1, 2×2 and 3×3 boards.

---

## The puzzle

Lights Out is played on an *n × n* grid of lights, each either on or off. Pressing a light toggles it **and** its neighbors above, below, left and right. The goal is to turn every light off.

## How it works

A classical solver would check button combinations one by one. Grover's algorithm searches all of them at once in superposition and amplifies the winning one, needing about **O(√N)** steps instead of O(N).

The circuit uses three parts:

| Register | Size | Role |
| **Toggle register** | n² qubits | Holds every possible button-press combination in superposition |
| **State register** | n² qubits | Represents the board: each qubit is one light (1 = on, 0 = off) |
| **Oracle ancilla** | 1 qubit | Initialized to \|−⟩; flips the phase of the winning combination (phase kickback) |

### Steps
1. **Superposition:** Hadamard gates put the toggle register into a superposition of all button combinations.
2. **Oracle:** CNOT gates link each button to the lights it toggles, so every combination is entangled with the board it produces. An MCX gate (between X gates, so it detects all lights *off*) checks for a solved board.
3. **Phase kickback:** when the board is solved, the ancilla flips the sign of that winning combination.
4. **Uncompute:** the CNOTs are applied in reverse to disentangle the board from the buttons.
5. **Diffuser:** reflects the amplitudes around their average, boosting the winning combination and shrinking the rest.
6. **Repeat:** larger boards need more oracle + diffuser iterations before measuring.

## Getting started

### Requirements
```
pip install qiskit qiskit-aer numpy matplotlib jupyter
```

### Run it
1. Open `lightsout.ipynb` in Jupyter.
2. Run the version that fits your board:
   - **"1x1 and 2x2 version":** one Grover iteration
   - **"3x3 version":** repeats the oracle and diffuser for 3×3 boards
3. When prompted:
   - **Size of grid:** enter *n* (for example, `2` for a 2×2 board)
   - **Elements of board:** enter each light as `1` (on) or `0` (off), row by row, left to right

### Reading the output
The result is a bitstring with one digit per button, read row by row: **1 = press it, 0 = don't**. The most frequent bitstring in the histogram is the solution.

**Example (2×2):** `1001` means press the top-left and bottom-right buttons.

## Limitations

- Works for **1×1, 2×2 and 3×3** boards.
- The circuit needs 2n² + 1 qubits, and the search space doubles with every light: a 3×3 board has 2⁹ = 512 combinations, while a 5×5 board has 2²⁵ ≈ 33 million. Simulating 4×4 or larger boards exceeds available memory.

## Planned improvements
- [ ] Input validation so invalid entries don't crash the program
- [ ] Automatically choose the optimal number of Grover iterations for any board size
- [ ] Support for larger boards (for example, on real quantum hardware)

## Sources

Full references are listed at the end of the notebook, including:
- A. Vidwans, "A Quantum Variant for Solving Lights Out Problem," *Towards Data Science*, 2021.
- "Benchmarking the Lights Out Problem on Real Quantum Hardware," arXiv.
