# Arbor KPIs for SGA2

## Features in master

This table lists the features that have been merged into master.
The PRs that implemented the feature can be looked up here:

https://github.com/arbor-sim/arbor/pulls?q=is%3Aclosed

| Feature                    | mc | gpu | Status | Description                                          | PR   | Date |
|----------------------------|----|-----|--------|------------------------------------------------------|------|------|
| 1  Abstract mech backends     |  2 |  2  |  3     | Support user mechanisms and seperate back ends                       | #484 , #487| M2   |
| 2  Optimised SIMD             |  2 |  -  |  3     | Partition loops to optimize SIMD memory access patterns              | #494 | M3   |
| 3  Generalised time sequences |  - |  -  |  3     | implement a single interface for time sequences to replace ad-hoc implementations | #496 | M3   |
| 4  Benchmark cell             |  - |  -  |  3     | Proxy cell type for benchmarking simulation infrastructure           | #500 | M3   |
| 5  C++14 support              |  - |  -  |  3     | Move from C++11 to C++14                                             | #522 | M4   |
| 6  Task-stealing thread pools |  - |  -  |  3     | Replace different threading back ends with optimized task-stealing thread pools | #528 | M4   |
| 7  Installable target         |  - |  -  |  3     | Large refactoring to define public API and make installable target   | #506, #508, #518, #531| M4   |
| 8  Execution contexts         |  2 |  2  |  3     | Flexible run time selection of MPI, thread pool and GPU resources    | #537, #555, #566, #576| M5   |
| 9  General "dry run"          |  2 |  2  |  3     | Dry run mode for benchmarking simulator scaling with reproducable results| #582 | M5   |
| 10 Threading exceptions       |  - |  -  |  3     | Correct propogation of exceptions from thread pool to calling code   | #595 | M6   |
| 11 OS X in CI                 |  - |  -  |  3     | Update Travis CI to test gcc+clang on OS X, add clang to Linux tests | #601 | M6   |


## Features in prototype branches

We currently have three key features that are in development/prototype branches:

#### Python interface

A python wraper for the C++ public API. Uses Pybind11.

https://github.com/arbor-sim/arbor/tree/python

The prototype was demonstrated running in a Jupyter notebook on Piz Daint at the HBP Summit 2018

#### External Spike API

An extension to the simulator API for feeding spikes from another simulator into Arbor.

https://github.com/arbor-sim/arbor/tree/spike-external

Is used in a prototype coupling between Nest and Arbor

https://github.com/apeyser/nest-arbor-proxy

#### GPU matrix tree-solver

A new solver for Hines matrices on GPUs that solves cell branches indepently when possible.
This approach uses many more GPU threads than the version in master, which leads to 5-10x speed ups for small models.

https://github.com/arbor-sim/arbor/tree/experimental/tree-solve
https://github.com/qres/arbor/tree/tree_solve_multi_block
