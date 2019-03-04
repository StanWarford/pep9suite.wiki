Pep9Micro has changed Pep9's OS is several ways.
* Clears index register on trap.
* Increment program counter for nonunary traps in trap handler, not hardware.
* .ALIGN's work before a burn.
* Each of the I/O ports are now two bytes wide.
* NOP0 is now a native instruction.

# Increment PC on nonunary trap
Pep9Micro's operating system now increments the program counter by two for nonunary traps. In previous versions of Pep9, the hardware was responsible for detecting nonunary traps, and then increment the program counter accordingly.

This calculation, while easy for an ISA level simulator, required a good number of microcode lines to implement, and blurred the division between the trap handler in the OS and the trap mechanism in the hardware.

From a pedagogical perspective, it is better if the operating system is soley responsible for handling trap behaviors, with the trapping mechanism doing as little as possible to give the OS the data it needs.

While moving the PC incrementation to the OS requires more instructions to execute (and thus more cycles to run), it cleans up the intent of the trap mechanism and makes the trap mechanism adhere to the RTL of the trap instruction.