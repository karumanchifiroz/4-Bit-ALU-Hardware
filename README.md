# 4-Bit ALU — Hardware Implementation

A physical 4-bit Arithmetic Logic Unit built from 74LS-series ICs on a [breadboard / PCB].
It performs 8 operations selected by three switches, and the result is shown on LEDs.

![Top view of the build](alu_top_view.jpeg)

## Operations
| Select (S2 S1 S0) | Operation |
|---|---|
| 000 | ADD |
| 001 | SUB |
| 010 | INC |
| 011 | DEC |
| 100 | AND |
| 101 | OR |
| 110 | XOR |
| 111 | NAND |

## Design
- **Input registers:** 2 × 74LS175 quad D flip-flops hold operands A and B (sequential logic)
- **Logic unit:** 74LS08 (AND), 74LS32 (OR), 74LS86 (XOR), 74LS04 (NOT, used for NAND)
- **Arithmetic unit:** 74LS83 4-bit adder with 74LS153 multiplexers and XOR/NOT gates conditioning operand B
- **Output select:** 4 × 74LS151 8:1 multiplexers, controlled by switches S2, S1, S0
- **Display:** one LED per output bit, with a series resistor
- **Timing:** 555 timer circuit for [clock / debounce]
- **Supply:** 5 V

## Circuit schematic
![Hand-drawn circuit schematic](alu_circuit.jpeg)

## Validation
Tested all 8 operations against expected results for [exact number] input combinations.
Result: 100% of outputs matched the expected values.

## A problem I hit
[One real issue you faced, e.g. wrong output, wiring or timing, and how you found and fixed it]

## Repository contents
- `alu_top_view.jpeg` — photo of the build
- `alu_circuit.jpeg` — circuit schematic
- `README.md`

## Skills demonstrated
Digital logic design · Combinational and sequential circuits · Multiplexer-based design · Hardware debugging
