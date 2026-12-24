# HDLBits: Vectors

## Aim
Learn how multi-bit signals (vectors) are declared and manipulated in Verilog: selecting bits, joining and repeating them, and applying gates to whole vectors. Each idea is related to what a bus and a splitter do in Logisim.

## Problems solved
1. Vectors
2. Vectors in more detail
3. Vector part select
4. Bitwise operators
5. Four-input gates
6. Vector concatenation operator
7. Vector reversal 1
8. Replication operator
9. More replication

## Key ideas
- A vector is a group of wires under one name, like a bus in Logisim. `[2:0]` declares 3 bits, numbered 2, 1, 0. The left number is the most significant bit (MSB) and the right is the least significant bit (LSB).
- `vec` is the whole vector, `vec[1]` is one bit, and `vec[7:4]` is a range of bits (a part select). The range is written high:low.
- `{a, b}` joins signals (concatenation), and the first item becomes the most significant bits.
- `{N{x}}` repeats `x` N times (replication).
- The widths on both sides of an `assign` must match.

## Solutions

### 1. Vectors
```verilog
module top_module (
    input wire [2:0] vec,
    output wire [2:0] outv,
    output wire o2,
    output wire o1,
    output wire o0
);
    assign outv = vec;
    assign o0 = vec[0];
    assign o1 = vec[1];
    assign o2 = vec[2];
endmodule
```
The whole 3-bit input passes straight through to `outv`, and each bit is also split off to its own 1-bit output, like a bus splitter in Logisim.

### 2. Vectors in more detail
```verilog
`default_nettype none
module top_module(
    input wire [15:0] in,
    output wire [7:0] out_hi,
    output wire [7:0] out_lo
);
    assign out_hi = in[15:8];
    assign out_lo = in[7:0];
endmodule
```
A part select `in[15:8]` picks a range of bits from a vector. This splits a 16-bit input into an upper byte and a lower byte.

### 3. Vector part select
```verilog
module top_module(
    input [31:0] in,
    output [31:0] out
);
    assign out[31:24] = in[7:0];
    assign out[23:16] = in[15:8];
    assign out[15:8]  = in[23:16];
    assign out[7:0]   = in[31:24];
endmodule
```
Reverses the byte order of a 32-bit word (swapping endianness). It is only wiring, with each byte of the input connected to the opposite byte of the output. The same can be written as `assign out = {in[7:0], in[15:8], in[23:16], in[31:24]};`.

### 4. Bitwise operators
```verilog
module top_module(
    input [2:0] a,
    input [2:0] b,
    output [2:0] out_or_bitwise,
    output out_or_logical,
    output [5:0] out_not
);
    assign out_or_bitwise = a | b;
    assign out_or_logical = a || b;
    assign out_not = {~b, ~a};
endmodule
```
- `|` is bitwise OR: it ORs each pair of bits and gives a vector as wide as the inputs.
- `||` is logical OR: it treats each vector as true (any bit is 1) or false (all bits are 0) and gives a single bit.
- `{~b, ~a}` joins the two inverted vectors into a 6-bit value, with `~b` in the upper half.

### 5. Four-input gates
```verilog
module top_module(
    input [3:0] in,
    output out_and,
    output out_or,
    output out_xor
);
    assign out_and = &in;
    assign out_or  = |in;
    assign out_xor = ^in;
endmodule
```
Reduction operators (`&in`, `|in`, `^in`) combine all the bits of one vector into a single bit, like a multi-input gate in Logisim. `&in` is 1 only when all bits are 1, `|in` is 1 when any bit is 1, and `^in` is 1 when an odd number of bits are 1 (a parity check). The same can be written bit by bit, for example `in[3] & in[2] & in[1] & in[0]`.

### 6. Vector concatenation operator
```verilog
module top_module (
    input [4:0] a, b, c, d, e, f,
    output [7:0] w, x, y, z
);
    assign {w, x, y, z} = {a, b, c, d, e, f, 2'b11};
endmodule
```
Concatenation can be used on both sides of `assign`. The right side builds one long bit stream (6 x 5 + 2 = 32 bits), and the left side cuts it into four 8-bit outputs (4 x 8 = 32 bits). Constants inside a concatenation need an explicit width (`2'b11`), otherwise the sizing is wrong.

### 7. Vector reversal 1
```verilog
module top_module(
    input [7:0] in,
    output [7:0] out
);
    assign out = {in[0], in[1], in[2], in[3], in[4], in[5], in[6], in[7]};
endmodule
```
Reverses the bit order of an 8-bit vector. In a concatenation the first item becomes the most significant bit, so listing the input bits from `in[0]` to `in[7]` puts them in reverse order. It is only wiring, with no gates.

### 8. Replication operator
```verilog
module top_module (
    input [7:0] in,
    output [31:0] out
);
    assign out = {{24{in[7]}}, in};
endmodule
```
Sign-extends an 8-bit number to 32 bits. `{24{in[7]}}` makes 24 copies of the sign bit, and the outer braces join them with the original 8 bits (24 + 8 = 32). Replication needs its own pair of braces inside the concatenation.

### 9. More replication
```verilog
module top_module (
    input a, b, c, d, e,
    output [24:0] out
);
    assign out = ~{{5{a}}, {5{b}}, {5{c}}, {5{d}}, {5{e}}} ^ {5{a, b, c, d, e}};
endmodule
```
The left vector repeats each input 5 times in a row (aaaaabbbbbccccc...), and the right vector repeats the group abcde 5 times (abcdeabcde...). Lined up, each of the 25 columns is one pair of inputs, and the bitwise XNOR (`~left ^ right`) gives 1 when that pair is equal. Both vectors are 25 bits wide, matching `out`.

## Sign bit and sign extension
- The sign bit is the leftmost bit of a signed number: 0 means positive and 1 means negative. For an 8-bit number it is bit 7.
- Signed numbers use two's complement, where the top bit has a negative weight. For 8 bits the weights are -128, 64, 32, 16, 8, 4, 2, 1, so `11111111` is -1 and `10000001` is -127.
- To widen a number without changing its value, the new upper bits are filled with copies of the sign bit. Padding -1 with zeros instead would turn it into 255.

## Implicit nets (a bug to avoid)
- A name that was never declared is silently created as a 1-bit wire. Connecting a 3-bit vector through it loses the upper bits (`101` becomes `001`) with no error message.
- Fix: declare every signal with its full width, and put `` `default_nettype none `` at the top of the file so undeclared names become errors.

## What I learned
- A vector is a bus: `vec` is all of it, `vec[1]` is one wire, and `vec[7:4]` is a range.
- Bit order matters. The first item in `{ }` becomes the most significant bits.
- Operators change meaning with context: `a | b` is a bitwise OR of two vectors, `a || b` is a logical OR giving one bit, and `|a` on its own reduces a vector to one bit.
- Most vector tasks are only wiring, such as reversing, splitting and extending, so no gates are needed.
- Always check that the widths on both sides of an `assign` match.


