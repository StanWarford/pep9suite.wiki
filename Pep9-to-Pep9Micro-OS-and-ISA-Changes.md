Pep9Micro has changed Pep9's OS is several ways.
* Clears index register on trap.
* Increment program counter for nonunary traps in trap handler, not hardware.
* .ALIGN's work before a burn.
* Each of the I/O ports are now two bytes wide.
* NOP0 is now a native instruction.
* LDBA charIn,d will load an EOT if there is no buffered input.

# Clear index register on trap
In Pep9, there exists a bug in the operating system caused when the hi order byte of the index register contains a non-zero value and a nonunary trap is triggered. The junk in the hi order byte causes the index call in the trap handler to fail.

The issue is described in more depth [here](https://github.com/StanWarford/pep9micro/wiki/Pep9-OS-Bug).

# Increment PC on nonunary trap
Pep9Micro's operating system now increments the program counter by two for nonunary traps. In previous versions of Pep9, the hardware was responsible for detecting nonunary traps, and then increment the program counter accordingly.

This calculation, while easy for an ISA level simulator, required a good number of microcode lines to implement, and blurred the division between the trap handler in the OS and the trap mechanism in the hardware.

From a pedagogical perspective, it is better if the operating system is soley responsible for handling trap behaviors, with the trapping mechanism doing as little as possible to give the OS the data it needs.

While moving the PC incrementation to the OS requires more instructions to execute (and thus more cycles to run), it cleans up the intent of the trap mechanism and makes the trap mechanism adhere to the RTL of the trap instruction.

# NOP0 is now a native instruction
In Pep/9, NOP0 is specified as a unary no-operation trap. While designing Pep9Micro, it was noticed that a NOP was necessary form aligning call targets to the correct byte boundaries. NOP0 and NOP1 were the only unary instructions that performed no meaningful work, but the overhead incurred by the trap would outweigh the benefit of aligning call targets by an order of magnitude.

So, for this reason, NOP0 has been repurposed as a native unary no-operation.