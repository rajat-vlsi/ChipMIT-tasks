# HDLBits: Getting Started

## Aim
Learn the HDLBits workflow (write a module, simulate, check the result) and write my first Verilog modules.

## Problems solved
- Step one
- Output zero

## Solutions

### Step one
Build a circuit with no inputs and one output that always outputs 1.

```verilog
module top_module(
    output one
);
    assign one = 1;
endmodule
```

### Output zero
Build a circuit with no inputs and one output that always outputs 0.

```verilog
module top_module(
    output zero
);
    assign zero = 0;
endmodule
```

## What the code means as hardware
- `module top_module(...)` ... `endmodule` is the box around the circuit, like a Logisim circuit with its pins.
- `output one` / `output zero` declare an output pin. These circuits have no inputs, so nothing goes in.
- `assign one = 1;` permanently connects the output wire to logic 1, like tying a pin to the supply in Logisim.
- `assign zero = 0;` does the same with logic 0, like tying a pin to ground.
- Unlike Python or C, `assign` is not a step that runs once. It describes a connection that is always there.

## What I learned
- Verilog describes hardware instead of running instructions one by one.
- Every statement ends with a semicolon `;`. The module header also ends with `;`, but `endmodule` has none.
- HDLBits shows which test cases fail, which makes errors easy to find.

## Mistakes and fixes
- Forgot the `;` at the end of `assign zero = 0`, which gives a syntax error. Fixed by adding the semicolon.
