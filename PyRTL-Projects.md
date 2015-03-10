These are ideas for projects to implement in pyrtl. They might be libraries/packages/cores that a general user could find useful, or improvements to the features and functionalities of pyrtl itself.

# Write in PyRTL

### Hardware Blocks
A generally useful block you might put in your design.
- Floating Point Unit
- Simple bus controller
  - I2C, Spi, or Amba
- Do pyrtl implementation of standard synthesis benchmarks
- Wallace Tree (multiplier)
- Cogge Stone Adder (and other adders)

### Example Hardware
A larger, more fully-fleshed-out hardware system.
- MIPS core (R2000 already done)
  - Update implementation to most recent pyrtl
  - Do a more modern MIPS implementation (e.g., R3000)
  - Include more/all syscalls to run real software
- GPU (not started)

# Write PyRTL

### Extensions/Improvements
Making pyrtl more usable or more efficient.
- Signed operations library
- Map ROMs to mux trees
- Content Addressable Memory?
- Unsigned > and < support for synthesis (decomposition)

### VLSI
VLSI stands for Very Large Scale Integration.
- Place and route
- Investigate standard cell chip production

### Advanced Tasks
- NAND Synthesis 