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

New algorithm:

| Matrix size | 1 vectors | 2 vectors | 3 vectors | 4 vectors | 8 vectors | 16 vectors |
|-|-|-|-|-|-|-|
| 27000 | 0.163 | 0.251 | 0.260 | 0.300 | 0.617 | 1.569 |
| 64000 | 0.326 | 0.512 | 0.536 | 0.668 | 1.396 | 3.359 |
| 128000 | 0.698 | 1.079 | 1.111 | 1.377 | 2.893 | 6.916 |
| 216000 | 1.146 | 1.715 | 1.821 | 2.155 | 4.619 | 10.955 |
| 512000 | 2.796 | 4.152 | 4.513 | 5.684 | 14.306 | 43.326 |
| 1000000 | 5.655 | 8.243 | 8.953 | 11.058 | 26.842 | 110.642 |

| Matrix size | 1 vectors | 2 vectors | 3 vectors | 4 vectors | 8 vectors | 16 vectors |
|-|-|-|-|-|-|-|
| 27000 | 0.162 | 0.252 | 0.251 | 0.294 | 0.615 | 1.551 |
| 64000 | 0.330 | 0.512 | 0.536 | 0.669 | 1.395 | 3.361 |
| 128000 | 0.703 | 1.095 | 1.117 | 1.373 | 2.901 | 6.916 |
| 216000 | 1.157 | 1.716 | 1.803 | 2.146 | 4.593 | 10.936 |
| 512000 | 2.818 | 4.169 | 4.532 | 5.699 | 14.192 | 43.210 |
| 1000000 | 5.608 | 8.280 | 9.156 | 11.064 | 26.880 | 110.014 |

Reference implementation:

`OMP_NUM_THREADS=32`

New algorithm:

| Matrix size | 1 vectors | 2 vectors | 3 vectors | 4 vectors | 8 vectors | 16 vectors |
|-|-|-|-|-|-|-|
| 27000 | 0.089 | 0.127 | 0.135 | 0.150 | 0.311 | 0.760 |
| 64000 | 0.170 | 0.247 | 0.262 | 0.337 | 0.697 | 1.726 |
| 128000 | 0.331 | 0.520 | 0.567 | 0.694 | 1.498 | 3.529 |
| 216000 | 0.596 | 0.919 | 1.002 | 1.152 | 2.448 | 5.714 |
| 512000 | 1.489 | 2.215 | 2.457 | 2.989 | 7.317 | 24.648 |
| 1000000 | 2.975 | 4.407 | 4.922 | 6.263 | 22.030 | 60.325 |

| Matrix size | 1 vectors | 2 vectors | 3 vectors | 4 vectors | 8 vectors | 16 vectors |
|-|-|-|-|-|-|-|
| 27000 | 0.089 | 0.128 | 0.133 | 0.151 | 0.309 | 0.768 |
| 64000 | 0.168 | 0.246 | 0.258 | 0.323 | 0.696 | 1.705 |
| 128000 | 0.330 | 0.517 | 0.548 | 0.699 | 1.510 | 3.530 |
| 216000 | 0.623 | 0.923 | 0.984 | 1.187 | 2.434 | 5.738 |
| 512000 | 1.497 | 2.306 | 2.373 | 3.085 | 7.164 | 25.416 |
| 1000000 | 2.967 | 4.311 | 4.829 | 5.906 | 15.412 | 61.559 |

Reference implementation:


`OMP_NUM_THREADS=64`

New algorithm:

| Matrix size | 1 vectors | 2 vectors | 3 vectors | 4 vectors | 8 vectors | 16 vectors |
|-|-|-|-|-|-|-|
| 27000 | 0.053 | 0.074 | 0.074 | 0.083 | 0.171 | 0.387 |
| 64000 | 0.089 | 0.133 | 0.145 | 0.173 | 0.366 | 0.886 |
| 128000 | 0.180 | 0.271 | 0.296 | 0.364 | 0.852 | 1.991 |
| 216000 | 0.338 | 0.564 | 0.566 | 0.688 | 1.468 | 3.506 |
| 512000 | 0.947 | 1.297 | 1.463 | 2.021 | 6.183 | 29.656 |
| 1000000 | 1.874 | 2.678 | 3.103 | 5.089 | 20.478 | 85.852 |

| Matrix size | 1 vectors | 2 vectors | 3 vectors | 4 vectors | 8 vectors | 16 vectors |
|-|-|-|-|-|-|-|
| 27000 | 0.053 | 0.073 | 0.074 | 0.084 | 0.162 | 0.397 |
| 64000 | 0.090 | 0.135 | 0.153 | 0.186 | 0.372 | 0.885 |
| 128000 | 0.174 | 0.271 | 0.306 | 0.368 | 0.815 | 1.986 |
| 216000 | 0.362 | 0.530 | 0.576 | 0.672 | 1.482 | 3.750 |
| 512000 | 0.946 | 1.254 | 1.431 | 1.997 | 6.347 | 31.309 |
| 1000000 | 1.906 | 2.504 | 3.189 | 4.787 | 20.938 | 86.490 |

Reference implementation:

### SkyLake (Blake)

`OMP_NUM_THREADS=16`

New algorithm:

| Matrix size | 1 vectors | 2 vectors | 3 vectors | 4 vectors | 8 vectors | 16 vectors |
|-|-|-|-|-|-|-|
| 27000 | 0.029 | 0.073 | 0.078 | 0.072 | 0.130 | 0.261 |
| 64000 | 0.053 | 0.164 | 0.126 | 0.152 | 0.316 | 1.101 |
| 128000 | 0.102 | 0.325 | 0.316 | 0.318 | 0.873 | 2.252 |
| 216000 | 0.167 | 0.534 | 0.410 | 0.506 | 1.023 | 2.368 |
| 512000 | 0.474 | 1.185 | 1.172 | 1.474 | 4.243 | 10.958 |
| 1000000 | 1.072 | 2.675 | 2.365 | 2.902 | 6.359 | 26.121 |

| Matrix size | 1 vectors | 2 vectors | 3 vectors | 4 vectors | 8 vectors | 16 vectors |
|-|-|-|-|-|-|-|
| 27000 | 0.029 | 0.073 | 0.063 | 0.072 | 0.125 | 0.264 |
| 64000 | 0.053 | 0.140 | 0.128 | 0.152 | 0.363 | 1.130 |
| 128000 | 0.102 | 0.280 | 0.254 | 0.323 | 0.840 | 2.178 |
| 216000 | 0.167 | 0.467 | 0.410 | 0.513 | 1.016 | 2.318 |
| 512000 | 0.519 | 1.185 | 1.174 | 1.468 | 4.377 | 10.681 |
| 1000000 | 1.125 | 2.369 | 2.404 | 2.894 | 6.336 | 26.148 |

Reference implementation:

| Matrix size | 1 vectors | 2 vectors | 3 vectors | 4 vectors | 8 vectors | 16 vectors |
|-|-|-|-|-|-|-|
| 27000 | 0.029 | 0.047 | 0.054 | 0.073 | 0.101 | 0.182 |
| 64000 | 0.052 | 0.097 | 0.119 | 0.177 | 0.367 | 0.724 |
| 128000 | 0.102 | 0.195 | 0.246 | 0.344 | 0.607 | 1.807 |
| 216000 | 0.167 | 0.332 | 0.431 | 0.567 | 0.981 | 2.097 |
| 512000 | 0.494 | 0.888 | 1.199 | 1.528 | 2.955 | 8.248 |
| 1000000 | 1.111 | 1.791 | 2.400 | 3.004 | 5.744 | 23.199 |

| Matrix size | 1 vectors | 2 vectors | 3 vectors | 4 vectors | 8 vectors | 16 vectors |
|-|-|-|-|-|-|-|
| 27000 | 0.029 | 0.046 | 0.054 | 0.073 | 0.101 | 0.188 |
| 64000 | 0.052 | 0.097 | 0.119 | 0.163 | 0.284 | 0.832 |
| 128000 | 0.102 | 0.196 | 0.246 | 0.338 | 0.836 | 1.785 |
| 216000 | 0.167 | 0.338 | 0.431 | 0.569 | 0.935 | 2.118 |
| 512000 | 0.474 | 0.897 | 1.561 | 1.523 | 2.833 | 8.865 |
| 1000000 | 1.056 | 1.774 | 2.412 | 3.005 | 5.679 | 22.964 |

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

New algorithm:

| Matrix size | 1 vectors | 2 vectors | 3 vectors | 4 vectors | 8 vectors | 16 vectors |
|-|-|-|-|-|-|-|
| 27000 | 0.028 | 0.032 | 0.039 | 0.046 | 0.076 | 0.134 |
| 64000 | 0.072 | 0.071 | 0.089 | 0.108 | 0.196 | 0.380 |
| 128000 | 0.120 | 0.135 | 0.176 | 0.213 | 0.405 | 0.797 |
| 216000 | 0.179 | 0.223 | 0.297 | 0.367 | 0.723 | 1.437 |
| 512000 | 0.409 | 0.525 | 0.711 | 0.883 | 1.756 | 3.573 |
| 1000000 | 0.776 | 1.030 | 1.404 | 1.757 | 3.548 | 7.619 |

Reference implementation:

### V100 (?)