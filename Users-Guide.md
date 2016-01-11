##Bertini 2 users' guide

We are at the beginning of the development of Bertini 2.

As a user, consider [Bertini 1.x](http://bertini.nd.edu) until Bertini 2 is further along...

Some light notes on the future and current state of Bertini 2 are below.

##Bertini 2 Structure

Bertini 2 is being rewritten with extensibility and integration in mind.  To this end, the program will consist of two parts: an interactive system written from Python, and a computational core written mainly in C++.  This paradigm have several important traits:

- The core will be standalone and non-interactive, ensuring that it can continue to run on queued systems, in which all input from the console (think `std::cin`) is ignored, and the program simple takes empty input everywhere.  Bertini 1.x currently has several interactive modes, which are inaccessible if the program is called in a queue.  Moving this interactivity to a Python front end ensures that these modes are available even on a supercomputer.
- The core will be scriptable.  By using Python as the front end, all algorithms will be callable from Python scripts.  Hence, Bertini 2 input will be in that form -- a `.py` file.  Legacy Bertini Classic input files will continue to be supported, but future algorithm implementation may not be supported.  We guarantee all current functionality from Bertini 1 will remain.
- All algorithms will be available without user wrappers or layers of indirection.  As a consequence of integrating with Python, Bertiniteam itself will provide the necessary Python layer, exposing classes and methods to Python.  This will remove a considerable barrier to entry for many users.  The major burden becomes one of learning Python.
- An interactive front end will be available for free, and will be open source.  No expensive software required.

##Software dependencies

Bertini 2 depends on several libraries, available under their respective licenses.  Install them using your operating system's package manager.  On OSX, the author recommends Homebrew.

- Eigen (version 3 or later)
- Boost (version 1.58 or later), including Boost.Python if you wish to build the Python bindings (not in the official repo yet).

The above libraries should be built with a compiler which can use the C++14 standard.  Recent GCC and Clang both support C++14.  Use the same compiler to build Bertini 2.

You also need these tools to build:

- Libtool
- Automake
- Autoconf

Install these prior to building.


##Building the current state of the non-interactive computational core

As a developer, to compile this project, you need to

1) Regenerate the configure script, and some other m4 macros, etc, so that the build system is complete.  This requires the autotools, modern versions.  The command for this is

    autoreconf -vfi

The `-vfi` flags are for `(v)`erbose, `(f)`orce, and `(i)`nstall.  If this step fails, you almost certainly have outdated autotools software, most namely `automake`, `autoconf`, and `libtool`.  Update your tools as necessary.

On Linux machines, you may have to run the command

    libttoolize

in order to get `autoreconf` to work.  This is notably true if you see `error: possibly undefined macro: AC_ENABLE_STATIC` during `autoreconf`.

As a user, or maintainer, engage in the standard build process for any software built using the autotools.

2) `./configure` (with your options)

3) `make`

Then, if you want to, you can run the test programs.  So far, in various branches of development, there are:

* `b2_class_test`
* `classic_test`
* `b2_timing_test`
* `tracking_basics_test`

They are built using the `Boost.UnitTest` library, and can produce a variety of output files, and be run in a variety of modes.  These options are not documented here.  Instead, consult the Boost.UnitTest documentation for instructions.

To build the test modules, just `make` them.  E.g., `make b2_class_test` or `make tracking_basics_test`.

The test modules are set up to be run as part of the traditional `make check` method.  To build and run all tests, simply `make check`.

-------------

### Notes for developers:

If you add files to the project, or wish to add a compiled program, etc, you modify the `b2/core/Makefile.am`, and a `b2/core/path/to/Makemodule.am` file, or possibly create a `Makemodule.am file` at the correct location.  If you need help with this, please contact Daniel Brake `danielthebrake@gmail.com`

Please do not commit autotools-built files to the repository, including the configure script, any file in the created b2/core/config/ folder, or the others.  There is a chance you may have to add a m4 macro or something, and this is ok.  Do what you need, but commit only the source files, not generated files.

Please maintain this file by editing it as necessary.


## Notes on Ubuntu installation

You must have a compiler compatible with C++14 installed.  For installation of gcc-4.9, see [this link](https://askubuntu.com/questions/466651/how-do-i-use-the-latest-gcc-4-9-on-ubuntu-14-04).

