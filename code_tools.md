##Coding tools for b2 development

b2 is being written in C++ and python, making use of a variety of libraries.  These are described below, along with other tools useful or necessary for development.

### C++
c++11 being the minimal standard, and desiring to make use of at least one c++14 feature (make_unique)

the following [programming idioms](https://en.wikipedia.org/wiki/Programming_idiom) should be used, where possible:

* [move-enabled classes](http://www.cprogramming.com/c++11/rvalue-references-and-move-semantics-in-c++11.html)
* [copy-and-swap](https://stackoverflow.com/questions/3279543/what-is-the-copy-and-swap-idiom)
* do you have some suggestions?  [here](https://en.wikibooks.org/wiki/More_C%2B%2B_Idioms) is a list of examples.

additionally, all functions, members, and methods should be well-documented using [Doxygen](http://www.stack.nl/~dimitri/doxygen/)

[Here at stackoverflow.com](https://stackoverflow.com/questions/4421706/operator-overloading/4421719#4421719) is a great post about operators.

A post about optimization is [here at eventhelix.com](https://www.eventhelix.com/RealtimeMantra/basics/OptimizingCAndCPPCode.htm)

### python
[isympy](http://www.sympy.org/en/index.html)  --  This library solves the problem of an interactive interface with a symbolic engine.

[csympi](https://github.com/sympy/csympy) -- A C++ library for using Sympy.  Potentially a good library to use.


### GMP/MPFR
'The' solution to long numbers.  We will specifically use the Boost.Multiprecision library

### Boost
Can enough positive things be said about this suite of libraries?  [boost.org](http://www.boost.org)
specific libraries we intend on using:

1. Multiprecision
2. Filesystem
3. Unit_test [tutorial](http://www.boost.org/doc/libs/1_43_0/libs/test/doc/html/tutorials/new-year-resolution.html) [docs (a little dated,but usable)](http://www.boost.org/doc/libs/1_34_1/libs/test/doc/components/test_tools/reference/index.html)
4. Python

### Eigen

A templated linear algebra library, [Eigen](http://eigen.tuxfamily.org/index.php?title=Main_Page) is capable of performing linear algebra with user-defined number types.  Their [documentation](http://eigen.tuxfamily.org/index.php?title=Main_Page#Documentation) has some nice tutorials and a quick-start guide.  The library is really easy to use!

[another tutorial](http://www.quantstart.com/articles/Eigen-Library-for-Matrix-Algebra-in-C)

[On using OpenMP](http://eigen.tuxfamily.org/dox/TopicMultiThreading.html)

[On extending the Eigen types](http://eigen.tuxfamily.org/dox/TopicCustomizingEigen.html)



### GitHub
The gracious host for this free project.

Two nice tutorials:

[Github](https://www.atlassian.com/git/tutorials/setting-up-a-repository)

[Branching](http://nvie.com/posts/a-successful-git-branching-model)

### SourceTree (optional)

[SourceTree](https://www.atlassian.com/software/sourcetree/overview) is a program from [Atlassian](https://www.atlassian.com/), one of many excellent GUI options for project flow.



