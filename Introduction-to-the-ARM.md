###  Features of ARM Instruction Set
> *  Load-store architecture

> * 3-address instructions

> *  Conditional execution of every instruction

> *  Possible to load/store multiple registers at once

> *  Possible to combine shift and ALU operations in a single instruction

### Data Processing Instruction Format
> * All operands are 32 bits wide and come from registers or are specified as literals in the instruction itself.

> * The result, if there is one, is 32 bits wide and is placed in a register. (There is an exception here: long multiply instructions produce a 64-bit result)

### Data Processing Instruction Format

![Picture1](https://user-images.githubusercontent.com/59948355/122912036-8a4f0180-d375-11eb-8532-377339fd139f.png)

### Immediate Addressing Mode

The desired value is presented as a binary value in the instruction (immediate operand)

Ex
   
  ADD  R3, R3, #1    @ R3:=R3+1

  AND  R8, R7, #0xFF @ R8=R7

  ADD R9, R8, #0XAB

### Register  Addressing Mode

The desired value is in a register and the instruction contains the register number (register operand)

Ex

  MOV RO, R1

  ADD  R0, R1, R2

  SUB R2, R1, R0


