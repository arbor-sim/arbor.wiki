# Arbor KPIs for SGA2

## KPIs counting features

These tables list the features that are in experimental state, merged in master and in official releases.

The PRs that implemented the feature in master or a release can be looked up here.

https://github.com/arbor-sim/arbor/pulls?q=is%3Aclosed

*Note*: A table with details about each feature is below these summaries.

### KPI7.32: Number of features with demonstrator/POC in branch/fork

| period    |    features    |
|-----------|----------------|
| M1-6      |       3        |
| M7-12     |       3        |
| M13-18    |       1       |

### KPI7.33: Number of features merged with master

| period    | features added | total features |
|-----------|----------------|----------------|
| M1-6      |       11       |     11         |
| M7-12     |        9       |     20         |
| M13-18    |        5       |     25         |

### KPI7.34: Number of features in a public release

| period    | features added | total features |
|-----------|----------------|----------------|
| M1-6      |        0       |      0         |
| M7-12     |       20       |     20         |
| M13-18    |        3       |     23         |

2 features in master as of M18 missed out on version 0.2.2 of Arbor.

*Note*: v0.1 and v0.2 of Arbor were released in M7 and M12 respectively.
*Note*: v0.2.1 and v0.2.2 of Arbor were released in M17
*Note*: v1.0 of NSuite was released in M12, which contributed 3 features.

### KPI7.35: Number of systems to which Arbor has been ported

| period    | systems added  | total systems  |
|-----------|----------------|----------------|
| M1-6      |        3       |      3         |
| M7-12     |        1       |      4         |
| M13-18    |        0       |      4         |

*Note*: See the bottom of this page for a detailed list of systems.

## Feature description

Each feature has a status that indicates its readiness on each target system:

| Value  | Meaning                    |
|--------|----------------------------|
|    0   | Not implemented.           |
|    1   | Functional implementation. |
|    2   | Optimized implementation.  |
|    -   | Not applicable.            |

A feature is marked not applicable on a system if it does not require a hardware-specific implementation. For example, the online documentation does not require a hardware-specific implementation.

We assign an overall "Status" to each feature, describing the quality of the implementation of the feature as described in the following table. Features with no hardware-specific component will have a status of 1 (functional, but requires performance optimization) or 3 (functional and optimized).

| Status | Meaning                                                  |
|--------|----------------------------------------------------------|
|    1   | Functional implementation on at least one platform.      |
|    2   | Functional implementation on all platforms.              |
|    3   | Optimized (if relevant) implementation on all platforms. |


### Detailed list of features

| Feature                       | mc | gpu | Status | Description                                                          | PR   | Month|
|-------------------------------|----|-----|--------|----------------------------------------------------------------------|------|------|
| 1  Abstract mech backends     |  2 |  2  |    3   | Support user mechanisms and seperate back ends                       | #484 , #487| M2   |
| 2  Optimised SIMD             |  2 |  -  |    3   | Partition loops to optimize SIMD memory access patterns              | #494 | M3   |
| 3  Generalised time sequences |  - |  -  |    3   | implement a single interface for time sequences to replace ad-hoc implementations | #496 | M3   |
| 4  Benchmark cell             |  - |  -  |    3   | Proxy cell type for benchmarking simulation infrastructure           | #500 | M3   |
| 5  C++14 support              |  - |  -  |    3   | Move from C++11 to C++14                                             | #522 | M4   |
| 6  Task-stealing thread pools |  - |  -  |    3   | Replace different threading back ends with optimized task-stealing thread pools | #528 | M4   |
| 7  Installable target         |  - |  -  |    3   | Large refactoring to define public API and make installable target   | #506, #508, #518, #531| M4   |
| 8  Execution contexts         |  2 |  2  |    3   | Flexible run time selection of MPI, thread pool and GPU resources    | #537, #555, #566, #576| M5   |
| 9  General "dry run"          |  2 |  2  |    3   | Dry run mode for benchmarking simulator scaling with reproducable results| #582 | M5   |
| 10 Threading exceptions       |  - |  -  |    3   | Correct propogation of exceptions from thread pool to calling code   | #595 | M6   |
| 11 OS X in CI                 |  - |  -  |    3   | Update Travis CI to test gcc+clang on OS X, add clang to Linux tests | #601 | M6   |
| 12 GPU fine-matrix solver     |  - |  2  |    3   | GPU-optimized for neuron matrices that parallelizes over cell branches | #631, #638 | M8 |
| 13 User library               |  2 |  2  |    3   | Provide a library with useful helper functions for users (e.g. gpu detection, scope guards, MPI intialization)  | #679 | M10 |
| 14 GPU Assignment             |  - |  2  |    3   | Detection and assign GPUs to MPI ranks on multi-gpu systems.         | #659, #654 | M9 |
| 15 Gap Junctions              |  2 |  2  |    3   | Support for electrical gap junctions in models                       | #661, #686 | M11 |
| 16 Benchmark & Validation suite| 2 |  2  |    3   | A framework for automated benchmarking and validation oh HBP systems | github.com/nsuite | M11 |
| 17 busyring benchmark         | 2  |  2  |    3   | Benchmark with configurable computation and communication workloads  | github.com/nsuite | M11 |
| 18 RC+synapse validation test | 2  |  2  |    3   | Validation test of voltage trace from single compartment RC cirtuit+expsyn model | github.com/nsuite | M11 |
| 19 synapse collapsing         | 2  |  2  |    3   | Automaticly combine synapses with linear responses in the same compartment | #680 | M12 |
| 20 ARM NEON support           | 2  |  -  |    3   | Support for generating ARM NEON instrinsics via the SIMD back end    | #698 | M12 |
| 21 Consistent ion species     | -  |  -  |    3   | User defined and built in ion species with consistent implementation when used by multiple mechanisms (e.g. method for calculating reversal potential) | #781, #786, #777, #823 | M16 |
| 22 Python front end           | 2  |  2  |    3   | Python wrapper of the C++ API for user-friendly model development    | #799 | M16 |
| 23 Per-branch/cell parameters | -  |  -  |    3   | Interface for definining mech/electrical parameters at cell and branch level | #817, #823 | M16 |
| 24 Flat mechanism placement   | -  |  -  |    3   | Rich flat descriptions of morphology regions & locations for placement of ion channels and synapses | #834, #860, #864, #865 | M18 |
| 25 modcc features             | 2  |  2  |    3   | NMODL features required for realistic models, incl. nonlinear kinetics, conserve & linear blocks | #879, #846, #840, #829 | M18 |


## Features in prototype branches

We currently have one key feature that is in development/prototype branches:

### 2. External Spike API

An extension to the simulator API for feeding spikes from another simulator into Arbor.

https://github.com/arbor-sim/arbor/tree/spike-external

Is used in a prototype coupling between Nest and Arbor

https://github.com/apeyser/nest-arbor-proxy

This hasn't been merged yet, because we are considering how to make it more general, so that
it accomodates more flexible coupling between simulators.

https://github.com/arbor-sim/arbor/issues/626

## Number of systems to which Arbor has been ported

Arbor has been ported to *four* systems:

1. Piz Daint: multicore partition (Broadwell Xeon CPUs) @ CSCS
2. Piz Daint: gpu partition (Haswell Xeon CPus and P100 GPUs) @ CSCS
3. Juwels: Xeon cluster module nodes (Skylake Xeon CPUs) @ JSC
4. Tave: gpu partition (Intel KNL CPUs) @ CSCS

We define ported as:
* Has target-specific optimizations
  * AVX2 Haswell & Broadwell CPUs
  * AVX512 for Skylake Xeon and KNL CPUs
  * CUDA for NVIDIA GPUs.
* Compiles and passes all unit tests
* Can run the nsuite benchmark and validation suite.

