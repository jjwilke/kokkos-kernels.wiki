# SpMV benchmarks
SpMV and its multivector variants are critical algorithms used in a very large set of linear algebra methods for residual update, matrix polynomial evaluation and projections.

The tests are run using Kokkos-Kernels' performance tests: `KokkosSparse_spmv.cpp` for single vector and `KokkosSparse_spmv_mv.cpp` for single and multiple vectors.

## OpenMP

### KNL (Bowman)

| Matrix size | OMP_NUM_THREADS=16 | OMP_NUM_THREADS=32 | OMP_NUM_THREADS=64 |
|-------------|--------------------|--------------------|--------------------|
|27,000       | 0.154              |                    | 0.051              |
|64,000       | 0.310              |                    | 0.091              |
|128,000      | 0.664              |                    | 0.158              |
|216,000      | 1.081              |                    | 0.329              |
|512,000      | 2.661              |                    | 0.932              |
|1,000,000    | 5.320              |                    | 1.915              |

## Cuda