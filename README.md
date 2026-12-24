# ChipMIT Tasks

This repository documents my progress through the ChipMIT Digital tasks (WorkComm). It covers digital electronics fundamentals built in Logisim, and an introduction to Verilog through HDLBits. Each task folder has the circuit or code, a truth table or explanation, my assumptions, what I learned, and the mistakes I made along with how I fixed them.

## Repository structure

```
ChipMIT-tasks/
|-- README.md
|-- December/
|   |-- Logisim/
|   |   |-- xor_using_nand/
|   |   |-- half_adder/
|   |   |-- full_adder/
|   |   `-- multiplexer/
|   `-- HDLBits/
|       |-- getting_started/
|       |-- basics/
|       |-- vectors/
|       `-- modules/
|-- January/
|-- February/
`-- Capstone/
```

## December: combinational digital electronics and Verilog

### Part A: Digital electronics (Logisim)

| Task | Folder | Summary |
|---|---|---|
| XOR using only NAND gates | [xor_using_nand](December/Logisim/xor_using_nand) | Four NAND gates, with the first output reused twice |
| Half adder | [half_adder](December/Logisim/half_adder) | Sum = A xor B, Carry = A and B |
| Full adder | [full_adder](December/Logisim/full_adder) | Two XOR, two AND and one OR gate, with a Cin input and a Cout output |
| 4:1 multiplexer | [multiplexer](December/Logisim/multiplexer) | Two NOT, four 3-input AND and one 4-input OR gate |

Each folder contains the `.circ` file, screenshots of the circuit, and a README with the truth table or function table.

### Part B: Introduction to Verilog (HDLBits)

| Section | Folder | Topics |
|---|---|---|
| Getting Started | [getting_started](December/HDLBits/getting_started) | Module structure, constant outputs, the HDLBits workflow |
| Basics | [basics](December/HDLBits/basics) | Wires, basic gates, internal wires, the 7458 chip |
| Vectors | [vectors](December/HDLBits/vectors) | Part selects, concatenation, replication, reduction operators |
| Modules: Hierarchy | [modules](December/HDLBits/modules) | Instantiation by position and name, shift registers, adders, adder-subtractor |

Each folder's README lists the solutions with notes on what the code means as hardware.

## What I learned this month
- How logic gates combine into larger circuits: adders and multiplexers.
- That Verilog describes hardware connections, not steps that run one after another, so the same circuits I drew in Logisim can be written as text.
- How to build bigger designs from smaller tested modules, for example a 32-bit adder from 32 full adders.
- How to document technical work in Markdown on GitHub.

## Tools used
- [Logisim](http://www.cburch.com/logisim/) for circuit simulation
- [HDLBits](https://hdlbits.01xz.net/) for Verilog practice
- [Nand Game](https://nandgame.com/) for learning how circuits are built from NAND gates
- Reference: Brown and Vranesic, *Fundamentals of Digital Logic with Verilog Design*

## Upcoming
- `January/` and `February/`: tasks to be added
- `Capstone/`: final project
