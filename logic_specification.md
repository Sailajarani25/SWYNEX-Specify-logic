# SWYNEX VLSI Design Internship
## Task 1: Digital Logic Specification

### Project Title
2-to-1 Multiplexer (2:1 MUX)

### Objective
The objective of this project is to specify the logic of a 2-to-1 multiplexer using a Boolean expression and truth table.

### Description
A 2-to-1 multiplexer is a combinational digital circuit that selects one of two input signals and sends the selected input to the output.

The circuit has:
- Input A
- Input B
- Select line S
- Output Y

When S = 0, the output is A.
When S = 1, the output is B.

### Boolean Expression

Y = (A AND NOT S) OR (B AND S)

### Truth Table

| S | A | B | Y |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0 |
| 0 | 1 | 0 | 1 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 0 | 0 |
| 1 | 0 | 1 | 1 |
| 1 | 1 | 0 | 0 |
| 1 | 1 | 1 | 1 |

### Logic Operation

The circuit uses:
- NOT gate for the select signal
- Two AND gates
- One OR gate

The output is generated according to:

Y = A·S' + B·S

### Expected Result

The output Y follows input A when S is 0 and follows input B when S is 1.

### Conclusion

The 2-to-1 multiplexer logic has been successfully specified using its Boolean expression, truth table, and logic operation.
