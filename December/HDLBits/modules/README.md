# HDLBits: Modules: Hierarchy

## Aim
Learn how to build a design out of smaller modules: placing a module inside another, connecting its ports, and chaining modules together. This is the Verilog version of using subcircuits in Logisim, and it is the same idea as building my full adder out of smaller parts.

## Problems solved
1. Modules
2. Connecting ports by position
3. Connecting ports by name
4. Three modules
5. Modules and vectors
6. Adder 1
7. Adder 2
8. Carry-select adder
9. Adder-subtractor

## Key ideas
- An instantiation places one copy of a module: `module_name instance_name ( connections );`. It is like dropping a subcircuit onto the Logisim canvas and wiring its pins.
- **By position:** `mod_a inst ( out1, out2, a, b, c, d );` matches signals to ports by order, so the list must follow the port order of the module being instantiated. Swapping two signals compiles with no error but gives the wrong circuit.
- **By name:** `.module_port(my_signal)`. The name after the dot belongs to the module being instantiated, and the name in brackets is a signal in my own module. The order does not matter, and a misspelled port gives an error, so this is the safer style.
- Wires that connect one instance to another must be declared with the right width, for example `wire [7:0] q1;`.
- An unused output can be left empty: `.cout()`.
- Every instance name and wire name must be unique.

## Solutions

### 1. Modules
```verilog
module top_module ( input a, input b, output out );
    mod_a instance1 ( .in1(a), .in2(b), .out(out) );
endmodule
```
Places one copy of `mod_a` and attaches its three pins to the top-level ports.

### 2. Connecting ports by position
```verilog
module top_module (
    input a,
    input b,
    input c,
    input d,
    output out1,
    output out2
);
    mod_a instance1 ( out1, out2, a, b, c, d );
endmodule
```
`mod_a` has 2 outputs followed by 4 inputs, so the signals are listed in that order (not in the order of the top-level ports).

### 3. Connecting ports by name
```verilog
module top_module (
    input a,
    input b,
    input c,
    input d,
    output out1,
    output out2
);
    mod_a instance1 ( .out1(out1), .out2(out2), .in1(a), .in2(b), .in3(c), .in4(d) );
endmodule
```
Each connection says which pin of `mod_a` goes to which of my signals, so the order of the list does not matter.

### 4. Three modules
```verilog
module top_module ( input clk, input d, output q );
    wire q1, q2;

    my_dff dff1 ( .clk(clk), .d(d),  .q(q1) );
    my_dff dff2 ( .clk(clk), .d(q1), .q(q2) );
    my_dff dff3 ( .clk(clk), .d(q2), .q(q)  );
endmodule
```
A D flip-flop copies its input to its output on each rising clock edge. Chaining three of them makes a 3-bit shift register, where a value takes three clock ticks to get from `d` to `q`. The wires `q1` and `q2` connect each output to the next input, and all instances share `clk`.

### 5. Modules and vectors
```verilog
module top_module (
    input clk,
    input [7:0] d,
    input [1:0] sel,
    output [7:0] q
);
    wire [7:0] q1, q2, q3;

    my_dff8 dff1 ( .clk(clk), .d(d),  .q(q1) );
    my_dff8 dff2 ( .clk(clk), .d(q1), .q(q2) );
    my_dff8 dff3 ( .clk(clk), .d(q2), .q(q3) );

    assign q = (sel == 2'd0) ? d  :
               (sel == 2'd1) ? q1 :
               (sel == 2'd2) ? q2 : q3;
endmodule
```
The same shift register, now 8 bits wide, so the connecting wires are declared as `wire [7:0]`. A 4:1 multiplexer written with the conditional operator `? :` picks the input, or the output after 1, 2 or 3 flip-flops, so `sel` sets the number of clock cycles of delay.

### 6. Adder 1
```verilog
module top_module(
    input [31:0] a,
    input [31:0] b,
    output [31:0] sum
);
    wire cout1;

    add16 lower ( .a(a[15:0]),  .b(b[15:0]),  .cin(1'b0),  .sum(sum[15:0]),  .cout(cout1) );
    add16 upper ( .a(a[31:16]), .b(b[31:16]), .cin(cout1), .sum(sum[31:16]), .cout() );
endmodule
```
Two 16-bit adders make a 32-bit adder. The lower one adds the low halves with carry-in 0, and its carry-out feeds the carry-in of the upper one. This is a ripple-carry adder, like chaining full adders. Each 16-bit port gets a 16-bit part select, and the final carry-out is left unconnected.

### 7. Adder 2
```verilog
module top_module (
    input [31:0] a,
    input [31:0] b,
    output [31:0] sum
);
    wire cout1;

    add16 lower ( .a(a[15:0]),  .b(b[15:0]),  .cin(1'b0),  .sum(sum[15:0]),  .cout(cout1) );
    add16 upper ( .a(a[31:16]), .b(b[31:16]), .cin(cout1), .sum(sum[31:16]), .cout() );
endmodule

module add1 ( input a, input b, input cin, output sum, output cout );
    assign sum  = a ^ b ^ cin;
    assign cout = (a & b) | (cin & (a ^ b));
endmodule
```
`add1` is the same full adder I built in Logisim: Sum = A xor B xor Cin, and Cout = A.B + Cin.(A xor B). The design has three levels: `top_module` uses two `add16` blocks, and each `add16` uses 16 `add1` full adders, so the 32-bit adder is made of 32 chained full adders. The provided `add16` needs a module named exactly `add1` with the same ports.

### 8. Carry-select adder
```verilog
module top_module(
    input [31:0] a,
    input [31:0] b,
    output [31:0] sum
);
    wire        cout_low;
    wire [15:0] sum0, sum1;

    add16 lower  ( .a(a[15:0]),  .b(b[15:0]),  .cin(1'b0), .sum(sum[15:0]), .cout(cout_low) );
    add16 upper0 ( .a(a[31:16]), .b(b[31:16]), .cin(1'b0), .sum(sum0),      .cout() );
    add16 upper1 ( .a(a[31:16]), .b(b[31:16]), .cin(1'b1), .sum(sum1),      .cout() );

    assign sum[31:16] = cout_low ? sum1 : sum0;
endmodule
```
The upper half is computed twice, once assuming carry-in 0 and once assuming carry-in 1, and a 16-bit 2-to-1 multiplexer selects the right result using the lower half's carry-out. This removes the wait of the ripple-carry adder, at the cost of an extra adder and a multiplexer (speed traded for area).

### 9. Adder-subtractor
```verilog
module top_module(
    input [31:0] a,
    input [31:0] b,
    input sub,
    output [31:0] sum
);
    wire [31:0] b_x;
    wire        cout1;

    assign b_x = b ^ {32{sub}};

    add16 lower ( .a(a[15:0]),  .b(b_x[15:0]),  .cin(sub),   .sum(sum[15:0]),  .cout(cout1) );
    add16 upper ( .a(a[31:16]), .b(b_x[31:16]), .cin(cout1), .sum(sum[31:16]), .cout() );
endmodule
```
Subtraction uses two's complement: a - b = a + ~b + 1, so the same adder does both operations. XOR with `sub` inverts `b` only when `sub` is 1, and `sub` is also connected to the carry-in to supply the "+ 1". Since `sub` is 1 bit, it is replicated (`{32{sub}}`) to match the 32-bit `b`. Without replication, only bit 0 of `b` would be inverted.

## Connection to Part A
- `add1` is exactly my Logisim full adder, written as text instead of drawn.
- The 32-bit ripple-carry adder is the full adder idea repeated: each stage's carry-out feeds the next stage's carry-in.
- Placing an instance in Verilog is the same as dropping a subcircuit onto the Logisim canvas and wiring its pins.

## What I learned
- A module instance is a copy of a circuit, and its ports are connected with either positional or named connections. Named connections are safer.
- In `.pin(signal)`, the name after the dot is the pin of the module being instantiated, and the name in brackets is a signal in my own module.
- Wires between instances need the correct width, otherwise bits are silently dropped.
- Hierarchy lets a small, tested block (a full adder) become part of bigger ones (a 16-bit adder, then a 32-bit adder).
- A multiplexer can choose between precomputed results, which is how the carry-select adder trades hardware for speed.
- Replication (`{32{sub}}`) is needed when a 1-bit control must act on every bit of a vector.

## Mistakes and fixes
- **Modules:** connected the instance to names that did not exist (`wa, wb, wc`) instead of my top-level ports. Fixed it by using the real port names `a`, `b` and `out`.
- **Connecting ports by position:** tried `.input(...)` and `.output(...)`, which are keywords and not port names, listed the inputs before the outputs, and left out the semicolon. Fixed it by connecting by position in the module's own order (`out1, out2, a, b, c, d`) and adding the `;`.
