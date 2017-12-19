### Power8 Benchmark
This benchmark includes comparison of 
* KokkosKernels methods
    - KKSpGEMM (default algorithm in KokkosKernels)
    - KKMEM
    - KKLP 
* viennaCL Cuda Implementation (v. 1.7.1)
* cuSPARSE (cuda-8)
* Nsparse: (v-1.2 July, 2017)

All runtimes correspond to the runtime of "NoReuse" case where both symbolic and numeric phases are executed.

### Setting up the compilation and run time parameters:  
*  [Setting up and replicating results on P100 GPUs](p100_configure): Explains how the experiments are compiled and run with P100 GPUs. 

### Experiment Results on Flat DDR memory mode

*  [P100 RAW TABLE](figures/spgemm_benchmark/P100-table.xlsx): gives a table including the runtimes of the 6 methods on 81 multiplications. 

*  [P100 Performance Profile](figures/spgemm_benchmark/p100.pdf): gives the performance profiles of the algorithms for P100 GPUs.

*  [KKSPGEMM Speedup w.r.t. Nsparse](figures/spgemm_benchmark/quantile.pdf): gives the speedup of KKSPGEMM w.r.t. Nsparse. Each bar show the geometric mean of the 10 multiplication that is sorted based on FLOPs.

