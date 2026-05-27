
Bertini2 is written in C++ and Python, making use of a variety of libraries.  These are described below, along with other tools useful or necessary for development.

### C++

c++17 is the minimal standard

The following [programming idioms](https://en.wikipedia.org/wiki/Programming_idiom) should be used, where possible:

* [move-enabled classes](http://www.cprogramming.com/c++11/rvalue-references-and-move-semantics-in-c++11.html)
* [copy-and-swap](https://stackoverflow.com/questions/3279543/what-is-the-copy-and-swap-idiom)
* do you have some suggestions?  [here](https://en.wikibooks.org/wiki/More_C%2B%2B_Idioms) is a list of examples.

additionally, all C++ functions, members, and methods should be well-documented using [Doxygen](http://www.stack.nl/~dimitri/doxygen/), and in Python/Boost.Python bindings, using Sphinx.

[Here at stackoverflow.com](https://stackoverflow.com/questions/4421706/operator-overloading/4421719#4421719) is a great post about operators.

A post about optimization is [here at eventhelix.com](https://www.eventhelix.com/RealtimeMantra/basics/OptimizingCAndCPPCode.htm)


### GMP/MPFR/MPC

'The' solution to long numbers.  We specifically use the Boost.Multiprecision library, and the GMP, MPFR, and MPC backends.

### [Boost](http://www.boost.org)

Specific libraries we use:

1. [Boost.Multiprecision](https://www.boost.org/library/latest/multiprecision/)
2. [Boost.Filesystem](https://www.boost.org/doc/libs/latest/libs/filesystem/doc/index.htm)
3. [Boost.Test](https://www.boost.org/doc/libs/latest/libs/test/doc/html/index.html)components/test_tools/reference/index.html)
4. [Boost.Python](https://www.boost.org/library/latest/python/)

### Eigen

A templated linear algebra library, [Eigen](https://libeigen.gitlab.io/) is capable of performing linear algebra with user-defined number types.  Their [documentation](http://eigen.tuxfamily.org/index.php?title=Main_Page#Documentation) has some nice tutorials and a quick-start guide.  

* [another tutorial](http://www.quantstart.com/articles/Eigen-Library-for-Matrix-Algebra-in-C)
* [On using OpenMP](https://libeigen.gitlab.io/eigen/docs-nightly/TopicMultiThreading.html)
* [On extending the Eigen types](https://libeigen.gitlab.io/eigen/docs-nightly/TopicCustomizing_CustomScalar.html), which we have done in Bertini 2.


### GitHub

The gracious host for this free project.


