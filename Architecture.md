## Registers

The K12 has 4 8-bit data registers, imaginatively named `A`, `B`, `C` and `D`. Any register can be used as the source or destination of a data move operation, but not all of them can be used for other tasks. Some examples are:

* The ALU can only perform operations on `A` and `B`, or on `A` and an immediate value.
* Registers `C` and `D` together specify a 16-bit value that is used as the address for memory load/store operations and for indirect jumps.
* Only `A` can be used as the destination for a memory load / IO port read, or as the source for a memory store / IO port write.

The K12 has a 16-bit program counter register, which holds the address of the currently executing instruction. The implementation also has two 1-bit registers, one holding whether or not the CPU is in "halt" mode and the other holding a flag indicating if the next instruction should be skipped.

Unlike many conventional CPUs, the K12 has no additional registers; most prominently, the processor has no instuction register; instead, the instruction is loaded from program memory and fed directly into the control logic. Due to this, the maximum clock frequency of the processor is reduced; however, merging the traditional fetch and execute steps into a single clock cycle removes the need for a state register and greatly simplifies the control circuitry.

Additionally, the CPU has no status flags. Information from ALU operations such as whether the result is zero or negative is discarded, and the conditional flow control instructions (the four conditional skip instructions) instead incorporate a subtraction calculation as part of the instruction.