- [Wiki](https://github.com/bertiniteam/b2/wiki)
- [Summary](#Summary)
- [Structure](#Structure)
- [Dependencies](#Dependencies)
- [Compiling the core](#Compiling-the-core)
- [Notes for developers](#Notes-for-developers)
- [Notes on Ubuntu installation](#Notes-on-Ubuntu-installation)

##Summary

We are partway through the development of Bertini 2.

As a user, please consider [Bertini 1.x](http://bertini.nd.edu)...  and consider getting involved in Bertini2 as a tester!

Some light notes on the future and current state of Bertini 2 are below.

##Structure

Bertini 2 is written with extensibility and integration in mind.  To this end, the program consists of two parts: an interactive system written from Python, and a computational core library written mainly in C++.  The third major part, a command-line program consuming and producing files is incoming.  This paradigm have several important traits:

- The blackbox executable will be standalone and non-interactive, ensuring that it can continue to run on queued systems, in which all input from the console (think `std::cin`) is ignored and the program simple takes empty input everywhere.  Bertini 1.x currently has several interactive modes, which are inaccessible if the program is called in a queue.  Hence, we are moving this interactivity to a Python front end ensures that these modes are available even on a supercomputer, without awkward hacks.
- The core will be scriptable.  By using Python as the front end, all algorithms will be callable from Python scripts.  Hence, an option for Bertini 2 input format will be a `.py` file.  Legacy Bertini Classic input files will continue to be fully supported, but future algorithm implementation is not guaranteed without moving to the new system.  We do guarantee all current functionality from Bertini 1 will be implemented and exposed.
- All algorithms will be available with convenient user wrappers or layers of indirection.  As a consequence of integrating with Python, Bertini itself will provide the necessary Python layer, exposing classes and methods to Python.  This will remove a considerable barrier to entry for many users.  The major burden becomes one of learning Python, rather than template C++.
- The interactive frontend is available for free, and is open source!  No expensive software required.

##Dependencies

Bertini 2 depends on several C++ and C libraries, available under their respective licenses.  See the licenses folder in the repo.  Install these packages using your operating system's package manager if possible.  On OSX, the author recommends Homebrew.

- Eigen (version 3.2.x works, but the upcoming beta 3.3 has a few issues).
- Boost (version 1.58 or later, 1.61 or later for an important optimization), including Boost.Python if you wish to build the Python bindings (not in the official repo yet).  Be sure your Boost.Python is built against the same versions of Python and Boost you will be using.  I promise, this is important.  Version mismatches cause compilation problems.  

Boost should be built with a compiler which can use the C++14 standard.  Recent GCC (4.9.2 or later, 5 may require `-fpermissive`) and Clang both support C++14.  Use the same compiler from the libraries to build Bertini 2.

You also need recent versions of these tools to build:  

- Libtool -- I don't know
- Automake -- 1.13
- Autoconf -- 2.6.8

You must install these prior to building.  Use your package manager.


##Compiling the core

Currently, to compile this project, you need to

1) Generate the `configure` script, some other m4 macros, etc, so that the build system is complete.  This requires the autotools, modern versions.  The command for this is

    autoreconf -vfi

The `-vfi` flags are for `(v)`erbose, `(f)`orce, and `(i)`nstall.  If this step fails, you almost certainly have outdated autotools software, most namely `automake`, `autoconf`, and `libtool`.  Update your tools as necessary.

On Linux machines, you probably have to run the command

    libttoolize

in order to get `autoreconf` to work.  This is notably true if you see `error: possibly undefined macro: AC_ENABLE_STATIC` during `autoreconf`.  You only have to do this once, unless you delete your clone of the repo.

Next, engage in the standard build process for any software built using the autotools.

2) `./configure` (with your options).  

* One common options right now is `--disable-thread_local` for OSX Xcode 7 and before.  
* Another is `--disable-expression_templates`, used for versions of Boost 1.58-1.60, unless you patch according to the notes found [here](https://github.com/bertiniteam/b2/issues/30), my post from May 31 2016.  Sorry, these notes currently aren't the best; feel free to contribute some!
* MacPorts users will probably want `CPPFLAGS="-I/opt/local/include" LDFLAGS="-L/opt/local/lib"`, since `/opt/local` isn't in the standard set of places to look for headers or libraries, and this is the default MacPorts location.

3) `make`  I strongly recommend you use parallel make, invoked as `make -j 8` if you want 8 threads (you do).  Memory is heavily used due to templates, so if your system 'freezes', let it catch up, and run with fewer threads next time.  Or, get more RAM if you can.  

4) If you want to, you can run the test programs.  So far, in various branches of development, there are:

* `b2_class_test`
* `b2_classic_compatibility_test`
* `b2_timing_test`
* `tracking_basics_test`
* `endgames_test`
* `pool_test`
* `settings_test`

They are built using the `Boost.UnitTest` library, and can produce a variety of output files, and be run in a variety of modes.  These options are not documented here.  Instead, consult the Boost.UnitTest documentation for instructions.  You can also invoke `--help` on the test exectubles.

To build the test modules, just `make` them.  E.g., `make b2_class_test` or `make tracking_basics_test`.

The test modules are set up to be run as part of the traditional `make check` method.  To build and run all tests, simply `make check`.  If you get failures, please let a dev know.

-------------

## Notes for developers

If you add files to the project, or wish to add a compiled program, etc, you modify the `b2/core/Makefile.am`, and a `b2/core/path/to/Makemodule.am` file, or possibly create a `Makemodule.am file` at the correct location.  If you need help with this, please contact Daniel Brake `danielthebrake@gmail.com`

Please do not commit autotools-built files to the repository, including the configure script, any file in the created b2/core/config/ folder, or the others.  There is a chance you may have to add a m4 macro or something, and this is ok.  Do what you need, but commit only the source files, not generated files.

Please maintain this file by editing it as necessary.


## Notes on Ubuntu installation

You must have a compiler compatible with C++14 installed.  For installation of gcc-4.9, see [this link](https://askubuntu.com/questions/466651/how-do-i-use-the-latest-gcc-4-9-on-ubuntu-14-04).

