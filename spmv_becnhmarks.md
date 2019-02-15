# SpMV benchmarks
SpMV and its multivector variants are critical algorithms used in a very large set of linear algebra methods for residual update, matrix polynomial evaluation and projections.

The tests are run using Kokkos-Kernels' performance tests: `KokkosSparse_spmv.cpp` for single vector and `KokkosSparse_spmv_mv.cpp` for single and multiple vectors.

## OpenMP

### KNL (Bowman)

Batch script used for job submission on KNL:
```
#!/bin/bash
#SBATCH -N 1
#SBATCH -p knl-alpha
#SBATCH --time=12:00:00

module load intel/compilers/18.2.199

export OMP_PLACES=threads
export OMP_PROC_BIND=spread 

export OMP_NUM_THREADS=16
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv.exe -l 100 -s 27000  
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv.exe -l 100 -s 64000  
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv.exe -l 100 -s 128000 
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv.exe -l 100 -s 216000 
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv.exe -l 100 -s 512000 
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv.exe -l 100 -s 1000000

export OMP_NUM_THREADS=32
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv.exe -l 100 -s 27000  
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv.exe -l 100 -s 64000  
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv.exe -l 100 -s 128000 
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv.exe -l 100 -s 216000 
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv.exe -l 100 -s 512000 
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv.exe -l 100 -s 1000000

export OMP_NUM_THREADS=64
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv.exe -l 100 -s 27000  
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv.exe -l 100 -s 64000  
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv.exe -l 100 -s 128000 
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv.exe -l 100 -s 216000 
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv.exe -l 100 -s 512000 
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv.exe -l 100 -s 1000000
```

| Matrix size | 16 threads | 32 threads | 64 threas |
|-------------|------------|------------|-----------|
|27,000       | 0.154      | 0.084      | 0.051     |
|64,000       | 0.310      | 0.155      | 0.091     |
|128,000      | 0.664      | 0.311      | 0.158     |
|216,000      | 1.081      | 0.570      | 0.329     |
|512,000      | 2.661      | 1.409      | 0.932     |
|1,000,000    | 5.320      | 2.841      | 1.915     |

## Cuda