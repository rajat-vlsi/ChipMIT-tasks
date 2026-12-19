# 4:1 Multiplexer

## Aim
Build a 4:1 multiplexer from basic logic gates in Logisim and verify its behaviour.

## Design
Y = S1'.S0'.I0 + S1'.S0.I1 + S1.S0'.I2 + S1.S0.I3

## Function table
| S1 | S0 | Y  |
|----|----|----|
| 0  | 0  | I0 |
| 0  | 1  | I1 |
| 1  | 0  | I2 |
| 1  | 1  | I3 |

## Assumptions
- Built using NOT, 3-input AND and a 4-input OR gate only.
