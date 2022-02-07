# Testing and version management

How do we determine which versions of dependencies and environments we support?
Apart from in-repo deps (JSON, Pybind), compiling Arbor depends on a C++ compiler, CUDA, Python, MPI, MPI4PY.

## User platforms

* Ubuntu LTS-latest
* Ubuntu LTS-latest-1
* MacOS-latest
* MacOS-latest-1
* Cray programming environment on Piz Daint
* Programming environment on Juwels Booster (**todo** CI at JSC)
* (Some) Github Action venvs, see [list](https://github.com/actions/virtual-environments)
* Manylinux containers. For compatibility of manylinux tags, see [here](https://github.com/pypa/manylinux#readme)


## Dependencies

## Problematic deps
* [MPI4PY](https://pypi.org/project/mpi4py/). As of early 2021, last release (nov 2019) supports up to PY3.8.
  * As of early 2022, Python 3.10 support is listed. No longer problematic?

### GCC

**Current minimum version** 8.4.0

**Criteria**: upgrade the new version if:
* it is supported by the minimum version of CUDA.
* it is available either by default or can be installed using standard package manager on the supported Linux versions.
#### Note

We've prohibited use of `std::fs`, despite being included in major compilers with C++17, on account of MacOS 10.14 not having the required syscall. We might lift this 

### CUDA

**Current minimum version** 10.0

**Criteria**: upgrade to a new version if:
* It is available on all of the target HPC systems (Piz Daint, Juwels Booster)

### Python

**Current minimum version** 3.6

**Criteria**: upgrade to a new version if:
* it is not more advanced than the version specified by [NEP 29](https://numpy.org/neps/nep-0029-deprecation_policy.html).
* it is available as a `cray-python` version on Piz Daint
* it is available on [labs.ebrains.eu](https://labs.ebrains.eu)
    * The "New Release" of Ebrains defaults to Python 3.8
* Our (eventual) Jupyter Notebook env
  * Google Colab has Python 3.7
* it is available in the supported Linuxes.

### CMake

[Ben] I don't think we have to be precious about long term support for CMake, because CMake keeps changing its behavior, so that supporting versions older than 18-24 months incurs high maintenance overheads.

**Current minimum version** 3.12

**Criteria**:
* Is available as a module on HPC systems
* When arbitrary changes in more recently released versions make supported


