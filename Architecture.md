## Registers

The K12 has 4 8-bit data registers, imaginatively named `A`, `B`, `C` and `D`. Any register can be used as the source or destination of a data move operation, but not all of them can be used for other tasks. Some examples are:

* The ALU can only perform operations on `A` and `B`, or on `A` and an immediate value.
* Registers `C` and `D` together specify a 16-bit value that is used as the address for memory load/store operations and for indirect jumps.
* Only `A` can be used as the destination for a memory load / IO port read, or as the source for a memory store / IO port write.

The K12 has a 16-bit program counter register, which holds the address of the currently executing instruction. The implementation also has two 1-bit registers, one holding whether or not the CPU is in "halt" mode and the other holding a flag indicating if the next instruction should be skipped.

Unlike many conventional CPUs, the K12 has no additional registers; most prominently, the processor has no instuction register; instead, the instruction is loaded from program memory and fed directly into the control logic. Due to this, the maximum clock frequency of the processor is reduced; however, merging the traditional fetch and execute steps into a single clock cycle removes the need for a state register and greatly simplifies the control circuitry.

Additionally, the CPU has no status flags. Information from ALU operations such as whether the result is zero or negative is discarded, and the conditional flow control instructions (the four conditional skip instructions) instead incorporate a subtraction calculation as part of the instruction.

## Memory

The K12 has separate program and data memory spaces. The program memory space consists of 65536 16-bit instruction words, while the data memory space consists of 65536 8-bit data bytes.

As described above, the CPU loads the current instruction in parallel with execution of the instruction; because of this, there is no way to implement a single-cycle "load from program memory" instruction as the program memory bus is in use for every instruction. While this is not a major issue for small programs, more complex programs may require lookup tables and stored strings. A possible way to implement this may be to map a seperate EEPROM chip into the data space; conveniently, the 28256 EEPROM chips and 62256 SRAM chips have almost identical interfaces, so this could be accomplished by simply swapping one of the two RAM chips out for an EEPROM chip.

## I/O ports

All communication with peripherals is done through I/O ports, which are like special memory locations that can be read from and written to. The K12 has 8 input ports and 8 output ports. The interface of these ports is deliberately abstracted away from what the ports actually do, which will at some point be described in a different page. For the context of this specification, these ports are assumed to do *something*, but exactly what is left undefined.

## Instruction set

The 16-bit instruction word is divided into four fields `o`, `m`, `f` and `i` as follows:

    o: bits 15 to 12
    m: bit 11
    f: bits 10 to 8
    i: bits 7 to 0

where bit 15 is the most signficant and bit 0 is the least significant.

Fields `o` and `m` determine the instruction that will be executed, `i` is an immediate operand and `f` refers to an ALU function or condition flag. Not all fields are used in all instructions.

If field `m` has the value `1`, the instruction is a `MOV` (data move) instruction. If it has the value `0` however, the instruction is one of 16 as selected by the `o` field according to the following table:

Value of `o` (binary) | Instruction | Description
--------------------- | ----------- | ------------------------------------------
`0000`                | `CDINC`     | Increment CD
`0001`                | `RDIO`      | Read IO port
`0010`                | `LDCD`      | Load from data memory (addressed by CD)
`0011`                | `LDI`       | Load from data memory (immediate address)
`0100`                | `CDDEC`     | Decrement CD
`0101`                | `WRIO`      | Write IO port
`0110`                | `STCD`      | Store to data memory (addressed by CD)
`0111`                | `STI`       | Store to data memory (immediate address)
`1000`                | `SKBF`      | Compute A - B and skip if flag true
`1001`                | `SKIF`      | Compute A - i and skip if flag true
`1010`                | `SKBNF`     | Compute A - B and skip if flag false
`1011`                | `SKINF`     | Compute A - i and skip if flag false
`1100`                | `RJMP`      | Jump relative
`1101`                | `RCALL`     | Save PC and jump relative
`1110`                | `LJMP`      | Jump to CD
`1111`                | `HALT`      | Halt processor

### `MOV`

The `MOV` instruction copies an 8-bit data word from a source to a destination.

The `o` field is divided into two parts: the upper two bits (referred to as `d`) denote the destination as follows:

Value of `d` (binary) | Data destination
--------------------- | --------------------------------------------------------
`00`                  | Register A
`01`                  | Register B
`10`                  | Register C
`11`                  | Register D

Likewise, the lower two bits (referred to as `s`) determine the source, according to the following table:

Value of `s` (binary) | Data source
--------------------- | --------------------------------------------------------
`00`                  | ALU (using register A and register B as operands)
`01`                  | ALU (using register A and the `i` field as operands)
`10`                  | Register C
`11`                  | Register D

When the data source is the ALU (`s` is `00` or `01`), the ALU function is determined by the `f` field. The ALU takes two 8-bit values as operands; operand X is always the contents of register A, while operand Y is either the contents of register B or the 8-bit `i` instruction field. The meaning of the `f` field in this circumstance is as follows:

Value of `f` (binary) | ALU function
--------------------- | --------------------------------------------------------
`000`                 | `X`
`001`                 | `X & Y` (bitwise AND)
`010`                 | `X | Y` (bitwise OR)
`011`                 | `X ^ Y` (bitwise XOR)
`100`                 | `X + Y`
`101`                 | `X - Y`
`110`                 | `X >> 1` (arithmetic right shift)
`111`                 | `Y`

As mentioned earlier, the K12 has no flag registers, so there is no need to compute any zero/negative/carry/overflow information from ALU operations within `MOV` instructions.

Pseudocode:

`s`  | `f`   | Operation
---- | ----- | -----------------------------------------------------------------
`00` | `000` | `(d) <- A         PC <- PC + 1`
`00` | `001` | `(d) <- A & B     PC <- PC + 1`
`00` | `010` | `(d) <- A | B     PC <- PC + 1`
`00` | `011` | `(d) <- A ^ B     PC <- PC + 1`
`00` | `100` | `(d) <- A + B     PC <- PC + 1`
`00` | `101` | `(d) <- A - B     PC <- PC + 1`
`00` | `110` | `(d) <- A >> 1    PC <- PC + 1`
`00` | `111` | `(d) <- B         PC <- PC + 1`
`01` | `000` | `(d) <- A         PC <- PC + 1`
`01` | `001` | `(d) <- A & i     PC <- PC + 1`
`01` | `010` | `(d) <- A | i     PC <- PC + 1`
`01` | `011` | `(d) <- A ^ i     PC <- PC + 1`
`01` | `100` | `(d) <- A + i     PC <- PC + 1`
`01` | `101` | `(d) <- A - i     PC <- PC + 1`
`01` | `110` | `(d) <- A >> 1    PC <- PC + 1`
`01` | `111` | `(d) <- i         PC <- PC + 1`
`10` | -     | `(d) <- C         PC <- PC + 1`
`11` | -     | `(d) <- D         PC <- PC + 1`

where `(d)` represents `A`, `B`, `C` or `D` as selected by the `d` instruction field.

### `CDINC`

The `CDINC` instruction increments the `CD` register pair by 1. In other words, register `D` is incremented, and if that operation resulted in overflow (i.e. a transition from `0xFF` to `0x00`), register `C` is also incremented.

Pseudocode:

    {C,D} <- {C,D} + 1
    PC <- PC + 1

Alternatively,

    let result = (C<<8 | D) + 1
    C <- (result >> 8) & 0xFF
    D <- result & 0xFF
    PC <- PC + 1

### `RDIO`

The `RDIO` instruction reads a value from the input port identified by the least significant 3 bits of the `i` field. This value is then stored into register A.

Pseudocode:

    A <- IN[i & 0x7]
    PC <- PC + 1

### `LDCD`

The `LDCD` instruction loads the byte from data memory addressed by the contents of the `CD` register pair. This byte is then stored into register `A`.

Pseudocode:

    A <- DATAMEM[{C,D}]
    PC <- PC + 1

Alternatively,

    A <- DATAMEM[(C << 8) | D]
    PC <- PC + 1

### `LDI`

The `LDI` instruction loads the byte from data memory addressed by the `i` field of the instruction. This byte is then stored into register `A`. Note that since the `i` field is only 8 bits wide, only the first 256 addresses of data memory can be addressed by this instruction.

Pseudocode:

    A <- DATAMEM[i]
    PC <- PC + 1

### `CDDEC`

The `CDDEC` instruction decrements the `CD` register pair by 1. In other words, register `D` is decremented, and if that operation resulted in overflow (i.e. a transition from `0x00` to `0xFF`), register `C` is also decremented.

Pseudocode:

    {C,D} <- {C,D} - 1
    PC <- PC + 1

Alternatively,

    let result = (C<<8 | D) - 1
    C <- (result >> 8) & 0xFF
    D <- result & 0xFF
    PC <- PC + 1

### `WRIO`

The `WRIO` instruction writes the contents of register A to the output port identified by the least significant 3 bits of the `i` field.

Pseudocode:

    OUT[i & 0x8] <- A
    PC <- PC + 1

### `STCD`

The `STCD` instruction stores the contents of register A into data memory at the address specified by the contents of the `CD` register pair.

Pseudocode:

    DATAMEM[{C,D}] <- A
    PC <- PC + 1

Alternatively,

    DATAMEM[(C << 8) | D] <- A
    PC <- PC + 1

### `STI`

The `STI` instruction stores the contents of register A into data memory at the address specified by the `i` field of the instruction. Note that since the `i` field is only 8 bits wide, only the first 256 addresses of data memory can be addressed by this instruction.

Pseudocode:

    DATAMEM[i] <- A
    PC <- PC + 1

### `SKBF`, `SKIF`, `SKBNF`, `SKINF`

These instructions (collectively known as "skip" instructions) compute the difference of two operands and cause the next instruction to be skipped depending on the value of a particular condition flag.

Instruction | Value computed | Action taken
----------- | -------------- | -------------------------------------------------
`SKBF`      | `A - B`        | Skip if flag is true
`SKIF`      | `A - i`        | Skip if flag is true
`SKBNF`     | `A - B`        | Skip if flag is false
`SKINF`     | `A - i`        | Skip if flag is false

where `A` and `B` represent the contents of the respective registers, and `i` is the `i` field of the instruction.

The flag is selected by the `f` field of the instruction according to the following table:

Value of `f` (binary) | Flag    | Flag definition
--------------------- | ------- | ----------------------------------------------
`000`                 | `Z/EQ`  | True if result is equal to zero (modulo 256). Equivalently, true if the two operands are equal.
`001`                 | `N`     | True if bit 7 (the MSB) of the result is set. Equivalently, true if the result truncated to 8 bits is negative.
`010`                 | `B/ULT` | True if the subtraction operation resulted in a borrow. Equivalently, true if the first operand is less than the second operand, considering them as unsigned numbers.
`011`                 | `V`     | True if the subtraction operation resulted in an overflow (i.e. the addition of two negative values produced a positive one, or vice versa).
`100`                 | `B/ULT` | Same as above.
`101`                 | `ULE`   | True if the first operand is less than or equal to the second operand, considering them as unsigned numbers.
`110`                 | `SLT`   | True if the first operand is less than the second operand, considering them as signed numbers.
`111`                 | `SLE`   | True if the first operand is less than or equal to the second operand, considering them as signed numbers.

The logic for calculating these flags is depicted in [cond.sch][] (requires `gschem` to view). It is also summarised here, in the form of Boolean expressions:

Flag    | Expression
------- | ----------------------------------------------------------------------
`Z/EQ`  | `not (Q[7] or Q[6] or Q[5] or Q[4] or Q[3] or Q[2] or Q[1] or Q[0])`
`N`     | `Q[7]`
`B/ULT` | `not CO`
`V`     | `(Q[7] xor X[7]) and (Q[7] xor Y[7])`
`ULE`   | `B/ULT or Z/EQ`
`SLT`   | `N xor V`
`SLE`   | `SLT or Z/EQ`

where:

* `X` represents the bits of the first operand (register A)
* `Y` represents the bits of the second operand (register B or the `i` field)
* `R` represents the bits of the result
* `CO` represents the carry-out of the adder (where the adder takes `X` and the bitwise negation of `Y` as operands, and has a carry in of `1`)

[cond.sch]: https://github.com/kierdavis/k12/blob/master/eda/boards/alu/schematics/cond.sch

Pseudocode:

    if (flag) then
        PC <- PC + 2
    else
        PC <- PC + 1
    end

### `RJMP`

The `RJMP` instruction performs a relative jump by adding a signed constant to the program counter. The `f` and `i` fields of the instruction are concatenated to form an 11-bit value (i.e. the lowest 11 bits of the instruction word); this value is sign-extended to the width of the program counter, and then added to to. This addition operation occurs *instead of*, not in addition to, the usual increment to the program counter after each instruction; therefore, the offset value is relative to the start the `RJMP` instruction.

For example, an `RJMP` with an offset of `1` causes execution to jump to the instruction immediately after the `RJMP`, making the `RJMP` essentially a no-operation). Likewise, an `RJMP` with an offset of `0` causes execution to jump back to the same `RJMP`, producing an infinite loop.

Pseudocode:

    PC <- PC + signextend((f << 8) | i)

### `RCALL`

The `RCALL` instruction performs a relative call by first saving the contents of the program counter to registers `C` and `D`, then adding a signed constant to the program counter. The format of this constant is discussed in the description for the `RJMP` instruction above.

Pseudocode:

    {C,D} <- PC
    PC <- PC + signextend((f << 8) | i)

Alternatively,

    C <- (PC >> 8) & 0xFF
    D <- PC & 0xFF
    PC <- PC + signextend((f << 8) | i)

### `LJMP`

The `LJMP` instruction performs a long jump by copying the 16-bit value stored in registers `C` and `D` to the program counter register. As well as being used to implement indirect jumps (e.g. for jump tables), it can also be used to return from a subroutine when it is used in conjunction with the `RCALL` instruction.

Pseudocode:

    PC <- {C,D}

Alternatively,

    PC <- (C << 8) | D

### `HALT`

The `HALT` instruction halts the processor. Technically, this instruction will set a flag that disables all of the CPU registers; it does not disable the clock or remove power from any subsystems, so input/output modules may still continue to function.
