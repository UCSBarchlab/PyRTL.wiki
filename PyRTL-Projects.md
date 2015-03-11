These are ideas for projects to implement in pyrtl. They might be libraries/packages/cores that a general user could find useful, or improvements to the features and functionalities of pyrtl itself.

# Write in PyRTL

### Hardware Blocks
A generally useful block you might put in your design.
- Simple bus controller
  - I2C, Spi, or Amba
- Do pyrtl implementation of [standard synthesis benchmarks](http://bears.ece.ucsb.edu/cad/)
- Wallace Tree (multiplier)
- Cogge Stone Adder (and other adders)
- Floating Point Unit

### Example Hardware
A larger, more fully-fleshed-out hardware system.
- MIPS core (R2000 already done)
  - Update implementation to most recent pyrtl
  - Do a more modern MIPS implementation (e.g., R3000)
  - Include more/all syscalls to run real software
- A re-write of our SurfNOC network on chip router in pyrtl
  - the verilog is available in another archlab repo
- GPU (not started)

### Libraries
 building domain-specific hardware
- Signed operations library that uses two's complement
  - implement comparisons
  - wirevector from signed in
- Crypto library
  - montgomery multiplication
  - modular exponentiation
  - basic RSA implementation to test completeness
  - support for long words over multiple cycles?
  - ideal system would look somewhat like crypto psuedocode
- Neural Network library
  - implementation of basic perceptron / neuron
  - allow for arbitrary multi-level networks for neurons 
  - much of the "special sauce" of NN is in the interconnect structure
  - ideally it would automatically generate back-prop training 
- Hardware Controller Specification Languages
  - NFA based language for specifying hardware control blocks
  - [Example prior language](http://www.cs.ucsb.edu/~sherwood/pubs/CASES-controlarch.pdf)
  - [Example machine built in language](http://www.cs.ucsb.edu/~sherwood/pubs/CASES-embeddedMT.pdf)

# Write PyRTL

### Extensions/Improvements
Making pyrtl more usable or more efficient.
- Synthesis support for comparison operations (decomposition)
- Map ROMs to mux trees
- Support for Content Addressable Memory / TCAM
- configurable synthesis targeting different adder/multipliers
- numerous pending issues on the issue tracker

### VLSI
VLSI stands for Very Large Scale Integration.
- Place and route (this is a big important one)
  - example open source equivalent is [QRouter](http://opencircuitdesign.com/qrouter/)
  - want to find simple new algorithm
- Investigate standard cell chip production
  - start with really small verilog design and push through ECE tools
  - this would serve as reference to guide pyrtl flow

### Integration with Formal Solver
- Use Z3 (no root level imports please though) to implement various checks
  - for example, equivalence checking

### Advanced Tasks
- NAND Synthesis 