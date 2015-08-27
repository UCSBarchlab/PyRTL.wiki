# PyRTL Projects

These are ideas for projects to implement in pyrtl including libraries, packages, or RTL cores that a general user could find useful, or improvements to the features and functionalities of pyrtl itself.  If you are starting to working on one of these projects please add it to the issue tracker and assign it to yourself so we can coordinate better and have a place to discuss options.  High priority features ***look like this***.

## Things to write in PyRTL

### Useful Hardware Blocks (for rtllib/)
- Create a set of generally useful blocks you might put in designs
- Simple bus controller
  - I2C, Spi, Wishbone, or Amba
- ***Do pyrtl implementation of [standard synthesis benchmarks](http://bears.ece.ucsb.edu/cad/)***
- ~~***Wallace Tree*** (multiplier)~~
- ~~Kogge Stone Adder~~ (and other adders)
- Configurable Montgomery Multiply
- Configurable Modular Exp.
- Floating Point Unit

### Full Designs (for rtllib/)
- Implementation of [AMBER](http://opencores.org/project,amber)
  - Open source ARM core, existing compiler tool chains target it
- MIPS core (R2000 already done)
  - Update implementation to use most recent pyrtl
  - Do a more modern MIPS implementation (e.g., R3000)
  - Include more/all syscalls to run real software
- A re-write of our SurfNOC network on chip router in pyrtl
  - the verilog is available in another archlab repo
- GPU (not started)

### Libraries
- Libraries for building domain specific hardware functionality
- ***Signed operations library that uses two's complement***
  - implement comparisons
  - wirevector from signed in
- Pipeline Class
  - Add interlocking
  - Add support for forwarding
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

## Modifications to PyRTL core functionality

### Path to FPGA
- Step 1, [confirm that this open source path to FPGA actually works](http://hackaday.com/2015/08/27/learning-verilog-for-fpgas-hardware-at-last/)
- Step 2, Do it all in PyRTL
 
### Smaller Extensions and Improvements
- Standardize docstrings across pyrtl/
- A nice web front-end for the tutorial
- ~~Automatically run examples as part of tests to verify changes haven't broken them~~
- Moar Tests!  Check/increase unit test coverage
- Map ROMs to mux trees
- Support for Content Addressable Memory / TCAM

### Improved Synthesis (see passes.py)
- ***Add basic synthesis for multiply*** (see issue tracker and useful RTL blocks discussed above)
- Tree-based AND, OR, XOR conversion instead of linear
- Tree-based instead of linear implementation of and_all_bits, or_all_bits, ...
- Smarter use of adders (ripple carry v. kogge-stone)
- Configurable synthesis targeting different adder/multipliers

### VLSI
VLSI stands for Very Large Scale Integration.
- Place and route (this is a big important one)
  - example open source equivalent is [QRouter](http://opencircuitdesign.com/qrouter/)
  - want to find simple new algorithm
- Investigate standard cell chip production
  - ***start with really small verilog design and push through ECE tools***
  - this would serve as reference to guide pyrtl flow

### Integration with Formal Solver
- Use Z3 (no root level imports please though) to implement various checks
  - for example, equivalence checking

### Advanced but harder to classify Tasks
- NAND Synthesis 
- Support for nested recursive hardware blocks

### Hardware Estimators
- check area and critical path estimations against real designs
- add energy estimation and check against real design
- two reference articles: (Guiding Architectural SRAM Models ICCD 2006 for memories,
  Logical Effort for logic blocks and registers)

### ~~Add Debug Mode~~
- ~~track call stack for each wirevector initiated~~
- ~~where all errors thrown tell you where the wire was instantiated that is causing
the problem~~

### ~~Pyrtl to PyPy simulator~~
- ~~Currently simulator is an interpreter which is slow for long runs~~
- ~~create an output pass that will walk through the pyrtl block and output a python simulator
  for the hardware block.  This can be then run with PyPy or even called with "eval" if you really
  want to make things crazy~~