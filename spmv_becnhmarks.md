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

| Matrix size | 16 threads | 32 threads | 64 threads |
|-------------|------------|------------|-----------|
|27,000       | 0.154      | 0.084      | 0.051     |
|64,000       | 0.310      | 0.155      | 0.091     |
|128,000      | 0.664      | 0.311      | 0.158     |
|216,000      | 1.081      | 0.570      | 0.329     |
|512,000      | 2.661      | 1.409      | 0.932     |
|1,000,000    | 5.320      | 2.841      | 1.915     |

The batch scripts used to generate the tables below can be found here: [OMP_16](run_bowman_spmv_mv_omp16.slurm), [OMP_32](run_bowman_spmv_mv_omp32.slurm) and [OMP_64](run_bowman_spmv_mv_omp64.slurm), a post-processing python script to format the output data in tables can be found [here](make_table.py), I was lazy so you need to manually modify make_table.py to process each output file.

Tables of results:

`OMP_NUM_THREADS=16`

| Matrix size | 1 vectors | 2 vectors | 3 vectors | 4 vectors | 8 vectors | 16 vectors |
|-|-|-|-|-|-|-|
| 27000 | 0.158 | 0.206 | 0.226 | 0.062 | 0.297 | 0.687 |
| 64000 | 0.312 | 0.483 | 0.526 | 0.127 | 0.641 | 1.950 |
| 128000 | 0.701 | 1.019 | 1.122 | 0.239 | 1.346 | 4.267 |
| 216000 | 1.146 | 1.697 | 1.855 | 0.397 | 2.153 | 5.459 |
| 512000 | 2.820 | 3.977 | 4.471 | 0.935 | 5.583 | 16.517 |
| 1000000 | 5.635 | 7.853 | 8.885 | 1.836 | 11.076 | 26.484 |


`OMP_NUM_THREADS=32`

| Matrix size | 1 vectors | 2 vectors | 3 vectors | 4 vectors | 8 vectors | 16 vectors |
|-|-|-|-|-|-|-|
| 27000 | 0.087 | 0.109 | 0.116 | 0.038 | 0.130 | 0.347 |
| 64000 | 0.160 | 0.239 | 0.256 | 0.071 | 0.321 | 0.956 |
| 128000 | 0.315 | 0.490 | 0.535 | 0.131 | 0.647 | 2.004 |
| 216000 | 0.596 | 0.880 | 0.986 | 0.212 | 1.216 | 2.861 |
| 512000 | 1.488 | 2.072 | 2.372 | 0.469 | 2.989 | 8.415 |
| 1000000 | 2.944 | 4.053 | 4.662 | 0.929 | 5.995 | 14.363 |

`OMP_NUM_THREADS=64`

| Matrix size | 1 vectors | 2 vectors | 3 vectors | 4 vectors | 8 vectors | 16 vectors |
|-|-|-|-|-|-|-|
| 27000 | 0.051 | 0.070 | 0.077 | 0.027 | 0.080 | 0.230 |
| 64000 | 0.088 | 0.125 | 0.137 | 0.042 | 0.169 | 0.536 |
| 128000 | 0.175 | 0.270 | 0.280 | 0.073 | 0.355 | 1.121 |
| 216000 | 0.347 | 0.471 | 0.526 | 0.117 | 0.648 | 1.657 |
| 512000 | 0.977 | 1.255 | 1.392 | 0.250 | 1.953 | 5.297 |
| 1000000 | 1.961 | 2.581 | 3.530 | 0.477 | 4.685 | 9.646 |

### SkyLake (Blake)

`OMP_NUM_THREADS=16`

New algorithm:

| Matrix size | 1 vectors | 2 vectors | 3 vectors | 4 vectors | 8 vectors | 16 vectors |
|-|-|-|-|-|-|-|
| 27000 | 0.029 | 0.068 | 0.059 | 0.067 | 0.113 | 0.239 |
| 64000 | 0.052 | 0.169 | 0.130 | 0.157 | 0.324 | 1.101 |
| 128000 | 0.102 | 0.331 | 0.259 | 0.318 | 0.928 | 2.210 |
| 216000 | 0.167 | 0.482 | 0.428 | 0.524 | 1.045 | 2.353 |
| 512000 | 0.502 | 1.349 | 1.188 | 1.619 | 3.835 | 10.681 |
| 1000000 | 1.096 | 2.366 | 2.358 | 2.870 | 6.176 | 25.525 |

Test algorithm:

| Matrix size | 1 vectors | 2 vectors | 3 vectors | 4 vectors | 8 vectors | 16 vectors |
|-|-|-|-|-|-|-|
| 27000 | 0.029 | 0.073 | 0.078 | 0.072 | 0.130 | 0.261 |
| 64000 | 0.053 | 0.164 | 0.126 | 0.152 | 0.316 | 1.101 |
| 128000 | 0.102 | 0.325 | 0.316 | 0.318 | 0.873 | 2.252 |
| 216000 | 0.167 | 0.534 | 0.410 | 0.506 | 1.023 | 2.368 |
| 512000 | 0.474 | 1.185 | 1.172 | 1.474 | 4.243 | 10.958 |
| 1000000 | 1.072 | 2.675 | 2.365 | 2.902 | 6.359 | 26.121 |

Reference implementation:

| Matrix size | 1 vectors | 2 vectors | 3 vectors | 4 vectors | 8 vectors | 16 vectors |
|-|-|-|-|-|-|-|
| 27000 | 0.029 | 0.046 | 0.054 | 0.074 | 0.099 | 0.186 |
| 64000 | 0.052 | 0.097 | 0.120 | 0.163 | 0.296 | 0.728 |
| 128000 | 0.104 | 0.197 | 0.245 | 0.357 | 0.668 | 1.524 |
| 216000 | 0.167 | 0.332 | 0.430 | 0.567 | 0.948 | 2.147 |
| 512000 | 0.493 | 0.892 | 1.192 | 1.559 | 2.806 | 8.179 |
| 1000000 | 1.122 | 1.786 | 2.408 | 3.010 | 5.614 | 22.811 |

| Matrix size | 1 vectors | 2 vectors | 3 vectors | 4 vectors | 8 vectors | 16 vectors |
|-|-|-|-|-|-|-|
| 27000 | 0.029 | 0.047 | 0.054 | 0.073 | 0.101 | 0.182 |
| 64000 | 0.052 | 0.097 | 0.119 | 0.177 | 0.367 | 0.724 |
| 128000 | 0.102 | 0.195 | 0.246 | 0.344 | 0.607 | 1.807 |
| 216000 | 0.167 | 0.332 | 0.431 | 0.567 | 0.981 | 2.097 |
| 512000 | 0.494 | 0.888 | 1.199 | 1.528 | 2.955 | 8.248 |
| 1000000 | 1.111 | 1.791 | 2.400 | 3.004 | 5.744 | 23.199 |

### Power8 (White)

Based on a Power8 architecture with two sockets and 8 cores per socket two tests are performed, one with 8 thread and one with 16 threads, results are presented in the table below.

`OMP_NUM_THREADS=8`

| Matrix size | 1 vectors | 2 vectors | 3 vectors | 4 vectors | 8 vectors | 16 vectors |
|-|-|-|-|-|-|-|
| 27000 | 0.071 | 0.129 | 0.138 | 0.146 | 0.281 | 0.492 |
| 64000 | 0.149 | 0.277 | 0.310 | 0.437 | 0.645 | 1.290 |
| 128000 | 0.291 | 0.552 | 0.603 | 1.178 | 1.399 | 3.349 |
| 216000 | 0.481 | 0.907 | 1.246 | 1.160 | 2.401 | 4.904 |
| 512000 | 1.169 | 2.352 | 3.314 | 4.087 | 9.281 | 23.499 |
| 1000000 | 2.393 | 6.369 | 8.221 | 10.120 | 18.396 | 38.557 |

`OMP_NUM_THREADS=16`

| Matrix size | 1 vectors | 2 vectors | 3 vectors | 4 vectors | 8 vectors | 16 vectors |
|-|-|-|-|-|-|-|
| 27000 | 0.051 | 0.079 | 0.085 | 0.100 | 0.169 | 0.293 |
| 64000 | 0.084 | 0.148 | 0.160 | 0.169 | 0.321 | 0.674 |
| 128000 | 0.155 | 0.286 | 0.313 | 0.385 | 0.757 | 1.886 |
| 216000 | 0.247 | 0.467 | 0.517 | 0.618 | 1.184 | 2.308 |
| 512000 | 0.589 | 1.189 | 1.580 | 1.944 | 4.601 | 13.182 |
| 1000000 | 1.213 | 3.107 | 4.014 | 4.912 | 9.852 | 19.974 |

## Cuda

### P100 (White)

First single vector algorithm

| Matrix size | Time |
|-|-|
| 27,000 | 0.028 |
| 64,000 | 0.070 |
| 128,000 | 0.118 |
| 216,000 | 0.178 |
| 512,000 | 0.405 |
| 1,000,000 | 0.786 |

Second multiple vector algorithm

| Matrix size | 1 vectors | 2 vectors | 3 vectors | 4 vectors | 8 vectors | 16 vectors |
|-|-|-|-|-|-|-|
| 27000 | 0.028 | 0.032 | 0.039 | 0.046 | 0.076 | 0.134 |
| 64000 | 0.072 | 0.071 | 0.089 | 0.108 | 0.196 | 0.380 |
| 128000 | 0.120 | 0.135 | 0.176 | 0.213 | 0.405 | 0.797 |
| 216000 | 0.179 | 0.223 | 0.297 | 0.367 | 0.723 | 1.437 |
| 512000 | 0.409 | 0.525 | 0.711 | 0.883 | 1.756 | 3.573 |
| 1000000 | 0.776 | 1.030 | 1.404 | 1.757 | 3.548 | 7.619 |

### V100 (?)