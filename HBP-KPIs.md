# Arbor Feature Readiness

## KPIs

We propose two KPIs.

The KPIs are based on measuring the number of features implemented in Arbor, and the quality of their implementation across key HPC architectures.

| KPI                  |  M12-M18 | M24 Target |
|----------------------|----------|------------|
| Feature progress     |  26      | 40         |
| Feature portability  |  80%     | 80%        |

### Arbor Feature Progress

At the end of M18: 26

Target for M24: 40

This value is the sum of the Status for each feature. As new features are (a) added, (b) ported to new systems (c) improved/optimized, the KPI increases. Over time the rate of increase can be used to measure progress in the project.

### Arbor Feature Portability

At the end of M18: 80%

Target for M23: 80%

This measures the proportion of features that have been implemented across all systems. It captures how "performance portable" the Arbor library is across all features. It is calculated as the percentage of features that have high-quality implementations on all systems.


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


The KPIs are presented for the following platforms, which are all systems based on the same Cray XC40 cabinet and networks, and installed at CSCS:

| Platform | System and architecture      |
|----------|------------------------------|
| mc       | Daint-mc: Cray XC40 with dual socket 18-core Intel Broadwell CPUs per node. |
| gpu      | Daint-gpu: Cray XC40 with a 12-core Intel Haswell CPU and 1 NVIDIA P100 GPU per node. |
| knl      | Tave: Cray XC40 with a 64-core KNL socket per node. |

## KPI Table                                                                                                                                                                                                        

| Feature                    | mc | gpu | knl | Status | Description | PR | Date |
| ---------------------------|----|-----|-----|--------|-------------|----|------|
| Energy metering            |  2 |  2  |   2 |  3     | Record and report energy consumption of simulations. | #222 | M13 |
| Memory metering            |  2 |  2  |   2 |  3     | Record and report memory consumption of simulations. Records both CPU and GPU memory consumption separately. | #220 | M13 |
| Generic cell groups        |  2 |  2  |   2 |  3     | Use type erasure for interface between a model and its cell groups, so that users and developers can easily extend Arbor with new cell types. | #259 | M14 |
| Event delivery             |  2 |  2  |   2 |  3     | Batch event delivery processing and modify integration step sizes per-cell to accommodate discontinuous state changes. | #261 </br> #297 | M15 |
| Online documentation       |  - |  -  |   - |  3     | Online ReadTheDocs documentation generated automatically on updates to the repository. | #328 | M16 |
| Target-specific kernels    |  2 |  2  |   2 |  3     | Generate kernels/functions for user-defined mechanisms that are specifically optimized for the target system. This means CUDA kernels on GPU, and AVX2/AVX512 instrinsics on daint-mc and tave respectively. | #282 | M16 |
| Load balancer              |  2 |  2  |   2 |  3     | Implements a simple interface for implementing a load balancer, which produces a domain decomposition. Also extend cell groups to encapsulate an arbitrary set of cells, described by a domain decomposition. | #244 </br> #334 | M17 |
| Separable compilation      |  0 |  2  |   0 |  1     | Build back end optimized kernels with a different compiler than used for the rest of the library/front end. This reduces the number of compiler bugs and restrictions in the front end code. Currently only for CUDA on GPU. | #356 | M18 |
| Continuous integration     |  2 |  0  |   0 |  1     | Automated compilation and testing of pull requests to check for bugs/problems. Currently on Travis CI, which does not support CUDA or KNL. | #340 | M18 |
| Sampling                   |  2 |  2  |   2 |  3     | Flexible method for sampling values (e.g. voltage at a specific location) at a user defined set of time points| #353 | M18 |

This provides a snapshot of the status of the project at the end of M18, based on features that were added/extended in M12-M18.
With this infrastructure in place, we can now monitor progress month by month for the rest of SGA1 and throughout SGA2.