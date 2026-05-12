# Ideal install process

Just install from pip.  `pip install bertini2`.  

# Installing from source

From top level after cloning, just 

```pip install .``` 

Ideally, this should work.  But today is a day the name of which ends in a `y`, so you'll probably be unlucky. But who knows!?!??! Give it a try!!!  

* You should at least have things like `boost`, `boost-python`, `eigen`, `cmake`, `gmp`, `mpfr`, `mpc` installed before this will work, I don't think `pip` will install these dependencies for you.

I find the error messages from `pip install .` from top level rather unhelpful at this time, so probably a more step-by-step will be better.  

---

# Building from source step-by-step


These instructions assume you have CMake, a modern C++ compiler. 
* Bertini 2 is developed on MacOS and Linux.  We also have it working on Windows at this point, with dependencies resolved by Micromamba or similar package manager.
* We're working on pre-built wheels to eliminate this whole building from source thing.  We're almost done as of mid-May 2026.


## Install dependencies, clone the repo

1. Use a package manager to install relevant packages. 
    * We recommend Mamba or Micromamba because they have all of the packages in one spot with the right versions, and they're free  
    * Homebrew on MacOS makes these things kinda easy, too. Using both Homebrew AND Mamba at the same time on MacOS is kinda tricky to get the environment variables right.  I suggest you choose one.

    a. With mamba: `mamba create -n b2 && mamba activate b2`, `mamba install gmp mpfr mpc cmake boost eigen eigenpy libboost-python numpy`. Your system also needs the `build-essential` package, it is likely installed by default.

    b. With another packager manager: `$PACKAGE_MANAGER install gmp mpfr mpc cmake boost eigen boost-python3 build-essential`, `pip install numpy`.   If you're using `apt`, then you need the `*-dev` or `-dev-all` versions of some of these packages. 

2. Clone and move in.  `git clone https://github.com/bertiniteam/b2`, then `cd b2`.


# Installing individual components

Start by installing dependencies, cloning, making an environment, etc.

## Build and install the compiled Core and Python bindings.

3. `mkdir build && cd build`

4. `cmake ..`, adding `-DCMAKE_PREFIX_PATH=$CONDA_PREFIX` if using Mamba/Micromamba/Conda.  If you want to also run the tests, add `-DENABLE_UNIT_TESTING=1`

5. `make install`, or maybe `sudo make install` if needed.

    a. If your computer can handle the heat, try instead `make install -j x`, where x = a number dictating how much resources are dedicated towards compiling. It makes compiling much faster. A modern 32GB Ram laptop can comfortably run `-j 4`. `3` is a good starting point.  I use `12` on my M3 Mac.

ℹ️  If you just want the core software for use with C++, you can stop here. If you want to use Bertini2 with Python, keep going.

## Build the compiled-from-C++ Python bindings

6. `cd b2/python_bindings`

7. Install `eigenpy`.  From Mamba etc, `mamba install eigenpy`.  From Homebrew, `brew install eigenpy`.  

8. `mkdir build && cd build`

9. `cmake ..`, again adding `-DCMAKE_PREFIX_PATH=$CONDA_PREFIX` if using Conda

10. `make install` or `sudo make install`

    a. See note on previous make install step for parallel building

## Install the pure-Python part of the package.  Last step!

11. `cd b2/python`

12. `pip install .`

## Development building with editable install

With `pip install --no-build-isolation -e .`, instead of copying the `.so` to site-packages, Python is told to look in your local build directory. So the workflow becomes:

1. `pip install --no-build-isolation -e .` — once, sets everything up, builds into bld
2. Change C++ code
3. cmake --build bld — recompile
4. import bertini2 — picks up new `.so` immediately