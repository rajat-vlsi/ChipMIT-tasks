# 4:1 Multiplexer

## Aim
Build a 4:1 multiplexer from basic logic gates in Logisim and verify its behaviour.

## Design
Y = S1'.S0'.D0 + S1'.S0.D1 + S1.S0'.D2 + S1.S0.D3

Each AND gate is enabled by exactly one combination of the select lines, and passes only its own data input. The OR gate combines the four AND outputs. Only one AND gate can be active at a time, so Y equals the selected input.

Gates used: 2 NOT, 4 AND (3 inputs each), 1 OR (4 inputs).

## Circuit
![4:1 multiplexer](multiplexer.jpeg)

## Function table
| S1 | S0 | Y  |
|----|----|----|
| 0  | 0  | D0 |
| 0  | 1  | D1 |
| 1  | 0  | D2 |
| 1  | 1  | D3 |


## Assumptions
- Built using only NOT, 3-input AND and a 4-input OR gate.
- Select lines are read as a binary number S1S0 (S1 is the most significant bit).
- The full 64-row table is not shown. The function table and the test cases above are shown instead.

## What I learned
- The select lines act like an address that picks one input.
- Each AND gate is enabled by exactly one select combination.
- Crossing wires without a junction dot are not connected.

## Mistakes and fixes
- My first version had the S0 pin on the left and S1 on the right, so the 2nd and 3rd AND gates were enabled at the wrong select values (D1 passed at 10 and D2 at 01). I traced the select wires through each AND gate to find it, and fixed it by relabelling the S0 and S1 pins so the order matches the function table.
- Set the number of inputs on each gate (3 for AND, 4 for OR) before wiring, so the wires lined up with the pins.
