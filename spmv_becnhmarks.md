# SpMV benchmarks
SpMV and its multivector variants are critical algorithms used in a very large set of linear algebra methods for residual update, matrix polynomial evaluation and projections.

The tests are run using Kokkos-Kernels' performance tests: `KokkosSparse_spmv.cpp` for single vector and `KokkosSparse_spmv_mv.cpp` for single and multiple vectors.

## OpenMP

### KNL (Bowman)

Batch script used for job submission on KNL for single vector performance:
```
#!/bin/bash
#SBATCH -N 1
#SBATCH -p knl-alpha
#SBATCH --time=12:00:00

module load intel/compilers/18.2.199

cd $HOME/kokkoskernels_benchmark/kokkos-kernels/example/buildlib/perf_test

export OMP_PLACES=threads
export OMP_PROC_BIND=spread 

export OMP_NUM_THREADS=16
./KokkosSparse_spmv.exe -l 100 -s 27000  
./KokkosSparse_spmv.exe -l 100 -s 64000  
./KokkosSparse_spmv.exe -l 100 -s 128000 
./KokkosSparse_spmv.exe -l 100 -s 216000 
./KokkosSparse_spmv.exe -l 100 -s 512000 
./KokkosSparse_spmv.exe -l 100 -s 1000000

export OMP_NUM_THREADS=32
./KokkosSparse_spmv.exe -l 100 -s 27000  
./KokkosSparse_spmv.exe -l 100 -s 64000  
./KokkosSparse_spmv.exe -l 100 -s 128000 
./KokkosSparse_spmv.exe -l 100 -s 216000 
./KokkosSparse_spmv.exe -l 100 -s 512000 
./KokkosSparse_spmv.exe -l 100 -s 1000000

export OMP_NUM_THREADS=64
./KokkosSparse_spmv.exe -l 100 -s 27000  
./KokkosSparse_spmv.exe -l 100 -s 64000  
./KokkosSparse_spmv.exe -l 100 -s 128000 
./KokkosSparse_spmv.exe -l 100 -s 216000 
./KokkosSparse_spmv.exe -l 100 -s 512000 
./KokkosSparse_spmv.exe -l 100 -s 1000000
```

Table of results:

| Matrix size | 16 threads | 32 threads | 64 threas |
|-------------|------------|------------|-----------|
|27,000       | 0.154      | 0.084      | 0.051     |
|64,000       | 0.310      | 0.155      | 0.091     |
|128,000      | 0.664      | 0.311      | 0.158     |
|216,000      | 1.081      | 0.570      | 0.329     |
|512,000      | 2.661      | 1.409      | 0.932     |
|1,000,000    | 5.320      | 2.841      | 1.915     |

Batch script used for job submission on KNL for multiple vectors performance:
```
#!/bin/bash
#SBATCH -N 1
#SBATCH -p knl-alpha
#SBATCH --time=12:00:00

module load intel/compilers/18.2.199

cd $HOME/kokkoskernels_benchmark/kokkos-kernels/example/buildlib/perf_test

export OMP_PLACES=threads
export OMP_PROC_BIND=spread 

export OMP_NUM_THREADS=16
./KokkosSparse_spmv_mv.exe -l 100 -s 27000   -v 1
./KokkosSparse_spmv_mv.exe -l 100 -s 64000   -v 1
./KokkosSparse_spmv_mv.exe -l 100 -s 128000  -v 1
./KokkosSparse_spmv_mv.exe -l 100 -s 216000  -v 1
./KokkosSparse_spmv_mv.exe -l 100 -s 512000  -v 1
./KokkosSparse_spmv_mv.exe -l 100 -s 1000000 -v 1
./KokkosSparse_spmv_mv.exe -l 100 -s 27000   -v 2
./KokkosSparse_spmv_mv.exe -l 100 -s 64000   -v 2
./KokkosSparse_spmv_mv.exe -l 100 -s 128000  -v 2
./KokkosSparse_spmv_mv.exe -l 100 -s 216000  -v 2
./KokkosSparse_spmv_mv.exe -l 100 -s 512000  -v 2
./KokkosSparse_spmv_mv.exe -l 100 -s 1000000 -v 2
./KokkosSparse_spmv_mv.exe -l 100 -s 27000   -v 3
./KokkosSparse_spmv_mv.exe -l 100 -s 64000   -v 3
./KokkosSparse_spmv_mv.exe -l 100 -s 128000  -v 3
./KokkosSparse_spmv_mv.exe -l 100 -s 216000  -v 3
./KokkosSparse_spmv_mv.exe -l 100 -s 512000  -v 3
./KokkosSparse_spmv_mv.exe -l 100 -s 1000000 -v 3
./KokkosSparse_spmv_mv.exe -l 100 -s 27000   -v 4
./KokkosSparse_spmv_mv.exe -l 100 -s 64000   -v 4
./KokkosSparse_spmv_mv.exe -l 100 -s 128000  -v 4
./KokkosSparse_spmv_mv.exe -l 100 -s 216000  -v 4
./KokkosSparse_spmv_mv.exe -l 100 -s 512000  -v 4
./KokkosSparse_spmv_mv.exe -l 100 -s 1000000 -v 4
./KokkosSparse_spmv_mv.exe -l 100 -s 27000   -v 8
./KokkosSparse_spmv_mv.exe -l 100 -s 64000   -v 8
./KokkosSparse_spmv_mv.exe -l 100 -s 128000  -v 8
./KokkosSparse_spmv_mv.exe -l 100 -s 216000  -v 8
./KokkosSparse_spmv_mv.exe -l 100 -s 512000  -v 8
./KokkosSparse_spmv_mv.exe -l 100 -s 1000000 -v 8
./KokkosSparse_spmv_mv.exe -l 100 -s 27000   -v 16
./KokkosSparse_spmv_mv.exe -l 100 -s 64000   -v 16
./KokkosSparse_spmv_mv.exe -l 100 -s 128000  -v 16
./KokkosSparse_spmv_mv.exe -l 100 -s 216000  -v 16
./KokkosSparse_spmv_mv.exe -l 100 -s 512000  -v 16
./KokkosSparse_spmv_mv.exe -l 100 -s 1000000 -v 16

## same thing repeated for examples with 32 and 64 threads
```

Tables of results:

`OMP_NUM_THREADS=16`

| Matrix size | 1 vector   | 2 vectors  | 3 vectors  | 4 vectors  | 8 vectors  | 16 vectors |
|-------------|------------|------------|------------|------------|------------|------------|
|27,000       | 0.158      | 0.206      | 0.226      |       | 0.297      | 0.606      |
|64,000       | 0.312      | 0.483      | 0.526      |       | 0.641      | 1.950      |
|128,000      | 0.701      | 1.019      | 1.122      |       | 1.346      | 4.267      |
|216,000      | 1.146      | 1.697      | 1.855      |       | 2.153      | 5.459      |
|512,000      | 2.820      | 3.977      | 4.471      |       | 5.583      | 16.517     |
|1,000,000    | 5.635      | 7.853      | 8.885      |       | 11.076     | 26.484     |

`OMP_NUM_THREADS=32`

| Matrix size | 1 vector   | 2 vectors  | 3 vectors  | 4 vectors  | 8 vectors  | 16 vectors |
|-------------|------------|------------|------------|------------|------------|------------|
|27,000       | 0.087      | 0.206      | 0.226      |       | 0.297      | 0.606      |
|64,000       | 0.160      | 0.483      | 0.526      |       | 0.641      | 1.950      |
|128,000      | 0.315      | 1.019      | 1.122      |       | 1.346      | 4.267      |
|216,000      | 0.596      | 1.697      | 1.855      |       | 2.153      | 5.459      |
|512,000      | 1.488      | 3.977      | 4.471      |       | 5.583      | 16.517     |
|1,000,000    | 2.944      | 7.853      | 8.885      |       | 11.076     | 26.484     |

`OMP_NUM_THREADS=64`

| Matrix size | 1 vector   | 2 vectors  | 3 vectors  | 4 vectors  | 8 vectors  | 16 vectors |
|-------------|------------|------------|------------|------------|------------|------------|
|27,000       | 0.158      | 0.206      | 0.226      |       | 0.297      | 0.606      |
|64,000       | 0.312      | 0.483      | 0.526      |       | 0.641      | 1.950      |
|128,000      | 0.701      | 1.019      | 1.122      |       | 1.346      | 4.267      |
|216,000      | 1.146      | 1.697      | 1.855      |       | 2.153      | 5.459      |
|512,000      | 2.820      | 3.977      | 4.471      |       | 5.583      | 16.517     |
|1,000,000    | 5.635      | 7.853      | 8.885      |       | 11.076     | 26.484     |


### SkyLake (Blake)

### Power8 (White)

## Cuda

### P100 (White)

### V100 (?)