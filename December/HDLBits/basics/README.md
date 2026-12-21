# HDLBits: Basics

## Aim
Learn how basic gates, wires and internal signals are described in Verilog, and connect each one to the Logisim circuits I built earlier.

## Problems solved
1. Simple wire
2. Four wires
3. Inverter
4. AND gate
5. NOR gate
6. XNOR gate
7. Declaring wires
8. 7458 chip

## Operators used
| Verilog | Meaning |
|---|---|
| `~` | NOT |
| `&` | AND |
| `\|` | OR |
| `^` | XOR |
| `wire` | internal signal between gates |
| `assign` | connects a wire or output to an expression |

## Solutions

### 1. Simple wire
```verilog
module top_module( input in, output out );
    assign out = in;
endmodule
```
A direct connection from input to output, like a plain wire in Logisim.

### 2. Four wires
```verilog
module top_module(
    input a, b, c,
    output w, x, y, z
);
    assign w = a;
    assign x = b;
    assign y = b;
    assign z = c;
endmodule
```
Input `b` drives two outputs, like a wire with a junction dot splitting it.

### 3. Inverter
```verilog
module top_module( input in, output out );
    assign out = ~in;
endmodule
```
`~` is a NOT gate.

### 4. AND gate
```verilog
module top_module(
    input a,
    input b,
    output out
);
    assign out = a & b;
endmodule
```
The same gate as the Carry output of my half adder.

### 5. NOR gate
```verilog
module top_module(
    input a,
    input b,
    output out
);
    assign out = ~(a | b);
endmodule
```
OR followed by NOT. The brackets matter, because `~a | b` would invert only `a`.

### 6. XNOR gate
```verilog
module top_module(
    input a,
    input b,
    output out
);
    assign out = ~(a ^ b);
endmodule
```
XOR followed by NOT. The output is 1 when both inputs are equal.

### 7. Declaring wires
```verilog
`default_nettype none
module top_module(
    input a,
    input b,
    input c,
    input d,
    output out,
    output out_n
);
    wire x;
    wire y;
    wire z;
    assign x = a & b;
    assign y = c & d;
    assign z = x | y;
    assign out = z;
    assign out_n = ~z;
endmodule
```
Two AND gates feed an OR gate. The OR output goes to `out` and, through a NOT gate, to `out_n`. The wires `x`, `y` and `z` are internal signals, like `n1` in my XOR built from NAND gates.

### 8. 7458 chip
```verilog
module top_module (
    input p1a, p1b, p1c, p1d, p1e, p1f,
    output p1y,
    input p2a, p2b, p2c, p2d,
    output p2y );
    wire a, b, c, d, e, f;
    assign {a, b, c, d} = {p2c & p2d, p2a & p2b, p1a & p1b & p1c, p1f & p1e & p1d};
    assign {e, f} = {a | b, c | d};
    assign p2y = e;
    assign p1y = f;
endmodule
```
Two independent circuits in one module. `p1y` is two 3-input ANDs into an OR, and `p2y` is two 2-input ANDs into an OR. The concatenation `{ }` assigns by position, so the order of the items on each side must match.

## What I learned
- The left side of `assign` is the signal being driven, and the right side is what it reads. Inputs can only be read.
- One signal can drive several places, like a junction dot in Logisim.
- `wire` creates an internal signal that connects one gate to the next.
- Use the bitwise operators `~`, `&`, `|` and `^` for gates.
- Brackets decide what the `~` applies to, for example `~(a | b)` versus `~a | b`.
- `` `default_nettype none `` makes undeclared signals an error, which catches typos.
- Concatenation `{a, b}` joins signals and matches them by position.
- Verilog describes connections that always exist, not steps that run one after another.

## Mistakes and fixes
- **Simple wire:** wrote `assign in = out;`, with the direction reversed. Fixed it to `assign out = in;`, since the left side of `assign` is what gets driven.
- **NOR gate:** wrote `out = ~(a || b);` without `assign`, which is a syntax error. Added `assign` and switched `||` to the bitwise `|`.
- **7458 chip:** closed a concatenation with `)` instead of `}`. Matching each opening bracket with its closing one fixed the syntax error.
