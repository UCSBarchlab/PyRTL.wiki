# PyRTL Core Definition

The most up to date reference is/should always be the comments and implementation of Block from core.py.  They are included here for easier reference and readability.  Understanding these operators is helpful both for debugging and writing transforms.

* Most logical and arithmetic ops are pretty self explanatory, each takes exactly two arguments and they should perform the arithmetic or logical operation specified. OPS: ('&','|','^','n','+','-','*').  All inputs must be the same bitwidth.  Logical operations produce as many bits as are in the input, while '+' and '-' produce n+1 bits, and '*' produced 2n bits.

* In addition there are some operations for performing comparisons that should perform the operation specified.  The '=' op is checking to see if the bits of the vectors are equal, while '<' and '>' do unsigned arithmetic comparison.  All comparisons generate a single bit of output (1 for true, 0 for false).

* The 'w' operator is simply a directional wire and has no logic function.

* The 'x' operator is a mux which takes a select bit and two signals. If the value of the select bit is 0 it selects the second argument, if it is 1 it selects the third argument.  Select must be a single bit, while the other two arguments must be the same length.

* The 'c' operator is the concatenation operator and combines any number of wirevectors (a,b,...,z) into a single new wirevector with "a" in the MSB and "z" (or whatever is last) in the LSB position.

* The 's' operator is the selection operator and chooses, based on a tuple of "elaboration time" integers, a subset of the logic bits from a wire vector to select.  Repeats are accepted (and can be used do sign extension).

* The 'r' operator is a register and on posedge, simply copies the value from the input to the output of the register.

* The 'm' operator is a memory block read port, which supports async reads (acting like combinational logic). Multiple read (and write) ports are possible to the same memory but each 'm' defines only one of those. The operator takes a tuple containing two references: the mem id (uniquely identifying the block memory to read), and a reference to the MemBlock containing this port. The MemBlock should only be used for debug and sanity checks. Each read port has one addr (an arg) and one data (a dest).

* The '@' (update) operator is a memory block write port, which supports syncronous writes (writes are "latched" at posedge).  Multiple write (and read) ports are possible to the same memory but each '@' defines only one of those. The op_param is a tuple containing two references: the mem id, and a reference to the MemoryBlock. Writes have three args (addr, data, and write enable).  The dests should be an empty tuple.  You will not see a written value change until the following cycle. If multiple writes happen to the same address in the same cycle the behavior is currently undefined.