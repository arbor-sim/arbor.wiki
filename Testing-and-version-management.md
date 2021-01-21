# Testing and version management

How do we determine which versions of dependencies and environments we support?
Apart from in-repo deps (JSON, Pybind), compiling Arbor depends on a C++ compiler, CUDA, Python, MPI, MPI4PY.

## User platforms
* Ubuntu LTS-latest
* Ubuntu LTS-latest-1
* MacOS-latest
* MacOS-latest-1

## Problematic deps
* [MPI4PY](https://pypi.org/project/mpi4py/). As of early 2021, last release (nov 2019) supports up to PY3.8.


