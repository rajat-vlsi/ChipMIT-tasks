# Full Adder

## Aim
Build a full adder from two half adders and an OR gate in Logisim, and verify it with a truth table.

## Design
- Half adder 1 adds A and B, giving s1 and c1.
- Half adder 2 adds s1 and Cin, giving Sum and c2.
- Cout = c1 OR c2.

## Truth table
| A | B | Cin | Sum | Cout |
|---|---|-----|-----|------|
| 0 | 0 | 0   | 0   | 0    |
| 0 | 0 | 1   | 1   | 0    |
| 0 | 1 | 0   | 1   | 0    |
| 0 | 1 | 1   | 0   | 1    |
| 1 | 0 | 0   | 1   | 0    |
| 1 | 0 | 1   | 0   | 1    |
| 1 | 1 | 0   | 0   | 1    |
| 1 | 1 | 1   | 1   | 1    |

## Assumptions
- Built from two half adders and one OR gate.

## Circuit
![Full adder](full_adder.jpeg)

## Logisim truth table
![Analyze Circuit table](full_adder_TT.jpeg)

## What I learned
- A full adder can be made from two half adders and an OR gate.
- Reusing a subcircuit keeps the design tidy.
