## Using Bertini2's C++ core as a library


## Philosophical or arbitrary choices

### Constructing polynomial systems

We wanted to be able to produce polynomials (and other evaluable objects) in C++, without the need to write strings or do other deserialization.  So, we want to be able to make variables, coefficients, and other objects, and do arithmetic with them.  Hence, we chose to implement polynomials using a classical tree.  Nodes are polymorphic, derived from a common Node type.  There are operators and symbols.

We have explicitly disallowed the use of double-precision numbers as best as we can in the construction of systems.  Doubles converted to high-precision numbers yield noise at the end of the result.  Hence, results are less predictable than construction from strings, or the direct representation of numbers using operators or rationals.  

That is, seek to use `mpq_rational(29/3)` rather than `29/3` (which truncates due to integer arithmetic), or `9.66666666666666666` which will be about within 16 digits of the number 29/3, but if you are tracking in higher precision, will be an incorrect representation of the number.

Use integers and rationals when you can, and floats if you must.  But avoid the use of doubles, particularly if you will be tracking in higher precision.  This is enforced by making the user work a little harder to construct systems from double-precision coefficients.

### The use of shared pointers as nodes

### The use of templates throughout the code