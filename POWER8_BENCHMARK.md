### Power8 Benchmark
This benchmark includes comparison of 
* KokkosKernels methods
    - KKSpGEMM (default algorithm in KokkosKernels)
    - KKMEM
    - KKDENSE 
* viennaCL OpenMP spgemm methods (v. 1.7.1). 

All runtimes correspond to the runtime of "NoReuse" case where both symbolic and numeric phases are executed.

### Setting up the compilation and run time parameters:  
*  [Setting up and replicating results on Power8 CPUs](power8_configure): Explains how the experiments are compiled and run. 

### Experiments on Flat DDR memory mode
*  [Power8 RAW TABLE](figures/spgemm_benchmark/power8-table.xlsx): gives a table including the runtimes of the 6 methods on 83 multiplications for Power8.

*  [Power8 Performance Profile](figures/spgemm_benchmark/power8.pdf): gives the performance profiles of the algorithms for Power8.