# Radix-4 Booth Multiplier

![Language](https://img.shields.io/badge/HDL-SystemVerilog-007A7D)
![Architecture](https://img.shields.io/badge/Architecture-Radix--4%20Booth-007A7D)
![Status](https://img.shields.io/badge/Status-In%20Development-orange)

A register-based digital multiplier designed in SystemVerilog using the **Radix-4 modified Booth algorithm**. The project targets signed 16-bit operands and a 32-bit product, with a separate datapath and finite-state controller.

The controller is explored at two abstraction levels: behavioral FSM modeling and a Huffman-style implementation using explicit state encoding and Boolean next-state equations.

> **Development status:** The architecture and individual RTL blocks are under development. The datapath is partially integrated; the top-level wrapper and testbenches are not yet implemented. Correct multiplication has not yet been verified.

## Design specifications

| Property | Target |
| --- | --- |
| Multiplicand | 16-bit two's complement |
| Multiplier | 16-bit two's complement |
| Product | 32 bits |
| Algorithm | Modified Booth, radix-4 |
| Architecture | Iterative datapath with FSM control |
| Booth iterations | 8 (intended) |
| HDL | SystemVerilog |

## Booth encoding

Radix-4 Booth recoding examines overlapping groups of three multiplier bits, advancing by two bits per iteration. An appended zero at the least significant end provides the initial overlap.

For multiplier bits $y_i$, the recoded digit is

$$
d_i = -2y_{2i+1}+y_{2i}+y_{2i-1}, \qquad y_{-1}=0
$$

For a signed 16-bit multiplier $Y$ and multiplicand $X$, the intended product is

$$
XY = \sum_{i=0}^{7} d_i X 2^{2i}
$$

The [Booth encoder](src/booth_encoder.sv) implements the following decoding table:

| Input group | Selected multiple | Active output |
| :---: | :---: | --- |
| `000` | 0 | `zero` |
| `001` | +X | `one_pos` |
| `010` | +X | `one_pos` |
| `011` | +2X | `two_pos` |
| `100` | −2X | `two_neg` |
| `101` | −X | `one_neg` |
| `110` | −X | `one_neg` |
| `111` | 0 | `zero` |

The encoder uses an intermediate one-hot representation of the eight input combinations, then combines them into five selection signals. Compared with conventional radix-2 recoding, radix-4 processes two multiplier bits per iteration.

## Hardware architecture

### Datapath

<p align="center">
  <img src="reports/DataPath.png" alt="Booth multiplier datapath schematic" width="850">
</p>

The design schematic illustrates operand registers, Booth decoding, bit-selection multiplexers, two's-complement logic, accumulation, shifting, a counter and a result register. The current [datapath RTL](src/datapath.sv) connects a subset of this architecture, including sign extension, operand registers, arithmetic units, a double-right-shift register and the Huffman controller.

[View the vector schematic (SVG)](reports/DataPath.svg)

### Control unit

The intended FSM follows the sequence below.

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> IDLE: start = 0
    IDLE --> START: start = 1
    START --> START: start = 1
    START --> INITIALIZE: start = 0
    INITIALIZE --> EXECUTE
    EXECUTE --> EXECUTE: c_out = 0
    EXECUTE --> DONE: c_out = 1
    DONE --> IDLE
```

| State | Intended operation | Huffman encoding |
| --- | --- | :---: |
| `IDLE` | Wait for a start request | `000` |
| `START` | Wait for start to be released | `001` |
| `INITIALIZE` | Load operands and initialize counter | `011` |
| `EXECUTE` | Enable iteration counter, shifting and accumulation | `010` |
| `DONE` | Enable result capture and signal completion | `110` |

Two controller implementations are provided:

- [Behavioral controller](src/controller_behavioral.sv) — enumerated states and procedural next-state/output logic.
- [Huffman controller](src/controller_huffman.sv) — three state flip-flops, explicit next-state equations and combinational state decoding.

<p align="center">
  <img src="reports/Huffman_Implemetaion.jpg" alt="Huffman controller logic schematic" width="850">
</p>

[Original FSM diagram](reports/FSM_DIAGRAM.jpg) · [Editable FSM diagram](reports/FSM_DIAGRAM.drawio) · [Editable Huffman schematic](reports/Huffman_Implemetaion.drawio)

## RTL interface

The currently defined `datapath` module exposes the following ports. The final `multiplier_top` interface has not yet been defined.

| Port | Direction | Width | Description |
| --- | --- | ---: | --- |
| `clk` | Input | 1 | Clock |
| `reset` | Input | 1 | Active-high reset |
| `start` | Input | 1 | Start request |
| `multiplicand` | Input | 16 | First operand |
| `multiplier` | Input | 16 | Second operand |
| `product` | Output | 32 | Current product datapath value |
| `done` | Output | 1 | Controller completion signal |

## Repository structure

```text
Booth_multiplier/
├── src/
│   ├── booth_encoder.sv
│   ├── booth_types.sv
│   ├── controller_behavioral.sv
│   ├── controller_huffman.sv
│   ├── datapath.sv
│   ├── multiplier_top.sv
│   ├── counter_3bit.sv
│   ├── register_unit.sv
│   ├── universal_shift_register_unit.sv
│   ├── twos_complement_unit.sv
│   ├── adder_32bit_3_input_unit.sv
│   ├── adder_4bit_2_input_unit.sv
│   ├── multiplexer_16bit_unit.sv
│   └── multiplexer_32bit_unit.sv
├── sim/
│   ├── tb_controller.sv
│   ├── tb_datapath.sv
│   └── tb_multiplier.sv
├── reports/
│   ├── DataPath.png / DataPath.svg
│   ├── FSM_DIAGRAM.drawio / FSM_DIAGRAM.jpg
│   ├── FSM_Diagram.png
│   └── Huffman_Implemetaion.drawio / .jpg
├── .github/
│   ├── instructions/
│   ├── copilot-instructions.md
│   └── workflows/telegram.yml
└── README.md
```

`src/` contains the RTL, `sim/` is reserved for verification, and `reports/` contains architecture and logic diagrams. The GitHub Actions workflow provides Telegram notifications for repository events; it is not an RTL verification workflow.

## Getting started

Clone the repository:

```bash
git clone https://github.com/erfanx-dev/Booth_multiplier.git
cd Booth_multiplier
```

Use a SystemVerilog-compatible simulator such as ModelSim or Questa to inspect and compile the RTL modules. The current design is not yet a complete runnable multiplier simulation: the top-level wrapper and testbench files are empty.

## Development roadmap

- [x] Define Booth encoding logic and encoding types.
- [x] Create datapath and controller schematics.
- [x] Draft behavioral and Huffman controller implementations.
- [x] Implement basic arithmetic, register, counter and shift units.
- [ ] Complete multiplier-bit grouping and partial-product selection.
- [ ] Complete accumulation, shifting and result capture.
- [ ] Reconcile control outputs of both controller implementations.
- [ ] Complete the top-level multiplier.
- [ ] Implement controller, datapath and end-to-end testbenches.
- [ ] Verify signed multiplication, including zero, mixed signs and boundary operands.
- [ ] Perform synthesis and timing analysis.

## Author

[erfanx-dev](https://github.com/erfanx-dev)
