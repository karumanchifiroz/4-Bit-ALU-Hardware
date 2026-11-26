# 4-Bit ALU — Hardware Implementation

A physical 4-bit Arithmetic Logic Unit built on [breadboard / PCB] using 74LS-series ICs,
executing 8 operations and validated against complete truth tables.

![Working circuit](images/circuit.jpg)

## Operations
| Operation | Description |
|---|---|
| ADD | A + B |
| SUB | A − B |
| INC | A + 1 |
| DEC | A − 1 |
| AND / OR / XOR / NAND | Bitwise logic |

Operation select: [how you choose the operation, e.g. N select lines, mapping]

## Design
- **Combinational logic:** 74LS83 4-bit adder, [gates used for logic operations]
- **Sequential logic:** 74LS175 quad D flip-flops, [what they store, e.g. result/operands]
- Supply: 5 V
- Block diagram / schematic: see `docs/schematic.png`

## Validation
- Tested [exact number] input combinations across all 8 operations
- Results recorded in `docs/truth_table.[pdf/xlsx]`
- Result: 100% match with expected outputs

## A problem I hit
[One real issue, e.g. wrong output, timing or wiring problem, and how you found and fixed it]

## Repository contents
- `images/` — photos of the build
- `docs/` — schematic, truth table
- `README.md`

## Skills demonstrated
Digital logic design · Combinational and sequential circuits · Hardware debugging · Functional verification
