#!/bin/bash
#SBATCH -N 1
#SBATCH -p knl-alpha
#SBATCH --time=12:00:00
#SBATCH -o omp16.out

module load intel/compilers/18.2.199

cd $HOME/kokkoskernels_benchmark/kokkos-kernels/example/buildlib/perf_test

export OMP_PLACES=threads
export OMP_PROC_BIND=spread 

export OMP_NUM_THREADS=64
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