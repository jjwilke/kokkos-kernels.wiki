#!/bin/bash
#SBATCH -N 1
#SBATCH -p knl-alpha
#SBATCH --time=12:00:00
#SBATCH -o omp16.out

module load intel/compilers/18.2.199

export OMP_PLACES=threads
export OMP_PROC_BIND=spread 

export OMP_NUM_THREADS=16
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv_mv.exe -l 100 -s 27000   -v 1
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv_mv.exe -l 100 -s 64000   -v 1
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv_mv.exe -l 100 -s 128000  -v 1
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv_mv.exe -l 100 -s 216000  -v 1
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv_mv.exe -l 100 -s 512000  -v 1
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv_mv.exe -l 100 -s 1000000 -v 1
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv_mv.exe -l 100 -s 27000   -v 2
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv_mv.exe -l 100 -s 64000   -v 2
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv_mv.exe -l 100 -s 128000  -v 2
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv_mv.exe -l 100 -s 216000  -v 2
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv_mv.exe -l 100 -s 512000  -v 2
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv_mv.exe -l 100 -s 1000000 -v 2
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv_mv.exe -l 100 -s 27000   -v 3
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv_mv.exe -l 100 -s 64000   -v 3
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv_mv.exe -l 100 -s 128000  -v 3
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv_mv.exe -l 100 -s 216000  -v 3
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv_mv.exe -l 100 -s 512000  -v 3
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv_mv.exe -l 100 -s 1000000 -v 3
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv_mv.exe -l 100 -s 27000   -v 4
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv_mv.exe -l 100 -s 64000   -v 4
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv_mv.exe -l 100 -s 128000  -v 4
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv_mv.exe -l 100 -s 216000  -v 4
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv_mv.exe -l 100 -s 512000  -v 4
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv_mv.exe -l 100 -s 1000000 -v 4
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv_mv.exe -l 100 -s 27000   -v 8
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv_mv.exe -l 100 -s 64000   -v 8
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv_mv.exe -l 100 -s 128000  -v 8
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv_mv.exe -l 100 -s 216000  -v 8
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv_mv.exe -l 100 -s 512000  -v 8
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv_mv.exe -l 100 -s 1000000 -v 8
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv_mv.exe -l 100 -s 27000   -v 16
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv_mv.exe -l 100 -s 64000   -v 16
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv_mv.exe -l 100 -s 128000  -v 16
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv_mv.exe -l 100 -s 216000  -v 16
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv_mv.exe -l 100 -s 512000  -v 16
/home/lberge/kk_lucbv_build/bowman/intel_18_2_199/perf_test/KokkosSparse_spmv_mv.exe -l 100 -s 1000000 -v 16